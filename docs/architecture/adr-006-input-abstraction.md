# ADR-006: Input Abstraction Layer

## Status

Accepted

## Date

2026-04-20

## Last Verified

2026-04-20

## Decision Makers

Technical Director / Solo Developer

## Summary

All player input is routed through a single `InputSystem` MonoBehaviour that wraps the Unity Input System package. It produces an `InputState` struct each frame (drag direction Vector2, magnitude float, isTouching bool). No other system accesses `Touchscreen`, `Mouse`, or any `InputAction` directly.

---

## Engine Compatibility

| Field | Value |
|---|---|
| **Engine** | Unity 6.3 LTS |
| **Domain** | Unity Input System package (com.unity.inputsystem) |
| **Knowledge Risk** | LOW — Input System 1.x API is stable; main risk is deadzone processor configuration |
| **References Consulted** | Unity Input System docs: InputActionAsset, InputAction.CallbackContext, Processor types, `<Touchscreen>/primaryTouch/delta`, `<Mouse>/delta` |
| **Post-Cutoff APIs Used** | None confirmed post-cutoff; Input System 1.x API stable through Unity 6 |
| **Verification Required** | Confirm `<Touchscreen>/primaryTouch/delta` path is unchanged in Unity 6.3 LTS; verify deadzone processor is configurable to 20px screen-space units |

---

## ADR Dependencies

| Relationship | ADR |
|---|---|
| **Depends On** | None — this is a foundational layer |
| **Enables** | ADR-005 (Client Prediction) — `InputState` is the sole input source for `BoatMovement` |
| **Blocks** | ADR-005 cannot be implemented without this ADR |
| **Ordering Note** | Must be implemented and tested first in isolation before any movement code is written |

---

## Context

### Problem Statement

Lifeguard.io targets both mobile (iOS/Android, touch primary) and web (mouse with left-button hold). Without a unified abstraction, every gameplay system would need separate branches for touch vs. mouse input, leading to duplicated logic, inconsistent behavior, and fragile platform detection. Additionally, Unity's legacy `Input.*` API is deprecated in Unity 6 and must not be used.

### Current State

No input system exists yet. This ADR establishes the canonical input contract before any gameplay code is written.

### Constraints

- Unity Input System package is mandatory (no legacy `Input.*`)
- Touch is the primary input on mobile; mouse is the fallback on web
- The game uses a virtual joystick / drag mechanic — not discrete button presses
- Dead zone of 20px screen-space must be enforced to prevent thumb-resting drift
- Input must be readable synchronously in `FixedUpdate` (physics tick) without additional allocation

### Requirements

- TR-INPUT-001: Single unified input contract for all gameplay systems
- TR-INPUT-002: Touch and mouse produce identical `InputState` values for the same physical gesture
- TR-INPUT-003: 20px dead zone enforced before any magnitude > 0 is reported

---

## Decision

### Description

A singleton `InputSystem` MonoBehaviour lives on a persistent GameObject in the gameplay scene. It holds a reference to an `InputActions` asset (compiled from the `.inputactions` file). On `Awake`, it enables the `Gameplay` action map and registers callbacks for the `Steer` action. Each `Update`, it converts the raw `InputAction` value into an `InputState` struct — normalizing direction by screen height, clamping magnitude to [0, 1], and setting `isTouching` from the Press+Hold interaction state.

The `InputState` struct is immutable and updated atomically each frame, stored as a public property `InputSystem.Current.State`. Consuming systems (e.g., `BoatMovement`) read this property in `FixedUpdate` — the value is stable within a frame since `Update` always runs before `FixedUpdate` in Unity's execution order.

The `InputActions` asset defines:
- One Action Map: `Gameplay`
- One Action: `Steer` (type: Value, control type: Vector2, interactions: Press + Hold)
- Two bindings on `Steer`:
  - Mobile: `<Touchscreen>/primaryTouch/delta` with a `NormalizeVector2` processor and a `DeadzoneProcessor(min: 20px / screenHeight)`
  - Web/PC: `<Mouse>/delta` with left-button composite hold (`<Mouse>/leftButton` as modifier)

No other class may reference `Touchscreen`, `Mouse`, `InputAction`, or `InputActionReference` directly. This is enforced via a Roslyn analyzer rule (or code review checklist if analyzer tooling is not set up at project start).

### Architecture

