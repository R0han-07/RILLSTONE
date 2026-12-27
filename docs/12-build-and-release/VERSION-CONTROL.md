# VERSION-CONTROL.md — Solo Git Workflow on Android Phone: Rillstone

**Developer:** Jaya Prakash Sahu · **Cost:** **$0** (local Git via **Termux** + optional free private GitHub/Codeberg repo!).

## 1. Repository Layout & `.gitignore`
- Keep `/rillstone_vs/` (or `/rillstone/`) as the Git root containing `project.godot`, `scripts/`, `scenes/`, `data/`, `assets/`, and `docs/`.
- **Mandatory `.gitignore` entries:**
  - `.godot/` (local editor cache)
  - `*.keystore`, `*.jks`, `keystore.properties`, secret passwords inside `export_presets.cfg`
  - `android/build/build/`, `*.apk`, `*.aab`
  - `*.tmp`, `*.bak`

## 2. Branching & Commit Naming (Solo-Friendly)
- **`main`:** Always cleanly importable & working milestone state.
- **Short task branches:** `vs/orb-sim`, `vs/touch-router`, `fix/double-tap-queue` — merge into `main` only after checks pass.
- **Semantic commits:** `docs:`, `feat(core):`, `feat(level):`, `fix(input):`, `chore(build):`, `test:`.
- **Release tags:** Annotated tags `vs-gate-v1`, `v0.1.0-vs`, `v1.0.0`.

## 3. Phone-Only Termux Git Routine
```bash
termux-setup-storage          # one-time grant
pkg install git               # one-time free install
git status && git diff --stat # inspect AI-generated changes BEFORE committing!
git add -p && git commit -m "feat(core): add pure OrbSimulator trace"
```
**AI-Agent Diff Rule:** Always inspect changed file list & diffs before merging or deleting anything. **Rollback:** `git checkout <good-tag>` restores any broken change instantly without PC tools.
