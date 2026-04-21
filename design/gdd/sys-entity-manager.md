# Entity Manager

**Game**: Lifeguard.io
**System**: sys-entity-manager
**Engine**: Unity 6.3 LTS
**Last Updated**: 2026-04-20

---

## 1. Overview

The Entity Manager is the authoritative lifecycle controller for every dynamic object in a session: survivor individuals, survivor boats (small and rescue), sea mines, sea crags, sharks (linear and area), krakens, and all player boats. The server owns all spawn, despawn, and state-change decisions; clients receive authoritative snapshots and interpolate positions between network ticks. No entity is created or destroyed on the client without a server-issued command. Eleven other systems depend on Entity Manager as their source of truth for what exists in the world.

## 2. Player Fantasy

The ocean feels alive and populated. Survivors bob and drift believably. Hazards have presence — sharks move with menace, mines float with quiet threat. The world never feels empty or incorrectly stale: when a survivor is rescued or a mine explodes, it vanishes cleanly and immediately.

## 3. Detailed Rules

- **Entity types**: `SurvivorIndividual`, `SurvivorSmallBoat`, `SurvivorRescueBoat`, `SeaMine`, `SeaCrag`, `SharkLinear`, `SharkArea`, `Kraken`, `PlayerBoat`.
- **Entity record**: Each entity has a server-assigned `EntityId` (uint32), `EntityType` (enum), `WorldPosition` (Vector2), `State` (Active | Despawning | Dead), and a type-specific data payload.
- **Server authority**: Only the server spawns and despawns entities. Clients never instantiate entity GameObjects directly; they wait for the authoritative spawn message.
- **Spawn flow**: Server decides to spawn → broadcasts `EntitySpawnMsg` to all clients → clients instantiate the prefab and register it in the local entity registry.
- **Despawn flow**: Server decides to despawn → sets state to `Despawning` → broadcasts `EntityDespawnMsg` → clients play the despawn animation/VFX, then destroy the GameObject. If a client receives no `EntityDestroyConfirm` within 2 seconds, it force-destroys the object.
- **State sync**: Server broadcasts full entity state snapshots at **20 Hz**. Clients interpolate position linearly between the two most recent snapshots (100 ms interpolation buffer).
- **Dead reckoning**: For fast-moving entities (sharks, player boats), clients apply the last known velocity vector to predict position between snapshots, correcting toward the authoritative position on each snapshot receipt.
- **Capacity**: Maximum simultaneous entities: 512. If the cap is reached, the server queues new spawns and defers until an entity despawns.

## 4. Formulas

```
-- Client-side position interpolation
render_time = current_time - INTERPOLATION_DELAY_MS
alpha = (render_time - snapshot_t0) / (snapshot_t1 - snapshot_t0)
rendered_position = lerp(snapshot_pos_t0, snapshot_pos_t1, clamp(alpha, 0, 1))

-- Dead reckoning correction
predicted_position = last_known_position + last_known_velocity * delta_time
correction_weight = 0.3  -- blend 30% toward authoritative each frame
corrected_position = lerp(predicted_position, authoritative_position, correction_weight)
```

- `INTERPOLATION_DELAY_MS` = 100 ms (client renders 100 ms behind server time)

## 5. Edge Cases

- **Entity spawn during high packet loss**: If a client misses a spawn message, it detects the gap by sequence number. It requests a full entity list snapshot from the server (re-sync request). Server responds within 200 ms.
- **Duplicate spawn messages** (retry on packet loss): Entity Manager checks `EntityId` against the local registry; if already present, the duplicate is silently discarded.
- **Entity despawned before client spawned it**: If a despawn message arrives for an `EntityId` not in the local registry, it is discarded. The spawn message (if delayed) is also discarded when it arrives.
- **Server cap at 512**: New spawn candidates are queued FIFO. Priority order when dequeuing: PlayerBoat > SurvivorRescueBoat > SurvivorSmallBoat > SurvivorIndividual > Hazards.
- **Player disconnect mid-session**: The server despawns the PlayerBoat entity, scatters its carried survivors (re-spawns them as `SurvivorIndividual` entities at the death position), then removes the player record.

## 6. Dependencies

- **Session Manager** (`sys-session-manager`) — triggers entity world reset on session end; provides session state to gate spawning
- **Scoring System** (`sys-scoring`) — reads entity type on pickup/deposit events
- **Rescue System** (`sys-rescue`) — queries nearby SurvivorIndividual/Boat entities within rescue range
- **Hazard System** (`sys-hazards`) — drives mine/crag/shark/kraken AI and collision events
- **Health System** (`sys-health-system`) — fires damage events keyed to EntityId
- **Capacity & Weight System** (`sys-capacity-weight`) — reads carried-survivor count per boat entity
- **Upgrade System** (`sys-upgrades`) — modifies entity data payload on upgrade purchase
- **Boat Controller** (`sys-boat-controller`) — reads boat entity position and state each tick
- **Minimap System** (`sys-minimap`) — reads entity positions for map rendering
- **Storm System** (`sys-storms`) — queries entities in storm zones for hazard amplification
- **Network Layer** (`sys-network`) — all entity messages route through this; Entity Manager is a consumer, not a network implementor

## 7. Tuning Knobs

| Parameter | Default | Range | Notes |
|---|---|---|---|
| `MAX_ENTITIES` | 512 | 128–1024 | Raise with server hardware |
| `SNAPSHOT_RATE_HZ` | 20 | 10–60 | Higher = smoother, more bandwidth |
| `INTERPOLATION_DELAY_MS` | 100 | 50–200 | Lower = more responsive, more jitter |
| `DEAD_RECKONING_BLEND` | 0.3 | 0.1–1.0 | Higher = snappier correction, more pop |
| `DESPAWN_TIMEOUT_S` | 2.0 | 1.0–5.0 | Force-destroy if confirm not received |
| `SPAWN_QUEUE_MAX` | 64 | 16–256 | Queue depth when at entity cap |

## 8. Acceptance Criteria

- [ ] Spawning a `SurvivorIndividual` on the server results in the entity appearing on all connected clients within 150 ms under normal network conditions (unit: integration test with simulated 50 ms RTT)
- [ ] Despawning an entity on the server results in the entity being destroyed on all clients within 200 ms, or force-destroyed within 2.1 s under packet loss
- [ ] Duplicate spawn messages for the same `EntityId` do not create duplicate GameObjects (confirmed by integration test)
- [ ] With 512 entities active, attempting to spawn a 513th queues it and does not crash or corrupt the registry
- [ ] Client position interpolation produces no visible teleport (>5 world units jump) for entities moving at max speed under 100 ms simulated latency
- [ ] Player boat death despawns the boat entity and spawns survivor entities at the death location within one server tick
- [ ] No entity creation or destruction calls exist on the client outside the Entity Manager's message handlers (enforced by code review checklist)
