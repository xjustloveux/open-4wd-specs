---
type: impl
domain: ["前端主題"]
summary: PWA manifest／SW 快取分路／離線 UI／UGC 快取 LRU
authority: null
slug: null
---

# pwa-offline（PWA / 離線快取實作）

<!-- generated:impl-flow-backlink:start -->
> 對應 implementation flow：[程式流程/pwa-offline.md](程式流程/pwa-offline.md)。
<!-- generated:impl-flow-backlink:end -->
> **本檔角色**：PWA 與離線能力的**實作層** —— manifest、Service Worker 快取分路、線上偵測 / 離線 UI、IndexedDB schema、持久化儲存、容量警示、UGC 本地快取 LRU（Helia GC）。
> SW 快取策略總表見 [部署資訊.md §6.2](../部署資訊.md)；升版整合見 [版本規範.md §8](../版本規範.md) · [流程/升版.md §5](../流程/升版.md)；多語系 manifest 文案見 [語系清單.md §2](../語系清單.md)。對應 `src/pwa-offline/`。

## App Shell runtime 狀態與能力

連線狀態不是 `online/offline` 布林值，而是 `src/bootstrap/runtime-state.ts` 的五態
`locked | launching | local-ready | reconnecting | online-ready`。合法轉移固定如下；不在表內的
轉移一律拒絕，舊 generation 的晚到結果也不得改寫新狀態：

| 目前狀態 | 可轉移至 |
|---|---|
| `locked` | `launching` |
| `launching` | `locked`、`local-ready`、`online-ready` |
| `local-ready` | `locked`、`reconnecting` |
| `reconnecting` | `locked`、`local-ready`、`online-ready` |
| `online-ready` | `locked`、`local-ready`、`reconnecting` |

UI 不得從狀態名稱或 `navigator.onLine` 猜功能；只讀同一 snapshot 的能力 flags。固定能力名為
`identity`、`onboarding`、`localGarageRead`、`localGarageWrite`、`localAssetRead`、
`localAssetWrite`、`localUgcEdit`、`glbImport`、`glbExport`、`localRace`、`ledgerRead`、
`ledgerWrite`、`ugcPublish`、`ugcFork`、`slotUnlock`、`matchmaking`、`room`、`chat`、
`spectator`、`turnRelay`、`rating`、`moderation`、`arbitration`。`capabilitiesFor` 直接由 phase 與
service availability 推導：`identity` 始終為 true；`locked` 的其他能力全為 false；`launching`、
`local-ready`、`reconnecting` 開啟 onboarding 與本機能力；`online-ready` 再依 peer mesh、WSS／
Gossip signaling、room discovery 與 TURN availability 開啟遠端能力。任何缺欄、未知狀態或
service health 不明都 fail closed。型別見 [interfaces.md](interfaces.md)，流程圖見
[程式流程/pwa-offline.md](程式流程/pwa-offline.md)。

### 線上世代的組裝：帳本可讀之前留在啟動階段

