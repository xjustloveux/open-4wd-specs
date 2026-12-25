---
type: impl
domain: ["信譽仲裁", "UGC版權"]
summary: Notice／Counter 表單／黑名單檢查／下架・恢復・repeat-infringer
authority: null
slug: null
---

# dmca（DMCA 流程實作）

> **本檔角色**：DMCA 的**實作層** —— 每個 pinning provider 自己的 Notice / Counter-Notice schema、私有案卷、下架 / 恢復 / Repeat Infringer 與簽章 uploader inbox。
> 設計與流程見 [版權.md §6（DMCA）/ §7（文字黑名單）/ §9（下架）](../版權.md) 與 [DMCA.md](../流程/DMCA.md)。對應 `src/dmca/`。
> **後端 API 自架在各 `open-4wd-pinning` 部署**（非 P2P 共識路徑）。案件與動作只約束該 provider 自己控制的供應出口；**無 multisig、無官方或全域 DMCA authority**，此層可用伺服器時鐘。

## 1. 表單 schema

```typescript
interface DMCANotice {
  // 著作權人（必填）
  claimantName;
  claimantEmail;
  claimantPhone;
  claimantAddress;
  claimantOrganization?;
  isAuthorizedAgent: boolean;
  agentName?;
  agentRelationship?;
  copyrightedWork: {
    title;
    type: "character" | "design" | "name" | "logo" | "music" | "other";
    registrationNumber?;
    descriptionOfWork;
    dateOfFirstPublication?;
  };
  infringingContent: {
    type: "part" | "track" | "audio" | "creator-profile";
    cid; // 內容 CID 或作品 CID；收件時正規化並換成內容 CID（§1.2、§1.3）
    url;
    creatorPeerId?;
    description;
  }[]; // 'part' 涵蓋全部零件 type
  goodFaithStatement: boolean;
  perjuryStatement: boolean;
  signature;
  signatureDate; // 法律聲明（必勾）
  submittedAt;
  ipAddress?;
  userAgent?; // ip/ua 不由表單提供，由伺服器觀測後填入；僅伺服器側保存、不公開
}

interface DMCACounterNoticeV1 {
  schemaVersion: 1;
  uploaderName;
  uploaderEmail;
  uploaderPhone;
  uploaderAddress;
  originalNoticeId; // 系統自動帶
  takenDownContent: { cid; url; description }[]; // cid 為原通知的內容 CID，收件時正規化（§1.2）
  goodFaithMistakeOrMisidentification: true;
  perjuryStatement: true;
  federalDistrict;
  acceptsServiceFromClaimant: true;
  signature;
  signatureDate;
  submittedAt;
}

type CounterNoticeSubmissionV1 =
  | { mode: "signed-uploader"; signed: SignedWire<DMCACounterNoticeV1> }
  | { mode: "manual-review"; payload: DMCACounterNoticeV1 };
```

