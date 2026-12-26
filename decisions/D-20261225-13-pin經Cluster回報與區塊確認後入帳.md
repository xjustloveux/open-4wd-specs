---
id: D-20261225-13
date: 2026-12-25
status: accepted
supersedes: []
superseded_by: null
amends: []
domains: ["版本部署", "UGC版權"]
sources: ["2026-12-25 ─ pin 的完成確認與恢復前的黑名單檢查"]
files: ["程式架構/pinning-service.md", "程式架構/dmca.md", "部署資訊/open-4wd-pinning.md"]
vectors: []
deprecates: []
---

# D-20261225-13｜pin 經 Cluster 回報與區塊確認後入帳

## 背景與驅動力

Cluster 的 `POST /pins/{cid}` 寫入共享狀態即回應，由 tracker 請 Kubo 遞迴 pin。Kubo 的 GC 保留由已完成的遞迴 pin 可達的區塊。
配額帳的一筆代表 provider 正在保存這件作品的全部區塊，重建時逐塊量測每一筆 pin；`/pin` 回 200 代表保存完成。

## 考慮過的選項

- (甲) 等 Cluster 回報已 pin，再逐塊確認都在本機，之後入帳並回 200；(乙) 寫入 Cluster 之後即入帳，區塊的保護由營運者執行 GC 的時機負責。
  採甲：入帳與 200 直接對應到受 pin 保護的完整內容，與 GC 的時機無關。
- 確認期間服務停止或取消失敗而留下的 pin：(甲) 以 Cluster metadata 的標記辨認，重建配額帳時取消；(乙) 重建時取消每一筆缺塊的 pin；
  (丙) 在本機另存待取消清單。採甲：標記與 pin 同時寫入，服務在任何時刻停止都認得出來，而通過過確認、只是暫時讀不到區塊的 pin 維持保存。

## 決定

- `/pin`、檢查點 reconcile 的自動 pin 與 DMCA 恢復，在 Cluster 收下 pin 之後查所連 peer 的本機狀態，回報 `pinned` 之後逐塊確認都在本機，
  通過才入帳。
- 等待有上限：`/pin` 計入這次請求的整體時限，其餘每筆 120 秒。
- 沒有通過時取消這次新建的記錄、移除帳目；寫入前已有的記錄維持。`/pin` 回 504 `PIN_TIMEOUT`，請求者可以重送；自動 pin 與 DMCA 恢復依各自的
  間隔重試。
- 新的 pin 以 `unconfirmed` 為 `true` 的 metadata 寫入，通過後以 `unconfirmed` 為 `false` 的 metadata 再寫入一次；讀取時只有 `true` 算帶標記。
  兩次寫入的差別是同一個欄位的值，Cluster 端的比較因此得到不同的 metadata。取消失敗的 pin 由背景依退避間隔重試；配額帳重建把帶標記的 pin
  取消且不載入，不帶標記而缺塊的 pin 維持，這次重建失敗。
- 加入請求者時所連 peer 回報已 pin 才加入，其餘照新的 pin 等待確認。
- 所連的 Cluster peer 必須保存每一筆 pin。
- UGC 區塊讀取時，Kubo 回報區塊不在本機回 404，其他 Kubo 錯誤回 503 `BLOCK_UNAVAILABLE`。

現況規格：[pinning-service.md](../程式架構/pinning-service.md) 第 2、6、7 節、[dmca.md](../程式架構/dmca.md) 第 5.3 節。

## 後果與影響

- `/pin` 的回應時間包含 Kubo 完成遞迴 pin 的時間；這段期間同一作品的取消與下架等確認結束後處理，至多 120 秒。
- 每筆新的 pin 對 Cluster 寫入兩次。
- 自架的 Cluster 須支援 `GET /pins/{cid}?local=true`。
- 時限與查詢間隔不經設定調整。

## 定案紀錄

2026-12-25 核對 Cluster 的寫入語意與 Kubo GC 的保留範圍後定案。
