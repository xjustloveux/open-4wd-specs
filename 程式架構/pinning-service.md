---
type: impl
domain: ["版本部署"]
summary: IPFS pinning 自架／管理 API／授權／Cluster／自動 pin
authority: null
slug: null
---

# pinning-service（IPFS Pinning 自架實作）

> **本檔角色**：玩家可自架的 IPFS pinning 服務**實作層** —— TypeScript app 節點（ledger-peer ＋ 管理 API）、Ed25519 簽章驗證、IPFS Cluster 組態、k8s / CI/CD 模板、配額與 rate limit、訂閱帳本檢查點自動 pin（cold partition + P5 退役 unpin）、下架與拒服務（黑名單 / DMCA / Repeat Infringer，[§9](#9-下架與拒服務黑名單--dmca政策權威-dmcamd-5--moderationmd)）。
> 部署面（fork 後手動部署 / 與 ledger 整合）見 [部署資訊.md §3](../部署資訊.md)；安全 header 見 [資安規範.md §7](../資安規範.md) · [security.md](security.md)；退役 / DerivedState derive 規則見 [ledger.md](ledger.md)。對應 **open-4wd-pinning repo（TypeScript，與主專案同語言；帳本語意程式碼自主 repo 逐字 vendored）**；client 端契約見 [interfaces.md §7](interfaces.md)，HTTP adapter 位於 `src/pinning/`（沒有把 server 搬進 client）。Repo 層規格（目錄 ／ 變數 ／CI／ 自架）見 [../部署資訊/open-4wd-pinning.md](../部署資訊/open-4wd-pinning.md)。

## 1. 服務組成

`open-4wd-pinning` 公版 Template repo，部署單元 ＝ 一 pod 三容器：

| 容器           | image                                | 職責                                                                                                                                                                                                                                                                                                                                                                                                |
| -------------- | ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `app`          | 本 repo 唯一自建 image（TypeScript） | **ledger-peer node**（vendored 主 repo 帳本＋peer-discovery＋key-manager 棧）＝OrbitDB peer、libp2p bootstrap 門口（`/wss`＋自訂 DHT、選配 circuit relay）、檢查點訂閱自動 pin（[§7](#7-訂閱帳本檢查點自動-pin)–[§9](#9-下架與拒服務黑名單--dmca政策權威-dmcamd-5--moderationmd)）；**policy-aware API**（`:8000`，[§2](#2-管理-api)）＝簽章管理、root-scoped UGC 讀取、配額、rate limit＋選配 DMCA |
| `ipfs-kubo`    | 上游官方 image                       | 大容量內容倉庫；`:5001` RPC 與 `:8080` gateway 只在 pod／compose network 內，沒有公開 generic gateway                                                                                                                                                                                                                                                                                               |
| `ipfs-cluster` | 上游官方 image                       | 跨節點副本管理（`:9094` API、pod 內）                                                                                                                                                                                                                                                                                                                                                               |

app 為何必須是 TypeScript：檢查點事件走**帳本自身的 OrbitDB 複寫**（[§7](#7-訂閱帳本檢查點自動-pin)），其 entry 語意（Admission 准入、自訂 heads／entry-fetch 協定）只存在於主專案 TS 程式碼；bootstrap 門口需要瀏覽器 transports（`/ws`／`/wss`）與自訂 DHT 協定，同樣只有主專案 libp2p 組態能提供。kubo 是內容倉庫，不具備上述任何一項。

## 2. 管理 API

| Endpoint                           | 用途                | 摘要                                                                                                                                                                                                                                                                            |
| ---------------------------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `GET /provider`                    | 節點能力描述        | UGC read/write、legal notice、counter-notice、transparency 各自分欄；指定代理人登記為營運者自聲明，`safe_harbor_eligibility` 固定 `not-asserted`；可附 UGC／legal／privacy／retention 四類公開政策 HTTPS URL                                                                    |
| `GET /stats`                       | 節點狀態            | `node_id` / `version` / `uptime` / `total_pinned_count` / `total_size_bytes`（logical root bytes）/ `accepting_pins` / `quota_used_bytes` / `quota_limit_bytes`（Cluster roots 引用的唯一 block bytes）/ `available_space_bytes` / `ipfs_cluster_peers` / `last_sync_timestamp` |
| `GET /api/ugc/<root>/blocks/<cid>` | 受控 UGC block 讀取 | `ugc_read` 啟用、root 未 deny、root 的內容不在 DMCA 下架期間、root 有 pin 且 traversal index 包含 cid 才回 raw block；`ugc_read` 關閉＝403 `CAPABILITY_DISABLED`，路徑的 CID 不合格＝400 `INVALID_CID_PATH`，其餘 policy deny、Kubo 回報區塊不在本機＝404 `NOT_FOUND`，其他 Kubo 錯誤＝503 `BLOCK_UNAVAILABLE`（可重試）；`Cache-Control: private, no-store`                                                                                                     |
| `POST /pin`                        | pin 一件作品        | body＝SignedPayload（[§3](#3-簽章驗證與授權)）、payload `{ type:'pinning-pin', cid, category, sizeHintBytes }`；403 `CAPABILITY_DISABLED`（`ugc_write` 關閉）/ `SIG_INVALID` / `NOT_AUTHORIZED` / `BLACKLISTED` / `REPEAT_INFRINGER` / `DMCA_TAKEN_DOWN`、413 `PAYLOAD_TOO_LARGE`（請求本體）/ `PIN_LIMIT_EXCEEDED`（DAG 超過 `sizeHintBytes` 或結構、位元組上限）、422 `INVALID_WORK`（CID 不是一件合格的作品，或與帳本紀錄不同）、429 `RATE_LIMITED`、503 `WORK_RETIRED`（節點帳本記作品為退役，[§8](#8-p5ugc-退役自動-unpin)；可重送）、504 `PIN_TIMEOUT`（逾時，取得 DAG 或 Cluster pin 失敗，或 pin 沒有通過確認，[§6](#6-配額與-rate-limit)；可重送）、507 `QUOTA_EXCEEDED`                                                       |
| `POST /unpin`                      | unpin 一個 CID      | body＝SignedPayload、payload `{ type:'pinning-unpin', cid }`；請求者取消自己那一筆，白名單成員取消整件（[§2.2](#22-請求者集合)）；403 `SIG_INVALID` / `NOT_AUTHORIZED`、429 `RATE_LIMITED`、504 `PIN_TIMEOUT`                                                                                                                                                                                  |

`/pin`、`/unpin` payload 的 `cid` 必須是 CIDv1 的 canonical base32 字串、至多 256 字元，不限 codec 與雜湊；canonical 字串的
定義見 [ledger-admission.md](ledger-admission.md) 〔LEDGER-R-125〕。不符合時，請求在簽章請求的驗證中以 403 `SIG_INVALID` 拒絕；
伺服器不正規化 `cid`。這項判定與 payload 的欄位形狀一起檢查，排在時戳窗、nonce 重放檢查與簽章核對之前。client 送出 pin、unpin 之前
以同一判定檢查 `cid`，不合格時在本地回 `invalid-cid`，不簽章也不送出請求（[interfaces.md §7](interfaces.md)）。

`/pin` 的 `cid` 是作品 CID（[資料系統.md](../資料系統.md) 〔LEDGER-R-127〕）。請求與分享連結都只帶作品 CID，服務由作品根區塊取得內容 CID。
搬運依序判定，每一塊在寫入 Kubo 之前判定完成：

1. `cid` 是 dag-cbor、sha2-256 的 CIDv1；作品根區塊的位元組與 `cid` 相符，並解得出作者與內容 CID。
2. 本機帳本對這個作品 CID 有紀錄時，根區塊的作者與內容 CID 和紀錄相同；沒有紀錄時不比對。
3. 內容依下述的 UGC 內容 profile 逐塊驗證；raw 單塊與 dag-pb 多塊同樣處理。

第 1 項的位元組與 CID 不符、任一內容塊的位元組與 CID 不符，或取不到區塊時回 504 `PIN_TIMEOUT`；raw 單塊超過 1 MiB、DAG 超過 `sizeHintBytes` 或走訪上限（[§6](#6-配額與-rate-limit)）時回
413 `PIN_LIMIT_EXCEEDED`；其餘不成立的情形回 422 `{ error:'INVALID_WORK' }`，包括 dag-pb 根宣告的檔案超過內容 profile 的上限。三者都不送出 Cluster pin、不入帳，並釋放配額保留。判定通過後以作品 CID 送出一筆遞迴 pin，涵蓋作品根區塊與內容。

UGC 讀取的 `<root>` 是已入帳的 pin 的根：以作品 CID 為 root 時供應作品根區塊與內容的每一塊；以內容 CID 為 root 時，這個 CID 自己沒有入帳的
pin 即回 404。

`/pin` 對內容在 DMCA 下架期間的作品（[dmca.md §5.1](dmca.md#51-下架期間的內容) 〔UGC-R-008〕）回 403 `{ error:'DMCA_TAKEN_DOWN' }`，不分 signer 與
category。這項檢查在驗章、授權與 signer 限流之後，接在仲裁黑名單（`BLACKLISTED`）之後：Cluster 已有這個 CID 的 pin 記錄時，以記錄的
`content`（沒有時為 CID 自身）檢查，排在加入請求者之前；沒有記錄時，在 in-flight reservation 之後讀出作品根區塊即以它的內容 CID 檢查，命中時
不把區塊寫入 Kubo 並釋放 reservation，取得完整 DAG 之後、Cluster pin 之前再查一次。pin
通過確認（[§6](#6-配額與-rate-limit)）後、配額提交之前再查一次，命中時不入帳：寫入前 Cluster 沒有記錄時取消這次 pin、同步配額帳；已有記錄時把記錄寫回寫入前的內容，
由下架流程取消。取消或寫回成功時回 403 `DMCA_TAKEN_DOWN`，沒有成功時回 504 `PIN_TIMEOUT`。

公開簽章 API 的 `category` 是封閉詞彙：`'track' | 'part'`；未知值一律以 `SIG_INVALID`
拒絕。`checkpoint`、`derived-state`、`signer-set`、`cold-partition` 等只屬節點內部
`source:'auto'` metadata，不得由 `/pin` 客戶端宣告，也不與公開 API 詞彙混用。
配額拒絕固定回 `507 { error:'QUOTA_EXCEEDED', reason }`，`reason` 為封閉詞彙 `PINNING_QUOTA_REASONS`
（[interfaces.md §7](interfaces.md)）：`'signer-pins'`、`'signer-size'`、`'global-size'` 為超過 signer 的 pin 數、signer 的容量或
provider 全域容量；`'in-flight'` 為同一 CID 已有進行中的配額保留；`'reservation-exceeded'` 為實際量測超過這次保留的量；
`'accounting-unavailable'` 為配額帳不可用。
服務不提供公開 pin inventory 列舉；cluster list 只在節點內供 `/stats`、配額與 reconcile 使用。

`GET /provider` 的 `capabilities.ugc_read` 含 `enabled`、`content_profile`（內容 profile）與 `retrieval`（讀取方式）三層；各鍵、
provider 送出的值與 client 的接受條件只由 [interfaces.md §7](interfaces.md) 定義。provider 只供 root-scoped block API，
`retrieval.car_v1` 固定為 `false`；CAR 組裝與保存由 client 負責。
搬運與量測由根區塊辨識 DAG 的種類：解得出作品根的 dag-cbor 根是作品，其餘 dag-cbor 根是帳本內容，raw 與 dag-pb 根是 GLB 內容。
內容的判定與 client 匯入的 profile 相同（[資料系統.md](../資料系統.md) 〔LEDGER-R-094〕）：raw 單塊至多 1 MiB；dag-pb 根至少兩個 raw、sha2-256 的子塊，最後一塊以外都是 1 MiB，
blocksizes 的總和等於檔案大小，同一個 CID 宣告的大小一致，且根區塊的位元組等於標準編碼。同一個子塊可以在檔案中重複出現。
Kubo 寫入 dag-pb root 使用 `cid-codec=dag-pb`；不合格的 DAG fail-closed。

線上 UGC 讀取順序固定為本機快取 → 玩家／社群 Helia Bitswap（短 timeout）→ 玩家所選
provider 的 root-scoped HTTP API。Provider fallback 的每個 block request 必須同時帶 UGC root；
不得把 raw `/ipfs/<cid>` 視為受 provider policy 控制的候選。每條路徑共用 CID 驗證、回應／
DAG 大小上限與 GLB sanitizer。有限 provider candidates 採 first-valid-wins：transport 2xx 但
區塊 bytes 與 CID 不符只淘汰該 candidate，必須繼續下一個；不可在外層拒絕後提早終止
整組 fallback。GLB sanitizer 驗證的是由已驗 CID 的區塊組回的完整內容：同一 CID 從任何來源取得的
bytes 都相同，sanitizer 拒收時這次讀取直接回報資產不可用。Bootstrap／DHT 只發現 peer，不承載 UGC payload；只有某個
app 實際經 ledger-only Bitswap 供塊、作 Circuit Relay 轉送，或回應 root-scoped API 時，流量才
經該營運者伺服器。初期不強制 Bitswap 排除任何 peer，以[§10](#10-可觀測性與告警)分來源指標
與 relay 上限觀察。

browser client 以有界 HTTP adapter 呼叫：response 上限 64 KiB、預設 5 秒 timeout、
嚴格 JSON shape／CID 驗證；descriptor 的政策 URL 限 2,048 字元、HTTPS 且不得含
credentials／query／fragment，未知鍵一律拒絕。先確認 `GET /provider` 的 UGC write capability，再要求
`GET /stats` 的 cluster peer 數與剩餘空間都大於 0 才算 available。主站與任一 pinning API
可能跨 origin，因此 API 必須以部署 allowlist
處理 CORS 與 `OPTIONS` preflight；禁止用無條件 `Access-Control-Allow-Origin: *`
搭配認證。實作欄位為 env `CORS_ALLOWED_ORIGINS`（逗號分隔）／YAML
`cors_allowed_origins`：只接受明示的 `http(s)://host[:port]` origin，拒絕 wildcard、
credentials、path、query 與 fragment；空值預設不回 CORS header。可信 origin 的
GET／POST 回應逐 request 回顯同一 origin，preflight 只允許 GET／POST 與
`content-type`，且不啟用 credentials。

client 只有在 507 body 同時符合 exact shape、`error:'QUOTA_EXCEEDED'` 與上述封閉 reason
時才保留 `PinningHttpError.reason`；未知、畸形或超過 64 KiB 的 error body 一律只留下
`code:'quota-exceeded'`，不暴露上游 body。403 只在 body 恰為 `{ error:'DMCA_TAKEN_DOWN' }` 時對應
`code:'dmca-taken-down'`，恰為 `{ error:'BLACKLISTED' }` 時對應 `code:'blacklisted'`，其餘 403 為 `code:'forbidden'`。
422 的 body 恰為 `{ error:'INVALID_WORK' }` 時對應 `code:'invalid-work'`，其餘 422 為 `code:'http-error'`。
503 的 body 恰為 `{ error:'WORK_RETIRED' }` 時對應 `code:'work-retired'`，其餘 503 為 `code:'http-error'`。各代碼見 [interfaces.md §7](interfaces.md)。

### 2.1 客戶端的保存請求佇列

主站的 `src/pinning/ugc-preservation.ts` 在作品上傳成功、上傳事件已寫入而無法確認帳本結果、本客戶端成功寫入 `reason: 'unretire'` 的
`UgcMaintenanceEvent`、或作者手動要求保存未退役的作品後，對玩家選定且啟用寫入的每個節點送出 `/pin`：

- **佇列**：請求以作品 CID 為鍵存放在目前身分的 `ugc-preservation` sealed domain（[key-manager.md §5.1](key-manager.md)），
  寫入結束後送出；寫入失敗時輸出診斷並照常送出。服務隨線上世代建立，建立時載入佇列並補送到期的請求；啟用寫入的節點不在既有
  紀錄中時，視為待送出。佇列讀取失敗時輸出診斷，新請求記在記憶體並照常送出，佇列依下述的補送間隔重新讀取；讀取成功後補寫記憶體中
  的請求，同一件作品以記憶體中的紀錄為準。
- **重新要求保存**：各節點的進度重新開始並立即送出，等候補送、已保存與已拒絕的節點都再送一次，較早請求的結果不寫入。退役狀態
  相同、且每個節點都沒有結果時，沿用進行中的請求。
- **作品狀態變更**：帳本收到事件或全量重建後，重新判定佇列中的作品。紀錄帶有退役與否及退役順序標記；與目前狀態不同時，各節點
  的進度重新開始——已保存的作品退役後回到待送出，取消退役後立即送出。
- **送出前檢查**：帳本沒有紀錄、黑名單內或已退役的作品不送出，至多 6 小時後或作品狀態變更時再檢查一次；節點須通過寫入閘門
  （[interfaces.md §7](interfaces.md)）。`sizeHintBytes` 由作品 CID 讀出整件作品後計算（[資料系統.md](../資料系統.md) 〔LEDGER-R-128〕），取作品根區塊與內容所有區塊的位元組數總和，不計重複區塊。
  `/pin` 的逾時為 150 秒，長於節點取得內容的 120 秒時限。
- **結果**：成功記為 `saved`。`blacklisted`、`dmca-taken-down` 與 `invalid-work`（作品不合格，或與節點的帳本紀錄不同）記為 `refused` 並結束該節點的請求，
  保存狀態顯示拒絕與原因，重新要求保存時再送；DMCA 下架結束後由作者手動要求。其餘失敗維持 `pending`，
  第 n 次失敗後等 1 分鐘 × 2^(n−1)、至多 6 小時再補送；包括節點不可寫入、本機暫時取不到完整內容、`work-retired`（節點的帳本把作品記為退役），以及 507 的各個 `reason`。

狀態只反映節點最近一次的回覆，不保證節點持續保存。

### 2.2 請求者集合

一件作品在 Cluster 是一筆 pin，由它的請求者集合與系統自動保存共同持有。metadata 的 `signers` 依加入的先後記下請求保存它的
signer，同一位只記一次；`source: 'auto'` 表示系統自動保存持有這筆 pin，可以與 `signers` 並存。Cluster 以 CID 為鍵整筆覆寫
metadata，每次寫入都帶完整的集合。

- **加入**：Cluster 記錄帶有 `content` 與 `logicalSizeBytes`、已入帳、所連 peer 回報已 pin，而且 `signers` 沒有這位 signer 時，`/pin` 以記錄的
  `logicalSizeBytes` 檢查這位 signer 的配額，把他加在 `signers` 最後，不重新取得內容。記錄的 `logicalSizeBytes` 大於這次簽章的
  `sizeHintBytes` 時回 413 `PIN_LIMIT_EXCEEDED`；配額不足回 507 `QUOTA_EXCEEDED`。簽章、授權、限流、nonce、黑名單與 DMCA 下架期間
  的檢查和新作品相同。
- **完整流程**：其餘已有記錄的情形走取得內容的流程，寫入時把 signer 併入當下的 `signers`，保留記錄的 `category` 與 `source`。同一位
  signer 重送時也走這個流程，`signers` 不變。
- **取消**：`/unpin` 把 signer 移出 `signers`；還有其他請求者，或 `source` 為 `auto` 時，pin 維持。兩者都沒有時取消 Cluster 的 pin。
  白名單成員的 `/unpin`、退役、黑名單與 DMCA 下架取消整筆 pin；白名單成員取消時 Cluster 沒有該 CID 的 pin，視為已取消。
- **DMCA 案卷裡的請求**：作品在 DMCA 下架期間或等待恢復時，請求者記在案卷裡。`/unpin` 同時從每一張案件移除他，之後的恢復不放回；案卷都
  存檔後才回 200。白名單成員的 `/unpin` 移除案卷裡這件作品的全部請求者（[dmca.md §5.1](dmca.md#51-下架期間的內容)）。signer 不在 `signers`、也不在
  案卷裡等待放回時，回 403 `NOT_AUTHORIZED`。同一位請求者的取消完成之前，他對同一 CID 的 `/pin` 回 507 `in-flight`；取消整件時，任何
  signer 對該 CID 的 `/pin` 在取消完成之前都回 507 `in-flight`。
- **系統自動保存**：檢查點 reconcile 自動 pin 的 CID 已有請求者時，保留 `signers` 與 `content`，`source` 為 `auto`、`category` 為自動
  pin 的類別。冷分區沒有被目前的狀態引用時解除自動保存：有請求者時 `source` 為 `api`，pin 維持；沒有時取消 pin。
- **依序變更**：服務對同一 CID 的加入、取消、reconcile 與 DMCA 的變更依序進行，前一個結束後才輪到下一個；寫入新的 `signers` 之前重讀 Cluster 記錄。
  等待 pin 完成的確認包含在內（[§6](#6-配額與-rate-limit)）：確認期間送到的取消與下架在確認結束後處理，至多等 120 秒。
- **寫入結果不明**：對已有記錄的 pin 加入、重送或取消時逾時或 Cluster 失敗，回 504 `PIN_TIMEOUT`；那次 Cluster 請求結束後，配額帳
  依 Cluster 當下的記錄更新；這時讀不到 Cluster 的，帳目維持到下一次處理這個 CID。`/pin` 與請求者的 `/unpin` 處理已入帳的 CID 時，在變更順序內讀 Cluster
  的記錄對齊帳目，再照一般流程處理：沒有記錄即移除帳目，有不帶等待確認標記的記錄即把計費的請求者換成記錄的 `signers`，請求本身被拒絕時也一樣。
  對齊與配額帳重建相同，不判定上限：請求者的用量因此超過個人上限時照樣入帳，用量回到上限以內之前，他新的 `/pin` 以 507 拒絕。
  有進行中的 reservation、或記錄帶等待確認的標記時帳目不動；Cluster 有記錄而沒有入帳的 CID 不在這裡入帳，由 `/pin` 的一般流程或重建處理。案卷沒有在時限內更新完或存檔失敗時，`/unpin` 同樣回 504。
  取消可能在回 504 之後才在背景生效。請求者重送時，取消已生效回 403 `NOT_AUTHORIZED`；請求還在 `signers` 或案卷裡時再次取消，
  成功回 200。白名單成員重送時再次取消整件。

metadata 以 query string 送往 Cluster REST API，一件作品能記錄的請求者人數受 Cluster 的 `max_header_bytes` 限制；公版範本以
`CLUSTER_RESTAPI_MAXHEADERBYTES` 設為 1048576。Cluster 拒絕過長的寫入時，`/pin` 回 504 `PIN_TIMEOUT`，既有的 `signers` 與 pin 維持。

## 3. 簽章驗證與授權

`/pin`／`/unpin` 的 body 是 [key-manager.md](key-manager.md) 的 **SignedPayload** 的 JSON wire 形 `{ payload, timestamp, nonceHex, signer, signatureHex }`（nonce 與簽章以十六進位字串攜帶），簽章 message＝`sha256(dagCbor.encode({ nonce, payload, signer, timestamp }))`，其中 `nonce` 是 `nonceHex` 解出的位元組（`buildSignedMessage` 同式；驗章直接用 vendored key-manager，與 client 端位元組相容天生成立）。防護三件套：

- `payload.type`（`'pinning-pin'`／`'pinning-unpin'`）＝ 域分隔，pin 簽章不可重放為 unpin；
- `timestamp` ±30 秒窗（與協定時戳容忍窗同源常數）；
- `nonce` 去重（記憶體、TTL＝2× 窗；重啟後窗外請求由時戳擋）。`(signer, nonce)` 在簽章驗證與授權都通過後收錄；同一對已收錄或快取滿載時該請求回 `403 SIG_INVALID`。

授權 ＝ 兩模式**聯集**（兩者皆未設 ＝ 拒所有 API pin；[§7](#7-訂閱帳本檢查點自動-pin) 的自動 pin 不受影響）：

```yaml
# config.yaml
auth:
  authorized_signers: # 模式一：靜態白名單（公開 PeerId）
    - "12D3KooWMainProject..."
    - "12D3KooWCommunity1..."
  reputation_threshold: 650 # 模式二：信譽 ≥ 閾值自動授權（缺省＝停用）
```

信譽讀**節點自己 derive 的 DerivedState**（[reputation.md](reputation.md) · [ledger.md](ledger.md)）——app 本身就是帳本 replica，不依賴任何外部服務。

## 4. IPFS Cluster 組態

```jsonc
// service.json
{
  "cluster": {
    "secret": "<secret>",
    "replication_factor_min": -1,
    "replication_factor_max": -1,
  },
  "ipfs_connector": {
    "ipfshttp": {
      "node_multiaddress": "/dns4/kubo/tcp/5001",
    },
  },
  "consensus": { "crdt": { "cluster_name": "open-4wd-pinning" } },
}
```

> **注意 cluster replication 與 provider 故障域不同層**：現行 template 的 `replication_factor_min/max` 為 `-1/-1`，表示在該 pinning cluster 的所有現有 peers 配置內容；[protocol.md §5](../程式參數/protocol.md#5-protocolledger鏈與多簽) 的 `LEDGER_PROVIDER_FAULT_DOMAINS_RECOMMENDED: 3` 是跨獨立 provider 故障域的 best-effort 可得性建議。前者是 cluster 配置，後者只是 UI／營運觀測；兩者都不是永久留存或恢復保證。

kubo 另設 Peering 指向同 pod 的 app 節點；app 的公共 Bitswap store 只使用全新的
`ledger-blocks` 目錄，pin ingestion 從 mesh 取回的 UGC 不回填該 store，而是由 app 驗證後直接
block put Kubo（[§7](#7-訂閱帳本檢查點自動-pin)）。公版固定
`KUBO_ROUTING_TYPE=none`、清除 public bootstrap、停用 mDNS／NAT traversal／relay，僅使用明示
Peering；gateway 設 `NoFetch=true`，且不由 Docker host、Kubernetes Service 或 Ingress 公開。
另行開放 public Kubo／generic Bitswap 的 deployment 不屬本 provider descriptor 的受控供應面。

app 對 Cluster 與 Kubo 的每個請求都有內建時限。從送出到讀完回應本體的總時限：Kubo `block/stat` 10 秒、`block/put` 與
`block/get` 30 秒、`repo/stat` 60 秒；Cluster 單筆操作（`pin`、`unpin`、單一 CID 的查詢）與 `peers` 30 秒。`GET /pins` 的回應
隨 pin 數成長，時限以間隔計：從送出，或從上一次收到回應資料起，連續 120 秒沒有收到資料。時限不經設定調整。呼叫端帶有中止訊號時與時限合併，任一個先觸發就中止請求。時限到了即中止連線；
這時仍在等回應，或在讀取需要內容的回應本體時，以點名服務、操作與時限的錯誤失敗。不需要內容的回應本體（Cluster `pin`、
`unpin` 的 2xx 回應、單一 CID 查詢的 404 回應與 Kubo `block/stat` 的回應）讀到結尾，狀態碼已到而本體在時限內讀不完時
依狀態碼完成；其餘非 2xx 回應的本體在時限內讀不完時，以帶狀態碼的錯誤失敗。

## 5. k8s / CI/CD 模板

公版 k8s 範本固定 `replicas: 1`，單一 pod 含 3 容器：`ipfs-kubo`（:5001 API /
:8080 Gateway / `:4101` Swarm；避開同 netns 的 app listener）、`ipfs-cluster`（:9094/:9095/:9096）、`app`
（:8000 管理 API、:4001/ws libp2p 監聽；同 pod 預設以
`CLUSTER_API_URL=http://127.0.0.1:9094`、`KUBO_API_URL=http://127.0.0.1:5001`
互連）；掛 `ipfs-pvc`(100Gi) + `cluster-pvc`(10Gi) + **`app-pvc`**
（blockstore／datastore／orbitdb log／dmca-notices）。三顆 PVC 皆為 ReadWriteOnce，
不可直接提高 Deployment replicas；真正多節點需改為每副本獨立 volume（例如
StatefulSet＋volumeClaimTemplates）並另設路由，非本公版範本範圍。`Service`／ingress
的標準 Ingress 只公開 policy-aware API（→8000）；libp2p `wss`（app :4001）刻意不放進
這份 HTTP Ingress。維運者須依 controller 明示選擇一條 TCP 路線：nginx-ingress 在 controller
層設定 `tcp-services` ConfigMap 並開對應 Service port；以獨立 LoadBalancer／NodePort Service
公開 4001 並使用另一個 port／子網域；或使用 Traefik 等 controller 專屬的 TCP ingress CRD。
三者都須另行配置 TLS 與 `/wss` multiaddr，不能把標準 HTTP Ingress 描述成已經公開 wss。

Base Compose／Kubernetes 不硬編 CPU／RAM requests/limits。Repo 必須提供 opt-in Compose
resource override、Kustomize sizing overlay 與量測 runbook；範例值只供複製後依 pinset、合法最大
DAG、並行量、gateway／bootstrap／relay／routing 角色實測調整，不構成公版容量保證。Kubo
`GOMEMLIMIT` 管整個 Go process；`Swarm.ResourceMgr.MaxMemory` 只管 libp2p，不得混稱。

CI/CD 管線（build ／ secrets 注入 ／ 部署 ／ smoke ／ 回滾）**以 [../部署資訊/open-4wd-pinning.md §4](../部署資訊/open-4wd-pinning.md) 為權威**（repo 層）；本節只留 k8s 部署形狀。

## 6. 配額與 Rate Limit

```yaml
quotas:
  per_signer_max_pins: 10000
  per_signer_max_size_gb: 50
  global_max_size_tb: 0.0625
```

per-signer 件數與 logical 用量的事實來源是 Cluster pin metadata（每筆 pin 記 `signers`（[§2.2](#22-請求者集合)）／
`category`／`logicalSizeBytes`／`source:'api'|'auto'`，大小欄位只有 `logicalSizeBytes`；作品的 pin 另記
內容 CID `content`，值由量測作品根區塊得到）；provider-global
physical 用量則以「目前所有 Cluster roots 引用的唯一 Kubo blocks」為權威。啟動時列出 roots、
逐一量測完整 DAG 並建立記憶體引用索引，之後在 pin/unpin 成功後增量維護，零獨立資料庫。

- pin、請求者集合與配額都以作品 CID 為鍵，每件作品各有一筆遞迴 pin。Kubo 的 GC 保留由任一個遞迴 pin 的根可達的區塊，因此兩件作品共用內容時，
  退役、進黑名單、DMCA 下架或請求者全部 `/unpin` 而取消其中一件的 pin 之後，另一件的 pin 涵蓋整份內容。
- 沒有任何 pin 可達的區塊在營運者執行 Kubo GC（`ipfs repo gc`）時移除；公版部署範本不啟用自動 GC。GC 在沒有進行中的
  pin（`/pin` 請求、檢查點 reconcile 的自動 pin 與 DMCA 恢復）時執行：GC 移除進行中的 pin 的區塊時，`/pin` 回 504 `PIN_TIMEOUT`、
  重送時重新取得內容；自動 pin 記為警告、由 reconcile 重試；DMCA 下架期間與恢復中的作品沒有 pin，它的區塊被移除後恢復結果為
  `absent`（[dmca.md §5.3](dmca.md#53-恢復法律狀態與資源狀態)）。
- per-signer 件數與容量使用完整 DAG 的 logical referenced bytes：一件作品計一筆，位元組數含作品根區塊，DAG 內重複的區塊計一次；
  兩件作品共用內容時各計完整的量。一件作品對 `signers` 的每一位各計一筆與完整的量，某一位取消後只退回他的那一份；
  系統自動保存不計任何 signer 的配額。加入或取消請求者不改變 provider-global 用量。
- provider-global 配額是所有 roots 的 block CID 聯集大小總和；跨 root shared child 只計一次，
  任一 root unpin 不會釋放仍被其他 root 引用的 bytes，最後一個引用解除才扣除。API、checkpoint
  reconcile 與 DMCA restore 共用同一 admission，Cluster pin/unpin 成功後才更新引用索引。
- 每個 root 在引用索引中的 physical 量是完整 DAG 逐塊實量依 CID 去重後的總和，由入帳時的 block
  清單算出，不寫進 metadata。API pin、checkpoint reconcile 與 DMCA restore 的 reservation 以同一算法
  計算 physical 提案；DMCA 恢復嘗試呼叫 Cluster pin 時重新量測完整 DAG，以量測的 logical 與作品的 `content` 寫入
  metadata。同 CID replacement 先移除舊引用再套新實量。
- 配額帳入帳一個 root（同 CID 取代時在寫入完成後算一次）、移除某個 root 的帳目，或重建完成換帳
  之後，每筆進行中的 reservation 對 signer 件數、signer logical 與 provider-global 的增量都依變動後
  的帳重新計算。
- `total_size_bytes` 是目前 root logical bytes 合計；`quota_used_bytes`／`quota_limit_bytes` 與
  `accepting_pins` 是 provider-global unique referenced block 帳本。`available_space_bytes` 則是 Kubo
  repo 容量訊號，兩者不可混稱。
- unique referenced blocks 仍不是 Kubo 即時磁碟占用：GC 前未 pin cache 與非本服務資料不計入。
  部署必須維持 `app global quota < Kubo StorageMax < volume/filesystem capacity`，三者一起調整並
  替 repo metadata、未 pin cache 與 GC 保留 headroom。範本一致起點為 64 GiB < 80 GB < 100 Gi，
  不是容量保證；`StorageMax` 也不是 filesystem hard quota。

Cluster pin 列表不可讀、任一不帶等待確認標記的 root 在 Kubo 的 DAG 不完整或量測失敗時，服務照常啟動，配額帳標成
不可用：新 pin／auto pin／restore reservation 一律 fail-closed，`accepting_pins=false`；unpin 與
DMCA takedown 保持可用。配額帳只由完整重建恢復可用，不得以空帳本繼續收件。重建由 Cluster 與
Kubo 完整重做一次，時機有三個：服務啟動時一次；啟動時那一次重建失敗、配額帳不可用期間，服務依 2 秒起
每次加倍、上限 60 秒的間隔自行重試重建，沒有次數上限，配額帳恢復可用即停，這項重試與檢查點無關，
本機尚無檢查點的服務同樣進行；檢查點 reconcile 的每次嘗試開始前配額帳仍不可用時也先重建一次
（[§7](#7-訂閱帳本檢查點自動-pin)）。兩處的重建重疊時只進行一次。重建成功即恢復可用，
管理 API 的 pin 與 restore 不需要其他動作就跟著恢復；重建失敗時維持不可用。

**〔VERSION-R-001〕** 超 `per_signer_max_pins`、per-signer logical 或 provider-global unique referenced block bytes 即拒。
HTTP rate limit 由兩個 token bucket 並行：讀 body 前先依 TCP remote IP 限制；授權通過後再依
signer 身分限制（pin 與 unpin 各一個桶，只由已授權的請求扣除），身分層與來源 IP 無關。兩桶各有獨立 `capacity`／`refill_per_sec` 設定，
逾額皆回 429。

`sizeHintBytes` 是簽章涵蓋的**正整數、完整 DAG logical bytes 硬上限**，不是可低報的估值。
流程固定為：仲裁黑名單與作品退役檢查 → 查 Cluster 的 pin 記錄，配額帳已入帳時依 [§2.2](#22-請求者集合) 重讀並對齊帳目 → 既有 pin 記錄的 DMCA 下架期間檢查 → 同一 CID 有進行中的 reservation 時不分 signer 回 507 `in-flight` → 已保存的作品加入請求者（[§2.2](#22-請求者集合)，成立時到此結束）→ 以提案的最壞情況做 in-flight reservation（signer logical 為 `sizeHintBytes`，同一 signer 重送時只計超出配額帳中該 CID 已入帳 logical 的部分；physical 為
該 CID 的 Cluster pin metadata `logicalSizeBytes`（沒有記錄、或記錄缺 `logicalSizeBytes` 時為 0）加上 `sizeHintBytes`，provider-global 額度只計這個值
超出配額帳中該 CID 已入帳 physical 的部分）→ 沒有通過確認的記錄、配額帳卻在上述重讀之後入帳或保有這個 CID 時，釋放 reservation、回 507 `in-flight`，不送 Cluster pin → 有界搬運（讀出作品根區塊即檢查內容的 DMCA 下架期間，完整取得後再查一次）→ 以
`logicalDagBytes` 與完整 block 清單逐塊實量複查（實量的 logical 與依 CID 去重的 physical 都不得超過
reservation）→ 取得該 CID 的記錄變更權，再查一次仲裁黑名單、作品退役與 DMCA 下架期間 → Cluster pin → 確認 pin 完成 → 再查一次 DMCA 下架期間 → reservation 原子轉正式 metadata 與引用索引。不同 CID 的並行 reservation 會互相占額度；同 CID 同時只允許
一筆。超限、逾時、實量複查或 Cluster 失敗均不入帳並釋放 reservation；超限與實量複查失敗發生在送出 Cluster pin 之前，逾時與 Cluster 失敗依下述處理；
先前已寫入但未 pin 的 Kubo blocks 只屬可由 repo GC 淘汰的 cache。
Cluster pin 之後的 DMCA 複查命中時，依 [§2](#2-管理-api) 取消或寫回記錄、回應並釋放 reservation。
**確認 pin 完成**：Cluster 的 `POST /pins/{cid}` 寫入共享狀態即回應，由 tracker 請 Kubo 遞迴 pin；Kubo 完成 pin 之後，GC 保留它的區塊。
服務每 250 毫秒以 `GET /pins/{cid}?local=true` 查所連 Cluster peer 的狀態，`peer_map` 至少一筆且全部為 `pinned` 時為已 pin；
之後向 Kubo 以離線語意逐塊查詢完整 DAG 的每一塊，全部在本機才通過。第一次查詢的結果不是已 pin 時，開始等待之前先逐塊查詢一次。
有區塊不在本機、查詢失敗或等到時限時沒有通過。`/pin` 的等待計入這次請求的整體時限；檢查點 reconcile 的自動 pin 與 DMCA 恢復
每筆至多等 120 秒。三者都在通過之後才入帳；加入請求者時只查所連 peer 的狀態，回報 `pinned` 才加入，其餘走完整流程並等待確認。自動 pin 沒有通過時記為警告，
依 [§7](#7-訂閱帳本檢查點自動-pin) 重試；DMCA 恢復沒有通過時依 [dmca.md §5.3](dmca.md#53-恢復法律狀態與資源狀態) 重試。
等待期間持有這個 CID 的變更順序（[§2.2](#22-請求者集合)）：同一作品的 `/unpin`、退役、黑名單與 DMCA 下架的取消在確認結束後處理，上限為上述的 120 秒。

確認以所連 peer 的本機狀態為準，因此這個 peer 必須保存每一筆 pin：`replication_factor_min`／`replication_factor_max` 為 `-1`
（[§4](#4-ipfs-cluster-組態)），或分配結果固定包含這個 peer。分配到別的 peer 而本機狀態為 `remote` 的 pin 沒有通過確認。

**等待確認的標記**：寫入前 Cluster 沒有這個 CID 的記錄時，pin 以 `unconfirmed` 為 `true` 的 metadata 寫入，通過確認後以 `unconfirmed` 為 `false` 的
metadata 再寫入一次，之後入帳。讀取時只有值為 `true` 算帶標記，`false`、其他值與沒有這個欄位都是不帶標記。帶標記的記錄不算已保存：加入請求者、重送與自動 pin 都把它當成沒有記錄，不沿用它的 `signers`。
寫入前已有通過確認的記錄時，直接以新的 metadata 寫入，不帶標記。每次寫入都送出 `signers`，沒有請求者時為空字串，讀取時視為沒有請求者。

逾時、Cluster pin 失敗或沒有通過確認（都回 504 `PIN_TIMEOUT`）時，若 Cluster pin 請求已經送出、且這個 CID 在寫入前沒有 pin 記錄，服務先回應，再等這個
pin 請求結束後以 unpin 取消（Cluster 回 404 視為已取消），並移除配額帳中的這個 CID；進行中的重建不載入這筆。自動 pin 以同一方式取消這次新建的記錄。這次請求不入帳，reservation 在這一步結束後才釋放，
這段期間同一 CID 的 pin 以 507 `in-flight` 拒絕。寫入前已有記錄時不取消，配額帳依 Cluster 當下的記錄更新。取消失敗時記警告並登記這個 CID，
由背景依 2 秒起每次加倍、上限 60 秒的間隔重試取消，沒有次數上限，全部取消後停止。

**沒有完成的 pin 的取消**：取得這個 CID 的變更順序之後讀 Cluster 的記錄決定；有進行中的 reservation 時這一輪略過。

- 記錄帶標記 → 取消，不看配額帳是否可用。寫入到確認結束全程持有變更順序，所以這時讀到的標記屬於沒有完成的 pin。
- 記錄不帶標記、已入帳 → 這個 CID 已由後來的 pin 保存完成，維持 pin 並移除登記。
- 記錄不帶標記、配額帳可用而沒有入帳 → `unconfirmed` 為 `false` 的寫入已生效而回錯誤，取消。
- 記錄不帶標記、配額帳不可用 → 維持 pin 與登記，重建之後再判定。

登記只在記憶體。配額帳重建列出 Cluster 的 pin 時，把帶標記的記錄登記並先取消一次，不量測也不載入；取消失敗的由背景重試，這次重建照常進行。
服務在確認期間停止而留下的 pin 因此在下一次啟動時取消，它的區塊是否還在本機不影響重建。不帶標記的記錄都通過過確認，
有區塊讀不到時不取消，這次重建失敗、依上述間隔重試。

所有搬運（含 checkpoint reconcile）共用硬界：預設 logical bytes 2 GiB、
4,096 blocks、graph depth 128、每 block 1,024 links、decoded IPLD container nesting 64；API
的 byte 上限另取 `min(sizeHintBytes, 2 GiB)`。超 byte 會在該 block 寫入 Kubo 前停止；
AbortSignal 於來源讀取、CID 驗證、Kubo 查詢／寫入等非同步步驟邊界檢查。`GET /stats` 直接讀
啟動全量重建、之後增量更新的 quota snapshot，不因公開查詢掃描整份 Cluster pinset。

## 7. 訂閱帳本檢查點：自動 pin

**機制**：定稿公告 `ledger-checkpoint-certificate`（`LedgerCheckpointCertificateEvent`）沒有獨立廣播頻道——它與其他永久事件一樣走**帳本自身的 OrbitDB 複寫**（gossipsub topic＝ 帳本 address、自訂 heads／entry-fetch 協定、Admission 准入）。app 節點以 vendored 帳本棧作為真 OrbitDB peer 同步事件鏈，定稿公告（薄指標：本體 CID `checkpointCid`＋ 附 signer 的憑證簽章 `{ signer, sig }[]`，至少 quorum 份，[ledger-checkpoint.md §3](ledger-checkpoint.md)〔LEDGER-R-106〕）經採納路徑驗證後，觸發 reconcile，pin 三類資料：

1. **檢查點本體** — `checkpointCid`、`checkpoint.derived_state_cid`、`checkpoint.signer_set_cid`
2. **Cold match partitions** — 從 `DerivedState.coldMatchPartitions` 解出每個 quarter 的 partition CID 全 pin
3. 掃描 Cluster 現有 pin，只對 `source:'auto'` 且 `category:'cold-partition'` 的服務自動 pin
   比對目前 `coldMatchPartitions`；對沒有被引用的舊 CID 解除自動保存，沒有請求者時 unpin（[§2.2](#22-請求者集合)；正常只在 partition 併入更大
   區間或 P5 退役才消失）。API pin、其他 auto 類別與缺少完整 metadata 的記錄一律不碰。

**採納模式**：帳本檢查點採納分兩級——`full-refold`（驗證者語意：驗多簽後以全域
applier registry 重摺整窗、逐位比對 derived state；主 repo 客戶端預設）與
`quorum-follow`（跟隨者語意：驗多簽 quorum→ 解碼 checkpoint 內 derived state→ 自採納
state 讀取下一 epoch `governanceSigners` 鏈式推進信任根；epoch 單調 ＋prev checkpoint
鏈接連續性防回滾）。**pinning app 已明確接用 `quorum-follow`**；主 repo 客戶端仍以
`full-refold` 為預設。領域事件窗 E2E 必須讓產生端具備 replica 未載入的 reducer，並證明
replica 採納 canonical state 與觸發 auto-pin，避免退回「兩端剛好同 registry」的假通過。
信任根由部署 config 的 `GOVERNANCE_SIGNERS`、`LEDGER_NETWORK_LABEL`、`LEDGER_CHAIN_GENERATION` 提供，世代大於 1 時另含 `LEDGER_INITIAL_CHECKPOINT_PROOF_COMMITMENT`；前三項與
`LEDGER_DB_ADDRESS` 都是必填；`LEDGER_DB_ADDRESS` 必須等於由信任根算出的位址（[ledger.md](ledger.md) 〔LEDGER-R-122〕），
服務在開任何儲存、建任何連線之前核對。治理簽署者在啟動時去重、固定排序並寫入 ledger genesis，作為檢查點採納的起始
signer set；它不是可在 ledger options 旁路注入的 signer callback。鏈重生後的帳本（世代大於 1）的起始 signer set 是來源檢查點證明起始狀態的治理簽署者，服務核對它與 `GOVERNANCE_SIGNERS` 相同。
pinning 的定位：只採納與 pin，不提案、不投票、不定稿，`ledger-checkpoint-proposal` 與
`ledger-checkpoint-signature` 只隨帳本複寫保存。兩種採納模式都驗本體的 `next_signer_set_cid` 與採納後狀態的
`governanceSigners` 相符，`quorum-follow` 因此可由本體推進下一代信任根。pinning 逐字 vendored 主 repo 的帳本與組裝層
（`createLedgerStack`）：帳本接受檢查點控制事件，套用檢查點切面與時鐘規則（[ledger-checkpoint.md](ledger-checkpoint.md)
〔LEDGER-R-045〕、〔LEDGER-R-107〕、〔LEDGER-R-108〕）與未落盤公告的名額（〔LEDGER-R-041〕）。

**啟動與同步**：服務以 vendored 組裝層開帳本，設定以簽章鏈啟動，採納模式為 `quorum-follow`
（各條規則見 [ledger-checkpoint.md](ledger-checkpoint.md)）：

- **以簽章鏈啟動**：資料目錄尚未決定起點（沒有檢查點，也沒有「已以創世為起點」的紀錄）時，服務在開帳本之前向已連線的節點查詢
  檢查點並驗證簽章鏈（〔LEDGER-R-114〕）。來源有檢查點時由最新檢查點啟動，再分頁補齊其後的條目（〔LEDGER-R-115〕、
  〔LEDGER-R-116〕）；查詢結果為尚無檢查點、而且這一次啟動中沒有任何來源回報過檢查點時，以創世為起點開庫。已有起點時照本機現況
  開庫，不需要來源。服務沒有創世例外，指找不到任何來源時不改以創世開庫：時限內沒有來源回答時不開帳本，啟動失敗，來源在線後
  重新啟動即可。要連的節點由 `BOOTSTRAP` 設定。
- **鏈重生後的帳本**：信任根的世代大於 1 時，服務以來源檢查點證明為起算點經簽章鏈啟動（〔LEDGER-R-123〕）；起點的決定、
  補條目、同步監看與重新啟動到較新一代依本節其餘各項進行。設定帶兩項：`LEDGER_INITIAL_CHECKPOINT_BUNDLE_PATH` 指向 version-1
  self-contained proof bundle，`LEDGER_INITIAL_CHECKPOINT_PROOF_COMMITMENT` 填證明的 commitment（公告的 `target.proofCommitment`）。兩項在
  世代大於 1 時必填，世代 1 時不得設定；`GENESIS_TIMESTAMP` 在世代 1 時必填，世代大於 1 時不得設定。這組對應由設定載入核對，
  不符即以設定錯誤（結束碼 3）結束（「已設定」的判定見
  [open-4wd-pinning §3.5](../部署資訊/open-4wd-pinning.md#35-帳本信任根上線順序重新同步與結束碼)）。每次啟動，服務在建立任何
  儲存、建任何連線之前讀入 bundle 並依序核對四項：離線驗完整份內容（descriptor 與 commitment、每一塊的 CID、來源簽章鏈與切點、
  名單變更與起始狀態、沒有未被引用的塊）；bundle 描述的 `commitment` 與設定的 commitment 相同；`targetGovernanceSigners` 與 `GOVERNANCE_SIGNERS`
  去除重複並排序後逐項相同；描述的目標世代與 `LEDGER_CHAIN_GENERATION` 相同，而且來源網路標籤與 `LEDGER_NETWORK_LABEL` 相同。bundle 讀不到或驗不過回報
  `ledger-initial-checkpoint-bundle-invalid`，commitment 不同回報 `ledger-initial-checkpoint-commitment-mismatch`，簽署者不同
  回報 `ledger-initial-checkpoint-signers-mismatch`，目標世代或網路標籤不同回報 `ledger-initial-checkpoint-target-mismatch`，都以
  結束碼 3 結束。帳本組裝層另以同一份描述與信任根比對（〔LEDGER-R-123〕），回報
  `ledger-initial-checkpoint-source-same-ledger` 或 `ledger-initial-checkpoint-trust-root-commitment-mismatch` 時同樣以結束碼 3 結束。判定的順序：設定載入（含上述對應）、位址與信任根的核對（位址不符時回報 `ledger-trust-root-mismatch`）、
  bundle 的驗證與核對、節點身分（`BOOTSTRAP_PEER_PRIVKEY`）的讀取、資料目錄的判定；前四步只看設定與 bundle 檔，不讀取資料目錄
  的內容，資料目錄逐檔維持原狀。通過之後，
  服務在開帳本之前把 bundle 的每一塊寫入內容儲存（內容定址，重複寫入不改變內容），由節點的 bitswap 供應給其他節點。bundle
  的區塊不因屬於證明而列入 Cluster 的自動 pin；自動 pin 的對象依下方「自動 pin 的觸發」由本機最新檢查點決定。帳本節點另核對
  世代與證明的對應：世代大於 1 而沒有證明，或世代 1 而帶了證明時，在建立任何儲存之前以
  `ledger-chain-generation-proof-mismatch` 失敗（結束碼 3）；服務的設定經設定載入核對後不會走到這一項。
- **資料目錄屬於另一條帳本**：服務在建立任何儲存、查詢任何來源之前判定資料目錄是否留有另一條帳本的條目：條目儲存裡有一筆
  條目，它記載的帳本位址是合法位址而且不是設定的 `LEDGER_DB_ADDRESS` 時，回報 `ledger-data-other-chain` 並以結束碼 3 結束，
  這次啟動不寫入也不清除任何資料，不論有沒有來源在線結果相同；內容解不出來或位址不合法的條目不算，沒有條目的資料目錄不會被判定。
  這一步以檢查點庫的目錄（每條帳本各占 `checkpoints/<chainId>`）決定要不要檢視條目：資料目錄還沒有設定的這條帳本的檢查點庫，
  或留有其他帳本的檢查點庫時，逐筆檢視全部條目；檢查點庫只有設定的這條帳本時不檢視，這種情形在啟動時帳本開啟失敗而失敗沒有
  固定分類時才檢視，找到時同樣以 `ledger-data-other-chain`、結束碼 3 結束、不清除任何資料，但那時資料目錄的儲存已經開啟過。
  判定本身做不完時：開帳本之前的這一次，服務回報 `ledger-data-undetermined`，在建立任何儲存之前以一般失敗（結束碼 1）結束、
  不改動資料目錄。開帳本之前的判定做不完的情形是設定的這條帳本的檢查點庫或其上層 `checkpoints` 的路徑存在但不是目錄或讀不到路徑狀態、`checkpoints` 列不出內容，以及
  需要檢視條目時條目儲存的路徑存在但不是目錄、讀不到路徑狀態、開不起來或列舉失敗；開啟失敗之後的那一次，照帳本開啟的失敗回報。
- **回應端**：帳本開啟後，服務回答其他節點的檢查點同步查詢（〔LEDGER-R-112〕）。
- **同步監看與重新啟動到較新一代**：連線後同步監看定期與對等節點比對最新檢查點（〔LEDGER-R-118〕）。服務每 60 秒讀一次監看的
  狀態；狀態帶 `rebaseAdvised` 時服務自動提出重新啟動到較新一代的要求：關閉目前的世代，以本機最新一代為起點重新開啟。兩次之間
  至少相隔 `CHECKPOINT_SYNC_REBASE_MIN_INTERVAL_MS`，不論上一次的結果。重新啟動後帳本開不起來時服務停止。
- **必須重新同步**：帳本回報本機資料必須清空後重新同步（〔LEDGER-R-117〕 的固定代碼）時——啟動時、每 60 秒的檢查中，或重新啟動到
  較新一代失敗時——服務停止並以結束碼 4 結束，不清除任何資料。清空由操作者以明確確認的指令執行
  （[open-4wd-pinning §3.5](../部署資訊/open-4wd-pinning.md#35-帳本信任根上線順序重新同步與結束碼)）。

**自動 pin 的觸發**：帳本開啟後，本機最新檢查點每變動一次觸發一次 reconcile：

- **來源**：遠端定稿公告的採納、以簽章鏈啟動時落盤的最新一代、重新啟動到較新一代取得的最新一代。以簽章鏈啟動或重新啟動到較新
  一代一次跨過多代時，只有取得的最新一代觸發，中間各代不個別觸發、也不個別 pin。
- **世代開啟期間**：帳本世代開啟期間取得的檢查點先保留，開啟成功後依取得的順序交付；開啟失敗時不交付。開啟期間在服務啟動時
  由開帳本之前起算，在重新啟動到較新一代時由關閉上一個世代之前起算。
- **開啟成功後的補觸發**：世代開啟成功、交付保留的檢查點之後，再以帳本當時的最新檢查點觸發一次；它已在保留的檢查點之內、
  本機尚無檢查點或讀不出來時略過。本機已有檢查點的服務因此在每次行程啟動後對最新一代 reconcile 一次（最新檢查點不在保留之內
  而又讀不出來時除外）。reconcile 以 Cluster 的持久現況為準：對一個已經 reconcile 完成的檢查點再執行一次，在 Cluster 現況與
  帳本狀態都沒有變動時不改變配額的 pin 數與位元組數，也不 unpin 任何內容。
- **去重**：同一個行程內，檢查點與最近一次已交付的相同時略過。
- **訂閱註冊**：reconcile 的訂閱註冊時已有交付過的檢查點，即收到最近一次已交付的那一代，之後收到其後的每一次交付。
- **未完成時重試**：一次 reconcile 沒有完成時，服務對同一代重試，直到完成或有更新的一代取代它。讀不出帳本狀態、reconcile
  途中丟出例外，或回報裡有任何一筆 pin、unpin 失敗（含配額拒絕），都算沒有完成；全部成功才記為這一代已處理。重試間隔由 2 秒起
  每次加倍、上限 60 秒，沒有次數上限；每次沒有完成的嘗試都留下一行摘要，帶這一代的 cid、第幾次、警告筆數與下一次重試的間隔（已有更新的一代取代這一代時則註明此事）；
  這次嘗試丟出例外時另帶「執行失敗」字樣，reconcile 有回報時另帶這一次成功的 pin 與 unpin 筆數（Cluster 操作成功並記入配額帳的
  項目）；沒有完成的原因只在與同一代上一次嘗試不同時輸出。
  同一時間只執行一次 reconcile，重試再執行的是整個 reconcile，已成功的項目不重複計入配額。配額帳不可用時
  （[§6](#6-配額與-rate-limit)），每次嘗試開始前先重建配額帳；重建失敗時這次 reconcile 仍執行：這次嘗試的每一筆 pin 被
  配額檢查拒絕、記為警告，unpin 照常進行；重建失敗的這次嘗試不論有沒有 pin 被拒都算沒有完成、照常重試。

**資料流**：app 的 helia 自遊戲 mesh 抓全 DAG → 依每塊 CID 自帶 codec 驗證並 block put 尚缺的
block 進 kubo（CID 不變；raw 是 opaque leaf、dag-cbor 才解析 links，未知 codec fail-closed）→
套用 §6 的 byte／block／depth／fan-out／IPLD nesting 硬界 → 共用 provider-global quota
admission → cluster pin（metadata
`source:'auto'`＋`logicalSizeBytes`）→ 確認 pin 完成（[§6](#6-配額與-rate-limit)）→ 即時記帳。單筆搬運、配額、cluster 或確認失敗只記為警告、不中斷同一次
reconcile 的其餘項目；有警告的一代不算完成，依上方「未完成時重試」再執行。冷分區清理以 Cluster 持久 pin 現況對目前 state 做全量差集，不依賴相鄰 checkpoint
diff；所以 unpin 失敗的 orphan 仍留在下一輪候選，會持續重試。unpin 只在 Cluster 成功後釋放帳面用量。

**一次 reconcile 的順序**：先取消退役（[§8](#8-p5ugc-退役自動-unpin)）、仲裁黑名單與 DMCA 下架期間（[§9](#9-下架與拒服務黑名單--dmca政策權威-dmcamd-5--moderationmd)）的 pin，
再逐筆自動 pin，最後解除沒有被引用的冷分區；取消不等自動 pin 的確認。

- 要檢查的 CID 由這一輪採用的檢查點狀態列出，條件是 Cluster 或配額帳還有它。是否取消以節點帳本目前的狀態決定：取得該 CID 的變更順序之後、
  送出取消之前查詢，理由不成立時維持 pin。`/pin` 與 DMCA 恢復讀同一份目前的狀態，並在持有變更順序時入帳，因此取消退役之後回 200 的作品維持保存。
- 取消回錯誤時記為警告，配額帳依 Cluster 當下的記錄更新，下一輪再處理 Cluster 或配額帳還有的 CID。
- 自動 pin 的 CID 在 DMCA 下架期間或仲裁黑名單上時略過並記錄理由，不算警告。
- Cluster 的 pin 列不出來時自動 pin 照常進行，這一輪以失敗結束並重試。

```ts
async function onCheckpointAdopted(cp: LedgerCheckpoint): Promise<void> {
  const state = await fetchDerivedState(cp.derived_state_cid);
  await unpinRefused(state); // 退役、仲裁黑名單、DMCA 下架期間
  // 每一筆 pinDag 的搬運、配額或 cluster 失敗記為這一次 reconcile 的警告，續 pin 其他項目
  await pinDag(cp.cid, "checkpoint");
  await pinDag(cp.derived_state_cid, "derived-state");
  await pinDag(cp.signer_set_cid, "signer-set");
  for (const cid of state.coldMatchPartitions.values()) {
    await pinDag(cid, "cold-partition"); // coldMatchPartitions 是 Map
  }
  await reconcileColdPartitions(state.coldMatchPartitions);
}
```

Cold partition 引用的唯一 block bytes 計入 `global_max_size_tb` 配額；隨年數每季 +1
partition 線性增長，單 partition 容量受時間切片上限。

> **註**：pinning 訂閱的 `ledger-checkpoint-certificate` 是**治理層帳本檢查點**的定稿公告（≠ 賽道 `Checkpoint_<n>` / 回合錨 `RaceConsensusAnchorEvent`，見 [ledger.md](ledger.md)）。

## 8. P5：UGC 退役自動 unpin

同一 reconcile 迴圈，從 `DerivedState.ugc.ugcRecords` 掃 `retired: true` 的作品 CID → 自動 unpin 該作品的 pin（釋出沒有其他 pin 涵蓋的區塊的 global 配額）；取消前以節點帳本目前的狀態再確認一次退役（[§7](#7-訂閱帳本檢查點自動-pin)）；單筆失敗 log 警告不中斷。

節點帳本目前的狀態記作品為 `retired: true` 時，任何人對它的 `/pin` 回 503 `{ error:'WORK_RETIRED' }`，排在仲裁黑名單的檢查之後，不寫入 Cluster、不計費。
請求送到時判定一次，取得該 CID 的記錄變更權之後、寫入 Cluster 之前再依當時的狀態判定一次；加入已保存作品的請求者時相同，仲裁黑名單也照這兩個時點判定。
客戶端把這個回應當成可補送的失敗，依 [§2.1](#21-客戶端的保存請求佇列) 的間隔重送；取消退役的事件到達節點之後，同一請求照一般流程處理。DMCA 恢復遇到退役的作品時
同樣不放回，取消退役之後由重試放回（[dmca.md §5.3](dmca.md#53-恢復法律狀態與資源狀態)）。

退役**非黑名單**：取消退役之後可重新保存，持有內容的玩家都能送出 `/pin`（個人配額足夠即可）。生效的 `UgcMaintenanceEvent { reason: 'unretire' }`（(時戳, 事件鍵) 位置大於退役順序標記者，[ledger.md](ledger.md) LEDGER-R-070）使 `retired` 回到 false，reconcile 只 unpin `retired: true` 的紀錄；重新取得 pin 經 `/pin`，寫入該事件的客戶端會自動送出（[§2.1](#21-客戶端的保存請求佇列)）。reconcile 自動 pin 的對象只有檢查點本體、derived state、治理 signer set 與冷分區。退役 derive 規則（自動條件 + 手動 `UgcMaintenanceEvent reason:'retire'`）與執行邊界見 [ledger.md](ledger.md) · [moderation.md](moderation.md)。

## 9. 下架與拒服務（黑名單 / DMCA；政策權威 [dmca.md §5](dmca.md) / [moderation.md](moderation.md)）

與 [§8](#8-p5ugc-退役自動-unpin) 同一檢查點訂閱迴圈，多掃兩類：

- **仲裁黑名單 CID**（`DerivedState.moderation.blacklist`，[ledger-checkpoint.md §2](ledger-checkpoint.md)）→ 自動 unpin（同退役機制）；**拒絕重新 `/pin`**（與退役不同——黑名單 = 下架，退役可復活）。
  黑名單以作品 CID 判定，只取消該作品的 pin；取消前以節點帳本目前的狀態再確認一次。
- **DMCA 下架**：以內容 CID 判定，由各 provider 自己的 DMCA 處理流程取消保存該內容的全部作品 pin（notice 受理 → 下架，[dmca.md §5](dmca.md)）；案件不建立 client-wide 清單或全網 use-gate。
- **DMCA 下架期間的內容與 reconcile**：reconcile 不 pin 下架期間的內容（見 [dmca.md §5.1](dmca.md#51-下架期間的內容)）；清理階段把
  Cluster 現況中保存這類內容的 pin 補進案卷後取消，並同步配額帳。
- **DMCA 與 quota 同帳**：下架前把每筆作品 pin 原 category/source/signers 與 logical 計量存入 provider 私有案卷；
  每筆 Cluster unpin 成功才釋放 quota。恢復由排程器逐筆進行（[dmca.md §5.3](dmca.md#53-恢復法律狀態與資源狀態)）：重新驗完整
  DAG 並量測，取得記錄變更權之後再查一次 Cluster 的 pin 記錄，以個人配額放得下的請求者保留配額，確認 pin 完成（[§6](#6-配額與-rate-limit)）、再以內容 CID
  查一次下架集合、以作品 CID 查一次仲裁黑名單與退役之後才 commit，不建立缺 metadata 或零計量的恢復 pin。放不下的請求者在案卷等待，之後各自加入。
  Cluster 已有帶大小與內容 CID、已入帳且回報已 pin 的記錄時，恢復以加入請求者的方式進行（[§2.2](#22-請求者集合)），不讀內容。
- **Repeat Infringer 拒服務**：可信上傳者（作品 pin 的 `signers` 第一位，[dmca.md §3](dmca.md)）為該 signer、狀態為 `taken_down` 的 DMCA notice 數達 `REPEAT_INFRINGER_THRESHOLD` → 拒 pin 該創作者新上傳。每個 `/pin` 請求依案卷當下的內容計數：notice 轉為或離開 `taken_down` 並存檔後，下一個請求即依新的計數判定。它是 **pinning 維運政策常數、非治理 config**；值只由 [protocol.md §5](../程式參數/protocol.md#5-protocolledger鏈與多簽) 定義，流程見 [dmca.md §5](dmca.md)。
- **DMCA notice 後端 API（可選，`DMCA_ENABLE` 預設關）**：app 同行程掛 dmca-notices 受理 / publicView / admin 裁決（[dmca.md §2](dmca.md)；notices 存**節點本地 level 儲存**（app-pvc、可真刪除 ／ 歸檔抹除、絕不進 content-addressed 供應面——[dmca.md §3](dmca.md)）、email 確認關走 SMTP；**僅限單一實例掛載**（`replicas>1` 以 ingress 固定路由）；[../部署資訊.md §3.4](../部署資訊.md)）。

## 10. 可觀測性與告警

`GET /stats` 保留為低敏感度健康摘要與部署 smoke，不等同 Prometheus 時序資料。公版另提供
**預設關閉**的獨立 metrics listener：設定明確的 metrics port 才啟動 `/metrics`，關閉時
注入 no-op adapter，避免業務碼散落開關分支；metrics listener 不與公開管理 API 共用 ingress。

Prometheus labels 只使用低基數枚舉（例如 `transport=bitswap|relay|gateway`、
`result=ok|timeout|error`），禁止 PeerId、IP、CID、RoomId、notice id、email 或自由文字 reason。
每次 scrape 以 pull-time collector 讀 Kubo `RepoSize`／`StorageMax` 與 quota snapshot，輸出
`open4wd_pinning_repo_size_bytes`、`open4wd_pinning_storage_max_bytes`、
`open4wd_pinning_quota_global_used_bytes`、`open4wd_pinning_quota_global_limit_bytes` 四個無 labels
gauge；Kubo 不可讀時 `/metrics` 回 503，不輸出可能過時的容量值。配額帳每結束一次重建（[§6](#6-配額與-rate-limit)
的三個時機）累加 counter `open4wd_pinning_quota_rebuilds_total{outcome}` 一次，`outcome` 為
`success`、`cluster_list`（Cluster pin 列表列不出來）、`dag_absent`（某筆 pin 的 DAG 有塊不在本機
Kubo）、`dag_invalid`（內容不合格）、`dag_unreadable`（Kubo 暫時讀不到）、`quota_rejected`（配額帳
拒絕量得的結果：區塊量測不合格或同一個區塊量得兩種大小）或 `superseded`（被另一次重建取代），同時
把 gauge `open4wd_pinning_quota_accounting_available` 設為這一次是否完成（完成為 1、其餘為 0；行程
啟動時為 0）；量不出來的那一筆 pin 的根 CID 只出現在服務記錄的錯誤訊息，不進 labels。
至少量測：

- Bitswap 供應／取得 bytes、request、timeout 與來源角色；
- Circuit Relay reservation、active stream、拒絕數、轉送 bytes 與容量水位；
- HTTP Gateway request、bytes、status class、latency；
- DHT／Gossip control bytes 與錯誤、storage／cluster 容量與 peer 健康；
- ledger 同步落後、管理 API rate-limit／錯誤、DMCA 每日 sweep 成功／失敗／延遲。

公版 overlay 使用 Prometheus＋Grafana＋Alertmanager；raw `/metrics` 只在內網由 Prometheus
抓取。Grafana 私有入口、Access／MFA 與 Alertmanager 通知通道均由營運者自行選擇；公版不
指定維護者域名、私人通道、Email 或外部 uptime 供應商。告警需同時
設定持續時間與最低樣本數，避免低流量時以單一錯誤觸發。Kubo repo／StorageMax 與 global
quota／limit 各有一條 `> 80%` 告警，均要求 10 分鐘內至少三次 scrape 且持續 10 分鐘；配額帳
另有一條 critical 告警：可用 gauge 為 0、10 分鐘內至少三次 scrape 且持續 10 分鐘，不依賴重建的
頻率；宿主
filesystem 仍由 node exporter 等部署層資料源負責。公版部署範例見
[open-4wd-pinning §6](../部署資訊/open-4wd-pinning.md)。

## 11. 跨模組對接

| 模組                                                          | 對接                                                                                                                                               |
| ------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| [ledger.md](ledger.md)                                        | app＝帳本 OrbitDB peer（以簽章鏈啟動、檢查點同步回應端、同步監看）；檢查點採納 / DerivedState（coldMatchPartitions / ugcRecords）/ 退役 derive                                                 |
| [peer-discovery.md](peer-discovery.md)                        | app 可選兼任 libp2p bootstrap 門口（`/wss`＋自訂 DHT、選配 circuit relay）；公開 multiaddr 可分別登錄 community registry，listing 不自動授權 relay |
| [moderation.md](moderation.md)                                | 退役執行邊界；黑名單 ≠ 退役；黑名單 CID unpin（[§9](#9-下架與拒服務黑名單--dmca政策權威-dmcamd-5--moderationmd)）                                  |
| [dmca.md](dmca.md)                                            | Provider-scoped DMCA unpin + Repeat Infringer 拒服務 + notice API（[§9](#9-下架與拒服務黑名單--dmca政策權威-dmcamd-5--moderationmd)）             |
| [reputation.md](reputation.md)                                | 信譽分 ≥ 閾值自動授權（讀自家 DerivedState）                                                                                                       |
| [key-manager.md](key-manager.md) · [security.md](security.md) | SignedPayload 簽章（vendored、位元組相容）/ 安全 header                                                                                            |
| [部署資訊.md §3](../部署資訊.md)                              | fork 後手動部署 / 玩家自架說明                                                                                                                     |
