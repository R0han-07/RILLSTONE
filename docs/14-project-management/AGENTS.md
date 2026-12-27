# AGENTS.md — AI Coding Agent Implementation Rules for Rillstone

**Mandatory reading for every AI coding agent working on this repository.**

---

## 1. Project Context & Engine Lock

- **Game:** **Rillstone** — 3D Multi-Tier Courtyard Channel & Kinetic Orb-Routing Puzzle.
- **Engine:** **Godot Engine 4.8-stable** (released 10 December 2026). **NEVER** upgrade to `4.9-dev*` or experimental builds.
- **Language:** **GDScript only** (strict static typing everywhere possible). **NO C#/.NET**, **NO GDExtension C++** (must remain editable and exportable in the official Android Godot Editor + GABE!).
- **Platform:** Android-first, **Portrait** orientation, **100% offline**.
- **Renderer:** Primary `mobile` (Vulkan) with **mandatory `gl_compatibility` (GLES3) fallback parity**. **NEVER** enable `forward_plus`, `SDFGI`, `SSAO`, `SSR`, or `VolumetricFog`.

---

## 2. Non-Negotiable Constraints

1. **Zero Network Dependency:**
   - NEVER add `HTTPRequest`, `WebSocketPeer`, `ENet`, analytics SDKs, ad SDKs, billing SDKs, or cloud-save plugins.
   - Keep `INTERNET` permission **disabled** in Android export presets.
   - Game MUST boot, play, save, load, restart, and complete all 48 levels in **airplane mode**.
2. **Zero Paid Resources or Unverified Assets:**
   - NEVER import assets without an entry in `ASSET_MANIFEST.md` and confirmed CC0 / SIL OFL / MIT licence.
   - NEVER copy commercial game assets, trademarks, or unverified web downloads.
3. **Android-Only Development Friendliness:**
   - Build levels strictly from **declarative JSON files (`res://data/levels/*.json`)** instantiated by `LevelBuilder.gd` — do NOT hand-author 48 separate monolithic `.tscn` scenes that require desktop mouse editing.
   - Prefer clean modular code and Godot primitive/procedural meshes (`ArrayMesh` / `BoxMesh` / `CylinderMesh` / `TorusMesh` + verified `.glb` imports from Kenney Marble Kit).
4. **No Rigid-Body Orb Physics:**
   - The brass orb MUST follow **deterministic analytic spline-along-grid kinematics** (`OrbSimulator.gd`). **Do NOT** replace it with `RigidBody3D` rolling physics.

---

## 3. Coding Standards (GDScript 4.8)

- Use **static typing** on all variables, parameters, and return types (`var moves: int = 0`, `func rotate_tile(grid_pos: Vector3i) -> bool:`).
- Use `class_name` for reusable scripts; keep scripts cohesive and under ~300 lines where practical.
- Use **signals** for decoupling UI from gameplay (`EventBus.gd` or direct scene signals) — never hardcode fragile deep `get_node("../../..")` paths.
- Use **tabs** for indentation (Godot standard).
- Avoid per-frame heap allocations inside `_process()` or `_physics_process()`.
- Handle all edge cases explicitly: null checks, missing files, invalid JSON keys, out-of-bounds grid coords, rapid double-taps during animations (`is_busy` guards).
- Respect Android safe-area insets (`DisplayServer.get_display_safe_area()`) on all UI layouts.
- Support Android `NOTIFICATION_APPLICATION_PAUSED` / `NOTIFICATION_APPLICATION_RESUMED` and `NOTIFICATION_WM_GO_BACK_REQUEST` cleanly (never force-quit mid-puzzle without saving!).

---

## 4. Directory & Naming Conventions

- Folders: `snake_case` (`res://scripts/core/`, `res://data/levels/`).
- Scripts: `PascalCase.gd` matching `class_name` (e.g. `LevelBuilder.gd`).
- Scenes: `snake_case.tscn` (e.g. `main_game.tscn`, `tile_turntable.tscn`).
- Resources: `snake_case.tres` / `snake_case.res`.
- Never place runtime assets inside a folder whose name begins with `_` (Gradle Android builds exclude `_folder/`!).
- All user saves go strictly to `user://save_v1.json` (with atomic `.tmp` write + `.bak` backup).

---

## 5. Forbidden Shortcuts & Anti-Fabrication Rules

Agents MUST **NEVER**:
- Fabricate missing asset files or create broken `ext_resource` paths pointing to files that do not exist.
- Pretend tests passed when they were not actually run (explicitly state `NOT RUN — awaiting Godot 4.8 / Vivo device execution`).
- Replace real gameplay logic with fake/mock buttons, dummy win screens, or hardcoded placeholder progress.
- Ship dummy lorem-ipsum UI text, fake leaderboard numbers, or fake settings toggles that do nothing.
- Claim a frame rate, APK size, or memory number without measuring on hardware.
- Silently swallow save-load errors (log errors via `push_error` and execute safe fallback/backup recovery).
- Add premature abstraction frameworks (no ECS, no DI container, no giant plugin stack).

