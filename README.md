# RILLSTONE

**An offline-first, portrait-oriented 3D architectural courtyard puzzle game — pre-production master blueprint & technical specification.**

**Developer:** Jaya Prakash Sahu *(solo developer)*  
**Current Project Verdict:** **`CONDITIONAL GO — VERTICAL SLICE ONLY`**  
**Implementation Status:** **`NOT IMPLEMENTED`** *(Documentation & planning repository only — no `project.godot`, gameplay code, scenes, level JSON files, downloaded assets, or APK/AAB builds exist yet.)*  
**Last Updated:** 27 December 2026

> **Licence Notice:** No repository-level software licence file (`LICENSE`) has been selected or approved by **Jaya Prakash Sahu** yet. Third-party asset/font/engine licences cited in [`docs/08-art-and-audio/LICENSES.md`](docs/08-art-and-audio/LICENSES.md) belong solely to their respective rights holders.

---

## Project Summary

**Rillstone** is a calm, sunlit, fully 3D spatial puzzle concept inspired by carved travertine stepwells, brass mechanical rings, open-arch viaducts, hanging bronze chimes, and turquoise lotus basins. Players rotate stone channel blocks on a portrait Android screen, orbit freely around each diorama, and release a lapis-striped brass orb along a **100% deterministic path**—with zero timers, zero ads, zero accounts, zero backend, and zero internet requirement.

---

## Locked Project Constraints

| Constraint | Decision |
| --- | --- |
| **Platform & Orientation** | Android, portrait locked, responsive safe-area layout |
| **Engine & Language** | Godot Engine **4.8-stable** + statically typed **GDScript** *(subject to on-device verification)* |
| **Development Environment** | **Android-only** — Vivo Android 15 phone (**exact hardware specs `UNKNOWN`**; no PC, mouse, or keyboard) + Godot Android Editor + GABE *(subject to `W-10`/`W-11` verification)* |
| **Budget** | **100% free** development tools & verified CC0/OFL/MIT resources (no paid APIs, plugins, or subscriptions) |
| **Monetisation & Privacy** | Zero ads, zero IAP, zero accounts, zero backend/cloud, zero tracking |
| **Offline & Permissions** | 100% offline / airplane-mode playable; `INTERNET` permission **disabled**; `VIBRATE` only if optional haptics enabled |
| **Current Scope Gate** | **Stage 1 (`W-01`–`W-12` + 3-level Vertical Slice) awaits explicit approval from Jaya Prakash Sahu.** Full 48-level production is NOT yet authorised. |

---

## Repository Structure

```text
RILLSTONE/
├── README.md                          # Project landing page & overview
├── PROJECT_STATUS.md                  # Current status, scope, unknowns & consolidation notes
├── CHANGELOG.md                       # Factual documentation & project change log
├── GITHUB_PUBLICATION_REPORT.md       # Repository publication & verification report
├── .gitignore                         # Secret, Godot, Gradle, keystore & build exclusions
└── docs/
    ├── DOCUMENTATION-INDEX.md         # Master index linking every document
    ├── 01-project-overview/           # Quality standard, scope matrix, Vertical-Slice Gate & archived originals
    ├── 02-requirements/               # PRD, PRD2 feature catalogue, requirements traceability
    ├── 03-game-design/                # GDD, unified gameplay, progression, game feel
    ├── 04-technical-architecture/     # Architecture, technical design, local DB, internal APIs, schemas, errors, validation
    ├── 05-gameplay-and-physics/       # Conditional logic, deterministic kinematics, pure OrbSimulator, LevelSolver
    ├── 06-level-design/               # Grid/port/difficulty rules & level-production pipeline
    ├── 07-ui-ux/                      # Screens, UX flows, Mermaid app flow, wireframes, design system, gestures, input, a11y, l10n
    ├── 08-art-and-audio/              # Art Bible, branding, 3D/asset pipelines, manifest, licences, rendering, audio, haptics
    ├── 09-android-and-performance/    # Performance budgets/targets & Android lifecycle handling
    ├── 10-testing-and-qa/             # Test strategy, QA plan, visual QA, debugging, local logging, regression, pre-release
    ├── 11-security-and-privacy/       # Security, privacy, analytics-free decision, Android permissions
    ├── 12-build-and-release/          # Build/release guide, deployment options, Git workflow, phone-only backup
    ├── 13-research-and-audits/        # Historical market research & independent audit records
    └── 14-project-management/         # AI agent rules, SOP, roadmap, risks, dependencies, decision log
```

*(Note: No empty `assets/`, `scenes/`, `scripts/`, or `references/` directories were added because no binary assets or game implementation files exist yet.)*

---

## Key Starting Documents

- **Master Index:** [`docs/DOCUMENTATION-INDEX.md`](docs/DOCUMENTATION-INDEX.md)
- **Current Status & Scope:** [`PROJECT_STATUS.md`](PROJECT_STATUS.md)
- **Active Feasibility & Prototype Gate:** [`docs/01-project-overview/VERTICAL_SLICE_GATE.md`](docs/01-project-overview/VERTICAL_SLICE_GATE.md)
- **AI Coding Agent Governance:** [`docs/14-project-management/AGENTS.md`](docs/14-project-management/AGENTS.md)
- **Requirements & Design:** [`docs/02-requirements/PRD.md`](docs/02-requirements/PRD.md) · [`docs/03-game-design/GDD.md`](docs/03-game-design/GDD.md)
- **Architecture & Pure Simulation:** [`docs/04-technical-architecture/ARCHITECTURE.md`](docs/04-technical-architecture/ARCHITECTURE.md) · [`docs/05-gameplay-and-physics/ORB-SIMULATION.md`](docs/05-gameplay-and-physics/ORB-SIMULATION.md)
- **Audits & Research (Historical/Verification):** [`docs/13-research-and-audits/AUDIT_REPORT.md`](docs/13-research-and-audits/AUDIT_REPORT.md) · [`docs/13-research-and-audits/MASTER-AUDIT-SUPPLEMENT.md`](docs/13-research-and-audits/MASTER-AUDIT-SUPPLEMENT.md)
