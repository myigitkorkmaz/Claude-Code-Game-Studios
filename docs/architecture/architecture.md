# Lifeguard.io — Master Architecture

## Document Status

| Field | Value |
|-------|-------|
| **Version** | 1.0 |
| **Last Updated** | 2026-04-20 |
| **Engine** | Unity 6.3 LTS |
| **GDDs Covered** | 14 MVP GDDs (all sys-*.md) |
| **ADRs Referenced** | None yet — Required ADRs listed in §7 |
| **Technical Director Sign-Off** | Pending |

---

## Engine Knowledge Gap Summary

**Risk Level: HIGH** — Unity 6.x is beyond LLM training data (cutoff May 2025).

| Domain | Risk | Key Implication |
|--------|------|----------------|
| Networking | HIGH | Use `Unity.Netcode` (NGO) — UNet is removed |
| Input | HIGH | `Input.*` class deprecated → use Input System package |
| UI | HIGH | UI Toolkit is production-ready; avoid UGUI for new systems |
| Rendering | HIGH | URP + RenderGraph API; old `SetupRenderPasses` removed |
| Physics | MEDIUM | Jolt is default in 6.6+; 2D physics API stable in 6.3 |
| ECS/DOTS | HIGH | ISystem replaces ComponentSystem; not used in this project (MVP uses MonoBehaviour) |

**Architectural impact**: This project avoids all deprecated APIs by design. All decisions below target Unity 6.3 LTS APIs verified in `docs/engine-reference/unity/`.

---

## System Layer Map

```
┌─────────────────────────────────────────────────────────────────┐
│  PRESENTATION LAYER                                             │
│  HUD · BoatVisualStacking · AudioManager                        │
├─────────────────────────────────────────────────────────────────┤
│  FEATURE LAYER                                                  │
│  SurvivorSpawning · RescuePickup · RescuePort · DeathScatter   │
│  CurrencySystem · UpgradeSystem · Combat · Hazards              │
├─────────────────────────────────────────────────────────────────┤
│  CORE LAYER                                                     │
│  HealthSystem · CapacityWeight · BoatMovement                   │
│  PlayerStateSync · RescueAttribution · ScoringSystem            │
├─────────────────────────────────────────────────────────────────┤
│  FOUNDATION LAYER                                               │
│  InputSystem · EntityManager · SessionManager                   │
│  EventBus · NetworkManager (NGO wrapper)                        │
├─────────────────────────────────────────────────────────────────┤
│  PLATFORM LAYER                                                 │
│  Unity 6.3 LTS · URP · Unity Input System · Netcode for GOs    │
│  Unity.Netcode · Addressables · UI Toolkit                      │
└─────────────────────────────────────────────────────────────────┘
```

### Layer Rules

- **No upward dependencies**: Foundation never references Feature or Presentation.
- **Feature reads Core; Core reads Foundation**: No reverse calls.
- **All cross-layer communication goes through EventBus** (ScriptableObject event channels) — no direct MonoBehaviour references across layers.
- **Server authority boundary**: All state mutations originate on server; clients send requests (ServerRpc), never write shared state directly.

### System-to-Layer Assignment

