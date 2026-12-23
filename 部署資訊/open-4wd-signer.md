---
type: deploy
domain: ["治理營運", "版本部署"]
summary: 治理簽署工具部署 repo 規格（映像引用、k8s／systemd、部署 workflow 與營運程序）
authority: null
slug: null
---

# open-4wd-signer 部署規格

> **本檔角色**：`open-4wd-signer` 的 **repo 層規格**——映像來源與引用、目錄結構、部署變數、k8s 與 systemd 範本、
> 版本識別與營運程序。工具本身的行為（CLI、退出碼、主迴圈、halt、健康端點）以
> [程式架構/governance-signer.md](../程式架構/governance-signer.md) 為權威。
> 本 repo **只放部署設定**：不含程式、不建置映像、不含任何金鑰；映像由主 repo 建置並以 digest 引用。
> 與 pinning、signaling、TURN 三個公版 Template repo 不同，治理簽署工具只由治理簽署者部署，不是玩家選用的 provider
> （[部署資訊.md §1.2](../部署資訊.md)）。

## 1. 映像

| 項目       | 值                                                                                                       |
| ---------- | -------------------------------------------------------------------------------------------------------- |
| 建置來源   | 主 repo `tools/governance-signer/Dockerfile`，建置內容為 `pnpm build:signer` 的 `dist/governance-signer/` |
| 建置流程   | 主 repo `.github/workflows/signer-image.yml`                                                             |
| 名稱       | `ghcr.io/<owner 小寫>/open-4wd-governance-signer`                                                        |
| 推送標籤   | `sha-<commit>`；不打 latest                                                                              |
| 引用方式   | 一律 digest：`ghcr.io/<owner>/open-4wd-governance-signer@sha256:<64 hex>`                                |
| 基底       | `node:24-alpine`，與 pinning 釘同一 digest                                                               |
| 執行身分   | uid／gid 10001；程式檔歸 root                                                                            |
| 內容       | `/app/main.mjs`、`/app/node_modules/`（classic-level 閉包）、`/app/build-info.json` 與授權檔；不含套件管理器或建置工具鏈 |
| 預設環境   | `SIGNER_DATA_DIR=/data`、`SIGNER_HEALTH_HOST=127.0.0.1`、`SIGNER_HEALTH_PORT=9475`；不帶金鑰或預設 profile |
| 進入點     | `node /app/main.mjs`，預設 `run`                                                                         |

`signer-image.yml` 只有 `workflow_dispatch`，且 repository 變數 `SIGNER_IMAGE_ENABLED` 為 `true`、在預設分支時才執行。
同一次 dispatch 依序：`test:signer`（N=4 整合測試必須存在且通過）、`test:signer:slow`（依條目數提前觸發的整合測試，必須有測試且全部通過）
與打包測試 → 以 commit 時間為 `SOURCE_DATE_EPOCH`
打包 → 確認 musl prebuild 存在 → 建置映像 → 唯讀根檔案系統、無網路、`/data` 與 `/tmp` 掛 tmpfs 的煙霧測試（以公開開發金鑰驗 `peer-id`、
`check --storage-self-test` 載入 LevelDB、`--version`）→ 推送 GHCR → 以 job output 與 step summary 輸出 digest。
外部 actions 鎖完整 commit SHA，唯一 secret 為 `GITHUB_TOKEN`。

### 1.1 版本識別

`build-info.json` 的 `version` 取主 repo `package.json`；工具以 commit 與映像 digest 識別，不另設獨立版本號。部署前以映像內
`/app/build-info.json` 核對 `commit`、`mainSha256`、`ruleEpochs` 與 `deploymentValuesSha256`；部署後 `/status` 的
`deploymentValuesSha256` 必須等於 build-info 中同一 profile 的值。工具的規則版本必須與 client 同一切點升級
（[流程/升版.md](../流程/升版.md) 第 8 節）。

## 2. Repo 目錄結構

```text
open-4wd-signer/
├── deploy/
│   ├── k8s/
│   │   ├── namespace.yaml        # open4wd-signer；Pod Security 只以 restricted warn／audit
│   │   ├── pvc.yaml              # open4wd-signer-data，ReadWriteOnce
│   │   ├── deployment.yaml       # open4wd-governance-signer
│   │   ├── networkpolicy.yaml    # open4wd-signer-egress-only：拒絕全部入站
│   │   ├── admin-job.yaml        # 管理指令 Job 範本 open4wd-signer-admin（不在 kustomization 內）
│   │   └── kustomization.yaml    # namespace、pvc、deployment、networkpolicy
│   └── systemd/
│       ├── open4wd-governance-signer.service
│       ├── signer.env.example
│       └── README.md
├── scripts/
│   ├── render.mjs                # 驗證並渲染 REPLACE_* 佔位與選用區段
│   └── render.test.mjs           # manifest 與 workflow 不變式（只用 node 內建）
├── .github/workflows/deploy.yml  # dispatch-only＋變數閘
├── package.json                  # 無依賴；test、render
├── LICENSE                       # MIT
└── README.md                     # 營運者指南
```

