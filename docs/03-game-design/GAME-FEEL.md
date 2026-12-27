# GAME-FEEL.md — Player Feedback & Micro-Interaction Matrix: Rillstone

**Developer:** Jaya Prakash Sahu · **Principle:** Every action answers instantly with coordinated visual, sound, and optional haptic feedback — calm, weighted, never noisy!

| Interaction | Input | Validation | Immediate Visual | Audio | Haptic (Opt.) | Animation | State Change | Failure / Cancel |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Tile Selection** | Touch down on unlocked tile | `EDITING` & not locked | Soft brass rim brighten | None | None | `0.12s` glow | Pending tap | Promoted to orbit if drag `>= 18 dp` |
| **Tile Rotate** | Release `< 18 dp` | `EDITING` & unlocked | Groove rotates + preview updates | `tile_rotate` | `12 ms` tick | `0.18s` ease-out + `2°` settle | `rot=(rot+1)%4`, undo push, `moves+=1` | Locked tile: muted tap only |
| **Invalid Move / Locked** | Tap locked tile / tap during `RUNNING` | Fails guard | Subtle `2 px` micro-jitter | `tile_locked` | None | `0.10s` shake | None | Ignored cleanly |
| **Orb Release** | Tap `RELEASE` FAB | `EDITING` & valid board | FAB cross-fades to `STOP`; spout dust puff | `orb_release` | None | `0.15s` launch ease | `EDITING → RUNNING` | Disabled if board invalid |
| **Orb Travel** | Playback active | `SimTrace` driving | Rolling stripe spin + soft trail | Subtle roll bed | None | Spline cruise / chute accel | Advances `s` | `STOP/EDIT` cancels anytime |
| **Chime Collect** | `t_event` hit | First pass in run | Bell swings `24°` + flat ring quad + 8 sparks; HUD slot lights | `chime_ring_k` | `20 ms` | `0.90s` damped sine | Added to run trace only | Discarded if run later `BLOCKED` |
| **Blocked Path** | Terminal `BLOCKED`/`CYCLE` | Trace end | Offending tile pulses amber + `"Blocked"` pill | `orb_blocked` | `28 ms` | `0.45s` pause + pulse | `RUNNING → BLOCKED → EDITING` | Preserves all player tile moves! |
| **Completion (`WON`)** | Orb enters `basin` | Trace end | Ripple ring + 6 lotus petals bloom + droplets | `basin_splash` + chord | Double tap | `0.65s` bloom + `0.22s` sheet | Saves progress; `RUNNING → WON` | Save error warns without blocking `NEXT` |
| **Undo** | Tap `Undo` | Stack non-empty | Tile reverses smoothly; preview updates | Soft reverse click | None | `0.14s` ease | Pops stack, `moves-=1` | Disabled at empty stack |
| **Restart / Reset** | Tap `Reset` | `EDITING` or `OVL-01` | Brief fade-snap back to start state | Soft ceramic tap | None | `0.18s` settle | Clears stack, `moves=0` | Preserves unlocked/best records |
| **Pause / Resume** | Button / Back / OS Pause | Active game | Scrim fades + `OVL-01` | Audio duck/restore | None | `0.18s` fade | `→ PAUSED` / restore exact prev | Preserves exact state |
