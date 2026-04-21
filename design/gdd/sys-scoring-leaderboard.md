# Scoring & Leaderboard

## 1. Overview

Score accumulates throughout a session from survivor deposits at Rescue Ports. It is the sole basis for session ranking. The live leaderboard refreshes every 2 seconds and shows the top 10 players. Score is server-authoritative; clients show optimistic updates that reconcile with the server result. At session end, a final results screen ranks all players by score and shows per-player statistics.

## 2. Player Fantasy

The leaderboard is a constant pressure gauge — you always know where you stand and who to chase or fear. Seeing your name climb after a big deposit is the central loop reward. Being dethroned by a rival who just had a death-scatter windfall adds drama and urgency to every run.

## 3. Detailed Rules

- Score only increases from Rescue Port deposits. No other action adds to score.
- Score can decrease on death: floor(current_score × 0.10) is deducted (minimum 0).
- Score never goes below 0.
- Score is an integer at all times. All earned values are floored before being added.
- The leaderboard ranks all players in the session by current score, highest to lowest.
- Ties in score are broken by: (1) total survivors rescued this session, then (2) join order (earlier join = higher rank). Tie-breaking is server-side and deterministic.
- The live leaderboard updates every 2 seconds on all clients.
- Each leaderboard entry displays: rank number, player name (truncated to 12 characters), and current score.
- The local player's entry is always highlighted, even if outside the top 10.
- On session end (timer reaches 0 or session host ends session):
  - All in-progress deposits are voided (no deposit fires after session end).
  - Final scores are locked server-side.
  - Results screen shows: final rank, final score, total survivors rescued (lifetime for session), total deaths this session, for every player.
  - Results screen is displayed for 10 seconds, then transitions to matchmaking lobby.
- Score earned from a deposit is calculated server-side and sent to the client. The client applies an optimistic update immediately on deposit trigger, then reconciles within 2 seconds when the server tick arrives.

## 4. Formulas

```
score_earned_on_deposit = floor(
  sum(survivor_base_points) × chain_multiplier × batch_bonus
)

  survivor_base_points: individual = 1, small boat = 3, rescue boat = 5
  chain_multiplier: 1.0 – 3.0 (from Rescue Pickup system)
  batch_bonus: 1.0 / 1.2 / 1.5 (from Rescue Port system)

session_score = max(0,
  sum(all score_earned_on_deposit) − sum(all score_lost_on_death)
)

score_lost_on_death = floor(session_score_at_time_of_death × 0.10)

final_rank = rank of session_score among all players (ascending rank = higher score)
```

## 5. Edge Cases

- **Optimistic update differs from server result**: Client overwrites its display with server value on next leaderboard tick (within 2s). No visual flash or error — silent reconciliation.
- **Player disconnects mid-session**: Their score is locked at last known server value. They appear on the final leaderboard with a "(disconnected)" label. Their rank is counted.
- **Player joins mid-session**: Starts at 0 score. Appears on leaderboard immediately.
- **All players tied at 0**: Tie-broken by join order. The first player to join is rank 1.
- **Session ends while player is mid-dwell at a Rescue Port**: Deposit is voided. Score at session-end snapshot is final.
- **Score rolls back after reconciliation**: If optimistic update was higher than server confirms (e.g., lag caused double-apply), score is corrected downward silently. If rollback would show a decrease on the leaderboard mid-session, the client suppresses the change for one tick to avoid visual confusion.

## 6. Dependencies

- **Rescue Port / Deposit System** — primary score source; triggers score_earned calculation
- **Rescue Pickup System** — provides chain_multiplier to deposit calculation
- **Death & Scatter System** — applies score_lost_on_death
- **HUD System** — displays live score (top-left) and leaderboard strip (top-right)
- **Session Manager** — controls session timer, session end trigger, and results screen
- **Networking / Server Authority** — score is server-authoritative; client reconciles

## 7. Tuning Knobs

| Parameter | Default | Range | Notes |
|---|---|---|---|
| `leaderboard_refresh_seconds` | 2.0 s | 0.5 – 5.0 s | Faster = more reactive, higher server load |
| `leaderboard_visible_entries` | 10 | 5 – 20 | Top N shown in live view |
| `player_name_max_chars` | 12 | 8 – 20 | Truncated on display |
| `results_screen_duration_seconds` | 10 s | 5 – 30 s | Time before lobby transition |
| `score_loss_pct_on_death` | 0.10 | 0.05 – 0.25 | Mirrors Death & Scatter tuning knob |

## 8. Acceptance Criteria

- [ ] Score increases only on successful Rescue Port deposit
- [ ] score_earned matches formula: floor(sum(base_points) × chain_multiplier × batch_bonus)
- [ ] Score loss on death matches formula: floor(session_score × 0.10), minimum 0
- [ ] Score never falls below 0 under any circumstances
- [ ] Leaderboard displays top 10 players by score, updated every 2 seconds
- [ ] Local player's leaderboard entry is highlighted regardless of rank
- [ ] Ties broken by total survivors rescued, then by join order
- [ ] Player names truncated to 12 characters in leaderboard display
- [ ] Optimistic deposit update appears immediately on client; reconciles with server within 2 seconds
- [ ] Disconnected players appear on final leaderboard with locked score
- [ ] Final results screen shows rank, score, total rescued, and total deaths for all players
- [ ] No score changes are accepted after session end timer reaches 0
