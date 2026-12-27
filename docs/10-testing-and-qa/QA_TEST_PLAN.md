# QA_TEST_PLAN.md — Quality Assurance & Release Test Plan: Rillstone

**Scope:** v1.0 Release Candidate verification (zero network, offline-first, Android portrait).  
**Status:** Pre-production specification — **NO tests have been executed yet**. Mark every case `PASS / FAIL / BLOCKED` with device model & Android version during M11.

---

## 1. Functional & Gameplay Test Cases

| ID | Area | Test Procedure | Expected Result |
| --- | --- | --- | --- |
| **QA-01** | Cold Boot | Fresh install → launch app | Warm splash → live rotating Title Screen within target ≤3s; zero errors/popups |
| **QA-02** | FTUE L1 | Tap `PLAY` → tap indicated turntable → tap `Release` | Smooth camera zoom to L1; 1 tap aligns preview pulse; orb chimes & splashes cleanly into Lotus Basin |
| **QA-03** | Tap vs Orbit | Start finger drag **on top of** unlocked turntable and drag 80 px across screen | Camera orbits smoothly; turntable does **NOT** accidentally rotate |
| **QA-04** | Rail Slider | Drag Ch. II rail-slider block forward/back/off-axis | Block tracks smoothly strictly along recessed brass rail and snaps to nearest valid slot |
| **QA-05** | Deterministic Run | Set tiles to fixed config → press `Release` 5× in a row (mix `1×` and `2×` speed) | Identical chime hits, switch toggles, and win/blocked outcome every single run |
| **QA-06** | Blocked Feedback | Release orb into closed side or open edge | Soft thud + dust puff + amber pulse on offending tile + gentle recall (zero harsh Game Over crash) |
| **QA-07** | Switch / Bridge | Ch. II L17+: hit pressure plate twice or once | Linked bridge toggles smoothly with synced sound; shape emblem matches plate |
| **QA-08** | Undo / Reset | Make 5 moves → Undo 5× → Make 3 moves → Reset | Undo cleanly reverses each move in LIFO order; Reset returns initial puzzle state |
| **QA-09** | Free Hint | Tap `Hint` icon | Highlights 1 non-solved tile in target orientation with zero ads/internet/timers |
| **QA-10** | Dual-Pass Turnstile | Ch. IV L37+: route orb through turnstile twice | Turnstile rotates 90° CW automatically after first pass; second pass exits perpendicular cleanly |
| **QA-11** | All Shipped Levels | Run headless `LevelSolver.gd` + manual spot-play (Vertical Slice: 3 levels; v1.0 target: 48 levels) | 100% pass solvability + all declared chimes reachable + explicit error check on broken fixture; **port-topology uniqueness logged as optional diagnostic** |
| **QA-12** | Progression Unlock | Finish Ch. I L1–L9 | L10 unlocks sequentially AND Ch. II unlocks cleanly at **9/12 cleared** *(reconciled across PRD, GDD, QA)* |

---

## 2. Save / Load & Offline Integrity Tests

| ID | Scenario | Procedure | Expected Result |
| --- | --- | --- | --- |
| **QA-13** | Airplane Mode Install/Play | Enable airplane mode (Wi-Fi + mobile data OFF) → launch → clear 3 levels → force-close → reopen | 100% functional; zero network errors, zero stalls, all unlocks/chimes/settings persist |
| **QA-14** | Permission Audit | Inspect APK manifest (`aapt2 dump permissions` / APK Analyzer) | **NO `INTERNET` permission**, no contacts/location/storage bloat |
| **QA-15** | Corrupt Save Recovery | Manually truncate `save_v1.json` (while `.bak` is valid) → launch | App loads valid `.bak`, displays subtle recovery notice, zero crash |
| **QA-16** | Double Corrupt Save | Corrupt both `.json` and `.bak` → launch | Initializes clean defaults safely without crash loop |
| **QA-17** | Reset Progress | Settings → Reset All Progress (cancel first, then confirm) | Cancel preserves data; Confirm wipes records cleanly to L1 with fresh save |

---

## 3. UI, Accessibility, Audio & Android Lifecycle Tests

| ID | Area | Procedure | Expected Result |
| --- | --- | --- | --- |
| **QA-18** | Safe Areas & Cutouts | Test on `20:9` hole-punch phone + gesture nav bar + narrow `360dp` width | Zero UI elements obscured by camera cutout, status bar, or bottom gesture pill |
| **QA-19** | Predictive Back (API 36) | Trigger Android swipe-back from Settings, Pause, Gameplay, Level Select, Chapter Select, Title | Pops 1 logical layer per swipe; never abruptly crashes or loses puzzle edits |
| **QA-20** | OS Interruption | Background app during `RUNNING` orb simulation (home / phone call) → wait 2 min → resume | Clean resume into `PAUSED` overlay; audio mutes while backgrounded & restores cleanly |
| **QA-21** | Audio Buses & Mute | Adjust SFX & Ambient sliders to 0 and back; toggle Haptics OFF | Instant silence/restoration; no clipping or audio crackle on rapid chimes |
| **QA-22** | Colourblind Check | Inspect grayscale screenshot (geometric shape emblems are **permanently ON** — non-optional core signifier!) | All switch↔bridge pairs and chime rings remain 100% distinguishable without colour |
| **QA-23** | Licences Screen | Open Settings → Credits & Licences | Displays Godot MIT notice, Fraunces/Plus Jakarta Sans OFL, all CC0 credits |

---

## 4. Common Defect Watchlist

- Z-fighting on overlapping carved trough / compass ring planes → enforce `≥0.01 m` Y offset.
- Android `Trail3D` visual glitches on OpenGL ES 3.0 (`gl_compatibility`) → Godot 4.8 docs state `Trail3D` works across all renderers (unlike `GPUParticles3D` particle trails); **still verify visually on physical Vivo hardware**.
- Do **NOT** use `Decal` nodes (official Godot docs conflict on Compatibility support) — use flat alpha-blended `MeshInstance3D` rings!
- Texture mipmap/compression banding on soft cream sandstone gradients → test ETC2 vs ASTC quality on Vivo OLED/LCD.
- Duplicate rapid-tap bug firing `tile_tapped` while tween is halfway through → lock/queue next 90° step deterministically so rapid double-taps rotate **180° cleanly** instead of drifting off-axis!
- Orphan audio streams or leaked particles when switching levels rapidly → check Godot Monitors node count stays flat.

---

## 5. Measurable Release Acceptance Criteria (RC Gate)

1. **0** P0/P1 crashes or progress-loss bugs across 100% of test cases.
2. **100%** of shipped levels (3 in Vertical Slice; target 48 in v1.0) pass `LevelSolver.gd` AND manual human playthrough (≥5–8 playtesters on Vertical Slice).
3. **100%** offline airplane-mode pass with **zero** `INTERNET` permission in final AAB/APK.
4. **16 KB page-size alignment verified on final `.aab` AND extracted APKs** via **`bundletool dump config --bundle=<app>.aab | grep alignment`** → **`PAGE_ALIGNMENT_16K`**, plus ELF `LOAD`/`GNU_RELRO` check on `.so` files (`check_elf_alignment.sh` / `readelf`) and Play Console App Bundle Explorer — **NOT APK-only `zipalign`!** *(mandatory 1 Feb 2027)*.
5. **`targetSdkVersion = 36`** (Android 16) confirmed in final AAB manifest.
6. Closed test track (if personal Play account created after 13 Nov 2023): **≥12 opted-in testers for 14 consecutive unbroken days** completed cleanly.
