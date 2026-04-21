# Rescue Pickup

## 1. Overview

The Rescue Pickup system handles proximity-based collection of drowning survivors scattered across the ocean. When a player's boat enters the pickup radius of an unclaimed survivor, the survivor is automatically collected and added to the boat's carried count. A chain multiplier rewards players who rescue multiple survivors in rapid succession, increasing the score value of subsequent deposits.

## 2. Player Fantasy

The player feels like a capable, fast-reacting lifeguard sweeping through chaos — snatching survivors out of the water one after another. Chaining rescues in a fluid run creates a rhythm-game flow state, where each pickup telegraphs the next. A full chain build-up before a big deposit feels like a payoff moment.

## 3. Detailed Rules

- Pickup is automatic — no tap or interaction required. The boat's hitbox entering the pickup radius triggers collection.
- Each survivor type occupies one capacity slot regardless of point value (individual, boat, rescue boat).
- Pickup is blocked if the boat is at max capacity. The boat must pass through a Rescue Port to free capacity.
- If two boats enter range of the same survivor simultaneously, the server awards the survivor to whichever boat's position registered first (server-authoritative, no ties).
- Survivors that scatter from a dead player become claimable immediately with no cooldown.
- Chain multiplier increments on each pickup within 3 seconds of the previous pickup. The timer resets from the moment of each new pickup, not from chain start.
- Chain multiplier resets to 1.0x on deposit at a Rescue Port or on a 3-second timeout with no new pickup.
- Chain multiplier does not reset on boat damage, collision, or mine strike (only deposit or timeout).
- Visual: a floating "+1", "+3", or "+5" indicator appears above the boat on each pickup, with a chain counter badge showing current multiplier when above 1.0x.

## 4. Formulas

```
pickup_radius = base_rescue_range × rescue_range_multiplier

  base_rescue_range      = 3.0 m (default, unupgraded)
  rescue_range_multiplier = 1.0 + (rescue_range_upgrade_level × 0.15)

chain_multiplier = min(1.0 + (chain_count × 0.25), 3.0)

  chain_count = number of consecutive rescues within the 3s window
  min floor  = 1.0x (no chain), max ceiling = 3.0x (at chain_count ≥ 8)

points_on_deposit = base_points × chain_multiplier × batch_bonus

  base_points = sum of all carried survivor base values
                (individual = 1, small boat = 3, rescue boat = 5)
```

## 5. Edge Cases

- **Boat at capacity**: Survivor is not collected. No error state shown; boat simply passes through without triggering pickup.
- **Survivor despawn**: Unclaimed survivors that have been in the water for 60 seconds despawn and are removed from the session (prevents world clutter). Survivors scattered from death have the same 60s timer, starting at scatter time.
- **Chain interrupted by death**: Death resets chain_count to 0. Survivors dropped on death are unclaimed; if the same player respawns and picks them up, they begin a new chain.
- **Multiple survivors in tight cluster**: Each survivor is collected individually in sequence (frame-by-frame detection). Chain increments per pickup, not per cluster.
- **Upgrade applied mid-session**: pickup_radius updates immediately on purchase; no restart required.

## 6. Dependencies

- **Upgrade System** — provides `rescue_range_upgrade_level` for radius calculation
- **Capacity System** — blocks pickup when at max capacity
- **Rescue Port / Deposit System** — triggers chain reset on deposit
- **Death & Scatter System** — spawns unclaimed survivors on boat death
- **Scoring & Leaderboard System** — receives `points_on_deposit` value
- **HUD System** — displays chain multiplier badge and pickup feedback

## 7. Tuning Knobs

| Parameter | Default | Range | Notes |
|---|---|---|---|
| `base_rescue_range` | 3.0 m | 1.5 – 6.0 m | Core feel; affects skill ceiling |
| `rescue_range_upgrade_step` | 0.15 (15%) | 0.10 – 0.25 | Per upgrade level multiplier increment |
| `chain_window_seconds` | 3.0 s | 1.5 – 5.0 s | Tighter = harder chain; looser = more frequent multiplier |
| `chain_multiplier_step` | 0.25 | 0.10 – 0.50 | Per-pickup multiplier increase |
| `chain_multiplier_max` | 3.0x | 2.0 – 4.0x | Ceiling to prevent runaway scores |
| `survivor_despawn_seconds` | 60 s | 30 – 120 s | Controls ocean clutter |

## 8. Acceptance Criteria

- [ ] Boat entering pickup radius of an unclaimed survivor automatically collects it without player input
- [ ] Pickup is blocked (no collection) when boat is at max capacity; no visual error fires
- [ ] Chain multiplier increments by 0.25 per consecutive pickup within 3 seconds
- [ ] Chain multiplier is capped at 3.0x regardless of chain count
- [ ] Chain resets to 1.0x after 3 seconds of no pickup
- [ ] Chain resets to 1.0x on Rescue Port deposit
- [ ] Server resolves simultaneous pickup conflicts; only one boat collects a given survivor
- [ ] Survivors despawn after 60 seconds unclaimed
- [ ] Pickup radius reflects `rescue_range_upgrade_level` immediately after upgrade purchase
- [ ] HUD displays chain multiplier badge when multiplier > 1.0x
