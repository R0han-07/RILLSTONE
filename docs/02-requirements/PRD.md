# PRD.md — Product Requirements Document: Rillstone

**Product Name:** Rillstone  
**Developer:** Jaya Prakash Sahu *(solo developer; no studio, publisher, or external contributors)*  
**Version:** v1.0 Pre-Production Specification  
**Date:** 27 December 2026  
**Engine:** Godot Engine 4.8-stable (GDScript)  
**Platform:** Android (Portrait, Offline-First)  
**Provisional Package Namespace:** `com.<developer_namespace>.rillstone` *(replace with verified developer-owned domain/namespace prior to Play Console upload; local dev builds use `dev.local.rillstone`)*

---

## 1. Product Vision

**Rillstone** is a sunlit, serene, fully 3D spatial puzzle game where players rotate carved sandstone channel blocks, slide brass-tracked viaduct segments, and release a gleaming brass orb down multi-tier stepwell-inspired courtyards—ringing optional bronze harmonic chimes along the way before splashing gently into a turquoise lotus basin.

**One-Sentence Official Description:**  
*Rotate and slide carved 3D stone channels across sunlit multi-tier courtyards, then launch a brass orb to chime every bell and reach the lotus basin—completely offline and ad-free.*

**Short Promotional Description (Draft v1.0 Target Copy — NOT YET BUILT OR VERIFIED):**  
*Draft only:* A calm, tactile 3D puzzle built for one-handed mobile play. No timers. No ads. No internet required. Planned target vision: 48 handcrafted courtyard dioramas across four golden-hour biomes *(current phase: pre-production audit; Vertical Slice builds 3 levels first)*.

---

## 2. Problem & Market Opportunity

Public Google Play Store research (Dec 2026) exposes five recurring frustrations in competing mobile 3D/spatial puzzles:
1. **Intrusive ads & mobile data drain** (*Going Balls* 4.2★, *Crossy Road* 4.4★).
2. **Paywalled progress/saves** (*Smash Hit* free tier refuses to save checkpoints; *Monument Valley* $3.99 upfront).
3. **Blind tunnels & obscured angles** (*Mekorama* hidden interiors; *Vista Golf* obscured targets).
4. **Fiddly touch controls** (*Interlocked* camera-vs-piece conflicts; *Poly Bridge 3* & *Teeny Tiny Trains* tiny mobile targets).
5. **Lack of modern free sunlit 3D craft** (*Mekorama* last updated Dec 2023; breakout hit *Arrows – Puzzle Escape* [129.9M installs, 2026] is purely flat 2D).

**Opportunity:** Deliver a premium-feeling, sunlit, 100% free-to-play, **zero-ad, zero-backend, offline** 3D puzzle with crisp portrait controls and reliable local saving.

---

## 3. Target Audience

- **Primary:** Casual and puzzle-oriented Android players globally and in India (ages 13–45) who play in 3–10 minute commute, break, or bedtime sessions without timers or aggressive ads.
- **Secondary:** Fans of tactile architectural dioramas (*Monument Valley*, *Mekorama*, *Lara Croft GO*) and pure logic clarity (*Arrows – Puzzle Escape*).
- **Accessibility:** Suitable for broad age groups (target content rating: **Everyone / PEGI 3**, subject to IARC questionnaire at submission). Zero violence, zero gambling/RMG mechanics, zero chat, zero accounts.

---

## 4. Product Goals & Non-Goals

### 4.1 v1.0 Goals
- Deliver **48 complete, handcrafted, mathematically solver-verified 3D courtyard levels** across **4 visual chapters** (12 levels per chapter).
- Achieve **zero-ad, zero-account, 100% airplane-mode playability** from cold boot to final level.
- Maintain **unmistakable non-conflicting one-handed portrait touch controls** (tap = rotate tile, drag rail-tile = slide along visible rail, drag sky/background = orbit diorama, pinch = optional gentle zoom).
- Provide **reliable atomic local save/load** preserving chapter unlocks, level completion, best chime counts (1–3), best move counts, and settings across restarts and OS process kills.
- Keep APK/AAB footprint lean (target **≤ 60–90 MB** installed, final size measured after asset optimisation).

