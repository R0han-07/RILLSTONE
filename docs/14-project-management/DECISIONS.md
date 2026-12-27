# DECISIONS.md — Architecture & Product Decision Log: Rillstone

**Last Updated:** 27 December 2026  
**Format:** Decision · Date · Evidence / Rationale · Alternatives Rejected · Open / Revisit Trigger

---

### D-001: Engine Lock — Godot 4.8-stable (GDScript only)
- **Date:** 27 Dec 2026
- **Evidence:** Official archive confirms **Godot 4.8-stable** released **10 December 2026**; `4.9-dev1` (23 Dec 2026) is pre-release. Official Android editor docs state no C#/Mono support and MIT licence.
- **Rejected:** Godot `4.9-dev1` (unstable dev snapshot), Godot 4.7/4.6 (older stable, lacks 4.8 `Trail3D` and automated Android SDK Manager), Unity/Unreal (heavy desktop-only workflows, licensing/free-tier constraints).
- **Revisit:** Only if Godot 4.8.1+ patch release fixes a verified Android export/rendering blocker.

### D-002: Android-Only Packaging via GABE (Conditional on Gate W-11)
- **Date:** 27 Dec 2026 *(updated after adversarial audit)*
- **Evidence:** Godot announced **GABE (Godot Android Build Environment)** stable 2 Jun 2026 (`v1.0.1` 24 Jun 2026; **GPL-2.0** companion app using Alpine rootfs + `proot`, separate from game licence). **Active risk:** [godotengine/godot#126048](https://github.com/godotengine/godot/issues/126048) (3 Dec 2026) documents `:copyAndRenameBinary Permission denied` on GABE 1.0.1; [#63](https://github.com/godotengine/android-editor-buildenv-app/issues/63) (Oct 2026) showed temporary rootfs update issues.
- **Rejected:** Requiring desktop Linux/Windows PC or paid cloud CI servers.
- **Revisit / Gate:** Must pass `VERTICAL_SLICE_GATE.md` Step **W-11** on the real Vivo phone! If blocked, evaluate free GitHub Actions CI only with user consent.

### D-003: Winning Game Concept — *Rillstone* (C1, Revised Unpenalised Score: 80.00/100)
- **Date:** 27 Dec 2026 *(recalibrated in adversarial audit)*
- **Evidence:** Broad Puzzle IAP grew ~20% YoY in H1 2026 ($8.1B, Sensor Tower) and *Mekorama* (1Cr+ IN) shows 3D diorama interest — **however, direct demand for *Rillstone* itself is UNVALIDATED (zero playtest/install evidence yet)**, and AppsFlyer D1/D7 benchmarks cover *paid-media* cohorts only. Double-counted feasibility penalties were removed; **Baseline `80.00`** leads `#2 Terrace Loom` (`71.25`) and `#3 Lantern Watch` (`71.25`) across all 3 sensitivity scenarios (`+8.75` Base / `+7.25` Market / `+11.25` Feasibility).
- **Rejected:** *Terrace Loom* (71.25, heavier hex-tile cohesion burden), *Lantern Watch* (71.25, rigging/anim risk), *Prism Quay* (70.25, crowded mirror niche), *Clockwork Crate* (61.50, **FAIL** no desktop Blender).
- **Revisit:** **CONDITIONAL GO — Vertical Slice only!** If the 3-level playtest fails comprehension/fun checks (`VERTICAL_SLICE_GATE.md`), pivot or STOP full production.

### D-004: Portrait Orientation Locked (v1.0)
- **Date:** 27 Dec 2026
- **Evidence:** Steven Hoober field observation (49% one-handed / 36% cradled / 15% two-handed) + modern mobile UX research showing portrait reduces session-start friction for tap-driven puzzles; dual orientation adds ~33% layout cost.
- **Rejected:** Landscape mode, dual auto-rotation.
- **Revisit:** Post-v1.0 tablet/desktop expansion only.

### D-005: Deterministic Spline-Along-Grid Orb Kinematics
- **Date:** 27 Dec 2026
- **Evidence:** Eliminates `RigidBody3D` tunneling, FPS-dependent bounce drift, and Android testing nightmares; enables automated mathematical verification of all 48 levels via `LevelSolver.gd`.
- **Rejected:** Real-time GodotPhysics3D/Jolt rolling ball physics.
- **Revisit:** Never for core v1.0 logic puzzles.

### D-006: Game Name — *Rillstone* (replacing earlier *Baori* idea)
- **Date:** 27 Dec 2026
- **Evidence:** Web/GitHub search found **two existing 2026 GitHub projects named `Baori`** (`vbharadwaj2005/Baori` and `tusharch12/baori`, 23 Dec 2026). Search for `Rillstone` returned zero exact game matches on Google Play, Steam, or itch.io.
- **Caveat / Unresolved:** UK publisher **Ripstone** appeared as a fuzzy spelling match. Formal trademark search (USPTO / IP India Classes 9 & 41) still required before commercial trademark filing.

### D-007: Primary Renderer = `mobile`, Mandatory `gl_compatibility` Fallback Test
- **Date:** 27 Dec 2026
- **Evidence:** Godot 4.8 recommends `mobile` (Vulkan) for 3D Android and `gl_compatibility` (GLES3) for older/budget devices; `forward_plus` is explicitly discouraged on Android.
- **Unresolved:** Exact Vivo Android 15 model, SoC, GPU, and Vulkan driver stability are **unknown**. Lock final renderer only after M1 on-device test!

### D-008: Strict Zero-Internet, Zero-Ad, Zero-Backend Launch
- **Date:** 27 Dec 2026
- **Evidence:** Mandatory project constraints + top negative reviews of *Going Balls*, *Crossy Road*, *Bad Bridge*, and *Smash Hit* center on aggressive ads, data drain, and paywalled saves.
- **Result:** Disable Android `INTERNET` permission completely; ship all 48 levels, free offline hints, and atomic local saves inside the APK/AAB.

---

### D-009: Sole Developer Attribution — Jaya Prakash Sahu
- **Date:** 27 Dec 2026
- **Rule:** Credit strictly **Jaya Prakash Sahu**. Never invent companies, studios, publishers, or extra contributors.

### D-010: Minimal Android Permissions — NO `INTERNET`, `VIBRATE` Only for Optional Haptics
- **Date:** 27 Dec 2026
- **Evidence:** Official Godot `Input.vibrate_handheld()` docs confirm Android requires `android.permission.VIBRATE` (normal permission, zero runtime dialog). All network permissions remain **OFF**.
- **Revisit:** If haptics are removed from v1.0, disable `VIBRATE` too.

### D-011: Minor Vertical-Slice Gameplay Preferences Pending Confirmation
- **Status:** **`REQUIRES USER APPROVAL`** prior to writing `OrbSimulator.gd` / `vs_01`–`vs_03`:
  1. `vs_01` chime count (`0` vs `1` optional on-path chime).
  2. Blocked recall (`manual Recall tap` vs `auto-recall at 1.1s`).
  3. Queued double-tap Undo granularity (`2` separate entries vs `1` merged move).
  4. `vs_03` open-arch role (playable stacked `arch_underpass`+`viaduct_deck` vs decorative arch under upper terrace).
  5. VS audio source (procedural `AudioStreamGenerator` tones vs downloaded Kenney CC0 `.ogg` subset).
  6. Inclusion of `PreviewTracer`, `2× Speed`, and `Hint` inside minimal VS HUD vs deferred to post-VS.

### D-012: Final v1.0.0 Level Count Is Conditional on Vertical-Slice Results
- **Date:** 27 Dec 2026
- **Rule:** 48 levels across 4 chapters is the **long-term target vision**, NOT a fixed promise. After VS playtests + Ch. I content velocity review, lock a realistic complete count (e.g., 24, 36, or 48 high-quality levels) — a smaller polished game beats an inflated repetitive one!

---

## Unresolved Questions Requiring User / Hardware Confirmation

1. **Exact Vivo model, SoC/GPU, RAM, and free internal storage** (*Settings → About Phone*).
2. **Bluetooth keyboard/mouse availability?** (Prompt confirms none currently; strongly note Termux/AI-agent text editing vastly reduces on-phone typing.)
3. **Distribution target:** Free itch.io/direct APK first, OR Google Play Store (US$25 one-time fee + 12 testers / 14 consecutive days closed test for new personal accounts)?
4. **Developer-owned package namespace & legal publisher name** (to replace provisional `com.<developer_namespace>.rillstone` and draft Privacy Policy contact email).
5. **Re-confirming CC0 badges on download** for `ambientBell.wav` (Freesound #198416) and `Calm Loop` (OpenGameArt). *(**UPDATE 27 Dec 2026:** Both `Fraunces/OFL.txt` and `PlusJakartaSans/OFL.txt` have now been fetched directly from GitHub and verified as SIL OFL 1.1 with zero Reserved Font Names!)*