公開 repo 只含佔位值；節點名稱、bootstrap 位址與映像 digest 由營運者的 repository 變數提供，在 checkout 外渲染。選用區段是範本內以 `# OPTIONAL_BEGIN <名稱>` 與 `# OPTIONAL_END <名稱>` 兩行註解包住的整段，由 `render.mjs` 依對應變數整段輸出或整段不輸出，標記行本身不輸出；未渲染的範本不能直接套用。
`render.test.mjs` 同時掃描 repo 內不得出現 IP、email 與本機路徑。

## 3. 部署 workflow 與變數

`.github/workflows/deploy.yml` 只有 `workflow_dispatch`，job 以 `vars.SIGNER_DEPLOY_ENABLED == 'true'` 為閘並只接受預設分支；
`permissions: contents: read`，environment 為 `production`，`concurrency` 不取消進行中的部署。流程：manifest 不變式測試 →
`render.mjs` 渲染到 `$RUNNER_TEMP` → `kubectl apply -k` → 等 rollout → 顯示 `status`（只顯示、不作為成敗依據）。
workflow 永不接觸治理金鑰。

| 名稱                    | 種類        | 說明                                                       |
| ----------------------- | ----------- | ---------------------------------------------------------- |
| `SIGNER_DEPLOY_ENABLED` | variable    | `true` 才執行                                              |
| `SIGNER_IMAGE`          | variable    | 映像 digest 參照；`render.mjs` 拒絕標籤形式                |
| `SIGNER_NODE_NAME`      | variable    | 放金鑰檔的節點（`kubernetes.io/hostname`）                 |
| `SIGNER_PROFILE`        | variable    | 只接受 `private-playtest` 或 `public`                       |
| `SIGNER_BOOTSTRAP`      | variable    | 逗號分隔的 bootstrap multiaddr，每個都含 `/p2p/<PeerId>`    |
| `SIGNER_INITIAL_CHECKPOINT_BUNDLE_ENABLED` | variable | 選填；只接受 `true` 或 `false`（前後空白不計），沒有設定或空字串視同 `false`，其他值渲染失敗。`true` 時渲染來源檢查點證明 bundle 的唯讀掛載與 `SIGNER_INITIAL_CHECKPOINT_BUNDLE_FILE`（第 4 節），供鏈重生後的新鏈使用 |
| `KUBE_CONFIG`           | secret      | 叢集連線設定；唯一的 secret                                |
| `production`            | environment | 可設定審核者                                               |

## 4. Kubernetes

- `replicas: 1`、`strategy: Recreate`、ReadWriteOnce 資料卷、`nodeSelector` 指定金鑰節點。
- 金鑰以節點專屬 hostPath 唯讀掛入：節點上 `/etc/open4wd-signer/governance.key`（擁有者 10001、權限 0400），容器內
  `/key/governance.key`；資料目錄為 `/data`。
- 鏈重生後的新鏈（`SIGNER_INITIAL_CHECKPOINT_BUNDLE_ENABLED` 為 `true`）：來源檢查點證明的 bundle 以節點專屬 hostPath 唯讀
  掛入，節點上 `/etc/open4wd-signer/initial-checkpoint-bundle.json`，容器內 `/bundle/initial-checkpoint-bundle.json`，並把
  `SIGNER_INITIAL_CHECKPOINT_BUNDLE_FILE` 設為容器內的路徑。檔案由營運者放到金鑰節點，權限要讓 uid 10001 讀得到（hostPath 不套用
  `fsGroup`，例如 0444）；bundle 不含秘密。workflow 不搬運 bundle 檔。常駐 pod 與管理 Job 的範本使用同一組掛載與變數。讀入與驗證 bundle 期間行程的記憶體用量是檔案大小的數倍；部署前以實際大小估算，超過容器的記憶體上限（`deployment.yaml` 為 1Gi）時調高 `resources.limits.memory`，並以 `check` 在同樣的上限下實際跑過一次（`admin-job.yaml` 沒有設定記憶體上限，要在渲染結果的容器加上與 `deployment.yaml` 相同的 `resources.limits.memory`）。
- 安全設定：`runAsNonRoot`、uid／gid 10001、`allowPrivilegeEscalation: false`、`readOnlyRootFilesystem`、丟棄全部能力、
  `RuntimeDefault` seccomp、不掛 service account token；`/tmp` 為 emptyDir。
