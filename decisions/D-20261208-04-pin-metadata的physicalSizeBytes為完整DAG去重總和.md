---
id: D-20261208-04
date: 2026-12-08
status: accepted
supersedes: []
superseded_by: null
amends: ["D-20260804-03"]
domains: ["UGC版權", "版本部署"]
sources: ["2026-12-08 ─ pin metadata 的 physicalSizeBytes 為完整 DAG 逐塊實量的去重總和"]
files: ["程式架構/pinning-service.md", "程式架構/dmca.md"]
vectors: []
deprecates: []
---

# D-20261208-04｜pin metadata 的 physicalSizeBytes 為完整 DAG 去重總和

> **2026-12-09 關聯追補**：DMCA 恢復嘗試呼叫 Cluster pin 時重新量測完整 DAG，以量測結果寫入 metadata，見 [D-20261209-04](D-20261209-04-DMCA恢復的法律狀態與資源狀態分開並以排程重試.md)。

> **2026-12-20 關聯追補**：pin metadata 只帶 `logicalSizeBytes`，本檔所述 metadata 的 `physicalSizeBytes` 已移除；physical 只從配額帳入帳時的
> block 清單算出，管理 API 保留的 physical 以既有記錄的 `logicalSizeBytes` 加上 `sizeHintBytes`，見 [D-20261220-01](D-20261220-01-pin-metadata只帶logicalSizeBytes.md)。

## 背景與驅動力

pinning 服務把每個 root 的 `logicalSizeBytes` 與 `physicalSizeBytes` 寫進 Cluster pin metadata。provider-global 配額以所有 roots
引用的唯一 block 為權威（[pinning-service.md](../程式架構/pinning-service.md) 第 6 節），metadata 的 `physicalSizeBytes` 供診斷。
API pin、checkpoint reconcile 與 DMCA restore 三個入口都會寫入這個欄位，診斷時需要同一個 root 在三個入口、每次入帳都得到同一個值；
管理 API 的配額保留在搬運之前進行，需要一個不低於實量的上限。

## 考慮過的選項

（流水帳未記錄替代方案；本決策以修正形式成立。）

## 決定

- metadata `physicalSizeBytes` 是該 root 完整 DAG 逐塊實量依 CID 去重後的總和。這個值只取決於 DAG 本身，同一 root 不論入帳或
  重試幾次都相同；它供診斷，不作 provider-global 配額的權威。
- API pin、checkpoint reconcile 與 DMCA restore 以同一算法寫入；DMCA restore 重新量測完整 DAG 後寫入 `logicalSizeBytes` 與
  `physicalSizeBytes`。
- 管理 API 的配額保留量是提案的最壞情況：signer logical 為簽章的 `sizeHintBytes`，同一 signer 重送時只計超出配額帳中該 CID
  已入帳 logical 的部分；physical 為該 CID 的 Cluster pin metadata
  `physicalSizeBytes`（沒有記錄或記錄沒有這個值時為 0）加上 `sizeHintBytes`，provider-global 額度只計這個值超出配額帳中該 CID 已入帳值的部分。搬運後以完整 block 清單逐塊實量複查，實量的 logical 與
  physical 都不得超過保留量。

現況規格：[pinning-service.md](../程式架構/pinning-service.md) 第 6 節；[dmca.md](../程式架構/dmca.md) 第 3 節。

## 後果與影響

- 同一 root 的 `physicalSizeBytes` 不隨入口、入帳次數或 Kubo 事先已持有哪些 block 而不同。
- 同一 signer 重送已有記錄的 CID 時，physical 保留量是 Cluster pin metadata 的既有值加上 `sizeHintBytes`；保留在提交或失敗時釋放。
- 修訂 [D-20260804-03](D-20260804-03-Pinning邏輯實體配額與共同Admission.md)：pin metadata 記錄的 physical 為完整 DAG 去重總和，
  供診斷；provider-global 配額的權威見現況規格。