### 4.2 Explicit Non-Goals (Excluded from v1.0)
- No online multiplayer, chat, or social feeds.
- No cloud save, user accounts, or login prompts.
- No custom backend, server, or remote API calls.
- No ad SDKs, rewarded video hints, IAPs, subscriptions, or paywalls.
- No online leaderboards or daily server-fetched puzzles. *(Note: Local-only "Daily Courtyard" deterministic remix mode may be considered post-v1.0 only if offline date-seeded logic is desired.)*
- No level editor / user-generated content sharing in v1.0 (deferred to post-launch).
- No AI model API integration inside the shipped game.
- No landscape mode in v1.0.

---

## 5. Functional Requirements (FR)

| ID | Requirement | Priority | Acceptance Criteria |
| --- | --- | --- | --- |
| **FR-01** | Core 3D diorama rendering | Must (P0) | Renders sunlit multi-tier carved stone tiles, open-arch viaducts, brass orb, chime bells, and lotus basin in true 3D |
| **FR-02** | Tap-to-rotate turntable tiles | Must (P0) | Single tap rotates unlocked turntable tiles 90° clockwise with 0.18s eased animation, stone-clack SFX, haptic tick, and zero mis-triggered camera orbit |
| **FR-03** | Rail-locked slide tiles | Must (P0) | Dragging a sliding tile moves it strictly along its recessed brass rail channel and snaps cleanly to grid slots |
| **FR-04** | Non-conflicting camera orbit | Must (P0) | Dragging on background/sky orbits camera smoothly within vertical pitch clamp (`22°–62°`) and full `360°` yaw; double-tap or recenter button resets default hero angle |
| **FR-05** | Deterministic orb simulation | Must (P0) | Pressing **Release** runs spline-along-grid kinematics from spout to basin (or clear stop/drop feedback). Identical tile state ALWAYS produces identical trajectory regardless of FPS |
| **FR-06** | Fast-forward & instant recall | Must (P0) | Holding/toggling `2×` accelerates playback; tapping **Stop/Edit** immediately resets orb to spout without losing the player's current tile layout |
| **FR-07** | Multi-tier gravity drops & open-arch overpasses | Must (P0) | Orb visibly drops between vertical terraces and passes beneath open stone arches with zero blind tunnels |
| **FR-08** | Bonus harmonic chimes (0–3 per level) | Must (P0) | Collecting 1, 2, or 3 bronze chimes plays ascending pentatonic notes and saves best chime count locally |
| **FR-09** | Switch/Counterweight gates | Must (P0) | Introduced in Chapter 2+: hitting a brass floor trigger toggles a linked bridge or gate once per pass |
| **FR-10** | Undo & Reset | Must (P0) | Unlimited local move undo stack per level + instant single-tap Reset confirmation (or double-tap/non-destructive undo) |
| **FR-11** | Solver-verified levels (target: 48; Vertical Slice: 3) | Must (P0) | Pure headless `LevelSolver.gd` (NOT YET IMPLEMENTED) validates route trace, BFS player-move solvability, chime reachability, par moves, optional uniqueness diagnostic, and failure reasons |
| **FR-12** | Local optional visual Hint | Should (P1) | Free offline "Hint Pulse" button highlights 1 tile in its solved orientation using the precomputed solution data (zero ads, zero internet) |
| **FR-13** | Preview Trajectory Pulse | Should (P1) | Faint golden dotted trace automatically previews the first segment (up to 3 connected tiles) from the spout while editing so affordance is unmistakable |
| **FR-14** | Progress & Chapter selection | Must (P0) | Target v1.0: 4 chapters × 12 levels; completing level `N` unlocks `N + 1`; completing **9/12** cleared levels in a chapter unlocks the next chapter early *(reconciled with `GDD.md` & `QA_TEST_PLAN.md`)* |
| **FR-15** | Pause, Resume & OS Interruptions | Must (P0) | Proper handling of `NOTIFICATION_APPLICATION_PAUSED`, `RESUMED`, Android back gesture via Godot **`NOTIFICATION_WM_GO_BACK_REQUEST` (1007)** *(predictive-back safe on API 36; do NOT rely on raw `KEYCODE_BACK`)*, phone calls, and app switching |
| **FR-16** | Local Atomic Save/Load | Must (P0) | Versioned JSON save with atomic write (`.tmp` → rename), backup file, missing-file initialisation, and corrupt-file recovery |
| **FR-17** | Settings persistence & Accessibility | Must (P0) | Permanent geometric shape emblems on switches, bridges & chimes (**non-optional core signifier, always ON**); toggles for Audio (Master/SFX/Ambient), Haptics, Reduced Motion, Quality Preset (`Balanced`/`High`), Reset Progress (with double confirmation) |
| **FR-18** | Zero-text Contextual Tutorial | Must (P0) | First 3 levels teach tap-rotate, drag-orbit, slide-rail, and release via animated diegetic indicators — zero reading walls |
| **FR-19** | Offline Credits & Licences screen | Must (P0) | Accessible from Settings; displays Godot MIT notice, font OFL notices, and asset attributions |

