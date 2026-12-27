# VERTICAL_SLICE_GATE.md — Mandatory Android-Only Feasibility & Vertical-Slice Gate

**Status:** **NOT STARTED** — Awaiting user approval to begin build & missing Vivo device details.  
**Purpose:** Prove that the solo developer can **create, sync, run, playtest, and export** a real, minimal, genuinely 3D **Rillstone** vertical slice **entirely on the Vivo Android 15 phone (no PC, no mouse, no keyboard, $0)** *before* investing 200+ hours in 48 levels.

**Hard Rule:** **DO NOT** build levels 4–48, rail sliders, switches, counterweight bridges, bumpers, turnstiles, Chapters II–IV, or full asset downloads until **every mandatory PASS gate below is checked off with real evidence.**

---

## 1. Mandatory Prerequisites (Must Supply Before Coding Begins)

Complete this factual hardware sheet from **Settings → About Phone** (and a free Vulkan/GPU info app if needed; **DO NOT count virtual RAM / Extended RAM as physical RAM!**):

| Required Device Field | Current Value |
| --- | --- |
| Exact Vivo Model Number | **UNKNOWN — required** |
| SoC / Chipset | **UNKNOWN — required** |
| GPU (e.g., Adreno / Mali / PowerVR) | **UNKNOWN — required** |
| **Physical RAM** (exclude Extended/Virtual RAM!) | **UNKNOWN — required** |
| **Available Free Internal Storage** | **UNKNOWN — required** (≥ 5–6 GB recommended for Godot + export templates + GABE Alpine rootfs + project!) |
| Android OS Version & Security Patch / Build | Android 15 (**exact build UNKNOWN**) |
| Vulkan API Version Supported | **UNKNOWN — required** |
| OpenGL ES Version Supported | **UNKNOWN — required** (need ES 3.0+) |
| Keyboard app in use (Gboard / Vivo default) | **UNKNOWN — check for input duplication bug** |
| User approval to start Vertical Slice build | **PENDING** |

---

## 2. Phase E — 12-Step Android-Only Workflow Test

Execute **on the Vivo Android 15 phone with zero PC/mouse/keyboard**. Record `PASS / FAIL / EXACT ERROR` for each step:

