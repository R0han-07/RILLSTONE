# Documentation Index — RILLSTONE

**Developer:** Jaya Prakash Sahu · **Project Verdict:** `CONDITIONAL GO — VERTICAL SLICE ONLY` · **Last Updated:** 27 December 2026

All links below point directly to real, verified files inside this repository.

## Root Files
- [`README.md`](../README.md) — GitHub landing page, locked constraints, structure & key links
- [`PROJECT_STATUS.md`](../PROJECT_STATUS.md) — Official status, authoritative vs historical docs, scope & consolidation notes
- [`CHANGELOG.md`](../CHANGELOG.md) — Factual documentation & organisation change history
- [`GITHUB_PUBLICATION_REPORT.md`](../GITHUB_PUBLICATION_REPORT.md) — Publication, security & verification report *(added at publication completion)*

## 01 — Project Overview & Gates (`docs/01-project-overview/`)
- [`VERTICAL_SLICE_GATE.md`](01-project-overview/VERTICAL_SLICE_GATE.md) — Active gate: Vivo specs, `W-01`–`W-12` workflow, 3-level VS scope & stop rules
- [`SCOPE-MATRIX.md`](01-project-overview/SCOPE-MATRIX.md) — Phase separation (`Gate` → `VS` → `First Playable` → `Content` → `RC` → `v1.0.0` → `Future`)
- [`DOCUMENTATION-QUALITY-STANDARD.md`](01-project-overview/DOCUMENTATION-QUALITY-STANDARD.md) — Completeness & anti-fabrication standard
- [`ORIGINAL_BLUEPRINT_README.md`](01-project-overview/ORIGINAL_BLUEPRINT_README.md) — *Historical archive:* pre-reorganisation blueprint `README.md`
- [`ORIGINAL_DOCUMENTATION_INDEX.md`](01-project-overview/ORIGINAL_DOCUMENTATION_INDEX.md) — *Historical archive:* pre-reorganisation flat index

## 02 — Requirements (`docs/02-requirements/`)
- [`PRD.md`](02-requirements/PRD.md) — Product vision, audience, FR-01–FR-19, NFR-01–NFR-07
- [`PRD2.md`](02-requirements/PRD2.md) — Feature catalogue (18 features), priorities, dependencies & failures
- [`REQUIREMENTS-TRACEABILITY.md`](02-requirements/REQUIREMENTS-TRACEABILITY.md) — End-to-end FR/NFR → design → task → QA matrix

## 03 — Game Design (`docs/03-game-design/`)
- [`GDD.md`](03-game-design/GDD.md) — Core loop, controls, camera, formal tile routing table, chapters & audio
- [`GAMEPLAY.md`](03-game-design/GAMEPLAY.md) — Unified playable experience & subsystem ownership
- [`PROGRESSION.md`](03-game-design/PROGRESSION.md) — FTUE, mechanic order, `9/12` unlock & ethical replay rules
- [`GAME-FEEL.md`](03-game-design/GAME-FEEL.md) — Input → visual/audio/haptic/animation/cancel feedback matrix

## 04 — Technical Architecture (`docs/04-technical-architecture/`)
- [`ARCHITECTURE.md`](04-technical-architecture/ARCHITECTURE.md) — Layered Godot 4.8 architecture & Mermaid dependency graph
- [`TECHNICAL_DESIGN.md`](04-technical-architecture/TECHNICAL_DESIGN.md) — Concrete `project.godot`, folder structure & script specs
- [`DATABASE.md`](04-technical-architecture/DATABASE.md) — Local JSON persistence model (explicitly NO server DB)
- [`API.md`](04-technical-architecture/API.md) — Explicitly NO web API; internal GDScript contracts
- [`DATA-SCHEMA.md`](04-technical-architecture/DATA-SCHEMA.md) — Level JSON v1 & Save JSON v1 schemas
- [`ERROR-STATES.md`](04-technical-architecture/ERROR-STATES.md) — Failure modes & deterministic recovery
- [`VALIDATION.md`](04-technical-architecture/VALIDATION.md) — Level, save, input, resource, state & build validations

