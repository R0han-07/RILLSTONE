# GAME-CONDITIONAL-LOGIC.md — Complete State Guards & Conditional Rules: Rillstone

**Developer:** Jaya Prakash Sahu · **Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`)

*(Only mechanics scoped for Vertical Slice (`VS`) or conditional v1.0 (`v1.0`) are listed — zero speculative bloat.)*

| Domain | Condition / Rule | Exact Behaviour | Phase |
| --- | --- | --- | :---: |
| **Tile Rotation** | `app_state == EDITING` AND `not tile.locked` AND `tile.rotatable` AND `drag_dist < threshold_px` | `tile.rot = (tile.rot + 1) % 4`; push undo entry `{tile_id, prev_rot, prev_slot}`; `moves += 1`; update `PreviewTracer`; queue tween target | VS |
| **Tile Rotation (Blocked)** | `app_state != EDITING` OR `tile.locked` | Ignore rotation silently (optional muted locked tick on `tile.locked`); **never** increment `moves` | VS |
| **Double-Tap Rapid** | Two valid taps during `0.18s` tween in `EDITING` | Logical `rot` advances `+1` then `+1` (`+180°` total); **exact undo granularity decision tracked in `VERTICAL_SLICE_GATE.md` / `DECISIONS.md` (`D-011`)** | VS |
| **Rail Slider** | `app_state == EDITING` AND `tile.type == "slider"` | Project screen drag onto rail axis; preview nearest unoccupied slot in `rail_slots`; on release commit iff `new_slot != prev_slot` (push undo, `moves += 1`) | v1.0 (Ch. II) |
| **Orb Release** | `app_state == EDITING` AND `board_valid == true` | Transition `EDITING → RUNNING`; snapshot board into immutable `SimState`; execute `OrbSimulator.simulate()`; pass `SimTrace` to `OrbPlaybackController` | VS |
| **Orb Entry Valid** | `next_pos` exists in `board.tiles` AND `opposite(exit_dir)` is open on `next_tile` (for `chute`: only downhill `y-1` entry!) | Advance orb to `next_pos`; record `SimStep` | VS |
| **Orb Entry Invalid (`BLOCKED`)** | `next_pos` missing (void) OR closed wall OR raised `bridge` (`open == false`) OR uphill into `chute` | Terminate `SimTrace` with `status = BLOCKED`, `fail_pos = current_pos`, `fail_dir = exit_dir`; **do NOT award any chimes hit in this run** | VS |
| **Chime Collection** | Orb traverses `pos` matching an uncollected chime ID | Add `chime.id` to `SimState.chimes_collected` (idempotent — hit once per run); emit visual/audio event at `t_event`; **persisted ONLY if `status == WON`!** | VS |
| **Switch Plate** | Orb exits `switch_plate` carrying `link_id` | Flip `SimState.switch_states[link_id] = !prev` **after exit** (affects subsequent bridge checks in same run) | v1.0 (Ch. II) |
| **Counterweight Bridge** | Orb tries entering `bridge` carrying `link_id` | Open iff `switch_states[link_id] == true` (XOR optional `initial_open`); else `BLOCKED` | v1.0 (Ch. II) |
| **Auto-Flip Fork** | Orb enters stem `S` of `auto_flip_fork` | Exit `N` if `fork_state==0`, else `E`; **then flip `fork_state`**; entering `N` or `E` exits `S` without flipping | v1.0 (Ch. III–IV) |
| **Turnstile** | Orb exits `turnstile` at `pos` | Increment `turnstile_rots[pos] = (r + 1) % 4` **after exit** (original board state stays untouched!) | v1.0 (Ch. IV) |
| **Cycle Guard** | `(pos, entry_dir, switch_bits, fork_bits, turnstile_bits)` already in `visited_states` | Terminate `SimTrace` cleanly with `status = CYCLE` (never infinite-loops!) | VS |
| **Win Condition** | Orb enters `basin` via an edge in `basin.open_ports` | Terminate `WON`; play lotus bloom; record `completed[id]` with `max(prev_chimes, run_chimes)` & `min(prev_moves, moves)` & `par_met = (moves <= par_moves)`; unlock next level (`N+1`) and next chapter if `chapter_cleared >= 9` | VS |
| **Undo** | `app_state == EDITING` AND `undo_stack.size() > 0` | Pop last move; restore exact `rot`/`slot`; `moves = max(0, moves - 1)`; update `PreviewTracer` | VS |
| **Reset Level** | Player taps `Reset` in `EDITING` or `OVL-01` | Restore exact initial JSON state; clear `undo_stack`; `moves = 0`; keep saved bests/unlocks untouched | VS |
| **Hint** | `app_state == EDITING` AND `level.solution_state` exists | Highlight 1 movable tile where `current != target` (no state change, no move added, zero ads/net) | v1.0 |
| **Recall / Stop** | `app_state == RUNNING` or `BLOCKED` | Cancel playback, reset orb to spout, clear transient chime icons for run, return `EDITING` preserving all tile rotations | VS |
| **Save Recovery** | Primary JSON fails parse/schema OR `save_version` unsupported | Attempt `.bak` → if valid, recover + show 4s notice banner; if both invalid, build clean defaults + save + warn | VS |
