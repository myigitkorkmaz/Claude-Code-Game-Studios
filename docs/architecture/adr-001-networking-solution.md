# ADR-001: Networking Solution

## Status

Accepted

## Date

2026-04-20

## Last Verified

2026-04-20

## Decision Makers

Technical Director / Solo Developer

## Summary

Use Unity Netcode for GameObjects (NGO) with a Unity headless server build for MVP. Transport layer: Unity Transport (UTP) with WebSocket relay for web clients and UDP for mobile clients. The server is a Unity headless build from the same codebase, gated with `#if UNITY_SERVER` preprocessor guards.

---

## Engine Compatibility

| Field | Detail |
|---|---|
| **Engine** | Unity 6.3 LTS |
| **Domain** | Networking / Multiplayer |
| **Knowledge Risk** | MEDIUM — NGO has evolved significantly since training cutoff; verify API surface against Unity 6.x docs |
| **References Consulted** | Unity Netcode for GameObjects docs, Unity Transport Package docs, Unity 6 migration guide |
| **Post-Cutoff APIs Used** | `NetworkManager`, `NetworkVariable<T>`, `[ServerRpc]`, `[ClientRpc]`, `UnityTransport` (WebSocket mode) |
| **Verification Required** | Confirm WebSocket transport configuration for WebGL builds in Unity 6.3 LTS; benchmark NGO with 50 concurrent `NetworkObject`s |

---

## ADR Dependencies

| Relationship | ADR | Note |
|---|---|---|
| **Depends On** | — | Foundational ADR; no prerequisites |
| **Enables** | ADR-002 (Session Management) | Session FSM relies on NGO `NetworkVariable<SessionState>` |
| **Enables** | ADR-004 (Entity Pooling) | Pooling strategy wraps NGO spawn/despawn lifecycle |
| **Blocks** | All feature implementation | No gameplay systems can be built until the transport layer is settled |
| **Ordering Note** | Must be implemented and benchmarked before ADR-002 and ADR-004 are finalised |

---

## Context

### Problem Statement

Lifeguard.io requires server-authoritative multiplayer supporting 10–50 simultaneous players across mobile (iOS/Android) and web (WebGL) clients. The game must synchronise boat positions, survivor states, and scores at 20 Hz with client-side prediction for local player movement. Rescue attribution (which player deposited which survivor) must be authoritative and cheat-resistant.

### Current State

No networking layer exists. The project is at MVP stage with no prior multiplayer infrastructure.

### Constraints

- Mobile and web must share the same lobby and session — a single transport solution must handle both.
- WebGL cannot use raw UDP; it requires WebSocket.
- Server must be authoritative for all state mutations to prevent score manipulation.
- MVP budget and timeline favour an integrated Unity solution over a custom server.
- No persistent cross-session data in MVP scope — session state is ephemeral.

### Requirements

- Server tick rate: 20 Hz (50 ms tick interval).
- Client interpolation buffer: 100 ms (2 ticks).
- Support 10–50 concurrent players per session.
- Client→server: `[ServerRpc]` for input and intent.
- Server→client: `[ClientRpc]` and `NetworkVariable<T>` for state replication.
- Client prediction for local player boat movement (TR-MOVE-003).
- Authoritative rescue attribution (TR-ATTR-001).
- WebSocket transport for WebGL clients; UDP for mobile clients.

---

## Decision

Use **Unity Netcode for GameObjects (NGO)** as the multiplayer framework, **Unity Transport Package (UTP)** as the transport layer, and a **Unity headless server build** compiled from the same game codebase using `#if UNITY_SERVER` preprocessor guards.

WebGL clients connect via WebSocket (UTP WebSocket mode). Mobile clients connect via UDP (UTP default). The relay or matchmaking service determines connection endpoint; the server listens on both protocols simultaneously using UTP's unified interface.

### Architecture

