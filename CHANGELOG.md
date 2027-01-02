# Changelog

## [Unreleased]

## [2.3.2] — 2027-01-02

### Fixed

- The editor now recognizes 14 additional SolidCAM constants for tool types, tool reference points and machining parameters. Comparisons using names such as `T_CENTER` and `TOOL_TURN_CONTOUR` no longer trigger false GPPL2007 errors. Descriptions are available in English, Russian and German.
- The security policy bundled with the extension now lists the supported 2.3.x series.

## [2.3.1] — 2027-01-01

### Added

- **Call graphs follow your VS Code language** in English, Russian and German. Switch languages in an exported HTML graph without losing your place, zoom or search filters.

### Fixed

- Both call graph commands now work in SolidCAM's GPP language mode as well as GPPL. Open a local `.gpp` file in a single trusted folder.
- In SolidCAM's GPP mode, type `;;;` above a procedure to insert its documentation template. Press Enter to continue the comment. All seven GPPL snippets are also available in this mode.

## [2.3.0] — 2026-12-27

### Changed

- **Code navigation and diagnostics become available sooner after opening a GPPL file.** The new language server starts as a native Windows x64 application. It also reduces the extension download size.
- **Keep exploring calls as you edit.** The procedure graph and the editor use the same project index, including unsaved changes in included files.

## [2.2.0] — 2026-12-27

### Added

- **GPPL IDE: Configure AI Agent** opens a local introduction in Community. Hide the **AI PRO** indicator with `gppl.ai.showStatusBar`. Agent connections require PRO.
- **Explore calls across a postprocessor.** In a trusted local folder, right-click a procedure and choose **GPPL IDE: Show Procedure Call Graph**. Follow callers and callees, jump to a declaration or choose a specific call site. **GPPL IDE: Show Post Call Graph** opens the whole post, including nested `inc` files.
- Use **Back** and **Forward** in the graph to revisit earlier views. The same buttons work in exported HTML.
- The graph updates after a short pause, including unsaved edits. Use `gppl.callGraph.autoUpdate` to control refresh and `gppl.callGraph.followCursor` to follow the cursor. Export to interactive HTML or Graphviz DOT when you want a snapshot.

### Changed

- Extension commands now share the **GPPL IDE** category in the Command Palette.

### Fixed

- **Include names can contain dots.** For example, Ctrl+Click on `inc "probe.cycles"` now opens `probe.cycles.gpp`.
- **Drilling cycle names from the active VMID** are recognized when compared directly with `drill_type` for equality or inequality. Misspelled names still produce a diagnostic.

## [2.1.1] — 2026-12-25

### Fixed

- The editor now points to extra parentheses around string expressions in functions such as `instr` and `strlen`. For example, use `instr('123', s+'3')` instead of `instr('123', (s+'3'))`.
- Procedure calls distinguish variables passed by reference from values passed in parentheses. Both `call @p(xpos)` and `call @p((xpos))` are valid. The editor flags missing parentheses around computed arguments.
- The parser accepts comparisons with concatenated strings, arithmetic in the dimension argument of `alen`, and expressions in supported machine queries. It also flags invalid output arguments in `get_axis_vector`.

## [2.1.0] — 2026-12-24

### System constants

- Hover over `COMP_LEFT` to see **system constant** and its integer value, `1`. The editor now distinguishes constants from variables in suggestions and syntax highlighting.
- Hover over `side` to compare all three compensation modes in one place. You can see `COMP_RIGHT` (0), `COMP_LEFT` (1) and `COMP_OFF` (2) without leaving the procedure.

## [2.0.2] — 2026-12-24

### Fixed

- GPPL now recognizes 24 confirmed `axes_order_*` constants as well as `normal` and `tangent`. Misspelled names still produce an error.
- Valid expressions such as `round(get_axis_value_before_job(index_job, "B"), 3)` and `if abs(x eq 1) then` no longer trigger syntax errors.
- The parser accepts `\c` in strings and a final comment without a trailing newline.
- Assigning the binary flag `userDef_a` to a logical variable no longer produces a type warning.

## [2.0.1] — 2026-12-24

### Fixed

- Opening a Git comparison no longer adds duplicate diagnostics or false undeclared-identifier errors for VMID parameters to the Problems panel. The working copy keeps its diagnostics, and both sides of the comparison retain syntax highlighting.

## [2.0.0] — 2026-12-23

**Requires VS Code 1.100 or later on Windows x64.** VS Code 1.85 is no longer supported. Update VS Code before installing this release. Community and PRO now share version 2.0.0. Choose one package for your installation.

### Added

- **SolidCAM Trace** highlights events, parameters, values and change flags in saved `.trace` files, including multi-line events. Recognized traces use the code page selected in `gppl.encoding`.
- **PRO** includes the GPPL Workspace skill for compatible AI agents. The skill uses the tools available in the agent host.

### Fixed

- F2 cancels a cross-file rename if a closed buffer is still being replaced or indexing limits could hide references.
- Quick Fix checks the current document before applying edits. An outdated action can no longer delete an assignment or insert a second initialization procedure.
- Include links survive VMID updates and opening a standalone library before its caller. Scanning another workspace folder no longer drops pending file updates.
- After a failed workspace restart, you can reload the window immediately or change folders again to start a fresh language client.
- In PRO, **Refresh License** can restore an expired license after renewal. The status bar reflects renewed license terms. Failed verification after license replacement clears the previous active state.
- Deeply nested regions no longer crash the language server when Outline opens.
- Closing a file during indexing no longer holds up edits. Closing a deleted include restores the missing-file warning in its parent.
- Adding or removing a workspace folder refreshes the project tree and language server. Creating a project ignores files in similarly named sibling folders.
- Changes to VMID variables now update the workspace index together with diagnostics.
- The license request form accepts a retry after a failed or interrupted submission.

### Changed

- The Windows-1251 Quick Fix uses the VS Code encoding API to reopen the selected file.
- Background indexing limits cached disk text to 64 MiB per window. Open documents remain available when this limit is reached.

### Security

- Both editions include a major security update.

## [1.9.1] — 2026-12-12

### Fixed

- Newly created `.gpp` files now appear in the GPPL Project explorer and workspace symbol search when created while another file change is being sent to the server.

## [1.9.0] — 2026-12-11

### Added

- **Community now follows includes across files.** Use the GPPL Project explorer, workspace symbols, completion, hover, Go to Definition, Find All References, and Rename throughout the postprocessor. Included files can use the main post’s VMID parameters.
- Both editions check documented argument counts (GPPL4001) and argument types (GPPL4002) for supported built-in functions. Each check has its own severity setting.
- **Unused local variables** are marked as information (GPPL4003) at their declaration.

### Changed

- **Undeclared variables** are errors in the main post and its connected files. A separate include with an unknown main post warns. A missing include path warns on the directive and unresolved variables remain errors.

### Fixed

- Find All References keeps a local variable separate from globals of the same name and retains results when an included file is closed.

## [1.8.0] — 2026-12-04

### Added

- **Reopen the current GPPL file with Windows-1251** from the Command Palette or the Quick Fix on a line with garbled text. Unsaved edits can be copied to a new tab. VS Code versions before 1.100 use the built-in encoding picker.

### Fixed

- **Word operators now follow your theme's keyword color.** `and`, `or`, `not`, `eq`, `ne`, `lt`, `gt`, `le`, and `ge` use the same color as `if`. GPPL Classic Dark keeps its original pink.

- **Boolean literals in built-in function arguments no longer produce false syntax errors.** Calls such as `get_axis_name(true, 1)` are accepted in Community and PRO.

- **Hover remains available for `active(...)` and `change(...)` on the left side of assignments.**

- **Hover and undeclared-name diagnostics now agree on built-in function calls.** Function names in comments and ordinary function names used without required parentheses no longer show misleading function help.
- **Variables declared in another procedure no longer hide undeclared-name warnings.** Local variables are resolved only within their own procedure.

## [1.7.1] — 2026-10-18

### Fixed

- **Completed language-server requests no longer accumulate in memory.** This fixes a memory leak during extended editing sessions in Community and PRO.
- **Diagnostics stay current when encoding settings change.** A delayed response can no longer replace a newer result for the same document.

- **Code folding handles names such as `while_count` correctly.** Incomplete blocks also stop at procedure boundaries instead of extending into the next procedure.
- **Selective completion uses less memory in large files.** Formatting files with syntax errors also allocates less memory.
- **Parsing large files allocates less memory.** The lexer avoids copying the entire document, and symbol analysis creates fewer temporary collections.
- **Unsupported encoding settings are ignored.** The last valid Windows-1251 or Windows-1252 setting is retained, and invalid rename input is no longer written to server logs.

- **VMID changes refresh the editor automatically.** Creating, changing or deleting the machine file updates diagnostics, hover and completion without editing the postprocessor. Unsaved GPPL changes are preserved.
- **Initialization failures now explain where to find details.** An error notification opens the Output channel, including failures before the language server creates a log.
- **Encoding synchronization preserves project settings.** Workspace and Folder settings are no longer copied into User settings. Conflicting encodings produce a warning with access to the relevant settings.

## [1.7.0] — 2026-10-13

### Added

- **Synchronize procedure documentation after changing parameters.** Run **SolidCAM GPPL: Synchronize Procedure Documentation** from the Command Palette or editor context menu. Missing `<param>` tags are added and existing tags follow the signature order. Descriptions for removed parameters are retained for review, and ambiguous or malformed blocks are left unchanged. The operation supports a single Undo/Redo and rejects stale responses.

### Changed

- **Customize more token categories independently:** word comparisons (`eq/ne/lt/gt/le/ge`), logical operators (`and/or/not/!`), generation braces, `nb/nl`, and `:`. Built-in functions, system procedures, and user procedures have separate semantic selectors; `change` and `active` now use the built-in function category. GPPL TextMate fallback and color-setting examples are included; system/user procedure distinction requires semantic highlighting.
- **The bundled theme is now called GPPL Classic Dark.** Its palette is unchanged. The settings ID remains `GPPL UltraEdit`, preserving the selected theme and existing `[GPPL UltraEdit]` color customizations without editing your settings.

### Fixed

