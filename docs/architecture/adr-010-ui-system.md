# ADR-010: UI System Selection — UI Toolkit

## Status
Accepted

## Date
2026-04-21

## Last Verified
2026-04-21

## Decision Makers
Technical Director / Solo Developer

## Summary
Lifeguard.io needs a performant, touch-friendly HUD for mobile and web. We will use Unity UI Toolkit (UIDocument + UXML + USS) exclusively for all in-game UI. UGUI Canvas is forbidden for new UI. All HUD data flows through EventBus subscriptions — no polling, no direct MonoBehaviour references from UI code.

## Engine Compatibility

| Field | Value |
|-------|-------|
| **Engine** | Unity 6.3 LTS |
| **Domain** | UI |
| **Knowledge Risk** | HIGH — UI Toolkit production-ready as of Unity 6.0; several API changes from earlier versions |
| **References Consulted** | `docs/engine-reference/unity/current-best-practices.md`, `docs/engine-reference/unity/deprecated-apis.md` |
| **Post-Cutoff APIs Used** | `UIDocument`, `VisualElement.style.translate` (replaces deprecated `VisualElement.transform`), `UI Toolkit Shader Graph` (Unity 6.3) |
| **Verification Required** | Confirm `style.translate` works for edge-clamped compass arrow in Unity 6.3. Confirm UI Toolkit touch input handling on iOS/Android in Unity 6.3. |

## ADR Dependencies

| Field | Value |
|-------|-------|
| **Depends On** | ADR-003 (EventBus — HUD listens to event channels) |
| **Enables** | HUD implementation, all Presentation layer UI |
| **Blocks** | HUD system — cannot start without this decision |
| **Ordering Note** | Implement HUD after EventBus channels are created (ADR-003 implemented first) |

## Context

### Problem Statement
Unity has two UI systems: the legacy UGUI (Canvas-based) and the modern UI Toolkit. The wrong choice here has long-term maintenance consequences. Must choose before any UI implementation begins.

### Current State
No UI implemented yet — greenfield.

### Constraints
- Target: mobile (iOS/Android) + web (WebGL/WebGPU)
- Touch primary input; no hover states should be required
- Bottom 40% of screen must be touch input zone — no UI elements there
- `VisualElement.transform` is deprecated in Unity 6.2 — must use `style.translate` instead
- Unity 6.3 adds UI Toolkit Shader Graph support — useful for compass arrow effects

### Requirements
- Touch-responsive: all elements respond to touch without hover dependency
- Minimum 14pt text on mobile (TR-HUD-001)
- Port compass: edge-clamped directional arrow pointing to nearest Rescue Port (TR-HUD-002)
- 2s leaderboard update cadence (not every frame)
- Decoupled from gameplay: HUD must not hold references to gameplay MonoBehaviours

## Decision

One `UIDocument` component on a persistent `HUDManager` GameObject in the gameplay scene. UXML defines structure; USS defines style (including touch zone constraints). C# `HUDController` queries elements once on `OnEnable` and updates them via EventBus subscriptions.

### Architecture

```
HUDManager GameObject
  └── UIDocument (rootVisualElement)
        ├── #score-label          (top-left)
        ├── #timer-label          (top-center)
        ├── #leaderboard-strip    (top-right, 5 entries)
        ├── #health-bar           (bottom-left)  ← above 40% touch zone
        ├── #capacity-bar         (bottom-center) ← above 40% touch zone
        └── #port-compass         (screen edge, rotates toward nearest port)

HUDController (MonoBehaviour on HUDManager)
  Subscribes to EventBus channels:
    ScoreChangedEvent    → update #score-label
    CapacityChangedEvent → update #capacity-bar
    HealthChangedEvent   → update #health-bar
    LeaderboardEvent     → update #leaderboard-strip (throttled: 2s)
    SessionTimerEvent    → update #timer-label
    PortCompassEvent     → update #port-compass rotation + position
```

### Key Interfaces

```csharp
public class HUDController : MonoBehaviour {
    [SerializeField] private UIDocument _document;
    // Event channel references (ScriptableObjects)
    [SerializeField] private ScoreChangedEventChannel _scoreChanged;
    [SerializeField] private CapacityChangedEventChannel _capacityChanged;
    // ... etc

    private Label _scoreLabel;
    private ProgressBar _capacityBar;
    // ... etc

    void OnEnable() {
        _scoreLabel  = _document.rootVisualElement.Q<Label>("score-label");
        _capacityBar = _document.rootVisualElement.Q<ProgressBar>("capacity-bar");
        _scoreChanged.Subscribe(OnScoreChanged);
        _capacityChanged.Subscribe(OnCapacityChanged);
    }

    void OnDisable() {
        _scoreChanged.Unsubscribe(OnScoreChanged);
        _capacityChanged.Unsubscribe(OnCapacityChanged);
    }
}
```

