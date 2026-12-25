---
type: impl
domain: ["共識帳本"]
summary: 事件鏈／DerivedState／檢查點／partition／sync／fork resolution
authority: null
slug: null
---

# ledger（事件鏈 / DerivedState / 帳本檢查點 實作）

<!-- generated:impl-flow-backlink:start -->
> 對應 implementation flow：[程式流程/ledger.md](程式流程/ledger.md)。
<!-- generated:impl-flow-backlink:end -->
> **本檔角色**：ledger 穩定入口與共用 runtime/API authority。事件 wire 與收件見 [ledger-admission.md](ledger-admission.md)，狀態與檢查點見 [ledger-checkpoint.md](ledger-checkpoint.md)，比賽結算見 [ledger-settlement.md](ledger-settlement.md)。既有章節錨點保留為導覽，不複製規範正文。

## 分冊入口

| 分冊 | Authority |
|---|---|
| Admission | [ledger-admission.md](ledger-admission.md) |
| Checkpoint | [ledger-checkpoint.md](ledger-checkpoint.md) |
| Settlement | [ledger-settlement.md](ledger-settlement.md) |

## 1. BaseEvent 與簽章

本節 authority 已集中於 [ledger-admission.md](ledger-admission.md)。

### 1.0 事件目錄與 ledger 自有結構

本節 authority 已集中於 [ledger-admission.md](ledger-admission.md)。

### `serializeForSigning`（dag-cbor canonical）

本節 authority 已集中於 [ledger-admission.md](ledger-admission.md)。

### 1.1 永久 entry 的 Admission v1

本節 authority 已集中於 [ledger-admission.md](ledger-admission.md)。

### `MatchResultEvent.signatures` vs `BaseEvent.signature`

本節 authority 已集中於 [ledger-admission.md](ledger-admission.md)。

## 2. DerivedState 巢狀結構（hot / cold 兩層）

本節 authority 已集中於 [ledger-checkpoint.md](ledger-checkpoint.md)。

### 子型別（重點）

本節 authority 已集中於 [ledger-checkpoint.md](ledger-checkpoint.md)。

### Partition 切分函式（deterministic）

本節 authority 已集中於 [ledger-checkpoint.md](ledger-checkpoint.md)。

## 3. 帳本檢查點（LedgerCheckpoint）演算法

本節 authority 已集中於 [ledger-checkpoint.md](ledger-checkpoint.md)。

## 4. Sync 與 Fork Resolution

本節 authority 已集中於 [ledger-checkpoint.md](ledger-checkpoint.md)。

### 4.1 有界 entry sync 與本機持久化

本節 authority 已集中於 [ledger-checkpoint.md](ledger-checkpoint.md)。

## 5. 比賽結果與經濟結算結構

本節 authority 已集中於 [ledger-settlement.md](ledger-settlement.md)。

### `collectAllUgcUsedInMatch`（純函數）

本節 authority 已集中於 [ledger-settlement.md](ledger-settlement.md)。

### 比賽結算簽章交換協議（實作）

本節 authority 已集中於 [ledger-settlement.md](ledger-settlement.md)。

## 6. Derive Utilities

**〔LEDGER-R-055〕** `registeredAt` 與 `lastEventAt` 只能由 canonical fold 的共識時鐘推導，自報 timestamp 不得倒填。

**〔LEDGER-R-056〕** 多簽事件的 publisher `peerId` 不代表被簽署者身分，不得寫入其 `registeredAt` 或 `lastEventAt`。

晚到的事件依同一規則記錄：一筆已簽章的單簽事件第一次寫進 log 時，只要時戳不低於 fold 的年齡下限（〔LEDGER-R-124〕；下限不早於
`derivedAt` 減 `LEDGER_FOLD_EVENT_DEDUP_WINDOW_MS`，即 8 天），fold 照常套用，`lastEventAt` 記的是套用時鐘而不是事件時戳。
套用時鐘 `max(derivedAt, timestamp)` 與事件時戳的差因此不超過 8 天：簽署者的最近活動時間最多比事件時戳晚約 8 天，只影響這位
簽署者自己的 `lastEventAt`（例如創作者離開的判定）。這是接受的偏差，不以自報時戳修正。

```typescript
// P2P deterministic「現在」：derive 禁用 Date.now()（各 peer 機器時間不同 → 結果不一致 → 驗簽炸裂）
function consensusNow(events: ReadonlyArray<LedgerEvent>): Timestamp {
  return events.reduce((max, e) => Math.max(max, e.timestamp), 0); // 空 ledger 回 0
}
// 特定 peer 最近寫 ledger 的事件 timestamp（P5 退役「創作者離開」判定用）
// —— 已具體化為 DerivedState.lastEventAt 索引（ledger-checkpoint.md §2）：共通 fold 對每筆事件記
//    lastEventAt[e.peerId] = 套用時鐘 clock = max(先前 head, 自報 timestamp)（同 registeredAt 反倒填語意）；未活動回 0
function lastEventTimestampOf(peerId: PeerId, state: DerivedState): Timestamp {
  return state.lastEventAt.get(peerId) ?? 0;
}

// registeredAt：該 peer 首筆事件「套用時」的 consensusNow（= max(先前 head, 該事件自報 timestamp)）
// —— 自報 timestamp 倒填無效（防偽造年資過 30 天仲裁門檻 / 濫用 7 天新手下限；ledger-admission.md §1 收件容差為第一道防線、本定義為第二道）
// applyEvent 時：if (!state.reputation.registeredAt.has(e.peerId)) registeredAt.set(e.peerId, consensusNow(eventsUpTo(e)))
// 多簽事件（match-result／config-update／race-consensus-anchor／desync／ledger-checkpoint-certificate）BaseEvent.peerId＝發布者、
//    非密碼學綁定身分（fold 不驗其單簽）：共通 fold **不以其驅動 registeredAt／lastEventAt 歸屬**——否則冒名
//    peerId 重新發布的他人多簽事件會被誤記為該 peer 的活動（影響 UGC 退役）或註冊時點。finisher 場數改由
//    reputation reducer 以已驗 ranking 記、註冊時點由本人單簽事件定；多簽事件僅推進 clock／套用計數。
```

> **〔LEDGER-R-054〕** **不變式**：所有 time-based derive 規則（退役判定、24h 覆蓋防抖、cold 切分、pendingReports expire）**必須用 `consensusNow`，不得用 `Date.now()`**。此為跨 peer 共識安全的硬規則。

**檢查點協定的本機時鐘**：檢查點多簽協定是治理者的操作流程，不是 derive，下列四處讀本機時鐘並影響協定判定：提案者以本機時鐘**先定**本體 `timestamp`（狀態再以此 timestamp 為 fold 時鐘成形，不讀牆鐘）；提案者與 `getCheckpointRound` 以本機時鐘判斷目前輪次與指定提案者；覆核只接受 timestamp 不晚於本機時鐘加 30 秒的本體；人工釋放鎖定以本機時鐘判斷卡死是否已滿 24 小時。另有只作紀錄、不影響任何判定的讀取：本機鎖定紀錄的 `lockedAt`（投票、人工釋放補寫鎖定，以及啟動對齊時找不到該票事件 timestamp 的補寫）。待定稿索引的收錄、卡死判定與卡死起點只由帳本條目推出，不讀牆鐘（[ledger-checkpoint.md §3](ledger-checkpoint.md)〔LEDGER-R-099〕〔LEDGER-R-104〕）。

### 6.1 fold 守門（foldGuard）—— 歷史 append 繞過收件驗證的最後防線

**〔LEDGER-R-057〕** log 的 access controller 為 `write:['*']`；live 收件的 ±30 秒時間窗只在首播時檢查、歷史同步不重驗，不構成共識邊界。凡「錯誤事件被 fold 套用即造成不可逆傷害」的驗證，必須是 timeless 且只依賴事件自身或 canonical state。match-result 因此讓 live admission 與 fold 共用同一自包含 facts validator；經濟公式則只在 fold 依事件位置前態計算，事件不能選擇 base 或 payout。fold 在把事件交給規則簿之前，以寫入准入的同一份事件 schema 判定每筆事件，不合 schema 的事件不套用、不記入去重集合（〔LEDGER-R-124〕）。

**〔LEDGER-R-058〕** **Admission 不取代業務冪等**：完全相同的 final entry 由 CID 去重，同一 proof 也不能跨 clock／parents／Orbit signature 免費重用；但攻擊者仍可把觀察到的同一已簽 payload 包進 parents／clock 不同的新 entry，逐筆支付 PoW。故**累積型** reducer（餘額扣減 ／ 鑄幣 ／ 費用 ／ 計數）必須自帶 `matchId`／CID／事件 id／signed-intent digest 等 fold 冪等守門；**冪等型** reducer（Set add／Map set 覆蓋）才是天然安全。

`ugc-sponsor-burn` 與 `ugc-maintenance` 的鍵為 `paymentIntentDigest`：對 canonical unsigned payload 與其單簽加 domain 後取 SHA-256。該簽章已覆蓋 exact ledger chain identity，因此鍵具 chain scope；輸入刻意不含 Orbit entry parents、clock、identity、Orbit signature 或 admission proof。同一已簽 payload 換 entry 仍命中，真正不同的已簽意圖則得到不同鍵。`processedPaymentIntents` 只在全部業務守門通過並成功扣款時原子加入，永不逐出、隨 checkpoint canonical 序列化；pre-launch checkpoint 缺欄或 digest 非 64 位小寫 hex 一律 fail-closed。

