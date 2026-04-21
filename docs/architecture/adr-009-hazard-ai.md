# ADR-009: Hazard AI — Movement and Damage Patterns

## Status
Accepted

## Date
2026-04-21

## Last Verified
2026-04-21

## Decision Makers
Technical Director / Solo Developer

## Summary
Four hazard types (Sea Mines, Sea Crags, Linear Sharks, Area Sharks/Krakens) need movement and damage behaviors. We will use a simple per-type state machine with server-only execution and `NetworkTransform` sync to clients. No pathfinding — all movement is deterministic geometry (static, linear, or orbital). This is an Alpha-tier system; design is locked here so architecture decisions don't block MVP.

## Engine Compatibility

| Field | Value |
|-------|-------|
| **Engine** | Unity 6.3 LTS |
| **Domain** | Networking / Core |
| **Knowledge Risk** | MEDIUM — `NetworkTransform` interpolation config in NGO Unity 6.x |
| **References Consulted** | `docs/engine-reference/unity/current-best-practices.md` |
| **Post-Cutoff APIs Used** | `NetworkTransform` with `Interpolate = true` (NGO 1.x+) |
| **Verification Required** | Confirm `NetworkTransform` interpolation latency is acceptable at 20 Hz for fast-moving sharks |

## ADR Dependencies

| Field | Value |
|-------|-------|
| **Depends On** | ADR-001 (NGO), ADR-004 (EntityManager spawns hazards) |
| **Enables** | All hazard Feature-layer implementations (Alpha) |
| **Blocks** | None for MVP — hazards are Alpha tier |
| **Ordering Note** | Design now to inform Entity Manager pool pre-warm counts; implement in Alpha sprint |

## Context

### Problem Statement
Hazards need movement logic that is fair (server-authoritative), performant (many instances), and predictable (players can learn and dodge patterns).

### Constraints
- Mobile CPU: hazard AI must be negligible — no pathfinding, no flocking
- Server-only execution: clients render interpolated positions via `NetworkTransform`
- Up to ~30 hazard entities simultaneously (within 512 entity cap)

### Requirements
- Server-authoritative position updates
- Deterministic patterns (players can learn to dodge)
- Damage dealt via `HealthSystem.ApplyDamage` — not direct HP mutation
- Static hazards (mines, crags) must not require per-frame CPU

## Decision

Each hazard type runs a minimal state machine on the server. Static hazards use physics trigger callbacks only. Dynamic hazards update position in `FixedUpdate` on the server; `NetworkTransform` replicates to clients.

### Architecture

```
Hazard types and their server-side behavior:

Sea Mine (static)
  State: Armed → Triggered → Despawned
  Trigger: OnTriggerEnter2D → HealthSystem.ApplyDamage(40) → Despawn after 0.3s

Sea Crag (static)
  State: Permanent collider — no state machine needed
  Trigger: OnTriggerStay2D → HealthSystem.ApplyDamage(7.5/s) every 0.1s tick

Linear Shark
  State: Moving (direction Vector2, speed 4 m/s)
  Update: position += direction * speed * dt each FixedUpdate
  Boundary: on map edge hit, direction = -direction (reverse)
  Damage: OnTriggerEnter2D → HealthSystem.ApplyDamage(10)

Area Shark/Kraken
  State: Orbiting (center, radius 8m, angularSpeed 45 deg/s)
  Update: position = center + Vector2(cos(angle), sin(angle)) * radius; angle += angularSpeed * dt
  Damage: OverlapCircle each 0.2s → HealthSystem.ApplyDamage(20) to all within 6m radius
```

### Key Interfaces

```csharp
public abstract class HazardBase : NetworkBehaviour {
    protected abstract void ServerTick(float dt);  // called in FixedUpdate, server-only
    protected void DealDamage(ulong targetId, float amount)
        => healthSystem.ApplyDamage(targetId, amount, DamageSource.Hazard);
}

public class LinearShark : HazardBase {
    [SerializeField] private float speed = 4f;
    private Vector2 _direction;
    protected override void ServerTick(float dt) { /* move + boundary check */ }
}
```

### Implementation Guidelines
1. All `ServerTick` calls are guarded: `if (!IsServer) return;`
2. Static hazards (mines, crags) disable their `Update`/`FixedUpdate` — event-driven only.
3. `NetworkTransform` handles all client replication — do not call any `[ClientRpc]` for position.
4. `NetworkTransform.Interpolate = true` for smooth client rendering of shark movement.
5. Hazard instances are pool-spawned via `EntityManager` (ADR-004).

## Alternatives Considered

### Alternative 1: NavMesh pathfinding for sharks
- **Pros**: More realistic threat patterns
- **Cons**: NavMesh on a 2D ocean with dynamic obstacles is excessive overhead; mobile CPU cost unacceptable
- **Rejection Reason**: .io game aesthetics don't require sophisticated AI; predictable patterns are more fun

### Alternative 2: Client-side AI simulation (deterministic)
- **Pros**: Zero server CPU for hazard movement
- **Cons**: Requires deterministic simulation with lockstep — massive complexity for .io
- **Rejection Reason**: Out of scope for solo dev MVP; server-authoritative is simpler and sufficient

## Consequences

### Positive
- Minimal server CPU for hazard AI (~0.01ms per entity per frame)
- Players can learn and master all hazard patterns (consistent, geometric)

### Negative
- Patterns are simple — experienced players will largely ignore static threats after a few sessions

### Neutral
- Storm Zones (Alpha) will increase hazard density, not AI complexity

## Risks

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|-----------|
| 30 concurrent sharks at 20Hz causes server CPU spike | Low | Medium | Profile at 30 entities; shift to Jobs if needed |
| `NetworkTransform` at 20Hz shows jitter for fast-moving sharks | Medium | Low | Enable interpolation; tune `NetworkTransform.InterpolatePosition` |

## Performance Implications

| Metric | Before | Expected After | Budget |
|--------|--------|---------------|--------|
| Server CPU per hazard/frame | N/A | <0.01ms | <0.5ms for 30 hazards |
| Bandwidth per hazard | N/A | ~20 bytes/tick at 20Hz = 400 B/s | <2 KB/s per hazard |

## Migration Plan
N/A — Alpha tier, greenfield.

**Rollback plan**: Remove dynamic hazards entirely; keep only static mines and crags. No architectural impact.

## Validation Criteria

- [ ] Linear Shark moves in straight line, reverses at boundary — consistent on all clients
- [ ] Area Creature deals damage to boats within radius; zero damage outside radius
- [ ] Sea Mine despawns after triggering; does not trigger twice
- [ ] Crags deal continuous damage during overlap; zero damage when not overlapping
- [ ] Hazard positions visible on all clients within 100ms of server update

## GDD Requirements Addressed

| GDD Document | System | Requirement | How This ADR Satisfies It |
|-------------|--------|-------------|--------------------------|
| `design/gdd/sys-health-system.md` | Health System | Damage sources: hazards dealt via HealthSystem | `HazardBase.DealDamage()` calls `HealthSystem.ApplyDamage()` |
| `design/gdd/sys-entity-manager.md` | Entity Manager | All entities server-authoritative lifecycle | `HazardBase` spawned/despawned via EntityManager pool |

## Related
- ADR-001 — NGO NetworkTransform dependency
- ADR-004 — EntityManager for hazard pool spawning
