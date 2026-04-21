# Rescue Port / Deposit

## 1. Overview

Rescue Ports are fixed map structures where players convert carried survivors into score and currency. Deposit is automatic: enter the port's 15m radius, dwell for 1 second, and all carried survivors are processed simultaneously. Depositing more survivors at once yields bonus score via a batch multiplier, incentivizing players to fill capacity before depositing rather than making frequent small trips.

## 2. Player Fantasy

Pulling into port with a full hold after a chain-rescue run feels like cashing out a winning hand. The batch bonus makes every capacity upgrade feel meaningful — holding more isn't just convenient, it's strategically rewarding. The urgency of rivals nearby adds pressure: do you risk one more rescue sweep, or lock in the score now?

## 3. Detailed Rules

- There are 3 Rescue Ports on the map, placed at fixed positions. Positions are symmetric to avoid positional advantage.
- Deposit triggers automatically when the player's boat has been within the 15m port radius continuously for 1 full second. Leaving and re-entering resets the 1s dwell timer.
- All carried survivors are deposited simultaneously — partial deposits are not possible.
- Multiple players may occupy the same port and deposit simultaneously. Ports have no queue or lock.
- Ports provide no combat protection. Players can be damaged, hit by missiles, or struck by mines while docked.
- After deposit, carried count resets to 0 and capacity bar empties. Chain multiplier also resets.
- Score and currency are awarded immediately on deposit (server-authoritative). Client shows optimistic update.
- Ports have no cooldown per player. A player with 1 survivor can deposit immediately after a prior deposit.
- A visual deposit animation plays on the port object (survivors "jumping off" or a flag wave) for 0.5s. Other players can see this animation.

## 4. Formulas

```
batch_bonus:
  survivors_deposited < 5   → batch_bonus = 1.0
  survivors_deposited 5–9   → batch_bonus = 1.2
  survivors_deposited ≥ 10  → batch_bonus = 1.5

score_earned = sum(survivor_base_points) × chain_multiplier × batch_bonus

  survivor_base_points: individual = 1, small boat = 3, rescue boat = 5
  chain_multiplier: carried over from pickup chain (1.0 – 3.0x)

currency_earned = floor(survivors_deposited × 2)

  Example: 7 survivors deposited → floor(7 × 2) = 14 currency
```

## 5. Edge Cases

- **Player killed inside port radius during dwell**: Death fires immediately; deposit does not complete. Survivors scatter from the death position. No partial deposit occurs.
- **Dwell timer reaches 1s exactly as player is killed**: Server resolves death before deposit if both occur in the same tick. Deposit is voided.
- **Zero carried survivors on dwell completion**: Deposit triggers with zero survivors. No score or currency awarded. No error shown. Chain multiplier resets.
- **Port destroyed / disabled**: Not applicable in Alpha — ports are indestructible and always active.
- **Simultaneous deposits by 10+ players**: Port processes all deposits independently. No serialization delay. Server handles concurrently.
- **Player disconnects mid-dwell**: Dwell timer is server-side; disconnect before 1s means no deposit. Survivors remain on the boat object until despawn.

## 6. Dependencies

- **Rescue Pickup System** — provides chain_multiplier and carried survivors at time of deposit
- **Capacity System** — carried count and capacity bar reset on deposit
- **Scoring & Leaderboard System** — receives score_earned and updates leaderboard
- **Currency & Upgrade System** — receives currency_earned for Upgrade Port spending
- **HUD System** — updates capacity bar, score display, and shows deposit feedback
- **Death & Scatter System** — deposit is voided if death occurs before dwell completes

## 7. Tuning Knobs

| Parameter | Default | Range | Notes |
|---|---|---|---|
| `port_radius` | 15 m | 8 – 25 m | Larger = easier access, less strategic positioning |
| `dwell_time_seconds` | 1.0 s | 0.5 – 3.0 s | Longer = more exposure risk during deposit |
| `batch_bonus_tier1_threshold` | 5 survivors | 3 – 7 | Lower = batch bonus more accessible |
| `batch_bonus_tier1_value` | 1.2 (20%) | 1.1 – 1.5 | |
| `batch_bonus_tier2_threshold` | 10 survivors | 7 – 15 | Should align with max capacity upgrade |
| `batch_bonus_tier2_value` | 1.5 (50%) | 1.3 – 2.0 | |
| `currency_rate` | 2 per survivor | 1 – 4 | Controls economy speed |
| `port_count` | 3 | 2 – 5 | More ports = less contention |

## 8. Acceptance Criteria

- [ ] Player inside port radius for 1 continuous second triggers automatic deposit of all carried survivors
- [ ] Leaving and re-entering port radius resets the 1s dwell timer
- [ ] Batch bonus of 1.2x applied when 5–9 survivors deposited
- [ ] Batch bonus of 1.5x applied when 10+ survivors deposited
- [ ] No batch bonus (1.0x) applied when fewer than 5 survivors deposited
- [ ] score_earned matches formula: sum(base_points) × chain_multiplier × batch_bonus
- [ ] currency_earned matches formula: floor(survivors_deposited × 2)
- [ ] Death during dwell voids deposit; survivors scatter; no score or currency awarded
- [ ] Multiple players depositing simultaneously at same port each receive independent results
- [ ] Capacity bar and carried count reset to 0 after successful deposit
- [ ] Chain multiplier resets to 1.0x after deposit
