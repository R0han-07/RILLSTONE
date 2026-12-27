# TECHNICAL_DESIGN.md — Godot 4.8 Technical Architecture: Rillstone

**Engine:** Godot Engine **4.8-stable** (MIT, released 10 Dec 2026)  
**Scripting:** GDScript (statically typed; zero C# / GDExtension)  
**Renderer:** `mobile` (Vulkan 1.0+ primary) with verified `gl_compatibility` (GLES3) fallback  
**Build Pipeline:** Godot Android Editor + **GABE** (Godot Android Build Environment, stable 2 Jun 2026) for Gradle AAB/APK exports

---

## 1. Key Project Settings (`project.godot`)

| Setting Key | Value | Reason |
| --- | --- | --- |
| `application/config/name` | `"Rillstone"` | Display name |
| `display/window/size/viewport_width` | `720` | Portrait reference width |
| `display/window/size/viewport_height` | `1280` | Portrait reference height (`9:16` baseline) |
| `display/window/stretch/mode` | `"canvas_items"` | Crisp UI across tall/foldable Android screens |
| `display/window/stretch/aspect` | `"expand"` | Reveals extra sky/plinth on taller ratios (`9:20`, `9:21`) with zero letterboxing |
| `display/window/handheld/orientation` | `1` (Portrait) | Locked portrait per UX research |
| `rendering/renderer/rendering_method.mobile` | `"mobile"` | Primary 3D mobile renderer (fallback to `gl_compatibility` tested at M1!) |
| `rendering/rendering_device/fallback_to_opengl3` | `true` | Safety net on older Vulkan-less GPUs |
| `rendering/lights_and_shadows/directional_shadow/size.mobile` | `1024` | Crisp low-bandwidth shadow map (upgrade to `2048` only if Vivo benchmark passes with headroom) |
| `rendering/anti_aliasing/quality/msaa_3d` | `1` (`2× MSAA`) or `0` on Balanced preset | Sharp brass grooves without mobile GPU stall |
| `input_devices/pointing/emulate_touch_from_mouse` | `false` (on device; `true` optional in editor) | Pure touch event path |
| `input_devices/pointing/emulate_mouse_from_touch` | `true` (Control buttons only) | Seamless Godot UI `Button` response |

**Android Export Preset Rules:**
- `permissions/internet = false` (zero network!)
- `gradle_build/use_gradle_build = true` for Play Store AAB; `false` allowed for rapid non-Gradle debug APK tests.
- `gradle_build/target_sdk = "36"` (Android 16, mandatory since 31 Aug 2026).
- `gradle_build/min_sdk = "26"` *(target floor; verify Godot 4.8 Android template default at M1)* (Android 8.0 Oreo baseline).
- `architectures/arm64-v8a = true` (mandatory 64-bit; 16 KB page-size compliant natively in Godot 4.5+ / 4.8).
- `architectures/armeabi-v7a = false` initially (smaller APK; toggle on only if older 32-bit target audience is desired).
- `gradle_build/minification = true` on release Gradle builds (test thoroughly before shipping).

---

## 2. Final Project Folder Structure

```text
res://
├── project.godot
├── docs/                           # Copies of blueprint markdown files + LICENSES.md
├── scenes/
│   ├── boot/
│   │   └── main_app.tscn           # Persistent root (scene transition host + UI layer)
│   ├── screens/
│   │   ├── title_screen.tscn       # Live rotating sunlit courtyard diorama + Play
│   │   ├── chapter_select.tscn     # 4 chapters + progress rings
│   │   ├── level_select.tscn       # 12 courtyard cards per chapter
│   │   ├── gameplay.tscn           # World container + CameraRig + HUD overlay
│   │   └── settings_modal.tscn     # Audio, haptics, accessibility, licences, reset
│   ├── gameplay/
│   │   ├── courtyard_world.tscn    # Sky, lighting rig, ocean/mist plane, diorama anchor
│   │   ├── orb_actor.tscn          # Brass marble mesh + Trail3D (Godot 4.8) + shadow blob
│   │   ├── chime_bell.tscn         # Hanging bronze chime + glow halo + ring glyph
│   │   └── lotus_basin.tscn        # Basin tiles, water shader plane, blooming petals
│   ├── tiles/                      # Reusable modular 3D tile scenes
│   │   ├── tile_base.tscn
│   │   ├── tile_straight.tscn
│   │   ├── tile_corner.tscn
│   │   ├── tile_tsplit.tscn
│   │   ├── tile_overpass.tscn
│   │   ├── tile_chute.tscn
│   │   ├── tile_slider.tscn
│   │   ├── tile_switch_plate.tscn
│   │   ├── tile_bridge.tscn
│   │   ├── tile_bumper.tscn
│   │   ├── tile_turnstile.tscn
│   │   └── tile_spout.tscn
│   └── ui/
│       ├── hud_overlay.tscn
│       ├── pause_dialog.tscn
│       ├── results_card.tscn
│       ├── licences_view.tscn
│       └── tutorial_hint_glyph.tscn
├── scripts/
│   ├── autoload/
│   │   ├── GameState.gd            # Active chapter/level, app phase state machine
│   │   ├── SaveManager.gd          # Atomic local JSON save/load/backup/migration
│   │   ├── AudioManager.gd         # SFX pool, pentatonic chimes, ambient crossfade
│   │   └── SceneRouter.gd          # Smooth fade transitions, Android back stack
│   ├── core/
│   │   ├── LevelData.gd            # Typed Resource/dict parser for JSON courtyards
│   │   ├── LevelBuilder.gd         # Instantiates modular 3D tiles from LevelData
│   │   ├── TileController.gd       # Rotation/rail state, tween anims, connectivity ports
│   │   ├── OrbSimulator.gd         # Deterministic spline-along-grid simulation engine
│   │   ├── PreviewTracer.gd        # Projects golden dotted path (up to 3 tiles from spout)
│   │   ├── TouchInputRouter.gd     # Raycast tap vs rail-drag vs sky-orbit disambiguator
│   │   └── CameraRig.gd            # Portrait auto-framing, clamped orbit, subtle run follow
│   ├── visual/
│   │   ├── ChapterPalette.gd       # 4 biome lighting/sky/material override presets
│   │   ├── ProceduralTileMesh.gd   # Helper generating bevelled sandstone channels if needed
│   │   └── VfxPool.gd              # Pooled dust puffs, sparks, lotus petals
│   ├── ui/
│   │   ├── HudController.gd
│   │   ├── LevelSelectController.gd
│   │   ├── SettingsController.gd
│   │   └── SafeAreaPadding.gd      # Android notch/cutout/gesture-bar inset adapter
│   └── tools/
│       └── LevelSolver.gd          # Headless solver verifying all 48 JSON levels
├── data/
│   ├── chapters.json               # Metadata, palette IDs, unlock thresholds
│   └── levels/
│       ├── ch01_01.json ... ch01_12.json
│       ├── ch02_01.json ... ch02_12.json
│       ├── ch03_01.json ... ch03_12.json
│       └── ch04_01.json ... ch04_12.json
├── assets/
│   ├── models/                     # Verified CC0 Kenney Marble Kit / Nature Kit .glb subsets
│   ├── materials/                  # Shared StandardMaterial3D .tres (max 6–8 core mats)
│   ├── textures/                   # 1K/512px JPG/PNG ambientCG CC0 PBR maps
│   ├── audio/
│   │   ├── sfx/                    # OGG Vorbis / WAV mono SFX
│   │   └── ambient/                # OGG Vorbis stereo ambient loops (compressed)
│   ├── fonts/                      # Fraunces & Plus Jakarta Sans static/variable TTF (OFL)
│   ├── shaders/                    # Stylized water, dotted preview arc, sky gradient
│   └── ui/                         # Vector SVGs & Kenney UI icons
└── README.md
```

*(Note: No folder starts with `_`, complying with Godot's Android Gradle packaging rule.)*

---

## 3. Core Script Specifications

| Script | Responsibility | Key Dependencies | Signals Emitted | Error Handling |
| --- | --- | --- | --- | --- |
| `GameState.gd` (Autoload) | Holds app state enum (`TITLE`, `SELECT`, `EDITING`, `RUNNING`, `PAUSED`, `WON`), current level index, undo stack count | `SaveManager` | `state_changed(old, new)` | Rejects invalid transitions; autosaves on pause/win |
| `SaveManager.gd` (Autoload) | Loads/saves `user://save_v1.json` atomically (`save_v1.tmp` → `rename`, keeps `.bak`) | `FileAccess`, `JSON` | `save_loaded()`, `save_failed(reason)` | Validates schema & version; recovers `.bak` if corrupt; initializes fresh defaults on missing file |
| `AudioManager.gd` (Autoload) | Manages pooled `AudioStreamPlayer` SFX nodes, pentatonic pitch ratios (`1.0, 1.122, 1.26, 1.498, 1.682`), ambient loop cross-fade | `AudioServer` buses (`Master`, `SFX`, `Ambient`) | None | Safe no-op if audio stream missing; respects mute toggles instantly |
| `SceneRouter.gd` (Autoload) | Fade-transition scene switcher + Android back-gesture stack handler | `ColorRect` overlay | `transition_finished()` | Guards re-entrant taps during fade (`is_transitioning`) |
| `LevelData.gd` | Parses JSON level schema into typed arrays of `TileSpec`, `ChimeSpec`, `LinkSpec`, `par_moves`, `solution_hint` | `JSON`, `FileAccess` | None | Returns `ERR_INVALID_DATA` + clear console message if spout/basin missing or coords duplicate |
| `LevelBuilder.gd` | Clears old diorama, spawns tile scenes into `GridContainer3D`, wires switches↔bridges, triggers `CameraRig.frame_bounds()` | `LevelData`, `ChapterPalette` | `level_built(bounds_aabb)` | Frees orphan nodes safely; validates unknown tile types cleanly |
| `TileController.gd` | Stores grid coord `(x,y,z)`, `rotation_step` (`0..3`), `rail_slots`, `locked`, pure `route_port(entry_dir)` | `Tween` | `tile_moved(tile)` | **Blocks interaction during `RUNNING` only**; during `EDITING` tween, **queues next 90° CW step deterministically** (`(rotation_step + 1) % 4`) and updates tween target smoothly! |
| `OrbSimulator.gd` | **PURE `RefCounted` simulation engine (ZERO `Node3D`, `AudioManager`, or `VfxPool` references!)**. Synchronously computes full `SimTrace` (`Array[SimStep]`, events, cycle hash `(pos, entry_dir, switch_bits, fork_bits, turnstile_bits)`, final status: `WON`/`BLOCKED`/`CYCLE`/`INVALID`) | `LevelData` rules only | None (returns immutable `SimTrace` data) | **100% FPS-independent** — identical output headless or at 5–120 FPS! |
| `OrbPlaybackController.gd` | **Presentation layer (`Node3D`)** animating brass orb along precomputed `SimTrace` spline at `distance += speed * delta * time_scale`; triggers audio/VFX at exact parametric timestamps `t_event` | `AudioManager`, `VfxPool`, `OrbSimulator` | `chime_collected(idx)`, `switch_toggled(id)`, `orb_blocked(grid_pos)`, `orb_won()` | Safe stop/recall anytime without mutating simulation rules |
| `PreviewTracer.gd` | Calls pure `OrbSimulator` with `max_hops = 3` on tile move; updates flat ribbon/dotted mesh | `OrbSimulator` | None | Cycle-safe via visited state set |
| `TouchInputRouter.gd` | Converts `InputEventScreenTouch` / `InputEventScreenDrag` into Tap-Rotate, Rail-Drag, Pinch-Zoom, or Sky-Orbit | `CameraRig`, physics layer `1` | `tile_tapped(tile)`, `tile_slid(tile, slot)` | Uses DPI-scaled drag threshold (`~18 dp`) to prevent accidental tap-rotates during orbit |
| `CameraRig.gd` | Smooth yaw/pitch orbit, AABB auto-framing for portrait aspect ratio, subtle run tracking, recenter tween | `Node3D`, `Camera3D` | None | Hard pitch clamp `[22°, 62°]`, zoom clamp `[min_d, max_d]` |
| `LevelSolver.gd` (Tool) | **Pure headless validator & solver** reusing `OrbSimulator.gd` across 5 modes: (1) Route validator, (2) Bounded BFS player-move search (`max_states = 50,000`), (3) Chime reachability (`win_reachable` vs `all_chimes_reachable`), (4) Par calculation (`par_clear`, `par_perfect`), (5) Optional **port-topology uniqueness** (distinct winning port configs modulo 180° straight symmetry; diagnostic cap `limit = 5`) | `LevelData`, `OrbSimulator` | Console report with explicit error codes (`ERR_NO_SPOUT`, `ERR_NO_BASIN`, `ERR_DUPLICATE_POS`, `ERR_BROKEN_LINK`, `ERR_UNREACHABLE_BASIN`, `ERR_CYCLE_ONLY`, `ERR_CHIME_UNREACHABLE`, `ERR_SEARCH_BUDGET_EXCEEDED`) | Exits non-zero on hard structural/unsolvable errors |

---

## 4. Declarative JSON Level Schema Example (`res://data/levels/ch01_01.json`)

```json
{
  "schema_version": 1,
  "id": "ch01_01",
  "chapter": 1,
  "index": 1,
  "par_moves": 1,
  "tutorial_hint": "tap_rotate",
  "grid_size": [3, 1, 3],
  "tiles": [
    { "pos": [0, 0, 1], "type": "spout", "rot": 1, "locked": true },
    { "pos": [1, 0, 1], "type": "straight", "rot": 0, "locked": false, "solved_rot": 1 },
    { "pos": [2, 0, 1], "type": "basin", "rot": 3, "locked": true }
  ],
  "chimes": [
    { "pos": [1, 0, 1], "order": 1 }
  ],
  "links": []
}
```
*(Note: Sample schema illustration only — **NOT YET CREATED**. Vertical Slice builds `vs_01`–`vs_03`; full 48 production levels are target `M7` per `ROADMAP.md`.)*

---

## 5. Local Save System & Corruption Recovery

**Path:** `user://save_v1.json`  
**Backup Path:** `user://save_v1.bak`  
**Temp Write Path:** `user://save_v1.tmp`

```json
{
  "save_version": 1,
  "progress": {
    "highest_unlocked_level": 1,
    "completed": {
      "ch01_01": { "chimes": 1, "chimes_total": 1, "best_moves": 1, "par_met": true }
    }
  },
  "settings": {
    "master_volume": 0.9,
    "sfx_volume": 1.0,
    "ambient_volume": 0.65,
    "haptics_enabled": true,
    "reduced_motion": false,
    "colorblind_symbols": true,
    "quality_preset": "balanced"
  },
  "tutorials_seen": ["tap_rotate"]
}
```

**Atomic Write Protocol:**
1. Serialise dictionary to JSON string with explicit `save_version`.
2. Write string to `user://save_v1.tmp` and verify `FileAccess.get_error() == OK` + `flush()`.
3. If `save_v1.json` exists, copy/move it to `user://save_v1.bak`.
4. Rename `save_v1.tmp` → `save_v1.json` using `DirAccess.rename_absolute()`.
5. **Load Protocol:** Try `save_v1.json` → validate JSON parse + `save_version` + expected keys → if corrupt/missing, attempt `save_v1.bak` → if both fail, initialize clean defaults, save immediately, and log warning (never crash!).

---

## 6. Offline Verification Protocol

1. Confirm zero `INTERNET` permission in exported Android manifest (`aapt2 dump permissions <app.apk>` or APK Analyzer).
2. Static grep across `res://scripts/` confirming zero `HTTPRequest`, `WebSocket`, `http://`, or `https://` runtime fetches.
3. Airplane-mode end-to-end test on physical Vivo Android 15 device:
   - Cold install & launch in airplane mode.
   - Complete 3 levels, change Audio/Haptics settings.
   - Force-close app from Recents.
   - Re-open in airplane mode → verify all stars, unlocks, and settings persisted identically.
