---
id: D-20261209-01
date: 2026-12-09
status: accepted
supersedes: []
superseded_by: null
amends: ["D-20260720-01"]
domains: ["版本部署"]
sources: ["2026-12-09 ─ pinning 管理 API 的 pin 與 unpin 以 canonical CID 字串判定"]
files: ["程式架構/pinning-service.md", "程式架構/interfaces.md"]
vectors: []
deprecates: []
---

# D-20261209-01｜pinning 管理 API 的 pin 與 unpin 以 canonical CID 字串判定

## 背景與驅動力

pinning 管理 API 的 `/pin`、`/unpin` 以簽章 payload 帶 `cid`，簽章涵蓋整個 payload。帳本事件 schema 的內容 CID 欄位以
[ledger-admission.md](../程式架構/ledger-admission.md) LEDGER-R-125 定義的 canonical 字串承載 CID；管理 API 的 `cid` 與帳本事件的
CID 欄位使用同一種字串表示，client 與 pinning 服務對同一個請求套用同一個判定。

## 考慮過的選項

（流水帳未記錄替代方案；本決策以修正形式成立。）

## 決定

- `/pin`、`/unpin` payload 的 `cid` 必須是 CIDv1 的 canonical base32 字串、至多 256 字元，不限 codec 與雜湊；判定與事件 schema
  的內容 CID 欄位相同。不符合時，請求在簽章請求的驗證中以 403 `SIG_INVALID` 拒絕。
- 伺服器不正規化 `cid`。這項判定與 payload 的欄位形狀一起檢查，排在時戳窗、nonce 重放檢查與簽章核對之前。
- client 的 pinning provider 在簽章與送出之前以同一判定檢查 `cid`，不合格時在本地回 `invalid-cid`，不送出請求。
- LEDGER-R-125 本身不變；管理 API 以引用方式使用它定義的 canonical 字串。

現況規格：[pinning-service.md](../程式架構/pinning-service.md) 第 2 節；[interfaces.md](../程式架構/interfaces.md) 第 7 節。

## 後果與影響

- 簽署端要送出 pin 或 unpin，`cid` 必須先是 CIDv1 的 canonical base32 字串。
- client 對不合格的 `cid` 不發出 HTTP 請求，呼叫端得到 `invalid-cid`。
- 修訂 [D-20260720-01](D-20260720-01-pinning架構A-prime.md)：簽章 payload 的 `cid` 以本決策的判定為準。
