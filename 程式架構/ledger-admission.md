---
type: impl
domain: ["共識帳本"]
summary: ledger 事件 wire、簽章、永久 entry admission 與 anti-spam 邊界
authority: null
slug: null
---

# ledger admission

> 本檔是 ledger 事件 wire、簽章與永久 entry admission 的實作 authority；總入口見 [ledger.md](ledger.md)。

> **本檔角色**：ledger 的**實作層**細節 —— 事件結構、canonical 序列化、DerivedState 巢狀結構、partition 切分、帳本檢查點演算法、sync / fork resolution、derive utilities、LedgerApi。
> 設計與規則見 [資料系統.md](../資料系統.md)（事件清單 [§3](../資料系統.md#3-事件清單ledgerevent-union) 為權威命名、序列化原則 [§5](../資料系統.md#5-canonical-序列化)、partition [§9](../資料系統.md#9-partition-切分deterministic)、退役 [§13](../資料系統.md#13-ugc-退役)、API 介面 [§15](../資料系統.md#15-apiledgerapi)、不變式 [§18](../資料系統.md#18-不變式ci-強制)）；常數見 [protocol.md §5](../程式參數/protocol.md#5-protocolledger鏈與多簽)。對應 `src/ledger/`。
> **注意**：本檔「Checkpoint / 檢查點」一律指**帳本檢查點**（≠ [資料系統.md §6](../資料系統.md) 的回合共識錨）。
> **事件命名以 [資料系統.md §3](../資料系統.md) 為準**；本檔只列 ledger 與跨模組入口必須共用的 current wire 結構，不另複製完整事件 union。

**〔LEDGER-R-022〕** **部署身分**：`open4wd-ledger` 是只供明確 genesis 建立時使用的 database name，`LEDGER_DB_ADDRESS` 必須是該次建立後輸出的 exact OrbitDB address：`/orbitdb/<CIDv1-base58btc>`（CID 段為 canonical base58btc 字串，〔LEDGER-R-125〕），不得附加 database name 或其他 path segment；這個位址由部署的信任根（創世治理簽署者、網路標籤、世代、來源檢查點證明的 commitment）決定，可在建立之前算出，部署檢查會核對兩者相同（[ledger.md](ledger.md) 〔LEDGER-R-122〕）。private/public client 缺 address 必須 fail closed，不得以名稱自動建另一座 island；client 帶著 address 開帳本時，address 必須等於本機由信任根算出的位址，open 後還會逐項核對 address、name、database type、access-controller contract 與 manifest `meta`。實際填值與初期 1 signer 見 [../部署資訊/部署實際值與初始拓撲.md](../部署資訊/部署實際值與初始拓撲.md)；bootstrap 清單硬下限為 0，玩家選取 3 個獨立故障域只屬可用性建議，不是 ledger trust root 或 release gate。

**〔LEDGER-R-090〕** **一次性 genesis 邊界**：正式 `open4wd-ledger` 只能由 pinning repo 的獨立 one-shot operator 在專用持久 identity／空資料目錄中建立；正常 service 仍須提供 exact `LEDGER_DB_ADDRESS`，不可共用 command、flag 或缺值 fallback。Operator 的輸入帶部署的信任根（治理 signer、網路標籤、世代）：ordinary genesis 的世代必須是 1；rebirth 的世代必須等於來源檢查點證明的目標世代、網路標籤必須等於來源鏈的標籤，信任根另含證明的 commitment。Operator 在任何 storage mutation 前驗證 listen、identity、release commit 與治理 signer（N=1 或 N>=3），並由信任根算出位址（[ledger.md](ledger.md) 〔LEDGER-R-122〕）；以名稱建立時帶入信任根，建立後核對產出的 address 等於算出的位址，再以該 address 重開核對，成功後才原子寫入不含 secret 的 receipt。Receipt 記錄 address、name、type、access contract、治理 signer、`networkLabel` 與 `chainGeneration`，`version` 為 1。Operator 寫入 receipt 之前已關閉它開的節點；其他節點開帳本時在本機由信任根自算 manifest（[ledger.md](ledger.md) 〔LEDGER-R-121〕），不向 genesis 節點取得。正常 pinning service 的資料目錄尚未決定起點時，以檢查點查詢決定起點（[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-114〕）：來源有檢查點時由最新檢查點啟動；查詢結果為尚無檢查點、而且這一次啟動中沒有任何來源回報過檢查點時，以創世為起點開庫。它沒有創世例外，指找不到任何來源時不改以創世開庫：時限內沒有來源回答時不開帳本。世代大於 1 的帳本上，正常 pinning service 的設定帶來源檢查點證明的 bundle 路徑與 proof commitment，以驗過的起始狀態為起算點經同一套檢查點查詢決定起點；「以創世為起點」在這種帳本上指以起始狀態開庫（[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-123〕、[pinning-service.md 第 7 節](pinning-service.md#7-訂閱帳本檢查點自動-pin)）。上線順序見 [部署實際值與初始拓撲 4.1 節](../部署資訊/部署實際值與初始拓撲.md)；決策見 [D-20260728-05](../decisions/D-20260728-05-Ledger-Genesis-Bring-up.md)、[D-20261202-03](../decisions/D-20261202-03-pinning節點以部署的信任根開帳本並以簽章鏈啟動.md) 與 [D-20261204-02](../decisions/D-20261204-02-鏈重生後的帳本以來源檢查點證明為起算點經簽章鏈啟動.md)。

## 1. BaseEvent 與簽章

```typescript
interface BaseEvent {
  type: string;
  timestamp: Timestamp;
  peerId: PeerId; // 簽署者（= 資料系統 §3 的 peerId）
  signature: Ed25519Signature; // 對 ledgerSigningDigest(ledgerAddress, event) 簽章
  parentEventCid?: CID; // 因果關係（可選）
}
```

### 1.0 事件目錄與 ledger 自有結構

現行封閉設計目錄共 23 型別；其中 `asset-version-upgrade` 是未啟用保留案，故
`LEDGER_EVENT_TYPES` persistence allowlist 實際接受 22 種。跨域事件的欄位權威仍由其責任模組
維護；下列列出 ledger／UGC／消耗入口必須共用的完整 current wire，避免流程文件各自抄一份：

```typescript
interface LedgerCheckpointProposalEvent extends BaseEvent {
  type: "ledger-checkpoint-proposal"; // 單簽；peerId 必須等於 checkpoint.proposer
  checkpoint: LedgerCheckpoint; // 本體（ledger-checkpoint.md §3）
  checkpointSignature: Signature; // proposer 對 ledgerSigningDigest(ledgerAddress, 本體) 的簽章；算提案者一票
}
interface LedgerCheckpointSignatureEvent extends BaseEvent {
  type: "ledger-checkpoint-signature"; // 單簽
  checkpointCid: CID; // 本體 CID
  checkpointSignature: Signature; // 投票者對該本體 signing digest 的簽章
}
interface LedgerCheckpointCertificateEvent extends BaseEvent {
  type: "ledger-checkpoint-certificate"; // 多簽型定稿公告；BaseEvent.signature 固定為空
  checkpointCid: CID; // 本體 CID
  signatures: SignerSignature[]; // { signer, sig }；signer 嚴格升冪、不重複；裁成 quorum 份
}
interface UgcUploadEvent extends BaseEvent {
  type: "ugc-upload";
  cid: CID; // 作品 CID：由 peerId 與 content 算出（LEDGER-R-127）
  content: CID; // 內容 CID：GLB 的 canonical UnixFS root（raw 或 dag-pb）
  metadata: UGCMetadata; // immutable admission metadata；不含 name / description / tags
  presentation: UgcPresentationMetadata; // 初始 revision 0
  similarityMatches: CID[];
}
interface UgcPresentationMetadata {
  name?: string;
  description?: string;
  tags?: ReadonlyArray<string>;
}
interface UgcMetadataUpdateEvent extends BaseEvent {
  type: "ugc-metadata-update";
  cid: CID; // exact CID；不沿 successor 傳播
  presentation: UgcPresentationMetadata; // full replacement，非 patch
  revision: number; // current + 1
}
interface UgcForkEvent extends BaseEvent {
  type: "ugc-fork";
  childCid: CID;
  parentCid: CID;
}
interface SlotPurchaseEvent extends BaseEvent {
  type: "slot-purchase";
  payer: PeerId;
  amount: bigint;
  newSlotIndex: number;
}
interface UgcSponsorBurnEvent extends BaseEvent {
  type: "ugc-sponsor-burn";
  payer: PeerId;
  targetCid: CID;
  amount: bigint;
}
interface AssetVersionUpgradeEvent extends BaseEvent { // 未啟用、不得 persist
  type: "asset-version-upgrade";
  oldCid: CID;
  newCid: CID; // 作品 CID：由 peerId 與 newContent 算出（LEDGER-R-127）
  newContent: CID; // 新版 GLB 的內容 CID
  descriptorId: string;
  newMetadata: VersionedUGCMetadata;
}
```

**〔LEDGER-R-125〕** **CID 的 canonical 字串**：帳本以字串承載 CID 的地方（事件、條目的 `next` 與 `refs`、檢查點本體與憑證、檢查點同步協定、
初始檢查點證明、部署值、條目儲存與准入事件日誌記下的條目 hash、檢查點相關的本機紀錄、本機資產庫）只接受 canonical 字串：
字串必須逐字等於該 CID 的位元組以指定 multibase 編碼的標準寫法。multibase 只有兩種：

- base32：`b` 前綴，其後只用 RFC 4648 base32 的小寫字母表（`a`–`z` 與 `2`–`7`），不補 `=`。塊 CID、作品 CID 與作品的內容 CID 使用這一種。
- base58btc：CIDv1 為 `z` 前綴；CIDv0 為不帶前綴、以 `Qm` 開頭的字串。條目 hash 與帳本位址 `/orbitdb/<CID>`
  的 CID 段使用這一種。

其他寫法不被接受，包括 base32 的大寫或大小寫混用、尾端補 `=`、含該 multibase 字母表以外的字元、前後空白或多餘字元、
其他 multibase 的寫法。因此在同一類欄位中，同一個 CID 只有一種被接受的字串形式，以字串比較即等同以 CID 比較。

canonical 字串之外，各類欄位對 CID 本身另有限制（「sha2-256」指雜湊為 sha2-256 且摘要恰為 32 bytes）：

| 欄位 | multibase | CID 版本 | codec 與雜湊 |
| --- | --- | --- | --- |
| 檢查點的塊 CID：本體的 `previous_checkpoint_cid`、`authority_since`、`derived_state_cid`、`signer_set_cid`、`next_signer_set_cid`；憑證的 `checkpoint_cid`；檢查點同步協定請求與回應中的檢查點 CID；簽章鏈驗證起算點的前一代 CID；初始檢查點證明的 `checkpointCid`、`initialStateCid`、`derivedStateCid`、`signerSetCid`、`hops` 與重複簽署證據中各檢查點的 `checkpointCid`、`certificateCid`，以及證據的 `previousCheckpointCid`；產生證明時輸入的 `checkpointCid`；檢查點庫控制紀錄的 `latest`、`effective`、`conflictEvidenceCid`、`journal`，公告待送出清單，讀取憑證與設定最新檢查點時指定的 CID，衝突證據紀錄的 `previousCheckpointCid`、`candidateCids` 與各已驗簽署者集合的 `checkpointCid`、`signerSetCid`；同步中標記；重新啟動到較新一代的待辦紀錄與目標；清空本機帳本時辨識的內容塊鍵 | base32 | 1 | dag-cbor、sha2-256 |
| 投票鎖定紀錄的 `previous`、`checkpoint` 與已釋放的本體 CID | base32 | 1 | 不限；字串至多 256 字元 |
| 檢查點的條目 hash：本體的 `log_head_cids`，檢查點同步協定 `entries` 請求的 `have` 與游標 `after` 的 `hash` | base58btc | 1 | dag-cbor、sha2-256 |
| 事件 schema 的塊 CID 欄位，例如 `cid`、`targetCid`、`childCid`、`parentCid` 與檢查點控制事件的 `checkpointCid`（`ugc-upload` 的 `cid` 與 `content` 見下兩列） | base32 | 1 | 不限；字串至多 256 字元 |
| 作品 CID：`ugc-upload` 的 `cid`、狀態中作品紀錄的 `cid`（[資料系統.md](../資料系統.md) 〔LEDGER-R-127〕） | base32 | 1 | dag-cbor、sha2-256 |
| 作品的內容 CID：`ugc-upload` 的 `content`、狀態中作品紀錄的 `content`、作品根區塊的 `content` | base32 | 1 | raw 或 dag-pb、sha2-256 |
| 事件 schema 的條目 CID 欄位：`parentEventCid` | base58btc | 1 | 不限；字串至多 256 字元 |
| 帳本位址的 CID 段：部署值的帳本位址、`chainId`、開 log 的位址，以及初始檢查點證明的來源帳本位址（證明的 `sourceChainId` 必須等於由它取得的 `chainId`） | base58btc，`z` 開頭 | 1 | 不限 |
| access-controller 位址的 CID 段 | base58btc | 1 | 不限 |
| 條目的 `next` 與 `refs`，開庫時收回的「這一批條目正在寫入」紀錄列出的條目 hash，准入事件日誌記下的條目 CID，條目保護的條目 CID | base58btc | 不限 | 不限 |
| 本機資產庫的鏈上 CID | base32 | 1 | 不限 |

三種檢查點控制事件的准入與即時驗證：`ledger-checkpoint-proposal` 與 `ledger-checkpoint-signature`
是單簽事件，schema 以 exact 欄位定義（提案的 `checkpoint` 必須通過本體 shape 閘，
[ledger-checkpoint.md](ledger-checkpoint.md)〔LEDGER-R-037〕），准入驗 base 單簽；提案另驗 `peerId` 等於
`checkpoint.proposer`，有帳本位址時再驗 `checkpointSignature` 是 proposer 對本體 signing digest 的簽章。
`ledger-checkpoint-certificate` 走多簽型路徑：`BaseEvent.signature` 必須為空，`signatures` 為
`{ signer, sig }` 陣列且 signer 嚴格升冪。准入只驗事件內一致性與工作量，不讀帳本狀態，因此非 signer
寫入的提案或投票仍可落盤；是否屬前代 signer set、輪次與指定提案者由待定稿索引判定，非成員事件在即時路徑與
重建都不採計（[ledger-checkpoint.md](ledger-checkpoint.md)〔LEDGER-R-099〕）。即時路徑對提案與投票只在首播
時間窗內套用標準時戳與單簽檢查；三者都不進業務 fold（〔LEDGER-R-100〕）。

`ugc-metadata-update` 是原作者另行 chain-bound 單簽的 presentation
revision，不會改寫原 `UgcUploadEvent`、作品 CID、內容 CID 或既有 upload 簽章。fold 只接受 exact CID 的
下一個 revision、距上次成功 presentation 至少 1 小時、作者相同且 CID 未進全域 blacklist；未知、
stale、跳號或冷卻未滿皆 no-op。live 對未知／ahead defer，其餘明確無效 reject。retired 與
similarity-pending 可更新，但不改生命週期。費率讀 `metadata_update_minor`；burn 與 revision 必須原子，
失敗更新不扣款。revision 0 與後續更新的冷卻鐘、`presentationUpdatedAt` 都使用事件套用時已單調
推進的 `state.derivedAt`；事件尚未 fold 時，live 必須以
`max(mirrorHead.derivedAt, event.timestamp)` 投影該次 effective time，不能只讀停滯的 mirror
head。事件 `timestamp` 只供簽署、稽核與 fold 的單調推進。完整文字界限與裁決見
[D-20260816-08](../decisions/D-20260816-08-UGCPresentationMetadata可變修訂.md) 與
[D-20260818-04](../decisions/D-20260818-04-UGCPresentationCanonicalClock投影.md)。

**〔LEDGER-R-023〕** **`timestamp` 收件驗證**：新事件**首次廣播**收件時，`|event.timestamp − 收件端本地時鐘| ≤ P2P_MESSAGE_TIMESTAMP_TOLERANCE_SEC`（30s，[資料系統.md §11](../資料系統.md)），超出拒收（只擋即時廣播的倒填 / 未來時間戳；註冊年資等 time-based gate 由 fold 以共識時鐘推導，[ledger.md §6](ledger.md#6-derive-utilities) `registeredAt`）。歷史同步（checkpoint / log sync）不重驗（鏈上既成事實）；離線暫存的事件廣播前須重 stamp + 重簽。

### `serializeForSigning`（dag-cbor canonical）

**〔LEDGER-R-024〕** 跨 peer 須產生**位元組完全一致**的序列化（否則驗簽失敗）：

```typescript
import * as dagCbor from "@ipld/dag-cbor";
function serializeForSigning(
  event: Omit<LedgerEvent, "signature" | "signatures">,
): Uint8Array {
  return dagCbor.encode(event); // 簽章前移除簽章欄位本身
}
// ledgerSigningDigest(address, event)
//   = sha256(canonicalDagCbor({
//       domain: "open4wd-ledger-signature-v1",
//       chainId: fullCidSegment(address),
//       payload: serializeForSigning(event),
//     }))
// signature = sign(privateKey, ledgerSigningDigest(ledgerAddress, event))
// verify(peerId, ledgerSigningDigest(ledgerAddress, event), signature)
```

**〔LEDGER-R-093〕** `ledgerSigningDigest` 是 ledger-only API，與通用
`signingDigest` 分檔。視覺 hash、loadout proof、room join proof 與 signaling register auth
仍使用各自既有的通用／場次 domain，不得因 ledger chain identity 而引入 CID 依賴。

### 1.1 永久 entry 的 Admission v1

**〔LEDGER-R-025〕** 封閉目錄內 23 種事件型別中，22 種永久事件一律使用同一套 entry-level Admission v1，**不由治理者逐筆核准或簽署**。事件完成原有單簽 ／ 多簽後，local prepared writer 凍結並由 Orbit identity 簽署唯一 BaseEntry（`id / payload / next / refs / clock / v / key / identity / sig`）；Web Worker 再搜尋頂層 proof：

```text
admission: { version: 1, workNonce: Uint8Array(8) }
baseDigest = SHA-256("open4wd-ledger-admission-base-entry-v1" || canonicalDagCbor(BaseEntry))
workDigest = SHA-256("open4wd-ledger-admission-work-v1" || baseDigest || workNonce)
```

難度依完整 BaseEntry bytes 固定為 `18 + min(4, ceil(log2(max(1, ceil(bytes/4096)))))` bits，即 <=4／8／16／32／>=64 KiB 分別 18／19／20／21／22 bits。Proof 綁定事件內容、parents、clock、Orbit identity 與**那一份** Orbit signature；修改任一欄或改用另一份合法簽章都不能沿用舊 proof。最終 entry（含 proof）必須是 canonical DAG-CBOR，raw bytes 重編碼逐 byte 相同且 CID 相符；完全相同 final entry 由 CID 去重。

所有 local prepared commit、pubsub／heads stream、entry-fetch ancestor、initial checkpoint boundary、重啟 metadata rebuild、checkpoint coverage restoration 與准入事件日誌的重送 都先走同一 canonical validator，全部通過後才可 durable write。Business reducer 的冪等守門仍不可省略：寫入端仍可為不同 clock／parents／ 簽章的每一個新 entry 分別支付 PoW；PoW 只消除同一 proof 的免費重用，不取代 `matchId`、內容 CID、event id 等業務唯一性。

時鐘與 clock id 的無狀態檢查（`clock.id` 等於 `key`、`clock.time` 至少為 1）屬於同一 canonical validator，違反回 `invalid-entry-shape`；`stale-parent`、`clock-mismatch` 是 join 與本機提交依檢查點切面的拒絕（[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-045〕、〔LEDGER-R-107〕），不是准入拒絕，不改變 Admission v1 的 proof 與難度。

**〔LEDGER-R-109〕** **被切面拒絕的本機寫入以同一事件重新建立**：一般寫入先記入准入事件日誌（紀錄存事件內容、以鏈為範圍，格式、狀態與名額見 [pwa-offline.md](pwa-offline.md) 第 5 節），每次嘗試都以目前 S 的極大元素 prepare、付 Admission 工作量，並以本執行期的 Orbit identity seal。本機提交以 `stale-parent` 被拒時，寫入器以同一事件（事件內容、業務簽章與 timestamp 不變）與目前 S 的極大元素重新 prepare、重付工作量並 seal，就地更新同一筆紀錄記下的條目 CID（不另寫新紀錄），再提交新條目。同一寫入意圖最多重新建立 `LEDGER_ADMISSION_MAX_REBUILDS`（3）次，之後仍被拒就回到待送出（`code` 為 `stale-parent`），由下一輪重送重新計數。本機寫入被判 `clock-mismatch` 代表程式錯誤，為永久拒絕、不重新建立；既有永久碼不變；其他錯誤是暫時失敗，紀錄留在待送出，之後的重送同樣以當時的 S 極大元素重新封存。重開後，待送出紀錄以目前的 heads 與目前的 Orbit identity 重新封存後送出，事件 timestamp 已舊也照常送出。開庫只等事件日誌讀取完成（讀不出時開庫失敗），重送在開庫後於背景進行，開庫不等它。每次重送前先依紀錄記下的條目 CID 判斷前一次嘗試是否其實已提交：條目已在 S 就轉為待涵蓋；已被涵蓋就依下列「條目已被涵蓋的紀錄」處置（結果為保留時轉為待涵蓋），兩者都不重新建立。條目既不在 S 也未被涵蓋（是孤兒、已不在本機，或從未開始提交）時，涵蓋依據已到位而事件鍵在依據的集合內，代表該事件已被 fold 接受（不必然改變了狀態；同一事件不會再被套用，[ledger.md](ledger.md) 〔LEDGER-R-124〕），移除紀錄、不送出；否則事件已低於推算的年齡下限（依據還沒到位時只看本機時鐘的下限）就不送出，轉為 `permanent`（`event-expired`）並提示；兩項判定都在保留期判定之前。涵蓋依據還沒到位時，條目已不在本機的待送出與提交中紀錄照常以目前 heads 重送；前一次其實已提交時，fold 依事件鍵去重與年齡下限，同一單簽事件只套用一次；多簽事件的重複由各型別的領域閘維持沒有領域效果（[ledger.md](ledger.md) 〔LEDGER-R-124〕）。自己已提交、之後成為孤兒的條目（`clock.id` 等於本執行期 Orbit identity 的公鑰）同樣以事件重新建立，涵蓋兩種來源：本執行期由 S 轉成孤兒（邊界推進、rollback 後重判或提交當下切面已更換），這類孤兒保證未被涵蓋，立即排入重建；以及開庫重建時已是孤兒、事件日誌仍有指向它的待涵蓋紀錄者，這類孤兒可能是開庫走訪遇到淘汰造成的缺塊而判成孤兒的已涵蓋條目（[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-047〕），涵蓋依據到位之前不重建，依據到位那一輪再判定（見下列「條目是孤兒的紀錄」）。輪到重建時先確認它仍是孤兒、事件鍵不在目前涵蓋依據的集合內（依據不存在時不做這項檢查；在集合內時不重建，也不新增或改動紀錄），且同一事件沒有仍有效或仍待送出的替代條目；事件已低於推算的年齡下限時不重建，待涵蓋紀錄轉為 `permanent`（`event-expired`），沒有紀錄時記下一筆同原因碼的永久失敗紀錄，兩者都提示；同一孤兒 CID 同一時間只排一次，重建沒有交出（輪到時已不是孤兒、名額不足、讀寫事件日誌失敗）時，之後再成為孤兒或下一輪整理時可以再排；重建沿用同一筆紀錄，之後只有一筆有效；檢查點控制事件的條目除外（見本條末段）。開庫重建得到、事件日誌沒有其待涵蓋紀錄的孤兒，以及他人重送的舊條目，不重新建立。條目 wire 不因重新建立而改變。檢查點控制事件（`ledger-checkpoint-proposal`、`ledger-checkpoint-signature` 與 `ledger-checkpoint-certificate`）的寫入不經事件日誌：照常 prepare、付 Admission 工作量並 seal 後直接提交，不寫事件日誌紀錄，也不受事件日誌名額阻擋；提交失敗（含切面容量拒絕）不留任何紀錄、不由寫入器重送，封存後提交前中斷時這筆寫入就此消失，由帳本層重新產生（提案與投票重送同一本體，定稿公告由待送出清單重送，[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-103〕、〔LEDGER-R-040〕）。這類寫入以 `stale-parent` 被拒時同樣以同一事件重新建立，最多 `LEDGER_ADMISSION_MAX_REBUILDS` 次；仍與一般寫入共用寫入佇列上限。這類條目已提交、之後成為孤兒時，寫入器也不重新建立：不寫事件日誌紀錄，寫入器的活動狀態不因此改變。錨未變時由帳本層重送：待定稿索引重建後不含本節點的提案或投票，`proposeCheckpoint` 即重送鎖定的同一本體（本機保留範圍已有本節點對該本體寫出、事件簽章有效的提案事件時不重寫）、`signCheckpoint` 即對鎖定的本體重寫同一張票（[ledger-checkpoint.md](ledger-checkpoint.md) 的 `proposeCheckpoint` 條、〔LEDGER-R-103〕、〔LEDGER-R-039〕）；定稿公告仍在待送出清單時，送出前只看本機保留範圍，孤兒不算已送出（〔LEDGER-R-040〕）；本執行期已為該本體寫出過公告而紀錄尚未移除時，只重試移除、不再寫，該公告之後成為孤兒也要到重啟後才補寫。錨已更換時，舊錨的提案與投票不再有作用，不重送。

待涵蓋紀錄依**涵蓋依據**判定，以下同屬 〔LEDGER-R-109〕：

- **涵蓋依據的內容**：最新已採納檢查點狀態（尚無檢查點時為創世狀態）的 fold 去重集合 `appliedEventKeys`、`derivedAt`，以及那一代的 `log_head_cids`（創世為空），由帳本層經 log 埠 `setAdmissionCoverageBasis(basis | null)` 交給寫入器。寫入器以它判定事件是否已被 fold 接受（事件鍵前 16 bytes 以事件時戳查集合，鍵的定義與 fold 相同，[ledger.md](ledger.md) 〔LEDGER-R-124〕；被接受的事件不必然改變狀態），並推算 fold 的年齡下限。依據的 heads 與本機目前檢查點邊界相同（以 canonical hash 比對集合，邊界為 null 時視為空）時，依據才算「目前這一代」。
- **交付與撤除時機**：帳本層只在本次開啟期間確認本機沒有落後之後才交出依據：同步狀態最近一次比對的結果為 `current`、`no-checkpoint` 或 `newer`，而且 `behind` 為 null；或本執行期定稿或採納了檢查點。還沒確認而有同步狀態可讀時，每秒重讀一次；沒有同步狀態的節點要等本執行期定稿或採納檢查點。本次開啟第一次交出依據之前，先等檢查點之後的條目拉取閒置一次，至多 30 秒，逾時或拉取失敗也照樣交出（組裝層沒有提供條目拉取時不等）。之後每換上新的一代再交一次，同一代只交一次；進入衝突隔離時撤除（交出 null）；關閉帳本時清除。寫入器每次收到非 null 的依據都排一輪整理與重送，同一代重交或換代時重新判定；撤除不排整理。依據到位之前，條目已不在本機與開庫時才判成孤兒的待涵蓋紀錄只以本機時鐘的下限判定單簽事件是否移出（見下列各項），其餘保留。
- **推算的年齡下限**：max(本機時鐘 + `P2P_MESSAGE_TIMESTAMP_TOLERANCE_SEC` × 1000 − W, 依據的年齡下限)，依據的年齡下限是 〔LEDGER-R-124〕 以依據的 `derivedAt` 與 `evictedThrough` 算出的值；依據還沒到位時只用前項（只看本機時鐘的下限）。容差往上加：設計上假設其他節點的時鐘與本機相差在即時收件容差（30 秒）之內，fold 的 `derivedAt` 可能比本機時鐘超前到這個容差；這個假設沒有強制的上界，加上容差讓推算值偏向多判為已低於下限。時戳小於推算值即為已低於下限，等於推算值的照常處理。年齡判定只適用於單簽事件；多簽事件一律不以年齡移出，重複由各型別的領域閘維持不生效。
- **條目已被涵蓋的紀錄**：多簽事件，以及事件內容解碼後不是物件或沒有數值型別 `timestamp` 的紀錄，移除。單簽事件：事件鍵在依據的集合內就移除；依據是目前這一代、鍵卻不在集合內時轉為 `permanent`（`event-expired`）並提示（時戳不低於依據下限時代表條目被涵蓋而 fold 沒有套用，低於下限時集合已修剪或逐出這一段，兩者都不靜默移除）；還沒有目前這一代的依據時，事件已低於只看本機時鐘的下限就轉為 `event-expired`，否則保留，等那一代的依據到位再判定。保留期間條目仍可依 〔LEDGER-R-047〕 淘汰，淘汰後紀錄改依「條目不在本機的紀錄」判定。
- **條目不在本機的紀錄**（例如清空或重新啟動之後）：依據還沒到位時，單簽事件已低於只看本機時鐘的下限就轉為 `event-expired` 並提示，其餘保留。依據到位後：事件鍵在集合內就移除；已低於推算的年齡下限就轉為 `event-expired` 並提示；其餘以同一事件轉回 `pending`（`createdAt` 重設）後送出。轉回後的待送出筆數與位元組，最多到待送出名額減去 `LEDGER_ADMISSION_OUTBOX_REBUILD_RESERVED_ENTRIES`（8）筆與 `LEDGER_ADMISSION_OUTBOX_REBUILD_RESERVED_BYTES`（512 KiB），保留給使用者的新寫入；放不下的在一輪送完之後接著轉回。
- **條目是孤兒的紀錄**：事件鍵在依據的集合內就移除。本執行期由 S 轉出的孤兒立即以同一事件重新建立。開庫時就已是孤兒的紀錄，依據到位前不重建，這段期間單簽事件已低於只看本機時鐘的下限就轉為 `event-expired` 並提示，多簽事件不移出；依據到位那一輪（不要求依據是目前這一代）再判定：鍵在集合內就移除，其餘重新建立（重建時依推算的年齡下限決定重建或轉為 `event-expired`）。fold 依事件鍵去重與年齡下限，同一單簽事件只套用一次；多簽事件的重複由各型別的領域閘維持沒有領域效果（[ledger.md](ledger.md) 〔LEDGER-R-124〕）。
- **`event-expired`**：原因碼，表示這筆工作已無法自動確認或重新送出，可能已經入帳，也可能沒有送達。紀錄轉為 `permanent`，以 `eventExpiredNotice` 提示，不轉 `permanent-reject`、不提供取消鍵；事件日誌已有這個事件的 `permanent` 紀錄、使用者再寫入同一事件，前一次其實沒有提交（條目不在 S 也未被涵蓋）而事件已低於推算的年齡下限時，以 `permanent-reject`（原因碼 `event-expired`）回應，不嘗試提交。

**〔LEDGER-R-026〕** Admission v1 的 hash domain、shape 與難度是 protocol 常數，不是 `economy_config` 或動態 difficulty epoch。Public freeze 後若要變更，必須推出新 admission scheme 與新 access-controller manifest，公開 vectors，並由治理簽章指定 checkpoint 遷移；舊 v1 歷史仍永久可驗，未知 scheme fail-closed。

**〔LEDGER-R-097〕** `ugc-upload` 的內容 admission 與 entry PoW admission 是不同層。作品 CID 與內容 CID 的一致由事件 schema 判定、不需取得內容（[資料系統.md](../資料系統.md) 〔LEDGER-R-127〕）；內容 admission 讀作品根區塊所指的 GLB。事件 metadata 必須精確帶 `physicsManifestVersion` 與 64 位小寫 hex `physicsManifestDigest`；首次 CID 內容可得時，每個 peer 都在有界 Worker 內忽略 embedded manifest、從解碼後幾何與作者宣告獨立重建並重跑正式規則，重建 digest 必須同時等於 embedded 與 event reference。內容暫缺為 defer；schema、規則、型別、PhysicsFingerprint 或 digest 不符為 reject。這是收件即時面與本機的判斷，結果不進 fold；帳本的上傳紀錄只代表上傳者的宣告，比賽端以內容與宣告一致為取用條件（[D-20261122-02](../decisions/D-20261122-02-帳本上傳紀錄只代表宣告與比賽端以內容一致為取用條件.md)）。成功後的 `(CID,version,digest)` receipt（鍵另帶由內容重算的類型與 PhysicsFingerprint 摘要，以及現行准入規則的識別，規則改變後舊 receipt 不再命中）只存在本機 IndexedDB，不寫進 event、DerivedState 或 checkpoint，也不得接受遠端自報 verified flag。完整決策見 [D-20260811-02](../decisions/D-20260811-02-Canonical-PhysicsManifest與一次性Admission.md)。

理由：CBOR canonical 編碼（RFC 8949 §4.2.1，map 鍵長度+字典序）→ deterministic；IPFS / OrbitDB 同棧；CBOR Tag 2/3 原生 bigint（economy minor units 不丟精度）；JS/Rust/Python 對齊實作。

### `MatchResultEvent.signatures` vs `BaseEvent.signature`

| 欄位                                 | 內容                                                                                                                             | 規則                                                                                                                    |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `signatures: MatchResultSignature[]` | **⌊N/2⌋+1** 完賽者集體簽章（含主 peer 自簽）；N 一律＝`ranking ∪ disconnects` 去重後的 original active roster，reason 不影響分母 | 簽 `ledgerSigningDigest(ledgerAddress, event)`（event 剔 `signatures` 欄）；涵蓋 disconnects 並兼作 removal certificate |
| `BaseEvent.signature`                | 對 match-result 不適用，固定為空 bytes                                                                                            | 由 `signatures[]` 取代                                                                                                  |

**〔LEDGER-R-027〕** `matchId` 必須綁定 `ranking ∪ disconnects` 的 original active roster、`startedAt`、`matchRules` 與完整 `gridProof`；任一 proof 欄位不符即拒收。

**〔LEDGER-R-028〕** 每位 original active roster 成員都必須有有效的 `loadoutSignatures` 參與證明。

**〔LEDGER-R-029〕** 外層 `MatchResultEvent` 必須由 original active roster 的嚴格多數簽署，且 signer 只能是非 forfeit 完賽者。

**〔LEDGER-R-030〕** `roundAnchors` 必須與 rounds 等長；每個非 null inline anchor 都要驗 match／round、120-frame tail、timestamp、present roster、嚴格多數簽章及 grid binding。

**〔LEDGER-R-031〕** `MatchResultEvent` 的時間必須滿足 `startedAt <= finishedAt <= event.timestamp`。

**〔LEDGER-R-095〕** voluntary removal 不得縮小 MatchResult quorum；門檻仍以 original active roster 計算。

`appendEvent` 對 match-result 跳過 `BaseEvent.signature`。live admission 與 timeless fold 共用同一個**自包含**驗證器；驗證不 dereference CID、不查事件指定 frontier，也不接受事件指定 payout。

`RaceConsensusAnchorEvent` 的 `BaseEvent.signature` 固定空值，signed payload 含 `matchId`、`gridContextDigest`、`gridSeed`、`roundIndex`、120-frame 對齊 `frame`、`checksum`、canonical `presentPeers`、`timestamp` 與發布者 `peerId`；`signatures[]` 必須由 `presentPeers` 的嚴格多數不同 signer 組成。外層 `MatchResultEvent` 只保存一份完整 `gridProof`，anchor 保存固定大小 binding，避免 8 人 × 5 回合合法事件超過 64 KiB。

**〔LEDGER-R-032〕** **未啟用保留案：`asset-version-upgrade`**。下列六條只保留未來設計脈絡；此型別列在 23 型別事件目錄供設計追蹤，但不在現行 22 型別 admission allowlist，custom access-controller 必須拒絕，不能 persist 或 apply。若未來啟用，須先依 Admission scheme 的事件目錄 ／deep schema／ 簽章 ／reducer／ 測試與 protocol 升版流程完整落地：① 舊 CID `open4wd_version` **低於該 type 最新破壞牆**；② `event.peerId` = 舊 CID 血緣節點創作者；③ 新舊同 `type`；④ 新 CID `open4wd_version` > 舊；⑤ 舊 CID 不在仲裁黑名單；⑥ 新舊 CID mesh 幾何指紋一致（僅 extras 差異）。另外 `newCid` 必須等於以 `event.peerId` 與 `newContent` 算出的作品 CID（[資料系統.md](../資料系統.md) 〔LEDGER-R-127〕），新版紀錄的 `content` 取 `newContent`。在正式啟用前，跨版本資產仍走一般上傳 ／fork 的既有有效流程，不得由 client 自行產生此事件。
