---
type: impl
domain: ["比賽房間"]
summary: 等待房 star 拓撲／可驗 ReadySet／倒數繼任／開賽編排
authority: decisions/D-20260814-23-Ready提交驗證與倒數.md
slug: null
---
# room-runtime（等待房 star 拓撲 / 開賽編排 / quickMatch 接線）

> **本檔角色**：等待房的**傳輸與編排實作層** —— 成員 ↔ 房主的 star 拓撲 WebRTC link、房主權威 Room 狀態與中繼、presence 探索、房主繼任、可驗證 ReadySet、LockedStartPackage 與自動倒數／開賽 handoff、Quick Match 房間 discovery 接線。對應 `src/room-runtime/`。
> 配對演算法、房間 domain（`Room`／`MatchConfig`／loadout 驗證 ／matchId 契約）見 [matchmaking.md](matchmaking.md)；配對流程見 [配對.md](../流程/配對.md)；賽內 mesh（開賽後全連接同步）見 [network-sync.md](network-sync.md)；WebRTC 握手 glue 見 [signaling-service.md](signaling-service.md)。

## 1. 拓撲：等待房 star vs 賽內 mesh

兩層傳輸分工，**壽命與形狀皆不同**：

| | 等待房（room-runtime） | 賽內（network-sync `RaceMesh`） |
|---|---|---|
| 形狀 | **star**：每成員一條 link 連房主、房主權威＋中繼 | **full mesh**：固定名單全連接 |
| 成員變動 | 動態（進出、繼任）| 固定（開賽名單定、all-or-nothing） |
| 成形時機 | 進房即建 | 開賽確認後於 session start 全新建 |
| 權威 | 房主持 `Room` 真相 | 無中心（rollback netcode 共識） |

等待房不共用賽內 mesh：`RaceMesh` 是固定名單、進出成員會破壞其 all-or-nothing 語意；且等待房需要房主權威中繼（聊天 ／ready／ 狀態機）。開賽確認後賽內 mesh **重新**於 session start 建（見 [network-sync.md](network-sync.md)），與等待房 link 各自獨立——對應 [比賽進行.md](../流程/比賽進行.md) 「mesh 於開賽確認後成形」的流程序。

**〔ROOM-R-017〕** 連線健康共用 `(peerId, plane, generation, status)` 形，但資格按平面隔離：本模組只寫 `room-control`，重綁 link 即遞增 generation，舊 callback 不得覆寫新 link。room-control 失效只進等待房離場／房主繼任，不得直接把同 PeerId 標成 race forfeit 或結束 spectator-stream；race 與觀戰分別由各自模組裁定（[D-20260802-03](../decisions/D-20260802-03-三平面連線與分割安全定稿.md)）。

## 2. wire 協議（`room-wire.ts`）

star link 上的訊息以 dag-cbor 編碼；**連線歸屬認證**（link 綁 handshake 身分、逐包不簽章），聊天例外 ＝ 訊息自帶 `SignedPayload`（跨中繼可驗、仲裁證據）。房主廣播的 `room-state` 不含 invitation、OPAQUE server state 或 session key，並帶 `spectators` 已 admission PeerId 名冊，供非 host participant source 驗證 failover stream 撥入。

```typescript
type RoomWire =
  | { kind: 'join-request'; role: 'participant'; nicknameSnapshot: string; ratingX1000: number; session?: SessionAge;
      raceMessageLoadout: SignedPayload<RaceMessageLoadoutReference>; joinSeq: number; staged?: StagedJoin } // joinSeq＝本人這次入房的序號；staged＝這次入房是合併的預接
  | { kind: 'join-request'; role: 'spectator'; nicknameSnapshot: string; ratingX1000: number; session?: SessionAge }
  | { kind: 'join-opaque-context'; protocolVersion: 1; role; policyEpoch; serverNonce }
  | { kind: 'join-opaque-start'; protocolVersion: 1; role; policyEpoch; clientNonce; startLoginRequest }
  | { kind: 'join-opaque-response'; protocolVersion: 1; role; policyEpoch; loginResponse }
  | { kind: 'join-opaque-finish'; protocolVersion: 1; role; policyEpoch; finishLoginRequest; clientConfirmation }
  | { kind: 'join-opaque-confirm'; protocolVersion: 1; role; policyEpoch; serverConfirmation; participantSuccession? }
  | { kind: 'join-verdict'; ok: true; state: RoomStateWire }
  | { kind: 'join-verdict'; ok: false; reason: 'join-rejected' | 'removed' | 'identity-in-use' | SpectatorJoinRejection } // host→joiner；removed＝本房主任期內曾被移出；identity-in-use＝同一身分較晚開始的工作階段持有座位
  | { kind: 'join-verdict'; ok: false; reason: 'stale-join-seq'; ownAck: SignedPayload<RoomHostAckPayload> } // host→participant：入房序號不夠大，附請求者本人簽過的承認；連線保持開啟
  | { kind: 'host-lineage'; index: number; last: number; links: RoomSuccessionLink[] }      // host→participant（分則）：房主由遠到近的完整系譜；世代 0 為一則空的
  | { kind: 'join-staged'; mergeId: string; state: RoomStateWire }                          // 勝方→預接者：預接完成；state 的名單不含預接者
  | { kind: 'room-exit'; reason: 'removed' | 'start-cancelled' | 'spectator-evicted' }       // host→收件者，關閉連線前送出
  | { kind: 'room-exit'; reason: 'identity-in-use'; sessionId: string }                     // host→同一身分較早開始的一處；sessionId＝取得座位的工作階段
  | { kind: 'room-exit'; reason: 'host-leaving'; hostClose: EmbeddedSigned<RoomClosePayload>; nextAnnouncement?: SignedPayload<RoomAnnouncePayload> } // host→成員與觀戰者
  | { kind: 'host-records'; announcement: SignedPayload<RoomAnnouncePayload>; leases: SignedPayload<RoomPresencePayload>[] } // host→participant（分則；每次入房 1 則；leases 少於 8 筆）
  | { kind: 'host-ack'; ack: SignedPayload<RoomHostAckPayload> }                            // participant→host：入房成功後簽署的房主承認
  | { kind: 'host-acks'; index: number; last: number; acks: SignedPayload<RoomHostAckPayload>[] } // host→participant（分則）：每則 1..64 份
  | { kind: 'page'; seq: number; content: PagedWire }                                       // 一則分則內容；PagedWire＝host-lineage、host-records、host-acks
  | { kind: 'page-received'; seq: number }                                                  // 回覆收到第 seq 則
  | { kind: 'rival-announcement'; announcement: SignedPayload<RoomAnnouncePayload> }        // participant→host：同房號另一位房主的公告
  | { kind: 'merge-offer'; mergeId: string; announcement: SignedPayload<RoomAnnouncePayload> } // 輸方→participants：請預接勝方，附勝方公告
  | { kind: 'merge-ready'; mergeId: string }                                                // participant→輸方：預接完成
  | { kind: 'merge-failed'; mergeId: string; reason: MergeFailedReason }                    // participant→輸方：預接失敗
  | { kind: 'merge-cancel'; mergeId: string }                                               // 輸方→participants：取消，放下預接
  | { kind: 'merge-participants'; mergeId: string; participants: PeerId[] }                 // 輸方→勝方：輸方參賽者的最新名單
  | { kind: 'merge-commit'; mergeId: string; participants: PeerId[] }                       // 輸方→勝方：請一次收下名單上的全員
  | { kind: 'merge-abort'; mergeId: string; reason: MergeAbortReason; announcement?: SignedPayload<RoomAnnouncePayload> } // 勝方→預接者：不收或中止
  | { kind: 'room-state'; state: RoomStateWire }                                            // host 廣播（任何變化）
  | { kind: 'ready-declaration'; signed: SignedPayload<ReadyDeclarationPayload> }            // participant→host
  | { kind: 'cancel-ready' }                                                                 // participant→host
  | { kind: 'ready-rejected'; reason: ReadyRejectionReason; declarationDigest: string }      // host→該聲明者
  | { kind: 'ready-set-request'; context: ReadySetContext; declarations }                    // host→participants
  | { kind: 'ready-set-ack'; signed: SignedPayload<ReadySetAcknowledgementPayload> }          // participant→host
  | { kind: 'locked-start-package'; lockedStartPackage: LockedStartPackage }                 // host→participants
  | { kind: 'chat'; signed: SignedPayload<ChatMessage> }                                    // 雙向（簽章自證、中繼原文）
  | { kind: 'grid-commit-request'; context: GridLockedContext }
  | { kind: 'grid-commit'; signed: SignedPayload<GridCommitmentPayload> }
  | { kind: 'grid-commitments-locked'; contextDigest; commitments }
  | { kind: 'grid-reveal'; signed: SignedPayload<GridRevealPayload> }
  | { kind: 'grid-ceremony-cancel'; contextDigest; reason; missingPeers }
  | { kind: 'match-start'; matchId; startedAt; state; lockedStartPackage; preStartDisconnects } // state 不含 lockedStartPackage
  | { kind: 'ping'; nonce: number } | { kind: 'pong'; nonce: number }                       // host 量 RTT
  | { kind: 'leave' };                                                                      // member→host（斷線同義）
// MergeFailedReason 與 MergeAbortReason 的值定義在 room-wire.ts

interface SessionAge { id: string; ageMs: number } // 房間工作階段的識別（同 StagedJoin.mergeId 的格式）與送出時已持續的毫秒數
interface StagedJoin {
  mergeId: string;                               // 合併嘗試識別：16 隨機位元組的正規、不補位 base64url
  from: HostInstanceRef;                         // 輸方房主的這一次接任（peer-discovery.md §2）
  group?: { participants: PeerId[]; announcement: SignedPayload<RoomAnnouncePayload> }; // 只由輸方房主附上：房內全部參賽者與輸方公告
}
interface RoomStateWire {
  room: Room;
  members: RoomMemberWire[];                     // members 序＝進房序、host 恆首位
  seriesIndex: number;                           // 目前的場次序號，必填；非負安全整數
  spectators: PeerId[];                          // 已通過 room-control admission
  spectatorSources: SpectatorSourceAssignment[]; // 與 spectators 一對一的 host 權威配置
  readyState: { phase: 'collecting'|'verifying'|'countdown'; ... };
  raceMessageLoadouts: SignedPayload<RaceMessageLoadoutReference>[]; // 每位參賽者入房時簽署的賽中訊息配置
  lockedStartPackage?: LockedStartPackage;
  successionRoster?: SignedPayload<RoomSuccessionRosterPayload>; // 只送給 participant；名單與 room.members 相同
  hostBasis?: string;                            // 房主這一次接任的憑據；世代 0 省略
}
interface RoomMemberWire { peerId; nicknameSnapshot; ratingX1000; pingMs: number|null; transport; membershipEpoch; ready; colliderPieces: number|null }
```

