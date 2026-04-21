# ADR-002: Session Management

## Status

Accepted

## Date

2026-04-20

## Last Verified

2026-04-20

## Decision Makers

Technical Director / Solo Developer

## Summary

Session lifecycle is managed by a server-side `SessionManager` MonoBehaviour implementing a 5-state finite state machine (FSM): Idle → Lobby → Countdown → ActivePlay → Results → Idle. Each session runs in a Unity scene loaded additively over `BootScene`. State is exposed to clients via `NetworkVariable<SessionPhase>` and `NetworkVariable<float>` (time remaining). Players join via NGO connection approval; session auto-starts at 2+ players or after a 30 s lobby timeout.

---

## Engine Compatibility

| Field | Detail |
|---|---|
| **Engine** | Unity 6.3 LTS |
| **Domain** | Session Lifecycle / Scene Management |
| **Knowledge Risk** | LOW — additive scene loading and FSM patterns are stable Unity fundamentals; verify `SceneManager.LoadSceneAsync` behaviour in headless server builds |
| **References Consulted** | Unity Scene Management docs, NGO scene management docs (NetworkSceneManager), Unity 6 headless server guide |
| **Post-Cutoff APIs Used** | `NetworkSceneManager.LoadScene`, `NetworkVariable<T>` with enum backing, `NetworkManager.ConnectionApprovalCallback` |
| **Verification Required** | Confirm `NetworkSceneManager` handles additive loads correctly in Unity 6.3 LTS; verify scene unload timing does not leave orphaned `NetworkObject`s |

---

## ADR Dependencies

| Relationship | ADR | Note |
|---|---|---|
| **Depends On** | ADR-001 (Networking Solution) | `SessionManager` uses NGO `NetworkVariable<T>` and connection approval |
| **Enables** | ADR-004 (Entity Pooling) | Pool pre-warm is triggered by `SessionManager` on `Countdown → ActivePlay` transition |
| **Blocks** | All gameplay feature implementation | No game systems can be loaded until session FSM is in `ActivePlay` |
| **Ordering Note** | Implement after ADR-001 transport layer is validated; ADR-004 pool pre-warm hooks into `OnActivePlayEnter` |

---

## Context

### Problem Statement

A real-time .io game with 10–50 players requires a well-defined session lifecycle: players must be able to join a lobby, the session must start cleanly, run for a fixed duration, show results, and reset — all without requiring server restarts. Disconnect events mid-session must scatter the player's haul at their last position rather than silently removing it.

### Current State

No session management exists. The project has no lobby, no scene loading pipeline, and no session timer.

### Constraints

- Server must handle multiple consecutive sessions without restarting the Unity process.
- Session duration is 3–10 minutes (configurable tuning knob).
- Late joiners are permitted up to 60 s before session end.
- Disconnect mid-session must scatter the disconnecting player's haul.
- All clients must display a synchronised countdown and game timer (HUD requirement).
- No persistent cross-session player data in MVP.

### Requirements

- 5-state FSM with clean transitions and no invalid state re-entry.
- Additive scene load for `GameplayScene`; unload on session end to free all networked entities.
- Server owns all FSM transitions; clients observe via replicated `NetworkVariable<T>`.
- Late-join window: allowed until `TimeRemaining < 60 s`.
- Auto-start: session starts when `playerCount >= 2` OR `lobbyWaitTime >= 30 s`.
- Disconnect handler: scatter haul items at last authoritative position, then despawn player entity.
- Results phase: 10 s display before returning to Idle.

---

## Decision

Implement a server-side `SessionManager` MonoBehaviour that owns a `SessionPhase` FSM and exposes session state to clients via two `NetworkVariable<T>` fields. Each session uses Unity's `NetworkSceneManager.LoadScene` in additive mode to load `GameplayScene` on session start and unload it on session end.

### FSM State Diagram