- 工具預設只外連、不監聽，因此沒有 containerPort 與 Service；NetworkPolicy 拒絕全部入站、出站不限，涵蓋常駐 pod 與管理 Job
  的 pod（以兩者共有的 `app.kubernetes.io/part-of: open4wd-governance-signer` 標籤選取）。
- 只設 liveness：容器內以 exec 存取 `/healthz`。不設 readiness，因為沒有 Service 依賴就緒狀態，而 `/readyz` 在同步閘未過、
  非簽署者或 halted 時回 503，會讓 rollout 誤判失敗。
- halted 時行程不退出、`/healthz` 仍回 200，k8s 看不到 halt。營運者必須另外監看 `/status` 的 `phase`／`haltReason`，或收集
  JSON lines 記錄並對 `level: error` 告警。

### 4.1 Pod Security 例外

Pod Security 的 baseline 與 restricted 都禁止 hostPath；叢集或此 namespace enforce 這兩級時 pod 會被拒。namespace 因此不設
`enforce`，只以 restricted 發出 `warn` 與 `audit`。例外涵蓋兩個唯讀的 hostPath 檔案：治理金鑰，以及鏈重生後新鏈的來源檢查點
證明 bundle。理由：金鑰只存在單一節點、不進任何 Kubernetes 物件或 etcd，配合單一副本、
`Recreate`、ReadWriteOnce 與 nodeSelector 構成「同一把金鑰只在一處執行」的防線。叢集預設 enforce 時，由叢集管理者對此 namespace
明確放寬，並以准入政策或稽核限制此 namespace 只有這一個工作負載。這是[資安規範.md §8](../資安規範.md) 的明列例外。

### 4.2 管理指令

`clear-halt`、`release-lock`、`config-export`、`config-update`、`resync` 與四個鏈重生離線簽署指令（第 6.10 節）和常駐的 `run` 共用資料目錄與實例鎖，執行前必須先停
常駐實例（`kubectl scale … --replicas=0` 並等 pod 結束），否則退出碼 5。`check` 不取實例鎖、不修改資料目錄，常駐實例運作中
也可以執行。k8s 以 `render.mjs` 渲染出的 `admin-job.yaml` 在同一節點與資料卷執行（`backoffLimit: 0`、健康端點停用，與常駐 pod 同受拒絕入站的
NetworkPolicy 涵蓋）；Job 不是 TTY，`release-lock`、`config-update` 先以 `--dry-run` 取得確認字串，`clear-halt`、`resync` 先不帶 `--confirm` 執行一次（需要確認時退出碼 5、不動資料）取得確認字串，再以
`--confirm '<確認字串>'` 重跑。`release-lock` 與 `config-update` 完成後必須把常駐實例啟動回來，寫入的票或設定更新靠
`run` 連線時的 heads 交換傳出。鏈重生後的新鏈上，Job 掛入與常駐 pod 同一份 bundle、帶同一個
`SIGNER_INITIAL_CHECKPOINT_BUNDLE_FILE`：`check`、`release-lock`、`config-export`、`config-update` 讀它，其餘指令不讀
（[程式架構/governance-signer.md](../程式架構/governance-signer.md) 第 3 節）。

## 5. systemd

不使用 Kubernetes 時，從映像以 digest 取出 `/app` 安裝到 `/opt/open4wd-signer`，以非 root 服務帳號 `open4wd-signer` 執行
`/usr/bin/node /opt/open4wd-signer/main.mjs run`：

- 設定檔 `/etc/open4wd-signer/signer.env`（範本不含金鑰與 `SIGNER_LISTEN`）；資料目錄 `/var/lib/open4wd-signer`
  （`StateDirectory`，0700）；金鑰檔權限 0400、擁有者為服務帳號。
- `RestartPreventExitStatus=2 3 5`：用法、設定與前置條件錯誤不自動重啟；`ProtectSystem=strict` 等加固；不設監聽 socket。
- 先 `check` 再啟動；需要實例鎖的管理指令（`clear-halt`、`release-lock`、`config-export`、`config-update`、`resync` 與四個 `rebirth-*`）須先 `systemctl stop`。
- 鏈重生後的新鏈：bundle 檔放在服務帳號讀得到的位置，建議 `/etc/open4wd-signer/initial-checkpoint-bundle.json`（unit 已把這個
  目錄列為唯讀路徑），在 `signer.env` 設定 `SIGNER_INITIAL_CHECKPOINT_BUNDLE_FILE`。unit 設有 `ProtectHome` 與 `PrivateTmp`，
  放在 `/home`、`/root` 或 `/tmp` 之下的檔案服務讀不到。常駐服務與手動執行的管理指令使用同一個設定。

