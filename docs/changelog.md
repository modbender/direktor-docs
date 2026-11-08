---
sidebar:
  order: 10
title: Changelog
description: What changed in each Direktor release, starting with 0.3.0. Direktor 1.0.0 is out of beta.
---

## 1.0.0

Released as plugin 1.0.0 and `unreal-direktor-mcp` bridge 1.0.0. It supports Unreal Engine 5.0 to 5.8 in the Windows editor.

Direktor is out of beta. From 1.0, a removed or renamed response field or a changed error code waits for a 2.0.

If an agent prompt or script depends on how 0.3.0 answered, read [Changed behaviour](#changed-behaviour) first.

### Highlights

- `landscape` can create a landscape, sculpt it, paint a layer and sample heights and weights. Each edit is one undo step and reads back what landed.
- Through the bridge, `editor(dialogs)` describes the open modal dialog and `editor(respond_dialog)` presses a named button. Destructive buttons need `allow_destructive`.
- `flow` gains `$ref`, `for_each`, `keep` and a summary result, and checks the whole flow before it runs anything. `run_python` can call tools with `import direktor`.
- `review(map_check)` finds static meshes that float, sink or sit buried in another mesh. Calls that move or spawn actors name the ones they left misplaced.
- `capability` and `actor` reads can target the play world, and Python tools read the play world instead of answering "not found".
- A user-only `DeniedTools` list hides a tool, or one action of it, from agents and refuses calls to it.
- The `docs` tool serves every shipped and project skill as `skill/<name>`, and the connect-time instructions list them.
- The bridge's new `project_build` compiles the bound project's C++ with the editor closed and returns compiler errors with file and line.

### New

#### Tools

- `landscape`: `create`, `sculpt`, `paint` and `sample`. Writes name unloaded World Partition cells. Before UE 5.5, `create` refuses a layer the material does not name with `LAYER_NOT_IN_MATERIAL`.
- `gameplay_tags` (new): list, add, rename with a redirect, remove and `find_referencers`. A remove is refused while assets reference the tag unless you pass `force`.
- `movie_render` (new, needs the Movie Render Queue plugin): queues, starts, watches and cancels Movie Render Queue jobs. While a render runs, play, sequencer writes and map, travel and quit console commands refuse with `RENDER_RUNNING`.
- `sequencer`: tracks, sections, keys on any channel and camera cuts. Keys now go through each section's channel proxy; the old Python tool wrote pitch into roll.
- `datatable`: `get_row`, `add_row`, `update_row`, `remove_row` and `rename_row`, one undo step each and read back.

#### Existing tools

- `asset`: `reimport`, `source_control` (`status`, `check_out`, `add`, `revert`; it never logs in), native `rename` and `move` with readback, `get_properties`, `get_metadata` over several `paths`, and `create` through the New Asset factory.
- `blueprint`: animation state machine reads and edits (`get_state_machines`, `edit_state_machine`), and instanced object slots in `set_defaults` and `asset(set_property)`.
- `widget`: slot layout and tree edits (`get_slot`, `set_slot`, `move_widget`, `wrap_widget`, `unwrap_widget`, `replace_widget`), `preview`, `create` with `parent_class`, and a `properties` batch in `set_property`.
- `niagara` (5.3+): stack editing for module inputs, user parameters and renderers, and removing or toggling modules and emitters.
- `pcg` (5.4+): `edit_graph` on an existing graph, and a `generate` that can wait.
- `material`: `author_graph` also authors Material Functions, `read_graph` reads functions and collections, and `set_collection` edits Material Parameter Collections.
- `input` (5.1+): `get_action`, `set_action`, and list, add, set and remove for triggers and modifiers.
- `animation`: montage sections and slots, and blend space samples and axes, are native.
- `level`: `get_world_settings`, `set_world_settings` and `save_as`.
- `mesh` and `texture`: `mesh(info)` adds bones, sockets and a Nanite gate, and `texture` gains `info`.
- `review`: `nav_check` answers navmesh path and reachability queries.
- `build`: `live_coding` and `run_tests`, with compiler diagnostics and per-test results.
- `settings(set_plugin)` enables or disables plugins. It refuses plugins that open a network listener or run Python.
- `viewport(screenshot)` takes `camera`, `camera_actor`, `isolate`, `asset` and `asset_editor` without moving the level viewport, and can draw annotations.
- `editor(undo)` reverts only Direktor's own steps unless you pass `include_others`.
- Actor, component and asset properties can be read and written by path through struct fields and array elements.
- `capability(describe_class)` pages a class's editable properties, `docs(read)` reads long docs by section, and `log(read)` filters by `severity` and a literal `pattern`.
- Project tool packs load from `<Project>/Direktor/Tools` and skills from `<Project>/Direktor/Skills`.

### Changed behaviour

These changes can break a prompt or script written against 0.3.0.

#### Breaking responses

- `widget(set_property)` responses no longer include `property`. Read `written`.
- `settings(set)` responses no longer include `property`, `value` or `redacted`. Read `written`.

#### Refusals that used to run

- `editor(undo)` refuses a step Direktor did not record with `NOT_DIREKTOR_TRANSACTION`. Pass `include_others` to undo it. In 0.3.0 it could undo a user's edit made since your call.
- `asset` `rename` and `move` now save the asset and its referencers, and refuse an open map (`MAP_OPEN`) or a World Partition map (`WORLD_PARTITION_MAP`).
- `add_state_machine` refuses a `rule` value other than the documented ones. It used to build an always rule.
- The console refuses `MAP LOAD`, `IMPORTADD`, `REBUILD`, `BRUSH LOAD`, `BUILDPATHS` and `BUILDLIGHTING` inside an open transaction (`TRANSACTION_ACTIVE`), a command that would unload Direktor (`SELF_UNLOAD`), and `RebuildVolumes` during play.
- Ambiguous actor references are refused.
- `widget` `add_widget`, `wrap_widget` and `replace_widget` apply the designer's rename rule. A name the parent binds to an incompatible class is refused with `BIND_WIDGET_WRONG_CLASS`.
- `merge` refuses a string or bool in `wait_seconds` with `INVALID_ARGS`.
- `asset_editor` and `niagara(add_module)` refuse an unmounted path before loading it.
- `redirectors(fixup)` loads and resaves referencers itself, so the engine's modal report no longer opens. References are never nulled.
- A selection-driven Python write during Play In Editor refuses with `PIE_RUNNING` before changing anything.

#### Tool list and permissions

- A shipped tool whose engine plugin is off is no longer listed. That covers `gas`, `geometry`, `skeletal_mesh`, `input`, `metasound`, `niagara`, `pcg` and `sequencer`. In 0.3.0 they were listed and failed when called.
- `DeniedTools` hides and refuses a tool or one action (`TOOL_DENIED`), including inside `flow` and `direktor.call`.
- Importing settings that change tool permissions pushes `tools/list_changed`, and changing a project `SKILL.md` pushes `prompts/list_changed`.
- `capability` defaults to `search`.

#### Results

- `asset(list)` and `review(validate)` drop asset registry records with nothing behind them. `exists` answers `on_disk` from the disk, and a create or move back into a vacated path is no longer refused.
- `move` answers `not_found` instead of `load_failed` for a missing source.
- A tag rename reports `implicit_made_explicit`.
- A native call that waited for the asset registry scan says so in a hint.

#### Project settings on UE 5.0

- The project's `Config/DefaultDirektor.ini` was ignored on 5.0. Direktor now reads it at startup.

### Notable fixes

- Blueprint deletes check instances in one pass, name each map holding stale child instances, delete an unloaded child before its parent, and wait for the asset registry scan.
- A failed `create` through a factory is discarded and leaves no package behind.
- `sequencer` wrote pitch keys into roll.
- `blueprint(add_state_machine)` built an always rule for an unknown `rule`.
- Row reads lost authored key case inside arrays below UE 5.6.
- A Movie Render Queue render started from the queue window stayed held after a cancel. It is now released.

### Bridge (unreal-direktor-mcp 1.0.0)

The dialog tools need plugin 1.0.0.

- `editor(dialogs)` and `editor(respond_dialog)` work through the bridge. It answers from the status file while the editor is held behind a dialog, and `editor(released_call)` returns the result of a call that waited.
- `project_build` runs the engine's `Build.bat` for the bound project while its editor is closed. One build runs per project across bridges, and it returns compiler diagnostics with file, line and code.
- When Remote Control changes its port, which stops and starts every listener in one call, Direktor keeps its one listener restart for a later stop. `ReloadToolPacks` pushes one frame for both the tool and prompt lists.

## 0.3.0

Released 2026-10-30 as plugin 0.3.0 and `unreal-direktor-mcp` bridge 0.3.0. It supports Unreal Engine 5.0 to 5.8 in the Windows editor.

If an agent prompt or script depends on how 0.2.0 answered, read [Changed behaviour](#changed-behaviour-1) first.

### Highlights

- Results now report editor state. When something is going on in the editor, the result ends with an `[editor]` line covering compiles, progress tasks, open dialogs, new errors, Message Log changes, and whether a screenshot can be trusted. The same data is in `_meta.editor_notice`. An idle editor adds nothing.
- `blueprint` gains 19 authoring actions: interfaces, function, event and dispatcher signatures, node and pin edits, timelines, class defaults and component templates. `set_variable_meta` can now set variable replication.
- `editor(status)`, `editor(wait_idle)` and `editor(diagnostics)` tell a busy editor apart from a hung or crashed one. The bridge holds back calls that would only queue behind a dialog or a crash. Its new `editor_recover` tool restarts a crashed editor; an agent should run it only after you agree.
- Several editors can run on one machine. If port 13579 is taken, an editor picks the next free port. The bridge sends each call to the editor of the project it is bound to and refuses calls meant for another project. See [Several editors on one machine](./troubleshooting#several-editors-on-one-machine).
- `run_console_command` can target the play session, `viewport(screenshot)` captures the play viewport, and Blueprint, widget, user type and asset reads work during Play In Editor (PIE). Write actions refuse up front instead of failing partway.
- `viewport(screenshot)` waits for shaders, materials and the sky light capture, returns the PNG inline, and says whether the frame was final.
- `asset(delete)` checks the files on disk and refuses unsafe deletes. Level switches refuse to drop unsaved work, and level saves report which packages were actually written.
- New read actions: `asset(text)`, paged `asset(list)`, `mesh(info)`, `log(message_log)`, `niagara` `inspect` and `particle_counts`, plus `viewport` view modes and show flags.

The [Tool Reference](./tools) lists the new actions per tool.

### Changed behaviour

These changes can break a prompt or script written against 0.2.0.

#### Undo and Blueprint compiles

- On UE 5.3+, undoing a call that compiled a Blueprint no longer deletes that Blueprint's placed actors. Compiles now run outside the call's undo step, like the editor's Compile button. Undo still reverts the edit but leaves the Blueprint needing a compile, and `play` refuses with `UNCOMPILED_BLUEPRINTS` until it is compiled. Run `compile`, or `play` with `compile_blueprints: true`.
- `blueprint(compile)`, `blueprint(validate_graph)`, the widget `compile` and `capability` `CompileBlueprint` report `undo_recorded: false` and add no undo step.
- After undoing a signature change, call nodes in other Blueprints keep the old pins until the edited Blueprint compiles again, as in the editor.
- `capability` `ReparentBlueprint` is undoable.
- A compile error no longer reports a rollback by itself. When Direktor rolls back a failed call, the `[editor]` line says so.
- `component`, `gas` and `perception` report `compile_status`, plus `compile_error` when the compile fails.
- `asset` calls no longer run inside an undo step, because a delete inside one would wipe the undo history. `level` `load`, `new`, `new_from_template`, `save` and `save_all` also run without one.

#### Deleting assets

- `asset(delete)` refuses a Blueprint with stale reinstanced descendants (`stale_instances`) on every engine version.
- A path counts as deleted only when its file is gone from disk. Otherwise the delete fails with `still_referenced`, `read_only`, `other_assets_in_package`, `in_use`, `editor_open` or `other`, plus any dialogs the engine raised.
- `asset(delete)` closes the asset's editors first, refuses an asset something still holds (`in_use`) before touching anything, and refuses during PIE and inside an open transaction. It reports when the delete reset the undo history.
- Class paths such as `BP_Name_C` or `/Script/...` are `not_found`. Pass the asset path.
- A single delete returns `deleted` as a list.
- Deleting several paths removes child Blueprints before their parents.
- `capability` refuses the engine's `DeleteAsset*`, `ConsolidateAssets` and `DeleteDirectory` when a Blueprint is in reach, and points to `asset(delete)`.

#### Levels and saves

- `level` `load`, `new` and `new_from_template` refuse with `UNSAVED_LEVEL_CHANGES` when the switch would drop unsaved map data, and with `MAP_NOT_SAVED` for a map with no file on disk or with unsaved changes. Pass `discard_unsaved: true` to drop them. Every switch reports what was `discarded`, `still_dirty` or `lost`.
- `level` `save` and `save_all`, and `asset` `save_all` and `save_current_level`, report what landed per package, refuse with `READ_ONLY_FILES` before writing (pass `make_writable` to clear the flag), and return `SAVE_FAILED` when anything did not land.

#### Blueprint tool

- `action: ""` runs `inspect`, the same as a missing action.
- `create` refuses an unusable parent up front instead of opening the engine's dialog. `parent_class` is not needed for an interface or function library.
- `set_variable_meta` always compiles, reads every field back, and rolls back on a mismatch. An argument of the wrong JSON type is now an error; it used to be ignored. A `rep_notify` name creates the function when it is missing.
- Actions refuse redirector paths.
- A soft-object pin default stores the canonical object path and is checked without loading its target.
- `find_node` with only `graph` is paged by default (25 nodes; `limit`, `offset`, `next_offset`). `inspect` pages its variables (100 by default).
- Node edits inside a Blueprint Interface's own graphs are refused, as the editor refuses them.
- A soft reference given as a bare package path while the asset registry is still scanning now says the registry is loading and asks for the full object path.

#### User types

- `user_type(inspect)` prints field types in the form `add_field` takes (`float`, `object:/Script/Engine.Actor`, `set<name>`, `map<name,int>`), not category names with short class names (`real`, `object:Actor`).

#### Actions and errors

- Every native tool treats `action: ""` like a missing action. Tools with a default action, such as `editor`, `review`, `settings`, `viewport` and `log`, now run that default instead of refusing.
- An unknown action returns `UNKNOWN_ACTION` with `valid_actions`. `capability` and `docs` no longer run their default for one.
- An action the tool lists but the plugin binary lacks returns `ACTION_NOT_BUILT`.
- `asset(create_directory)` succeeds on an existing folder and reports `already_existed`.

#### Play In Editor

- During PIE, every `blueprint`, `user_type` and `widget` action that is not a read refuses with `PIE_RUNNING`. That includes `compile`, `validate_graph` and `create_variable`, which used to run.
- Python-based tools refuse writes during PIE up front, with a message naming `play(action="stop")`. Their asset reads now work during PIE. Actor lookups still come back empty during PIE, and `asset` `exists` and `find_referencers` refuse there.
- `run_console_command` defaults to `target: "auto"`, which sends commands to the play session while one runs. Pass `target: "editor"` for a command meant for the editor level. During a play session, `MAP`, `BUILDLIGHTING`, `BUILDPATHS` and `BUILDMATERIALTEXTURESTREAMINGDATA` refuse with `PIE_RUNNING` on every target.
- Plain `quit` and `exit` only end a play session. The editor rejects them, and the error points to `quit_editor`. `quit_editor` and `close_slate_mainframe` close the editor on any target.

#### Screenshots

- `viewport(screenshot)` answers once the PNG is written and includes it as an inline image. Pass `return_image: false` for the path only.
- `SCREENSHOT_NOT_WRITTEN` means the editor window was minimized: call `viewport(action="focus")` and retry.
- The shot waits for compiles and a queued sky light capture within `wait_timeout_s`. A stale PNG is never returned as new (`SCREENSHOT_NOT_REPLACED`).

#### Hints and tool descriptions

- `_meta.agent_hint` carries only what a call adds: a fallback taken, the next call, a rollback or replay, or a matched `run_python` suggestion. Each tool's standing guidance is now in its description.
- While `run_python` or `run_console_command` is turned off, its description starts with "DISABLED in this project". Changing the setting in the editor pushes `tools/list_changed`.

#### Python gate

- With Python tools off, `BugIt`, `CheatScript`, `ServerExec` and `SendToConsole` refuse a line that would reach Python, and chained commands are split the way the player console splits them. `capability` refuses the matching player controller and cheat manager functions, and on 5.8 `ToolsetRegistry.ExecuteTool`.

#### Other tools

- `log(read)` with a bare category name in `filter_category` (such as `LogBlueprint`) matches the line's category. Other text still does a substring search.
- `material(set_instance_parameter)` checks that each value was stored as an override, reports superseded duplicates, and fails without saving when nothing landed.
- `redirectors(fixup)` on 5.4+ refuses with `MODAL_DIALOG_REQUIRED` and lists the redirectors instead of hanging. The engine opens a modal Redirector Update Report after every fixup, which blocks every call until someone closes it. Ask the user first, then pass `allow_report_dialog: true` and have them close the report. 5.0 to 5.3 are unchanged.
- `merge(actors)` waits up to `wait_seconds` (default 60, at most 120) for its meshes and textures, refuses with `MERGE_INPUTS_BUSY` if they are still busy, and fails with `MAP_CHANGED` or `MERGE_INPUTS_CHANGED` if the level or inputs changed during the wait. With `wait_seconds: 0` it refuses a texture that is not fully streamed in; it used to merge at the current detail level.

#### Tool pack authors

- The tool JSON `agent_hint` key is ignored, with a warning in the log. Move its text into `description`.
- The `_dk_keep_globals` opt-out is removed. A tool script's globals are always cleared when the call ends, so a script must not leave a callback or timer that reads them later.

#### Startup

- An editor started unattended with `-ExecCmds` (an automation run) does not start the MCP server unless it is also given `-DirektorServer` or `-DirektorPort=N`.
- Commandlets, including the cook, no longer load Direktor.

#### Bridge

- A bridge started inside a project folder binds to that project and refuses calls that would reach another project's editor (`wrong_project`, `call_sent: false`). With two editors of the same project open, it refuses and lists them.
- A call that times out now says "did not answer within N s". The editor is busy, not gone, and the call may still complete. Check before retrying. It used to say the editor was not running.
- The bridge holds a call instead of sending it while the editor is behind a dialog, inside a progress task, hung, or crashed with the crash reporter open (`call_sent: false`), so a retry can't run it twice.
- `run_python` always gets the 300 s timeout, as do known slow actions such as builds and screenshots. `DIREKTOR_CALL_MS` sets the timeout for other calls (default 30000, at most 300000).
- When the bridge has something to add, it writes one `[editor] Note: ...` line into the first text item. It never adds a second text item.
- The `initialize` instructions no longer name the editor's project, because a session can move to another editor.
- `editor_recover` is added to the end of the tool list.

### Notable fixes

- Tool calls that ticked the engine again (`merge` material baking on 5.4+, `build(hlod)`, `run_python` calling either) crashed the editor. Calls now run at the end of the frame. A call that will never run answers `CALL_NOT_RUN`; send it again.
- Deleting a Blueprint whose placed instances had been reinstanced crashed the next map change on 5.0 to 5.7.
- Undoing a call that compiled a Blueprint deleted or invalidated its placed actors on 5.3+.
- `level` `load`, `new` and `new_from_template` closed the open level without saving and could hit the engine's "World Memory Leaks" fatal error.
- `asset(delete)` reported files as deleted that were still on disk, and deleting an asset something still held could leave a corrupt package.
- `viewport(screenshot)` deleted every `HighresScreenshot*.png` in the Screenshots folder, including your own captures. It no longer touches them.
- `material(author_graph)` with replace left about half of the old graph behind on 5.1+.
- `widget(remove_widget)` left bindings, variable nodes and desired focus behind, which tripped an engine ensure on compile.
- Text pin defaults set by `add_node` and `apply_graph` never reached the compiled Blueprint.
- `component` add, list and remove and `gas(add_ability_system_component)` failed on 5.0.
- On 5.0 and 5.1, a read-only call between undo and redo dropped the redo history.
- Blueprint, user type, widget and Python-based asset reads answered "not found" during PIE.
- Failed Python-based tool calls now return the Python traceback instead of only "ExecPythonCommandEx returned false".
- Each call now returns the dialogs the editor answered on its own (usually with No) and any ensures and errors it logged. Before, a save or delete could be declined silently while the call reported success.
- `log(read)` could return the browser panel's `cef3.log` instead of the editor's log.
- A second editor on the same machine failed to start Direktor's server while another editor held port 13579.
