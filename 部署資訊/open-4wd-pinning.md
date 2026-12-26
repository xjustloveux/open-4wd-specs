---
type: deploy
domain: ["版本部署"]
summary: pinning 公版模板 repo 規格（TypeScript app＋kubo＋cluster）
authority: null
slug: null
---

# open-4wd-pinning 部署規格

> **本檔角色**：`open-4wd-pinning` 的 **repo 層規格** —— 目錄結構、部署變數 / secrets、CI/CD 管線、自架指南、維運 runbook。
> 服務**內部實作**（管理 API schema / Ed25519 授權 / IPFS Cluster 組態 / 檢查點訂閱 pin / 下架與拒服務）見 [程式架構/pinning-service.md](../程式架構/pinning-service.md)；部署政策見 [部署資訊.md §3](../部署資訊.md)。
> 共通部署模型只由 [部署資訊.md §1.1](../部署資訊.md) 定義。本 repo 的差異是提供 TypeScript
> app、config／manifests／CI，並發布 public GHCR image；帳本語意程式碼自主 repo 逐字 vendored。

> 初期 pinning、bootstrap 與 TURN 可共用同一台 server，但 repo、process/container、port／ 防火牆、資料卷與 secrets 邊界仍獨立；完整取捨見 [部署實際值與初始拓撲.md](部署實際值與初始拓撲.md)。

## 0. Fork 後手動一鍵部署（GKE）

公版隨附 dispatch-only `.github/workflows/deploy.yml`；只有 fork 明示設定
`DEPLOY_ENABLED=true` 才執行。公版沒有部署 secrets，不會產生官方 endpoint。