**〔LEDGER-R-059〕** **fold 迴圈前置時鐘防毒閘**：fold 於 reducer 之前一律排除**未來時戳**（`event.timestamp > fold 時鐘`）條目——放行會把 consensus clock 推去未來、癱瘓全部 time-based derive；此為迴圈前置、**非 reducer 守門**（不入下表），各誠實 peer 於各自 fold 時刻同判定 ＝ 隨時間推進收斂（近未來戳 ＝ 兩造短暫不一致 → 拒簽重試、fail-closed）。

**〔LEDGER-R-124〕** **fold 事件去重與年齡下限**：共同 fold 邊界 `foldLedgerEntrySafely`（live 增量 fold 與 full refold 共用）在排除檢查點控制事件與未來時戳（〔LEDGER-R-059〕）之後，依序判定每筆事件：(1) `timestamp` 必須是非負安全整數，否則不套用；(2) 年齡下限 ＝ max(`derivedAt` − W, `evictedThrough` + 1)，兩者都取套用前的狀態值（`evictedThrough` 為 null 時只取前項），W 為 `LEDGER_FOLD_EVENT_DEDUP_WINDOW_MS`（8 天）；時戳低於下限的單簽事件不套用，等於下限的照常判定；(3) 時戳低於下限的多簽事件（`MULTISIG_EVENT_TYPES`）略過 (4)、照常往下判定（經 (5) 的 `foldGuard` 後交給規則簿），不查也不記去重集合；(4) 其餘事件的去重鍵是事件鍵（〔LEDGER-R-049〕 的定義）的前 `LEDGER_FOLD_EVENT_KEY_BYTES`（16）bytes，鍵已在 `DerivedState.appliedEventKeys` 內、或事件無法編碼而算不出鍵時不套用；(5) 前述步驟沒有判為不套用的事件（含 (3) 的多簽事件）交給 `foldGuard`：先以寫入准入的同一份事件 schema（[ledger-admission.md](ledger-admission.md) 第 1.1 節 canonical validator 所用的 `isExactLedgerEvent`）判定，不合 schema 的事件不套用，`ugc-upload` 的作品 CID 與作者、內容 CID 不符（[資料系統.md](../資料系統.md) 〔LEDGER-R-127〕）也在此列；再驗簽章（單簽事件驗單簽，`match-result` 驗簽章集，其餘多簽型別不在這一層驗）。schema 判定的對象是解碼後的事件：解碼層只拒絕下列值，這樣的條目跳過、不進 fold：不是物件（含 null 與陣列）；`type` 不是非空字串；`timestamp` 不是有限數；`peerId` 不是非空字串；`signature` 不是 typed array（`ArrayBuffer` 的檢視，`DataView` 除外）。其餘欄位解碼層不判定；金額與 `ugc-upload` 指紋的量化欄位，解碼層只把屬安全整數的值轉為 bigint、其餘值保留原值，不是安全整數的金額由 schema 判為不合。不通過 `foldGuard` 的事件不套用、不記鍵；(6) 通過 `foldGuard` 的事件交給規則簿，reducer 正常返回即屬被接受，事件鍵記入集合（(3) 的多簽事件不記）。reducer 依狀態判定前提不成立、不改變領域欄位時（下列 fold 守門目錄的 no-op）同樣屬被接受、同樣記鍵：同一事件之後再出現時不再套用，要達成原本的意圖須以新事件送出。規則簿的世代可另設世代守門（`statefulGuard`）；被世代守門拒絕、或 reducer 拋出例外的事件不屬被接受，不記鍵，同一事件之後的另一筆被接受時仍套用一次。正式規則簿的世代守門只涵蓋三種事件，條件都是「效果只作用於一筆特定紀錄，而該紀錄還不在狀態中」：`report-revoke` 所指的檢舉還沒有開案（查無案錄，或現行案錄的檢舉時戳早於案件 id 所記的時戳）；`blacklist-cid` 的 `triggeredBy` 還沒有仲裁結果；`ugc-rate-revoke` 的評分者在該血緣節點沒有現票也沒有撤回紀錄，且不具評分資格或作品不可評分。同一已簽事件可由任何寫入者包進另一筆條目、排在它所需的紀錄之前；這三種事件因此在紀錄出現之後的位置照常生效。它們對同一筆紀錄至多生效一次，或依 (時戳, 事件鍵) 全序定出結果，再次出現不會疊加。其他型別在前提不成立時由 reducer 判定，依前述規則記鍵。(1) 至 (5) 判為不套用、以及 (6) 中不屬被接受的事件回傳原狀態，不推進 `derivedAt`、`lastEventAt`、`eventsAppliedSinceCheckpoint` 等共通欄位；被接受的事件即使 reducer 不改變領域欄位，共通欄位也照常推進。判定只讀事件時戳與狀態，不讀牆鐘。集合的規則全部參與共識：

- **容量逐出**：記入後筆數超過 `LEDGER_FOLD_EVENT_KEYS_MAX`（200,000）時，逐次移除時戳最小的一整組（同一毫秒時戳的鍵一併移除），直到不超過上限，`evictedThrough` 設為被移除的時戳；新記入的鍵本身最舊時也會被移除（事件已套用一次；之後的單簽重複由年齡下限擋下，多簽重複見下列「多簽事件」）。逐出在 fold 內進行，各節點結果相同；同一毫秒的鍵很多時，一次逐出會移除該毫秒的全部鍵。
- **不變式**：集合內每個鍵的時戳都不低於它被記入當下的年齡下限，年齡下限只增不減。
- **修剪**：檢查點狀態成形時（提案端與覆核端同式，[ledger-checkpoint.md §3](ledger-checkpoint.md)）移除時戳小於 `derivedAt` − W 的鍵，等於界線的保留；`evictedThrough` 小於界線時清為 null。修剪不改變判定：被移除的鍵與被清掉的下限所能擋下的單簽事件，年齡下限本來就擋下；時戳低於下限的多簽事件本來就不查集合。
- **編碼**：檢查點狀態的 `appliedEventKeys` 是 `{ buckets, evictedThrough }`。鍵依事件時戳分桶，桶寬 `LEDGER_FOLD_EVENT_KEY_BUCKET_MS`（10 分鐘），桶起點為時戳向下取整到桶寬的倍數；`buckets` 以桶起點的十進位字串（不帶前導零）為鍵，值是 bytes：每筆 20 bytes，前 16 bytes 為鍵、後 4 bytes 為時戳減桶起點（大端序、小於桶寬），桶內依鍵 bytes 嚴格遞增；桶表的鍵序由 dag-cbor canonical 編碼決定，同一集合只有一種位元組表示，與插入順序無關。`evictedThrough` 為 null 或非負安全整數。欄位缺漏、桶鍵不合格式或不是桶寬的倍數、空桶、紀錄長度不是 20 的倍數、桶內鍵未嚴格遞增、位移不小於桶寬、桶起點加位移不是安全整數、同一鍵出現兩次或總數超過上限時解碼失敗，不以空集合代替。上限 200,000 筆、至多 1,153 個桶時，編碼不超過 4 MiB。
- **多簽事件**：事件鍵是整個事件（含 `peerId`、`signature` 與 `signatures`）dag-cbor 編碼的雜湊；fold 對多簽事件不驗發布者的單簽 `signature`。`match-result` 與 `config-update` 的多簽摘要是整個事件剔除 `signature` 與 `signatures` 後的編碼，`peerId`（以及 `config-update` 的 `signers`）在簽章涵蓋內：`match-result` 在 `foldGuard` 驗簽章集，`signatures` 的每一筆都必須是合格 signer 的有效簽章，筆數與順序可以不同；`config-update` 由 reducer 以前一個 epoch 的 signer set 驗 quorum，`signatures` 中不合格或無效的項目略過不計。這兩型能以不同事件鍵出現的差異，是 `signature` 與 `signatures` 的組成或順序。`race-consensus-anchor` 與 `desync` 在 fold 不驗簽章，`peerId` 也可能不同。時戳低於下限時也不查集合。這兩種重複照常進入規則簿，四個進 fold 的多簽型別的重複都只推進共通欄位：`eventsAppliedSinceCheckpoint` 加 1，`derivedAt` 取兩者較大值（同一事件已套用過，不低於它的時戳，因而不變）；多簽事件不記 `lastEventAt` 與註冊時點。領域效果：`match-result` 的重複由已入帳的 `matchId`（〔LEDGER-R-060〕）擋下、`config-update` 的重複由 epoch 連號（〔LEDGER-R-065〕）擋下；`race-consensus-anchor` 與 `desync` 在 fold 中沒有 reducer、沒有領域效果；`ledger-checkpoint-certificate` 是檢查點控制事件，不進 fold。
- **時間範圍**：時戳低於年齡下限的單簽事件不會被套用。W 大於准入事件日誌的待送出保留期；寫入端以同一個下限推算事件是否已無法被套用（[ledger-admission.md](ledger-admission.md) 〔LEDGER-R-109〕）。

