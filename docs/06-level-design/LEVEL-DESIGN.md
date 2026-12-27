# LEVEL-DESIGN.md — Grid, Rules, Difficulty & Level Acceptance: Rillstone

**Developer:** Jaya Prakash Sahu · **Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`)

## 1. Coordinate Grid & Vertical Tiers
- Discrete integer grid `Vector3i(x, y, z)`: `x ∈ [0, W-1]` (`+X` East), `z ∈ [0, D-1]` (`+Z` South), `y ∈ [0, 2]` (`+Y` Up).
- World mapping: **`pos_world = Vector3(x * 2.0, y * 1.6, z * 2.0)`**.
- Maximum **1 tile per `(x, y, z)` cell**. Overpasses use **2 stacked cells**: `(x, y, z)` = `arch_underpass` + `(x, y+1, z)` = `viaduct_deck`.

## 2. Port & Rotation Convention (`rot ∈ {0,1,2,3}` CW from top)
- `N=0 (0,0,-1)`, `E=1 (+1,0,0)`, `S=2 (0,0,+1)`, `W=3 (-1,0,0)`.
- `world_port = (local_port + rot) % 4`.
- Complete tile routing table is canonically defined in `GDD.md` §5.2 (`straight`, `corner`, `spout`, `basin`, `chute`, `arch_underpass`, `viaduct_deck`, `auto_flip_fork`, `slider`, `chime`, `switch_plate`, `bridge`, `bumper`, `turnstile`).

## 3. Difficulty Dimensions (NOT Board Size Alone!)
Never equate a bigger grid with a harder puzzle. Score each level conceptually across **6 dimensions (1–5)**:
1. **Meaningful decisions:** Locked decoy tiles vs genuinely interactive choices.
2. **Planning depth:** Steps ahead required before seeing consequence (e.g., switch toggling bridge before second pass).
3. **Vertical layering:** Flat vs chute drop vs overpass sightline reasoning.
4. **Optional objective tension:** Direct clear vs detouring to capture all chimes.
5. **Par efficiency tightness:** Move budget separating clear vs mastery.
6. **Perceptual clarity risk:** Potential camera occlusion (must always score LOW clutter!).

## 4. Level Metadata & Acceptance Criteria
Every JSON level declares `schema_version`, `id`, `chapter`, `index`, `par_clear`, `par_perfect`, `tutorial_hint`, `grid_size`, `tiles`, `chimes`, `links`, and `solution_moves` *(optional hint seed)*.  
**A level is accepted ONLY when ALL 6 pass:**
1. Zero structural/schema errors in `LevelSolver.gd`.
2. `win_reachable == true` AND `all_chimes_reachable == true`.
3. Start board is **NOT** pre-solved (`par_clear >= 1`).
4. Visually readable from default Hero Angle (`yaw 35°, pitch 42°`) with zero blind tunnels.
5. At least 1 real human playtester solves it cleanly without unfair guesswork.
6. Regression check passes whenever `OrbSimulator.gd` changes.
