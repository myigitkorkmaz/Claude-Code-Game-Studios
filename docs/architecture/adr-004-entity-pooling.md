# ADR-004: Entity Pooling and Lifecycle

## Status
Accepted

## Date
2026-04-21

## Last Verified
2026-04-21

## Decision Makers
Technical Director / Solo Developer

## Summary
Lifeguard.io sessions spawn hundreds of short-lived networked entities (survivors, hazards, projectiles). We will use Unity's built-in `ObjectPool<T>` (from `UnityEngine.Pool`) wrapping NGO `NetworkObject` prefabs, pre-warmed at session start, with a 512-entity hard cap enforced by a priority queue that drops lowest-value entities when exceeded.

## Engine Compatibility

| Field | Value |
|-------|-------|
| **Engine** | Unity 6.3 LTS |
| **Domain** | Networking / Core |
| **Knowledge Risk** | MEDIUM — `UnityEngine.Pool` introduced in Unity 2021.1; confirmed present in 6.3 |
| **References Consulted** | `docs/engine-reference/unity/current-best-practices.md`, `docs/engine-reference/unity/deprecated-apis.md` |
| **Post-Cutoff APIs Used** | `UnityEngine.Pool.ObjectPool<T>` — confirmed in Unity 6.3 |
| **Verification Required** | Verify `ObjectPool<NetworkObject>` works correctly with NGO spawn/despawn lifecycle in Unity 6.3 |

## ADR Dependencies

| Field | Value |
|-------|-------|
| **Depends On** | ADR-001 (NGO networking solution) |
| **Enables** | Survivor Spawning, all Hazard systems, Combat projectiles |
| **Blocks** | None — but should be implemented before any spawning system |
| **Ordering Note** | Must be built before SurvivorSpawning or any Feature-layer entity work begins |

## Context

### Problem Statement
Without pooling, spawning and despawning 50+ survivors per session causes GC allocation spikes that drop frames on mobile. NGO `NetworkObject` instantiation is expensive. Pools eliminate per-spawn allocation.

### Current State
No implementation yet — greenfield.

### Constraints
- Mobile target: 60 fps, ≤100 draw calls, ≤512 MB RAM
- NGO requires specific spawn/despawn flow (`NetworkObject.Spawn()` / `NetworkObject.Despawn()`) — pooling must work within NGO's lifecycle
- Unity 6.3 `ObjectPool<T>` is the recommended pattern per `current-best-practices.md`
- 512-entity cap is a hard limit derived from mobile memory and draw-call budgets

### Requirements
- Zero per-spawn GC allocation during active play
- Server-only spawn authority (clients never call `Spawn()` directly)
- 512 active entity hard cap with priority eviction
- Pre-warm at session start to avoid hitches on first wave of survivors

## Decision

Use `UnityEngine.Pool.ObjectPool<NetworkObject>` on the server. One pool per entity prefab. The `EntityManager` owns all pools and is the single entry point for spawning/despawning.

### Architecture

```
EntityManager (server-only authority)
  ├── ObjectPool<NetworkObject> survivorIndividualPool  (pre-warm: 50)
  ├── ObjectPool<NetworkObject> survivorSmallBoatPool   (pre-warm: 15)
  ├── ObjectPool<NetworkObject> survivorRescueBoatPool  (pre-warm:  5)
  ├── ObjectPool<NetworkObject> sharkLinearPool         (pre-warm: 20)
  ├── ObjectPool<NetworkObject> minePool                (pre-warm: 10)
  └── ObjectPool<NetworkObject> projectilePool         (pre-warm: 20)

  ActiveEntityRegistry: Dictionary<ulong, EntityData>
  PriorityQueue<ulong, int> evictionQueue  (lowest priority evicted at cap)

Entity priority values (higher = keep longer):
  RescueBoat = 5, SmallBoat = 3, Individual = 1
  Shark = 2, Mine = 1, Projectile = 0
```

### Key Interfaces

```csharp
// EntityManager public API
public NetworkObjectReference SpawnEntity(EntityType type, Vector2 worldPosition);
public void DespawnEntity(ulong networkObjectId);
public bool TryGetEntity(ulong id, out EntityData data);
public int ActiveEntityCount { get; }

// Internal pool lifecycle
private NetworkObject GetFromPool(EntityType type);
private void ReturnToPool(EntityType type, NetworkObject obj);
```

