---
type: impl
domain: ["信譽仲裁"]
summary: 檢舉／純仲裁（隨機抽選＋加權）／黑名單×經濟
authority: null
slug: null
---

# moderation（檢舉 / 仲裁 / 黑名單實作）

> **本檔角色**：檢舉 → 仲裁 → 黑名單的**實作層** —— 事件 schema、derived state、檢舉過期/撤回、**純仲裁觸發**（隨機抽合格仲裁者 → 加權投票 > 60% → 黑名單/扣信譽）、黑名單 × 經濟整合、fork 鏈黑名單、執行邊界、API。
> 流程設計見 [檢舉與仲裁.md](../流程/檢舉與仲裁.md)；信譽連動見 [信譽系統.md §5/§6/§8](../信譽系統.md)；DMCA 走獨立流程見 [dmca.md](dmca.md)。對應 `src/moderation/`。
> 事件基底 / `consensusNow` / 退役 derive 見 [ledger.md](ledger.md)。

## 1. 事件結構

**〔MOD-R-019〕** `report` 事件必須通過固定 schema 與 target kind 驗證，合法事件才可進入檢舉狀態：

```typescript
interface ReportEvent extends BaseEvent {
  // 資料系統 §3 事件目錄名
  type: "report";
  target: CID | PeerId; // 可檢舉 UGC（CID）或玩家（PeerId）
  targetKind: "cid" | "peer";
  reporter: PeerId;
  reason: ReportReason;
  details?: string; // 自由說明，限 500 字
  evidence?: string[]; // screenshots / log fragment 引用
}

interface ReportRevokeEvent extends BaseEvent {
  type: "report-revoke";
  reportEventId: EventId; // 要撤回的案件 id，等於現行案錄的 reportEventId
  reporter: PeerId; // 等於 peerId
  target: CID | PeerId; // fold 以 (reporter, target) 定位案錄
}

interface ArbitrationVoteEvent extends BaseEvent {
  type: "arbitration-vote";
  reportEventId: EventId;
  drawId: string; // 該輪的抽籤識別值（§5.2 〔MOD-R-061〕），64 字元小寫十六進位，受投票者簽章涵蓋
  arbiter: PeerId; // 等於 peerId
  vote: "pass" | "reject" | "abstain";
}

interface ArbitrationResultEvent extends BaseEvent {
  type: "arbitration-result";
  reportEventId: EventId; // 檢舉案＝`${reporter}@${reportedAt}#${target}`；上傳期案＝`upload:${cid}`
  drawId: string; // 等於結案紀錄的抽籤識別值
  result: "pass" | "reject" | "no-quorum"; // no-quorum = 流局（§5.3）
  passRatioX100: number; // 加權通過比例 × 100，0–100 的整數
}

// 黑名單（資料系統 §3）：CID 走 BlacklistEvent；玩家全域黑名單＝純 derive 三振（§5.5，無獨立事件）
interface BlacklistEvent extends BaseEvent {
  type: "blacklist-cid";
  cid: CID;
  triggeredBy: EventId; // 判定成立的案件 id
  triggeredAt: Timestamp;
}

type ReportReason =
  | "copyright-violation" // 違反版權（含剽竊）；作弊非檢舉類型（自動反作弊處理，信譽系統 §5.1）
  | "griefing" // 騷擾（限對話，證據 = SignedPayload<ChatMessage>）
  | "inappropriate-content" // 內容不當（對 UGC）
  | "other";
```

檢舉類型 → 罰則對照見 [檢舉與仲裁.md §2](../流程/檢舉與仲裁.md)（違反版權含剽竊 -100 / 騷擾 -20 / 內容不當 -20 / 其他 -20 借標籤）。

## 2. Derived State

```typescript
interface ModerationDerivedState {
  blacklist: ReadonlySet<CID>; // CID 黑名單
  peerBlacklist: ReadonlySet<PeerId>; // 玩家黑名單（純 derive 三振，§5.5）
  pendingReports: ReadonlyMap<CID | PeerId, ReportInfo[]>; // 仲裁中 / 未結案
  reportsByReporter: ReadonlyMap<PeerId, ReadonlyMap<CID | PeerId, ReportInfo>>;
  reportAccuracy: ReadonlyMap<PeerId, { reports: number; successful: number }>;
  arbitrationResults: ReadonlyMap<EventId, ArbitrationResultRecord>; // 已生效的結果摘要，鍵為案件 id（fold 冪等鍵）
  arbitrationCases: ReadonlyMap<EventId, ArbitrationCaseRecord>; // 仲裁輪次表：待結案案件的階段，鍵為案件 id（〔MOD-R-059〕）
  convictionsByOffender: ReadonlyMap<PeerId, number>; // 規則索引：責任人定罪數（三振 §5.5 依據；結果套用時累加）
  uploadPendingConvictions: ReadonlyMap<PeerId, Timestamp[]>; // 規則索引：上傳期案判抄時間戳（安全港 30 天窗 anti-piracy.md §5.1；寫入時修剪）
}

interface ArbitrationResultRecord {
  // 結果摘要（caseKind + target = 上傳期案同 cid 去重依據）
  result: "pass" | "reject" | "no-quorum";
  passRatioX100: number;
  caseKind: "report" | "upload-pending";
  target: CID | PeerId;
}

type ArbitrationDrawId = string; // 64 字元小寫十六進位（〔MOD-R-061〕）

interface ArbitrationVoteRecord {
  vote: "pass" | "reject" | "abstain";
  votedAt: Timestamp; // 投票事件時戳
  eventKey: string; // 投票事件的 fold 事件鍵；與 votedAt 構成全序位置
}