```
InputActions Asset (.inputactions)
┌────────────────────────────────────────────────┐
│  Action Map: Gameplay                          │
│    Action: Steer (Value / Vector2)             │
│      Binding: <Touchscreen>/primaryTouch/delta │
│        Processors: Normalize, Deadzone(20px)   │
│      Binding: <Mouse>/delta + leftButton hold  │
│        Processors: Normalize, Deadzone(20px)   │
└────────────────────────────────────────────────┘
                    │
                    ▼ InputAction.ReadValue<Vector2>()
┌────────────────────────────────────────────────┐
│  InputSystem MonoBehaviour (persistent GO)     │
│    Update() {                                  │
│      rawDelta = _steerAction.ReadValue<V2>()   │
│      magnitude = rawDelta.magnitude (0..1)     │
│      direction = rawDelta.normalized           │
│      isTouching = _steerAction.IsPressed()     │
│      _state = new InputState(dir, mag, touch)  │
│    }                                           │
│    public InputState State => _state;          │
└────────────────────────────────────────────────┘
                    │
                    ▼ read in FixedUpdate
┌────────────────────────────────────────────────┐
│  BoatMovement (ADR-005)                        │
│  [any other gameplay system]                   │
└────────────────────────────────────────────────┘
```

### Key Interfaces

```csharp
// InputState — the sole contract between input and gameplay
public readonly struct InputState
{
    /// <summary>Normalized movement direction. Zero if not touching.</summary>
    public readonly Vector2 Direction;

    /// <summary>Input magnitude in [0, 1]. Zero within dead zone.</summary>
    public readonly float Magnitude;

    /// <summary>True if the player is actively providing input this frame.</summary>
    public readonly bool IsTouching;

    public InputState(Vector2 direction, float magnitude, bool isTouching)
    {
        Direction = direction;
        Magnitude = magnitude;
        IsTouching = isTouching;
    }

    public static readonly InputState Empty = new InputState(Vector2.zero, 0f, false);
}

// InputSystem — the single gateway to all player input
[DisallowMultipleComponent]
public class InputSystem : MonoBehaviour
{
    public static InputSystem Current { get; private set; }

    [SerializeField] private InputActionAsset _actions;

    private InputAction _steerAction;
    private InputState _state;

    public InputState State => _state;

    private void Awake()
    {
        if (Current != null && Current != this)
        {
            Destroy(gameObject);
            return;
        }
        Current = this;
        DontDestroyOnLoad(gameObject);

        var gameplay = _actions.FindActionMap("Gameplay", throwIfNotFound: true);
        _steerAction = gameplay.FindAction("Steer", throwIfNotFound: true);
        gameplay.Enable();
    }

    private void Update()
    {
        if (!_steerAction.IsPressed())
        {
            _state = InputState.Empty;
            return;
        }

        Vector2 raw = _steerAction.ReadValue<Vector2>();
        float magnitude = Mathf.Clamp01(raw.magnitude);
        Vector2 direction = magnitude > 0f ? raw / raw.magnitude : Vector2.zero;

        _state = new InputState(direction, magnitude, isTouching: true);
    }

    private void OnDestroy()
    {
        if (Current == this) Current = null;
        _actions.FindActionMap("Gameplay")?.Disable();
    }
}
```

### Implementation Guidelines

1. The `.inputactions` asset must be version-controlled — do not use runtime-generated bindings.
2. Screen-height normalization for the deadzone processor: configure the `DeadzoneProcessor` with `min = 20f / Screen.height` evaluated at runtime, or use a custom processor class if the built-in processor does not support screen-relative units.
3. `InputSystem.Current` is a MonoBehaviour singleton — it is not a true global and will be null before `Awake`. Consuming systems should null-check or use initialization ordering (Script Execution Order settings).
4. Do not read `State` in `Awake` or `OnEnable` of consuming MonoBehaviours — use `Start` at the earliest.
5. In unit tests, replace `InputSystem.Current` with a test double that returns a controlled `InputState`. Never instantiate a real `InputSystem` in tests.
6. The Roslyn analyzer rule (or code review checklist item): any reference to `UnityEngine.Input`, `Touchscreen`, `Mouse`, `Keyboard`, or `InputAction` outside of `InputSystem.cs` is a blocking review failure.

---

## Alternatives Considered

### Alternative A: Direct InputAction References per System

Each gameplay system holds its own `InputActionReference` field in the Inspector and reads input directly.

**Pros**: Simple setup, no extra abstraction layer, Unity's recommended approach for simple projects.

**Cons**: Touch/mouse branching logic duplicated in every system. If input bindings change, every system must be updated. Cannot be tested without real hardware or Input System test fixtures. Impossible to guarantee the same dead zone behavior everywhere.

**Rejection reason**: Violates single-responsibility principle. TR-INPUT-001 requires a unified contract; per-system references cannot enforce this.

### Alternative B: Legacy Input Manager (`Input.*`)

Use `Input.GetAxis`, `Input.GetMouseButton`, `Input.touches` directly.

**Pros**: Familiar API, zero setup.

