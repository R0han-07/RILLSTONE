# docs/DOCUMENTATION-INDEX.md — Complete Master Documentation Index

**Project:** Rillstone · **Developer:** Jaya Prakash Sahu · **Last Updated:** 27 December 2026  
**Note:** Existing canonical underscore filenames (`AGENTS.md`, `ANDROID_PERFORMANCE.md`, `ASSET_MANIFEST.md`, `BUILD_AND_RELEASE.md`, `DECISIONS.md`) are preserved to avoid deleting files or creating redundant duplicates. Alias names requested in the master brief are mapped explicitly below.

| Domain | Document | Alias / Mapping | Status | Primary Purpose |
| --- | --- | --- | --- | --- |
| **Overview** | `README.md` | — | Complete (Doc) | Authoritative overview, hard constraints, workspace status, navigation |
| **Overview** | `docs/DOCUMENTATION-INDEX.md` | — | Complete (Doc) | Complete catalogue of all specification files |
| **Overview** | `DOCUMENTATION-QUALITY-STANDARD.md` | — | Complete (Doc) | Definition of documentation completeness & anti-fabrication rules |
| **Overview** | `CHANGELOG.md` | — | Complete (Doc) | Factual log of blueprint & future implementation changes |
| **Research & Audit** | `RESEARCH_REPORT.md` | — | Complete (Doc) | Market scan, 16 Play competitors, 10 concepts, revised scoring |
| **Research & Audit** | `AUDIT_REPORT.md` | — | Complete (Doc) | Independent adversarial audit, 25-item register, Phase B verification |
| **Research & Audit** | `MASTER-AUDIT-SUPPLEMENT.md` | — | Complete (Doc) | Second-pass gap register & final completeness matrix |
| **Gates & Scope** | `VERTICAL_SLICE_GATE.md` | — | Gate Active (`NOT STARTED`) | Vivo device sheet, W-01–W-12 checklist, 3-level VS gate, stop rules |
| **Gates & Scope** | `SCOPE-MATRIX.md` | — | Complete (Doc) | Separation: Gate → VS → First Playable → Content → RC → v1.0 → Future |
| **Product** | `PRD.md` | — | Complete (Doc) | Vision, audience, FR-01–FR-19, NFR-01–NFR-07, offline/release scope |
| **Product** | `PRD2.md` | — | Complete (Doc) | Detailed feature catalogue (18 features), dependencies, failure rules |
| **Product** | `PROGRESSION.md` | — | Complete (Doc) | FTUE, mechanic order, chapter/level unlocks, no-dark-pattern replay |
| **Design** | `GDD.md` | — | Complete (Doc) | Core loop, tile routing table, controls, camera, chapters, audio |
| **Design** | `GAMEPLAY.md` | — | Complete (Doc) | Unified end-to-end playable experience & core systems contract |
| **Design** | `GAME-CONDITIONAL-LOGIC.md` | — | Complete (Doc) | Exact state guards & conditional rules for every game interaction |
| **Design** | `GAME-FEEL.md` | — | Complete (Doc) | Input → validation → visual/audio/haptic/anim/cancel matrix |
| **Design** | `PHYSICS.md` | — | Complete (Doc) | Deterministic spline kinematics vs visual spin; rigid-body rejection |
| **Design** | `ORB-SIMULATION.md` | — | Complete (Doc) | Pure `RefCounted` `SimTrace` contract, cycle hashing, terminal states |
| **Design** | `PUZZLE-SOLVER.md` | — | Complete (Doc) | 5-mode solver spec: validate, BFS search, chimes, par, uniqueness |
| **Design** | `LEVEL-DESIGN.md` | — | Complete (Doc) | Grid, coords, tiers, ports, difficulty dims, metadata, criteria |
| **Design** | `LEVEL-PRODUCTION.md` | — | Complete (Doc) | Repeatable concept → JSON → solver → human playtest pipeline |
| **UI & UX** | `UI_UX_SPECIFICATION.md` | — | Complete (Doc) | Design tokens, original screen inventory, safe areas, accessibility |
| **UI & UX** | `SCREENS.md` | — | Complete (Doc) | Exhaustive spec of all 10 UI views + diegetic tutorial glyph |
| **UI & UX** | `UX-FLOWS.md` | — | Complete (Doc) | 18 player journeys + Android predictive-back stack |
| **UI & UX** | `APP-FLOW.md` | — | Complete (Doc) | Mermaid navigation graph & app-phase state machine |
| **UI & UX** | `WIREFRAMES.md` | — | Complete (Doc) | Text/ASCII portrait wireframes for every screen & modal |
| **UI & UX** | `DESIGN-SYSTEM.md` | — | Complete (Doc) | Tokens, dp↔px map, typography, components, selective glassmorphism |
| **UI & UX** | `ANIMATION.md` | — | Complete (Doc) | Triggers, durations, easing, interruption, reduced-motion fallbacks |
| **UI & UX** | `ACCESSIBILITY.md` | — | Complete (Doc) | Non-optional shape emblems, contrast, 48 dp, motion/audio alternatives |
| **UI & UX** | `LOCALIZATION.md` | — | Complete (Doc) | English v1.0, string tables, Unicode/font/RTL readiness |
| **Visual & Audio** | `ART_BIBLE.md` | — | Complete (Doc) | 4 biome palettes, materials, lighting, geometry, branding briefs |
| **Visual & Audio** | `BRANDING.md` | — | Complete (Doc) | Identity, logo/icon/adaptive icon, splash, name-conflict caveats |
| **Visual & Audio** | `3D-ASSET-PIPELINE.md` | — | Complete (Doc) | Topology, poly budgets, pivots, UVs, PBR, procedural meshes |
| **Visual & Audio** | `RENDERING.md` | — | Complete (Doc) | `Mobile` Vulkan vs `Compatibility` GLES3, effect/fallback matrix |
| **Visual & Audio** | `AUDIO-DESIGN.md` | — | Complete (Doc) | Buses, audio focus, interruptions, event catalogue, licence gates |
| **Visual & Audio** | `HAPTICS.md` | — | Complete (Doc) | `Input.vibrate_handheld`, `VIBRATE` permission, events, fallbacks |
| **Assets & Legal** | `ASSET_MANIFEST.md` | `ASSET-MANIFEST.md` | Complete (Doc; 0 downloaded) | Verified online CC0/OFL inventory & download/import statuses |
| **Assets & Legal** | `ASSET-PIPELINE.md` | — | Complete (Doc) | Cherry-picking, ETC2/ASTC, OGG mono, naming, repo rules |
| **Assets & Legal** | `LICENSES.md` | — | Complete (Doc) | MIT/OFL/CC0 notices, trademark caveat, unverified-audio exclusions |
| **Architecture** | `ARCHITECTURE.md` | — | Complete (Doc) | High-level Godot 4.8 architecture, Mermaid graph, data flow |
| **Architecture** | `TECHNICAL_DESIGN.md` | — | Complete (Doc) | Concrete `project.godot`, folder tree, script table, JSON samples |
| **Architecture** | `DATABASE.md` | — | Complete (Doc) | Local JSON persistence (explicitly NO server DB) |
| **Architecture** | `API.md` | — | Complete (Doc) | Explicitly NO web/network API; internal GDScript contracts |
| **Architecture** | `DATA-SCHEMA.md` | — | Complete (Doc) | Level JSON v1 & Save JSON v1 schemas + validation/migration |
| **Architecture** | `ERROR-STATES.md` | — | Complete (Doc) | Failure modes & deterministic recovery across all subsystems |
| **Architecture** | `VALIDATION.md` | — | Complete (Doc) | Level, save, input, resource, state, and build validation gates |
| **Input & Android** | `GESTURES.md` | — | Complete (Doc) | Minimal purposeful Android gesture set & conflict prevention |
| **Input & Android** | `INPUT-SYSTEM.md` | — | Complete (Doc) | Touch routing, locking, DPI thresholds, `GO_BACK_REQUEST` |
| **Input & Android** | `ANDROID-LIFECYCLE.md` | — | Complete (Doc) | Pause, resume, calls, lock, rotation, LMK, kill, storage faults |
| **Performance** | `ANDROID_PERFORMANCE.md` | `ANDROID-PERFORMANCE.md` | Complete (Doc; `NOT TESTED`) | Budgets, hardware tiers, shader rules, unrun benchmark plan |
| **Security/Privacy** | `SECURITY.md` | — | Complete (Doc) | Integrity, validation, signing safety, zero-network posture |
| **Security/Privacy** | `PRIVACY.md` | — | Complete (Doc) | Zero personal data collection, Play Data Safety readiness |
| **Security/Privacy** | `ANALYTICS-PRIVACY-DECISION.md` | — | Complete (Doc) | Explicit rejection of online analytics/tracking SDKs |
| **Security/Privacy** | `PERMISSIONS.md` | — | Complete (Doc) | Manifest minimisation: NO `INTERNET`; `VIBRATE` only if haptics ON |
| **QA & Ops** | `TESTING.md` | — | Complete (Doc) | Comprehensive test strategy across 12 test layers |
| **QA & Ops** | `QA_TEST_PLAN.md` | — | Complete (Doc; `NOT TESTED`) | Detailed QA test cases (preconditions, steps, expected, evidence) |
| **QA & Ops** | `VISUAL-QA.md` | — | Complete (Doc) | Screen sizes, ratios, cutouts, contrast, overlays, regression |
| **QA & Ops** | `DEBUGGING.md` | — | Complete (Doc) | Phone-friendly debugging playbooks for every failure class |
| **QA & Ops** | `ERROR-LOGGING.md` | — | Complete (Doc) | Privacy-safe local ring-buffer diagnostics (no remote upload) |
| **QA & Ops** | `REGRESSION-TESTING.md` | — | Complete (Doc) | Subsystem change-impact regression matrices |
| **QA & Ops** | `PRE-RELEASE.md` | — | Complete (Doc) | Hard release-readiness gate checklist |
| **Release & Ops** | `BUILD_AND_RELEASE.md` | `BUILD-AND-RELEASE.md` | Complete (Doc) | Pinning, GABE risks, keystore, API 36, `bundletool` 16 KB check |
| **Release & Ops** | `DEPLOYMENT.md` | — | Complete (Doc) | Free direct APK/itch.io/limited vs $25 Play Console, rollback |
| **Release & Ops** | `VERSION-CONTROL.md` | — | Complete (Doc) | Solo Git workflow (Termux) + AI-generated diff review |
| **Release & Ops** | `PROJECT-BACKUP.md` | — | Complete (Doc) | Phone-only backup, ZIP snapshots, keystore 2-copy offline rule |
| **Planning & Log** | `AGENTS.md` | `AGENT.md` | Complete (Doc) | Authoritative AI coding agent rules, change control & auth gates |
| **Planning & Log** | `SOP.md` | — | Complete (Doc) | Repeatable Android-only setup, dev, test, backup, release SOPs |
| **Planning & Log** | `ROADMAP.md` | — | Complete (Doc) | Sequential task-by-task implementation plan with approval gates |
| **Planning & Log** | `REQUIREMENTS-TRACEABILITY.md` | — | Complete (Doc) | FR → GDD → Arch → Screen → Task → Test → Evidence matrix |
| **Planning & Log** | `RISK-REGISTER.md` | — | Complete (Doc) | 18 risks with likelihood, impact, mitigation, verification, owner |
| **Planning & Log** | `DEPENDENCY-REGISTER.md` | — | Complete (Doc) | Engine, tools, assets, licences, platform rules, fallbacks |
| **Planning & Log** | `DECISIONS.md` | `DECISION-LOG.md` | Complete (Doc) | Architectural & product decision log (D-001–D-012) |
