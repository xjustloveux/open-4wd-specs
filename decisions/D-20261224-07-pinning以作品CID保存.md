---
id: D-20261224-07
date: 2026-12-24
status: accepted
supersedes: []
superseded_by: null
amends: ["D-20260804-02"]
domains: ["UGC版權", "版本部署"]
sources: ["2026-12-24 ─ pinning 以作品 CID 保存"]
files: ["程式架構/pinning-service.md", "程式架構/dmca.md", "部署資訊/open-4wd-pinning.md"]
vectors: []
deprecates: []
---

# D-20261224-07｜pinning 以作品 CID 保存

> **2026-12-25 關聯追補**：client 的保存請求收到 422 `INVALID_WORK` 時結束，見
> [D-20261225-06](D-20261225-06-作品不合格時結束保存請求.md)。一件作品的 pin 記錄每位請求者，見
> [D-20261225-10](D-20261225-10-作品pin記錄每位請求者.md)。

## 背景與驅動力

[D-20261224-05](D-20261224-05-作品CID由作者與內容決定.md) 以作品 CID 指稱上鏈作品，client 的保存請求只帶作品 CID
（[D-20261224-06](D-20261224-06-由作品CID取檔並以作品CID保存與分享.md)）。兩件作品可以指向同一份內容，節點需要以作品為單位保存、記帳與取消。

## 考慮過的選項

- pin 的單位：(甲) 作品 CID 的遞迴 pin，涵蓋作品根區塊與內容；(乙) 作品根與內容分開 pin，另計內容的引用數。Kubo 的 GC 依遞迴 pin 的
  可達性保留區塊，甲不需要引用計數。採甲。
- 作品的辨識：(甲) 由根區塊的位元組解出；(乙) 由 pin metadata 標示種類。乙在 metadata 缺漏時量不出同一個結果。採甲。
- `/pin` 接受的根：(甲) 只接受作品 CID；(乙) 同時接受內容 CID。乙會有兩種記帳單位。採甲。
- 作品不合格的回應：(甲) 422 `INVALID_WORK`；(乙) 沿用 504 `PIN_TIMEOUT`。內容已核對過雜湊的不合格，重送結果相同，與取不到區塊分開回報。採甲。

## 決定

- `/pin` 的 `cid` 是作品 CID。服務驗證作品根區塊、與本機帳本紀錄比對（有紀錄時）、逐塊驗證內容之後，以作品 CID 送出一筆遞迴 pin；
  作品不合格或與紀錄不同時回 422 `INVALID_WORK`，不 pin 也不入帳。
- pin、擁有者、配額、退役、黑名單、DMCA 執行器的取消與 UGC 讀取的 root 都以作品 CID 為鍵。取消一件作品只取消該作品 CID 的 pin。
- 配額的件數與 logical 以每件作品的完整 DAG 計，含作品根區塊；provider-global 以所有 pin 可達區塊的聯集計，共用的區塊計一次。
- Cluster metadata 新增 `content`，記錄由作品根區塊讀出的內容 CID。
- 內容的判定與 client 匯入的 profile 相同，包括 1 MiB 固定區塊與根區塊的標準編碼；內容可以含重複的區塊。

現況規格：[pinning-service.md](../程式架構/pinning-service.md) 第 2、6、8 節；[dmca.md](../程式架構/dmca.md) 第 3 節。

## 後果與影響

- 共用內容的兩件作品，一件的 pin 取消後可由另一件取得完整檔案。
- 同一份內容的第二件作品在 Kubo 只增加一個作品根區塊；在上傳者的配額計完整的量。
- 營運者的環境變數與資料目錄不變。
- 修訂 [D-20260804-02](D-20260804-02-canonical-multiblock-UGC.md)：provider 端 pin 與 block 讀取的 root 是作品 CID；內容的 UnixFS profile 維持。

## 定案紀錄

2026-12-24 依 [D-20261224-05](D-20261224-05-作品CID由作者與內容決定.md) 採用的「以作品 CID 記帳與分享」定案。