`room.vehicleColliderPieceMax` 必須是 `null` 或 `ROOM_VEHICLE_COLLIDER_PIECE_MAX_OPTIONS` 其中一個值，成員的
`colliderPieces` 必須是 `null` 或非負整數；不符即在 decode 邊界拒收。`colliderPieces` 的填寫時機與用途見
[§4](#4-房主權威host-roomts-hostroom)。

`seriesIndex` 由房主決定：開房為 0，每場賽終加 1，繼任的房主沿用最後收到的值；缺欄、負數或不是安全整數即在 decode
邊界拒收。Ready 設定與起跑格 context 的 `seriesId` 是「房號:`seriesIndex`」，成員以手上房間狀態的值計算，入房、回房、
接回與換房主之後都以房主送來的值為準。這個值因此經 `configDigest` 進入每位參賽者簽署的 `ReadyDeclaration`，經
`contextDigest` 進入起跑格的簽章承諾。

`spectators` 與 `spectatorSources` 是 current wire shape 必填欄位；缺任一欄、兩者數量不一致、
觀戰者重複、來源不在固定 participant roster，皆在 decode 邊界拒收。participant source 只接受
配置中明確指向自己的觀戰連線，不以缺欄代表舊版或退回本機選舉。

`match-start` 的鎖定包只在 wire 頂層出現一次：`state` 不得再帶 `lockedStartPackage`，起跑證明一律取
`lockedStartPackage.gridProof`（wire 不另帶 `gridProof`），且 `matchId`／`startedAt` 必須與鎖定包相同；
多帶欄位、state 內嵌或不一致皆在 decode 邊界拒收。最壞情況（8 人、5 回合、UGC CID 零件、50 觀戰）
編碼約 89 KB，低於 256 KiB room wire 上限。

`room-exit` 是房主關閉一條連線之前送給收件者本人的離房通知：`removed`（被房主移出）、`start-cancelled`
（GO 前取消時未完成開賽準備）、`spectator-evicted`（觀戰政策變更逐出）、`identity-in-use`（同一身分較晚開始的工作階段
取得座位，見 [§6.1.8](#618-同一身分在另一處使用)）與 `host-leaving`（房主離開）。前四種只影響收件者本人，不另帶簽章，以連線
歸屬認證為憑；`identity-in-use` 必附取得座位的工作階段識別 `sessionId`。`host-leaving` 必附房主簽署的 `room-close`（房號與房主
這一次接任與房間相同、原因 `host-left`、`room-closed` 或 `host-yielded`）；原因為 `host-yielded` 時必附 `nextAnnouncement`
（讓位對象的公告，公告的這一次接任等於關房的 `yieldedTo`），其餘原因不附。房主送出通知後等通道送完再關閉連線，至多等
`ROOM_EXIT_FLUSH_MAX_MS`（500 ms）。

`join-request` 的 `session` 選填，附本機目前的房間工作階段識別與已持續的毫秒數。房主以收到的時間減去 `ageMs` 作為這個工作階段的
開始時間，與房主自己的單調時鐘一致。`joinSeq` 由參賽者的簽署者序號（[peer-discovery.md §2](peer-discovery.md#2-topics-與訊息結構)）
取得，同一身分每次入房取一個。

`Room.hostEpoch` 是房主世代：建房為 0，每次繼任加 1，與房主公告、繼任名冊與關房所載的世代相同。
`RoomStateWire.hostBasis` 是房主的接任憑據（[peer-discovery.md §2](peer-discovery.md#2-topics-與訊息結構)）：世代 0 省略，
世代大於 0 必附，與房主簽署的繼任名冊所載相同。
`successionRoster` 是房主簽署的繼任名冊（見 [§6.1](#61-房主繼任)），房主廣播給觀戰者的 `room-state`、
`match-start` 與入房結果不帶這個欄位。

**OPAQUE role invitation admission**：participant 與 spectator 都使用 CSPRNG 產生的 192-bit invitation，並以 RFC 9807 OPAQUE 登入；`join-request` 不帶 secret。OPAQUE 後的雙向 confirmation 綁 protocol version、RoomId、role、policy epoch、joiner／expected host PeerId、雙方 nonce 與 transcript hash。wire 只接受 OPAQUE 訊息與這個 confirmation 形狀，plaintext secret 或其他形狀一律拒絕（[D-20260806-01](../decisions/D-20260806-01-OPAQUE角色邀請驗證.md)）。

HostRoom 只持 OPAQUE server setup／registration record；participant 成功後以 session key 加密該 server state 交付繼任用途，spectator 絕不取得 succession envelope。通過的 spectator 只進私有 control slot、不加入 `Room.members`；match-start 同時通知兩角色，之後只有 participant 建 race mesh。

## 3. link 埠（`room-link.ts`）

一條 WebRTC 連線 ＋ 單一 `'room'` DataChannel（reliable ordered）的收發埠。**埠形抽象**（`RoomLinkPort`：`peer`／`send`／`onWire`／`onClose`／`ingressStats`／`close`），測試以記憶體對接、runtime 以 WebRTC glue 實作：

- **房主端 `dialRoomLink`**：`performHandshake(initiator)`＋ 先建 room 通道（撥號的對象與條件見 [§6](#6-服務編排room-servicets-roomservice)「房主撥號」）。對同一 PeerId 的撥號進行中又收到它的加入事件時，該撥號開始滿 `HOST_DIAL_REPLACE_MIN_INTERVAL_MS`（2 s）即另撥一通取代；被取代的撥號計入 `HOST_DIALS_IN_FLIGHT_MAX` 直到自身結束，接通時房間沒有關閉、房主與該節點沒有已建立的房間連線就採用它，該節點進行中的撥號成為被取代的撥號；有已建立的連線或房間已關閉時接通的連線關閉、結果不採用（為同一身分另一個工作階段撥的一通在有已建立的連線時照樣採用，見 [§6](#6-服務編排room-servicets-roomservice)「房主撥號」）；進行中撥號數已達上限時不取代，有名額時依 presence 補撥。撥號端在接通前每 `ROOM_LINK_OFFER_RESEND_MS`（2.5 s）補送同一個 offer，含第一則至多 `ROOM_LINK_OFFER_SEND_MAX`（2）則，採用 answer 之後、接通之前也補送。
- **成員端 `acceptRoomLink(expectedRemote)`**：responder 先由 presence 房主或已驗證繼任結果取得 `expectedRemote`；只接收該 PeerId 的 offer/ICE，其他 sender 在進緩衝前丟棄。首個 `sdp-offer` 的送出者不作為決定對端的依據。同一撥號層的房間連線受話共用收下 offer 的次序：先到先處理，相鄰兩次收下至少間隔 `ROOM_LINK_OFFER_MIN_INTERVAL_MS`（250 ms），任一秒內建立的受話連線至多 4 條，間隔以單調時鐘計；RTCPeerConnection 在輪到時才建立；等候中同一對象只保留最新一則 offer、排序位置不變，較早暫存的 ICE candidate 捨棄；受話結束時撤回等候。收下 offer 之後，同一個 offer 再次送達時加入它所附的 candidate，並以目前的本機描述重送 answer；其他 offer 略過。對方開出的 DataChannel label 不是 `room` 時，受話立即失敗並關閉連線。
- **早到的訊息與關閉**：撥號端在建立 room 通道時、受話端在收到通道時就開始暫存收件，至多 `DATA_CHANNEL_EARLY_MESSAGES_MAX`（64）則，超過時這次撥號或受話失敗並關閉連線。交出 link 時，暫存依到達順序走下列收件檢查。第一個 `onWire` 註冊之前通過檢查的 wire 另外暫存，至多 `LINK_UNSUBSCRIBED_MESSAGES_MAX`（64）則，超過時關閉 link；註冊後依到達順序交付。之後沒有訂閱者時收下的 wire 不交付，link 關閉後暫存與之後收下的 wire 都不交付。交出時通道已關閉、或連線為 `failed`／`closed` 的 link，一交出就是關閉狀態；link 關閉後才註冊的 `onClose` 呼叫一次。
- **分則內容**：`host-lineage`、`host-records` 與 `host-acks` 以 `page` 送出，每則附這條連線這個方向上的序號；對端交付後回覆 `page-received`，送出端收到回覆才送下一則，每 `ROOM_PAGE_RESEND_MS`（6 s）沒有收到回覆時重送同一則。系譜每則至多 32 代。
- `detectTransport`：`getStats` 選中候選對走 relay＝TURN，讀不到 ＝ 保守回 `'direct'`。
- **raw ingress admission**：每條 link 在 DAG-CBOR decode 前先套用 256 KiB 單包上限，以及一般訊息 64 burst／32 s⁻¹、raw byte 327,680 burst／262,144 B s⁻¹ 的 token bucket；預算跨 callback 持續，不因單次 handler 返回而重置。
- **高成本 wire quota**：入房 OPAQUE／join（`stale-join-seq` 的入房結果除外）、入房時轉送的發現表紀錄（`host-records`）、房間狀態與 Ready 聲明受 11 burst／4 s⁻¹ 的 bucket 約束；Ready 集合確認、起跑位承諾與揭露、鎖定包、起跑位協議取消與 match-start 等開賽流程 wire 受獨立的 8 burst／4 s⁻¹ bucket 約束；chat 受獨立的 20 burst／20 s⁻¹ bucket 約束；ping／pong、cancel-ready、ready-rejected、leave、room-exit、系譜、分則回覆、房主承認、對手公告、join-staged、`stale-join-seq` 與合併訊息只消耗一般預算。host 送出房間狀態以一般 bucket（3 burst／2 s⁻¹）合併為最新一則，準備階段（收集、驗證、倒數）改變時以獨立 bucket（2 burst／2 s⁻¹）立即送出，房間關閉時送出排定中的一則；host 送出開賽流程 wire 使用與成員端收件額度相同的 8 burst／4 s⁻¹ 送出 bucket，不足時依排入順序排隊、補足一則時送出下一則，收件者為排入時已入房的成員（送出時已離房者不送），觀戰者只收 match-start，排入新的 Ready 集合確認時移除排隊中較早的一則；host 收成員聊天依序為結構檢查、逐成員限流、驗章與全房中繼額度。
- **送出端上限**：room 通道不做應用層分段（分段範圍見 [network-sync.md](network-sync.md) §6.1）。`send` 以編碼後大小比對 `min(pc.sctp.maxMessageSize, DATA_CHANNEL_MESSAGE_SAFE_MAX_BYTES)`（協商值未知時退回 RFC 8841 預設 64 KiB），超限整則不送；通道未開、超限或底層 `send` 例外都不外拋，`send` 回 `false` 告知呼叫端。
- **違規處置與可觀測性**：oversized、非 binary、畸形、一般、高成本、開賽流程或聊天 quota overflow 都先丟棄並累計 `ingressStats`；連續 16 次 drop 關閉 room-control link，任何成功 decode 且通過 quota 的分派會清除連續計數；聊天 quota 不足的 drop 計入 `ingressStats`，連續計數維持原值。所有 wire 仍須通過既有 closed schema。

## 4. 房主權威（`host-room.ts` `HostRoom`）

房主持 `Room` 真相與逐成員 link slot。

- **join 裁決**：先做 waiting／重複／容量／封鎖與每房間逐 PeerId 的線上嘗試窗；open role 或繼任 seeded 直接收編，受保護角色必須完成單一、順序化 OPAQUE state machine 與雙向 confirmation。認證錯誤對外只回通用 `join-rejected`。不計入入房嘗試上限的身分（名冊成員與連線中斷當下移出的成員）以參賽者重新入房時，先取得逐身分的重新入房受理 bucket（4 burst／4 s⁻¹，等於成員端受話間隔 `ROOM_LINK_OFFER_MIN_INTERVAL_MS` 換算的每秒連線數）：足夠時立即裁決，不足時排隊、補足一則時裁決，不回拒絕；每個身分至多排一則，同身分再送來請求時排隊項目換成新請求的連線並關閉較早的連線，排定時間不變；各身分的 bucket 與排隊彼此獨立。排隊中的連線關閉時取消該排隊項目。成員移出名單時，只有不是在房間連線關閉當下移出的情形（自願離開、被房主移出、開賽前取消、倒數中連線中斷而之後才移出名單等）刪除該身分的受理 bucket 並結束排隊：本房主任期內被移出的身分，排隊中的連線收到與不排隊時相同的 `removed` 入房結果後關閉，其餘情形直接關閉；在房間連線關閉當下移出時，該身分的 bucket 與排隊項目保留。房間關閉時清空全部排隊項目與 bucket。
- **半開連線上限**：已撥、未 admit 的 link 計入 `canAcceptDial` 上限；`attachLink` 10s 未表態即斷；`close` 收半開 link＋wire handler 首行 `#closed` 守門（收攤後到達的訊息不被 admit 進已關閉的房間）。link 關閉時釋放這條 link 的入房流程、保留名額與半開計數；它是該身分目前登記的 participant 或 spectator link 時才移出該身分並通知。
- **同一身分的座位**：房主為每個座位記下工作階段識別與開始時間（收到的時間減去 `ageMs`，房主的單調時鐘）。已在房內的身分送來入房請求時，兩個工作階段識別不同，而且新請求的工作階段開始較晚，座位換到新的連線：房主在被換掉的連線送 `room-exit`（`identity-in-use`，附取得座位的工作階段識別），送完後關閉。參賽者換連線另須房間在等待階段、不在倒數、名單沒有因合併凍結，而且新請求的 `joinSeq` 大於目前的入房序號；他保留名單位置、撤回 Ready、取得新的 `membershipEpoch`，房主重簽繼任名冊。座位由另一個開始時間相同或較晚的工作階段持有時，入房請求不論角色都回 `join-verdict` 的 `identity-in-use`。請求或目前的座位沒有附工作階段時，不換連線。
- **入房序號**：房主手上有這位參賽者的房主承認，而且其 `joinSeq` 不小於請求的 `joinSeq` 時，回 `stale-join-seq` 並附那份承認，連線保持開啟；請求者取一個更大的序號，在同一條連線重送一次。第二次的序號不夠大時回 `join-rejected`。
- **入房後的送出順序**：參賽者的入房結果送出後（含倒數中掛回原位），房主依序送 `host-lineage`（完整系譜）、一則 `host-records`（這一次接任有效的簽章公告，加上房內其他成員未到期的簽章租約）與手上的 `host-acks`（沒有時不送）。spectator 不送這三種。
- **room-state 廣播**：每變化（進出 ／ready／ping 更新 ／ 狀態機）即 `#broadcast`。
- **廣播逐 link 隔離**：room-state、ceremony、ping 與 match-start 廣播逐條 link 送出，單一 link 回 `false` 或拋錯都不中斷其他 participant／spectator，也不阻止 match-start 後 host 本地的 `onMatchStart`；失敗的 link 由其自身 close／斷線路徑收斂。
- **spectator policy**：`updateSpectatorPolicy` 只在 waiting 接受完整 public projection（allow／max／required／epoch），每次成功以單一 room-state 廣播；secret 僅在 HostRoom／RoomService 私有 admission 狀態，不進 public Room 或下行 wire。
- **授權通關**：`updateAuthorizedEntry` 只在 waiting 由 host 替換最多 200 個 PeerId 的本機快照；participant／spectator 命中時只略過各自 OPAQUE 密碼證明，封鎖、狀態、重複與容量 reservation 仍先執行。快照不進 public Room 或 wire，完整 reload／host loss／繼任一律清空；收藏來源與 UI 規則見 [player-favorites.md](player-favorites.md)。
- **Ready／chat 中繼**：host 與 member 都以 `ReadyDeclaration` 簽署房間、設定 digest、membership epoch、完整 ClientVersionInfo 與逐回合 `carRotation`；`cancel-ready` 只撤銷本人。`chat` **中繼前逐成員限流**（`canSend` 窗 5/s）＋原文中繼＋房主本地消費。
- **ping 量測**：每 `PING_INTERVAL_MS`（3s）對各成員發 `ping`，`pong` 同 nonce 回 ＝`pingMs` 入診斷。
- **自動開賽**：沒有公開 `startMatch` 操作。全員 Ready 才形成 roster-scoped `ReadySet`；每端重驗簽章、同一 digest、ClientVersionInfo、實際 admitted manifests、結構與 B 軸版本後簽 ack。全 ack 才進 commitment／reveal 起跑證明；成功後建立完整 `LockedStartPackage` 並複製到全員，再以集中參數 `READY_COUNTDOWN_SEC` 倒數。到期自動廣播 `match-start`；任何缺件、替換、驗證逾時或 context 改變均 fail closed。
- **撤回 Ready 與起跑位協議**：房主處理任一位參賽者（含房主自己）的撤回時，取消倒數與進行中的起跑位協議；協議進行中時對成員送出
  `grid-ceremony-cancel`，`reason` 為 `context-changed`、`missingPeers` 為空陣列。其餘參賽者的 Ready 保留。房主建立協議前，在解析賽道
  摘要之後與簽署本機承諾之後，各檢查一次全員的準備是否構成可以開賽的集合；不成立時以 `errors.room.gridContextChanged` 結束，不送出承諾
  請求。全員都處於準備後，重新確認 ReadySet 並進行起跑位協議。
- **名單改變與起跑位協議**：有參賽者入房、離房，或收下合併的群組時，進行中的起跑位協議立即取消，`reason` 為
  `context-changed`、`missingPeers` 為空陣列；其餘參賽者的 Ready 保留。離房之後其餘全員都是 Ready 時，房主送出新名單後重新確認
  ReadySet；入房的參賽者準備之後才重新確認。觀戰者入房與離房不影響協議。
- **起跑位協議逾時或內容不符**：協議以 `timeout` 或 `mismatch` 取消時，`missingPeers` 列出沒有回應或承諾不符的參賽者，房主只把這些
  參賽者改回未 Ready，其餘的 Ready 保留；他們再次準備之後全員重新確認 ReadySet 並進行起跑位協議。房主取不到賽道摘要，或簽署
  本機的確認或承諾失敗時，房主自己回到未 Ready。
- **每車碰撞塊上限**：`Room.vehicleColliderPieceMax` 為 `null`（不限）或 `ROOM_VEHICLE_COLLIDER_PIECE_MAX_OPTIONS` 其中一個值，建房時決定，之後沒有修改入口。它不在 `MatchConfig.matchRules` 裡（該物件為空），而是 Ready 設定 `ReadyRoomConfig` 的欄位：`{ version, seriesId, trackManifestDigests, matchRules, roundCount, vehicleColliderPieceMax }`，設定 digest 由這個物件算出，房主與成員各自以手上的房間狀態計算。房間設有上限時，房主接納 Ready 聲明前（在聲明通過配裝檢核之後），以及非房主 participant 驗證 ReadySet 的每一份聲明時，都以本機算出的整車碰撞塊合計逐一檢查 `carRotation` 的每一台車；任何一台超過上限或算不出合計，房主不接納該聲明（原因 `collider-pieces-exceeded`），成員不簽 ack。房主沒有接納其他成員的聲明時，回一則 `ready-rejected` 給該聲明者（見下方「Ready 被房主拒絕」），該成員在 room-state 維持未 Ready。房間不限時不因碰撞塊數拒絕聲明，算不出合計的車也不因此被擋下（[D-20261118-02](../decisions/D-20261118-02-房間的每車碰撞塊上限.md)）。
- **碰撞塊數顯示**：本機檢核 Ready 聲明或 ReadySet 時，算出該成員輪替內每台車的整車碰撞塊合計（逐掛載位加總，同一顆輪胎裝在四個位置算四次，武器彈體不計），取各車最大值；任何一台車算不出來即沒有值。房主接納一位成員的 Ready 聲明時取得這個值，寫入 room-state 該成員的 `colliderPieces` 並廣播；未 Ready 或算不出來的成員該欄為 `null`。非房主的參賽者對已 Ready 的成員，在整份 ReadySet 的所有聲明都通過本機檢核之後才改顯示自己算出的值，在那之前（含任何一份聲明沒有通過本機檢核時）顯示房主回報的值；觀戰者不驗證 ReadySet，只有房主回報的值。本機玩家自己那一列取自所選車輛，還沒算出時才用前述的值。成員撤回 Ready 或離房後清除。全員 Ready 歸零時（賽終，或倒數截止時存活成員不足而取消開賽），房主端清除各成員的碰撞塊數與廢止材質提示、保留場地的廢止材質提示；非房主端在收到回到 collecting 階段的 room-state 時清空整份廢止材質提示（含場地），到下一次 ReadySet 驗證才重新取得。倒數中繼任的房主以沿用的 LockedStartPackage 還原宣告後，對其中每一份宣告的輪替車與各回合場地重新做一次本機檢核，補回場地與各成員的廢止材質提示及碰撞塊數，並再廣播一次 room-state；檢核完成前這些顯示為空；檢核完成時，生效的宣告已不是鎖定包那一份的成員（已撤回、離房，或撤回後重新宣告）不補回，重新宣告者以新宣告通過時寫入的值為準；房間已關閉或 ready 協調狀態已被換掉（倒數截止而取消、賽終）時整份不寫入；檢核失敗不影響已鎖定的開賽。room-state 裡的 `colliderPieces` 只供顯示，不進 Ready digest；每車碰撞塊上限的檢查只用檢查端自己算出的數字，不讀這個欄位（[D-20261118-01](../decisions/D-20261118-01-零件碰撞塊改為作者資料與覆蓋規則.md)、[D-20261118-02](../decisions/D-20261118-02-房間的每車碰撞塊上限.md)）。
- **個人與集合失效分離**：個人聲明不綁完整 roster。加入／移除只作廢 ReadySet ack 與起跑證明，其他玩家維持 Ready；場地、賽制或回合設定改變才清除全員 Ready。host Ready 時不得移除玩家，須先取消本人 Ready。
- **倒數斷線**：participant admission 鎖住；room link close 與 signaling presence 離開必須交叉確認，host 單方面關 link 不足以排除玩家。真正斷線者不補位、不提供本場重連，原起跑格留空；剩餘者至少 2 人且為原鎖定 roster 嚴格多數才續開，否則取消本輪並使剩餘玩家回未 Ready。成員的 presence 離開記錄在該成員的 presence 重新出現時清除。倒數中房間連線中斷的成員，不論是否已確認為倒數斷線，在有人撤回 Ready、倒數截止而取消本輪，以及賽終回到 waiting（含 GO 前取消）時移出房間；開賽成功當下留在成員表，與起跑格名單一致。
- **繼任名冊**：參賽者名單（`room.members`，進房序、含房主）每次變動，房主簽署一份新的繼任名冊
  `{ type: 'room-succession-roster', roomId, hostPeerId, hostEpoch, hostBasis?, rosterSeq, exclusionSeq, members }`，
  `members` 每一筆為 `{ peerId, joinSeq }`；參賽者的入房序號改變時同樣簽署新的一份。
  世代大於 0 時附房主的接任憑據 `hostBasis`。第一份名冊
  兩個序號都是 0；之後每份 `rosterSeq` 加 1。`exclusionSeq`（移出序號）只在房主移出成員、GO 前取消缺席成員，
  以及送出 `leave` 的成員移出名單時加 1，其餘名單變動不變。房主只保留序號最大的一份，名單與目前相同時隨
  `room-state` 廣播給 participant；簽署失敗時以同一序號與名單重簽。名冊上至多 `PLAYERS_PER_RACE_MAX` 人、
  不重複且含房主。
- **房主承認**：參賽者每次入房成功並核對房主的完整系譜之後（一般入房、重新入房與合併切換）簽署一份 `room-host-ack`，附這次請求的
  `joinSeq`，以 `host-ack` 交給房主；觀戰者不簽。房主檢查簽署者、房號、這一次接任、`joinSeq` 與簽章，每次入房受理一份。自入房
  結果送出起，等候的時限為 ⌈系譜代數 ÷ 32⌉ × 2 s（一則 `DATA_CHANNEL_MESSAGE_FALLBACK_BYTES` 以
  `ROOM_PAGE_BYTES_PER_SECOND_MIN` 送完的時間）加 `ROOM_JOIN_VERDICT_TIMEOUT_MS`（10 s），期滿沒有有效的承認時關閉該連線，移出
  序號不變。房主保存收下的承認，以 `host-acks` 把手上全部承認送給剛入房的參賽者，之後有新增時送給其他參賽者。
  發現表有其他房主候選時，房主的公告附帶與合併判定相關的承認，至多 `ROOM_ANNOUNCE_ACKS_MAX`（7）份。
- **合併群組**：房主是合併的勝方時，在 `Room` 之外保留至多一個輸方的預接群組。預接者不列入成員表、名冊、房間狀態與公告人數
  （[§6.1.7](#617-並存房主的合併)）。
- **移出與離房通知**：`removeParticipant` 只在 waiting、房主未 Ready 時接受，被移出者記入本房主任期（這個
  HostRoom）的移出名單，之後以參賽者或觀戰者入房一律回 `join-verdict` 的 `removed`。房主移出成員與 GO 前取消
  缺席成員時，先等帶新移出序號的名冊以 `room-state` 廣播，再對被移出者送 `room-exit`（`removed` 或
  `start-cancelled`）並關閉連線；名冊簽署失敗或房間關閉時立即送出。觀戰政策變更逐出觀戰者時送
  `spectator-evicted`。
- **關閉**：`close` 附上房主本人對目前房號與世代簽署、原因 `host-left`、`room-closed` 或 `host-yielded` 的關房時，對每位已
  入房的成員與觀戰者送出 `host-leaving` 離房通知（`host-yielded` 時附讓位對象的公告），等通道送完再關閉；未附時直接關閉。未入房的
  連線一律直接關閉。
- **GO 前取消 `cancelMatchBeforeGo`**：僅接受 `preloading`；依 race-ready 結果批次移除 missing 的非 host participant、保留 host，再一次性回 `waiting`、清 `currentMatchId`、全員 ready 歸零並廣播。此路徑不建立結算／forfeit；剩餘成員重新 Ready、驗證並自動倒數後，會因新 `startedAt` 得到新 `matchId`。
- **賽終 `noteMatchOver`**：回 `waiting`、清 `currentMatchId`、`seriesIndex` 加 1、成員 ready 歸零、移出倒數中房間連線中斷的成員 ＋ 廣播。

## 5. 成員端（`host-room.ts` `MemberRoom`）

單 link 對房主的消費面：`room-state`／`chat`／起跑 commitment-reveal／`match-start` 路由至 handlers＋ 快取 `lastState`；`ping`→ 自動 `pong`；link 關閉或收到 `room-exit` ＝`onHostLost`，結束方式分為「收到離房通知」（帶原因，`host-leaving` 另帶關房與讓位對象的公告）與「連線關閉」，由 [§6.1](#61-房主繼任) 處理。參賽者的入房在收到入房結果並核對完整系譜之後完成：系譜逐代相連、從世代 0 起，而且接到入房結果所載的這一次接任；等候系譜的時限與 [§4](#4-房主權威host-roomts-hostroom)「房主承認」相同，期間房間狀態以最近一則為準。`room-exit` 只在已入房（有房間狀態）後處理；`identity-in-use` 在所附 `sessionId` 不是本機這次入房請求的工作階段時處理，入房完成前收到時以 `identity-in-use` 的拒絕結束入房；`host-leaving` 附帶的關房須由這條 link 的房主簽署、原因 `host-left`、`room-closed` 或 `host-yielded`、房號與這一次接任等於房間狀態且簽章有效，附帶的讓位對象公告須為同一房號且簽章有效，不符時整則忽略。`room-state` 附帶的繼任名冊在下列條件全部成立時才採用，任一項不符時只忽略名冊：簽署者、名冊上的房主與房間狀態的房主都是這條 link 的房主；房號、世代、接任憑據與名單都等於房間狀態；與手上的名冊相比，房號或房主不同、同一房主而世代較新、同世代而接任憑據不同，或同一次接任而 `rosterSeq` 較大且 `exclusionSeq` 不較小；簽章有效。成員手上的名冊以所連房主簽署的為準，換到另一位房主的房間時改用他簽署的名冊。`host-acks` 逐份檢查房號、簽署者與簽章，通過的保存並寫入本機發現表。`host-records` 只處理第一則，入房結果之前收到的先暫存、入房被拒時不處理；公告的簽署者與 `hostPeerId` 須為這條 link 的房主、房號與這一次接任須等於房間狀態，每筆租約的簽署者須為租約上的成員、列在名單上且房號與這一次接任相同，任一項不符整則忽略；通過後逐則經 rooms topic 的轉送檢核寫入本機發現表（公告先於租約）。收到 `match-start` 時，本地 `lastState` 與交給 handler 的 state 以 wire 頂層鎖定包補回 `lockedStartPackage`，gridProof 取自鎖定包。participant 只對已驗 roster／rules／manifest／series context 簽 commitment：context 的 `seriesId` 須等於房間狀態的房號與 `seriesIndex`；同一條房主連線上已簽過承諾、比賽開始之前，只接受同一個 `seriesIndex`。收到完整且逐筆驗簽的 locked commitment set 後才 reveal；spectator 不參與 ceremony，但會驗完整 proof。

## 6. 服務編排（`room-service.ts` `RoomService`）

`AppDataProviders` matchmaking／chat 域的真背靠（[bootstrap real-providers](../程式架構.md)）。持一個 `#active` 房間（host 或 member 角色二擇一）與 `#activeMatch`。

- **重入守門（`#generation`）**：併發 `createRoom`／`joinRoom`／ 繼任 ＝ 後起者 supersede，前者於提交 `#active` 前比對世代不符即自拆半成品（`#teardownActive`）＝ 不覆蓋、不留孤兒資源。
- **`createRoom`**：驗證 `MatchConfig` 與 access policy 的 generated invitation 格式，建立 RoomId 後分角色完成 OPAQUE registration，再把 server state 交給 HostRoom。每車碰撞塊上限是獨立參數，省略時為 `null`（不限）；不是 `null` 也不在 `ROOM_VEHICLE_COLLIDER_PIECE_MAX_OPTIONS` 內的值回 `errors.room.badConfig`。房間 presence 的公告開啟失敗（含首次發布失敗）回 `errors.room.announceFailed`（rooms topic 沒有遠端訂閱者不算失敗，見 [peer-discovery.md §6](peer-discovery.md#6-房間發現-api)），presence 的其他開啟失敗回 `errors.p2p.offline`。
- **`updateSpectatorPolicy`**：不在房＝`notInRoom`、非 host＝`hostOnly`、非 waiting＝`notWaiting`。省略 invitation 保留既有 OPAQUE state、`null` 移除、generated 192-bit 字串建立新 registration；成功才更新私有狀態與驅逐通道。
- **`updateAuthorizedEntry`**：provider 先驗證輸入是目前收藏的無重複子集；RoomService 再做 `notInRoom`／`hostOnly`，HostRoom 做 `notWaiting` 與界線檢查。此狀態刻意不加入 `ActiveRoomState` succession payload 或 RoomSession resume。
- **容量 reservation**：SpectatorServer 在非同步 `openChannel` 前呼叫共用 `CapacityReservations<PeerId>.tryReserve`；`active + reserved` 達上限立即拒絕。open 成功 commit，失敗／dispose release，當前通道 close deactivate；同 PeerId 重連可滿房替換而不增加占用。`maxPendingOpens` 是另一道 DoS 背壓，不能代替房間容量。
- **`joinRoom`**：本機離開同一房號時正在進行的 presence 改寫結束、或離房滿 `PRESENCE_REWRITE_SETTLE_MAX_MS`（5 s）後，依序：
  1. `joinPresence` 開啟在線狀態並對房主敲門（開啟時的首次發布失敗回 `errors.room.joinAnnounceFailed`，rooms topic 沒有遠端訂閱者不算失敗；其他開啟失敗回 `errors.p2p.offline`）。敲門的對象是發現表排在最前的房主；沒有發現層時為 signaling 名單第一位。沒有可連的房主 ＝`notFound`。以房號或連結入房直接連線，不等候在位房主選出。
  2. `dialer.accept(expectedHost)` 等候房主撥入，上限 `ROOM_LINK_TIMEOUT_MS`（10 s）；滿 `HOST_CHECK_KNOCK_INTERVAL_MS`（5 s）時以同一個入房嘗試識別重敲一次。沒有接通時，對發現表其餘的房主依序取至多 `RECOVERY_CANDIDATES_MAX`（5）位同時敲門與受話，每 5 s 再敲一次，期限同為 `ROOM_LINK_TIMEOUT_MS`，取最先接通的一位；都沒有接通時以 `joinRejected` 結束。
  3. `MemberRoom.requestJoin` 送出附工作階段的入房請求，等候入房結果至多 `ROOM_JOIN_VERDICT_TIMEOUT_MS`（10 s），參賽者再核對完整系譜。接通後的入房結果直接回報，不改試其他候選。等候期間 link 關閉時，處理完已收下的訊息即以 `joinRejected` 結束；關閉前收下的拒絕裁決以房主拒絕結束。入房結果的房主與這一次接任須等於敲門的對象。進行中有較新的入房、建房或離房時以 `joinRejected` 結束。
  4. 房主收下後，在線狀態發布成員租約並定期刷新；接通的是其他候選時，在線狀態改寫給他並直接發布成員租約。發現表追蹤所連的房主，參賽者的名冊以他簽署的為準。
- **`leaveRoom`**：進行中的建房、入房與升任開房隨之結束，並釋放各自的 presence 與連線。房主離房時關閉
  presence 並取得簽署的 `room-close`（經 rooms topic 與 signaling 送出），再對成員與觀戰者送出附這則關房的
  `host-leaving` 通知；關房原因在房內有其他參賽者（觀戰者不算）時為 `host-left`，名冊順位接手，沒有時為
  `room-closed`。成員離房發布 `room-presence-left` 並送 `leave`。
- **房主撥號**：presence 出現的節點（加入事件，以及開房時已有敲門或成員租約的節點）中，對本機這一次接任敲過門，或有寫給本機這一次接任的
  成員租約，而且未到期的，由房主撥號；沒有發現層時以 presence 名單為準。已在房內且房間連線未中斷、已有合併的預接連線、撥號進行中，
  或同一次入房嘗試（`admissionAttempt`）的上一次撥號失敗未滿 `HOST_REDIAL_MIN_INTERVAL_MS`（5 s）的節點不撥；收到該節點的離開時
  清除他的撥號失敗紀錄。已在房內且連線中的身分，最近一則敲門來自另一個工作階段，而且那個工作階段可以取代座位，或座位由較晚開始的
  工作階段持有時（[§4](#4-房主權威host-roomts-hostroom)「同一身分的座位」），房主為每一次入房嘗試撥一通，由入房請求決定換連線或回
  `identity-in-use`；這種撥號的上限只看 `HOST_DIALS_IN_FLIGHT_MAX`，不看剩下的遠端名額；房主在
  收到敲門（含同一次入房嘗試重送的敲門）與房間狀態改變時檢查一次。其他撥號接通時，該節點已在房內而且沒有另一個工作階段等候撥號時，
  接通的連線關閉。撥號期間換了入房嘗試而這通以失敗結束時，在同一刻
  補撥一次。撥給繼任名冊上其餘成員的撥號不排隊、不計入上限；撥給其他節點的進行中撥號數上限為 `HOST_DIALS_IN_FLIGHT_MAX`（8）與
  房間剩下遠端名額兩者較小者，達到上限時依先後排隊，撥號結束或房間狀態改變時依序補撥等候撥號的節點。
  成員的房間連線中斷而他在等候撥號時補撥一次，這次失敗不記入最短間隔。撥號進行中又收到同一節點的
  加入事件時，距該撥號開始滿 `HOST_DIAL_REPLACE_MIN_INTERVAL_MS`（2 s）另撥一通取代。
- **移出序號推進後重發公告**：帶新移出序號的名冊以 `room-state` 廣播後，房主立即重發一次公告（公告與關房帶已
  廣播名冊中最大的移出序號）；距上一次立即重發未滿 `HOST_EXCLUSION_REANNOUNCE_MIN_INTERVAL_MS`（5 s）時，期間的
  推進合併成一次，在滿間隔時重發。
- **持續 RoomSession／`resumeRoom`**：bootstrap 只在此分頁的 sessionStorage 保存 canonical 192-bit invitation 與 room／role／match hint；離房、身份 lock、角色撤銷或 epoch 變更即清除。分享 URL 只用 fragment，Race Config 讀取後立即 `history.replaceState` 移除；不得進 query、localStorage、IndexedDB、log 或 public Room。`roomPresence(roomId)` 同步回答本機與房號的關係：在房內或保留結束視圖為 `in-room`，升任交接中為 `handover`，此分頁有該房的恢復紀錄為 `resumable`，回答的線上世代不是目前的線上世代為 `unknown`，其餘為 `none`。RoomPage 訂閱沒有收到視圖時：`resumable` 重做准入；`none`，或恢復以 `errors.room.notFound` 失敗時，顯示 `errors.room.notFound` 與回賽制設定按鈕；`in-room`、`handover` 與 `unknown` 等候視圖。恢復紀錄帶比賽資訊而入房後房間在等待階段、或進行的是另一場比賽時，本機留在房間，`RoomServiceView.resumedMatchEnded` 為 `true`，RoomPage 顯示那場比賽已經結束（`pages.room.resumedMatchEnded`），恢復紀錄只清除比賽資訊；本機按準備、撤回準備或進入比賽後為 `false`。比賽資訊不完整或核對不符時離房，以 `errors.room.matchResumeRejected` 失敗。
- **`setReady`**：`true` 只消費已確認的本機輪替、簽署不可變聲明；`false` 只撤銷本人。RoomService／provider／RoomPage 都沒有手動開賽 API。`true` 在簽署前先逐車檢核本機輪替的配裝（不論房間有沒有每車碰撞塊上限）：任何一台檢核不通過，即以 `ReadyLoadoutInvalidError` 拒絕，不簽署也不送出，錯誤帶從 1 起算的回合，RoomPage 顯示 `errors.room.loadoutInvalid`。房間設有每車碰撞塊上限時再比塊數：任何一台超過上限或算不出合計，即以 `VehicleColliderPieceLimitError` 拒絕，錯誤帶回合、該車塊數（算不出時為 `null`）與房間上限，RoomPage 據此顯示 `errors.room.colliderPiecesExceeded` 或 `errors.room.colliderPiecesUnknown`。
- **Ready 被房主拒絕**：房主沒有接納一份 Ready 聲明時，把內部原因歸成拒因分類 `ReadyRejectionReason`（`loadout-invalid`、`collider-pieces`、`version-incompatible`、`room-changed`、`other`）。聲明來自其他成員時，房主只對那位聲明者送一則 `ready-rejected`，帶分類與被拒聲明的 digest（`readyDeclarationDigest`）；房間已關閉或該成員的連線已關閉時不會送出；較新的 Ready 訊息已經到達房主時也不送（這份聲明已被取代）。較新的訊息還在路上時，較早那份的拒絕照樣送出。檢核過程丟出例外時當作沒有接納，分類為 `other`。成員端只在 digest 等於手上那份送出去的聲明時處理：撤回本機的準備狀態、清掉該聲明，並在 `RoomServiceView.readyRejection` 帶出拒因，RoomPage 顯示 `errors.room.readyRejected.*` 的對應訊息。手上沒有聲明，或被拒的是較早送出、內容與手上那份不同的聲明時忽略；這樣內容不同的較早聲明被拒不會清掉之後重新送出的聲明。digest 只由聲明內容決定，撤回後原樣再送的兩份聲明 digest 相同、無法區分，這時較早那份的拒絕會被當成手上這份的拒絕。拒因在本機再次準備或撤回準備之後清為 `null`。聲明是房主自己的時候不經 wire，`setReady` 直接以 `ReadyRejectedError` 拒絕，RoomPage 顯示同一組訊息。`room-changed` 涵蓋設定 digest、membership epoch、回合數或房間不符、聲明者不在房主的 Ready 名單，以及房主取不到設定；其中房主取不到設定與雙方對同一設定算出不同 digest 的情況，再按一次準備不一定會成功。簽章、簽署者或格式不符歸為 `other`。配裝檢核（本機的 `errors.room.loadoutInvalid` 與房主的 `loadout-invalid`）沒通過的原因除了配裝不符條件，也包含零件資料讀不到。
- **Ready 訊息的處理順序與自我修正**：房主對同一位成員的 `ready-declaration` 與 `cancel-ready` 依到達順序逐一處理，後一則等前一則處理完才開始；聲明的檢核是非同步的，不排隊的話較早的聲明可能在撤回或較新的聲明之後才被記入。輪到一份聲明時若房間已關閉、或同一位成員後面已經排了較新的 Ready 訊息，這份聲明直接丟棄、不檢核；檢核期間才排進較新訊息的，在記入協調器之前丟棄。兩種情況都不接納、不回拒絕訊息。驗簽期間才到的訊息不在這個檢查範圍內，那份聲明會先記入，再由後面那則處理。房主自己的 `submitReady`／`cancelReady` 不經這個佇列。成員端送出聲明後、看到房主的結果（房間狀態把本機標為已準備，或收到這份聲明的拒絕訊息）之前，收到「本機未準備」的房間狀態不清掉手上的聲明：房主檢核需要時間，期間的例行廣播與撤回造成的廣播都還不是這份聲明的結果。看到結果之後，未準備的房間狀態才清掉聲明（房主重設 Ready 的情況）。成員端另有兩處自我修正，都是送出 `cancel-ready` 讓兩邊回到未準備，沒有訊息：一、房間狀態把本機標為已準備而本機手上沒有聲明，且房間不在倒數階段；二、收到的 ReadySet 請求裡本機的聲明不是手上那一份（或手上沒有聲明），且本機沒有較新的聲明在等房主的結果。這兩種狀態下本機簽不了 ack，不修正的話整房會停在驗證階段。已知殘餘：等待房主結果的狀態不綁定特定聲明，任何把本機標為已準備的房間狀態都會結束它。較早聲明的已準備狀態若在較新的聲明送出之後才到（例如撤回後立刻再準備），等待會提早結束；之後的未準備狀態或含較早聲明的 ReadySet 請求會清掉較新的聲明，最後由自我修正收斂為未準備而沒有訊息，玩家要再按一次準備。另有兩種情況不會自行收斂：成員較新的聲明沒有送達房主（在房主入口被限流丟棄）而房主已接納較早那份時，含較早聲明的 ReadySet 請求會因為本機還在等結果而被略過，整房停在驗證階段，要該成員撤回再按一次準備，或等房主因其他成員的變動重新發出請求；房主對某位成員的配裝檢核一直沒有返回時，該成員之後的 Ready 訊息都排在後面不會被處理。
- **`activeMatch`**：race-page 進場讀點另含 `LockedStartPackage` 與 `preStartDisconnects`；RaceSession 只用鎖定包中的輪替，不重讀可變車庫。**成員端 match-start 校驗**（host 不可信）：完整驗 package、proof、matchId、canonical roster、round count、rules 與先前觀察值，不符即忽略。
- **`cancelMatchBeforeGo`**：race-ready 在 GO 前取消時先清 rotation stash／本機 `#activeMatch`；host 角色再執行上述權威取消。RacePage 先保存 canonical `RoomId`，再取消並導回 `/room/:roomId`，避免 destroy 鉤誤走一般賽終語意。
- **`noteMatchOver(matchId)`**：race session 收攤鉤。matchId 等於 `activeMatch` 的 matchId 時，清 `activeMatch` 與本場 loadout 暫存、房間聊天加入一則 `race-ended` 系統訊息，host 角色再回 waiting 廣播；matchId 不同或沒有 `activeMatch` 時不做任何事。保存的 match hint 與該 matchId 相同時一併移除，room／role／invitation 保留。
- **`holdMatch(matchId)`**：RacePage 取得進場資訊後登記使用這一場，頁面銷毀時先收攤再解除登記。成員收到房間為 waiting 的
  `room-state`，而本機進行中的比賽沒有登記中的畫面使用時，執行與 `noteMatchOver` 相同的本機收攤，再以該場 `matchId` 呼叫
  `onMatchReleased`；bootstrap 據此解除 race-lock，並移除保存的同一場 match hint。有畫面使用時保留 `activeMatch`，由該畫面收攤。
- **`cancelQuickMatch`／`dispose`**：停待決 Quick Match discovery 輪詢；`dispose` 另收 dialer 持久 signaling WS。
- **loadout 暫存**：`submitLoadout` 寫入等待房暫存；本機的準備持有中（簽署送出中、聲明已送出等待房主結果，或房主已接納）時回 `errors.room.cancelReadyBeforeCarChange`、暫存不變，撤回準備、被房主拒絕或房主重設準備狀態後才可再提交。`RoomServiceView.loadoutLocked` 回報同一狀態，RoomPage 據此停用選車與確認車輛的操作並顯示鎖定提示。等待房暫存只供建立本人的 ReadyDeclaration；match handoff 後 RaceSession 以 `LockedStartPackage` 為唯一輪替讀點。preloading 的 matchId-bound loadout 簽章仍保留為 ledger 參與證明與第二道驗證。
- **逐回合規則**：Room UI 逐回合顯示 `disallowChip`，但所有 formal 車位仍可排入
  `carRotation`；晶片車遇禁用回合只顯示警告。每回合未提供時為 `false`。
- **聊天 `ChatHub`**：`acceptChatMessage` 四關（驗章 ／sender===signer／roomId／ 限流 ＋ 封鎖）後入列 ＋ 證據史；`exportEvidenceFor(messageIds)` 只取玩家選取的保留原件，逐筆輸出 canonical DAG-CBOR + multibase base64url 字串，最多 16 筆。

### 6.1 房主繼任

只有等待階段（含倒數）有房主繼任。`preloading`／`racing`／`settling` 的房間連線關閉時，成員只放下與房主的
連線，presence、名冊與 participant broadcaster 保留，觀戰來源依在線名單接替；房主在比賽中沒有作用。

`RoomServiceView.session`（`RoomSessionState`）回報本機與房間的連線階段：`active`、`host-check`（確認房主
狀態，帶開始時間與上限）、`rejoining`（正在重新連回指定的房主）、`awaiting-successor`（等候新房主，帶預期的
繼任者，無法判定時為 `null`）、`awaiting-room`（房間比賽中，等候賽後回房，帶房主）與 `ended`（帶結束原因）。
結束原因為 `left`、`removed`、`start-cancelled`、`spectator-evicted`、`host-unreachable`、`rejoin-rejected`、`succession-failed`、`room-closed`、
`spectators-disabled` 與 `identity-in-use`，RoomPage 以 `errors.room.sessionEnded.*` 顯示。轉入 `ended` 時先以
最後一份房間視圖通知訂閱者，再解除訂閱；本機主動離開（`left`）以外的原因保留這份結束視圖。連線階段不是
`active` 時，`setReady`、`sendChat` 與 `removeParticipant` 以 `errors.room.reconnecting` 失敗。

#### 6.1.1 連線結束後的分流（`#onHostLost`）

成員與房主的房間連線結束時：

- 還沒有房間狀態：以 `room-closed` 結束。
- 收到 `start-cancelled`、`spectator-evicted` 或 `identity-in-use` 通知：以同名原因結束；等待階段收到 `removed`：以 `removed` 結束。
- 收到 `host-leaving`：附帶的關房寫入本機發現表。原因為 `room-closed` 時以 `room-closed` 結束；等待階段原因為
  `host-left` 時記下這則關房，進入確認房主狀態；等待階段原因為 `host-yielded` 時跟隨讓位對象（§6.1.7）。
- 不在等待階段：只放下連線（見上）。
- 其餘情況（等待階段的連線關閉，或收到 `host-left` 的離開通知）：進入確認房主狀態。

#### 6.1.2 繼任名冊、順位與預期的繼任者

名冊由房主簽署並隨 `room-state` 送給 participant（[§4](#4-房主權威host-roomts-hostroom)），成員依 [§5](#5-成員端host-roomts-memberroom)
的條件採用。順位依名冊的循環序：名冊上排在前任之後的第一位為順位 1，依此類推，排到名冊尾端後從頭接續
（`successionOrder`）。確認房主狀態期間，本機發現表收下的房主公告附帶名冊、由斷線前的房主在同房號簽署、
與手上的名冊出自同一次接任，而且依 §5 的比較規則比手上的名冊新時，參賽者改用這份名冊。

**一次接任**：房主以身分、世代與接任憑據三者辨認。繼任證明附前任之前至多 `ROOM_SUCCESSION_LINEAGE_MAX`（4）代的系譜，
每一代名冊所載的憑據等於以上一代繼任證明算出的憑據（[peer-discovery.md §2](peer-discovery.md#2-topics-與訊息結構)），系譜逐代相連；房主承認的對象是房主的那一次接任。

**預期的繼任者**：名冊上依順位最前的「本機，或持有寫給房主這一次接任、已確認而且未到期的成員租約的成員」；已確認的條件見
[peer-discovery.md §6](peer-discovery.md#6-房間發現-api)。觀戰者、名冊不是房主在該房號與這一次接任簽署的、名冊不含本機，或本機發現表
沒有房主這一次接任的紀錄時無法判定。

#### 6.1.3 確認房主狀態

進入確認房主狀態時記下開始時間與上限 `HOST_CHECK_HARD_LIMIT_MS`（270 s），每 `HOST_CHECK_POLL_INTERVAL_MS`（1 s）評估
一次，同時敲門與受話等候撥入。上限等於三段時間的和：進入時已收到的房主公告的有效時間上限 `ROOM_TTL_MAX_MS`（120 s）、signaling
名單列著房主時的等候 `SIGNALING_STALE_AFTER_MS`（30 s），以及一份成員租約的有效時間 `ROOM_PRESENCE_LEASE_TTL_MS`（120 s）。成員的
presence 在這段期間保留，租約寫給斷線前房主的這一次接任，發現表持續追蹤他。每次評估依序處理：

1. 本機發現表記載斷線前的房主對這一次接任簽署、原因 `room-closed` 且簽章有效的關房：以 `room-closed` 結束。
2. 採用發現表上較新的名冊（§6.1.2），以及發現表記載的同一次接任、原因 `host-left` 且簽章有效的關房。
3. 房主在線的重連時窗（見下）。
4. 到上限時以 `succession-failed` 結束。
5. 發現表有房主這一次接任的有效公告：留在確認房主狀態；等候新房主期間房主的公告再出現時回到確認房主狀態。
6. 發現表有可試的其他房主（與斷線前房主的系譜相關的房主候選）：敲門並受話等候其中依序至多 `RECOVERY_CANDIDATES_MAX`
   （5）位，連線階段為等候新房主。從第一次出現起 `HOST_REJOIN_WINDOW_MS`（30 s）內等候接通、不升任；期滿都沒有接通時，
   依第 7 步由名冊接手，之後出現的候選照樣敲門與受話。
7. 房主缺席（見下）時：預期的繼任者是本機則升任（§6.1.4），是其他成員則等候新房主。手上沒有斷線前房主的完整系譜時不升任，
   等候新房主。

**房主缺席**：發現表沒有房主這一次接任的有效公告，而且下列條件都成立：

- 房間頻道紀錄的送達管道可用。管道依房主這一次接任公告的收件路徑決定：只經 signaling 收到時看 signaling 連線的
  可用確認，只經 rooms topic 收到時看 rooms topic 有無遠端訂閱者；兩者都收到過或沒有收件紀錄時，任一條可用
  即可。管道中斷過時，須自最後一次收到房主公告起（沒有收件紀錄時自進入確認房主狀態起）累計可用滿
  `HOST_ABSENCE_CHANNEL_MIN_MS`（120 s，等於公告 lease），而且目前這一段已連續可用滿
  `HOST_ABSENCE_CHANNEL_STABLE_MS`（30 s，等於重公告間隔）。可用確認把本機最近一則紀錄經 signaling 送給本機，
  間隔 `RECORD_CHANNEL_PROBE_INTERVAL_MS`（5 s），滿 `RECORD_CHANNEL_PROBE_TIMEOUT_MS`（5 s）未轉回即判定不可用。
  可用與否只看最近送出的一則，途中為未定；每次評估都取樣，收到轉回時立即重新評估。
- signaling 名單沒有列出房主。Gossip 判定缺席之後持續 `SIGNALING_STALE_AFTER_MS`（30 s）時，signaling 名單視為
  過時，判定不看這一項。

持有房主本人簽署、同房號、同一次接任、原因 `host-left` 且驗章通過的關房時（來自離開通知，或本機發現表記載），
發現表沒有房主這一次接任的有效公告即為缺席，不看送達管道與 signaling 名單；升任時這則關房作為前任關房附在繼任證明。

**房主在線**：斷線後收到房主這一次接任的公告時，成員記下那則公告，重新連上房間的時窗 `HOST_REJOIN_WINDOW_MS`（30 s）從判定在線
起算。時窗過後，發現表有房主這一次接任更晚的有效公告（以簽署者序號比較）時，成員以 `host-unreachable` 離房；沒有更晚的有效公告時，
成員留在確認房主狀態，房主的公告到期時依房主缺席判定處理。

**敲門**：成員在確認房主狀態與等候新房主期間每 `HOST_CHECK_KNOCK_INTERVAL_MS`（5 s）以新的入房嘗試識別敲門，在斷線前的房主與
可試的其他房主之間輪流；第一次出現的可試房主立即敲一次；持有房主卸任的關房而且有可試的其他房主時，只輪流可試的房主。敲門的有效
時間為 `KNOCK_CHALLENGE_VALID_MS`（40 s），手上沒有對方有效的題目時不送。與對象的房間連線受話已收下該房主的 offer、進行中的
期間，該次敲門略過。握手的上限是受話的整體逾時 `ROOM_LINK_TIMEOUT_MS`。房主的發現表收到換了入房嘗試識別的敲門時發出加入事件，房主依 [§6](#6-服務編排room-servicets-roomservice)
的「房主撥號」撥回。

**受話**：確認房主狀態期間，成員同時受話的對象依序為：倒數中收到房主離開通知時，原截止時間之前的
名冊順位 1；可試的其他房主；等候中的預期繼任者（世代加 1）；斷線前的房主。收下 offer 後失敗時立即重新受話，其他失敗隔
`HOST_CHECK_ACCEPT_RETRY_MS`（1 s）。重新入房期間其他受話收下的連線保留，每個受話對象至多 1 條：入房成功、
被拒或受話對象取消時關閉；入房以沒有結果的失敗結束時，依當下的對象重新受話，並依受話順序改用保留的連線重新
入房。

**重新入房時房間不在等待階段**：斷線前的房主以 `join-rejected` 拒絕參賽者重新入房，而發現表有他這一次接任的有效公告時，成員停止
敲門與受話，每次評估依公告記載的房間階段決定：

- 不在等待階段：連線階段為 `awaiting-room`，本機為未準備。等候沒有期限，玩家可自行離開。
- 等待階段、參賽者未滿：重新確認房主狀態並敲門，由房主撥回；已滿：以 `rejoin-rejected` 結束。沒有見過比賽階段的公告時，只採計
  被拒滿 `READY_COUNTDOWN_SEC` 之後收到的公告，而且重新確認一次之後又被拒時以 `rejoin-rejected` 結束。
- 沒有有效公告：重新確認房主狀態。

其他拒絕原因、觀戰者被拒，以及斷線前房主以外的房主拒絕時，不等候公告。

#### 6.1.4 升任（`#promote`）

輪到本機升任時，等待階段（不在倒數）先等本機進行中的成員 presence 改寫結束，上限
`PRESENCE_REWRITE_SETTLE_MAX_MS`（5 s）；倒數中立即升任。升任以前任世代加 1 開房，每則公告附繼任證明
`{ predecessor, predecessorEpoch, roster, rank, takeoverId, predecessorClose?, lineage? }`：前任簽署的名冊、本機在名冊上的順位、
這一次接任的隨機識別、持有時的前任關房，以及前任之前的系譜。由房間連線取得的房主承認帶入新的 HostRoom。開房時本機發現表須已接受本機的繼任公告；沒有接受時以成員身分回到確認房主狀態，沿用進入時的
開始時間與上限，並記下這份名冊（`rosterSeq` 與 `exclusionSeq`），手上的名冊是這份時不升任，等候其他繼任者
或較新的名冊。開房期間離房或有其他房間操作時以 `left` 結束，其餘開房失敗以 `succession-failed` 結束；兩種結束都在 rooms topic 發布
本機的 `room-presence-left`，撤回寫給前任房主的租約，收到的其餘成員據此把下一順位視為預期的繼任者。

升任沿用聊天與頁面訂閱，房間聊天加入一則 `host-changed` 系統訊息。舊的 presence，以及升任時進行中的成員 presence
改寫之後才開好的 presence，都以不發布離開的方式關閉。每位已驗 participant 都從原房主收到以該次 OPAQUE session key
加密的 participant server state；升任者用它與固定 epoch 重開 HostRoom，從未取得 plaintext invitation。名冊上的
其餘成員以 seeded 身分免密重新入房。spectator server state 不進繼任；舊政策受保護時，新房主關閉觀戰並提升
spectator epoch，不降級成公開觀戰。繼任的 HostRoom 沿用原房間狀態的 `vehicleColliderPieceMax` 與 `seriesIndex`。授權通關名單同樣
不進繼任，新 HostRoom 預設空集合；這是權威生命週期邊界，不以 sessionStorage 模擬房主重新載入。

**撥號接回**：開房時已有敲門或成員租約的節點依「房主撥號」撥號；另依名冊順位撥給其餘成員（循環序、不含本機），第一位立即撥、第 k 位
（從 0 起算）在 k × `SUCCESSION_DIAL_STAGGER_MS`（2 s）時撥。沿用倒數時對其餘名冊成員立即全部撥號，並在原截止時間
之前每 `SUCCESSION_COUNTDOWN_REDIAL_INTERVAL_MS`（250 ms）重撥還沒接回的名冊成員，不受撥號失敗後的最短間隔限制。

**倒數中的繼任**：倒數屬 waiting 的鎖定子狀態。升任時下列條件全部成立才以原截止時間恢復倒數：現在早於原截止
時間、完整 `LockedStartPackage` 可重驗、鎖定包的 ReadySet digest 等於斷線前房間狀態的 digest，且排除倒數斷線
名單與前任後達開賽門檻（至少 2 人且為原鎖定 roster 嚴格多數）。前任列入倒數斷線名單與 `preStartDisconnects`；
其他原 roster participant 免密重新掛回 room-control，不重簽 Ready；倒數中不接受新加入者。條件不成立時房間回到
收集階段，全員未 Ready。倒數中收到房主離開通知、名冊順位 1 不是本機的成員，在原截止時間之前同時受話等候順位 1
撥入，不等本機發現表認定順位 1。

#### 6.1.5 重新入房

**重新入房**（`#rejoin`）：以撥入的連線重新送入房請求。入房結果的房號、房主與這一次接任須等於預期，房間設定與訊息
設定須通過檢核，不符時以 `rejoin-rejected` 結束；房主拒絕入房時以 `rejoin-rejected` 結束（拒因為觀戰關閉時以
`spectators-disabled`，為 `identity-in-use` 時以 `identity-in-use`）；拒絕或內容不符的是斷線前房主與預期繼任者以外的房主候選時，參賽者略過他並留在確認房主狀態。逾時、連線關閉等沒有入房結果的失敗回到入房前的連線階段並重新受話。成功後連線階段回到
`active`；房主換人時房間聊天加入 `host-changed` 系統訊息；成員 presence 寫給的這一次接任與入房的不同時，改寫給
入房的房主。

**重新入房後的準備狀態**：入房的房間在倒數中時，本機的準備依鎖定包是否含本機的聲明決定，不重簽。斷線前在倒數、
入房後不在倒數時，本機為未準備。其餘情況，斷線前本機已被接納或聲明在等房主結果時，以新的 membership epoch 經
`setReady` 重簽同一份選擇；重簽被拒時本機維持未準備並解除選車鎖定，由玩家自行再按準備。

**presence 改寫**：重新入房或合併切換成功，而入房的房主這一次接任與成員 presence 所屬的不同時，成員關閉手上的 presence、開啟寫給新
房主的 presence，開啟時即發布成員租約；相同時立即發布成員租約；開啟失敗時每隔 `HOST_CHECK_KNOCK_INTERVAL_MS` 重試，同一房間的改寫依序進行，前一次開啟結束
後才開始下一次。期間又與房主斷線時，確認房主狀態先等進行中的開啟結束：開好的 presence 寫給目前應寫的房主時
直接沿用，其餘情況以斷線前的房主重開。升任開始、以 `identity-in-use` 結束，或離房滿
`PRESENCE_REWRITE_SETTLE_MAX_MS` 之後才開好的成員 presence，以不發布離開的方式關閉；其他需要關閉的 presence 發布
離開，離開送出後改寫才算結束。每次開啟的 presence 各自持有 signaling 連線，開始得最晚的一次作為撥號與受話使用的
presence，關閉時只關閉自己的連線。

#### 6.1.6 房主離開、卸任與關房

關房的原因由房主簽署。房主離開時區分兩種語意（合併時的讓位見 §6.1.7）：`host-left` 表示房主卸任，收端等候名冊順位接手；`room-closed` 表示房內沒有
其他參賽者、房間關閉。房主主動離房與頁面離開都依房內有無其他參賽者（觀戰者不算）決定原因。收端持有房主本人簽署、
同房號、同一次接任且驗章通過的 `room-closed` 時，以 `room-closed` 結束；繼任證明附帶的前任關房只接受 `host-left`。

**頁面離開**：房主的頁面離開（`pagehide`）時，若房間在等待階段（含倒數）且房內有其他參賽者，房主卸任：簽署並送出
`room-close`（`host-left`），對成員與觀戰者送出房主離開通知，名冊順位 1 依關房接手。卸任的房主以成員身分進入確認
房主狀態；此時 presence 沒有寫給的房主，不敲門也不發布租約，收到可試的房主的公告後開始敲門。頁面從 bfcache 回復時由新房主撥回；重新整理後以
一般成員身分重新入房。房內沒有其他參賽者（只有房主，或只剩觀戰者）時，房主關閉房間：簽署並送出 `room-close`
（`room-closed`），通知觀戰者，本機的房間連線以 `room-closed` 結束。比賽中的頁面離開不觸發卸任或關房。成員的頁面
離開由 presence 發布 `room-presence-left`（[peer-discovery.md §6](peer-discovery.md#6-房間發現-api)）。

**自行卸任**：房主在等待階段每 `HOST_CHECK_POLL_INTERVAL_MS` 檢查一次。房內有其他參賽者，而且 Gossip 公告連續發布
失敗滿 `HOST_STEP_DOWN_AFTER_MS`（120 s，等於成員租約時間），或兩次週期檢查之間的實際間隔超過這段時間時，房主
卸任（同頁面離開的卸任）。倒數中不卸任，倒數中發生的間隔記下，倒數結束後處理。房內沒有其他參賽者時不卸任，記下的
間隔一併清除。rooms topic 沒有遠端訂閱者時的發布不算失敗。

**卸任的程序**（`#handOverHost`）：關閉房主 presence 並取得簽署的 `host-left` 關房（presence 沒有回傳時由本機簽署並
寫入本機發現表），對成員與觀戰者送出附這則關房的離開通知，再以成員身分進入確認房主狀態；進行中的合併先取消。
頁面訂閱與聊天沿用。

#### 6.1.7 並存房主的合併

同一房號有兩位房主並存（例如網路分割恢復）時，兩間房合併成一間：先讓輸方全員接好勝方，再一次切換。合併只在雙方都在
等待階段、不在倒數時進行；期間輸方房間照常營運，參賽者的連線階段維持 `active`，可聊天、準備與離房。

**合併方向**：兩位房主由系譜上最近的共同接任分出。方向依系譜、名冊順位、承認與關房紀錄判定（`mergeOutcome`），輸方與勝方使用同一個
函式；兩條系譜都齊全而沒有共同接任時不合併。在位房主的公告有效而且已確認期間，第三方在他簽署讓位、卸任或關房，或公告到期後才
改認（[peer-discovery.md §6](peer-discovery.md#6-房間發現-api)）。

**得知對手**：等待階段不在倒數、本機不在確認房主狀態時，每 `HOST_CHECK_POLL_INTERVAL_MS` 檢查一次發現表的房主候選。
房主有勝過自己的候選時，向其中排在最前、可以再試、公告為等待階段，而且公告人數加上本房參賽者數在其人數上限內的一位合併。
參賽者發現勝過目前房主的候選時，以 `rival-announcement` 把公告轉交給房主，與房主的連線維持不變；每位參賽者每
`ROOM_REANNOUNCE_INTERVAL_MS`（30 s）至多轉交 `ROOM_RIVAL_ANNOUNCEMENTS_MAX`（5）則，同一對手至多一則。

**預接**：

1. 輸方房主每 `HOST_CHECK_KNOCK_INTERVAL_MS` 敲門（有效時間 `KNOCK_CHALLENGE_VALID_MS`），受話等候勝方撥入，送出附
   `staged.group`（房內全部參賽者與輸方公告）的入房請求。收到 `join-staged`，而且房號、賽制設定、釘選檢查點、每車碰撞塊
   上限與人數上限都與本房相同時，預接完成。上限 `MERGE_STAGE_TIMEOUT_MS`（30 s）。
2. 輸方房主對房內其他參賽者送 `merge-offer`。參賽者檢查附帶的公告勝過目前房主，以同樣方式預接勝方，回覆 `merge-ready` 或
   `merge-failed`。預接的連線另外保存，頁面、聊天、準備與名冊維持輸方房間的內容。
3. 房內名單改變時，輸方房主以 `merge-participants` 通知勝方，並請新的參賽者預接。全員完成的上限同為
   `MERGE_STAGE_TIMEOUT_MS`。
4. 全員就緒後，輸方房主凍結本房（保留一般入房請求、不開始倒數、不移出參賽者）並送出 `merge-commit`，等候結果至多
   `MERGE_COMMIT_TIMEOUT_MS`（10 s）。

**勝方**：收到 `staged.group` 時依系譜與承認紀錄檢查，並套用一般入房條件，通過時保留一個合併群組，上限
`MERGE_STAGE_HOLD_MS`（40 s）。一般入房條件不符、密碼驗證失敗，或參賽者的預接請求與保留中的群組不符時，以
`join-verdict` 拒絕；其餘不收的情況以 `merge-abort` 回覆原因。群組存在期間其他人照常入房。收到 `merge-commit` 時確認名單上
每一位都已預接，先簽署含全員的繼任名冊（名冊序號加 1、移出序號不變），再把全員加入成員表，對每一位送出附這份名冊的入房
結果、完整系譜、`host-records` 與房主承認。

**切換**：

- 參賽者收到入房結果，核對完整系譜、房間設定與含本機的名冊後，改以預接的連線留在勝方房間，關閉與輸方房主的連線（不送離開），presence
  改寫給勝方；切換前的準備依 §6.1.5 處理。聊天沿用並加入 `host-changed` 系統訊息。
- 輸方房主收到自己的入房結果後，以參賽者身分留在勝方房間，並簽署原因 `host-yielded`、`yieldedTo` 為勝方的關房，對還在
  本房的參賽者與觀戰者送出附這則關房與勝方公告的離開通知。
- 收到讓位通知時，預接還在的參賽者等候勝方的入房結果至多 `MERGE_COMMIT_TIMEOUT_MS`；沒有預接、等候逾時或預接失敗的參賽者，
  以及觀戰者，以讓位對象為斷線前的房主進入確認房主狀態並重新入房。觀戰者的預接不是合併的條件。

**取消與再試**：預接階段有參賽者接不上、逾時、勝方不收，或任一方離開等待階段、開始倒數時，輸方以 `merge-cancel` 請參賽者放下
預接並解除凍結，兩間房各自維持。對手連不上、逾時或有人接不上時，`MERGE_RETRY_COOLDOWN_MS`（240 s）後再與同一位對手合併；
勝方忙碌時隔 `MERGE_BUSY_RETRY_MS`（30 s）的 1 至 2 倍再試。切換到勝方房間之後，本機在同一房號再成為房主時，冷卻期間不向
同一位對手合併。冷卻與再試時間在離房時清除。

#### 6.1.8 同一身分在另一處使用

**房間工作階段**：入房或建房開始到離房為止是一個工作階段，期間換房主、升任與重新入房沿用同一個。每個工作階段有一個隨機識別，以及
本機單調時鐘上的起點。公告、成員租約、敲門與入房請求都附這個識別與已持續的毫秒數。

**先後的量測**：收到同一身分另一個工作階段的公告、成員租約或敲門時，本機在下一則訊息回帶對方的識別，並立即發布一則。對方的訊息回帶
本機的識別時，本機以自己已持續的時間減去對方的 `ageMs` 作為先後，第一次量測的值固定不變，並以 `leadMs` 告訴對方；兩處都量測到時，
值較大的一處較早開始，相等時識別字串較小的一處視為較早。

**同一間房、同一位房主**：由房主判定，較晚開始的一處取得座位（[§4](#4-房主權威host-roomts-hostroom)「同一身分的座位」）。房主在被換掉的
連線送 `room-exit`（`identity-in-use`，附取得座位的工作階段識別）後關閉，那一處以 `identity-in-use` 結束。較早開始的一處之後
送入房請求時，房主以 `identity-in-use` 回絕。本機寫給同一間房、同一位房主的座位，不依自己對另一處成員租約的量測結束。

**其他情形**（不同的房間、寫給另一位房主，或本機是房主）：本機收到同一身分另一個工作階段的房主公告，或寫給本機座位以外的房主的成員
租約，而且量測判定本機較早開始時，本機的房間以 `identity-in-use` 結束。敲門只用於量測。

以 `identity-in-use` 結束時，presence 以不發布訊息的方式關閉，與房主的連線直接關閉。

#### 6.1.9 觀戰者

觀戰者不在名冊上、不升任；房主缺席時等候新房主，發現表出現新房主後敲門、受話並以觀戰者重新入房。新房主關閉觀戰時
以 `spectators-disabled` 結束。

## 7. Quick Match（既有公開房 discovery）

`RoomService.quickMatch()` 從 `RoomDialerPort.quickMatchRooms()` 取得已驗證的 rooms discovery snapshot，依 [matchmaking.md §3](matchmaking.md) 選出既有公開候選，再走一般 `joinRoom(roomId, { role: 'participant' })`。它不建立房間、不產生 `match-request`／`match-offer`，也沒有預設建房 fallback。加入者沿用該房的每車碰撞塊上限；房間公告不帶上限，候選選擇不依上限篩選，車輛超過上限的玩家照常加入，在 `setReady` 被拒絕。

房主公告只是預篩。HostRoom 收到 participant `join-request` 時先原子保留席次，再進 OPAQUE；成功 commit，錯誤、逾時或 link close release。公告過期或最後一席競爭失敗時，Quick Match 回到 discovery 輪詢。同一房主只保留房號最小的一間作為候選；入房失敗的房號與其房主在 `QUICK_MATCH_JOIN_FAILURE_COOLDOWN_MS`（30 s）內不被選中。

rooms discovery 未接或中途失效回 `errors.p2p.offline`；持續無合格房則到 deadline 回 `errors.matchmaking.timeout`。兩者都不得留下房間、presence 或 reservation（[D-20260802-08](../decisions/D-20260802-08-Quick-Match加入既有公開房.md)）。

## 8. 跨模組對接

| 模組 | 對接 |
|---|---|
| `matchmaking/`（[matchmaking.md](matchmaking.md)）| `Room`／`MatchConfig`／`validateMatchConfig`／`deriveMatchId`／Quick Match 候選選擇／容量 reservation |
| `signaling-service/`（[signaling-service.md](signaling-service.md)）| `performHandshake`／canonical room scope mux／SDP 中繼 |
| `network-sync/`（[network-sync.md](network-sync.md)）| 賽內 mesh 於開賽後另建（等待房 link 與其獨立）|
| `peer-discovery/`（[peer-discovery.md](peer-discovery.md)）| Quick Match 房間公告／presence 租約、scoped Gossip signaling |
| `chat-system/`（[chat-system.md](chat-system.md)）| `acceptChatMessage`／`ChatHistory`／`ChatRateLimiter`／封鎖清單 |
| `pwa-offline/`（[pwa-offline.md](pwa-offline.md)）| `activeMatch` 非空＝賽用資產 pin `race-lock`；`noteMatchOver` 收攤後或收到 `onMatchReleased` 時，`activeMatch` 為空即解除＋延遲 GC，有進行中的比賽時不解除 |
| `bootstrap/` | `room-deps.ts` 真件組裝（dialer／presence／rooms discovery snapshot）；`app-shell` race-lock 接線 |

## 9. 風險與緩解

| 風險 | 緩解 |
|---|---|
| 房主單點（等待房）| 僅 waiting 繼任：房主簽署的繼任名冊決定順位，發現表判定房主缺席後由預期的繼任者以下一個房主世代開房，seededMembers 免密碼補收；`racing`／`settling` 房主無作用（[§6.1](#61-房主繼任)） |
| 無主 link 佔資源 | `attachLink` 10s join-request deadline，未表態＝斷 |
| 中繼聊天偽冒 | 聊天自帶 `SignedPayload`、收端 sender===signer＋限流＋封鎖過濾 |
| quickMatch 開放信任集的大量訊息 | 簽章／簽署者序號／題目回帶／nonce／per-signer 限流；封鎖清單＋版本閘下游過濾 |