## 6. 營運程序

### 6.1 正式部署前置

- 部署到 private-playtest 或 public 之前，確認網路上的 pinning 節點執行 vendored 帳本接受檢查點控制事件的版本
  （[程式架構/pinning-service.md](../程式架構/pinning-service.md) 第 7 節）。
- 部署值的 `governanceSigners` 必須是正式治理金鑰的 PeerId；公開開發金鑰在非 development 一律被拒
  （[程式架構/governance-signer.md](../程式架構/governance-signer.md) 〔GSIGN-R-008〕）。
- 全網第一個簽署工具（網路上還沒有任何節點回答檢查點查詢）的第一次啟動依第 6.8 節進行。

### 6.2 金鑰

正式金鑰在未連網的機器以 `keygen --out` 產生並離線備份（紙本等）；只放在一個節點。同一把金鑰絕不同時在兩處執行。
上線前確認部署用 kubeconfig 只限此 namespace，且此 namespace 以外禁止任意 hostPath。

### 6.3 遷移與接手

- 嚴禁新舊實例同時運作：先停舊實例、確認已停，再起新實例。資料可不搬：鎖定可由帳本推出，本機鎖定紀錄能一併帶過去更好。
- 工具的實例鎖跨主機接手依賴兩台主機的時鐘；搬移資料卷前先確認舊實例已停、兩台主機都已校時。
- 實例鎖格式含心跳欄位；缺心跳欄位的鎖檔會被拒絕，確認沒有實例在跑之後人工刪除資料目錄內的 `instance.lock`。
- 容器在同一 Pod 內重啟（新行程拿到與舊行程相同的 pid）時，工具把舊鎖視為過期鎖接手並記錄 `instance-lock-taken-over`，
  不需人工處理。接手途中行程被強制終止會留下 `instance.lock.takeover-*` 權杖檔，之後對同一份舊鎖的接手都拒絕（`run` 啟動失敗、
  管理指令回退出碼 5）；確認沒有實例在跑之後人工刪除該權杖檔。
- 同主機的鎖判斷（pid 存活檢查與 pid 重用接手）假設主機名稱相同即共用同一 PID 命名空間。共用同一資料卷的實例不得設定
  相同主機名稱（不使用 `hostNetwork`、不共用宿主機 UTS 命名空間、不手動指定相同 hostname）；k8s 的 Pod 名稱各不相同，本 repo 的範本也不使用這些設定。

### 6.4 halt

halt 不會自行解除。依 `/status` 的 `haltReason` 或記錄排除原因，停掉常駐實例後以 `clear-halt` 逐字確認解除：

| `haltReason`             | 意義與處置                                                                                     |
| ------------------------ | ---------------------------------------------------------------------------------------------- |
| `self-equivocation`      | 同一金鑰對同一錨投了兩個本體：金鑰可能在別處運作或外洩；確認只剩一個實例，必要時換金鑰           |
| `foreign-instance`       | 帳本出現不是本實例寫入的本金鑰投票：停掉其他實例並確認金鑰沒有外洩                             |
| `conflict`               | 帳本記錄了同一 previous 的兩個不同檢查點並已隔離：這個狀態沒有解除指令，處置見表後說明         |
| `lock-store-unavailable` | 投票鎖定紀錄不可用：先修復資料目錄的 `checkpoint-control` 儲存                                  |
| `rule-epoch-unknown`     | 帳本的規則版本不在本版工具的 rulebook：升級工具                                                |
| `instance-lock-lost`     | 實例鎖被別的實例接手或刪除：確認只剩一個實例在運作                                             |
| `checkpoint-chain-conflict` | 對等節點有與本機已採納的鏈互斥、驗得過的檢查點鏈：本機帳本沒有隔離，但兩條有效鏈互斥代表有簽署者重複簽署，處置比照 `conflict` 的步驟 2、3（見表後說明） |
| `checkpoint-chain-ahead` | 本節點是唯一的簽署者，而對等節點有本機最新檢查點之後的有效檢查點（只能由本金鑰簽出）：先確認只剩一個實例、金鑰沒有外洩；本機資料目錄是較舊的副本時，停掉實例後以 `resync` 清空本機帳本資料（第 6.7 節），再 `clear-halt` 並啟動 |
| `halt-record-corrupt`    | `halt.json` 無法解析，原本的原因已無從得知：從記錄的 `halted` 事件查出原因並處理後，以 `clear-halt corrupt` 解除 |
| `halt-record-unreadable` | `halt.json` 存在但無法讀取（權限不足、不是一般檔案）：修正檔案權限或型別後再執行 `clear-halt`；此時 `clear-halt` 不刪除該檔，回退出碼 4 |