type ArbitrationCaseRecord =
  | { phase: "awaiting-draw"; openedAt: Timestamp } // 第一個涵蓋該案的檢查點時戳
  | {
      phase: "voting";
      openedAt: Timestamp;
      round: number; // 由 0 起算，上限 ARBITRATION_REDRAW_MAX
      drawId: ArbitrationDrawId;
      drawnAt: Timestamp; // 本輪抽籤檢查點時戳
      panel: ReadonlyMap<PeerId, number>; // 面板成員 → 抽籤時的 weightX100
      votes: ReadonlyMap<PeerId, ArbitrationVoteRecord>; // 鍵屬於 panel，每人一張
      excluded: ReadonlySet<PeerId>; // 本輪之前各輪的缺席者
    }
  | {
      phase: "concluded";
      drawId: ArbitrationDrawId; // 結案那一輪；第一輪合格池不足時為該次抽籤的識別值
      concludedAt: Timestamp; // 結案檢查點時戳
      result: "pass" | "reject" | "no-quorum";
      passRatioX100: number;
    };

interface ReportInfo {
  reportEventId: EventId;
  reporter: PeerId;
  targetKind: "cid" | "peer";
  reason: ReportReason;
  details?: string;
  reportedAt: Timestamp;
  revoked: boolean;
  revokedAt?: Timestamp;
  outcome?: "pass" | "reject" | "no-quorum"; // 仲裁結果（no-quorum = 流局：重抽後仍票不足、重抽輪合格池不足，或第一輪抽籤點合格池不足）
}
```

**〔MOD-R-059〕** **仲裁輪次表**：`arbitrationCases` 以案件 id 為鍵，保存待結案案件的階段。`awaiting-draw` 記下第一個涵蓋該案的檢查點時戳；`voting` 記下本輪的抽籤識別值、抽籤時戳、面板成員與其整數權重、各成員的票，以及先前各輪的缺席者；`concluded` 記下抽籤識別值、結案時戳、結果與通過比例。紀錄由檢查點成形步驟登記與推進（〔MOD-R-060〕），撤回或結果生效時移除。

狀態解碼時，每筆紀錄符合下列全部條件，任一不符即整份狀態解碼失敗：

- 欄位集合恰為其階段的欄位；時戳為非負安全整數；抽籤識別值為 64 字元小寫十六進位。
- `voting` 的 `round` 在 0 到 `ARBITRATION_REDRAW_MAX` 之間；面板恰 7 人，權重在 `ARBITRATION_WEIGHT_X100_TABLE` 首項與末項之間；票的鍵都屬於面板，每張票恰含票值、時戳與 16 bytes 小寫十六進位的事件鍵；缺席者依字串升冪、不重複、與面板沒有交集，人數不超過 `round` × 7（第一輪為空）；`drawnAt` 不早於 `openedAt` 加 `ARBITRATION_DRAW_DELAY_HOURS` 再加 `round` 個 `ARBITRATION_VOTE_WINDOW_HOURS`。
- `concluded` 的結果為三個字串值之一，通過比例為 0 到 100 的整數；結果為 `pass` 時不低於 `ARBITRATION_PASS_THRESHOLD_PCT`，為 `reject` 時不高於它（比例向下取整，恰等於門檻值時兩種結果都可能）。

## 3. pendingReports 自動過期（純 derive）

**〔MOD-R-020〕** 未結案的 `report` 事件放在 `pendingReports`，**滿 90 天仍未結案 → derive 時自動視為過期**（不再列入、不再可觸發新仲裁）。

P2P 不可用 `Date.now()`（每 peer 機器時間不同 → derive 不一致 → 簽章驗證炸裂），改用 `consensusNow(events)`（ledger 內最新事件 timestamp，見 [ledger.md](ledger.md)）。

```typescript
const REPORT_EXPIRE_MS = 90 * 24 * 3600 * 1000;
const isReportExpired = (r: ReportInfo, now: Timestamp) =>
  now - r.reportedAt >= REPORT_EXPIRE_MS;

function derivePendingReports(
  raw: ReadonlyMap<CID | PeerId, ReportInfo[]>,
  now: Timestamp,
): ReadonlyMap<CID | PeerId, ReportInfo[]> {
  const filtered = new Map<CID | PeerId, ReportInfo[]>();
  for (const [key, reports] of raw) {
    const alive = reports.filter((r) => !r.revoked && !isReportExpired(r, now));
    if (alive.length > 0) filtered.set(key, alive);
  }
  return filtered;
}
```

**過期不寫事件**（純 derive 規則）：P2P 無 timer、寫事件易漏；純 derive 任何 peer 重算結果一致、無共識成本。

## 4. 撤回（抽籤前）+ 重新檢舉

**〔MOD-R-021〕** 檢舉者可在該案第一次抽籤之前撤回。撤回資格由狀態判定：案件待結案（〔MOD-R-060〕），且 `arbitrationCases` 沒有該案的紀錄，或紀錄為 `awaiting-draw`。

**〔MOD-R-022〕** 撤回事件的 `reporter` 必須等於 `peerId`，`reportEventId` 必須等於現行案錄的案件 id。撤回窗只看輪次表的階段；事件時戳只用於判定案件是否滿 90 天（〔MOD-R-020〕）。

**〔MOD-R-023〕** 抽籤前的撤回不進準確率，並允許同對象重新檢舉；生效時案錄標記撤回並移除該案的輪次紀錄。案件進入 `voting` 或 `concluded` 之後，撤回不生效。

第一輪的抽籤點是時戳不早於 `openedAt + ARBITRATION_DRAW_DELAY_HOURS` 的第一個帳本檢查點；`openedAt` 是第一個涵蓋該檢舉的檢查點時戳。檢查點較晚成形時，可撤回的時間隨之延長。

`report-revoke` 的收件驗證與 fold 使用同一判定，依序為：`reporter` 不等於 `peerId` 時拒收（`revoke-identity-mismatch`）；案件 id 不是該檢舉者對該標的的案件寫法時拒收（`revoke-case-mismatch`）；本機狀態沒有案錄，或現行案錄的檢舉時戳早於案件 id 所記的時戳時延後重審（`revoke-report-not-synced`）；案件 id 所指的案件早於現行案錄（`revoke-case-mismatch`）、案件不在待結案集合（`case-closed`）或已抽籤（`revoke-window-closed`）時拒收。fold 只套用判定為接受的事件。

```typescript
const canRevoke = (record: ArbitrationCaseRecord | undefined) =>
  record === undefined || record.phase === "awaiting-draw";