| System | Layer | Notes |
|--------|-------|-------|
| Input System | Foundation | Wraps Unity Input System; outputs `InputState` struct each frame |
| Entity Manager | Foundation | Spawns/despawns/tracks all network entities |
| Session Manager | Foundation | 5-state FSM; drives session lifecycle |
| EventBus | Foundation | ScriptableObject event channels; decouples all layers |
| NetworkManager wrapper | Foundation | Thin wrapper over NGO `NetworkManager`; owns connection config |
| Health System | Core | HP tracking + damage application; fires `EntityDied` event |
| Capacity & Weight | Core | Carries survivor count; feeds speed modifier to BoatMovement |
| Boat Movement | Core | Reads InputState + CapacityWeight; moves boat via Rigidbody2D |
| Player State Sync | Core | NetworkBehaviour syncing position, HP, capacity, score (20 Hz) |
| Rescue Attribution | Core | Server-side: resolves simultaneous pickups within 50 ms window |
| Scoring System | Core | Accumulates and broadcasts per-player score |
| Survivor Spawning | Feature | Zone-density-based NPC spawner; respawns after collection |
| Rescue Pickup | Feature | Proximity trigger; chains multiplier; calls RescueAttribution |
| Rescue Port | Feature | Dwell-zone; triggers deposit after 1 s; applies batch bonus |
| Death & Haul Scatter | Feature | Scatters carried survivors on death; applies score/currency penalty |
| Currency System | Feature | Tracks in-session currency; driven by deposit events |
| Upgrade System | Feature | Spends currency; modifies stat multipliers in BoatMovement/Health/etc. |
| Combat — Missiles | Feature | ServerRpc projectile launch; raycast hit detection |
| Combat — Mines | Feature | Spawns hazard entity at boat position; persists until triggered |
| Hazard — Sea Mines | Feature | Static entity; triggers on proximity; dealt via HealthSystem |
| Hazard — Sea Crags | Feature | Static collider; continuous low damage via HealthSystem |
| Hazard — Linear Sharks | Feature | AI moving in straight line; damages on contact |
| Hazard — Area Creatures | Feature | AI with radius AoE; dealt via HealthSystem |
| Storm Zones | Feature | Zone trigger; modifies hazard density + camera FOV |
| HUD | Presentation | UIDocument (UI Toolkit); reads from event channels only |
| Boat Visual Stacking | Presentation | Reads capacity count; updates sprite stack on boat |
| Audio Manager | Presentation | Plays SFX/music via event subscriptions |

---

## Module Ownership

### Foundation Layer

#### InputSystem
- **Owns**: `InputState` struct (drag direction, magnitude, is-touching)
- **Exposes**: `InputState CurrentInput { get; }` (polled each frame)
- **Consumes**: Unity Input System `InputAction` callbacks
- **Engine APIs**: `UnityEngine.InputSystem.InputAction`, `Touchscreen.current`, `Mouse.current`
- **Engine risk**: HIGH — verified against `deprecated-apis.md`; no legacy `Input.*` usage

#### EntityManager
- **Owns**: Entity registry (Dictionary<NetworkObjectId, EntityData>); spawn/despawn authority
- **Exposes**: `SpawnEntity(EntityType, Vector2)`, `DespawnEntity(id)`, `GetEntity(id)`, `OnEntitySpawned` event, `OnEntityDespawned` event
- **Consumes**: NGO `NetworkObject`; `SessionManager.OnSessionStateChanged`
- **Engine APIs**: `Unity.Netcode.NetworkObject`, `NetworkObjectReference`
- **Engine risk**: HIGH — NGO API confirmed in `current-best-practices.md`

#### SessionManager
- **Owns**: Session FSM (Idle → Lobby → Countdown → ActivePlay → Results → Idle); session timer; player registry
- **Exposes**: `SessionState CurrentState`, `float TimeRemaining`, `OnSessionStateChanged` event, `OnPlayerJoined/Left` events
- **Consumes**: `NetworkManager.OnClientConnectedCallback`
- **Engine APIs**: `Unity.Netcode.NetworkManager`
- **Server-only state mutations**: All FSM transitions run only on server

#### EventBus (ScriptableObject Channels)
- **Owns**: Per-event ScriptableObject assets (e.g., `EntityDiedEvent`, `SurvivorRescuedEvent`, `ScoreChangedEvent`)
- **Exposes**: `Raise(T payload)`, `Subscribe(Action<T>)`, `Unsubscribe(Action<T>)`
- **Pattern**: Each event type is a `[CreateAssetMenu]` ScriptableObject. Listeners are MonoBehaviours that subscribe in `OnEnable` and unsubscribe in `OnDisable`.
- **No engine-specific APIs**: Pure C# + ScriptableObject

---

### Core Layer

#### HealthSystem
- **Owns**: HP values per entity (stored in `NetworkVariable<float>`)
- **Exposes**: `TakeDamageServerRpc(entityId, amount)`, `OnEntityDied` event channel
- **Consumes**: `EntityManager.GetEntity(id)`, damage source metadata
- **Engine APIs**: `Unity.Netcode.NetworkVariable<T>`, `[ServerRpc]`
- **Formula**: `new_hp = max(0, current_hp - damage)`. Death fires when `new_hp == 0`.

