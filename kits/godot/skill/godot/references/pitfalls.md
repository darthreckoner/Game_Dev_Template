# Godot pitfalls learned in projects

These are engine and tooling behaviours that each cost a project real time. Every row was verified in a project, and the evidence column says where. Read this before automating tests, measuring performance or building large worlds. New rows come from every project, through the template's `docs/process/LESSONS_LEDGER.md`.

Versions: Godot 4.7.2, Forward+, Jolt, Windows, unless a row says otherwise.

## Project setup and source control

| Pitfall | Do this | Evidence |
|---|---|---|
| A fresh checkout or worktree has no `.godot/` import cache, so headless tests time out silently. | Run `godot --headless --editor --import --quit` once in every new checkout or worktree before any test. | Backcountry Expedition (BE) STATE friction log; recurred across every parallel worktree |
| Opening the editor or importing rewrites line endings in many `.import` files and `default_bus_layout.tres`, which creates noise diffs. | Leave that churn unstaged and commit only intended files. Consider `.gitattributes` for these paths. | BE, T-043–T-052 reports |
| Committed data files (JSON, raw) get CRLF on a Windows checkout, which breaks byte-identity tests. | Mark generated data `-text` or `eol=lf` in `.gitattributes`. | BE T-033 and T-034 |
| Python's `write_text()` on Windows defaults to cp1252, so non-ASCII text becomes invalid UTF-8 in GDScript. | Always pass `encoding="utf-8"`. | BE T-033 friction |
| Git Bash heredocs break GDScript, and `python -` with redirected stdin opens a REPL that hangs. | Write scripts to an ignored `work/` folder and run them as files. | BE friction log, which recorded three recurrences; recurred ~9 times 2026-11-20/21 (BE, `docs/process/retro-2026-11-21.md` L14) |
| Two Godot instances on one project folder corrupt `.godot/` and scenes. | Give each coder its own worktree, and never run two editors on one folder. | BE agent lineup |
| Git ignores a scratch folder, but Godot still discovers its GDScript and registers duplicate global classes. | Put `.gdignore` in the scratch folder before copying `.gd` files there; rebuild the import/class cache after a duplicate-class startup. A Git ignore is not an engine ignore. | BE, `docs/captures/T-044/diagnostics/FRICTION.md`, invalid C startup |
| A Windows PowerShell `Tee-Object` log was UTF-16 while its collector assumed UTF-8, stopping evidence collection. | Detect the BOM when reading existing logs, or explicitly control the writer's encoding. Check the decoded result before using it to drive a dependent step. | BE, same T-044 friction log; `C:/Dev/Backcountry Expedition Playtest/docs/playtests/2026-11-02-controls-audio.md`, finalization friction |
| A pinned Godot executable exists but `godot` is absent from the shell's PATH; discovering this after a long queue wastes the slot. | Resolve and check the configured executable before requesting an engine slot. | BE, `docs/captures/T-086/REPORT.md`, Friction: the bare command waited 38 minutes before exit 127; the coder prompt now names the installed executable. |
| A literal newline inside a GDScript string changed when Git checked it out as CRLF, corrupting generated shader directives. An LF worktree passed. | Use explicit newline escapes in generated source. Exercise both LF and CRLF input and compile the generated shader in the receiving checkout. | BE, `docs/captures/T-081/REPORT.md`: 42 checks and a deliberately malformed directive rejected by the shader compiler. |
| Type inference from a dynamically typed world or untyped Array element can prevent a GDScript from loading; a scenario may report only a missing node. | Declare the concrete type at the dynamic boundary and read the engine parse log before diagnosing downstream scenario state. | BE, `docs/captures/T-078/REPORT.md`, Friction; `T-101/REPORT.md`, Friction; `T-126/REPORT.md`, live collision probe. |
| A fresh worktree's first `--editor --import` takes 6-20 min and writes hundreds of untracked files (extracted GLB textures, `.import` sidecars, `.uid`). | Decide once on the main branch whether import outputs are committed or ignored; budget the first import in the brief. | BE, `docs/process/retro-2026-11-21.md` L11; T-291 |
| Windows PowerShell 5.1 under `$ErrorActionPreference = 'Stop'` turns a native program's stderr into a terminating error. | Run engine commands with `Continue` (or in a job) and check the exit code. | BE, `docs/process/retro-2026-11-21.md` L15; T-283 |
| PowerShell `*>`, `Tee-Object -Append` and `Start-Job` output are UTF-16; `grep` sees nothing. | Write logs with `Out-File`/`Add-Content -Encoding utf8`. | BE, `docs/process/retro-2026-11-21.md` L15; T-268, T-283 |
| PowerShell can swallow `--` before Godot's user arguments, and `@($a + 1, $b + 1)` parses as `$a + (1, $b) + 1`. | Use the stop-parsing token or an argument array; parenthesise each element. | BE, `docs/process/retro-2026-11-21.md` L15; T-269, T-283 |
| A file list written by Python on Windows has CRLF endings, so `xargs git add` stages nothing. | Strip `\r` or pass paths with `git add --pathspec-from-file`. | BE, `docs/process/retro-2026-11-21.md` L15; T-291 |
| `git worktree remove` fails half-way when the calling shell's current folder is inside the worktree. | Leave the folder before removing it. | BE, `docs/process/retro-2026-11-21.md` L15; T-291 |
| In a reused check folder, `git clean` removes textures the import cache still lists as imported, giving false test failures; leftover untracked files block the next checkout. | Delete `.godot` together with any `git clean`, re-import, and confirm the checkout applied before starting a run. | BE, `docs/process/retro-2026-11-21.md` L26; T-270, T-276 merges |
| A seeded import cache can omit ignored textures extracted beside a GLB. | In a disposable checkout, verify the dependent textures resolve after seeding and compare with a plain import if they fail. | Backcountry Expedition, T-378, friction log 2026-12-02. |
| A resource tuning file can hold typed vectors that a JSON decoder rejects. | Read typed resource values through the engine or handle the supported value types explicitly in offline tooling. | Backcountry Expedition T-348, friction log 2026-12-01, Vector2 and Vector4 entries broke three capture runners. |

