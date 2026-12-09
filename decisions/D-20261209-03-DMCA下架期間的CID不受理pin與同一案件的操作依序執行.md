---
id: D-20261209-03
date: 2026-12-09
status: accepted
supersedes: []
superseded_by: null
amends: ["D-20260720-01", "D-20260803-04", "D-20260804-01", "D-20261209-02"]
domains: ["UGC版權"]
sources: ["2026-12-09 ─ DMCA 下架期間的 CID 不受理 pin，同一案件的操作依序執行"]
files: ["程式架構/dmca.md", "程式架構/pinning-service.md", "程式架構/interfaces.md", "流程/DMCA.md", "部署資訊/open-4wd-pinning.md"]
vectors: []
deprecates: []
---

# D-20261209-03｜DMCA 下架期間的 CID 不受理 pin 與同一案件的操作依序執行

## 背景與驅動力

DMCA 下架由 provider 執行；`/pin` 由管理 API 受理，自動 pin 由 checkpoint reconcile 進行，UGC block 由 root-scoped 讀取端點供應。
同一案件的 notice 與反通知由信箱確認、營運者裁決、每日巡檢與反通知的處理更新同一份案卷。

## 考慮過的選項

（流水帳未記錄替代方案；本決策以修正形式成立。）

## 決定

- provider 維護下架期間的 CID 集合。notice 的狀態為 `received`（信箱已確認、下架已開始，取消 pin 進行中或待 sweep 重試）或
  `taken_down` 時，它的 `affectedCIDs` 在集合內；反通知不擋 CID。notice 轉為 `restored_after_counter` 或 `rejected_by_admin` 並存檔
  成功後解除這張案件的阻擋；同一 CID 有多張 notice 時，全部解除才移出集合。
- `DMCA_ENABLE` 開啟時，服務啟動時由案卷重建集合，排在 DMCA 巡檢、checkpoint 追蹤與管理 API 開始收件之前；讀不出案卷時啟動失敗。
- 下架開始時先把 CID 加入集合，再逐 CID 取消 pin；Cluster 回應 CID 不在 pinset 時視為已取消。
- `/pin` 對集合內的 CID 回 403 `DMCA_TAKEN_DOWN`，不分 signer 與 category，檢查接在仲裁黑名單之後；`cluster.pin` 完成後、配額提交
  之前再查一次，命中時取消這次 pin、不入帳。
- checkpoint reconcile 不 pin 集合內的 CID；清理階段取消 Cluster 現況中這類 CID 的 pin，並同步配額帳。
- UGC block 讀取不供應以集合內 CID 為 root 的 block，回 404。
- 每日巡檢對仍為 `received` 的 notice 重新執行下架，對 `taken_down` 的 notice 逐 CID 確認 Cluster 沒有它的 pin，有則取消並同步
  配額帳。
- 下架通知的請求內容通過驗證之後，provider 依序檢查列出的 CID：屬於服務自動 pin 的內容時回 422 `service_managed_content`，暫時
  無法完成檢查時回 503 `content_check_unavailable`；兩者不建立案卷、不寄信。
- 同一案件（notice 與以它為 `originalNoticeId` 的反通知）的確認信寄送時刻的記錄、信箱確認、反通知的受理與身分裁決、營運者裁決、
  巡檢（下架重試、已下架案件的 Cluster 確認、自動恢復、反通知轉寄的重試、未確認案件的清除），以及恢復排程器的自動恢復再試與各
  CID 的恢復嘗試依序執行，每個操作開始時重新讀取案卷。
- client 的 pinning provider 在 403 回應本體恰為 `{ error: 'DMCA_TAKEN_DOWN' }` 時回 `dmca-taken-down`，其餘 403 回 `forbidden`；
  DMCA client 送出下架通知時，422 本體恰為 `{ error: 'service_managed_content' }` 回 `service-managed-content`，503 本體恰為
  `{ error: 'content_check_unavailable' }` 回 `content-check-unavailable`，本體不符時依狀態碼分類。

現況規格：[dmca.md](../程式架構/dmca.md) 第 1.1、2、5、5.1、5.2 節；[pinning-service.md](../程式架構/pinning-service.md) 第 2、6、9 節；
[interfaces.md](../程式架構/interfaces.md) 第 7 節；[DMCA.md](../流程/DMCA.md) 第 1 節；
[open-4wd-pinning.md](../部署資訊/open-4wd-pinning.md) 第 2 節。

## 後果與影響

- 下架期間的 CID 不經 `/pin` 與 checkpoint reconcile 重新 pin，UGC 讀取端點不供應它的 block；通過驗章、限流與授權，CID 不在仲裁黑名單的
  `/pin` 對這類 CID 得到 403 `DMCA_TAKEN_DOWN`。
- 列出服務自動 pin 內容的下架通知不留下案卷。
- 修訂 [D-20260720-01](D-20260720-01-pinning架構A-prime.md)：`/pin` 與 checkpoint reconcile 對下架期間的 CID 依本決策處理。
- 修訂 [D-20260803-04](D-20260803-04-Provider-scoped-DMCA與私有簽章收件匣.md)：下架期間的 CID 集合與同一案件操作的順序依本決策。
- 修訂 [D-20260804-01](D-20260804-01-Provider-root-scoped-UGC讀取.md)：root 在下架期間時，root-scoped 讀取不供應它的 block。
- 修訂 [D-20261209-02](D-20261209-02-DMCA收件的CID正規化與下架通知的請求內容驗證.md)：通過請求內容驗證的通知另依本決策檢查列出的
  CID。