反通知的 `takenDownContent` 為 1 到 20 項，每項的 `url` 與 `description` 上限與下架通知的
`infringingContent[]` 相同（[§1.1](#11-下架通知的請求內容驗證)）；`uploaderEmail` 只檢查長度（至多 320），不檢查形狀。
各項 CID 正規化後都必須屬於原通知的 `affectedCIDs`，有不屬於的就回 400 `{ error: 'invalid_body' }`。原通知不存在回 404
`{ error: 'not_found' }`；原通知不是 `taken_down` 時回 409 `{ error: 'counter_not_eligible' }`。三者都不建立案卷。

反通知不接受表單自報 PeerId，任一位上傳者都可以提出。`signed-uploader` 的 signer 在原通知的每一份內容都是案卷記下的作品 pin 的
可信上傳者之一時，驗簽成功即受理；同內容的其他上傳者不需要另外提出。signer 只對應到部分內容，或對應不到任何一份內容時，案件停在
`pending-identity-review`。沒有該私鑰的上傳者使用 `manual-review`，案件同樣停在 `pending-identity-review`；維運者明確 accept 後才設定
`acceptedAt` 並起算等待期。兩種模式的法律 payload 完全相同，差別只在身分證明路徑。期滿後恢復案件的全部內容與保存它們的全部作品 pin
（[§5.3](#53-恢復法律狀態與資源狀態)）。

### 1.1 下架通知的請求內容驗證

`POST /api/dmca/notice` 的請求先經 [§2](#2-後端-api) 收件限流與上限所述的限流與請求本體上限。請求本體非空而無法解析為 JSON 時回 400
`{ error: 'invalid_json' }`；本體為空，或解析後的內容不符合下列規則時，回 400 `{ error: 'invalid_body' }`，不建立案卷、不寄信。

請求內容通過下列規則之後，provider 依序把通知列出的每個 CID 換成內容 CID（[§1.3](#13-換成內容-cid)）：遇到屬於服務自動 pin 的內容
（[pinning-service.md §7](pinning-service.md#7-訂閱帳本檢查點自動-pin)）時回 422 `{ error: 'service_managed_content' }`；換不出內容 CID 時回
422 `{ error: 'content_unresolved' }`；暫時無法完成某一個 CID 的檢查時回 503 `{ error: 'content_check_unavailable' }`。
三者都不建立案卷、不寄信。

- 頂層、`copyrightedWork` 與 `infringingContent` 的每一項都必須是 JSON 物件，鍵集合精確：下表的必填鍵齊全，除表列可選鍵之外
  沒有其他鍵。可選鍵出現時，值同樣須符合該欄的規則。
- 表單不帶 `ipAddress` 與 `userAgent`，帶了即不合格。伺服器以觀測到的連線位址填入 `ipAddress`（取不到時為 `unknown`），請求帶
  `user-agent` 標頭時以其值填入 `userAgent`。
- 表中「文字」指非空字串、前後沒有空白，長度（以 UTF-16 碼元計）不超過該列上限。各列上限、內容項目數與請求本體上限
  的數值放在 `@open4wd/interfaces` 的 `DMCA_FORM_LIMITS`（[interfaces.md §7](interfaces.md#7-pinningprovider)）；client 的
  DMCA 頁以同一組值、同一種計法檢查去除前後空白後的輸入，超過上限的欄位顯示上限提示且不能送出。
- 本節與 [§1.2](#12-cid-正規化) 所稱「空白」是 ECMAScript 定義的空白字元與行終止字元，即 JavaScript 字串 `trim` 與正則 `\s`
  所認的同一組字元。

| 欄位 | 必填 | 規則 |
| --- | --- | --- |
| `claimantName` | 必填 | 文字，至多 200 |
| `claimantEmail` | 必填 | 文字，至多 320；全字串不含空白、恰含一個 `@`，`@` 之前至少一個字元，`@` 之後的部分含有一個不在首位也不在末位的 `.` |
| `claimantPhone` | 必填 | 文字，至多 100 |
| `claimantAddress` | 必填 | 文字，至多 2,000 |
| `claimantOrganization` | 可選 | 文字，至多 200 |
| `isAuthorizedAgent` | 必填 | 布林值 |
| `agentName` | `isAuthorizedAgent` 為 true 時必填，否則可選 | 文字，至多 200 |
| `agentRelationship` | `isAuthorizedAgent` 為 true 時必填，否則可選 | 文字，至多 500 |
| `copyrightedWork` | 必填 | JSON 物件 |
| `copyrightedWork.title` | 必填 | 文字，至多 500 |
| `copyrightedWork.type` | 必填 | `character`、`design`、`name`、`logo`、`music`、`other` 之一 |
| `copyrightedWork.descriptionOfWork` | 必填 | 文字，至多 4,000 |
| `copyrightedWork.registrationNumber` | 可選 | 文字，至多 200 |
| `copyrightedWork.dateOfFirstPublication` | 可選 | 文字，至多 32 |
| `infringingContent` | 必填 | 陣列，1 到 20 項 |
| `infringingContent[].type` | 必填 | `part`、`track`、`audio`、`creator-profile` 之一 |
| `infringingContent[].cid` | 必填 | 依 [§1.2](#12-cid-正規化) 正規化；同一張通知中正規化後不得重複 |
| `infringingContent[].url` | 必填 | 文字，至多 2,048；可解析為 URL，scheme 為 `http` 或 `https` |
| `infringingContent[].description` | 必填 | 文字，至多 1,000 |
| `infringingContent[].creatorPeerId` | 可選 | 文字，至多 128 |
| `goodFaithStatement` | 必填 | 必須為 `true` |
| `perjuryStatement` | 必填 | 必須為 `true` |
| `signature` | 必填 | 文字，至多 200 |
| `signatureDate` | 必填 | 文字，至多 32 |
| `submittedAt` | 必填 | 0 以上的安全整數 |

### 1.2 CID 正規化

下架通知的 `infringingContent[].cid` 與反通知的 `takenDownContent[].cid` 在收件時正規化成 CIDv1 的 canonical base32 字串
（canonical 字串的定義見 [ledger-admission.md](ledger-admission.md) 〔LEDGER-R-125〕）：

1. 值必須是只含 ASCII 字元的字串；去除前後空白後不得為空，長度至多 2,049 字元（1 + 8 × 256）。
2. 以 `Q` 開頭的字串依不帶前綴的 CIDv0 base58btc 寫法解碼，解出的必須是 CIDv0。其餘字串以第一個字元作為 multibase 前綴，
   前綴須為 multiformats 函式庫內建的 multibase 之一（例如 `b`、`B`、`z`、`f`、`k`、`m`、`u`）。內建的 multibase 中，
   base256emoji 的前綴不是 ASCII 字元，依第 1 步的規則不受理。
3. 由解出的位元組重建 CID；CIDv0 轉成 CIDv1，codec 為 dag-pb。CIDv1 不限 codec 與雜湊。
4. 結果以 base32 輸出，至多 256 字元。

任何一項無法正規化，或同一張表單中有兩項正規化後相同，回 400 `{ error: 'invalid_body' }`。

案卷保存的反通知內容、管理 API 回傳的反通知，以及轉寄原權利人的反通知，都使用正規化後的值。`signed-uploader` 模式的反通知以收到的內容
驗簽，驗簽通過後才正規化，案卷存放正規化後的內容。下架通知的 CID 正規化後再換成內容 CID。

### 1.3 換成內容 CID

下架以內容 CID 判定：一份通知針對內容，保存同一份內容的作品一起下架、一起恢復。內容 CID 是 codec 為 raw 或 dag-pb、雜湊為 sha2-256 的
CID；作品 CID 是作品根區塊的 CID（[資料系統.md §2](../資料系統.md#2-cid-命名空間)）。正規化後的每個 CID 依下列順序換算，取第一個成立者：

1. 本 provider 的 Cluster 有這個 CID 的 pin 記錄，而且 `source` 為 `auto` → 屬於服務自動 pin 的內容，不受理。
2. CID 是內容 CID → 原樣使用；本 provider 沒有見過的內容也受理。
3. 這個 CID 的 pin 記錄帶有 `content` → 使用該值。
4. 本機帳本有這個作品 CID 的作品紀錄 → 使用紀錄的 `content`。
5. 本機 Kubo 有這個 CID 的區塊，內容是合格的作品根，而且算回同一個作品 CID → 使用根區塊的 `content`。
6. 其餘 → 換不出內容 CID，不受理。

第 1 步查詢 Cluster 失敗，或第 5 步讀取 Kubo 時發生「不在本機」以外的錯誤時，為暫時無法完成檢查。Kubo 以離線語意讀取，不從網路抓取。

案卷保存的下架通知內容、`affectedCIDs`、管理 API 回傳的案件內容與上傳者收件匣的 `affectedCIDs` 都使用內容 CID。通知的多項換算後是同一個
內容 CID 時，各項都保留在表單內容中，`affectedCIDs` 只列一次。

## 2. 後端 API

| 端點                                                        | 用途                                                                                                                                                                                                                             |
| ----------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `POST /api/dmca/notice`                                     | 提交 Notice → `{ noticeId(ULID), status:'pending-email-confirm' }`；列出服務自動 pin 的內容或換不出內容 CID 回 422、內容檢查暫時無法完成回 503（[§1.1](#11-下架通知的請求內容驗證)）；claimantEmail 確認後把內容 CID 加入下架集合、保存各作品 pin 的可信 uploader metadata、自動 unpin／停止本 provider 供應並轉 `taken_down`，另通知私有維運信箱；暫時失敗保留 `received` 供 sweep 重試（[§5](#5-下架--恢復--repeat-infringer)） |
| `GET /api/dmca/notice/:id`                                  | 查狀態 → `{ id, type, status, waitingPeriodEndDate?, resourceAvailability? }`；`status` 為 `DMCANoticeStatus`（`pending-email-confirm` / `pending-identity-review` / `received` / `taken_down` / `rejected_by_admin` / `restored_after_counter`）；notice 的案卷有資源狀態時帶 `resourceAvailability`（[§5.3](#53-恢復法律狀態與資源狀態)） |
| `POST /api/dmca/counter-notice`                             | 嚴格接收 `CounterNoticeSubmissionV1`。可信原 uploader 簽章即回 `received` 與等待期；`manual-review` 回 `pending-identity-review`，尚不起算                                                                                       |
| `POST /api/dmca/inbox`                                      | 上傳者收件匣的一頁案件摘要：原上傳 PeerId 簽章請求，provider 簽章回應，不含通知雙方個資（[§3.1](#31-provider-scoped-簽章收件匣)）                                                                                               |
| `POST /api/dmca/inbox/notice`                               | 上傳者收件匣的單一案件明細：請求與回應的簽章同清單（[§3.1](#31-provider-scoped-簽章收件匣)）                                                                                                                                     |
| `GET /api/dmca/transparency`                                | 透明度報告（[§2.1](#21-透明度報告)）                                                                                                                                                                                             |
| `GET /api/dmca/admin/notices?status=&cursor=&limit=`        | **維運者**有界列案；只回 `DmcaAdminCaseSummary` 與下一頁 cursor，不回原始 payload、confirm token 或 decision reason                                                                                                              |
| `GET /api/dmca/admin/notices/:id`                           | **維運者**單案詳情 `DmcaAdminCaseView`；可回審查所需 PII 與 decision log，但永不回 confirm token                                                                                                                                 |
| `POST /api/dmca/admin/notice/:id/decision`                  | **維運者**裁決 `{ action: 'take_down' \| 'reject' \| 'restore' \| 'hold' \| 'release_hold', reason, evidence? }`；`hold` 必須附可驗證法院／CCB 程序證據；成功時回重新讀取的單案詳情 `DmcaAdminCaseView`。`restore` 在法律狀態與各作品 pin 的 `restoring` 一起存檔後回應，各作品 pin 的恢復由排程器進行（[§5.3](#53-恢復法律狀態與資源狀態)） |
| `POST /api/dmca/admin/counter-notice/:id/identity-decision` | **維運者**只處理 `pending-identity-review`：`accept` 設定一次性的 `acceptedAt` 並啟動轉寄／等待期；`reject` 結案且不起算                                                                                                         |

**收件限流與上限**：`POST /api/dmca/notice` 與 `POST /api/dmca/counter-notice` 合用一個固定窗限流，每個連線位址每分鐘
5 次，在讀取請求本體與寄信之前檢查，逾額回 429 `{ error: 'rate_limited' }`；請求本體上限 262,144 bytes（256 KiB），逾限回 413
`{ error: 'payload_too_large' }`。欄位上限（[§1](#1-表單-schema)、[§1.1](#11-下架通知的請求內容驗證)）與本體上限的關係：每個文字欄位都寫滿、
每個字以 UTF-8 的 3 bytes 計（CID 欄位只收 ASCII，以 1 byte 計）、內容項目數取上限時，整份通知或反通知請求（含 `signed-uploader`
的簽章外層）的 JSON 不超過本體上限。收件匣兩個端點另有自己的限流與本體上限（[§3.1](#31-provider-scoped-簽章收件匣)）。`/api/dmca/*`
不經管理 API 的 token bucket（[pinning-service.md §6](pinning-service.md)）。Notice 另有 email 確認關、同信箱冷卻與全域寄信速率上限；未確認 Notice 72h 自動清除。Counter-Notice 不寄確認信：簽章模式使用五分鐘 freshness 與 nonce 防重放，人工模式由私有 Admin 身分審查關卡承擔。CAPTCHA 不採用（第三方 script 違 CSP 自 host 鐵則，[../資安規範.md §4](../資安規範.md)）。

**Admin 安全契約**：`DMCA_ENABLE=true` 時 `DMCA_ADMIN_TOKEN` 必填，缺席即中止啟動，不得
生成無法交付維運者的隨機 token。所有 Admin API 先驗
`Authorization: Bearer <DMCA_ADMIN_TOKEN>`。營運者可再以 Tunnel／VPN／Access 身分與 MFA
隱藏管理面；外層保護不取代應用層 Bearer，人工裁決不開未經人員驗證的 bypass。

公版提供 self-host OpenAPI 與**預設關閉**的 Swagger UI。營運者可在同 origin 的 `/admin/docs`
啟用，靜態資產全部 self-host，`persistAuthorization: false`、`validatorUrl: null`，不得使用
`preauthorizeApiKey`，也不得把 token 放進 spec、URL、bundle、localStorage 或匯出的 Postman
collection。Swagger 是互動 API 文件，不是案件管理儀表板；完整操作步驟見
[DMCA 流程 §5.3](../流程/DMCA.md)。

**裁決狀態機**：`take_down`／`reject` 只接受 `type=notice,status=received`；`restore` 只接受
`type=notice,status=taken_down`；`hold` 只接受 `type=notice,status=taken_down`、已有受理反通知等待期（`waitingPeriodEndDate`）
且尚無 hold 的 notice，並要求
`proceeding` 為美國聯邦法院或 Copyright Claims Board、非空有界 `reference` 與不晚於現在的
`receivedAt`。`release_hold` 只接受 `type=notice,status=taken_down` 且已有 hold 的 notice。`reason` 去空白後必須非空且有長度上限；非法組合
回 409，不執行部分副作用。每筆 decision log 寫可信 `operatorId`；自動恢復固定為
`system:auto-restore`。

### 2.1 透明度報告

`GET /api/dmca/transparency` 只在 provider 宣告 `transparency` 能力時提供，未宣告時回 404。回應以伺服器當下的 UTC 年份為
`year`，只統計建立時間落在該年的案卷：

| 欄位 | 內容 |
| --- | --- |
| `year` | 統計年份（UTC） |
| `notices` | 當年建立的 notice 數，含狀態為 `pending-email-confirm` 者 |
| `removed` | 當年 notice 中 `decisionLog` 有 `take_down` 的數量（確認後的自動下架、下架重試完成或營運者 `take_down`） |
| `counter` | 當年建立的反通知數 |
| `restored` | 當年 notice 中 `decisionLog` 有 `restore` 的數量（自動恢復或營運者 `restore`） |
| `repeatInfringersTerminated` | 當年 notice 的可信上傳者中，可信上傳者含其 PeerId、狀態為 `taken_down` 的 notice 數（不限年份）達 `REPEAT_INFRINGER_THRESHOLD` 的人數 |
| `topClaimants` | 當年 notice 依 `publicView.claimantOrgRedacted`（有填組織時為組織名，沒有時為通用的個人標籤）分組的 `{ claimantOrgRedacted, count }`，依數量由多到少取前 10 組 |

回應只含上列聚合值，不含姓名、聯絡資料、IP／UA、案件敘述或案號。

## 3. notice 記錄 schema（pinning 節點本地儲存）

儲存引擎 ＝ **節點本地 level KV**（app-pvc）：notice 含申訴人個資，**絕不進 content-addressed 對外供應面**（blockstore／gateway／bitswap）；且需真刪除（未確認 72h 清除）與已結舊案**歸檔抹除**（保 publicView 統計欄、抹聯絡個資）——append-only 儲存無法滿足。備份 ＝app-pvc 快照 ＋ 加密匯出指令（存放由維運者自決）。

```typescript
// dmca-notices：_id(ULID); type:'notice'|'counter-notice'; status;
//   payload: DMCANotice|DMCACounterNoticeV1; affectedCIDs（內容 CID，不重複）;
//   pinsByContent?（各內容 CID 下架的作品 pin：Record<內容 CID, DmcaWithdrawnPin[]>；notice 下架開始時建立，
//   鍵與 affectedCIDs 相同，沒有任何 pin 的內容為空陣列）; createdAt; processedAt?;
//   legalStateChangedAt（status、hold 的有無或 waitingPeriodEndDate 最後一次改變的時刻；建立時等於 createdAt）;
//   publicView: { noticeIdShort(前8); claimantOrgRedacted(組織公開/個人遮蔽); cidsAffected; status; timestamps }

interface DmcaWithdrawnPin {
  cid: string; // pin 的 CID（作品 CID）
  uploader?: string; // 可信上傳者：記入案卷時請求者的第一位（最早加入、還在集合裡的請求者）；之後的取消不改變它
  metadata?: { category; source; signers?: string[]; logicalSizeBytes }; // pin metadata 完整時才有（§5.3 第 3 步）；signers 不含已取消的請求者
  waiting?: string[]; // 作品已恢復保存、還在等待放回的請求者（§5.3）
  cancelled?: true; // 請求已全部取消，不恢復（§5.1）
  resource: DmcaCidResource; // 這筆 pin 的資源狀態（§5.3）
}

interface BlacklistEntry {
  id: string; // ULID
  version: typeof Protocol.security.TEXT_BLACKLIST_VERSION;
  pattern: string;
  matchMode: "exact" | "substring" | "regex";
  caseSensitive: boolean;
  appliesTo: (
    "partName" | "partDescription" | "partTags" | "creatorBio" | "trackName"
  )[];
  reason: string; // 如「Tamiya 商標」「ShoGakukan 角色」
  language: "zh-TW" | "zh-CN" | "en" | "ja" | "all"; // 四語系
}
```

Admin 列表與詳情使用不同 DTO，避免搜尋頁一次拉出全部 PII：

```typescript
interface DmcaAdminCaseSummary {
  id;
  type;
  status;
  createdAt;
  processedAt?;
  affectedCidCount;
  claimantLabelRedacted;
  hasPendingCounter;
  litigationHold: boolean;
}
interface DmcaAdminCaseView {
  id;
  type;
  status;
  payload;
  affectedCIDs;
  createdAt;
  processedAt?;
  waitingPeriodEndDate?;
  restorationEligibleAt?;
  acceptedAt?;
  counterIdentityStatus?;
  counterSignerPeerId?; // 簽章模式反通知的 signer
  counterIdentityDecisionAt?; // 以下三欄：營運者對人工模式反通知的身分裁決
  counterIdentityDecisionReason?;
  counterIdentityDecisionOperatorId?;
  counterDeliveryStatus?;
  counterDeliveryAttemptCount?;
  counterDeliveryNextAttemptAt?;
  counterDeliveredAt?;
  litigationNoticedAt?;
  litigationHoldEvidence?;
  resourceAvailability?; // 案件的彙總；案卷沒有資源狀態時省略（§5.3）
  resourceByCid; // 各內容 CID 的 DmcaCidResource，由它的作品 pin 算出（§5.3）；下架開始之前與反通知為空物件
  pinsByContent; // 各內容 CID 的 DmcaWithdrawnPin[]；下架開始之前與反通知為空物件
  decisionLog;
  // 永遠沒有 confirmToken / confirmMailSentAt
}
interface DecisionLogEntry {
  action: "take_down" | "reject" | "restore" | "hold" | "release_hold";
  reason;
  at;
  operatorId;
}
```

完整黑名單存 `src/dmca/blacklist.data.ts`（格式版本 ＝`TEXT_BLACKLIST_VERSION`）、社群 PR 維護；regex 範例如 Mini 4WD 動畫車型名（Magnum/Sonic Saber 等）。

### 3.1 Provider-scoped 簽章收件匣

Client 不隨版攜帶全域 DMCA 下架清單，也不把一個 provider 的案件送入全域
`canUseUgc`。上傳者通知採逐 provider 的簽章收件匣：分頁的摘要清單列出案件，單一案件的明細另以案號取得。本節是 provider
端 wire 契約的權威；client 的接受條件、翻頁、本機保存、已讀與更新生命週期見 [inbox.md](inbox.md)。

```typescript
// 請求 payload（上傳者簽章）
interface DmcaInboxPageRequest {
  type: "open4wd-provider-dmca-inbox-request";
  providerId: PeerId; // 本 provider
  subjectPeerId: PeerId; // 等於請求的 signer
  before: string | null; // 只列案號字串小於它的案件（不含它本身）；null 從最新的開始
}
interface DmcaInboxNoticeRequest {
  type: "open4wd-provider-dmca-inbox-notice-request";
  providerId: PeerId;
  subjectPeerId: PeerId;
  noticeId: string; // 案號（ULID）
}

// 回應 payload（provider 簽章）
interface DmcaInboxPage {
  type: "open4wd-provider-dmca-inbox-page";
  providerId: PeerId;
  subjectPeerId: PeerId;
  generatedAt: number;
  requestNonceHex: string; // 這次請求外層的 nonceHex
  before: string | null; // 請求的 before
  entries: ProviderDmcaInboxSummary[]; // 依案號字串倒序
  nextBefore: string | null; // 不是最後一頁時為本頁最後一筆的案號；最後一頁為 null
}
interface DmcaInboxNotice {
  type: "open4wd-provider-dmca-inbox-notice";
  providerId: PeerId;
  subjectPeerId: PeerId;
  generatedAt: number;
  requestNonceHex: string;
  entry: ProviderDmcaInboxEntry;
}

interface ProviderDmcaInboxSummary {
  noticeId: string;
  legalStatus: DMCANoticeStatus;
  resourceAvailability: DmcaResourceAvailability;
  cidCount: number; // subject 有作品 pin 的內容 CID 數
  resourceCounts: Record<DmcaCidResourceStatus, number>; // 五個鍵齊全，總和等於 cidCount
  waitingPeriodEndDate?: number;
  litigationHold: boolean;
  updatedAt: number;
}
interface ProviderDmcaInboxEntry {
  noticeId: string;
  affectedCIDs: string[]; // subject 有作品 pin 的內容 CID，依案卷 affectedCIDs 的順序
  legalStatus: DMCANoticeStatus;
  resourceAvailability: DmcaResourceAvailability;
  resourceByCid: Record<string, DmcaCidResourceStatus>; // 鍵與 affectedCIDs 相同
  waitingPeriodEndDate?: number;
  litigationHold: boolean;
  updatedAt: number;
}
```

**Wire**：請求與回應的本體都是 `{ payload, timestamp, nonceHex, signer, signatureHex }`，鍵集合精確；`timestamp` 為安全整數，
`nonceHex` 是 16 bytes、`signatureHex` 是 64 bytes 的小寫十六進位字串，簽章訊息與專案的 `SignedPayload` 相同
（[key-manager.md](key-manager.md)）。回應的 signer 是 provider 的 PeerId（descriptor 的 `provider_id`）。

**請求的檢查**，依序：

1. 限流：清單與明細兩個端點合用一個固定窗，每個連線位址每分鐘 30 次，與 notice、counter-notice 的限流互不影響；逾額回 429
   `{ error: 'rate_limited' }`。
2. 請求本體上限 4 KiB（4,096 bytes），逾限回 413 `{ error: 'payload_too_large' }`；本體非空而無法解析為 JSON 時回 400
   `{ error: 'invalid_json' }`。
3. Wire 形狀、簽章、`timestamp` 與伺服器時間相差不超過五分鐘，以及同一 signer 與 nonce 在五分鐘內沒有用過（與 `signed-uploader`
   反通知共用同一份紀錄）；不符合時回 401 `{ error: 'invalid_signature' }`。
4. Payload 的鍵集合精確、`type` 相符、`providerId` 與 `subjectPeerId` 為字串、`before` 為 null 或 ULID、`noticeId` 為 ULID
   （Crockford base32 大寫 26 字元）；不符合時回 400 `{ error: 'invalid_body' }`。
5. Payload 的 `providerId` 等於本 provider、`subjectPeerId` 等於 signer；不符合時回 401 `{ error: 'invalid_signature' }`。

**清單**：列出有作品 pin 的可信上傳者為 subject 的 notice（反通知不列），依案號字串倒序，`before` 不是 null 時只列案號小於它的案件。
每頁至多 100 筆；之後還有案件時本頁恰為 100 筆、`nextBefore` 為本頁最後一筆的案號；之後沒有案件時 `nextBefore` 為 null。client 以
`nextBefore` 作為下一次請求的 `before`。沒有任何案件時回 `entries` 為空陣列、`nextBefore` 為 null 的一頁。

**明細**：案件不存在、不是 notice，或沒有可信上傳者為 subject 的作品 pin 時，一律回 404 `{ error: 'not_found' }`，不區分這三種情形。

**欄位的值**：

- 摘要與明細只計案件中可信上傳者為 subject 的作品 pin 與它們的內容 CID，不含同內容的其他上傳者。`resourceCounts`、`resourceByCid`
  取這些內容 CID 的資源狀態，每個內容 CID 的狀態只由 subject 自己的作品 pin 算出；`resourceAvailability` 由這些內容 CID 依
  [§5.3](#53-恢復法律狀態與資源狀態) 的規則彙總。
- `litigationHold` 為案件是否有 hold；`waitingPeriodEndDate` 只在案卷有值時出現。
- `updatedAt` 是 subject 可見內容最後一次改變的時刻：案卷的 `legalStateChangedAt` 與這些作品 pin 各自 `statusChangedAt`
  （[§5.3](#53-恢復法律狀態與資源狀態)）中最晚者。恢復嘗試之後資源狀態不變時不改變 `updatedAt`。
- 回應的 `requestNonceHex` 是這次請求外層的 `nonceHex`；清單回應的 `before` 是請求的 `before`。

Entries 由下架前保存的可信 pin metadata 建立，不採信 claimant 表單的 `creatorPeerId`，也不包含任一方姓名、email、電話、地址、
人類簽名或敘述。所有通知與反通知 deep link 固定回原 provider，client 本機保存的內容不形成全域 authority。

## 4. 上傳時黑名單 pre-check

```typescript
async function checkBlacklist(input: {
  partName;
  partDescription;
  partTags;
  creatorBio;
  trackName;
  language;
}): Promise<BlacklistCheckResult> {
  // 鍵名＝appliesTo 枚舉（input[field] 索引才自洽）
  const blacklist = await loadBlacklist(
    Protocol.security.TEXT_BLACKLIST_VERSION,
  );
  const matches = [];
  for (const e of blacklist) {
    if (e.language !== "all" && e.language !== input.language) continue;
    for (const field of e.appliesTo) {
      const value = input[field];
      if (typeof value !== "string") continue;
      const matched =
        e.matchMode === "regex"
          ? new RegExp(e.pattern, e.caseSensitive ? "" : "i").test(value)
          : e.matchMode === "exact"
            ? value === e.pattern
            : value.toLowerCase().includes(e.pattern.toLowerCase());
      if (matched)
        matches.push({ field, pattern: e.pattern, reason: e.reason });
    }
  }
  return {
    allowed: matches.length === 0,
    matches,
    suggestion: matches.length ? "請使用未涉及既有 IP 的原創名稱" : undefined,
  };
}
```

阻擋訊息 4 語系（zh-TW / zh-CN / en / ja），由 i18n 提供。

## 5. 下架 / 恢復 / Repeat Infringer

```typescript
// notice email 確認後（狀態轉 received、存檔），下架開始：
//   先把 affectedCIDs（內容 CID）加入下架集合（§5.1）；
//   列舉 Cluster 上保存這些內容的全部 pin，從 provider 自己的 pin metadata 保存各筆的可信上傳者與最小計量
//   metadata，新增的記為 withdrawn，存檔；
//   再逐筆 cluster unpin（Cluster 回應 CID 不在 pinset 時視為已取消），每筆之後同步
//   QuotaLedger.recordUnpin；全部取消後移除配額帳中保存這些內容的其他根，才轉 taken_down；
//   失敗時保持 received，由每日 sweep 重試，不把單一 provider 決定寫帳本或全域 client gate。

// 反通知通過身分關卡後：acceptedAt 固定一次；完整法律 payload 私密轉寄 claimant；
//   轉寄暫時失敗只重試 delivery，不改 acceptedAt 或期限。
//   restorationEligibleAt = +13 工作日，waitingPeriodEndDate = +14 工作日；週末與設定的假日不計。
//   sweep 自第 13 工作日起、未被 hold 時解除法律阻擋；最晚不得超過第 14 工作日；
//   解除法律阻擋與各作品 pin 的恢復分開進行，各作品 pin 由恢復排程器逐一恢復（§5.3）。

// Repeat Infringer（REPEAT_INFRINGER_THRESHOLD，pinning 維運政策常數、非治理 config）：
//   計數為可信上傳者含該 peer、狀態為 taken_down 的 notice 數，一張 notice 對它的每位可信上傳者各計一次；達門檻 → 該 pinning 節點拒 pin 該創作者新上傳
//   （DMCA safe harbor §512(i) 累犯終止政策；不動 client、不動帳本、不動信譽）
```

常數值只由 [protocol.md §5](../程式參數/protocol.md#5-protocolledger鏈與多簽) 定義。

Provider unpin 表示立即停止自己控制的供應與保留；Kubo blocks 若仍被其他 pin／DAG 參照不得
逐 block 強刪，待 repo GC 在無引用時安全清除。玩家本機 cache 仍依容量自然淘汰，其他獨立
provider 各自負責。這是供應責任邊界，不保證網路上所有副本消失。

案件保存的 pin metadata 是 provider-local 操作資料，不新增 uploader 聯絡資訊，也不進公開
inbox／透明度 API。多筆下架部分成功後的重試必須 merge 案卷已記下的 pin，不得因已 unpin 的 pin
查無 Cluster record 而覆寫遺失。恢復保留每件作品原 category 與 source，沒有取消的請求者依各自的配額分別放回；放不下的留在案卷，依
[§5.3](#53-恢復法律狀態與資源狀態) 的間隔重試，其他請求者與其他筆照常恢復，不寫零計量 metadata。

**一筆 pin 保存的內容**：pin metadata 的 `content`；沒有這個欄位時為 pin 自身的 CID。下架只比對這個值：內容 CID 恰為另一件作品內容其中一個
區塊時，那件作品不受影響。下架由 Cluster 的列表與配額帳找出保存同一內容的 CID，再逐筆取得該 CID 的記錄變更權
（[pinning-service.md §2.2](pinning-service.md#22-請求者集合)）、讀出 Cluster 當下的記錄存進案卷；讀取時已沒有記錄的 CID 不列入。

**跨案件的承接**：每次執行下架（含巡檢的重試）時，除了 Cluster 目前的 pin，案卷也併入其他 notice 記下的同內容 pin：先是目前在下架集合中
擋住該內容的案件記下的 pin，再來是其他案件中等待下一次恢復嘗試的 pin；同類中建立時間較晚的案件在前。承接的請求者只有還要放回的，請求已全部
取消的 pin 不承接。同一個 pin 的 CID 在案卷只有一筆，以案卷已有的優先，其次是 Cluster 的記錄，再來依上述順序；先到的一筆沒有完整 metadata、
請求沒有全部取消而後到的有完整 metadata 時，取後到的上傳者與 metadata。

**權利人訴訟通知（`hold`）＝帶外人工驗核**：反通知受理時系統寄信告知原權利人期限與
攔停方式。權利人若已提起訴訟，將可識別的法院行動資料寄至該 provider 私有維運信箱；
營運者驗核後以 admin `hold` 保存聯邦法院或 CCB 程序種類、案件 reference 與收件時間；程序
失效或結束時以 `release_hold` 明確解除。不開公開 hold API，避免任意提交者
無限期阻擋恢復；無有效 hold 時 sweep 自動恢復，所有人工動作寫 `decisionLog`。

對應 [版權.md §6.5](../版權.md)（每次成立 = 下架 + 通知；≥ 3 = pinning 拒服務；全程不動信譽）。

### 5.1 下架期間的內容

provider 在記憶體維護下架期間的內容 CID 集合，每個內容 CID 記下擋住它的 notice：

- **〔UGC-R-007〕** notice 的狀態為 `received`（信箱已確認、下架已開始，取消 pin 進行中或待 sweep 重試）或 `taken_down`（下架完成，含有 hold 的
  案件）時，它的 `affectedCIDs` 在集合內。反通知不擋任何內容。
- 下架開始時先把內容 CID 加入集合，再列舉與取消 pin。
- notice 轉為 `restored_after_counter` 或 `rejected_by_admin` 並存檔成功後，解除這張案件對其內容的阻擋；同一份內容被多張 notice
  擋住時，全部解除才移出集合。
- `DMCA_ENABLE` 開啟時，服務啟動時由案卷重建集合，排在 DMCA 巡檢、checkpoint 追蹤與管理 API 開始收件之前；讀不出案卷時服務啟動
  失敗。`DMCA_ENABLE` 關閉時集合為空。

內容在集合內的作品，包括下架期間才上傳的作品：

- **〔UGC-R-008〕** 管理 API 的 `/pin` 在仲裁黑名單（`BLACKLISTED`）的檢查之後回 403 `DMCA_TAKEN_DOWN`，不分 signer 與 category；pin 通過確認後、配額提交之前再查一次，命中時不入帳：
  寫入前 Cluster 沒有記錄時取消這次 pin，已有記錄時寫回寫入前的內容、由下架流程取消（[pinning-service.md §2](pinning-service.md#2-管理-api)）。被拒的請求不記進案卷，解除之後由作者重新要求保存；
  複查命中而取消或寫回沒有成功時回 504 `PIN_TIMEOUT`，留下的 pin 由下架期間的巡檢或 reconcile 補進案卷後取消。
- checkpoint reconcile 不 pin 這些內容；Cluster 現況中有保存這些內容的 pin 時，先重讀 Cluster 的記錄，補進擋住該內容的每一張案卷、記為
  `withdrawn`，存檔後才取消並同步配額帳（[pinning-service.md §9](pinning-service.md#9-下架與拒服務黑名單--dmca政策權威-dmcamd-5--moderationmd)）。
  補進案卷失敗時不取消、記警告，由下一次 reconcile 或巡檢再處理；補進案卷期間下架已解除時不取消。
- UGC block 讀取 `GET /api/ugc/<root>/blocks/<cid>` 不供應保存這些內容的 root，回 404。
- 每日巡檢對狀態為 `received` 的 notice 重新執行下架；對 `taken_down` 的 notice 列舉 Cluster 上保存其內容的 pin，補進案卷後取消並同步配額帳。

**下架期間的取消**：請求者在下架期間與恢復完成之前都可以用 `/unpin` 取消自己那一筆（[pinning-service.md §2.2](pinning-service.md#22-請求者集合)）。

- 取消時，每一張 notice 記下的這個作品 CID，凡是下架中或還在等待下一次恢復嘗試的，都從案卷移除他；存檔後回 200，恢復時不放回他。
- `source` 為 `api` 的 pin 移除最後一位請求者時，這筆標為 `cancelled`、不恢復：恢復中的轉為 `unrestorable`（`requests-cancelled`），下架中的在解除
  法律阻擋時轉。
- 白名單成員取消整件時，移除案卷裡這個作品 CID 的全部請求者，這筆標為 `cancelled`、不恢復，`source` 為 `auto` 時相同。
- 作品已恢復保存、請求者在 `waiting` 的，移除後沒有人在等待時維持 `restored`，沒有下一次嘗試。
- Cluster 記錄的 `signers` 與案卷裡等待放回的請求者都沒有這位 signer 時，回 403 `NOT_AUTHORIZED`。
- 取消不改變案卷的 `uploader`：Repeat Infringer 的計數、收件匣與反通知的可信上傳者維持下架時的判定。

### 5.2 同一案件的操作順序

同一案件（一張 notice 與以它為 `originalNoticeId` 的反通知）的下列操作依序執行：

- 提交通知後記錄確認信的寄送時刻；
- 信箱確認；
- 反通知的受理，以及營運者對反通知的身分裁決；
- 營運者裁決；
- 巡檢中的下架重試、已下架案件的 Cluster 確認、自動恢復、反通知向權利人轉寄的重試，以及未確認案件的清除；
- 恢復排程器對自動恢復的再試，以及各作品 pin 的恢復嘗試；
- 把 reconcile 在下架期間發現的 pin 補進案卷；
- 請求者取消時，從案卷移除他；
- 已結舊案的歸檔抹除。

每個操作開始時重新讀取案卷，依當時的狀態判斷是否仍適用。

寄信不占用案件的順序，信件寄送期間同一案件的其他操作照常進行：信箱確認與下架重試在案卷存檔、釋放順序之後寄送營運者通知。反通知向權利人的
轉寄分三步：輪到案件時把嘗試次數存進案卷；釋放順序後寄出；再次輪到案件時重新讀取反通知，寫入結果與下一次重試的時刻。同一張反通知同時只有
一次轉寄。

取得順序固定：先輪到案件，再取得 CID 的記錄變更權；持有記錄變更權時不等待案件。取消因此分兩步：持有記錄變更權時登記取消、更新 Cluster 的
記錄，釋放之後逐案更新案卷。登記期間，恢復嘗試不放回這位請求者，他自己對同一 CID 的 `/pin` 回 507 `in-flight`，新的下架不從其他案卷承接他；
逐案更新結束後結束登記，存檔失敗時相同；請求者重送 `/unpin` 即再次取消。

### 5.3 恢復：法律狀態與資源狀態

案件的法律狀態（`status`）與各作品 pin 的資源狀態（`pinsByContent` 各筆的 `resource`）分開記錄。內容 CID 與案件層級的資源狀態由各筆
作品 pin 算出，不另外保存。

**解除法律阻擋**：恢復條件成立時，provider 解除案件的法律阻擋。

- 自動恢復：DMCA 巡檢（服務啟動時一次，之後每日）對狀態為 `taken_down`、已有反通知等待期、沒有 hold 的 notice，在
  `restorationEligibleAt`（沒有時為 `waitingPeriodEndDate`）已到時解除；`decisionLog` 的 `operatorId` 為 `system:auto-restore`。
- 營運者 `restore`：只接受 `taken_down` 的 notice（[§2](#2-後端-api) 裁決狀態機）。

解除時案件轉為 `restored_after_counter`，`decisionLog` 附加一筆 `restore`，案卷記下的每一筆作品 pin 的資源狀態記為 `restoring`（`restoreAttempts`
為 0、`retryReason` 為 `not-attempted`、下一次嘗試時刻為當下），請求已全部取消的記為 `unrestorable`（`requests-cancelled`），一起存檔；存檔成功後才解除這張案件在下架集合的阻擋，再由恢復
排程器進行各作品 pin 的恢復。存檔失敗時案件維持 `taken_down`，集合維持阻擋。營運者 `restore` 在法律狀態與各作品 pin 的 `restoring`
一起存檔後回應，回應為重新讀取的單案詳情。各作品 pin 的恢復結果不改變案件的法律狀態。Repeat Infringer 的計數只計狀態為 `taken_down` 的案件。

**依請求者分別恢復**：每位請求者的個人配額只決定他自己那一筆。

- 有一位以上的請求者放得下時即恢復保存作品，資源狀態為 `restored`；`source` 為 `auto` 的作品不需要請求者即恢復。
- 放不下的請求者列在案卷的 `waiting`，依重試間隔再嘗試；之後的嘗試只處理他們。Cluster 有該作品的記錄時，資源狀態維持 `restored`。
- Cluster 已有該作品的記錄而請求者不齊時（下方第 4 步），本機沒有內容也不移除要放回的請求者：他們加入記錄，或留在 `waiting`。
- 放回後的 `signers` 依案卷保存的順序。

**資源狀態**（每一筆作品 pin；表中的 CID 指這筆 pin 的 CID，即作品 CID）：

| 狀態 | 意義 | 終態 |
| --- | --- | --- |
| `withdrawn` | 下架開始時，或下架期間補進案卷時記錄的狀態 | 否 |
| `restoring` | 法律阻擋已解除，恢復未完成；排程器在 `nextAttemptAt` 嘗試 | 否 |
| `restored` | 已恢復供應。`repinned`：恢復嘗試完成入帳，包括把案卷的請求者併入 Cluster 既有的記錄；`already-pinned`：沿用 Cluster 上既有的 pin 記錄、不入帳（判定見下方第 4 至 7 步） | 有 `waiting` 時否，其餘是 |
| `absent` | 無法由本機恢復：Kubo 回報有塊不在本機（`not-found-locally`），或內容不合格（`invalid-content`） | 是 |
| `unrestorable` | 案卷沒有保存該 CID 完整的 pin metadata（`pin-metadata-missing`）、請求已全部取消（`requests-cancelled`），或作品 CID 在仲裁黑名單（`blacklisted`） | 是 |

```typescript
type DmcaCidResourceStatus = "withdrawn" | "restoring" | "restored" | "absent" | "unrestorable";
interface DmcaCidResource {
  status: DmcaCidResourceStatus;
  updatedAt; // 狀態最後一次變更或嘗試的時刻
  statusChangedAt; // 狀態最後一次改變的時刻；嘗試之後狀態不變時維持原值
  restoreAttempts; // 已進行的恢復嘗試次數；withdrawn 時為 0
  nextAttemptAt?; // restoring，或 restored 而有 waiting 時，下一次嘗試的時刻
  retryReason?: // 有 nextAttemptAt 時，最近一次嘗試沒有完成的原因
    | "not-attempted" // 解除法律阻擋後、第一次嘗試之前
    | "blocked-by-other-notice" // 仍在其他 notice 的下架期間
    | "work-retired" // 節點帳本記作品為退役
    | "pin-record-check-failed" // 查詢 Cluster 的 pin 記錄失敗
    | "pin-record-incomplete" // Cluster 的記錄沒有配額檢查要用的資料，本機也沒有完整的內容（判定見下方第 6 步）
    | "content-check-failed" // 從本機 Kubo 量測內容時發生「不在本機」以外的錯誤
    | "quota-rejected" // 有請求者的個人配額放不下，或配額保留被拒（判定見下方第 5 至 7 步）
    | "pin-failed" // Cluster pin 失敗、沒有通過確認，或入帳失敗
    | "pin-cancel-failed"; // 量測確定無法由本機恢復，取消未入帳的 pin 失敗（判定見下方第 6 步）
  outcome?: // restored、absent 與 unrestorable 的結果
    | "repinned"
    | "already-pinned"
    | "not-found-locally"
    | "invalid-content"
    | "pin-metadata-missing"
    | "requests-cancelled" // 請求已全部取消
    | "blacklisted"; // 作品 CID 在仲裁黑名單
}
type DmcaResourceAvailability = "withdrawn" | "restoring" | "available" | "partial" | "missing";
```

**內容 CID 的資源狀態**：取它的各筆作品 pin 中，依 `withdrawn`、`restoring`、`restored`、`absent`、`unrestorable` 的順序第一個出現的狀態；
`retryReason`、`outcome` 與最早的 `nextAttemptAt` 取自該狀態的 pin，`updatedAt`、`statusChangedAt` 與 `restoreAttempts` 取全部作品 pin 的
最大值。沒有任何作品 pin 的內容，在案件為 `restored_after_counter` 時為 `unrestorable`（`pin-metadata-missing`），其餘時候為 `withdrawn`。

**〔UGC-R-009〕** **彙總**：案件的 `resourceAvailability` 由案卷的每一筆作品 pin 與沒有任何作品 pin 的內容的資源狀態判定，收件匣 entry 以該上傳者各內容 CID 的資源狀態判定。下列條件
依序檢查，取第一個成立者：有 `withdrawn` → `withdrawn`；有 `restoring` → `restoring`；全部為 `restored` → `available`；沒有任何
`restored` → `missing`；其餘 → `partial`。案卷沒有資源狀態（下架開始之前、反通知）時沒有 `resourceAvailability`。

**恢復排程器**：

- 計時器在下列時點對準下一次的時刻：解除法律阻擋之後對準當下；服務啟動時與每次每日巡檢之後依案卷對準；每一輪結束時依案卷與
  待重試的項目重新對準；存檔失敗而延後時對準延後的時刻。計時器每次等待至少 1 秒、至多 1 小時。
- 同一時間只進行一輪。一輪進行中要求的對準時刻記下其中最早者，這一輪結束時與依案卷算出的時刻（讀取案卷失敗時為退避後的時刻）
  取較早者對準。
- 每一輪先再試已到再試時刻的自動恢復，再對已到下一次嘗試時刻的作品 pin（`restoring`，或 `restored` 而有 `waiting`）各嘗試一次；同一案件依
  [§5.2](#52-同一案件的操作順序) 依序處理，同一作品 CID 的恢復嘗試依序進行。
- 一次嘗試沒有完成時，該筆作品 pin 維持原來的狀態，記下原因與下一次嘗試時刻；下一次嘗試時刻為這次嘗試結束時加上重試間隔，
  重試間隔自 30 秒起每次加倍、上限 1 小時，沒有次數上限。
- 自動恢復的法律狀態存檔失敗時，案件維持 `taken_down`，由計時器依同一退避間隔（依連續失敗次數）再試；每日巡檢也照常處理。
- 一個案件的資源狀態存檔失敗時，依同一退避間隔（依連續失敗次數）再處理這個案件。
- 一輪讀取案卷失敗時，計時器依同一退避間隔（依連續失敗次數）再對準。
- 存檔失敗而延後的資源狀態，與存檔失敗待重試的自動恢復，都只存在記憶體。服務重新啟動後依案卷重做：自動恢復由啟動時的巡檢
  再處理；資源狀態以案卷記載的狀態再嘗試，這時記憶體中已是 `restored`（`repinned`）的 CID 可能判定為 `already-pinned`，
  記憶體中為 `restoring` 的 CID，嘗試次數從案卷記載的次數接著計，不含沒存進案卷的那幾次。

**一次恢復嘗試的判定順序**（CID 指這筆作品 pin 的 CID）：

1. 案卷沒有保存該 CID 的 pin metadata → `unrestorable`（`pin-metadata-missing`）；該 CID 在仲裁黑名單 → `unrestorable`（`blacklisted`）。
   `restored` 而有 `waiting` 的 pin 相同：轉為 `unrestorable`，等待中的請求者停止放回。
2. 它的內容 CID 在下架集合內（有其他 notice 在下架期間）→ 維持 `restoring`（`blocked-by-other-notice`）；節點帳本記該作品為退役 → 維持
   `restoring`（`work-retired`），不放回、不計費，取消退役之後由重試放回（[pinning-service.md §8](pinning-service.md#8-p5ugc-退役自動-unpin)）。
3. 保存的 pin metadata 不完整 → `unrestorable`（`pin-metadata-missing`）。完整是指：`category` 為字串；`source` 為 `api` 或
   `auto`；`logicalSizeBytes` 為 0 以上的安全整數；`signers` 為字串陣列；`source` 為 `api` 時 `signers` 至少一位。
   這次要放回的請求者為 `waiting`，沒有 `waiting` 時為保存的 `signers`；兩者都扣除正在取消的（[§5.2](#52-同一案件的操作順序)）。扣除後沒有要放回的
   請求者而 `source` 為 `api`，或正在取消整件時，結束這次嘗試，案卷由取消更新。
4. 查 Cluster 的 pin 記錄：查詢失敗 → 維持 `restoring`（`pin-record-check-failed`）；沒有記錄 → 往下判定；有記錄時依序取第一個成立者：
   - 配額帳沒有該 CID，記錄的 source、category 與案卷保存的相同，而且記錄的請求者都在案卷保存的請求者之中 → **未入帳**，往下判定。
     配額帳沒有該 CID，記錄帶等待確認的標記或正等待背景取消（[pinning-service.md §6](pinning-service.md#6-配額與-rate-limit)）時同樣是未入帳，記錄的請求者不沿用。
   - 記錄的 `signers` 有要放回的全部請求者 → **已恢復**：`restored`（`already-pinned`），不入帳。
   - 其餘 → **請求者不齊**，往下判定。記錄帶 `logicalSizeBytes` 與 `content`、配額帳已有該 CID、且 Cluster 回報已 pin 時為**可直接加入**：和 `/pin` 加入請求者相同
     （[pinning-service.md §2.2](pinning-service.md#22-請求者集合)），以記錄的 `logicalSizeBytes` 檢查配額，不讀內容，略過第 5 步；第 6 步再查時記錄變成要量測的情形，才進行第 5 步。
5. 從本機 Kubo 以離線語意讀取並量測完整 DAG，不從網路抓取：內容完整 → 往下判定；有塊不在本機（`not-found-locally`）或內容不合格
   （`invalid-content`）→ **本機沒有內容**，往下判定；其他錯誤 → 維持 `restoring`（`content-check-failed`）。本機沒有內容而同一 CID 已有進行中的
   配額保留 → 維持 `restoring`（`quota-rejected`）。
6. 取得該 CID 的記錄變更權，持有到這次嘗試結束；再扣除一次正在取消的請求者，並再查一次 Cluster 的 pin 記錄，依第 4 步判定：查詢失敗
   → 維持 `restoring`（`pin-record-check-failed`）；已恢復 → `restored`（`already-pinned`）；可直接加入 → 第 7 步。本機沒有內容時，其餘情形在這一步結束：
   - 請求者不齊 → 維持 Cluster 的記錄，轉 `restored`（`already-pinned`），記錄缺少的請求者列入 `waiting`（`pin-record-incomplete`）。
   - 沒有記錄 → `absent`（`not-found-locally` 或 `invalid-content`）。
   - 未入帳 → 取得該 CID 的配額保留後取消該 CID 的 pin、同步配額帳，取消成功 → `absent`，取消失敗 → 維持 `restoring`（`pin-cancel-failed`）。這個保留
     不計用量、不做容量判定，持有期間一般 `/pin` 與 reconcile 對同一 CID 回 `in-flight`；配額帳不可用時也能取得。同一 CID 已有進行中的保留 → 維持
     `restoring`（`quota-rejected`），不取消。
7. 以量測結果（可直接加入時為記錄的 `logicalSizeBytes`）逐一檢查要放回的請求者的 pin 數與容量上限，請求者不齊時略過記錄已有的請求者；放不下的列入 `waiting`。請求者不齊而沒有人放得下
   → `restored`（`already-pinned`）；其餘情形 `source` 為 `api` 而沒有人放得下 → 維持 `restoring`（`quota-rejected`）。以放得下的請求者保留配額：配額帳
   不可用、同一 CID 已有進行中的保留，或超過 provider 全域容量上限 → 維持 `restoring`（`quota-rejected`）。
8. 呼叫 Cluster pin，`signers` 為放得下的請求者與記錄已有、不在 `waiting` 的請求者，案卷保存的依保存的順序在前、記錄的其他請求者在後。沒有記錄時以
   保存的 category、source 與量測的 logical、作品的內容 CID 寫入；有記錄時保留記錄的 category 與 source。以本機內容量測的，之後確認 pin 完成；沒有記錄或未入帳時依新的 pin 以 `unconfirmed` 為 `true` 寫入，通過後寫入 `false`（[pinning-service.md §6](pinning-service.md#6-配額與-rate-limit)）。Cluster pin 失敗或沒有通過確認 → 維持 `restoring`（`pin-failed`）；
   請求者不齊時 pin 維持、配額帳依 Cluster 的記錄更新，其餘取消該 CID 的 pin、同步配額帳。
9. 入帳之前再以內容 CID 查一次下架集合、以該 CID 查一次仲裁黑名單與節點帳本的退役：內容在下架集合 → 維持 `restoring`（`blocked-by-other-notice`）；該 CID 在
   黑名單 → `unrestorable`（`blacklisted`）；作品退役 → 維持 `restoring`（`work-retired`）。請求者不齊時由擋住該內容的案件或 reconcile 的清理取消整筆，其餘取消該 CID 的 pin、同步配額帳。
10. 入帳：成功 → `restored`（`repinned`）；失敗 → 維持 `restoring`（`pin-failed`）；請求者不齊時 pin 維持，其餘取消該 CID 的
    pin、同步配額帳。

一次嘗試沒有完成、而該 CID 這時在仲裁黑名單時，結果為 `unrestorable`（`blacklisted`），重試到此結束。

轉為 `restored` 而有 `waiting` 時，記下原因（個人配額放不下為 `quota-rejected`，第 6 步為 `pin-record-incomplete`）與下一次嘗試時刻。`restored` 的 pin 再次嘗試時，上述「維持 `restoring`」為維持
`restored` 與 `waiting`，並記下該原因。

「有塊不在本機」的判定：Kubo 以離線語意讀取區塊（`block/get` 帶 `offline=true`）時回 HTTP 500，而且回應本體 JSON 的 `Message`
欄位以 `block was not found locally` 開頭。這個判定依據部署釘選的 Kubo v0.42.0 對本機不存在區塊的回應形式。

## 6. 營運者聲明與安全港邊界

公版實作只提供可配置流程，不替任何營運者向 US Copyright Office 登記或判斷其是否符合
17 U.S.C. §512。`GET /provider` 的 `designated_agent_registration` 只允許
`not-declared`／`registered` 自述；`safe_harbor_eligibility` 固定 `not-asserted`。未登記者仍可
盡量依通知、反通知、累犯政策、私有案卷與時限處理自己控制的供應，但不得把公版功能當成
安全港保證。若營運者日後自行主張安全港，應自行確認當時法律、完成必要登記及公開聯絡資訊，
並承擔續期與案件處理義務；主 repo 不設官方代理人或共同信箱。

## 7. DMCA Policy 全文

存 `legal/dmca-policy.md`（8 段：介紹 / 平台性質(去中心化 P2P) / 責任邊界(僅自有索引) / Notice / Counter-Notice / Repeat Infringer / 透明度 / 修訂歷史）；4 語系於 `/legal/dmca-policy.{lang}.md`。