#### CapacityWeight
- **Owns**: `CarriedCount`, `MaxCapacity` per player boat
- **Exposes**: `float SpeedMultiplier { get; }`, `bool AtCapacity { get; }`, `AddSurvivor(type)`, `ClearAll()`, `OnCapacityChanged` event
- **Consumes**: Nothing (leaf system, polled by BoatMovement)
- **Formula**: `SpeedMultiplier = 1 - (CarriedCount / MaxCapacity) × 0.5`

#### BoatMovement
- **Owns**: Boat `Rigidbody2D` velocity; rotation; boundary enforcement
- **Exposes**: `float CurrentSpeed { get; }`, `Vector2 Heading { get; }`
- **Consumes**: `InputSystem.CurrentInput`, `CapacityWeight.SpeedMultiplier`, map boundary config
- **Engine APIs**: `Rigidbody2D.linearVelocity`, `Rigidbody2D.MoveRotation`
- **Formula**: `effective_speed = base_speed × SpeedMultiplier × maneuverability_modifier`
- **Client prediction**: Local boat uses input immediately; reconciles with server transform each tick

#### PlayerStateSync
- **Owns**: Per-player `NetworkTransform` + custom `NetworkVariable` set (HP, CarriedCount, Score)
- **Exposes**: Synced properties readable by all clients; `[ServerRpc]` entry points for all state mutations
- **Consumes**: HealthSystem, CapacityWeight, ScoringSystem (server-side read)
- **Engine APIs**: `NetworkTransform`, `NetworkVariable<T>`, `[ClientRpc]`, `[ServerRpc]`
- **Sync rate**: 20 Hz server authoritative; 100 ms interpolation buffer on remote clients

#### RescueAttribution
- **Owns**: Pending pickup queue (keyed by survivor entity ID)
- **Exposes**: `[ServerRpc] RequestPickup(survivorId, playerId, Vector2 serverPosition)`
- **Consumes**: EntityManager (to validate survivor exists + unclaimed); PlayerStateSync (positions for tie-break)
- **Resolution**: First-received wins; tie-break within 50 ms window uses server-recorded distance; deterministic fallback = lower `clientId`

#### ScoringSystem
- **Owns**: Per-player score dictionary (server-authoritative); session leaderboard snapshot
- **Exposes**: `AddScore(playerId, points)`, `DeductScore(playerId, fraction)`, `GetLeaderboard()`, `OnScoreChanged` event channel
- **Consumes**: EventBus `SurvivorDepositedEvent`; `DeathScatter.OnPlayerDied` event

---

### Feature Layer

#### SurvivorSpawning
- **Owns**: Spawn point grid; per-zone density targets; respawn timers
- **Consumes**: EntityManager.SpawnEntity; SessionManager.CurrentState (only spawns during ActivePlay)
- **Server-only**: All spawns happen on server; clients receive entity via NGO replication

#### RescuePickup
- **Owns**: Proximity detection triggers (`CircleCollider2D` trigger per boat, radius = RescueRange stat)
- **Consumes**: RescueAttribution.RequestPickup; CapacityWeight.AddSurvivor; chain multiplier timer
- **Chain logic**: Increments chain counter on each pickup; resets counter if >3 s between pickups or on deposit

#### RescuePort
- **Owns**: Dwell timer per player inside port zone
- **Consumes**: CapacityWeight.ClearAll; ScoringSystem.AddScore; CurrencySystem.AddCurrency; chain multiplier (passed from RescuePickup)
- **Server-only deposit resolution**

#### DeathScatter
- **Owns**: Scatter logic triggered by HealthSystem.OnEntityDied
- **Consumes**: CapacityWeight.CarriedCount + ClearAll; ScoringSystem.DeductScore; CurrencySystem.Deduct; EntityManager.SpawnEntity (re-spawns survivors at scatter positions)

#### CurrencySystem
- **Owns**: Per-player in-session currency (`NetworkVariable<int>`)
- **Exposes**: `AddCurrency(playerId, amount)`, `SpendCurrency(playerId, amount)`, `GetBalance(playerId)`

#### UpgradeSystem
- **Owns**: Per-player stat multiplier table (Speed, RescueRange, Maneuverability, HP cap, MissileReload, Capacity)
- **Consumes**: CurrencySystem.SpendCurrency; writes multipliers to BoatMovement / HealthSystem / CapacityWeight / RescuePickup / CombatMissiles

---

### Presentation Layer

