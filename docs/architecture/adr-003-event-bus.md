# ADR-003: Event Bus (ScriptableObject Event Channels)

## Status

Accepted

## Date

2026-04-20

## Last Verified

2026-04-20

## Decision Makers

Technical Director / Solo Developer

## Summary

Cross-layer communication uses typed ScriptableObject event channels. Each event type is a `[CreateAssetMenu]` ScriptableObject that extends a generic base class `EventChannelSO<T>`, exposing `Raise(T)`, `Subscribe(Action<T>)`, and `Unsubscribe(Action<T>)` methods. There is no singleton EventBus — each channel is an independent project asset wired in the Unity Inspector. Listeners subscribe in `OnEnable` and unsubscribe in `OnDisable` to prevent memory leaks across scene loads.

---

## Engine Compatibility

| Field | Detail |
|---|---|
| **Engine** | Unity 6.3 LTS |
| **Domain** | Architecture / Cross-layer Communication |
| **Knowledge Risk** | LOW — ScriptableObject event channels are a well-established Unity pattern; no post-cutoff API concerns |
| **References Consulted** | Unity ScriptableObject docs, Unity Open Projects event channel sample, Unity 6 scripting docs |
| **Post-Cutoff APIs Used** | None — pattern uses only `ScriptableObject`, `UnityEngine.Events`, and C# `Action<T>` |
| **Verification Required** | Confirm ScriptableObject asset references survive additive scene load/unload cycles in Unity 6.3 (assets are project-level, not scene-level — expected to be stable) |

---

## ADR Dependencies

| Relationship | ADR | Note |
|---|---|---|
| **Depends On** | — | Foundational pattern; no ADR prerequisites |
| **Enables** | ADR-001 (Networking) | Server-side events (e.g., `SurvivorDepositedEventChannel`) decouple scoring from rescue systems |
| **Enables** | ADR-002 (Session Management) | `SessionPhaseChangedEventChannel` decouples HUD from `SessionManager` |
| **Enables** | ADR-004 (Entity Pooling) | `EntityDiedEventChannel` triggers pool return without direct reference |
| **Ordering Note** | Define all channel assets before implementing feature systems; channel names are the shared contract between layers |

---

## Context

### Problem Statement

A 5-layer architecture (Platform → Foundation → Core → Feature → Presentation) requires a communication mechanism that allows layers to react to events without holding direct references to each other. Direct MonoBehaviour references across layers create tight coupling, make unit testing difficult, and break the layer boundary contract.

Specific cross-layer communication needs in Lifeguard.io:

- Server simulation (Core) must notify Score System (Feature) when a survivor is deposited — without the simulator holding a reference to the scorer.
- HUD (Presentation) must react to score changes, session phase transitions, and player death — without coupling to Core or Feature systems.
- Audio system (Presentation) must react to game events (rescue, deposit, death) without knowing about the game systems that raise them.
- Entity pooling (Foundation) must know when entities die to return them to the pool — without `NetworkBehaviour` classes knowing about pooling infrastructure.

### Current State

No event system exists. The project is at pre-implementation stage.

### Constraints

- No singleton is permitted as the event bus root — singletons create hidden dependencies and serialisation complexity.
- Events must survive additive scene load/unload: channel assets are `ScriptableObject`s in the project (not in scenes), so they persist across scene transitions.
- The system must be Inspector-friendly: designers and generalists must be able to wire event channels without writing C# code.
- Server-side events must not inadvertently trigger client-side subscribers in the same process (headless server has no Presentation layer loaded).

### Requirements

- Type-safe event payloads.
- Zero allocations on the hot path (Raise must not allocate per-call).
- Subscribe/Unsubscribe in `OnEnable`/`OnDisable` to handle scene lifecycle correctly.
- One ScriptableObject asset per event type — discoverable in the Project window.
- No cross-layer direct `MonoBehaviour` references.

---

