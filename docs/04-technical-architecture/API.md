# API.md — Network API Statement & Internal Service Contracts: Rillstone

**Developer:** Jaya Prakash Sahu · **Network / Web API:** **NONE.** Rillstone has **zero backend, zero REST/GraphQL endpoints, zero WebSockets, zero cloud SDKs, and zero `INTERNET` permission.**

## Internal GDScript Module Contracts (In-Process Only)

| Module | Public Method / Signal Contract | Inputs → Outputs | Error Behaviour |
| --- | --- | --- | --- |
| **`LevelData`** | `load_level(path: String) -> LevelLoadResult` | `res://data/levels/<id>.json` → typed spec dict + `error_code` | Returns `ERR_FILE_NOT_FOUND` / `ERR_INVALID_JSON` / `ERR_SCHEMA` |
| **`OrbSimulator`** *(pure)* | `simulate(snapshot: SimBoardSnapshot) -> SimTrace` | Pure grid snapshot → immutable `SimTrace` (`WON`/`BLOCKED`/`CYCLE`/`INVALID`) | Never throws; reports `error_code` |
| **`LevelSolver`** *(pure)* | `validate_board(level) -> ValidationReport` · `solve_level(level, budget: int) -> SolveReport` | Level spec → `{win_reachable, all_chimes_reachable, par_clear, par_perfect, unique_count, first_hint_move, errors}` | Stops safely at `budget = 50_000` (`ERR_SEARCH_BUDGET_EXCEEDED`) |
| **`SaveManager`** | `load_save() -> Dictionary` · `save_now() -> Error` · `record_win(id, chimes, moves, par)` · `reset_all() -> Error` | Atomic local JSON ops | Emits `save_recovered(source)` / `save_failed(reason)` |
| **`AudioManager`** | `play_sfx(event_id: String, pitch_step: int = 0)` · `set_bus_volume(bus: String, linear: float)` · `set_ambient(chapter_id: int)` | Safe no-op if clip missing or bus muted | Never blocks gameplay |
| **`SceneRouter`** | `go_to(scene_id: String, payload: Dictionary = {})` · `handle_back_request()` | Guarded fade transitions + back stack | Ignores re-entrant taps while `is_transitioning` |
| **`GameState`** | `set_phase(next: Phase)` · `push_undo(entry)` · `pop_undo()` | Signals `phase_changed(old, new)` | Rejects illegal phase transitions with `push_warning` |