GitHub secrets、variables、條件必填關係與替代自架路徑只由
[§3.2](#32-維運者-fork-與替代自架路徑)／[§3.4](#34-genesis-one-shot-與維運腳本環境變數)
的變數表定義；本節只描述操作順序。

叢集前置：GKE、nginx ingress、cert-manager 與名為 `letsencrypt-prod` 的 ClusterIssuer；DNS 的
`DOMAIN` 指向 ingress。手動 Run workflow 後，流程在 checkout 外渲染全部 `REPLACE_` 佔位（渲染進範本的變數值含有 `REPLACE_` 時一律拒收），
apply Kubernetes Secret 與 kustomization，等待 rollout，再對 `https://DOMAIN` 跑 strict smoke；
失敗自動 rollout undo。Certificate 由 cert-manager 自動續期並寫入
`open4wd-pinning-tls`，nginx ingress 熱載，不重啟 app pod。

## 1. 定位與職責

- **獨立 pinning provider**：依營運者政策供應其持有的 IPFS 內容；UGC read/write、retention、
  legal 與 transparency 能力各自聲明。任一節點與 `LEDGER_PROVIDER_FAULT_DOMAINS_RECOMMENDED: 3`
  都只提供 best-effort 可得性觀測，不保證永久保存、持續上線或日後可恢復。
- **可選兼任**：libp2p bootstrap 節點（獨立登錄 community `bootstrap.json`）、DMCA notice 後端 API、帳本檢查點訂閱自動 pin、下架 / Repeat Infringer 拒服務執行點；這些能力彼此獨立宣告。
- 候選來源 = [interfaces.md §7](../程式架構/interfaces.md) `PinningProvider.source`：`manual` / `session` / `community`；來源不是信任層級，玩家設定頁自行新增、選擇與移除節點。
- 主 repo 不維護預設節點清單、不聚合成官方服務；節點可自願公開能力與透明度摘要，client 只對玩家已選節點讀取可用資料。
- 自建 `app` 映像與 `deploy/k8s/` manifests 須符合[資安規範.md §8](../資安規範.md) 容器安全基線；本 repo 是三顆 Template 中唯一發布 public image 者，基線在首次推 GHCR 前必須滿足。

## 2. Repo 目錄結構

```text
open-4wd-pinning/
├── core/
│   └── vendor/                   # 主 repo 逐字 vendored：ledger / bootstrap（組裝層）/ peer-discovery / key-manager ＋傳遞依賴（MANIFEST.json 記 sha256）
├── app/                          # main.ts（service 組合根）＋啟動與停機決策、採納通知到 reconcile 的接線
├── node/                         # Node 端 ports、libp2p runtime（ws listener / 自訂 DHT / 選配 relay）、identity 與帳本節點
├── subscriber/                   # 帳本檢查點採納 → reconcile：pin / 退役 unpin / 黑名單 / DMCA 下架期間的內容 / repeat-infringer（pinning-service.md §7–§9）
├── pinning/                      # kubo（block put）／cluster（pin / unpin / list）客戶端＋metadata 記帳與配額彙算
├── api/                          # /provider /stats /pin /unpin（schema 見 pinning-service.md §2）＋簽章 middleware＋rate limit
├── auth/                         # SignedPayload 驗章（vendored key-manager）＋授權：白名單 ∪ 信譽閾值（§3）
├── dmca/                         # provider-scoped notice／counter／簽章 inbox／Admin API／下架期間的內容 CID 集合／恢復排程
├── dmca/openapi.ts               # OpenAPI 3.1 契約；Swagger UI 選配且預設關閉
├── metrics/                      # Prometheus adapter＋no-op adapter；獨立 listener、預設關閉
├── config/
│   ├── config.example.yaml       # auth（authorized_signers / reputation_threshold）/ quotas / rate limit
│   └── service.json              # IPFS Cluster 組態模板（ipfs-cluster 標準檔名；pinning-service.md §4）
├── scripts/                      # vendor-* / ledger-genesis* / print-ledger-address / ledger-resync / rebirth-follow / initial-checkpoint-bundle-download / dmca-export* / smoke* / workflow.spec.ts 等維運與契約門檻
├── e2e/                          # ledger auto-pin 跨程序 E2E 與 compose 測試拓撲
├── integration/                  # genesis replica 與 pin-flow 整合測試
├── deploy/
│   ├── k8s/                      # base manifests＋opt-in sizing-example 與 initial-checkpoint-bundle-example Kustomize overlay
│   ├── docker/                   # base compose＋opt-in compose.resources.example.yml 與 compose.initial-checkpoint-bundle.example.yml
│   ├── monitoring/               # Prometheus／Alertmanager 設定、告警規則與 runbook
│   └── sizing/README.md          # 實測、headroom、故障注入與 routing 資源影響
├── .github/workflows/cicd.yml    # 驗證＋GHCR 發佈
├── .github/workflows/deploy.yml  # dispatch-only＋DEPLOY_ENABLED opt-in
├── LICENSE                       # 同主專案 license
└── README.md                     # 自架 quickstart（= 本檔 §5 摘要）
```

## 3. 部署變數與 Secrets

### 3.1 公版 repo＝零 secrets

無任何 secret；deploy workflow 只是未啟用的機制。CI 以內建 `GITHUB_TOKEN`（`packages: write`）發佈 public image 至 **GHCR**（[§4](#4-ci公版與營運者部署)）——非自設 secret。

GHCR package 的寫入權是逐 repository 授權，而不是只看 workflow 宣告的 `packages: write`。建置時以
`org.opencontainers.image.source` 標記來源 repository，package 便會連結回該 repo 並繼承其權限。若 package
早於連結存在（例如 repo 曾刪除重建，或先前推送未帶此標記），推送會以 `denied: permission_denied: write_package`
失敗——此時二擇一：在該 package 的設定把目前 repository 加為可寫，或刪除該 package 讓下次推版重新建立並連結。

### 3.2 維運者 fork 與替代自架路徑

| 變數                                                               | 位置                          | 說明                                                                                                                                                                                                  |
| ------------------------------------------------------------------ | ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 公版 workflow 部署憑證                                             | GitHub secret                 | `KUBE_CONFIG`（k8s API 可遠端連）；SSH 與 compose 若由營運者另行採用，屬其 fork／clone 外自行維護的替代自架流程，不是公版 workflow 輸入                                                       |
| `IMAGE_OWNER`                                                      | GitHub variable               | **必填**；公版 GHCR image owner，須符合 GitHub owner 字元規則；workflow 轉小寫後渲染 `ghcr.io/<owner>/open-4wd-pinning-app`                                                                   |
| `IMAGE_TAG`                                                        | GitHub variable               | **必填**；已通過公版 CI／provenance gate 的明確 image tag；不得依賴未審核的隱含預設值                                                                                                       |
| `CONFIG_PATH`                                                      | service env                   | 選填 YAML 路徑；未設時讀 `config/config.yaml`。env 仍覆寫 YAML，YAML 再覆寫內建預設                                                                                                           |
| `PORT` / `DATA_DIR` / `LISTEN_WS` / `BOOTSTRAP`                    | config / env                  | 管理 API port（由數字組成、0 到 65535 的值，規則見 [§3.5](#35-帳本信任根上線順序重新同步與結束碼)；設為 0 時由系統配發一個空埠，實際的埠見啟動記錄 `api 就緒` 一行的 `port=`）、持久資料根（公版 Kubernetes 範本依帳本分開，為 `/app/data/chains/<chainId>`，見 [§3.5](#35-帳本信任根上線順序重新同步與結束碼)）、libp2p WebSocket listen multiaddr 與 bootstrap multiaddr 清單；`LISTEN_WS`／`BOOTSTRAP` 多值以逗號分隔。`BOOTSTRAP` 填啟動時要連的已在線節點（治理簽署工具或其他已同步的節點）：資料目錄尚未決定起點的服務由它們取得檢查點查詢的來源（[§3.5](#35-帳本信任根上線順序重新同步與結束碼)） |
| `AUTHORIZED_SIGNERS`                                               | config.yaml（CI 注入）        | 授權 pin/unpin 的 peer_id 白名單（或信譽閾值模式，[pinning-service.md §3](../程式架構/pinning-service.md)）——填**公開 PeerId**、非機密（產生見 [§3.3](#33-金鑰token-產生runbook)）                    |
| `REPUTATION_THRESHOLD`                                             | config / env                  | 選填正整數；未設即停用信譽授權，只認 `AUTHORIZED_SIGNERS` 白名單                                                                                                                               |
| `GOVERNANCE_SIGNERS`                                               | config / env                  | **必填**；帳本信任根的創世治理簽署者（公開 PeerId，逗號分隔），與 receipt 的 `governanceSigners` 一致：它與網路標籤、世代、世代大於 1 時的證明 commitment 一起決定帳本位址，也是 checkpoint 多簽採納的起始 signer set；清單是空的即拒絕啟動                                |
| `LEDGER_NETWORK_LABEL`                                             | config / env                  | **必填**；帳本信任根的網路標籤，格式 `^[a-z0-9][a-z0-9-]{0,31}$`，逐字取自 receipt 的 `networkLabel`                                                                                                  |
| `LEDGER_CHAIN_GENERATION`                                          | config / env                  | **必填**正整數；帳本信任根的世代（創世為 1，每次鏈重生加 1），逐字取自 receipt 的 `chainGeneration`；世代大於 1 時另須設定 `LEDGER_INITIAL_CHECKPOINT_BUNDLE_PATH` 與 `LEDGER_INITIAL_CHECKPOINT_PROOF_COMMITMENT`（[§3.5](#35-帳本信任根上線順序重新同步與結束碼)） |
| `LEDGER_INITIAL_CHECKPOINT_BUNDLE_PATH`                           | config / env                  | 來源檢查點證明的 version-1 self-contained bundle 檔路徑（yaml 鍵 `ledger_initial_checkpoint_bundle_path`）；`LEDGER_CHAIN_GENERATION` 大於 1 時**必填**，等於 1 時不得設定；服務每次啟動離線驗完整份 bundle 後把區塊寫入內容儲存（[§3.5](#35-帳本信任根上線順序重新同步與結束碼)）。公版 deploy workflow 依世代填入，不是 GitHub variable |
| `LEDGER_INITIAL_CHECKPOINT_BUNDLE_URL` / `_SHA256` / `_BYTES`     | 一次性下載的 env              | bundle 檔的 HTTPS 下載網址、SHA-256 與位元組數，由主容器啟動之前的一次性下載使用，不是服務設定；三項全空時不下載。公版 deploy workflow 由跟隨的結果填入（[§4.1](#41-部署流程跟隨鏈重生)），Compose 範例由營運者填入 |
| `LEDGER_INITIAL_CHECKPOINT_PROOF_COMMITMENT`                       | config / env                  | 來源檢查點證明的 commitment（yaml 鍵 `ledger_initial_checkpoint_proof_commitment`），64 個小寫十六進位字元，逐字取自 rebirth receipt 的 `initialCheckpointProof.commitment`；`LEDGER_CHAIN_GENERATION` 大於 1 時**必填**，等於 1 時不得設定；它是帳本信任根的一項，bundle 描述的 commitment 必須與它相同（[§3.5](#35-帳本信任根上線順序重新同步與結束碼)） |
| `REBIRTH_FOLLOW`                                                   | GitHub variable               | 選填；`on` 或 `off`，未設定時等於 `on`。`on` 時部署流程依主專案 Release 的鏈重生公告走到最新的帳本；`off` 時照 GitHub variables 記載的帳本部署（[§4.1](#41-部署流程跟隨鏈重生)） |
| `REBIRTH_RELEASE_TAG`                                              | GitHub variable               | 選填；只跟到這個主專案 Release 標籤的公告所到的帳本；不算對發布決定的確認                                                                                                                             |
| `REBIRTH_CONFIRMED_COMMITMENTS`                                    | GitHub variable               | 選填；逗號分隔的證明 commitment，列出營運者已審閱並確認的發布決定（`release-decided`）                                                                                                                 |
| `CLUSTER_SECRET`                                                   | secret → cluster-service.json | IPFS Cluster 叢集共享密鑰（每叢集自產、不可沿用他人；[§3.3](#33-金鑰token-產生runbook)）                                                                                                              |
| `CLUSTER_RESTAPI_MAXHEADERBYTES` | cluster env | Cluster REST API 接受的請求行與標頭上限，公版 Kubernetes 與 Compose 範本固定為 1048576；決定一件作品能記錄的請求者人數（[pinning-service.md §2.2](../程式架構/pinning-service.md#22-請求者集合)） |
| `CLUSTER_API_URL` / `KUBO_API_URL`                                 | config / env                  | app 連往 Cluster／Kubo 管理 API 的內部 URL；預設為 `http://127.0.0.1:9094`／`http://127.0.0.1:5001`，不得公開成玩家 gateway；必須是 http 或 https 網址，而且不得帶帳號或密碼（只帶帳號也算）、query 或 fragment，不符合即以設定錯誤結束（[§3.5](#35-帳本信任根上線順序重新同步與結束碼)）                                                                     |
| `DOMAIN` / TLS                                                     | ingress                       | policy-aware API 端點域名——**與主站 origin 解耦**（[部署資訊.md §8.4](../部署資訊.md) CI 不變式）；不公開 Kubo gateway                                                                                   |
| `CORS_ALLOWED_ORIGINS`                                             | config / env                  | 可呼叫管理 API 的瀏覽器 origin 逗號清單；維運者只填明確允許的完整 origin（scheme＋host＋選填 port）。空值＝不開放跨來源；拒絕 `*`、credentials、path、query、fragment                                 |
| `QUOTA_*`／`KUBO_STORAGE_MAX`／PVC 大小                             | config / manifests            | 三者依實際資源一起調整，固定維持 app global quota < Kubo StorageMax < volume/filesystem capacity 並留 GC headroom（範本 64GiB < 80GB < 100Gi）；公版 Deployment 固定 `replicas: 1`，不能直接調高 replicas |
| `KUBO_ROUTING_TYPE`                                                | kubo env                      | 預設 `none`＝只用明示 Peering、不參與 public DHT；明示改成 production routing mode 即恢復 public bootstrap，須重做 sizing 並揭露 generic block 供應、root-policy 旁路與隱私邊界                    |
| `RATE_LIMIT_*` / `SIGNER_RATE_LIMIT_*`                             | config / env                  | 管理 API 的 per-IP 預驗章桶與 per-signer 授權後桶；兩者同時生效且各自設定 capacity／refill，身分層與來源 IP 無關                                                                                |
| `BOOTSTRAP_PEER_PRIVKEY`                                           | secret                        | **app 容器**的固定 libp2p identity（僅在營運者選擇兼任 bootstrap 時需要；公開 multiaddr 可提交 community `bootstrap.json`，listing 不授權 relay）；選擇性（產生見 [§3.3](#33-金鑰token-產生runbook)） |
| `BOOTSTRAP_PEER_ID` / `KUBO_PEERING_APP_MULTIADDR`                 | deploy env                    | 固定 app identity 的公開 PeerId 與 Kubo 撥向 app 的內部 multiaddr；兩者都存在才寫入 Kubo `Peering.Peers`，任一缺席即略過                                                                       |
| `LEDGER_DB_ADDRESS`                                                | config / env                  | **必填**；帳本 OrbitDB address（`/orbitdb/<CIDv1-base58btc>`）——app 作為帳本 peer 同步事件鏈的目標（與主專案部署值一致）；必須等於由 `GOVERNANCE_SIGNERS`、`LEDGER_NETWORK_LABEL`、`LEDGER_CHAIN_GENERATION` 與世代大於 1 時的 `LEDGER_INITIAL_CHECKPOINT_PROOF_COMMITMENT` 算出的位址，不符即以設定錯誤結束（[§3.5](#35-帳本信任根上線順序重新同步與結束碼)） |
| `GENESIS_TIMESTAMP`                                                | config / env                  | `LEDGER_CHAIN_GENERATION` 為 1 時**必填**：ordinary genesis public receipt 的正整數 UTC 毫秒，service／replica 必須逐字一致，缺值、0、非安全整數或本機啟動時間一律 fail closed；`LEDGER_CHAIN_GENERATION` 大於 1 時不得設定，設定了即以設定錯誤結束 |
| `RELAY_ENABLE`                                                     | config                        | app 的 circuit relay v2（給嚴格 NAT 瀏覽器保留 slot）；預設開、可關                                                                                                                                   |
| `PROVIDER_UGC_READ_ENABLE` / `PROVIDER_UGC_WRITE_ENABLE`           | config / env                  | 分別宣告此節點是否供應／接受 UGC；write 關閉只拒絕新 `/pin`，不關閉 `/unpin`，也不受 `DMCA_ENABLE` 連動                                                                                               |
| `PROVIDER_TRANSPARENCY_ENABLE`                                     | config / env                  | 是否公開該節點的聚合透明度資料；仍須同時啟用 DMCA。未提供時 client 忽略，不推論違法或不可信                                                                                                           |
| `PROVIDER_POLICY_{UGC,LEGAL,PRIVACY,RETENTION}_URL`                | config / env                  | 四類選填公開政策頁；只接受無 credentials／query／fragment 的 HTTPS URL。存在只代表營運者提供連結，不代表主專案背書或推導合規                                                                          |
| `DMCA_ENABLE`                                                      | config                        | legal notice／counter-notice API 總開關，預設關；與 UGC read/write 完全獨立。開啟即承擔此節點的收件與處理責任（見 [§5](#5-自架指南)）                                                                 |
| `DMCA_NOTICE_STORE`                                                | config / env                  | 選填；DMCA 案卷儲存的路徑（yaml 鍵 `dmca.notice_store`），未設定時為 `<DATA_DIR>/dmca-notices`。案卷不屬於任何一條帳本，公版 Kubernetes 與 Compose 範本固定為 `/app/data/dmca-notices`                  |
| `DMCA_DESIGNATED_AGENT_REGISTRATION`                               | config                        | 維運者聲明 `not-declared`／`registered`；僅描述登記事實，不代表 client 或公版 repo認定其安全港資格                                                                                                    |
| `DMCA_ADMIN_TOKEN`                                                 | secret                        | Admin API 應用層 Bearer；`DMCA_ENABLE=true` 時**必要**，缺席即 fail-fast，不得自動產生不可取得的值（token 產生見 [§3.3](#33-金鑰token-產生runbook)）                                                  |
| `DMCA_ADMIN_OPERATOR_ID` / `DMCA_TRUST_CLOUDFLARE_ACCESS_IDENTITY` | config                        | 以部署標籤記錄操作者；只有 origin 封閉於 Tunnel/Access 後才可信任 Cloudflare email header                                                                                                             |
| `DMCA_ADMIN_DOCS_ENABLE`                                           | config                        | self-host Swagger UI 開關，預設關；OpenAPI 契約仍隨公版交付。啟用後 docs 與 Admin API 必須套同一外層存取政策                                                                                          |
| `SMTP_URL` / `DMCA_AGENT_EMAIL`                                    | secret / config               | DMCA email 確認、反通知轉寄與私有維運信箱；個資不得寫入公開 inbox，僅 `DMCA_ENABLE` 開啟時需要                                                                                                        |
| `DMCA_DELIVERY_RETRY_BASE_MS` / `DMCA_DELIVERY_RETRY_MAX_MS`       | config / env                  | 寄送重試的正整數下限／上限，預設 60 秒／24 小時；依序採有界退避，max 不得小於 base                                                                                                                   |
| `DMCA_BUSINESS_DAY_HOLIDAYS`                                       | config / env                  | 營運地適用的 `YYYY-MM-DD` 逗號清單；納入反通知工作日計算，空值表示只排除週末                                                                                                                        |
| `METRICS_ENABLE` / `METRICS_HOST` / `METRICS_PORT`                 | config / env                  | Prometheus listener 選配，預設關且綁 `127.0.0.1:9464`；跨容器抓取才改 host 並以網路政策限制來源，port 不得與管理 API 共用；`METRICS_PORT` 的規則同 `PORT`，設為 0 時由系統配發，實際的埠見啟動記錄 `private metrics 就緒` 一行的 `port=`                                                                             |

image 一律引用公版 GHCR（public、**免 registry secret、免 imagePullSecrets**）；要用私有 registry（如自架 Harbor）＝ 自行 mirror、非必要。

### 3.3 金鑰／token 產生（runbook）

| 對象                                       | 步驟                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **節點身分**（`BOOTSTRAP_PEER_PRIVKEY`）   | ① `docker run -d --name keygen ipfs/kubo`（啟動即自動 init；**kubo 在此僅為產 key 工具**——key 格式可攜，identity 實際掛 **app 容器**）② `docker exec keygen ipfs id` → 記下 `ID`（節點 PeerId；init 未完會報錯、稍候一兩秒重試）③ `docker exec keygen ipfs config Identity.PrivKey` → 私鑰＝機密（**可預產**：先存密碼管理器、營運者 fork 準備好後再入 GitHub secret）④ `docker rm -f keygen` 銷毀臨時容器 ⑤ 若要公開 bootstrap，將 multiaddr `/dns4/<域名>/tcp/443/wss/p2p/<PeerId>` 提交 community registry 檢核；TLS 由 ingress 終止、轉 app 的 `:4001/ws` |
| `CLUSTER_SECRET`                           | `openssl rand -hex 32` → GitHub secret                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `DMCA_ADMIN_TOKEN`                         | `openssl rand -base64 32`——純隨機 Bearer 口令、與任何金鑰無關；存部署 secret＋自留一份於密碼管理器。Swagger 只在當次頁面記憶體使用，不寫入瀏覽器持久儲存                                                                                                                                                                                                                                                                                                                                                                                                  |
| **玩家 PeerId**（`AUTHORIZED_SIGNERS` 用） | 助記詞 → key-manager 派生工具（隨主專案實作，如 `pnpm run keytool`）→ **公開 PeerId** 填 config。**助記詞／私鑰永不進 GitHub**（個人身分的根、只在自己保管）；派生路徑由 [key-manager.md](../程式架構/key-manager.md) 定——**勿用泛用工具預產**（會與遊戲內身分對不上）                                                                                                                                                                                                                                                                                    |

### 3.4 Genesis one-shot 與維運腳本環境變數

本節是正常 service `AppConfig` 之外 operator 環境變數的部署權威。Genesis CLI 的同名命令列參數優先於環境變數；`dmca:export` 的輸出路徑則依「位置參數 → `DMCA_EXPORT_OUT` → 時戳檔名」取值。這些變數不得混入正常 service yaml 作為隱藏 toggle。

| 流程        | 變數                     | 必要性      | 契約                                                                                                           |
| ----------- | ------------------------ | ----------- | -------------------------------------------------------------------------------------------------------------- |
| Genesis     | `GENESIS_DATA_DIR`       | 必填        | 不存在或完全空白的專用持久目錄；不得等於正常 replica 的 `DATA_DIR`。                                           |
| Genesis     | `GENESIS_RECEIPT_PATH`   | 必填        | 必須位於 `GENESIS_DATA_DIR` 外，且執行前不得已存在；成功後以 exclusive atomic publish 寫入。                   |
| Genesis     | `GENESIS_LISTEN`         | 必填        | 至少一個合法 multiaddr；多值以逗號分隔。                                                                       |
| Genesis     | `GENESIS_BOOTSTRAP`      | 選填        | 要撥號的合法 bootstrap multiaddr；多值以逗號分隔，空值表示不預先撥號。                                         |
| Genesis     | `GOVERNANCE_SIGNERS`     | 必填        | 恰為 1 個或至少 3 個 canonical Open4WD PeerId，逗號分隔；空值、重複與非 canonical 值一律拒絕。                 |
| Genesis     | `LEDGER_NETWORK_LABEL`   | 必填        | 帳本信任根的網路標籤，格式 `^[a-z0-9][a-z0-9-]{0,31}$`；rebirth 必須等於來源鏈的值，不符即拒絕。              |
| Genesis     | `LEDGER_CHAIN_GENERATION` | 必填       | 帳本信任根的世代，正整數；ordinary genesis 必須是 1，rebirth 必須等於證明的目標世代。                                    |
| Genesis     | `BOOTSTRAP_PEER_PRIVKEY` | 必填 secret | protobuf 私鑰的 base64，提供可復原的持久 genesis identity；禁止臨時 identity。                                 |
| Genesis     | `GENESIS_RELEASE_COMMIT` | 必填        | 已審核 pinning release 的完整小寫 40 字元 commit SHA，寫入 receipt 供審計。                                    |
| Rebirth     | `GENESIS_INITIAL_CHECKPOINT_BUNDLE_PATH` | rebirth 必填 | 位於 `GENESIS_DATA_DIR` 外的 version-1 self-contained proof bundle；普通 genesis 必須省略。CLI 讀入時先完整離線驗 CID／canonical bytes／來源簽章鏈／ceremony cut point／名單變更，再把已驗 blocks 預載給新鏈。 |
| 共用路徑    | `DATA_DIR`               | 選填        | 正常 service 資料根；Genesis 設定時用於拒絕與 `GENESIS_DATA_DIR` 共目錄，DMCA export 未設 store 時作為預設根。 |
| DMCA export | `DMCA_EXPORT_PASSPHRASE` | 必填 secret | AES-256-GCM 匯出密碼，只能由環境變數提供，不接受命令列值，避免進入 shell history 或 process list。             |
| DMCA export | `DMCA_PROVIDER_ID`        | 必填        | 此節點固定的 provider PeerId；寫入受驗證的匯出 header，使案卷與出具者身分不可分離。                            |
| DMCA export | `DMCA_NOTICE_STORE`      | 選填        | 要匯出的案卷 store；未設時為 `<DATA_DIR 或 ./data>/dmca-notices`。store 使用獨佔鎖，須停服務或指向副本。       |
| DMCA export | `DMCA_EXPORT_OUT`        | 選填        | 加密輸出路徑；位置參數優先，兩者皆未設時使用 `dmca-export-<timestamp>.bin`。                                   |

Genesis 必須使用專用 identity 與資料目錄。Command 先由信任根（`GOVERNANCE_SIGNERS`、`LEDGER_NETWORK_LABEL`、`LEDGER_CHAIN_GENERATION`，rebirth 另加 bundle 的 proof commitment）算出位址，以名稱建立時帶入信任根；建立、關閉後核對產出的位址等於算出的位址，再以 exact address 重開驗證，之後才發布 version-1 receipt。Receipt 明示 `ledgerAddress`、`governanceSigners`、`networkLabel`、`chainGeneration`、`genesisMode` 與 ordinary genesis 單次取得的正整數 `genesisTimestamp`；世代 1 的 service/replica，`GENESIS_TIMESTAMP` 必須逐字對齊 ordinary genesis 的 receipt，缺值、0、非安全整數或以本機啟動時間替代都 fail closed。此值初始化 canonical `DerivedState.derivedAt` 與 UTC 月錨。rebirth 另公開 proof commitment、來源 ledger、來源 checkpoint CID／timestamp 與 initial state CID，並延續 checkpoint state；rebirth receipt 的 `genesisTimestamp` 是 ceremony 的時間，只作紀錄；新鏈的創世狀態與輪次起點取自證明的起始狀態，世代大於 1 的 service 不設定 `GENESIS_TIMESTAMP`，設定的是 receipt 公開的 proof commitment 與 bundle 的路徑。Genesis command 不讀 `GENESIS_TIMESTAMP`：兩種模式的 `genesisTimestamp` 都由 command 執行時取得並寫入 receipt。Rebirth 的 `GOVERNANCE_SIGNERS` 必須與 proof `targetGovernanceSigners` 完全一致，世代與網路標籤必須等於證明的目標世代與來源網路標籤，新位址不得等於來源位址，ordinary／rebirth 不建相容 fallback。

環境變數依上表準備完成後，ordinary ceremony 直接執行：

```sh
pnpm ledger:genesis
```

鏈重生的 rebirth bundle 由來源鏈的資料目錄離線產生（[資料系統.md §19](../資料系統.md) 步驟 2）：

```sh
pnpm ledger:rebirth-proof -- --source-data-dir <副本目錄> --cut <切點檢查點 CID> \
  --minimum-timestamp <最小來源時間 ms> --output <bundle.json> \
  [--descriptor-out <proof.json>] [--extra-source <目錄>]... \
  [--membership <決定檔.json>] [--signature <簽章檔.json>]...
```

| 參數                       | 說明                                                                                       |
| -------------------------- | ------------------------------------------------------------------------------------------ |
| `--source-data-dir`        | 來源鏈 pinning 資料目錄的副本；必須有來源帳本的檢查點庫 `checkpoints/<chainId>`            |
| `--cut`                    | 切點檢查點本體的 CID                                                                       |
| `--minimum-timestamp`      | 最小來源時間（毫秒，必填，可為 0）；不得晚於切點的 timestamp                               |
| `--output`                 | bundle 的輸出路徑；檔案已存在時不覆寫                                                      |
| `--descriptor-out`         | 另把描述寫成 JSON 供公告審閱（選用）；檔案已存在時不覆寫                                   |
| `--extra-source`           | 額外的唯讀來源（選用、可重複），依給定順序排在資料目錄之後；資料目錄沒有的區塊由這些來源補足 |
| `--membership`             | 名單變更的決定檔（選用）；沒有時新鏈沿用切點狀態的治理簽署者                               |
| `--signature`              | 收到的一份簽章檔（可重複，需 `--membership`）                                              |
| `--withdrawal-request-out` | 寫出退出聲明的待簽檔（取代 `--output`，需 `--membership`）；檔案已存在時不覆寫             |
| `--membership-request-out` | 寫出背書與接受共用的待簽檔（取代 `--output`，需 `--membership`）；檔案已存在時不覆寫       |

指令由切點依各代的 `authority_since` 往回走過更換簽署者的各代，直到創世名單在任的一代，推算描述的其餘欄位並收齊驗證會讀到的區塊，
經 bundle 的完整驗證全驗之後才寫出。推算是主 repo 帳本模組的純函式，pinning 逐字 vendored。來源帳本位址、創世簽署者、世代與
commitment 取自來源鏈的設定，讀法與服務相同（環境變數與 `CONFIG_PATH` 指向的 yaml，`LEDGER_DB_ADDRESS` 必須是由信任根算出的
位址）：以來源鏈部署時的設定執行指令。成功時印出來源帳本、切點與 `hops` 的跳數（含切點那一跳）、名單變更的模式、目標簽署者、
commitment 與區塊數。

**名單變更的決定檔**：名單有變更時以 `--membership` 給決定檔，是下列兩種 JSON 之一，不接受其他鍵；`conflicts` 可省略，檔案上限 1 MiB：

```json
{ "mode": "rule-based", "additions": ["<PeerId>"], "conflicts": [["<CID>", "<CID>"]] }
```

```json
{ "mode": "release-decided", "targetGovernanceSigners": ["<PeerId>"] }
```

`rule-based` 的目標名單由指令推算：切點狀態的治理簽署者，減去有重複簽署證據的成員與簽了退出聲明的成員，加上 `additions`。
`release-decided` 直接列出目標名單，`--signature` 只收退出聲明。規則見 [資料系統.md §19](../資料系統.md)「名單變更」。互斥的檢查點取自各
pinning 資料目錄的檢查點庫，`conflicts` 可另外指定；對這些檢查點的投票取自各 pinning 資料目錄的條目儲存。沒有給 `--membership`
而資料目錄記錄了衝突時，指令在 stderr 提示一行，並沿用切點狀態的名單。

收集簽章的順序（簽章由各簽署者以治理簽署工具離線產生，[open-4wd-signer.md 第 6.10 節](open-4wd-signer.md)）：

1. 有成員要退出時，以 `--withdrawal-request-out` 寫出待簽檔，收回各退出成員的簽章檔。
2. `rule-based` 時，以 `--membership-request-out` 寫出待簽檔（有退出成員時以 `--signature` 帶入退出聲明），收回剩餘名單法定數的
   背書；有增員時另收回每位新成員的接受。
3. 帶同一份決定檔與全部簽章檔，以 `--output` 產生 bundle。背書或接受還沒收齊時以結束碼 9 結束。

額外來源依目錄內容辨識排法：

- 另一份 pinning 資料目錄（有 `ledger-blocks/` 或 `checkpoints/`）：讀法與主要來源相同；沒有這條鏈的檢查點庫時只讀區塊。
- 治理簽署工具的資料目錄（有 `content-blocks/`）：讀 `content-blocks/` 與 `entry-blocks/` 兩個 Level 庫
  （[open-4wd-signer.md 第 6.4 節](open-4wd-signer.md)）。
- 區塊目錄：每塊一個 `<CID>.block` 檔；檔名可用該塊 CIDv1 的 canonical base32 字串或 canonical base58btc 字串，兩種都找。

同時符合兩種資料目錄，或都不符合且目錄內沒有 `.block` 檔時，以 `source-unrecognized` 結束。

步驟：

1. 停止來源鏈的服務，把資料目錄整份複製到別處；作為額外來源的資料目錄同樣在停機後複製。LevelDB 沒有唯讀模式，開庫會更新目錄內的
   `LOG`、`CURRENT`、`MANIFEST-*` 等檔案，所以指令只對副本執行；`--source-data-dir` 與設定的 `DATA_DIR` 是同一個目錄時以
   `source-is-service-data-dir` 拒絕（兩邊都解開符號連結與 junction、取得檔案系統記錄的大小寫後比較；不存在或讀不到的一邊，
   以絕對路徑參與比較）。
2. 要封存的來源資料目錄不得先執行 `pnpm ledger:resync`：它清除檢查點庫與條目區塊（[§3.5](#35-帳本信任根上線順序重新同步與結束碼)）。
3. 衝突隔離中的資料目錄照常讀得到各代本體與憑證，切點通常取衝突證據中的共同 previous。
4. 執行指令。回報缺塊（結束碼 6）時，以 `--extra-source` 加入有這些區塊的目錄後重跑。
5. 以 `pnpm ledger:rebirth-proof -- --verify <bundle.json>` 再驗一次；bundle 交給下方的 `pnpm ledger:genesis`，描述 JSON 隨公告供審閱。

每次讀取與開庫都有 30 秒的時限。兩個輸出檔先寫成同目錄的暫存檔（`.<檔名>.<UUID>.tmp`），全部寫好之後才放到最終路徑；目標位置已有
檔案、目錄或連結時以 `output-exists` 結束，不覆寫、不刪除那個項目。任何一步失敗都刪除這次建立的暫存檔並撤回已放好的輸出檔，指令
失敗結束時不留下輸出檔；行程被中斷時目錄內可能留下暫存檔，可直接刪除。帶固定代碼的失敗印出
`initial-checkpoint-proof-bundle: <代碼>: <訊息>`；結束碼 1 的失敗印出 `initial-checkpoint-proof-bundle: <訊息>`。結束碼如下：

| 結束碼 | 代碼                                                                                                                                                      |
| ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2      | `usage`（參數不合法）、`source-is-service-data-dir`、`membership-file-invalid`（決定檔不合格）、`signature-file-invalid`（簽章檔不合格）                 |
| 3      | `config-invalid`（來源鏈的設定不合法）                                                                                                                    |
| 4      | `source-missing`、`checkpoint-store-missing`、`source-unrecognized`、`source-locked`（服務仍在執行）、`source-open-failed`、`read-failed`、`read-timeout` |
| 5      | `invalid-input`、`too-many-checkpoints`、`chain-broken`、`minimum-after-cut`、`invalid-block`、`genesis-signers-mismatch`、`conflict-invalid`、`membership-invalid`、`signature-rejected` |
| 6      | `blocks-missing`：每個缺的區塊印一行 `missing <kind> <CID>`                                                                                               |
| 7      | `verification-failed`（收齊之後全驗不過）                                                                                                                 |
| 8      | `output-exists`                                                                                                                                           |
| 9      | `signatures-missing`：還缺的背書與接受逐行印出，不寫任何檔案                                                                                               |
| 1      | 其他失敗（例如寫檔失敗）                                                                                                                                  |

另有兩個模式：由描述與區塊目錄組裝 bundle，以及獨立驗證 bundle；組裝同樣拒絕覆寫既有輸出。組裝用的區塊目錄每塊一個
`<CID>.block` 檔，檔名是驗證讀取該塊時用的 CID 字串：檢查點的 log head 條目為 CIDv1 的 canonical base58btc 字串，其餘區塊為
CIDv1 的 canonical base32 字串（〔LEDGER-R-125〕，[ledger-admission.md](../程式架構/ledger-admission.md)）：

```sh
pnpm ledger:rebirth-proof -- --proof <proof.json> --blocks-dir <blocks-dir> --output <bundle.json>
pnpm ledger:rebirth-proof -- --verify <bundle.json>
```

這兩個模式參數不合法時以結束碼 2 結束，其餘失敗為 1。驗證成功後設定 `GENESIS_INITIAL_CHECKPOINT_BUNDLE_PATH=<bundle.json>`，再執行 `pnpm ledger:genesis`。ordinary ceremony 必須省略該變數；兩種模式都要保存 public receipt；之後的步驟見 [§3.5](#35-帳本信任根上線順序重新同步與結束碼) 的兩段上線順序。

DMCA 案卷匯出須先停服務，或將 `DMCA_NOTICE_STORE` 指向 store 副本以避開 LevelDB 獨佔鎖；密碼只由環境變數提供：

```sh
pnpm dmca:export -- <output-path>
```

輸出路徑已存在時指令會拒絕覆寫。公開確認連結把一次性確認 token 放在 query；反向代理 access log 必須遮蔽 query 或停記完整 URL，避免確認 token 進入 access log。DMCA 與一般 API 的來源桶只採 socket peer，對 `X-Forwarded-For` 不採信；所有請求經同一反向代理連入時會共用代理位址的桶，營運者須在可信邊界另設前置限流，不得改成直接信任可偽造 header。

### 3.5 帳本信任根、上線順序、重新同步與結束碼

**信任根與位址**：帳本位址由 `GOVERNANCE_SIGNERS`、`LEDGER_NETWORK_LABEL`、`LEDGER_CHAIN_GENERATION`，以及世代大於 1 時的
`LEDGER_INITIAL_CHECKPOINT_PROOF_COMMITMENT` 算出（[程式架構/ledger.md](../程式架構/ledger.md) 〔LEDGER-R-122〕）。前三項與 `LEDGER_DB_ADDRESS` 都是必填，`LEDGER_DB_ADDRESS`
必須等於算出的位址；服務在開任何儲存、建任何連線之前核對，不符時不在資料目錄建立任何儲存。印出算出的位址：

```sh
GOVERNANCE_SIGNERS=<PeerId,...> LEDGER_NETWORK_LABEL=<label> LEDGER_CHAIN_GENERATION=<n> pnpm --silent ledger:address
```

三個值也可以用 `--governance-signers`、`--network-label`、`--chain-generation` 給；世代大於 1 時另以 `--rebirth-commitment` 或
`LEDGER_INITIAL_CHECKPOINT_PROOF_COMMITMENT` 給證明的 commitment。參數優先於同名設定的環境變數；指令不讀 yaml
設定檔。成功時 stdout 只有位址一行、結束碼 0；缺網路標籤或世代、世代大於 1 而缺 commitment、或信任根不合格式而算不出位址時在 stderr 回報
`ledger-address-uncomputable`、結束碼 1；參數不合法時回報 `argument-invalid`、結束碼 2。

`ledger:address` 與服務對每個簽署者只要求是可見 ASCII 字串，不檢查它是不是 canonical PeerId，也不檢查簽署者的數量：
`ledger:address` 在簽署者名單是空的時也照樣算出並印出位址，服務則拒絕空的名單。`pnpm ledger:genesis` 兩項都檢查
（[§3.4](#34-genesis-one-shot-與維運腳本環境變數)）；填進服務設定的簽署者以 receipt 的 `governanceSigners` 為準。

**空字串的環境變數**：服務與 `ledger:resync` 把設成空字串或全為空白的設定值環境變數視為未設定，由 yaml 或預設值決定；
`CONFIG_PATH` 不適用這條規則，它設成空字串時不讀任何 yaml。五個變數例外，
只要有設定就不讀 yaml：`CORS_ALLOWED_ORIGINS` 設成空字串代表空的 allowlist；`DMCA_ENABLE`、`DMCA_ADMIN_DOCS_ENABLE`、
`DMCA_TRUST_CLOUDFLARE_ACCESS_IDENTITY` 與 `METRICS_ENABLE` 的值恰為 `true` 才開啟。`ledger:address` 把空字串或全為空白的
`LEDGER_NETWORK_LABEL`、`LEDGER_CHAIN_GENERATION`、`LEDGER_INITIAL_CHECKPOINT_PROOF_COMMITMENT` 當作缺值。

**鏈重生後的帳本**：`LEDGER_CHAIN_GENERATION` 大於 1 時，服務以來源檢查點證明為起算點經簽章鏈啟動
（[程式架構/ledger-checkpoint.md](../程式架構/ledger-checkpoint.md) 〔LEDGER-R-123〕）。設定的對應：

| `LEDGER_CHAIN_GENERATION` | `GENESIS_TIMESTAMP` | `LEDGER_INITIAL_CHECKPOINT_BUNDLE_PATH` | `LEDGER_INITIAL_CHECKPOINT_PROOF_COMMITMENT` |
| ------------------------- | ------------------- | --------------------------------------- | -------------------------------------------- |
| 1                         | 必填                | 不得設定                                | 不得設定                                     |
| 大於 1                    | 不得設定            | 必填                                    | 必填                                         |

不符時設定載入以設定錯誤（結束碼 3）結束，訊息點名變數。三個設定各自以環境變數或 yaml 鍵任一有值即算已設定；環境變數為
空字串或全為空白、yaml 鍵不存在或為 null、空字串時算未設定，yaml 的其餘值（含只有空白的字串，以及數字、布林、陣列、物件等
不是字串的值）都算已設定。該世代必填的設定兩處都有值時取環境變數，yaml 的那一項不讀取也不檢查。世代大於 1 時，
`LEDGER_INITIAL_CHECKPOINT_BUNDLE_PATH` 與 `LEDGER_INITIAL_CHECKPOINT_PROOF_COMMITMENT` 取自 yaml 的值必須是字串，去除前後空白後
不得是空的，否則由設定載入以不合法拒絕；環境變數與 yaml 的字串都去除前後空白後使用。`LEDGER_INITIAL_CHECKPOINT_BUNDLE_PATH` 的相對路徑以服務行程的
工作目錄為基準；`LEDGER_INITIAL_CHECKPOINT_PROOF_COMMITMENT` 不是 64 個小寫十六進位字元時同樣由設定載入拒絕，yaml 內的值寫成加引號的字串。bundle 是
`pnpm ledger:rebirth-proof` 產出、one-shot genesis 使用的同一份 version-1 self-contained proof bundle
（[§3.4](#34-genesis-one-shot-與維運腳本環境變數)），不含秘密；commitment 逐字取自 rebirth receipt 的
`initialCheckpointProof.commitment`，把服務綁定到建立這條帳本時使用的那一份證明。

服務每次啟動都在建立任何儲存、建任何連線之前讀入 bundle 並依序核對：離線驗完整份 bundle；bundle 描述的 `commitment` 與設定
的 commitment 相同；`targetGovernanceSigners` 與 `GOVERNANCE_SIGNERS` 去除重複並排序後逐項相同；目標世代與
`LEDGER_CHAIN_GENERATION`、來源網路標籤與 `LEDGER_NETWORK_LABEL` 相同。bundle 讀不到或驗不過回報 `ledger-initial-checkpoint-bundle-invalid`，commitment 不同回報
`ledger-initial-checkpoint-commitment-mismatch`，簽署者不同回報 `ledger-initial-checkpoint-signers-mismatch`，目標世代或網路標籤不同回報
`ledger-initial-checkpoint-target-mismatch`，都以結束碼 3 結束，不讀取資料目錄的內容，也不改動資料目錄；`LEDGER_DB_ADDRESS`
與信任根不符時先回報 `ledger-trust-root-mismatch`。通過後服務在開帳本之前把 bundle 的區塊寫入內容儲存，並經 bitswap 供應給
其他節點（[程式架構/pinning-service.md §7](../程式架構/pinning-service.md#7-訂閱帳本檢查點自動-pin)）。

`ledger-initial-checkpoint-bundle-invalid` 的訊息在代碼後以括號帶一個原因代碼：`file-unreadable`（檔案不存在或讀取失敗；錯誤帶有系統代碼時另帶
讀檔錯誤的系統代碼，例如 `ENOENT`、`EACCES`；系統代碼只帶出大寫英文字母開頭、其後為大寫英數字或底線的字串）、`file-too-large`（檔案位元組數超過
執行環境單一字串的長度上限，服務不讀入；讀入途中超過該上限也歸此類）、`not-json`（內容不是 JSON）、`verification-failed`（離線驗證不過，另附驗證失敗的說明，不含路徑）。四個 bundle
代碼的訊息都不帶檔案路徑；`ledger-initial-checkpoint-commitment-mismatch` 的訊息帶出 bundle 描述的 commitment 與設定的
commitment。

服務把 bundle 檔整份讀成一個字串再解析：可讀入的檔案大小以執行環境單一字串的長度為上限（Node 24 為 536,870,888 位元組），
超過時不讀入。區塊以 base64 存放，檔案大小約為區塊位元組合計的三分之四，所以區塊位元組合計超過約 384 MiB 的 bundle 讀不
進來，這低於格式的 512 MiB 上限。讀入與驗證期間的記憶體用量是檔案大小的數倍（以 32 到 128 MiB 的 bundle 檔量測讀入、核對再啟動帳本節點的獨立行程，常駐記憶體峰值的增量約為檔案大小的 3 到 5 倍；更大的檔案沒有量過），服務的記憶體配置要留這個餘裕。

bundle 檔每次啟動時都要讀得到，提供的方式有兩種：

- **一次性下載**：主容器啟動之前，由一次性的下載依 `LEDGER_INITIAL_CHECKPOINT_BUNDLE_URL`（https）、`LEDGER_INITIAL_CHECKPOINT_BUNDLE_SHA256`、
  `LEDGER_INITIAL_CHECKPOINT_BUNDLE_BYTES` 取回檔案並核對大小與 SHA-256，寫到 `LEDGER_INITIAL_CHECKPOINT_BUNDLE_PATH`；失敗時主容器不啟動。Kubernetes 範本以
  initContainer 執行，寫到 `emptyDir` 的 `/bundle/initial-checkpoint-bundle.json`，三項由 deploy workflow 填入；Docker Compose 的範例
  `compose.initial-checkpoint-bundle.example.yml` 以一次性服務執行，三項由營運者填入。三項全空時以 0 結束、不下載；總時限 10 分鐘。結束碼 1 為
  `initial-checkpoint-bundle-download-failed` 或 `initial-checkpoint-bundle-digest-mismatch`，2 為 `initial-checkpoint-bundle-settings-invalid`。
- **自備 volume**：Kubernetes overlay `initial-checkpoint-bundle-example` 以營運者自備的 volume 取代下載。檔案要讓服務容器的帳號（uid 10001）讀得到；
  唯讀掛載不保證套用 Pod 的 fsGroup，放檔時就讓檔案本身可讀。

**資料目錄依帳本分開**：公版 Kubernetes 範本的 `DATA_DIR` 是 `/app/data/chains/<chainId>`（`<chainId>` 是帳本位址的最後一段），世代 1 也一樣；
Compose 的 bundle 範例同樣分開，基底 compose 為 `/app/data`。鏈重生後的帳本由自己的子目錄啟動，來源帳本的子目錄留在同一個 volume，volume 的容量要容得下
保留的各代。DMCA 案卷不屬於任何一條帳本，範本以 `DMCA_NOTICE_STORE` 放在共用的 `/app/data/dmca-notices`。

`ledger:resync` 套用同一套設定載入規則，不讀取 bundle 檔的內容。決策見
[D-20261204-02](../decisions/D-20261204-02-鏈重生後的帳本以來源檢查點證明為起算點經簽章鏈啟動.md) 與
[D-20261223-02](../decisions/D-20261223-02-鏈重生的證明帶名單變更且部署流程跟隨公告.md)。

**新網路的上線順序**：

1. **建立帳本**：依 [§3.4](#34-genesis-one-shot-與維運腳本環境變數) 執行 `pnpm ledger:genesis`，保存 public receipt。Command
   在發布 receipt 之前已關閉它開的節點，之後的步驟不需要它在線。
2. **治理簽署工具以創世起步**：把 ordinary genesis receipt 的值填進部署值，啟動治理簽署工具並讓它以創世為起點
   （[open-4wd-signer.md 第 6.8 節](open-4wd-signer.md)）。
3. **pinning 服務以簽章鏈啟動**：把 ordinary genesis receipt 的 `ledgerAddress`、`genesisTimestamp`、`governanceSigners`、
   `networkLabel`、`chainGeneration` 填進服務設定，`BOOTSTRAP` 指向已在線的治理簽署工具或其他已同步的節點，再啟動服務。資料目錄尚未決定起點的
   服務在開帳本之前向已連線的節點查詢檢查點：來源有檢查點時由最新檢查點啟動；查詢結果為尚無檢查點、而且這一次啟動中沒有任何
   來源回報過檢查點時，以創世為起點開庫（[程式架構/ledger-checkpoint.md](../程式架構/ledger-checkpoint.md) 〔LEDGER-R-114〕）。
   服務沒有創世例外，指找不到任何來源時不改以創世開庫：時限內沒有來源回答時不開帳本並以結束碼 1 結束，來源在線後重新啟動
   即可。啟動記錄 `ledger 就緒` 一行的 `start=` 記下起點的來源：`checkpoint:<CID>`（由查詢到的最新檢查點啟動）、`genesis`
   （查詢後以創世為起點）或 `local`（照本機現況開庫，沒有查詢）。啟動後的同步行為見
   [程式架構/pinning-service.md §7](../程式架構/pinning-service.md#7-訂閱帳本檢查點自動-pin)。

**鏈重生後新鏈的上線順序**：

1. **建立帳本**：依 [§3.4](#34-genesis-one-shot-與維運腳本環境變數) 帶 `GENESIS_INITIAL_CHECKPOINT_BUNDLE_PATH` 執行
   `pnpm ledger:genesis`，保存 rebirth receipt。
2. **治理簽署工具以起始狀態起步**：部署值帶新位址、加 1 的世代、目標簽署者與 `initialCheckpointProof`，工具的設定帶同一份
   bundle；新鏈第一個簽署工具以一次性參數起步（[open-4wd-signer.md 第 6.9 節](open-4wd-signer.md)）。
3. **pinning 服務以簽章鏈啟動**：先以 `pnpm ledger:rebirth-proof -- --verify <bundle.json>` 驗一次 bundle，指令印出的
   commitment 必須等於 rebirth receipt 的 `initialCheckpointProof.commitment`。把 rebirth receipt 的 `ledgerAddress`、
   `governanceSigners`、`networkLabel`、`chainGeneration` 填進服務設定，`LEDGER_INITIAL_CHECKPOINT_PROOF_COMMITMENT` 填 receipt
   的 proof commitment，`LEDGER_INITIAL_CHECKPOINT_BUNDLE_PATH` 填 bundle 檔的路徑，不設定 `GENESIS_TIMESTAMP`，`BOOTSTRAP` 指向
   已在線的治理簽署工具或其他已同步的節點，再啟動服務。資料目錄使用不含其他帳本條目的目錄；留有另一條帳本的條目時服務回報
   `ledger-data-other-chain`。起點的決定與世代 1 相同：來源有檢查點時由最新檢查點啟動；查詢結果為尚無檢查點、而且這一次啟動
   中沒有任何來源回報過檢查點時，以證明的起始狀態開庫，啟動記錄的 `start=` 為 `genesis`；時限內沒有來源回答時不開帳本並以
   結束碼 1 結束，來源在線後重新啟動即可。

**必須重新同步**：帳本回報本機資料必須清空後重新同步時（固定代碼見
[程式架構/ledger-checkpoint.md](../程式架構/ledger-checkpoint.md) 〔LEDGER-R-117〕），服務記錄 `ledger-resync-required（<代碼>）`
並以結束碼 4 停止，不清除任何資料。處置是停止服務後手動執行：

```sh
pnpm ledger:resync -- --confirm "resync <chainId>"
```

指令讀取與服務相同的設定（環境變數與 `CONFIG_PATH` 指向的 yaml），清除資料目錄內的條目區塊、entry-integrity 與設定的那條帳本的
檢查點庫；內容區塊、datastore、Orbit keystore、固定 Orbit id 與投票鎖定紀錄不動。資料目錄內其他帳本的檢查點目錄也不刪除，指令在
輸出列出它們的路徑；留著它們時服務每次啟動都在開帳本前逐筆檢視條目
（[程式架構/pinning-service.md §7](../程式架構/pinning-service.md#7-訂閱帳本檢查點自動-pin)），確認用不到之後可由操作者自行移除。
這是破壞性操作：沒有 `--confirm` 或內容不是逐字的 `resync <chainId>` 時，指令只列出將清除的範圍與需要的確認字串，
不動任何資料。服務行程仍持有資料目錄時指令失敗且不動資料，所以先停止服務。完成後（結束碼 0）重新啟動服務，即以簽章鏈重新同步。

`ledger:resync` 的結束碼：

| 結束碼 | 意義 |
| ------ | ---- |
| 0      | 已清空 |
| 1      | 開不了資料目錄的檢查點庫（例如服務仍在執行而持有它的鎖），沒有動任何資料；或清空途中某個階段失敗，此時資料目錄留有清空進行中的紀錄、服務拒絕開庫，排除原因後重跑指令即可完成 |
| 2      | 參數不合法，或沒有逐字的確認；沒有動任何資料 |
| 3      | 設定不合法（含 `LEDGER_DB_ADDRESS` 與信任根不符），或設定的資料目錄不存在；不建立目錄，沒有動任何資料 |

**容器內的操作**：公版映像內不經 pnpm 執行，服務與維運指令都以 node 直接執行 tsx 的 cli，例如
`node node_modules/tsx/dist/cli.mjs scripts/ledger-resync.ts --confirm "resync <chainId>"`。Docker Compose 範本與 Kubernetes 會
重新啟動結束的容器；帳本仍回報必須重新同步時，重新啟動的服務每次都以結束碼 4 結束，不清除任何資料。容器下停止服務、執行指令
與還原的步驟見 pinning repo 的 README。

**服務結束碼**：

| 結束碼 | 意義 |
| ------ | ---- |
| 0      | 收到 SIGINT／SIGTERM，依序收攤後結束 |
| 1      | 一般失敗；含以簽章鏈啟動失敗（例如時限內沒有來源回答）、以來源檢查點證明為起算點失敗（`ledger-initial-checkpoint-proof-unavailable`：開帳本時內容儲存交不出證明引用的某一塊，可重試；`ledger-initial-checkpoint-proof-rejected`：區塊都取得而證明驗不過，重新啟動結果相同）、資料目錄被另一個行程占用（`ledger-data-dir-in-use`）、開帳本之前判定資料目錄是否屬於另一條帳本的檢視做不完（`ledger-data-undetermined`：設定的這條帳本的檢查點庫或其上層 `checkpoints` 的路徑存在但不是目錄或讀不到路徑狀態、`checkpoints` 列不出內容，或需要檢視條目時條目儲存的路徑存在但不是目錄、讀不到路徑狀態、開不起來或列舉失敗；服務在建立任何儲存之前結束，不改動資料目錄） |
| 3      | 設定錯誤：缺必填設定，或設定值不合法而被設定載入拒絕；`LEDGER_DB_ADDRESS` 與信任根不符（`ledger-trust-root-mismatch`）；信任根不合格式而算不出位址（`ledger-address-uncomputable`）；世代與 `GENESIS_TIMESTAMP`、`LEDGER_INITIAL_CHECKPOINT_BUNDLE_PATH`、`LEDGER_INITIAL_CHECKPOINT_PROOF_COMMITMENT` 的對應不符（由設定載入拒絕）；來源檢查點證明的 bundle 讀不到或驗不過（`ledger-initial-checkpoint-bundle-invalid`）、bundle 描述的 commitment 與設定的不同（`ledger-initial-checkpoint-commitment-mismatch`）、目標簽署者與 `GOVERNANCE_SIGNERS` 不同（`ledger-initial-checkpoint-signers-mismatch`）、目標世代或來源網路標籤與設定的不同（`ledger-initial-checkpoint-target-mismatch`）；帳本節點回報來源位址與本帳本相同（`ledger-initial-checkpoint-source-same-ledger`）或 commitment 與信任根不同（`ledger-initial-checkpoint-trust-root-commitment-mismatch`）；帳本節點回報世代與來源檢查點證明不對應（`ledger-chain-generation-proof-mismatch`，服務的設定經設定載入核對後不會走到這一項）；資料目錄的條目屬於另一條帳本（`ledger-data-other-chain`，判定條件見 [程式架構/pinning-service.md §7](../程式架構/pinning-service.md#7-訂閱帳本檢查點自動-pin)） |
| 4      | 本機帳本資料必須清空後重新同步（`ledger-resync-required`） |

`PORT` 與 `METRICS_PORT` 只接受由數字組成、0 到 65535 的值，0 表示由系統配發，實際的埠見啟動記錄 `api 就緒` 或
`private metrics 就緒` 一行；採用的值不合法即以設定錯誤結束，不退回下一層。yaml 的值是字串時，去除前後空白後只由數字組成
才接受；是數值時依檔案中的原始寫法判定，只由數字組成的十進位寫法（例如 `8000`）才接受，`0x1F90`、`1e3`、`8000.0` 這類寫法
即使 YAML 讀成數值也拒絕；其他型別的值拒絕。經別名帶入的值，以及在以 `%YAML 1.1` 宣告的檔案中經合併鍵 `<<` 帶入的值，同樣依這些規則判定。這兩個埠的環境變數或 yaml 鍵
留空、寫成空字串或只有空白時視為未設定。啟用 metrics 時，兩者採用的值相同且不是 0 即以設定錯誤結束；任一個是 0 時不檢查。

yaml 檔解析時的警告（例如未知標籤）以 process warning 輸出，內容只有警告代碼與行列位置，不含設定檔原文。

`LISTEN_WS` 的每一項必須是 `/ip4` 或 `/ip6` 位址接 `/tcp/<埠>/ws`（服務監聽明文 WebSocket，TLS 由 ingress 或反向代理終止）、
單獨的 `/p2p-circuit`，或一個中繼的直接位址之後接 `/p2p-circuit`；`BOOTSTRAP` 的每一項必須是直接位址，或一個中繼的直接位址之後接
`/p2p-circuit/p2p/<PeerId>`。直接位址依序為主機（`/ip4`、`/ip6`、`/dns`、`/dns4` 或 `/dns6`）、可省略的 `/tcp/<埠>`、`/ws`、`/wss` 或
`/tls/ws`（`/tls` 之後可帶 `/sni/<名稱>`）、`/p2p/<PeerId>`；每個 PeerId 都必須可以解析。`BOOTSTRAP_PEER_PRIVKEY` 有設定時
必須是 Ed25519 私鑰的 protobuf base64；`DATA_DIR` 與 `DMCA_NOTICE_STORE` 指向的路徑已存在時必須是目錄、尚不存在時它最近的既有上層必須是目錄；
`CLUSTER_API_URL` 與 `KUBO_API_URL` 必須是 http 或 https 網址，而且不得帶帳號或密碼（URL 的 userinfo；只帶帳號也算）、query
或 fragment。不符合時都屬於設定錯誤（結束碼 3），訊息點名變數而不回顯內容。deploy workflow 要求 `BOOTSTRAP` 有值（服務本身
容許留空），對它只核對字元（每一項以 `/p2p/` 接英數字結尾），位址結構與 PeerId 以服務啟動時的驗證為準。

`CLUSTER_API_URL` 所連的 Cluster peer 必須保存每一筆 pin，`KUBO_API_URL` 必須是這個 peer 所用的 Kubo：入帳前的確認讀這個 peer 的本機狀態，
並向這個 Kubo 逐塊查詢（[pinning-service.md §6](../程式架構/pinning-service.md#6-配額與-rate-limit)）。公版範本的複本數為 `-1`，每個 peer 都保存全部的 pin。
複本數設為較小的值時，分配到別的 peer、本機狀態為 `remote` 的 pin 確認不了，`/pin` 回 504。等待確認期間，同一作品的取消與下架在確認結束後處理，至多等 120 秒。

`BOOTSTRAP_PEER_PRIVKEY` 在位址與信任根的核對、來源檢查點證明 bundle 的驗證之後讀取；前兩段的其餘設定，以及世代與
`GENESIS_TIMESTAMP`、`LEDGER_INITIAL_CHECKPOINT_BUNDLE_PATH`、`LEDGER_INITIAL_CHECKPOINT_PROOF_COMMITMENT` 的對應都由設定載入
檢查。設定載入的錯誤、位址與信任根的錯誤、來源檢查點證明 bundle 的錯誤與 `BOOTSTRAP_PEER_PRIVKEY` 的錯誤，都在服務於資料目錄
建立任何資料之前回報。pinning 的結束碼與治理簽署工具的退出碼表
（[程式架構/governance-signer.md 第 7 節](../程式架構/governance-signer.md#7-指令與退出碼)）各自獨立，判讀時各看各的表。

## 4. CI（公版）與營運者部署

- **公版 repo CI＝test＋ 發佈、永不部署**：push `master` → `pnpm lint` → `pnpm check:types` → `pnpm test:scripts`（node:test 腳本契約）→ `pnpm test`（＋ 整合測試：真 kubo／cluster service containers）→ `pnpm check:vendor -- --local-only`（只驗 MANIFEST 與本機 vendored bytes）→ **只 build `app` image**（kubo / ipfs-cluster 用上游官方 image、manifests 直接引用）→ tag＝ **時間戳 ＋ 短 SHA** → push **GHCR**（public；內建 `GITHUB_TOKEN`）。Main 公開且 provenance 前置成立後，另由 remote provenance gate 比對 immutable 上游 commit 與 npm 帳本套件版本。`pnpm vendor:sync` 只接受已提交的主 repo 內容：vendored 檔與 `package.json` 的套件版本都取自主 repo HEAD 提交內的 git 物件，不讀工作區檔；同步範圍內的上游工作區檔有修改、未追蹤或被 Git 忽略時中止且不寫入任何檔案。同步成功時把該提交的 40 字元雜湊寫入 `core/vendor/MANIFEST.json` 的 `upstreamCommit`，同步寫入的 vendored 檔與該提交內同路徑的檔逐位元組相同。`check:vendor` 的 `--local-only` 模式檢查這個欄位是 40 字元小寫十六進位，連網模式逐檔比對該提交的上游原檔。**actions 一律鎖完整 commit SHA**，禁 tag 或 `@master` 浮動引用。
- 註解語言不屬映像或部署契約，不加入公版 CI、聚合 test、build 或營運者 deploy 前置；英文與繁中皆可，vendored core 保留來源語言。
- **維運者 fork** 設 `DEPLOY_ENABLED=true` 後才啟用 dispatch-only deploy job：
  1. 手動 dispatch → secrets／公開 trust roots 注入（`AUTHORIZED_SIGNERS` / `GOVERNANCE_SIGNERS` / `LEDGER_NETWORK_LABEL` / `LEDGER_CHAIN_GENERATION` / `LEDGER_DB_ADDRESS` / 依世代的 `GENESIS_TIMESTAMP` 或來源檢查點證明的設定 / `BOOTSTRAP` / `CLUSTER_SECRET` → checkout 外的 kustomize render）。Fork 的 repository variables 須設定 `LEDGER_DB_ADDRESS`、`GOVERNANCE_SIGNERS`、`LEDGER_NETWORK_LABEL`、`LEDGER_CHAIN_GENERATION` 與 `BOOTSTRAP`（啟動時要連的已在線節點）；`LEDGER_CHAIN_GENERATION` 為 1 時另須設定 `GENESIS_TIMESTAMP`，大於 1 時另須設定 `LEDGER_INITIAL_CHECKPOINT_PROOF_COMMITMENT`（64 個小寫十六進位字元）、不設定 `GENESIS_TIMESTAMP`。流程依世代檢查這組對應與格式，不符即在套用到叢集之前中止；流程在依世代分岔之前先確認 `LEDGER_CHAIN_GENERATION` 是不以 0 開頭的十進位正整數，任一渲染進範本的變數值含有 `REPLACE_` 時，流程在替換之前中止。不屬於該世代的設定在範本裡渲染成空字串（服務把空字串的環境變數當作未設定）。流程先以 `pnpm --silent ledger:address` 核對 `LEDGER_DB_ADDRESS` 等於由信任根變數算出的位址，不符即中止；再依 [§4.1](#41-部署流程跟隨鏈重生) 跟隨鏈重生，以走到的帳本的設定渲染範本。
  2. 公版 workflow 以 `KUBE_CONFIG` 執行 `kubectl apply`，用 `Recreate` 更新單一 pod（RWO PVC 不允許 surge pod；會有短暫停機）。SSH／compose 是營運者在 fork／clone 外自行維護的替代路徑。
  3. **部署後 strict smoke**：執行 `pnpm exec tsx scripts/smoke.ts --strict https://<pinning-origin>`，要求 `GET /stats` 回 200、`node_id` 非空、`ipfs_cluster_peers ≥ 1` 且 `available_space_bytes > 0`；失敗執行 `kubectl rollout undo` 回到前一 pod template。本機 liveness smoke 不帶 `--strict`，只驗 app 行程，不可替代部署閘。
  4. image 引用公版 GHCR（免 build）；**跟版**＝fork 同步上游的 pinned commit，或在 clone 中更新 upstream remote；只採 image 的營運者則明示更新 image tag。

宿主端執行任何 `pnpm exec tsx scripts/smoke.ts` 前，必須先使用 Node.js 24、pnpm 11 執行
`pnpm install --frozen-lockfile`；Docker image 內的依賴不能取代 host smoke 的 locked install。

### 4.1 部署流程跟隨鏈重生

deploy workflow 在渲染範本之前執行 `scripts/rebirth-follow.ts`：由 repository variables 記載的帳本出發，依主專案 Release 上的鏈重生
公告（格式見 [資料系統.md §19](../資料系統.md)）逐代走到最新的帳本，把那一條帳本的設定與 bundle 的網址、SHA-256、大小填進範本。沒有這條
帳本的公告時照 repository variables 部署；起點的世代大於 1 時，另由記載同一 commitment 的公告取得 bundle。repository variables 是每次部署的
信任起點，流程不寫回；走過的各代與部署的帳本列在工作摘要。

公告的來源是 `xjustloveux/open-4wd` 的全部 Release，以及 `xjustloveux/open-4wd-specs` 標籤為 `rebirth-<主專案標籤>` 的鏡像。跟隨開啟時每次部署都
讀取這兩個 repository 的 Release 清單，世代 1 也一樣；草稿 Release 不計。同一條來源帳本、commitment 相同的公告視為同一次重生：依主專案、鏡像的
次序試，採用第一份通過的，並把在它之前不通過的各份與代碼列入摘要；全部不通過時回報第一份的代碼。每一代依序核對：

1. 公告的來源帳本位址、創世簽署者、網路標籤、世代與 commitment 等於目前的帳本，新鏈的世代等於目前的世代加 1。
2. 公告有主專案發布 workflow 簽出的建置來源證明。
3. bundle 的 SHA-256 與大小等於公告記載的值。
4. bundle 有主專案發布 workflow 簽出的建置來源證明。
5. bundle 離線全驗通過，公告在典禮時間以外的每一項（含給 pinning 的設定值）等於由證明重算的值。
6. 公告的簽章達到門檻（[資料系統.md §19](../資料系統.md)）。
7. 目標名單由發布決定時，commitment 列在 `REBIRTH_CONFIRMED_COMMITMENTS`。

三個選填的 repository variable：

- `REBIRTH_FOLLOW`：`on` 或 `off`，未設定時等於 `on`。`off` 時這次部署不讀取 Release，照 repository variables 記載的帳本部署，工作摘要寫明
  「本次部署未跟隨鏈重生公告」，另兩個變數不使用。這時世代大於 1 的部署由營運者自備 bundle 檔，在 `deploy/k8s/kustomization.yaml` 的 `patches`
  加入 overlay `initial-checkpoint-bundle-example` 的 `bundle.patch.yaml`；沒有加入時流程在套用到叢集之前中止。
  節點所在的網路不是主專案的網路時設為 `off`。
- `REBIRTH_RELEASE_TAG`：只跟到這個主專案標籤的公告所到的帳本。同一條來源帳本有 commitment 不同的公告時，由營運者以它指定要跟的那一支。
- `REBIRTH_CONFIRMED_COMMITMENTS`：逗號分隔的 commitment。目標名單由發布決定（`release-decided`）時，營運者審閱公告並把它的 commitment 列在這裡
  之後，流程才跟過去；指定標籤不算確認。

任何一步不符時步驟以非零結束，後面的渲染與套用都不執行，摘要列出停在哪一代與代碼：

| 代碼 | 情況 |
| --- | --- |
| `follow-settings-invalid` | repository variables 記載的起點不合格，或 `REBIRTH_FOLLOW` 不是 `on` 或 `off` |
| `follow-release-unavailable` | Release 清單或資產取不到 |
| `follow-announcement-invalid` | 某個 Release 的公告檔不是合格的公告 |
| `follow-conflicting-announcements` | 沒有指定標籤而同一條來源帳本有兩份以上 commitment 不同的公告，或指定的標籤本身有兩份以上 commitment 不同的公告 |
| `follow-tag-not-on-path` | 沒有指定標籤的公告，或它不在由起點出發的路徑上 |
| `follow-source-mismatch` | 公告的來源欄位與目前的帳本不同、新鏈的世代不是目前的世代加 1，或公告與證明的來源欄位不同 |
| `follow-attestation-invalid` | 公告或 bundle 沒有主專案發布 workflow 的建置來源證明 |
| `follow-asset-digest-mismatch` | bundle 的 SHA-256 或大小與公告不同 |
| `follow-proof-invalid` | bundle 驗不過，或公告與證明的內容不同；括號內為原因 |
| `follow-settings-mismatch` | 公告的設定值與由證明重算的值不同 |
| `follow-announcement-signature-insufficient` | 公告有無效的簽章，或份數不足；括號內為原因 |
| `follow-release-decided-requires-confirmation` | 目標名單由發布決定，而 commitment 沒有列在 `REBIRTH_CONFIRMED_COMMITMENTS` |
| `follow-bundle-not-found` | 起點的世代大於 1，而沒有 Release 提供它的 bundle；自己發布重生的網路把 `REBIRTH_FOLLOW` 設為 `off` 並自備 bundle 檔 |

## 5. 自架指南

- **所有部署走同一條路**：維護者 fork 後依 §0 手動 dispatch；公版 repo 本身不部署。fork 名稱與使用公版 image 都不代表主專案背書。
- **最低需求**：一台有硬碟的機器（模板理想值 ≥ 100GB；小容量亦可——quota／PVC 依 [§3.2](#32-維運者-fork-與替代自架路徑) 調整；cold partition 隨年線性成長，pinning-service.md [§7](../程式架構/pinning-service.md#7-訂閱帳本檢查點自動-pin)）。k8s 或 docker-compose 二選一。
- **步驟**：fork → 設 §0 secrets／vars（或跳過 Actions 用 compose）→ 手動 workflow dispatch → strict smoke 通過 → 把節點 URL 公告給玩家（設定頁自選節點）。
- **免 CI 路徑**：`git clone` → 填 config → `docker compose up -d`（image 拉公版 GHCR、免認證）。
- **選擇性兼任**：
  - bootstrap 節點：產 libp2p peer key → 公開 multiaddr 可提交 community `bootstrap.json`；玩家仍須明示選取。
  - DMCA API：**注意法遵責任**——啟用者自行處理該 provider 的 notice、counter、14 工作日
    sweep 與人工 hold。確認 notice 會自動 unpin 內容相同的全部作品，Admin 單案詳情的 `pinsByContent` 逐筆列出作品 CID、上傳者與
    資源狀態；Kubo 在 blocks 無其他引用時由 repo GC 清除，
    不逐 block 強刪共用 DAG。此能力與 UGC read/write 分離；關閉 DMCA 不關閉 UGC。Admin
    Bearer 必要，Access／Tunnel／Swagger 選配；SMTP 是 email 確認及私有轉寄依賴。
  - 原上傳者通知走 `POST /api/dmca/inbox`（分頁的案件摘要）與 `POST /api/dmca/inbox/notice`（單一案件明細）：requester
    以自己的 PeerId 簽章，provider 以固定 identity 簽章回應（[dmca.md §3.1](../程式架構/dmca.md#31-provider-scoped-簽章收件匣)）。部署若要讓重啟前後的 inbox 可驗證，必須持久保存
    `BOOTSTRAP_PEER_PRIVKEY`；臨時 identity 只適合開發。
  - Metrics：已有 Prometheus 才啟用；不得直接把 `/metrics` 暴露到公網，至少以內網、loopback、NetworkPolicy 或反向代理 ACL 限制抓取者。

## 6. 維運 Runbook

| 事項     | 作法                                                                                                                                                                                                                                      |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 升級     | 單節點以 `Recreate` 更新（先停舊 pod 再啟新 pod，接受短暫停機）；失敗回滾 `kubectl rollout undo`                                                                                                                                          |
| 鏈重生 | 部署流程停在跟隨步驟時，依工作摘要的代碼處理（[§4.1](#41-部署流程跟隨鏈重生)）；發布決定的名單由營運者審閱公告後，把 commitment 填入 `REBIRTH_CONFIRMED_COMMITMENTS` 再執行 |
| 健康檢查 | 拉 `GET /stats`（pinned count / logical size / accepting pins / unique referenced block quota used+limit / Kubo available space / cluster peers / last_sync_timestamp）供 smoke 與低敏感度摘要；它不是 Prometheus metrics                |
| 監控     | 選配 Prometheus 拉獨立 listener 的 `/metrics`；分開 Bitswap／Relay／Gateway／DHT-Gossip／storage／cluster／ledger／API／DMCA sweep，labels 不含 PeerId、IP、CID、RoomId、案件 id 或自由文字；磁碟水位達 `global_max_size_tb` 前告警       |
| Kubo GC  | 公版範本不啟用自動 GC。營運者在沒有進行中的 pin（`/pin` 請求、檢查點 reconcile 的自動 pin 與 DMCA 恢復）時，於 Kubo 容器執行 `ipfs repo gc`，移除沒有任何 pin 可達的區塊。執行期間進行中的 `/pin` 可能回 504、由請求者重送；DMCA 下架期間與恢復中的作品沒有 pin，區塊被移除後恢復結果為 `absent`（pinning-service.md [§6](../程式架構/pinning-service.md#6-配額與-rate-limit)） |
| 資料保全 | `cluster-pvc`＋`app-pvc` 快照頻率由營運者自訂（後者含帳本 replica 與 dmca-notices）；DMCA 開啟者另有**加密匯出指令**做異地副本（AES-GCM、存放自決、不內建寄信排程）。退場可預告並停止 registry 廣告，但不宣稱能確認全網副本或保證移交成功 |
| 必須重新同步 | 服務以結束碼 4 停止且不清除資料；停止服務後執行 `pnpm ledger:resync`（需要逐字確認），再重新啟動（[§3.5](#35-帳本信任根上線順序重新同步與結束碼)）                                                                                |
| 訂閱堵塞 | 檢查點 reconcile 的單筆失敗只記警告、不中斷同一次 reconcile 的其餘項目（pinning-service.md [§7](../程式架構/pinning-service.md#7-訂閱帳本檢查點自動-pin)）；reconcile 本身失敗或有任何一筆 pin、unpin 失敗時，服務對同一代重試（間隔由 2 秒起加倍、上限 60 秒、沒有次數上限），直到完成或有更新的一代取代；冷分區 orphan 以 Cluster 現況持久辨識，每次 reconcile 都會再嘗試 unpin；重新啟動服務也會對最新一代再 reconcile 一次。每次沒有完成的嘗試都留下一行摘要，原因（各筆警告或執行失敗的錯誤）只在與同一代上一次不同時輸出；同一代的摘要持續出現時，往前找到最近一次輸出的原因，依內容排除（Cluster／Kubo 是否就緒、配額是否已滿）。配額帳不可用時（例如服務啟動當下 Cluster 尚未就緒），服務依 2 秒起加倍、上限 60 秒的間隔自行重試重建，reconcile 的每次嘗試開始前也先重建；重建成功後管理 API 的 pin、restore 與 reconcile 的 pin 即恢復，重建成功之前 reconcile 照常執行、unpin 照常進行、新的 pin 被配額檢查拒絕 |
| 配額帳重建不出來 | 現象：`/stats` 的 `accepting_pins` 為 `false`；啟用 metrics 時 `open4wd_pinning_quota_accounting_available` 為 0、`open4wd_pinning_quota_rebuilds_total` 以非 `success` 的 `outcome` 累加，公版告警 `Open4wdPinningQuotaAccountingUnavailable` 觸發（metrics listener 在啟動時的第一次重建開始之前監聽，第一次重建結束之前 gauge 為 0；Kubo 讀不到時 `/metrics` 回 503，這段期間以 scrape 狀態另行監看）。一筆 pin 量不出來時整次重建不採用（pinning-service.md [§6](../程式架構/pinning-service.md#6-配額與-rate-limit)），一次只點名第一筆。`cluster_list`、`dag_unreadable` 檢查 Cluster／Kubo 是否就緒；`quota_rejected`、`superseded` 由下一次重建再試。`dag_absent`、`dag_invalid` 從服務記錄的錯誤訊息（`pinned DAG is incomplete in Kubo: <根 CID> (block not found: <區塊 CID>)`、`pinned DAG content is invalid in Kubo: <根 CID> (<原因>: <區塊 CID>)`）取得根 CID，再依 Kubo／IPFS Cluster 文件處理：先以 `ipfs-cluster-ctl status <根 CID>` 查看、可用 `recover <根 CID>` 要求重新 pin；內容還能從已連線的節點取得時讓 Kubo 取回整個 DAG（例如 `ipfs refs -r <根 CID>` 加 `--timeout`；公版 `Routing.Type` 預設 `none`，只能從已連線的節點取回）；`hash-mismatch` 在 CID 不是 CIDv1 或雜湊不是 sha2-256 時也會回報，這時 `ipfs repo verify`（只檢查、不刪資料）不會找到錯誤，處理同移除；CIDv1／sha2-256 的區塊確認損壞時只處理該區塊（`ipfs block rm <區塊 CID>` 後重新取回）；取不回或其他不合格原因時以 `ipfs-cluster-ctl pin rm <根 CID>` 移除該筆 pin，多 peer 叢集會從整個叢集移除、本節點不提供這份內容，屬於本機最新一代檢查點的 pin 由下一次 reconcile 再嘗試 pin。服務自行重建（間隔上限 60 秒），成功後不需重新啟動即恢復收件；逐步操作見 pinning repo README |
| 域名遷移 | 主站換域**不動本 repo**（端點解耦，部署資訊 [§8.4](../部署資訊.md#84-技術前置檢核維護者)）                                                                                                                                                |

### 6.1 DMCA Admin 部署範本

- 每個營運者使用自己的 provider origin；若採 Cloudflare Tunnel，將該 hostname 導向
  private origin，防火牆不另開可繞過 Tunnel 的管理入口。
- 同一個 Access self-hosted application 覆蓋 `/admin/*` 與 `/api/dmca/admin/*`，policy 只允許
  維運群組並要求 MFA；應用仍驗 `DMCA_ADMIN_TOKEN`。範本不以 IP allowlist 作必要條件。
- 維運者只有在 origin 防火牆已禁止繞過 Tunnel 時，才能設
  `DMCA_TRUST_CLOUDFLARE_ACCESS_IDENTITY=true`、信任 `Cf-Access-Authenticated-User-Email`，
  並以 `access:<email>` 寫入裁決稽核。
- `/admin/docs` 啟用 self-host Swagger，設定 `persistAuthorization: false`、
  `validatorUrl: null`，不預載 token；OpenAPI 與 UI 靜態資產皆符合 self-host CSP。
- Tunnel／Access／Token 的逐步操作與 Swagger、curl、Postman、PowerShell 範例見
  [DMCA 流程 §5.3](../流程/DMCA.md)。

### 6.2 Metrics 部署範本

- private network 內由 Prometheus 抓 raw `/metrics`；不建立 public ingress。
- app 的 pull-time collector 直接提供 Kubo repo／StorageMax 與 global quota used／limit 四個無
  labels gauge；Kubo 不可讀時 scrape 回 503，不保留舊容量值。公版 alerts 內建 Kubo 與 quota
  兩條持續 80% 告警（10 分鐘至少三次樣本，且持續 10 分鐘）；filesystem 仍須接 node exporter。
- 配額帳每次重建依結果累加 `open4wd_pinning_quota_rebuilds_total{outcome}`，並把 gauge
  `open4wd_pinning_quota_accounting_available` 設為這一次是否完成（1／0）；公版 alerts 內建
  `Open4wdPinningQuotaAccountingUnavailable`（critical）：gauge 為 0、10 分鐘至少三次樣本，且持續 10
  分鐘。處理步驟見 [§6](#6-維運-runbook)「配額帳重建不出來」。
- Grafana 僅可經營運者自選的私有入口（例如 `<operator-grafana-host>` 搭配 Access／MFA）存取，
  並與 DMCA Admin 使用不同 application／群組，避免觀測權限自動取得法務裁決權限。
- Alertmanager 通知通道由各營運者自選；公版不預設私人通道、Email 或外部 uptime 供應商。
  告警規則同時要求持續時間與最低樣本數，避免初期低流量單點雜訊。

## 7. 耦合點

| 對象                 | 耦合                                                                                                                                                                                  |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 主專案 client        | [interfaces.md §7](../程式架構/interfaces.md) `PinningProvider`（nodeUrl / source / descriptor）；只有玩家明示選取的節點，無專案預設清單                                              |
| community registries | pinning 與 bootstrap 分別登錄、分別檢核；同一部署可同時出現，但任一 listing 不會自動授予另一能力或 relay 權限                                                                         |
| ledger               | app＝帳本 OrbitDB peer（vendored 帳本與組裝層：以簽章鏈啟動、檢查點同步回應端、分頁補條目、同步監看）；帳本開啟後最新檢查點每變動一次→自動 pin 一次（[程式架構/ledger.md](../程式架構/ledger.md)・[程式架構/pinning-service.md §7](../程式架構/pinning-service.md)） |
| DMCA / moderation    | Provider-scoped DMCA unpin、仲裁黑名單拒 pin、Repeat Infringer 拒服務（[程式架構/pinning-service.md §9](../程式架構/pinning-service.md)）                                           |
| 資安                 | 安全 header / Ed25519 授權（[資安規範.md §7](../資安規範.md)）                                                                                                                        |
