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
type RandomId = string; // 16 隨機位元組的正規、不補位 base64url
type SignerStamp = {
  incarnation: RandomId; // 簽署者序號計數的識別；同一份計數的序號嚴格遞增
  signerSeq: number; // 從 1 起算
};
type HostInstanceRef = {
  hostPeerId: PeerId;
  hostEpoch: number; // 房主世代：建房為 0，每次繼任加 1
  hostBasis?: string; // 該房主這一次接任的憑據；世代 0 不附，世代大於 0 必附
};
type ChallengeEcho = { to: PeerId; challenge: RandomId }; // 回帶：對方最近一則訊息所附的題目
type SessionMark = {
  id: RandomId; // 簽署者目前的房間工作階段
  ageMs: number; // 簽署時這個工作階段已持續的毫秒數
  seen?: { id: RandomId; leadMs?: number }; // 簽署者收到的、同一身分另一個工作階段；leadMs 為量測到的先後
};
type RoomAnnouncement = SignedPayload<
  {
    type: "room-announce";
    roomId: RoomId; // canonical lowercase UUID v4（見 matchmaking.md generateRoomId）
    exclusionSeq: number; // 房主已簽好並以房間狀態廣播的繼任名冊中最大的移出序號
    challenge: RandomId; // 房主目前的題目
    echoes?: ChallengeEcho[]; // 1..ROOM_ECHOES_MAX 筆，對象不重複、不含簽署者
    session: SessionMark;
    succession?: RoomSuccessionClaim; // 只出現在、且必出現在世代大於 0 的公告
    roster?: EmbeddedSigned<RoomSuccessionRosterPayload>; // 房主最新的已簽名冊；移出序號等於公告所載時附上
    acks?: EmbeddedSigned<RoomHostAckPayload>[]; // 選填，1..ROOM_ANNOUNCE_ACKS_MAX 份：成員對公告者或其系譜上房主的承認
    signalingEndpoint: string | null;
    gossipSignaling: boolean;
    clientVersion: string;
    trackId: string;
    playerCount: number;
    maxPlayers: number;
    visibility: "public" | "private";
    quickMatchEnabled: boolean;
    participantPasswordRequired: boolean;
    state: "waiting" | "preloading" | "racing" | "settling" | "closed";
    ratingAnchorX1000: number;
    ttl: number; // 毫秒，1..ROOM_TTL_MAX_MS；由收訊端自收到起算
  } & SignerStamp &
    HostInstanceRef
>;
type RoomCloseEvent = SignedPayload<
  {
    type: "room-close";
    roomId: RoomId;
    reason: "race-over" | "host-left" | "host-yielded" | "room-closed" | "expired"; // host-left＝房主卸任、依名冊接手；host-yielded＝並存房主合併時讓位；room-closed＝沒有其他參賽者、房間關閉
    hostEpoch: number; // 關閉的這一次接任；房主為簽署者
    hostBasis?: string;
    exclusionSeq: number;
    yieldedTo?: HostInstanceRef; // 讓位對象；原因為 host-yielded 時必附，其餘原因不附
  } & SignerStamp
>;
type RoomPresence = SignedPayload<
  {
    type: "room-presence";
    purpose: "member" | "knock"; // member＝成員租約；knock＝敲門
    roomId: RoomId;
    peerId: PeerId;
    admissionAttempt: RandomId; // 入房嘗試識別
    challenge: RandomId; // 簽署者的題目；敲門時為這次敲門專用
    echoes?: ChallengeEcho[]; // 敲門必附對房主的回帶
    session: SessionMark;
    ttl: number; // 成員租約為 ROOM_PRESENCE_LEASE_TTL_MS，敲門為 KNOCK_CHALLENGE_VALID_MS
  } & SignerStamp &
    HostInstanceRef // 寫給的房主這一次接任
>;
type RoomPresenceLeft = SignedPayload<
  {
    type: "room-presence-left";
    roomId: RoomId;
    peerId: PeerId;
    sessionId: RandomId; // 只撤回這個工作階段的租約與敲門
  } & SignerStamp &
    HostInstanceRef // 撤回的租約與敲門所寫給的這一次接任
