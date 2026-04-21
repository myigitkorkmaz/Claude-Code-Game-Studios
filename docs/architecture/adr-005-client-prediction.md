# ADR-005: Client-Side Movement Prediction

## Status

Accepted

## Date

2026-04-20

## Last Verified

2026-04-20

## Decision Makers

Technical Director / Solo Developer

## Summary

Local player boat uses immediate client-side movement prediction. Input is applied locally each frame; the authoritative server position is broadcast at 20 Hz. Reconciliation uses lerp-based correction (not snap) when server position diverges >0.5 m. Remote players are interpolated over a 100 ms buffer.

---

## Engine Compatibility

| Field | Value |
|---|---|
| **Engine** | Unity 6.3 LTS |
| **Domain** | Netcode for GameObjects (NGO), Physics2D, Input System |
| **Knowledge Risk** | MEDIUM — NGO 2.x ClientRpc attribute syntax and NetworkTransform interpolation settings may differ from training data |
| **References Consulted** | NGO 2.x docs: ClientRpc / ServerRpc usage; Unity Physics2D: Rigidbody2D.MovePosition; Unity Input System 1.x |
| **Post-Cutoff APIs Used** | NGO `[ClientRpc]` on `NetworkBehaviour` methods (verify method naming convention in NGO 2.x) |
| **Verification Required** | Confirm `[ClientRpc]` attribute still valid in NGO 2.x (not renamed to `[Rpc(SendTo.All)]` or similar); verify `NetworkTransform` interpolation tick rate config |

---

## ADR Dependencies

| Relationship | ADR |
|---|---|
| **Depends On** | ADR-006 (Input Abstraction) — `InputState` struct is the input source for local prediction |
| **Enables** | ADR-007 (Stat Modifiers) — Speed/Maneuverability stats feed into the predicted movement delta |
| **Blocks** | None |
| **Ordering Note** | ADR-006 must be implemented before this ADR's `BoatMovement` system is built |

---

## Context

### Problem Statement

In a real-time .io game with 10–50 simultaneous players on mobile and web, network round-trip times of 50–200 ms make waiting for server confirmation before moving the local player boat feel unacceptably sluggish. The game must feel immediately responsive to touch input while maintaining server authority for fairness and anti-cheat.

### Current State

No movement system exists yet. This ADR establishes the foundational pattern before implementation begins.

### Constraints

- Server-authoritative: clients never own canonical positions
- Unity 6.3 LTS + Netcode for GameObjects (NGO)
- 20 Hz server tick rate (budget constraint for mobile server hosting)
- Sessions are 3–10 minutes casual play — no competitive ranked mode requiring perfect determinism
- Mobile-first: client device CPU budget is limited; no rollback/replay system

### Requirements

- TR-MOVE-003: Local boat movement must feel instantaneous (no input lag)
- TR-SYNC-002: All player positions must converge to server authority within 0.5 s of divergence
- Remote boat positions must not visually stutter or pop
- Score and health must not be client-predicted (latency acceptable on these values)

---

## Decision

### Description

Local boat movement prediction runs entirely on the client: every `FixedUpdate` the `BoatMovement` system reads the current `InputState` (from ADR-006), applies velocity to the local `Rigidbody2D`, and renders the result immediately. Simultaneously, the server runs the same physics step authoritatively and broadcasts the canonical position to all clients via `[ClientRpc]` at 20 Hz.

On receipt of a server position update, the `PredictionReconciler` component compares the server position to the local predicted position. If the delta exceeds 0.5 m, a lerp correction is initiated: the boat moves toward the server position at 5× its normal movement speed over the next 10 `FixedUpdate` frames, preventing any visible snap or pop. Deltas under 0.5 m are silently discarded (tolerated prediction error).

Remote players' boats are never predicted. Their positions are stored in a ring buffer covering the last 200 ms of received server updates. The renderer samples the buffer at `now - 100 ms`, ensuring smooth interpolation even with jitter in server packet delivery.

Score and health are intentionally excluded from client prediction. They update with server-tick latency, which is imperceptible for values that change at human timescales (rescue pickup, damage events).

### Architecture

