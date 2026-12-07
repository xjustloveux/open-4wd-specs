---
type: impl-flow
domain: ["共識帳本"]
summary: 程式級流程圖：Checkpoint／Partition／Sync
authority: 程式架構/ledger.md
slug: null
---
# Ledger

<!-- generated:impl-flow-header:start -->
> **文件角色**：implementation flow 投影；圖與步驟不得另建產品規則或參數 authority。

| Implementation authority | 產品 canon／流程 | 全域索引 |
| --- | --- | --- |
| [ledger.md](../ledger.md) | [資料系統](../../資料系統.md) · [比賽結算](../../流程/比賽結算.md) | [流程.md §2](../../流程.md#2-各模組流程圖索引) |
<!-- generated:impl-flow-header:end -->
## 三層架構

```mermaid
graph TB
    subgraph Layer3[Checkpoint 層]
        CP1[較早 Checkpoint]
        CP2[前一 Checkpoint]
        CP3[Checkpoint N]
        CP1 --> CP2 --> CP3
    end

    subgraph Layer2[Derived State 層]
        DS[Derived State<br/>balances/ratings/blacklist...]
    end

    subgraph Layer1[Event Log]
        E1[Event 1]
        E2[Event 2]
        E3[...]
        En[Event N]
        E1 --> E2 --> E3 --> En
    end

    Layer1 -->|推導| Layer2
    Layer2 -->|快照| Layer3

    classDef local fill:#e8f3ec,stroke:#3f8f5f,stroke-width:1.4px,color:#173525;
    classDef consensus fill:#fdf3df,stroke:#c08a2d,stroke-width:1.4px,color:#3d2c0d;
    classDef chain fill:#e7eefb,stroke:#3f6bb0,stroke-width:1.4px,color:#152848;
    class Layer1 local
    class Layer2 chain
    class Layer3 consensus
```

## 事件溯源範例

```mermaid
sequenceDiagram
    participant E as Event Log
    participant D as Derived State

    E->>D: UgcUploadEvent
    Note over D: 建立 UGC record 並套用上鏈費
    E->>D: MatchResultEvent
    Note over D: 驗證 anchor 後套用排名、信譽與經濟 settlement
    E->>D: UgcSponsorBurnEvent
    Note over D: 套用贊助燒幣與作品永久聚合

    Note over D: 純函數推導<br/>可隨時從 Event 1 重算
```

## Checkpoint 提案流程

```mermaid
sequenceDiagram
    participant A as 指定提案者（本輪）
    participant L as 帳本（OrbitDB log）
    participant B as 其他治理 signer
    participant F as 任一節點（定稿者）
    participant P as Pinning

    A->>A: 先定 timestamp 與 round，以候選折疊成形狀態
    A->>A: 檢查觸發條件，寫入並 pin 狀態與 signer set 塊
    A->>A: 寫鎖 → 簽本體
    A->>L: ledger-checkpoint-proposal（本體 + 提案者一票）
    L-->>B: 複寫條目，待定稿索引收錄本體
    B->>B: 覆核（便宜檢查 → 重算比對）
    B->>B: 寫鎖 → 簽本體
    B->>L: ledger-checkpoint-signature（一票）
    L-->>F: 待定稿索引見本體達 quorum
    F->>F: 組憑證並裁成 quorum 份，邊界唯讀驗證 → 存檔
    F->>F: journal（連同公告待送出）→ pointer → boundary → journal clear
    F->>L: ledger-checkpoint-certificate（定稿公告，寫入失敗時由帳本依退避重送）
    L-->>P: 採納公告並 pin 本體、狀態與 cold 分區
    Note over L,P: 公告因切面容量被拒時不落盤，仍送進同一個採納佇列
```

定稿的提交順序、公告的重送與採納的來源見 [../ledger-checkpoint.md §3](../ledger-checkpoint.md#3-帳本檢查點ledgercheckpoint演算法)
（`finalizeCheckpoint` 條、〔LEDGER-R-041〕、〔LEDGER-R-046〕）。

## 新玩家 Sync 流程

```mermaid
flowchart TD
    Start([本機沒有檢查點的節點連線]) --> Query[向多個來源查詢最新檢查點]
    Query --> Result{查詢結果}
    Result -->|找不到來源| Retry[間隔後重新查詢]
    Retry -->|時限內| Query
    Retry -->|沒有進展的時限或總時限到| Fail([不開庫，可重試])
    Result -->|兩條有效鏈互斥| Stop([不開庫並回報互斥])
    Result -->|來源回報尚無檢查點，這次啟動中沒有來源回報過檢查點| Genesis[以創世開庫]
    Result -->|來源回報尚無檢查點，但這次啟動中曾有來源回報過檢查點| Retry
    Result -->|驗過的簽章鏈| State[取最新一代的狀態塊並檢查]
    State --> Boundary[向持有最新一代的來源取邊界條目]
    Boundary --> Persist[落盤：各代本體與憑證、簽署者集合、邊界條目、同步中標記、latest]
    Persist --> Open[以最新一代的 heads 為邊界開庫]
    Open --> Pull[分頁補檢查點之後的條目]
    Pull --> Ready([進入遊戲，標示同步中])
    Genesis --> Ready
    Ready --> Adopt[第一次以全量重算採納或定稿成功]
    Adopt --> Clear([解除同步中標記])

    classDef local fill:#e8f3ec,stroke:#3f8f5f,stroke-width:1.4px,color:#173525;
    classDef consensus fill:#fdf3df,stroke:#c08a2d,stroke-width:1.4px,color:#3d2c0d;
    classDef chain fill:#e7eefb,stroke:#3f6bb0,stroke-width:1.4px,color:#152848;
    class Ready,Clear local
    class Stop,Fail consensus
    class Result chain
```

查詢、驗證、落盤順序與失敗代碼見 [../ledger-checkpoint.md §4.2](../ledger-checkpoint.md#42-檢查點同步協定與以簽章鏈啟動)
（〔LEDGER-R-111〕 至 〔LEDGER-R-116〕）；已有檢查點而落後的節點見 〔LEDGER-R-118〕。

## DAG 合併與衝突失效

```mermaid
flowchart TD
    Receive[收到新 heads] --> Cut{每個 parent 都在檢查點切面內<br/>且時鐘恰為 parent 最大值加 1?}
    Cut -->|否| Reject[stale-parent 或 clock-mismatch：整批不落盤]
    Cut -->|是| Merge[合併可達完整 DAG]
    Merge --> Order[依 canonical total order replay]
    Order --> Dedup{單簽事件低於年齡下限<br/>或事件鍵已在去重集合?}
    Dedup -->|是| Skip[不套用、不記事件鍵、狀態不變]
    Dedup -->|否| Guard{foldGuard：符合寫入准入的事件 schema<br/>且簽章通過?}
    Guard -->|否| Skip
    Guard -->|是| Verify[規則簿：各 reducer 的 timeless fold 守門]
    Verify --> Conflict{同一回合 anchor 衝突?}
    Conflict -->|否| Apply[套用唯一合法事件<br/>接受後記下事件鍵]
    Conflict -->|是| Invalid[該回合 consensus-invalid]
    Invalid --> Evidence[RaceAbortEvidenceEvent 可記錄失效證據]
```

fold 的判定順序、多簽事件低於年齡下限時的處置與記鍵規則見 [../ledger.md](../ledger.md) 〔LEDGER-R-124〕；reducer 判定無效而不改領域欄位的事件仍屬被接受、記下事件鍵。

## 比賽結果簽章

```mermaid
sequenceDiagram
    participant P1 as 完賽者 1
    participant P2 as 完賽者 2
    participant Ps as 完賽者 3..N
    participant L as Ledger

    Note over P1,Ps: 比賽結束

    P1->>P1: 計算最終排名
    P1->>P2: 廣播排名 + 簽章
    P2->>P1: 驗證 + 簽章
    P2->>Ps: 廣播
    Ps->>P1: 各自簽章

    P1->>P1: 收集 MatchResult 所需嚴格多數簽章
    P1->>L: appendEvent match-result
    Note over L: 排名上鏈
```

## DerivedState 推導效能

```mermaid
flowchart LR
    subgraph 全量重算
        E1[Event 1] --> Sum[累計]
        E2[Event 2] --> Sum
        E3[...] --> Sum
        En[Event 100k] --> Sum
        Sum --> S1[Derived State]
    end

    subgraph 增量推導
        CP[Checkpoint<br/>含 derived_state] --> S2[載入]
        E1k[Event 1k 從 checkpoint 後] --> Apply[逐步套用]
        Apply --> S2
    end

    classDef local fill:#e8f3ec,stroke:#3f8f5f,stroke-width:1.4px,color:#173525;
    classDef consensus fill:#fdf3df,stroke:#c08a2d,stroke-width:1.4px,color:#3d2c0d;
    class 增量推導 local
    class 全量重算 consensus
```

## 事件分類

```mermaid
mindmap
  root[Ledger Events]
    經濟
      SlotPurchaseEvent
      UgcSponsorBurnEvent
      上鏈費只燒於 UgcUploadEvent；UgcForkEvent 免費
    UGC
      UgcUploadEvent
      UgcForkEvent
      UgcMaintenanceEvent
    比賽
      MatchResultEvent
        含 rounds 陣列 + 總名次
        完整 gridProof + loadout proofs
        inline roundAnchors
        不含 payout 或 frontier
      RaceConsensusAnchorEvent 回合唯一共識錨，綁 grid digest + seed
      RaceLeaveEvent 本人主動離場成本
      RaceAbortEvidenceEvent consensus-invalid 證據
    Moderation
      ReportEvent
      ReportRevokeEvent
      ArbitrationVoteEvent
      ArbitrationAttestEvent
      ArbitrationResultEvent
      BlacklistEvent
    信譽
      (純 derive、無獨立事件)
    UGC Rating
      UgcRateEvent
      UgcRateRevokeEvent
    Config
      ConfigUpdateEvent
      AssetVersionUpgradeEvent
    Checkpoint
      LedgerCheckpointProposalEvent 提案（本體 + 提案者一票）
      LedgerCheckpointSignatureEvent 投票
      LedgerCheckpointCertificateEvent 定稿公告
```
