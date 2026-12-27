# REGRESSION-TESTING.md — Change-Impact Regression Matrix: Rillstone

**Developer:** Jaya Prakash Sahu · **Rule:** Whenever code in column 1 changes, re-run ALL tests listed in column 2 **before** marking the change done!

| Changed Subsystem | Mandatory Regression Checks |
| --- | --- |
| `OrbSimulator.gd` / tile routing | Full unit test suite + `LevelSolver.gd` on **100% of levels** + determinism `1×` vs `2×` check |
| `LevelSolver.gd` | All valid levels + all broken error fixtures (`ERR_NO_SPOUT`, `ERR_CYCLE_ONLY`, `ERR_CHIME_UNREACHABLE`, etc.) |
| `LevelData.gd` / `DATA-SCHEMA.md` | Level load tests + `SaveManager` compatibility + `LevelSolver.gd` |
| `TileController.gd` / `TouchInputRouter.gd` | 50 rapid taps + 50 double-taps + 50 orbit drags starting ON tiles + Undo/Reset LIFO check |
| `SaveManager.gd` | Cold start missing file + round-trip win save + `.bak` corrupt recovery + double corrupt + Reset Cancel/Confirm |
| `SceneRouter.gd` / UI / `SafeAreaPadding.gd` | Full Android back-gesture stack (`UX-FLOWS.md` §1) + `VQA-01..08` |
| Shaders / Materials / Lighting | `mobile` vs `gl_compatibility` visual parity + FPS/draw-call/tri count check |
| `AudioManager.gd` / `Haptics` | Mute sliders to 0 + OS pause/resume + rapid chime overlap test + `VIBRATE` check |
| Export preset / Godot / GABE upgrade | Full `W-07`–`W-12` check (airplane mode, `aapt2` zero `INTERNET`, `targetSdk 36`, `bundletool` `PAGE_ALIGNMENT_16K`) |
