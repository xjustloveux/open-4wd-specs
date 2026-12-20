---
id: D-20261220-01
date: 2026-12-20
status: accepted
supersedes: []
superseded_by: null
amends: ["D-20260804-03", "D-20261208-04"]
domains: ["UGC版權", "版本部署"]
sources: ["2026-12-20 ─ pin metadata 只帶 logicalSizeBytes"]
files: ["程式架構/pinning-service.md", "程式架構/dmca.md", "流程/DMCA.md"]
vectors: []
deprecates: []
---

# D-20261220-01｜pin metadata 只帶 logicalSizeBytes

## 背景與驅動力

pinning 服務寫進 Cluster pin metadata 的 `logicalSizeBytes` 與 `physicalSizeBytes`，在 API pin、checkpoint reconcile 與 DMCA restore
三個入口都是對同一批依 CID 去重的已走訪區塊加總，兩個值必定相同。provider-global 配額的權威是所有 roots 引用的唯一 block
（[pinning-service.md](../程式架構/pinning-service.md) 第 6 節），配額帳入帳時本來就持有完整 block 清單。

## 考慮過的選項

（流水帳未記錄替代方案；本決策以收斂形式成立。）

## 決定

- Cluster pin metadata 與 DMCA 案卷保存的 pin metadata 只帶一個大小欄位 `logicalSizeBytes`。
- 配額帳中每個 root 的 physical 量只從入帳時的 block 清單算出（依 CID 去重後的總和）；沒有逐塊實量時，以一個代表塊、用
  `logicalSizeBytes` 計入 provider-global 用量。
- 管理 API 的配額保留中，physical 為該 CID 既有 Cluster pin metadata 的 `logicalSizeBytes`（沒有記錄時為 0）加上簽章的
  `sizeHintBytes`；provider-global 額度只計這個值超出配額帳中該 CID 已入帳 physical 的部分。
- DMCA restore 重新量測完整 DAG 後，以量測的 logical 寫入 metadata，以量測的 block 清單計算保留的 physical。

現況規格：[pinning-service.md](../程式架構/pinning-service.md) 第 6 節；[dmca.md](../程式架構/dmca.md) 第 3 節與第 5.3 節。

## 後果與影響

- pin metadata 的大小欄位只有一個，三個入口寫入同一個值；physical 的權威只在配額帳的引用索引。
- DMCA 案卷判定保存的 pin metadata 是否完整時，只檢查 `logicalSizeBytes`。
- 修訂 [D-20261208-04](D-20261208-04-pin-metadata的physicalSizeBytes為完整DAG去重總和.md)：metadata 不帶 `physicalSizeBytes`，保留的 physical
  以既有記錄的 `logicalSizeBytes` 為底。
- 修訂 [D-20260804-03](D-20260804-03-Pinning邏輯實體配額與共同Admission.md)：pin metadata 只記 logical 計量，physical 由配額帳的
  block 清單計算。
