# DATABASE.md — Local Persistence Architecture: Rillstone

**Developer:** Jaya Prakash Sahu · **Critical Statement:** **There is NO server database, NO SQLite requirement, NO cloud sync, and NO remote account store.**

## 1. Why Local Versioned JSON Is Optimal
- **Tiny dataset:** Even at 48 levels, total save payload is **`< 8 KB`** (1 dictionary of level IDs, chime counts, best moves, booleans, and audio floats).
- **Human-inspectable & AI-debuggable:** Easy to inspect/verify on Android Termux without SQL tooling.
- **Zero native plugin bloat:** Uses built-in Godot `FileAccess`, `DirAccess`, and `JSON` (100% 16 KB page-size safe!).

## 2. Data Domain Separation
| Data Domain | Storage Location | Lifecycle | Mutable at Runtime? |
| --- | --- | --- | :---: |
| **Level Definitions** | `res://data/levels/*.json` (read-only inside APK/AAB) | Bundled static game content | **NO** |
| **Chapter Metadata** | `res://data/chapters.json` (read-only) | Bundled static game content | **NO** |
| **Player Progression & Settings** | `user://save_v1.json` (+ `.bak`, `.tmp`) | Persistent local app sandbox | **YES** (atomic write) |
| **Active Board / Undo Stack** | RAM only (`GameState.gd`) | Cleared on level exit/kill | **YES** (ephemeral) |
| **Derived Totals** | Computed live from `completed` + `chapters` (`total_cleared`, `total_chimes`) | Never duplicated in save file! | Derived |

## 3. Atomic Write, Backup & Recovery Protocol
1. Build JSON string containing explicit `save_version: 1`.
2. Write to `user://save_v1.tmp`; call `flush()`; check `FileAccess.get_error() == OK`.
3. Parse-check written temp payload length `> 0`.
4. If `user://save_v1.json` exists and is valid, copy it to `user://save_v1.bak`.
5. Atomically rename `user://save_v1.tmp` → `user://save_v1.json` (`DirAccess.rename_absolute`).
6. **Recovery Order on Boot:** `save_v1.json` → validate schema & version → if invalid/missing, try `save_v1.bak` → if invalid/missing, instantiate clean defaults, write immediately, and show subtle non-blocking banner.
7. **Migration Rule:** Future `save_version: 2` reads `v1`, transforms keys in dedicated `migrate_v1_to_v2(dict)`, preserves `save_v1.bak` untouched before overwriting.