```
                  ┌─────────────────────────────────────────────┐
                  │                                             │
                  ▼                                             │
           ┌──────────┐                                         │
           │   IDLE   │ ◄── Server starts here on boot          │
           └────┬─────┘                                         │
                │  Player connects (NGO connection approval)     │
                ▼                                               │
           ┌──────────┐  playerCount >= 2 OR lobbyWait >= 30s  │
           │  LOBBY   │ ─────────────────────────────────────►  │
           └────┬─────┘                                  ┌──────┴──────┐
                │                                        │  COUNTDOWN  │
                │                                        │    (5 s)    │
                │                                        └──────┬──────┘
                │                                               │  Timer expires
                │                                               ▼
                │                                       ┌───────────────┐
                │                                       │  ACTIVE PLAY  │
                │                                       │  (3–10 min)   │
                │                                       └───────┬───────┘
                │                                               │  Session timer expires
                │                                               ▼
                │                                       ┌───────────────┐
                └───────────────────────────────────────│    RESULTS    │
                                                        │    (10 s)     │
                                                        └───────────────┘
```

### Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     SERVER (Headless)                           │
│                                                                 │
│  BootScene (persistent)                                         │
│  └── NetworkManager (NGO)                                       │
│  └── SessionManager : NetworkBehaviour                          │
│        │  NetworkVariable<SessionPhase> Phase                   │
│        │  NetworkVariable<float> TimeRemaining                  │
│        │                                                        │
│        ├── OnIdle():         await player connections           │
│        ├── OnLobbyEnter():   start 30s timeout, check count     │
│        ├── OnCountdown():    5s timer, broadcast ready signal   │
│        ├── OnActivePlay():   load GameplayScene additively      │
│        │       └── EntityPool.PreWarm() (ADR-004)               │
│        ├── OnResults():      freeze input, show leaderboard     │
│        └── OnSessionEnd():   unload GameplayScene, → Idle       │
│                                                                 │
│  GameplayScene (additive, loaded per session)                   │
│  └── All NetworkObjects: boats, survivors, hazards, ports       │
└──────────────┬──────────────────────────────────────────────────┘
               │  NetworkVariable<SessionPhase> (replicated)
               │  NetworkVariable<float> TimeRemaining (replicated)
┌──────────────▼──────────────────────────────────────────────────┐
│                     CLIENT                                      │
│                                                                 │
│  SessionObserver : NetworkBehaviour                             │
│  └── Observes Phase + TimeRemaining                             │
│  └── Drives HUD state machine (LobbyHUD, GameHUD, ResultsHUD)  │
│  └── Drives audio/music transitions                             │
└─────────────────────────────────────────────────────────────────┘
```

### Key Interfaces

```csharp
public enum SessionPhase : byte
{
    Idle        = 0,
    Lobby       = 1,
    Countdown   = 2,
    ActivePlay  = 3,
    Results     = 4
}

public class SessionManager : NetworkBehaviour
{
    // --- Replicated state (read by all clients) ---
    public NetworkVariable<SessionPhase> Phase         { get; }
    public NetworkVariable<float>        TimeRemaining  { get; }
    public NetworkVariable<int>          PlayerCount    { get; }

    // --- Server-only FSM transitions ---
    [Server] private void TransitionTo(SessionPhase next) { }
    [Server] private IEnumerator CountdownCoroutine()     { }
    [Server] private IEnumerator ActivePlayCoroutine()    { }
    [Server] private IEnumerator ResultsCoroutine()       { }

    // --- Connection lifecycle hooks ---
    [Server] public void OnPlayerConnected(ulong clientId)     { }
    [Server] public void OnPlayerDisconnected(ulong clientId)  { }

    // --- Scene management ---
    [Server] private void LoadGameplayScene()   { /* NetworkSceneManager.LoadScene additive */ }
    [Server] private void UnloadGameplayScene() { /* NetworkSceneManager.UnloadScene */       }
}