>;
// 內嵌簽章：欄位同 SignedPayload，nonce 與 signature 以正規、不補位的 base64url 字串承載
type EmbeddedSigned<T> = { payload: T; timestamp: number; signer: PeerId; nonce: string; signature: string };
type RoomSuccessionRosterPayload = HostInstanceRef & {
  type: "room-succession-roster"; // hostPeerId 為簽署者，即簽署當時的房主
  roomId: RoomId;
  rosterSeq: number; // 同一次接任內遞增
  exclusionSeq: number;
  members: { peerId: PeerId; joinSeq: number }[]; // 參賽者進房序、含房主；1..PLAYERS_PER_RACE_MAX、不重複；joinSeq 為各自的入房序號
};
type RoomHostAckPayload = HostInstanceRef & {
  type: "room-host-ack"; // 房主承認：參賽者入房後簽署；房主欄位為所入房間的這一次接任
  roomId: RoomId;
  peerId: PeerId; // 簽署者
  joinSeq: number; // 這次入房請求的入房序號
  seenAck?: string; // 簽署當時看過的、該房主在同房號簽過的承認中入房序號最大一份的摘要
};
type RoomSuccessionLink = {
  predecessor: PeerId;
  predecessorEpoch: number;
  roster: EmbeddedSigned<RoomSuccessionRosterPayload>; // 前任簽署
  rank: number; // 從 1 起算：在名冊上排在前任之後第幾位（循環序）
  takeoverId: RandomId; // 繼任者為這一次接任產生的隨機識別
  predecessorClose?: EmbeddedSigned<RoomCloseEvent["payload"]>; // 前任簽署、原因須為 host-left
};
type RoomSuccessionClaim = RoomSuccessionLink & {
  lineage?: RoomSuccessionLink[]; // 選填：前任之前各代的繼任，由遠到近，1..ROOM_SUCCESSION_LINEAGE_MAX 代
};
// signaling 使用 /open4wd/<chainId>/signaling/v1/<canonical-scope> 獨立動態 topic，
// offer／answer：payload = { type:'signal-v1', scope, target, message }
// ICE candidate：payload = { type:'signal-candidates-v1', scope, target, candidates }；topic 與 payload scope 必須相同
```

**房主的一次接任**：由房號、`hostPeerId`、`hostEpoch` 與 `hostBasis` 指定。世代 0 不附 `hostBasis`，世代大於 0 必附。

**接任憑據**：`hostBasis` 是 `{ domain: "open4wd-room-takeover", version: 1, roomId, successor, hostEpoch, rosterDigest, rank, takeoverId }`
的內容摘要（dag-cbor 編碼取 SHA-256，64 字小寫十六進位）。`successor` 是接任者，`rosterDigest` 是前任名冊 payload 的內容
摘要，`rank` 與 `takeoverId` 同繼任證明所載。憑據出現在公告、成員租約、敲門、離開、關房、繼任名冊、房主承認與房間狀態
（[room-runtime.md §2](room-runtime.md#2-wire-協議room-wirets)）。系譜逐代相連：每一代名冊所載的憑據等於以上一代繼任證明
算出的憑據，公告所載的憑據等於以最後一代算出的憑據。

**簽署者序號**：同一身分的 rooms topic 訊息、入房序號（`joinSeq`）與聊天序號共用一份嚴格遞增的計數，識別為 `incarnation`。
序號一段一段向本機持久儲存預留，每段 `SIGNER_SEQUENCE_RANGE_SIZE`（256）個，寫入完成後才使用；同一裝置的各分頁取得的範圍
互不重疊。儲存中沒有紀錄時產生另一個 `incarnation`。

**題目與回帶**：每則公告、成員租約與敲門附簽署者的題目，並回帶手上他人的題目。收訊端收到附有本機有效題目回帶的訊息時，
確認這則訊息在該題目發出之後簽署。公告與租約所附的題目每 30 秒（`ROOM_REANNOUNCE_INTERVAL_MS`）換新，自發出起 150 秒內
有效；每次敲門使用專用的題目，有效 `KNOCK_CHALLENGE_VALID_MS`（40 秒），只回帶房主的題目。一則訊息至多回帶 `ROOM_ECHOES_MAX`（16）筆，每個
身分一筆：公告先回帶房內成員，再回帶同房號的其他房主；成員租約先回帶房主，再回帶其他成員；其餘名額給最久沒有回帶的身分。

**房間工作階段**：`session` 以本機單調時鐘計算已持續的時間，不同裝置之間的先後由回帶量測，見
[room-runtime.md §6.1.8](room-runtime.md#618-同一身分在另一處使用)。敲門的 `session` 供量測與房主撥號判定。

`signalingEndpoint` 是房主目前可用的 WSS signaling 端點候選；沒有可公告端點時為 `null`。
`gossipSignaling` 是 scoped Gossip signaling 的能力開關，不是端點位址，也不代表 WSS 已找到目標。

> 發現層僅是 GossipSub 傳輸載體；Quick Match 候選判定與動態窗口見 [matchmaking.md](matchmaking.md)。房間發現訊息的 `ttl` 是 ephemeral 的相對時間，由收訊端以本機單調時鐘自收到起計算，**不入帳本、不參與 derive**（不受 `consensusNow` 規範約束，見 [ledger.md](ledger.md)）。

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
  subscribe<T>(
    topic: string,
    handler: (message: SignedPayload<T>) => void,
    options?: { acceptsBeforeVerification?: (payload: T) => boolean },
  ): () => void;

  private readonly handleEvent = (event: { detail: PubSubMessageDetail }): void => {
    const { topic, data, from } = event.detail;
    if (!topics.isAllowed(topic) || !hasHandlers(topic)) return;
    if (data.byteLength > GOSSIP_MESSAGE_MAX_BYTES) return; // 65_536，解碼前
    const source = normalizeSource(from);
    if (source === null) return;
    if (!rateLimiter.shouldAccept(source, topic)) return; // rooms 與 signaling 各自計次
    if (!admission.admitRaw(data.byteLength)) return; // 全域原始額度
    const signed = decodeRecord(data); // wire＝dag-cbor（SignedPayload 含 Uint8Array 欄位）
    if (signed === null || !topics.isValidPayload(topic, signed.payload)) return;
    if (appPeerIdFromLibp2pPeerId(source) !== signed.signer) return; // transport source 綁 envelope
    const accepted = handlersAccepting(topic, signed.payload); // 驗章前判定
    if (accepted.length === 0) return;
    if (!admission.admitVerification()) return; // 全域驗章額度
    if (!verifyP2PMessageSignature(signed, trustedPeers).ok) return;
    if (!nonceRegistry.admit(source, signed.nonce)) return;
    for (const { handler } of accepted) handler(signed);
  };

  async publishSigned<T>(topic: string, payload: T): Promise<SignedPayload<T>> {
    if (!topics.isAllowed(topic) || !topics.isValidPayload(topic, payload))
      throw new RangeError("invalid gossip payload");
    const signed = await signer.signPayload(payload); // key-manager.md §9
    const encoded = dagCbor.encode(signed);
    if (encoded.byteLength > GOSSIP_MESSAGE_MAX_BYTES)
      throw new RangeError("gossip message exceeds byte limit");
    await pubsub.publish(topic, encoded); // 沒有遠端訂閱者而失敗時拋出 NoTopicSubscribersError，附已簽的訊息
    return signed;
  }
}
```