`conflict` 的處置：帳本的衝突隔離寫在檢查點 control 內，重啟後仍是隔離，業務讀寫、提案、投票、定稿與之後的採納全部停止，
條目傳輸仍在進行以保留證據（[程式架構/ledger-checkpoint.md](../程式架構/ledger-checkpoint.md) 〔LEDGER-R-042〕）。`clear-halt` 只清工具的
halt 紀錄，不解除帳本的隔離，不得用它讓工具在原鏈上繼續運作。處置步驟：

1. 保留資料目錄，不要刪除或覆寫。
2. 由衝突證據確認共同 previous、兩個候選檢查點與各自的簽署者，查明是否有同一把金鑰簽了兩份；這樣的金鑰以排除處理，不進入新鏈的治理名單。
3. 依 [資料系統.md §19](../資料系統.md) 鏈重生，切點取衝突證據中的共同 previous，或更早的良好檢查點；舊鏈封存。鏈重生的 bundle
   由 pinning 的 `pnpm ledger:rebirth-proof` 從來源鏈 pinning 資料目錄的副本產生
   （[open-4wd-pinning.md §3.4](open-4wd-pinning.md#34-genesis-one-shot-與維運腳本環境變數)），簽署工具的資料目錄可作為額外來源：
   停掉常駐實例，把步驟 1 保留的資料目錄整份複製到別處，以 `--extra-source <副本>` 加入指令；指令讀副本的 `content-blocks/` 與
   `entry-blocks/`，補足所需的內容塊與 log head 條目。要封存的資料目錄不執行 `resync`。名單變更所需的
   退出聲明、背書、接受與公告由各簽署者以第 6.10 節的指令簽署。新部署值的 `chainGeneration` 加 1、`governanceSigners` 填新鏈的治理
   名單、`networkLabel` 沿用、`initialCheckpointProof` 填證明的描述，帳本位址由這三者與證明的 commitment 算出（主 repo 的
   `print:ledger-address -- --profile <name>` 印出算出的位址）。新鏈上簽署工具的部署與第一次啟動見第 6.9 節。

非 halt 的狀態欄位也需要監看（[程式架構/governance-signer.md](../程式架構/governance-signer.md) 第 15 節）：

- `recovery` 長時間停在 `ingest-recovery`：最新檢查點的狀態塊取不到，確認工具至少連上一個持有該塊的節點（例如 pinning 節點）；
  不需要重啟，取到後自行恢復。
- `pendingAnnouncement` 長時間不為 null 或 `count` 持續增加：定稿公告送不出去。`lastErrorCode` 為 `cut-full` 表示本機切面仍在業務上限
  之上，待之後的檢查點使切面縮小後由帳本重送；`certificate-unavailable` 長時間停在同一筆（`oldestCheckpointCid` 不變）時不會自行恢復，
  表示本機儲存遺失了該代的憑證，依第 6.7 節停掉實例後執行 `resync`，清空時一併清除待送出清單；`conflict-quarantine` 表示帳本在
  衝突隔離中而停送，同步閘讀到衝突時工具以 `conflict` halt，依第 6.4 節處理；`count` 到 24 後新的定稿會被拒。
- `sync.behindGenerations` 大於 0：對等節點有本機之後的有效檢查點，同步閘不通過（`checkpoint-sync-behind`）。工具先由一般的條目同步
  與採納追上；`behindReason` 出現（寬限時間過後仍未追上）而 `rebaseAdvised` 為 true 時，工具不會自動處理，由操作者依第 6.7 節以
  `resync` 重新同步。`sync.conflict` 為 true 時同步閘不通過（`checkpoint-sync-conflict`），牽涉本機的鏈時 halt。

### 6.5 卡死時的人工釋放

`release-lock` 只在卡死滿 24 小時等前置成立時可用，前置與殘餘風險確認見
[程式架構/governance-signer.md](../程式架構/governance-signer.md) 第 11 節。執行前必須逐一聯絡其他簽署者完成確認；
完成後重新啟動 `run`。改投之後投票對象可能失去候選資格，這時改投的票不計入、本節點在這一錨不能再釋放；判定與處理見同一節
（聯絡其他簽署者，等這一錨由其他簽署者定稿）。

### 6.6 擴編（候補就位後由一位升到四位）

合法的簽署者名單大小是一位或三位以上；兩位不合法，含兩位名單的設定事件不被帳本接受
（[流程/治理事件.md](../流程/治理事件.md) 第 4.1 節）。門檻為 `floor(2N/3)+1`：三位時門檻為三，任何一位離線檢查點即停止產生；
四位時門檻仍為三，是第一個容得下一位離線的大小。擴編因此採候補方式：維持一位簽署者，候補者先就位並閒置，候補湊滿三位後
由現任一次升到四位；不經過兩位或三位的名單。

擴編前置（未完成不得進行「升到四位」）：

- issue 001566：切面超過業務上限時，三位以上簽署者的檢查點控制事件處理
  （[程式架構/ledger-checkpoint.md](../程式架構/ledger-checkpoint.md) 〔LEDGER-R-110〕 的限制）。
- 知悉 issue 001539：擴編到三位以上之後，任何治理設定變更（含再調整名單）都需要多人收簽，該功能落地前無法進行。

候補期（可長期維持，不改變帳本上的名單）：

1. 候補者各自依 6.2 產生治理金鑰並離線備份，交付 PeerId。
2. 候補者各自部署工具並啟動 `run`。部署值不變；金鑰不在名單內時工具記錄 `governance-peer-not-in-signers`，同步後 `/status` 的
   `phase` 為 `idle`、`notReadyReason` 為 `not-signer`：不提案、不投票、不定稿，只同步帳本並採納檢查點。
3. 現任簽署者照常運作。候補者定期確認自己的 `latestCheckpointCid` 跟得上現任。

升到四位（候補滿三位之後）：

1. 上線確認：三位候補的工具都在執行，`latestCheckpointCid` 與現任相同，`phase` 為 `idle`、`notReadyReason` 為 `not-signer`，
   且與現任及彼此連得上。任何一位未就緒就不進行下一步。
2. 現任簽署者停掉常駐實例，以 `config-export` 取得下一代範本，把 `governanceSigners` 改為四位（現任加三位候補）。
3. `config-update --file … --rationale … --dry-run` 核對差異與確認字串，再以 `--confirm` 寫入。
4. 重新啟動現任簽署者的 `run`。config-update 上鏈後的下一個檢查點仍由舊名單（現任一位）提案並定稿，新名單寫進該檢查點；
   自再下一個檢查點起才由四位負責。現任簽署者必須運作到這個交接檢查點定稿。
5. 交接檢查點定稿後，確認四位的工具都已離開 `not-signer`，並觀察下一個檢查點由新名單定稿。
6. 部署值的 `governanceSigners` 是 genesis 信任根，不修改。

新名單負責的檢查點需要三位在線並完成覆核才能定稿；候補者未就緒就寫入 config-update 時，檢查點會停止產生，而再調整名單同樣需要
新名單的門檻（且受 issue 001539 限制）。所以新成員的部署與同步排在 config-update 寫入之前，上線確認不可省略。

### 6.7 全新資料目錄與重新同步

- 資料目錄沒有這條鏈的檢查點、也沒有「已以創世為起點」紀錄時（全新部署、資料目錄遺失、`resync` 之後），`run` 在開庫前向連上的
  節點查詢最新檢查點並以簽章鏈載入（[程式架構/governance-signer.md](../程式架構/governance-signer.md) 第 8 節）。非 development 的
  profile 找不到任何回答查詢的節點時啟動失敗（退出碼 4）；只有 `SIGNER_MIN_SYNC_PEERS` 為 0（只有 development 可設）時，或全網
  第一個簽署工具第一次啟動時帶了 `--allow-genesis-start`（第 6.8 節），改以創世開庫。啟動失敗的記錄 `runtime-start-failed` 帶
  `clockSuspected: true` 時，表示有節點的檢查點鏈通過了簽章驗證、但代數超過依本機時鐘推得的上限：先校正主機時鐘再重啟。鏈很長時
  啟動會跨好幾個來源的請求額度窗口（每個窗口 60 秒），只要持續有進展就不會因時限失敗，上限為 15 分鐘。記錄帶
  `code: ledger-checkpoint-bootstrap-chain-too-long` 時，表示檢查點鏈比工具跨查詢保留的長度長，其後的部分連同邊界條目
  排不進單一節點的一個額度窗口，連續兩個窗口都只重取到同一段：只連得到同一個節點時，重啟預期得到同樣的結果，要讓
  `SIGNER_BOOTSTRAP` 連得到更多持有這條鏈的節點後再啟動（每個節點各有自己的額度）。
- 以簽章鏈載入要有節點回答查詢：這類啟動前，`SIGNER_BOOTSTRAP` 連得到的節點中必須至少有一個已持有這條鏈；每個執行中的
  節點（瀏覽器、pinning 同步後、其他簽署工具實例）都會回答。
- 本機帳本資料無法開庫，或 `/status` 顯示落後而追不上時：停掉常駐實例 → `resync`（非 TTY 先執行一次取得確認字串
  `resync <chainId>`，再以 `--confirm` 重跑）→ 啟動 `run`。`resync` 不碰金鑰、`libp2p.key`、`halt.json`、固定 Orbit id 與投票鎖定，
  清空前會印出待送出的定稿公告筆數；清空後這些公告不再由本實例送出。中途失敗（退出碼 4）時重跑 `resync` 即可。
- 以簽章鏈載入的節點在第一次自己重算驗過檢查點（採納或定稿）之前，`/status` 的 `sync.trustedBase` 為起點那一代；這只是標示，
  不影響同步閘。

### 6.8 全網第一個簽署工具

正式網路上還沒有任何節點回答檢查點查詢時，第一個簽署工具以全新資料目錄啟動會因找不到來源而失敗。第一次建鏈時由操作者
手動帶上一次性參數（[程式架構/governance-signer.md](../程式架構/governance-signer.md) 第 8 節、
[程式架構/ledger-checkpoint.md](../程式架構/ledger-checkpoint.md) 〔LEDGER-R-120〕）：

1. 依 6.1、6.2 完成前置與金鑰，先 `check`。
2. 第一次啟動時在 `run` 的命令列加上 `--allow-genesis-start`（k8s 為容器 args，systemd 為 `ExecStart`）。參數沒有環境變數，
   不寫進 `signer.env` 或任何部署變數。
3. 確認記錄有 `genesis-start` 警告、`/status` 的 `ledgerStart` 為 `{kind: 'genesis', unconfirmed: true}`。
4. 起來之後立即移除參數，改回一般的 `run` 並重啟；之後的重啟、`resync` 與資料目錄遺失後的恢復都依第 6.7 節由對等節點同步。

參數留著時，下一次重啟會因本機帳本已有起點而拒絕啟動（退出碼 3、記錄 `allow-genesis-start-already-initialized`）；systemd 不自動
重啟退出碼 3。參數只改變「找不到來源」這一種結果：網路上已有節點回答查詢時照常以簽章鏈載入或依來源的回答以創世開庫；啟動過程中
只要有來源回報過檢查點，就不以創世開庫。本機留有先前落盤中斷的殘留時同樣不以創世開庫。工具在開庫前於本機由部署值的簽署者、
網路標籤、世代與 `initialCheckpointProof` 的 commitment（有證明時）算出帳本的 OrbitDB manifest 與位址；部署值的帳本位址必須等於算出的位址，相同時把 manifest 寫入本機
（[程式架構/ledger.md](../程式架構/ledger.md) 〔LEDGER-R-121〕、〔LEDGER-R-122〕）。非 development 的部署值，帳本位址不是由信任根
算出的位址時，`check` 與 `run` 以設定錯誤拒絕（退出碼 3，回報部署值驗證的代碼，例如 `ledger-address-trust-root-mismatch`）。development 的
部署值，位址是字串而有問題時只記為警告，由 `run` 開帳本時擋下，其他啟動檢查都通過時退出碼是 4：位址形狀合法且信任根算得出位址而兩者
不同時，開帳本的比對以 `ledger-trust-root-mismatch` 失敗；位址形狀合法而信任根算不出位址，或位址是字串而不是形狀合法的位址（空字串是
留空，不在此列）時，開帳本以 `TypeError` 失敗。部署值的欄位型別不對時（`stage`、`basePath`、`ledgerAddress`、`networkLabel` 不是字串，
`governanceSigners` 不是陣列或含有不是字串的元素，`chainGeneration`、`genesisTimestamp` 不是數字；缺少欄位也算）不記為警告：`check` 與
`run` 以 `deployment-values-shape-invalid` 拒絕（退出碼 3），development 也一樣。第一次啟動若在開庫時失敗
（退出碼 4），本機不算已有起點，排除原因後帶同一個參數重跑即可。部署值帶來源檢查點證明（鏈重生後的新鏈）時，第一個簽署工具
同樣以這個參數起步，找不到來源時以證明的起始狀態開庫（第 6.9 節）。

### 6.9 鏈重生後的新鏈

鏈重生後的新鏈（[資料系統.md §19](../資料系統.md)）上，簽署工具以來源檢查點證明為起算點經簽章鏈啟動
（[程式架構/ledger-checkpoint.md](../程式架構/ledger-checkpoint.md) 〔LEDGER-R-123〕）：

1. 映像內嵌的部署值帶新鏈的 `ledgerAddress`、`governanceSigners`、`networkLabel`、加 1 的 `chainGeneration` 與
   `initialCheckpointProof`；`genesisTimestamp` 填 rebirth receipt 的值，只作紀錄。
2. 把與部署值同一份證明的 bundle 檔以唯讀方式提供給工具，並設定 `SIGNER_INITIAL_CHECKPOINT_BUNDLE_FILE`：Kubernetes 依
   第 4 節把檔案放到金鑰節點並設 `SIGNER_INITIAL_CHECKPOINT_BUNDLE_ENABLED` 為 `true`，systemd 依第 5 節寫進 `signer.env`。
   bundle 描述的 commitment 必須等於部署值 `initialCheckpointProof` 的 commitment。
3. 使用全新的資料目錄；來源鏈的資料目錄依第 6.4 節保留。
4. 先 `check`：它驗完整份 bundle 與部署值的對應，不寫入資料目錄。
5. 新鏈第一個簽署工具依第 6.8 節帶 `--allow-genesis-start` 第一次啟動：找不到來源時以證明的起始狀態開庫，`/status` 的
   `ledgerStart` 為 `{kind: 'genesis', unconfirmed: true}`；起來之後移除參數。其餘簽署工具與之後的重啟、`resync`、資料目錄遺失
   後的恢復依第 6.7 節由對等節點同步，bundle 的設定保持不變。

工具每次啟動都重新驗 bundle 並把區塊寫入本機內容儲存，與它連線的節點可以向它取得證明區塊；工具預設不監聽，連線由它向
bootstrap 節點發起。bundle 與部署值不對應、讀不到或
驗不過時以退出碼 3 結束（[程式架構/governance-signer.md](../程式架構/governance-signer.md) 第 3 節）。工具把 bundle 檔整份讀入：
區塊位元組合計超過約 384 MiB 的 bundle 讀不進來，讀入與驗證期間的記憶體用量是檔案大小的數倍，容器或服務的記憶體上限要留這個
餘裕（同節）。

### 6.10 鏈重生的離線簽署

鏈重生的名單變更與公告（[資料系統.md §19](../資料系統.md)）由各簽署者以自己的治理金鑰簽署。指令不連網、不開啟帳本儲存，執行前先停掉
常駐實例（指令要取得資料目錄的實例鎖）；選項與退出碼見 [程式架構/governance-signer.md](../程式架構/governance-signer.md) 第 7.1 節。

| 指令 | 由誰執行 | 輸入檔的來源 |
| --- | --- | --- |
| `rebirth-withdraw --request <檔>` | 要退出的成員 | pinning 的 `--withdrawal-request-out` |
| `rebirth-endorse --request <檔>` | 剩餘名單的成員 | pinning 的 `--membership-request-out` |
| `rebirth-accept --request <檔>` | 新成員 | 與背書同一份待簽檔 |
| `rebirth-announce-sign --announcement <檔> --bundle <檔> --role <source\|target>` | `target`：新鏈的每一位治理簽署者；`source`：剩餘名單的成員 | 主 repo 的 `release:rebirth-announcement -- prepare` 與 pinning 產生的 bundle |

步驟：

1. 停掉常駐實例，先帶 `--dry-run` 執行，讀摘要與 digest。
2. 核對摘要。退出、背書與接受三個指令不核對切點與重複簽署的證據：操作者須自行比對摘要的「切點」與議決的切點檢查點 CID 逐字相同，
   並與其他簽署者比對來源鏈、新鏈世代與名單；背書與接受的簽署者另比對 digest 相同。退出聲明的摘要中，「簽署內容」是簽章涵蓋的欄位，
   「參考資訊，不在簽署內容內」列出的網路標籤與基準名單不受簽章涵蓋。`rebirth-announce-sign` 以 bundle 離線核對公告在典禮時間以外的
   每一項，操作者核對切點、新鏈位址與新名單符合議決的內容，典禮時間等於新鏈 receipt 的 `genesisTimestamp`。
3. 帶 `--out <檔>` 執行並逐字輸入確認字串，產生簽章檔；檔案已存在時不覆寫。
4. 把簽章檔交給產生 bundle 的操作者（`--signature`），或組裝公告的發布者（`attach --signature`）。簽章檔不含私鑰。

同一人具 `source` 與 `target` 兩種身分時，公告各簽一份。沿用名單（`carried`）的鏈重生只簽公告，不需要退出、背書與接受。

## 7. 耦合點

| 對象                          | 耦合                                                                                    |
| ----------------------------- | --------------------------------------------------------------------------------------- |
| 主 repo `open-4wd`            | 程式、打包、映像建置與內嵌部署值；映像以 digest 引用                                     |
| `open-4wd-pinning`            | bootstrap 對象之一；pinning 服務以簽章鏈啟動時向已在線的簽署工具查詢檢查點，vendored 帳本接受檢查點控制事件 |
| 部署值                        | `governanceSigners` 填正式治理金鑰 PeerId（[部署實際值與初始拓撲](部署實際值與初始拓撲.md)） |
| 資安                          | [資安規範.md §8](../資安規範.md) 容器基線；hostPath 金鑰與來源檢查點證明 bundle 為明列例外（§4.1）               |