## Decision

Implement a generic base class `EventChannelSO<T> : ScriptableObject` with concrete typed subclasses for each game event. Each subclass is decorated with `[CreateAssetMenu]` for Inspector discoverability. Listeners subscribe directly to a channel asset via `channel.Subscribe(handler)` in `MonoBehaviour.OnEnable` and unsubscribe in `OnDisable`.

There is no central registry or bus object — each channel asset is independent and injected via Inspector field or `Resources.Load` in rare cases.

### Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     PROJECT ASSETS (persistent)                 │
│                                                                 │
│  Events/                                                        │
│  ├── EntityDiedEventChannel.asset        (T = EntityDiedPayload)│
│  ├── SurvivorDepositedEventChannel.asset (T = DepositPayload)   │
│  ├── ScoreChangedEventChannel.asset      (T = ScorePayload)     │
│  ├── SessionPhaseChangedEventChannel.asset (T = SessionPhase)   │
│  ├── PlayerHealthChangedEventChannel.asset (T = HealthPayload)  │
│  └── HaulScatteredEventChannel.asset     (T = HaulPayload)      │
└────────────┬──────────────────────────┬────────────────────────┘
             │ Raise(payload)           │ Subscribe/Unsubscribe
             │                         │
┌────────────▼──────────┐  ┌───────────▼──────────────────────────┐
│   RAISERS (Core /     │  │   LISTENERS (Feature / Presentation) │
│   Feature Layer)      │  │                                      │
│                       │  │  ScoreSystem                         │
│  SurvivorSystem       │  │  └── OnEnable: depositChannel        │
│  └── Raise(deposit)   │  │       .Subscribe(OnDeposit)          │
│                       │  │                                      │
│  HealthSystem         │  │  HUD                                 │
│  └── Raise(health)    │  │  └── OnEnable: scoreChannel          │
│                       │  │       .Subscribe(OnScoreChanged)     │
│  SessionManager       │  │                                      │
│  └── Raise(phase)     │  │  AudioDirector                       │
│                       │  │  └── OnEnable: depositChannel        │
│  DisconnectHandler    │  │       .Subscribe(OnDeposit)          │
│  └── Raise(haul)      │  │       entityDiedChannel              │
│                       │  │       .Subscribe(OnEntityDied)       │
└───────────────────────┘  └──────────────────────────────────────┘
```

### Key Interfaces

```csharp
// ── Base channel ──────────────────────────────────────────────────
public abstract class EventChannelSO<T> : ScriptableObject
{
    private readonly List<Action<T>> _listeners = new();

    public void Raise(T payload)
    {
        // Iterate a copy to allow safe unsubscribe during raise
        for (int i = _listeners.Count - 1; i >= 0; i--)
            _listeners[i]?.Invoke(payload);
    }

    public void Subscribe(Action<T> listener)
    {
        if (!_listeners.Contains(listener))
            _listeners.Add(listener);
    }

    public void Unsubscribe(Action<T> listener) =>
        _listeners.Remove(listener);
}

// ── Void channel (no payload) ─────────────────────────────────────
public abstract class EventChannelSO : ScriptableObject
{
    private readonly List<Action> _listeners = new();
    public void Raise()                   { for (int i = _listeners.Count - 1; i >= 0; i--) _listeners[i]?.Invoke(); }
    public void Subscribe(Action l)       { if (!_listeners.Contains(l)) _listeners.Add(l); }
    public void Unsubscribe(Action l)     => _listeners.Remove(l);
}

// ── Concrete channels ─────────────────────────────────────────────
[CreateAssetMenu(menuName = "Lifeguard/Events/EntityDied")]
public sealed class EntityDiedEventChannel : EventChannelSO<EntityDiedPayload> { }

[CreateAssetMenu(menuName = "Lifeguard/Events/SurvivorDeposited")]
public sealed class SurvivorDepositedEventChannel : EventChannelSO<DepositPayload> { }