| Step | Action | Verification Evidence | Known Risk / Zero-Cost Fallback if Blocked |
| :---: | --- | --- | --- |
| **W-01** | Install **Godot Engine 4 (4.8-stable)** from Google Play (`org.godotengine.editor.v4`) or official APK | Opens cleanly; grant `All files access` | If Play version lags behind 4.8-stable, download official APK from [godotengine.org/download/android](https://godotengine.org/download/android/) |
| **W-02** | Create blank project `rillstone_vs` in `/storage/emulated/0/Documents/rillstone_vs/` | Project opens cleanly | Avoid Android Go restrictions by using `Documents/` |
| **W-03** | Transfer/sync files between Arena Agent Mode / repo and device (**Termux + Git** OR manual ZIP extract) | Exact `.gd`/`.tscn`/`.json` files appear unmodified in project folder | If Git auth is fiddly on phone, use local ZIP transfer via Google Drive / Files app ($0) |
| **W-04** | Edit a `.gd` file in Godot Android editor (or replace via sync) without mouse/keyboard | Saves cleanly, no random/duplicated characters | Test Gboard if Vivo keyboard glitches (see Godot #70751) |
| **W-05** | Re-import project in Godot 4.8 Android editor | Zero parser errors or broken resource warnings | If touch UI blocks a dialog, rotate temporarily / use floating inspector scroll |
| **W-06** | Run `main` scene **fullscreen** inside Godot Android editor (NOT PiP!) | Renders 3D geometry clearly | Remember PiP window drops touch input |
| **W-07** | Export **non-Gradle Debug APK** (pre-built template, no GABE yet) | `.apk` written to project/Downloads | Install official 4.8 Android export templates if prompted |
| **W-08** | Install Debug APK on Vivo phone & launch in **airplane mode** | App boots offline cleanly | Allow *Install unknown apps* for file manager |
| **W-09** | Test touch input in installed Debug APK | Tap, drag-orbit, double-tap, back gesture all register | Verify `NOTIFICATION_WM_GO_BACK_REQUEST` works |
| **W-10** | Install **GABE v1.0.1+** (Play Store / GitHub) & run **Install Rootfs** | Alpine Linux rootfs installs cleanly | **Risk:** [GABE #63](https://github.com/godotengine/android-editor-buildenv-app/issues/63) rootfs mismatch / storage usage! |
| **W-11** | Enable `Use Gradle Build` in Godot 4.8 & run **Gradle APK/AAB build** via GABE | `BUILD SUCCESSFUL` **AND** final output file actually exists! | **CRITICAL KNOWN BUG:** [godot#126048](https://github.com/godotengine/godot/issues/126048) (`:copyAndRenameBinary Permission denied` on GABE 1.0.1)! Test exporting inside Godot app-accessible folder vs `Download/`. If blocked permanently → **free GitHub Actions CI build fallback** (requires user consent; otherwise STOP Play AAB path) |
| **W-12** | Inspect exported **AAB** (`targetSdkVersion 36`, zero `INTERNET` perm, `PAGE_ALIGNMENT_16K` via `bundletool`) | Verified manifest + alignment | Use Android Studio / `bundletool` later if running on Termux isn't feasible — mark explicitly `PENDING` if uninspected |

---

## 3. Minimal Representative Vertical-Slice Scope (3 Levels ONLY)

| Included in Vertical Slice | Why Included |
| --- | --- |
| **1 sunlit courtyard environment** (*Morning Courtyard* palette, 1 `DirectionalLight3D`, procedural sky gradient) | Proves warm architectural visual identity on real Vivo screen |
| **Procedural modular geometry** (bevelled sandstone block, open-arch viaduct pillars, brass compass ring, chute ramp, lotus basin, orb) | Zero external archive blocker; proves phone-friendly workflow |
| **1 Sun Spout + 1 Lotus Basin** | Core objective & win celebration |
| **Fixed & Turntable Straight + Corner tiles** | Core rotation mechanic |
| **1 elevation Chute Drop (`vs_03`)** + visible open-arch pass | Proves Rillstone is **genuinely 3D**, NOT a disguised 2D pipe game! |
| **Tap-to-rotate (queued 90° steps) + non-conflicting camera orbit (`>18 dp` threshold)** | Proves mobile touch controls solve competitor pain points |
| **Pure `OrbSimulator.gd` (`RefCounted`) + `OrbPlaybackController.gd`** | Proves deterministic spline architecture separated from audio/VFX |
| **Clear blocked feedback** (amber pulse on offending tile + soft stop + recall) | Proves non-punitive puzzle UX |
| **1 optional Bronze Chime** (placed in `vs_02` and `vs_03`) | Proves optional mastery loop & harmonic sound cue |
| **Simple atomic local save** (`user://save_v1.json` + `.bak`) | Proves offline persistence across process kills |
| **Minimal HUD** (Play, Level 1–3 select, Undo, Reset, Release/Stop, Pause, mute/haptics toggle) | Proves thumb-zone safe-area portrait UX |
| **3 progressive playable levels:** `vs_01` (1-tap straight alignment, 0 chimes or 1 optional on path), `vs_02` (multi-turn courtyard + 1 optional chime detour), `vs_03` (2-tier **chute drop** + open arch + 1 optional chime) | Minimal proof of onboarding, deduction, and 3D depth |

**Explicitly EXCLUDED from Vertical Slice:**
- Levels 4–48 · Chapters II–IV · Rail Sliders · Pressure Switches · Counterweight Bridges · Redirect Bumpers · Dual-Pass Turnstiles · Full Kenney/ambientCG pack imports · `Trail3D` polish (optional toggle test only!) · Google Play Store registration ($25) or store art!

---

## 4. Technical, Asset, Performance & Gameplay Acceptance Criteria

| Category | Pass Criterion (Evidence Required!) |
| --- | --- |
| **Technical** | `OrbSimulator.gd` has **zero** `Node3D`/`AudioStreamPlayer`/`VfxPool` references; deterministic trace identical across `1×` and `2×` speed & headless unit test; `LevelSolver.gd` validates `vs_01`–`vs_03` solvable + chime-reachable + reports real failure reasons on a broken test fixture |
| **Offline & Save** | Zero `INTERNET` permission in exported APK manifest; cold boot, play, save, force-close, reopen ALL pass in **airplane mode**; corrupt JSON recovers `.bak` safely |
| **Asset / Licence** | Vertical Slice uses **original procedural geometry + minimal built-in font OR verified `Plus Jakarta Sans` OFL** (+ optional cherry-picked Kenney Impact/Interface CC0 `.ogg` ONLY after downloading & inspecting zip!) |
| **Performance (Measured on Vivo!)** | Record **real measured** FPS/frame-time, cold boot, PSS RAM, draw calls, visible triangles, APK size, and 15-min temperature under **BOTH `mobile` (Vulkan) AND `gl_compatibility` (GLES3)**! Lock renderer only from real numbers. Pass = **≥30 FPS steady** (target ≥55–60 FPS on mid-range) with no >50 ms hitches or visual artifacts |
| **Touch & UX** | 50 rapid tap-rotates + 50 drags starting ON tiles → 0 accidental rotations during orbit; UI unobstructed by Vivo notch/gesture bar; ≥48 dp touch targets (`96 virtual px` on `720×1280`) |
| **Playtest (Phase H)** | Observe **5–8 real testers** silently on `vs_01`–`vs_03`: ≥80% understand objective & complete without coaching; ≥30% notice/attempt optional chime; record verbatim frustrations |

---

## 5. Explicit Stop / Pivot Conditions (NO-GO Triggers)

**STOP full v1.0 production immediately if ANY of these occur:**
1. **Hardware blocker:** Vivo phone lacks OpenGL ES 3.0+, has <3 GB free storage after cleanup, or crashes Godot 4.8 editor repeatedly.
2. **Export blocker:** Neither GABE on-device Gradle AAB export (due to e.g. `#126048`) **nor** a user-approved free CI export path can produce a valid signed, 16 KB-aligned, API 36 AAB.
3. **Performance blocker:** Even the tiny 3-level procedural courtyard drops below **25–30 FPS** or overheats rapidly on **both** `mobile` and `gl_compatibility`.
4. **Concept / Fun blocker:** Majority of playtesters fail to understand the controls without verbal help, find the 3-level core loop dull ("just a basic pipe game"), or express zero desire for more levels.
5. **Workflow fatigue:** Phone-only editing/sync proves too slow or error-prone to maintain 48 levels sustainably.

---

## 6. Estimated Vertical-Slice Effort (Honest Range)

- **Workflow & device gate (`W-01`–`W-11`):** **~8–14 focused hours** (1–2 weeks part-time).
- **3-level Vertical Slice build + unit tests + playtest:** **~32–51 focused hours** (3–4 weeks part-time).
- **Total before Go/No-Go decision for full 48 levels:** **~40–65 focused hours** (~4–6 weeks part-time).