// 撤回 / 流局 / 過期皆無懲罰、同對象可再檢舉；僅「仲裁中 / 已有 pass·reject 結果且未過期」不可重複告。
// now ＝ 檢舉事件的 timestamp（收件驗證與 fold 傳入同一個值）
function canReportAgain(
  reporter: PeerId,
  target: CID | PeerId,
  state: ModerationDerivedState,
  now: Timestamp,
): boolean {
  const prev = state.reportsByReporter.get(reporter)?.get(target);
  if (!prev) return true;
  if (now <= prev.reportedAt) return false; // 重新檢舉必須是既有案錄之後的新檢舉事件
  if (prev.revoked) return true; // 抽籤前撤回 → 可再（無懲罰）
  if (prev.outcome === "no-quorum") return true; // 流局 → 可再（沒人投票 ≠ 檢舉不實）
  if (isReportExpired(prev, now)) return true; // 社群未跟進過期 → 可再（無懲罰）
  return false; // 仲裁中 / 已有結果未過期
}
```

**重新檢舉的時戳條件**：同一檢舉者對同一對象已有案錄時，新的檢舉事件 `timestamp` 必須晚於該案錄的檢舉時戳，否則收件拒收、fold no-op。檢舉案的案件 id 由檢舉者、檢舉時戳與對象合成，這個條件讓每個案件 id 至多開案一次：已撤回或已結案的檢舉事件再次進入帳本不會改動案錄，撤回與結果維持有效；正常的重新檢舉是一筆新簽的事件、帶新的 `timestamp`，不受影響。不同檢舉者之間不比較時戳。

**〔MOD-R-024〕** 已終局下架、退役、進入安全港或不存在的 CID 不得再次成為有效檢舉目標。

**〔MOD-R-025〕** 同一對象已有進行中或未過期終局案件時，必須序列化並拒絕重複檢舉。

**〔MOD-R-026〕** 檢舉者超過 rolling 窗口額度時必須拒絕新案。

**〔MOD-R-027〕** 檢舉理由與 target kind 的非法組合必須在表單服務層拒絕。

**表單層擋點**（`canReportAgain` 之外的四道前置檢查，`reportTarget` 拒收）：

```typescript
function canFileReport(
  reporter: PeerId,
  target: CID | PeerId,
  targetKind: "cid" | "peer",
  reason: ReportReason,
  state: ModerationDerivedState,
  now: Timestamp,
): { ok: boolean; reason?: string } {
  // ① 對象終局：CID 已在仲裁黑名單 → 已下架、再告無意義（provider DMCA 案件不進此 gate——與鏈上檢舉平行，信譽系統 §7）；
  //    玩家已在全域黑名單 → 已永 ban、再告白燒 7 席（其名下 CID 仍可逐一檢舉下架，不受此擋點影響）
  if (targetKind === "cid" && state.blacklist.has(target as CID))
    return { ok: false, reason: "該 UGC 已下架" };
  if (targetKind === "peer" && state.peerBlacklist.has(target as PeerId))
    return { ok: false, reason: "該玩家已在全域黑名單" };
  // ② 同對象序列化：已有開放案（未撤回 / 未過期 / 尚無 outcome）→ 拒——防同一事件 k 案 pile-on（k× 扣分 + k 記三振）
  if (
    (state.pendingReports.get(target) ?? []).some(
      (r) => !r.revoked && !r.outcome && !isReportExpired(r, now),
    )
  )
    return { ok: false, reason: "該對象已有審理中檢舉" };
  if (targetKind === "cid" && state.ugc.similarityPending.has(target as CID))
    return { ok: false, reason: "該作品相似度審查中（上傳期案，§5.7）" };
  // ③ 檢舉者額度：同時開放案 ≥ REPORT_OPEN_MAX_PER_REPORTER（3，個人上限）→ 拒——防仲裁注意力洪水（每案燒 7 席）
  if (countOpenReportsOf(reporter, state, now) >= REPORT_OPEN_MAX_PER_REPORTER)
    return { ok: false, reason: "同時檢舉數已達上限，請待現有案件結案" };
  // ④ reason × targetKind 合法組合：版權 → cid / 騷擾 → peer / 內容不當 → cid / 其他 → 皆可；且 cid 需存在（ugcRecords 可解析作者）
  if (!isValidReasonTarget(reason, targetKind))
    return { ok: false, reason: "檢舉類型與對象不符" };
  return canReportAgain(reporter, target, state, now)
    ? { ok: true }
    : { ok: false, reason: "你對該對象已有檢舉紀錄（審理中或已有結果）" };
}
// 合法組合：copyright-violation → cid｜griefing → peer｜inappropriate-content → cid｜other → cid + peer
```

擋點皆純 derive 可判（任何 peer 收到 `ReportEvent` 時同規則驗證、不符拒收）。② 的代價是同一對象的檢舉序列化：一件檢舉審理中時，同一對象的後續檢舉要等它結案；每件審理期有上限，濫用由惡意檢舉判定與信譽成本約束，playtest 觀察。

## 5. 純仲裁觸發（黑名單 / 信譽懲罰唯一路徑）

> **設計決定**：所有檢舉一律走仲裁，**沒有「加權檢舉數 ≥ N 直接黑名單」的快速路徑**。理由：直接門檻有「N 人串謀直接下架」風險；隨機抽合格仲裁者投票較抗串謀。

### 5.1 合格仲裁者

四條門檻（信譽 ≥ 200 / 比賽 ≥ 10 / 註冊 ≥ 30 天 / 非全域黑名單）權威見 [信譽系統.md §8.1](../信譽系統.md)。四條門檻與共賽過濾一律以該輪抽籤檢查點成形時的狀態與時戳計算；重抽輪以重抽檢查點計算。

兩造不入合格池：檢舉案為檢舉者與責任人（作品案為作者，玩家案為本人）；上傳期案為上傳者，以及 `similarityPending` 所記宣告清單中各作品的作者（查無上傳紀錄的作品略過）。

```typescript
// state / at 為抽籤檢查點成形時的狀態與時戳（§5.2）；parties 為該案兩造
function isQualifiedArbiter(
  peer: PeerId,
  parties: ReadonlySet<PeerId>,
  state: DerivedState,
  at: Timestamp,
): boolean {
  if (parties.has(peer)) return false; // 兩造本人不入面板
  if (state.moderation.peerBlacklist.has(peer)) return false; // 全域黑名單者不入池
  if (getEffectiveScore(peer, state.reputation, at) < 200) return false; // 保護後分數（reputation.md §4 讀點契約）
  if ((state.reputation.matchCount.get(peer) ?? 0) < 10) return false; // 比賽場數
  const registeredAt = state.reputation.registeredAt.get(peer); // 定義見 ledger.md §6
  if (registeredAt === undefined || at - registeredAt < 30 * 86400 * 1000) return false; // 帳號年資
  for (const party of parties)
    if (hadRecentSharedMatch(peer, party, at)) return false; // 前 24 小時內（含恰 24 小時）與兩造同場
  return true;
}
```

### 5.2 隨機抽選（跨 peer deterministic）

**〔MOD-R-060〕** **成形步驟推進輪次**：檢查點狀態成形時（[ledger-checkpoint.md §3](ledger-checkpoint.md) 〔LEDGER-R-126〕），以本體的 `timestamp`、`previous_checkpoint_cid`、`log_head_cids` 推進全部待結案案件，每案在一個檢查點至多轉移一次：

1. 不屬於待結案案件的紀錄移除；待結案案件沒有紀錄時登記為 `awaiting-draw`，`openedAt` 為本體時戳。
2. `awaiting-draw` 滿 `ARBITRATION_DRAW_DELAY_HOURS`（24）時抽選第一輪面板；合格池少於 7 人時結案為 `no-quorum`，比例為 0，抽籤識別值取這次抽籤。
3. `voting` 滿 `ARBITRATION_VOTE_WINDOW_HOURS`（72）時計票（[§5.3](#53-加權計票)）：結案，或排除各輪缺席者後抽選下一輪。
4. `concluded` 維持原紀錄。

待結案的檢舉案是未撤回、沒有結果、以本體時戳計未滿 90 天的案錄；待結案的上傳期案是相似審查中、有上傳紀錄而沒有上傳期結果的作品，沒有期限。所有案件以同一份輸入狀態計算，結果與案件的處理順序無關。

**〔MOD-R-061〕** **抽籤識別值** `drawId` 為 `{ domain: "open4wd-arbitration-draw-v1", heads, previous, timestamp }` 的 canonical dag-cbor 位元組之 SHA-256，以 64 字元小寫十六進位表示。`heads`、`previous`、`timestamp` 依序取本體的 `log_head_cids`（依本體順序）、`previous_checkpoint_cid`（可為 null）、`timestamp`。

**〔MOD-R-028〕** 合格池成員依 `{ domain: "open4wd-arbitration-rank-v1", caseKind, drawId, peer, round, target }` 的 canonical dag-cbor 位元組之 SHA-256 小寫十六進位字串升冪排列，取前 7 人為面板（`ARBITRATION_PANEL_SIZE`，[protocol.md §5](../程式參數/protocol.md#5-protocolledger鏈與多簽)，protocol 常數、非治理 config）。`caseKind` 為 `report` 或 `upload-pending`，`round` 由 0 起算。

**〔MOD-R-029〕** 仲裁資格與投票 weight 取該輪抽籤檢查點成形時的狀態。面板成員與其 `weightX100` 記入輪次表，投票期間的信譽變動不影響本案。

第一輪合格池少於 7 人而流局的案件，結果生效後同一對象可再檢舉。

### 5.3 加權計票

**〔MOD-R-030〕** **票的收受**：`arbitration-vote` 在下列條件全部成立時記入輪次表：

1. `arbiter` 等於 `peerId`。
2. 案件待結案，階段為 `voting`，且 `drawId` 等於紀錄的 `drawId`。
3. `arbiter` 屬於該輪面板。
4. 該成員沒有已記入的票，或這張票的 (事件時戳, 事件鍵) 全序位置大於已記入的票。全序先比時戳，時戳相同時比事件鍵（〔LEDGER-R-124〕 的 16 bytes 去重鍵，等長小寫十六進位）。

投票期滿之前可以改票。面板成員有已記入的票（含棄權）即為出席，其餘為缺席。每一輪的 `drawId` 不同，票只計入它所帶的那一次抽籤；抽籤檢查點因衝突隔離而由另一個檢查點取代時，`drawId` 隨本體的三個欄位改變，面板成員以新的 `drawId` 投票。

**〔MOD-R-031〕** 案件兩造不屬於面板，其票不記入。

**〔MOD-R-032〕** `arbitration-vote` 的收件驗證與 fold 使用同一判定，依序為：票值不是三個值之一（`malformed-vote`）、`drawId` 不是 64 字元小寫十六進位（`malformed-vote-round`）、`arbiter` 不等於 `peerId`（`vote-identity-mismatch`）時拒收；本機狀態中案件不在待結案集合、階段不是 `voting`，或 `drawId` 不等於紀錄時延後重審（`vote-round-not-synced`）；投票者不屬於面板時拒收（`not-panel-member`）。fold 只套用判定為接受的票。

```typescript
// 全整數計算。weightX100 為輪次表所記的面板權重，抽籤時取自 ARBITRATION_WEIGHT_X100_TABLE（算式表 §17）
function tallyArbitration(
  panel: ReadonlyMap<PeerId, number>,
  votes: ReadonlyMap<PeerId, ArbitrationVoteRecord>,
): { result: "pass" | "reject"; passRatioX100: number; validVotes: number } {
  let passW = 0,
    denomW = 0,
    validVotes = 0;
  for (const [arbiter, { vote }] of votes) {
    if (vote === "abstain") continue; // 棄權不計入有效票與分母
    const w = panel.get(arbiter)!;
    validVotes++;
    denomW += w;
    if (vote === "pass") passW += w;
  }
  const pass = passW * 100 > denomW * ARBITRATION_PASS_THRESHOLD_PCT; // current 60；整數交叉相乘、無除法捨入
  const passRatioX100 = denomW > 0 ? Math.floor((passW * 100) / denomW) : 0; // 整數除法；沒有有效票時為 0
  return { result: pass ? "pass" : "reject", passRatioX100, validVotes };
}
```

**〔MOD-R-033〕** **投票期滿**是時戳不早於 `drawnAt + ARBITRATION_VOTE_WINDOW_HOURS`（72，待 playtest 校準）的第一個帳本檢查點；該檢查點同時是重抽輪的抽籤點，重抽輪的投票期由它起算。

**〔MOD-R-034〕** Quorum 固定為 4 張有效票；pass 與 reject 計入，棄權不計。

**〔MOD-R-035〕** 達 quorum 時以輪次表的整數權重計票，pass 權重嚴格大於有效票總權重的 60% 時結案為 `pass`，其餘為 `reject`。

期滿有效票少於 4 張時，排除先前各輪與本輪的缺席者後抽選下一輪，至多重抽 `ARBITRATION_REDRAW_MAX`（1）次。重抽次數已滿，或排除缺席者後的合格池少於 7 人時，結案為 `no-quorum`（流局）：抽籤識別值取剛期滿的那一輪，比例以該輪的有效票計算。流局不是 reject，不進準確率，同對象可再檢舉。

結案紀錄由結果事件生效（[§5.6](#56-結果事件寫入與驗證permissionless--全網驗算)），流局同樣寫入 `result: 'no-quorum'` 的結果事件：`outcome` 與 `similarity-pending` 的解除會影響重新檢舉與經濟結算，**經濟共識值的變化由事件觸發**。加權因合格門檻（信譽 ≥ 200 → weight ∈ [2.32, 3.00]）面板內差距 ≤ 1.29×，近似人頭（見 [檢舉與仲裁.md §5/§6.3](../流程/檢舉與仲裁.md)）。

### 5.4 結果套用

**〔MOD-R-036〕** 罰則**依檢舉類型、不依 target 種類**（數值權威 [信譽系統.md §2.3](../信譽系統.md)；derive 函式見 [reputation.md §5.4](reputation.md)）：

```typescript
// arbitration-result = 'pass'：
//   target=cid → BlacklistEvent（下架）＋作者信譽扣分（違反版權含剽竊 −100 / 內容不當·其他 −20 = ugc-blacklisted）
//   target=peer → 信譽扣分（騷擾·其他 −20 = griefing；違反版權含剽竊 −100）
//   檢舉者信譽 +10（reason report-success、derive）
//   reportAccuracy[reporter].{reports, successful} += 1
// arbitration-result = 'reject'：
//   無懲罰；reportAccuracy[reporter].reports += 1（未成功）→ 餵 checkMaliciousReporter（見 reputation.md §5.3）
// arbitration-result = 'no-quorum'（流局）/ 抽籤前撤回：
//   零 delta、不進 reportAccuracy（沒人投票 / 主動收回 ≠ 檢舉不實）；流局只落 outcome
//   （解除同對象序列化擋點）、上傳期案 = 解除 similarity-pending（不計安全港）
```

黑名單觸發後注入 peer-discovery PeerScore；gossip／publish／graylist 三個原生門檻只讀 [network.md §10](../程式參數/network.md#10-networkpeer-discovery節點發現) 的具名常數，注入實作見 [peer-discovery.md](peer-discovery.md)。

### 5.5 玩家全域黑名單（純 derive 三振，無獨立事件）

**〔MOD-R-037〕** 同一責任人累積三次仲裁定罪後，必須由 fold 決定性推導為永久全域玩家黑名單：

```typescript
// 同一 peer 作為「責任人」（被檢舉玩家本人、或被定罪 UGC 的作者）的仲裁定罪（result='pass'）
// 累積 ≥ GLOBAL_PEER_BLACKLIST_STRIKES（3，protocol.md §5）→ peerBlacklist（純推導、任何 peer 重算一致；永久，新 PeerId 不繼承資產）
function deriveGlobalPeerBlacklist(
  convictionsByOffender: ReadonlyMap<PeerId, number>,
): ReadonlySet<PeerId> {
  return new Set(
    [...convictionsByOffender]
      .filter(([, n]) => n >= GLOBAL_PEER_BLACKLIST_STRIKES)
      .map(([p]) => p),
  );
}
```

玩家全域黑名單是純 derive，沒有獨立 `ModerationActionEvent`，因此也不需要為衍生結果指定簽署者。DMCA Repeat Infringer **不進三振**（provider 案件不在帳本、不可 derive），由各 pinning provider 對自己的供應出口拒服務承接（[dmca.md §5](dmca.md)）。

### 5.6 結果事件寫入與驗證（permissionless + 全網驗算）

**〔MOD-R-038〕** `ArbitrationResultEvent` 與 `BlacklistEvent` 可由任一 peer 寫入，寫入者不必是面板成員；效力由狀態中的結案紀錄與結果紀錄判定。

結案內容由檢查點成形步驟寫入狀態（〔MOD-R-060〕），隨檢查點經治理門檻簽署，任何完整節點都能重算；結果事件使它生效。兩種事件都是單簽。

**仲裁推進器（`src/moderation/advancer.ts`）**：每個線上且身分已解鎖的 client 在帳本完成啟動時的同步後開始推進，之後每 5 分鐘、以及收到 `arbitration-result` 時各推進一次。同步完成指同步比對確認本機不落後，而且檢查點之後條目的拉取閒置一次（至多等 30 秒）；同步比對還沒有結論時持續等待，連線沒有設同步監看時立即開始。推進只讀目前狀態與本機的准入事件日誌，不讀 log；逐筆寫入，每寫一筆之前重讀兩者，其他 client 已寫入的案件與作品因此略過。

- 案件階段為 `concluded` 時，依紀錄寫入結果事件。
- `arbitrationResults` 中結果為 `pass`、標的為作品且尚未下架時，寫入 `BlacklistEvent`，`triggeredBy` 為該案的案件 id。
- 本機寫過同一案件的結果、或同一作品的下架，而該筆還在准入事件日誌中等待結果時，這次略過。該筆永久失敗，或已套用而沒有生效時，條件成立的下一次掃描以當時的時戳寫入。
- 多個 client 各自寫入時以第一筆有效事件為準，其餘不生效。

結果事件的條件：

1. **〔MOD-R-039〕** `reportEventId` 指向待結案案件，且該案階段為 `concluded`。檢舉案的案件 id 逐字等於案錄上的 `reporter@reportedAt#target`。
2. **〔MOD-R-040〕** 結果事件的 `timestamp` 為寫入時間。信譽變動、惡意檢舉冷卻與安全港計數的時點取結案紀錄的 `concludedAt`。
3. **〔MOD-R-041〕** 結果事件的 `drawId`、`result`、`passRatioX100` 逐項等於結案紀錄。
4. **〔MOD-R-043〕** 同一案件以 canonical fold 順序的第一筆有效結果為準；生效時移除該案的輪次紀錄。