[CreateAssetMenu(menuName = "Lifeguard/Events/ScoreChanged")]
public sealed class ScoreChangedEventChannel : EventChannelSO<ScorePayload> { }

[CreateAssetMenu(menuName = "Lifeguard/Events/SessionPhaseChanged")]
public sealed class SessionPhaseChangedEventChannel : EventChannelSO<SessionPhase> { }

// ── Payload structs (value types — no allocation) ─────────────────
public readonly struct EntityDiedPayload
{
    public readonly ulong  NetworkObjectId;
    public readonly Vector2 LastPosition;
    public readonly EntityType Type;
}

public readonly struct DepositPayload
{
    public readonly ulong  DepositingClientId;
    public readonly ulong  PortNetworkObjectId;
    public readonly int    SurvivorCount;
    public readonly int    ScoreDelta;
}

public readonly struct ScorePayload
{
    public readonly ulong ClientId;
    public readonly int   NewScore;
    public readonly int   Delta;
}

// ── Listener pattern ──────────────────────────────────────────────
public class ScoreDisplay : MonoBehaviour
{
    [SerializeField] private ScoreChangedEventChannel _scoreChannel;

    private void OnEnable()  => _scoreChannel.Subscribe(OnScoreChanged);
    private void OnDisable() => _scoreChannel.Unsubscribe(OnScoreChanged);

    private void OnScoreChanged(ScorePayload payload) =>
        UpdateDisplay(payload.NewScore);
}
```

### Implementation Guidelines

1. **Payload types must be value types** (`struct` or primitive): no heap allocation per `Raise` call. If a payload must reference an object, use its `NetworkObjectId` (a `ulong`) rather than a direct reference.
2. **Iterate in reverse on Raise**: iterating `_listeners` in reverse order allows a listener to unsubscribe itself during the `Raise` call without causing index-out-of-bounds errors.
3. **Duplicate guard on Subscribe**: `if (!_listeners.Contains(listener))` prevents double-subscription if `OnEnable` is called multiple times (e.g., during scene transition). This is an O(n) check but `n` is typically < 10 listeners per channel.
4. **No Raise from `Awake` or constructors**: channels may not have listeners yet. Always raise from `Start` or later lifecycle methods.
5. **Server-only channels**: channels raised only by server systems (e.g., `SurvivorDepositedEventChannel`) should be documented as server-side. Client builds that load them will simply have no listeners (the `_listeners` list is empty). Do not add `#if UNITY_SERVER` guards to the channel assets — the guard belongs on the raiser.
6. **Editor tooling**: add `[ContextMenu("Test Raise")]` to concrete channel assets with a default payload for rapid iteration in Play Mode without requiring a full game session.
7. **Naming convention**: `[EventName]EventChannel` for the ScriptableObject class; asset instances named `[EventName]EventChannel.asset` in `Assets/Events/`. Payload structs named `[EventName]Payload`.
8. **No runtime instantiation of channels**: all channels are project assets. Never `ScriptableObject.CreateInstance<T>()` a channel at runtime — this creates an orphan that cannot be subscribed to via Inspector references.

---

## Alternatives Considered

### Alternative 1: C# Static Events

**Description**: Declare events as `public static event Action<T>` on a static class or individual system classes. Any class can subscribe without injection.

**Pros**:
- Zero boilerplate: no ScriptableObject assets needed.
- Fast: static dispatch with no virtual call overhead.
- Familiar to C# developers from outside Unity.

**Cons**:
- Tight coupling: subscribers must know the declaring class by name, creating compile-time dependencies between layers.
- Memory leaks: static events persist across scene loads; subscribers in unloaded scenes are never garbage-collected if they hold a static event reference.
- Untestable in isolation: unit tests cannot mock or reset static state without reflection hacks.
- Not visible in Inspector: no designer-friendly wiring.
- Cross-domain: a static event on `SurvivorSystem` used by `AudioDirector` means `AudioDirector.cs` has a compile-time dependency on `SurvivorSystem.cs`.

