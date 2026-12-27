# VALIDATION.md — Input, Data, State & Build Validation Rules: Rillstone

**Developer:** Jaya Prakash Sahu · **Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`)

| Layer | What Is Validated | Exact Check | Fail Action |
| --- | --- | --- | --- |
| **Level JSON** | Schema, bounds, links, solvability, chimes, par | `LevelSolver.gd` Modes 1–5 (`PUZZLE-SOLVER.md`) | Non-zero exit; block release |
| **Save JSON** | Parse, `save_version`, key types, numeric clamps | `SaveManager.validate_dict()` | Fall back `.bak` → defaults |
| **User Input** | Gesture phase, locked tile, `RUNNING` lock, `is_transitioning` | `TouchInputRouter` + `TileController` guards | Ignore invalid gesture cleanly |
| **Resources** | Missing files, broken `ext_resource`, leading `_` dirs | Godot import Output panel + static path grep | Fix before committing |
| **State Machine** | Legal `GameState.Phase` edges (`APP-FLOW.md`) | Transition allow-table | Reject + `push_warning` |
| **Permissions & Network** | Zero `INTERNET` perm, zero `HTTPRequest`/`https://` runtime fetches | Static grep + `aapt2 dump permissions` | Block release |
| **Android Build / AAB** | `targetSdkVersion = 36`, `arm64-v8a`, **`PAGE_ALIGNMENT_16K` via `bundletool`**, ELF alignment | `BUILD_AND_RELEASE.md` checklist | Block store upload |
| **Third-Party Licences** | Archive-verified CC0 / OFL 1.1 / MIT entry in `ASSET_MANIFEST.md` & `LICENSES.md` | Pre-bundle manual check | Exclude unverified asset |