```
┌──────────────────────────────────────────────────────────┐
│                     CLIENT (Mobile / WebGL)              │
│                                                          │
│  InputSystem ──► PlayerInputHandler                      │
│                        │                                 │
│                        ▼ [ServerRpc]                     │
│  PredictionSystem ◄── NGO NetworkBehaviour               │
│  (local extrapolation)        │                          │
│                               │ NetworkVariable<T>       │
│  InterpolationBuffer ◄────────┘  (20 Hz snapshots)       │
│        │                                                  │
│        ▼                                                  │
│  PresentationLayer (Rendering, HUD, Audio)               │
│                                                          │
│  Transport: UTP (WebSocket for WebGL / UDP for mobile)   │
└────────────────────────┬─────────────────────────────────┘
                         │  UDP / WebSocket (UTP)
┌────────────────────────▼─────────────────────────────────┐
│               SERVER (Unity Headless Build)               │
│                                                          │
│  NetworkManager (NGO host)                               │
│       │                                                  │
│       ├── SessionManager (FSM — ADR-002)                 │
│       ├── BoatSimulation (authoritative movement)        │
│       ├── SurvivorSystem (spawn, rescue, attribution)    │
│       ├── ScoreSystem (deposit scoring, TR-SCORE-001)    │
│       ├── HealthSystem (TR-HEALTH-001)                   │
│       └── EntityPool (NGO spawn/despawn — ADR-004)       │
│                                                          │
│  Transport: UTP (listens on UDP + WebSocket)             │
└──────────────────────────────────────────────────────────┘
```

### Key Interfaces

```csharp
// Server-side movement authority
public class BoatNetworkBehaviour : NetworkBehaviour
{
    // Replicated to all clients at 20 Hz
    public NetworkVariable<Vector2> AuthoritativePosition { get; }
    public NetworkVariable<float>   AuthoritativeRotation { get; }

    // Client sends desired input; server validates and applies
    [ServerRpc(RequireOwnership = true)]
    public void SubmitInputServerRpc(BoatInputPayload input, ServerRpcParams rpcParams = default) { }

    // Server broadcasts correction when client prediction diverges beyond threshold
    [ClientRpc]
    public void CorrectPredictionClientRpc(Vector2 correctedPosition, float correctedRotation) { }
}

// Rescue attribution — server-authoritative
public class SurvivorNetworkBehaviour : NetworkBehaviour
{
    public NetworkVariable<ulong> RescuingClientId { get; }   // 0 = unrescued
    public NetworkVariable<ulong> DepositedByClientId { get; }

    [ServerRpc(RequireOwnership = false)]
    public void RequestRescueServerRpc(ulong boatNetworkObjectId, ServerRpcParams rpcParams = default) { }

    [ServerRpc(RequireOwnership = false)]
    public void DepositAtPortServerRpc(ulong portNetworkObjectId, ServerRpcParams rpcParams = default) { }
}

// Session state observable by all clients
public class SessionNetworkState : NetworkBehaviour
{
    public NetworkVariable<SessionPhase> Phase       { get; }
    public NetworkVariable<float>        TimeRemaining { get; }
}
```

### Implementation Guidelines

1. **Server tick loop**: Configure `NetworkManager.NetworkTickSystem` to 20 Hz. All physics simulation on server runs in `FixedUpdate` at the same rate.
2. **Client prediction**: On `[ServerRpc]` receipt, server re-simulates from the acknowledged client tick. If the predicted position diverges from the authoritative position by more than 0.5 m, issue a `CorrectPredictionClientRpc`.
3. **Interpolation**: Clients buffer 100 ms of position snapshots (2 ticks). Render at `renderTime = serverTime - 100ms` using linear interpolation between buffered snapshots.
4. **WebSocket transport**: Set `UnityTransport.SetConnectionData()` with the WebSocket endpoint. In the WebGL build, UTP automatically negotiates WebSocket. Mobile builds use the same API but negotiate UDP.
5. **`#if UNITY_SERVER` guards**: Server-only systems (e.g., `SurvivorSpawnSystem`, authoritative AI, scoring) are wrapped in `#if UNITY_SERVER` to strip them from client builds.
6. **NetworkVariable change callbacks**: Register `OnValueChanged` callbacks on `NetworkVariable<T>` fields in `OnNetworkSpawn`, not in `Awake`/`Start`, to avoid pre-spawn race conditions.
7. **Ownership model**: The server owns all `NetworkObject`s. Players do not own their boat objects; they submit input via `[ServerRpc(RequireOwnership = false)]`.
8. **Connection approval**: Implement `NetworkManager.ConnectionApprovalCallback` to cap sessions at configured player limit and reject late-joiners after 60 s remaining.

---

## Alternatives Considered

