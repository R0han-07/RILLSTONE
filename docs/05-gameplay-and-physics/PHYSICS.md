# PHYSICS.md — Deterministic Kinematics vs Presentation Physics: Rillstone

**Developer:** Jaya Prakash Sahu · **Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`)

## 1. Architectural Decision: ZERO Rigid-Body Simulation (`RigidBody3D` Rejected!)
Real-time physics engines (`GodotPhysics3D` / `Jolt`) introduce floating-point drift, corner snagging, frame-rate bounce variance, and high-speed tunneling — making mathematical puzzle solvability impossible to guarantee across cheap and flagship Android GPUs.
- **Used:** Pure analytic **piecewise spline-along-grid kinematics** (`OrbSimulator.gd`).
- **Rejected:** `RigidBody3D`, `PhysicsMaterial` bounce, gravity integration during gameplay.
- **Only Godot physics nodes used:** Lightweight static `StaticBody3D` / `Area3D` **box colliders on Layer 1** solely for touch raycasting (`TouchInputRouter.gd`)!

## 2. Analytic Path Segments (Cell Size `S = 2.0 m`, Tier Step `H = 1.6 m`, Orb Radius `r = 0.26 m`)
| Tile Transition | Mathematical Curve | Travel Speed | Orientation / Spin |
| --- | --- | :---: | --- |
| **Straight (`N ↔ S`)** | Linear segment from edge midpoint `(-0.5·S)` to `(+0.5·S)` at trough bed `y_bed` | `2.6 m/s` (`5.2` at `2×`) | Axis = `up × tangent`; `angle += ds / r` |
| **Corner (`N ↔ E`)** | Exact quarter-circle arc centered on inner corner, radius `R = 0.5·S = 1.0 m` (`len = π·R/2 ≈ 1.571 m`) | `2.6 m/s` | Tangent rotates `90°` smoothly; spin aligned |
| **Chute Drop (`y → y-1`)** | Smooth cubic Hermite / parabolic drop curve from upper edge `(y)` down `1.6 m` to lower entry `(y-1)` | `3.4 m/s` (gentle gravity-like ease-in!) | Visual acceleration ONLY — never changes route! |
| **Overpass** | Independent linear curves on `(x, y, z)` (`arch_underpass`) and `(x, y+1, z)` (`viaduct_deck`) | `2.6 m/s` | Zero collision overlap between tiers |
| **Bumper / Basin Splash** | Short deceleration ease-out into basin center + soft bob settle (`0.35s`) | Eases `2.6 → 0 m/s` | Cosmetic only after `WON` triggered |

## 3. Collision, Cycles & Invalid Routes
- **Collision detection:** Purely discrete grid-edge port matching (`opposite(exit_dir) in next_tile.world_ports`). Zero mesh-mesh tunneling possible at any FPS!
- **Cycle detection:** Exact discrete state-key hash set inside `OrbSimulator.gd`.
- **Blocked stop:** Orb animates up to `0.38·S` toward the blocked lip, plays a soft `0.06 m` cosmetic bounce-back ease, and stops — **zero physics impulse chaos**.
