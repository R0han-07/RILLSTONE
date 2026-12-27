# SCOPE-MATRIX.md — Phase-Separated Scope Control: Rillstone

**Developer:** Jaya Prakash Sahu · **Current Authorised Stage:** Documentation/Planning **ONLY** (`REQUIRES USER APPROVAL` before Phase A starts!)

| Feature / Artifact | A. Feasibility Gate (`W-01`–`W-12`) | B. 3-Level Vertical Slice (`vs_01`–`vs_03`) | C. First Playable (`M2+`) | D. Content Complete (`M7`, conditional) | E. Release Candidate (`M11`) | F. v1.0.0 Launch | G. Future Updates (v1.1+) |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Vivo specs & Godot 4.8 Android install | **IN** | Req | Req | Req | Req | Req | — |
| GABE Gradle APK/AAB + `#126048` test | **IN** | Req | Req | Req | Req | Req | — |
| Minimal test scene & offline APK boot | **IN** | — | — | — | — | — | — |
| *Morning Courtyard* palette + procedural 3D blocks | — | **IN** | IN | IN | IN | IN | — |
| `spout`, `basin`, `straight`, `corner`, `chute` | — | **IN** | IN | IN | IN | IN | — |
| Pure `OrbSimulator.gd` + `OrbPlaybackController.gd` | — | **IN** | IN | IN | IN | IN | — |
| Queued tap-rotate + camera orbit + blocked feedback | — | **IN** | IN | IN | IN | IN | — |
| 1 optional bronze chime (`vs_02`/`vs_03`) | — | **IN** | IN | IN | IN | IN | — |
| Atomic `SaveManager` + Undo/Reset + Minimal HUD | — | **IN** | IN | IN | IN | IN | — |
| `LevelSolver.gd` (validate + BFS + error fixture) | — | **IN** | IN | IN | IN | IN | — |
| `PreviewTracer` (3-hop dotted arc) | — | Optional | **IN** | IN | IN | IN | — |
| `2×` Speed & Free Offline Hint Pulse | — | Optional | **IN** | IN | IN | IN | — |
| Stacked `arch_underpass` + `viaduct_deck` overpass | — | Decorative/Optional | **IN** | IN | IN | IN | — |
| `slider`, `switch_plate`, `bridge` (Ch. II) | — | **OUT** | **IN** | IN | IN | IN | — |
| `bumper` (Ch. III) + `auto_flip_fork` | — | **OUT** | — | **IN** | IN | IN | — |
| `turnstile` (Ch. IV) | — | **OUT** | — | **IN** | IN | IN | — |
| Full CC0 cherry-picked textures/SFX/OFL fonts | — | **OUT** *(procedural)* | Partial | **IN** | IN | IN | — |
| Chapters II–IV palettes & full 10-view UI | — | **OUT** | Partial | **IN** | IN | IN | — |
| Level count target | 0 | **3** (`vs_01`–`03`) | 6–12 | **24–48*** | Final locked | Final locked | Extra Ch. V |
| `bundletool` 16 KB AAB + full `QA_TEST_PLAN.md` | Check if tool ready | Target | Target | Target | **IN (Hard Gate)** | IN | Per update |
| 12-tester / 14-day closed test (if personal Play) | — | — | — | — | **IN (if Play)** | Req | — |
| Store art, Privacy Policy page, Play $25 fee | — | **OUT** | **OUT** | **OUT** | Optional draft | **Decision** | — |
| Offline Daily Seed / Zen Gallery / Translations | — | **OUT** | **OUT** | **OUT** | **OUT** | **OUT** | **IN** |

*\*48 levels is a **conditional long-term target**, NOT a promise. Lock final v1.0.0 level count (e.g., 24, 36, or 48) strictly after Vertical Slice + Ch. I content velocity & quality review — a smaller polished game beats an inflated repetitive one!*

**Hard Exclusion Rule:** Implementing any `OUT` item during the Vertical Slice violates scope governance and requires explicit written approval from **Jaya Prakash Sahu**.
