# HUD

## 1. Overview

The HUD is the player-facing UI overlay present throughout active play. It displays real-time session data including score, health, carried survivors, session timer, the live leaderboard, and directional guidance to the nearest Rescue Port. The HUD is always visible and optimized for legibility on mobile screens, keeping the bottom 40% of the screen clear for touch input.

## 2. Player Fantasy

The HUD should feel like a cockpit — you absorb everything at a glance without breaking focus on the action. You always know how full your boat is, how much time is left, and whether you're winning or trailing. The port compass means you never waste time scanning for a deposit point.

## 3. Detailed Rules

**Layout constraints:**
- The bottom 40% of the screen is a reserved touch input zone. No HUD elements render within this zone.
- All text is minimum 14pt (scaled to device DPI). No element falls below this size on any supported device.
- HUD is non-interactive on mobile (no tappable HUD elements in Alpha). All UI input goes through the gameplay touch zone.

**Elements (by position):**

**Score (top-left):**
- Displays the player's current session score as a plain integer.
- Updates immediately on optimistic deposit; reconciles silently within 2s.
- Font size: 20pt minimum. Bold weight.

**Session Timer (top-center):**
- Counts down from session length (default 5 minutes) in MM:SS format.
- Turns red and pulses when ≤ 30 seconds remain.
- Server-authoritative. Client displays server time to avoid drift.

**Leaderboard Strip (top-right):**
- Shows top 5 players by score (rank, truncated name, score). Full leaderboard (top 10) accessible via a tap (web) or is always shown on wider screens (tablet/desktop web).
- Refreshes every 2 seconds.
- Local player's row is highlighted with a distinct background color if in top 5. If not in top 5, an additional row appears at the bottom of the strip showing the local player's current rank and score.
- Max width: 200px on mobile, 280px on tablet/web.

**Capacity Bar (bottom-center, above touch zone boundary):**
- A horizontal fill bar showing carried survivors / max capacity.
- Fills left-to-right. Color: green when below 75% full, orange at 75–99%, red when at max capacity.
- Numerical label inside bar: "X / Y" (e.g., "7 / 10").
- Positioned just above the 40% touch zone line.

**Health Bar (bottom-left, above touch zone boundary):**
- A horizontal fill bar showing current HP / max HP.
- Color: green above 50% HP, yellow at 25–50%, red below 25%.
- No numerical label. Bar width sufficient for at-a-glance read (minimum 80px).
- Positioned symmetrically with capacity bar (same vertical position, left edge).

**Port Compass Arrow (screen edges):**
- A directional arrow that sits at the edge of the screen and points toward the nearest Rescue Port.
- Arrow position: clamped to the screen boundary in the direction of the nearest port.
- Arrow is not shown if a Rescue Port is within the player's current viewport.
- If multiple ports equidistant (within 5m of each other in distance), arrow points to the port with fewest players currently docked.
- Arrow opacity: 80% to avoid obscuring gameplay.

## 4. Formulas

```
capacity_bar_fill = carried_count / max_capacity
  color threshold: green < 0.75; orange 0.75 ≤ x < 1.0; red = 1.0

health_bar_fill = current_hp / max_hp
  color threshold: green > 0.50; yellow 0.25 – 0.50; red < 0.25

port_compass_angle = atan2(
  nearest_port.y − player.y,
  nearest_port.x − player.x
)
arrow_screen_position = clamp_to_screen_edge(port_compass_angle, screen_bounds)

timer_display = floor(remaining_seconds / 60) + ":" + zero_pad(remaining_seconds % 60, 2)
```

## 5. Edge Cases

- **Player at max capacity**: Capacity bar is red and full. No overflow indicator; bar stays at 100%.
- **Player health at 0**: Health bar is empty red. Death fires from game logic, not HUD.
- **No Rescue Ports in scene (error state)**: Port compass arrow is hidden. No error shown to player.
- **Player is at a Rescue Port (in radius)**: Port compass arrow is hidden. A "DEPOSITING…" text label appears near the capacity bar with a 1s fill progress indicator.
- **Session timer at 0**: Timer displays "0:00" and stops. Session end is handled by Session Manager.
- **Leaderboard strip during respawn countdown**: HUD remains fully visible. An additional full-screen overlay shows the respawn countdown (3s) over the normal HUD.
- **Storm Zone active**: HUD is unaffected. The storm's reduced FOV is a camera effect, not a HUD effect.
- **Screen rotation (mobile)**: HUD anchors recompute on orientation change. Layout adapts to portrait and landscape.

## 6. Dependencies

- **Scoring & Leaderboard System** — provides score, leaderboard data
- **Session Manager** — provides session timer, session state
- **Rescue Port System** — triggers "DEPOSITING" indicator; provides port positions for compass
- **Capacity System** — provides carried_count and max_capacity
- **Health System** — provides current_hp and max_hp
- **Rescue Pickup System** — provides chain multiplier value for optional badge display
- **Death & Scatter System** — triggers respawn countdown overlay

## 7. Tuning Knobs

| Parameter | Default | Range | Notes |
|---|---|---|---|
| `touch_zone_reserved_pct` | 40% | 30 – 50% | Percentage of screen height kept clear for input |
| `min_font_size_pt` | 14 pt | 12 – 18 pt | Minimum text size across all HUD elements |
| `score_font_size_pt` | 20 pt | 16 – 28 pt | Score display size |
| `leaderboard_entries_mobile` | 5 | 3 – 10 | Visible rows on mobile |
| `leaderboard_entries_web` | 10 | 5 – 20 | Visible rows on web/tablet |
| `capacity_bar_orange_threshold` | 0.75 | 0.50 – 0.90 | Fill % where bar turns orange |
| `health_bar_yellow_threshold` | 0.50 | 0.30 – 0.70 | HP % where bar turns yellow |
| `health_bar_red_threshold` | 0.25 | 0.10 – 0.40 | HP % where bar turns red |
| `compass_arrow_opacity` | 0.80 | 0.50 – 1.00 | Arrow visibility |
| `timer_warning_seconds` | 30 s | 10 – 60 s | When timer turns red and pulses |

## 8. Acceptance Criteria

- [ ] No HUD element renders within the bottom 40% of the screen (touch zone)
- [ ] All HUD text renders at minimum 14pt on all supported device sizes
- [ ] Score (top-left) updates immediately on optimistic deposit and reconciles within 2 seconds
- [ ] Session timer (top-center) counts down in MM:SS and is server-authoritative
- [ ] Timer turns red and pulses when 30 or fewer seconds remain
- [ ] Leaderboard strip (top-right) shows top 5 on mobile, top 10 on tablet/web
- [ ] Local player's leaderboard row is highlighted; if outside top 5, an extra row shows their rank
- [ ] Capacity bar fills green → orange → red at correct thresholds; displays "X / Y" count
- [ ] Health bar fills green → yellow → red at correct HP thresholds
- [ ] Port compass arrow appears at screen edge pointing to nearest Rescue Port when port is off-screen
- [ ] Port compass arrow hides when player is within a Rescue Port radius
- [ ] "DEPOSITING..." indicator with 1s progress appears when dwell timer is active
- [ ] Respawn countdown overlay appears on death without hiding the rest of the HUD
- [ ] HUD layout recomputes correctly on screen orientation change