### Implementation Guidelines
1. **Never use `VisualElement.transform`** — deprecated in Unity 6.2. Use `style.translate` and `style.rotate` for all positional manipulation.
2. Touch zone enforcement: in USS, wrap all HUD elements in a `#safe-zone` container with `top: 0; height: 60%; width: 100%`. No elements outside this container.
3. Port compass clamping: compute screen-space direction to nearest port; clamp to screen edge using `Mathf.Atan2` + `style.translate` offset. Update in `Update()` only when port direction changes >5°.
4. Leaderboard updates: buffer incoming `ScoreChangedEvent`s; rebuild leaderboard strip at most once per 2s using `InvokeRepeating` or a `float` timer.
5. Minimum font size: enforce in USS with `font-size: 14px` on all labels. Test on a 375px-wide screen (iPhone SE equivalent).
6. No `FindObjectOfType` anywhere in HUD code — all references via `[SerializeField]` or EventBus.

## Alternatives Considered

### Alternative 1: UGUI Canvas
- **Description**: Use the legacy Canvas/RectTransform/Image/Text system
- **Pros**: Vast tutorial base; familiar to most Unity developers; works in Unity 6.3
- **Cons**: Marked for deprecation in Unity 6 documentation; worse performance than UI Toolkit for dynamic updates; no UXML/USS — styling is Inspector-only
- **Rejection Reason**: Unity officially recommends UI Toolkit for new projects in Unity 6; choosing UGUI now means a migration later

### Alternative 2: Custom immediate-mode UI (OnGUI)
- **Pros**: Fully code-driven, no asset overhead
- **Cons**: Not touch-friendly; extremely poor performance; deprecated pattern
- **Rejection Reason**: Not viable for mobile

## Consequences

### Positive
- UI Toolkit renders with fewer draw calls than UGUI (batching is automatic)
- UXML/USS workflow enables designers to iterate styling without C# changes
- UI Toolkit Shader Graph (Unity 6.3 feature) available for future visual polish

### Negative
- Smaller tutorial/asset base than UGUI — some patterns must be worked out from docs
- `VisualElement` event system differs from UGUI's `EventSystem` — touch input requires validation

### Neutral
- No `UnityEvent` inspector wiring — all event wiring is code-driven via EventBus

## Risks

| Risk | Probability | Impact | Mitigation |
|------|------------|--------|-----------|
| UI Toolkit touch input issues on iOS/Android in Unity 6.3 | Medium | High | Test on device in first sprint; fall back to UGUI for HUD only if broken |
| `style.translate` compass clamping produces visual artifacts | Low | Low | Use simple `style.left`/`style.top` absolute positioning if translate causes issues |

## Performance Implications

| Metric | Before | Expected After | Budget |
|--------|--------|---------------|--------|
| HUD draw calls | N/A | 1–3 (UI Toolkit batches) | ≤5 |
| HUD CPU/frame | N/A | <0.2ms (event-driven, not polled) | <1ms |
| Memory (UXML + USS) | N/A | ~2MB | <10MB |

## Migration Plan
N/A — greenfield.

**Rollback plan**: Replace `UIDocument` with a `Canvas` + standard UGUI components. `HUDController` logic is unchanged — only the element query methods differ.

## Validation Criteria

- [ ] HUD renders correctly on 375×812 (iPhone SE) and 768×1024 (iPad) screen sizes
- [ ] All HUD elements confined to top 60% of screen — verified by overlaying a test rect on bottom 40%
- [ ] Port compass arrow points to nearest Rescue Port within 5° accuracy
- [ ] Leaderboard updates at most once per 2s (verified with frame-by-frame replay)
- [ ] No `VisualElement.transform` usage in codebase (grep check)
- [ ] Minimum 14pt font on all labels at 375px screen width

## GDD Requirements Addressed

| GDD Document | System | Requirement | How This ADR Satisfies It |
|-------------|--------|-------------|--------------------------|
| `design/gdd/sys-hud.md` | HUD | UI Toolkit (UIDocument); bottom 40% of screen clear for input | UIDocument + USS `#safe-zone` container enforces touch zone |
| `design/gdd/sys-hud.md` | HUD | Port compass: edge-clamped arrow pointing to nearest Rescue Port | Compass VisualElement uses `style.translate` + `style.rotate` for edge-clamped pointing |

## Related
- ADR-003 — EventBus (HUD subscribes to all game event channels)
- ADR-006 — Input abstraction (touch zone below HUD is the input zone)
