---
type: impl
domain: ["UGC版權"]
summary: UGC 評分（整數量化／Bayesian／隱式 fallback／里程碑）
authority: null
slug: null
---
# ugc-rating（UGC 評分實作）

> **本檔角色**：UGC 評分（CID 層）的**實作層** —— 整數量化、事件 schema、Bayesian + 隱式 fallback 計算、24h 防抖、時序守門與覆蓋/撤回、送出端時戳檢查、derived state 套用、高評分里程碑、API。
> 設計見 [信譽系統.md §3](../信譽系統.md)；算式權威見 [算式表.md §18（評分權重）/ §19（Bayesian + 隱式 fallback）](../算式表.md)；經濟接軌見 [算式表.md §14](../算式表.md)。對應 `src/ugc-rating/`。
> 事件基底 / `consensusNow` / `collectAllUgcUsedInMatch` / `RatingDerivedState` 嵌套見 [ledger.md](ledger.md)。

## 1. 整數量化原則

所有 rating 數值在 derived state / 事件 / API 內均以**整數**儲存，避免跨 peer 浮點誤差導致經濟結算共識炸裂（呼應 [資料系統.md § 整數量化](../資料系統.md)）：

- `score`: 1 | 2 | 3 | 4 | 5
- `weightX100`: 50 / 100 / 150（reputation 階梯量化，即 0.5 / 1.0 / 1.5 × 100）
- `ratingX100`: 0-500（表達 0.00-5.00）
- `weightedSumX10000`: Σ(score × 100 × weightX100)
- `totalWeightX100`: Σ weightX100

UI 顯示時除以 100 還原成「★4.6」。

## 2. 事件結構

```typescript
interface UgcRateEvent extends BaseEvent {
  type: 'ugc-rate';
  rater: PeerId;  cid: CID;  score: 1 | 2 | 3 | 4 | 5;
  useMatchId: string;       // 稽核欄：評分者自述用過此 UGC 的比賽；資格判定不讀此欄（見第 4 節）
}

interface UgcRateRevokeEvent extends BaseEvent {
  type: 'ugc-rate-revoke';
  rateEventId: EventId;  rater: PeerId;   // 必須是原評分者；rateEventId＝審計引用
  cid: CID;                               // fold 定位用（撤回我對此 CID 的現行投票）——derive 為純函數、不得查 ledger 原事件
}
```

> 已列於 [資料系統.md §3 事件目錄](../資料系統.md)；併入 [ledger.md `LedgerEvent`](ledger.md) union。

**時序與覆蓋**：同一評分者對同一血緣節點的評分與撤回事件，以 (事件時戳, 事件鍵) 全序決定哪一筆生效：全序先比時戳，時戳相同時比事件鍵（[ledger.md](ledger.md) 〔LEDGER-R-124〕 的 16 bytes 去重鍵，等長小寫十六進位，字串序即位元組序）。事件的位置嚴格大於該評分者現有紀錄（現票或撤回紀錄）的位置才套用，相等或較小的不套用；在第 6.1 節所列的成立範圍內，log 中的先後不影響哪一筆生效；事件無法編碼而算不出事件鍵時不套用。被取代的事件保留在 log，不參與計算（第 6.1 節）。
**24h 覆蓋防抖**：同 `(rater, cid)` 上一筆未撤回的 `UgcRateEvent` 若在 24h 內，新評分被 `submitRating` 擋下、不寫 ledger（避免被覆蓋的事件永久佔 log）。修正錯評走「撤回 → 重評」雙步驟。24h 比對的「現在」採 `consensusNow(events)`（見 [ledger.md](ledger.md)）。

## 3. 計算

### 3.1 評分權重（整數量化）

```typescript
function ratingWeightX100(reputation: number): number {
  if (reputation < 200) return 50;    // 0.5
  if (reputation > 800) return 150;   // 1.5
  return 100;                          // 1.0
}
```

權威見 [算式表.md §18](../算式表.md)。

### 3.2 computedRatingX100（Bayesian，整數版）