### Implementation Guidelines

1. `EntityManager.SpawnEntity()` runs **server-only** — guard with `if (!IsServer) return`.
2. Call `pool.Get()` → configure position → call `networkObject.Spawn(destroyWithScene: false)`.
3. On despawn: call `networkObject.Despawn(destroy: false)` → `pool.Release(networkObject)`.
4. Before each `SpawnEntity` call, check `ActiveEntityCount >= 512`. If true, evict the lowest-priority entity from the `evictionQueue` first.
5. Reset entity state (position, HP, claimed flag) in the pool's `actionOnGet` callback, not in `Awake`.
6. Client-side visual pools (particle effects, sprite stacks) are **non-networked** `ObjectPool<GameObject>` managed by the Presentation layer independently.

## Alternatives Considered

### Alternative 1: Instantiate/Destroy per spawn
- **Description**: No pooling — just call `Instantiate` and `Destroy` each time
- **Pros**: Simplest code; no lifecycle complexity
- **Cons**: GC spikes on mobile; NGO `NetworkObject` instantiation is slow (~2ms on mobile)
- **Rejection Reason**: Mobile 60fps budget can't absorb repeated 2ms spikes during survivor-dense phases

### Alternative 2: Custom pool implementation
- **Description**: Write a bespoke pool class tailored to NGO
- **Pros**: Full control over eviction and lifecycle
- **Cons**: Reinvents Unity's well-tested `ObjectPool<T>`; maintenance burden
- **Rejection Reason**: `UnityEngine.Pool.ObjectPool<T>` already handles all required cases

## Consequences

### Positive
- Zero GC allocation per spawn during active play
- Predictable memory footprint — pre-warmed pools bound peak allocation
- 512 cap prevents runaway entity counts on server

### Negative
- Pool pre-warm adds ~200ms to session start (acceptable — happens during Countdown state)
- Slightly more complex `EntityManager` — must manage pool lifecycle per entity type

### Neutral
- Entity state reset responsibility shifts from constructors to pool `actionOnGet` callbacks

## Risks

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|-----------|
| NGO pool lifecycle incompatibility | Medium | High | Spike test NGO pool pattern in isolation before full integration |
| Pre-warm count too low → runtime pool growth | Low | Medium | Monitor pool miss rate in dev builds; tune pre-warm values |
| Priority eviction drops survivor mid-pickup window | Low | Medium | Exclude entities with pending pickup requests from eviction |

## Performance Implications

| Metric | Without Pooling | With Pooling | Budget |
|--------|----------------|-------------|--------|
| Spawn GC alloc | ~4KB/spawn | ~0 | 0 during ActivePlay |
| Spawn time | ~2ms | <0.1ms | <0.5ms |
| Session start overhead | 0 | ~200ms | <500ms (in Countdown) |
| Peak entity memory | Unbounded | ~45MB (512 × ~90KB) | ≤100MB for entities |

## Migration Plan
N/A — greenfield implementation.

**Rollback plan**: Remove pool and revert to Instantiate/Destroy. No downstream impact beyond `EntityManager` internals.

## Validation Criteria

- [ ] Zero GC allocations in Profiler during a 60s survivor-dense session (Unity Profiler, GC Alloc column = 0 in `EntityManager.SpawnEntity`)
- [ ] 512 entity cap enforced: spawning entity 513 evicts lowest-priority active entity
- [ ] Pool pre-warm completes within Countdown state (≤5s window)
- [ ] NGO entities correctly visible on all clients after pool-spawned (not just server)

## GDD Requirements Addressed

| GDD Document | System | Requirement | How This ADR Satisfies It |
|-------------|--------|-------------|--------------------------|
| `design/gdd/sys-entity-manager.md` | Entity Manager | 512-entity hard cap with priority queue | Priority eviction queue enforced in `SpawnEntity` |
| `design/gdd/sys-entity-manager.md` | Entity Manager | Server-authoritative spawn/despawn | All pool operations guarded `if (!IsServer)` |
| `design/gdd/sys-survivor-spawning.md` | Survivor Spawning | Semi-random distribution; density targets | Pool provides fast zero-alloc spawning for density maintenance |

## Related
- ADR-001 — NGO networking solution (dependency)
- ADR-002 — Session management (pre-warm happens during Countdown state)