#### HUD
- **Owns**: UIDocument root; all VisualElement bindings
- **Consumes**: EventBus channels only — no direct MonoBehaviour references
- **Engine APIs**: `UIDocument`, `VisualElement.Q<T>()`, `Label.text`, `ProgressBar.value`
- **Engine risk**: MEDIUM — UI Toolkit production-ready in Unity 6.3; `VisualElement.transform` is deprecated, use `style.translate`
- **Touch zone**: All interactive elements confined to top 60% of screen

#### BoatVisualStacking
- **Owns**: Survivor sprite stack attached to boat transform
- **Consumes**: `CapacityWeight.OnCapacityChanged`; sprite atlas for survivor icons
- **Renders**: Row of survivor sprites above boat; max visible = 10, then shows "+N" overflow label

#### AudioManager
- **Owns**: AudioSource pool; music layer
- **Consumes**: EventBus (SurvivorRescued, Deposited, PlayerDied, HazardHit, MissileFired events)
- **Engine APIs**: `AudioSource`, `AudioClip` via Addressables

---

## Data Flow

### Frame Update Path

```
[Touch/Mouse Input]
    → InputSystem (produces InputState each frame)
        → BoatMovement (local client, immediate)
            → Rigidbody2D velocity/rotation
                → PlayerStateSync [ServerRpc] sends position to server
                    → Server validates + rebroadcasts [ClientRpc]
                        → Remote clients interpolate positions
```

### Rescue Flow (Server-Authoritative)

```
[Player enters survivor proximity radius]
    → RescuePickup.OnTriggerEnter2D (client detects)
        → RescueAttribution.RequestPickupServerRpc (client → server)
            → Server: validate unclaimed + resolve tie-break
                → Winner: EntityManager.DespawnEntity(survivor)
                           CapacityWeight.AddSurvivor
                           chain multiplier increments
                    → [ClientRpc] broadcast survivor claimed
                        → BoatVisualStacking updates
                           HUD capacity bar updates
```

### Deposit Flow

```
[Player dwells in Rescue Port zone for 1s]
    → RescuePort.ServerRpc triggered
        → CapacityWeight.ClearAll()
        → ScoringSystem.AddScore(batch_bonus × chain_multiplier × base_points)
        → CurrencySystem.AddCurrency(floor(count × 2))
        → EventBus: SurvivorDepositedEvent raised
            → HUD: score updates, capacity bar clears
            → AudioManager: plays deposit fanfare
```

### Death Flow

```
[HealthSystem: HP hits 0]
    → EventBus: EntityDiedEvent(playerId)
        → DeathScatter:
              CurrencySystem.Deduct(15%)
              ScoringSystem.Deduct(10%)
              foreach carried survivor: EntityManager.SpawnEntity at scatter position
              CapacityWeight.ClearAll()
        → SessionManager: start respawn timer (3s)
            → After 3s: EntityManager respawns boat at random edge position
                → HealthSystem resets HP
                → PlayerStateSync broadcasts respawn state
                    → HUD: respawn overlay clears
```

### Event Bus Pattern

All cross-layer communication uses ScriptableObject event channels:

```
// Raising an event (any layer)
[SerializeField] private EntityDiedEventChannel _onEntityDied;
_onEntityDied.Raise(new EntityDiedPayload { PlayerId = id, Position = pos });

// Listening (any layer, decoupled)
[SerializeField] private EntityDiedEventChannel _onEntityDied;
void OnEnable()  => _onEntityDied.Subscribe(HandleDeath);
void OnDisable() => _onEntityDied.Unsubscribe(HandleDeath);
```

---

## API Boundaries (Public Contracts)

```csharp
// Foundation
interface IEntityManager {
    NetworkObjectReference SpawnEntity(EntityType type, Vector2 position);
    void DespawnEntity(ulong networkObjectId);
    bool TryGetEntity(ulong id, out EntityData data);
    event Action<EntityData> OnEntitySpawned;
    event Action<ulong> OnEntityDespawned;
}

interface ISessionManager {
    SessionState CurrentState { get; }
    float TimeRemaining { get; }
    IReadOnlyList<ulong> ConnectedPlayers { get; }
    event Action<SessionState> OnSessionStateChanged;
}

// Core
interface IHealthSystem {
    float GetHealth(ulong entityId);
    // Server-side only:
    void ApplyDamage(ulong entityId, float amount, DamageSource source);
}

interface ICapacityWeight {
    int CarriedCount { get; }
    int MaxCapacity { get; }
    float SpeedMultiplier { get; }
    bool AtCapacity { get; }
    void AddSurvivor(SurvivorType type);  // server-only
    void ClearAll();                       // server-only
}

interface IScoringSystem {
    int GetScore(ulong playerId);
    IReadOnlyList<LeaderboardEntry> GetLeaderboard();
    // Server-side only:
    void AddScore(ulong playerId, int points);
    void DeductScore(ulong playerId, float fraction);
}
```

