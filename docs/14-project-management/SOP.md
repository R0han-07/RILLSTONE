# SOP.md — Standard Operating Procedures (Android-Only Workflow): Rillstone

**Developer:** Jaya Prakash Sahu · **Environment:** Vivo Android 15 phone (no PC, mouse, or keyboard) + Godot 4.8-stable + GABE + Termux/Git + Arena Agent Mode.

## SOP-01: Project Setup (Requires Approval First)
1. Confirm Vivo specs recorded in `VERTICAL_SLICE_GATE.md` (free storage ≥5–6 GB, **physical RAM** excluding Virtual RAM).
2. Install **Godot Engine 4 (`4.8-stable`)** → grant **All files access** (`MANAGE_EXTERNAL_STORAGE`).
3. Create project strictly under `/storage/emulated/0/Documents/rillstone_vs/` (avoid special chars or leading `_` folders).
4. Pin exact engine version (`4.8-stable`) in `BUILD_AND_RELEASE.md` & `DECISIONS.md`.

## SOP-02: File Creation & Sync (AI Agent → Phone)
1. Generate/review code or JSON files cleanly in session workspace / Git repo.
2. **Preferred Sync (Free):** Termux (`termux-setup-storage`, `pkg install git`) → `git pull` into project folder.
3. **Fallback Sync (Free):** Export versioned ZIP (e.g. `rillstone_vs_rev003.zip`) via Google Drive / Files app → back up previous folder → extract cleanly.
4. Immediately inspect changed files in Godot Android Editor → check Output panel for parser/missing-resource errors.

## SOP-03: Resource & Asset Management
1. Before importing **any** third-party file, verify licence on the official source page and log in `ASSET_MANIFEST.md` & `LICENSES.md`.
2. Cherry-pick **only needed files** from downloaded ZIPs; delete unused source clutter before committing/syncing.
3. Store assets strictly under `res://assets/{models,materials,textures,audio,fonts,shaders,ui}/`. Never use leading `_` directory names.

## SOP-04: Daily Development Cycle
1. Pull/verify clean backup snapshot (`SOP-07`).
2. Read the single active Task ID in `ROADMAP.md` and its exact allowed files.
3. Edit/sync **only** files inside that task boundary.
4. Re-import in Godot 4.8 Android Editor → run **fullscreen** (NEVER PiP!).
5. Execute required checks (`LevelSolver.gd`, manual touch test, console zero-error check).
6. Record exact pass/fail evidence honestly (never mark unrun checks `PASS`).

## SOP-05: Debugging Workflow
1. Capture exact error text/line number from Godot Output panel (or `adb logcat` via wireless debugging if needed later).
2. Follow the subsystem playbook in `DEBUGGING.md` — fix root cause, never suppress errors silently.
3. Add a regression test check in `REGRESSION-TESTING.md` if the bug affected simulation, solver, save/load, or touch routing.

## SOP-06: Version Control (Solo Android Git)
1. Follow `VERSION-CONTROL.md`: `main` branch + short task branches (`vs/orb-sim`), small semantic commits (`feat:`, `fix:`, `docs:`).
2. **NEVER** commit `.keystore`, passwords, `.godot/` import cache, `android/build/build/`, or exported `.apk`/`.aab` binaries!
3. Review every AI-generated diff line before committing.

## SOP-07: Backup & Recovery
1. Before major upgrades or bulk edits, run the backup steps in `PROJECT-BACKUP.md` (local ZIP + private Google Drive copy).
2. Store release `.keystore` + password in **2 separate secure offline/private locations** (never in public Git or AI chat logs!).

## SOP-08: Build & Export Verification
1. Run fast non-Gradle Debug APK (`Use Gradle Build = OFF`) for local gameplay iterations.
2. Run Gradle APK / signed AAB via GABE (`W-11`) — verify **actual output file exists and is non-empty** (watch for `#126048 :copyAndRenameBinary Permission denied`).
3. Verify manifest (`targetSdk 36`, **NO `INTERNET`**, `VIBRATE` only if haptics enabled) and **`bundletool dump config` → `PAGE_ALIGNMENT_16K`** + ELF check before release (`BUILD_AND_RELEASE.md`).

## SOP-09: Release Preparation
1. Complete every gate in `PRE-RELEASE.md` with real device evidence.
2. Confirm distribution channel choice (`DEPLOYMENT.md`): $0 direct APK/itch.io/limited vs US$25 Play Console (+ 12 testers / 14 consecutive days closed test).
3. Tag release (`v1.0.0`), archive final `.aab`/`.apk` + SHA-256 checksum + matching source snapshot.
