# Godot — Breaking Changes

*Last verified: 2026-04-14 | Engine: Godot 4.6*
*Sources: Official migration guides, raulsntos breaking-changes gist*

> **How to use**: Before implementing any system, search for the class or
> method name here. If it appears, use the updated API. LLM training covers
> up to ~4.3 — anything listed here may be wrong in generated code.

---

## 4.5 → 4.6

### AnimationPlayer (HIGH relevance — PROTOCOL body language system)

| Property / Method / Signal | Change |
|----------------------------|--------|
| `assigned_animation` | Type: `String` → `StringName` |
| `autoplay` | Type: `String` → `StringName` |
| `current_animation` | Type: `String` → `StringName` |
| `get_queue()` return type | `PackedStringArray` → `Array[StringName]` |
| `current_animation_changed` signal `name` param | `String` → `StringName` |

> **PROTOCOL note**: All animation name references must use StringName literals.
> Pattern: `animation_player.current_animation = &"blink_fast"` (note the `&` prefix)

### FileAccess

| Method | Change |
|--------|--------|
| `create_temp()` `mode_flags` param | Type: `int` → `FileAccess.ModeFlags` |
| `get_as_text()` | `skip_cr` parameter removed |

### Control / GUI

| Method / Property | Change |
|-------------------|--------|
| `Control.grab_focus()` | Added optional `hide_focus` parameter |
| `Control.has_focus()` | Added optional `ignore_hidden_focus` parameter |
| `Control.pivot_offset_ratio` | New property added (normalized 0–1 range) |
| `LineEdit.edit()` | Added optional `hide_focus` parameter |
| `SplitContainer.clamp_split_offset()` | Added optional `priority_index` parameter |
| `FileDialog.add_filter()` | Added optional `mime_type` parameter |

### EditorFileDialog (editor tooling only)

| Old API | New API |
|---------|---------|
| `add_side_menu()` | **Removed** |
| Most `EditorFileDialog` methods/properties/signals | Moved to base `FileDialog` class |

### Networking

| Old API | New API |
|---------|---------|
| `StreamPeerTCP.disconnect_from_host()` | Moved to `StreamPeerSocket` base class |
| `StreamPeerTCP.get_status()` | Moved to `StreamPeerSocket` base class |
| `StreamPeerTCP.poll()` | Moved to `StreamPeerSocket` base class |
| `TCPServer.is_connection_available()` | Moved to `SocketServer` base class |
| `TCPServer.is_listening()` | Moved to `SocketServer` base class |
| `TCPServer.stop()` | Moved to `SocketServer` base class |

### 3D Bone / SpringBone

| Old return type | New return type |
|-----------------|-----------------|
| `SpringBoneSimulator3D.BoneDirection` | `SkeletonModifier3D.BoneDirection` |
| `SpringBoneSimulator3D.RotationAxis` | `SkeletonModifier3D.RotationAxis` |

### Changed Defaults

| Setting | Old Default | New Default |
|---------|-------------|-------------|
| Physics engine (new 3D projects) | Godot Physics | **Jolt Physics** |
| Renderer on Windows (new projects) | Vulkan | **Direct3D 12** |
| Editor theme | Classic | **Modern** |
| Glow blending | After tonemapping | **Before tonemapping** (Screen mode) |

> **PROTOCOL note**: Glow rework affects the neon cyberpunk aesthetic.
> Test all glow/environment settings explicitly — visual results differ from 4.5.

### Scene File Format

| Change | Notes |
|--------|-------|
| `load_steps` no longer written | Backwards/forwards compatible with 4.5 |
| Unique node IDs now saved | Prevents reference breakage on rename/move |
| Project upgrade required | Run **Project > Tools > Upgrade Project Files** |

---

## 4.4 → 4.5

*Migration guide: https://docs.godotengine.org/en/4.6/tutorials/migrating/upgrading_to_godot_4.5.html*

### GDScript Language

| Feature | Change |
|---------|--------|
| `@abstract` annotation | New — classes and methods can now be abstract |
| Variadic arguments | New — functions can accept `...args` |

### Rendering

| Feature | Change |
|---------|--------|
| Shader baker | New tool for baking shader variants |
| SMAA anti-aliasing | New option available |

---

## 4.3 → 4.4

### FileAccess — All `store_*` methods (HIGH relevance — PROTOCOL save/load)