- **Parameter Rename keeps XML documentation attached.** F2 updates the matching `<param name="...">` together with the parameter declaration and references, preserving descriptions and documentation belonging to other procedures.
- **Parenthesized arguments in `get_axis_vector` and similar built-in functions no longer produce false syntax errors.** Calls such as `get_axis_vector(submachine_ID, (4), x, y, z)` now parse correctly (issue #5).
- **Parameter hints remain available inside parenthesized arguments**, including nested groups and expressions with word operators.

## [1.6.3] — 2026-10-12

### Added

- **Recognize the integer variable `ejector` associated with `@ejector`**, with English, Russian, and German descriptions of the reported implementation values: 1 = subspindle ejector advanced; 2 = retracted. The catalog now contains **1633 entries**.
- **Recognize `positive` and `negative` as named integer system values**, removing undeclared-identifier warnings and adding English, Russian, and German descriptions.
- **Recognize the numeric constant `pi`**, removing undeclared-identifier warnings in calculations and adding English, Russian, and German descriptions.
- **Recognize `ST_MM_TEETH` as an integer constant for `feed_status`**, removing undeclared-identifier warnings for this name.
- **Recognize `MM` and `PITCH_INCH` as integer constants for `lead_unit`**, removing false undeclared-identifier warnings.
- **Recognize eight drill-type constants for `d_drill_type`**: `D_Drilling`, `D_F_Drill`, `D_Peck`, `D_Tapping`, `D_Boring`, `D_R_Boring`, `D_F_Boring`, and `D_Peck_Step`. These names no longer produce undeclared-identifier warnings and have English, Russian, and German descriptions.

### Fixed

- **Assigning to `pi` now reports error `GPPL2017`**, including writes through `input`. Reading the constant in calculations remains valid. Messages are available in English, Russian, and German.
- **The `feed_status` description now explains feed per minute and feed per revolution**, and includes `ST_MM_TEETH` as an additional recognized value in English, Russian, and German.
- **The `lead_unit` description now explains how to interpret `lead`**: pitch in millimeters or threads per inch (TPI), including the `25.4 / lead` conversion to millimeters. Descriptions are available in English, Russian, and German.
- **VMID parameters from MCO options and saved MCO cycles are now recognized**, removing false undeclared-identifier warnings and making these parameters available in hover and completion. Available in Community and PRO. Parameters without type information in the VMID remain untyped.

## [1.6.2] — 2026-10-11

### Added

- **Hover over a string with `\xNN` escapes to preview its decoded text.** For example, `"T=\x22DORAZ\x22"` shows `T="DORAZ"`. Hex bytes use Windows-1252 in both single- and double-quoted strings. Control characters remain visible as escape notation; malformed escapes and the unsupported `\x00` are preserved. Available in Community and PRO.

## [1.6.1] — 2026-10-11

### Added

- **Enter continues `;;;` documentation comments automatically**, including XML summaries, parameter descriptions, and remarks. The new line starts with `;;; ` and keeps the line's indentation. Standard Undo/Redo and documentation-template Tab stops remain available; remove the prefix to leave the comment block.

### Fixed

- **Author documentation in hover now renders Markdown**, including emphasis, links, headings, tables, lists, and code blocks inside XML documentation tags. Nested indentation and Markdown line breaks are preserved; short parameter descriptions use `name - description`, while block content keeps its own paragraph. Applies to local and PRO cross-file hover.

## [1.6.0] — 2026-10-11

### Added

- **Hover on user-declared system callback procedures (`@arc`, `@change_tool`, …) now shows the official description** from the SolidCAM system-procedure catalog, alongside any author docstring. Previously the description appeared only on `call @arc` sites; the declaration itself — the common case in posts — showed none. Descriptions follow the VS Code display language (EN/RU/DE).
- **New color theme "GPPL UltraEdit"** (Preferences → Color Theme): a dark Monokai-style scheme with distinct colors for GPPL categories — keywords, types, `@procedures`, built-in functions, system variables, and format strings. Single-quoted literals (by GPPL convention, display formats like `'5.3(p)'`) are now a separate highlighting category from double-quoted text; they only get a distinct color in this theme — other themes and your custom colors are unaffected.
- **`abort` / `exit` / `return` / `break` are highlighted boldly** in the new theme (the `interrupt` token modifier existed before; now a theme finally colors it).
- **Structured `;;;` documentation comments** support XML-style `summary`, `param`, and `remarks` tags before procedure and variable declarations. Existing trailing comments remain supported, and parameter descriptions appear in Signature Help.
- **Typing `;;;` on a new GPPL comment line inserts a `summary` template** and `param` tags for the procedure immediately below it. Tab moves between descriptions; indentation, line endings, and Undo are preserved. Available in Community and PRO.
- **Procedure hover shows the full signature on its first line.** Catalog descriptions, trailing comments, and structured documentation appear in separate sections, with parameter descriptions kept alongside the structured documentation. Parameter names and types use the same source signature as Signature Help, including declarations resolved through PRO includes.
- **Recognize 405 additional system variables and 78 system procedures**, removing undeclared-identifier warnings for these names. Descriptions and unconfirmed GPPL types are left unspecified. The catalog now recognizes 1618 variables and 199 procedures.
- **Empty `local` and `global` variable declarations now show warning `GPPL2016`** for all four types (`logical`, `integer`, `numeric`, and `string`). Add a variable name or remove the unused declaration. These declarations remain accepted by the parser, matching SolidCAM's behavior.

### Fixed

- **Double-clicking a procedure name now selects it together with the leading `@`** (e.g. the whole `@change_tool` instead of just `change_tool`).

### Changed

- Shortened the README with a real Community screenshot and links to the website guides; clarified the PRO closed beta status, corrected the minimum VS Code version to 1.85, and updated the built-in function count to 95.

## [1.5.8] — 2026-09-27

### Fixed

- Accept the documented negative dimension in `alen(array, -1)` without a syntax error.
- Fixed false syntax errors on valid postprocessors that pass a whole array by name to the built-in functions `asize` / `adims` / `alen` (e.g. `Asize(sA_Comment)`), as SolidCAM itself accepts.
- Fixed false syntax errors when `!` or `not` negates a parenthesized expression (e.g. `!(b_x and b_y)`, `not(b_flag)`).
- Empty variable declarations (e.g. a `local logical` line naming no variables) are now accepted, matching SolidCAM's tolerance.
- Fixed false "type mismatch" warnings (GPPL2008) when a string variable is assigned a concatenation of string variables (e.g. `s_a = s_a + s_b`, or `s_a + sA_arr<<i>>` with a string array element): such identifier-only concatenations were mistyped as numeric.
- Corrected the system variable `msg` type: it is a string (the job comment text), not numeric — hovering and assignment checks were wrong about it.

## [1.5.7] — 2026-09-25

### Added

- **1 new SolidCAM system variable** (EN/RU/DE): `mp_through_coolant` (integer) — medium-pressure through-spindle coolant control, completing the `hp_/lp_/mp_` through-coolant family.
- **2 new SolidCAM system variables** (EN/RU/DE): `machine_stop` (integer), `optional_stop` (integer) — MCO stop controls (M00/M01) with `{no_action (0), on (1), off (2)}` semantics.
- **4 new SolidCAM system variables** (EN/RU/DE): `mirror_off`, `mirror_x`, `mirror_xy`, `mirror_y` (integer constants) — `mirror_type` enum values for mirror transformations.
- **1 new SolidCAM system variable** (EN/RU/DE): `none` (integer constant) — generic "not applicable" value, e.g., `mirror_type` in `@transform_info` when the transformation is not Mirror.
- **1 new SolidCAM system variable** (EN/RU/DE): `userdef_extl3` (integer) — user-defined value flag for the third nonparallel axis, completing the `userdef_extl1..3` / `userdef_extr1..3` family.
- **1 new SolidCAM system variable** (EN/RU/DE): `open_lid` (integer) — part catcher lid control in MCO operations with `{no_action (0), open (1), close (2)}` semantics.
- **1 new SolidCAM system variable** (EN/RU/DE): `axis4_split` (integer constant) — 4th-axis coordinate mode "Split" (face machining with a real C axis), completing the `rot_axis_coord` value list.
- **1 new SolidCAM system variable** (EN/RU/DE): `on_stock` (logical) — chuck-on-stock flag of `@open_close_obj` in MCO operations (e.g., CLOSE ON STOCK).

### Fixed

- Correct the system variable name `lp_trough_coolant` → `lp_through_coolant` in the system catalog (EN/RU/DE). The SolidCAM trace assigns `LP_through_coolant`; the "trough" spelling in the official help is a typo, so hover/completion suggested a name that does not exist in SolidCAM.
- Correct the `mirror_type` value list to `{mirror_off, mirror_x, mirror_y, mirror_xy}` (EN/RU/DE): a SolidCAM trace of real mirror transformations returns `mirror_x` / `mirror_y` / `mirror_xy`, and the documented `mirror_z` is never emitted. The same fix applies to the `@transform_info` parameter list.

### Changed

- The system catalog grew from **1201 → 1213 variables**.

## [1.5.6] — 2026-09-20

### Fixed

- Restore compatibility with the SolidCAM GPP Debugger extension (`solidcam.gpp-debug`) when both extensions are installed: breakpoints can now be set in GPPL files, and F5 supplies the default "Attach" debug configuration.
- Serve IDE language features (diagnostics, hover, completion, formatting) for `.gpp` files opened in the `gpp` language mode used by SolidCAM's own extensions, so the debugger and the IDE work side by side.

## [1.5.5] — 2026-09-17

### Fixed

- Open the corresponding `.gpp` file when an `inc` link omits the extension, without changing the directive text.
- Prevent pending diagnostics from restoring outdated errors after a document closes, reopens, or changes.
- Preserve parsing and document symbols when malformed Unicode appears in a lexer error; display invalid characters safely in diagnostic messages.
- Reduce analysis memory allocations for files containing non-ASCII comments and strings, preserving text and diagnostic positions.
- Stop forwarding unused workspace file events in Community.

### Security

- Update a bundled pattern-expansion dependency and complete third-party license notices.

## [1.5.4] — 2026-09-16

### Fixed

- Prevent language-server crashes on excessively nested control flow, arrays, and complex expressions.
- Parse function calls on both sides of compound `and` / `or` conditions correctly.
- Reject renames to reserved names or conflicting declarations.
- Release unused machine-variable cache entries when documents close.
- Clean up Project Explorer refresh timers and events when the extension shuts down.

## [1.5.3] — 2026-09-05

### Added

- **9 new SolidCAM system variables** (EN/RU/DE) — `work_type` constants: turning `ROUGH` (rough turning), `COPY` (copy turning), `PROFILE` (profile finish turning); grooving `groove_rough`, `groove_prof`, `cut` (cutoff), `ang_groove` (angled groove); threading `ONCE` (single pass) and `MULTIPLE` (multi-pass cycle).
- **2 new SolidCAM system procedures** (EN/RU/DE) for MCO Full Trace mode: `@act` — handles the Advance/Retract action of an auxiliary device (parts catcher, feeder, tailstock, steady rest), and `@working_time_obj` — handles the Working Time action.
- **2 new SolidCAM system variables** (EN/RU/DE): `move_act` — actuation state passed to `@act` (1 = advanced, 2 = retract), and `working_time` — user-assigned action time in seconds passed to `@working_time_obj`.

### Changed

- The system catalog grew from **1190 → 1201 variables** and **119 → 121 procedures**.
- Extended the `DeviceType` catalog values (4 = feeder, 5 = parts catcher) and fixed the `DeviceCatalogNum` catalog type (integer → string — VMID catalogue numbers are alphanumeric, e.g. `000000-2`).

## [1.5.2] — 2026-08-25

### Added

- **5 new SolidCAM system variables** (EN/RU/DE) for Turning threading cycles: `turn_thread_cycle` (infeed pattern selected on the Cycles tab of the Threading operation) and its constants `cycle1` (radial infeed), `cycle2`/`cycle3` (flank infeed left/right), `cycle4` (alternating flank infeed).

### Changed

- The system catalog grew from **1185 → 1190 variables**.

### Fixed

- **Fixed a rare race during concurrent parsing** that could make encoding validation (GPPL3001) fail intermittently when several documents were analyzed at the same time.

## [1.5.1] — 2026-08-14

### Added

- **7 new SolidCAM system procedures** (EN/RU/DE) from the GPPTool 2024 help: `@absolute_mode`, `@change_ref_point`, `@delay`, `@drill4x_polar`, `@end_loop`, `@init_inc` (include-file initializer), and `@wc_angle_status` (WireEDM).
- **10 new SolidCAM system variables** (EN/RU/DE) from the GPPTool 2024 help: coordinate-set completions `xnext/ynext/znext_tool_z_level`, `xlnext/ylnext_tool_z_level`, `xwnext/ywnext/zwnext` (`@start_of_job` / `@rotate_to_plane`), `next_back_spindle`, `absolute` (`@change_ref_point`), and `angle_status` (`@wc_angle_status`).
- **10 new SolidCAM 2026 system variables** (EN/RU/DE): MCO reference-point variables `home_reference_id` / `home_reference_name` (`@move_object`), transformation flags `rotate_last` / `translate_last` / `mirror_last` (`@transform_info`), `workpiece_id` / `workpiece_name`, local-plane Turn Drill variables `drill_depth_l` / `down_step_l`, and `conic_radius` for WireEDM conic arc interpolation (`@wc_arc`).
- **5 new SolidCAM 2025 system variables** (EN/RU/DE): `ReferencePoint_shift_x` / `ReferencePoint_shift_y` / `ReferencePoint_shift_z` (`@start_obj_act` 'Table Device' action, SC2025 SP2), `program_plane_SMCS` (`@wire_info`, WireEDM, SC2025 SP2), and `tcp_mode` (`@start_obj_act`, SC2025 SP3).
- **2 new built-in functions** (EN/RU/DE): `get_tool_mfc_data(tool_tag, i_CompNum, i_Format)` — tool manufacturer name / catalog number, and `get_angle_precision("angle")` — WireEDM angle precision.

### Changed

- The system catalog grew from **1159 → 1185 variables** and **112 → 119 procedures**.
- `get_machine_precision` documentation now covers the `"vector"` category.
- `start_line` / `end_line` descriptions now note their removal in SolidCAM 2025 SP3 — the variables remain in the catalog because they are still valid in earlier SolidCAM versions.

## [1.5.0] — 2026-08-05

### Added

- **16 new SolidCAM system procedures** with hover/completion descriptions in English, Russian, and German: `@init_post`, `@end_of_job`, `@drill_point`, `@end_drill`, the MCO / Full Trace set (`@mco_cycle`, `@end_mach_ctrl`, `@end_obj_act`, `@working_mode`, `@spin`, `@open_close_obj`), and commands from recent SolidCAM versions (`@change_submachine` and `@spiral` — 2023, `@turn_thread_line`, `@wc_info`, `@wc_t`, `@call_prms_info` — 2025).
- **44 new SolidCAM system variables** (EN/RU/DE): MCO and Full Trace variables (`MCO_CycleName`, `sMCO_Comments`, `DeviceType`, `open_close`, …), synchronization parameters (`superimposition_mode`, `number_jobs_in_label`, …), tool variables (`next_tool_position`, `part_tool_tag_on_turret`, `xhupos`/`yhupos`/`zhupos`, …), Thread Whirling / Shaped Thread variables (`thread_start_angle`, `spiral_size`, …), wire EDM combined-movement variables (`acx`…`aduv`), `vmc_language`, `stock_in`, `gpp_debugging`, and the `axis4_no` / `axis4_yes` constants for `rot_axis_coord`.
- **2 new SolidCAM 2026 system procedures** (EN/RU/DE): `@controlled_coolant` (per-level coolant control in multi-depth drill operations) and `@unload_tool` (Unload Tool action in MCO jobs).
- **7 new coolant system variables** (EN/RU/DE): `coolant_control` (SolidCAM 2026), `mp_flood_coolant` (2025), and the machine shower-coolant group `mach_shower_coolant`, `mach_hp_shower_coolant`, `mach_lp_shower_coolant`, `mach_shower_ival_coolant`, `mach_shower_coolant_val` (2025).

### Changed

- The system catalog grew from **94 → 112 procedures** and **1108 → 1159 variables**.
- **`user_account` documentation now warns** that since SolidCAM 2022 the variable is unreliable for environment detection — use `gpp_debugging` instead.

### Fixed

- **No more false `GPPL2007` (undeclared identifier) on built-in function calls inside comparisons.** Since v1.4.1 the parser accepts calls like `if get_plane_rotation_order(submachine_id) ne 'KINEMATIC' then`, but the semantic analyzer still flagged the function name as an undeclared variable — hover showed the function documentation and an error at the same time.

## [1.4.1] — 2026-07-22

### Fixed

- **The parser no longer reports false errors on four GPPL constructs used by real production postprocessors** (findings from the gppl-mcp corpus of 116 posts):
  - `nb` / `nl` in any position of a code-generation block `{ ... }` — including juxtaposition concatenation without commas (previously they were accepted only as the very first member);
  - `Input "prompt", variable` with a comma after the prompt string;
  - function calls in comparison operands (e.g. `if x gt 0 and get_axis_name (submachine_ID, 4) ne ''`);
  - a missing comma between `call` arguments — the SolidCAM interpreter tolerates it, so the IDE no longer flags it.

## [1.4.0] — 2026-07-20

### Added
- **Configurable PRO license request token.** New setting `solidcam-gppl.proRequestToken` lets vendors supply the `X-GPPL-Request-Token` header sent to the PRO license request backend.
- **PRO license requests are now sent as HTTP POST with a JSON body** instead of a GET request with query parameters.
- **Backend optionally sends an email notification via Yandex Postbox** when `POSTBOX_SENDER`, `POSTBOX_RECIPIENT`, `POSTBOX_ENDPOINT`, `POSTBOX_REGION`, `AWS_ACCESS_KEY_ID`, and `AWS_SECRET_ACCESS_KEY` are configured.
- **Status bar now shows `GPPL IDE: Community` or `GPPL IDE: Pro`** instead of `PRO: Inactive/Active`.
- **Click behavior adapts to license state:** Community mode offers activation or trial request; Pro mode offers license refresh or renewal/extension.
- **Trial request protection:** once a PRO license has been activated, the client remembers it and switches the request action to renewal/extend.
- **License request form now pre-fills previously entered data** from extension global state, so users don't have to re-enter name, email, and company.
- **PRO license request form now lets users choose a subscription term** (1, 2, or 3 years) and shows the discounted total price before submission. Pricing: $50/year, 20% off for 2 years, 30% off for 3 years; trial requests remain free.
- **Renewal requests include the current Guardant license ID** so the vendor can locate the existing license in Guardant Station.
- **Backend email notifications now include request type, subscription term, price, and license ID.**
- **`;#region` / `;#endregion` blocks appear in Document Outline and Breadcrumbs** (restored from the legacy vscode-gppl-support extension). Nested regions and regions wrapping procedures are supported. Region names may contain any characters (e.g. `;#region --- SETUP / G54 ---`).
- **Warning GPPL2009** when a region crosses a procedure boundary (starts inside a procedure and ends outside it, or the reverse). Folding still works; the warning helps keep Outline structure clean.
- **Hover, completion, and signature help for 45 SolidCAM get functions** (`get_axis_name`, `get_turret_num`, `get_machine_precision`, `get_stock_data_in_position`, `get_work_offset`, `get_tcp_type`, `is_joint_name_exist`, …) from the "Get Function commands" section of the GPPL reference, including the additions from the SolidCAM 2025/2026 help — full signatures, return types, usage examples, and descriptions in English, Russian, and German. Functions that appeared in SolidCAM 2025 or 2026 are marked as such in the hover. The built-in function catalog now covers 93 functions. Closes anzory/SolidCAM-GPPL-IDE#2.

### Changed
- **PRO license request backend validates the request token via the `GPPL_REQUEST_TOKEN` environment variable.** If the variable is unset, token validation is disabled for testing.

### Fixed
- **Calls to built-in get functions no longer report "undeclared identifier" (GPPL2007).** Known built-in names such as `get_axis_name(...)` or `get_solidcam_version` are recognized instead of being flagged as unknown variables.
- **`get_machine_precision` documentation now lists all six categories** from the 2026 reference: `"rotary"`, `"movement"`, `"movement5x"`, `"feed"`, `"spin"`, and `"time"`.

## [1.3.1] — 2026-07-19

### Security
- **Language features are disabled for extremely large or deeply nested files** (over ~10 MB or more than 128 levels of `(`/`{` nesting). This prevents the language server from consuming excessive memory or hanging on pathological input. Diagnostics GPPL3002 / GPPL3003 explain why analysis stopped.
- **Paths in server log messages are masked** so local file paths are not written in full when errors are logged.

### Fixed
- **Parser and language features no longer crash on heavily broken GPPL** (incomplete declarations, recovery trees from the ANTLR parser). Opening or editing a malformed file is much safer.
- **Quick Fixes for unused identifiers ignore stale diagnostic ranges** that no longer match the current line, avoiding “fix” edits that could corrupt source.
- **Rename no longer inserts duplicate edits** when a definition and a reference occupy the same span.
- **Format Document and Quick Fixes preserve the file’s own line endings** (CRLF vs LF), so Windows post-processors are not rewritten with Unix endings by accident.
- **“Open Server Logs” finds today’s log file by local date**, matching how the server rolls log files. Previously the command could report “not found” around midnight depending on timezone.
- **Opening server logs no longer fails silently** if the file disappears between the existence check and open.
- **Changing `gppl.encoding` no longer rewrites VS Code settings on every activation** when the value is already correct, which reduces settings churn and configuration storms.
- **Extension commands stay available even if the language server fails to start**, and a failed activation cleans up the server process instead of leaving an orphan.
- **Negative numeric literals are no longer accepted as valid `logical` assignments** (GPPL2008), closing a gap in the stricter logical type checks from v1.3.0.
- **Document links and related caches no longer grow without bound** during long editing sessions.

## [1.3.0] — 2026-06-20

### Added
- **Stricter type checking for `logical` assignments.** Assigning `numeric`, `string`, or arbitrary `integer` expressions to a `logical` variable now produces a semantic diagnostic. Only `logical` expressions and the integer literals `0`/`1` are accepted.
- **Quick Fix for unclosed string literals now handles both quote types.** The "Close string" action detects whether the literal started with `'` or `"` and inserts the matching closing quote.

### Changed
- **PRO scaffolding separated from community VSIX.** `MockProLicenseService` and `NoopProFeatureProvider` are no longer bundled into the community build; PRO features will ship from a separate branch. This keeps the public extension free of license stubs.

### Fixed
- **Encoding command validation.** The `solidcam-gppl.setEncoding` command now rejects invalid or empty encoding values, preventing accidental corruption of the `gppl.encoding` setting.

## [1.2.7] — 2026-06-20

### Fixed
- **Parser now accepts unary `+`/`-` before parenthesized expressions**, e.g. `arr<<i>> = -(a<<j>> * a<<k>> - a<<l>> * a<<m>>) / det`. Previously this valid GPPL idiom produced a cascade of syntax errors (GPPL1099/GPPL1010) on matrix assignments.
- **Simplified `rightPartOfAssignment` grammar** by removing redundant `identifier` and parenthesized alternatives; `specialFunctionCall` now requires parentheses. This reduces SLL ambiguity while keeping existing valid syntax intact.

## [1.2.6] — 2026-06-20

### Added
- **3 new SolidCAM system variables**:
  - `ah_move` (`numeric`) — first rotary axis angle for MCO move in WCS (Workpiece Coordinate System).
  - `bh_move` (`numeric`) — second rotary axis angle for MCO move in WCS.
  - `tool_taper_angle` (`numeric`) — taper angle of the tool for taper mill tools.

### Changed
- **Marketplace description refreshed** in English, Russian, and German to better reflect the full feature set (highlighting, formatting, autocomplete, code lens, snippets).

## [1.2.5] — 2026-05-17

### Fixed
- **Semantic diagnostics now recognize `@init_inc` as a valid init procedure.** Previously, the server warned about a missing `@init_post` (GPPL2005) even when `@init_inc` was present — this is now fixed. Files containing either `@init_post` or `@init_inc` are considered valid.
- **Global variables inside `@init_inc` are no longer flagged** (GPPL2006). Globals are allowed inside both `@init_post` and `@init_inc`; only globals declared in other procedures trigger the hint.
- **Quick Fix for GPPL2006 now targets `@init_inc`** when `@init_post` is absent. The "Move to init procedure" action prefers `@init_post` if it exists, otherwise falls back to `@init_inc`.

> ⚠️ **v1.0.0 and v1.0.1 have been withdrawn** due to two security
> vulnerabilities in the VMID parser (XXE + billion-laughs) and the
> `inc` directive (path traversal with NTLM-leak potential). Please
> upgrade to v1.0.2 or later. See [SECURITY.md](./SECURITY.md) for
> the disclosure timeline and mitigation details.

## [1.2.4] — 2026-05-13

### Added
- **1 new SolidCAM system variable**: `dbpos` (`numeric`) — calculated relative angles of rotation around machine axes vectors (B-axis delta, companion to existing `dapos`).
- **1 new operation variable**: `radial_direction` (`numeric`) — radial direction indicator passed to `@start_of_job`.
- **7 new enum constants**:
  - Machine type: `milling`, `turning` (description updated), `wire_cut` — values for `job_machine_type`, `next_job_machine_type`, `next_job_machine_type_on_turret`, `mco_prev_job_machine_type`, `next_tool_machine_type`.
  - Feed status: `st_mm_min`, `st_mm_rev` — values for `feed_status` (feed per minute / per revolution).
  - Spin unit: `rpm`, `css` — values for `spin_unit` (revolutions per minute / constant surface speed).

### Removed
- **7 malformed duplicate entries** with trailing underscore: `stock_x_`, `stock_y_`, `stock_z_`, `spin_`, `shift_`, `used_in_transform_`, `opposite_euler_angle_dev_` — artifacts from data migration that duplicated `stock_x_plus`, `stock_y_plus`, `stock_z_plus`, `spin_teeth`, `used_in_transform_coordsys`, `opposite_euler_angle_dev_z`, and an incomplete `shift` entry.
- **1 erroneous entry**: `bbpos` — typo from `Move5x.htm` documentation; correct variable is `dbpos` (already present as `dapos` companion).

### Fixed
- **DE translation audit.** Fixed 4 enum-value leaks (`job_machine_type`, `mco_prev_job_machine_type`, `next_job_machine_type_on_turret`, `prev_job_mac_type` showed translated German enum names instead of English identifiers) and 1 Denglish artifact (`radial_direction` used "Job" instead of "Auftrag"). All 1105 German descriptions now validated against `translate-to-german-cam` skill and HSMTEC CAD/CAM Glossar.

## [1.2.3] — 2026-05-06

### Added
- **19 new SolidCAM system variables**:
  - iMachining cutting angles: `i_MIN_CA` (`numeric`), `i_MAX_CA` (`numeric`) — minimum and maximum cutting angles in degrees.
  - iMachining feed: `i_inpocket_feed` (`numeric`) — feed rate for in-pocket machining.
  - Operation data: `finish_down_step` (`numeric`) — finish down-step value.
  - Feed rates: `feed_rapid_teeth` (`numeric`) — rapid feed per tooth.
  - Tool sequencing: `next_job_tool_tag` (`integer`) — tool tag of the next job.
  - Next position coordinates: `xunext`, `yunext`, `zunext`, `xlunext`, `ylunext`, `zlunext` (all `numeric`) — next untransformed and local untransformed X/Y/Z coordinates in the operation sequence (appears in 4-axis profile jobs).
  - Current position coordinates: `xupos`, `yupos`, `zupos`, `xlupos`, `ylupos`, `zlupos` (all `numeric`) — current untransformed and local untransformed X/Y/Z coordinates of the tool position.
  - Tool level: `zlnext_tool_z_level` (`numeric`) — next local tool Z-level for the next position in the operation sequence.

## [1.2.2] — 2026-05-06

### Added
- **20 new SolidCAM system variables**:
  - Stock dimensions: `stock_x_minus`, `stock_y_plus`, `stock_y_minus`, `stock_z_plus`, `stock_z_minus` (all `numeric`) — relative to MAC axes in positive/negative directions. Complements existing `stock_x_plus`.
  - Submachine identifiers: `submachine_name`, `submachine_gpp_name`, `next_submachine_name`, `next_submachine_gpp_name` (all `string`) — names of current/next submachines in multi-turret mill-turn setups.
  - Tool and machine data: `imachining_material_name` (`string`), `measure_orientation` (`numeric`), `string_tool_type` (`string`), `turret_number` (`integer`) — iMachining material, tool measurement orientation, tool type string, and turret index.
  - Tool path info: `tool_path_type` (`string`), `approach_type` (`string`) — segment type and approach strategy in @tool_path_info.
  - iMachining-specific: `i_CA` (`numeric`), `i_radius_curvature` (`numeric`), `i_radius_curvature_dir` (`string`), `i_temp_conventional` (`integer`), `i_feed_no_curv` (`numeric`) — curvature data and feed rates output in @arc and @line during iMachining operations.

## [1.2.1] — 2026-05-06

### Added
- **3 new SolidCAM system variables**: `drill_clearance_zl`, `drill_lower_zl`, `drill_upper_zl` (all `numeric`) — drill clearance/level values in the Shifted Working Plane (LPOS coordinate system), used in multi-turret mill-turn posts.

## [1.2.0] — 2026-05-11

### Added
- **Quick Fix for GPPL3001 encoding diagnostics.** When a file contains characters that cannot be saved in the current target encoding (e.g. Cyrillic comments with `windows1252` active), the editor now offers a one-click fix: **"Switch gppl.encoding to Windows-1251"** (or vice-versa for Western-European characters). The fix updates the global `gppl.encoding` setting and automatically re-validates the document.

### Fixed
- **No more `.vscode/settings.json` pollution.** The extension now writes the `[gppl]` language-level `files.encoding` override to your **user settings** instead of the workspace folder. Previously, opening a GPPL file in a new workspace would create an unwanted `.vscode/settings.json` file on disk.

## [1.1.9] — 2026-05-03

### Added
- **7 new SolidCAM system variables**: `xc`, `xy`, `yc`, `yz`, `zc`, `zx` (machine plane constants, all `integer`) plus corrected `air_through_coolant` entry. All appear in hover tooltips, completion, and semantic highlighting.

### Changed
- **Full rework of German translations.** All ~1000 system variable descriptions and procedure summaries have been re-translated for consistency and technical accuracy.
- System variable catalog grew from **1057 → 1070 entries**.

## [1.1.8] — 2026-04-29

### Security
- **H1 — Block UNC paths in VMID resolution.** The server no longer
  attempts to read `.vmid` files from network (UNC/SMB) paths.
  Previously, a malicious workspace or symlink pointing to an
  attacker-controlled SMB share could trigger an NTLM authentication
  handshake, leaking the user's Windows credential hash.
- **M2 — Eliminate TOCTOU race in VMID parser.** Replaced the
  non-atomic sequence (`File.Exists` → `FileInfo.Length` →
  `File.OpenRead`) with a single `FileStream` open. The file-size
  check now runs atomically against the open file handle, closing
  a window where a symlink could be swapped between the check and
  the read.

### Fixed
- **M1 — Thread-safety in encoding cache.** The encoding-validation
  cache (`_encodingCache`) now uses `ConcurrentDictionary` instead of
  the non-thread-safe `Dictionary`, preventing rare race-condition
  crashes when diagnostics are republished while typing quickly.

## [1.1.7] — 2026-04-26

### Changed
- **Display name** changed from "SolidCAM Postprocessor IDE" to
  "Postprocessor IDE for SolidCAM". The new form is the industry-standard
  pattern (cf. *"Ruby Extension for VS Code"*, *"Salesforce Extensions
  for VS Code"*) and avoids implying ownership or endorsement by
  SolidCAM Ltd. The Marketplace extension ID (`anzory.vscode-gppl-ide`)
  is unchanged — existing installations auto-update normally.

### Added
- **Disclaimer** in the README clarifying that this is an unofficial,
  community-developed extension and that "SolidCAM" and "GPPL" are
  trademarks of SolidCAM Ltd. The extension is not affiliated with,
  endorsed by, sponsored by, or supported by SolidCAM Ltd.
- **Trademark Notice** section added to `THIRD_PARTY_NOTICES.md`
  formalizing the disclaimer for enterprise auditors who read the
  notices file rather than the README.

### Compliance
- This release contains **no functional code changes**. It is a
  legal-hygiene patch ahead of the v2.0.0 PRO commercial launch — at
  paid-tier stakes the trademark posture matters more than at the
  free-tier level. Releasing the change now (months before v2.0.0)
  also gives users time to acclimate to the new display name.

## [1.1.6] — 2026-04-23

### Added
- **`THIRD_PARTY_NOTICES.md`** bundled with the extension — comprehensive
  attribution file for all third-party open-source components
  redistributed in the VSIX. Covers:
  - **ANTLR 4 Runtime** (BSD-3-Clause) — parser/lexer runtime for GPPL grammar
  - **OmniSharp Language Server Protocol** (MIT) — LSP 3.17 framework
  - **Serilog** + sinks (Apache-2.0) — structured logging in the server
  - **.NET 8 Runtime** + **Microsoft.Extensions.\*** (MIT) — self-contained
    publish bundles these
  - **MediatR** (Apache-2.0), **Newtonsoft.Json** (MIT), **Nerdbank.Streams**
    (MIT), **DryIoc** (MIT), **System.Reactive** (MIT) — transitive deps
    via OmniSharp
  - **vscode-languageclient** (MIT) — VSCode LSP client library
  - Full texts of MIT, BSD-3-Clause and Apache-2.0 licenses included
    inside the document.
- New **Acknowledgements** section in README linking to `THIRD_PARTY_NOTICES.md`.
- Reference to `THIRD_PARTY_NOTICES.md` at the top of `LICENSE`.

### Compliance
- Addresses attribution obligations of BSD-3-Clause, MIT, and Apache-2.0
  licenses for all dependencies bundled into the distributed `.vsix`.
  Previously, only the proprietary server and MIT client licenses were
  declared, with no attribution for third-party components — technically
  a compliance gap.

## [1.1.5] — 2026-04-22

### Added
- **37 new SolidCAM system variables / enum constants** extracted from
  the official *GPPTool 2024 – GPPTool commands* PDF and field-observed
  postprocessors. These were silently flagged as GPPL2007 "undeclared
  identifier" in real-world postprocessors.

#### 6 turning enum constants (integer, bare identifiers)
Values of `process_type` and `turning_mode` — used in code like
`if process_type == long and turning_mode == external`:
- `long`, `face` — values of `process_type` (longitudinal vs facing)
- `external`, `internal` — values of `turning_mode` when process is
  LONG (OD turning vs boring)
- `front`, `back` — values of `turning_mode` when process is FACE
  (main-spindle front vs sub-spindle back)

#### 31 PDF-extracted variables
  - **15 `*_start_tool_level` variables** (all numeric — next-move
    start tool levels across 5 coordinate systems):
    - HPOS (Part Coordinate System): `xhnext_start_tool_level`,
      `yhnext_start_tool_level`, `zhnext_start_tool_level`
    - MPOS (Machine Absolute Zero for tool tip):
      `xmnext_start_tool_level`, `ymnext_start_tool_level`,
      `zmnext_start_tool_level`
    - OPOS (Machine Coord with Current Reference Point for tool tip):
      `xonext_start_tool_level`, `yonext_start_tool_level`,
      `zonext_start_tool_level`
    - LPOS (Shifted Working Plane): `xlnext_start_tool_level`,
      `ylnext_start_tool_level`, `zlnext_start_tool_level`
    - POS (Working Plane): `xnext_start_tool_level`,
      `ynext_start_tool_level`, `znext_start_tool_level`
  - **6 feed-related variables** (all numeric — also enum values of
    `feed_type`): `ramp_down_feed`, `ramp_up_feed`, `feed_rapid`,
    `z_feed_safety`, `feed_link`, `feed_link_teeth`
  - **10 misc variables**: `thread_index_job` (logical),
    `next_transfer` (integer), `ref_point_init` (logical — from
    `@change_ref_point`), `mco_new_line` (logical — from
    `@spindles_sync`/`@turn_change_tool`), `tmatrix_inside_job`
    (numeric), `check_z_minus` (numeric), `job_plane` (integer —
    from `@proc`), `cut_tolerance` (numeric), `drive_surface_offset`
    (numeric — used in HSM/5-axis operations), `stock_to_leave`
    (numeric — machining allowance).
- All 31 entries translated to **EN / RU / DE**.

### Changed
- System variable catalog grew from **1020 → 1057 entries**.

## [1.1.4] — 2026-04-22

### Fixed
- **Word-form operators `eq`, `ne`, `le`, `ge`, `lt`, `gt` now highlight
  as keywords**, same as `and` / `or` / `not` (consistency with how
  Python, Ruby, SQL render word-form operators). Previously they were
  classified as operators and rendered as unstyled identifiers.
- **26 SolidCAM tool type constants no longer trigger GPPL2007
  "undeclared identifier"** warning. These are bare identifiers used
  in code like `if tool_type eq drill` or `elseif tool_type eq
  end_mill`. Added as integer constants to the catalog:
  `drill`, `bullnose`, `end_mill`, `iscar_plh`, `drill_shaped`,
  `rough_mill_shaped`, `end_mill_shaped`, `slot_mill`,
  `lollipop_mill`, `taper_mill`, `chamfer_drill`, `dove_mill`,
  `tap_mill`, `thread_mill`, `thread_taper_mill`, `ball_nose`,
  `reamer_mill`, `bore`, `center_drill`, `engraving_mill`,
  `face_mill`, `spot_drill`, `tool_probe`, `broaching`, `saw`,
  `taper_ball_nose`.

### Changed
- System variable catalog grew from **994 → 1020 entries**.
- **Build hygiene:** debug symbols (.pdb files) stripped from Release
  builds. Reduces VSIX size slightly and makes reverse engineering
  of future PRO-tier code (planned for v2.0.0) slightly harder. No
  functional change for users.

## [1.1.3] — 2026-04-22

### Added
- **46 new SolidCAM system variables and constants** in the catalog
  (completion, hover, diagnostics). Includes:
  - **Runtime variables** (17): `delay_period`, `dwell_time`,
    `ValSpindleOrientation`, `original_feed`, `ActionName`,
    `MCO_Working_Mode`, `name_axis_x/y/z/a/b` (axis names from VMID),
    `xwpos/ywpos/zwpos` (tool tip position in active Work Coordinate
    System), `xh_move/yh_move/zh_move` (movement deltas in Home
    coordinate system).
  - **Compensation constants** (3): `COMP_LEFT`, `COMP_RIGHT`,
    `COMP_OFF` — tool radius compensation side values used in
    `@compensation`.
  - **Rotation direction** (2): `CW`, `CCW` — clockwise /
    counter-clockwise constants.
  - **4th-axis coordinate modes** (5): `axis4_cartesian`,
    `axis4_polar`, `axis4_radial`, `axis4_face`, `axis4_none` —
    values of `rot_axis_coord`.
  - **Feed unit constants** (2): `MM_MIN`, `MM_REV` — values of
    `feed_unit` and `feed_status`.
  - **Machine type constant** (1): `turning` — value of
    `job_machine_type`.
  - **Turning job type constants** (16): `TURN_DRILLING`, `EXT_ROUGH`,
    `EXT_THREAD`, `EXT_GROOVE`, `EXT_CONTOUR`, `INT_ROUGH`,
    `INT_CONTOUR`, `INT_THREAD`, `INT_GROOVE`, `INT_FACE_BACK`,
    `TURN_GENERAL_EXT`, `TURN_GENERAL_INT`, `TURN_GROOVING_EXT`,
    `TURN_GROOVING_INT`, `TURN_THREADING_EXT`, `TURN_THREADING_INT`.
- Descriptions in English, Russian, and German (auto-translated
  German strings scheduled for native-speaker review in a future
  patch).

### Changed
- System variable catalog grew from 948 to **994 entries**.
- `GPPL2007` (undeclared identifier) warning no longer fires for any
  of the 46 new constants and variables when used in postprocessor
  code as documented by SolidCAM.

## [1.1.2] — 2026-04-21

### Documentation
- **SECURITY.md now lists real GitHub Security Advisory IDs.** The
  table at the bottom of `SECURITY.md` previously contained a
  "Formal advisories will be published once CVE IDs are assigned"
  placeholder. Two advisories are now published on GitHub with full
  disclosure details:
  - [**GHSA-92vg-f4fq-fxm9**](https://github.com/anzory/SolidCAM-GPPL-IDE/security/advisories/GHSA-92vg-f4fq-fxm9) —
    XML External Entity (XXE) + billion-laughs DoS in `.vmid` parser
    (High; affected 1.0.0, 1.0.1; fixed in 1.0.2).
  - [**GHSA-xvpx-9p39-g62m**](https://github.com/anzory/SolidCAM-GPPL-IDE/security/advisories/GHSA-xvpx-9p39-g62m) —
    Path traversal in `inc` directive enables file probing and NTLM
    hash leak over UNC (High; affected 0.7.0–1.0.1; fixed in 1.0.2).

  CVE IDs for both advisories have been requested via the GitHub
  CNA and will be attached to the advisories once assigned
  (typically 1–3 business days).
- No code changes in this release. Extension behavior is identical
  to v1.1.0/v1.1.1.

## [1.1.1] — 2026-04-21

### Documentation
- **Two new feature sections in README** with demonstration GIFs:
  *Smart Call Completion* (auto-trigger after `call ` — no Ctrl+Space
  needed) and *Wrap Selection with Built-ins* (select a variable +
  Ctrl+Space + pick a function → selection is wrapped automatically).
  Both features shipped in v1.1.0 but were only briefly mentioned
  under *And More* — they now have proper visibility on the Marketplace
  page.
- No code changes in this release. Extension behavior is identical
  to v1.1.0.

## [1.1.0] — 2026-04-21

### Added
- **Auto-trigger completion after `call `.** After you accept the `call`
  keyword, a space is inserted and the completion popup for procedures
  opens automatically — no second `Ctrl+Space` needed. Procedures are
  filtered by the `@`-prefix cleanly.
- **Wrap selection into a built-in function call.** Select a variable
  (e.g. `x_pos`) in the editor, press `Ctrl+Space`, pick a built-in
  function (e.g. `active`, `abs`, `even`), and the selection is placed
  as the first argument automatically: `active(x_pos)`. Works for all
  48 built-in functions via VS Code's standard `$TM_SELECTED_TEXT`
  snippet variable — no extra configuration required. Without a
  selection, the completion behaves exactly as before (placeholder
  tab-stops).

### Changed
- **Faster completion on large files.** Symbol lookup at a cursor
  position is now O(K) in the number of symbols on the target line
  rather than O(N) over the whole file, via a line-bucketed index
  inside `GpplSymbolTable`. Handlers that split the document into
  lines (completion, definition, formatting, diagnostics) now share
  a single cached `string[]` on the document snapshot. Prefix
  filtering on the server side — combined with `isIncomplete = true`
  — reduces the JSON-RPC payload by an order of magnitude once the
  user has typed two or more characters.
- **Go-to-Definition no longer jumps to line 0 for system / VMID
  symbols.** System variables from the SolidCAM catalog and VMID
  variables have no textual definition in the user's file;
  `F12` / `Ctrl+Click` on them now returns no definition instead of
  dropping the cursor at the first line of the document.

### Fixed
- **Selection URI normalization.** A previously-experimental
  "smart wrap" handler mismatched the request URI encoding
  (`%3A` vs `:`) against the completion handler's decoded form.
  The wrap feature has been reworked on top of the built-in
  `$TM_SELECTED_TEXT` mechanism (see above) and the server-side
  tracker is gone.

### Tests
- **237 tests, all green** (+5 vs v1.0.3).

## [1.0.3] — 2026-04-20

### Fixed
- **Completion after `then call` / `else call` (H10).** Typing inside
  `if x == 1 then call @|` or `else call @|` no longer drops into generic
  completion — the procedure-call context is now correctly detected by
  scanning the line right-to-left for the last `call` word boundary, rather
  than requiring `call` at the start of the trimmed line.
- **Debounced-diagnostics race condition (H5).** A tight-typing scenario
  (>10 keypress/sec) could produce an uncaught `ObjectDisposedException`
  from `Task.Delay` on a just-disposed `CancellationTokenSource`. Ownership
  of the CTS now lies solely with the background task; double-dispose is
  prevented and `ObjectDisposedException` is caught where it can still leak.
- **VMID cache memory leak on long sessions (H11).** `GpplParseTreeCache`
  kept parsed `.vmid` data indefinitely, even for documents the user had
  closed. `RemoveDocument` now evicts the VMID entry alongside the parse
  tree. If another open document shares the same `.vmid`, it is re-read on
  the next update (~5 ms, imperceptible).

### Changed
- **Expression type resolver reuses a single instance (H9).**
  `GpplExpressionTypeResolver` used to be allocated per assignment together
  with a capturing closure. A file with 500 assignments triggered 500 object
  allocations. The resolver now takes the procedure context as a method
  parameter (`Resolve(ctx, procedure)`) and is constructed once per
  `SymbolTableBuilder.Build` call.
- **Removed redundant `ToLowerInvariant()` on `OrdinalIgnoreCase` dictionaries (H8).**
  Eight lookups across `GpplSymbolTable`, `GpplSymbolTableBuilder`, and
  `GpplSystemCatalog` were case-folding input strings before indexing into
  dictionaries that already compare case-insensitively. The extra string
  allocations are now gone — micro-savings on the symbol-table hot path.

### Tests
- **6 new tests**: `then call` / `else call` completion activation, anti-regression
  for `callback_handler` identifier; VMID cache cleared on document close,
  safe on documents without VMID, re-populates on re-open.
- Total: **232 tests, all green**.

## [1.0.2] — 2026-04-20

### Security
- **XXE / XML bomb hardening in VMID parser.** `GpplVmidParser.TryParse`
  previously used `XDocument.Load(path)` without explicit `XmlReaderSettings`,
  relying on the framework's default DTD policy. Malicious `.vmid` files
  (which are shipped with third-party postprocessors and therefore untrusted)
  could theoretically:
  - Read local files via external entities (`<!ENTITY x SYSTEM "file:///…">`)
  - Exhaust memory via billion-laughs recursive entity expansion
  - Cause DoS via oversized or deeply nested XML
  `XmlReader` is now configured with `DtdProcessing = Prohibit`,
  `XmlResolver = null`, `MaxCharactersFromEntities = 0`, and a 10 MB document
  size cap. A pre-read `FileInfo.Length` check rejects oversized files before
  opening the stream.
- **Path traversal hardening in `inc` document links.** The `inc "filename"`
  directive previously accepted arbitrary paths — absolute, relative with
  parent-directory segments (`..\..\..`), UNC (`\\server\share`), and
  subfolders — and rendered each existing file as a clickable link. This
  enabled two attack surfaces:
  - **Information disclosure via File.Exists probing** — a malicious `.gpp`
    with many `inc` directives pointing at system files could expose which
    files exist on the victim's machine through visible/invisible links.
  - **NTLM hash leak via UNC File.Exists** — clicking (or even parsing) a
    UNC path triggers an SMB authentication exchange that may leak the user's
    NTLM hash to an attacker-controlled server.
  Per the GPPL specification, `inc "abc"` accepts only a basename in the
  same directory as the host file. The v0.7.0 extension to subfolders and
  absolute paths was incorrect and has been removed. Rejected patterns:
  path separators (`/`, `\`), parent-directory segments (`..`), drive
  letters (`c:foo`), UNC prefixes (`//`, `\\`), dot-only names, and any
  character in `Path.GetInvalidFileNameChars()`. A canonical post-resolution
  check ensures the final path remains inside the host's directory.

### Tests
- **9 new security tests**: XXE external-entity rejection, billion-laughs
  DoS with 2-second timeout budget, 11 MB oversized file rejection, normal
  file still parses (`GpplVmidParserTests`); path traversal, UNC, drive
  letter, invalid chars, dot-only name rejection (`GpplDocumentLinkHandlerTests`).
  Total: **226 tests, all green**.

## [1.0.1] — 2026-04-20 — ⚠️ WITHDRAWN

> This version has been withdrawn from the Marketplace and GitHub
> Releases. It contains the same XXE and path-traversal issues as
> v1.0.0 (badge fix only). **Upgrade to v1.0.2 or later.**

### Fixed
- **Marketplace badges in README.** The four badges at the top of the README
  (Version, Installs, Downloads, Rating) showed a "retired badge" placeholder
  because shields.io discontinued its `visual-studio-marketplace/*` endpoints
  (upstream Microsoft API changes). Switched to the community-maintained
  `vsmarketplacebadges.dev` service, which renders all four correctly.

## [1.0.0] — 2026-04-16 — ⚠️ WITHDRAWN

> This version has been withdrawn from the Marketplace and GitHub
> Releases due to two security vulnerabilities — XXE / billion-laughs
> in the VMID parser and path traversal in the `inc` directive.
> Both are fixed in [v1.0.2](#102--2026-04-20). **Upgrade immediately.**


### Added
- **VMID variable support.** Variables from the machine-specific `.vmid` file
  (resolved by convention: `foo.gpp` → `foo.vmid` in the same directory) are
  now recognized by the language server. VMID variables appear in completion
  and hover with their GUI name and description from the XML, and participate
  in type checking. Registration is lazy — a VMID variable is added to the
  symbol table on first occurrence in code.
- **GPPL2007 — Undeclared identifier.** Warning when a variable or procedure
  name is used without being declared. If the file contains `inc` directives,
  severity is downgraded to Hint and the message notes the identifier may be
  defined in an included file.
- **GPPL2008 — Type mismatch on assignment.** Warning when the right-hand side
  of an assignment is incompatible with the declared type of the left-hand side.
  String is isolated from the numeric hierarchy; `integer`, `numeric`, and
  `logical` are all mutually compatible.
- **Expression type resolver.** New ANTLR4 Visitor (`GpplExpressionTypeResolver`)
  infers the type of the right-hand side of assignments — distinguishing
  `integer` vs `numeric` for arithmetic, recognizing string concatenation,
  logical expressions, built-in function return types, and variable types from
  the symbol table.
- **VMID completion & hover.** Unused VMID variables appear in the completion
  list with their type and GUI name. Hover shows "VMID variable" label with
  description from the `.vmid` file.
- **Localized messages** for all new diagnostics (EN/RU/DE).

### Changed
- Removed "Early Preview" label from README — the extension is now stable.
- VMID cache no longer stores null results, so a `.vmid` file added after
  the `.gpp` file is opened is picked up on the next edit.

## [0.9.0] — 2026-04-16

### Added
- **GPPL2004 — Local shadows global.** Warning when a local variable hides
  a global variable with the same name (case-insensitive). Quick Fix:
  rename to `name_local`.
- **GPPL2005 — Missing `@init_post` procedure.** Warning when the file contains
  procedures but none of them is `@init_post`. Quick Fix: generate an `@init_post`
  stub before the first procedure.
- **GPPL2006 — Global declared outside `@init_post`.** Info-level hint when a
  `global` declaration appears in a procedure other than `@init_post` (fires
  only when `@init_post` exists — otherwise GPPL2005 covers it). Quick Fix:
  move the declaration line into `@init_post` (single-variable declarations
  only).
- **Localized diagnostic messages** for all three new codes (EN/RU/DE).

## [0.8.0] — 2026-04-16

### Added
- **Built-in function catalog.** All **48 built-in functions** (28 numeric,
  16 string, 4 logical) are now described in a structured JSON catalog with
  base type information, parameter signatures, and per-locale text overlays
  (English, Russian, German). The catalog is the single source of truth for
  completion, hover, and signature help — replacing the hardcoded arrays that
  existed since v0.7.3.
- **Hover for built-in functions.** Hovering over `abs`, `atan2`, `substr`,
  `date` and any other built-in now shows a rich tooltip with the full
  signature (`name(type param, ...) -> returns`), category label, localized
  description, remarks, and usage examples in a fenced `gppl` block.
  Parenless functions like `date` render as `date -> string` (no parentheses).
  Optional colon parameters render as `[:type name]`.
- **Signature Help for built-in functions.** Typing `abs(`, `atan2(5,` etc.
  now shows parameter hints with the active parameter highlighted — the same
  experience that was previously available only for user-defined `@`-procedures.
  Parenless functions (`date`, `time`) correctly return no signature.
- **Localized completion documentation.** Built-in function completion items
  now include a localized summary in the documentation popup (previously only
  the category label was shown).

### Changed
- **Completion handler migrated to catalog.** The six hardcoded collections
  (`NumericFunctions`, `StringFunctions`, `LogicalFunctions`,
  `BuiltinSignatures`, `ParenlessBuiltins` and the two helper methods) are
  replaced by a single loop over `GpplBuiltinFunctionCatalog.Functions`.
  Adding a new built-in function now requires only a JSON entry — no C# code
  changes.
- **SignatureHelp handler refactored.** `FindCallContext` no longer requires
  an `@`-prefix. The handler branches: names starting with `@` look up
  user-defined procedures in the symbol table; plain names look up the
  built-in catalog.

## [0.7.3] — 2026-04-16

### Added
- **Snippet completion for built-in functions.** Picking a built-in
  function from the completion list now inserts a parameterised call
  skeleton with Tab-stops — e.g. `substr` expands to
  `substr(${1:string}, ${2:from}, ${3:len})`, `atan2` to
  `atan2(${1:y}, ${2:x})`, `abs` to `abs(${1:number})`. Parameter names
  are sourced from the GPPL specification. Optional parameters (e.g. the
  `[val]` of `instr`, `[, k]` of `replace`, `:format` of `tostr`) are
  intentionally omitted from the snippet — experienced users can add
  them by hand, and beginners aren't forced to delete a placeholder they
  don't need.
- **Logical functions in completion.** `active`, `change`, `even`, and
  `odd` were missing from the completion list entirely. They are now
  offered (also with snippet skeletons) alongside numeric and string
  functions.

### Fixed
- **Parenless built-ins.** `date` and `time` are parameterless and, per
  the GPPL grammar, are called **without** parentheses (`date`, not
  `date()`). The completion now inserts just the name in that case.

## [0.7.2] — 2026-04-16

### Fixed
- **Procedure completion regressions introduced by v0.7.1.** Two connected
  bugs on procedure auto-complete after the v0.7.1 `wordPattern` change:
  - Typing `call @a`, then accepting `@arc`, produced `call @@arc` (double
    `@`) — because VSCode's new word-at-cursor is just `a`, but `insertText`
    was the full `@arc`.
  - Typing `call @` (just the trigger character, no letters) showed an
    empty "No suggestions" popup.
  The fix: every procedure completion item now ships an explicit `TextEdit`
  whose range covers only the letters after `@` (the `@` itself stays in
  the buffer). `NewText` is set to the name **without** `@` when `@` is
  already in the buffer, or **with** `@` for the Ctrl+Space case on a bare
  `call ` line. This gives `call @arc` in every scenario —
  `call @a|` + accept, `call @|` + accept, and `call |` + Ctrl+Space +
  accept. The empty-list bug was caused by the earlier attempt to include
  `@` inside the `TextEdit` range: VSCode derives its filter-query from
  `document[range.start..cursor]`, so including `@` made the query `@a`,
  which no longer matched the stripped `filterText` (just `arc`).
- **Server crash on `call @` with no identifier.** The symbol-table builder
  dereferenced `ProcedureName()` without a null-check when the user was
  mid-typing `call @|`. ANTLR error-recovery produces a
  `procedureNameDeclaration` node whose `ProcedureName()` returns `null` in
  that state, and the resulting `NullReferenceException` propagated out of
  the document-update path — causing the completion response to come back
  empty. Added the missing null guard.

## [0.7.1] — 2026-04-16

### Fixed
- **Procedure completion after `@` filter prefix.** Typing `call @a` used to
  hide procedures whose name started with `a` right after `@`
  (`@abort_posting`, `@arc`, `@axes_sync`, …) while keeping those whose name
  had `a` after an underscore (`@wc_abs_rel`, `@get_arc_center`, …). Root
  cause: VSCode's fuzzy scorer treats `_`, `-`, `.`, space and a few others
  as word separators but **not `@`** — so the `a` right after `@` was
  classified as an inner character rather than a word start, and VSCode's
  default `matchOnWordStartOnly` mode dropped the item. The fix is two
  synchronized edits:
  - `language-configuration.json#wordPattern` no longer includes `@` as an
    optional prefix. This aligns with VSCode's default `wordSeparators`,
    which already counted `@` as a separator — the previous `@?…` pattern
    was actually fighting the rest of the editor.
  - Completion items for procedures (both user-defined and system-catalog)
    now set `filterText` equal to the name without the `@` prefix. Display
    (`label`) and insertion (`insertText`) remain `@name(...)` — only the
    fuzzy-match input changes.
  Typing `call @a` now shows all procedures whose name starts with `a`,
  ranked by match quality, as expected.

## [0.7.0] — 2026-04-15

### Added
- **Clickable `inc` directives.** `Ctrl+Click` (or `Cmd+Click`) on the string
  literal in `inc "filename.gpp"` now opens the referenced file. Paths are
  resolved relative to the directory of the current `.gpp` file; absolute
  paths are honoured as-is. Both quote styles (`"..."` and `'...'`) and
  forward-slash subdirectories (`inc "lib/util.gpp"`) are supported. Missing
  files silently produce no link — this milestone is navigation only; parsing
  of included files, cross-file symbol resolution, and `@init_inc` diagnostics
  remain planned for the multi-file workspace milestone.
- **Smart procedure-call completion.** After typing `call `, completion items
  for your own procedures expand into a full snippet with tab-stops over the
  declared parameter names — e.g. selecting `@worker` for
  `@worker(integer x, numeric y)` inserts `@worker(${1:x}, ${2:y})`.
  Procedures without parameters insert just the name. Outside the `call`
  context procedures are still listed as plain identifiers so the snippet
  expansion never fires in positions where it would be syntactically invalid.

## [0.6.8] — 2026-04-15

### Added
- **Base snippets** for common GPPL constructs. Type the prefix and press
  `Tab` to expand with tab-stops at the interesting positions.

  | Prefix                        | Expands to                    |
  | ----------------------------- | ----------------------------- |
  | `procedure` / `proc`          | `@name ... endp`              |
  | `region` / `#region`          | `;#region ... ;#endregion`    |
  | `if` / `ife`                  | `if cond then ... endif`      |
  | `ifelse` / `ifel`             | `if ... then ... else ... endif` |
  | `while` / `wh`                | `while cond ... endw`         |
  | `call`                        | `call @procedure_name`        |
  | `cg` / `codegen`              | `{ nl, 'text' }`              |

  Snippets for `global` / `local` with a type-choice placeholder were
  already available since v0.6.4.

  Context-aware "smart" snippets (e.g. auto-filling procedure arguments
  from the symbol table on call-site completion) are planned for v0.7.0.

## [0.6.7] — 2026-04-15

### Fixed
- **Russian and German hover descriptions for system variables.** The RU/DE
  JSON catalogs were physically present on disk but silently excluded from
  the compiled server assembly — MSBuild was interpreting the `.ru.` / `.de.`
  filename segments as culture designators and routing those files into
  satellite-assembly generation instead of embedding them. As a result,
  `FindVariable(...).Summary` always returned the English text regardless of
  the requested locale, even though UI strings, parser messages, and
  procedure descriptions were translated correctly.
  - Resources are now embedded explicitly with `<WithCulture>false</WithCulture>`,
    guaranteeing all three locales end up in the main DLL.
  - Catalog loader rewritten to an overlay model: the English file is the
    single source of truth for the full variable list and types; locale
    files only override the `Summary` field. This matches the on-disk
    schema (EN is a list of `{name, type, summary}`, RU/DE are `name → text`
    dictionaries) and prevents the type information from being lost when a
    locale is applied.
- **7 regression tests** (`GpplSystemCatalogLocaleTests`) covering: EN baseline,
  RU overlay (Cyrillic present), DE overlay (umlauts/German stopwords), type
  preservation after overlay, RU procedure descriptions, unknown-locale
  fallback, and total variable count sanity check.

## [0.6.6] — 2026-04-15

### Added
- **Mandatory space inside code-generation braces.** Formatter now requires a
  space after `{` and before `}` in `{ ... }` blocks. Empty blocks are written
  as `{ }`.
  ```gppl
  { nl, ';TOOL: ' + tool_name }    ; was: {nl, ';TOOL: ' + tool_name}
  ```

### Changed
- **Formatter no longer bails out on parse errors.** Previously a single
  syntax error anywhere in the file silently disabled the formatter. Now
  the formatter runs on the best-effort parse tree and, for each line,
  keeps the formatted version when the lexer preserved all of the line's
  tokens; lines where tokens were lost or reordered by ANTLR error-recovery
  are preserved verbatim. Net effect: valid procedures around a broken one
  are still reformatted.

### Fixed
- **Line-structure preservation in error-recovered trees.** The formatter
  now syncs its output with source token line numbers, so collapsed
  statements (e.g. `if a==` merged with the next line during recovery)
  no longer shift subsequent lines in the formatted output.

## [0.6.5] — 2026-04-14

### Added
- **Full internationalization (i18n).** The extension now supports English
  (default), Russian, and German. The display language is detected
  automatically from VS Code's `locale` setting.
  - **System catalog translations:** all 948 system variable descriptions
    and 94 system procedure descriptions are now available in Russian and
    German — visible in hover tooltips and completion item details.
  - **Server-side UI strings:** parser error messages, semantic diagnostics,
    encoding warnings, hover labels, and completion details are localized.
  - **Client-side strings:** extension settings, command titles, and error
    messages are localized via `package.nls.{locale}.json` and
    `vscode.l10n.t()`.
- **Locale forwarding.** The VS Code display language is passed to the
  language server via `initializationOptions.gppl.locale`, enabling
  locale-aware responses from the first request.

### Changed
- Removed `.2022` suffix from system catalog JSON files (the data is not
  version-year-specific).

## [0.6.4] — 2026-04-09

### Added
- **Doc-comments from trailing comments.** Any trailing comment on a
  declaration line is now exposed as hover documentation and shown in
  completion items. Works for global/local variables, procedures, and
  applies to all variables in a multi-declaration:
  ```gppl
  global integer chuck_bypass  ; bypass chuck lock (lathe ops)
  global numeric x, y, z       ; coordinates  (applies to x, y, z)

  @set_units                   ; switches between mm and inches
  endp
  ```
  System symbols keep their documentation from the built-in catalog and
  are not overridden by user comments.
- **`;#region` / `;#endregion` folding markers** (C#-style). These are
  plain GPPL comments and can wrap any range — several procedures,
  a part of a procedure body, or a block of global code. Purely visual,
  no semantic meaning. Permissive parsing: `; #region` (with spaces) also
  works. Implemented both client-side (`language-configuration.json`) and
  server-side (`textDocument/foldingRange`) — the latter is required
  because VS Code does not merge folding sources and the server response
  replaces client-side markers once the LSP session is ready.
- **Snippet expansion for `global` / `local`.** Picking these keywords
  from autocomplete now inserts a snippet with a type-choice placeholder
  (`integer | numeric | logical | string`) followed by a name placeholder,
  ensuring the declaration is always syntactically complete.

### Changed
- **Syntax highlighting: word-form logical operators** (`and`, `or`, `not`)
  are now colored as keywords, matching how they read visually. The
  symbolic `!` stays as an operator.
- **Formatter preserves trailing-comment alignment.** Previously the
  formatter collapsed all whitespace before a trailing comment to a single
  space, breaking hand-aligned comment columns. Now the original column of
  each trailing comment is preserved; if the reformatted code overflows
  that column, the formatter falls back to one space to avoid overlap.
  Block alignment (aligning comments to a shared column across adjacent
  lines) is intentionally not implemented.

### Fixed
- **Extension no longer writes `.vscode/settings.json` into user folders.**
  Earlier versions forced `solidcam-gppl.trace.server` via
  `ConfigurationTarget.Workspace` on every activation, which physically
  created or modified `.vscode/settings.json` in whatever folder the user
  had opened. On folders under git this produced a permanently dirty
  working tree. Trace is now driven via `client.setTrace()` after
  `client.start()` — an in-memory `$/setTrace` LSP message with no disk
  side-effects. In production, the trace setting is read directly from
  user settings (default `off`) and is never overwritten. Existing
  `.vscode/settings.json` files created by older versions are left alone;
  users can delete them safely.

## [0.6.3] — 2026-04-09

### Added
- **Encoding diagnostic `GPPL3001`.** Warns when the file contains characters
  that cannot be saved in the target ANSI encoding. The diagnostic points at
  the first offending character and reports the total count.
- **Setting `gppl.encoding`** (`windows1252` | `windows1251`, default
  `windows1252`). Selects the target ANSI encoding used by `GPPL3001`.
  Changes take effect immediately — all open documents are re-diagnosed.
- **Default editor encoding for `.gpp`** set to Windows-1252 via
  `configurationDefaults` (`[gppl]` → `files.encoding: windows1252`,
  `files.autoGuessEncoding: false`). Users working with Cyrillic
  postprocessors should override both settings:
  ```json
  "[gppl]": { "files.encoding": "windows1251" },
  "gppl.encoding": "windows1251"
  ```
  The diagnostic intentionally does not offer a Quick Fix — use VS Code's
  built-in `Save with Encoding` / `Reopen with Encoding` to switch.

## [0.6.2] — 2026-04-08

### Fixed
- **Grammar: false-positive `GPPL1099 "Unexpected token"` in code generation
  blocks.** Two real-world SolidCAM postprocessor patterns were rejected by
  the parser:
  - **Multiple formatted outputs in one `{ ... }` block separated by
    juxtaposition** — e.g. `{ nl, ';'tool_number:'<T>z2.0(p)!=' ': 'tool_name_comment'' }`.
    Root cause: `unconditionalCodeGenerationMember: unformattedOutput | formattedOutput`
    was not left-factored, and SLL prediction mode (introduced in v0.6.1) cannot
    resolve such ambiguities. Rewritten as
    `unconditionalCodeGenerationMember: unformattedOutput formatOfOutput?`.
  - **Explicit `+` concatenation inside `{ ... }` blocks** — e.g.
    `{ nl, ';HEADER ' + upper(version) + ' ' + date }`. The grammar previously
    only allowed juxtaposition (`'a' 'b' c`); the `Plus` operator was missing.
    `codeGenerationStringExpression` now accepts `(Plus? stringExpressionMember)*`
    so both juxtaposition and explicit `+` work.
- **Test harness: parser tests now use `PredictionMode.SLL`** to match
  production. Previously they ran in implicit LL mode and silently masked
  SLL-specific grammar bugs (the v0.6.1 release was published assuming
  35/35 tests guaranteed SLL correctness — that assumption was wrong).

### Added
- **5 regression tests** in `GpplParserTests` covering both grammar bugs,
  including the exact strings from `test/fixtures/large_file.gpp:515 / 528 / 1108`,
  plus an anti-regression test ensuring the old juxtaposition style still parses.

### Changed
- **Decision 029** documents the left-factoring rule and the codegen `+`
  fix; **decision 028** corrected with a note that the original "tests pass
  identically" claim was based on a faulty test harness.

## [0.6.1] — 2026-04-08

### Changed
- **Parser: SLL-only mode (no LL fallback).** Performance investigation
  (2026-04-08) showed that the previous SLL → LL fallback strategy degraded
  4× on large files with syntax errors (median parse 285 ms → 65 ms on a
  4768-line file with 20 errors). LL re-parse with full-context lookahead
  was the sole bottleneck; SLL with `DefaultErrorStrategy` is sufficient for
  GPPL — all 35 diagnostic and code-action tests pass identically. See
  decision 028.

### Fixed
- **Production server log file is now actually created.** Previously the Serilog
  minimum level was set to `Error`, silently dropping all `[perf]` and
  diagnostic `Information` entries — the log file never appeared on disk.
- **Development server logs are now visible in the VS Code Output channel.**
  Switched the dev logger to a stderr-based console provider so the
  `LanguageClient` automatically routes them into the channel.
- **"Open Server Logs" command** now finds the correct log file — the client
  filename pattern (`yyyyMMdd`) is aligned with Serilog's rolling default.

### Added
- **Performance instrumentation** on the LSP hot path: `[perf] UpdateDocument`
  (parse + symbol table), `[perf] PublishDiagnostics`, and
  `[perf] SemanticTokens` log entries with timings, line counts, and token
  counts. Always-on observability for diagnosing future regressions.

## [0.6.0] — 2026-04-08

### Added
- **Code Actions / Quick Fixes** (Ctrl+.) for parser and semantic diagnostics:
  - `GPPL1001` Close unterminated string literal
  - `GPPL1011` Insert missing closing `}` for code generation block
  - `GPPL1020` / `GPPL1021` / `GPPL1022` Insert missing `endp` / `endif` / `endw`
  - `GPPL2001` Rename variable conflicting with system name (`*_custom` suggestion)
  - `GPPL2002` / `GPPL2003` Remove duplicate variable declaration (single-ident or full-line)
- **Stable diagnostic codes** — every parser and semantic diagnostic now carries a
  `GPPL1xxx` (syntax) or `GPPL2xxx` (semantic) code that Quick Fixes target.
- **Code generation block awareness** in parser error messages — unclosed `{ ... }`
  blocks now report `Missing closing brace '}'` instead of a generic ANTLR error.
- **Semantic token modifiers** — `boolean` (true/false) and `interrupt`
  (abort/exit/break/return) for richer themable highlighting.

### Changed
- **Parser performance: SLL → LL fallback strategy.** Valid documents are now
  parsed in a single fast SLL pass; only files with syntax errors fall back to
  the full LL prediction with error recovery. Noticeable speedup on large files.
- **Debounced `didChange` (150 ms)** — rapid typing no longer triggers a parse
  on every keystroke; handlers briefly serve the previous snapshot, diagnostics
  settle shortly after the user stops typing.
- **System catalog lookups** no longer allocate via `ToLowerInvariant()` —
  dictionaries already use `OrdinalIgnoreCase`, removing per-lookup allocations.
- **Symbol table** precomputes the procedure list at build time (`GetProcedures`
  is now O(1) instead of linear scan).
- **TextMate grammar** — string literals now terminate at end-of-line, preventing
  unclosed strings from bleeding colorization into following lines (the LSP
  diagnostic + Quick Fix take over from there).
- **Boolean constants** are now highlighted as read-only default-library
  variables (consistent with system constants) instead of numbers.
- README — added VS Marketplace badges and marketplace install instructions.

### Fixed
- `NoViable alternative` errors inside code generation blocks and procedure
  argument lists now produce accurate hints (missing `}` / `)`) based on the
  parser rule invocation stack instead of echoing the raw token.

## [0.5.4] — 2026-04-07

### Changed
- Renamed `displayName` from "SolidCAM GPPL IDE" to "SolidCAM Postprocessor IDE" (marketplace display name was already taken)

## [0.5.3] — 2026-04-07

### Changed
- Renamed extension `name` from `solidcam-gppl-ide` to `vscode-gppl-ide` (marketplace name was already taken)

## [0.5.2] — 2026-04-07

### Fixed
- Corrected `repository.url` in package.json to point to the actual GitHub repo

## [0.5.1] — 2026-04-07

### Fixed
- README image links now use absolute GitHub URLs (marketplace doesn't support relative paths)

## [0.5.0] — 2026-04-06

### Added
- **Full Semantic Highlighting** — all syntax highlighting now provided by LSP instead of TextMate
  - Keywords, operators, numbers, strings, comments, built-in functions
  - TextMate grammar reduced to minimal (comments + strings for pre-LSP fallback)
  - No more conflicts between TextMate and LSP highlighting
- **Humanized Diagnostics** — clear, context-aware error messages instead of raw ANTLR output
  - Rule invocation stack for precise context (e.g., "Missing 'endif' - 'if' block is not closed before 'endp'")
  - Missing closing parenthesis detected from grammar context
  - Unterminated string literal detection
  - Type keyword set recognition (e.g., "Expected a type keyword (integer, numeric, logical, string)")
- **Cascading Error Suppression** — lexer errors no longer produce misleading parser error cascades

### Changed
- System variable redeclaration severity changed from Warning to Error (matches SolidCAM runtime behavior)
- Parser service now returns token stream for full semantic token coverage

## [0.4.0] — 2026-04-03

### Added
- **System Catalog** — 950+ system variables and 94 system procedures from SolidCAM reference
  - Completion with type and description
  - Hover with summary from catalog
  - Semantic tokens: `defaultLibrary` + `readonly` modifiers for system symbols
  - Lazy registration: system symbols resolved on first reference in user code
- **Document Formatting** (Shift+Alt+F) — CST-based formatter
  - Indentation: 2 spaces per level (proc body, if/while blocks)
  - Operator spacing: `=`, `==`, `+`, `-`, `*`, `/`, comparisons
  - Power `^` without spaces: `x^2`
  - Unary sign without trailing space: `-x`
  - Preserves empty lines, comments, string literals
  - Only formats files with no parse errors

### Changed
- System variable descriptions cleaned: 207 duplicate entries merged into single descriptions
- Embedded JSON resources (variables + procedures) loaded at server startup

## [0.3.0] — 2026-04-03

### Added
- Document Symbols (Outline panel, Breadcrumbs, Ctrl+Shift+O)
  - Hierarchical: procedures → parameters + variables (global & local)
- Signature Help on procedure calls (trigger: `(` and `,`)
- Completion after `call` — only procedures with snippet insertion
- Document Highlight (definition + references highlighting)
- Folding Ranges (proc/endp, if/endif, while/endw, comment blocks)
- FullRange for procedures (accurate folding and Outline)

### Changed
- Completion: procedures show signature in detail
- FindProcedureAtPosition uses FullRange instead of heuristic
- Prod mode resets trace to `off` if left from dev session

## [0.2.0] — 2026-04-02

### Added
- Semantic highlighting (variables, procedures, parameters, types, scope keywords)
- Go to Definition (F12)
- Find All References (Shift+F12)
- Rename Symbol (F2) with scope awareness
- Symbol Table infrastructure (single-parse architecture)
- Scope-aware completion (user-defined symbols visible in current scope)
- Semantic diagnostics (variable redeclaration)
- Hover shows symbol kind, type, scope, reference count
- `endp` highlighted as function, `global`/`local` as namespace, types as class

### Changed
- Hover and completion now use cached symbol table instead of re-parsing
- Dev trace via workspace configuration (persistent across reloads)

## [0.1.0] — 2026-04-02

### Added
- Syntax highlighting for `.gpp` files
- Diagnostics (parse errors)
- Hover information
- Auto-completion
- Command "SolidCAM GPPL: Open Logs"