```
CLIENT (Local Player)
┌─────────────────────────────────────────────────────────┐
│  InputSystem (ADR-006)                                  │
│    └─► InputState { direction, magnitude, isTouching }  │
│          │                                              │
│          ▼                                              │
│  BoatMovement (FixedUpdate)                             │
│    ├─► Apply velocity to Rigidbody2D  ◄── immediate     │
│    └─► Send [ServerRpc] MoveInputServerRpc(input)       │
│                                                         │
│  PredictionReconciler                                   │
│    ├─► Receive [ClientRpc] ServerPositionUpdate(pos)    │
│    ├─► if |clientPos - serverPos| > 0.5m               │
│    │     └─► StartLerpCorrection(serverPos, 10 frames)  │
│    └─► else discard (tolerated error)                   │
└─────────────────────────────────────────────────────────┘

SERVER
┌─────────────────────────────────────────────────────────┐
│  NetworkManager (20 Hz tick)                            │
│    ├─► Receive MoveInputServerRpc(input) from clients   │
│    ├─► Apply input to server-side Rigidbody2D           │
│    ├─► Validate position (anti-cheat bounds check)      │
│    └─► Broadcast [ClientRpc] ServerPositionUpdate(pos)  │
└─────────────────────────────────────────────────────────┘

CLIENT (Remote Players)
┌─────────────────────────────────────────────────────────┐
│  RemoteBoatInterpolator                                 │
│    ├─► Ring buffer: last 200ms of received positions    │
│    ├─► Sample at: now - 100ms                           │
│    └─► Render interpolated position (no prediction)     │
└─────────────────────────────────────────────────────────┘
```

### Key Interfaces

```csharp
// InputState (defined in ADR-006)
public readonly struct InputState
{
    public readonly Vector2 Direction;  // normalized
    public readonly float Magnitude;    // 0..1
    public readonly bool IsTouching;
}

// BoatMovement — reads input, applies local prediction, sends to server
public class BoatMovement : NetworkBehaviour
{
    [SerializeField] private PlayerStatBlock _stats; // ADR-007

    private void FixedUpdate()
    {
        InputState input = InputSystem.Current.State;
        if (!input.IsTouching) return;

        Vector2 velocity = input.Direction * input.Magnitude
                         * _stats.EffectiveSpeed;
        _rb.MovePosition(_rb.position + velocity * Time.fixedDeltaTime);
        MoveInputServerRpc(input.Direction, input.Magnitude);
    }

    [ServerRpc]
    private void MoveInputServerRpc(Vector2 direction, float magnitude) { }
}

// PredictionReconciler — handles server correction
public class PredictionReconciler : NetworkBehaviour
{
    private const float CorrectionThreshold = 0.5f; // metres
    private const int CorrectionFrames = 10;
    private const float CorrectionSpeedMultiplier = 5f;

    [ClientRpc]
    public void ServerPositionUpdateClientRpc(Vector2 serverPos)
    {
        float delta = Vector2.Distance(_rb.position, serverPos);
        if (delta > CorrectionThreshold)
            StartCoroutine(LerpCorrection(serverPos));
    }

    private IEnumerator LerpCorrection(Vector2 target)
    {
        for (int i = 0; i < CorrectionFrames; i++)
        {
            _rb.MovePosition(Vector2.Lerp(
                _rb.position, target,
                (CorrectionSpeedMultiplier / CorrectionFrames)));
            yield return new WaitForFixedUpdate();
        }
    }
}

// RemoteBoatInterpolator — 100ms buffer for remote players
public class RemoteBoatInterpolator : NetworkBehaviour
{
    private readonly RingBuffer<(double timestamp, Vector2 position)> _buffer
        = new RingBuffer<(double, Vector2)>(64);
    private const double BufferDelaySeconds = 0.1;

    [ClientRpc]
    public void ReceivePositionClientRpc(Vector2 pos)
        => _buffer.Add((NetworkManager.ServerTime.Time, pos));

    private void Update()
    {
        double renderTime = NetworkManager.ServerTime.Time - BufferDelaySeconds;
        // Interpolate between two buffer samples bracketing renderTime
        RenderAtTime(renderTime);
    }
}
```

### Implementation Guidelines

1. Keep `BoatMovement` and `PredictionReconciler` on the same GameObject; `RemoteBoatInterpolator` is a separate prefab variant for remote players.
2. The server's Rigidbody2D should be set to `Kinematic` to avoid physics solver divergence — use `MovePosition` for authoritative movement.
3. Clamp the correction lerp: if after 10 frames the delta is still >0.5 m (e.g. due to teleport or severe lag), snap to server position rather than continuing the lerp indefinitely.
4. Do not send `[ServerRpc]` every `FixedUpdate` if input hasn't changed — add a dirty-flag check to reduce bandwidth.
5. Server must ignore `MoveInputServerRpc` calls from players who are dead or docked (state validated server-side).

---

## Alternatives Considered

### Alternative A: Full Server Authority (No Prediction)

Client sends input; waits for server to return new position before rendering.

**Pros**: Perfectly fair, zero client-side complexity, trivial anti-cheat.

**Cons**: At 50 ms RTT and 20 Hz ticks, the local boat lags 100–150 ms behind input. On mobile touch, this is immediately noticeable and frustrating. Unacceptable for core feel.

**Rejection reason**: Input responsiveness is a hard requirement (TR-MOVE-003). Server-only movement fails this on any realistic network.