## 05 — Gameplay & Physics (`docs/05-gameplay-and-physics/`)
- [`GAME-CONDITIONAL-LOGIC.md`](05-gameplay-and-physics/GAME-CONDITIONAL-LOGIC.md) — State guards & conditional rules
- [`PHYSICS.md`](05-gameplay-and-physics/PHYSICS.md) — Deterministic spline kinematics (no `RigidBody3D`)
- [`ORB-SIMULATION.md`](05-gameplay-and-physics/ORB-SIMULATION.md) — Pure `RefCounted` `SimTrace` contract & cycle hashing
- [`PUZZLE-SOLVER.md`](05-gameplay-and-physics/PUZZLE-SOLVER.md) — 5-mode solver spec & `ERR_*` codes

## 06 — Level Design (`docs/06-level-design/`)
- [`LEVEL-DESIGN.md`](06-level-design/LEVEL-DESIGN.md) — Grid, coords, tiers, ports, difficulty dims & acceptance
- [`LEVEL-PRODUCTION.md`](06-level-design/LEVEL-PRODUCTION.md) — Repeatable concept → JSON → solver → playtest pipeline

## 07 — UI / UX (`docs/07-ui-ux/`)
- [`SCREENS.md`](07-ui-ux/SCREENS.md) — Complete specification of all 10 UI views
- [`UX-FLOWS.md`](07-ui-ux/UX-FLOWS.md) — 18 player journeys & predictive-back stack
- [`APP-FLOW.md`](07-ui-ux/APP-FLOW.md) — Mermaid navigation & state-machine diagrams
- [`WIREFRAMES.md`](07-ui-ux/WIREFRAMES.md) — Text/ASCII portrait wireframes (no fake screenshots)
- [`DESIGN-SYSTEM.md`](07-ui-ux/DESIGN-SYSTEM.md) — Colours, fonts, spacing, components & contrast
- [`ANIMATION.md`](07-ui-ux/ANIMATION.md) — Triggers, durations, easing & Reduced Motion
- [`GESTURES.md`](07-ui-ux/GESTURES.md) — Minimal 6-gesture set & conflict rules
- [`INPUT-SYSTEM.md`](07-ui-ux/INPUT-SYSTEM.md) — Touch priority, locking, DPI threshold & `GO_BACK_REQUEST`
- [`ACCESSIBILITY.md`](07-ui-ux/ACCESSIBILITY.md) — Non-optional geometric emblems, 48 dp, contrast & motion
- [`LOCALIZATION.md`](07-ui-ux/LOCALIZATION.md) — English v1.0, CSV keys, Unicode & RTL readiness
- [`UI_UX_SPECIFICATION.md`](07-ui-ux/UI_UX_SPECIFICATION.md) — *Consolidated brief (preserved alongside expanded specs)*

## 08 — Art & Audio (`docs/08-art-and-audio/`)
- [`ART_BIBLE.md`](08-art-and-audio/ART_BIBLE.md) — 4 chapter palettes, materials, lighting & branding briefs
- [`BRANDING.md`](08-art-and-audio/BRANDING.md) — Identity, logo/icon, developer credit & name-conflict caveats
- [`3D-ASSET-PIPELINE.md`](08-art-and-audio/3D-ASSET-PIPELINE.md) — Topology, poly budgets, scale, pivots, PBR & procedural meshes
- [`ASSET-PIPELINE.md`](08-art-and-audio/ASSET-PIPELINE.md) — Cherry-picking, compression & import rules
- [`ASSET_MANIFEST.md`](08-art-and-audio/ASSET_MANIFEST.md) — Verified online CC0/OFL inventory (0 downloaded)
- [`LICENSES.md`](08-art-and-audio/LICENSES.md) — MIT, OFL 1.1, CC0 credits & unverified-audio exclusions
- [`RENDERING.md`](08-art-and-audio/RENDERING.md) — `Mobile` Vulkan vs `Compatibility` GLES3 parity matrix
- [`AUDIO-DESIGN.md`](08-art-and-audio/AUDIO-DESIGN.md) — Buses, audio focus, event catalogue & licence gates
- [`HAPTICS.md`](08-art-and-audio/HAPTICS.md) — `Input.vibrate_handheld()` & `VIBRATE` permission