**〔MOD-R-046〕** 結果事件的收件驗證與 fold 使用同一判定，依序為：案件已有結果時拒收（`duplicate-result`）；本機狀態中案件不在待結案集合，或階段不是 `concluded` 時延後重審（`result-conclusion-not-synced`）；三個結案欄位任一與紀錄不符時拒收（`conclusion-mismatch`）。案件種類、標的、檢舉者與理由由狀態取得。fold 只套用判定為接受的事件。

檢舉案是否滿 90 天（〔MOD-R-020〕）以狀態時鐘與事件時戳取大者計，投票、撤回與結果三種事件相同；從結案到滿 90 天之間沒有寫入結果的檢舉案以過期結束。上傳期案沒有期限，結案後任何時間寫入結果都生效。單簽事件另受共通的事件年齡下限約束（〔LEDGER-R-124〕），推進器再次寫入時使用新的時戳。

**〔MOD-R-044〕** `BlacklistEvent` 的 `triggeredBy` 是案件 id：該案的結果必須為 `pass`，且標的等於 `cid`；同一 `cid` 以第一筆有效事件為準。收件驗證與 fold 使用同一判定：作品已下架（`already-blacklisted`），或該案結果不是 `pass`、標的不是這個 `cid`（`blacklist-cause-mismatch`）時拒收；本機狀態沒有該案的結果時延後重審（`blacklist-result-not-synced`）。

