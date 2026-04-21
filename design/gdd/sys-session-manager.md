# Session Manager

**Game**: Lifeguard.io
**System**: sys-session-manager
**Engine**: Unity 6.3 LTS
**Last Updated**: 2026-04-20

---

## 1. Overview

The Session Manager controls the full lifecycle of a Lifeguard.io match: from lobby assembly through countdown, active play, and end-of-session results. It owns the authoritative session timer, the player join/leave roster, the session state machine, and the final leaderboard computation. All other systems gate their behavior on the current session state. The Session Manager runs exclusively on the server; clients receive state change notifications and mirror the current state locally for gating purposes.

## 2. Player Fantasy

Jumping into a game feels immediate — the lobby fills quickly and counts down with visible anticipation. The session has a clear sense of time pressure from the ticking timer. When the session ends, the results screen delivers a satisfying final ranking that feels earned.

## 3. Detailed Rules

**State Machine** — five states, transitions server-authoritative:

```
Idle → Lobby → Countdown → ActivePlay → Results → Idle
```

- **Idle**: No session running. Server is waiting for matchmaking to assign players.
- **Lobby**: Players are connected and waiting. Session auto-starts countdown when `MIN_PLAYERS` are present. Displays a player roster and "Waiting for players..." UI.
- **Countdown**: A fixed `COUNTDOWN_DURATION_S` countdown runs. Players cannot move or interact during countdown. Session transitions to ActivePlay when countdown reaches 0.
- **ActivePlay**: The session timer counts down from `SESSION_DURATION_S`. All game systems are active.
- **Results**: Timer has hit 0. All movement and combat freeze. The server computes and broadcasts the final leaderboard sorted by score descending. Results are displayed for `RESULTS_DISPLAY_S`, then the session resets to Idle.

**Player Join/Leave Rules**:
- Players may join during Lobby or ActivePlay, but not during Countdown or Results.
- Late-joiners during ActivePlay are allowed only if `session_elapsed_time < SESSION_DURATION_S - LATE_JOIN_CUTOFF_S`. At or past the cutoff, the server rejects join requests with a "session ending soon" message.
- If all players disconnect during Lobby, the state reverts to Idle immediately.
- If all players disconnect during ActivePlay, the session ends early and moves directly to Idle (no Results broadcast since no recipients).
- A player who disconnects during ActivePlay has their boat entity despawned (see Entity Manager rules). Their final score at disconnect time is retained in the leaderboard.

**Leaderboard**: Computed on Results entry. Contains: rank, player name, final score, survivors rescued (lifetime for session), deaths. Ties broken by survivors rescued count, then by player name alphabetically.

## 4. Formulas

```
-- Late join eligibility
can_late_join = session_elapsed_time < (SESSION_DURATION_S - LATE_JOIN_CUTOFF_S)

-- Session auto-start trigger
should_start = (player_count >= MIN_PLAYERS) AND (state == Lobby)

-- Leaderboard rank order
primary_sort: score DESC
tiebreak_1: lifetime_survivors_rescued DESC
tiebreak_2: player_name ASC
```

## 5. Edge Cases

- **Server crash during ActivePlay**: Clients detect connection loss, display a "Session lost — reconnecting" screen. If the server recovers within `RECONNECT_TIMEOUT_S`, clients rejoin and the session resumes. Otherwise, the session is abandoned and clients are sent to main menu.
- **Player count drops below MIN_PLAYERS during ActivePlay**: Session does NOT pause or end early. The remaining player(s) continue for the full remaining duration. (Lobby is the only state where player count gates progression.)
- **Timer desync**: If a client's local mirror timer drifts more than 2 seconds from the server's authoritative timer, the client snaps to the server time on the next sync message without interpolation.
- **Countdown interrupted**: If player count drops below `MIN_PLAYERS` during Countdown (player disconnects), the Countdown is aborted and the state returns to Lobby.
- **Simultaneous session end and player join attempt**: Server rejects the join; the joining client receives a "session full / ending" response and is queued for the next session.
- **Results broadcast lost**: Server re-broadcasts the leaderboard every 3 seconds while in Results state, for up to `RESULTS_DISPLAY_S` total duration.

## 6. Dependencies

- **Entity Manager** (`sys-entity-manager`) — receives session-start signal to begin world population; receives session-end signal to despawn all entities
- **Input System** (`sys-input-system`) — gates input on ActivePlay state only
- **Scoring System** (`sys-scoring`) — provides final scores for leaderboard construction
- **Network Layer** (`sys-network`) — broadcasts all state change messages to clients
- **HUD System** (`sys-hud`) — mirrors session state to show/hide timer, lobby roster, results screen
- **Matchmaking** (external service) — feeds players into sessions and is notified when a session opens or closes

## 7. Tuning Knobs

| Parameter | Default | Range | Notes |
|---|---|---|---|
| `MIN_PLAYERS` | 2 | 2–10 | Minimum to start countdown |
| `MAX_PLAYERS` | 50 | 10–50 | Hard cap per session |
| `SESSION_DURATION_S` | 300 (5 min) | 180–600 | Total active play time |
| `COUNTDOWN_DURATION_S` | 10 | 5–30 | Pre-match countdown |
| `LATE_JOIN_CUTOFF_S` | 60 | 30–120 | Seconds before end where joining is blocked |
| `RESULTS_DISPLAY_S` | 15 | 10–30 | Time spent on results screen |
| `RECONNECT_TIMEOUT_S` | 20 | 10–60 | Server crash recovery window |

## 8. Acceptance Criteria

- [ ] Session transitions from Lobby to Countdown automatically when `MIN_PLAYERS` connect (integration test with bot clients)
- [ ] Countdown aborts and returns to Lobby if a player disconnects and player count falls below `MIN_PLAYERS`
- [ ] ActivePlay timer counts down from `SESSION_DURATION_S` to 0 and transitions to Results within 500 ms of reaching 0
- [ ] A player attempting to join after the late-join cutoff receives a rejection response and is not added to the session
- [ ] The final leaderboard is sorted score-descending with correct tiebreaks (unit test with fixture data)
- [ ] All game systems (input, movement, combat) are disabled during Countdown and Results states
- [ ] A session with all players disconnected in ActivePlay moves to Idle without broadcasting Results (integration test)
- [ ] Client timer does not drift more than 2 seconds from server timer over a 5-minute session (measured with log comparison test)