rooms 與 signaling topic 的收訊驗章只看簽章，不比較訊息時戳與本機時鐘；訊息的先後由簽署者序號與題目回帶判定
（[§6](#6-房間發現-api)）。每來源額度與全域額度的窗口以本機單調時鐘計；nonce 自收到起保留 150 秒，每個來源至多
`GOSSIP_NONCES_PER_SOURCE_MAX`（64）筆。

另有兩個入口套用同一套檢核：`verifyRelayed` 用於房間連線轉送的紀錄，檢查 topic、格式、大小與簽章，不計入額度也不收錄
nonce；`admitDirect` 用於經 signaling 直送的 rooms topic 紀錄，簽署者須等於送出者，依序套用每位簽署者的 rooms topic 額度、
`verifyRelayed` 的檢核與 nonce 收錄。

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
class RoomTable {
  receive(signed: SignedPayload<RoomTopicPayload>, source?: "local" | "gossip" | "host"): Receipt;
  open(roomId: RoomId, instance: HostInstance | null): Unsubscribe; // 本機開啟的房間與所在的這一次接任
  rooms(): HostView[]; // 房間清單，每間房一筆
  hosts(roomId: RoomId): HostView[]; // 可以嘗試加入的房主，在位者在前
  incumbent(roomId: RoomId): HostView | null;
  closeOf(roomId: RoomId, instance: HostInstance): SignedPayload<RoomClosePayload> | null;
  expectedSuccessor(roster: RoomSuccessionRosterPayload): PeerId | null;
  evidence(roomId: RoomId): { acks: SignedAck[]; closes: SignedClose[] };
}
class RoomDirectory {
  readonly table: RoomTable;
  onPeerJoined(roomId: RoomId, handler: (peerId: PeerId) => void): Unsubscribe;
  onPeerLeft(roomId: RoomId, handler: (peerId: PeerId) => void): Unsubscribe;
  onIdentityConflict(handler: () => void, seat: () => RoomSeat | null): Unsubscribe;
  waitForHost(roomId: RoomId, timeoutMs: number): Promise<HostView | null>;
  publicRoomOf(peerId: PeerId): HostView | null;
}
```

以上在 `src/room-runtime/room-protocol/`。`RoomTable`（房間發現表）是房間發現的單一資料來源；`RoomDirectory`（房間名錄）
持有它，發出成員進出、房主出現與身分使用中的通知，每 30 秒清理到期的紀錄；`RoomPublisher` 為本機身分的訊息逐則取序號、
簽署、送出並寫入本機的發現表；`GossipRoomPresence` 是一個房間的在線狀態。

**發布時機**：房主公告、成員租約與敲門由週期計時器每 30 秒（`ROOM_REANNOUNCE_INTERVAL_MS`）發布一則，計時器每次觸發
都發布。公告與成員租約的有效時間為 120 秒，涵蓋背景分頁進入一分鐘級 timer throttling 後的一次漏拍與網路延遲。頁面回到
visible 時立即發布一則最新內容；距上一次刷新未滿 30 秒時這次回前景不發布。成員在頁面離開（`pagehide`）時發布
`room-presence-left`，刷新週期與 topic 訂閱保留；之後到下一次刷新之前回到前景時立即刷新。刷新的發布失敗時，由之後的刷新
重新發布。明示 close 解除計時器與 visibility 訂閱，等進行中的發布結束後發布 `room-close`／`room-presence-left`。

**敲門與成員租約**：在線狀態開啟時，本機未入房者對房主敲門，手上沒有這位房主的題目時等到他的下一則公告再敲；房主收下
入房請求後，在線狀態立即發布一則成員租約，之後定期刷新租約。沿用已收下的座位（重新入房、合併切換）時，開啟即發布成員
租約。`admissionAttempt` 在開啟與每一次新的入房嘗試時產生，定期刷新、重敲與入房後的成員租約沿用。

rooms topic 沒有遠端訂閱者（依 pubsub 回報的訂閱者清單判定）時，發布算成功，已簽的紀錄照常寫入本機發現表：開啟時的首次
發布、刷新與 close 都照常完成，公告與租約由之後的刷新送達之後加入的訂閱者，`room-close`／`room-presence-left` 不經 rooms
topic 送出。其他發布失敗發生在開啟時的首次發布時，開啟以錯誤結束（建房與入房的錯誤碼見
[room-runtime.md §6](room-runtime.md#6-服務編排room-servicets-roomservice)）。

**先後與期限**：發現表以簽署者序號判定先後，以本機單調時鐘計期限，兩者都不看訊息時戳。

- 公告、成員租約與離開共用每位簽署者的一份序號紀錄，敲門另有一份。`incarnation` 相同時，序號大於已收過的最大序號才收。
- `incarnation` 與採用中的不同時，附有本機有效題目回帶的訊息使它成為採用中的計數，被取代的計數保留
  `RETIRED_INCARNATIONS_MAX`（4）份。沒有回帶時：這位簽署者在本機有未到期的公告或租約，或這個計數已被取代，訊息不收，
  本機記下它所附的題目供回帶與敲門使用；其餘情形收下，列為未確認。
- 公告與成員租約自收到起有效 `ttl` 毫秒，`ttl` 上限為 `ROOM_TTL_MAX_MS`（120 秒）。
- 一份紀錄在 150 秒內有下列任一項依據時為**已確認**：附有本機有效題目的回帶、本機與簽署者之間有開著的房間連線、本機所在
  房間的房主轉交這份租約，或由本機分頁自己發布。
- 每位簽署者至多一則公告與一份成員租約，兩者在同一間房；收下另一房號的一則時，移除他在前一間房的紀錄。
- 本機身分在別處簽署的訊息，除關房外不寫入發現表。

**公告**：簽署者須為公告的房主。繼任證明須逐代相符，附帶的名冊由公告者簽署、屬於這一次接任、移出序號與公告相同，附帶的
房主承認由承認者本人簽署、房號相同、對象是公告者或其系譜上的房主，全部內嵌簽章有效；任一項不符時整則拒收。這一次接任已
有關房紀錄時公告不收。

**成員租約**：本機沒有這間房的資料時只記序號。房主與成員為同一身分的租約不處理。

**敲門**：對象是本機，而且附有本機有效題目的回帶時才收。敲門的序號不影響公告與租約。

**離開**：移除簽署者同一個工作階段寫給同一次接任的成員租約，並撤回該工作階段對同一次接任、序號較小的敲門；同一身分另一個
工作階段的租約與敲門不變。

**關房**：對一次接任永久有效，不看簽署者序號；這一次接任的公告隨之移除。每次接任的最大移出序號與關房紀錄自最近一次更新起
保留 `ROOM_TOMBSTONE_RETENTION_MS`（300 秒），本機開啟中的房間保留到房間關閉，總數上限 `ROOM_TOMBSTONES_MAX`（16,384）。

**在位房主與候選**：發現表每間房至多一位**在位房主**，其餘未到期、沒有關房的公告者為**候選**。公告的系譜中有名冊的移出
序號小於本機所知時，不列為候選。候選符合下列全部條件時可以接手：

1. 系譜上各代名冊的移出序號不小於本機所知。
2. 系譜上的前任都沒有未到期的公告；前任的公告未確認而候選已確認時，視同到期。
3. 各代名冊上排在接任者前面的成員（本機除外）都沒有寫給該前任、已確認而且未到期的成員租約。

在位房主依序決定：

1. 本機所在的這一次接任有公告而且可以接手時，他就是在位房主。
2. 在位房主的公告有效時留任；他未確認，而有已確認、可以接手的接續者時，由順序最前的接續者取代。
3. 在位房主的公告到期、關房或移除後的 30 秒內，由可以接手的接續者接任；接續者是離開者本人、他讓位的對象，或系譜上有他的
   繼任者。滿 30 秒後，其他世代大於 0 而且可以接手的候選也能接任；離開者的紀錄保留 300 秒，期滿後由全部可以接手的候選依序選出。
4. 第一次收到這間房的公告時，全部為世代 0 的公告者就立即選出在位房主；有附繼任證明者時，滿 30 秒再選出。

**候選的順序**：已確認的在前；其次以本機手上的系譜、承認與關房估計合併方向（`estimatedOutcome`，與
[room-runtime.md §6.1.7](room-runtime.md#617-並存房主的合併) 的 `mergeOutcome` 使用同一套分歧點判定），沒有輸給其他候選的
在前；最後依接任憑據的字典序，世代 0 以房主身分比較。

**讀取**：`hosts(roomId)` 回傳在位房主與依序排列的候選，供以房號或連結入房、確認房主狀態、合併與建房檢查房號使用；有在位
房主時，同一個分歧起點的候選只列一位，與在位房主沒有關係的房主列在最後。`rooms()` 每間房列一筆：在位房主，沒有在位房主時
列順序最前的候選；清單的順序為已確認的在前，其次最近收到的在前，最後依房號。房間清單與 Quick Match 使用 `rooms()`。

**承認紀錄**：房間連線取得、房主轉交與本機簽署的房主承認保存到房間關閉，份數不設上限。公告附帶的房主承認另外保存，每間房
至多 `ROOM_HOST_ACKS_MAX`（64）份、每位簽署者至多 `ROOM_HOST_ACKS_PER_SIGNER_MAX`（5）份。

**名額**：有在位房主的房間至多 `ROOM_DISCOVERY_ROOMS_MAX`（8,192）間，全部房間的候選合計使用同一個數字為上限，每間房的候選
至多 `ROOM_CANDIDATES_MAX`（64）份。每間房不在本方名冊上的成員租約至多 `ROOM_PRESENCE_MAX_PEERS`（64）份；本方名冊是本方
房主線上各代名冊與最近一份名冊的成員以及歷任房主。簽署者序號紀錄超過 `ROOM_IDENTITY_MARKS_MAX`（4,096）份時，移除沒有
未到期紀錄、最久沒有收下訊息的簽署者。超過公告或租約的名額時先移除未確認的，其次最早收到的，最後為身分或房號字典序
較大的；本機開啟中的房間不受房間數與候選合計兩項上限影響。`retainLeases` 由房主指定保留的對象：排隊等候撥號，或撥號進行中
等候名額重撥的節點（[room-runtime.md §6](room-runtime.md#6-服務編排room-servicets-roomservice) 的「房主撥號」）；超過名額的
租約全部指定保留時，移除剛收下的一份。

**成員進出通知**：寫給在位房主的成員租約是新的、到期之後再次收到，或換了入房嘗試識別時，發出成員出現；在位房主更換時，寫給
新在位房主的租約同樣發出。寫給本機的敲門也發出成員出現；同一次入房嘗試的敲門與成員租約合計只通知一次。成員租約到期、撤回，
或在位房主離開時，發出成員離開；只敲過門的身分在敲門到期或撤回時發出成員離開。signaling 名單的加入事件依已見名單去重後
另行轉交房間。

**房主轉交的紀錄**：`recordsOf(roomId, instance, members)` 回傳該次接任有效的簽章公告與指定成員未到期的簽章租約，供房主在入房
時經房間連線轉送；收件端以 `TopicSubscriber.verifyRelayed` 檢核後寫入發現表，收訊額度由房間連線的 quota 承擔。

本機簽署的 rooms topic 紀錄在發布之外，同時以 signaling 的 `room-record` 訊息定向送達 signaling 房域名單上的節點：

- **收件者**：公告與關房送給名單上所有節點，名冊成員在前；租約、敲門與離開送給紀錄所寫的房主，本機是參賽者時
  也送給其他參賽者。參賽者取自本機持有的房間狀態、確認房主狀態記下的斷線前參賽者與已採用的繼任名冊三者的聯集。
  節點加入名單、參賽者變動而新增收件者，以及本機 signaling 重新接上時，補送本機最近一則紀錄。
- **送出額度**：每條 signaling 連線每 60 秒的總額度為 `ROOM_RECORD_RELAY_MAX_PER_WINDOW`（600）則，分成互不借用的
  兩份：新簽的紀錄與可用確認用 `ROOM_RECORD_PERIODIC_MAX_PER_WINDOW`（480），補送用
  `ROOM_RECORD_CATCH_UP_MAX_PER_WINDOW`（120）。額度用盡時記下未送到的收件者，計數窗期滿後以同一份額度補送最近
  一則紀錄。
- **收端**：`TopicSubscriber.admitDirect` 檢核通過後寫入發現表。房間的判定一律以紀錄的簽章、序號、題目回帶與本機計算的期限
  為憑，signaling 名單只決定收件者。

joiner 在發現表有這間房、而且 rooms topic 有遠端訂閱者時，由 Gossip 承擔會合，入房不等候 signaling，開啟後在背景
連上 signaling 並加入房域；其他情況入房時先連上 signaling。連上 signaling 之後發現表沒有這間房時，等候房主或候選出現，至多
`HANDSHAKE_TIMEOUT_MS`（30 秒），期間收下的 `room-record` 照常寫入發現表。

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
    const now = monotonicNow();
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

signaling 額度的推導：一房至多 8 人。房間連線每通單側取至多 2 則描述（`ROOM_LINK_OFFER_SEND_MAX`；受話端的 answer 則數不超過收到的 offer 則數）加 4 則合併 candidate，共 6 則；對戰連線每通單側取至多 5 則描述（offer 的補送，或對重複 offer 重送的 answer，見 [signaling-service.md §1](signaling-service.md#1-角色定位)）加 4 則合併 candidate，共 9 則。上限取 7 × 9 × 4 = 252，容納同一窗內一次房主繼任（每位成員 3 通，7 × 3 × 6 = 126 則）加兩次開賽（7 × 9 × 2 = 126 則），合計 252 則，等於上限；超出上限的訊息由收端丟棄。同一房其他 7 位各自用滿兩類額度時，驗章數為 7 × (252 + 30) = 1,974，在全域上限 2,048 之內。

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
| [security.md](security.md)                                      | `verifyP2PMessageSignature`（簽章檢核）  |
| [matchmaking.md](matchmaking.md)                                | Quick Match 既有房候選 / 動態窗口                      |
| [reputation.md](reputation.md) · [moderation.md](moderation.md) | Peer Scoring 的信譽 / 黑名單來源（DerivedState）       |
| [signaling-service.md](signaling-service.md)                    | WebRTC 握手中介；GossipSub 為其 P2P fallback           |
| [ledger.md](ledger.md)                                          | DerivedState 唯讀視圖；發現層訊息為 ephemeral 不入帳本 |
| [部署資訊.md §5](../部署資訊.md)                                | bootstrap 常數 / 部署面                                |