## Headless testing and scenarios

| Pitfall | Do this | Evidence |
|---|---|---|
| Headless frames outrun physics, so a hold measured in frames is far too short. | Time holds with `wait_seconds` or physics steps. | BE T-028 |
| `Engine.get_physics_frames()` keeps counting while the tree is paused. | Assert pause with your own counter that only advances in an unpaused `_physics_process`. | BE T-036 |
| `RenderingServer.frame_post_draw` doesn't fire headless. | Count frames differently in headless runs, and label which counter you used. | BE T-039 |
| A one-frame `wait` finishes at once, so an `until` straight after a teleport reads the previous frame's metrics. | Wait two frames after any instant state change before asserting. | BE T-028 and T-033 |
| A test can pass every check and still exit with "RID allocations leaked" or "resources still in use". Runners that check stderr then mark it failed. | Free what the test creates before `quit()`. | BE integration run, T-052 |
| A test whose scenario finished but whose process never exits hangs the runner. | Give every test a timeout, and make the runner record a timeout as a failure and continue. | BE integration run, T-052 |
| Godot 4.7.2 maps `ui_accept` and `ui_cancel` to no gamepad buttons by default. | Bind pad buttons to the UI actions yourself. | BE T-036 |
| An editor import can crash with no logged errors, or exit zero while logging errors. | Check exit status and decoded diagnostics independently. A crashed import invalidates dependent checks; retain the failed invocation when recording a clean retry. | BE, `docs/captures/T-071/REPORT.md` (exit `0xC0000005`); `T-126/REPORT.md` (zero-exit `f.is_null()` errors). |
| A wall-clock settle and a gap between input programs allow different numbers of physics steps, changing a creeping vehicle's start under load. | Stage with physics steps, hold the vehicle through program boundaries, and assert pose, speed and contacts at launch. Preserve real-time waits where paused UI or audio actually requires them. | BE, `docs/captures/T-115/REPORT.md` and `T-116/REPORT.md`; setup exceptions for S52 and S131 remain explicit. |
| A repeat-run script deleted every `ra-*` sandbox, including another active run's files, producing 49 invalid failures. | Clean only the exact sandbox owned by that run. Concurrent runs in one checkout still need separate artifact paths. | BE, `docs/captures/T-121/REPORT.md`, invalid merge-tier attempt; its loop now uses its own sandbox path. |
| Editing generated scenario JSON alone loses assertions on the next regeneration. | Update its generator and regenerate; inspect the resulting diff for preserved assertions. If no generator exists, identify that limitation instead of claiming reproducibility. | BE, `docs/captures/T-116/REPORT.md`, Findings: S121 had assertions absent from `make_t091.py`; S8 and S74 had no generators. |
| `--check-only` catches GDScript parse errors in seconds but does not compile shaders. A shader that fails to compile draws nothing and a capture still reports numbers. | Run `--check-only` before every long rendered run, and grep the run log for `SHADER ERROR` after any run that builds a shader. Do not chain rendered runs after a failed check. | BE, `docs/process/retro-2026-11-21.md` L16; T-270, T-271, T-276 |
| An autoload's global name is not compiled in a bare `--script` test ("Identifier not found"). | Load the script by path, or read the needed constant from the file. | BE, `docs/process/retro-2026-11-21.md` L19; T-268 |
| A headless Godot that hits a runtime script error does not quit, holding its engine slot. | Give every run a watchdog and make probe scripts quit on their own errors. | BE, `docs/process/retro-2026-11-21.md` L19; T-283 (four processes held slots ~45 min) |
| Agent-tool background commands are capped (10 min or 2 h); long rendered sweeps die part-way. | Start long runs detached (`Start-Process`) with a log and a watchdog, and watch the log. | BE, `docs/process/retro-2026-11-21.md` L12; T-270, T-266, T-283 |
| `JSON.stringify` does not round-trip integer values (2 becomes 2.0). | Insert generated blocks as text, or compare numerically. | BE, `docs/process/retro-2026-11-21.md` L19; T-276 |

