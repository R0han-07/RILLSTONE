# ERROR-STATES.md — Failure Modes & Deterministic Recovery: Rillstone

**Developer:** Jaya Prakash Sahu · **Rule:** Never crash silently, never swallow errors without logging locally (`ERROR-LOGGING.md`), and never expose raw stack traces to players!

| ID | Failure Mode | Trigger / Cause | System Behaviour & Recovery | Player-Facing Message |
| --- | --- | --- | --- | --- |
| **ERR-01** | Startup / Boot failure | Missing main world scene or fatal init fault | Fallback safe flat screen + retry/exit button; log exact path | *"Unable to load Rillstone resources. Please reinstall."* |
| **ERR-02** | Missing audio / optional resource | Deleted/unbundled `.ogg` | `AudioManager` skips playback safely (no crash!) | None (game stays fully playable muted) |
| **ERR-03** | Level load / JSON parse failure | Corrupt or missing `.json` | Reject load, keep player on `SCR-04`, log `level_id` + error | *"This courtyard could not be opened."* |
| **ERR-04** | Invalid level data | Duplicate `pos`, 0 spouts, bad `link_id` | Caught pre-release by `LevelSolver.gd`; at runtime returns `INVALID` safely without freezing | *"Courtyard data error."* |
| **ERR-05** | Save write failure | Disk full / storage read-only | Keep session progress in RAM; retry on next win/pause; log error | *"Could not save progress (check free storage)."* |
| **ERR-06** | Primary save corrupt | Truncated JSON / bad `save_version` | Automatically load `save_v1.bak`; re-write valid primary | *"Saved data could not be read; restored backup."* |
| **ERR-07** | Both primary & backup corrupt | Double truncation / schema clash | Init clean defaults in RAM + write fresh `save_v1.json` | *"Saved data could not be read; starting fresh."* |
| **ERR-08** | Input / multi-touch glitch | Cancelled touch or pointer ID mismatch | Reset active drag IDs on `NOTIFICATION_APPLICATION_PAUSED` or cancel event | None (seamless recovery) |
| **ERR-09** | Vulkan renderer failure | Broken driver on budget Vivo GPU | `fallback_to_opengl3 = true` → switch to `gl_compatibility` (documented in `RENDERING.md`) | None if seamless; else OS compat notice |
| **ERR-10** | Unsupported device (no GLES3) | Ancient GPU below Godot 4 min spec | Caught by Google Play manifest (`glEsVersion 0x00030000`) | Play Store prevents incompatible install |
| **ERR-11** | Unexpected state transition | Double-tap `PLAY` / `PAUSE` mid-fade | `GameState` rejects illegal edge + `SceneRouter` ignores input while `is_transitioning` | None |
