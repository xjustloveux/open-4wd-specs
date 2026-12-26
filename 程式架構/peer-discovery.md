---
type: impl
domain: ["比賽房間", "版本部署"]
summary: libp2p 組態／GossipSub／DHT／Peer Scoring／bootstrap
authority: null
slug: null
---
# peer-discovery（節點發現實作）

<!-- generated:impl-flow-backlink:start -->
> 對應 implementation flow：[程式流程/peer-discovery.md](程式流程/peer-discovery.md)。
<!-- generated:impl-flow-backlink:end -->
> **本檔角色**：P2P 節點發現的**實作層** —— libp2p 節點組態、GossipSub topic / 簽章訊息、DHT provider / peer 查找、Peer Scoring、房間發現、NAT 穿透（Circuit Relay v2）、bootstrap 清單、topic rate limit。
> bootstrap 故障域建議（`LEDGER_PROVIDER_FAULT_DOMAINS_RECOMMENDED`）與撥號逾時（`BOOTSTRAP_DIAL_TIMEOUT_MS`）的部署面見 [部署資訊.md §5](../部署資訊.md)；空 bootstrap 清單是合法本地／既有 session 模式，不另設最小節點常數。簽章 / 驗簽見 [key-manager.md](key-manager.md) · [security.md](security.md)；配對演算法見 [matchmaking.md](matchmaking.md)。對應 `src/peer-discovery/`。

## 1. libp2p 節點組態

```typescript
async function createNode(opts: {
  privateKey: Libp2pPrivateKey;
  bootstrapList: string[];
}) {
  return createLibp2p({
    privateKey: opts.privateKey,
    // 不掛裸 /p2p-circuit；明示 relay 的 reservation 見 §7。
    addresses: { listen: ["/webrtc"] },
    transports: [
      webRTC(),
      webRTCDirect(),
      webSockets(),
      circuitRelayTransport(),
    ],
    streamMuxers: [yamux()],
    connectionEncrypters: [noise()], // libp2p 3.x 選項名（複數）
    services: {
      identify: identify(),
      // 協定可能在連線之後才登記（開帳本時才登記 bitswap），由 identify-push 通知既有連線中支援推送的對端
      identifyPush: identifyPush(),
      // kad-dht 硬性要求的兄弟服務（peer 存活探測）；每條連線同時外送的 ping 串流上限見下方說明
      ping: ping({ maxOutboundStreams: 2 }), // PING_MAX_OUTBOUND_STREAMS
      dht: kadDHT({
        protocol: "/open4wd/kad/1.0.0",
        clientMode: false,
        querySelfInterval: 600_000,
      }),
      pubsub: gossipsub({
        // 來源＝@libp2p/gossipsub；介面以目前 js-libp2p package 為準
        emitSelf: false,
        allowPublishToZeroTopicPeers: false, // gossipsub 11+ 選項名
        D: 6,
        heartbeatInterval: 1000,
        scoreThresholds: {
          gossipThreshold: -10,
          publishThreshold: -50,
          graylistThreshold: -80,
        },
        scoreParams: createPeerScoreParams({
          // 以官方建構器補齊未列欄位預設（直接給部分欄位會缺欄）
          topics: {
            "/open4wd/<chainId>/rooms/v1": createTopicScoreParams({
              topicWeight: 0.5,
              timeInMeshWeight: 1,
              timeInMeshQuantum: 1000,
              timeInMeshCap: 3600,
              firstMessageDeliveriesWeight: 1,
              firstMessageDeliveriesDecay: 0.5,
              firstMessageDeliveriesCap: 100,
            }),
          },
          appSpecificWeight: 1,
          appSpecificScore, // §5 AppPeerScore 綁定
          IPColocationFactorWeight: -5, // 同 IP 過度集中必須是負分（實際欄位名 IP 大寫）
          behaviourPenaltyWeight: -10,
          behaviourPenaltyDecay: 0.5,
        }),
      }),
    },
    peerDiscovery: [bootstrap({ list: opts.bootstrapList })],
  });
}
```

