# README.md — Rillstone Master Blueprint

**Project Name:** Rillstone  
**Developer:** Jaya Prakash Sahu *(solo developer; no studio, publisher, or external contributors invented)*  
**Current Project Status:** **`CONDITIONAL GO — VERTICAL SLICE ONLY`** *(Pre-production documentation & audit phase)*  
**Implementation Status:** **`NOT IMPLEMENTED`** *(Zero game code, `project.godot`, scenes, production JSON levels, assets, or APK/AAB exist yet.)*  
**Last Updated:** 27 December 2026 (Asia/Calcutta)

---

## 1. What Is Rillstone?

**Rillstone** is a sunlit, portrait-oriented, offline-first **3D spatial puzzle game** for Android built around multi-tier architectural courtyards inspired by carved travertine stepwells, brass mechanical rings, open-arch viaducts, hanging bronze chimes, and turquoise lotus basins. Players rotate stone channel blocks, orbit freely around each floating diorama, and release a polished brass orb with a lapis stripe along a **100% deterministic path**—with zero timers, zero ads, zero accounts, zero backend, and zero internet dependency.

---

## 2. Hard Project Constraints

| Constraint | Locked Rule |
| --- | --- |
| **Platform** | Android (Portrait locked; responsive across `16:9`–`21:9` + cutouts + gesture bars) |
| **Engine & Language** | Godot Engine **4.8-stable** (10 Dec 2026) + statically typed **GDScript only** (no C# / GDExtension) |
| **Development Environment** | **Android-only** — Vivo Android 15 phone (**exact specs `UNKNOWN`**; no PC, mouse, or keyboard) + Godot Android Editor + GABE *(subject to `W-10`/`W-11` verification)* |
| **Budget** | **$0 development tools & free CC0/OFL/MIT resources only** (no paid APIs, plugins, subscriptions, or backends) |
| **Monetisation & Privacy** | **Zero ads, zero IAP, zero premium/developer screens, zero accounts, zero cloud, zero tracking** |
| **Offline & Storage** | **100% offline / airplane-mode playable**; local JSON save/settings/progression + local level files |
| **Authorisation Gate** | **STOP:** Explicit approval from **Jaya Prakash Sahu** is required before creating `project.godot`, writing code, importing assets, or building APK/AAB |

---

## 3. Current Workspace Reality

- **Existing and Verified:** Markdown pre-production specification, research, audit, and master-blueprint documents inside `/home/user/rillstone_blueprint/`.
- **Documented, NOT Implemented:** `project.godot`, GDScript modules, `.tscn`/`.tres` scenes, `OrbSimulator.gd`, `LevelSolver.gd`, level JSON files (`vs_01`–`vs_03` / target 48).
- **Online Policy Verified, NOT Downloaded:** Selected CC0/OFL asset URLs documented in `ASSET_MANIFEST.md` & `LICENSES.md` *(zero binary archives downloaded; `ambientBell.wav` #198416 & `Calm Loop` held outside approved production set until CC0 badges are visually verified)*.
- **NOT Built / NOT Tested:** Export presets, keystore, APK, AAB, `bundletool` 16 KB check, Vivo hardware benchmarks, and playtests.

---

## 4. Quick Navigation

- **Master Document Index:** [`docs/DOCUMENTATION-INDEX.md`](docs/DOCUMENTATION-INDEX.md)
- **Active Feasibility & Prototype Gate:** [`VERTICAL_SLICE_GATE.md`](VERTICAL_SLICE_GATE.md)
- **Adversarial & Second-Pass Audits:** [`AUDIT_REPORT.md`](AUDIT_REPORT.md) · [`MASTER-AUDIT-SUPPLEMENT.md`](MASTER-AUDIT-SUPPLEMENT.md)
- **AI Coding Agent Governance:** [`AGENTS.md`](AGENTS.md) · [`SOP.md`](SOP.md) · [`ROADMAP.md`](ROADMAP.md)
- **Product & Game Design:** [`PRD.md`](PRD.md) · [`PRD2.md`](PRD2.md) · [`GDD.md`](GDD.md) · [`GAMEPLAY.md`](GAMEPLAY.md) · [`SCOPE-MATRIX.md`](SCOPE-MATRIX.md)
- **Core Technical Specs:** [`ARCHITECTURE.md`](ARCHITECTURE.md) · [`TECHNICAL_DESIGN.md`](TECHNICAL_DESIGN.md) · [`ORB-SIMULATION.md`](ORB-SIMULATION.md) · [`PUZZLE-SOLVER.md`](PUZZLE-SOLVER.md) · [`DATABASE.md`](DATABASE.md) · [`DATA-SCHEMA.md`](DATA-SCHEMA.md)
- **Screens, UX & Visuals:** [`SCREENS.md`](SCREENS.md) · [`APP-FLOW.md`](APP-FLOW.md) · [`UX-FLOWS.md`](UX-FLOWS.md) · [`WIREFRAMES.md`](WIREFRAMES.md) · [`DESIGN-SYSTEM.md`](DESIGN-SYSTEM.md) · [`ART_BIBLE.md`](ART_BIBLE.md) · [`RENDERING.md`](RENDERING.md)
- **Quality, Security & Release:** [`TESTING.md`](TESTING.md) · [`QA_TEST_PLAN.md`](QA_TEST_PLAN.md) · [`ANDROID_PERFORMANCE.md`](ANDROID_PERFORMANCE.md) · [`SECURITY.md`](SECURITY.md) · [`PRIVACY.md`](PRIVACY.md) · [`PERMISSIONS.md`](PERMISSIONS.md) · [`BUILD_AND_RELEASE.md`](BUILD_AND_RELEASE.md) · [`DEPLOYMENT.md`](DEPLOYMENT.md)
