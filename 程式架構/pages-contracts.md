---
type: impl
domain: ["前端主題", "比賽房間"]
summary: 路由頁面、AppDataProviders、O4Viewport 與 RaceSession 的資料入口契約
authority: null
slug: null
---
# Pages contracts 實作契約

> **本檔角色**：`src/pages/` 與 `src/pages/contracts/` 的 implementation authority。
> 頁面 route、元件資料 shape 與 fallback 維持現況；視覺規格由美術與主題文件持有。

## 1. 頁面構圖層

`pages/` 實作 [程式架構.md §13](../程式架構.md) 的 22 個 route 構圖層，每頁獨立設計；
editor 與 settings 的自帶頁除外。頁面不得繞過 contracts 直接抓取領域內部狀態。

## 2. 唯一資料入口

`pages/contracts/` 是頁面唯一資料入口，包含十四域 `AppDataProviders` façade、
`O4Viewport` 場景描述子、`RaceSession` 迴圈契約與
`createOpen4wdApp` 組裝形。假 provider 與真實作必須保持同型別互換；真實作只由
bootstrap、viewport 與 race-runtime 注入。

`ugc` 域提供作者的作品維護：`retire(cid)`、`renew(cid)`、`unretire(cid)` 各送出一筆 `UgcMaintenanceEvent` 並回傳確認後的
退役階段，資格不符時回 [ledger.md §7](ledger.md#7-ugc-退役生命週期p5純-derive) 的原因碼；`myWorks()` 列出本人作品。
`requestPreservation(cid)` 要求已啟用寫入的 pinning 節點保存本人未退役的作品，不寫入帳本；
`subscribePreservation(cid, onChange)` 推送各 pinning 節點的保存狀態
（[pinning-service.md §2.1](pinning-service.md#21-客戶端的保存請求佇列)）。`detail(cid)` 的 `maintenance` 只在作者檢視
自己的作品、且作品不在黑名單時有值；候選期時帶目前的自動退役時刻 `autoRetireAt` 與以現在時間續期後的時刻 `renewedRetireAt`。

三個維護方法在資格檢查之前另回下列原因碼；`requestPreservation` 只回前兩項、`errors.preservation.not-author`，以及 ledger.md §7 的
`unknown-cid`、`blacklisted`、`retired`：

| 原因碼                                                                        | 情況                             |
| ----------------------------------------------------------------------------- | -------------------------------- |
| `errors.runtime.online-required`                                              | 離線，或線上服務沒有就緒         |
| `errors.keyManager.locked`                                                    | 身分已鎖定                       |
| `errors.onboarding.chain-locked`、`errors.onboarding.mutation-policy-unregistered` | 新手引導未完成；動作沒有登記上鏈規則 |

## 3. 責任連結

- UI 元件、token、RWD 與 a11y：[ui-frontend.md](ui-frontend.md)
- Bootstrap 真件接線：[bootstrap.md](bootstrap.md)
- 比賽／結果 route identity：[race-routing.md](race-routing.md)
- 頁面視覺與互動線框：[../美術資源/頁面線框.md](../美術資源/頁面線框.md)