### Alternative B: Full Client Authority with Server Validation

Client owns its own position; server validates and corrects only on anti-cheat triggers.

**Pros**: Maximum responsiveness, no reconciliation complexity.

**Cons**: Trivially exploited — clients could send any position. In a competitive scoring game where position determines rescue attribution, this is a critical vulnerability. Also violates the project's server-authoritative architecture contract.

**Rejection reason**: Security requirement. All game state must be server-owned.

### Alternative C: Deterministic Lockstep with Rollback

Client simulates ahead, stores input history, rolls back and replays on divergence.

**Pros**: Theoretically perfect synchronization, no visible correction.

**Cons**: Requires identical physics simulation on client and server (hard with Unity's non-deterministic PhysX/Jolt). High implementation complexity. Overkill for a 3–10 min casual .io game where occasional 0.5 m lerp correction is imperceptible.

**Rejection reason**: Complexity vs. benefit ratio. Lerp correction is sufficient for this genre and session length.

---

## Consequences

### Positive

- Local boat feels completely responsive — no perceived input lag
- Server authority preserved for all canonical state (score, health, rescues)
- Remote boats render smoothly without stutter
- No rollback complexity — simpler codebase

### Negative

- Client position can briefly diverge from server (up to 0.5 m tolerated)
- Lerp correction is visible at >0.5 m divergence (rare on good connections, possible on mobile networks)
- Two physics simulations run in parallel (client + server) — requires keeping them in sync conceptually

### Neutral

- Score/health latency of up to 50 ms is accepted by design
- 20 Hz broadcast means position updates arrive every 50 ms — tolerable ring buffer granularity

---

## Risks

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| NGO `[ClientRpc]` API changed in 2.x | MEDIUM | HIGH | Verify against NGO 2.x docs before implementation; may need `[Rpc(SendTo.All)]` syntax |
| Rigidbody2D physics divergence client/server | MEDIUM | MEDIUM | Use `MovePosition` (kinematic) on both; avoid forces/impulses which accumulate differently |
| 20 Hz insufficient for fast boats at high upgrade levels | LOW | MEDIUM | Monitor at max speed; increase to 30 Hz if reconciliation corrections become frequent |
| Mobile packet loss causes stale ring buffer | MEDIUM | LOW | Add a fallback: if buffer has no entry within 300 ms, snap to last known + show "lag" indicator |
| Lerp correction creating exploit (rubber-banding to favorable position) | LOW | HIGH | Server validates all rescue requests by server-known position (ADR-008); lerp is cosmetic only |

---

## Performance Implications

| Metric | Value | Notes |
|---|---|---|
| Server RPCs per player per second | ~20 | One `MoveInputServerRpc` per FixedUpdate (50 Hz), reduced with dirty flag to ~20 |
| Client RPCs from server per player | 20 Hz broadcast | Shared broadcast via `ClientRpc`, not per-player unicast |
| Ring buffer memory per remote player | ~3.2 KB | 64 entries × (8 bytes timestamp + 8 bytes Vector2) |
| Lerp correction CPU | Negligible | One coroutine, 10 frames, simple Vector2 lerp |
| FixedUpdate frequency | 50 Hz | Standard Unity default; keep in sync with server tick if possible |

---

## Migration Plan

This is a greenfield system. No migration required. Implementation order:

1. Implement ADR-006 (Input Abstraction) — provides `InputState`
2. Stub `BoatMovement` with local-only movement (no networking)
3. Integrate NGO — add `[ServerRpc]` send and server-side physics
4. Add `PredictionReconciler` with `[ClientRpc]` receive and lerp correction
5. Implement `RemoteBoatInterpolator` with ring buffer
6. Test at simulated 100 ms, 200 ms, 400 ms RTT; verify correction invisibility

---

## Validation Criteria

- [ ] Local boat moves with zero perceptible input lag on device (tap to move < 16 ms visual response)
- [ ] At 100 ms simulated RTT, lerp corrections are not visible to a naive observer
- [ ] At 300 ms simulated RTT, corrections complete within 10 frames without snap
- [ ] Remote boats render without stutter at 20 Hz server updates with 50 ms jitter
- [ ] Score and health values never update optimistically (always wait for server confirmation)
- [ ] `[ClientRpc]` / `[ServerRpc]` attributes compile and function correctly in NGO 2.x
- [ ] No `Input.*` legacy calls anywhere in movement-related files

---

## GDD Requirements Addressed

| Requirement ID | Description | How ADR-005 Addresses It |
|---|---|---|
| TR-MOVE-003 | Local boat movement must feel instantaneous | Immediate client-side Rigidbody2D update before server round-trip |
| TR-SYNC-002 | Positions converge to server authority | Lerp correction triggers at >0.5 m divergence, completes in 10 frames |