public class DisconnectHandler : MonoBehaviour
{
    // Called by SessionManager.OnPlayerDisconnected
    [Server]
    public void ScatterPlayerHaul(ulong clientId, Vector2 lastPosition)
    {
        // Spawn haul items at lastPosition using EntityPool (ADR-004)
        // Despawn player's NetworkObject
    }
}
```

### Implementation Guidelines

1. **FSM guard**: `TransitionTo(next)` must validate that `next` is a legal successor of `Phase.Value`. Illegal transitions log a server error and are silently dropped — never assert or throw, as this would crash the headless server.
2. **Auto-start logic**: In `OnLobbyEnter`, start a coroutine that triggers `TransitionTo(Countdown)` when either `PlayerCount.Value >= 2` or `lobbyElapsed >= 30f`. Use `NetworkManager.ConnectedClientsList.Count` as the authoritative source.
3. **Late-join gate**: In `NetworkManager.ConnectionApprovalCallback`, reject connections when `Phase.Value == SessionPhase.ActivePlay && TimeRemaining.Value < 60f` or `Phase.Value == SessionPhase.Results`.
4. **Disconnect scatter**: Register `NetworkManager.OnClientDisconnectCallback` in `OnNetworkSpawn`. On disconnect, read the player entity's last `AuthoritativePosition` before despawning, then invoke `DisconnectHandler.ScatterPlayerHaul`.
5. **Scene lifecycle**: Load `GameplayScene` in `OnActivePlayEnter` using `NetworkSceneManager.LoadScene("GameplayScene", LoadSceneMode.Additive)`. All `NetworkObject`s in the scene are automatically registered with NGO. On unload, NGO despawns all scene-owned `NetworkObject`s before the scene is removed.
6. **Timer replication**: Update `TimeRemaining.Value` every server tick (20 Hz). Clients use this value for HUD display; no client-local countdown timer is needed.
7. **Results freeze**: On `TransitionTo(Results)`, set a server-side flag `inputFrozen = true`. All `[ServerRpc]` handlers check this flag and early-return, preventing score changes during the results phase.
8. **Idle cleanup**: After scene unload, reset all server-side score accumulators and clear the disconnect tracker. The `NetworkManager` retains connected clients across sessions (they stay in the lobby).

---

## Alternatives Considered

### Alternative 1: Per-Session Server Process Restart

**Description**: Each session runs in a fresh Unity headless process. On session end, the process exits; an orchestrator (shell script or Kubernetes job) launches a new process for the next session.

**Pros**:
- Guaranteed clean state — no risk of state bleed between sessions.
- Crash isolation: a session crash does not affect other sessions.
- Simple implementation: no FSM needed; session end = process exit.

**Cons**:
- Cold-start latency: Unity headless process startup takes 2–5 s, adding dead time between sessions.
- Players must reconnect after each session — no persistent lobby.
- Orchestration infrastructure (process supervisor, health checks) adds operational complexity for a solo developer.
- Higher memory churn from repeated process allocation/deallocation.

**Rejection Reason**: Cold-start latency and forced reconnection break the .io game loop where players expect to roll immediately into the next session. The FSM approach keeps players connected and transitions cleanly.

---

### Alternative 2: Single Long-Running Scene (No Additive Load)

**Description**: The game world exists as a single persistent scene. Sessions are defined by a timer and score reset, not by scene transitions. Entities are manually reset at session boundaries.

**Pros**:
- No scene load/unload overhead.
- Simpler implementation — no `NetworkSceneManager` complexity.
- Entities can be pooled across sessions without re-spawning.

**Cons**:
- State reset at session boundary is error-prone: any entity, variable, or subscriber that is not explicitly reset causes state bleed.
- NGO `NetworkObject`s accumulate between sessions unless explicitly despawned; memory grows over time.
- Additive scene unload is the cleanest way to guarantee NGO cleanup — rejecting it means manual tracking of every spawned object.
- Harder to audit: "what state persists between sessions?" becomes a manual checklist rather than a structural guarantee.

**Rejection Reason**: Additive scene loading provides a structural guarantee of state isolation between sessions. The overhead (100–300 ms load time) is acceptable given the 10 s Results phase buffer.

---

## Consequences

### Positive

- Scene-based session isolation: all `NetworkObject`s are guaranteed cleaned up on scene unload by NGO.
- `NetworkVariable<SessionPhase>` gives all clients a single authoritative source of truth for UI state machines.
- FSM guards prevent impossible transitions; lobby/countdown phase absorbs matchmaking variance.
- Late-join gate and disconnect scatter are handled at the `SessionManager` level, keeping game systems clean.

### Negative

- Additive scene load adds ~100–300 ms latency at the Countdown → ActivePlay transition; mitigate with a 5 s countdown buffer.
- FSM implementation requires careful guard logic to avoid transition loops in edge cases (e.g., all players disconnect during Countdown).
- `NetworkSceneManager` in additive mode requires all `NetworkObject`s to be scene-owned or explicitly spawned in the correct scene context.

### Neutral

- The `Results` phase (10 s) is hardcoded for MVP; it should be a `SessionConfig` tuning knob before Beta.
- Players remain connected (NGO connection persists) across sessions; client code must handle the `Idle` and `Lobby` phases gracefully.

---

## Risks

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Orphaned `NetworkObject`s after scene unload | MEDIUM | HIGH | Integration test: spawn 512 entities, run session end, assert `NetworkManager.SpawnManager.SpawnedObjects.Count == 0` |
| All players disconnect during Countdown | LOW | MEDIUM | Add guard: if `PlayerCount == 0` in any non-Idle state, transition to Idle immediately |
| Scene load stall (> 500 ms) on low-memory server | LOW | MEDIUM | Pre-load `GameplayScene` assets in `BootScene`; use Addressables async loading with a timeout guard |
| `TimeRemaining` drift between server and client HUD | LOW | LOW | Clients display `TimeRemaining.Value` directly from `NetworkVariable` — no client-local timer that can drift |
| Late-join gate race condition (player connects at exactly 60 s threshold) | LOW | LOW | Use `<=` comparison with 1-tick buffer: reject when `TimeRemaining.Value <= 61f` |

---

## Performance Implications

| Metric | Target | Notes |
|---|---|---|
| Scene load time (Countdown → ActivePlay) | < 300 ms | Mitigated by 5 s countdown buffer; pre-warm Addressable bundles |
| Scene unload time (Results → Idle) | < 500 ms | NGO despawns all objects before unload; target <200 ms with entity cap of 512 (ADR-004) |
| `NetworkVariable` replication overhead | Negligible | 2 variables × all clients × 20 Hz ≈ <1 KB/s added to baseline |
| FSM tick cost | Negligible | State machine runs in server `Update`; O(1) per tick |
| Disconnect handler scatter cost | < 5 ms | Scatter spawns ≤ 20 haul items; uses entity pool (ADR-004), no allocation |

---

## Migration Plan

1. **Sprint 1**: Implement `SessionPhase` enum and `SessionManager` skeleton with `NetworkVariable<T>` fields. Validate phase replication on a single client.
2. **Sprint 2**: Implement `NetworkSceneManager.LoadScene` additive flow. Test scene load/unload cycle 10× in headless mode; verify no orphaned objects.
3. **Sprint 3**: Implement auto-start logic, late-join gate in connection approval, and disconnect scatter via `DisconnectHandler`.
4. **Sprint 4**: Wire `SessionObserver` on clients to drive `LobbyHUD`, `GameHUD`, and `ResultsHUD` state machines.
5. **Sprint 5**: End-to-end session test: 2 players connect, lobby times out, session runs to completion, results display, session resets, players can start a new session without reconnecting.

---

## Validation Criteria

- [ ] `SessionManager` FSM transitions through all 5 states in order without errors in a headless Unity build.
- [ ] `GameplayScene` loads additively within 300 ms on a 2-core server VM with no pre-warmed assets.
- [ ] All `NetworkObject`s are despawned after scene unload (`SpawnManager.SpawnedObjects.Count == 0`).
- [ ] `NetworkVariable<SessionPhase>` updates are received by all clients within 2 ticks of server transition.
- [ ] Auto-start triggers correctly at `playerCount >= 2` and at `lobbyWait >= 30s` independently.
- [ ] Late-join is rejected when `TimeRemaining < 60 s` in `ActivePlay`.
- [ ] Disconnect during `ActivePlay` scatters haul items at last authoritative position and despawns player entity.
- [ ] All players disconnect during `Countdown` → server transitions to `Idle` without error.
- [ ] Five consecutive sessions complete without server restart; no memory growth between sessions.
- [ ] `TimeRemaining` displayed on client HUD matches server value within ±100 ms.

---

## GDD Requirements Addressed

| Technical Requirement | Description | Status |
|---|---|---|
| TR-SESSION-001 | Session lifecycle FSM with 5 phases | Addressed — `SessionManager` owns all transitions |
| TR-SESSION-002 | Synchronised session timer on all clients | Addressed — `NetworkVariable<float> TimeRemaining` replicated at 20 Hz |
| TR-DEATH-001 | Disconnect scatter: haul dropped at last position | Addressed — `DisconnectHandler.ScatterPlayerHaul` called on `OnClientDisconnectCallback` |
