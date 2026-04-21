# Survivor Spawning

## 1. Overview

The ocean map is divided into named zones. Each zone maintains a target survivor count based on its area and type. A server-side spawner continuously monitors zone populations and respawns survivors after they are rescued or despawned, maintaining density targets throughout the session. Three survivor types exist — Individuals, Small Boats, and Rescue Boats — distributed by weighted probability within each zone. Storm zones carry a 1.5× density multiplier and spawn at the higher end of the type distribution.

## 2. Player Fantasy

The ocean should feel alive and full of opportunity at all times. Players should never feel like they are searching an empty map — there is always something nearby worth rescuing. Storm zones should feel chaotic and rewarding: the risk of reduced visibility and hazards is offset by a visibly denser population of higher-value survivors.

## 3. Detailed Rules

- The map is divided into zones. Each zone has an area (m²) and a `zone_multiplier`.
- The spawner runs a population check every **5 seconds** on the server. If a zone's current count is below its `target_count`, it queues spawns to fill the deficit.
- Spawn positions are chosen randomly within the zone, subject to a **2 m minimum radius** clearance from all other entities (survivors, boats, mines, crags). Up to 10 position attempts are made per spawn; if all fail, the spawn is deferred to the next cycle.
- Survivor type is assigned per spawn using a global weighted draw: **Individual 70%, Small Boat 20%, Rescue Boat 10%**. Storm zones shift the draw: **Individual 55%, Small Boat 30%, Rescue Boat 15%**.
- Survivors are stationary. They display an idle animation (bobbing in water) and do not move toward or away from boats.
- When a survivor is rescued (picked up by a boat), it is immediately removed from the zone's population count, triggering a respawn after `respawn_delay`.
- If a survivor is not rescued within `survivor_despawn_time` seconds of spawning, it despawns silently and respawns after `respawn_delay`. This prevents stale survivors accumulating in unreachable areas.
- Spawn events are server-authoritative. Clients receive survivor entity data via the state sync system; they do not run local spawn logic.

## 4. Formulas

```
target_count   = floor(zone_area × base_density × zone_multiplier)
respawn_delay  = uniform_random(5, 15)   seconds
```

Type draw (normal zones):
```
roll = uniform_random(0.0, 1.0)
if roll < 0.70  → Individual
if roll < 0.90  → Small Boat
else            → Rescue Boat
```

Type draw (storm zones):
```
if roll < 0.55  → Individual
if roll < 0.85  → Small Boat
else            → Rescue Boat
```

## 5. Edge Cases

| Situation | Resolution |
|---|---|
| Zone entirely blocked by boats/hazards — 10 position attempts all fail | Spawn deferred to next 5-second cycle; no infinite retry loop |
| Player rescues survivors faster than respawn delay refills zone | Zone count drops below target; refills gradually over subsequent cycles — no burst spawning |
| Session ends while survivors are queued for respawn | All queued respawns cancelled; entity list cleared with session teardown |
| Storm zone transitions mid-session (storm begins or ends) | Zone multiplier updates immediately; next population check uses the new target_count; surplus survivors are NOT despawned, they just won't respawn until count falls below new target |
| Two players simultaneously rescue survivors in the same zone | Each rescue removes one entity; server count decremented atomically; respawns queued independently |

## 6. Dependencies

- **Map / Zone System** — defines zone boundaries, area values, and zone type (normal / storm)
- **Player State Sync** — replicates survivor entity positions and states to clients
- **Rescue Attribution** — determines which player claims a survivor; signals the spawner on successful pickup
- **Storm Hazard System** — signals when a zone becomes or ceases to be a storm zone, triggering multiplier updates

## 7. Tuning Knobs

| Parameter | Default | Notes |
|---|---|---|
| `base_density` | 0.002 survivors/m² | Tune to feel populated without being cluttered |
| `normal_zone_multiplier` | 1.0 | Baseline |
| `storm_zone_multiplier` | 1.5 | 50% denser population |
| `spawn_check_interval` | 5 s | How often server reconciles zone populations |
| `min_spawn_clearance` | 2 m | Minimum radius from other entities |
| `max_spawn_attempts` | 10 | Attempts per spawn before deferring |
| `respawn_delay_min` | 5 s | Lower bound of uniform respawn window |
| `respawn_delay_max` | 15 s | Upper bound of uniform respawn window |
| `survivor_despawn_time` | 120 s | Unrescued survivors despawn after this |
| Individual spawn weight (normal) | 0.70 | |
| Small Boat spawn weight (normal) | 0.20 | |
| Rescue Boat spawn weight (normal) | 0.10 | |
| Individual spawn weight (storm) | 0.55 | |
| Small Boat spawn weight (storm) | 0.30 | |
| Rescue Boat spawn weight (storm) | 0.15 | |

## 8. Acceptance Criteria

- [ ] At session start, all zones reach `target_count` within the first 30 seconds.
- [ ] After clearing a zone of all survivors, the zone refills to `target_count` within 45 seconds.
- [ ] Over a 100-spawn sample, Individual spawns fall between 65–75%, Small Boats 17–23%, Rescue Boats 7–13% (normal zones).
- [ ] Storm zone spawn distribution matches storm weights within ±5% over 100 spawns.
- [ ] No survivor spawns within 2 m of another entity (verified by spawn position log).
- [ ] Survivors remain stationary; no movement detected on any survivor entity over a 60-second observation window.
- [ ] Despawn timer removes unrescued survivors at or before `survivor_despawn_time + 5s` tolerance.
- [ ] Server spawn logic produces identical zone counts regardless of client count (1 vs 50 players).