---

## 6. Performance Rules (Mobile First)

- Keep directional shadows to **1 `DirectionalLight3D`** (max shadow map `1024` or `2048` tested on device; soft PCF low).
- Use **shared `StandardMaterial3D` resources** across tiles (max ~6–8 core materials per chapter) to preserve batching and minimise draw calls.
- Cap imported texture resolution at **1024×1024 max** (512×512 preferred for small props/roughness maps) with **VRAM Compressed (ETC2/ASTC)** enabled for Android.
- Keep `GPUParticles3D` counts tiny (e.g., max 16–24 splash droplets, 12 ambient pollen motes, 12 chime sparkles).
- Pool or reuse short-lived VFX nodes when firing repeated chimes.

---

## 7. Required Automated Verification Scripts

Before declaring any milestone with level/logic changes complete:
- Use `scripts/core/OrbPlaybackController.gd` for all orb motion, audio, and VFX; keep **`OrbSimulator.gd`** pure `RefCounted` (ZERO `Node3D`, `AudioManager`, or `VfxPool` references!).
- Run `res://scripts/tools/LevelSolver.gd` (headless logic validator) verifying all modified/added JSON levels are:
   - Structurally valid (unique coordinates, exactly 1 spout, ≥1 basin, valid linked switch IDs).
   - **Solvable** (path reaches Lotus Basin).
   - **All declared chimes reachable** (`chimes_total = level.chimes.len`; report `par_clear`, `par_perfect`, and optional port-topology uniqueness count).
2. Confirm save/load unit checks cover: fresh boot, valid save round-trip, missing file, truncated/corrupt JSON recovery, version migration stub.
3. Verify zero references to `http://`, `https://` runtime endpoints, or `HTTPRequest` anywhere under `res://scripts/`.

---

## 8. Definition of Done (Every Task / PR)

A task is complete ONLY when:
1. Implemented strictly per `PRD.md`, `GDD.md`, and `TECHNICAL_DESIGN.md`.
2. Zero GDScript parser errors or missing resource warnings (verified if Godot CLI is available; otherwise explicitly flagged as `Awaiting editor import check`).
3. Touched UI scales properly across `360×800`, `412×915`, and tall notched portrait ratios with ≥48 dp physical touch targets (**`96 virtual px`** on the `720×1280` `canvas_items` baseline at `2.0 px/dp`).
4. No unlicenced assets or network dependencies introduced.
5. `ASSET_MANIFEST.md` / `LICENSES.md` / `DECISIONS.md` updated if assets or architectural choices changed.
## 9. Multi-Tier Authorisation & Change Control (Mandatory for All AI Agents)

**One approval NEVER implies another!** Every AI coding agent must confirm the exact active authorisation tier from **Jaya Prakash Sahu**:

| Tier | Permits | Does NOT Permit |
| --- | --- | --- |
| **1. Research Authorisation** | Read public docs, verify licences/specs | Editing docs or writing code |
| **2. Documentation Authorisation** | Create/edit `.md` blueprint files | Creating `project.godot`, code, scenes, assets |
| **3. Project Modification Authorisation** | Edit specifically approved existing project files | Adding unapproved mechanics/assets or building |
| **4. Implementation Authorisation** | Write code/scenes/JSON for approved Task IDs only | Exporting releases or widening scope |
| **5. Build / Export Authorisation** | Export local APK/AAB for testing | Uploading/publishing publicly |
| **6. Release Authorisation** | Publish/distribute to testers or public stores | Unapproved scope changes |

### 15 Mandatory Change-Control Rules
1. Read applicable requirements (`PRD.md`, `GDD.md`, `ORB-SIMULATION.md`, `SCOPE-MATRIX.md`) before touching any file.
2. Never invent missing requirements or silently guess undefined rules — ask or mark `REQUIRES USER APPROVAL`.
3. Never fabricate assets, licences, data, screenshots, or fake production content.
4. Never replace missing functionality with mocks, stubs presented as finished, or fake logic.
5. Never silently change gameplay rules.
6. Never alter approved architecture without documenting rationale in `DECISIONS.md`.
7. Never modify unrelated files outside the active Task ID's allowed list.
8. Never remove existing working functionality without approval.
9. Never report unexecuted tests as passed (`NOT TESTED` until real output exists!).
10. Never mark an incomplete task complete.
11. Update corresponding documentation when approved implementation changes occur.
12. Preserve project history and existing working files (never delete `.md` specs without instruction).
13. Report **every** changed file path after each task.
14. Report **all** unresolved issues, warnings, and edge cases honestly.
15. Stop immediately and request approval whenever a decision changes scope, cost, permissions, or architecture.