## 09 — Android & Performance (`docs/09-android-and-performance/`)
- [`ANDROID_PERFORMANCE.md`](09-android-and-performance/ANDROID_PERFORMANCE.md) — Resource budgets, tiers & unrun test matrix
- [`ANDROID-LIFECYCLE.md`](09-android-and-performance/ANDROID-LIFECYCLE.md) — Pause, resume, calls, lock, LMK & kill recovery

## 10 — Testing & QA (`docs/10-testing-and-qa/`)
- [`TESTING.md`](10-testing-and-qa/TESTING.md) — 12-layer testing strategy (`NOT TESTED`)
- [`QA_TEST_PLAN.md`](10-testing-and-qa/QA_TEST_PLAN.md) — Detailed QA cases (`NOT TESTED`)
- [`VISUAL-QA.md`](10-testing-and-qa/VISUAL-QA.md) — Responsive UI, safe-area & contrast checks
- [`DEBUGGING.md`](10-testing-and-qa/DEBUGGING.md) — Phone-friendly debugging playbooks
- [`ERROR-LOGGING.md`](10-testing-and-qa/ERROR-LOGGING.md) — Privacy-safe local ring-buffer logging
- [`REGRESSION-TESTING.md`](10-testing-and-qa/REGRESSION-TESTING.md) — Change-impact regression matrix
- [`PRE-RELEASE.md`](10-testing-and-qa/PRE-RELEASE.md) — Hard release-readiness gate

## 11 — Security & Privacy (`docs/11-security-and-privacy/`)
- [`SECURITY.md`](11-security-and-privacy/SECURITY.md) — Integrity, validation, signing & zero-network posture
- [`PRIVACY.md`](11-security-and-privacy/PRIVACY.md) — Zero data collection & Play Data Safety readiness
- [`ANALYTICS-PRIVACY-DECISION.md`](11-security-and-privacy/ANALYTICS-PRIVACY-DECISION.md) — Rejection of online analytics SDKs
- [`PERMISSIONS.md`](11-security-and-privacy/PERMISSIONS.md) — Minimal manifest (`NO INTERNET`, `VIBRATE` only)

## 12 — Build & Release (`docs/12-build-and-release/`)
- [`BUILD_AND_RELEASE.md`](12-build-and-release/BUILD_AND_RELEASE.md) — Pinning, GABE `#126048`, API 36 & `bundletool` 16 KB check
- [`DEPLOYMENT.md`](12-build-and-release/DEPLOYMENT.md) — Free APK/itch.io/limited vs US$25 Play Console & rollback
- [`VERSION-CONTROL.md`](12-build-and-release/VERSION-CONTROL.md) — Solo Termux Git workflow & AI diff review
- [`PROJECT-BACKUP.md`](12-build-and-release/PROJECT-BACKUP.md) — Phone-only 3-2-1 backup & keystore safety

## 13 — Research & Audits *(Historical & Verification Records)* (`docs/13-research-and-audits/`)
- [`RESEARCH_REPORT.md`](13-research-and-audits/RESEARCH_REPORT.md) — Market scan, 16 competitors, 10 concepts & revised scoring
- [`AUDIT_REPORT.md`](13-research-and-audits/AUDIT_REPORT.md) — Independent adversarial audit (25-item register & Phase B matrix)
- [`MASTER-AUDIT-SUPPLEMENT.md`](13-research-and-audits/MASTER-AUDIT-SUPPLEMENT.md) — Second-pass gap register & completeness matrix

## 14 — Project Management (`docs/14-project-management/`)
- [`AGENTS.md`](14-project-management/AGENTS.md) — Authoritative AI coding agent rules, 6-tier auth & change control
- [`SOP.md`](14-project-management/SOP.md) — Standard operating procedures (Android-only workflow)
- [`ROADMAP.md`](14-project-management/ROADMAP.md) — Milestone roadmap & granular sequential task plan
- [`RISK-REGISTER.md`](14-project-management/RISK-REGISTER.md) — 18 tracked risks with mitigations & owners
- [`DEPENDENCY-REGISTER.md`](14-project-management/DEPENDENCY-REGISTER.md) — Engine, tools, assets, policies & fallbacks
- [`DECISIONS.md`](14-project-management/DECISIONS.md) — Architectural & product decision log (`D-001`–`D-012`)
