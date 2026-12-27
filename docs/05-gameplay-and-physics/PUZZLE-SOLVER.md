# PUZZLE-SOLVER.md — Complete Solver & Validator Architecture: Rillstone

**Developer:** Jaya Prakash Sahu · **Script:** `res://scripts/tools/LevelSolver.gd` (`class_name LevelSolver extends RefCounted`)  
**Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`)

## 1. Critical Distinction: Route Validation vs Full Puzzle Solving
- **Route Validation (Mode 1):** Evaluates **ONE** fixed board state using `OrbSimulator.simulate()` — answers *"If the player presses Release right now, what happens?"* (`<0.1 ms`).
- **Full Puzzle Solving (Modes 2–5):** Searches across **all legally reachable player-move configurations** (`rotations`, `rail_slots`) to prove a player can actually *transform* the initial board into a winning solution!

## 2. Five Operating Modes
1. **Structural & Route Validator (`validate_board`):** Verifies unique `pos`, exactly `1` `spout`, `≥1` `basin`, valid tile types/rots, valid `link_id` references (switch↔bridge pairs exist), valid `chute` landing cell bounds, and runs Mode 1 on the start state. *(Flags trivially pre-solved boards!)*
2. **Bounded BFS Player-Move Search (`solve_level`):**
   - **State:** Tuple of `(movable_tile_rots, slider_slot_indices)` sorted deterministically by `pos`.
   - **Legal Moves:** Rotate 1 unlocked rotatable tile `+90°` CW (`cost = 1`) *(note: optionally model `180°` = `2 moves`)*; move 1 slider to any unoccupied slot on its `rail_slots` (`cost = 1`).
   - **State Hashing:** Compact packed string (`"r1,r2,...|s1,..."`).
   - **Hard Search Cap:** `max_expanded_states = 50,000` (configurable on desktop/headless; smaller guard on mobile) to avoid hangs/OOM! If exceeded → return **`ERR_SEARCH_BUDGET_EXCEEDED`** (never falsely claim unsolvable!).
3. **Chime Reachability:** Tracks separately:
   - `win_reachable: bool` (≥1 winning state found reaching `basin`).
   - `all_chimes_reachable: bool` (≥1 winning state found with `chimes_collected.size() == level.chimes.size()`).
4. **Par-Move Calculation:** Since BFS explores in increasing move count order:
   - `par_clear`: first move depth achieving `WON`.
   - `par_perfect`: first move depth achieving `WON` **with all declared chimes collected**.
   - Also records exact `first_hint_move` (offline Hint Pulse source!).
5. **Solution Uniqueness Analysis (Optional Diagnostic):**
   - **Exact Definition:** Count distinct winning **routing-port topology configurations** (normalising symmetric straight tiles where `rot 0 ≡ rot 2` and `rot 1 ≡ rot 3`, and bumpers where `rot 0 ≡ rot 2`!).
   - Stops counting after `cap = 5` (flags `unique = (count == 1)`). **Optional** — tutorial and multi-option chime-routing puzzles do NOT require `unique == true` to ship!

## 3. Explicit Failure Codes & Explanations
| Code | Meaning | Action Required |
| --- | --- | --- |
| `ERR_NO_SPOUT` / `ERR_MULTI_SPOUT` | Spout count != 1 | Fix JSON `tiles` |
| `ERR_NO_BASIN` | Basin count < 1 | Add `basin` |
| `ERR_DUPLICATE_POS` | Two tiles occupy same `(x,y,z)` | Separate coordinates |
| `ERR_BROKEN_LINK` | `switch_plate` or `bridge` missing paired `link_id` | Fix `links` / `link_id` |
| `ERR_OUT_OF_BOUNDS` | Tile outside `grid_size` | Adjust `grid_size` or `pos` |
| `ERR_PRESOLVED_START` | Start board already wins with 0 moves | Scramble at least 1 movable tile |
| `ERR_CYCLE_ONLY` | Reachable paths only loop forever | Add/unlock exit path |
| `ERR_UNREACHABLE_BASIN` | Exhausted search space with zero `WON` state | Redesign tiles |
| `ERR_CHIME_UNREACHABLE` | Basin reachable, but 1+ chimes cannot be collected on any win path | Reposition chime/tile |
| `ERR_SEARCH_BUDGET_EXCEEDED` | Hit `50,000` state cap before proving complete search | Reduce superfluous unlocked tiles or split level |