**Rejection Reason**: Static coupling violates the layer boundary contract. Memory leak risk across additive scene loads is unacceptable for a server-authoritative game that runs multiple consecutive sessions.

---

### Alternative 2: Unity UnityEvent Inspector Fields

**Description**: Expose `UnityEvent<T>` fields on `MonoBehaviour`s. Wire listener references in the Inspector.

**Pros**:
- Inspector-native: designers can wire callbacks without code.
- Serialised: wiring is saved in scene or prefab files.
- Familiar: widely used in Unity tutorials and documentation.

**Cons**:
- No type safety on the listener side: the Inspector allows wiring to any method, including incorrect signatures, with only a runtime warning.
- Hard to trace in large projects: to find all listeners for an event, you must search all scene and prefab assets manually.
- `UnityEvent` uses reflection-based invocation: measurably slower than `Action<T>` at high call frequency.
- Wired to scene or prefab — cannot survive as a project-level asset that persists across additive scene load/unload.

**Rejection Reason**: ScriptableObject channels are strictly superior for cross-scene, cross-layer communication. `UnityEvent` fields remain appropriate for single-GameObject or single-prefab internal wiring (e.g., button click → UI animation), but not for cross-layer game events.

---

### Alternative 3: Message Broker Singleton

**Description**: Implement a singleton `MessageBroker` (or use a library such as UniRx or Zenject's `IMessageBroker`) that any class can access via `MessageBroker.Default.Publish(payload)` and `MessageBroker.Default.Receive<T>()`.

**Pros**:
- Fully decoupled: producers and consumers never reference each other.
- Type-based routing: no asset wiring needed; subscribe by generic type parameter.
- Mature libraries available (UniRx, Zenject, MessagePipe).

**Cons**:
- Singleton: global mutable state that is difficult to isolate in tests; requires teardown between test runs.
- Hidden dependencies: a class that calls `MessageBroker.Default.Receive<T>()` has an implicit dependency on the global broker that is invisible from the class signature.
- Third-party library dependency: adds upgrade risk and Unity version compatibility concerns (particularly relevant for Unity 6.3 LTS).
- No Inspector visibility: wiring is entirely in code; designers cannot inspect or modify the event graph.

**Rejection Reason**: The singleton pattern introduces the hidden-dependency and testability problems that the ScriptableObject channel approach specifically solves. Avoiding third-party libraries also reduces long-term maintenance burden.

---

## Consequences

### Positive

- Zero direct MonoBehaviour references across layer boundaries.
- Inspector-wired channels are discoverable and auditable in the Unity Project window.
- `OnEnable`/`OnDisable` subscription lifecycle is safe across additive scene load/unload.
- Value-type payloads eliminate per-event heap allocation.
- Channel assets can be referenced in unit tests without spinning up a full scene.

### Negative

- Boilerplate: each new event type requires a new `[CreateAssetMenu]` class and a corresponding `.asset` file.
- Discoverability of who raises a given channel requires a code search (no Inspector trace from channel asset to raiser).
- The `_listeners.Contains(listener)` duplicate guard is O(n) — negligible at typical listener counts (<10) but worth noting.

### Neutral

- Channels are shared project-level assets; two features raising the same event is valid and expected (e.g., both `SurvivorSystem` and `HazardSystem` may raise `EntityDiedEventChannel`).
- Channels do not queue events — if no listeners are subscribed at `Raise` time, the event is silently dropped. This is correct for fire-and-forget UI/audio events but must be considered for events that drive critical state transitions.

---

## Risks

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| Listener not unsubscribed → memory leak or stale callback | MEDIUM | MEDIUM | Code review checklist: every `Subscribe` call must have a paired `Unsubscribe` in `OnDisable`; add a static analyser rule |
| Raise called before any listener subscribes (missed event) | LOW | LOW | Document channels that must not be missed; add a `RaiseAndCache` variant for session-start events if needed |
| Channel asset reference broken (null) in Inspector | LOW | HIGH | CI step: run `AssetDatabase.FindAssets` check for null-referenced channel fields in MonoBehaviours |
| Performance degradation if > 100 listeners on a single channel | VERY LOW | LOW | Channels are broadcast to all listeners; if fan-out exceeds 50, split into multiple channels or use a filter payload |

---

## Performance Implications

| Metric | Target | Notes |
|---|---|---|
| Raise() call cost | < 1 µs per listener | `Action<T>` delegate invoke; no reflection, no allocation (struct payloads) |
| Subscribe/Unsubscribe cost | < 5 µs | `List<T>.Contains` + `List<T>.Add/Remove`; called only in `OnEnable`/`OnDisable`, not per frame |
| Memory per channel asset | < 1 KB | `List<Action<T>>` with typically 1–5 listeners |
| Events per second (game peak) | ~200 | Estimated: 20 Hz × 10 simultaneous game events; well within budget |
| Allocation per Raise | 0 bytes | Struct payloads; no boxing if generic constraint is `where T : struct` (add in base class) |

---

## Migration Plan

1. **Sprint 1**: Implement `EventChannelSO<T>` base class and void `EventChannelSO`. Create first 3 channel assets: `SessionPhaseChangedEventChannel`, `ScoreChangedEventChannel`, `EntityDiedEventChannel`.
2. **Sprint 2**: Create remaining channels as features are implemented. Each feature story must declare which channels it raises and which it subscribes to.
3. **Sprint 3**: Add Editor `[ContextMenu("Test Raise")]` methods to all channels for QA use.
4. **Sprint 4**: Write a CI validation script that scans all `MonoBehaviour`s for `Subscribe` calls without paired `Unsubscribe` in `OnDisable`.
5. **Ongoing**: When a new cross-layer communication need arises, create a channel asset before implementing the raiser or listener. Channel assets are the interface contract.

---

## Validation Criteria

- [ ] `EventChannelSO<T>` base class compiles in Unity 6.3 LTS with struct constraint.
- [ ] `Subscribe` + `Raise` + `Unsubscribe` cycle works correctly in a unit test without a Unity scene.
- [ ] `Raise` during listener iteration (a listener unsubscribes in its callback) does not throw or skip listeners.
- [ ] All 6 initial channel assets exist in `Assets/Events/` and are wired in the Inspector for their initial raisers and listeners.
- [ ] No `MonoBehaviour` in `src/` holds a direct cross-layer reference to another `MonoBehaviour` outside its own layer (verified by code review).
- [ ] `ScoreChangedEventChannel.Raise` propagates to `ScoreDisplay` within the same frame (synchronous dispatch confirmed).
- [ ] Additive scene load/unload cycle: listeners in the unloaded scene are unsubscribed before unload (verified by checking `_listeners.Count == 0` on channels after scene unload).
- [ ] No heap allocation on `Raise` hot path (verified via Unity Profiler Memory Allocation view).

---

## GDD Requirements Addressed

| Technical Requirement | Description | Status |
|---|---|---|
| All 32 TRs | Cross-layer communication foundation | Addressed — EventChannelSO pattern is the communication backbone for all feature systems; no single TR is left unaddressed by this foundational decision |
| TR-SESSION-001 | Session phase changes notify HUD and audio | Addressed — `SessionPhaseChangedEventChannel` |
| TR-SCORE-001 | Score changes notify HUD | Addressed — `ScoreChangedEventChannel` |
| TR-DEATH-001 | Entity death notifies pool and audio | Addressed — `EntityDiedEventChannel` |
| TR-ATTR-001 | Deposit event notifies score system | Addressed — `SurvivorDepositedEventChannel` |