本節的 fold 守門分三層：共同邊界的 `foldGuard`（事件 schema 與簽章，只依事件內容與帳本位址，〔LEDGER-R-124〕 第 (5) 點），不通過的事件不套用、不記去重鍵；規則簿的世代守門（`report-revoke`、`blacklist-cid`、`ugc-rate-revoke` 所需的紀錄還不在狀態中時不接受、不記去重鍵，〔LEDGER-R-124〕 第 (6) 點）；以及下表各 reducer 依事件與狀態的守門。fold 守門目錄（各 reducer 於 apply 首行判定、無效 ＝ reducer 回傳收到的 state、不改領域欄位的 no-op；這樣的事件已通過前兩層、屬被規則簿接受，共通欄位照常推進，事件鍵記入去重集合，〔LEDGER-R-124〕 第 (6) 點）：

| reducer                                                                      | fold 守門（timeless、state 可判）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 〔ECON-R-043〕 〔ECON-R-042〕 **〔LEDGER-R-060〕** `match-result`（economy） | timeless 自包含驗證：matchId/grid proof、loadout participation、original-roster quorum、逐回合 inline anchor 的 grid binding／tail／present roster／嚴格多數全部有效；`matchId` 已入帳＝重播 no-op。事件無 payout/frontier；fold 由 `state.economyConfig`、rating 與 `state.derivedAt` 算 settlement。`monthMinted + incomingMint > month_hard_cap_minor` 時 outcome=`monthly-hard-cap`、零入帳但仍留 MatchRecord，exact cap 允許。 |
| **〔LEDGER-R-061〕** `ugc-upload`（economy 費）                              | `cid` record 已存在＝已收過費、重播 no-op（record 由本事件後的 ugc reducer 建、首次不誤擋）；作品 CID 含作者，同一 `cid` 的上傳都出自同一作者，首筆有效；衍生宣告或待審通道的判定不通過（[anti-piracy.md §5.1](anti-piracy.md)）＝整筆 no-op，不扣費也不建立 record；費額直接取 `state.economyConfig` 現值（事件不自報金額）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| **〔LEDGER-R-062〕** `slot-purchase`（economy）                              | `payer === peerId`（冒名守門）；`amount === state.economyConfig.expansion_costs.vehicle_slot_minor`（**費率收口**——低報含負額自鑄、高報誤植皆無效；config 切換競態＝安全向拒、付舊價重試）；餘額足；`newSlotIndex` 防跳級                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| **〔LEDGER-R-063〕** `ugc-sponsor-burn`（economy）                           | `paymentIntentDigest` 已在 `processedPaymentIntents`＝重播 no-op；`payer === peerId`；`amount ≥ max(1, state.economyConfig.sponsorship.min_amount_minor)`；target record 必須存在且非 builtin／黑名單／付款人自己的作品；餘額足。live 對已消費 intent reject、record 尚未同步採 defer，其餘違規 reject；fold 共用同一 digest／政策並以 no-op 作最後防線；成功扣款才原子記 digest                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **〔LEDGER-R-064〕** `ugc-maintenance`（economy）                            | `paymentIntentDigest` 已在 `processedPaymentIntents`＝重播 no-op；`payer === peerId`；`burnAmount === state.economyConfig.ugc_lifecycle.maintenance_burn_minor`（費率收口）；`cid` 須已有 UGC 紀錄；`retire` 限血緣創作者；餘額足；成功扣款才原子記 digest                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| **〔LEDGER-R-065〕** `config-update`（economy 治理）                         | `prevEpoch === state.economyConfig.epoch` 且 `epoch === prevEpoch+1`（連號；重播天然 no-op）；`newConfig` 結構逐欄驗（壞形入 state＝毒化後續費率驗證／治理斷鏈）＋`newConfig.epoch === epoch`＋revShare 總和 100；簽章集：distinct 有效 signer ∈ **prevEpoch** `governanceSigners` 達門檻（N=1 時 1；N>=3 時 ⌊2N/3⌋+1；N=2 非法；digest＝ledgerSigningDigest(ledgerAddress, 事件剔 signature\|signatures)）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| 〔MOD-R-032〕 `arbitration-vote`（moderation） | 案件待結案、階段為 `voting`、`drawId` 等於該輪紀錄、`arbiter` 等於 `peerId` 且屬於面板；同一成員取 (事件時戳, 事件鍵) 全序最大的一張；其餘整筆 no-op（[moderation.md §5.3](moderation.md)） |
| 〔MOD-R-022〕 `report-revoke`（moderation） | `reporter` 等於 `peerId`、案件 id 等於現行案錄、案件待結案且尚未抽籤；其餘整筆 no-op（[moderation.md §4](moderation.md)） |
| 〔MOD-R-046〕 `arbitration-result`（moderation）                             | 同案尚無結果；案件待結案且輪次紀錄為 `concluded`；`drawId`、`result`、`passRatioX100` 逐項等於紀錄；其餘整筆 no-op，同案首筆有效（[moderation.md §5.6](moderation.md)）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| **〔LEDGER-R-066〕** `blacklist-cid`（anti-piracy）                          | 作品尚未下架；`triggeredBy` 所指案件的仲裁結果為 `pass` 且標的等於 `cid`；其餘整筆 no-op（[moderation.md §5.6](moderation.md)）                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| **〔LEDGER-R-067〕** `report`（moderation）                                  | `targetKind ∈ {cid, peer}`；同一檢舉者對同一對象已有案錄時，`timestamp` 必須晚於該案錄的檢舉時戳，否則整筆 no-op（[moderation.md §4](moderation.md)）；其餘資格門檻見 [moderation.md §5.6](moderation.md)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |

**〔LEDGER-R-068〕** **畸形事件 fold 韌性**：fold 迴圈對每筆事件的 applier 呼叫包 try/catch——applier 拋錯（欄位缺失 ／ 型別違規 ／ 簽章畸形）時**確定性跳過該筆**、繼續 fold，而非整鏈 brick。確定性來自「所有 peer 對同一畸形輸入都拋錯」；跳過是純函數行為、不寫狀態。對應 `src/ledger/`（`#applyEntry`／`#foldEntries`）。

## 7. UGC 退役生命週期（P5，純 derive）

**〔LEDGER-R-069〕** 退役判定**完全自動、純 derive、不寫事件**；pinning service 看到 `retired: true` 自動 unpin。

```typescript
function deriveRetireStatus(
  rec: UgcRecord,
  state: DerivedState,
  cfg: EconomyConfig,
  now: Timestamp,
): { retired: boolean; maintenanceCandidateSince: Timestamp | null } {
  // builtin / blacklist 不走退役流程
  // 候選條件（任一）：noUseRecently（久未使用）/ lowRatingNoUse（低評分且久未用）/ creatorGone（創作者離開）
  //   閾值取自 cfg.ugc_lifecycle.*；now = consensusNow
  // rec.retired 為 true → 退役（retired 由 retire／unretire 依 LEDGER-R-070 改寫；升版（未啟用保留案，LEDGER-R-032）建立的新 CID 紀錄沿用舊紀錄的值）；候選期內有使用/續租 → 取消候選；過 maintenance_grace_ms → 自動退役
  //
  // 觸發點精確式（實作即權威，src/economy/lifecycle.ts）：lastUsed = ugcUsageStats[resolveLineageNode(rec.cid)].lastUsedAt ?? uploadedAt
  //   noUse           = lastUsed + candidate_no_use_ms
  //   lowRatingNoUse  = rating(ratingApiFor；沒有顯式票時依判定當下的使用量查隱式表) < candidate_low_rating_threshold_x100 時：lastUsed + candidate_low_rating_no_use_ms
  //   creatorGone     = max(lastEventTimestampOf(author), lastUsed) + candidate_creator_gone_ms   // 離開「且」該窗內無人用才候選
  //   since = max(min(成立觸發點), rec.lastMaintenanceAt ?? 0)   // 續租屏障：renew/unretire 只買一個 grace 窗
  //   since > now ＝ 非候選；now > since + maintenance_grace_ms ＝ 自動退役；否則候選（回 since）
  // 讀取端一律傳共識可決 now（含 settlement 均為 state.derivedAt）——禁牆鐘與 event.timestamp
}
```

`UgcMaintenanceEvent`（UGC 生命週期事件；**自動退役本身不寫事件**，手動 retire / 續租 / 重啟才寫）：

```typescript
interface UgcMaintenanceEvent extends BaseEvent {
  type: "ugc-maintenance";
  cid: CID;
  payer: PeerId; // renew / unretire 任何人可付（利他續命）；retire 限創作者本人（見下守門）
  burnAmount: bigint; // cfg.ugc_lifecycle.maintenance_burn_minor
  reason: "retire" | "renew" | "unretire"; // retire=手動立即退役 / renew=取消候選 / unretire=重啟
}
```

`deriveRetireStatus` 除自動條件外，另讀紀錄的 `retired`：為 true 即退役、不經候選期；既有紀錄的 `retired` 只由 `reason:'retire'`／`'unretire'` 依 LEDGER-R-070 的時序規則改寫；`asset-version-upgrade` 的 reducer（未啟用保留案，[ledger-admission.md](ledger-admission.md) 〔LEDGER-R-032〕）建立新 CID 紀錄時沿用舊 CID 紀錄的值。

**`reason:'retire'` 守門**：收件 / apply 驗 `payer === 該 CID 血緣節點創作者`（[資料系統.md §4.1](../資料系統.md)），不符 ＝ 事件無效 no-op（同燒幣守門模式，[economy.md §2](economy.md)），退役只能由創作者本人發起。`renew` / `unretire` 維持任何人可付。