## Performance measurement

| Pitfall | Do this | Evidence |
|---|---|---|
| Building independent terrain blocks in series can dominate world opening. | Resolve live nodes before dispatch. Share read-only inputs, give each WorkerThreadPool job its own output and scratch cache, join before consumption and install in stable order. Keep a serial path for nested callers. | [BE, opening the valley](https://github.com/darthreckoner/Backcountry/blob/6984948b201fb2934b255990e6ade3eafa0d7fb7/docs/reviews/2026-12-12-valley-performance.md#opening-the-saved-valley) |
| `Performance.TIME_PHYSICS_PROCESS` is the largest step in the last second, refreshed once a second. It is not a per-step time, so reading it every step shows false 13–24 ms "spikes". | Time steps yourself with `Time.get_ticks_usec()`. | BE T-034 and T-039 |
| GPU timings taken while another Godot instance runs are invalid. | Hold one named OS mutex for every engine launch, and time only when no other Godot process exists. Log that check. | BE comparison slice |
| In a window, `--disable-vsync` may still lock to the display rate. | Use GPU ms (`viewport_get_measured_render_time_gpu`) as the budget metric, not fps. | BE T-039 |
| `--max-fps 60` shows a frame-time p99 of about 19 ms of limiter jitter even when the GPU is idle. | Don't judge a 60 fps budget from a capped run on a higher-refresh display. | BE T-039 |
| Light GPU shots, around 1 ms, can swing 30%+ between runs. | Compare heavy shots for repeatability, and report run-to-run spread. | BE T-039 |
| Autosaving on the main thread caused a 7–8 ms hitch. | Write saves on a worker thread. | BE T-039 |
| A successful process exit can measure a paused game or a decorated window smaller than the required viewport. | For each qualifying interval, verify actual window/viewport/texture dimensions and render scale; reject pauses and require the intended physics progress and travel. Keep invalid invocations as diagnostics. | BE, `docs/captures/T-044/diagnostics/FRICTION.md`, 1920x1061 preflights and paused C2 invocation |
| Serializing every headless check behind the rendering lock creates a queue even when isolated checks can share the machine. | Permit bounded headless concurrency only after per-step user data, artifacts, timeout/child cleanup and serial/parallel verdict equivalence are verified. Keep rendering, GPU timing and native-audio qualification exclusive; synchronize wrapper versions across worktrees. | BE, `docs/captures/T-107/REPORT.md` and `T-110/REPORT.md`: sandboxed engine slots and equivalent verdicts; old-wrapper transition and import churn remain documented limitations. |
| The engine lock does not cover non-Godot GPU users; a Blender process at 97% GPU spoiled a cost run without warning. Means over 240 frames swung 1.8 ms where medians of 300 frames over 4 interleaved rounds held to 0.03 ms. | Check GPU load before timing, and report medians of interleaved rounds. | BE, `docs/process/retro-2026-11-21.md` L18; T-279, T-277 |
| The GPU timestamp unit can differ from the documentation for the engine version. On Godot 4.7.2 the measured timestamps were nanoseconds. | Check the conversion against a frame of known duration before reporting pass costs. For that measured backend divide nanoseconds by 1,000,000 for milliseconds. | Backcountry Expedition, T-380 capture report, 2026-12-01. |
| A process interval can contain draw N and physics N+1. A viewport CPU spike appeared one sample later on two drivers. | Record process, physics and draw IDs and timestamps. Verify counter alignment on a sharp event before attributing a stall. A viewport readout cannot establish when the display presented a frame. | [BE, timing traps](https://github.com/darthreckoner/Backcountry/blob/6984948b201fb2934b255990e6ade3eafa0d7fb7/docs/reviews/2026-12-12-valley-performance.md#timing-traps) |
| Numbering all parent probes before nested children charged time to the wrong subtree on every measured frame. | Follow actual callback order, including priorities. Compare the sum of disjoint brackets with the outer timer. Reject an impossible sum before optimizing the named node. | [BE, 10,364 overlapping rows](https://github.com/darthreckoner/Backcountry/blob/6984948b201fb2934b255990e6ade3eafa0d7fb7/docs/reviews/2026-12-12-valley-performance.md#timing-traps) |
| Two physics callbacks can charge the same optional streaming allowance twice in one process frame. | Sum queued work by process frame and share the remaining allowance on measured paths. Preserve immediate nearby collisions, teleport coverage, progress and an explicit fallback. | [BE, collision streaming](https://github.com/darthreckoner/Backcountry/blob/6984948b201fb2934b255990e6ade3eafa0d7fb7/docs/reviews/2026-12-12-valley-performance.md#how-the-vulkan-changes-work) |
| Fewer GPU milliseconds accompanied worse frame pacing on one renderer. | Measure wall percentiles and slow intervals per distance on each active driver. Check the runtime driver, fallback and viewport state after switching worlds. | [BE, paired drives](https://github.com/darthreckoner/Backcountry/blob/6984948b201fb2934b255990e6ade3eafa0d7fb7/docs/reviews/2026-12-12-valley-performance.md#driving-comparisons) |

## Rendering

| Pitfall | Do this | Evidence |
|---|---|---|
| A MultiMesh still submits vertices when every instance has shrunk to zero in the shader. | Use the closest possible instance distance to the actual camera, the shader's distance metric and the last possible fade. Allow for camera motion, tuning and fresh uploads. Keep residency independent. | [BE, grass](https://github.com/darthreckoner/Backcountry/blob/6984948b201fb2934b255990e6ade3eafa0d7fb7/docs/reviews/2026-12-12-valley-performance.md#how-the-vulkan-changes-work) |
| A terrain occluder derived from stale heights can cover an edited cut. | Use a conservative lower bound for every adjoining chunk and LOD. Exclude uncertain regions and retire the proxy before changes. Check cuts, camera jumps and world exit. | [BE, ridges](https://github.com/darthreckoner/Backcountry/blob/6984948b201fb2934b255990e6ade3eafa0d7fb7/docs/reviews/2026-12-12-valley-performance.md#how-the-vulkan-changes-work) |
| Hand-built terrain meshes with the wrong winding render lit upside down, and skirts show through LOD gaps as pale dots. | Check winding with a lit test render, and shade skirts like the surface above them. | BE T-033 |
| `visibility_range` is measured to the centre of the node's AABB, so a cell-sized node can't honour a short range tier. | Use script-managed per-variant buffers for short near tiers. | BE T-034 |
| SDFGI with a flat-colour ambient and no sky adds strong bounce light that washes near ground toward white. | Re-measure the calibrated look before enabling SDFGI, and keep it behind a key. | BE T-039 |
| `dFdx`/`dFdy` inside per-pixel branches spike where a 2×2 quad straddles two branches, giving dark seams at material boundaries. | Skip derivative-based terms in quads where the branch flags differ, or compute them outside the branches. | BE T-051 |
| Alpha to Coverage does nothing without MSAA. | Expect hard cut-out edges unless MSAA 3D is on. | BE T-034 research |
| A headless material test cannot read the rendered texture through `ImageTexture.get_image()` in the tested path; a metadata value checks configuration only. | Use headless rules for configuration and a rendered capture/readback for the visible material claim. | BE, `docs/captures/T-079/REPORT.md`, Friction: empty headless image; rust-strength assertion uses metadata. |
| A 2D overlay that is not inside a CanvasLayer darkens 3D captures; SMAA gives false overlaps in pixel-exact masks; the first measured case after load can be empty; `Camera3D.unproject_position` uses the previous placement until a frame passes. | Set `root.canvas_cull_mask = 0` for captures, turn SMAA off and render scale 1 for masks, warm up one case, and project from the camera's own transform. | BE, `docs/process/retro-2026-11-21.md` L17; T-270, T-271, T-276 |

## Physics (Jolt)

| Pitfall | Do this | Evidence |
|---|---|---|
| `HeightMapShape3D` must have `map_width == map_depth` to become a Jolt height field; otherwise it becomes a slow mesh. | Use square, padded chunks. | BE T-033 |
| Jolt's default `max_bodies` is 10,240. Scattering one body per tree or rock overflows it silently: creation fails, with one error. | Use compound static bodies per cell, streamed in a ring around each vehicle, or raise the limit. | BE T-034 |
| A tyre model with no static friction lets a parked vehicle creep downhill. | Add an explicit parking hold. | BE T-035 |
| A float32 `Vector2` intermediate can round a point just below a grid midpoint into the next surface sample. | Match the authoritative scalar grid arithmetic and test both axes and surface orderings against an independent raw-grid example. Do not add an exclusion margin to hide the mismatch. | BE, `docs/captures/T-045/REPORT.md`, Clearance diagnosis: three grass-on-talus records |

## UI and input

| Pitfall | Do this | Evidence |
|---|---|---|
| Windows system fonts (Bahnschrift, Segoe UI, Consolas) can't be redistributed. | Load them by name with `SystemFont`, never copy the files, and keep a fallback chain. | BE T-041 research |
| Godot 4.5+ uses SDL3, which gives no DualSense adaptive triggers and no lightbar effects. | Plan rumble only, gated on `has_joy_vibration()`. | BE ui-input dossier F1 |
| Closing a menu with a button that is also a gameplay action fires that action. | Wait until the button is released before resuming play. | BE T-036 |

## Audio

| Pitfall | Do this | Evidence |
|---|---|---|
| Headless audio rules use the Dummy driver, so a passing rule test does not exercise the native audio device or scheduling. | Record the actual audio driver; run playback/phase checks through the native backend when that is the claim. Keep subjective sound quality as a separate listening result. | BE combined preview, `C:/Dev/Backcountry Expedition Playtest/docs/playtests/2026-11-02-controls-audio.md`: Dummy rule run and 36 WASAPI checks; listening pending |
| A raw pitch step per rendered frame changes with frame duration, so a long headless frame can fail a smooth-rate limit. | Record elapsed time and express the measurement at the specified time base. Replay hand-worked short/long-frame cases and a real excessive jump; preserve the stated rate limit. | BE, `docs/captures/T-120/REPORT.md` and `T-121/REPORT.md`: recorder-only normalization, nine rule checks and 25 reported S74 passes; native sound unchanged by that measurement fix. |
