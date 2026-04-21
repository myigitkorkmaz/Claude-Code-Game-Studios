# ADR-007: Stat Modifier Architecture

## Status
Accepted

## Date
2026-04-21

## Last Verified
2026-04-21

## Decision Makers
Technical Director / Solo Developer

## Summary
Six player stats (Speed, RescueRange, Maneuverability, MaxHP, MissileReloadSpeed, MaxCapacity) need to be upgradeable in-session without coupling the UpgradeSystem to every consumer. We will use a `PlayerStatBlock` data class — server-authoritative, synced via `NetworkVariable` — as the single source of truth for all per-player stats. All gameplay systems read from it; only `UpgradeSystem` writes to it.

## Engine Compatibility

| Field | Value |
|-------|-------|
| **Engine** | Unity 6.3 LTS |
| **Domain** | Networking / Core |
| **Knowledge Risk** | HIGH — `NetworkVariable<T>` with custom struct serialization requires Unity 6.3 NGO API |
| **References Consulted** | `docs/engine-reference/unity/current-best-practices.md` |
| **Post-Cutoff APIs Used** | `NetworkVariable<PlayerStatBlock>` with `INetworkSerializable` |
| **Verification Required** | Confirm `NetworkVariable` with custom serializable struct syncs correctly in NGO Unity 6.3 |

## ADR Dependencies

| Field | Value |
|-------|-------|
| **Depends On** | ADR-001 (NGO), ADR-002 (session — stat block resets each session) |
| **Enables** | UpgradeSystem implementation, all stat-consuming systems |
| **Blocks** | UpgradeSystem, BoatMovement finalization, CapacityWeight finalization |
| **Ordering Note** | Define `PlayerStatBlock` struct and base values before implementing any consuming system |

## Context

### Problem Statement
Six systems need to read upgradeable stats. Without a central stat block, `UpgradeSystem` would need direct references to six different systems, creating tight coupling across layers.

### Constraints
- Stats must be server-authoritative — clients cannot self-upgrade
- Stat values must be readable by clients for local movement prediction (BoatMovement)
- Upgrade config (costs, curves) must be data-driven and tunable without code recompile

### Requirements
- Single writer (`UpgradeSystem`), multiple readers
- Server-authoritative; synced to clients
- Per-level multiplier curves defined in external data asset
- Stats reset to base values on session start

## Decision

`PlayerStatBlock` is a serializable struct implementing `INetworkSerializable`, stored in a `NetworkVariable<PlayerStatBlock>` on the player's `NetworkBehaviour`. `UpgradeSystem` writes via `[ServerRpc]`; all consumers read the local cached value.

### Architecture

```
UpgradeSystem (server-only writer)
  └── [ServerRpc] UpgradeStatServerRpc(StatType, newLevel)
        → PlayerStatBlock.ApplyUpgrade(stat, level)
        → NetworkVariable<PlayerStatBlock> broadcasts to all clients

Consumers (readers — never write directly):
  BoatMovement        reads .EffectiveSpeed, .Maneuverability
  CapacityWeight      reads .MaxCapacity
  HealthSystem        reads .MaxHP
  RescuePickup        reads .RescueRange
  CombatMissiles      reads .MissileReloadSpeed

UpgradeConfigSO (ScriptableObject data asset)
  └── per-stat: basValue, costPerLevel[], multiplierPerLevel[]
```

### Key Interfaces

```csharp
public struct PlayerStatBlock : INetworkSerializable {
    public float SpeedMultiplier;        // default 1.0
    public float RescueRangeMultiplier;  // default 1.0
    public float ManeuverabilityMultiplier; // default 1.0
    public float MaxHPMultiplier;        // default 1.0
    public float MissileReloadMultiplier;// default 1.0
    public int   MaxCapacity;            // default 10

    public void NetworkSerialize<T>(BufferSerializer<T> serializer) where T : IReaderWriter { ... }
}

// Effective stat formula (example):
// effectiveSpeed = baseSpeed * statBlock.SpeedMultiplier
// SpeedMultiplier at level N = 1 + (N * 0.15)  [from UpgradeConfigSO]
```

