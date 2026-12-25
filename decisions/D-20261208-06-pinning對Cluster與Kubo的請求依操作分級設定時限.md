---
id: D-20261208-06
date: 2026-12-08
status: accepted
supersedes: []
superseded_by: null
amends: []
domains: ["版本部署"]
sources: ["2026-12-08 ─ pinning 對 Cluster 與 Kubo 的請求依操作分級設定時限"]
files: ["程式架構/pinning-service.md"]
vectors: []
deprecates: []
---

# D-20261208-06｜pinning 對 Cluster 與 Kubo 的請求依操作分級設定時限

> **2026-12-25 關聯追補**：`GET /pins` 的時限由 [D-20261225-12](D-20261225-12-pin列表的時限以收到資料的間隔計.md) 修訂為連續沒有收到
> 回應資料的時間。

## 背景與驅動力

pinning 的 app 以 HTTP 呼叫 Cluster 與 Kubo 的 API：管理 API 的 pin／unpin、checkpoint reconcile、DMCA 流程、配額帳重建與
`GET /stats` 都依賴這些請求。每個請求需要在有限時間內得到結果，呼叫端（例如管理 API 的 pin 逾時）中止時，對 Cluster 與 Kubo 的
請求也要隨之結束。各操作的資料量不同：單一 block 的查詢與傳輸量小，`repo/stat` 與整份 pinset 的列舉隨資料量成長。

## 考慮過的選項

（流水帳未記錄替代方案；本決策以修正形式成立。）

## 決定

- app 對 Cluster 與 Kubo 的每個請求從送出到讀取回應本體都在內建時限內：Kubo `block/stat` 10 秒、`block/put` 與 `block/get` 30 秒、
  `repo/stat` 60 秒；Cluster 單筆操作與 `peers` 30 秒、`GET /pins` 120 秒。
- 時限與呼叫端的中止訊號合併，任一個先觸發就中止請求。時限到了即中止連線；這時仍在等回應，或在讀取需要內容的回應本體時，
  以點名服務、操作與時限的錯誤失敗。
- 不需要內容的回應本體（Cluster `pin`、`unpin` 的 2xx 回應、單一 CID 查詢的 404 回應與 Kubo `block/stat` 的回應）讀到結尾，
  狀態碼已到而本體在時限內讀不完時依狀態碼完成；其餘非 2xx 回應的本體在時限內讀不完時，以帶狀態碼的錯誤失敗。
- 時限不經設定調整。

現況規格：[pinning-service.md](../程式架構/pinning-service.md) 第 4 節。

## 後果與影響

- Cluster 或 Kubo 在時限內沒有回應，或需要內容的回應本體在時限內讀不完時，呼叫端得到點名服務、操作與時限的錯誤，依各自流程的
  失敗處置進行。
- 營運者無法以設定延長或縮短這些時限。
