---
type: impl
domain: ["經濟", "UGC版權", "比賽房間", "版本部署"]
summary: 站點組裝、正式 provider、derived registry 與 runtime 接線契約
authority: null
slug: null
---
# Bootstrap 實作契約

> **本檔角色**：`src/bootstrap/` 的 implementation authority。它只下放原有組裝責任，
> 不改 provider trust、事件驗證、資產來源、wire 或 release gate。

## 1. Derived registry 與收件鏈

站點依既有順序組裝
`economy → ugc-fork → ugc-rating → reputation → moderation → matchmaking → anti-piracy`；
順序是共識的一部分。live 收件驗證總組合維持 match-result 的 matchId／roster 綁定、loadout
參與證明、既有三道驗證、仲裁投票／撤回／結果、blacklist 與評分資格，並維護 state 同步
鏡像與指紋索引。

## 2. Browser runtime 與資產來源

瀏覽器真埠工廠負責 Helia 動態 import，關閉時 ledger 先、Helia 後。統一 `asset-source`
解析 `builtin:`、`local:` 與 CID 三路來源，維持 CID LRU 記帳與 in-flight 合流；
viewport、race 與 extras 使用同一位元組來源。

## 3. App 組裝與 provider 邊界

`createOpen4wdApp` 以 dependency injection 組裝，`raceSessionFactory` 由
`race-runtime` 提供真件。十四域真 `AppDataProviders` 的網路互動面一律走傳輸埠；
未接線時回 `errors.p2p.offline`。Quick Match 由 room-runtime 消費 room discovery
snapshot，再走一般 participant admission。

只有 ledger／genesis 是部署 trust root。signaling、bootstrap 等 provider 候選只可在 runtime
由玩家設定、當次 invite 或 community registry 取得，不寫入 build profile。

### 3.1 首頁之外才載入的模組

下列程式不在首次載入的檔案內，第一次需要時才以動態 `import()` 取得。它們同樣列入 Service Worker 的 install
precache（[pwa-offline.md](pwa-offline.md)），安裝完成後離線可載入。

| 內容 | 載入時機 | 載入完成之前 |
| --- | --- | --- |
| 備份服務與備份資產驗證 | 讀取可備份的內容、匯出、檢查匯入檔 | 讀到可備份的內容之後才能匯出；匯出與檢查期間顯示忙碌 |
| 節慶圖示訊息的 manifest | 設定頁顯示九宮格、建立線上世代 | 見 [race-messages.md §2](race-messages.md) |
| 來源檢查點證明的驗證 | 建立線上世代、查詢本次部署的帳本位址 | 不建立網路節點與帳本 |
| DMCA client 與快取驗證 | 查詢或提交 DMCA、還原收件匣快取、開啟透明度頁 | 該次操作等待 |
| 本機車庫與材質表 | 讀寫本機車庫 | 讀寫等待；性能指標顯示沒有數值，載入後重算 |
| BIP39 與英文字表 | 建立、匯入身分，紙本備份比對 | 該次操作等待 |
| UGC 快取、聊天、評分表與網路套件 | 建立線上世代 | 停在連線中 |

同一個模組同時的呼叫共用一次載入，成功結果留用。瀏覽器在同一次頁面載入期間會記住取得失敗的程式檔，玩家以重新載入頁面
重新取得它。

下列畫面讀取失敗時顯示錯誤說明：錯誤是 `errors.runtime.module-load-failed` 時提供「重新載入頁面」，其他錯誤提供「重試」。

- 車庫頁與零件配置頁的車庫資料。
- 設定頁的資產庫清單、可備份的內容、節慶圖庫與網路模式。

社群作品頁與作品詳情頁讀取資產庫清單失敗時以 toast 說明，錯誤是 `errors.runtime.module-load-failed` 時附「重新載入頁面」。

建立線上世代時，網路套件、UGC 快取、聊天、評分表、節慶圖庫或帳本位址計算的程式載入失敗，就停在 `local-ready`，錯誤代碼
`module-load-failed`，離線列說明原因並提供「重新載入頁面」。

來源檢查點證明是部署信任根的一部分。帶有證明的部署在證明驗過之後才建立網路節點與帳本；驗證程式載入失敗時停在
`local-ready`，錯誤代碼 `ledger-initial-checkpoint-proof-load-failed`，離線列說明原因並提供重新載入頁面。證明內容驗不過時停在
`local-ready`，之後的啟動不重試。兩種情況都不以沒有證明的狀態繼續。

車庫頁第一次讀到車庫之前顯示載入中。車庫頁與零件配置頁讀取失敗時以錯誤說明取代配裝。零件配置頁換車位時清空上一個車位的配裝與檢查結果。零件配置頁在讀到配裝之前與讀取失敗時停用檢查、本機測試與儲存。設定頁的資產庫清單讀取失敗時以錯誤說明取代清單，不顯示成空清單。

## 4. 導覽

- 模組主幹與開發階段：[程式架構.md §3](../程式架構.md)
- 抽象介面：[interfaces.md](interfaces.md)
- 房間 runtime：[room-runtime.md](room-runtime.md)
- 比賽 runtime 與 route identity：[race-routing.md](race-routing.md)
