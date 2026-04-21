# Player State Sync

## 1. Overview

All player-relevant state is synchronized across clients through a server-authoritative tick system running at 20 Hz. The local player's boat uses client-side prediction to maintain responsive feel; all other boats are interpolated from buffered server snapshots. The server is the sole source of truth for all gameplay-critical values. Client corrections are applied smoothly to avoid visible teleportation. Player disconnection triggers entity removal and haul scattering at the last known server position.

## 2. Player Fantasy

Other players should appear to move smoothly and believably, not jitter or teleport. The local boat should feel instant and responsive to input — there should be no perceptible lag between a drag gesture and the boat responding. The seam between local prediction and server correction should be invisible under normal network conditions.

## 3. Detailed Rules

**Synced State Properties (per player entity):**

| Property | Type | Authority |
|---|---|---|
| Position | Vector2 (world) | Server |
| Rotation | float (degrees) | Server |
| Health | int | Server |
| Carried count | int | Server |
| Score | int | Server |
| Active weapon mode | enum (None / Missile / Mine) | Server |

**Tick & Update Rate:**
- Server simulation tick: **20 Hz** (50 ms intervals).
- Server broadcasts a full state snapshot to all clients every tick.
- Snapshots are delta-compressed: only changed fields are transmitted per entity.

**Local Player (Own Boat):**
- Input is processed locally each frame for immediate visual response (client-side prediction).
- The client maintains a ring buffer of the last **64 input frames** with timestamps.
- On receiving a server correction, the client replays buffered inputs from the corrected state forward to the current frame.
- Position corrections smaller than **0.1 m** are applied silently (no visual change). Corrections of 0.1–2.0 m are lerped over **100 ms**. Corrections larger than **2.0 m** are applied immediately (hard snap, indicating desync).

**Remote Players (Other Boats):**
- Client maintains a **100 ms interpolation buffer** of received snapshots per remote entity.
- Rendering always reads from a point 100 ms behind the latest received snapshot.
- If no snapshot arrives for **500 ms**, the remote entity enters a "stale" visual state (dim indicator). After **3 seconds** with no update, the entity is removed from the local client view.

**Disconnect Handling:**
- If the server receives no packets from a client for **5 seconds**, the player is declared disconnected.
- On disconnect: the player's entity is removed from all clients; their carried survivors are scattered as free pickups at the last recorded server position; a percentage of their currency is dropped (see Economy system).

## 4. Formulas

```
interpolation_render_time = server_time - 100ms
snapshot_buffer_size      = 64 frames (ring buffer)

correction_threshold_silent = 0.1 m
correction_threshold_lerp   = 2.0 m
correction_lerp_duration    = 100 ms

disconnect_timeout          = 5 s
stale_visual_threshold      = 500 ms
remote_entity_remove_delay  = 3 s
```

Bandwidth estimate per player (20 Hz, ~10 active players):
```
bytes_per_entity  ≈ 28 bytes (delta-compressed)
bytes_per_tick    ≈ 28 × 10 = 280 bytes
bandwidth_in      ≈ 280 × 20 = 5,600 bytes/s ≈ 5.5 KB/s receive per client
```

## 5. Edge Cases

| Situation | Resolution |
|---|---|
| Client prediction diverges from server by > 2 m | Hard snap to server state; no lerp. Log event for diagnostics |
| Snapshot arrives out of order (older timestamp than last applied) | Discard the out-of-order snapshot; do not apply to buffer |
| Remote entity stops sending updates (connectivity drop, not full disconnect) | Stale indicator after 500 ms; entity removed after 3 s of no updates |
| Player reconnects within disconnect timeout window | Server holds entity alive; client resumes prediction from latest server state |
| Two clients report conflicting positions for a third player | Server position is authoritative; both clients receive the same server snapshot and converge |
| Session has 50 players (max) | Bandwidth estimate scales linearly; server caps broadcast to relevant-region subsets if needed (AOI culling — see Tuning Knobs) |

## 6. Dependencies

- **Boat Movement System** — provides input frames for client-side prediction and position/rotation to sync
- **Survivor Carry System** — provides `carried_count` for sync
- **Scoring System** — provides `score` for sync
- **Combat System** — provides `active_weapon_mode` for sync
- **Health System** — provides `health` for sync
- **Rescue Attribution** — consumes authoritative position data to resolve simultaneous rescue conflicts
- **Session / Lobby System** — triggers entity creation on join and entity removal on disconnect

## 7. Tuning Knobs

| Parameter | Default | Notes |
|---|---|---|
| `server_tick_rate` | 20 Hz | Increase to 30 Hz if budget allows; decreasing causes more visible jitter on remotes |
| `interpolation_buffer` | 100 ms | Increase to reduce jitter on poor connections; increases perceived lag on others |
| `input_buffer_size` | 64 frames | Must cover max expected RTT / tick interval |
| `correction_silent_threshold` | 0.1 m | Below this, snap silently |
| `correction_lerp_threshold` | 2.0 m | Between silent and this, lerp |
| `correction_lerp_duration` | 100 ms | Duration of smooth correction lerp |
| `disconnect_timeout` | 5 s | Seconds of silence before declaring disconnect |
| `stale_visual_delay` | 500 ms | When to show stale indicator on remote entity |
| `remote_entity_remove_delay` | 3 s | When to cull a stale remote entity from local view |
| `aoi_radius` | disabled (MVP) | Area-of-interest culling radius; enable if 50-player bandwidth is a problem |

## 8. Acceptance Criteria

- [ ] Local boat responds to drag input within one render frame (no input lag visible at 60 fps).
- [ ] Remote boats move smoothly with no visible jitter under simulated 80 ms RTT, 2% packet loss.
- [ ] Server correction of < 0.1 m produces no visible snap in a 30-second observation.
- [ ] Server correction of 1 m lerps to correct position within 100 ms with no teleport.
- [ ] Server correction of > 2 m snaps immediately; logged to diagnostics.
- [ ] On simulated disconnect (drop all packets for 6 s), entity is removed from all other clients and haul is scattered at last position.
- [ ] At 50-player load test, server tick rate holds at 20 Hz with < 5% tick deviation.
- [ ] `score` and `carried_count` on the local HUD always match the server's authoritative values within one tick (50 ms).