### 5.7 上傳期仲裁案（similarity-pending）

灰區上傳（70–90% 相似宣告；含對「仲裁判抄下架品」的 ≥90 降級命中，[anti-piracy.md §5.1](anti-piracy.md) 分層）走同一套仲裁機器，差異僅案錨與後果：

- **〔MOD-R-047〕** **案錨 = 含 `similarityMatches` 宣告的 `UgcUploadEvent`**（**在鏈上**；無 `ReportEvent`、無檢舉者、無 reporter delta）。fold 把作品 CID 與事件簽署的宣告清單記入 `similarityPending`，清單保留事件中的順序。抽籤、投票、結案與結果驗證依 [§5.1](#51-合格仲裁者)–[§5.6](#56-結果事件寫入與驗證permissionless--全網驗算)，案件 id 為 `upload:<cid>`。
- **兩造** = 上傳者 ＋ 宣告清單中各作品的作者（抽籤時由狀態解析，[§5.1](#51-合格仲裁者)）。
- **〔MOD-R-048〕** **結果**：`pass`（判抄）→ pending CID 寫 `BlacklistEvent` 下架、**不扣信譽**（灰區撞衫可能），並累積該上傳者的**安全港次數閘**（rolling 30 天內判抄 ≥ 3 次時 pending 通道暫停，窗內少於 3 次時恢復，[anti-piracy.md §5.1](anti-piracy.md)）；`reject`（判非抄）或**流局**（no-quorum）→ 解除 `similarity-pending`、經濟開始。**皆不進任何人準確率統計**。
- pending 語意與經濟隔離見 [anti-piracy.md §5.1](anti-piracy.md)。

**≥90 拒收無獨立申訴案型**——案錨必須在鏈上（被拒上傳不在 ledger，fold 解析不到上傳者與宣告）。**正主救濟路徑 = 組合既有機器**：① 標準檢舉命中對象（違反版權 → 仲裁下架 `BlacklistEvent`＋ 盜版者 −100）→ ② 再上傳——對「仲裁判抄下架品」的 ≥90 命中依 [anti-piracy.md §5.1](anti-piracy.md) 分層**降級 pending**（不硬擋）→ 走本節上傳期案（判非抄 / 流局 → 經濟開始）。外形指紋相同的命中適用同一分層；命中作品的外形原始作品已判抄時，該作品也視為判抄作品，正主只需讓外形原始作品下架，不必逐件檢舉外形指紋相同的衍生作品。正主可直接上傳自己的原檔：作品 CID 由作者與內容決定，正主的作品 CID 與已下架作品的 CID 不同，黑名單只作用於被判定的作品。Provider DMCA 案件不加入 similarity 比對對象或 client 全域 gate；其爭議只在同一 provider 的反通知流程處理（[dmca.md](dmca.md)）。

## 6. 黑名單與經濟整合（擋未來、不回收歷史）

| 行為                           | 規則                                                                |
| ------------------------------ | ------------------------------------------------------------------- |
| **〔MOD-R-049〕** 既有玩家餘額 | **不變動**（過去鑄幣保留）                                          |
| 過去鑄幣事件                   | **不撤銷**（事件溯源不可篡改）                                      |
| 未來該 UGC 觸發的鑄幣          | **擋下**（computeMatchSettlement 過濾黑名單 → 不產生 RoyaltyShare） |
| 該 UGC 後續被使用              | **擋下**（`formal-race` context 拒收）                              |

不回收歷史鑄幣的理由：事件溯源不可篡改 + 既得權益保護 + 避免「幣永遠可能被回收」的長期不確定性 + 黑名單本身（下架 + 依檢舉類型 −20／−100；上傳期案 0）已是強懲罰。

economy 結算過濾點（見 [economy.md](economy.md) `computeMatchSettlement`）：

```typescript
// collectAllUgcUsedInMatch 已濾 builtin:* / local:*，且只收已有上傳紀錄的 CID（見 ledger-settlement.md）
const ugcsUsed = Array.from(
  collectAllUgcUsedInMatch(match, state.ugc.ugcRecords),
).filter(
  (cid) => !state.moderation.blacklist.has(cid),
); // 再濾黑名單 → 不再 mint 創作回饋金
```

## 7. Fork 鏈中的黑名單作品（不向下傳染）

A → B（parent=A、外形不同），B 上鏈之後 A 進黑名單：

| 場景                                    | 規則                                                                                |
| --------------------------------------- | ----------------------------------------------------------------------------------- |
| **〔MOD-R-050〕** A 黑名單後 B 被使用   | B 的 royalty 照上傳時的血緣紀錄拆分（A 作者 15%，其餘歸 B 作者）                    |
| A 黑名單後由 B 衍生 C                   | C 的血緣紀錄保留 A 層並標示不收款，A 層的份額歸 C 作者（[版權.md §3.4](../版權.md)） |
| A 黑名單後 B 被檢舉成立                 | B 也進黑名單，B 的未來 royalty 才停                                                 |
| 黑名單向下傳染？                        | **不傳染**（見 [版權.md §3.4](../版權.md)）                                         |

已上鏈的 B 照分 A 作者 15% 是刻意設計：單一作品黑名單不應抹消衍生鏈歷史貢獻；多作品連續定罪由信譽扣分累積壓力 + **三振硬停**（定罪 ≥ 3 → 全域玩家黑名單，[§5.5](#55-玩家全域黑名單純-derive-三振無獨立事件)）。

## 8. 執行邊界檢查（黑名單 vs 退役）

**〔MOD-R-051〕** `canUseUgc` 必須分別以 `blacklisted` 或 `retired` 原因拒絕不可用內容，且不承載 UI 文案：

```typescript
// 實作形（src/moderation/use-gate.ts）：canUseUgc(cid, context, state: DerivedState, now)
// —— 退役＝deriveRetireStatus 完整 derive（含自動退役、epoch 化 config；now＝共識可決值）；
// 回 { allowed, cause: 'blacklisted'|'retired'|null }。Provider DMCA 案件不進 client use-gate。
// ＝零文案（顯示字串歸 UI i18n `ugcUse.<cause>.<context>`）。下方為語意矩陣草圖：
function canUseUgc(
  cid: CID,
  context: "new-assembly" | "existing-vehicle" | "formal-race" | "local-test",
  modState: ModerationDerivedState,
  ugcState: UgcDerivedState,
): { allowed: boolean; warning: string | null } {
  const blacklisted = modState.blacklist.has(cid);

  const retired = ugcState.ugcRecords.get(cid)?.retired ?? false; // 退役 derive 見 ledger.md P5
  if (!blacklisted && !retired) return { allowed: true, warning: null };

  if (blacklisted)
    switch (
      context // 黑名單優先（懲罰性）
    ) {
      case "new-assembly":
        return { allowed: false, warning: "此 UGC 已被黑名單，無法選用" };
      case "existing-vehicle":
        return {
          allowed: true,
          warning: "車輛含已下架 UGC（既有組裝不強制變更）",
        };
      case "formal-race":
        return {
          allowed: false,
          warning: "車輛含黑名單 UGC，無法參加正式比賽",
        };
      case "local-test":
        return { allowed: true, warning: "此 UGC 已下架，僅限本機測試" };
    }
  switch (
    context // 退役（非懲罰性、可續租）
  ) {
    case "new-assembly":
      return {
        allowed: false,
        warning: "此 UGC 已歸檔。可由創作者或玩家「續租」激活",
      };
    case "existing-vehicle":
      return { allowed: true, warning: "車輛含已歸檔 UGC（既有組裝可保留）" };
    case "formal-race":
      return {
        allowed: false,
        warning: "車輛含已歸檔 UGC，無法參加正式比賽（觸發續租可重新使用）",
      };
    case "local-test":
      return { allowed: true, warning: "此 UGC 已歸檔，僅限本機測試" };
  }
}
```

Provider DMCA 下架只停止該 provider 自己的 pin／gateway／cluster 供應，不改本矩陣，也不優先
清除玩家本機 cache；本機 bytes 依容量政策自然淘汰，詳見 [dmca.md §3](dmca.md) 與
[D-20260803-04](../decisions/D-20260803-04-Provider-scoped-DMCA與私有簽章收件匣.md)。

| 維度                   | 黑名單                             | 退役                                           |
| ---------------------- | ---------------------------------- | ---------------------------------------------- |
| 觸發                   | 社群檢舉 → 仲裁通過                | 自動 derive（無人用 / 低 rating / 創作者離開） |
| 性質                   | 懲罰性下架                         | 純儲存歸檔                                     |
| **〔MOD-R-052〕** 復活 | 不能（事件溯源）                   | 可（付續租費 → `UgcMaintenanceEvent`）         |
| 信譽連動               | 依檢舉類型 −20／−100；上傳期案為 0 | 不扣分                                         |
| UI                     | 「已下架」紅字                     | 「已歸檔」灰字 + 續租按鈕                      |

## 9. API

```typescript
interface ModerationApi {
  reportTarget(
    target: CID | PeerId,
    reason: ReportReason,
    details?: string,
    evidence?: readonly string[],
  ): Promise<Result<EventId>>; // 先過 canFileReport 四道擋點（§4）；騷擾證據 = 每則各自序列化的 SignedPayload<ChatMessage>（≤16、每則 ≤4096 UTF-8 bytes）
  revokeReport(reportEventId: EventId): Promise<Result<void>>;
  arbitrationInbox(): Promise<ArbitrationCaseView[]>; // 本人在面板內、投票中的案件（§10）
  castVote(
    caseId: string,
    drawId: ArbitrationDrawId, // 取自 ArbitrationCaseView
    vote: "pass" | "reject" | "abstain",
  ): Promise<Result<void>>; // 成功表示投票事件已寫入
  isBlacklisted(cid: CID): Promise<boolean>;
  isPeerBlacklisted(peerId: PeerId): Promise<boolean>;
  getMyReports(): Promise<ReportInfo[]>;
  getMyAccuracy(): Promise<{
    reports: number;
    successful: number;
    ratio: number;
  }>;
  // no-quorum 涵蓋重抽後仍票不足、重抽輪合格池不足與第一輪抽籤點合格池不足；皆已結案、可立即再檢舉。
  getReportStatus(target: CID | PeerId): Promise<{ pendingReports: number; arbitrationOpen: boolean; result?: 'pass'|'reject'|'no-quorum' }>;
  listBlacklist(
    cursor?: string,
    limit?: number,
  ): Promise<{ cids: CID[]; nextCursor?: string }>;
}
```

## 10. UI 整合

- 聊天面板允許玩家從同一 sender 選取至多 16 則已驗文字訊息，填寫至多 500 字補充說明後提出 `targetKind='peer'`、`reason='griefing'` 的檢舉。
- `fileReport` 必須把 `details` 與 `evidence` 原樣複製進 `ReportEvent`；fold 的 `ReportInfo` 也必須保留兩者，不能只保存 target／reason。
- 仲裁收件匣是 `/inbox` 的仲裁分頁（[inbox.md §9](inbox.md#9-仲裁分頁)）。投影 `ArbitrationCaseView` 包含案件 id、種類（`report`／`upload-pending`）、對象種類與對象、事由、`details`、證據、投票期限、`drawId` 與帳本記著的本人的票；上傳期相似審查的事由為 `copyright-violation`，另帶上傳者宣告的相似作品清單，沒有 `details` 與證據。
- 每筆 evidence 的投影為原字串、`valid`、`signer`、`messageId`、訊息內容 `content` 與送出時間 `sentAt`；驗證只依上鏈字串與 PeerId 公鑰離線完成。解得出聊天訊息而驗章無效時，投影保留訊息欄位並以 `valid: false` 標示；解不出時四個訊息欄位為 null。畫面逐筆標示驗章結果。

檢舉按鈕（原因下拉 + 500 字說明）、我的檢舉歷史（含準確率）、黑名單作品「已下架」顯示 —— 詳見 [檢舉與仲裁.md](../流程/檢舉與仲裁.md)。

## 11. 風險與緩解

| 風險                                | 緩解                                                                                                                                        |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| 惡意聯合檢舉                        | 純仲裁（隨機抽合格仲裁者）+ 反報復串過濾，取代易串謀的加權門檻                                                                              |
| 惡意檢舉者                          | `checkMaliciousReporter` 三條件（見 reputation.md [§5.3](reputation.md#53-惡意檢舉者判定三條件-and防誤殺applyeventarbitrationresultevent)） |
| 黑名單規模膨脹                      | OrbitDB 索引化查詢                                                                                                                          |
| 跨版本繞過黑名單                    | 主程式 hard-code 嚴格檢查；社群版本若繞過視為 fork                                                                                          |
| 撤回濫用（看風向重骰仲裁者）        | 撤回窗僅到抽籤前（撤回可再告、無懲罰）；抽籤後不可撤（[§4](#4-撤回抽籤前-重新檢舉)）                                                        |
| 檢舉洪水（仲裁注意力 DoS）          | `REPORT_OPEN_MAX_PER_REPORTER`（3，個人同時開放案上限）+ 同對象序列化（[§4](#4-撤回抽籤前-重新檢舉) 表單層擋點）                            |
| 群體 pile-on（同事件 k 案灌爆三振） | 同對象同時僅一開放案（[§4](#4-撤回抽籤前-重新檢舉) 擋點②）；CID / 玩家已黑名單不可再告                                                      |
| 票灌水（非面板 / 重複票攪局 tally） | 輪次表只記面板成員帶本輪 `drawId` 的票，每人一張，依 (事件時戳, 事件鍵) 全序取最大者（[§5.3](#53-加權計票)）                                |
