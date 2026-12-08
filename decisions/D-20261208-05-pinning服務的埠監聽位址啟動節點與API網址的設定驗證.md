---
id: D-20261208-05
date: 2026-12-08
status: accepted
supersedes: []
superseded_by: null
amends: ["D-20261202-03"]
domains: ["版本部署"]
sources: ["2026-12-08 ─ pinning 服務的埠、監聽位址、啟動節點與 API 網址的設定驗證"]
files: ["部署資訊/open-4wd-pinning.md"]
vectors: []
deprecates: []
---

# D-20261208-05｜pinning 服務的埠、監聽位址、啟動節點與 API 網址的設定驗證

## 背景與驅動力

[D-20261202-03](D-20261202-03-pinning節點以部署的信任根開帳本並以簽章鏈啟動.md) 定下節點私鑰、監聽位址、啟動節點與資料目錄的
位置不合法時都屬於設定錯誤，在建立資料之前拒絕。pinning 服務只有 WebSocket 與 circuit relay 兩種傳輸，服務本身監聽明文
WebSocket；設定以環境變數、yaml 與預設值三層解析。每個設定項需要一份能在設定載入時判定的寫法，讓操作者在服務建立儲存或開始
監聽之前就得到點名變數的設定錯誤。

## 考慮過的選項

（流水帳未記錄替代方案；本決策以修正形式成立。）

## 決定

- `PORT`、`METRICS_PORT` 只接受由數字組成、0 到 65535 的值；0 表示由系統配發，實際的埠見啟動記錄。採用的值不合法即以設定錯誤
  （結束碼 3）結束，不退回下一層。yaml 的值是字串時，去除前後空白後只由數字組成才接受；是數值時依
  檔案中的原始寫法判定，只由數字組成的十進位寫法才接受，`0x1F90`、`1e3`、`8000.0` 這類寫法拒絕；其他型別的值拒絕。經別名或
  合併鍵帶入的值同樣依這些規則判定；合併鍵只在以 `%YAML 1.1` 宣告的檔案生效。這兩個埠留空、空字串或只有空白視為未設定。
- `LISTEN_WS` 每一項是 `/ip4` 或 `/ip6` 位址接 `/tcp/<埠>/ws`（服務監聽明文 WebSocket，TLS 由 ingress 或反向代理終止）、單獨的
  `/p2p-circuit`，或一個本身不含 `/p2p-circuit` 的合法中繼位址之後接 `/p2p-circuit`。
- `BOOTSTRAP` 每一項以可解析的 `/p2p/<PeerId>` 結尾，並含 `/ws`、`/wss` 或 `/p2p-circuit`。
- `CLUSTER_API_URL`、`KUBO_API_URL` 不帶帳號、密碼、query 或 fragment。
- deploy workflow 要求 `BOOTSTRAP` 有值（服務本身容許留空），對它只核對字元，位址結構與 PeerId 以服務啟動時的驗證為準。

現況規格：[open-4wd-pinning.md](../部署資訊/open-4wd-pinning.md) 第 3.2 節與第 3.5 節。

## 後果與影響

- 這些設定不合法時，服務在設定載入時以結束碼 3 結束，訊息點名變數、不回顯內容。
- 同一個埠的值不論寫在環境變數或 yaml，接受的寫法相同。
- 修訂 [D-20261202-03](D-20261202-03-pinning節點以部署的信任根開帳本並以簽章鏈啟動.md)：實作層決定中 `LISTEN_WS`、`BOOTSTRAP`
  的格式、`PORT` 的取值範圍與 `CLUSTER_API_URL`、`KUBO_API_URL` 的限制，以本決策的寫法為準；`METRICS_PORT` 適用與 `PORT` 相同的規則。