```typescript
function computeRatingX100(stat: UgcRatingStat, ugcUsageCount: number): { ratingX100: number; isImplicit: boolean } {
  const n = stat.voteCount;
  if (n === 0) return { ratingX100: implicitRatingX100(ugcUsageCount), isImplicit: true };

  // 顯式平均：meanX100 = weightedSumX10000 / totalWeightX100
  const explicitMeanX100 = Number(stat.weightedSumX10000 / stat.totalWeightX100);

  if (n < BAYESIAN_PRIOR_SAMPLES) {     // 樣本不足：向中性 prior 拉
    const k = BAYESIAN_PRIOR_SAMPLES;
    return { ratingX100: Math.floor((n * explicitMeanX100 + k * RATING_NEUTRAL_X100) / (n + k)), isImplicit: false };
  }
  return { ratingX100: explicitMeanX100, isImplicit: false };
}
```

算式權威見 [算式表.md §19](../算式表.md)；常數值只由
[protocol.md §5](../程式參數/protocol.md#5-protocolledger鏈與多簽) 定義，實作由系統常數模組匯入。

### 3.3 隱式 fallback（整數查表）

跨硬體浮點不一致 → 整數查表（避免炸毀 consensus）。隱式查表見 [算式表.md §19](../算式表.md)。

封頂 4.80 留下「顯式可達 5.00」的差異化空間，激勵玩家評分。

## 4. 提交流程

```typescript
async function submitRating(cid: CID, score: 1|2|3|4|5, useMatchId: string, ledger: Ledger, state: DerivedState): Promise<Result<EventId>> {
  const rater = keyManager.getPeerId();
  const now = state.derivedAt; // 共識時鐘＝已折疊狀態的 derivedAt；不讀 raw log（ledger.md §10）
  const RATE_DEBOUNCE_MS = 24 * 3600 * 1000;

  if (cid.startsWith('builtin:')) return error('公版資產不可評分');
  if (state.moderation.blacklist.has(cid)) return error('黑名單作品不可評分');
  if (state.ugc.ugcRecords.get(cid)?.retired) return error('已歸檔作品不可評分（可先續租激活）');  // 退役 derive 見 ledger.md P5
  if (state.ugc.similarityPending.has(cid)) return error('相似度審查中、暫不可評分');             // anti-piracy.md §5.1（防審查期刷高評分里程碑）

  // 24h 覆蓋防抖
  const prev = state.ratings.ugcRatings.get(cid)?.explicitVotes.get(rater);
  if (prev && (now - prev.ratedAt) < RATE_DEBOUNCE_MS) return error('24 小時內已評分過，請先撤回再重評');

  // 評分資格：與 fold 同一個判定（isRatingEligible，見下）
  if (!isRatingEligible(state, rater, cid)) return error('僅限曾在有此作品出場、且符合結算條件的比賽中完賽的玩家評分');

  // 送出端時戳（見下）：送出前讀一次本機時鐘，帳本寫入時另讀一次同一個時鐘蓋時戳
  const stampAt = clock.now();
  const node = state.ratings.ugcRatings.get(resolveLineageNode(cid, state.assetVersion));
  const recordedAt = node?.explicitVotes.get(rater)?.ratedAt ?? node?.revocations.get(rater)?.revokedAt;
  if (recordedAt !== undefined && stampAt <= recordedAt) return error('errors.rating.device-time-not-later');

  return ok(await ledger.appendEvent({ type: 'ugc-rate', rater, cid, score, useMatchId }));
}
```

**送出端時戳檢查**：評分與撤回送出前先讀一次本機時鐘（`stampAt`），它必須嚴格大於同一評分者在該血緣節點現有紀錄（現票的
`ratedAt` 或撤回紀錄的 `revokedAt`）的時戳，相等也拒絕；拒絕時不寫入帳本，回傳原因碼 `errors.rating.device-time-not-later`；評分畫面顯示這個原因。
原因：時戳相同時由事件鍵決勝，事件鍵要簽章完成才知道，送出前無法判定。`stampAt` 與帳本寫入時為事件蓋的時戳是同一個時鐘的兩次
讀取，時鐘單調時蓋上的時戳不小於 `stampAt`；兩次讀取之間時鐘若往回調，蓋上的時戳可能不大於現有紀錄，這時事件寫入帳本但不生效。
現有紀錄可能來自同一身分在另一台裝置寫入的事件。

**評分資格（`isRatingEligible`）**：評分者必須曾以非 forfeit 完賽者身分參加 `mintEligible` 成立、且該作品（或同一血緣節點的
其他版本）出現在其中的比賽——作品由任何參賽者的配裝或場地帶入都算（`collectAllUgcUsedInMatch`），當時在相似審查中
（`similarity-pending`）或當時還沒有上傳紀錄的作品不記錄。即 `ugcUsageStats.get(resolveLineageNode(cid)).uniqueUsers` 含評分者
（`recordUgcUsage` 的寫入條件見 [economy.md](economy.md) ECON-R-050）。`uniqueUsers` 是永久欄位、隨檢查點序列化，
不隨 hot 窗輪轉，所以 fold 與 builder 都用這個判定，refold 與首播的結果一致。`useMatchId` 只是稽核欄，
不參與判定。

## 5. 撤回評分

```typescript
// 純函數形：以 (rater, cid) 自 state 定位現行投票、不查 ledger 原事件；rateEventId＝合成 `${rater}@${ratedAt}`（純審計引用）
async function revokeRating(cid: CID, ledger: Ledger, state: DerivedState): Promise<Result<void>> {
  const rater = keyManager.getPeerId();
  const vote = state.ratings.ugcRatings.get(cid)?.explicitVotes.get(rater);
  if (!vote) return error('你對此作品沒有現行評分');
  // 送出端時戳檢查與第 4 節相同（stampAt 須嚴格大於現有紀錄時戳）
  await ledger.appendEvent({ type: 'ugc-rate-revoke', rateEventId: `${rater}@${vote.ratedAt}`, rater, cid });
  return ok(undefined);
}
```

無時間限制（與 moderation 24h 撤回不同）：評分不像檢舉直接懲罰他人，撤回成本低、惡意空間小。

> **builder／收件契約（`src/ugc-rating/builder.ts`）**：退役檢查使用 `deriveRetireStatus` 完整 derive（含自動退役）；評分資格在 builder、收件驗證與 fold 都用同一個 `isRatingEligible`（第 4 節），不查 hot 或 cold 比賽紀錄；收件驗證讀的是本機狀態鏡像，可能尚未反映同一批剛 fold 的 match-result，所以符合即 accept、不符合時 defer，最終由 fold 判定，不在收件即時面拒收。

## 6. Derived State

```typescript
interface RatingDerivedState {        // 嵌套於 DerivedState.ratings（見 ledger.md）
  ugcRatings: ReadonlyMap<CID, UgcRatingStat>;
  creatorMilestones: ReadonlyMap<PeerId, CreatorRatingMilestone>;
}

interface UgcRatingStat {
  cid: CID;
  explicitVotes: ReadonlyMap<PeerId, ExplicitVote>;
  revocations: ReadonlyMap<PeerId, RatingRevocation>;  // 撤回紀錄；與 explicitVotes 的評分者互斥，同一評分者至多一筆紀錄
  weightedSumX10000: bigint;  totalWeightX100: bigint;  voteCount: number;
  computedRatingX100: number;       // 0-500
  isImplicit: boolean;              // computedRating 是否來自隱式 fallback
  lastUpdatedAt: Timestamp;         // 已套用的評分與撤回事件中最大的時戳
}

interface ExplicitVote { score: 1|2|3|4|5; weightX100: number; ratedAt: Timestamp; useMatchId: string; eventKey: string; }  // eventKey＝評分事件的 fold 事件鍵，與 ratedAt 構成全序位置
interface RatingRevocation { revokedAt: Timestamp; eventKey: string; }  // 評分者對此血緣節點全序最大的已套用事件是撤回
interface CreatorRatingMilestone { peerId: PeerId; awardedCids: ReadonlySet<CID>; }
```

### 6.1 事件套用

統計以血緣節點（`resolveLineageNode(cid)`，[資料系統.md](../資料系統.md) 第 4.1 節）為鍵。每位評分者在一個節點上至多一筆紀錄：
現票（`explicitVotes`）或撤回紀錄（`revocations`），兩者互斥。

**`ugc-rate`** 依序判定，任一不符即 no-op（回傳原狀態）：`rater` 等於 `peerId`；`score` 是 1–5 的整數；對象可評分（非 `builtin:`、
不在黑名單、不在相似審查中、未退役）；評分者具評分資格（第 4 節 `isRatingEligible`）；時序守門——事件的 (時戳, 事件鍵) 嚴格大於
該評分者現有紀錄。通過後：有舊票時先扣舊票，再以 `getEffectiveScore(rater, reputation, event.timestamp)` 的權重加入新票，記下
`ratedAt` 與 `eventKey`，移除該評分者的撤回紀錄，重算 `computedRatingX100`，`lastUpdatedAt` 取現值與事件時戳的較大者，再做里程碑
判定（第 7 節）。

**`ugc-rate-revoke`**：`rater` 必須等於 `peerId`。評分者在此節點已有紀錄（現票或撤回紀錄）時，只受時序守門約束，對象是否可評分都
照常套用；兩種紀錄都沒有時，評分者必須具評分資格且對象可評分才記錄（撤回紀錄數因此不超過該節點的 `uniqueUsers`）。通過時序守門後：
有現票就扣除，留下撤回紀錄（`revokedAt` 為事件時戳、`eventKey`），重算評分，`lastUpdatedAt` 取較大者，再做里程碑判定（撤低分票可
令評分升越 4.5）。撤回紀錄使較舊的評分事件之後才套用時不會恢復票。

**〔UGC-R-006〕** **評分與撤回的時序守門**：同一評分者對同一血緣節點的 `ugc-rate` 與 `ugc-rate-revoke`，只在事件的 (時戳, 事件鍵)
全序位置嚴格大於該評分者現有紀錄（現票或撤回紀錄）的位置時套用；位置相等或較小、或事件無法編碼而算不出事件鍵時為 no-op。套用後
留下的紀錄記下這個位置（現票的 `ratedAt` 與 `eventKey`、撤回紀錄的 `revokedAt` 與 `eventKey`），現票與撤回紀錄互斥。全序的定義見
第 2 節的時序與覆蓋；結果與套用順序無關只在下列成立範圍內成立。

**順序無關的成立範圍**：事件集合只含 `ugc-rate`／`ugc-rate-revoke`，而且整段序列中各 cid 的血緣節點對應、可評分狀態、評分者資格
與所有評分者的信譽都固定、沒有發出高評分里程碑時，以任意順序套用得到相同的 canonical 狀態。兩類結果隨順序而異：(1) 高評分里程碑是
過程中一度達標就發出的一次性獎勵，它經作者信譽改變作者之後所投評分的權重；(2) 依狀態判定的 no-op（資格、可評分）取決於評分或撤回
與改變這些狀態的其他事件的相對順序。

**檢查點序列化**：現票條目恰含 `eventKey`、`ratedAt`、`score`、`useMatchId`、`weightX100` 五個欄位，撤回紀錄條目恰含 `eventKey`、
`revokedAt` 兩個欄位；多欄或缺欄、時戳不是非負安全整數、事件鍵不是 16 bytes 的小寫十六進位、`revocations` 欄缺漏，或同一評分者同時
出現在現票與撤回紀錄時，解碼失敗。

## 7. 高評分里程碑（reputation +20，per-CID）

**觸發 = 單一 UGC 達 `voteCount ≥ 10 且 ratingX100 ≥ 450`（rating ≥ 4.5）→ 該 UGC 作者 +20**，以 `creatorMilestones.awardedCids` 去重（每個 CID 只計一次）。

```typescript
// cause / at = 觸發跨越門檻的 UgcRateEvent / UgcRateRevokeEvent；cause＝合成 `${cid}@${at}`（純函數、不揹 log entry id）；appliedAt 綁事件、跨 peer history 一致——不得用 derive 當下時間
function deriveHighRatedReputation(stat, ugcRecords, currentMilestones, cause: EventId, at: Timestamp): ReputationDelta[] {  // 推導、非 ledger 事件
  if (stat.voteCount < 10) return [];                  // 樣本門檻防「找朋友互打 5 星」
  if (stat.computedRatingX100 < 450) return [];
  const author = ugcRecords.get(stat.cid)?.author;
  if (!author) return [];
  if (currentMilestones.get(author)?.awardedCids.has(stat.cid)) return [];   // 已計入過
  return [{ target: author, delta: 20, reason: 'high-rated-ugc', causeEventId: cause, appliedAt: at }];
}
```

- **樣本門檻 `voteCount ≥ 10`**：避免少量互評刷分。
- **不退回**：rating 之後掉到 < 4.5，已給的 +20 不撤回（事件溯源原則）。
- 對齊 [信譽系統.md §1/§2.2/§3.4](../信譽系統.md)（per-CID 高評分里程碑）。

## 8. 公開 API

```typescript
interface UgcRatingApi extends RatingApi {
  getRatingX100(cid: CID): number;                                  // 0-500，給 economy
  getRatingsX100(cids: ReadonlyArray<CID>): ReadonlyMap<CID, number>;
  getRatingDetail(cid: CID): Promise<RatingDetail>;
  submitRating(cid: CID, score: 1|2|3|4|5, useMatchId: string): Promise<Result<EventId>>;
  revokeRating(cid: CID): Promise<Result<void>>;               // 以 (我, cid) 定位現行投票撤回（§5）
  getMyRating(cid: CID): Promise<{ score: 1|2|3|4|5; ratedAt: Timestamp } | null>;
}

interface RatingDetail {
  cid: CID;  ratingX100: number;  voteCount: number;
  distribution: { [score in 1|2|3|4|5]: number };  isImplicit: boolean;
}
```

**稽核欄補位（介面層，不屬共識判定）**：介面送出評分而沒有指定 `useMatchId` 時，先從本機保留的最近比賽找一場填入，
再交給第 4 節的提交流程：

```typescript
// state＝呼叫當下的已折疊狀態；me＝評分者
const useMatchId =
  given ??
  [...state.match.recentMatches.values()]
    .filter((match) => match.ranking.includes(me) && collectAllUgcUsedInMatch(match, state.ugc.ugcRecords).has(cid))
    .sort((a, b) => b.finishedAt - a.finishedAt)[0]?.matchId;   // 取 finishedAt 最大的一場
if (useMatchId === undefined) return error('找不到可填入稽核欄的比賽');   // 不送出評分
return submitRating(cid, score, useMatchId);                    // 資格在這裡由 isRatingEligible 判定
```

- 掃場只為了填稽核欄，掃到的場不代表評分資格。這裡用的是呼叫當下的上傳紀錄，不是各場事件位置的前態，所以作品上傳前
  引用它的場次也會被掃到；那種場次不為該作品記使用量（[ledger-settlement.md](ledger-settlement.md) LEDGER-R-053），評分者若不在
  該作品使用量的 `uniqueUsers` 裡，`submitRating` 會以資格不符擋下。
- 評分資格只由第 4 節的 `isRatingEligible` 判定（讀使用量的 `uniqueUsers`）；fold 與收件驗證都不以 `useMatchId`
  判定評分是否成立：fold 只把它原樣存入投票紀錄，schema 只檢查它是 1 到 256 位元組的字串；填哪一場不影響評分
  是否成立。

## 9. UI 顯示規則

- 卡片顯示 `★4.6 (24)` 或 `★4.2 (隱式)`；公版資產不顯示星等。
- 樣本 `< 5` 時 UI 弱化星等（淺色 / 加標示）。詳見 [信譽系統.md §3.1](../信譽系統.md)。

## 10. 與其他模組接軌

| 模組 | 接軌 |
|---|---|
| `ledger/` | `UgcRateEvent` / `UgcRateRevokeEvent` 入 `LedgerEvent`；`DerivedState.ratings` 嵌套；`applyEvent` + 本檔第 6.1 節的 reducer（`buildUgcRatingAppliers`） |
| `economy/` | 透過 `getRatingX100(cid)` 取整數 rating → royalty 全整數運算（見 [算式表.md §14](../算式表.md)）|
| `reputation/` | 高評分里程碑 → 信譽 delta `reason:'high-rated-ugc'`（derive、無獨立事件）|
| `moderation/` | 黑名單作品拒收新評分；歷史評分不排除（評分是當下品味）|

## 11. 風險與緩解

| 風險 | 緩解 |
|---|---|
| 評分極稀少 | 隱式 fallback（整數查表）+ Bayesian 平均 |
| 多開刷高/低分 | 評分資格需在合格場用過該作品（fold 判定）+ reputation 權重 + Bayesian + milestone 樣本 `voteCount ≥ 10` |
| 早期樣本太少失真 | Bayesian + 隱式 fallback |
| 評分跨閾值反覆刷 +20 | `creatorMilestones.awardedCids` 記錄已計入 CID、永不退回 |
| 跨 peer 浮點誤差 | 全整數 × 100 量化 |
