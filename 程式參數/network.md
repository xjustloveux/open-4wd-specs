---
type: registry
domain: ["比賽房間", "版本部署"]
summary: 同步、signaling、節點發現與版本參數
authority: null
slug: null
---

# Network

> 本頁是所列 namespace 的內容權威；[程式參數](../程式參數.md) 只提供導覽。

## 8. `network/sync`（網路同步）

本表是 protocol 綁定常數：任一值改動都可能讓同場 peer 對訊息受理範圍、回滾窗或終局產生不同判斷，須升 protocol major、不協商（[共通規則.md §20](共通規則.md#20-變更流程)）。輸入延遲 D、回滾窗 R 與相關上限由 [D-20261028-03](../decisions/D-20261028-03-輸入延遲有界回滾與模擬Worker.md) 推導，彼此關係由 [共通規則.md §19.2](共通規則.md#192-常數不變式pnpm-run-checkinvariants) 的不變式守門；語意見 [network-sync.md §2–§3](../程式架構/network-sync.md)。catch-up 輸入日誌的兩個衍生上限 `SYNC_INPUT_LOG_MAX_SPAN_FRAMES`（＝`CATCH_UP_OFFER_TTL_FRAMES` ＋ `STATE_BUFFER_MAX_FRAMES`）與 `SYNC_INPUT_LOG_MAX_BYTES`（最壞日誌 wire 長度，現值 617,385 B）由下表常數推導、定義在 wire 編解碼模組，不另列常數。

| 常數                                                 | 值         | 說明                                                                                                                                         |
| ---------------------------------------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `INPUT_DELAY_FRAMES` | 6 | 固定輸入延遲 D：本機在 frame c 取樣的技能事件排到 c+D 才生效；全房同值、不協商（D-20261028-03） |
| `ROLLBACK_FRAME_BUFFER_DEFAULT` | 2 | 輸入可受理／回滾深度基準值 R；過舊 input（`current - 2` 之前）直接丟棄 |
| `ROLLBACK_FRAME_BUFFER_MAX` | 3 | 回滾頓挫上限 R_max（不變式用；R ≤ 此值） |
| `SKILL_INPUT_DELAY_MAX_MS` | 100 | 技能反應延遲上限；不變式 D×1000 ≤ 此值×`FIXED_FRAMERATE_HZ` |
| `NETWORK_ONE_WAY_LATENCY_TOLERANCE_MS` | 133 | 單向網路延遲容忍；不變式 (D+R)×1000 ≥ 此值×`FIXED_FRAMERATE_HZ` |
| `STATE_BUFFER_MAX_FRAMES` | 12 | **StateBuffer 稀疏快照保留時窗（幀）**；只保留距最近一次寫入 12 幀內的前緣／對齊快照，不保證每幀皆有；非一般 input acceptance window；catch-up offer 會複製 pin 對齊候選，不依賴其後續保留 |
| `SNAPSHOT_INTERVAL_FRAMES`                           | 120        | 2 秒                                                                                                                                         |
| `SNAPSHOT_CHECKSUM_BYTES`                            | 32         | SHA-256                                                                                                                                      |
| `MAX_INPUT_EVENTS_PER_FRAME`                         | 4          | chip 技能槽上限；同 skill 每幀至多一筆                                                                                                       |
| `SYNC_SNAPSHOT_MAX_BYTES`                            | 4_194_304 | catch-up 單包上限（4 MiB）：快照＋輸入日誌合計；offer 候選快照須 ≤ 本值減 `SYNC_INPUT_LOG_MAX_BYTES`；不可變形狀以登錄參照寫入快照後公版三場八車最大 1,170,176 B（27.9%，snowy-heavy8 960 幀）（[D-20261028-02](../decisions/D-20261028-02-靜態形狀登錄參照快照.md)） |
| `RACE_MESSAGE_MAX_BYTES`                             | 4_194_688 | race raw packet 解碼前上限（snapshot 加 wire／PeerId／簽章裕度）                                                                             |
| `INGRESS_INPUT_TOKEN_BUCKET_MESSAGES`                | 120        | 依 DataChannel 真 peer、跨 `drain()` 的 input burst token 容量；合法 60Hz 不得誤丟                                                           |
| `INGRESS_INPUT_TOKEN_REFILL_PER_SECOND`              | 90         | input 持續補充率（tokens/s）；高於合法 60Hz，保留傳輸抖動裕度                                                                                |
| `INGRESS_CONTROL_TOKEN_BUCKET_MESSAGES`              | 32         | checksum 與四種 catch-up 控制訊息的獨立低頻 burst 容量                                                                                       |
| `INGRESS_CONTROL_TOKEN_REFILL_PER_SECOND`            | 32         | 低頻控制訊息持續補充率（tokens/s）；不得借用 input 90/s 配額                                                                                 |
| `INGRESS_TOKEN_BUCKET_BYTES`                         | 4_260_224 | decode 前每 peer、跨 `drain()` raw byte token 容量（單一最大 race packet + 64 KiB）                                                          |
| `INGRESS_TOKEN_BUCKET_REFILL_MS`                     | 1_000      | message/byte token bucket 由空補滿時間；呼叫 `drain()` 不重置                                                                                |
| `VERIFIED_QUEUE_MAX_MESSAGES_PER_PEER`               | 256        | 每 peer 驗簽後尚未 drain 訊息數上限                                                                                                          |
| `VERIFIED_QUEUE_MAX_BYTES_PER_PEER`                  | 4_259_840 | 每 peer 驗簽後 queue byte 預算（4 MiB + 64 KiB） |
| `CONTROL_MESSAGE_MAX_BYTES`                          | 262_144    | ordered control DataChannel 的 DAG-CBOR decode 前單包上限                                                                                    |
| `CHAT_MAX_LENGTH`                                    | 500        | 單則聊天 Unicode code-point 上限                                                                                                             |
| `CHAT_MAX_PER_SECOND`                                | 5          | per-sender 聊天 token bucket 每秒上限                                                                                                        |
| `ROOM_CHAT_MESSAGE_CAPACITY`                         | 20         | host 全房聊天每秒 message bucket 容量／補充率；逐成員每秒上限 `CHAT_MAX_PER_SECOND` 在驗章前套用                                                                                                |
| `ROOM_CHAT_BYTE_CAPACITY`                            | 32_000     | host 全房聊天每秒 raw byte bucket 容量／補充率                                                                                               |
| `ROOM_STATE_BROADCAST_BURST`                         | 3          | host 對全房送出房間狀態的一般 bucket 容量；額度用完時的變更合併為補足時的最新一則，房間關閉時立即送出排定中的一則 |
| `ROOM_STATE_BROADCAST_REFILL_PER_SECOND`             | 2          | host 房間狀態一般送出 bucket 的持續補充率 |
| `ROOM_STATE_PHASE_TRANSITION_BURST`                  | 2          | 準備階段（收集、驗證、倒數）改變的房間狀態立即送出的 bucket 容量；排定中的延後送出併入該則，用完時改用一般 bucket |
| `ROOM_STATE_PHASE_TRANSITION_REFILL_PER_SECOND`      | 2          | 準備階段改變的房間狀態立即送出 bucket 的持續補充率 |
| `ROOM_REJOIN_BURST`                                  | 4          | host 對不計入入房嘗試上限的身分以參賽者重新入房的逐身分受理 bucket 容量；等於成員端任一秒內至多建立的受話房間連線數，超過時排隊、補足一則時處理，每個身分至多排一則 |
| `ROOM_REJOIN_REFILL_PER_SECOND`                      | 4          | 重新入房受理 bucket 的持續補充率；等於 1000 / `ROOM_LINK_OFFER_MIN_INTERVAL_MS` |
| `SPECTATOR_MAX_PENDING_OPENS`                        | 8          | host 同時未完成 spectator channel open 的上限                                                                                                |
| `CONTROL_INGRESS_TOKEN_BUCKET_MESSAGES`              | 32         | 每個真實 remote peer 的 control 訊息 burst 容量                                                                                              |
| `CONTROL_INGRESS_MESSAGE_REFILL_PER_SECOND`          | 16         | control 持續訊息補充率；與 race channel 的 catch-up bucket 分離                                                                              |
| `CONTROL_INGRESS_TOKEN_BUCKET_BYTES`                 | 327_680    | 每 peer control raw byte burst 容量（單包上限 + 64 KiB）                                                                                     |
| `CONTROL_INGRESS_BYTE_REFILL_PER_SECOND`             | 262_144    | control raw byte 持續補充率                                                                                                                  |
| `CONTROL_WIRE_VIOLATION_LIMIT`                       | 3          | oversized／非 binary／畸形或 schema 不符累積到此值即關 link、標記 offline                                                                    |
| `CONTROL_RACE_ID_MAX_BYTES`                          | 256        | key announce 的 raceId UTF-8 byte 上限                                                                                                       |
| `CONTROL_APP_TYPE_MAX_BYTES`                         | 64         | app payload discriminator 的 UTF-8 byte 上限                                                                                                 |
| `CONTROL_KEY_ANNOUNCES_MAX_PER_PEER`                 | 8          | 每 peer 早到 key announce 保留筆數；配合固定 32/64-byte key/signature 與 raceId 上限形成總 byte 硬界                                         |
| `ROOM_INGRESS_TOKEN_BUCKET_MESSAGES`                 | 64         | 每條 waiting-room control link 的一般訊息 burst 容量                                                                                         |
| `ROOM_INGRESS_MESSAGE_REFILL_PER_SECOND`             | 32         | room-control 一般訊息持續補充率                                                                                                              |
| `ROOM_INGRESS_TOKEN_BUCKET_BYTES`                    | 327_680    | room-control 在 decode 前的 raw byte burst 容量（256 KiB 單包上限 + 64 KiB）                                                                 |
| `ROOM_INGRESS_BYTE_REFILL_PER_SECOND`                | 262_144    | room-control raw byte 持續補充率                                                                                                             |
| `ROOM_PAGE_BYTES_PER_SECOND_MIN`                    | 32_768     | 計算入房內容送達時限時採用的線路速度（bytes／秒）；一則 `DATA_CHANNEL_MESSAGE_FALLBACK_BYTES` 的訊息以這個速度送完需 2 秒 |
| `ROOM_PAGE_RESEND_MS`                                | 6_000      | 房間連線送出一則分則內容後，沒有收到對端回覆時重送同一則的間隔 |
| `ROOM_EXPENSIVE_TOKEN_BUCKET_MESSAGES`               | 11         | 入房 OPAQUE／join、發現表紀錄、房間狀態、Ready 聲明等高成本 wire 的獨立 burst 容量；成員自 host 收入房至多 5 則（OPAQUE 3、入房結果、發現表紀錄）、房間狀態一般送出 3、準備階段轉換送出 2、關閉時 1，合計 11 |
| `ROOM_EXPENSIVE_MESSAGE_REFILL_PER_SECOND`           | 4          | 高成本 room wire 的持續補充率；不小於房間狀態一般送出與階段轉換送出的每秒補充合計（2 + 2） |
| `ROOM_START_FLOW_TOKEN_BUCKET_MESSAGES`               | 8          | Ready 集合確認、起跑位承諾與揭露、鎖定包、起跑位協議取消與開賽等開賽流程 room wire 的獨立 burst 容量；一次開賽嘗試成員收至多 5 則、房主自每位成員收 3 則；host 送出開賽流程 wire 使用同容量的送出 bucket，不足時排隊、補足時依序送出 |
| `ROOM_START_FLOW_MESSAGE_REFILL_PER_SECOND`           | 4          | 開賽流程 room wire 的持續補充率；host 開賽流程送出 bucket 使用同一值 |
| `ROOM_CHAT_TOKEN_BUCKET_MESSAGES`                    | 20         | 聊天 room wire 的獨立 burst 容量；不小於 host 全房聊天中繼容量 `ROOM_CHAT_MESSAGE_CAPACITY` |
| `ROOM_CHAT_MESSAGE_REFILL_PER_SECOND`                | 20         | 聊天 room wire 的持續補充率；不小於 host 全房聊天中繼每秒補充量 |
| `ROOM_INGRESS_CONSECUTIVE_DROP_CLOSE_THRESHOLD`      | 16         | oversized、畸形或 quota overflow 連續達此數即關閉 link；成功分派會清除此連續計數；聊天 quota 不足的 drop 計入 `ingressStats`，連續計數維持原值                                                             |
| `SPECTATOR_WIRE_MAX_BYTES`                           | 262_144    | source→viewer 非 checkpoint JSON 的 UTF-8 decode 前單包上限                                                                                  |
| `SPECTATOR_REPLAY_WIRE_MAX_BYTES`                    | 5_657_942 | 4 MiB SavedState 的 canonical base64url 加 metadata 裕度；只供 canonical checkpoint prefix |
| `SPECTATOR_CLIENT_WIRE_MAX_BYTES`                    | 128        | viewer→source exact mode-select 的 decode 前單包上限                                                                                         |
| `SPECTATOR_SOURCE_INGRESS_TOKEN_BUCKET_MESSAGES`     | 120        | source→viewer replay/fallback message burst；容許合法 60Hz replay                                                                            |
| `SPECTATOR_SOURCE_INGRESS_MESSAGE_REFILL_PER_SECOND` | 90         | source→viewer 持續 message 補充率                                                                                                            |
| `SPECTATOR_SOURCE_INGRESS_TOKEN_BUCKET_BYTES`        | 6_706_518 | 一份最大 checkpoint 加 1 MiB late-join backlog 的 raw byte burst                                                                             |
| `SPECTATOR_SOURCE_INGRESS_BYTE_REFILL_PER_SECOND`    | 4_194_304  | source→viewer 持續 raw byte 補充率                                                                                                           |
| `SPECTATOR_CHECKPOINT_TOKEN_BUCKET_MESSAGES`         | 1          | 大型 checkpoint 在 UTF-8／JSON 前的獨立 burst                                                                                                |
| `SPECTATOR_CHECKPOINT_MESSAGE_REFILL_PER_SECOND`     | 0.2        | 大型 checkpoint 最快每 5 秒補一個 token                                                                                                      |
| `SPECTATOR_VIEWER_INGRESS_TOKEN_BUCKET_MESSAGES`     | 8          | viewer→source mode-select burst                                                                                                              |
| `SPECTATOR_VIEWER_INGRESS_MESSAGE_REFILL_PER_SECOND` | 4          | viewer→source 持續 message 補充率                                                                                                            |
| `SPECTATOR_VIEWER_INGRESS_TOKEN_BUCKET_BYTES`        | 1_024      | viewer→source raw byte burst                                                                                                                 |
| `SPECTATOR_VIEWER_INGRESS_BYTE_REFILL_PER_SECOND`    | 512        | viewer→source 持續 raw byte 補充率                                                                                                           |
| `SPECTATOR_INGRESS_CONSECUTIVE_DROP_CLOSE_THRESHOLD` | 16         | 任一方向 oversized、畸形或 quota overflow 連續達此數即關閉 spectator link                                                                    |
| `DATA_CHANNEL_MESSAGE_FALLBACK_BYTES`               | 65_536     | SCTP `maxMessageSize` 未知或非法時的單訊息上限（RFC 8841 未宣告 `max-message-size` 的預設值） |
| `DATA_CHANNEL_MESSAGE_SAFE_MAX_BYTES`                | 262_144    | 單訊息安全上限（Chromium 協商值）；實際上限＝min(協商值, 此值) |
| `DATA_CHANNEL_FRAGMENT_HEADER_BYTES`                 | 21         | 分段框標頭：marker `0xff`＋messageId／index／count／totalLength／fragmentBytes 各 u32 big-endian |
| `DATA_CHANNEL_FRAGMENT_MIN_PAYLOAD_BYTES`            | 16_384     | 多段訊息每段（末段除外）最小酬載；限制單訊息段數與標頭放大，協商上限容不下時整筆不送 |
| `DATA_CHANNEL_REASSEMBLY_TIMEOUT_MS`                 | 5_000      | 未完成重組的逾時：control 與 spectator 自首段起；race 自最近一段起（閒置），另受推導常數 `RACE_REASSEMBLY_MAX_DURATION_MS` 總上限（[network-sync.md §6.1](../程式架構/network-sync.md#61-應用層分段)）；＝`CATCH_UP_REQUEST_TIMEOUT_FRAMES` 換算毫秒（不變式） |
| `DATA_CHANNEL_SEND_BUFFER_MAX_BYTES`                 | 16_777_216 | 多段訊息送第一段前 `bufferedAmount`＋全部段長的上限（Chromium 送出佇列 16 MiB 即關通道）；超量整筆不送 |
| `RACE_REASSEMBLY_MAX_BYTES_PER_PEER`                 | 4_259_840  | race 通道每 peer 未完成重組位元組上限＝`VERIFIED_QUEUE_MAX_BYTES_PER_PEER`（≥ `RACE_MESSAGE_MAX_BYTES`） |
| `CONTROL_REASSEMBLY_MAX_BYTES_PER_PEER`              | 327_680    | control 通道每 peer 未完成重組位元組上限＝`CONTROL_INGRESS_TOKEN_BUCKET_BYTES` |
| `SPECTATOR_REASSEMBLY_MAX_BYTES_PER_PEER`            | 6_706_518 | 觀戰 source→viewer 每連線未完成重組位元組上限＝`SPECTATOR_SOURCE_INGRESS_TOKEN_BUCKET_BYTES` |
| `SYNC_REQUEST_COOLDOWN_FRAMES`                       | 120        | 同 peer 成功把完整 snapshot 交給 DataChannel 後 2 秒內不再服務；send false/throw 或回執未交付不啟動 cooldown，保留 pinned offer，由 responder 依 `SYNC_RESPONSE_RESEND_LIMIT` 自動重送同一 request |
| `CATCH_UP_OFFER_ALIGNMENT_FRAMES` | 8 | offer candidate 對齊間隔，與回滾視窗 R 脫鉤；current 相差最多 7 幀的 peers 仍可共享一個 aligned frame；只取已 final（≤ current − R）的對齊幀 |
| `CATCH_UP_OFFER_CANDIDATES`                          | 2          | 每個 requester offer 最多 pin 的已 final 對齊 snapshot 數量；剛過對齊幀後的 R 幀內只有一個合格候選                                           |
| `CATCH_UP_OFFER_TTL_FRAMES`                          | 900        | pinned offer TTL（15 秒 reconnect horizon）                                                                                                  |
| `CATCH_UP_PROBE_TIMEOUT_FRAMES`                      | 60         | signed offer 遺失時的 probe timeout；逾時以**相同 offerId**重送，讓 responder 重用 pinned bytes/hash                                         |
| `CATCH_UP_PROBE_RETRY_LIMIT`                         | 2          | 每個 peer 在 t=60／120 以相同 offerId bounded 重送；t=180 才結束等待且不再送                                                                 |
| `CATCH_UP_PROBE_REPLACE_AFTER_FRAMES`                | 120        | 新且單調 requestId 最早可安全取代舊 attempt 的時間，恰與最後一次重送重合；更早的新 id 與所有 unordered 舊 id 均拒絕                          |
| `CATCH_UP_REQUEST_TIMEOUT_FRAMES`                    | 300        | 完整快照請求的無進展逾時（5 秒）：自最近一次進展（送出請求、傳輸進度心跳、到達、日誌驗簽心跳）起算，分段持續到達或驗簽持續推進即順延；傳輸另受推導常數 `SYNC_RESPONSE_TRANSFER_MAX_STEPS`、驗簽受 `SYNC_LOG_VERIFY_MAX_STEPS` 封頂（[network-sync.md §7.1](../程式架構/network-sync.md#71-state-catch-up重連後對齊) 第 2 步）；逾時先取消 transport pending，再切換下一 voter |
| `CATCH_UP_OFFER_MAX_ENTRIES`                         | 8          | responder 全域 pinned offer entry 上限；同 requester 同 offerId 冪等重送不重複 copy/hash                                                     |
| `CATCH_UP_OFFER_MAX_BYTES`                           | 67_108_864 | 全域 pinned snapshot byte 硬上限（8 × 2 × 4 MiB）；超額 fail-closed |
| `PEER_DESYNC_TOLERANCE_FRAMES`                       | 30         | checksum 等待容差（0.5 秒；逾窗未到 = 該輪缺席、不阻塞多數決）                                                                               |
| `CATCH_UP_MAX_ADVANCE_FRAMES`                        | 900        | 重連 catch-up 快照相對請求幀的最大前跳（15 秒 × 60Hz）；超界回應丟棄，防簽章 peer 以巨幅未來幀凍結／跳過賽程                                 |
| `CHECKSUM_PAST_HORIZON_FRAMES`                       | 150        | 已逾 checksum 週期 120 + 等待窗 30 的舊票丟棄，不得重建票倉                                                                                  |
| `DESYNC_STRIKE_LIMIT`                                | 3          | 連續 checksum mismatch 達此值 → persistent-desync（mismatch 不 rollback；有成員缺席時少數端另行重同步）                                                            |
| `SPECTATOR_BROADCAST_INTERVAL_MS`                    | 100        | 僅精簡 presentation fallback 的 state broadcast 10Hz；deterministic replay 不使用此節拍                                                      |

### 8.1 `network/perf`（效能預算口徑）

非協定常數：不進 wire、快照或 hash，改值不升 protocol；只影響本機效能閘與警告（[D-20261028-04](../decisions/D-20261028-04-效能預算三層口徑.md)）。公式、量測口徑與效能警告判定只寫在 [network-sync.md §8](../程式架構/network-sync.md)。

| 常數 | 值 | 說明 |
| ---- | -- | ---- |
| `PERF_LOW_END_FACTOR` | 2 | 最低支援裝置相對參考機的慢速倍數 k；L0 預算＝T ÷ k |
| `PERF_STEADY_HEADROOM_DIVISOR` | 2 | L1 穩態餘裕除數：P50 每幀實付 ≤ T ÷ 此值 |
| `PERF_ROLLBACK_STUTTER_FRAMES` | 3 | L2 回滾頓挫預算（幀數）：P95 最深回滾事件耗時 ≤ 此值 × T；不除以 k |
| `PERF_SNAPSHOT_BYTES_TARGET_DIVISOR` | 4 | 快照 bytes 目標除數：目標＝`SYNC_SNAPSHOT_MAX_BYTES` ÷ 此值 |

### 8.2 `network/local-policy`（本機處置政策）

非協定常數：只決定本機如何處置自己的落後與重同步，不進 wire、快照或 hash，改值不升 protocol。快進、分 tick 追趕、`front` 夾限、驗簽分片與 WebCrypto 逾時等常數的取捨見 [D-20261029-03](../decisions/D-20261029-03-catch-up分tick追趕與落後端快進.md)。追趕無進展期限、追趕中背景恢復上限與日誌驗簽總上限的取捨見 [D-20261029-04](../decisions/D-20261029-04-catch-up追趕期限驗簽心跳與背景恢復.md)。快進上界（三人以上 D＋R、兩人場 2×`STATE_BUFFER_MAX_FRAMES`）與越窗卡頓轉 catch-up 見 [D-20261030-05](../decisions/D-20261030-05-越窗卡頓改走catch-up.md)，不新增常數。catch-up 依快照傳輸時間順延 `front`、傳輸期間以進度順延請求逾時、`front` 越界不記 misbehavior，同樣不新增 local-policy 常數，傳輸總上限、race 重組總上限與 sync-response 段長為下表的推導常數。

| 常數 | 值 | 說明 |
| ---- | -- | ---- |
| `PERSISTENT_LAG_DEMOTE_FRAMES` | 300 | 嚴格過半且至少兩名遠端的最近 lead > R 連續達此幀數（5 秒）即自我驅逐 `lag-evicted`（不自動以觀戰者重新加入，[network-sync.md §7.3](../程式架構/network-sync.md)）；同值也是 catch-up 追趕的無進展期限：追趕差距連續此數個正常 step 沒有縮小即同樣以 `lag-evicted` 自我退出（[network-sync.md §7.1](../程式架構/network-sync.md#71-state-catch-up重連後對齊) 第 6 步）；不變式：> `STATE_BUFFER_MAX_FRAMES` × 2 |
| `SPECTATOR_REPLAY_RESYNC_LIMIT` | 3 | 觀戰 replay checksum 失配時允許連續重求 checkpoint 的次數；第 4 次連續失配才降級為精簡 fallback，成功對帳一次即歸零（[spectator.md §3](../程式架構/spectator.md)）；不變式：≥ 1 |
| `CLOCK_FAST_FORWARD_MAX_EXTRA_STEPS` | 2 | 落後端快進：每個 render tick 在固定步之外最多追加的步數；嚴格多數 lead 在 (R, 上界] 時啟動，上界三人以上為 D＋R、兩人場為 2×`STATE_BUFFER_MAX_FRAMES`（規則見 [network-sync.md §7.5](../程式架構/network-sync.md#75-幀時鐘偏移與落後端快進)）；不變式：1 ≤ 值 ≤ `MAX_SUBSTEPS` |
| `CLOCK_FAST_FORWARD_STOP_LEAD_FRAMES` | 0 | 落後端快進的停止點：嚴格多數遠端 lead ≤ 此值即停止；比「lead ≤ R」多留裕度（[network-sync.md §7.5](../程式架構/network-sync.md#75-幀時鐘偏移與落後端快進)）；不變式：< `ROLLBACK_FRAME_BUFFER_DEFAULT` |
| `CATCH_UP_CHASE_TICK_BUDGET_MS` | 10 | catch-up 分 tick 追趕：每個 render tick 推進追趕幀的牆鐘預算（毫秒，自 tick 開始計、含本 tick 固定步耗時；至少一幀；[network-sync.md §7.1](../程式架構/network-sync.md#71-state-catch-up重連後對齊) 第 6 步）；不變式：0 < 值 < 1000 / `FIXED_FRAMERATE_HZ` |
| `SYNC_RESPONSE_RESEND_LIMIT` | 2 | catch-up responder 對未交給通道的 sync-response 自動重送同一 request 的次數上限（[network-sync.md §7.1](../程式架構/network-sync.md#71-state-catch-up重連後對齊) 第 3 步）；不變式：≥ 1 |
| `CATCH_UP_MAX_OBSERVED_AHEAD_FRAMES` | 24 | catch-up 參考幀的觀測上限：只採計不超過本機 current＋`CATCH_UP_MAX_ADVANCE_FRAMES`＋此值（現值 current＋900＋24）的遠端觀測；以可 catch-up 的最大前跳為基準再加一個未來窗——只用 current＋此值會讓落後超過約 32 幀的恢復端失去所有觀測（[network-sync.md §7.1](../程式架構/network-sync.md#71-state-catch-up重連後對齊) 第 5 步）；不變式：D+R ≤ 值 ≤ `STATE_BUFFER_MAX_FRAMES` × 2 |
| `CATCH_UP_FRONT_BEHIND_TOLERANCE_FRAMES` | 4 | catch-up `front` 夾限下界：provider 的 front 依本機量得的快照傳輸步數與到達後步數順延後，低於參考幀超過此值即拒收、換下一位 voter（不記 misbehavior；[network-sync.md §7.1](../程式架構/network-sync.md#71-state-catch-up重連後對齊) 第 5 步）。依實測：mesh harness 誠實情境（4、8 人；固定單程 1、2、4、8 幀與 1..6 幀抖動；seed 20..31）的 front − 參考幀最小 −3、最大 +3，取最小值 − 1；sync-response 另加 0..536 幀傳輸時間（3、8 人；固定單程 1..5 與 1..4 抖動）時，順延後誠實差固定延遲恆為 0、抖動 −2..+2，零拒收；保證範圍同 catch-up 後單程抖動 1..6；不變式：1 ≤ 值 < D+R |
| `SYNC_LOG_VERIFY_SLICE_MS` | 4 | catch-up 日誌驗簽分片：每片的牆鐘預算（毫秒，至少一筆），片間讓出主執行緒（[network-sync.md §7.1](../程式架構/network-sync.md#71-state-catch-up重連後對齊) 第 4 步）；不變式：0 < 值 < 1000 / `FIXED_FRAMERATE_HZ` |
| `SYNC_LOG_VERIFY_ENTRY_MAX_MS` | 1.5 | catch-up 日誌驗簽總上限的單筆成本上界（毫秒，[D-20261029-04](../decisions/D-20261029-04-catch-up追趕期限驗簽心跳與背景恢復.md)）：`SYNC_LOG_VERIFY_MAX_STEPS`＝ceil(`SYNC_INPUT_LOG_MAX_ENTRIES` × 此值 × `FIXED_FRAMERATE_HZ` ÷ 1000)（[network-sync.md §7.1](../程式架構/network-sync.md#71-state-catch-up重連後對齊) 第 2 步）。依實測：Firefox 主執行緒 noble 驗 7504 筆 7241 ms（約 0.97 ms／筆），取約 1.5 倍裕度涵蓋分片讓出與主執行緒分時；不涵蓋 Chromium 4× 降頻的 noble（約 2.34 ms／筆）。上限不得長於 offer TTL：快照階段本機照常 step、落後不隨驗簽累加，約束來自各 voter 在 probe 時 pin 的 offer 會在 `CATCH_UP_OFFER_TTL_FRAMES` 後過期；不變式：`CATCH_UP_REQUEST_TIMEOUT_FRAMES` ≤ 換算步數 ≤ `CATCH_UP_OFFER_TTL_FRAMES` |
| `SIGNATURE_VERIFY_TIMEOUT_MS` | 50 | 非同步驗簽逾時：WebCrypto Ed25519 的 import／verify 超過此牆鐘時間（毫秒）未完成即改以 noble 判定（[network-sync.md §7.1](../程式架構/network-sync.md#71-state-catch-up重連後對齊)「驗簽器」）；依據為合法情境最壞的單則 await 往返 P95 約 2.6 ms（低階裝置模擬、7 則同時等待），取約 20 倍裕度；不變式：1000 / `FIXED_FRAMERATE_HZ` ≤ 值 ≤ `INPUT_DELAY_FRAMES` × 1000 / `FIXED_FRAMERATE_HZ` |

**模組層推導常數**：下列值不在 `@open4wd/system-constants`，由上表與 [§8](#8-networksync網路同步) 的常數在模組內推得，改值只能經由改動來源常數。

| 模組常數 | 所在模組 | 推導 | 現值 | 說明 |
| -------- | -------- | ---- | ---- | ---- |
| `SYNC_RESPONSE_RESEND_SPACING_STEPS` | `network-sync/rollback-engine` | `MAX_SUBSTEPS`＋`CLOCK_FAST_FORWARD_MAX_EXTRA_STEPS` | 6 步 | sync-response 第二次起的重送間隔（第一次為下一步）：一個 render tick 至多此步數，間隔必跨 tick，同一 tick（`bufferedAmount` 不會下降）內不會連續用完重送次數 |
| `SYNC_LOG_VERIFY_MAX_STEPS` | `network-sync/rollback-engine` | ceil(`SYNC_INPUT_LOG_MAX_ENTRIES` × `SYNC_LOG_VERIFY_ENTRY_MAX_MS` × `FIXED_FRAMERATE_HZ` ÷ 1000) | 676 步 | sync-response 到達後，日誌驗簽心跳可順延快照請求逾時的總上限（自到達起算）；單一 provider 的驗簽拖延也以此封頂 |
| `CHASE_SUSPENSION_MAX_FRAMES` | `network-sync/rollback-engine` | min(`STATE_BUFFER_MAX_FRAMES` × 2, floor(`VERIFIED_QUEUE_MAX_MESSAGES_PER_PEER` × `SNAPSHOT_INTERVAL_FRAMES` ÷ (`SNAPSHOT_INTERVAL_FRAMES`＋1))) | 24 幀 | catch-up 追趕中背景恢復時可直接延長追趕目標的隱藏幀數上限；後項＝每遠端每幀一則 input、每 `SNAPSHOT_INTERVAL_FRAMES` 幀一則 checksum 時已驗佇列不丟訊息的幀數（253），取較保守的前項；超過即結束追趕、重新 catch-up |
| `CACHE_AHEAD_LIMIT_FRAMES` | `network-sync/race-transport` | `CATCH_UP_MAX_ADVANCE_FRAMES`＋`STATE_BUFFER_MAX_FRAMES` × 2 | 924 幀 | 已驗快取只收不超過本機最近簽出幀＋此值的 input，避免荒謬幀號把整個快取修剪掉 |
| `CACHE_RETAIN_FRAMES` | `network-sync/race-transport` | `SYNC_INPUT_LOG_MAX_SPAN_FRAMES`＋`STATE_BUFFER_MAX_FRAMES` × 2 | 936 幀 | 已驗快取的保留跨度：以已見最大幀往回此值修剪 |
| `SYNC_RESPONSE_TRANSFER_MAX_STEPS` | `network-sync/rollback-engine` | `CATCH_UP_OFFER_TTL_FRAMES` | 900 步 | 完整快照尚未到達時，傳輸進度心跳可順延快照請求逾時的總上限（自送出請求起算）；1.1 MB 級快照約需 0.6 Mbps、單包上限的快照約需 2.3 Mbps 才能在此內傳完；單一 provider 的傳輸拖延也以此封頂（[network-sync.md §7.1](../程式架構/network-sync.md#71-state-catch-up重連後對齊) 第 2 步） |
| `RACE_REASSEMBLY_MAX_DURATION_MS` | `network-sync/mesh` | `CATCH_UP_OFFER_TTL_FRAMES` × 1000 ÷ `FIXED_FRAMERATE_HZ` | 15000 ms | race 通道單一分段訊息自首段起的重組總上限，與 `SYNC_RESPONSE_TRANSFER_MAX_STEPS` 同長；閒置逾時仍為 `DATA_CHANNEL_REASSEMBLY_TIMEOUT_MS`（[network-sync.md §6.1](../程式架構/network-sync.md#61-應用層分段)） |
| `SYNC_RESPONSE_FRAGMENT_PAYLOAD_BYTES` | `network-sync/race-transport` | `DATA_CHANNEL_FRAGMENT_MIN_PAYLOAD_BYTES` | 16384 B | sync-response 的分段酬載上限：超過者即使單包放得下也分段，接收端從第一段到達起量測傳輸時間，第一段自身以外推補足，段愈小外推愈短 |
| `RESYNC_TIMEOUT_MS` | `spectator/join` | 2 × `SNAPSHOT_INTERVAL_FRAMES` ÷ `FIXED_FRAMERATE_HZ` × 1000 | 4000 ms | 觀戰重求 checkpoint 的等待逾時，也是無進度看門狗的停滯門檻（[spectator.md §3](../程式架構/spectator.md)） |

## 9. `network/signaling`（連線握手）

| 常數                            | 值                 | 說明                                                                                                                                        |
| ------------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `HANDSHAKE_TIMEOUT_MS`          | 30_000             |                                                                                                                                             |
| `TURN_TOKEN_TTL_SEC`            | 300                | TURN REST auth 憑證 TTL（signaling 發放、coturn shared secret 驗證；部署資訊 [§4.3](../部署資訊.md#43-turn--stuncoturnopen-4wd-turn-repo)） |
| `TURN_TOKEN_RESPONSE_MAX_BYTES` | 32 × 1024          | client 讀取 `/turn-token` 成功回應的 byte 硬上限；先驗 `Content-Length`，無宣告時逐 chunk 累計，超限立即 cancel                             |
| `PRESENCE_QUERY_MAX_ROOMS`      | 16                 | 快速配對的房主在線查詢（signaling `POST /presence`）一次查詢的房間數上限；等於伺服器端 `PRESENCE_MAX_QUERIES` |
| `PRESENCE_QUERY_TIMEOUT_MS`     | 1_500              | 房主在線查詢等候回應的逾時；同時查詢的所有 signaling 共用同一個期限，逾時的伺服器視為沒有回答                                               |
| `PRESENCE_RESPONSE_MAX_BYTES`   | 4_096              | client 讀取房主在線查詢回應的 byte 上限；先驗 `Content-Length`，無宣告時逐 chunk 累計，超限立即 cancel                                     |
| `PRESENCE_QUERY_REFRESH_MS`     | 5_000              | 同一次快速配對中，同一房號與房主的在線查詢結果沿用的時間                                                                                    |
| `RETRY_MAX`                     | 3                  |                                                                                                                                             |
| `RETRY_BACKOFF_MS`              | [1000, 2000, 4000] |                                                                                                                                             |
| `ROOM_RECONNECT_BACKOFF_MS`     | [1000, 2000, 4000, 8000, 16000, 30000]| 房間在線狀態留在 Gossip 期間，signaling 重新連線的等候級數。每次重試失敗進到下一級，超過級數時沿用最後一級；每次斷線從第一級算起；頁面重新可見時立即重試 |
| `ROOM_RECONNECT_JITTER_RATIO`   | 0.5                | 重新連線等候的抖動比例。實際等候＝該級 ×（1 − 比例 × 亂數），亂數限制在 [0, 1]，等候落在該級的一半到該級之間 |
| `ROOM_RECORD_MAX_BYTES` | 65_536 | `room-record` 紀錄的 JSON UTF-8 上限；等於 `GOSSIP_MESSAGE_MAX_BYTES` |
| `SIGNALING_MESSAGES_PER_MINUTE_PER_CONNECTION` | 1_200 | client 推導送出額度用的伺服器訊息額度；等於 `MESSAGE_RATE_LIMIT_PER_MIN` |
| `ROOM_RECORD_RELAY_WINDOW_MS` | 60_000 | 房間頻道紀錄送出額度的計數窗 |
| `ROOM_RECORD_RELAY_MAX_PER_WINDOW` | 600 | 每條 signaling 連線每窗的房間頻道紀錄送出總額度；伺服器額度的一半 |
| `ROOM_RECORD_PERIODIC_MAX_PER_WINDOW` | 480 | 總額度中給新簽紀錄與可用確認的週期額度；等於總額度減補送額度 |
| `ROOM_RECORD_CATCH_UP_MAX_PER_WINDOW` | 120 | 總額度中給補送的額度；容得下一次重新接上補送 63 個節點，再加 57 個新收件者 |
| `RECORD_CHANNEL_PROBE_INTERVAL_MS` | 5_000 | signaling 可用確認的最短間隔 |
| `RECORD_CHANNEL_PROBE_TIMEOUT_MS` | 5_000 | 可用確認未轉回而判定不可用的時間 |
| `HOST_ABSENCE_CHANNEL_MIN_MS` | 120_000 | 送達管道中斷過時，判定房主缺席前，自最後一次收到房主公告起須累計可用的時間；等於 `ROOM_PRESENCE_LEASE_TTL_MS` |
| `HOST_ABSENCE_CHANNEL_STABLE_MS` | 30_000 | 同一判定中，目前這一段須已連續可用的時間；等於重公告間隔 |

**伺服器端常數（`open-4wd-signaling` repo）**——單一權威在本表；repo 規格檔（[部署資訊/open-4wd-signaling.md §3](../部署資訊/open-4wd-signaling.md)）的 env 表引用之。下表前四個具名常數加上本節 client 表的 `TURN_TOKEN_TTL_SEC`，由 signaling `pnpm check:constants` 透過 `O4_SPECS_DIR` 或 sibling workspace 比對；值 drift hard fail。`MAX_PEERS` 另由 signaling `protocol-limits` 與 client parser 做協定同值檢查，其他列不納入 owner gate：

| 常數                         | 值      | 說明                                                                                                    |
| ---------------------------- | ------- | ------------------------------------------------------------------------------------------------------- |
| `RATE_LIMIT_PER_MIN`         | 60      | 每 IP 每分鐘連線級限流，逾額 429（預設值；部署 env 可調）                                               |
| `PEER_TIMEOUT_MS`            | 90_000  | 成員存活逾時（**唯一時窗旋鈕**）。Node adapter 可由部署 env 調整，ping 間隔派生＝本值 1/3（「容許連丟兩次 pong」不變量）；Cloudflare Worker adapter 不讀 env、固定使用本值，runtime 的 socket 清單中沒有該連線、且距最後存活逾此時窗時回收 |
| `REGISTER_DEADLINE_MS`       | 10_000  | 連線須在此窗內完成 register 否則關閉（固定常數、不開放 env）                                            |
| `MESSAGE_RATE_LIMIT_PER_MIN` | 1_200   | 已註冊連線的訊息級限流（每連線每分鐘）；逾額靜默丟棄不斷線                                              |
| `MAX_PEERS`                  | 64      | 單一 signaling room 的已註冊連線上限；觀戰者 register 亦短暫佔一席，超額回 `room-full`                  |
| `PRESENCE_MAX_QUERIES`       | 16      | `POST /presence` 一次請求的查詢筆數上限                                                                 |
| `PRESENCE_MAX_BODY_BYTES`    | 4_096   | `POST /presence` 請求本文的 byte 上限，超限回 413                                                       |
| `PRESENCE_RATE_LIMIT_PER_MIN` | 30     | `POST /presence` 每 IP 每分鐘次數，逾額 429；與連線級限流分開計數（預設值；部署 env 可調）              |
| `CORS_PREFLIGHT_MAX_AGE_SEC` | 7_200   | `/presence` 與 `/turn-token` 的 `OPTIONS` 預檢回應的 `Access-Control-Max-Age` 秒數                       |
| 傳輸層 maxPayload            | 256 KiB | ws 單 frame 上限＝協定單訊息上限（`MAX_WIRE_BYTES`）同值；超限由 ws 以 1009 關閉                        |

### 9.1 `network/providers`（公開 provider 觀測）

| 常數                                        | 值  | 說明                                                                                                             |
| ------------------------------------------- | --- | ---------------------------------------------------------------------------------------------------------------- |
| `LEDGER_PROVIDER_FAULT_DOMAINS_RECOMMENDED` | 3   | 公開帳本 bootstrap 與健康 pinning 服務的 best-effort 獨立 provider 故障域建議；只供 UI／維運觀測，不構成留存保證 |

### 9.2 `room-runtime`（房主繼任與合併）

時間值都以本機牆鐘計。

| 常數 | 值 | 說明 |
| --- | --- | --- |
| `HOST_CHECK_POLL_INTERVAL_MS` | 1_000 | 確認房主狀態的評估間隔；合併對手、對手公告轉交與房主自行卸任的檢查也用這個間隔 |
| `HOST_CHECK_KNOCK_INTERVAL_MS` | 5_000 | 確認房主狀態、入房改試候選與合併預接期間敲門的間隔；presence 改寫開啟失敗的重試間隔 |
| `HOST_KNOCK_LEASE_TTL_MS` | 10_000 | 寫給指定房主世代的敲門租約的有效時間；＝ 2 × `HOST_CHECK_KNOCK_INTERVAL_MS` |
| `HOST_CHECK_ACCEPT_RETRY_MS` | 1_000 | 受話在收下 offer 之前失敗時，重新受話的間隔 |
| `HOST_REJOIN_WINDOW_MS` | 30_000 | 判定房主在線後重新連上房間的時窗；房主沒有有效公告時，等候接通其他房主、不升任的時窗 |
| `SIGNALING_STALE_AFTER_MS` | 30_000 | Gossip 判定房主缺席持續滿這段時間時，房主缺席的判定不看 signaling 名單 |
| `HOST_CHECK_HARD_LIMIT_MS` | 270_000 | 確認房主狀態的上限；＝ `ROOM_TTL_MAX_MS` ＋ `P2P_MESSAGE_TIMESTAMP_TOLERANCE_SEC` × 1000 ＋ `ROOM_PRESENCE_LEASE_TTL_MS` |
| `PRESENCE_REWRITE_SETTLE_MAX_MS` | 5_000 | 等候進行中成員 presence 改寫的上限：入房時等候同一房號前一個房間的改寫、等待階段升任前等候本機的改寫；到上限時照常入房或升任，之後才開好的 presence 以不發布離開的方式關閉 |
| `SUCCESSION_DIAL_STAGGER_MS` | 2_000 | 新房主依名冊撥給其餘成員的錯開間隔；依名冊順位排列的其餘成員第 k 位（從 0 起算）在 k × 此值時撥 |
| `SUCCESSION_COUNTDOWN_REDIAL_INTERVAL_MS` | 250 | 沿用倒數時，原截止時間之前重撥未接回名冊成員的間隔 |
| `HOST_REDIAL_MIN_INTERVAL_MS` | 5_000 | 房主對同一節點撥號失敗後再撥的最短間隔 |
| `HOST_DIAL_REPLACE_MIN_INTERVAL_MS` | 2_000 | 撥號進行中又收到同一節點的加入事件時，另撥一通取代的最短間隔 |
| `HOST_DIALS_IN_FLIGHT_MAX` | 8 | 房主撥給名冊外節點的同時撥號數上限；實際上限取此值與剩下遠端名額的較小者 |
| `HOST_STEP_DOWN_AFTER_MS` | 120_000 | 房主公告連續發布失敗或週期檢查間隔超過此值時自行卸任；等於 `ROOM_PRESENCE_LEASE_TTL_MS` |
| `ROOM_LINK_TIMEOUT_MS` | 10_000 | 房間連線撥號與受話的整體逾時；入房連不上第一位房主時改試其他候選的期限 |
| `ROOM_JOIN_VERDICT_TIMEOUT_MS` | 10_000 | 成員送出入房請求後等候入房結果的上限 |
| `HOST_ACK_TIMEOUT_MS` | 10_000 | 參賽者入房後房主等候有效房主承認的上限，逾時關閉該連線；等於 `ROOM_JOIN_VERDICT_TIMEOUT_MS` |
| `RECOVERY_CANDIDATES_MAX` | 5 | 確認房主狀態或入房改試候選時，同時敲門與受話的房主候選數上限 |
| `ROOM_RIVAL_ANNOUNCEMENTS_MAX` | 5 | 每位參賽者每 `ROOM_REANNOUNCE_INTERVAL_MS` 轉交對手公告的則數上限；房主收件端用同一上限 |
| `ROOM_MERGE_ID_BYTES` | 16 | 合併嘗試識別的隨機位元組數 |
| `MERGE_STAGE_TIMEOUT_MS` | 30_000 | 一次預接的上限，也是輸方房主預接完成後全員完成預接的上限；等於 `HOST_REJOIN_WINDOW_MS` |
| `MERGE_COMMIT_TIMEOUT_MS` | 10_000 | 輸方送出 `merge-commit` 後等候結果的上限，也是勝方處理的上限；等於 `ROOM_JOIN_VERDICT_TIMEOUT_MS` |
| `MERGE_STAGE_HOLD_MS` | 40_000 | 勝方保留合併群組與參賽者保留預接的上限；＝ `MERGE_STAGE_TIMEOUT_MS` ＋ `MERGE_COMMIT_TIMEOUT_MS` |
| `MERGE_RETRY_COOLDOWN_MS` | 240_000 | 合併失敗或切換之後，與同一位對手再次合併之前的時間；＝ 2 × `ROOM_PRESENCE_LEASE_TTL_MS` |
| `MERGE_BUSY_RETRY_MS` | 30_000 | 勝方忙碌時再次合併的最短間隔，實際等候為此值的 1 至 2 倍；等於 `ROOM_REANNOUNCE_INTERVAL_MS` |
| `HOST_EXCLUSION_REANNOUNCE_MIN_INTERVAL_MS` | 5_000 | 移出序號推進後立即重發公告的最短間隔；期間的推進合併成一次 |
| `QUICK_MATCH_JOIN_FAILURE_COOLDOWN_MS` | 30_000 | 快速配對入房失敗的房號與房主不被選中的時間 |
| `ROOM_EXIT_FLUSH_MAX_MS` | 500 | 房主送出離房通知或入房拒絕後，等通道送完再關閉連線的上限 |

## 10. `network/peer-discovery`（節點發現）

| 常數                                 | 值         | 說明                                                          |
| ------------------------------------ | ---------- | ------------------------------------------------------------- |
| `BOOTSTRAP_DIAL_TIMEOUT_MS`          | 15_000     |                                                               |
| `ROOM_PENDING_LEASE_WAIT_MS` | 30_000 | 先於公告到達的成員租約暫存時間；等於重公告間隔 |
| `ROOM_PENDING_LEASES_MAX` | 64 | 每間房暫存租約的筆數上限；只暫存本機開啟中的房間，超過時捨棄該房最早收到的一筆 |
| `ROOM_PRESENCE_MAX_PEERS` | 64 | 每筆房主紀錄未經佐證、不在繼任名冊上的成員租約上限；滿額時移除最早收錄的一筆 |
| `ROOM_CANDIDATES_MAX` | 64 | 每間房的房主候選份數上限，也是每間房記錄合併再試時間的對手數上限；等於 `ROOM_PRESENCE_MAX_PEERS` |
| `ROOM_SUCCESSION_LINEAGE_MAX` | 4 | 繼任證明附帶的前任之前系譜代數上限 |
| `ROOM_HOST_ACKS_MAX` | 64 | 每間房保存的房主承認份數上限，也是一則 `host-acks` 的份數上限 |
| `ROOM_HOST_ACKS_PER_SIGNER_MAX` | 5 | 每位簽署者保存的房主承認份數上限；＝ `ROOM_SUCCESSION_LINEAGE_MAX` ＋ 1 |
| `ROOM_ANNOUNCE_ACKS_MAX` | 7 | 一則公告附帶的房主承認份數上限；＝ `PLAYERS_PER_RACE_MAX` − 1 |
| `ROOM_TOMBSTONE_RETENTION_MS` | 300_000 | 墓碑自項目到期時間與轉為墓碑當下兩者較早者起的保留時間；＝ 10 × `ROOM_REANNOUNCE_INTERVAL_MS` |
| `ROOM_TOMBSTONES_MAX` | 16_384 | 發現表墓碑總數上限 |
| `ROOM_DISCOVERY_ROOMS_MAX` | 8192 | 發現表房主項目上限；滿額時把未佐證、公告最舊的一間轉為墓碑 |
| `ROOM_FUTURE_TIMESTAMP_TOLERANCE_MS` | 5_000 | 計算公告與成員租約的到期時間時，簽署時戳計入的部分最多超過收到時間的毫秒數 |
| `ROOM_IDENTITY_MARKS_MAX` | 4096 | 沒有任何關聯的身分時戳紀錄筆數上限 |
| `ROOM_IDENTITY_MARK_RETENTION_MS` | 150_000 | 沒有關聯的身分時戳紀錄與離開紀錄的保留時間；＝ `P2P_MESSAGE_TIMESTAMP_TOLERANCE_SEC` × 1000 ＋ `ROOM_PRESENCE_LEASE_TTL_MS` |
| `DIRECT_LOSS_REDIAL_BASE_MS`         | 1_000      | 直接連線全失後重撥的第一級間隔；逐級倍增，等候取該級的一半到全額之間的亂數 |
| `DIRECT_LOSS_REDIAL_MAX_MS`          | 16_000     | 重撥間隔上限                                                  |
| `DIRECT_LOSS_STABLE_MS`              | 16_000     | 接上的連線持續多久才算恢復、退避歸零；等於重撥間隔上限        |
| `DIRECT_LOSS_UNAVAILABLE_AFTER_MS`   | 60_000     | 自這段中斷開始起算，持續中斷時回報一次節點無法使用            |
| `TRANSPORT_LOSS_RECHECK_MS`          | 2_000      | 回報時有進行中的活動，重看是否結束的間隔；比賽結束時立即重看  |
| `CONNECTION_MONITOR_PING_TIMEOUT_MS` | 15_000     | 連線監看單次 ping 的固定逾時；間隔 10 秒                      |
| `DHT_QUERY_TIMEOUT_MS`               | 10_000     |                                                               |
| `DHT_QUERY_SELF_INTERVAL_MS`         | 600_000    | kad-dht `querySelfInterval`；10 分鐘                          |
| `ROOM_REANNOUNCE_INTERVAL_MS`        | 30_000     | 公開房公告／presence 週期刷新間隔；計時器每次觸發都發布，回前景刷新距上次刷新未滿此值時不發布 |
| `ROOM_PRESENCE_LEASE_TTL_MS`         | 120_000    | 公告 lease；涵蓋一分鐘級背景節流的一次漏拍與網路延遲          |
| `ROOM_TTL_MAX_MS`                    | 120_000    | 接收端自報 TTL 生效上限，等於公告 lease                       |
| `TOPIC_RATE_WINDOW_MS`               | 60_000     | 每 authenticated source 的訊息限速窗；rooms 與 signaling 各自計次（初估） |
| `TOPIC_RATE_MAX_PER_WINDOW`          | 30         | rooms topic 每來源窗內上限、逾額丟棄（初估）                |
| `SIGNALING_TOPIC_RATE_MAX_PER_WINDOW` | 252 | 所有 signaling scope 每來源窗內合計上限；7 位對手 × 對戰連線每通單側至多 9 則 × 4，推導見 [peer-discovery.md §9](../程式架構/peer-discovery.md#9-topic-rate-limit)（初估） |
| `GOSSIP_ICE_BATCH_DELAYS_MS` | [50, 250, 1000, 2000] | Gossip 信令合併 ICE candidate 時，同一組依已送則數的等候時間 |
| `GOSSIP_ICE_BATCH_MESSAGES_MAX` | 4 | 每組（對象＋ICE ufrag）至多送出的合併訊息則數；組被淘汰後同一 ufrag 另成新組重新計數，取不到 ufrag 時依送出描述的次數分組 |
| `GOSSIP_ICE_CANDIDATES_PER_MESSAGE_MAX` | 16 | 一則合併訊息的 candidate 筆數上限 |
| `GOSSIP_ICE_BATCH_BYTES_MAX` | 32_768 | 一則合併訊息的 candidate 字串位元組合計上限 |
| `GOSSIP_ICE_BATCH_GROUPS_MAX` | 128 | 每個 signaling session 保留的合併分組上限 |
| `SIGNER_SEQUENCE_RANGE_SIZE` | 256 | 簽署者序號一次向持久儲存預留的數量 |
| `SIGNER_SEQUENCE_LOW_WATER` | 64 | 剩餘的簽署者序號不多於這個數量時在背景預留下一段 |
| `TOPIC_RATE_COUNTERS_MAX`            | 4096       | rooms 與 signaling 各一份 source counter map 的硬上限；滿載時淘汰最久未活動來源 |
| `GOSSIP_SOURCE_STATES_MAX`           | 4096       | per-source replay registry 狀態硬上限；LRU 淘汰               |
| `GOSSIP_NONCES_PER_SOURCE_MAX`       | 64         | 單一 authenticated source 的 replay nonce 上限                |
| `GOSSIP_MESSAGE_MAX_BYTES`           | 65_536     | dag-cbor decode 前的單訊息 64 KiB 上限                        |
| `GOSSIP_GLOBAL_WINDOW_MS`            | 60_000     | 不隨 source LRU churn 重置的全來源固定窗口                    |
| `GOSSIP_GLOBAL_RAW_BYTES_MAX`        | 67_108_864 | 全來源 raw bytes／window；在 dag-cbor decode 前扣額度         |
| `GOSSIP_GLOBAL_RAW_MESSAGES_MAX`     | 4096       | 全來源 raw messages／window                                   |
| `GOSSIP_GLOBAL_VERIFICATIONS_MAX`    | 2048       | 全來源 signature verification tokens／window                  |
| `GOSSIP_PAYLOAD_MAX_DEPTH`           | 8          | room／match／signal payload 巢狀深度上限                      |
| `GOSSIP_PAYLOAD_MAX_ENTRIES`         | 512        | payload 可遍歷 entries 總上限                                 |
| `GOSSIP_STRING_MAX_BYTES`            | 32_768     | payload 單字串 UTF-8 bytes 上限                               |
| `GOSSIP_MULTIADDR_MAX_CHARS`         | 2048       | multiaddr 字串長度上限                                        |
| `GOSSIP_RESOURCE_ID_MAX_CHARS`       | 512        | room／match 資源識別字長度上限                                |
| `GOSSIPSUB_MESH_DEGREE`              | 6          | GossipSub 原生 mesh 目標 `D`                                  |
| `GOSSIPSUB_HEARTBEAT_INTERVAL_MS`    | 1000       | GossipSub 原生 `heartbeatInterval`                            |
| `GOSSIPSUB_SCORE_GOSSIP_THRESHOLD`   | -10        | GossipSub 原生 `gossipThreshold`                              |
| `GOSSIPSUB_SCORE_PUBLISH_THRESHOLD`  | -50        | GossipSub 原生 `publishThreshold`                             |
| `GOSSIPSUB_SCORE_GRAYLIST_THRESHOLD` | -80        | GossipSub 原生 `graylistThreshold`                            |

## 11. `network/versioning`（版本升版）

| 常數                             | 值         | 說明                                                                                                                                                                                                                                           |
| -------------------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PROTOCOL_VERSION_CURRENT`       | `'1.0.0'`  | 尚未公開發版前直接確立的首個基線：current SavedState（零件損毀交易、直接致毀統計、Track Entity intact lifecycle、projectile clearance、route progress、weather scheduler／active descriptors）、strict input/catch-up admission 與 quorum sync |
| `CLIENT_VERSION_CURRENT`         | `'0.1.0'`  | 當前 client 版本                                                                                                                                                                                                                               |
| `RAPIER_VERSION_CURRENT`         | `'0.20.0-open4wd+open4wd.63adb0392edd404e26dd9b7f734440aa6ef37246a04e6733252ac1b59f007e3a'` | 當前 Rapier runtime 完整核心版本（6 版本欄位之 `rapier_version`，與初始化後的 `rapierVersion()` 全等、含內嵌 WASM digest；wire／Ledger 上限 128 UTF-8 bytes，[版本規範.md §1](../版本規範.md)） |
| `DERIVE_LOGIC_VERSION_CURRENT`   | 1          | 當前 derive_logic 版本                                                                                                                                                                                                                         |
| `BUILTIN_ASSETS_VERSION_CURRENT` | 1          | Pre-launch 首發 baseline；目前 candidate 含 LaunchExit 幾何離膛與純視覺碎片 descriptor rebake，正式公開前不保留舊公版 bytes 相容層                                                                                                             |
| `FINGERPRINT_VERSION`            | 1          | 指紋演算法版本（**derive_logic 軸**、隨 client 發版 +1；舊作品鎖原版、跨版本比對一律放行；impl 落點 `src/ugc-fork`）                                                                                                                           |
| `UPDATE_CHECK_INTERVAL_MS`       | 3_600_000  | 每小時檢查升版                                                                                                                                                                                                                                 |
| `UPDATE_FORCE_GRACE_PERIOD_MS`   | 86_400_000 | 24 小時軟性升級寬限                                                                                                                                                                                                                            |
| `VERSION_COLLECT_TIMEOUT_MS`     | 3_000      | 開賽前版本收集的請求重送間隔                                                                                                                                                                                                                   |
| `VERSION_COLLECT_RETRY`          | 1          | 未指定收集時窗時，時窗＝重送間隔 ×（1＋此值）；開賽前收集使用預載時窗（[程式架構/versioning.md §1](../程式架構/versioning.md#1-版本收集協議)）                                                                                                 |

> 上表為 **A 軸 client 版本**。**B 軸資產 schema 的 per-type 最低支援版不是靜態常數**，而是 ledger 衍生的動態值（由 `DEPRECATED_TO_UNUSABLE_THRESHOLD` + 鏈上升級件數推導、單調 ratchet），見 [版本規範.md §19](../版本規範.md) 與 [資料系統.md §4 `AssetVersionDerivedState`](../資料系統.md)。client 僅靜態保有各 schema 版本的映射路徑（供降版本運算）。
