# Capacity & Weight System

**Game**: Lifeguard.io
**System**: sys-capacity-weight
**Engine**: Unity 6.3 LTS
**Last Updated**: 2026-04-20

---

## 1. Overview

The Capacity & Weight System tracks how many survivors a player's boat is currently carrying and applies a proportional speed penalty as the boat fills up. Each boat has a base capacity of 10 survivors, upgradeable in increments of 5. Speed reduction scales linearly from 0% at zero survivors carried to 50% at full capacity. At full capacity, pickup attempts are blocked — no queuing. Survivors are rendered visually on the boat in stacking rows to give players an immediate read of how loaded they are.

## 2. Player Fantasy

Filling up the boat creates a satisfying tension: you're getting richer with every pickup, but you're also slowing down — becoming a bigger, slower target. The decision of when to deposit vs. keep rescuing is the core loop tension. A heavily loaded boat lumbering toward the port feels urgent and rewarding.

## 3. Detailed Rules

- **Capacity cap**: Each boat has a `max_capacity` (base: 10). Players cannot carry more survivors than `max_capacity`. When the boat is at `max_capacity`, the Rescue System's pickup logic is blocked: the pickup interaction is rejected with a visual cue (flash red on the survivor) but no error state or queue.
- **Carrying count**: `carried_count` is an integer in range [0, max_capacity]. It increases by 1 per `SurvivorIndividual` rescued, by 3 per `SurvivorSmallBoat`, and by 5 per `SurvivorRescueBoat`. (These values match scoring multipliers — see Scoring System.)
- **Partial pickup rule**: If picking up a survivor group would exceed max_capacity, the pickup is blocked entirely. There is no partial pickup — you either take the full group or nothing.
- **Speed penalty**: The boat's effective speed is reduced linearly as `carried_count` increases. At 0 carried: 0% penalty (full speed). At `max_capacity`: 50% speed reduction. Values between scale linearly.
- **Upgrade rule**: Each level of the Capacity upgrade increases `max_capacity` by +5. There is no cap on how many levels can be purchased, but currency cost scales (defined in Upgrade System). `carried_count` does not change when capacity is upgraded — existing survivors are retained; the new slots are simply added above.
- **Visual stacking**: Survivors are rendered as stacked icons on the boat sprite. The rendering groups them in rows of 5. At 0–5 carried: one row. At 6–10: two rows. At 11–15: three rows (requires upgrade). Rows are rendered in a fixed visual zone on the boat stern to avoid obscuring the play area.
- **On death**: `carried_count` resets to 0. Entity Manager despawns the survivor entities from the boat and re-spawns them as individual survivors scattered around the death position (see Entity Manager).
- **On deposit**: When the player enters a Rescue Port deposit zone, all carried survivors are deposited instantly. `carried_count` resets to 0. Speed penalty lifts immediately.

## 4. Formulas

```
-- Speed penalty
weight_ratio = carried_count / max_capacity
speed_multiplier = 1.0 - (weight_ratio * MAX_SPEED_PENALTY)
effective_speed = base_speed * speed_multiplier

-- Pickup eligibility
can_pickup(survivor_group_size) = (carried_count + survivor_group_size) <= max_capacity

-- Capacity after upgrade (n = upgrade levels purchased)
max_capacity = BASE_CAPACITY + (n * CAPACITY_PER_LEVEL)
```

- `BASE_CAPACITY` = 10
- `MAX_SPEED_PENALTY` = 0.50 (50% reduction at full capacity)
- `CAPACITY_PER_LEVEL` = 5

**Example**: Boat with 8/10 survivors → weight_ratio = 0.8 → speed_multiplier = 0.60 → effective speed is 60% of base.

## 5. Edge Cases

