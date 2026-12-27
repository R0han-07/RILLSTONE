# REQUIREMENTS-TRACEABILITY.md — End-to-End Traceability Matrix: Rillstone

**Developer:** Jaya Prakash Sahu · **Rule:** Every mandatory FR/NFR traces forward to design, architecture, screen, task, QA test, and verification evidence. **All evidence currently `NOT TESTED` / `NOT IMPLEMENTED`.**

| PRD ID | Requirement | GDD / Rule Spec | Arch Module | Screen / Flow | Task ID (`ROADMAP.md`) | QA / Test Case | Status |
| --- | --- | --- | --- | --- | --- | --- | :---: |
| **FR-01** | Core 3D diorama rendering | `GDD` §1, `RENDERING` | `LevelBuilder`, `ChapterPalette` | `SCR-05` | `T-VS-02`, `T-VS-03` | `QA-01`, `VQA-06`, `VQA-09` | NOT IMPLEMENTED |
| **FR-02** | Tap-to-rotate turntable | `GDD` §3, `GESTURES` | `TouchInputRouter`, `TileController` | `SCR-05` | `T-VS-05` | `QA-02`, `QA-03`, `T-TOUCH` | NOT IMPLEMENTED |
| **FR-03** | Rail-locked slide tiles | `GDD` §5.2 | `TileController` | `SCR-05` | `T-P2-01` (post-VS) | `QA-04` | DEFERRED (Ch. II) |
| **FR-04** | Non-conflicting camera orbit | `GDD` §4, `INPUT-SYSTEM` | `CameraRig`, `TouchInputRouter` | `SCR-05` | `T-VS-05` | `QA-03`, `VQA-06` | NOT IMPLEMENTED |
| **FR-05** | Deterministic orb sim | `ORB-SIMULATION`, `PHYSICS` | `OrbSimulator`, `OrbPlaybackController` | `SCR-05` | `T-VS-04`, `T-VS-06` | `QA-05`, `QA-06`, `UNIT-SIM` | NOT IMPLEMENTED |
| **FR-06** | Fast-forward & recall | `GDD` §3 | `OrbPlaybackController`, `HudController` | `SCR-05` | `T-VS-06` | `QA-05` | NOT IMPLEMENTED |
| **FR-07** | Chute drops & overpass | `GDD` §5, `LEVEL-DESIGN` | `OrbSimulator`, `LevelBuilder` | `SCR-05` | `T-VS-07`, `T-P2-01` | `QA-11` (`vs_03`) | NOT IMPLEMENTED |
| **FR-08** | Bonus harmonic chimes | `GDD` §2, `AUDIO-DESIGN` | `OrbSimulator`, `AudioManager` | `SCR-05`, `OVL-02` | `T-VS-06`, `T-VS-08` | `QA-05`, `QA-21` | NOT IMPLEMENTED |
| **FR-09** | Switch / counterweight gate | `GDD` §5.2 | `OrbSimulator`, `LevelBuilder` | `SCR-05` | `T-P2-02` (post-VS) | `QA-07` | DEFERRED (Ch. II) |
| **FR-10** | Undo & Reset | `GAME-CONDITIONAL-LOGIC` | `GameState` | `SCR-05` | `T-VS-05` | `QA-08` | NOT IMPLEMENTED |
| **FR-11** | Solver-verified levels | `PUZZLE-SOLVER`, `LEVEL-PRODUCTION` | `LevelSolver` | Tool CLI | `T-VS-04`, `T-VS-07`, `T-P2-06` | `QA-11` | NOT IMPLEMENTED |
| **FR-12** | Free offline Hint | `GDD` §3, `GAME-CONDITIONAL-LOGIC` | `LevelData`, `HudController` | `SCR-05` | `T-P2-07` (v1.0) | `QA-09` | DEFERRED (v1.0) |
| **FR-13** | 3-hop Preview Pulse | `ORB-SIMULATION` | `PreviewTracer` | `SCR-05` | `T-VS-06` (opt) / `T-P2-01` | `QA-02` | NOT IMPLEMENTED |
| **FR-14** | Progress & chapter unlock (`9/12`) | `PROGRESSION` | `GameState`, `SaveManager` | `SCR-03`, `SCR-04` | `T-P2-07` (v1.0) | `QA-12` | NOT IMPLEMENTED |
| **FR-15** | Pause/Resume/OS Back | `ANDROID-LIFECYCLE`, `UX-FLOWS` | `SceneRouter`, `GameState` | `OVL-01` | `T-VS-09` | `QA-19`, `QA-20` | NOT IMPLEMENTED |
| **FR-16** | Atomic local save/load | `DATABASE`, `DATA-SCHEMA` | `SaveManager` | All | `T-VS-08` | `QA-13`, `QA-15`, `QA-16`, `QA-17` | NOT IMPLEMENTED |
| **FR-17** | Settings & permanent accessibility | `ACCESSIBILITY`, `DESIGN-SYSTEM` | `SettingsController`, `AudioManager` | `OVL-03` | `T-VS-09` | `QA-21`, `QA-22`, `VQA-05` | NOT IMPLEMENTED |
| **FR-18** | Zero-text FTUE glyphs | `GDD` §9, `PROGRESSION` | `tutorial_hint_glyph` | `SCR-05` | `T-VS-09` | `QA-02`, Playtest | NOT IMPLEMENTED |
| **FR-19** | Offline Credits & Licences | `LICENSES`, `BRANDING` | `OVL-04` | `OVL-04` | `T-P2-07` (stub VS) | `QA-23` | NOT IMPLEMENTED |
| **NFR-01** | Zero network / no `INTERNET` perm | `PERMISSIONS`, `SECURITY` | Export preset | All | `T-GATE-07`, `T-P2-11` | `QA-13`, `QA-14` | NOT TESTED |
| **NFR-02** | Zero personal data / privacy | `PRIVACY`, `ANALYTICS-PRIVACY-DECISION` | `SaveManager` | `OVL-04` | `T-P2-11` | `PRE-RELEASE` | NOT TESTED |
| **NFR-03** | Boot `≤3.0s` warm-cached | `ANDROID_PERFORMANCE` | `main_app` | `SCR-01`, `SCR-02` | `T-VS-10` | `QA-01` | NOT TESTED |
| **NFR-04** | FPS / frame pacing targets | `ANDROID_PERFORMANCE`, `RENDERING` | Shaders / materials | `SCR-05` | `T-VS-10`, `T-P2-09` | Bench Matrix | NOT TESTED |
| **NFR-05** | Thermal / battery efficiency | `ANDROID_PERFORMANCE` | `RENDERING` | `SCR-05` | `T-VS-10`, `T-P2-09` | 15–20 min test | NOT TESTED |
| **NFR-06** | API 36 + **16 KB AAB** + `VIBRATE` | `BUILD_AND_RELEASE`, `PERMISSIONS` | Export preset / GABE | Build | `T-GATE-11`, `T-GATE-12`, `T-P2-11` | `bundletool` + ELF | NOT TESTED |
| **NFR-07** | `48 dp` targets & contrast | `ACCESSIBILITY`, `VISUAL-QA` | `DESIGN-SYSTEM`, `SafeAreaPadding` | All | `T-VS-09`, `T-P2-07` | `VQA-01..07` | NOT TESTED |

**Traceability Audit Result:** **0 orphaned mandatory PRD requirements** — all 19 FRs and 7 NFRs map explicitly to spec, module, task, and verification check!
