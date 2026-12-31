---
type: impl
domain: []
summary: 五個已接線抽象介面＋一個保留接縫＋共用型別與同版守門
authority: null
slug: null
---

# interfaces（跨模組介面契約）

> **本檔角色**：跨模組的**介面契約層** —— 共用型別、五個已接線的可替換抽象介面（`SignalingProvider` / `PhysicsEngine` / `Ledger` / `KeyManager` / `PinningProvider`），以及一個保留接縫 `AssetStorage` 的 TypeScript 定義。
> 各介面的**實作**見對應 `程式架構/` 模組（signaling-service / network-sync / ledger / key-manager / pinning-service…）；介面 I/O 中的**領域型別設計**（skill / entity / weapon / 材質）見 canon 主檔（車輛組裝 / 零件與場景 / 材質表 / 建模參數分冊）。對應 `src/interfaces/`。

五個已接線介面各有 TypeScript 定義、現行實作與測試替身（[testing.md](testing.md)），由
同一 app build 的型別檢查與 provider tests 維持一致（[§8](#8-同版守門)）。`AssetStorage`
是保留接縫，首發尚無實作且目前不注入。

## 1. 共用型別

```typescript
export type CID = string; // 任何 IPFS 內容的 CID
export type PeerId = string; // libp2p peer 識別碼
export type Signature = Uint8Array; // Ed25519 簽章（64 bytes；Brand 版見 程式參數/共通規則.md §19.1、hex 僅顯示 / log 用）
export type Timestamp = number; // UNIX 毫秒

/** 結果型別（避免 throw） */
export type Result<T, E = Error> =
  { ok: true; value: T } | { ok: false; error: E };

```

**P2P 即時訊息**的簽章酬載統一用 [key-manager.md §9 `SignedPayload<T>`](key-manager.md)（`{ payload, timestamp, nonce, signer, signature }`，nonce 防重放見 [資安規範.md §3.4](../資安規範.md)）；**ledger 事件不走 SignedPayload**——事件無 nonce，用 `BaseEvent.signature` / 多簽 `signatures[]`，重放由 fold 端的業務冪等守門處理（累積型 reducer 自帶 matchId／CID／事件 id 等鍵，[ledger.md](ledger.md) LEDGER-R-058），首播 ±30s 只擋即時廣播（[資料系統.md §11](../資料系統.md) 劃界）。

## 2. SignalingProvider

```typescript
export interface SignalingSession {
  readonly providerId: string;
  readonly scope: string; // room:<roomId> | match:<matchId>
  readonly peers?: readonly PeerId[]; // 精確 roster 僅部分 transport 提供
  send(target: PeerId, message: SignalMessage): Promise<Result<void>>;
  onMessage(
    handler: (
      from: PeerId,
      message: SignalMessage,
      meta: { readonly nonce: string },
    ) => void,
  ): Unsubscribe;
  onPeerJoined?(handler: (peer: PeerId) => void): Unsubscribe;
  onPeerLeft?(handler: (peer: PeerId) => void): Unsubscribe;
  isOpen?(): boolean;
  onClose?(handler: () => void): Unsubscribe; // unexpected transport loss only
  close(): Promise<void>;
}

export interface SignalingProvider {
  readonly providerId: string;
  readonly priority: number; // 越小越優先嘗試
  openSession(input: {
    readonly localPeerId: PeerId;
    readonly scope: string;
  }): Promise<Result<SignalingSession>>;
  isHealthy(): Promise<boolean>;
}

export type SignalMessage =
  // 握手 3 型；傳輸 envelope 見 signaling-service.md §2 signed signal-v1
  | { type: "sdp-offer"; sdp: string }
  | { type: "sdp-answer"; sdp: string }
  // answer 的 SDP 帶標明所回應 offer 的專案屬性行，撥號端去掉後交給瀏覽器
  // candidate 由送出端轉成只含四個欄位的普通物件；空字串的收集結束通知不送
  | { type: "ice-candidate"; candidate: RTCIceCandidateInit };

export type Unsubscribe = () => void;
```

**正式實作**見 [signaling-service.md](signaling-service.md)／
[peer-discovery.md](peer-discovery.md)：設定中的 `wss://` 端點依順序嘗試第一個健康者，
並同時開啟 `GossipsubSignalingProvider`。兩者以 canonical scope 隔離；
`SignalingMux` 對 signaling 房域名單上的對象經 signaling 送出，對象不在名單或名單未知時依最後入站 transport 回覆，其餘經 Gossip；同一個 offer 已由目前的 signaling 連線送給該對象時，補送經 Gossip；跨 transport 以 signed nonce 去重。signaling 斷線時房間在線狀態留在 Gossip 收送，依 `ROOM_RECONNECT_BACKOFF_MS` 與 `ROOM_RECONNECT_JITTER_RATIO` 重新連線。
active transport 意外關閉時，mux 以 `onClose` 通知 room dialer 原子替換整個 provider chain；
明示 `close()` 不發通知，也不觸發重連。
配對、房間公告、RoomId 存在性與觀戰許可不屬此介面，分別由 Gossip matchmaking、
房間發現表與房主 P2P DataChannel 負責。

## 3. PhysicsEngine

```typescript
export interface StartGridPlacement {
  slot: number;
  playerCount: number;
}

export interface PhysicsEngine {
  readonly engineName: string;
  readonly engineVersion: string; // runtime 完整核心身份，SavedState 全等核對（配對 rapier_version 為同一字串）
  initWorld(config: PhysicsWorldConfig): Promise<Result<void>>;
  loadVehicle(vehicleSpec: VehicleSpec, startGrid?: StartGridPlacement): Result<VehicleId>;
  loadTrack(trackSpec: TrackSpec): Result<TrackId>;
  step(inputs: ReadonlyArray<PlayerInput>): StepOutput; // 推進一 frame（固定 60Hz）
  saveState(): OwnSavedState; // rollback savestate；純讀取，回傳參照登記為本機自產
  isOwnSavedState(state: SavedState): state is OwnSavedState; // 同一份自產參照才為 true
  savedStateFrame(state: SavedState): number | null; // side-effect-free 完整 schema/topology inspect
  loadState(state: SavedState): void; // 外來快照：完整驗證
  loadOwnState(state: OwnSavedState): void; // rollback 本機信任載入；非自產（含偽造品牌）拒絕
  inputSchemaForPeer(peerId: PeerId): ReadonlyArray<SkillSlot> | null;
  computeMeshVolume(meshBytes: Uint8Array): Result<number>; // WASM 內，整數量化
  computeMeshSurfaceArea(meshBytes: Uint8Array): Result<number>;
  computeMeshFingerprint(meshBytes: Uint8Array): Result<MeshFingerprint>; // 防複製，見 anti-piracy.md
  computeStateHash(): string; // desync 偵測，見 network-sync.md
  destroy(): void;
}

export interface PhysicsWorldConfig {
  gravity: Vec3;
  timestep: number; // 鎖死 60Hz（1/60 s）；render catch-up 與 CCD 子步上限不由 caller 設定
}
export type Vec3 = [number, number, number];
```

### 3.1 載入 / Input 型別

```typescript
export interface VehicleSpec {
  vehicleId: VehicleId;
  parts: ReadonlyArray<PartInstance>;
  totalMassGrams: number; // 組裝後有效質量；passive weapon 減重已套用，PartInstance 烘焙值不變
  motor: { torqueRatio: number; autoInputMw: number }; // motor 宣告＋體積派生輸入上限
  battery: { configuredOutputMw: number; energyCapacityMj: number };
  chipSlots: ReadonlyArray<SkillSlot>; // Σ allocationPct ≤ 100
  weapon?: VehicleWeaponSpec; // 未裝＝省略；passive 仍占 weapon 槽
  // 重心／慣量等組裝產物隨車輛組裝層收斂
}

export interface VehicleWeaponSpec {
  passive: boolean; // true＝純物理被動（allocationPct＝加持總量）
  branch?: WeaponBranch; // active 必填
  passiveWeightSplitPct?: number; // passive 專屬：減重 vs 抗性（0–100、預設 50、組裝層）
  ammoCount?: number; // launch 滿彈；必須等於 physics.projectiles.length
  physics?: WeaponPhysicsSpec; // active 必填；runtime 不推斷替代 box／sphere
  projectileIndependentDurability?: boolean; // launch 必填（缺省 extras＝false）；非 launch 不得出現
}

export interface SourceMassProperties {
  readonly principalInertiaPerKgM2: Vec3; // 來源質心處主慣量/kg，m²；不從接觸凸包重算
  readonly inertiaFrame: readonly [number, number, number, number]; // proxy-local 單位四元數
}
export interface PartColliderPiece {
  readonly pointsM: ReadonlyArray<Vec3>; // deterministic convex support points，4..98
  readonly shape?: ProxyCylinderShape; // 僅 tire／roller 滾動面：判圓 cylinder 取代凸 hull
}
// 節點層（D-20261117-02）：一個網格節點一筆；質量、熱、接觸面積與磨耗在節點，碰撞形狀在 colliders。
// 非武器零件的 colliders 是作者資料（D-20261118-01）：編輯器產生後烘入；判圓節點的 cylinder 由收件端依網格重算。
export interface PartPhysicsProxy {
  readonly nodeName: string;
  readonly sourceNodeIndex: number;
  readonly material: MaterialId;
  readonly massGrams: number;
  readonly thermalExchangeFactor: number;
  readonly thermalContactAreaM2: number;
  readonly contactAreasM2: DirectionalContactAreasM2;
  readonly wearCapacityJ?: number;
  readonly centroidM: Vec3;
  readonly massProperties: SourceMassProperties;
  readonly colliders: ReadonlyArray<PartColliderPiece>; // 零到多塊；空＝只承載質量（非武器零件）
}
export interface WeaponPhysicsProxy {
  readonly nodeName: string;
  readonly material: MaterialId;
  readonly massGrams: number;
  readonly contactAreasM2: DirectionalContactAreasM2;
  readonly wearCapacityJ?: number;
  readonly centroidM: Vec3;
  readonly massProperties: SourceMassProperties;
  readonly pointsM: ReadonlyArray<Vec3>; // 武器管線仍一個節點一塊
  readonly shape?: ProxyCylinderShape;
}
export interface WeaponPhysicsActuator {
  actuatorIndex: number;
  pivotNode: string;
  pivotPose: { positionM: Vec3; rotation: [number, number, number, number] };
  axisM: Vec3;
  maxAngleDeg: number;
  speedWeight: number;
  phaseOffsetDeg: number;
  motionCurve: "sin" | "linear";
  payload: ReadonlyArray<WeaponPhysicsProxy>;
  joints: ReadonlyArray<{
    fromNode: string;
    toNode: string;
    type: "revolute" | "spherical";
    anchorM: Vec3;
    axisM?: Vec3;
  }>;
}
export interface WeaponPhysicsSpec {
  version: 1;
  axisPose: { positionM: Vec3; rotation: [number, number, number, number] };
  fixedProxies: ReadonlyArray<WeaponPhysicsProxy>;
  actuators: ReadonlyArray<WeaponPhysicsActuator>;
  projectiles: ReadonlyArray<{
    projectileIndex: number;
    nodeName: string;
    pose: { positionM: Vec3; rotation: [number, number, number, number] };
    proxy: WeaponPhysicsProxy;
    durability?: { heatCapacityJPerC: number; ambientConductanceWPerC: number; thermalLimitC: number | null }; // 僅彈體獨立耐久開啟
    fluidPayload?: {
      volumeM3: number; // Stage 3 套用變換後重算的 canonical 體積
      behavior: "grip_loss" | "sticky" | "freeze" | "burn" | "corrosive";
      params: Readonly<Record<string, number>>;
    };
  }>;
}

/** 零件類型（8 類；單一來源——material-params／builtin-assets 由此 re-export） */
export type PartType =
  | "chassis"
  | "body"
  | "tire"
  | "motor"
  | "battery"
  | "roller"
  | "chip"
  | "weapon";

export interface PartInstance {
  cid: CID;
  partType: PartType;
  meshBytes: Uint8Array; // 視覺／指紋用；物理載入不從此重推幾何（改讀 bakedGeometry）
  /** 多材質宣告陣列（單材質寫成單元素）。宣告格式見 建模參數.md（材質宣告）；
   *  場景檢核由 material 的 forbidden_scopes / allowed_part_types 自動處理，見 材質表.md §8。 */
  materials: ReadonlyArray<{ mesh_node: string; material: MaterialId }>;
  mountTransforms: ReadonlyArray<MountTransform>;
  bakedGeometry: BakedPartGeometry; // 物理載入唯一幾何來源（GLB extras 烘焙、整數量化）——不從 mesh 重推＝跨 peer 決定性
}
/** 零件烘焙幾何：質量與單一能量域熱輸入 */
export interface BakedPartGeometry {
  aabbMinM: Vec3;
  aabbMaxM: Vec3;
  volumeM3: number;
  surfaceAreaM2: number;
  massGrams: number;
  heatCapacityJPerC: number; // Σ(massKg × specificHeat)
  ambientConductanceWPerC: number; // exposed area × capped conductivity factor
  thermalLimitC: number | null; // PhysicsManifest.geometry.thermalLimitC；weakest non-null
}
export type VehicleId = string;
export type TrackId = string;
export type MaterialId = string;
export type MountTransform = { node: string; matrix: number[] /* 16 */ };

export interface TrackSpec {
  trackId: TrackId;
  meshBytes: Uint8Array;
  config?: TrackConfig; // 只由 admitted PhysicsManifest hydrate；runtime 禁讀 extras
  materials?: ReadonlyArray<{ meshNode: string; material: MaterialId }>;
  collision: TrackCollisionSpec; // admitted manifest 的碰撞體分段（必填；無牆條帶時 wallStrips 為空陣列）
}
export interface TrackCollisionSpec {
  groundCellM: number; // 地面 XZ 格邊長（m），2–16
  wallStrips: ReadonlyArray<TrackWallStrip>;
}
export interface TrackWallStrip {
  meshNode: string; // 牆 sub-mesh 節點（獨立 solid region）
  rings: ReadonlyArray<Vec3[]>; // 截面環序列；≥2 環、每環 ≥3 點、點數與繞向一致
}
export interface TrackConfig {
  trackType: "open" | "fixed";
  lapMode: "linear" | "loop";
  route: ReadonlyArray<RoutePoint>; // RP1 起點、RPn 終點
  checkpoints?: ReadonlyArray<{ positionM: Vec3; halfExtentsM: Vec3 }>; // 依序通過、segment-AABB sweep
  respawnPoints?: ReadonlyArray<TrackRespawnPoint>; // 掉出 fade in（無＝RP1）
  killZones?: ReadonlyArray<{ minM: Vec3; maxM: Vec3 }>; // chassis COM segment-AABB sweep
  magnetSources?: ReadonlyArray<TrackMagnetSource>; // 靜態磁源（N 極＝宣告向量）
  weather?: { type: "normal" | "rain" | "snow"; temperatureC: number };
  gravity?: { direction: Vec3; strengthMps2: number };
  entities?: ReadonlyArray<TrackEntitySpec>; // entityIndex 連續；typed topology 見零件與場景 §10
  // 場地 fluid zone 非宣告欄位＝材質 is_fluid 派生 sensor trimesh（behavior / params 隨材質定義，材質表.md）
}
export interface RoutePoint {
  positionM: Vec3;
  forward: Vec3;
  up: Vec3; // authored surface normal；不得由 gravity／camera 推測
  widthM: number;
}
export interface TrackRespawnPoint {
  positionM: Vec3;
  forward: Vec3;
  up: Vec3;
}
export interface TrackMagnetSource {
  positionM: Vec3;
  strengthN: number;
  nPole: Vec3;
}

export interface PlayerInput {
  peerId: PeerId;
  frame: number;
  events: ReadonlyArray<InputEvent>;
}

export type InputEvent = SkillTriggerInput | LeaveInput;

export interface SkillTriggerInput {
  type: "skill-trigger";
  skillId: SkillId;
  isHoldTick: boolean;
} // 觸發 chip slot 上的 skill；isHoldTick=Hold 型按住期間每 dt tick；強弱由該 slot allocation_pct 決定（見 車輛組裝.md）
// 玩家賽中唯一操控輸入 = 技能觸發：迷你四驅車**無轉向**（滾輪貼牆自走）；橫向位移 = swerve_left / swerve_right 技能（賽內機制.md §2.4.1 鍵位）

export interface LeaveInput {
  type: "leave";
} // 流內離場：peer 在已簽輸入流內宣告自該幀起退出本回合；必須單獨成幀，只承認第一次，之後的輸入由引擎忽略（network-sync.md §7.4、physics-engine.md §2.10）

/** 8 種 skill enum（設計見 車輛組裝.md / 建模參數.md skill slot）*/
export type SkillId =
  | "boost"
  | "brake"
  | "swerve_left"
  | "swerve_right"
  | "jump"
  | "slam"
  | "stabilize"
  | "weapon";

/** chip 的 skill slot：種類 + 動能比例（1–100 整數，整顆 chip 各 slot allocation_pct 總和 ≤ 100）*/
export interface SkillSlot {
  skill: SkillId;
  allocationPct: number;
}

/** 場地 entity 3 類（見 零件與場景.md §10）*/
export type EntityType = "decoration" | "kinematic_move" | "kinematic_conveyor";
export type MotionCurve = "sin" | "step" | "linear"; // kinematic_move 位移曲線

/** 武器分支（active weapon；設計見 建模參數.md weapon 分支 extras / 車輛組裝.md）*/
export interface WeaponBranch {
  mainMeshNode: string; // 主物件 mesh node（依 mechanism 解釋）
  mechanism: "magnet" | "launch" | "general";
  // magnet：無欄位（強度由 chip allocation_pct 決定，N 極方向 = Axis empty +Z）
  // launch：無欄位（子彈 = mainMeshNode 子節點 mesh；落地行為由 bullet 材質決定）
  // general：actuators 有項 = general_actuated（每項一個驅動 pivot），無 = general_push
  actuators?: WeaponActuator[]; // general：≤ MAX_WEAPON_DRIVEN_PIVOTS，見 建模參數/零件與共用介面.md §3.7
}
export interface WeaponActuator {
  pivotNode: string;
  rotationAxis: [number, number, number];
  maxAngleDeg: number; // 1..360（360 連旋 / <360 揮）
  speedWeight?: number; // 預設 1，正規化權重（ωᵢ ∝ weight/Σ）
  phaseOffsetDeg?: number; // 預設 0，相位偏移角度 0..360（與功率脫鉤、相對相位恆定）
  motionCurve?: "sin" | "linear";
  meshNode?: string; // payload A：剛體轉子
  chain?: string[]; // payload B：Chain_Segment 節點名（歸屬清單；鏈序依 GLB children）
}
```

Race HUD 另輸出固定順序的 `skillDisableReasons`：`disallow-chip → chip-broken →
functional-disabled → physics-retired → eliminated → quit → energy-depleted`；本機車況尚不可得時使用
`state-unavailable`。陣列非空即代表所有主動技能槽 disabled 且 active=false。每個技能槽另帶選填的 `unavailableReason`（`burned`／`energy-depleted`／`weapon-broken`／`ammo-empty`／`unavailable`）與 `ammoRemaining`；武器零件損壞與彈藥用盡只停用武器槽，不進 `skillDisableReasons`。這是由當幀
`VehicleState`、逐回合規則與本車 `RaceProgress.quitAtFrame` 推導的 presentation/input authority，不持久化成另一個
latch。RacePage 只在 enabled→disabled 邊沿釋放現有 hold，並在任何停用原因存在時於播放音效與
`feedInput` 之前拒絕新 press；物理引擎仍保留獨立 fail-closed 驗證。

### 3.2 輸出型別

```typescript
export interface StepOutput {
  frame: number;
  vehicleStates: ReadonlyMap<VehicleId, VehicleState>;
  collisions: ReadonlyArray<CollisionEvent>;
  finishedVehicles: ReadonlyArray<VehicleId>; // 累計完賽集合（vehicleId 排序＝canonical、非名次）；⚠️完賽幀不得取首次觀測 frame（rollback 重播修正下各 peer 可能不同）——共識完賽幀＝引擎 sim state `RaceProgress.finishedAtFrame`（入 snapshot 與 hash；引擎 `raceProgressOf(vehicleId)` 讀點），RoundResult 名次／finishTimes 由此排
  trackEntities?: ReadonlyArray<TrackEntityState>; // pose／fatigue／broken／fragment presentation；entityIndex 排序
}
export interface VehicleState {
  position: Vec3;
  rotation: [number, number, number, number]; // quaternion
  velocity: Vec3;
  angularVelocity: Vec3;
  weaponNodes?: ReadonlyArray<WeaponNodePose>; // 只允許 baked node-name domain
  parts: ReadonlyArray<PartState>; // per-part fatigue / temperature / broken
  weaponProjectiles?: ReadonlyArray<ProjectileState>; // 僅彈體獨立耐久開啟：每顆預載彈耐久；broken 不計致毀
  enduranceRemainingPct: number; // 0~100 = battery 剩餘 / 初始 × 100
  weaponAmmoRemaining?: number; // 僅主動發射型武器：剩餘彈數；純呈現輸出，不進快照與觀戰 wire
  wheelHinges?: ReadonlyArray<WheelHingeState>; // 每顆未損壞的 tire／roller：{ partIndex, angleRad, angularVelocityRadS }；唯讀衍生值，不進快照與雜湊
}
export interface WeaponNodePose {
  nodeName: string;
  space: "vehicle" | "world"; // attached body delta／released projectile world pose
  position: Vec3;
  rotation: [number, number, number, number];
  fired: boolean;
}
export interface PartState {
  partIndex: number;
  fatigue: number; // 0~1，衝撞 / 腐蝕 / 磨耗對稱累積（不可逆）；universal 閾值 1.0；broken 後凍結 1.0
  temperature: number; // °C，per-part 即時（可逆）
  broken: boolean; // 任一路徑達破壞（fatigue ≥ 1.0 / 一擊 stress > ultimate × K_STRESS_BURST_FACTOR / 積分後 T_next > thermalLimitC）
}
export interface ProjectileState {
  projectileIndex: number;
  fatigue: number;
  temperature: number;
  broken: boolean; // 發射前損毀；可用彈藥＝未發射且未損毀者
  breakFrame: number | null; // 發射前損毀的權威 fixed frame
}
export type CollisionEvent = {
  a: VehicleId | TrackId;
  b: VehicleId | TrackId;
  point: Vec3;
  relativeSpeed: number;
};
export type SavedState = Uint8Array; // Rapier 序列化；不可變形狀寫登錄參照，envelope 列出引用批次（D-20261028-02）
declare const ownSavedStateBrand: unique symbol;
// 本行程 saveState 自產；型別品牌只做防呆，引擎另以執行期登記核對（D-20261028-01）
export type OwnSavedState = SavedState & { readonly [ownSavedStateBrand]: true };

export interface MeshFingerprint {
  primary: string; // 完整 SHA-256
  features: {
    vertexCount: number;
    volume: number /* 量化整數 */;
    surfaceArea: number;
    aabb: [Vec3, Vec3];
    barycenter: Vec3;
  };
}
```

物理引擎另以 `destructionCountsOfRound(): Readonly<Record<PeerId, number>>` 暴露完整 roster 的回合
直接致毀件數。它是 current SavedState 與 checksum 的共識 state，`RoundResult.destructionCounts` 只可
由此 materialize；不得由呈現層掃描終局 broken 狀態重算。

`fatigue` / `temperature` / `broken` 跨 peer deterministic（sim state）；耐受度 / 熱 / 破壞模型見 [算式表.md](../算式表.md)。

## 4. AssetStorage

`AssetStorage` 是尚未接線的保留接縫，目前沒有實作、啟動注入或 consumer。現行內容讀取由
`bootstrap/asset-source` 統一解析 `builtin:`／`local:`／CID，再由 `ugc-content/UgcBlockSource`
處理作品 CID 的多來源取塊與驗證（[資料系統.md §2](../資料系統.md#2-cid-命名空間) 〔LEDGER-R-128〕）；本節不得被解讀成已存在另一套儲存 runtime。

```typescript
export interface AssetStorage {
  readonly storageName: string;
  get(cid: CID): Promise<Result<Uint8Array>>;
  put(bytes: Uint8Array): Promise<Result<CID>>;
  has(cid: CID): Promise<boolean>;
  getSize(cid: CID): Promise<Result<number>>; // 不下載，僅 metadata
  abort(cid: CID): Promise<void>;
  onProgress(
    cid: CID,
    handler: (loaded: number, total: number) => void,
  ): Unsubscribe;
}
```

## 5. Ledger

```typescript
export interface Ledger {
  readonly ledgerAddress: string; // ＝LEDGER_DB_ADDRESS（build 注入；鏈身分＝資料系統 §1.1）
  open(myPeerId: PeerId): Promise<Result<void>>; // 上線（連線目標＝ledgerAddress）並 sync 至最新檢查點
  appendEvent<T extends LedgerEvent>(
    event: Omit<T, "signature" | "peerId" | "timestamp">,
  ): Promise<Result<EventId>>; // 標準單簽：自動 stamp＋自動簽章
  readEvents(sinceCheckpoint: CID): AsyncIterable<LedgerEvent>; // 該 checkpoint 之後的事件；checkpoint 不在本機即拋錯，沒有全史讀取（ledger.md §10）。事件自帶 BaseEvent.signature（非 SignedPayload，資料系統 §11）
  getDerivedState(): Promise<DerivedState>;
  deriveStateAt(logHeadCids: ReadonlyArray<CID>): Promise<DerivedState | null>; // 完整 frontier 純函數；目標須恰為某個檢查點或在最新檢查點之後（ledger.md §11）；空 heads 為創世點：尚無檢查點時回創世狀態，鏈上有 heads 為空的檢查點、且在往回比對範圍內時回它的狀態塊；其餘目標或拉不齊回 null
  getLatestLogHeads(): Promise<ReadonlyArray<CID>>; // 診斷／同步用完整 frontier；空帳本回 []
  onEvent(handler: (event: LedgerEvent) => void): Unsubscribe;
  getRecoveryStatus(): LedgerRecoveryStatus; // 自動復原狀態（ingest recovery／啟動掃描重試）與定稿公告待送出的情形，供介面顯示
  countOwnUncoveredEntries(): Promise<number | null>; // 唯讀：已寫入 log、尚未被最新已採納檢查點涵蓋的自有條目數；帳本沒有開啟或查詢失敗時為 null（ledger.md §11）
  countOwnUnrebuildableEntries(): Promise<number | null>; // 唯讀：上一項中清空或重新啟動之後無法自動以同一事件重新送出的筆數（事件日誌沒有紀錄，或事件已低於推算的 fold 年齡下限）；失敗條件同上（ledger.md §11）
  proposeCheckpoint(): Promise<Result<CheckpointProposeOutcome>>; // 已鎖定回表內得票最多者（鎖定的是自己提出而索引未保留的本體時重送同一本體）；未鎖定依票數序覆核並投第一個通過者；無本體通過覆核時須為本輪指定提案者才產生新本體；quorum 1 直接定稿
  signCheckpoint(checkpointCid: CID): Promise<Result<CheckpointSignOutcome>>; // 覆核（便宜檢查後重算比對）並寫入投票事件
  finalizeCheckpoint(checkpointCid: CID): Promise<Result<CID>>; // 以待定稿表中的票組憑證定稿；成功＝本機已採納並推進邊界，定稿公告可能尚待送出；已是最新檢查點時冪等成功
  getPendingCheckpoints(): Promise<Result<object>>; // 實作層回 PendingCheckpointView（ledger.md §11）
  getCheckpointRound(): Promise<Result<CheckpointRoundSummary>>;
  releaseCheckpointVoteLock(
    request: CheckpointVoteLockReleaseRequest,
  ): Promise<Result<void>>; // 卡死滿 24 小時後人工釋放本節點的投票鎖定（需逐字確認）
  getLatestCheckpoint(): Promise<Result<CID>>;
  syncFromCheckpoint(): Promise<Result<void>>;
  syncEventsSince(cids: ReadonlyArray<CID>): Promise<Result<number>>; // 從完整 frontier 同步，不得把 multi-head 壓成單一 CID
}
export type EventId = string;

export interface LedgerRecoveryStatus {
  phase: "idle" | "ingest-recovery" | "checkpoint-scan-retry";
  attempts: number; // 該階段已失敗並排定下一次重試的重建（啟動掃描為掃描）次數；第一次立即 recovery 的失敗也計入
  lastError: string | null; // 錯誤名稱與訊息的截短摘要，不含事件內容
  localStorageFailure?: string; // 最近的錯誤帶本機內容儲存故障摘要時的摘要本身（固定代碼、錯誤名稱與字串 code，不截短）；其餘情形沒有這個欄位
  pendingAnnouncement?: LedgerPendingAnnouncementStatus; // 有定稿公告待送出時才存在；與 phase 互不遮蓋（ledger.md §11）
  resyncRequired?: string; // 目前的失敗要清空本機帳本資料後重新同步才能恢復時的固定代碼（ledger-checkpoint.md 〔LEDGER-R-117〕）
  sync?: LedgerSyncStatus; // 相對於對等節點的同步狀態；組裝層沒有提供時沒有這個欄位；與 phase 互不遮蓋
  eventSubscriberFailures?: LedgerEventSubscriberFailures; // onEvent 訂閱者拋出過例外時才存在；不改變 phase（ledger.md §11）
}
export interface LedgerEventSubscriberFailures {
  readonly count: number; // 本次開庫以來訂閱者拋出例外的次數；close 與 open 失敗時歸零
  readonly lastError: string; // 最近一次例外的截短摘要
}
export type LedgerSyncBehindReason = "cut-full" | "entries-unavailable" | "state-unavailable";
export type LedgerSyncQueryOutcome =
  | "current"
  | "newer"
  | "no-checkpoint"
  | "no-source"
  | "conflicting-chains"
  | "base-unavailable"
  | "failed";
export interface LedgerSyncStatus {
  readonly trustedBase: CID | null; // 同步中的起點那一代；已以全量重算驗過時為 null（ledger-checkpoint.md 〔LEDGER-R-115〕）
  readonly singleSource: boolean;
  readonly stale: boolean;
  readonly unresolved: boolean;
  readonly behind: {
    readonly generations: number;
    readonly remoteLatest: CID;
    readonly since: Timestamp;
    readonly authority: readonly PeerId[];
    readonly reason: LedgerSyncBehindReason | null;
    readonly rebaseAdvised: boolean;
  } | null;
  readonly conflict: {
    readonly previous: CID | null;
    readonly candidates: readonly [CID, CID];
    readonly localInvolved: boolean;
  } | null;
  readonly lastQuery: {
    readonly at: Timestamp;
    readonly outcome: LedgerSyncQueryOutcome;
    readonly asked: number;
    readonly unreachable: number;
    readonly rejected: number;
  } | null;
} // 各欄語意見 ledger.md §11、ledger-checkpoint.md 〔LEDGER-R-118〕
export type LedgerPendingAnnouncementErrorCode =
  | "cut-full"
  | "announcement-backlog-full"
  | "certificate-unavailable"
  | "send-failed"
  | "conflict-quarantine"; // 帳本在衝突隔離中而停送；不計入 attempts（ledger.md §11）
export interface LedgerPendingAnnouncementStatus {
  count: number; // 待送出筆數
  oldestCheckpointCid: CID; // 最舊一筆＝目前要送或卡住的那一筆
  attempts: number; // 連續失敗的送出輪數；任何一輪把清單送完即歸零
  lastErrorCode: LedgerPendingAnnouncementErrorCode | null;
  lastError: string | null; // 錯誤名稱與訊息的截短摘要
}

export interface CheckpointProposeOutcome {
  readonly checkpointCid: CID; // 檢查點 CID ＝本體 CID（本體結構＝ledger-checkpoint.md §3 LedgerCheckpoint）
  readonly kind: "proposed" | "existing";
  readonly voted: boolean; // 本次呼叫是否寫入了本節點的一票
  readonly finalizedCid: CID | null; // quorum 為 1 時本次直接定稿的檢查點 CID
}

export interface CheckpointSignOutcome {
  readonly checkpointCid: CID;
  readonly kind: "signed" | "already-signed";
}

export interface CheckpointRoundSummary {
  readonly previousCheckpointCid: CID | null;
  readonly round: number | null; // 本機時鐘早於輪次起點時為 null
  readonly proposer: PeerId | null; // 目前輪次的指定提案者
  readonly roundStartsAt: Timestamp | null;
  readonly roundEndsAt: Timestamp | null;
  readonly trigger: {
    readonly satisfied: boolean;
    readonly reason: "genesis" | "interval" | "entry-count" | "entry-bytes" | null;
    readonly entryCount: number;
    readonly entryBytes: number; // 同一批條目編碼後 bytes 長度的合計
  };
}

export interface CheckpointVoteLockReleaseRequest {
  readonly previousCheckpointCid: CID | null;
  readonly fromCheckpointCid: CID;
  readonly toCheckpointCid: CID;
  readonly confirmation: string; // 逐字等於 `release-checkpoint-lock <previous 或 genesis> <from> -> <to>`
}
```

檢查點協定方法的失敗以 `CheckpointProtocolError`（`src/ledger`）回報，其 `code` 共 19 種：`reconciliation-pending`、`conflict`、`ingest-failure`、`lock-store-unavailable`、`state-unavailable`、`not-signer`、`not-designated`、`trigger-not-met`、`invalid-checkpoint`、`locked`、`self-equivocation`、`unknown-checkpoint`、`stale-previous`、`below-quorum`、`recompute-mismatch`、`not-stalled`、`stall-too-short`、`release-not-allowed`、`confirmation-mismatch`。各 code 的判定順序見 [ledger-checkpoint.md §3](ledger-checkpoint.md)；未開啟或待定稿索引尚未建立同樣回 `ingest-failure`。儲存或簽章等非協定失敗以一般 `Error` 回報。

方法面 ＝ 完整 `LedgerApi` 中以介面層型別可表達的子集——比賽記錄查詢 ／`appendPreSigned` 等需實作層型別的方法屬 `src/ledger` 具體類（[ledger.md §11](ledger.md)）。

組裝層 `createLedgerStack`（`src/bootstrap/ledger-stack.ts`）的選填 `rebaseHistory` 保存最近一次換到較新一代的時間（本機時鐘），同步監看據以判斷重新啟動的最短間隔；呼叫端每個世代建立新的 stack 時傳入同一個，省略時只記在該 stack 的記憶體裡（[ledger-checkpoint.md](ledger-checkpoint.md) 〔LEDGER-R-118〕）：

```typescript
interface LedgerStackRebaseHistory {
  read(): number | null; // 最近一次換到較新一代的時間；沒有時為 null
  record(at: number): void; // 記下這次換到較新一代的時間
}
```

`LedgerStack.connect(signal?: AbortSignal)` 在借用的儲存上建立一個線上世代並回傳帳本埠。`signal` 中止時，驗證明、以簽章鏈啟動或重新啟動的查詢、取狀態塊與 pin 等等待隨即結束，已建立的資源依反向順序關閉（log、准入事件日誌、檢查點庫、網路 IPFS），之後一律以中止原因拒絕，不改包成其他失敗代碼；stack 回到未連線狀態，之後可以照常 `shutdown()`。連線在寫入「已以創世為起點」紀錄之前也檢查中止，中止後不寫入。瀏覽器外殼把每次啟動的中止信號傳給它（[pwa-offline.md](pwa-offline.md) 的線上世代的組裝）。

> `LedgerEvent` 事件目錄、`DerivedState` 完整巢狀結構（hot/cold、coldMatchPartitions、退役 / 信譽 / fork 血緣）皆以 [ledger-checkpoint.md §3·§4](ledger-checkpoint.md) 為權威，本介面不重列。`UGCMetadata.type` 為 per-type `open4wd_version` marker 模型（[版本規範.md B 軸](../版本規範.md)）；`forkLineage` 至多 3 層 `[parent, grandparent, great-grandparent]`。

## 6. KeyManager

[key-manager.md §2](key-manager.md) 是 `KeyManager` 方法面與 nickname fallback 的唯一權威；本檔不再
複製第二份 interface。整合端只依該契約注入，包含 `getNicknameSnapshot()`、`exportLibp2pSeed()` 與
`signPayload()`；未提供 nickname 時使用 PeerId 的穩定短指紋，不暴露可誤認為身分的字串切片。

## 7. PinningProvider

```typescript
export const PINNING_UGC_BLOCK_PATH_TEMPLATE = "/api/ugc/{rootCid}/blocks/{blockCid}";
export const PINNING_UGC_READ_CORS_MODES = ["operator-allowlist"] as const;
export type PinningUgcReadCorsMode = (typeof PINNING_UGC_READ_CORS_MODES)[number];
export interface PinningProvider {
  readonly nodeName: string;
  readonly nodeUrl: string;
  readonly source: "manual" | "session" | "community";
  isReadable(): Promise<boolean>;
  getWriteReadiness(): Promise<Result<PinningWriteReadiness>>;
  getDescriptor(): Promise<Result<PinningProviderDescriptor>>;
  pin(request: PinRequest): Promise<Result<void>>;
  unpin(cid: CID): Promise<Result<void>>;
  getStats(): Promise<Result<PinningStats>>;
  getBlockUrl(rootCid: CID, blockCid: CID): string; // provider policy-aware root-scoped fallback
}
export interface PinningProviderDescriptor {
  schemaVersion: 1;
  providerId: string;
  capabilities: {
    ugcRead: {
      enabled: boolean;
      contentProfile: {
        id: string; // Protocol.ugc.UGC_CONTENT_PROFILE_ID
        rootCodecs: readonly string[]; // UGC_CONTENT_ROOT_CODECS
        multihash: string; // UGC_CONTENT_MULTIHASH
        chunkBytes: number; // UGC_CHUNK_BYTES
        maxLogicalBytes: number; // UGC_LOGICAL_MAX_BYTES
        maxBlocks: number; // UGC_MAX_BLOCKS
      };
      retrieval: {
        rootScopedBlockApi: true;
        pathTemplate: typeof PINNING_UGC_BLOCK_PATH_TEMPLATE;
        carV1: boolean;
        cors: PinningUgcReadCorsMode;
      };
    };
    ugcWrite: { enabled: boolean; authorization: "operator-policy" };
    legalNotice: { enabled: boolean };
    counterNotice: { enabled: boolean };
    transparency: { enabled: boolean };
  };
  declarations: {
    designatedAgentRegistration: "not-declared" | "registered";
    safeHarborEligibility: "not-asserted";
  };
  policies: {
    ugc?: string;
    legal?: string;
    privacy?: string;
    retention?: string;
  };
}
export const PIN_REQUEST_CATEGORIES = ["part", "track"] as const;
export const PINNING_QUOTA_REASONS = [
  "signer-pins",
  "signer-size",
  "global-size",
  "in-flight",
  "reservation-exceeded",
  "accounting-unavailable",
] as const;
// DMCA 通知與反通知表單的上限；各欄規則見 dmca.md §1.1，長度以 UTF-16 碼元計、量去除前後空白後的值
export const DMCA_FORM_LIMITS = {
  requestMaxBytes: 262_144,
  personNameMaxChars: 200,
  emailMaxChars: 320,
  phoneMaxChars: 100,
  postalAddressMaxChars: 2000,
  signatureMaxChars: 200,
  signatureDateMaxChars: 32,
  contentUrlMaxChars: 2048,
  contentDescriptionMaxChars: 1000,
  contentItemsMax: 20,
  agentRelationshipMaxChars: 500,
  workTitleMaxChars: 500,
  workDescriptionMaxChars: 4000,
  workRegistrationNumberMaxChars: 200,
  workPublicationDateMaxChars: 32,
  creatorPeerIdMaxChars: 128,
  originalNoticeIdMaxChars: 128,
  federalDistrictMaxChars: 500,
} as const;
export type PinRequestCategory = (typeof PIN_REQUEST_CATEGORIES)[number];

export interface PinRequest {
  cid: CID;
  category: PinRequestCategory;
  sizeHintBytes: number; // 簽章涵蓋的正整數；完整 logical DAG bytes 硬上限，禁止低報
}
export interface PinningStats {
  nodeId: string;
  version: string;
  totalPinnedCount: number;
  totalSizeBytes: number; // 目前 pinned roots 的 logical referenced bytes 合計
  acceptingPins: boolean;
  quotaUsedBytes: number; // 目前 Cluster roots 引用的唯一 block bytes
  quotaLimitBytes: number;
  availableSpaceBytes: number;
  ipfsClusterPeers: number;
  uptime: number /* 秒 */;
  lastSyncTimestamp: Timestamp;
}
export interface PinningWriteReadiness {
  ready: boolean;
  reason:
    | "ready"
    | "not-authorized"
    | "not-advertised"
    | "invalid-stats"
    | "no-capacity";
}
```

`GET /provider` 的 wire 鍵為 snake_case（`schema_version`、`provider_id`、`capabilities.ugc_read`、`ugc_write`、
`legal_notice`、`counter_notice`、`transparency`、`declarations.designated_agent_registration`、`safe_harbor_eligibility`、
`policies`），HTTP 實作解析後轉成上列 camelCase 型別。本段是 descriptor 形狀與 client 接受條件的權威，provider 實作見
[pinning-service.md §2](pinning-service.md#2-管理-api)。`capabilities.ugc_read` 的 wire 形狀與 client 的接受條件：

| 層 | wire 鍵（鍵集合精確） | provider 送出的值 | client 接受的值 |
| --- | --- | --- | --- |
| `ugc_read` | `enabled`、`content_profile`、`retrieval` | `enabled` 依營運者設定 | `enabled` 為布林 |
| `content_profile` | `id`、`root_codecs`、`multihash`、`chunk_bytes`、`max_logical_bytes`、`max_blocks` | `Protocol.ugc` 的 `UGC_CONTENT_PROFILE_ID`、`UGC_CONTENT_ROOT_CODECS`、`UGC_CONTENT_MULTIHASH`、`UGC_CHUNK_BYTES`、`UGC_LOGICAL_MAX_BYTES`、`UGC_MAX_BLOCKS`（[protocol.md](../程式參數/protocol.md)） | 每個值等於 client 的同名常數；`root_codecs` 的長度與各位置的元素都相同 |
| `retrieval` | `root_scoped_block_api`、`path_template`、`car_v1`、`cors` | `true`、`/api/ugc/{rootCid}/blocks/{blockCid}`、`false`、`operator-allowlist` | `root_scoped_block_api` 為 `true`；`path_template` 等於 `PINNING_UGC_BLOCK_PATH_TEMPLATE`；`car_v1` 為布林；`cors` 為 `PINNING_UGC_READ_CORS_MODES` 之一 |

任何一層缺鍵、多鍵或值不符時，整份 descriptor 以 `invalid-response` 不採用。`ugc_write` 的鍵集合恰為 `enabled`（布林）與
`authorization`（`operator-policy`）；`legal_notice`、`counter_notice`、`transparency` 的鍵集合恰為 `enabled`（布林）；
`designated_agent_registration` 為 `not-declared` 或 `registered`，`safe_harbor_eligibility` 為 `not-asserted`。

HTTP 實作會嚴格解析 `/provider` 與 `/stats`。`isReadable()` 只判斷 descriptor 合法、
`ugcRead.enabled` 且 root-scoped read API 健康，不得因沒有 write、stats 或可用容量而把 read-only provider
判為不可讀。`getWriteReadiness()` 是獨立的寫入閘門：玩家設定必須對該 provider 明示
`writeEnabled`，descriptor 必須宣告 UGC write，之後才可讀取 `/stats`，並要求 response 合法、
`acceptingPins === true`、`ipfsClusterPeers > 0` 與 `availableSpaceBytes > 0`；任何一項不符都不得呼叫 `pin()`。`totalSizeBytes`
是 logical root bytes；quota used/limit 是節點帳本的 unique referenced block bytes，不能取代 Kubo
剩餘空間或被 client 解讀為即時磁碟占用。指定代理人登記狀態只由營運者
聲明，client 永遠不據此推導安全港資格。四個 `policies` 欄位皆為營運者選填的公開 HTTPS
連結；adapter 拒絕 credentials、query、fragment、非 HTTPS 與未知鍵，但不依內容推導信任或
合規狀態。`pin()`／`unpin()` 使用 `KeyManager.signPayload()` 產生既有 API 所需的
canonical DAG-CBOR 簽章。`pin()`／`unpin()` 簽章之前先檢查 `cid` 是 CIDv1 的 canonical base32 字串、至多 256 字元
（與事件 schema 的塊 CID 欄位同一判定，[ledger-admission.md](ledger-admission.md) 〔LEDGER-R-125〕），不合格時回
`code: "invalid-cid"` 的失敗，不送出請求。實作見 [pinning-service.md](pinning-service.md)。
507 配額失敗維持 `code: "quota-exceeded"`，並只在 server body 恰為 `{ error: "QUOTA_EXCEEDED", reason }` 且 `reason` 為
`PINNING_QUOTA_REASONS` 之一時附加 `reason`（各值的意義見 [pinning-service.md §2](pinning-service.md#2-管理-api)）；adapter 不保留原始 error body。
403 的 body 恰為 `{ error: "DMCA_TAKEN_DOWN" }` 時失敗代碼為 `"dmca-taken-down"`（作品的內容在該 provider 的 DMCA 下架期間，
[dmca.md §5.1](dmca.md#51-下架期間的內容)），恰為 `{ error: "BLACKLISTED" }` 時為 `"blacklisted"`（CID 在帳本黑名單內）；其餘 403，以及
body 缺席或無法解析時，為 `"forbidden"`。422 的 body 恰為 `{ error: "INVALID_WORK" }` 時失敗代碼為 `"invalid-work"`（CID 不是一件合格的作品，
或與 provider 的帳本紀錄不同），其餘 422 為 `"http-error"`。503 的 body 恰為 `{ error: "WORK_RETIRED" }` 時為 `"work-retired"`（provider 的帳本把作品記為退役），
其餘 503 為 `"http-error"`。作品保存請求依這些代碼決定補送或結束，見
[pinning-service.md §2.1](pinning-service.md#21-客戶端的保存請求佇列)。

Provider DMCA client 的 `submitNotice()` 送出下架通知被拒時：422 的 body 恰為 `{ error: "service_managed_content" }` 時
失敗代碼為 `"service-managed-content"`，恰為 `{ error: "content_unresolved" }` 時為 `"content-unresolved"`，503 的 body 恰為 `{ error: "content_check_unavailable" }` 時為
`"content-check-unavailable"`；422／503 的 body 不符或無法解析時為 `"http-error"`。錯誤 body 不保留。

`PinningProvider` 不提供遠端 pin inventory 列舉；節點內部的 cluster list 只供配額、stats 與
reconcile。線上 UGC 讀取會先嘗試本機快取與 Helia／Bitswap，短 timeout 後才以同一作品 CID 為 root
呼叫 `getBlockUrl(rootCid, blockCid)`；作品根區塊與內容區塊使用同一個 root。每條路徑共用 CID、大小上限與 sanitizer 驗證。多個
provider 是 first-valid-wins；2xx 只代表 transport 候選，內容驗證失敗必須繼續下一個，不得
阻斷 fallback。沒有 root context 的 raw gateway URL 不屬受 provider policy 控制的讀取契約。
`UgcBlockSource.get(rootCid, blockCid)` 的各 block request 可在全域 8／每來源 4 的上限內並行；
privacy-first 預設延遲 hedge，speed-first 可立即 hedge。作品根驗證、完整 DAG 重組與內容 CID 驗證完成
後才可交給 GLB sanitizer／render／指紋流程，任何 partial union 都不是可用資產。

`source` 只記錄候選來自玩家手動設定、當次 session 或 community registry，不是 trust level。
`community-listed` 只表示上次檢核時技術上可發現；registry listing 不會啟用 `pin()`、授予
write permission 或推導 DMCA／安全港資格。`operator` 是負責 deployment 的人或組織，
`provider` 是 capability endpoint，`self-hosted` 只描述玩家／社群自行營運。

## App Shell runtime snapshot

```typescript
type AppRuntimePhase =
  | 'locked'
  | 'launching'
  | 'local-ready'
  | 'reconnecting'
  | 'online-ready';

type RuntimeFailureKind =
  | 'physical-offline'
  | 'node-unavailable'
  | 'ledger-unavailable'
  | 'ledger-needs-resync' // 本機帳本資料要清空後重新同步才能開庫
  | 'ledger-conflict' // 其他節點提供兩條驗得過而互斥的鏈；清空本機資料不改變結果
  | 'ledger-held-elsewhere' // 帳本儲存由同一瀏覽器的另一個分頁持有（或已讓給另一個分頁），可「在這裡使用」
  | 'signaling-unavailable'
  | 'unknown';

interface RuntimeFailureDetail {
  code: string; // 帳本啟動失敗的固定代碼
  retryable: boolean; // false 時之後再連線結果相同，介面不提供重新連線
}

interface AppCapabilities {
  identity: boolean;
  onboarding: boolean;
  localGarageRead: boolean;
  localGarageWrite: boolean;
  localAssetRead: boolean;
  localAssetWrite: boolean;
  localUgcEdit: boolean;
  glbImport: boolean;
  glbExport: boolean;
  localRace: boolean;
  ledgerRead: boolean;
  ledgerWrite: boolean;
  ugcPublish: boolean;
  ugcFork: boolean;
  slotUnlock: boolean;
  matchmaking: boolean;
  room: boolean;
  chat: boolean;
  spectator: boolean;
  turnRelay: boolean;
  rating: boolean;
  moderation: boolean;
  arbitration: boolean;
}

interface AppRuntimeSnapshot {
  revision: number;
  onlineEpoch: number;
  phase: AppRuntimePhase;
  capabilities: Readonly<AppCapabilities>;
  failure: RuntimeFailureKind | null;
  failureDetail?: Readonly<RuntimeFailureDetail>; // failure 來自帳本啟動失敗時才有
}

interface AppLedgerStatus {
  phase: 'connecting' | 'recovering' | 'ready'; // 連線中（尚未開庫）／已開庫、業務狀態還讀不到／可讀
  resyncRequired: string | null; // 執行中出現要清空才能恢復的失敗時的固定代碼
  lastErrorKind?: string; // 帳本自動復原最近一次錯誤的名稱（LedgerRecoveryStatus.lastError 開頭、符合識別字形狀時才帶，不含錯誤訊息）；沒有時沒有這個欄位
  localStorageFailure?: string; // 最近錯誤的本機內容儲存故障摘要（LedgerRecoveryStatus.localStorageFailure）；沒有時沒有這個欄位
  sync: AppLedgerSyncStatus | null; // 沒有設定以簽章鏈啟動時為 null
}

interface AppLedgerSyncStatus {
  syncing: boolean; // 同步中（LedgerSyncStatus.trustedBase 非 null）
  singleSource: boolean;
  stale: boolean;
  unresolved: boolean;
  conflict: boolean;
  behind: {
    generations: number;
    reason: LedgerSyncBehindReason | null; // 寬限內為 null
    catchingUp: boolean; // 寬限內、正在追上
    rebaseAdvised: boolean;
  } | null;
}

interface AppLedgerRebaseState {
  prompt: { count: number | null; blocked: boolean } | null; // 要玩家確認的更新提示；count 無法確認時為 null
  inProgress: boolean; // 正在關閉世代並重新啟動到較新的一代
  blocked: boolean; // 比賽或房間進行中，現在不能更新
  resetting: 'clearing' | 'syncing' | null; // 設定頁清空本機帳本的進度
}

interface AppRuntime {
  readonly snapshot: Signal<AppRuntimeSnapshot>; // Signal 為 Angular 的唯讀 signal（@angular/core）
  readonly admissionActivity: Signal<LedgerAdmissionActivity>; // 定義見下方
  readonly ledgerStatus: Signal<AppLedgerStatus | null>; // 沒有帳本的世代為 null；變動不遞增 revision
  readonly ledgerRebase: Signal<AppLedgerRebaseState>;
  readonly roomAwaitingLedgerSync?: Signal<boolean>; // 建房、入房或按準備正在等候首次帳本同步；省略時視為沒有在等候
  readonly networkServicesPendingApply?: Signal<boolean>; // 網路服務設定等離開房間、配對或比賽後套用；省略時視為沒有待套用的變更
  readonly networkInterrupted?: Signal<boolean>; // 與節點的連線中斷中：自連線數歸零起，到接上的連線持續 16 秒為止；省略時視為沒有中斷
  reconnect(): Promise<boolean>;
  cancelAdmissionWork(): Promise<void>;
  takeOverLedger(options?: { readonly confirmed?: boolean }): Promise<LedgerTakeOverOutcome>; // 「在這裡使用」：先請持有帳本的分頁釋放、逾時才取走，再重新連線；持有的分頁正在比賽或房間中而請求未經確認（confirmed 不為 true）時，它回覆忙碌、不釋放，這裡也不取走；confirmed 為 true 時持有的分頁一律釋放；等待中另一個交接方先取得並廣播已持有、列出這次請求時放棄、不取走；啟動進行中時等它結束（pwa-offline.md）
  rebaseLedgerNow(): Promise<boolean>; // 鎖定、強制本機、裝置離線、紙本備份驗證中、清空進行中、已在重新啟動中、比賽或房間中、外殼已釋放、連線失敗時為 false
  deferLedgerRebase(): void; // 稍後
}

// 「在這裡使用」的結果：online＝重新連線後回到線上；holder-busy＝持有的分頁回覆忙碌，停在本機模式（可請使用者確認後以 confirmed 再呼叫）；
// not-online＝不在本機模式、鎖定、強制本機、裝置離線、紙本備份驗證中、清空進行中、等待中由另一個交接方先取得（停在 ledger-held-elsewhere）、這次啟動被中止或連線失敗
type LedgerTakeOverOutcome = 'online' | 'holder-busy' | 'not-online';

// 本機帳本寫入的活動狀態（src/interfaces/ledger.ts）；不含原始錯誤或事件內容，可直接呈現在全域介面
type LedgerAdmissionPhase =
  | 'idle'
  | 'queued'
  | 'preparing'
  | 'mining'
  | 'sealing'
  | 'submitting'
  | 'retry-pending'
  | 'permanent-reject'
  | 'uncertain'
  | 'outbox-full'; // 准入事件日誌名額已滿，新寫入被拒；code 為 outbox-pending-full 或 outbox-awaiting-coverage-full

interface LedgerAdmissionNotice {
  kind: 'delayed-event' | 'retry-expired' | 'event-expired';
  sequence: number; // 寫入器內遞增的序號；介面以它分辨新提示與已關閉的提示
  count: number; // 同一輪重送內同種提示涵蓋的紀錄筆數
}

interface LedgerAdmissionActivity {
  phase: LedgerAdmissionPhase;
  queued: number;
  startedAt: number | null;
  cid: string | null;
  canCancel: boolean;
  code: string | null; // 例如 stale-parent、already-pending、retry-expired、event-expired、delayed-event 與 outbox-full 的名額種類
  delayedNotice?: LedgerAdmissionNotice; // 較早記下的事件已照常補送；之後每次活動狀態都帶著，直到同種的新提示取代
  retryExpiredNotice?: LedgerAdmissionNotice; // 待送出紀錄超過保留期、移出重送清單；保留方式同上
  eventExpiredNotice?: LedgerAdmissionNotice; // 事件日誌的工作已無法自動確認或重新送出（可能已經入帳，也可能沒有送達）、停止追蹤；保留方式同上，與上一欄互不取代
}

type LedgerResetUnavailableReason =
  | 'locked'
  | 'offline'
  | 'unavailable'
  | 'in-progress'
  | 'operation-active'
  | 'in-play';

interface LedgerResetInspection {
  ownUncoveredEntries: number | null; // 這個分頁沒有開著的帳本或讀不到時為 null
  canReset: boolean;
  reason: LedgerResetUnavailableReason | null;
}

type LedgerResetStage = 'close' | 'mark' | 'entries' | 'entry-metadata' | 'checkpoints' | 'finish';
type LedgerResetProgress = 'clearing' | 'syncing';
type LedgerResetResult =
  | { status: 'resynced' }
  | { status: 'cleared' } // 已清空，重新連線沒有成功
  | { status: 'rejected'; reason: LedgerResetUnavailableReason | 'busy' } // busy＝另一個分頁持有帳本儲存
  | { status: 'failed'; stage: LedgerResetStage };

interface AppMaintenance {
  clearUgcCache(): Promise<number | null>;
  inspect(): Promise<AppMaintenanceSnapshot>; // 定義見 src/pages/contracts/tokens.ts
  clearDownloadedTheme(themeId: string): Promise<number | null>;
  inspectLedger(): Promise<LedgerResetInspection>;
  resetLedger(onProgress?: (progress: LedgerResetProgress) => void): Promise<LedgerResetResult>;
}
```

snapshot 由 App Shell 唯一持有並原子發布；consumer 不得由連線布林值、route 或 phase 名稱重算
能力。合法轉移與 fail-closed 規則見 [pwa-offline.md](pwa-offline.md)。`ledgerStatus` 與
`ledgerRebase` 與 snapshot 分開發布，只供標示與落後處置，不改變能力旗標；各狀態的語意、落後處置與
清空的範圍見 [pwa-offline.md](pwa-offline.md)。型別定義在 `src/bootstrap/runtime-state.ts` 與
`src/pages/contracts/tokens.ts`。

## 8. 同版守門

五個已接線 provider 與 app 在同一 TypeScript build 內發布，不存在可獨立替換、需要 runtime
semver negotiation 的第三方 provider ABI。介面 shape 由 `src/interfaces/`、`check:types` 與各
provider contract test 守住；未接線的 `AssetStorage` 只保留型別接縫。

跨 peer／跨版本協議相容仍由 `src/versioning/client-version.ts` 的 client version negotiation
負責，該機制比較 client、protocol、economy、Rapier 與材質版本，不能與同版 provider 型別混用。

## 9. 跨模組對接

| 介面                | 實作模組                                                                                                                                                                       |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `SignalingProvider` | [signaling-service.md](signaling-service.md) · [peer-discovery.md](peer-discovery.md)                                                                                          |
| `PhysicsEngine`     | `physics-engine/`（Rapier 包裝）· I/O 領域型別設計見 [車輛組裝.md](../車輛組裝.md) / [零件與場景.md](../零件與場景.md) / [材質表.md](../材質表.md) / [算式表.md](../算式表.md) |
| `AssetStorage`      | 保留接縫；現行讀取由 `bootstrap/asset-source` + `ugc-content/UgcBlockSource` 負責                                                                                           |
| `Ledger`            | [ledger.md](ledger.md)（事件 / DerivedState / 檢查點 權威）                                                                                                                    |
| `KeyManager`        | [key-manager.md](key-manager.md)                                                                                                                                               |
| `PinningProvider`   | [pinning-service.md](pinning-service.md)                                                                                                                                       |