**Invariants all callers must respect**:
- Methods annotated `// server-only` must only be called from `[ServerRpc]` or server-side code. Clients that call these directly will throw `NotServerException`.
- `EntityManager.SpawnEntity` must never be called during `SessionState.Results` or `SessionState.Idle`.
- `CapacityWeight.AddSurvivor` must check `AtCapacity` first; BoatMovement does NOT enforce this — RescuePickup owns the guard.

---

## Technical Requirements Baseline

Extracted from 14 GDDs | 32 total requirements

| Req ID | System | Requirement | Domain |
|--------|--------|-------------|--------|
| TR-INPUT-001 | Input System | Single-touch drag producing normalized Vector2; 20px dead zone | Input |
| TR-INPUT-002 | Input System | Mouse left-drag fallback for web builds | Input |
| TR-INPUT-003 | Input System | No `Input.*` legacy class anywhere in codebase | Input |
| TR-ENTITY-001 | Entity Manager | Server-authoritative spawn/despawn; client replication via NGO | Networking |
| TR-ENTITY-002 | Entity Manager | 512-entity hard cap with priority queue | Performance |
| TR-ENTITY-003 | Entity Manager | 20 Hz snapshot sync; 100 ms interpolation buffer | Networking |
| TR-SESSION-001 | Session Manager | 5-state FSM; late-join cutoff 60s before end | Core |
| TR-SESSION-002 | Session Manager | Auto-start on minimum player count | Core |
| TR-HEALTH-001 | Health System | Per-entity HP in `NetworkVariable<float>`; server-authoritative | Networking |
| TR-HEALTH-002 | Health System | 3s invincibility window post-respawn | Core |
| TR-HEALTH-003 | Health System | Damage cap 50 per tick to prevent one-shot | Core |
| TR-CAP-001 | Capacity & Weight | SpeedMultiplier = 1 − (carried/max × 0.5) | Core |
| TR-CAP-002 | Capacity & Weight | Survivor weight: Individual=1, SmallBoat=3, RescueBoat=5 | Core |
| TR-MOVE-001 | Boat Movement | Drag-to-steer; angular velocity toward target; no reverse | Core |
| TR-MOVE-002 | Boat Movement | Soft boundary pushback force at map edge | Core |
| TR-MOVE-003 | Boat Movement | Client-side prediction; server reconciliation | Networking |
| TR-SYNC-001 | Player State Sync | 20 Hz server tick; position + HP + carried + score synced | Networking |
| TR-SYNC-002 | Player State Sync | Remote clients: 100 ms interpolation buffer | Networking |
| TR-ATTR-001 | Rescue Attribution | First-received wins; 50 ms tie-break by server distance | Networking |
| TR-ATTR-002 | Rescue Attribution | Server validates pickup range before attribution | Networking |
| TR-SPAWN-001 | Survivor Spawning | Zone-density targets; 70/20/10 type distribution | Feature |
| TR-SPAWN-002 | Survivor Spawning | 5–15s respawn delay after collection | Feature |
| TR-PICKUP-001 | Rescue Pickup | Proximity trigger = CircleCollider2D; radius = RescueRange stat | Core |
| TR-PICKUP-002 | Rescue Pickup | Chain multiplier: +0.25/rescue, max 3x, 3s reset window | Feature |
| TR-PORT-001 | Rescue Port | 1s dwell trigger; batch bonus 1.0/1.2/1.5× at <5/5–9/≥10 | Feature |
| TR-PORT-002 | Rescue Port | Currency = floor(count × 2) per deposit | Economy |
| TR-DEATH-001 | Death & Haul Scatter | 100% survivors scattered within 20m radius | Feature |
| TR-DEATH-002 | Death & Haul Scatter | 15% currency loss, 10% score loss on death | Economy |
| TR-SCORE-001 | Scoring System | Server-authoritative; client optimistic update + 2s reconcile | Networking |
| TR-SCORE-002 | Scoring System | Score never below 0 | Core |
| TR-HUD-001 | HUD | UI Toolkit (UIDocument); bottom 40% of screen clear for input | UI |
| TR-HUD-002 | HUD | Port compass: edge-clamped arrow pointing to nearest Rescue Port | UI |