### Alternative 1: Photon Fusion

**Description**: Managed relay-hosted netcode with automatic scaling, rollback prediction, and a hosted matchmaking service.

**Pros**:
- Managed infrastructure: no server ops burden.
- Proven at scale (100+ concurrent players per room validated).
- Built-in rollback netcode for client prediction.
- WebGL support without extra configuration.

**Cons**:
- Cost scales with CCU — at 50 players × high session frequency, ongoing cost is material for a solo developer.
- Less control over server-side simulation logic.
- Introduces a third-party dependency that constrains Unity version upgrades.
- Attribution logic (TR-ATTR-001) must still be custom-built; Fusion provides the transport but not domain rules.

**Rejection Reason**: Managed cost at scale and reduced server control outweigh the operational convenience for MVP. NGO with a self-hosted headless build avoids per-session fees at prototype/launch scale.

---

### Alternative 2: Custom WebSocket Server (Node.js / Go)

**Description**: Build a bespoke authoritative game server in Node.js or Go, communicating with Unity clients via raw WebSocket with a custom binary protocol.

**Pros**:
- Full control over every byte of the protocol.
- Language-idiomatic server code (no Unity runtime overhead on server).
- No Unity licensing concerns for server builds.
- Naturally supports WebGL and mobile with the same WebSocket endpoint.