### Implementation Guidelines
1. `PlayerStatBlock` is a value type (struct) — no heap allocation on sync.
2. `UpgradeSystem.UpgradeStatServerRpc` reads current block, mutates a copy, writes back to `NetworkVariable`.
3. Consumers call `GetComponent<PlayerNetworkState>().StatBlock.Value.EffectiveSpeed` — one property access, no coupling to `UpgradeSystem`.
4. `UpgradeConfigSO` is a `[CreateAssetMenu]` ScriptableObject with arrays for cost and multiplier per level. Designers tune it without touching code.
5. On session start (`SessionManager` Idle→Lobby transition), reset all players' stat blocks to defaults.

## Alternatives Considered

### Alternative 1: Direct references — UpgradeSystem calls each consuming system
- **Pros**: Simple, no indirection
- **Cons**: UpgradeSystem coupled to 6 systems across layers; violates no-upward-dependency rule
- **Rejection Reason**: Architectural violation; fragile to adding new stats

### Alternative 2: Static singleton stat registry
- **Pros**: Easy global access
- **Cons**: Not network-safe; singleton is an anti-pattern for multiplayer games
- **Rejection Reason**: Cannot be server-authoritative and synced via NGO as a static

## Consequences

### Positive
- Adding a new stat requires only: add field to `PlayerStatBlock`, add a row to `UpgradeConfigSO`, add reader call in consumer
- Zero coupling between `UpgradeSystem` and consumers
- Designers tune upgrade curves without code changes

### Negative
- `INetworkSerializable` struct requires manual serialization code — boilerplate
- All stat reads go through a `NetworkVariable.Value` access — one indirection

### Neutral
- Stat block reset on session end is the responsibility of `SessionManager`

## Risks

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|-----------|
| NGO `NetworkVariable<struct>` sync latency causes prediction mismatch | Low | Medium | Apply upgrade immediately client-side (optimistic); reconcile on server confirmation |
| Upgrade config SO not found at runtime | Low | High | Null-check in `UpgradeSystem.Awake`; throw clear exception |

## Performance Implications

| Metric | Before | Expected After | Budget |
|--------|--------|---------------|--------|
| Stat read CPU | N/A | <0.01ms/frame | <0.1ms |
| NGO sync bandwidth per upgrade | N/A | ~40 bytes | Negligible (rare events) |

## Migration Plan
N/A — greenfield.

**Rollback plan**: Replace `NetworkVariable<PlayerStatBlock>` with individual `NetworkVariable<float>` fields per stat. No external impact.

## Validation Criteria

- [ ] Upgrading Speed at Upgrade Port increases boat velocity within 1 server tick
- [ ] Stat block resets to defaults on session restart (new session starts at base stats)
- [ ] Changing `UpgradeConfigSO` multiplier values takes effect without recompile
- [ ] `NetworkVariable<PlayerStatBlock>` syncs correctly to late-joining clients

## GDD Requirements Addressed

| GDD Document | System | Requirement | How This ADR Satisfies It |
|-------------|--------|-------------|--------------------------|
| `design/gdd/sys-capacity-weight.md` | Capacity & Weight | `SpeedMultiplier = 1 − (carried/max × 0.5)` | `MaxCapacity` read from stat block; speed penalty applied on top of `SpeedMultiplier` |
| `design/gdd/sys-boat-movement.md` | Boat Movement | Speed + Maneuverability upgradeable | Both read from `PlayerStatBlock` |
| `design/gdd/sys-rescue-pickup.md` | Rescue Pickup | Rescue Range upgradeable | `RescueRange` read from stat block; `CircleCollider2D.radius` updated on change |

## Related
- ADR-001 — NGO NetworkVariable dependency
- ADR-005 — Client prediction reads stat block for local movement