---

## 6. Non-Functional Requirements (NFR)

- **Offline Integrity (NFR-01):** Zero `HTTPRequest`, `WebSocket`, analytics, crash SDK, or ad SDK calls in v1.0. Remove `INTERNET` permission from Android export preset completely! *(Only `android.permission.VIBRATE` is enabled if optional haptics remain in v1.0 — see `PERMISSIONS.md`.)*
- **Privacy (NFR-02):** Zero data collected, zero data shared with third parties → cleanest possible Google Play Data Safety declaration.
- **Startup Latency (NFR-03):** Cold boot to interactive Main Menu target ≤ 3.0 seconds on mid-range Android 15 hardware *(awaiting physical device measurement)*.
- **Performance (NFR-04):** Target **60 FPS** on mid-range Vulkan devices and **steady ≥30 FPS** on entry-level/budget fallback devices under `Compatibility` renderer *(see `ANDROID_PERFORMANCE.md`; awaiting physical measurement)*.
- **Thermal / Battery (NFR-05):** Idle editing screen uses restrained shader cost and optional reduced ambient animation; avoid sustained heavy post-processing (`Glow`/`SSAO`/`SDFGI` OFF on mobile!).
| **Android Compatibility (NFR-06):** | *(note: target floor `minSdkVersion 26`; confirm Godot 4.8 Android template default at M1)*; `targetSdkVersion` **36 (Android 16)**; **16 KB memory page alignment verified on final `.aab` via `bundletool dump config` (`PAGE_ALIGNMENT_16K`) + ELF check**; `arm64-v8a` primary (check Play Console compatibility for `armeabi-v7a` optional). |
- **Accessibility (NFR-07):** Minimum 48×48 dp touch targets, colourblind-safe shape/pattern distinction on chimes & linked gate pairs, readable contrast ratios (≥4.5:1 for HUD text).

---

## 7. Release Scope Summary

- **Essential Launch Features (v1.0):** FR-01 through FR-11, FR-14 through FR-19, plus FR-12 & FR-13 (free hint & short preview pulse).
- **Important Quality Features (v1.0.x polish):** Subtle dynamic lotus bloom particles, ambient drifting sunlit pollen motes, camera framing transitions per chapter, gentle haptic patterns, audio pitch variation on consecutive chimes.
- **Optional Future Additions (v1.1+):** Offline date-seeded "Daily Courtyard" remix generator, Zen Loop Gallery (replay any solved courtyard with relaxing camera sweep), extra Chapter 5 ("Monsoon Atrium"), Kannada/Hindi/Odia/Spanish/French localisation.
- **Explicitly Excluded:** Ads, IAP, accounts, multiplayer, online leaderboards, cloud sync, backend APIs, paid SDKs.