- **Survivor group pickup would exceed capacity**: A `SurvivorRescueBoat` (+5 count) when `carried_count = 8` and `max_capacity = 10` is blocked (8+5=13 > 10). The rescue boat survivor floats in place and is not picked up. The player must deposit first.
- **Upgrade purchased at full capacity**: `max_capacity` increases by 5. `carried_count` stays the same. The speed penalty recalculates immediately using the new `max_capacity`. The boat accelerates slightly as a result.
- **Death at 0 carried**: No survivors scatter. Entity Manager is notified but has nothing to re-spawn. `carried_count` remains 0 post-respawn.
- **Session end with survivors aboard**: Survivors are not scored or deposited. They vanish with the session reset. No partial deposit on session end.
- **Deposit at non-full capacity**: Fully valid. All `carried_count` survivors are deposited; score is awarded; `carried_count` = 0. The deposit bonus (if applicable from Scoring System) scales on the batch size, not on whether the boat was full.
- **Boat type with different base capacity**: All Alpha boats (Tank, Speedboat, Collector) use the same BASE_CAPACITY of 10. Future boat types may override this via config.

## 6. Dependencies

- **Rescue System** (`sys-rescue`) — queries `can_pickup()` before executing a pickup; receives `carried_count` updates after successful rescues
- **Boat Controller** (`sys-boat-controller`) — reads `speed_multiplier` each FixedUpdate to compute `effective_speed`
- **Upgrade System** (`sys-upgrades`) — fires `CapacityUpgradedEvent` which increments `max_capacity`
- **Scoring System** (`sys-scoring`) — reads `carried_count` and group type on deposit to compute batch bonuses
- **Entity Manager** (`sys-entity-manager`) — notified on death to scatter survivors; notified on deposit to despawn survivor entities from the boat
- **HUD System** (`sys-hud`) — reads `carried_count` and `max_capacity` to display the capacity bar and survivor stack visuals
- **Visual Layer** (`sys-boat-visuals`) — reads `carried_count` to render the stacked survivor icons on the boat sprite

## 7. Tuning Knobs

| Parameter | Default | Range | Notes |
|---|---|---|---|
| `BASE_CAPACITY` | 10 | 5–20 | Starting max survivors per boat |
| `MAX_SPEED_PENALTY` | 0.50 | 0.20–0.75 | Speed reduction at full capacity |
| `CAPACITY_PER_LEVEL` | 5 | 1–10 | Slots added per upgrade level |
| `SURVIVOR_INDIVIDUAL_WEIGHT` | 1 | 1–3 | Capacity slots used per individual |
| `SURVIVOR_SMALL_BOAT_WEIGHT` | 3 | 2–5 | Capacity slots used per small boat group |
| `SURVIVOR_RESCUE_BOAT_WEIGHT` | 5 | 3–8 | Capacity slots used per rescue boat group |
| `VISUAL_ROW_SIZE` | 5 | 3–10 | Survivors per visual row on boat sprite |

## 8. Acceptance Criteria

- [ ] At 0/10 carried, `speed_multiplier` = 1.0 (no penalty) — unit test
- [ ] At 10/10 carried, `speed_multiplier` = 0.5 (50% penalty) — unit test
- [ ] At 5/10 carried, `speed_multiplier` = 0.75 (25% penalty) — unit test
- [ ] Pickup of a SurvivorRescueBoat (+5) when `carried_count = 8` and `max_capacity = 10` is blocked; the entity is not added to `carried_count` — unit test
- [ ] Purchasing a Capacity upgrade at full capacity immediately recalculates `speed_multiplier` using the new `max_capacity` — integration test
- [ ] On deposit, `carried_count` resets to 0 and `speed_multiplier` returns to 1.0 within the same server tick — integration test
- [ ] On death, `carried_count` resets to 0 and Entity Manager receives the correct scatter count — integration test
- [ ] Visual rows update correctly: 1 row at 1–5 survivors, 2 rows at 6–10, 3 rows at 11–15 (requires upgrade) — manual visual check with screenshot evidence
- [ ] `can_pickup()` returns false when `carried_count == max_capacity` for any group size ≥ 1 — unit test with boundary values
