# Godot — Deprecated APIs

*Last verified: 2026-04-14 | Engine: Godot 4.6*

> If an agent suggests any API in the "Deprecated / Old" column, it MUST
> be replaced with the "Use Instead" equivalent before code is written.
> These are verified replacements — not guesses.

---

## Animation

| Deprecated / Old | Use Instead | Since |
|------------------|-------------|-------|
| `AnimationPlayer.method_call_mode` | `AnimationPlayer.callback_mode_method` | 4.2 |
| `AnimationPlayer.playback_active` | `AnimationPlayer.active` | 4.2 |
| `AnimationPlayer.playback_process_mode` | `AnimationPlayer.callback_mode_process` | 4.2 |
| `AnimationTree.tree_root` (type `AnimationNode`) | Type is now `AnimationRootNode` | 4.2 |
| `AnimationNode._process()` without `test_only` | Add mandatory `test_only: bool` parameter | 4.1 |
| `AnimationPlayer.current_animation = "string"` | `current_animation = &"string"` (StringName) | 4.6 |
| `AnimationPlayer.assigned_animation = "string"` | `assigned_animation = &"string"` (StringName) | 4.6 |
| `Skeleton3D.bone_pose_updated` signal | `skeleton_updated` signal | 4.3 |
| `Skeleton3D.add_bone()` (void return) | Now returns `int32` — check return value | 4.3 |

---

## Navigation

| Deprecated / Old | Use Instead | Since |
|------------------|-------------|-------|
| `NavigationAgent2D.set_velocity(v)` | Set `NavigationAgent2D.velocity = v` | 4.1 |
| `NavigationAgent3D.agent_height_offset` | `NavigationAgent3D.path_height_offset` | 4.1 |
| `NavigationAgent3D.ignore_y` | Removed — no replacement | 4.1 |
| `time_horizon` (single property) | `time_horizon_agents` + `time_horizon_obstacles` | 4.1 |
| `NavigationObstacle2D.get_rid()` | `get_agent_rid()` | 4.1 |
| `NavigationServer2D.agent_set_callback()` | `agent_set_avoidance_callback()` | 4.1 |
| `NavigationRegion2D.avoidance_layers` | Removed — no replacement | 4.3 |
| `NavigationRegion2D.constrain_avoidance` | Removed — no replacement | 4.3 |

---

## TileMap (PROTOCOL isometric world)

| Deprecated / Old | Use Instead | Since |
|------------------|-------------|-------|
| `TileMap.cell_quadrant_size` | `TileMap.rendering_quadrant_size` | 4.2 |

---

## FileAccess (PROTOCOL save/load)

| Pattern | Correct Pattern | Since |
|---------|-----------------|-------|
| `file.store_string(data)` (ignore return) | `if not file.store_string(data): push_error(...)` | 4.4 |
| `file.store_var(data)` (ignore return) | `if not file.store_var(data): push_error(...)` | 4.4 |
| `FileAccess.create_temp(FileAccess.READ)` | `FileAccess.create_temp(FileAccess.ModeFlags.READ)` | 4.6 |
| `file.get_as_text(skip_cr)` | `file.get_as_text()` — `skip_cr` param removed | 4.6 |

---

## Rendering / Shaders

| Deprecated / Old | Use Instead | Since |
|------------------|-------------|-------|
| Shader param type `Texture2D` (as uniform) | Base `Texture` type | 4.4 |
| Shader param type `Cubemap` (as uniform) | Base `TextureLayered` type | 4.4 |
| `view_matrix` / `inv_view_matrix` as `mat4` in GLSL | Now `mat3x4` — transpose operations required | 4.6 |

---

## GDExtension

| Deprecated / Old | Use Instead | Since |
|------------------|-------------|-------|
| `GDExtension.close_library()` | `GDExtensionManager` | 4.3 |
| `GDExtension.initialize_library()` | `GDExtensionManager` | 4.3 |
| `GDExtension.open_library()` | `GDExtensionManager` | 4.3 |

---

## Editor (tool scripts / plugins only)

| Deprecated / Old | Use Instead | Since |
|------------------|-------------|-------|
| `EditorSceneFormatImporterFBX` | `EditorSceneFormatImporterFBX2GLTF` | 4.4 |
| `EditorFileDialog.add_side_menu()` | Removed — no replacement | 4.6 |
| `EditorInterface` (extends `Node`) | Now extends `Object` | 4.2 |
| `AnimationTrackEditPlugin` type | Removed | 4.1 |

---

## Physics

| Deprecated / Old | Use Instead | Since |
|------------------|-------------|-------|
| `Area2D.priority` as `float` | Now `int` — cast explicitly | 4.1 |
| `Area3D.priority` as `float` | Now `int` — cast explicitly | 4.1 |
| `PhysicsShapeQueryParameters3D.motion` as `Vector2` | Now `Vector3` | 4.3 |

---

## Core

| Deprecated / Old | Use Instead | Since |
|------------------|-------------|-------|
| `Object.get_meta_list()` → `PackedStringArray` | Now returns `Array[StringName]` | 4.1 |
| `Node.NOTIFICATION_NODE_RECACHE_REQUESTED` | Removed | 4.1 |
| `WorkerThreadPool.wait_for_task_completion()` (void) | Now returns `Error` — check it | 4.1 |
| `PathFollow2D.lookahead` | Removed | 4.1 |

---

## StringName Literals Quick Reference

In Godot 4.6, many properties that accepted `String` now require or prefer
`StringName`. Use the `&` prefix for StringName literals in GDScript:

```gdscript
# OLD (String) — may cause type warnings in 4.6:
animation_player.current_animation = "walk"

# NEW (StringName) — correct in 4.6:
animation_player.current_animation = &"walk"

# For dynamic names, convert explicitly:
var anim_name: StringName = StringName(some_string_variable)
animation_player.current_animation = anim_name
```