---

## ADR Audit

No existing ADRs found. All architectural decisions in this document require ADRs. See Required ADRs below.

---

## Required ADRs

All must be created before coding begins. Listed in implementation order.

### Foundation Layer (create first — block all other work)

| # | Title | Covers | Command |
|---|-------|--------|---------|
| ADR-001 | Networking solution — NGO vs. alternatives | TR-ENTITY-001, TR-SYNC-001, TR-ATTR-001, TR-MOVE-003 | `/architecture-decision networking-solution` |
| ADR-002 | Session and scene management strategy | TR-SESSION-001, TR-SESSION-002 | `/architecture-decision session-management` |
| ADR-003 | Event bus pattern — ScriptableObject channels | All cross-layer communication | `/architecture-decision event-bus` |
| ADR-004 | Entity pooling and lifecycle | TR-ENTITY-002, TR-SPAWN-001 | `/architecture-decision entity-pooling` |

### Core Layer

| # | Title | Covers | Command |
|---|-------|--------|---------|
| ADR-005 | Client-side prediction and reconciliation strategy | TR-MOVE-003, TR-SYNC-002, TR-SCORE-001 | `/architecture-decision client-prediction` |
| ADR-006 | Input abstraction and platform routing | TR-INPUT-001, TR-INPUT-002, TR-INPUT-003 | `/architecture-decision input-abstraction` |
| ADR-007 | Stat modifier architecture | TR-CAP-001, TR-CAP-002, TR-MOVE-001, all Upgrade System TRs | `/architecture-decision stat-modifiers` |

### Feature Layer

| # | Title | Covers | Command |
|---|-------|--------|---------|
| ADR-008 | Rescue attribution server protocol | TR-ATTR-001, TR-ATTR-002 | `/architecture-decision rescue-attribution` |
| ADR-009 | Hazard AI — movement and damage patterns | Hazard GDDs (Alpha) | `/architecture-decision hazard-ai` |

### Presentation Layer

| # | Title | Covers | Command |
|---|-------|--------|---------|
| ADR-010 | UI system selection — UI Toolkit vs. UGUI | TR-HUD-001, TR-HUD-002 | `/architecture-decision ui-system` |

---

## Architecture Principles

1. **Server is always right.** All game state lives on the server. Clients send intent, never truth. Clients render optimistic predictions and reconcile silently.

2. **Layers never reach up.** Foundation never imports Feature. Core never imports Presentation. Cross-layer communication is EventBus-only.

3. **No legacy APIs.** `Input.*`, `UGUI Canvas`, `Resources.Load`, `UNet` are banned. The codebase targets Unity 6.3 LTS APIs exclusively.

4. **Measure before optimising.** Mobile performance budget: ≤100 draw calls, 60 fps, ≤512 MB RAM. Use GPU instancing for survivors. Profile before adding Jobs/Burst.

5. **Sessions are stateless across restarts.** No in-session data persists between sessions for MVP. Persistence (cosmetics, stats) is a post-MVP concern.

---

## Open Questions

These must be resolved before the relevant layer is built:

| Question | Blocks | Resolve via |
|----------|--------|-------------|
| Can Unity NGO handle 50 concurrent players on mobile with acceptable latency? | ADR-001, all networking | Spike test: 50-player NGO session benchmark |
| Should the server run as a Unity headless build or as a dedicated non-Unity server? | ADR-001, ADR-002 | Decide during ADR-001 |
| What is the map size and survivor density? (affects TR-ENTITY-002 cap of 512) | TR-ENTITY-002, TR-SPAWN-001 | Level design decision — record in ADR-004 |
| Is Web build using WebGL or WebGPU? (affects rendering and networking transport) | ADR-001 | Decide during ADR-001; WebGPU requires specific NGO transport |
