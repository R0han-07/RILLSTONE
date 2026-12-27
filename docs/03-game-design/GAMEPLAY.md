# GAMEPLAY.md — Unified Gameplay & Core Systems Specification: Rillstone

**Developer:** Jaya Prakash Sahu · **Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`)

## 1. End-to-End Playable Experience
Rillstone merges tactile architectural block rotation with a crisp, deterministic kinetic payoff:
1. **Observe:** Player studies a floating sunlit courtyard on a portrait screen, orbiting effortlessly to verify open channels, chutes, and chimes.
2. **Plan & Manipulate:** Player taps brass-ringed turntables (`+90°` CW) — and in post-VS chapters, drags rail sliders — watching the 3-hop golden preview pulse respond immediately.
3. **Commit (`RELEASE`):** Player taps the terracotta **Release** FAB. `OrbSimulator.gd` computes the entire discrete `SimTrace` synchronously in `<1 ms`, then `OrbPlaybackController.gd` animates the lapis-striped brass orb along smooth curves.
4. **Resolve:**
   - **`WON`:** Orb enters the **Lotus Basin** → splash + blooming petals + ascending pentatonic chord + atomic local save + lower-42% Results Sheet.
   - **`BLOCKED` / `CYCLE`:** Orb bumps softly against offending lip (or stops safely on loop) → amber pulse + `"Blocked"` hint → player edits immediately with **zero lives, zero timers, zero ads**.

## 2. Gameplay Subsystems & Ownership Matrix
| Subsystem | Canonical Owner | Pure Logic? | Phase |
| --- | --- | :---: | --- |
| Grid & tile state | `LevelData.gd` + `TileController.gd` | Data / View split | VS |
| Routing & deterministic trace | `OrbSimulator.gd` | **YES (`RefCounted`)** | VS |
| 3D orb motion & event playback | `OrbPlaybackController.gd` | Presentation (`Node3D`) | VS |
| Automated validation & BFS solver | `LevelSolver.gd` | **YES (headless)** | VS |
| 3-hop spout preview | `PreviewTracer.gd` | Queries `OrbSimulator` | Optional VS / v1.0 |
| Touch disambiguation | `TouchInputRouter.gd` | Input layer | VS |
| Camera orbit & AABB framing | `CameraRig.gd` | Presentation | VS |
| Undo stack & move count | `GameState.gd` | Pure state stack | VS |
| Atomic progression & settings | `SaveManager.gd` | Local JSON I/O | VS |

## 3. Player Agency vs Deterministic Rules
- **Player controls:** Tile orientation (`rot`), rail slot (`post-VS`), camera angle, Undo, Reset, Hint (`v1.0`), Release, Recall/Stop, `1×/2×` speed, Pause.
- **Game controls deterministically:** Exact routing from Sun Spout, chime trigger timing, switch/bridge/fork/turnstile flips, cycle termination, `WON`/`BLOCKED` outcome.
- **Never allowed:** Physics randomness, frame-rate-dependent outcomes, hidden unreachable chimes, or forced failure resets.