線上世代依序：建立網路節點與帳本 stack → 連線（含以簽章鏈啟動的查詢，
[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-114〕）→ 開庫 → 等帳本業務狀態第一次可讀 →
建立仲裁推進器、房間服務、比賽工廠、replay 與 providers → 轉為 `online-ready`。組裝層以
`startWhileRecovering` 開庫：開庫時最新檢查點的狀態塊暫時取不到（〔LEDGER-R-048〕）也照常開庫，
可讀之後才建立讀業務狀態的元件。這段期間 phase 維持 `launching`（重新連線時為 `reconnecting`），
只開本機能力，本機車庫、編輯器與本機測試賽照常可用；不新增 phase。帳本狀態鏡像在第一次讀到業務
狀態之前，讀取以固定代碼 `ledger-state-mirror-not-ready` 拋錯，不回空狀態或創世狀態；收件驗證遇到
這個代碼時延後判定，指紋驗證回「無法驗證」。

等待沒有逾時。世代前進（登出、切換身分、裝置離線、開始紙本備份驗證、重新連線、清空本機帳本、
dispose）時中止這次組裝：依序關閉帳本、傳輸棧與節點，之後的恢復通知不建立任何元件。中止信號一路傳到
帳本 stack 的連線（`LedgerStack.connect(signal)`，[interfaces.md](interfaces.md) 第 5 節）：驗證明、以簽章鏈啟動或重新啟動的
查詢、取狀態塊等等待隨即結束，已建立的資源依反向順序關閉後以中止原因拒絕。同一分頁的新世代等之前的世代完全關閉之後才
開始（見下文帳本儲存的跨分頁持有），所以同一分頁不會同時開著兩組節點與帳本 stack。強制本機
模式（`?runtime=local`）不建立帳本 stack；需要網路的測試模式（`?runtime=network`）在開庫時帳本仍在
恢復中就讓這次身分嘗試失敗（`ledger-unavailable`），不等恢復；部署值沒有治理簽署者時不設定以簽章鏈啟動。

連線或開庫失敗時轉為 `local-ready`，`failure` 依帳本的固定代碼分類為 `ledger-needs-resync`、
`ledger-conflict` 或 `ledger-unavailable`，`failureDetail` 記下該代碼與可否重試（分類表見
〔LEDGER-R-114〕；來源檢查點證明的五個代碼與同一次頁面載入內的處置見 〔LEDGER-R-123〕）。
不在分類表內的代碼（例如 `ledger-genesis-origin-corrupt`）不記細節，`failure` 為同一次啟動先記下的
類別，沒有時為 `unknown`；帳本儲存由另一個分頁持有而取不到時為 `ledger-held-elsewhere`、不帶細節（見下文
帳本儲存的跨分頁持有）；失敗當下裝置沒有網路時 `failure` 為 `physical-offline`、不帶細節。
`failureDetail` 隨 `failure` 一起轉移：進入 `local-ready` 時給了新的失敗
類別就換成這次的細節，沒給時沿用目前的類別與細節（目前沒有失敗時類別為 `unknown`）；`reconnecting`
保留目前的類別與細節，目前沒有失敗時取這次給的類別與細節（沒給類別時為 `unknown`）；其餘 phase
沒有失敗與細節。

### 帳本狀態與落後處置

`AppRuntime.ledgerStatus` 是與 snapshot 分開發布的帳本狀態，變動不遞增 revision、不改變能力旗標；
沒有帳本的世代（未啟動、本機模式、強制本機）為 null。外殼在呼叫組裝之前設為 `connecting`；開庫後
每 2 秒讀一次帳本的 `getRecoveryStatus`，內容沒變時 signal 不更新，世代結束時停止。`phase` 為
`connecting`（尚未開庫）、`recovering`（已開庫、業務狀態還讀不到，或執行中進入 ingest recovery）、
`ready`；`resyncRequired` 與 `sync` 由復原狀態導出（[ledger.md §11](ledger.md#11-ledgerapi)），
帳本沒有 `sync` 時為 null；`lastErrorKind` 取復原狀態 `lastError` 開頭的錯誤名稱（符合識別字形狀時才帶，不含錯誤訊息），`localStorageFailure` 原樣帶出復原狀態的同名欄位，沒有時各自沒有這個欄位。執行中出現 `resyncRequired` 只反映在帳本狀態，phase、能力旗標與
revision 都不變。

`AppRuntime.ledgerRebase` 是落後時重新啟動到其他節點最新一代的處置（〔LEDGER-R-118〕）。每次讀取
帳本狀態（每 2 秒，內容沒變時也判斷）與轉為 `online-ready` 時判斷：

| 條件 | 處置 |
|---|---|
| 帳本沒有建議重新啟動（`behind.rebaseAdvised` 不為 true，或業務狀態不可讀） | 不處置，收起提示 |
| 比賽（含本機賽事工作階段）、房間、快速配對、建房或入房進行中 | 延後到下一次讀取再判斷 |
| 尚未入帳的自有條目數（`countOwnUncoveredEntries`）為 0，或條目數確認得到而其中無法自動以同一事件重新送出的筆數（`countOwnUnrebuildableEntries`）為 0 | 自動：關閉線上世代、要求下一個 stack 重新啟動、重新連線；期間 `inProgress` 為 true；重新啟動後准入事件日誌依第 5 節處置指向這些條目的紀錄：事件鍵已在涵蓋依據集合內的移除，其餘以同一事件重新送出 |
| 其餘（有無法自動重新送出的條目，或任一筆數無法確認） | 提示 `prompt: { count, blocked }`，由玩家選擇立即更新（`rebaseLedgerNow`）或稍後（`deferLedgerRebase`）；`count` 是尚未入帳的自有條目數，無法自動重新送出的筆數無法確認時為 null |

同一次落後只處置一次。玩家選擇稍後時，記下落後當時其他節點最新一代的 CID：之後同一個 CID 不
提示，換世代後新世代的同步比對還沒有結論、或仍落後在同一代時也一樣；出現不同的 CID、同步比對
有結論且確認已沒有落後（`ledgerSyncConfirmedNotBehind`）、玩家按立即更新或清空成功時，這筆記錄
失效。選過稍後之後仍建議重新啟動時，橫幅保留立即更新鍵。提示出現後才進入比賽或房間時，提示保留、
`blocked` 為 true，立即更新回 false 且不關閉世代；離開後恢復。`blocked` 在賽事工作階段開始或結束、
帳本建議重新啟動期間的每次讀取，以及被擋下的立即更新時更新。

### 清空本機帳本並重新同步

`AppMaintenance.resetLedger` 依序：關閉線上世代（啟動中時先中止該世代並等它收攤）→ 等本分頁的世代都
釋放帳本儲存的持有 → 在帳本儲存的跨分頁獨占持有內清空（〔LEDGER-R-117〕 的 `resetLocalLedger`；持有的
名稱與線上世代相同，見下文帳本儲存的跨分頁持有）→ 重新連線。清除範圍是整台裝置共用的帳本資料，不分身分：

| 儲存 | 處置 |
|---|---|
| 條目 blockstore `open4wd/ledger/entries` | 清（先列完再逐筆刪） |
| entry-integrity `open4wd/orbitdb/entry-integrity`（含不可信標記與寫入中紀錄） | 清 |
| 檢查點庫 `open4wd-ledger-checkpoints:<chainId>`：各代本體、憑證、衝突證據、同步中標記、control、創世紀錄、重新啟動進行中紀錄 | 清（逐鍵刪除）；固定 Orbit id、投票鎖定與不認得的鍵保留 |
| 統一 DB `open-4wd`（含准入事件日誌 `ledger-admission-outbox`）、內容 blockstore 與 datastore、OrbitDB keystore 與 identities、`open4wd-keys`（身分、金鑰、車庫、收藏與封鎖）、設定、本機創作、UGC 快取、主題 | 不開、不清 |

各儲存以自己的 API 逐一清除，不用 `indexedDB.deleteDatabase`。`chainId` 取自部署值的帳本位址，
未設定位址時由信任根算出，與 stack 連線時相同。准入事件日誌保留，重新連線後其中的待送出紀錄照常
送出（第 5 節）；已寫入 log 而尚未被檢查點涵蓋的自有條目隨條目清除（筆數見 `inspectLedger`），事件日誌裡指向它們的待涵蓋紀錄在重新連線、涵蓋依據到位後移除或以同一事件重新送出（第 5 節）。清空
成功時，尚未用掉的重新啟動要求與選過稍後的記錄一併作廢。

清空前的 `inspectLedger` 回傳尚未入帳的自有條目數（目前世代開著的帳本的
`countOwnUncoveredEntries`；沒有開著的帳本或讀不到時為 null）、現在可否清空與原因。不能清空的
原因依序判斷：`unavailable`（環境沒有瀏覽器帳本儲存或為強制本機模式）、`in-progress`（已有一次
清空在進行）、`locked`、`operation-active`（紙本備份驗證中）、`in-play`（比賽、房間、快速配對、
建房或入房進行中，清空會關閉線上世代）、`offline`（裝置沒有網路；看實體網路，不看 phase，啟動失敗後的本機模式可以清空）。
清空進行中，外殼不啟動新的線上世代。進度 `clearing`、`syncing` 同時經 `onProgress` 與
`ledgerRebase.resetting` 發布，結束後回到 null。結果：`resynced`；`cleared`（已清空，重新連線沒有
成功）；`rejected`；`failed` 帶失敗階段，維持本機模式、不重新連線。

清空在獨占持有內進行；取不到持有（另一個分頁的線上世代持有同一條鏈）時不清，照常重新連線並回報
`busy`。

### 帳本儲存的跨分頁持有

同一個瀏覽器、同一網站來源的帳本儲存，每條鏈同一時間只由一個分頁開啟。線上世代在建立網路節點與
帳本 stack 之前，以 Web Locks 名稱 `open4wd-ledger-storage:<chainId>` 用 `ifAvailable` 取得獨占持有，
持有到這個世代關閉（帳本、傳輸棧與節點都關了）才釋放；啟動失敗、中止或過期的世代在收攤完成後釋放。
`chainId` 的算法與清空相同（部署值的帳本位址，未設定時由信任根算出；部署值算不出鏈時為 `default`），
清空也用同一個名稱，所以清空與任何分頁的線上世代互斥。取不到持有（另一個分頁持有，或另一個分頁
正在清空）時不等待：這次啟動以 `ledger-held-elsewhere` 停在 `local-ready`，不建立節點與帳本，本機
功能照常可用；橫幅說明帳本已在這個瀏覽器的另一個分頁開啟，並提供「在這裡使用」。

同一分頁換世代時，新世代先等本分頁之前的世代全部關閉（含釋放持有），才建立節點並取得持有；之前的
世代收到中止時，連線中的帳本 stack 也會隨即結束（見上文線上世代的組裝）。

「在這裡使用」（`AppRuntime.takeOverLedger(options?)`）以交接取得持有後重新連線：先經 BroadcastChannel
`open4wd-ledger-storage` 送出釋放請求 `{ type: 'release-request', scope, requestId, confirmed }`（`scope` 為鏈範圍，
`requestId` 為這次請求的隨機 UUID，`confirmed` 只有值為 `true` 時才算確認），再排隊等待持有。持有同一條鏈的分頁
在收到請求的同一個同步回呼內判定：目前世代正在比賽（含本機賽事工作階段）、房間、快速配對、建房或入房中，而請求未經確認時，以同一個
`requestId` 回覆 `{ type: 'holder-busy', scope, requestId }`，不讓出；其餘情形立即關閉線上世代，收攤完成才釋放，
交接方隨即取得。判定與讓出在同一個回呼內完成，兩者之間不會開始比賽。格式不符的訊息一律忽略。交接方只採用
`scope` 與 `requestId` 都相符的忙碌回覆：收到時結束等待、撤回排隊、不取走，結果為 `holder-busy`；在逾時之後才到
的忙碌回覆不採用。等待 15 秒（`LEDGER_STORAGE_HANDOVER_TIMEOUT_MS`）仍未取得、也沒有收到忙碌回覆或列出這次請求的已持有廣播時，才以
Web Locks 的 `steal` 取走；被取走的分頁收到通知後立即關閉線上世代，以 `ledger-held-elsewhere` 停在本機模式。交接方這次
啟動的世代被中止（登出、裝置離線、換世代、dispose）時，等待隨即結束、不取走；等待開始前已中止時
不送出釋放請求。瀏覽器以中止以外的原因拒絕等待時，與拒絕持有的處理相同（見本節末段）。

多個分頁先後對同一條鏈交接時，Web Locks 是唯一的互斥依據，同一時間只有一個交接方取得持有。交接方取得持有之後（排隊
取得或逾時後以 `steal` 取走都一樣），經同一個頻道廣播 `{ type: 'handover-acquired', scope, requestId, superseded }`：
`superseded` 列出它從開始交接到取得之間收到的同一條鏈的其他釋放請求的 `requestId`。這些請求在它取得之前送達，當時它還不是
持有方、沒有處理它們。交接方只採用 `scope` 與自己相同、`superseded` 列出自己 `requestId` 的廣播：收到時結束等待、撤回排隊、不取走，這次啟動以 `ledger-held-elsewhere`
停在 `local-ready`，`takeOverLedger` 的結果為 `not-online`；不在列的請求（在它取得之後才送達）由它以持有方身分照常判定
讓出或回覆忙碌。交接方逾時、開始以 `steal` 取走之後才到的廣播不採用，這時它照常取走。廣播只決定在列的交接方是否繼續等待，不授予也不撤銷持有。先取得的分頁取得之後隨即釋放時，已放棄等待的
分頁不會自動取得，維持在帳本由另一個分頁持有的狀態，由使用者再按「在這裡使用」接手。

`takeOverLedger` 的結果 `LedgerTakeOverOutcome`：`online`（重新連線後回到線上）、`holder-busy`（持有的分頁回覆
忙碌，停在本機模式）、`not-online`（不在本機模式、鎖定、強制本機、裝置離線、紙本備份驗證中、清空進行中、等待中由另一個
交接方先取得、這次啟動被中止或連線失敗）。橫幅的「在這裡使用」先送未經確認的請求；得到 `holder-busy` 時開啟確認框（`o4-modal`），標題為
「另一個分頁正在比賽或房間中，仍要在這裡使用？」，內文說明會中斷另一個分頁的比賽或房間、那個分頁改以本機
模式運作。按「仍要在這裡使用」時，確認框開啟當下的 snapshot revision 仍相同才以 `{ confirmed: true }` 再送
一次，持有的分頁一律讓出；revision 已變時不送。確認框開著期間狀態離開「帳本由另一個分頁持有」或 revision
改變（登出、離線、換世代）時自動關閉、不送出。確認框關閉（取消、確認或自動關閉）後焦點回到「在這裡使用」
（按鈕仍在時）；交接以 `online` 以外的結果結束而沒有開確認框時，只在焦點落空時才移回該按鈕。

持有保護的是帳本 stack 連線時開啟的儲存：條目儲存、entry-integrity、檢查點庫與准入事件日誌。准入
事件日誌所在的統一 DB 雖由其他元件開著連線，日誌的讀寫只經帳本 stack 連線時建立的實例。限制有兩項：
以 `steal` 取走時，被取走的分頁在關完之前會與取走的分頁短暫同時開著上述儲存，主動讓出的交接沒有這段
重疊；UGC 快取在外殼建立時開啟的內容區塊 `open4wd/ledger/blocks` 與 pin 資料 `open4wd/ledger/data`
不在保護範圍內，這兩者以內容定址、重複寫入是冪等的，pin 與 LRU 記帳由每個分頁各自維護。

瀏覽器不支援 Web Locks 時照常啟動，第一次啟動時在主控台警告一次、介面不顯示；這時無法確保帳本只在
一個分頁開啟，清空也無法辨識其他分頁。瀏覽器拒絕持有請求時與不支援相同：不持有、照常啟動，只警告
一次；拒絕清空的獨占持有時，清空以 `failed`（階段 `mark`）結束，維持本機模式、不重新連線。

## 1. PWA Manifest（四語系）

四語系各產一份 `manifest.{lang}.json`（zh-TW / zh-CN / en / ja），`<head>` 以相對於 `document.baseURI` 的 URL 載入。`name` / `short_name` 跨語系統一保留品牌；`description` 用 i18n `app.tagline` + 「平台 / Platform」。

```json
{
  "name": "Open4WD: Decentralized 4WD Racing",
  "short_name": "Open4WD",
  "description": "去中心化四驅競速平台",
  "start_url": "./",
  "display": "standalone",
  "orientation": "any",
  "theme_color": "#0B0C0E",
  "background_color": "#0B0C0E",
  "icons": [
    { "src": "icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "icons/icon-512.png", "sizes": "512x512", "type": "image/png" },
    {
      "src": "icons/maskable-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "maskable"
    }
  ],
  "categories": ["games", "entertainment"],
  "lang": "zh-TW",
  "dir": "ltr"
}
```

Custom-domain production profile 的 base 是 origin root `/`；`/open-4wd/` 是獨立的 GitHub Pages
preview profile。兩者都在所有注入完成後產生與各自最終 `index.html` byte-identical 的 `404.html`
作 SPA deep-link fallback。SW scope、precache、`version.json`、reset 與 builtin URL 全從
registration／document base 推導，不硬編任一 profile。E2E 必分別從 root production 與
`/open-4wd/` preview 直接進深層路由並 reload；只通過其中一種不算完成。

> `theme_color` / `background_color` ＝ default 主題 `--color-bg-canvas`（權威 ＝ [主題系統.md](../主題系統.md) default manifest；`themes:validate` 守門 `index.html` theme-color 同步）。

| lang  | description                           |
| ----- | ------------------------------------- |
| zh-TW | 去中心化四驅競速平台                  |
| zh-CN | 去中心化四驱竞速平台                  |
| en    | Decentralized 4WD Racing Platform     |
| ja    | 分散型 4WD レーシングプラットフォーム |

## 2. Service Worker 快取分路

快取分路對齊 [部署資訊.md §6.2](../部署資訊.md) 策略總表：

| 資源                                                             | 策略                                                                                         |
| ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| 導航 / HTML（`/`、`index.html`）                                 | **Network-first**，離線 fallback cache（再退 `index.html` 殼）                               |
| JS / CSS（hash 檔名；含四語系字典 chunk 與 Rapier WASM 內嵌 JS） | Cache-first ＋ **install 全量 precache**（build 後掃 dist 注入清單——首次安裝後可離線開 app） |
| 字型 / icon / OG 靜態圖 / vendor 解碼器（draco 等）              | Cache-first（runtime 首用即快取）                                                            |
| `/api/*`、`/version.json`、`/reset/` 子樹                        | **Network-only bypass**（連 cache 都不查——逃生口與升版檢查前提）                             |
| `/help/*`、`*.md`                                                | Stale-while-revalidate                                                                       |
| 跨源（signaling / TURN / IPFS gateway）                          | 不經 SW                                                                                      |
| IPFS GLB（CID）                                                  | 不走 SW 快取，由 Helia 管理（見 [§6](#6-ugc-本地快取-lruhelia-gc)）                          |
| 公告 index／tag registry                                         | 隨 shell precache；依生成 digest 更新                                                        |
| 公告語系 JSON／圖片                                              | 公告專用 bounded cache；URL digest 與 response SHA-256 相符才可寫入                          |
| 公告附件                                                         | 非圖片不 precache、不因開頁自動下載；玩家明確開啟時走一般網路回應                            |

Precache 清單雙層：SW 源檔只列穩定檔名（`/`、`index.html`、manifest×4、favicon），`inject-precache`（build 後、`scripts/`）掃 dist 根改寫為全量（hash 檔名 JS/CSS＋icons；決定性排序 ＝SW byte 穩定不誤觸升版偵測）。此外，腳本讀取**已通過驗證的 default theme manifest**，把其 `theme.json` 與 `bgm-*` 以外的所有非 null runtime 資產加入 install-time precache（BGM 體積大，播放時才取檔）；其他主題不加入，維持選用後 cache-first lazy。manifest 路徑必須留在該主題目錄內，路徑穿越直接使 build gate 失敗。install 走**逐資產** `cache.add(...).catch()`（`addAll` 為原子——任一缺席整批全滅）；`cache.put` 僅收 `status === 200`（206 partial 進 Cache API 必 throw）且寫入 best-effort。四語系字典 ＝ 動態 import 隨 bundle chunk（precache 全 JS 涵蓋、無獨立 `/assets/i18n/`）。

`CLIENT_VERSION` 與 `BUILTIN_ASSETS_VERSION` 由 `generate:pwa` 注入，主快取名稱為
`open4wd-${CLIENT_VERSION}-assets-${BUILTIN_ASSETS_VERSION}`（`check:pwa` 守門一致）。activate 只清
`open4wd-` namespace 下的非 active cache，再執行 `clients.claim()`；同 origin foreign cache、
IndexedDB 與 localStorage 都不動。install 不 `skipWaiting`——`SKIP_WAITING` 訊息由 UI 層過 idle
guard 後觸發。

`networkFirst`：先 fetch，成功更新快取並回傳，失敗回 cache（導航再退 `index.html` 殼）。`cacheFirst`：命中即回，否則 fetch 並快取。`staleWhileRevalidate`：回快取同時背景更新。三者離線最終 fallback `503 Offline`。導航 / HTML 走 `networkFirst` 配合 SW 升版檢查（[版本規範.md §8](../版本規範.md)）即時拉新 shell。

公告另有專用快取：install 只預載最新候選公告的四語 JSON 與 512 KiB 以下 cover；runtime
最多保留固定筆數。Service Worker 必從 URL 讀取唯一 `v=sha256`，對 response raw bytes 計算
SHA-256，驗證成功才 `cache.put`；缺少、重複或 mismatch 皆回應但不快取。成功寫入時附加
`X-Open4WD-Announcement-Cached-At` header，詳情頁只在實際離線時顯示；不得用公告發布時間代替。

## 3. 線上偵測

```typescript
class OnlineStatusService {
  private isOnlineSubject = new BehaviorSubject(navigator.onLine);
  online$ = this.isOnlineSubject.asObservable();
  constructor() {
    window.addEventListener("online", () => this.isOnlineSubject.next(true));
    window.addEventListener("offline", () => this.isOnlineSubject.next(false));
  }
  /** 主動 ping 確認真連得上（onLine=true 只代表有網卡） */
  async verifyConnectivity(): Promise<boolean> {
    if (!navigator.onLine) return false;
    // ping 目標＝/version.json（SW network-only bypass、同源必在——靜態部署無 /api）
    try {
      await fetch("/version.json", {
        method: "HEAD",
        cache: "no-cache",
        signal: AbortSignal.timeout(3000),
      });
      return true;
    } catch {
      return false;
    }
  }
}
```

## 4. 離線狀態 UI

- **`OfflineBannerComponent`**：離線 ＝「離線模式 / 僅本地功能可用」常駐橫幅；恢復連線 ＝「連線已恢復」短暫提示後收（常駐 live region 容器內切換內容——SR 對動態插入節點播報不穩）。同一個橫幅也顯示帳本的啟動與同步狀態：由 snapshot、`ledgerStatus` 與 `ledgerRebase` 以純函式 `bannerStateOf` 導出，多個狀態同時成立時依固定優先順序取一個（高到低）：`locked` 不顯示 → 清空進度或重新啟動中（蓋過關閉世代時短暫出現的本機模式與重試鍵）→ `local-ready` 的失敗原因（`ledger-needs-resync` 附前往設定頁維護分類的連結；`ledger-held-elsewhere` 附「在這裡使用」、不提供重試；找不到來源、需要更新遊戲、來源無法驗證各有原因；`failureDetail.retryable` 為 false 時不提供重試，直接呼叫重試也不重新連線）→ `launching`／`reconnecting` 的帳本連線中與恢復中 → `online-ready` 依序為執行中需要重新同步（附連結）、與節點的連線中斷而正在重新連線（`networkInterrupted`，說明已建立的房間與比賽連線照常運作）、恢復中、更新提示（落後原因、筆數或無法確認、立即更新與稍後；`blocked` 時停用立即更新並說明）、來源互斥、剛恢復完整連線、落後（正在追上或原因；選過稍後而仍建議更新時附立即更新鍵）、資料可能過時、同步中。來源互斥、落後（正在追上或原因）、過時與同步中是低調的標示樣式；選過稍後而附立即更新鍵的落後用警示樣式，從這個立即更新鍵開啟的確認框一律顯示筆數無法確認，不重新讀取筆數；單一來源與部分來源無法核對只放在可展開的詳細說明裡，不單獨成為橫幅；恢復中而 `ledgerStatus` 帶 `lastErrorKind` 或 `localStorageFailure` 時，詳細說明分別列出最近錯誤的種類與本機區塊儲存的故障代碼，不顯示錯誤訊息。顯示原則見 [ui-frontend.md §6.1](ui-frontend.md#61-帳本同步狀態的顯示)。
- **`RequireOnlineDirective`（`[o4RequireOnline]`）**：離線時加 `.offline-disabled` 灰化 ＋`aria-disabled`＋**capture 相位**攔截 click（掛在元件宿主上也擋得住內層 button 發射）＋toast「離線無法使用此功能」。套在需連線的操作（配對三鈕、UGC 評分、上鏈等）。

## 5. IndexedDB（原生 `indexedDB.open`）

統一 DB `open-4wd`（**原生 `indexedDB.open`、零套件**；`openUnifiedDb` 工廠、onblocked 顯式回報不卡死），**單一 upgrade 集中建 10 stores**：

```typescript
// openUnifiedDb（src/pwa-offline/idb.ts）：indexedDB.open(UNIFIED_DB_NAME='open-4wd', UNIFIED_DB_VERSION=1)
// onupgradeneeded 依 UNIFIED_DB_STORES 名錄補建缺席 stores：
db.createObjectStore("local-parts", { keyPath: "id" });
db.createObjectStore("local-tracks", { keyPath: "id" });
db.createObjectStore("settings", { keyPath: "key" });
db.createObjectStore("cached-ugc-thumbnails", { keyPath: "cid" });
db.createObjectStore("ugc-cache-meta", { keyPath: "cid" }); // §6 LRU
db.createObjectStore("recent-teammates", { keyPath: "peerId" }); // 近 50 隊友 FIFO（chat-system.md）
db.createObjectStore("blocklist", { keyPath: "peerId" }); // 個人封鎖清單（賽內機制.md §1.7；永不上鏈）
db.createObjectStore("composed-vehicle-thumbnails", { keyPath: "cacheKey" });
db.createObjectStore("ledger-admission-outbox", { keyPath: "cid" }); // 准入事件日誌（鍵為 <chainId>:<紀錄 id>）
db.createObjectStore("physics-manifest-receipts", { keyPath: "key" }); // 已驗 manifest receipt
```

加密金鑰**不在統一 DB**＝ 獨立 `open4wd-keys`（[key-manager.md §5](key-manager.md) 權威——鎖定生命週期與安全隔離、不與大流量 store 同域）。**單一 upgrade 集中建全部 stores**（`openUnifiedDb` 工廠、`src/pwa-offline/`）——分散各模組自建 ＝ 版本競合（無版本 open 不觸發 upgrade、缺 store 直接 throw）；各模組經工廠取連線、**用畢即 close**（長持連線擋版本升級）。所有 readwrite 操作必等 `transaction.oncomplete` 才回報成功；`request.onsuccess` 後 transaction 仍可能因 quota／abort 回滾。共用 helper 同時監聽 `onerror`／`onabort`，UI signal 只能在 durable commit 後更新。

玩家收藏不新增 unified DB object store；它使用 `open4wd-keys` 的 sealed identity container
`favorites` domain，避免未解鎖時洩漏社交偏好，詳見 [player-favorites.md](player-favorites.md)。
收件匣的快照、明細與已讀標記同樣存於 sealed identity container，不在 unified DB，詳見 [inbox.md §3](inbox.md#3-本機儲存)。

`ledger-admission-outbox` 存准入事件日誌：紀錄格式、狀態、名額、保留期與重送見本節末的准入事件日誌。

schema version 為 `UNIFIED_DB_VERSION=1`，新建資料庫必須包含完整 10-store 名錄。程式不得自動 `deleteDatabase` 或靜默清資料；缺少必要 store 時 fail closed 並要求使用產品內明示的重設流程。`local-parts` 只存非 track 的本機測試資產；組裝車輛 loadout 的唯一權威是目前 profile 中 `open4wd-keys` 的 sealed `garage-loadouts` identity domain。pre-launch 期間若本機 schema 不相容，使用產品內明示重設，不匯入舊資料。

**持久化**：onboarding 階段 `navigator.storage.persist()` 請求 persistent storage（防瀏覽器靜默清除）。UGC 本機分享保留新選擇 `standard`／`generous` 也必須確認 `navigator.storage.persisted() === true`；請求失敗或 API 不可用時不保存這次選擇。已載入的非 `off` 偏好可保持保存，但 persistence 未確認時額外 retention 休眠並顯示 `storage-not-persistent`。公開設定頁可顯示 raw usage，但 pre-runtime quota check 不得依舊固定 0.70 門檻發出貢獻警告；貢獻感知的清理與警告只屬已安裝 LRU authority 的 app runtime。

### 准入事件日誌

統一 DB 的 `ledger-admission-outbox` 是准入事件日誌：一般帳本寫入在提交前先記下事件內容，提交成功後保留到
被檢查點涵蓋（[ledger-admission.md](ledger-admission.md) 〔LEDGER-R-109〕）。治理簽署工具以資料目錄的 Level
儲存 `admission-outbox/` 承載同一套語意（[governance-signer.md](governance-signer.md)）。檢查點控制事件不經
事件日誌。

**紀錄格式**：每列是包裝 `{ chainId, cid, record }`，`cid` 是鍵 `<chainId>:<紀錄 id>`；列舉、名額、更新與
刪除都只看目前這條鏈。`record` 是 exact closed record：`id / eventBytes / byteSize / createdAt / updatedAt /
state / attempts / entryCid / rejectionCode`。`eventBytes` 是事件的正規 dag-cbor 編碼（不是條目），`id` 是它的
SHA-256 十六進位，同一事件跨次嘗試不變；`entryCid` 是最近一次開始提交（或已提交）的條目 CID，從未開始提交
時為 null。紀錄不存條目 bytes、parents 或 Orbit identity：每次嘗試都以當時 S 的極大元素重新 prepare、付
Admission 工作量，並以目前的 Orbit identity seal（每個裝置、每條鏈固定一個，[ledger.md](ledger.md) 第 10 節），
所以同一條鏈上由另一個身分留下的紀錄也以目前的身分送出。prepare 取得的 parent 保護持有到這次提交結束。
每次讀寫都完整驗證欄位組合、`id` 與事件 bytes 相符、事件 bytes 重新編碼逐 byte 相同、條目 CID 正規，以及
各狀態的必填欄位（`submitting` 與待涵蓋要有 `entryCid`，`permanent` 要有 `rejectionCode`）；損壞時拋錯，不
修復也不丟棄。

**狀態與轉換**：`pending` 是待送出（含先前暫時失敗者）；`submitting` 是最近一次嘗試已開始提交、結果尚未
記下；`committed-awaiting-coverage`（待涵蓋）是已提交、尚未被檢查點涵蓋；`permanent` 是永久失敗、因保留期
移出（`retry-expired`），或已無法自動確認或重新送出（`event-expired`）的紀錄。

| 從 | 條件 | 到 |
|---|---|---|
| （新寫入） | 記入事件日誌（檢查名額） | `pending` |
| `pending` | 封存完成、開始提交 | `submitting`（記下 `entryCid`，`attempts` 加 1） |
| `submitting` | 提交成功 | 待涵蓋 |
| `submitting` | `stale-parent`，重新建立未滿 3 次 | 就地以同一事件重新封存後提交（換成新的 `entryCid`） |
| `submitting` | 暫時失敗，或重新建立已用完 | `pending`（保留 `entryCid`） |
| `submitting` | 永久失敗 | `permanent` |
| `pending`、`submitting` | 重送前發現 `entryCid` 已在 S | 待涵蓋，不重新建立 |
| `pending`、`submitting` | 重送前發現 `entryCid` 已被涵蓋 | 依下文「涵蓋依據」的已涵蓋處置：移除、`permanent`（`event-expired`），或轉為待涵蓋等目前這一代的依據 |
| `pending`、`submitting` | 重送前條目不在 S、依據到位且事件鍵在依據的集合內 | 移除，不送出 |
| `pending`、`submitting` | 重送前事件已低於推算的年齡下限 | `permanent`（`event-expired`） |
| `pending`、`submitting` | 重送前發現自首次記下（`createdAt`）起超過保留期 | `permanent`（`retry-expired`） |
| `permanent` | 移除已涵蓋紀錄的整理時 `entryCid` 已被涵蓋 | 移除 |
| 其他狀態 | 移除已涵蓋紀錄的整理時 `entryCid` 已被涵蓋 | 依下文「涵蓋依據」的已涵蓋處置 |
| 待涵蓋 | 條目成為自有孤兒、以同一事件重新建立 | `pending`（`createdAt` 重設） |
| 待涵蓋 | 條目不在本機、依據到位、事件鍵不在集合內且事件未低於推算的年齡下限 | `pending`（`createdAt` 重設；受重建保留名額限制） |
| 待涵蓋 | 事件鍵在依據的集合內（條目為孤兒或不在本機） | 移除 |
| 待涵蓋 | 依下文判定為已無法自動確認或重新送出 | `permanent`（`event-expired`） |
| `permanent` | 再次寫入同一事件 | 見下文同一事件再寫入 |

新寫入在提交開始前失敗或被取消時移除紀錄，原因照樣回給呼叫端；背景重送在提交開始前被取消時，紀錄留在
`pending` 等下一次觸發；提交開始後取消時活動狀態轉為 `uncertain`，紀錄留在 `submitting`，提交結果照常處理。

**名額**在新增紀錄與 `permanent` 紀錄重新送出（回到 `pending`）時檢查，待送出與待涵蓋兩種名額都要放得下；
`permanent` 紀錄回到待涵蓋時檢查待涵蓋名額，以及待送出加待涵蓋的合計不超過兩種名額的和；其他狀態轉換不受名額限制，所以已提交的寫入一定記得下來。新增或
重新送出的紀錄要同時符合：待送出（`pending` 加 `submitting`）加上這筆不超過 `LEDGER_ADMISSION_OUTBOX_MAX_ENTRIES`
（32）筆與 `LEDGER_ADMISSION_OUTBOX_MAX_BYTES`（2 MiB）；待涵蓋紀錄未達 `LEDGER_ADMISSION_OUTBOX_AWAITING_COVERAGE_MAX_ENTRIES`
（1,024）筆與 `LEDGER_ADMISSION_OUTBOX_AWAITING_COVERAGE_MAX_BYTES`（8 MiB）。因為待送出紀錄轉入待涵蓋不受名額限制，
待涵蓋紀錄可能暫時超出名額，至多為兩種名額的和（1,056 筆、10 MiB）。`permanent` 不計名額，只保留 `updatedAt` 最近的
`LEDGER_ADMISSION_OUTBOX_PERMANENT_RETAINED`（16）筆，較舊者在同一次寫入內刪除。`permanent` 紀錄要回到待涵蓋時
名額已滿就維持 `permanent`，照樣回條目 CID（條目已在 S，這次寫入確實完成）。

待涵蓋名額在紀錄離開待涵蓋時釋放：移除、轉為 `permanent`（`event-expired`；`permanent` 不計名額）或轉回 `pending`，
條件見下文的保留期與涵蓋依據。條目仍在 S 的待涵蓋紀錄一律保留；條目是否在 S 由最新已採納檢查點決定，所以釋放要等
之後採納的檢查點涵蓋這些條目或讓它們成為孤兒，或條目已不在本機；條目被涵蓋之後的處置見下文「涵蓋依據」。
本機一直採納不到新的檢查點而條目仍在本機時，這些紀錄維持佔用名額；名額已滿時新增的寫入持續以 `outbox-full` 被擋，
直到之後採納的檢查點使紀錄依上述處置離開待涵蓋。

**保留期** `LEDGER_ADMISSION_OUTBOX_RETRY_RETENTION_MS`（7 天）：

- 待送出紀錄自首次記下起超過保留期時，重送輪把它轉為 `permanent`（`retry-expired`），活動狀態轉為
  `permanent-reject` 並帶 `retryExpiredNotice`；這時取消會移除這筆紀錄。剛好 7 天的紀錄照常送出。
- 待涵蓋紀錄沒有時間保留期，依條目相對於切面的狀態與涵蓋依據處置（〔LEDGER-R-109〕）：
  - 條目仍在 S：保留，之後採納的檢查點會涵蓋它或讓它成為孤兒。
  - 條目已被涵蓋、條目是自有孤兒、或條目已不在本機：見下文「涵蓋依據」。
- 移除已涵蓋紀錄的整理在檢查點採納或邊界推進之後、以及開庫時執行：處置 `entryCid` 已被涵蓋的紀錄，不論
  狀態（`permanent` 紀錄移除，其餘見下文）；整理完成、而且整理期間沒有發生邊界 rollback 時，這些條目才可被淘汰
  （[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-047〕）。其他重送輪也處置條目已被涵蓋的待涵蓋紀錄。

**涵蓋依據**（〔LEDGER-R-109〕）：帳本層在本次開啟確認本機沒有落後之後，把最新已採納檢查點狀態（尚無檢查點時為
創世狀態）的 fold 去重集合、`derivedAt` 與那一代的 `log_head_cids` 交給寫入器；第一次交出前先等條目拉取閒置一次，
至多 30 秒。寫入器以它判定事件是否已被 fold 接受（不必然改變了狀態），並推算 fold 的年齡下限：max(本機時鐘 + 30 秒 − W, 依據的年齡下限)，
W 為 `LEDGER_FOLD_EVENT_DEDUP_WINDOW_MS`（8 天，[ledger.md](ledger.md) 〔LEDGER-R-124〕）；依據還沒到位時只用前項。
年齡判定只適用於單簽事件。處置：

- 條目已被涵蓋：多簽事件，以及事件內容解碼後不是物件或沒有數值型別 `timestamp` 的紀錄，移除；單簽事件的事件鍵在依據的集合內就移除；依據是目前這一代而鍵不在集合內時轉為
  `permanent`（`event-expired`）；還沒有目前這一代的依據時，事件已低於只看本機時鐘的下限就轉為 `event-expired`，
  否則保留到那一代的依據到位。
- 條目是自有孤兒：事件鍵在依據的集合內就移除；本執行期由 S 轉出的孤兒立即以同一事件重新建立；開庫時就已是孤兒
  的紀錄在依據到位之前不重建（單簽事件已低於只看本機時鐘的下限時轉為 `event-expired`），依據到位那一輪再判定。
  重新建立時事件已低於推算的年齡下限就轉為 `event-expired`。
- 條目不在本機：依據還沒到位時，單簽事件已低於只看本機時鐘的下限就轉為 `event-expired`，其餘保留；依據到位後，
  事件鍵在集合內就移除，已低於推算的年齡下限就轉為 `event-expired`，其餘以同一事件轉回 `pending`（`createdAt`
  重設）後送出。轉回後的待送出最多到待送出名額減去 `LEDGER_ADMISSION_OUTBOX_REBUILD_RESERVED_ENTRIES`（8）筆與
  `LEDGER_ADMISSION_OUTBOX_REBUILD_RESERVED_BYTES`（512 KiB），保留給新寫入，放不下的在一輪送完之後接著轉回。

轉為 `event-expired` 時釋放待涵蓋名額並帶 `eventExpiredNotice`；這筆工作可能已經入帳，也可能沒有送達，所以不轉
`permanent-reject`、不提供取消鍵。重送待送出紀錄時同樣先判定：條目不在 S 而事件鍵在依據的集合內時移除、不送出，
事件已低於推算的年齡下限時轉為 `event-expired`，兩者都在保留期判定之前。

**同一事件再寫入**（事件 bytes 相同即同一筆紀錄；既有紀錄不覆寫，`createdAt` 與 `entryCid` 不變）：

- 待涵蓋：回紀錄記下的條目 CID，不另外提交。
- 待送出：前一次其實已提交（條目已在 S 或已被涵蓋）時回那筆條目 CID；否則回 `retry-pending`（原因碼
  `already-pending`），不另做一次嘗試，也不計入重送退避。
- `permanent`：前一次其實已提交（條目已在 S 或已被涵蓋）時先依上文處置紀錄並回那筆條目 CID；否則事件已低於推算的年齡下限時不嘗試，回 `permanent-reject`（原因碼 `event-expired`），紀錄不變；
  其餘當成新的一次嘗試，紀錄重設為 `pending`（兩種名額都要放得下）；提交開始前失敗或取消時
  回到重設前的 `permanent` 狀態。

**失敗分類**：

- 永久失敗（既有永久碼與 `clock-mismatch`）：紀錄轉為 `permanent`，活動狀態轉為 `permanent-reject`；這一輪
  繼續處理其他紀錄。
- 個別失敗：原因只來自這筆事件本身，也就是 prepare 的准入檢查不通過（`event-not-admissible`）。這一筆留在
  待送出、照樣計算保留期，這一輪繼續處理其他紀錄，輪末排退避讓它再試。
- 整體性失敗：網路、帳本未開啟或未就緒、切面容量、名額、儲存失敗、挖礦逾時、重新建立用完等可能影響每一筆的
  暫時失敗。停止這一輪並退避，每次觸發至多多付一次失敗的嘗試。

**執行期重送**有三種觸發：每筆寫入處理之前、檢查點採納或邊界推進之後（孤兒交給寫入器之後，同時做移除
已涵蓋紀錄的整理），以及退避計時器。三者與開庫還原都在寫入器同一個依序執行的流程內：多個觸發同時到達時
合併成一輪，同一時間只有一輪，開庫還原不可重入。每一輪先整理待涵蓋紀錄，再依 `createdAt`（相同時依 `id`）
逐筆送出待送出紀錄。退避沿用 `LEDGER_RECOVERY_RETRY_DELAYS_MS`（[../程式參數/protocol.md](../程式參數/protocol.md)，
獨立計數）；寫入前與檢查點觸發不早於目前的退避間隔，但寫入前觸發在待送出名額已滿時不理會退避，計時器觸發
不理會退避；一輪全部送完或沒有待送出紀錄時退避歸零，`close` 撤除計時器。開庫時先讀一次事件日誌（讀不出時
開庫失敗），再把一輪不理會退避的還原排進流程後立即返回，開庫不等重送；這一輪在任何重送之前先做移除已涵蓋
紀錄的整理，其中的讀取失敗只排退避。

**延遲事件**：重送的事件 timestamp 與本機時鐘相差超過 `P2P_MESSAGE_TIMESTAMP_TOLERANCE_SEC`（30 秒）時照常
送出，事件內容與 timestamp 不變；這次嘗試的活動狀態帶 `code` `delayed-event`，提交成功後帶 `delayedNotice`。

**活動狀態與提示**：新寫入因名額被擋時活動狀態轉為 `outbox-full`，`code` 為 `outbox-pending-full`（待送出名額）
或 `outbox-awaiting-coverage-full`（待涵蓋名額）；寫入流程結束後仍維持，每一輪重送結束時重新檢查名額：新增
一筆已不會被擋就回到 `idle`，仍被擋而名額種類改變時更新 `code`。提示有 `delayedNotice`（較早記下的事件已
補送）、`retryExpiredNotice`（待送出紀錄移出）與 `eventExpiredNotice`（已無法自動確認或重新送出）三種，各自帶在之後
每一次活動狀態裡，直到被同種的新提示取代，不同種類互不取代；同一輪重送內的同種提示累計筆數。帳本工作狀態
元件以 `role="status"` 的非阻擋提示列顯示：延遲補送的提示 12 秒後自動收起，也可先關閉；兩種移出提示各自
顯示到使用者關閉為止；`retryExpiredNotice` 文案中的天數由保留期換算，`eventExpiredNotice` 的文案不帶天數，說明
這些工作可能已經入帳、也可能沒有送達。`outbox-full` 與其他失敗階段一樣以 `role="alert"` 顯示。

**格式不符的紀錄**：讀到欄位組合不是目前格式的紀錄時，以固定代碼 `admission-outbox-unsupported-format`
讓開庫失敗。上線前不做本機資料遷移（[專案生命週期.md](../專案生命週期.md)）；清空本機帳本保留事件日誌，
所以處置是在瀏覽器清除本網站的資料，治理簽署工具則刪除資料目錄的 `admission-outbox/`。

清空本機帳本資料與重新啟動到較新一代都不開統一 DB，事件日誌保留，重新連線後待送出紀錄照常送出、待涵蓋紀錄依
涵蓋依據移除、以同一事件重新送出或轉為 `event-expired`
（[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-117〕、〔LEDGER-R-118〕）。

## 6. UGC 本地快取 LRU（Helia GC）

玩過的 UGC GLB 會在本地 Helia 累積 pin（GLB 大小上限見 [零件與共用介面.md §7.2](../建模參數/零件與共用介面.md#72-場地約束)，單件雖有上限但長期累積可達 0.5–1GB），配合 ledger 本地保留（[ledger.md § 客戶端 Storage](ledger.md)），無 LRU 則約 2–3 年觸 quota 上限被靜默清掉。LRU 只自管「哪些 CID 保留 pin / 何時 unpin」，pin 與 unpin 經快取的 pin 埠以 Helia 的 pin 紀錄格式寫入引用紀錄，實際 block 移除交給 Helia 原生 `helia.gc()`（reference-counting GC）。

### Shell-lifetime storage authority

支援 IndexedDB 的 production browser 由 `AppShell` single-flight 建立一個
`BrowserUgcCacheAuthority`，生命週期不依賴登入或 physical connectivity。它只啟動無 libp2p／
Bitswap 的 `createHeliaLight`，一次開啟 Ledger content blockstore 與 pin datastore，擁有唯一
`UgcCacheLruService` 與 locked local CID reader；offline／未登入初始化不得發出網路請求。公開
settings 保存 `ugcContribution` 仍是純資料 action，永遠不建立或重試 authority。

authenticated online generation 各自擁有 libp2p／Bitswap Helia、Orbit entry store 與 transport，
但只以 non-owning adapter 借用 authority 的同一 blockstore／datastore，帳本的 pin 經 authority 提供的帳本 pin 操作寫入。borrowed
adapter 沒有 owning `open`／`close`／`start`／`stop`；generation stop、logout、disconnect、reset
與 reconnect 不關閉 content storage、pin state、local CID reader 或 LRU，新 generation 繼續借用
同一 authority。

authority 的 borrowed Ledger surface 對讀取轉送，並讓所有 block／pin mutation、streamed／batched
mutation 與 datastore `batch().commit()` 取得同名 origin-exclusive Web Lock；介面完整涵蓋
`putMany`、`deleteMany`、`getMany`、`getAll`、`query` 與 `queryKeys`。online Helia 自己的
generation-local lock 不取代此 boundary，只有 authority 可執行 GC。LRU 的 internal pin／GC
surface 已持有同一 non-reentrant origin lock 時不得重取；跨 tab 也以相同 Web Lock name 序列化。

authority creation failure 保留 local UI，但 pressure fail-closed，且 online Ledger/cache 不得另開
direct-IDB owner；非 `off` 顯示 `runtime-not-started`，`off` 仍為 `inactive`。settings／status refresh
不 retry，只有明示 online shell lifecycle 可重試。final disposal 先阻止新 race session，於 generation
provider 尚有效時 abort／drain tracked race lease，再清 online app／generation 與 in-flight work；
之後 detach callback、`lru.shutdown()`，最後 close-once authority／IndexedDB handle。每步失敗仍
繼續後續 cleanup，最後依確定順序丟出原 error 或 `AggregateError`；disposal-won initialization 的
late close failure 也納入同一彙整。

### Pin 分類（保留優先級）

| 類別                                           | 規則                                                                              | unpin 時機                                                     |
| ---------------------------------------------- | --------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| `builtin:*` 公版資產                           | **隨版靜態檔＋SW cache-first**（非 Helia pin、不入 LRU 記帳；離線效果等價永 pin） | —（隨版本快取汰換）                                            |
| 玩家自己上傳的 UGC                             | 永 pin；命中仲裁黑名單時移除 `mine` 永久來源                                      | 玩家明確刪除，或命中仲裁黑名單後依 LRU 自然衰減                |
| 身份資產庫中的 UGC                             | 永 pin；`library` 與其他 ownership 獨立；命中仲裁黑名單時移除 `library` 永久來源   | 最後一個身份移除入庫、身份成功刪除後，或命中仲裁黑名單後依 LRU 自然衰減 |
| 當前 loadout 引用的 UGC（`carRotation`、N 台） | 永 pin；命中仲裁黑名單時移除 `loadout` 永久來源                                   | 切換 loadout 或命中仲裁黑名單後降「最近使用」                  |
| 當前房間他人 loadout UGC                       | 永 pin（**race lock**）                                                           | 比賽結束後降「最近使用」                                       |
| 最近使用過的 UGC                               | LRU 候選                                                                          | 超過目前平台／貢獻等級的 trigger 後依 LRU 順序 unpin 至 target |

UGC 的 pin 以作品 CID 為根。快取的 Helia 登錄 dag-cbor codec。作品有 pin 根紀錄時，pin 直接成功，不檢查區塊；沒有時由
作品根走訪到內容的全部區塊，任一區塊不在本機就在寫入引用紀錄之前失敗，全部區塊的引用紀錄寫入後才寫入 pin 根紀錄。
引用紀錄採 Helia 的 pin 紀錄格式，每個區塊一筆，內容為持有它的成員集合，引用數等於集合的成員數，
集合為空時刪除紀錄；Helia 的 GC 與刪除檢查以紀錄是否存在決定保留。快取的成員是可達這個區塊的 pin 根；同一個根對一個區塊
只計一次，與內容含幾個相同區塊、區塊位於第幾層無關。

帳本與快取共用引用紀錄，各自記帳：帳本持有的區塊以一個固定的帳本識別為成員，單塊持有，不走訪其他區塊。區塊的位元組相同時共用
同一筆紀錄，任一方持有即保留；快取取消作品時只移除該作品的 pin 根，帳本的成員留著。帳本查詢區塊是否已持有時只看自己的
成員；加入時，本機沒有的區塊先由線上世代取得，再於 origin lock 之內確認區塊在本機並更新紀錄，不在本機時失敗，不寫入紀錄。

任一區塊由至少一件 pin 中的作品可達，或由帳本持有時，GC 保留它；沒有引用紀錄的區塊由 GC 移除。內容相同或只共用部分
區塊的作品各自 pin、各自取消：取消其中一件並執行 GC 後，另一件的作品根與內容都保留。對已 pin 的作品再次 pin 不改變
引用紀錄，只更新本機記帳的分類、大小與最近使用時間。資產庫的 pin 協調只納入作品根與內容區塊都在本機的作品。

沒有記帳的作品先以 `lru` 記帳再 pin；pin 失敗時撤回引用紀錄與記帳，撤回失敗時記帳留下。取消時先移除 pin 根紀錄，再移除
引用紀錄，最後刪除記帳。因此 pin 或取消中斷後，作品可能記帳為 `lru` 而沒有 pin 根紀錄，引用紀錄可能只有一部分；再次 pin
這件作品（包含以 `lru` pin）時補齊引用紀錄與 pin 根紀錄，淘汰時移除留下的引用紀錄。這個狀態下的再次 pin 失敗時，已有的引用紀錄與
記帳留著。

> **race lock 硬規**：比賽期間絕不可 unpin 任何 race-relevant CID，否則賽到一半 GLB 消失 → 物理算崩潰。

資產庫名單位於 per-identity sealed `asset-library` domain；裝置 GC 投影只保存 CID reference count 與
conservative flag，不保存 owner mapping。刪除 profile 時先以 PIN 驗證的 callback-scoped key 解密並
準備差異，profile／container 成功刪除後才減少引用。加密備份匯入無法在鎖定狀態得知名單內容，故
先標記 conservative，寧可暫時過度保留，不可讓 GC 低估保護集。

仲裁黑名單高於 `mine`／`loadout`／`library` 永久來源：CID 命中仲裁黑名單時，ownership
normalization 移除這三類來源，之後只按一般 LRU 自然衰減；仍有效的 race lease 不受影響。仲裁黑名單
變動後重新排程 reconciliation。現行契約不要求立即 purge。Provider 範圍的 DMCA 下架不影響本機
永久來源（[D-20260803-04](../decisions/D-20260803-04-Provider-scoped-DMCA與私有簽章收件匣.md)）。

### 離線組裝與本機測試

- 本機可用的鏈上 CID 集合 ＝ 所有本機 loadout 引用的 CID 聯集，且必須由 authority 的 locked
  local CID reader 以 storage-only `has/get` 讀出；不得另開第二個 raw
  `IDBBlockstore('open4wd/ledger/blocks')`、啟動 Bitswap，或以 metadata／pin 記錄假定 bytes 存在。
- 正式車位一般候選為公版與目前身份資產庫；只有 local CID reader 證明 bytes 存在且 canonical
  驗證成功者可裝。本機測試車位再加 `local-parts`。
- `local-tracks` 只可用於 local-test；正式房間 ／ 配對 ／ 賽事提交再次拒絕 `local:` 場地。
- 任一 bytes 缺席時保留 loadout，但禁止測試並列出缺少資源；不可使用 proxy GLB。
- App「清除 UGC 快取」只清 `lru`，不登出，也不清 `loadout`／`mine`／`race-lock`。

### CAR 保存與 exact-root 本機補回

`UgcArchiveAccess` 是 local-only port，只有 `exportCar(root)` 與 `importCar(bytes)`；不得暴露
creator submission、ledger 或 provider mutation。CAR 的 root 是作品 CID；匯出依
[資料系統.md §2](../資料系統.md#2-cid-命名空間) 〔LEDGER-R-128〕讀出作品根與內容的完整 exact block set，再建立標準
CAR v1。匯入驗一 root、作品根、全部 reachable blocks、CID digest、80 MiB logical、1 MiB 單 block、
81 個內容 blocks 與 canonical re-import 的內容 CID，再以一個 verified batch 交給唯一 storage
authority。寫入中斷留下的已驗 partial blocks只可作 resumable cache，不得宣稱 root 完整可用；
作品根與內容的全部區塊都在本機時，才視為本機已持有該作品。

LRU metadata 分開記 `logicalSizeBytes` 與 root 可達的 `physicalBlockBytes`，後者含作品根區塊；共享 block 的實際全庫
去重占用由 blockstore/quota authority 計算，不得把 logical bytes 當磁碟用量。已存在的 block
可視為成功；新補回的 root best-effort 記為 `lru`，不升為 `mine`、`loadout`
或永久 pin。匯入流程不啟動網路，也不依賴登入、Ledger 或 pinning capability；日後正常建立
online generation 時，同一 authority 的 block 才可能經 Bitswap 供應。匯入不是 UGC 上傳，
不得呼叫 similarity、文字黑名單、收費、簽章或 `ugc-upload` 路徑。

### LRU Service

```typescript
@Injectable({ providedIn: "root" })
export class UgcCacheLruService {
  constructor(
    private helia: Helia, // 只用於 gc()
    private pins: {
      add(cid: CID): Promise<void>;
      rm(cid: CID): Promise<void>;
    }, // 以 Helia 的 pin 紀錄格式讀寫引用紀錄與 pin 根紀錄
    private idb: UnifiedDb,
    private online: OnlineStatusService,
    private usagePolicy?: () => {
      triggerUsageRatio: number;
      targetUsageRatio: number;
    },
  ) {} // idb＝§5 openUnifiedDb 連線（原生）

  async touch(cid: CID): Promise<void> {
    /* 更新 lastUsedAt */
  }
  async pin(
    cid: CID,
    category: UgcCacheMeta["pinCategory"],
    sizeBytes: number,
  ): Promise<void> {
    /* 沒有 meta 時先寫 lru meta；this.pins.add；再寫分類、大小與 lastUsedAt */
  }
  async reclassify(cid: CID, c: UgcCacheMeta["pinCategory"]): Promise<void> {
    /* loadout 切換 / race lock 解除 */
  }

  /** 觸發 LRU GC，回收至本次 snapshot 的 active-policy target */
  async maybeRunGc(
    options: { forceWhenCritical?: boolean } = {},
  ): Promise<{ ranGc: boolean; freedBytes: number }> {
    // 一次 serial GC 固定擷取同一對 policy，未提供 getter 時維持既有 0.70／0.60。
    const { triggerUsageRatio, targetUsageRatio } = this.usagePolicy?.() ?? {
      triggerUsageRatio: 0.7,
      targetUsageRatio: 0.6,
    };
    const online = await this.online.verifyConnectivity();
    if (options.forceWhenCritical !== true && !online)
      return { ranGc: false, freedBytes: 0 }; // 一般離線不 GC
    const est = await navigator.storage.estimate();
    const usage = est.usage ?? 0;
    const quota = est.quota ?? 0;
    const ratio = quota > 0 ? usage / quota : 0;
    if (quota <= 0 || ratio <= triggerUsageRatio)
      return { ranGc: false, freedBytes: 0 };
    if (
      options.forceWhenCritical === true &&
      ratio <= STORAGE_CRITICAL_USAGE_RATIO &&
      !online
    )
      return { ranGc: false, freedBytes: 0 }; // offline 只允許 strict critical
    let needFree = usage - quota * targetUsageRatio,
      freed = 0;
    const evictable = (await this.idb.getAll("ugc-cache-meta"))
      .filter((m) => m.pinCategory === "lru")
      .sort((a, b) => a.lastUsedAt - b.lastUsedAt); // 最舊先 evict
    for (const m of evictable) {
      if (needFree <= 0) break;
      try {
        await this.pins.rm(m.cid);
      } catch {
        continue; // meta 留著，不計入回收量
      }
      await this.idb.delete("ugc-cache-meta", m.cid).catch(() => undefined);
      freed += m.sizeBytes;
      needFree -= m.sizeBytes;
    }
    await this.helia.gc();
    return { ranGc: true, freedBytes: freed };
  }
}
```

`UgcCacheMeta`：`{ cid, pinCategory: 'builtin'|'mine'|'loadout'|'race-lock'|'lru', sizeBytes, lastUsedAt, pinnedAt }`（時間為本地牆鐘，純客戶端快取 metadata，不入帳本 / derive）。

> **併發互斥**：pin／reclassify／GC 全走單一操作佇列（serialize）與 authority 的 origin-exclusive lock，且 evict 逐筆重讀 meta 現值、非 `lru` 即跳過——GC 迭代期間的 race-lock 升類不得被過期快照覆滅。online borrowed mutation 也走同一 origin lock；LRU internal pin／GC 已持鎖時不重取 non-reentrant lock。

### GC 觸發時機

| 時機                                    | 行為                                                                                                          |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| 啟動時（恆定執行）                      | `releaseAllRaceLocks()` 在既有 exclusive CID guard 下只降級 stale／expired owner lease；live owner lease 保留 |
| 比賽頁收攤後本機沒有進行中的比賽（解除 race-lock，`RACE_LOCK_GC_DELAY_MS` 5s 後） | `maybeRunGc()`                                                                                                |
| 玩家手動「清除 UGC 快取」（設定頁）      | 強制 GC 所有 `lru` 類，不看用量                                                                               |
| 啟動時 quota > 90%                      | networkless authority 即使 offline／未登入也直接強制 GC 至 active target；等於 90% 不觸發                     |
| 上傳新 UGC 前                           | 預先 `maybeRunGc()`，避免上傳中途 quota 失敗                                                                  |

每筆 race lock 必須有合法 owner／expiry lease；缺欄或形狀錯誤直接拒絕。reconciliation 與 GC
都在相同 exclusive guard 下重讀並尊重 live owner lease；不得因另一個 tab 的 lease尚有效而把
CID 降為 `lru` 或 evict。

### 容量警告與貢獻政策

`usagePolicy()` 由最新 sanitizer 後的 `ugcContribution.level` 與既有 iOS／iPadOS 偵測解析；不重建
`UgcCacheLruService`，以保留其 serialize、origin lock、race lease 與永久所有權。每次 GC 起始時
固定擷取一對 trigger／target；未注入 getter 的 test／host 維持 0.70／0.60。

| 平台             | `off`       | `standard`  | `generous`  |
| ---------------- | ----------- | ----------- | ----------- |
| desktop／non-iOS | 0.70 → 0.60 | 0.80 → 0.70 | 0.85 → 0.75 |
| iOS／iPadOS      | 0.50 → 0.40 | 0.60 → 0.50 | 0.70 → 0.60 |

箭頭左側是 trigger、右側是 GC target。只有一套 active-level 警告規則：

1. 解析目前平台／level 的 trigger 與 target；用量小於或等於 trigger 時不警告。
2. 用量超過 trigger 且離線時不 unpin，顯示 `cleanup-deferred-offline`，待連線後正常 GC。
3. 用量超過 trigger 且在線時執行正常 GC、重新 estimate；結果仍高於 target 時顯示
   `insufficient-evictable-space`，GC 失敗時顯示 `cleanup-failed`。
4. 啟動時嚴格 `usage/quota > 0.9` 只作為進入 forced GC 的門檻：即使離線也朝同一 active-policy
   target 強制回收，重估後仍套用第 3 點。仍嚴格大於 0.9 可顯示 `critical-after-cleanup`；若已低於
   0.9 但仍高於 target，必須顯示 `insufficient-evictable-space`，而非靜默。GC 失敗顯示
   `cleanup-failed`；等於 0.9 不進 forced critical 路徑。

離線正常 GC 不執行，因 unpin 後無法重抓 UGC；只有上述啟動 critical 路徑可由 networkless authority
離線回收。設定降級立刻保存並保留同一 LRU，但正常 GC 延後；超過新 trigger 時顯示
`cleanup-deferred-offline`，reconnect 後由借用相同 authority 的新 online generation 重新評估。若
用量未超過新 trigger，不製造警告。storage estimate 不可得時不虛構警告或 active 成功。

### 6.1 加密本機備份 I/O

`.open4wd-backup` 不走無界 `Blob`：可用 File System Access 時直接寫出 CAR frames；否則先寫 OPFS
暫存檔，再由 `File` 觸發下載；兩者都不可用時才允許具硬上限的記憶體後援。外層 ciphertext 與
匯入後的 verified plaintext chunks 同樣使用 OPFS spool，工作完成或失敗都清除暫存。匯入先完成
AEAD／CID／CAR／schema 驗證與 GLB 重驗，正式 IndexedDB 寫入不得兼作暫存。

## 7. iOS Safari 補強

| 限制                                   | 緩解                                     |
| -------------------------------------- | ---------------------------------------- |
| PWA install 流程不直觀（需從分享按鈕） | onboarding 圖示說明                      |
| 7 天未開的儲存可能被清除               | 請求 persistent storage + 提示備份助記詞 |
| Service Worker 限制較多                | 用標準 API，不依賴 Apple 不支援功能      |
| WebRTC 後台被暫停                      | 比賽中提示「請保持應用前景」             |

iOS／iPadOS 使用上表較低的每等級 policy；persistent storage 已授予也不改變此平台判定。

## 8. 跨模組對接

| 模組                                                                          | 對接                                           |
| ----------------------------------------------------------------------------- | ---------------------------------------------- |
| [部署資訊.md §6](../部署資訊.md)                                              | manifest / SW 策略總表 / 離線可玩範圍          |
| [版本規範.md §8](../版本規範.md) · [流程/升版.md §5](../流程/升版.md) | SW 升版機制 / `CLIENT_VERSION` build 嵌入      |
| [key-manager.md](key-manager.md)                                              | `encrypted-keys` store（加密助記詞 / profile） |
| [ledger.md](ledger.md)                                                        | 客戶端 Storage 保留 / Helia pin                |
| [建模參數.md](../建模參數.md)                                             | GLB 大小上限（LRU 容量估算）                   |
| [i18n.md](i18n.md) · [語系清單.md §2](../語系清單.md)                         | 四語系 manifest 文案（`app.tagline`）          |
