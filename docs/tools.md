---
sidebar:
  order: 4
title: Tool Reference
description: The 52 tools Direktor exposes, the bridge's editor_recover and project_build tools, and the reflection catalog that reaches the rest of Unreal.
---

Direktor exposes up to **52 tools** (43 on UE 5.0, all 52 from UE 5.4), and the `unreal-direktor-mcp` bridge adds two more, `editor_recover` and `project_build`. A tool whose engine plugin is off (for example `niagara`, `pcg`, `input`, `gas` or `sequencer`) is left out of the list until you enable the plugin. A `DeniedTools` list in the project settings can hide a tool, or one action of it, and refuse calls to it. Most take an `action` parameter that selects the operation, so related operations stay grouped under one tool and the tool list stays small. Anything not covered by a dedicated tool is reachable through the [capability catalog](./capability-catalog), which exposes roughly 5,900 reflected Unreal APIs.

Most mutating calls are recorded as one editor undo step, so you can revert your own changes with the `editor` tool (`undo` / `redo` / `history`) or Ctrl+Z. A call that hard-fails self-reverts. Some calls add no undo step: every `asset` action, `level` loads and saves, Blueprint compiles, preview platform changes, `viewport` view mode and show flag changes, and `run_python` side effects.

## Scene & viewport

| Tool | Key actions |
|---|---|
| `actor` | `spawn` (inline `mesh`/`scale`/`material`/`color`), `delete`, `list`, `get_selection`, `set_selection`, `set_transform`, `duplicate`, `get_properties`, `set_property`, `set_material`, `set_color`, `set_mesh`, `attach`, `detach`, `set_folder`, `set_label`, `set_tags`, `get_bounds`, `place_on`, `check_contacts`. Property paths reach through struct fields and array elements, and reads take `world: editor|pie|auto` to target the play world |
| `viewport` | `get_info`, `set_camera`, `frame_actor`, `screenshot` (waits for rendering, returns the PNG inline; `wait_for_render`, `wait_timeout_s`, `return_image`; `camera`, `camera_actor`, `isolate`, `asset` and `asset_editor` capture without moving the level viewport; it can draw annotations), `read_screenshot`, `focus`, `set_view_mode` (lit, unlit, wireframe and others), `set_show_flag` |
| `level` | `load`, `new`, `new_from_template` (each takes `discard_unsaved` to drop unsaved changes), `save`, `save_all` (both take `make_writable`), `save_as`, `set_current`, `info`, `list`, `build_lighting`, `add_sublevel`, `set_visibility`, `get_world_settings`, `set_world_settings` |
| `play` | `start` (Play In Editor), `simulate`, `stop`, `status`, `game_view`, `preflight` |

## Assets & content

