# ORB-SIMULATION.md — Pure Deterministic Orb Simulation Contract: Rillstone

**Developer:** Jaya Prakash Sahu · **Script:** `res://scripts/core/OrbSimulator.gd` (`class_name OrbSimulator extends RefCounted`)  
**Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`)

## 1. Strict Purity Contract (Hard Architectural Rule)
`OrbSimulator.gd` **MUST NOT** reference `Node`, `Node3D`, `SceneTree`, `AudioManager`, `VfxPool`, `HapticManager`, `Tween`, `FileAccess`, or `Time.get_ticks_msec()`.  
It receives pure value data and returns an immutable `SimTrace` object — guaranteeing **100% identical results** on headless unit tests, Android GLES3, Android Vulkan, `1×`, `2×`, or `5 FPS` lag spikes!

## 2. Input Contract (`SimBoardSnapshot`)
```text
SimBoardSnapshot:
  tiles: Dictionary          # Vector3i -> {type: String, rot: int, open_ports: Array[int], link_id: String, initial_open: bool}
  chimes: Array[Dictionary]  # [{id: int, pos: Vector3i, order: int}]
  spout_pos: Vector3i
  spout_exit_dir: int        # 0=N, 1=E, 2=S, 3=W
  max_hops: int              # Default 256 (PreviewTracer passes 3)
```

## 3. Mutable Internal State (`SimState` — Scoped Inside `simulate()` Only)
```text
SimState:
  pos: Vector3i
  entry_dir: int             # Direction from which orb entered current cell (0..3, or -1 at spout)
  hop_count: int
  chimes_collected: Array[int]  # Sorted unique chime IDs
  switch_states: Dictionary     # link_id -> bool
  fork_states: Dictionary       # Vector3i -> int (0 or 1)
  turnstile_rots: Dictionary    # Vector3i -> int (0..3)
  visited_states: Dictionary    # String state_key -> true
```
**Cycle Hash Key:** `"{x},{y},{z}|{entry_dir}|{sorted_switch_bits}|{sorted_fork_bits}|{sorted_turnstile_bits}"`.  
*(Note: Chimes collected are excluded from breaking cycles only if collecting them changes no routing — a loop that repeats the same routing state after collecting a chime still loops infinitely!)*

## 4. Output Contract (`SimTrace`)
```text
SimTrace:
  status: Enum { WON, BLOCKED, CYCLE, INVALID }
  steps: Array[SimStep]      # [{pos, entry_dir, exit_dir, curve_type, tier_delta, duration_s, length_m}]
  events: Array[SimEvent]    # [{t_arc_dist: float, type: "chime"|"switch"|"fork"|"turnstile", payload: Variant}]
  chimes_collected: Array[int]
  fail_pos: Vector3i         # Meaningful iff status == BLOCKED or CYCLE
  fail_dir: int
  error_code: String         # "" if valid run; else ERR_NO_SPOUT | ERR_NO_BASIN | ERR_INVALID_TILE | ...
  total_length_m: float
```

## 5. Step Transition Pseudocode (Language-Neutral Spec)
1. Validate spout exists & count == 1; validate ≥1 basin exists. If invalid → return `INVALID` + `error_code`.
2. Start at `spout_pos`, emit launch step toward `spout_exit_dir`.
3. Loop while `hop_count < max_hops`:
   - Check `visited_states` hash key → if seen, return `CYCLE` (`fail_pos = pos`).
   - Compute `next_pos = pos + dir_vec(exit_dir) + (0, tier_delta, 0)`.
   - Look up `next_tile` in `tiles`; if missing → return `BLOCKED` (`fail_pos = pos`, `fail_dir = exit_dir`).
   - Check `entry_dir = opposite(exit_dir)` against `next_tile` routing rule (including `bridge` switch state & `chute` downhill rule). If closed → return `BLOCKED`.
   - Record chime event if chime exists at `next_pos` and not yet collected.
   - If `next_tile.type == "basin"` → append terminal splash step and return `WON`!
   - Compute `next_exit_dir` + apply post-exit mutations (`switch_states`, `fork_states`, `turnstile_rots`) to local `SimState` only.
   - Append `SimStep` + increment `hop_count`.
4. If `hop_count == max_hops` → return `CYCLE` (safety cap against pathological boards).

## 6. Decoupled Playback Rule
`OrbPlaybackController.gd` consumes `SimTrace`, accumulates `s += speed * delta * time_scale`, interpolates orb world position strictly along `SimTrace.steps`, and fires every `SimEvent` whose `t_arc_dist <= s` **exactly once**!
