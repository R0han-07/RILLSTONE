# DEBUGGING.md — Android Phone-Friendly Debugging Playbooks: Rillstone

**Developer:** Jaya Prakash Sahu · **Environment:** Vivo Android 15 + Godot 4.8 Android Editor (no desktop PC required!).

| Problem Class | First Diagnostic Check | Root-Cause Fix Pattern |
| --- | --- | --- |
| **GDScript parser error** | Read exact line + message in Godot Output dock | Check missing static type, typoed `class_name`, or indentation mix (tabs vs spaces!) |
| **Scene / missing resource** | Check `Failed loading resource` path warning | Verify case-sensitive filename (`Android` FS is case-sensitive!), no leading `_` folder |
| **Invalid level JSON** | Run `LevelSolver.gd` Mode 1 | Inspect exact `ERR_*` code (`ERR_NO_SPOUT`, `ERR_DUPLICATE_POS`, `ERR_BROKEN_LINK`) |
| **Solver wrong / slow** | Log expanded state count & state hash collisions | Verify sorted movable keys, confirm budget `<= 50_000`, prune locked tiles |
| **Simulation bug** | Run headless unit test comparing `SimTrace.steps` | Check `opposite(exit_dir)` transform & `(local + rot) % 4` math |
| **Touch / drag conflict** | Print pointer `index`, `drag_dist`, `threshold_px` | Verify `active_touches` cleared on `PAUSED`; confirm UI `mouse_filter = STOP` |
| **Rendering glitch / black screen** | Switch `mobile` ↔ `gl_compatibility` in project settings | Check unsupported shader node (`SCREEN_TEXTURE`, `Decal`, `Glow`); confirm GPU driver |
| **Save corruption / lost progress** | Inspect `user://save_v1.json` & `.bak` validity | Verify atomic write completes `flush()` before rename; test `.bak` recovery |
| **GABE Gradle / `#126048` fail** | Read exact failing Gradle task line (`compile` vs `:copyAndRenameBinary`) | Export inside SAF-granted `Documents/` project path vs `Download/`; check rootfs (`#63`) & free storage |
| **Low FPS / stutter / heat** | Open Godot Monitors (FPS, Draw Calls, Tris, Mem) | Reduce shadow size `1024→512`, disable MSAA, check material sharing (`<= 8` mats) |
