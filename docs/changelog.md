---
sidebar:
  order: 10
title: Changelog
description: What changed in each Direktor release, starting with 0.3.0.
---

## 0.3.0

Released 2026-10-30 as plugin 0.3.0 and `unreal-direktor-mcp` bridge 0.3.0. It supports Unreal Engine 5.0 to 5.8 in the Windows editor.

If an agent prompt or script depends on how 0.2.0 answered, read [Changed behaviour](#changed-behaviour) first.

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