**Cons**:
- Requires building the entire netcode layer from scratch: interpolation, snapshot delta-compression, client prediction reconciliation, interest management.
- Two codebases (C# client + Node.js/Go server) diverge over time; game logic must be duplicated or shared via a separate library.
- Testing surface is doubled; bugs at the serialisation boundary are subtle.
- Estimated additional development cost: 3–4 weeks of foundational work before any gameplay can be implemented.

**Rejection Reason**: Foundational cost is prohibitive for an MVP solo project. The shared-codebase approach of NGO headless reduces duplication and keeps the entire simulation in one language (C#).

---

### Alternative 3: Mirror Networking

**Description**: Open-source Unity netcode framework, a community-maintained successor to UNet, with broad transport support.

**Pros**:
- Open-source with active community.
- Supports many transports (WebSocket, KCP, Steam).
- Mature API similar to the deprecated UNet, lowering learning curve.
- No per-seat licensing cost.

**Cons**:
- Unity 6.x support is community-maintained, not officially supported by Unity Technologies.
- NGO is the strategic direction for Unity; Mirror may fall behind Unity 6 rendering and build pipeline changes.
- WebGL WebSocket support exists but is community-tested, not first-party verified.
- Long-term maintenance risk for a Unity 6.3 LTS project.

**Rejection Reason**: The community-maintained Unity 6 support introduces an unacceptable long-term maintenance risk for a project targeting Unity 6.3 LTS with a multi-year lifespan.

---

## Consequences

### Positive

- Official Unity solution: NGO and UTP receive first-party Unity 6 support and bug fixes.
- Single codebase: server and client share C# game logic; no protocol translation layer.
- `NetworkVariable<T>` provides type-safe, automatically-replicated state with change callbacks.
- `UnityTransport` handles WebSocket / UDP negotiation transparently behind a unified API.
- Headless server build strips client rendering overhead, reducing server memory and CPU cost.

### Negative

- NGO is less battle-tested at 50 concurrent players than Photon Fusion; benchmarking is required before launch.
- NGO's state interpolation and prediction tooling is less mature than dedicated rollback frameworks; client prediction must be implemented manually (TR-MOVE-003).
- WebSocket relay introduces an extra network hop for web clients; latency may be 20–40 ms higher than direct UDP.

### Neutral

- The headless build approach means server infrastructure (VMs, containers) must be provisioned and monitored by the developer; no managed matchmaking is included in NGO itself.
- Connection approval and matchmaking logic must be custom-built or supplemented with Unity Gaming Services (UGS) Lobby and Relay.

---

## Risks

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| NGO degrades under 50 concurrent players | MEDIUM | HIGH | Benchmark with load-test harness at 32, 40, and 50 players before Beta; if threshold is <40, reduce max session size or switch transport to Photon Fusion relay |
| WebSocket relay latency exceeds 150 ms for web clients | LOW | MEDIUM | Measure RTT in WebGL builds on representative network profiles; add client-side input buffering if needed |
| NGO API breaking changes in future Unity 6.x patch | LOW | MEDIUM | Pin to Unity 6.3 LTS; review release notes before each LTS patch upgrade |
| `#if UNITY_SERVER` guard omission ships server logic to clients | MEDIUM | MEDIUM | CI build step: build client target and assert server-only assembly size is zero |
| Unity headless server build size too large for container cost | LOW | LOW | Strip unused modules in Unity build settings; target <200 MB server binary |

---

## Performance Implications

| Metric | Target | Notes |
|---|---|---|
| Server tick rate | 20 Hz (50 ms) | `NetworkTickSystem` configured in `NetworkManager` |
| Client interpolation delay | 100 ms (2 ticks) | Trades latency for visual smoothness |
| NetworkVariable bandwidth per player | ~64 bytes/tick | Position (8), rotation (4), state flags (4), score (4), padding; 50 players × 20 Hz ≈ 64 KB/s server egress |
| Max concurrent NetworkObjects | 512 | Enforced by ADR-004; NGO scales to this comfortably on a 2-core server VM |
| Client prediction correction rate | <5% of ticks | Above 5%, increase input validation tolerance or improve server tick stability |
| WebSocket handshake overhead | One-time, ~200 ms | Amortised over 3–10 min sessions; negligible |

---

## Migration Plan

1. **Prototype** (Sprint 1–2): Integrate NGO and UTP in a blank Unity 6.3 project. Validate WebSocket WebGL connection from a browser to a Unity headless server.
2. **Benchmark** (Sprint 2): Load-test harness spawning 50 bot clients. Record tick jitter, snapshot delivery rate, and server CPU at 32 / 40 / 50 players.
3. **Core integration** (Sprint 3–4): Implement `BoatNetworkBehaviour`, `SurvivorNetworkBehaviour`, and `SessionNetworkState`. Integrate with ADR-002 (session FSM).
4. **Client prediction** (Sprint 4–5): Implement input buffering, local extrapolation, and server reconciliation for TR-MOVE-003.
5. **Mobile + WebGL validation** (Sprint 5): Test on iOS Simulator, Android emulator, and three browser targets (Chrome, Safari, Firefox).
6. **Contingency**: If NGO benchmarks show unacceptable degradation at 40+ players, evaluate Photon Fusion relay as a drop-in transport replacement. The `NetworkBehaviour` API surface is similar; migration cost estimated at 1–2 sprints.

---

## Validation Criteria

- [ ] Unity headless server build compiles without errors in Unity 6.3 LTS.
- [ ] WebGL client connects to headless server via WebSocket from a browser.
- [ ] iOS and Android clients connect via UDP to the same headless server.
- [ ] 20 Hz server tick is stable (jitter < ±5 ms) under 32 concurrent players.
- [ ] 50-player load test conducted; results documented; go/no-go decision recorded.
- [ ] `NetworkVariable<T>` change callbacks fire correctly on all connected clients within 2 ticks of server mutation.
- [ ] `[ServerRpc]` calls rejected by server when sender is not the declared owner (or `RequireOwnership = false` is set deliberately).
- [ ] Client prediction divergence triggers `CorrectPredictionClientRpc` within 1 tick.
- [ ] `#if UNITY_SERVER` CI check passes: client build contains no server-only assemblies.
- [ ] Server egress bandwidth ≤ 64 KB/s per player at 50 players (3.2 MB/s total).

---

## GDD Requirements Addressed

| Technical Requirement | Description | Status |
|---|---|---|
| TR-ENTITY-001 | NGO replication for all networked entities | Addressed — `NetworkObject` + `NetworkVariable<T>` |
| TR-SYNC-001 | 20 Hz server-authoritative state sync | Addressed — `NetworkTickSystem` at 20 Hz |
| TR-ATTR-001 | Server-authoritative rescue attribution | Addressed — `DepositAtPortServerRpc` server-side validation |
| TR-MOVE-003 | Client prediction for local boat movement | Addressed — prediction loop + `CorrectPredictionClientRpc` |
| TR-HEALTH-001 | Health state sync | Addressed — `NetworkVariable<float> Health` on `BoatNetworkBehaviour` |
| TR-SCORE-001 | Score replication | Addressed — `NetworkVariable<int> Score` updated on deposit |
