# Death & Haul Scatter

## 1. Overview

When a player's boat is destroyed, all carried survivors are immediately ejected back into the ocean and become claimable by any player. The dead player also suffers a score and currency penalty. After a 3-second respawn delay, the player re-enters at a random map edge with a brief invincibility window. Death is punishing but not catastrophic — the loss is real but recovery is always possible.

## 2. Player Fantasy

Death should sting. Watching a rival swoop in and collect your scattered survivors is motivating, not demoralizing. The respawn at the map edge creates a fresh-start feeling — you're back in the race, not eliminated. The invincibility window gives a moment to breathe and reorient before re-engaging.

## 3. Detailed Rules

- Death is triggered by: health reaching 0 from missiles, mines, sea crags, sharks, or krakens. Friendly fire is on — rivals can kill rivals.
- On death, all carried survivors (100% of carried count) immediately scatter from the death position. No survivors are retained.
- Scattered survivors are claimable by any player immediately, including the player who caused the death. There is no claim delay or ownership lock.
- Scattered survivors use the standard 60-second despawn timer from the moment of scatter.
- The dead player loses 15% of their current session currency (floored, minimum loss = 0). Currency cannot go below 0.
- The dead player loses 10% of their current session score (floored, minimum 0). Score cannot go below 0.
- Death resets the chain multiplier to 1.0x.
- The boat object disappears immediately on death (no wreck remains).
- Respawn delay is exactly 3 seconds, shown as a countdown timer on screen.
- Respawn position is chosen randomly from 8 fixed map-edge spawn points. The server picks the point farthest from the highest-scoring active player to reduce spawn killing.
- On respawn, the boat has 3 seconds of invincibility (cannot take damage, mines pass through, missiles pass through). Invincibility is visible to all players (boat flashes).
- During invincibility, the respawning player can still collect survivors and deal damage.

## 4. Formulas

```
currency_lost = floor(current_currency × 0.15)
  minimum currency_lost = 0
  post-death currency = current_currency − currency_lost

score_lost = floor(current_score × 0.10)
  minimum score_lost = 0
  post-death score = current_score − score_lost

scatter_radius = 20 m (fixed)

scatter_count = all carried survivors (no reduction)

scatter_positions:
  for each survivor i:
    angle_i = random_float(0, 2π)
    dist_i  = random_float(0, scatter_radius)
    pos_i   = death_position + (cos(angle_i) × dist_i, sin(angle_i) × dist_i)
```

## 5. Edge Cases

- **Death with 0 carried survivors**: No scatter occurs. Score and currency penalties still apply.
- **Death with 0 currency**: currency_lost = floor(0 × 0.15) = 0. No penalty. Score penalty still applies.
- **Death with 0 score**: Both penalties evaluate to 0. No change.
- **Scatter lands on land or outside map bounds**: Server clamps scatter position to nearest valid ocean tile. Survivors never spawn inside structures.
- **Scatter position overlaps an existing survivor**: Allowed. Multiple survivors can occupy near-identical positions.
- **Player killed during respawn invincibility**: Not possible — invincibility is absolute during the 3s window.
- **Player killed by own mine**: Yes, this is possible. Same death rules apply (self-kill).
- **Disconnect treated as death**: If a player disconnects, the server triggers the scatter as if they died, then removes their boat. Currency and score losses are not applied (no session to penalize).
- **Simultaneous kills**: If two players kill each other in the same server tick, both die simultaneously. Both scatter independently.

## 6. Dependencies

- **Health System** — triggers death when HP reaches 0
- **Combat System (Missiles / Mines)** — primary death sources
- **Hazard System (Sharks, Krakens, Crags, Sea Mines)** — environmental death sources
- **Rescue Pickup System** — scattered survivors become new pickup targets; chain resets
- **Scoring & Leaderboard System** — applies score_lost; leaderboard updates on death
- **Currency & Upgrade System** — applies currency_lost; currency balance updated
- **HUD System** — shows respawn countdown, score loss feedback, invincibility flash
- **Rescue Port System** — deposit is voided if death fires before dwell completes

## 7. Tuning Knobs

| Parameter | Default | Range | Notes |
|---|---|---|---|
| `currency_loss_pct` | 0.15 (15%) | 0.05 – 0.30 | Higher = more punishing economy |
| `score_loss_pct` | 0.10 (10%) | 0.05 – 0.25 | Higher = more punishing leaderboard swings |
| `scatter_radius` | 20 m | 10 – 40 m | Wider = scattered loot harder to contain |
| `respawn_delay_seconds` | 3.0 s | 1.5 – 5.0 s | Shorter = faster re-engagement |
| `invincibility_seconds` | 3.0 s | 1.5 – 5.0 s | Should match or exceed respawn delay |
| `spawn_point_count` | 8 | 4 – 12 | More = less predictable spawn camping |

## 8. Acceptance Criteria

- [ ] All carried survivors scatter to random positions within 20m of death position on boat destruction
- [ ] Scattered survivors are immediately claimable by any player (no delay)
- [ ] Player currency reduced by floor(current_currency × 0.15) on death
- [ ] Player score reduced by floor(current_score × 0.10) on death
- [ ] Neither currency nor score can drop below 0 from death penalties
- [ ] Chain multiplier resets to 1.0x on death
- [ ] Boat disappears immediately on death; no persistent wreck
- [ ] Respawn countdown of exactly 3 seconds displays on screen
- [ ] Respawn position is one of 8 fixed map-edge points; server picks farthest from top-scoring player
- [ ] Respawned boat has 3 seconds of invincibility; cannot take damage during this window
- [ ] Invincibility state is visually indicated to all players (flashing boat)
- [ ] Self-kills from own mines trigger identical death and scatter behavior
