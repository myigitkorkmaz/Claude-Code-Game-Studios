# Godot — Current Best Practices

*Last verified: 2026-04-14 | Engine: Godot 4.6*

Practices that are **new or changed** since the LLM's training data (~4.3).
These supersede any contradictory patterns the model may suggest.

---

## GDScript

### Always use static typing
Godot 4.6 enforces and optimizes typed GDScript significantly. The model may
suggest untyped code from older patterns — always type everything:

```gdscript
# Correct in 4.6:
var health: int = 100
var subject_name: StringName = &"unknown"
func take_damage(amount: int) -> void:
    health -= amount

# Avoid (untyped — valid but slower and less safe):
var health = 100
func take_damage(amount):
    health -= amount
```

### Use StringName for identifiers that are looked up repeatedly
Animation names, group names, signal names, input action names — these are
checked frequently and benefit from StringName's O(1) comparison:

```gdscript
# Correct:
const ANIM_IDLE: StringName = &"idle"
const ANIM_BLINK_FAST: StringName = &"blink_fast"
const GROUP_SUBJECT: StringName = &"subject"

animation_player.current_animation = ANIM_IDLE
add_to_group(GROUP_SUBJECT)
```

### Use @abstract for base classes (new in 4.5)
```gdscript
@abstract class SubjectBase:
    @abstract func get_verdict_weight() -> float:
        pass
```

### Use variadic args where appropriate (new in 4.5)
```gdscript
func log_event(event: String, ...args) -> void:
    print(event, args)
```

---

## AnimationPlayer (updated in 4.6)

```gdscript
# Correct in 4.6 — use StringName for all animation references:
@onready var anim_player: AnimationPlayer = $AnimationPlayer

func play_tell(tell_name: StringName) -> void:
    anim_player.current_animation = tell_name

func get_active_animations() -> Array[StringName]:
    return anim_player.get_queue()  # Returns Array[StringName] in 4.6

# Connect to signal — note StringName parameter:
func _ready() -> void:
    anim_player.current_animation_changed.connect(_on_animation_changed)

func _on_animation_changed(name: StringName) -> void:
    print("Animation changed to: ", name)
```

---

## FileAccess (updated in 4.4+)

All `store_*` methods now return `bool`. Always check the return value:

```gdscript
func save_day_state(path: String, data: Dictionary) -> bool:
    var file := FileAccess.open(path, FileAccess.WRITE)
    if not file:
        push_error("Cannot open file for writing: ", path)
        return false

    if not file.store_var(data):
        push_error("Failed to write day state to: ", path)
        return false

    return true
```

---

## Scene Structure for Mode Switching (PROTOCOL-specific)

PROTOCOL uses three distinct game modes. The recommended Godot 4.6 pattern:

```gdscript
# GameManager.gd (Autoload singleton)
enum GameMode { FREE_ROAM, INSPECTION, INTERROGATION, BERSERK_EVENT }

var current_mode: GameMode = GameMode.FREE_ROAM
var _loaded_scene: Node = null

const SCENE_PATHS: Dictionary = {
    GameMode.FREE_ROAM: "res://scenes/world/FreeRoamWorld.tscn",
    GameMode.INSPECTION: "res://scenes/booth/InspectionBooth.tscn",
    GameMode.INTERROGATION: "res://scenes/booth/InterrogationRoom.tscn",
    GameMode.BERSERK_EVENT: "res://scenes/events/BerserkEvent.tscn",
}

func switch_mode(new_mode: GameMode) -> void:
    if _loaded_scene:
        _loaded_scene.queue_free()

    var scene: PackedScene = load(SCENE_PATHS[new_mode])
    _loaded_scene = scene.instantiate()
    add_child(_loaded_scene)
    current_mode = new_mode
    mode_changed.emit(new_mode)

signal mode_changed(mode: GameMode)
```

---

## TileMap for Isometric World

Use `rendering_quadrant_size` (not the old `cell_quadrant_size`):

```gdscript
# Correct in 4.6:
@onready var tile_map: TileMap = $TileMap

func setup_isometric_world() -> void:
    tile_map.rendering_quadrant_size = 16  # was cell_quadrant_size in older versions
```

For isometric TileMap setup in 4.6, use `TileSet` with isometric tile shape:
- `TileSet.tile_shape = TileSet.TILE_SHAPE_ISOMETRIC`
- `TileSet.tile_layout = TileSet.TILE_LAYOUT_DIAMOND_DOWN`

---

## Navigation for NPC Movement (4.1+ API)

```gdscript
# Correct in 4.6 — use property, not set_velocity():
@onready var nav_agent: NavigationAgent2D = $NavigationAgent2D

func _physics_process(delta: float) -> void:
    if nav_agent.is_navigation_finished():
        return

    var next_pos: Vector2 = nav_agent.get_next_path_position()
    var direction: Vector2 = (next_pos - global_position).normalized()
    var desired_velocity: Vector2 = direction * MOVE_SPEED

    # Correct in 4.1+:
    nav_agent.velocity = desired_velocity  # NOT set_velocity()

    # Use split time horizons (4.1+):
    nav_agent.time_horizon_agents = 1.5
    nav_agent.time_horizon_obstacles = 0.5
```

---

## Physics — Jolt (Default in 4.6)

Jolt is now the default physics engine for new 3D projects. For PROTOCOL
(a 2D game), this has minimal impact — 2D physics uses a separate system.
If creating 3D elements, be aware:
- Jolt has different behavior for some edge cases vs. Godot Physics
- Joint constraints behave differently
- Existing 3D projects migrating from pre-4.6 should test physics behavior

For 2D (PROTOCOL's primary case): no changes — 2D physics engine is unchanged.

---

## Rendering — Compatibility Renderer for 2D Pixel Art

For PROTOCOL's 2D pixel art style, always use the **Compatibility renderer**:
- Project Settings → Rendering → Renderer → Compatibility
- This gives the widest hardware support and best performance for 2D

Viewport settings for pixel-perfect rendering:
```
Project Settings:
  display/window/stretch/mode = "canvas_items"
  display/window/stretch/aspect = "keep"
  rendering/textures/canvas_textures/default_texture_filter = "Nearest"
```

---

## Glow (Changed behavior in 4.6)

Glow now blends **before tonemapping** by default (Screen mode). For
PROTOCOL's neon aesthetic:
- Test all glow effects after initial setup — they will look different
- Environment glow settings are in `WorldEnvironment > Environment > Glow`
- The `Screen` blend mode is the new default — calibrate neon intensity here
- Old projects migrating to 4.6 may need to reduce glow intensity slightly

---

## Accessibility (4.5+)

Godot 4.5 introduced AccessKit integration. For PROTOCOL's UI:
- Screen reader support is automatic if Control nodes have proper names
- Set `Control.tooltip_text` on interactive elements
- Use semantic node names (not `Label3`, `Button7`)
- `Control.grab_focus(hide_focus: bool)` — pass `true` to hide focus ring
  for mouse-driven interactions, `false` (default) for keyboard navigation
