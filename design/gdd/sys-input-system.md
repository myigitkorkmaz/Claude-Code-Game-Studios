# Input System

**Game**: Lifeguard.io
**System**: sys-input-system
**Engine**: Unity 6.3 LTS — Unity Input System package
**Last Updated**: 2026-04-20

---

## 1. Overview

The Input System is the unified abstraction layer that translates raw touch and mouse events into normalized steering vectors and action commands consumed by the boat controller. It runs on the client only, never on the server. All game code reads from this system — no direct `Input.GetKey`, `Input.GetAxis`, or legacy input calls are permitted anywhere in the codebase. The system supports single-finger touch on mobile and left-button mouse drag on web, emitting identical output regardless of the source device.

## 2. Player Fantasy

The boat feels responsive and natural whether the player is dragging a thumb on a phone or nudging a mouse across a desktop. There is no learning curve: press and drag toward where you want to go, and the boat follows. The controls feel direct and physical, like steering with your hand rather than operating a joystick.

## 3. Detailed Rules

- **Single input source only**: One touch point is tracked at a time. A second finger touching the screen is ignored entirely. Mouse input is always treated as a single pointer.
- **Drag-to-steer**: The player presses/taps anywhere on the screen, then drags. The direction from press origin to current pointer position defines the desired heading. The boat steers toward this heading continuously while the input is held.
- **Dead zone**: If the distance between press origin and current pointer position is less than **20 px** (device pixels, not world units), the drag is considered inactive and no steering command is issued. This prevents micro-jitter from idle fingers.
- **Magnitude clamping**: Drag distance beyond **120 px** is clamped — full steering authority is reached at 120 px. Distances between 20 and 120 px produce proportional steering intensity (0–100%).
- **Input release**: When the player lifts the finger or releases the mouse button, the boat receives a neutral (zero) steering input and coasts forward at current heading.
- **No tap actions**: There are no tap-to-fire or tap-to-interact bindings. All discrete actions (missile fire, mine drop) are handled by fixed UI buttons rendered in the HUD layer; these emit named action events through the same Input System pipeline.
- **No multi-touch**: Pinch, zoom, rotate gestures are explicitly rejected. A second touch point does not trigger any action.
- **Platform detection**: The system auto-detects the active device scheme at session start (Touchscreen vs. Mouse+Keyboard) and activates the corresponding Input Action Map. Switching mid-session is not supported.

## 4. Formulas

```
drag_vector = pointer_current_position - press_origin_position
drag_distance = length(drag_vector)

if drag_distance < DEAD_ZONE_PX:
    steering_input = Vector2.zero
else:
    clamped_distance = min(drag_distance, MAX_DRAG_PX)
    steering_magnitude = (clamped_distance - DEAD_ZONE_PX) / (MAX_DRAG_PX - DEAD_ZONE_PX)
    steering_input = normalize(drag_vector) * steering_magnitude
```

- `DEAD_ZONE_PX` = 20 (device pixels)
- `MAX_DRAG_PX` = 120 (device pixels)
- `steering_input` is a Vector2 in range [0, 1] per axis, consumed by the Boat Controller

## 5. Edge Cases

- **App focus lost mid-drag**: Input state is cleared on `OnApplicationFocus(false)`. Boat receives zero steering to prevent runaway motion.
- **Pointer warps** (e.g., remote desktop): If drag_distance > 500 px in a single frame, the input is discarded for that frame and the press origin is reset.
- **Orientation change (mobile)**: Screen coordinates are re-normalized after orientation change. Active drag is cancelled and restarted on next touch.
- **UI button overlap**: If the pointer press origin falls within a registered HUD UI button rect, the drag is suppressed — the HUD button takes priority.
- **Zero-size screens / editor Play Mode with no Game View**: System initializes in a degraded state, logs a warning, and emits zero input each frame.

## 6. Dependencies

- **Boat Controller** (`sys-boat-controller`) — consumes `steering_input` each fixed update
- **HUD System** (`sys-hud`) — registers UI button rects to suppress drag when pointer starts on a button
- **Session Manager** (`sys-session-manager`) — input is disabled during lobby, countdown, and results states
- **Unity Input System package** (com.unity.inputsystem ≥ 1.8.0) — mandatory; legacy Input Manager must be disabled in Player Settings

## 7. Tuning Knobs

| Parameter | Default | Range | Notes |
|---|---|---|---|
| `DEAD_ZONE_PX` | 20 | 5–50 | Increase for large-finger mobile, decrease for precision mouse |
| `MAX_DRAG_PX` | 120 | 60–250 | Larger value = subtler steering feel |
| `INPUT_POLL_RATE` | Every FixedUpdate (50 Hz) | 30–120 Hz | Match to physics rate |
| `WARP_THRESHOLD_PX` | 500 | 200–2000 | Discard frame threshold for teleporting pointers |

## 8. Acceptance Criteria

- [ ] Dragging on mobile steers the boat; releasing returns to coast — verified on iOS and Android devices
- [ ] Mouse drag on web (Chrome, Firefox, Safari) produces identical steering output to touch drag at equivalent distances
- [ ] A second simultaneous touch point does not alter the active steering vector
- [ ] A drag starting at less than 20 px travel produces zero steering output (confirmed by unit test)
- [ ] A drag of 120 px or more produces steering_magnitude = 1.0 (confirmed by unit test)
- [ ] No `Input.GetKey`, `Input.GetAxis`, or `Input.GetButton` calls exist anywhere in the codebase (enforced by CI grep check)
- [ ] Input is fully disabled when `SessionManager.State` is not `ActivePlay`
- [ ] HUD buttons receive pointer events without triggering boat steering