`appSpecificWeight` 接 [§5](#5-peer-scoring信譽--黑名單加權) 的信譽 / 黑名單加權。

**ping 的外送串流上限**：DHT 的存活探測（ping 服務）與 libp2p 的連線監看使用同一個 ping 協定，同一條連線上兩者
各開一條外送串流。`PING_MAX_OUTBOUND_STREAMS`（2，定義在 `src/peer-discovery/node-config.ts`）是每條連線同時外送的
ping 串流上限，讓兩者同時探測時都有一條可用；連線監看把開不出串流視為探測失敗並中止整條連線，所以上限不得低於
同時探測的用途數。這個值也等於對端預設接受的 ping 串流數，外送的串流不會因超過對端預設的接收上限而被拒絕。

**撥號閘（connection gater）**：`buildNodeOptions` 依建置時部署值的 `stage` 決定。`development` 覆寫
`denyDialMultiaddr`，只多放行一種位址：IP 恰為 `127.0.0.1` 或 `::1`、接 `/tcp/<port>/ws`、之後只能接 `/p2p/<id>`；
其他位址照 libp2p 瀏覽器預設精神拒絕不加密 WebSocket 與私有位址（含其他 loopback、`::ffff:` 對映位址與
`localhost` 名稱）。`private-playtest`、`public` 與未指定 stage 時不帶 `connectionGater`，沿用 libp2p 預設閘
（瀏覽器拒絕 `/ws` 與私有位址）。這個放行讓本機開發能連上 `pnpm start:signer` 啟動的治理簽署工具，用法見
[governance-signer.md](governance-signer.md) 第 13 節。

## 2. Topics 與訊息結構

```typescript
enum Topic {
  Rooms = "/open4wd/<chainId>/rooms/v1",
}
// 房內文字聊天走 DataChannel；賽中溝通只走 participant 原簽章圖示訊息。
// UGC 目錄由 ledger DerivedState 推導，不建立 GossipSub topic。
```

所有 topic 訊息皆為 `SignedPayload<T>`（結構見 [key-manager.md §SignedPayload](key-manager.md)：`{ payload, timestamp, nonce, signer, signature }`）。`payload` 內含 `type` 判別字：

```typescript
type RoomAnnouncement = SignedPayload<{
  type: "room-announce";
  roomId: RoomId; // canonical lowercase UUID v4（見 matchmaking.md generateRoomId）
  hostPeerId: PeerId;
  hostEpoch: number; // 房主世代：建房為 0，每次繼任加 1
  exclusionSeq: number; // 房主已簽好並以房間狀態廣播的繼任名冊中最大的移出序號
  succession?: RoomSuccessionClaim; // 只出現在、且必出現在世代大於 0 的公告
  roster?: EmbeddedSigned<RoomSuccessionRosterPayload>; // 房主最新的已簽名冊；移出序號等於公告所載時附上
  acks?: EmbeddedSigned<RoomHostAckPayload>[]; // 選填，1..ROOM_ANNOUNCE_ACKS_MAX 份：成員對公告者或其系譜上房主的承認
  signalingEndpoint: string | null;
  gossipSignaling: boolean;
  trackId: string;
  playerCount: number;
  maxPlayers: number;
  visibility: 'public' | 'private';
  quickMatchEnabled: boolean;
  participantPasswordRequired: boolean;
  state: 'waiting' | 'preloading' | 'racing' | 'settling' | 'closed';
  clientVersion: string;
  ratingAnchorX1000: number;
  startsAt: number;
  ttl: number; // 牆鐘毫秒；ephemeral 發現層，非帳本
}>;
type RoomCloseEvent = SignedPayload<{
  type: "room-close";
  roomId: RoomId;
  reason: "race-over" | "host-left" | "host-yielded" | "room-closed" | "expired"; // host-left＝房主卸任、依名冊接手；host-yielded＝並存房主合併時讓位；room-closed＝沒有其他參賽者、房間關閉
  hostEpoch: number; // 關閉的房主世代
  exclusionSeq: number;
  yieldedTo?: { hostPeerId: PeerId; hostEpoch: number }; // 讓位對象；原因為 host-yielded 時必附，其餘原因不附
}>;
type RoomPresence = SignedPayload<{
  type: "room-presence"; // 成員租約
  roomId: RoomId;
  peerId: PeerId;
  hostPeerId: PeerId;
  hostEpoch: number; // 租約寫給的房主世代
  admissionAttempt: string; // 入房嘗試識別：16 隨機位元組的正規、不補位 base64url；每次開啟與每次敲門重新產生，定期刷新沿用
  ttl: number;
}>;
type RoomPresenceLeft = SignedPayload<{
  type: "room-presence-left";
  roomId: RoomId;
  peerId: PeerId;
  hostPeerId: PeerId;
  hostEpoch: number; // 撤銷的租約所寫給的房主世代
}>;
// 內嵌簽章：欄位同 SignedPayload，nonce 與 signature 以正規、不補位的 base64url 字串承載
type EmbeddedSigned<T> = { payload: T; timestamp: number; signer: PeerId; nonce: string; signature: string };
type RoomSuccessionRosterPayload = {
  type: "room-succession-roster";
  roomId: RoomId;
  hostPeerId: PeerId; // 簽署者，即簽署當時的房主
  hostEpoch: number;
  hostBasis?: string; // 簽署者這一次接任的憑據；世代 0 不附，世代大於 0 必附
  rosterSeq: number; // 同一次接任內遞增
  exclusionSeq: number;
  members: PeerId[]; // 參賽者進房序、含房主；1..PLAYERS_PER_RACE_MAX、不重複
};
type RoomHostAckPayload = {
  type: "room-host-ack"; // 房主承認：參賽者入房後簽署
  roomId: RoomId;
  peerId: PeerId; // 簽署者
  hostPeerId: PeerId; // 所入房間的房主
  hostEpoch: number;
  hostBasis?: string; // 該房主這一次接任的憑據；世代 0 不附，世代大於 0 必附
};
type RoomSuccessionLink = {
  predecessor: PeerId;
  predecessorEpoch: number;
  roster: EmbeddedSigned<RoomSuccessionRosterPayload>; // 前任簽署
  rank: number; // 從 1 起算：在名冊上排在前任之後第幾位（循環序）
  predecessorClose?: EmbeddedSigned<RoomCloseEvent["payload"]>; // 前任簽署、原因須為 host-left
};
type RoomSuccessionClaim = RoomSuccessionLink & {
  lineage?: RoomSuccessionLink[]; // 選填：前任之前各代的繼任，由遠到近，1..ROOM_SUCCESSION_LINEAGE_MAX 代
};
// signaling 使用 /open4wd/<chainId>/signaling/v1/<canonical-scope> 獨立動態 topic，
// offer／answer：payload = { type:'signal-v1', scope, target, message }
// ICE candidate：payload = { type:'signal-candidates-v1', scope, target, candidates }；topic 與 payload scope 必須相同
```

**接任憑據**：`hostBasis` 是房主接任所憑的前任名冊的內容摘要（名冊 payload 的 dag-cbor 編碼取 SHA-256，64 字小寫
十六進位）。它出現在繼任名冊、房主承認與房間狀態（[room-runtime.md §2](room-runtime.md#2-wire-協議room-wirets)）三處：
世代 0 不附，世代大於 0 必附。系譜逐代相連：每一代名冊的憑據等於上一代名冊的摘要。公告的憑據由繼任證明所附的名冊算出，
不另設欄位。

`signalingEndpoint` 是房主目前可用的 WSS signaling 端點候選；沒有可公告端點時為 `null`。
`gossipSignaling` 是 scoped Gossip signaling 的能力開關，不是端點位址，也不代表 WSS 已找到目標。

> 發現層僅是 GossipSub 傳輸載體；Quick Match 候選判定與動態窗口見 [matchmaking.md](matchmaking.md)。房間發現訊息的 `startsAt` / `ttl` 都是 ephemeral 牆鐘時間，**不入帳本、不參與 derive**（故可用 `Date.now()`，不受 `consensusNow` 規範約束，見 [ledger.md](ledger.md)）。

接收與發送只允許 rooms，以及由合法 canonical scope 派生的 signaling topic。
每個已解碼 payload 都先過通用成本界限（深度 `8`、
entries `512`、單一字串 UTF-8 `32,768 bytes`），再過 topic-specific schema；
signaling topic suffix 與 payload scope 不一致一律拒絕。RoomId、PeerId、signaling endpoint、
資源 ID、player count、版本資訊 bounded record（已知欄位另驗型別 ／ 長度）以及
SDP／ICE 欄位均有型別與長度界限。版本相容性的必填欄位與值域仍由 matchmaking／
versioning 權威層判定；未知 topic 或結構 schema 不符一律 fail-closed。

## 3. DHT 操作

```typescript
class TrackProviderHelper {
  // 宣告本節點 pin 了 trackId 的內容
  async announceProvide(trackId: string): Promise<void> {
    await libp2p.contentRouting.provide(CID.parse(trackId));
  }
  // 找誰有 trackId（10s timeout）
  async findProviders(
    trackId: string,
    opts: { limit: number },
  ): Promise<PeerInfo[]> {
    const providers: PeerInfo[] = [];
    for await (const p of libp2p.contentRouting.findProviders(
      CID.parse(trackId),
      { signal: AbortSignal.timeout(10_000) },
    )) {
      providers.push(p);
      if (providers.length >= opts.limit) break;
    }
    return providers;
  }
}

async function findPeer(peerId: PeerId): Promise<Multiaddr[]> {
  const info = await libp2p.peerRouting.findPeer(peerId, {
    signal: AbortSignal.timeout(10_000),
  });
  return info.multiaddrs;
}
```

## 4. GossipSub 訂閱 / 發送

```typescript
class TopicSubscriber {
  constructor(
    private libp2p: Libp2p,
    private keyManager: KeyManager,
    private knownPeers: Set<PeerId>,
  ) {}

  async subscribe<T>(
    topic: Topic,
    handler: (msg: SignedPayload<T>) => void,
  ): Promise<void> {
    assertAllowedTopic(topic); // 固定 topic 只允許 rooms
    this.libp2p.services.pubsub.subscribe(topic);
    this.libp2p.services.pubsub.addEventListener("message", async (e) => {
      if (e.detail.topic !== topic) return;
      if (e.detail.data.byteLength > 65_536) return; // dag-cbor decode 前
      try {
        const signed: SignedPayload<T> = dagCbor.decode(e.detail.data); // wire＝dag-cbor（SignedPayload 含 Uint8Array 欄位、JSON 無法無損往返；沿用專案 canonical 序列化）
        const source = normalizeSource(e.detail.from);
        if (source === null || source !== signed.signer) return; // transport source 綁 envelope
        if (!isValidTopicPayload(topic, signed.payload, signed.signer)) return;
        const verified = verifyP2PMessageAuthenticity(signed, this.knownPeers);
        if (!verified.ok) return; // signer / timestamp / nonce shape / signature
        if (nonceRegistry.has(source, signed.nonce)) return;
        if (!rateLimiter.shouldAccept(source, topic)) return; // rooms 與 signaling 各自計次
        if (!nonceRegistry.commit(source, signed.nonce, signed.timestamp))
          return;
        handler(signed);
      } catch {
        /* drop malformed */
      }
    });
  }

  async publish<T>(topic: Topic, payload: T): Promise<void> {
    assertAllowedTopic(topic);
    if (!isValidTopicPayload(topic, payload))
      throw new RangeError("invalid gossip payload");
    const signed = await signPayload(payload); // key-manager.md §9（free function，內部用 keyManager.sign）
    const encoded = dagCbor.encode(signed);
    if (encoded.byteLength > 65_536)
      throw new RangeError("gossip message exceeds byte limit");
    await this.libp2p.services.pubsub.publish(topic, encoded);
  }
}
```

## 5. Peer Scoring（信譽 / 黑名單加權）

`appSpecificScore` 接進 gossipsub scoreParams，把 derive 出的信譽 / 黑名單狀態餵給 mesh 評分：

```typescript
class AppPeerScore implements PeerScoreOverride {
  constructor(
    private reputation: ReputationStore,
    private moderation: ModerationStore,
  ) {}

  appSpecificScore(peerId: PeerId): number {
    if (this.moderation.isBlacklisted(peerId)) return -1000; // moderation.md：黑名單
    const score = getEffectiveScore(peerId, this.reputation, Date.now()); // 讀點契約（reputation.md §4：唯一讀分入口、新手下限作用於分數本身）；0–1000、init 500
    if (score >= 800) return 50; // 高信譽加分
    if (score < 300) return -50; // 低信譽扣分
    return 0;
  }
}
```

> 門檻 `>= 800 / < 300`（信譽 0–1000、init 500、`reputationToStars = floor(score/200)`，≈ 4★ / <1.5★）。`ReputationStore` / `ModerationStore` 為 DerivedState 的唯讀視圖（來源見 [reputation.md](reputation.md) / [ledger.md](ledger.md)）。

## 6. 房間發現 API

```typescript
interface RoomDiscovery {
  announceRoom(a: Omit<RoomAnnouncement["payload"], "type">): Promise<void>;
  closeRoom(
    roomId: RoomId,
    reason: RoomCloseEvent["payload"]["reason"],
  ): Promise<void>;
  subscribeRooms(handler: (rooms: RoomAnnouncement[]) => void): Subscription;
  listActiveRooms(): RoomAnnouncement[]; // 去重後即時清單
}
```

`RoomDiscoveryImpl` 以 `Map<RoomId, RoomAnnouncement>` 維護房間表：`room-announce` 寫入、
`room-close` 把項目轉為墓碑（見下方「房主世代與換房主」）。讀取函式只回傳未到期的公告與成員租約；`waitForRoom` 等候
這間房出現未到期的房主候選，回傳排在最前的候選的公告；房間組裝端每 30s 呼叫
`sweepExpired` 釋放到期項並發出成員離開事件，停止發現層時一併停止。房主公告與 joiner 租約由週期計時器每 30s
（`ROOM_REANNOUNCE_INTERVAL_MS`）重新發布，計時器每次觸發都發布一則。lease TTL 為 120s：涵蓋背景分頁進入一分鐘級 timer
throttling 後的一次漏拍與網路延遲；接收端自報 `ttl` 的生效上限 `ROOM_TTL_MAX_MS` 等於 lease TTL。
頁面回到 visible 時不等下一個 timer，立即補一張最新 snapshot；距上一次刷新未滿 30s 時這次回前景不發布。成員在頁面離開（`pagehide`）時
發布 `room-presence-left`，租約的刷新週期與 topic 訂閱保留；發布離開訊息後，到下一次刷新之前的回前景不受這 30s 限制，立即重新發布租約。刷新的發布失敗時，由之後的刷新重新發布。明示 close
解除計時器與 visibility 訂閱，等進行中的刷新結束後發布 `room-close`／`room-presence-left`；刷新的發布失敗時，這則訊息照常發布。
發布失敗而 rooms topic 沒有遠端訂閱者（依 pubsub 回報的訂閱者清單判定）時，這次發布不算失敗，已簽的紀錄照常寫入本機發現表：
開啟時的首次發布、刷新與 close 都照常完成，公告與租約由之後的刷新送達之後加入的訂閱者，`room-close`／`room-presence-left`
不經 rooms topic 送出。其他發布失敗發生在開啟時的首次發布時，開啟以錯誤結束（建房與入房的錯誤碼見
[room-runtime.md §6](room-runtime.md#6-服務編排room-servicets-roomservice)）。

發現表收到公告與成員租約時依時戳取捨：

- **公告**：時戳早於表內同一房主同一世代的公告時忽略；時戳相同或較晚時，後到的取代表內那份。
- **成員租約**：時戳早於表內同一成員寫給同一房主世代的租約時忽略；時戳相同或較晚時，後到的取代表內那份。
- **成員離開**：`room-presence-left` 移除該成員寫給訊息所指房主世代、時戳不晚於離開訊息的租約，移除的是目前項目的租約時發出離開事件；表內租約的時戳晚於離開訊息時不移除。
- **加入事件**：租約寫給目前項目、而該成員在表內沒有未到期的租約時，視為新加入並發出加入事件；表內那份已到期但還沒被
  到期清理移除時同樣視為新加入。未到期的租約換了入房嘗試識別（`admissionAttempt`）時也發出加入事件。

房間關閉後的保留紀錄記下該房主在該世代時戳最大的一則簽章關房；`hostClose(roomId, host, epoch)`
在保留期內且房主與世代相符時回傳這則關房。`hostRecords(roomId, host, epoch, members)` 回傳
該房主世代當前有效的簽章公告與指定成員未到期的簽章租約，供 host 在入房時經 room link 轉送。
收件端以 `TopicSubscriber.verifyRelayed` 檢核轉送的紀錄：topic、格式、大小上限、簽章與時戳
容許範圍，通過後走與 GossipSub 收訊相同的寫入；轉送的收訊額度由 room link 的 quota 承擔。

房間組裝端轉發發現表的加入事件給房主：Gossip 的加入事件（新租約、到期後的租約、入房嘗試識別改變）一律轉發，
signaling 名單的加入事件依已見名單去重。成員開啟 presence 時未指定房主世代的話，租約寫給發現表排在最前的房主候選
（`hostCandidates` 的第一位），沒有候選時寫給 signaling 名單的第一位、世代 0；確認房主狀態、重新入房與合併切換後改寫給
指定的房主世代
（[room-runtime.md §6.1](room-runtime.md#61-房主繼任)）。

**房主世代與換房主**：發現表每間房至多一個在位的房主項目，記載房主、世代、該世代的最大移出序號與最後一則公告的簽署
時戳；同一房號通過檢查而不在位的房主公告存為**候選**。在位項目離開時轉為墓碑，自項目到期時間與當下兩者較早者起保留
`ROOM_TOMBSTONE_RETENTION_MS`（300 s，重公告間隔的 10 倍）。寫給墓碑或候選世代的租約保存在該筆紀錄內。項目轉為墓碑時，
寫給它的每筆租約各發出一次離開事件。

公告的處理：

1. 簽署者須為公告的房主。附帶的名冊須由公告的房主簽署，房號、世代、接任憑據與移出序號與公告相符；附帶的房主承認須由
   承認者本人簽署，房號與公告相同，對象是公告者或其系譜上的房主。任一項不符時整則拒收。之後套用身分唯一（見下）。
2. 在位房主同一世代的公告為刷新。
3. 沒有繼任證明的公告，在本表沒有這間房的在位項目、候選與離開紀錄時，接受為新房間。
4. 附繼任證明的公告，依系譜與本表的房主紀錄檢查，並驗過內嵌簽章。在位房主簽署卸任、由名冊接手的公告成為在位項目；
   在位房主有效期間，與他的系譜相關的其他房主存為候選，在位項目維持；在位房主系譜上的原房主再次公告而
   沒有繼任證明時，同樣存為候選。
5. 本表沒有在位項目與離開紀錄時，附繼任證明的公告先存為候選，自第一份候選出現起一個重公告間隔（30 s）後選出在位項目。

**改認**：在位項目在房主本人簽署的卸任、讓位或關房到達、公告到期、同一身分在其他房號有較新紀錄，或名額淘汰時離開。離開後
一個重公告間隔（30 s）內，由讓位對象、系譜上有他的繼任者或他本人接續在位；期滿時從全部候選選出。候選的順序先依系譜、
名冊順位與承認紀錄決定，其次依公告簽署時戳，較新者在前；前者與 [room-runtime.md §6.1.7](room-runtime.md#617-並存房主的合併) 的合併方向使用同一套判定（`mergeOutcome`）。

**追蹤**：`trackHost` 記下本機當房主或連著的房主世代；他的公告有效且通過檢查時就是本機發現表的在位項目，離開後的租約、
關房與繼任證明在追蹤期間保留。他成為在位項目時，被換下的項目是他系譜上的前任時轉為墓碑，其餘與他的系譜相關的項目
轉為候選。

**讀取**：`listActiveRooms`、`getRoom`、`hostSummary` 與 Quick Match 的候選只取在位項目；只有候選的房間在選出在位項目之後
才列入。`hostCandidates(roomId)` 依序回傳在位項目與候選，供以房號或連結入房、確認房主狀態與合併使用；`roomKnown(roomId)`
在有在位項目或候選時為真，供建房檢查房號。

**承認紀錄**：`hostAcks(roomId)` 回傳本機手上這間房的房主承認，來源為房間連線與公告附帶。每間房至多
`ROOM_HOST_ACKS_MAX`（64）份、每位簽署者至多 `ROOM_HOST_ACKS_PER_SIGNER_MAX`（5）份。

**名額**：在位項目數達 `ROOM_DISCOVERY_ROOMS_MAX`（8,192）時，先把到期項目轉為墓碑，再把未佐證、公告簽署時戳最舊的一間
轉為墓碑，全部已佐證時新的在位項目不收。候選每間房至多 `ROOM_CANDIDATES_MAX`（64）份。墓碑總數上限 `ROOM_TOMBSTONES_MAX`
（16,384），同一房號只留最新一筆、同一房主只留最新一間的墓碑。

**房主關房**：目前項目的房主與世代等於簽署者與關房世代、時戳不早於最後一則公告時，項目轉為墓碑並記下這則關房；墓碑
的房主與世代相符、時戳不早於最後一則公告時更新墓碑，墓碑記下時戳最大的一則關房。兩種情況的移出序號都取紀錄與關房
所載兩者較大者。簽署者在同一世代的候選，公告時戳不晚於關房時移除。關房原因為 `host-yielded` 時，`yieldedTo` 指定的房主
有候選時接著成為在位項目，沒有時在他的公告到達時成為在位項目。

**成員租約名額**：每筆房主紀錄（在位項目、墓碑或候選）未經佐證、不在繼任名冊上的成員租約至多 `ROOM_PRESENCE_MAX_PEERS`（64）筆，
新租約需要名額時先移除到期的租約，之後滿額時移除其中最早收錄、沒有指定保留的一筆，移除的是目前項目的租約時發出離開事件；
全部都指定保留時新租約不收錄。`retainLeases` 由房主為自己的房主世代指定保留的對象：排隊等候撥號、或撥號進行中等候名額
重撥的節點（[room-runtime.md §6](room-runtime.md#6-服務編排room-servicets-roomservice) 的「房主撥號」）。繼任紀錄的
名冊成員與已佐證（本機已與該成員建立房間連線，或就是本機）的租約不計入。

**身分唯一**：同一身分在本表至多關聯一間房（房主公告或成員租約）。新紀錄的簽署時戳須比該身分已記錄的公告與租約
最大時戳新，同一房號時相同也接受，不同房號時戳相同時房號較小者為準；接受時移除該身分在其他房號的關聯：被取代的房主
項目轉為墓碑、候選移除，被取代的成員租約發出離開事件。離開與關房訊息記為該身分在此房號的離開紀錄，時戳不晚於它的同房號公告
與租約不被接受。

本機簽署的 rooms topic 紀錄在發布之外，同時以 signaling 的 `room-record` 訊息定向送達 signaling 房域名單上的節點：

- **收件者**：公告與關房送給名單上所有節點，名冊成員在前；租約、敲門與離開送給紀錄所寫的房主，本機是參賽者時
  也送給其他參賽者。參賽者取自本機持有的房間狀態、確認房主狀態記下的斷線前參賽者與已採用的繼任名冊三者的聯集。
  節點加入名單、參賽者變動而新增收件者，以及本機 signaling 重新接上時，補送本機最近一則紀錄。
- **送出額度**：每條 signaling 連線每 60 秒的總額度為 `ROOM_RECORD_RELAY_MAX_PER_WINDOW`（600）則，分成互不借用的
  兩份：新簽的紀錄與可用確認用 `ROOM_RECORD_PERIODIC_MAX_PER_WINDOW`（480），補送用
  `ROOM_RECORD_CATCH_UP_MAX_PER_WINDOW`（120）。額度用盡時記下未送到的收件者，計數窗期滿後以同一份額度補送最近
  一則紀錄。
- **收端**：`TopicSubscriber.admitDirect` 以 rooms topic 的同一套檢核（簽署者等於送出者、每位簽署者的額度、格式、大小、
  時戳窗、簽章與 nonce 去重）通過後寫入發現表。房間的判定一律以紀錄的簽章與到期時間為憑，signaling 名單只決定收件者。
- **先於公告到達的租約**：寫給發現表沒有紀錄的房主世代的租約暫存至多 `ROOM_PENDING_LEASE_WAIT_MS`（30 秒），只收本機
  開啟中的房間，每間房 `ROOM_PENDING_LEASES_MAX`（64）筆，每位成員保留最新一筆；該房主世代的公告寫入後依序套用。

joiner 在發現表有這間房、而且 rooms topic 有遠端訂閱者時，由 Gossip 承擔會合，入房不等候 signaling，開啟後在背景
連上 signaling 並加入房域；其他情況入房時先連上 signaling。連上 signaling 之後發現表沒有這間房時，等候房主候選出現：
signaling 名單有節點時至多 `RECORD_CHANNEL_PROBE_TIMEOUT_MS`（5 s），名單為空時至多 `HANDSHAKE_TIMEOUT_MS`（30 s）。

房主每次重新公告都從當前 Room snapshot 投影 player count、state 與 participant displayRating 中位數；不得重播建房時的靜態值。`visibility`／`quickMatchEnabled` 為明確政策，`participantPasswordRequired` 只代表 admission 保護狀態。Quick Match 只能把廣告當預篩，真正容量與政策由 host admission 原子重驗（[D-20260802-08](../decisions/D-20260802-08-Quick-Match加入既有公開房.md)）。

## 7. NAT 穿透：Circuit Relay v2

libp2p 先使用 direct／STUN。線上世代的連線數歸零時，client 保留節點與已建立的房間、比賽連線，由重撥協調器恢復：

1. 立即依序撥號到本世代選定的 bootstrap；撥完連線數為零時，再逐一對玩家當次 snapshot 明示選取的 `relay`
   候選建立 `<relay multiaddr>/p2p-circuit` reservation。
2. 這一輪沒有恢復時，等候後重複整輪：間隔由 1 秒倍增至上限 16 秒，每次取該級的一半到全額之間的亂數。
3. 接上連線時停止重撥；連線持續 16 秒（`DIRECT_LOSS_STABLE_MS`）才算恢復，這段中斷結束、退避歸零。
   未滿 16 秒又斷線時沿用同一段中斷的退避次數與回報計時。中斷期間 `AppRuntime.networkInterrupted`
   為 true，橫幅顯示正在重新連線。
4. 中斷滿 60 秒時回報一次節點無法使用；那一刻有未滿 16 秒的連線時，等這條連線斷線才回報，撐滿則不回報。
   回報後照常重撥。沒有進行中的活動時關閉線上世代、回到本機模式；房間、快速配對、
   建房、入房或比賽（含賽後結算）進行中時每 2 秒重看一次，結束後才關閉；期間恢復連線即撤銷。

裝置實體離線依 [pwa-offline.md](pwa-offline.md) 的離線流程處理。冷啟動經過 `BOOTSTRAP_DIAL_TIMEOUT_MS = 15_000`
後為零連線，且選定了任一 bootstrap 或 relay 時，同樣啟動重撥協調器；兩者都沒有選定時不做這項檢查，世代維持線上。
啟動時不預撥 relay。

```typescript
const directLoss = makeDirectLossRecovery({
  node,
  bootstrapAddrs: selectedNetworkServices.bootstrap,
  relayAddrs: selectedNetworkServices.relay,
  isCurrent: () => generation === activeGeneration,
  onInterruptedChange: setNetworkInterrupted,
  onUnavailable: reportTransportUnavailable,
});
node.addEventListener("connection:open", () => directLoss.onConnectionChange());
node.addEventListener("connection:close", () => directLoss.onConnectionChange());
// generation teardown：中止進行中的撥號並停止 transport，等這一輪結束。
```

adapter 的 `reserveRelay()` Promise 完成才代表 v2 reservation 成立；第一次由
`transportManager.listen(...)` 建立 circuit listener，後續以同一 `Listener.listen(...)`
重用；單純 dial 成功不能算 reservation 成功。同一時間最多一輪重撥在進行，每個 libp2p
generation 也只建立一個 circuit listener，第一個 relay 失敗後以同一 listener 嘗試下一個。

連線監看每 10 秒對每條連線送一次 ping，單次逾時固定為 15 秒（`CONNECTION_MONITOR_PING_TIMEOUT_MS`，同時設為最短值與最長值），逾時即關閉該連線；瀏覽器與治理簽署工具使用同一份設定。

community registry listing 只是 unauthenticated discovery 輸入，**永遠不能**自行授予 relay
能力；relay 必須來自玩家手動設定、已接受 session invite，或玩家明示選取的 registry entry。
設定頁可逐類設定 bootstrap 與 relay，listing 本身不等於選取。節點的通用
listen 清單刻意**不含**裸 `/p2p-circuit`，避免
libp2p RelayDiscovery 自動向任意 HOP-capable peer reservation。公版未部署設定保持空陣列。

行動網路嚴格 NAT 的 TURN relay fallback 見 [部署資訊.md §4.3](../部署資訊.md) · [signaling-service.md §TURN](signaling-service.md)。

## 8. Bootstrap 候選

```typescript
const bootstrapNodes = resolveBootstrapNodes({
  configured: selectedNetworkServices.bootstrap,
});
```

`selectedNetworkServices.bootstrap` 是玩家手動、已接受 session invite 與玩家明示選取的 community
registry 候選所形成的有界 snapshot。`resolveBootstrapNodes` 只做 multiaddr 驗證、去重與當次
generation 排序；不抓主 repo 文字檔、不讀內建預設、不做失敗 fallback，也不把 runtime 順序
寫回 settings／registry。空輸入保持空陣列，代表不主動撥號 bootstrap，但本機與既有 session
仍可運作。

`LEDGER_PROVIDER_FAULT_DOMAINS_RECOMMENDED = 3` 只是在玩家選取多個獨立 provider 故障域時的可用性提示，不是硬下限或
主專案營運承諾；`BOOTSTRAP_DIAL_TIMEOUT_MS = 15_000`。registry 僅列公開且通過技術檢核的
服務，沒有優先級、信任或持續可用保證。

## 9. Topic Rate Limit

每 authenticated source 每 60s 的上限分兩類各自計次：rooms topic 30 則、所有 signaling scope 合計 252 則（`TOPIC_RATE_*`、`SIGNALING_TOPIC_RATE_MAX_PER_WINDOW`，[network.md §10](../程式參數/network.md#10-networkpeer-discovery節點發現)），逾額丟棄（防 gossip flooding）。兩類各一份 counter map，硬上限 `4,096`；窗口過期時清理，滿載時淘汰最久未活動來源，不允許無界 signer churn：

```typescript
class TopicRateLimiter {
  private counters = new Map<
    PeerId,
    { count: number; windowStart: number; lastSeen: number }
  >();
  private readonly WINDOW_MS = TOPIC_RATE_WINDOW_MS; // 60_000，network.md §10
  private readonly MAX_PER_WINDOW = TOPIC_RATE_MAX_PER_WINDOW; // 30，network.md §10
  shouldAccept(peerId: PeerId, topic: Topic): boolean {
    void topic; // rooms 與 signaling 各持有一個 limiter
    const now = Date.now();
    const c = this.counters.get(peerId);
    if (!c || now - c.windowStart > this.WINDOW_MS) {
      pruneExpired();
      if (!c && this.counters.size >= 4096) evictLeastRecentlyActive();
      this.counters.set(peerId, { count: 1, windowStart: now, lastSeen: now });
      return true;
    }
    c.count++;
    c.lastSeen = now;
    return c.count <= this.MAX_PER_WINDOW;
  }
}
```

限流以 authenticated GossipSub source 計次，固定放在大小檢查之後、解碼與驗章之前，寄給其他節點的信令同樣計入；同一類別內換 topic 或 scope 共用同一份配額。Replay state 只收錄驗章通過並交給本機的訊息，採每來源 64 nonce、最多 4096 來源，容量滿時 LRU 淘汰最久未活動來源，避免 Sybil 共享容量鎖死正常節點。raw message `65,536 bytes` 上限仍在 dag-cbor decode 前執行。另有不隨 source LRU 淘汰的 **global fixed-window** raw bytes／message 與 signature verification token 上限；因此攻擊者輪換大量 PeerId 仍無法重置整體 CPU／ 記憶體預算。

signaling 額度的推導：一房至多 8 人。房間連線每通單側取 1 則描述加 4 則合併 candidate，共 5 則；對戰連線每通單側取至多 5 則描述（offer 的補送，或對重複 offer 重送的 answer，見 [signaling-service.md §1](signaling-service.md#1-角色定位)）加 4 則合併 candidate，共 9 則。上限取 7 × 9 × 4 = 252，容納同一窗內一次房主繼任（每位成員 3 通，7 × 3 × 5 = 105 則）加兩次開賽（7 × 9 × 2 = 126 則），合計 231 則；超出上限的訊息由收端丟棄。同一房其他 7 位各自用滿兩類額度時，驗章數為 7 × (252 + 30) = 1,974，在全域上限 2,048 之內。

走 GossipSub 的信令把 ICE candidate 合併送出：依「對象＋ICE ufrag」分組，組內第一筆到達後依已送則數等候 50、250、1000、2000 ms 再送，每組至多 4 則；每則至多 16 筆、candidate 字串合計至多 32 KiB，超過時分則。ufrag 取自 `usernameFragment`，缺少時讀 candidate 字串的 `ufrag` 欄位，兩者皆無時依本 session 送出描述的次數分組；送出新的描述不影響已建立的組。offer／answer 立即送出，同一對象的 candidate 在進行中的描述發布完成後才送。每個 session 至多保留 128 組，滿載時淘汰最早一組已送完且沒有待送 candidate 的；session 關閉時全部捨棄。收端對整則訊息驗章一次，逐筆依單筆格式檢查後交出。

## 10. 觀察接點（給其他模組）

```typescript
interface DiscoveryEvents {
  on(event: "peer-connect", handler: (peerId: PeerId) => void): void;
  on(event: "peer-disconnect", handler: (peerId: PeerId) => void): void;
  on(event: "room-discovered", handler: (room: RoomAnnouncement) => void): void;
  on(event: "room-closed", handler: (code: string) => void): void;
}
```

## 11. 跨模組對接

| 模組                                                            | 對接                                                   |
| --------------------------------------------------------------- | ------------------------------------------------------ |
| [key-manager.md](key-manager.md)                                | `signPayload` / `SignedPayload` 結構                   |
| [security.md](security.md)                                      | `verifyP2PMessage`（簽章 + timestamp + nonce 防重放）  |
| [matchmaking.md](matchmaking.md)                                | Quick Match 既有房候選 / 動態窗口                      |
| [reputation.md](reputation.md) · [moderation.md](moderation.md) | Peer Scoring 的信譽 / 黑名單來源（DerivedState）       |
| [signaling-service.md](signaling-service.md)                    | WebRTC 握手中介；GossipSub 為其 P2P fallback           |
| [ledger.md](ledger.md)                                          | DerivedState 唯讀視圖；發現層訊息為 ephemeral 不入帳本 |
| [部署資訊.md §5](../部署資訊.md)                                | bootstrap 常數 / 部署面                                |