| Method | Change |
|--------|--------|
| `store_8()` | Return type: `void` → `bool` |
| `store_16()` | Return type: `void` → `bool` |
| `store_32()` | Return type: `void` → `bool` |
| `store_64()` | Return type: `void` → `bool` |
| `store_float()` | Return type: `void` → `bool` |
| `store_double()` | Return type: `void` → `bool` |
| `store_string()` | Return type: `void` → `bool` |
| `store_line()` | Return type: `void` → `bool` |
| `store_buffer()` | Return type: `void` → `bool` |
| `store_var()` | Return type: `void` → `bool` |

> **Pattern**: `if not file.store_string(data): push_error("Write failed")`

### Rendering

| API | Change |
|-----|--------|
| Shader texture parameters | Type: `Texture2D`/`Cubemap` → base `Texture`/`TextureLayered` |
| `RenderingDevice.draw_list_begin()` | Added `breadcrumb`, removed other params |
| Particle `restart()` | Added optional `keep_seed` parameter |

### Editor

| Old | New |
|-----|-----|
| `EditorSceneFormatImporterFBX` | `EditorSceneFormatImporterFBX2GLTF` |

---

## 4.2 → 4.3

### Animation

| API | Change |
|-----|--------|
| `Skeleton3D.add_bone()` | Return type: `void` → `int32` |
| `Skeleton3D.bone_pose_updated` signal | Replaced by `skeleton_updated` |

### Navigation

| Old API | New API |
|---------|---------|
| `NavigationRegion2D.avoidance_layers` | Removed |
| `NavigationRegion2D.constrain_avoidance` | Removed |

### GDExtension

| Old API | New API |
|---------|---------|
| `GDExtension.close_library()` | Use `GDExtensionManager` |
| `GDExtension.initialize_library()` | Use `GDExtensionManager` |
| `GDExtension.open_library()` | Use `GDExtensionManager` |

---

## 4.1 → 4.2

### AnimationPlayer (Major refactor — GH-80813)

Properties moved/renamed in `AnimationMixer` base class:

| Old property | New property |
|--------------|--------------|
| `method_call_mode` | `callback_mode_method` |
| `playback_active` | `active` |
| `playback_process_mode` | `callback_mode_process` |
| `AnimationTree.tree_root` type | `AnimationNode` → `AnimationRootNode` |

### TileMap (PROTOCOL isometric world)

| Old | New |
|-----|-----|
| `TileMap.cell_quadrant_size` | `TileMap.rendering_quadrant_size` |

### GraphEdit

| Old | New |
|-----|-----|
| `arrange_nodes_button_hidden` | `show_arrange_button` |
| `snap_distance` | `snapping_distance` |
| `use_snap` | `snapping_enabled` |

---

## 4.0 → 4.1

### Navigation (Major refactor — GH-69988)

| Old API | New API |
|---------|---------|
| `NavigationAgent2D/3D.set_velocity()` | Use `velocity` property instead |
| `NavigationAgent3D.agent_height_offset` | `path_height_offset` |
| `NavigationAgent3D.ignore_y` | Removed |
| `time_horizon` | Split: `time_horizon_agents` + `time_horizon_obstacles` |
| `NavigationObstacle2D/3D.get_rid()` | `get_agent_rid()` |
| `NavigationServer2D/3D.agent_set_callback()` | `agent_set_avoidance_callback()` |
| `NavigationServer2D/3D.agent_set_target_velocity()` | Removed |

> **PROTOCOL note**: If using NavigationAgent2D for NPC/subject movement in
> the isometric free-roam world, use the 4.1+ API exclusively.

### Animation

| API | Change |
|-----|--------|
| `AnimationNode._process()` | Added mandatory `test_only` param — **breaks GDScript subclasses** |
| `PathFollow2D.lookahead` | Property removed |

### Physics

| API | Change |
|-----|--------|
| `Area2D.priority` / `Area3D.priority` | Type: `float` → `int` |

### Core

| API | Change |
|-----|--------|
| `Object.get_meta_list()` | Return: `PackedStringArray` → `Array[StringName]` |
| `WorkerThreadPool.wait_for_task_completion()` | Return: `void` → `Error` |
| `Node.NOTIFICATION_NODE_RECACHE_REQUESTED` | Removed |
