# Boat Movement

## 1. Overview

Players steer their lifeguard boat in real time by dragging on screen (touch) or clicking and dragging (mouse/web). The boat always moves forward at its current speed; the player's drag input defines a world-space target point, and the boat rotates toward that point at a rate governed by the Maneuverability stat. Carrying survivors reduces effective speed proportionally to how full the boat is.

## 2. Player Fantasy

The player should feel like they are skimming across open water — responsive enough to weave between hazards, but with enough weight that sharp turns require planning. A fully loaded rescue boat should feel noticeably sluggish, rewarding efficient routing rather than brute speed.

## 3. Detailed Rules

- The boat always moves forward along its current heading at `effective_speed`. There is no reversing or stationary turning.
- Drag input defines a `target_point` in world space derived from the screen drag position projected onto the ocean plane.
- A dead zone of **20 px** (screen space) centered on the drag origin suppresses input — releasing to within 20 px of the drag start counts as no input.
- When no drag input is active, the boat continues forward on its current heading (no auto-deceleration, no auto-centering).
- The boat rotates toward `target_point` at `turn_rate` (deg/s), capped per frame so it cannot overshoot by more than the frame delta.
- The boat cannot leave the map boundary. Within a **50 m** soft boundary zone, a pushback force is applied opposing the outward velocity component. This force scales linearly from 0 at the outer edge of the zone to `2 × base_speed` at the hard boundary wall.
- Boat type modifies `base_speed` and `base_turn_rate` via multipliers defined in the Boat Type table (see Tuning Knobs).

## 4. Formulas

```
capacity_ratio     = carried / max_capacity
effective_speed    = base_speed × (1 - capacity_ratio × 0.5)
turn_rate          = base_turn_rate × maneuverability_multiplier
heading_delta      = clamp(angle_to_target, -turn_rate × dt, turn_rate × dt)
new_heading        = current_heading + heading_delta
velocity           = forward_vector(new_heading) × effective_speed
pushback_force     = 2 × base_speed × boundary_depth_ratio   (applied when in boundary zone)
```

Where `boundary_depth_ratio` = how far into the 50 m zone the boat is (0.0 at outer edge → 1.0 at hard wall).

## 5. Edge Cases

| Situation | Resolution |
|---|---|
| Player drags exactly on the boat's current heading | Heading delta = 0; boat continues straight |
| `carried` exceeds `max_capacity` (server exploit) | Server clamps `carried` to `max_capacity`; client corrected on next sync |
| Boat enters corner of map (two boundary zones active) | Pushback forces from both zones are summed, then clamped to `2 × base_speed` magnitude |
| Drag released mid-turn | Rotation stops; boat continues on heading at time of release |
| Boat speed is reduced to effectively 0 (max capacity, no speed upgrades) | Minimum enforced: `effective_speed >= 0.5 m/s` so the player is never fully stuck |

## 6. Dependencies

- **Upgrade System** — provides `maneuverability_multiplier` and upgraded `base_speed` values
- **Survivor Carry System** — provides `carried` and `max_capacity` values
- **Player State Sync** — replicates position, rotation, and speed to all clients
- **Map / Boundary System** — defines the ocean map bounds and boundary zone dimensions
- **Boat Type System** — defines per-type multipliers for speed and turn rate

## 7. Tuning Knobs

| Parameter | Default | Notes |
|---|---|---|
| `base_speed` | 5 m/s | All boat types before upgrades |
| `base_turn_rate` | 120 deg/s | Degrees per second at maneuverability × 1.0 |
| `drag_dead_zone` | 20 px | Screen-space radius; suppress input within this ring |
| `boundary_zone_depth` | 50 m | Distance from hard wall where pushback begins |
| `max_pushback_force` | 2 × base_speed | Applied at the hard wall edge |
| `min_effective_speed` | 0.5 m/s | Floor to prevent complete stalling |
| Tank type speed multiplier | 0.75 | Slower but higher health/capacity |
| Speedboat type speed multiplier | 1.35 | Faster, lower capacity |
| Collector type speed multiplier | 1.00 | Baseline speed, wider rescue range |
| Tank turn rate multiplier | 0.80 | |
| Speedboat turn rate multiplier | 1.20 | |
| Collector turn rate multiplier | 1.00 | |

## 8. Acceptance Criteria

- [ ] Boat moves forward continuously when drag input is held; heading changes at `turn_rate` per second.
- [ ] Releasing drag within the 20 px dead zone produces zero heading change.
- [ ] At full capacity (`capacity_ratio = 1.0`), effective speed equals `base_speed × 0.5`.
- [ ] At zero capacity, effective speed equals `base_speed`.
- [ ] Boat cannot pass the hard map boundary; pushback force redirects it smoothly with no teleportation.
- [ ] Speedboat reaches its destination noticeably faster than the Tank across a fixed distance test.
- [ ] Maneuverability upgrade at tier 3 visibly tightens turning radius in a slalom test.
- [ ] `min_effective_speed` floor is enforced: a fully loaded, un-upgraded boat still moves.
