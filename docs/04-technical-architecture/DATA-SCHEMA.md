# DATA-SCHEMA.md — Level & Local Save Schemas (v1): Rillstone

**Developer:** Jaya Prakash Sahu · **Note:** Structural schema definitions ONLY — **NO fake production level records.**

## 1. Level Definition Schema (`res://data/levels/<id>.json`, `schema_version: 1`)
| Field | Type | Required | Validation Rule |
| --- | --- | :---: | --- |
| `schema_version` | `int` | Yes | Must equal `1` |
| `id` | `String` | Yes | Unique snake_case (`vs_01` / `ch01_01`) |
| `chapter` | `int` | Yes | `0` (VS) or `1..4` |
| `index` | `int` | Yes | `>= 1`, unique within chapter |
| `par_clear` | `int` | Yes | `>= 1`, verified by `LevelSolver` |
| `par_perfect` | `int` | Yes | `>= par_clear`, verified by `LevelSolver` |
| `tutorial_hint` | `String` | No | `""` / `"tap_rotate"` / `"orbit"` / `"chime"` / `"chute"` / `"slider"` / `"switch"` |
| `grid_size` | `Array[int]` | Yes | `[W, H, D]`, each `>= 1`, `H <= 3` |
| `tiles` | `Array[Object]` | Yes | Each: `{pos:[x,y,z], type:String, rot:0..3, locked:bool}` + optional `open_ports`, `rail_slots`, `link_id`, `initial_open`, `solved_rot` |
| `chimes` | `Array[Object]` | Yes | May be `[]`; each `{id:int, pos:[x,y,z], order:int}` pointing to existing tile |
| `links` | `Array[Object]` | Yes | May be `[]`; each `{link_id:String, symbol:"diamond"|"triangle"|"hexagon"|"ring", hue_key:String}` |

## 2. Save File Schema (`user://save_v1.json`, `save_version: 1`)
| Path | Type | Default | Validation Rule |
| --- | --- | --- | --- |
| `save_version` | `int` | `1` | Integer `== 1` (else migrate or recover `.bak`) |
| `progress.highest_unlocked_level` | `int` | `1` | Clamped `>= 1` |
| `progress.completed.<id>.chimes` | `int` | `0` | `0 <= chimes <= level.chimes.size()` |
| `progress.completed.<id>.chimes_total` | `int` | level len | Reconciled against current level definition |
| `progress.completed.<id>.best_moves` | `int` | `>= 1` | Strictly positive integer |
| `progress.completed.<id>.par_met` | `bool` | `false` | Boolean |
| `settings.sfx_volume` | `float` | `1.0` | Clamped `[0.0, 1.0]` |
| `settings.ambient_volume` | `float` | `0.65` | Clamped `[0.0, 1.0]` |
| `settings.haptics_enabled` | `bool` | `true` | Boolean |
| `settings.reduced_motion` | `bool` | `false` | Boolean |
| `settings.quality_preset` | `String` | `"balanced"` | `"balanced"` or `"high"` |
| `tutorials_seen` | `Array[String]` | `[]` | Unique valid hint IDs |

*(No `colorblind_symbols` toggle — geometric shape emblems are permanently ON!)*  
*(No `master_volume` duplication required if SFX + Ambient cover audio cleanly, OR keep `master_volume: float = 0.9` clamped `[0.0, 1.0]`.)*