**〔LEDGER-R-070〕** apply 時：fold 守門依 LEDGER-R-064（含 `cid` 須已有 UGC 紀錄），任一不符＝no-op（**費率收口**：`burnAmount` 必須 ＝`state.economyConfig.ugc_lifecycle.maintenance_burn_minor`，[§6.1](#61-fold-守門foldguard-歷史-append-繞過收件驗證的最後防線)）。通過守門的每筆事件都扣 payer `burnAmount`、記付款意向（`paymentIntentDigest`）、計入燒幣總額與付款人的月流水（事件月份早於月流水保留窗時不記，保留窗以已存月份的最大值為錨點，[economy.md](economy.md) 〔ECON-R-053〕），並清 `maintenanceCandidateSince`；位置不大於退役順序標記的 `retire`／`unretire` 也是如此。紀錄欄位各自合併：

- `lastMaintenanceAt`（續租 grace 屏障）：`renew`／`unretire` 取現值與事件時戳的最大值（現值為 `null` 時即事件時戳）；`retire` 不動；位置不大於退役順序標記的 `unretire` 仍參與取最大值。
- `retired`：既有紀錄的 `retired` 只由 `retire`／`unretire` 依 (時戳, 事件鍵) 全序決定，事件鍵沿用 fold 去重鍵（LEDGER-R-124）。`retirementOrderMark`（`null` 或 `{at, eventKey}`）記下決定 `retired` 的那筆事件位置。事件鍵算得出、且尚無標記或事件位置嚴格大於標記時，`retire` 設 `retired=true`、`unretire` 設 `retired=false`，並以該事件位置更新標記；否則兩欄不變。`renew` 不讀也不寫標記。`ugc-upload` 建立的紀錄 `retired=false`、標記與 `lastMaintenanceAt` 皆為 `null`；`asset-version-upgrade` 的 reducer（未啟用保留案，[ledger-admission.md](ledger-admission.md) 〔LEDGER-R-032〕）以舊 CID 紀錄為底建立新 CID 紀錄，沿用 `retired`、`retirementOrderMark`、`lastMaintenanceAt`、`maintenanceCandidateSince` 與其他欄位（只換 `cid`、`uploadedAt`、`metadata`）；贊助累計不在紀錄上，而在 `ugcSponsorStats` 以血緣節點為鍵（[經濟系統.md §9.1](../經濟系統.md#91-作品贊助的永久聚合與榜單語意)），新舊版本共用同一筆。
- 順序無關的成立範圍：在所考慮的每一種套用順序下都通過守門的事件集合內，`lastMaintenanceAt` 與 `retired` 與套用順序無關。餘額是否足夠、`retire` 的創作者判定、費率現值等守門依狀態判定，與其他事件的相對順序會影響哪些事件通過；共通欄位 `lastEventAt` 記的是 fold 時鐘的累計最大值，不在此範圍內。

**`lastUsedAt` 不更新**（續租不算使用，避免付費延期但無人用造成 pinning 浪費）。續租只買一個 grace 窗、買不到永久保留。設計見 [資料系統.md §13](../資料系統.md)。

**送出端檢查**（UX 前置、非共識；`src/economy/maintenance.ts`）：送出前依序檢查下列條件，不符時不寫入帳本並回傳
`errors.maintenance.*` 原因碼：

| 條件 | 原因碼 |
| --- | --- |
| `cid` 有 UGC 紀錄 | `unknown-cid` |
| 不在黑名單 | `blacklisted` |
| `retire` 的付款人是作者 | `not-author` |
| `retire`／`renew` 時作品未退役（含自動退役） | `retired` |
| `renew` 時作品在候選期 | `not-candidate` |
| `unretire` 時作品已退役（含自動退役） | `not-retired` |
| 以送出前讀到的本機時鐘為時戳時，事件會改變作品狀態：`retire`／`unretire` 的時戳大於退役順序標記的時戳，`renew` 使候選起點往後，`renew`／`unretire` 後作品不是退役 | `device-time-not-later` |
| 餘額不低於 `maintenance_burn_minor` | `insufficient-balance` |

寫入後重讀狀態：讀取失敗回 `refresh-failed`，狀態未反映這次動作回 `not-admitted`。`unretire` 的事件寫入後，客戶端要求 pinning
節點保存作品（[pinning-service.md §2.1](pinning-service.md#21-客戶端的保存請求佇列)）。

## 8. Config Update

帳本檢查點的提案、投票與定稿公告是三種帳本事件（`ledger-checkpoint-proposal`／`ledger-checkpoint-signature`／`ledger-checkpoint-certificate`，wire 見 [ledger-admission.md §1](ledger-admission.md#1-baseevent-與簽章)、協定見 [ledger-checkpoint.md §3](ledger-checkpoint.md)）；簽章歷史因此可由帳本推出，簽署者不必同時在線。

economy-config 變更走治理 multisig，事件結構（epoch 模型、含 `rationale`）見 [資料系統.md §12](../資料系統.md) `ConfigUpdateEvent`——**單一事件族**（config 值 / signer set / 緊急回滾 ＝ 設回舊值，皆同型別）。治理 signer set 由 genesis config 初始化（`EconomyConfig.governanceSigners`）：只允許 `N = 1`（初期單一真治理者，quorum 1）或 `N >= 3`（quorum `floor(2N/3)+1`），`N = 2` 拒絕。不得由同一人為湊數量來製造三個虛假獨立身分。增減 signer 須透過 `ConfigUpdateEvent`（改該欄）並達**既有（prevEpoch）** signer set quorum。

**〔LEDGER-R-071〕** **簽章與上鏈形（實作即權威，src/economy/governance.ts）**：提案流程定稿 `timestamp`／`peerId`（提案者）後，各 signer 對 `ledgerSigningDigest(ledgerAddress, 事件剔 signature|signatures)` 簽章（`signers[]`／`newConfig`／`rationale` 全在涵蓋內——簽後任何篡改使簽章失效，且不可跨 chain 重放）；達 quorum 以 `appendPreSigned` **原樣上鏈**（不得重 stamp）。**fold 守門 ＝reducer 首行（timeless）**：epoch 連號 ＋ 結構逐欄驗 ＋ 不變式 ＋ 簽章集 quorum（[§6.1](#61-fold-守門foldguard-歷史-append-繞過收件驗證的最後防線) 目錄）——歷史 append 與 live 首播同一判定；epoch 化後 `DerivedState.economyConfig`（[§2](#2-derivedstate-巢狀結構hot--cold-兩層)）即 fold 位置的生效 config，固定費率事件（slot／maintenance／upload 費）對其精確驗證。

## 9. DesyncEvent

```typescript
interface DesyncEvent extends BaseEvent {
  type: "desync";
  raceId: string;
  frame: number;
  participatingPeers: PeerId[];
  hashes: Readonly<Record<PeerId, string>>;
  signatures: Signature[]; // 被踢者自簽（欄容多簽、他端自願附簽為開放項）
}
```

**〔LEDGER-R-072〕** 不影響玩家信譽，純供開發者調查 desync。寫入者 ＝ 被踢者本人（自報其觀測的 hash 票面；無法強制他人為調查記錄簽章）——無 state reducer、收件放行（[流程/比賽進行.md §6](../流程/比賽進行.md)）。

## 10. 客戶端 Storage 與同步安全邊界

**〔LEDGER-R-073〕** OrbitDB log append-only 永久累積；客戶端不必本地保留已被 finalized checkpoint 覆蓋的事件。因此本機對 log 的讀取一律以**本機保留範圍**為界：從 log 自己的 eviction boundary（不含 boundary entry）到目前 heads，尚無 boundary 時才是 genesis 到 heads。目前 heads 是檢查點切面 S 的極大元素；孤兒雖仍在本機條目儲存，但不在保留範圍內（[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-045〕）。event log 埠與 `LedgerApi` 都沒有讀全部事件的專用入口，任何路徑不得假設本機有完整歷史。以空的起點呼叫區間走訪（`entriesBetween` 的起點為空集合、`entriesAfter` 不帶起點、`syncEventsSince` 傳空集合）仍等於從 genesis 走訪：尚無 checkpoint 時的重建與 `deriveStateAt` 即如此讀取；已有 checkpoint 後，走訪經過已被淘汰的 entry 就會拋錯，呼叫端不得依賴它成功。保留範圍的起點取 log 自己的 boundary，不讀 CheckpointStore 的 effective 指標。兩者只在衝突隔離後不同：sibling 衝突隔離把 effective 退回共同 previous 時，log 的 boundary 不隨之後退，已淘汰的 entry 也不會因此回到本機；重啟時 log 的 boundary 以最後一個已採納的 checkpoint（control 的 `latest`）的 `log_head_cids` 重建（[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-040〕、〔LEDGER-R-043〕），沒有衝突隔離時它就是 effective checkpoint，隔離後它不隨 effective 後退。runtime 使用 wire-compatible 的 bounded Events/Sync adapter，entry fallback 是**專屬本機** IDB blockstore，不是 Helia/Bitswap broker；不得直接換回 stock Sync（stock 路徑會在 raw size admission 前 decode remote entry）：

```typescript
const LRU_ENTRY_LIMIT = Protocol.ledger.LEDGER_CUT_HARD_ENTRY_LIMIT; // 10,000；protocol-adjacent 固定本機硬上限；不得依裝置動態改共識可得性。切面另有業務上限 LEDGER_CUT_BUSINESS_ENTRY_LIMIT（9,000）與位元組上限（業務 96 MiB、硬上限 112 MiB）
const LRU_HEADS_LIMIT = 64;
// entryStorage = TraversalBudgetStorage(ComposedStorage(LRUStorage, boundedLocalEntryStorage))
```

- 單 entry block `256 KiB`；本機 ledger blockstore `128 MiB / 12,000 blocks`；單次 remote traversal `64 MiB / 2,048 entries`。串流 block 在累計超限當下中止，不先全量配置。開庫時由 `getAll()` 列舉既有 block 重建 byte/count accounting；列舉讀取失敗、單塊超過上限或記帳後超過 byte/count 上限時自動重試一次列舉，仍中斷即開庫失敗，拋出固定 `code` 為 `entry-store-bootstrap-interrupted`、附中斷原因（`read-failed`／`block-too-large`／`entry-limit`／`byte-limit`）的錯誤供上層辨識，不以記帳不完整的狀態開庫。列舉回來的 CID 無法解析屬資料損毀，不重試，立即以同一 `code`、原因 `invalid-key` 開庫失敗，原始錯誤保留在 `cause`。每次列舉前清空記帳，前一次列舉多出的 block 不留作淘汰候選。
- quota eviction **只可**淘汰 [ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-047〕 允許的 block（已被目前 checkpoint 覆蓋、非 boundary、且准入事件日誌已移除指向它的紀錄者，以及事件日誌沒有待涵蓋紀錄指向的孤兒）；沒有安全 victim 就拒絕新寫入。explicit delete 同步更新 byte/count accounting。entry block 只經寫入進入專屬 store；讀取時底層讀取失敗、未命中或 quota 檢查失敗都只拋錯，不刪除被讀取的 block；淘汰仍只依上述 quota eviction 規則（只淘汰已被涵蓋者）。
- Orbit identity：`openOrbitEventLog` 的選填 `orbitId`（非空字串，空字串在建立任何資源前拒絕）原樣傳給 `createOrbitDB` 的 `id`，同一 keystore 加同一 id 得到同一 identity；不傳時 OrbitDB 每次開庫隨機產生。`createLedgerStack` 在已知最終 chainId 的正式開庫前，從該鏈的 checkpoint control storage 讀取鍵 `__ledger_orbit_id_v1__:<chainId>` 作為 `orbitId`：值為小寫 UUID 的 UTF-8 bytes（36 bytes、無換行）；缺值時以 `crypto.randomUUID()` 產生並以 compare-and-swap 首寫，首寫失敗代表他人已寫入，改讀回並沿用贏家的值；既有值不是嚴格 UTF-8 或不符小寫 UUID 格式時以 `ledger-orbit-id-corrupt` 開庫失敗，不覆寫。因此每個裝置、每條鏈固定一個 Orbit 寫入者身分；准入事件日誌的紀錄不存 identity，重啟後以這個身分重新封存送出；id 只是本機 keystore 的標籤，不從玩家或治理金鑰推導。動態 genesis 的暫時開庫（尚未分鏈）不帶 `orbitId`、不讀寫 control storage，每次以空位址啟動會多一個不寫任何條目的隨機 identity。瀏覽器與治理簽署工具走同一段程式，簽署工具的 node 埠只轉交（[governance-signer.md](governance-signer.md) 第 6 節）。連線流程由 `src/bootstrap/ledger-stack.ts` 的 `createLedgerStack` 提供，瀏覽器 `createBrowserLedgerStack` 是帶瀏覽器預設 factory 的薄包裝，工具注入 node 版 factory。
- 准入事件日誌（Admission outbox）的 row、查詢、quota、更新與刪除一律以完整 `chainId` scope；共用同一
  IndexedDB 時，row key 形如 `<chainId>:<紀錄 id>`（紀錄 id 為事件內容摘要），list 不得回傳其他 chain 的
  紀錄。CID-keyed entry/content blockstore 仍以 CID 去重，不為相同 bytes 建立鏈別副本。
- remote head 在 `Entry.decode` 前先過 `256 KiB/head`、每 authenticated libp2p peer `1 MiB + 256 messages / 60s`，最多追蹤 4,096 peer state；另有全來源 `16 MiB + 4,096 messages / 60s` 與等待 queue `4 MiB / 64 messages` 硬上限，source LRU churn 不會重置 global budget。dial/receive 失敗必須 abort/close stream 並釋放 peer state，允許後續重連。
- remote join 只沿 `next` 因果 parent traversal；`refs` 是 skip-list 查詢捷徑，不決定完整性，故不跟隨，但 `next` 與 `refs` 各項仍須是 canonical base58btc 字串（[ledger-admission.md](ledger-admission.md) 〔LEDGER-R-125〕），並禁止 self/duplicate，且上限 `next=64`、`refs=128`。checkpoint boundary 的條目 hash 每次使用前正規化為該 CID 位元組的標準 base58btc 字串（boundary 來自已通過 〔LEDGER-R-125〕 判定的檢查點本體，正規化結果與原字串相同），遇到 boundary 即停止往前抓取。
- remote join 先完成 canonical Admission proof、shape、access-controller、Orbit identity signature、CID/encode 與 traversal 驗證，再 staged commit entry/index/heads；本機只接受 `commitPrepared(finalEntryBytes, cid)`，同樣在 transaction view 完成後才 commit 三層，禁止 direct `Log.append`／`db.add` 旁路。任一步驟失敗回滾，回滾本身失敗即寫 durable poison、當前與重啟 runtime 都 fail-closed。本機 prepare 以檢查點切面 S 的極大元素為 `next`、時鐘為其最大值加 1，`refs` 固定為空陣列，不分有無 checkpoint boundary；遠端 join 與本機提交都依 [ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-045〕、〔LEDGER-R-107〕 判定條目有效性，heads 交換只送出 S 的極大元素。本機提交被切面拒絕時由寫入器以同一事件重新建立條目（[ledger-admission.md](ledger-admission.md) 〔LEDGER-R-109〕）。切面容量判定（筆數與位元組的業務上限、硬上限與保留批次，[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-045〕、〔LEDGER-R-110〕）排在上述驗證與切面判定之後；遠端 join 以容量為第一個不通過的檢查時整批不落盤，其中的定稿公告交給採納流程（〔LEDGER-R-046〕）。
- **〔LEDGER-R-076〕** finalized checkpoint 完整驗簽後，定稿與採納都先 prepare boundary（唯讀驗證：新 boundary 必須是舊 boundary 在本地已驗 next 鏈上的單調後繼），失敗時不留下任何持久變更。通過後依序：content-addressed artifacts、本體與憑證存檔 → 邊界推進紀錄（定稿另在同一次 control CAS 把本體加入公告待送出清單）→ latest pointer → commit boundary → 完成推進紀錄 →（定稿）寫宣告 → 重建；順序與 [ledger-checkpoint.md](ledger-checkpoint.md) 的 `finalizeCheckpoint` 條及 〔LEDGER-R-041〕 相同。latest 寫入之前不 commit boundary；commit 之後完成推進紀錄失敗時同步 rollback boundary，推進紀錄留著，之後補做：待送出清單非空時，宣告送出的每一輪在送出前補做（推進紀錄所指的本體已是 latest 而紀錄尚未完成，定稿或採納留下的都算）；另外，定稿端再次定稿時、採納端由同一則宣告再次處理時也補做。清單為空時送出的那一輪不補做：採納端由同一則宣告再次處理或背景重掃收斂，限制是那則宣告未落盤時要等對方再送或重啟。宣告在 boundary 推進之後才寫，寫入失敗不改變定稿結果，本體留在待送出清單由帳本依退避重送。送出前在本機保留範圍（boundary 到目前 heads）找同一 checkpoint CID、且憑證有效的既有宣告（判定見 [ledger-checkpoint.md](ledger-checkpoint.md)「定稿公告的寫入與重送」），有就只清除待送出紀錄，不讀更早的 entry。既有宣告的驗證結果以 entry 為單位記住、記住期間同一 entry 不重驗，每一輪新驗的量有上限（以宣告所帶的簽章份數計），還沒驗到的不算有效、該輪照常寫出宣告；宣告寫入成功而清除紀錄失敗時，在紀錄清除之前，同一執行期之後各輪只重試清除、不再寫出同一 checkpoint 的宣告（上限、清除時機與限制見同一段）。保留範圍因目前 heads 含有不經過 boundary 的分支而以連續性錯誤拒絕時，這一段無法界定，視為沒有既有宣告並照常寫出宣告；既有宣告若存在就會多出一則，重複的宣告在採納時冪等。這項處理只適用連續性錯誤：讀取因其他原因失敗時（例如走訪經過的 entry 不可得）不視為沒有宣告，該輪送出記為失敗、宣告留在待送出清單，定稿結果不變。驗證、prepare 或 latest 失敗皆不留下錯誤 eviction boundary；宣告失敗時 boundary 已正確推進。
- LRU miss 只查專屬本機 entry IDB；remote ancestor 只能向送出該 head 的 authenticated peer 走有界 entry-fetch protocol，禁止回退到 Helia/Bitswap 任意 provider。peer 離線或 frame/CID 不符即整次 join fail-closed；derived state／cold CID 等一般內容塊才可走 Bitswap/pinning。祖先補不齊（向來源取祖先失敗、或單次 remote traversal 到達上限）而整批不落盤時，改由檢查點同步協定由切面往前分頁補齊（[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-046〕、〔LEDGER-R-116〕）。
- **同步與啟動**：帳本同步有三個協定——heads 交換、entry fetch，以及檢查點同步協定 `/open4wd/ledger-checkpoint-sync/1/<orbit-address>`（[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-112〕；每次連線都在 log 開啟後註冊回應端）。本機沒有檢查點、也沒有「已以創世為起點」紀錄的節點，開 log 之前向多個來源查詢並以簽章鏈驗證最新檢查點（〔LEDGER-R-111〕、〔LEDGER-R-113〕），只取最新一代的狀態塊與邊界條目落到本機後開庫（〔LEDGER-R-114〕、〔LEDGER-R-115〕），之後的條目分頁補齊（〔LEDGER-R-116〕）；連線後定期與對等節點比對最新檢查點，落後時先由一般同步追上，追不上時可重新啟動到較新一代（〔LEDGER-R-118〕）；本機資料不能再當起點時清空後重新同步（〔LEDGER-R-117〕）。查詢與拉取的結果都不直接送進採納佇列（〔LEDGER-R-041〕）。這條路徑不需要任何節點保留完整歷史：檢查點庫保存整條鏈的本體與憑證（〔LEDGER-R-075〕），條目只需要最新檢查點的切面。
- **〔LEDGER-R-075〕** **Checkpoint + 簽章永遠保留**（獨立 `LevelStorage`、不走 LRU），否則新玩家無法驗 derived state。
- **〔LEDGER-R-121〕** **帳本 manifest 本機自算**：以 exact address 開 log 時，節點在本機由部署的信任根算出帳本的 OrbitDB manifest 塊（access manifest 與 database manifest；database manifest 帶由部署信任根算出的 `meta`，內容與編碼見 〔LEDGER-R-122〕）與帳本位址。要求的 exact address 必須與算出的位址逐字相同；不同時開 log 失敗（〔LEDGER-R-122〕「開帳本時的比對」），不寫入，也不向對等節點取 manifest。相同時把這兩個塊寫入本機內容儲存並 pin（給了 access-controller 專用儲存時，access manifest 另寫一份），再開資料庫；寫入失敗時開 log 失敗、原樣拋出。以 exact address 開 log 的節點因此不必由對等節點取得這兩個塊，本機資料全新時也一樣。自算寫入不放寬既有檢查：開庫時 access manifest 照常逐欄比對，開出的資料庫照常比對 address、name、type、access-controller 與 `meta`。瀏覽器與治理簽署工具走同一個開 log 程序。
- **〔LEDGER-R-122〕** **帳本位址由信任根決定**：帳本的 database manifest 帶 `meta`，內容由部署的信任根四項（創世治理簽署者、網路標籤、世代、來源檢查點證明的 commitment）決定；位址是 database manifest 的 CID（[資料系統.md](../資料系統.md) 〔LEDGER-R-001〕），所以信任根（簽署者以去重、排序後的集合計，加上網路標籤、世代與 commitment）任一不同的部署，位址不同；同樣的信任根依本條的編碼算出同一個位址。
  - **`meta` 的內容**：恰好五欄的 map。`v`：整數，固定為 1。`governanceSigners`：字串陣列，取部署值 `governanceSigners`（創世名單；鏈重生時是新鏈的目標簽署者名單），去除重複後依字串的位元組序遞增排列；每個簽署者字串只能由可見 ASCII 字元（0x21 到 0x7E，不含空白與控制字元）組成、長度至少 1，所以位元組序就是字元碼序。部署值中的順序與重複不影響這裡算出的 `meta` 與位址；部署值本身的名單仍不得重複：部署檢查在三種 `stage` 都以 `governance-signer-count-invalid` 回報有重複的名單，一般創世開帳本時以部署值建立創世設定（`genesisEconomyConfigWithGovernance`）時名單有重複即以 `TypeError` 失敗，因為創世狀態的名單照抄部署值，而狀態塊的名單有重複時解碼失敗（[ledger-checkpoint.md](ledger-checkpoint.md) 第 2 節；部署檢查見 [../部署資訊/部署實際值與初始拓撲.md](../部署資訊/部署實際值與初始拓撲.md) 第 3 節）。`networkLabel`：字串，取部署值 `networkLabel`，必須符合 `^[a-z0-9][a-z0-9-]{0,31}$`。`chainGeneration`：整數，取部署值 `chainGeneration`，範圍 1 到 2^53−1；創世為 1，每次鏈重生加 1。`rebirthCommitment`：世代 1 時為 null；世代大於 1 時為建立這條鏈的來源檢查點證明的 `commitment`，64 個小寫十六進位字元，取自部署值 `initialCheckpointProof.commitment`，部署值不另設欄位。世代與名單相同而證明不同的兩條鏈，位址也不同。
  - **編碼**：兩個 manifest 都以 DAG-CBOR 編碼。access manifest 是 `{ type: "open4wd-ledger", version: 1, write: ["*"], admission: "open4wd-ledger-admission-v1" }`；database manifest 是 `{ name: "open4wd-ledger", type: "events", accessController: "/open4wd-ledger/<access manifest 的 CID>", meta }`。DAG-CBOR 的編碼是確定的：map 的鍵先比 UTF-8 編碼後的長度、長度相同再比位元組，整數與長度一律用最短形式，不用不定長與 tag。因此 database manifest 的鍵依序為 `meta`、`name`、`type`、`accessController`，`meta` 的鍵依序為 `v`、`networkLabel`、`chainGeneration`、`governanceSigners`、`rebirthCommitment`。CID 為 CIDv1、codec `dag-cbor`（`0x71`）、雜湊 `sha2-256`，以 base58btc（`z` 開頭）表示；帳本位址為 `/orbitdb/<database manifest 的 CID>`。
  - **開帳本時的比對**：以名稱建立帳本時把這份 `meta` 寫進 database manifest。帶著 exact address 開帳本時，位址必須與由本機部署值的信任根算出的位址逐字相同；不同時以 `LedgerTrustRootMismatchError`（`code` 固定為 `ledger-trust-root-mismatch`）失敗。比對有兩處：組裝層（`createLedgerStack`）在建立任何資源、向對等節點查詢檢查點鏈、狀態塊與邊界條目之前比對；`openOrbitEventLog` 在讀寫任何儲存之前再比對一次。瀏覽器與治理簽署工具都經這兩處開帳本，位址不符時帳本的組裝層因此不建立它的資源，不訂閱該位址的主題、不向對等節點取 manifest 或條目，本機也不寫入任何塊。位址相同之後，`openOrbitEventLog` 寫入自算的兩個塊（〔LEDGER-R-121〕）並開出資料庫，再核對讀回的 `meta` 與本機算出的逐欄相同（一般物件、恰好五個自有欄位、各欄的值相同、簽署者逐項相同且順序相同）；不同（包含沒有 `meta`）時關閉資料庫並以同一個代碼失敗，這項核對在同步啟動之前完成。信任根本身不合格式（簽署者不是可見 ASCII 字串、網路標籤或世代不合上述範圍，或 `rebirthCommitment` 與世代不相配）時，`openOrbitEventLog` 在建立自己的任何資源之前以 `TypeError` 拒絕；帶著位址時，組裝層也在建立資源之前以 `TypeError` 拒絕。帶著的位址不是形狀合法的位址字串時，組裝層同樣在建立資源之前以 `TypeError` 拒絕。
  - **向量**：`conformance/ledger/ledger-address.vectors.json` 列出信任根對應的 access manifest CID、database manifest bytes 與帳本位址。
  - 部署值如何填寫、如何印出算出的位址、部署檢查如何核對位址，見 [../部署資訊/部署實際值與初始拓撲.md](../部署資訊/部署實際值與初始拓撲.md) 第 3 節；鏈重生時新位址的產生步驟見 [資料系統.md 第 19 節](../資料系統.md)。
- **〔LEDGER-R-074〕** persistence admission 使用 `open4wd-ledger` custom access-controller：manifest `write:['*']` 只代表 permissionless author，不代表任意 payload。落盤前強制 Orbit identity、operation exact shape、event `64 KiB / depth 16 / 2,048 entries`、**封閉 22 種已實作 event allowlist**、逐型別 exact deep schema／CID／PeerId／ 整數 ／ 容器上限與 stateless intrinsic authorization；unknown 與未啟用 `asset-version-upgrade` 拒絕。match-result／desync／config 等簽章容器須實際驗章，不只驗 64-byte 外形。AC reject 時 entry/index/heads 零寫入。live 時效與 state-dependent 業務共識仍由收件/fold 層負責。

### 10.1 Anti-spam 完成邊界與殘餘風險

永久 log 的零成本合法形狀 ／business no-op 洪水已由 Admission v1 收斂：每個不同 final entry 都要對完整已簽 BaseEntry 支付固定 18–22 bits 工作量，proof、canonical bytes、CID、Orbit identity 與封閉事件 schema 全過後才可 durable write。配合 raw transport 四層 admission、stream pool/timeout、staged atomic commit/poison、128 MiB/12,000 entry quota、checkpoint-only eviction、checkpoint adoption queue/negative cache，攻擊者不能靠換 PeerId、換 topic、重送同一 proof 或送畸形資料取得免費永久寫入。

**〔LEDGER-R-077〕** 這是**成本與損害上限**，不是絕對阻擋大型攻擊者：有足夠 CPU／ 裝置的攻擊者仍可為大量不同 entry 逐筆付費；本機 quota 滿載會 fail-closed，也不會神奇縮小全網歷史。檢查點切面的本機上限分為業務上限與硬上限，都同時計筆數與位元組，兩項硬上限各小於條目儲存對應的 quota：超過業務上限後業務 entry 被拒，檢查點提案與投票在兩者之間仍可寫入（[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-110〕），定稿公告被拒時改由採納流程處理（〔LEDGER-R-046〕）；硬上限也滿時 fail-closed 的範圍包含檢查點控制事件（issue 001563），三位以上簽署者時保留額度的涵蓋範圍另有限制（issue 001566）。因此保留 transport global budgets、儲存 quota、checkpoint、事件 intrinsic authorization 與 reducer business idempotency；不得因已有 PoW 就移除任一層。若 public 後實測顯示成本不足，只能依 [流程/升版.md §8.4](../流程/升版.md) 推出新 scheme／manifest 與治理 checkpoint 遷移，不得把本機負載、牆鐘 rate limit 或 runtime 自動難度搬入同一 AC 造成 persistence 分叉。

## 11. LedgerApi

```typescript
interface LedgerApi {
  open(myPeerId: PeerId): Promise<Result<void>>; // 連線目標＝LEDGER_DB_ADDRESS（protocol.md §5；鏈身分＝資料系統 §1.1）
  appendEvent<T extends LedgerEvent>(
    event: Omit<T, "signature" | "peerId" | "timestamp">,
  ): Promise<Result<EventId>>;
  appendPreSigned(event: LedgerEvent): Promise<Result<EventId>>; // 治理等預簽定稿事件原樣上鏈（不重 stamp / 不重簽，§8）
  readEvents(sinceCheckpoint: CID): AsyncIterable<LedgerEvent>; // 該 checkpoint 之後到目前 heads；checkpoint 不在本機即拋錯，沒有全史讀取（§10）
  getDerivedState(): Promise<DerivedState>; // economy config 讀點＝DerivedState.economyConfig（無獨立 getter）
  getMatchRecord(matchId: string): Promise<MatchRecord | null>; // hot miss → 推 partition key → cold lazy fetch
  getMatchFromPartition(
    key: ColdPartitionKey,
    matchId: string,
  ): Promise<MatchRecord | null>;
  getRecentMatchesForPlayer(
    peerId: PeerId,
    request?: { limit?: number; cursor?: MatchHistoryCursor | null },
  ): Promise<{
    records: ReadonlyArray<MatchRecord>;
    status: "complete" | "partial" | "failure";
    nextCursor: MatchHistoryCursor | null;
    failedPartitions: ReadonlyArray<ColdPartitionKey>;
  }>; // hot＋quarter-desc bounded cold lazy fetch；排序／去重／游標規則見資料系統 §10.1
  deriveStateAt(logHeadCids: ReadonlyArray<CID>): Promise<DerivedState | null>; // 完整 frontier 純函數（見 資料系統 §15.1）；支援的目標見本節下方
  proposeCheckpoint(): Promise<Result<CheckpointProposeOutcome>>; // 先回表內通過覆核的本體（existing）；無本體通過時須為指定提案者（ledger-checkpoint.md §3）
  signCheckpoint(checkpointCid: CID): Promise<Result<CheckpointSignOutcome>>; // 覆核後寫入投票事件
  finalizeCheckpoint(checkpointCid: CID): Promise<Result<CID>>; // 以索引中的票組憑證定稿；回傳本體 CID
  getPendingCheckpoints(): Promise<Result<PendingCheckpointView>>;
  getCheckpointRound(): Promise<Result<CheckpointRoundInfo>>;
  releaseCheckpointVoteLock(request: CheckpointVoteLockReleaseInput): Promise<Result<void>>; // 卡死滿 24 小時後的人工釋放
  getLatestCheckpoint(): Promise<Result<CID>>;
  getCheckpointHistory(limit: number): Promise<LedgerCheckpoint[]>;
  syncFromCheckpoint(): Promise<Result<void>>;
  syncEventsSince(cids: ReadonlyArray<CID>): Promise<Result<number>>; // 完整 multi-head frontier
  getLatestLogHeads(): Promise<ReadonlyArray<CID>>; // 診斷／同步用完整 frontier；空帳本回 []
  onEvent(handler: (e: LedgerEvent) => void): Unsubscribe; // 同一事件以事件鍵去重，但仍可能重複、跨次送出不保證順序；訂閱者須冪等（ledger-checkpoint.md 〔LEDGER-R-049〕）；訂閱者彼此隔離，拋出的例外由 getRecoveryStatus 的 eventSubscriberFailures 回報
  getRecoveryStatus(): LedgerRecoveryStatus; // 自動復原狀態與定稿公告待送出的情形，供介面顯示（ledger-checkpoint.md §4.1）
  countOwnUncoveredEntries(): Promise<number | null>; // 唯讀：已寫入 log、尚未被最新已採納檢查點涵蓋的自有條目數；帳本沒有開啟、log 不提供或查詢失敗時為 null
  countOwnUnrebuildableEntries(): Promise<number | null>; // 唯讀：上一項中清空或重新啟動之後無法自動以同一事件重新送出的筆數；失敗條件同上
}
interface LedgerRecoveryStatus {
  phase: "idle" | "ingest-recovery" | "checkpoint-scan-retry";
  attempts: number; // 該階段已失敗並排定下一次重試的重建（啟動掃描為掃描）次數；第一次立即 recovery 的失敗也計入
  lastError: string | null; // 錯誤名稱與訊息的截短摘要，不含事件內容
  localStorageFailure?: string; // 最近的錯誤帶本機內容儲存故障摘要時的摘要本身（固定代碼、錯誤名稱與字串 code，不截短；ledger-checkpoint.md 〔LEDGER-R-048〕）；其餘情形沒有這個欄位
  pendingAnnouncement?: LedgerPendingAnnouncementStatus; // 有定稿公告待送出時才存在；與 phase 互不遮蓋
  resyncRequired?: string; // 目前的失敗屬於「清空本機帳本資料後重新同步才能恢復」時的固定代碼（ledger-checkpoint.md 〔LEDGER-R-117〕）
  sync?: LedgerSyncStatus; // 相對於對等節點的同步狀態；組裝層沒有提供時沒有這個欄位；與 phase 互不遮蓋
  eventSubscriberFailures?: { count: number; lastError: string }; // 本次開庫以來 onEvent 訂閱者拋出例外的次數與最近一次的截短摘要；沒有發生過時沒有這個欄位；不改變 phase；close 與 open 失敗時歸零
}
interface LedgerSyncStatus {
  trustedBase: CID | null; // 同步中：以簽章鏈信任為起點、尚未以全量重算驗過任何一代時為起點那一代（〔LEDGER-R-115〕）
  singleSource: boolean; // 為本機所在的鏈作證的來源少於兩個（依啟動或最近一次有結果的比對）
  stale: boolean; // 已知最新的一代距本機時鐘超過 ROOM_PINNED_CHECKPOINT_MAX_AGE_HOURS
  unresolved: boolean; // 有來源回報了不在已知鏈上的檢查點，而無法取得它的鏈來判定（含鏈通過簽章驗證而超過由本機時鐘推得的代數上界）
  behind: {
    generations: number; // 來源最新一代與本機最新一代之間的代數
    remoteLatest: CID;
    since: Timestamp; // 第一次發現落後的時間
    authority: ReadonlyArray<PeerId>; // 簽署「本機最新一代的下一代」的簽署者集合（字串升冪）
    reason: "cut-full" | "entries-unavailable" | "state-unavailable" | null; // 寬限時間過後仍未追上的原因；寬限內為 null
    rebaseAdvised: boolean; // 建議以本機最新一代為起點重新啟動到來源的最新一代；是否執行由上層決定
  } | null;
  conflict: { previous: CID | null; candidates: readonly [CID, CID]; localInvolved: boolean } | null; // 取得兩條驗得過而互斥的鏈
  lastQuery: {
    at: Timestamp;
    outcome: "current" | "newer" | "no-checkpoint" | "no-source" | "conflicting-chains" | "base-unavailable" | "failed";
    asked: number;
    unreachable: number; // 沒有回應或暫時無法回答的來源數
    rejected: number; // 這次不採用的來源數
  } | null;
}
interface LedgerPendingAnnouncementStatus {
  count: number; // 待送出筆數（上限 24）
  oldestCheckpointCid: CID; // 最舊一筆＝目前要送或卡住的那一筆
  attempts: number; // 連續失敗的送出輪數；任何一輪把清單送完即歸零
  lastErrorCode: "cut-full" | "announcement-backlog-full" | "certificate-unavailable" | "send-failed" | "conflict-quarantine" | null;
  lastError: string | null; // 錯誤名稱與訊息的截短摘要
}
```

`eventSubscriberFailures` 的語意見 [ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-048〕，決策見 [D-20261220-02](../decisions/D-20261220-02-補發通知時訂閱者彼此隔離.md)。

`pendingAnnouncement` 的資料來源是記憶體中的清單快照（[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-040〕）。`lastErrorCode` 是最近一次的錯誤：`cut-full` 為公告因切面容量被拒，`announcement-backlog-full` 為清單已滿而新的定稿被拒，`certificate-unavailable` 為該本體的憑證在本機取不到，`send-failed` 為其他寫入或儲存失敗，`conflict-quarantine` 為帳本在衝突隔離中而停送（進入隔離時、以及開庫時載入既有衝突時記下；不計入 `attempts`、不排重試，清單保留）；清單已滿時前兩者可能交替出現，是否已滿以 `count` 判斷。清單非空而尚無任何一輪失敗、也不在衝突隔離中時為 null。

`sync` 由持有檢查點同步請求端的組裝層（`createLedgerStack` 的同步監看，[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-118〕）提供，帳本原樣放進復原狀態、不依它改變任何行為；沒有設定以簽章鏈啟動的節點沒有這個欄位。`trustedBase` 非 null 表示節點以簽章鏈信任某一代為起點、還沒有以全量重算驗過任何一代（〔LEDGER-R-115〕），只供標示，不擋業務讀寫。`lastQuery.outcome` 的 `newer` 表示來源有本機鏈之後的有效各代，`base-unavailable` 表示本機讀不到比對所需的資料（本機的鏈，或最新一代之後生效的簽署者集合），`failed` 表示查詢本身失敗。`resyncRequired` 的代碼見 〔LEDGER-R-117〕；重試不會使這類失敗恢復。

`countOwnUncoveredEntries` 計算清空本機帳本資料或重新啟動到較新一代時會隨條目清除的自有條目（[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-117〕、〔LEDGER-R-118〕）：檢查點切面內 `clock.id` 等於本機 Orbit identity 公鑰的條目，扣掉最新檢查點的邊界條目與已被涵蓋的條目；孤兒不在切面內，不計入。log 埠的 `countOwnUncoveredEntries?(): Promise<number>` 直接讀條目儲存、不占用 join 的走訪預算，切面內有條目讀不到或無法解碼時拋出，帳本層把拋出與 log 沒有提供這個方法都回成 null（無法確認），不回 0。只讀，不改動任何儲存。`countOwnUnrebuildableEntries` 在同一批自有條目中，計算清空或重新啟動之後無法自動以同一事件重新送出的筆數：准入事件日誌沒有一筆非永久失敗、且最近一次提交的就是這筆條目的紀錄，或事件已低於推算的 fold 年齡下限（[ledger-admission.md](ledger-admission.md) 〔LEDGER-R-109〕）；檢查點控制事件與定稿公告不計入（它們不經事件日誌，換到較新一代之後也沒有作用）。log 埠為 `countOwnUnrebuildableEntries?(): Promise<number>`，失敗與省略的處理同上。

檢查點協定方法的型別與錯誤碼見 [interfaces.md §5](interfaces.md#5-ledger)；協定層的拒絕以帶 `code` 的 `CheckpointProtocolError` 回報；儲存與 log 的失敗原樣回傳，其中公告待送出清單已滿時是 `CheckpointAnnouncementBacklogError`（`code` 為 `announcement-backlog-full`）。規則見 [ledger-checkpoint.md §3](ledger-checkpoint.md)。`getCheckpointCertificate(cid)`（本機保存的憑證）與 `onCheckpointVotingChange(handler)`（待定稿索引改變通知）只在具體類 `Open4wdLedger` 上提供。

**〔LEDGER-R-078〕** `getDerivedState`、`getMatchRecord`、`getMatchFromPartition`、`getRecentMatchesForPlayer` 共用同一 business-read readiness gate：呼叫前與 state queue drain 後都檢查。startup checkpoint reconciliation 未達 stable watermark 時以 `checkpoint startup reconciliation 尚未完成` 拒絕；durable sibling conflict 時以 `checkpoint sibling conflict：帳本已隔離` 拒絕；ingest recovery 尚未完成時原樣拋出其 ingest error。不得在這三種狀態下回傳 stale／fallback business view；gate 清除後恢復正常讀取。`open` 回成功不代表 business view 已可讀：啟動掃描超過前景等待上限時 reconciliation 仍在進行；最新 checkpoint 的狀態塊取不到時 runtime 處於 ingest recovery（[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-048〕，此時拋出的 ingest error 帶 code `checkpoint-state-unavailable`）。呼叫端須以 `getRecoveryStatus` 或讀取結果判斷，不得以 `open` 的結果代替。`open` 回成功也不代表已追上網路：以簽章鏈啟動的節點開庫時只有起點那一代的狀態與邊界條目，之後的條目由分頁拉取補上（[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-114〕、〔LEDGER-R-116〕），相對於對等節點的情形見 `getRecoveryStatus` 的 `sync`。具體類 `Open4wdLedger` 另提供 `onBusinessReady(handler)`：startup reconciliation 達成 stable 時、以及 ingest failure 由成功的重建解除時通知（當下仍被其他條件擋下時不通知，可能重複，訂閱者拋錯不影響帳本）；開庫就在 recovery 的 runtime 恢復時既有 entry 併入 notified baseline、沒有 `onEvent`，持有狀態快照的呼叫端以此重讀。`onStateRebuilt(handler)` 在每次全量重建成功（檢查點採納或定稿後、recovery、`syncFromCheckpoint`、增量套用改走的 refold）與 `onBusinessReady` 的每個時點通知（當下業務讀取被擋下時不通知，可能重複，訂閱者拋錯不影響帳本）：重建前接受而重建後不被接受的 entry 不發任何通知（〔LEDGER-R-049〕），組裝層（`assembleLedger`）的狀態鏡像與指紋 hint 索引以此重讀。定稿公告待送出與採納的背景重掃不屬 business readiness gate，不影響業務讀寫；前者由 `getRecoveryStatus` 的 `pendingAnnouncement` 回報，後者不反映在 `getRecoveryStatus`。`readEvents`、head、`getRecoveryStatus` 與 sync/checkpoint 診斷面不屬 business view，仍可用於同步與修復；其中沒有讀全部事件的入口（§10）。`readEvents` 讀指定 checkpoint 的 `log_head_cids` 到目前 heads：這組 heads 就是 log 的 boundary 時（一般是最新已採納的 checkpoint），讀到的是本機保留範圍；指定較舊的 checkpoint 時，這一段含 boundary 之前的 entry，本機仍留著就一併回傳，已被淘汰則拋錯、不回傳部分結果。

`deriveStateAt` **純函數**（不改本機 cache、每次產生新 DerivedState object），依目標 `logHeadCids` 分下列情形：

- **目標恰為某個帳本檢查點**：目標的 head 集合與本機檢查點鏈上某個檢查點的 `log_head_cids` 完全相同（不限最新的；比對與順序無關）→ 取**該檢查點自己的** derived_state 塊，驗 CID 與 canonical bytes 後解碼回傳，不 replay 任何 entry。鏈上有多個檢查點的 `log_head_cids` 與目標相同時（相鄰檢查點之間沒有新條目），取其中最新的一個。往回比對由最新檢查點沿 `previous_checkpoint_cid` 進行，連同最新的一個至多比對 10,000 個檢查點（本機走訪上限 `LEDGER_CHECKPOINT_HISTORY_MAX`），檢查點庫沒有某一代（本機不存在該本體）或遇到循環時也停止；在這個範圍之外的檢查點比對不到，目標依下列各項判定。往回比對途中讀取檢查點庫失敗，或讀到的本體不合格時，整次呼叫回 null；本體不合格指超過本體的大小上限、bytes 的 CID 與所查的 CID 不符、不是可解碼的 dag-cbor、形狀不合本體 schema，或重新編碼與原 bytes 不同（不是 canonical 編碼）。該塊本機沒有時由內容儲存向網路取，取不到回 null。
- **目標在最新檢查點之後**：載最新檢查點的 derived_state → replay 其 `log_head_cids` 到目標之間的完整 DAG。尚無任何檢查點時，才從 genesis replay 到目標。
- **目標為空的 heads 集合**：空集合是創世點，與非空目標適用同一組規則。尚無任何檢查點時回創世狀態；鏈上有 `log_head_cids` 為空的檢查點（只有首個檢查點可以如此），而且它在第一項的往回比對範圍內時，依第一項回該檢查點的狀態塊；其餘情形（含首個檢查點超出比對範圍）依下一項回 null。
- **其餘目標不支援**：已有檢查點，而目標既不是某個檢查點、也不在最新檢查點之後（例如落在兩個較舊檢查點之間）→ 回 null，不退回 genesis replay。那一段的 entry 依 〔LEDGER-R-073〕 可被本機淘汰，求值結果不得取決於它們是否剛好還在本機。

本機未同步則等 OrbitDB + IPFS 拉；`DERIVE_STATE_TIMEOUT_MS`（10 秒）是整次呼叫的總時限，涵蓋取塊、取條目與折疊，逾時回 null。檢查點的提案與覆核不經 `deriveStateAt`，以本體 timestamp 為 fold 時鐘做候選折疊，不受此時限。需要較早時點狀態的功能一律以該時點的檢查點為目標。比賽執行期的 ledger 埠由組裝層接上 `deriveStateAt`，比賽流程沒有呼叫點；目前正式程式沒有其他呼叫者。B 軸房間閘直接讀已驗 pinned checkpoint，match settlement 禁止事件指定 frontier。