**Cons**: Deprecated in Unity 6. Does not support the new Input System backend (which is required for gamepad and accessibility support). Explicitly forbidden by project architecture.

**Rejection reason**: Explicitly forbidden. Violates TR-INPUT-001 through TR-INPUT-003 and the project's no-legacy-input rule.

### Alternative C: Input System with PlayerInput Component

Use Unity's `PlayerInput` component with `SendMessages` or `UnityEvents` to route actions.

**Pros**: Built-in multiplayer player management, designer-friendly Inspector wiring.

**Cons**: `PlayerInput` is designed for local multiplayer with separate controllers — overkill for a single-input mobile game. Event-driven flow makes synchronous `FixedUpdate` reads awkward. Adds indirection that complicates testing.

**Rejection reason**: Unnecessary complexity for a single-player-input game. `InputState` struct read synchronously is simpler and more testable.

---

## Consequences

### Positive

- All gameplay systems share a single, consistent input contract
- Touch and mouse produce identical `InputState` — no platform branches in gameplay code
- Dead zone enforced in one place; changing it requires editing one asset
- Fully testable: swap `InputSystem.Current` with a test double
- Zero allocation per frame (struct value, no heap)

### Negative

- All input must pass through one class — if `InputSystem` has a bug, all input fails
- Singleton pattern makes dependency injection slightly awkward (test doubles require static field replacement)
- `InputActions` asset must be manually kept in sync with any new binding requirements

### Neutral

- Input System package must be installed (already required by project architecture)
- Roslyn analyzer enforcement is ideal but optional at project start

---

## Risks

| Risk | Probability | Impact | Mitigation |
|---|---|---|---|
| `<Touchscreen>/primaryTouch/delta` path changed in Unity 6.3 | LOW | HIGH | Verify path in Unity 6.3 Input Debugger on first device build |
| DeadzoneProcessor doesn't support screen-relative units | MEDIUM | LOW | Write a custom `InputProcessor<Vector2>` subclass if needed; ~20 lines |
| `InputSystem.Current` null during early `Awake` calls | MEDIUM | MEDIUM | Set Script Execution Order: InputSystem runs before Default time |
| Legacy `Input.*` usage creeps in during development | MEDIUM | MEDIUM | Add Roslyn rule early; run grep in CI: `grep -r "Input\." src/ --include="*.cs"` |
| Single touch only — multi-touch gestures unsupported | LOW | LOW | Confirmed: game uses single drag gesture; `primaryTouch` is correct binding |

---

## Performance Implications

| Metric | Value | Notes |
|---|---|---|
| Allocations per frame | 0 | `InputState` is a struct; no heap allocation |
| `Update()` cost | ~0.01 ms | One `ReadValue<Vector2>()` call + struct construction |
| Action map enable/disable | Once at scene load | Negligible startup cost |
| Deadzone evaluation | Per frame (in Input System) | Handled by Input System processor, not game code |

---

## Migration Plan

This is a greenfield system. No migration required. Implementation order:

1. Install / verify Unity Input System package in Package Manager
2. Create `Gameplay.inputactions` asset with `Gameplay` map and `Steer` action
3. Configure bindings for `<Touchscreen>/primaryTouch/delta` and `<Mouse>/delta`
4. Add deadzone processor; test in Input Debugger on mobile and web builds
5. Implement `InputState` struct and `InputSystem` MonoBehaviour
6. Add `InputSystem` to persistent GameObject in gameplay scene
7. Write unit tests using `InputState.Empty` and manual struct construction as test inputs

---

## Validation Criteria

- [ ] `InputSystem.Current.State` returns `InputState.Empty` when no input is active
- [ ] Drag less than 20px screen-space produces `Magnitude == 0`
- [ ] Drag of 100px in any direction produces `Direction` normalized and `Magnitude` in (0, 1]
- [ ] Touch and mouse inputs produce identical `InputState` for equivalent gestures
- [ ] `BoatMovement` and all other gameplay systems contain zero references to `Touchscreen`, `Mouse`, or `InputAction`
- [ ] `InputSystem` compiles and runs on iOS, Android, and WebGL builds
- [ ] Unit tests for `BoatMovement` pass using injected `InputState` values without real hardware

---

## GDD Requirements Addressed

| Requirement ID | Description | How ADR-006 Addresses It |
|---|---|---|
| TR-INPUT-001 | Single unified input contract for all systems | `InputState` struct is the only input type; all systems read from `InputSystem.Current.State` |
| TR-INPUT-002 | Touch and mouse produce identical values | Both bindings normalized identically; `InputState` has no platform flag |
| TR-INPUT-003 | 20px dead zone before any magnitude > 0 | DeadzoneProcessor on `Steer` action; `Magnitude == 0` until threshold crossed |
