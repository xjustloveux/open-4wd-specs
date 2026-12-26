---
type: impl
domain: ["UGC版權", "資安"]
summary: 第一層 Inbox 的 dmca 與仲裁分頁：provider 案件的簽章快照、已讀與更新生命週期，仲裁案件的讀取與投票
authority: null
slug: null
---

# inbox（持久收件匣）

> **本檔角色**：定義 client 的第一層 `/inbox`：dmca 分頁的來源抽象、本機最小快照、已讀標記、
> 更新排程與身分隔離，以及仲裁分頁的讀取與投票。Provider 端 DMCA wire 與案件處理見 [dmca.md](dmca.md)，
> 仲裁規則見 [moderation.md](moderation.md)，玩家流程見 [DMCA.md](../流程/DMCA.md) 與
> [檢舉與仲裁.md](../流程/檢舉與仲裁.md)。對應 `src/inbox/`、`src/pages/inbox-page/` 與
> `src/pages/shared/arbitration-inbox.ts`。

## 1. 邊界與導覽

- `/inbox` 是 Player Shell 的第一層固定目的地，受 `requireUnlockedGuard` 保護，有兩個分頁：

| 分頁 | 內容 | 資料來源 |
|---|---|---|
| `/inbox?tab=dmca` | 身分定向的著作權通知 | 玩家所選的 provider，經 `InboxCoordinator`（[§2](#2-公開型別與分層) 到 [§7](#7-dmca-顯示與-action-矩陣)） |
| `/inbox?tab=arbitration` | 本人在面板內、投票中的仲裁案件 | 帳本狀態，經 `AppDataProviders.moderation`（[§9](#9-仲裁分頁)） |

- 其他 tab 值與省略 tab 一律正規化為 `dmca`。切換分頁以網址的 `tab` 為準。
- 未解鎖時不讀本機快照、不查 provider、不讀仲裁案件、不顯示 badge；安全的 `returnUrl` 會保留
  目前分頁，解鎖後回到原頁並將焦點移到標題。
- Inbox 只收身分定向且需再次處理的持久事項。一般遊戲提示是短暫 toast，不進 Inbox。
- 每筆 provider 案件保留 `providerId` 與 UI 用 label；沒有官方或跨 provider 合併的 provider 案件清單。單一
  provider 的案件不形成 client 的 UGC use-gate。

## 2. 公開型別與分層

`src/inbox/types.ts` 的核心契約如下：

```typescript
type InboxKind = "dmca";
type InboxBucket = "actionable" | "pending" | "resolved";
type InboxCacheState = "live" | "stale";

interface InboxSource {
  readonly kind: InboxKind;
  discover(signal: AbortSignal): Promise<readonly InboxProviderDiscovery[]>;
  loadProvider(
    provider: InboxProviderRef,
    peerId: PeerId,
    signal: AbortSignal,
  ): Promise<InboxProviderLoad>;
  restore(record: InboxSnapshotRecord, peerId: PeerId): InboxRestore; // { items, truncated }
  loadDetail(
    providerId: PeerId,
    peerId: PeerId,
    itemId: string,
    signal: AbortSignal,
  ): Promise<InboxDetailLoad>;
  restoreDetail(record: InboxDetailRecord, peerId: PeerId): unknown; // 不合格時為 null
  subscribeInvalidation(listener: () => void): () => void;
}
```

`loadProvider` 回 `complete`（取得到最後一頁，附可保存的快照）或 `partial`（中途失敗，附已取得的項目與失敗代碼）；第一頁就失敗
（一頁都沒有取得）時拒絕。

分層責任：

| 元件 | 責任 |
|---|---|
| `InboxCoordinator` | 綁定 PeerId、還原本機狀態、逐來源更新、錯誤隔離、排序、未讀、toast 與排程 |
| `InboxSource` | 發現自身 provider、載入單一 provider、驗證並正規化 item、還原可信 snapshot |
| `DmcaInboxSource` | 將 `ProviderDmcaInboxSummary` 映射為 bucket、action 與 stale/live 狀態；取得與驗證單一案件明細 |
| `InboxLocalStore` | 保存 PeerId-scoped 簽章快照、明細與 read marker，不認識 DMCA 法律語意 |
| `ProviderDmcaAccess` | 只列玩家設定或已 watch 的 DMCA provider，逐目標載入並保留 provider 邊界 |

`InboxCoordinator.state` 發布 `InboxState`：`peerId`、排序後 `items`、`unreadCount`、
`activeKind`、頁內 `announcement`、`refreshing`、逐 provider `providerErrors`、`persistence` 與
`cacheTruncated`。一個 provider 失敗只產生自己的錯誤與 backoff，不遮蔽其他成功來源。

## 3. 本機儲存

收件匣資料存於目前身分的 sealed identity container（[key-manager.md §5.1](key-manager.md#51-sealed-identity-container)），
每類資料一個 domain，只在解鎖中可讀寫：

| Domain | 內容 | 上限 |
|---|---|---|
| `inbox-dmca-<h>` | 一個 provider 的清單快照 `{ receivedAt, pages }`：最近一輪完整取得的各頁簽章回應，依取得順序；`<h>` 為 providerId 的 SHA-256 前 32 個小寫十六進位字元 | DAG-CBOR 編碼 1 MiB |
| `inbox-details` | 案件明細 `{ peerId, kind, providerId, itemId, receivedAt, envelope }` 的清單，最近使用的在前；`envelope` 是明細的簽章回應 | DAG-CBOR 編碼 512 KiB |
| `inbox-read-markers` | `{ id, peerId, kind, providerId, itemId, updatedAt }`；`id` 為 `[peerId, kind, providerId, itemId]` 的 JSON tuple | — |

- 清單快照每輪完整取得後整個取代。編碼超過 1 MiB 時只保留排在前面（案號較新）而放得下的頁；連第一頁都放不下時這次寫入失敗。
- 寫入明細時把它放到最前，總編碼超過 512 KiB 時淘汰最久未用的明細；讀到明細時把它移到最前（這次寫入失敗不影響讀取結果）。
- 一輪完整取得之後，刪除該 provider 中已不在清單內的案件的已讀標記。
- 寫入與移除都指定所屬身分；實際寫入時目前身分已不同即放棄。
- 快照與明細不保存 provider URL、通知人或上傳者姓名、email、電話、地址、法律敘述或人類簽名。簽章回應保留 provider 的
  密碼學簽章，供離線重新驗證 signer 與內容；這不等於保存 Notice／Counter-Notice 的人類簽名。

寫入快照、明細，或刪除過期的已讀標記失敗時，`InboxState.persistence` 為 `memory`，畫面顯示資料只在記憶體；下一次快照寫入成功時恢復
`persistent`。刪除 profile 呼叫 `deletePeer(peerId)`，清除網站資料呼叫 `clearAll()`，兩者移除目前身分的上述全部 domain；一般
lock／登出只清記憶體，不刪該 PeerId 的持久資料。

## 4. 取得與驗證

Provider 端的 wire、分頁與錯誤回應以 [dmca.md §3.1](dmca.md#31-provider-scoped-簽章收件匣) 為準。收件匣的目標是玩家設定的
provider 與已 watch 的 provider：前者的 provider PeerId 與能力取自 descriptor，後者取自本機 watch 記錄並視為開啟 counter-notice。
Client 只對開啟 legal notice 或 counter-notice 的目標送收件匣請求，兩者都未開啟時以 `capability-disabled` 不送出；每次請求以
目前解鎖的 PeerId 簽章並產生新的 nonce，逾時預設 5 秒。下文「目標的 provider PeerId」即上述來源的值。

### 4.1 回應的接受條件

Live 回應全部符合下列條件才採用，任何一項不符時整份回應不採用：

1. 回應本體至多 64 KiB（宣告的 `content-length` 或實際讀到的位元組超過即 `response-too-large`），並為合法 UTF-8 JSON（不合法時為 `invalid-response`）。
2. Wire 鍵集合精確，`nonceHex`、`signatureHex` 為 16、64 bytes 的小寫十六進位；Ed25519 簽章有效且 signer 等於目標的
   provider PeerId。不符合時為 `invalid-signature`。
3. Payload 鍵集合精確、`type` 相符、`providerId` 等於目標的 provider PeerId、`subjectPeerId` 等於目前 PeerId、
   `generatedAt` 為安全整數、`requestNonceHex` 等於這次請求的 nonce；`generatedAt` 與 wire `timestamp` 各自與本機時間相差不超過
   五分鐘。
4. 清單頁：`before` 等於請求的 `before`；`before`、`nextBefore` 為 null 或 ULID；`entries` 至多 100 筆、案號嚴格遞減且都小於
   `before`；`nextBefore` 不是 null 時本頁恰為 100 筆且 `nextBefore` 等於最後一筆的案號。
5. 摘要：鍵集合精確（`waitingPeriodEndDate` 可省略，出現時為安全整數）；`noticeId` 為 ULID；`legalStatus` 為六個
   `DMCANoticeStatus` 之一；`resourceAvailability` 為 `withdrawn`、`restoring`、`available`、`partial`、`missing` 之一；
   `litigationHold` 為布林；`updatedAt` 為安全整數；`cidCount` 為 1 到 20 的整數；`resourceCounts` 恰有 `withdrawn`、
   `restoring`、`restored`、`absent`、`unrestorable` 五個鍵，各為 0 以上的安全整數，總和等於 `cidCount`。
6. 明細：案件欄位同摘要；`noticeId` 等於請求的案號；`affectedCIDs` 為 1 到 20 項、各項為 CIDv1 的 canonical base32 字串且不重複；
   `resourceByCid` 的鍵與 `affectedCIDs` 一一對應，每個值為五個資源狀態之一。
7. 通過以上各項後，signer 與 nonce 寫入共用的 `ProviderDmcaReplayGuard`；五分鐘內重複出現時為 `invalid-signature`。

第 3 到 6 項不符時為 `invalid-response`。HTTP 401 為 `unauthorized`、403 為 `forbidden`、429 為 `rate-limited`；明細的 404 為
`not-found`（provider 不區分案件不存在或不屬於本人）；其他非 2xx 為 `http-error`。案號不是 ULID 時 client 不送出明細請求，同樣為
`not-found`。

### 4.2 翻頁

一輪取得從 `before: null` 開始，以上一頁的 `nextBefore` 接續，直到 `nextBefore` 為 null。跨頁出現重複案號時該頁不採用
（`invalid-response`）。一輪取得的頁數有上限；達到上限時仍有下一頁，這一輪視為不完整（`invalid-response`）。

- 取得到最後一頁：以新的清單取代該 provider 的項目，整份寫入清單快照，刪除已不在清單內的已讀標記。
- 第一頁之後失敗或達到頁數上限：已取得的項目以 live 顯示，該 provider 其餘既有項目保留並標示 stale，這一輪不寫入快照；錯誤
  標示這一輪不完整。
- 第一頁就失敗：該 provider 既有項目全部標示 stale，記錄錯誤。

### 4.3 快照與明細的離線重驗

還原清單快照時逐頁套用 §4.1 的簽章、身分與 schema 檢查，不套 live freshness，也不寫 replay guard；頁與頁之間另檢查游標鏈：
第一頁的 `before` 為 null、每頁的 `before` 等於上一頁的 `nextBefore`、`nextBefore` 為 null 的頁之後沒有其他頁、跨頁沒有重複
案號。任何一項不符時整份快照不採用。最後一頁的 `nextBefore` 不是 null 表示較舊的頁沒有保存，畫面以 `cacheTruncated` 標示清單
不完整。還原的項目一律為 `cacheState: "stale"`，不得用 cache 假報即時案件、提交成功或 provider 可用。

展開案件時才取得明細：連線中向 provider 取得，通過驗證後寫入明細快取並以 live 顯示；離線或取得失敗時改用快取的明細，以同樣
不套 freshness 的方式重驗且案號須相符，通過時以 stale 顯示；沒有可用的快取時，離線顯示離線狀態，其餘顯示可重試的失敗狀態。

## 5. 身分與競態生命週期

提供者案件以 `InboxCoordinator.bindIdentity(peerId)` 為唯一 session 邊界：

1. 每次 PeerId 改變先增加 session epoch 與 refresh id、abort in-flight request、取消 timer、
   dismiss Inbox summary toast，立即清空 DOM 所依賴的 state。
2. `peerId === null` 到此停止，不讀本機儲存、不 discover provider。
3. 新 PeerId 先平行讀 snapshot 與 read marker；每個完成點都重驗 epoch＋PeerId。
4. 還原完成後發布 stale state，再執行 `refresh("unlock")`。
5. Live discovery、load、snapshot write、badge 與 toast 前再次驗 epoch＋PeerId＋refresh id；
   舊身分或舊輪次的遲到 response 全部丟棄。

同分頁 lock、跨分頁 lock、登出與身分切換都經此邊界，提供者案件的頁面內容、badge 計數、toast 與記憶體會
同步撤銷。仲裁分頁的案件與計數由 `ArbitrationInbox.bindIdentity(peerId)` 清除（§9），兩者由 App 以同一個已解鎖身分綁定。`/inbox` 若在已顯示後失去已解鎖身分，立即導回 `/login` 並保留安全 return URL。

## 6. 更新政策

實作常數位於 `src/inbox/refresh-policy.ts`：

| 名稱 | 值 | 行為 |
|---|---:|---|
| `ENTER_REFRESH_MS` | 60,000 ms | 進 Inbox 且距上次 attempt 超過一分鐘才更新 |
| `FOREGROUND_REFRESH_MS` | 300,000 ms | 回前景／恢復連線且距上次 attempt 超過五分鐘才更新 |
| `PERIODIC_REFRESH_MS` | 1,800,000 ms | 只在前景且 online 排程；jitter 為 0.9–1.1 倍 |
| `PROVIDER_BACKOFF_MS` | 60,000／300,000／900,000／3,600,000 ms | 同 provider 連續失敗的 1／5／15／60 分鐘上限 |

Unlock、provider 設定或 watch target 改變會立即觸發更新；使用者可手動 refresh 或個別 retry，
manual retry 可略過該 provider 的時間 backoff，但仍要求 online 與 visible。App 關閉、背景、
offline 或未解鎖時不輪詢。

個別 retry 的對象是已探索到的 provider 時只更新它的項目；整個來源的失敗與沒有探索到 provider 的失敗重新探索全部來源。
錯誤代碼是 `module-load-failed` 時，dmca 分頁以說明與「重新載入頁面」取代重試。沒有案件而有失敗時只顯示失敗，不顯示收件匣是空的。

## 7. DMCA 顯示與 action 矩陣

| `legalStatus` | Bucket | UI action |
|---|---|---|
| `received` | actionable | 查看案件，不提供反通知按鈕 |
| `taken_down` | actionable | provider 可用且沒有 `litigationHold` 時提供準備 Counter-Notice |
| `pending-email-confirm`／`pending-identity-review` | pending | 顯示等待進度 |
| `rejected_by_admin`／`restored_after_counter` | resolved | 顯示結案，資源可用性與各 CID 的資源狀態照常顯示 |

排序固定為未讀 actionable、已讀 actionable、pending、resolved；各層以 `updatedAt` 新到舊。
開啟個別 row 才呼叫 `openItem(key)` 寫入 read marker；dismiss toast、進入 Inbox 或切 tab 都不
批次標記已讀。Stale、provider unavailable、resource availability 與 litigation hold 分開顯示，
hold 絕不暗示自動恢復或可提交反通知。

開啟的案件顯示 `resourceAvailability` 的五個值之一，並逐內容 CID 列出 `resourceByCid` 的資源狀態；作品詳情頁的技術資訊顯示作品 CID 與
內容 CID，供玩家對照。有 CID 為 `restoring` 時顯示恢復中的
提示：這些內容由 provider 自動重試恢復；有 CID 為 `absent` 或 `unrestorable` 時顯示需重新上傳的提示。

## 8. 摘要通知與無障礙

非目前 tab 的同輪變更由 `InboxCoordinator` 合併為一個 generic Inbox warning toast，action
導向 `/inbox`；只有單一 kind 時帶 `?tab=<kind>`。位於對應 tab 時不顯示 toast，只更新清單、
badge 與 `aria-live` announcement。仲裁案件不產生摘要 toast。Player 導覽固定顯示 Inbox，未讀數以 badge 與可讀的
`aria-label` 呈現，為下列兩項的和：

- `InboxState.unreadCount`：未讀的 provider 案件數。
- 等待本人投票的仲裁案件數：帳本沒有本人的票（`myVote` 為 null）且投票期未滿的案件。這個數字大於 0 時，仲裁分頁的名稱也帶上它。

Inbox 標題可程式化聚焦；row trigger 有 `aria-expanded`／`aria-controls`，收合後焦點回原 row。
手機、平板、桌面與 ultrawide 均允許長 provider id、notice id 與 CID 換行，不以細小固定角落
裝飾壓縮法律狀態或操作區。

## 9. 仲裁分頁

仲裁案件來自帳本，不屬於任何 provider：不實作 `InboxSource`，沒有本機快照與已讀標記。`ArbitrationInbox` 是導覽列未讀數與
仲裁分頁共用的狀態，案件的投影 `ArbitrationCaseView` 見 [moderation.md §10](moderation.md#10-ui-整合)。

- **讀取條件**：已綁定解鎖的身分，且 runtime 的 `arbitration` 能力可用。任一不成立時清空案件，分頁顯示需要連上帳本網路。
- **讀取時機**：條件成立時、runtime 狀態換版本時、進入分頁時、玩家按重新整理時、投票成功後；此外一次讀取完成後經過
  `ARBITRATION_INBOX_REFRESH_MS`（300,000 ms）再讀取一次，有案件更早到期時在到期當下讀取。
- **身分隔離**：身分改變時立即清空案件，前一個身分的讀取結果捨棄。
- **狀態**：載入中、沒有案件、讀取失敗（保留上次讀到的案件並可重試）各自顯示。
- **排序**：等待投票、投過票而投票期未滿、投票期滿；同組依期限由近到遠。
- **卡片**：案件種類、事由、對象連結（作品到 `/ugc/:cid`，玩家到 `/creator/:peerId`）、投票期限，以及本人的投票狀態：帳本記著本人的票時
  顯示該票；沒有票時，投票期未滿顯示等待投票，期滿顯示沒有投票紀錄。檢舉案另列補充說明與逐筆證據；上傳期相似審查另列上傳者宣告的相似作品。
- **證據**：逐筆標示驗章有效或無效。解得出聊天訊息時顯示內容、送出時間、簽署者與訊息 ID，解不出時顯示原字串，一律以純文字呈現。
  內容區塊可用鍵盤聚焦捲動，可讀名稱帶第幾件。對象是玩家、驗章有效而簽署者不是該玩家時加註。
- **投票**：`pass`、`reject`、`abstain` 三個選項經確認對話框送出，帶該案的 `drawId`。投票期滿前可改票；期滿的案件顯示等待計票，不提供
  投票。送出中停用投票按鈕。選票時目前的清單有同一案件、同一 `drawId` 且投票期未滿的項目，才開啟確認框。換了身分、等待確認的
  案件離開清單、換了 `drawId` 或投票期滿時，確認框關閉；按下送出時以同一條件判定，不成立即關閉而不送出。確認框關閉即清除選擇，
  同一案件再列出時由玩家重新選票。期滿以最近一次讀取完成的時刻判定，該次讀取失敗時亦同。
- **投票結果**：結果回來時身分與送出時不同，則不顯示提示。寫入成功後重新讀取案件，讀回的 `myVote` 等於這張票時提示帳本已記入，其餘提示已送出、等待帳本記入。寫入失敗時，
  拒因為已知的翻譯鍵即顯示其文案，其餘顯示通用的失敗文案。