| Tool | Key actions |
|---|---|
| `asset` | `list` (`name_filter`, `fields: "compact"`, paged with `offset` / `next_offset`), `text` (an asset's text and string properties with their property paths, paged), `create` (runs the New Asset factory), `import`, `import_uasset_pack`, `reimport`, `delete`, `rename`, `move`, `duplicate`, `create_directory`, `get_metadata`, `save`, `save_all`, `save_current_level`, `exists`, `find_referencers`, `get_properties`, `set_property`, `source_control` (`status`, `check_out`, `add`, `revert`; it never logs in) |
| `content_pack` | `list`, `install`, `verify` — install engine Feature/Content Packs (`.upack`) with a completeness check |
| `redirectors` | `list`, `fixup`: resolve the ObjectRedirector stubs left by rename/move. `fixup` loads and resaves the referencers itself, so no modal report opens |
| `mesh` | `info` (triangles and vertices per LOD, Nanite figures and bounds for static and skeletal meshes; up to 200 `paths`, paged), `add_collision`, `add_convex_collision`, `remove_collision`, `set_nanite`, `set_material`, `set_lods`, `add_socket`, `remove_socket` |
| `material` | `create`, `create_instance`, `set_instance_parameter`, `list_parameters`, `author_graph` (materials and Material Functions), `read_graph`, `compile_status`, `pbr_from_textures`, `set_usage`, `set_collection` (Material Parameter Collections) |
| `texture` | `info`, `create` (solid/gradient/checker/noise), `normal_from_height`, `channel_pack` |
| `physics` | `create`, `info` |
| `geometry` | primitives, grids, booleans, `to_static_mesh`, plus mesh editing (`deform`, `remesh`, `auto_uv`) — GeometryScript, UE 5.4+ |
| `skeletal_mesh` | `create_from_static_mesh` — UE 5.4+ |
| `merge` | `actors` — bake several actors' static meshes into one to cut draw calls |

## Blueprints & types

| Tool | Key actions |
|---|---|
| `blueprint` | `inspect`, `create` (normal, interface, function library or macro library), `create_anim_blueprint`, `get_state_machines`, `edit_state_machine`, `add_state_machine`, `add_blend`, `create_variable`, `delete_variable`, `set_variable_meta` (including replication), `add_function`, `compile`, `validate_graph`, `reparent`, `add_node`, `connect_pins`, `apply_graph`, and more. Interfaces: `implement_interface`, `remove_interface`, `list_interfaces`. Signatures: `list_functions`, `describe_function`, `add_parameter`, `remove_parameter`, `set_parameter`, `set_function_flags`, `add_dispatcher`, `remove_dispatcher`. Nodes and pins: `edit_node`, `add_pin`, `remove_pin`. Timelines: `get_timeline`, `set_timeline`. Class defaults and components: `list_components`, `get_defaults`, `set_defaults` (instanced object slots too) |
| `component` | `add`, `list`, `remove` (actor-instance and Blueprint-class) |
| `user_type` | `create_struct`, `add_field`, `create_enum`, `add_value`, `inspect`, `remove_field`, `remove_value` |
| `datatable` | `create`, `import_csv`, `import_json`, `list_rows`, `get_row`, `add_row`, `update_row`, `remove_row`, `rename_row` |
| `widget` | `create` (takes `parent_class`), `list_tree`, `add_widget`, `remove_widget`, `set_property`, `get_properties`, `compile`, slot layout (`get_slot`, `set_slot`, `move_widget`, `wrap_widget`, `unwrap_widget`, `replace_widget`), `preview`, animations, property bindings, and event handlers (UMG) |

## Animation, cinematics & audio

| Tool | Key actions |
|---|---|
| `animation` | `info`, notifies, curves, sync markers; `create_blendspace`, `create_blendspace_1d`, `get_blendspace`, blend space samples and axes (`add_sample`, `move_sample`, `remove_sample`, `set_axis`); `create_montage`, `get_montage`, montage sections and slots |
| `sequencer` | `create`, `info`, `add_possessable`, `add_spawnable`, `set_playback_range`, `add_transform_keyframe`; tracks, sections, keys and camera cuts: `list_tracks`, `add_track`, `remove_track`, `add_section`, `set_section`, `remove_section`, `list_keys`, `set_keys`, `remove_keys`, `add_camera_cut` |
| `movie_render` | `queue`, `list`, `remove`, `start`, `status` and `cancel` for Movie Render Queue jobs (needs the Movie Render Queue plugin) |
| `metasound` | `create_source` (UE 5.3+) |
| `audio` | `create_sound_class`, `create_sound_mix`, `create_attenuation`, `spawn_ambient_sound` |
| `niagara` | `create_system`, `add_emitter`, `add_module`, `list_emitters`, `inspect` (emitters, renderers and module stacks), `particle_counts` (live counts per emitter). Stack editing: `get_module_inputs`, `set_module_input`, `set_module_enabled`, `remove_module`, `remove_emitter`, user parameters (`list_user_parameters`, `add_user_parameter`, `set_user_parameter`, `remove_user_parameter`) and renderers (`add_renderer`, `set_renderer`, `remove_renderer`). UE 5.3+ |

## Gameplay systems

| Tool | Key actions |
|---|---|
| `gas` | `create_ability`, `create_effect`, `create_cue`, `add_ability_system_component` (needs the GameplayAbilities plugin) |
| `ai` | `create_blackboard`, `add_blackboard_key`, `create_behavior_tree`, `create_ai_controller` |
| `behavior_tree` | `inspect`; `author` (UE 5.3+) — build the node graph from a spec |
| `networking` | `get` and `set` actor replication settings, `flush_dormancy` |
| `perception` | `add_stimuli_source`, `configure_perception`, `info` (UE 5.1+) |
| `eqs` | `list`, `inspect`, `create` an EnvQuery (generator + tests) |
| `gameplay_tags` | `list`, `add`, `rename`, `remove`, `find_referencers` |

## World generation & input

| Tool | Key actions |
|---|---|
| `foliage` | `scatter`, `add`, `list`, `clear`, `create_foliage_type`, `create_biome` (UE 5.1+) |
| `spline` | `create`, `add_point`, `set_point`, `remove_point`, `set_type`, `info`, `scatter_meshes` (UE 5.1+) |
| `volume` | `create` (trigger/blocking/postprocess/nav_bounds/kill_z/audio/physics/pain), `list_kinds` |
| `landscape` | `list`, `create`, `sculpt`, `paint`, `sample`, `export_heightmap`, `import_heightmap`. Each write is one undo step with a readback |
| `pcg` | `scatter_macro`, `scatter_along_spline`, `create_graph`, `edit_graph`, `read_graph`, `list_node_types`, `describe_node_type`, `validate`, `instance`, `generate`, `cleanup` (UE 5.4+, needs the PCG plugin) |
| `input` | `create_action`, `create_context`, `map_key`, `unmap_key`, `list_mappings`, `get_action`, `set_action`, and list, add, set and remove for triggers and modifiers (`list_triggers`, `add_modifier` and so on). Enhanced Input, UE 5.1+ |

## Build, review & system

| Tool | Key actions |
|---|---|
| `package` | `build`, `status` |
| `build` | navmesh, HLOD, geometry, texture streaming, lighting, and more (the editor Build menu), plus `live_coding`, `live_coding_result`, `run_tests` and `test_results` |
| `asset_editor` | `open`, `focus`, `close`, `close_all`, `list` |
| `settings` | `list_classes`, `describe`, `get`, `set` (Project Settings + Editor Preferences), `set_plugin` (enable or disable a plugin) |
| `review` | `list_packs`, `get_pack`, `project_snapshot` (architecture review packs), `validate`, `map_check` (also finds meshes that float, sink or sit buried in another mesh), `nav_check` |
| `flow` | `run`, `run_saved`, `list`: multi-step workflows with best-effort rollback, `$ref`, `for_each`, `keep` and a summary result |
| `editor` | `undo` (reverts only Direktor's own steps unless you pass `include_others`), `redo`, `history`, `context`, `status` (what the editor is doing right now), `wait_idle`, `diagnostics` (crash reports, and stalls on 5.3+), `dialogs` and `respond_dialog` (through the bridge), `released_call`, `discard_package`, and preview platform actions `list_preview_platforms`, `get_preview_platform`, `set_preview_platform`, `disable_preview_platform` (UE 5.1+) |
| `capability` | `search` (the default), `describe`, `describe_class`, `invoke`, `list_categories`. See [Capability Catalog](./capability-catalog) |
| `docs` | `list`, `search`, `read` |
| `log` | `read` (filter by `severity` and a literal `pattern`), `message_log` (Message Log pages and their messages, filtered by severity) |
| `perf` | `audit`; Unreal Insights tracing: `trace_start`, `trace_stop`, `trace_pause`, `trace_resume`, `trace_status`, `trace_bookmark` (5.1+) |
| `editor_utility` | `list` and `run` Editor Utility Widgets / Blutilities |
| `run_python` | run arbitrary Python (opt-in). Python can call other tools with `import direktor`. See [Python & Console](./python) |
| `run_console_command` | pass a command to the UE console; `target` is `auto` (the default: the play session while one runs, else the editor), `editor` or `pie`. See [Python & Console](./python) |
| `project_build` | bridge only: compiles the bound project's C++ with the engine's `Build.bat` while its editor is closed, and returns compiler errors with file and line. `start`, `result` and `cancel` |
| `editor_recover` | bridge only: force-closes a crashed (or, with `allow_hung: true`, long-hung) editor and relaunches the same project. Needs `confirm: true` and the editor's `pid`, and loses unsaved work, so an agent should run it only after you agree. See [Troubleshooting](./troubleshooting#the-editor-is-busy-hung-or-crashed) |

## Discovering tools at runtime

You rarely need to memorize any of this. Ask your AI client what it can do, or have it call:

- `docs(action="search", query="...")` to find a how-to or composition recipe.
- `capability(action="search", query="...")` to reach any reflected Unreal API that isn't a first-class tool.

## Bulk operations

Many per-item actions accept an **array parameter** that runs the whole batch in one call — `actor` spawn/delete/set_transform, `asset` move/delete, `blueprint` create_variable, `user_type` add_field, and more. The target level or asset is resolved and saved once instead of per item, which is faster and avoids redundant saves. The array form is additive: pass the array instead of the singular parameters.
