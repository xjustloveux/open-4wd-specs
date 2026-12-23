---
id: D-20261208-03
date: 2026-12-08
status: accepted
supersedes: []
superseded_by: null
amends: ["D-20260731-04", "D-20261207-03"]
domains: ["共識帳本"]
sources: ["2026-12-08 ─ CID 的 canonical 字串以位元組重新編碼逐字比對"]
files: ["程式架構/ledger-admission.md", "程式架構/ledger-checkpoint.md", "程式架構/ledger.md", "程式架構/moderation.md", "程式架構/economy.md", "資料系統.md", "程式參數/protocol.md", "部署資訊/部署實際值與初始拓撲.md"]
vectors: []
deprecates: []
---

# D-20261208-03｜CID 的 canonical 字串以位元組重新編碼逐字比對

> **2026-12-24 關聯追補**：[D-20261224-01](D-20261224-01-仲裁輪次在檢查點成形時推進並由狀態記下結案內容.md) 修訂本檔：票的綁定值改為 `drawId`、`BlacklistEvent.triggeredBy` 改為案件 id，兩者
> 都不是 CID 欄位，不在 LEDGER-R-125 的欄位表內。

## 背景與驅動力

帳本在事件、檢查點本體與憑證、檢查點同步協定、初始檢查點證明與部署值中以字串承載 CID。這些欄位需要一份逐字的 canonical 定義，
並由 fold、准入、同步協定與部署檢查以同一個判定套用，使同一類欄位中的同一個 CID 只有一種被接受的字串形式。

## 考慮過的選項

（流水帳未記錄替代方案；本決策以明文化與統一判定的形式成立。）

## 決定

- canonical CID 字串是：字串逐字等於該 CID 的位元組以指定 multibase 編碼的標準寫法。內容 CID 用 base32（`b` 前綴、小寫字母表、
  不補 `=`），條目 hash 與帳本位址的 CID 段用 base58btc（CIDv1 為 `z` 前綴）。其他寫法不被接受。
- 各處共用同一個判定；CID 版本、codec 與雜湊的限制依各類欄位而定，逐項列在 [ledger-admission.md](../程式架構/ledger-admission.md) LEDGER-R-125。
- 部署檢查腳本以同一規則實作，與執行期驗證以共用向量核對。

現況規格：[ledger-admission.md](../程式架構/ledger-admission.md) LEDGER-R-125；[ledger-checkpoint.md](../程式架構/ledger-checkpoint.md)
LEDGER-R-037、R-101、R-106、R-112；[ledger.md](../程式架構/ledger.md) 第 10 節；[moderation.md](../程式架構/moderation.md) 的
`drawCheckpointCid`。

## 後果與影響

- fold 與准入共用同一份事件 schema，對同一事件的 CID 欄位判定相同。
- 修訂 [D-20260731-04](D-20260731-04-ledger-chain-identity貫穿邊界.md)：`chainId` 所用的「canonical CID segment」以本決策的
  canonical 字串定義。
- 修訂 [D-20261207-03](D-20261207-03-仲裁票綁定該輪抽籤檢查點.md)：綁定值格式「canonical CIDv1 字串」以本決策的 canonical 字串
  定義，仍不限 codec 與雜湊。
