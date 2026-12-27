# HAPTICS.md — Optional Tactile Feedback Specification: Rillstone

**Developer:** Jaya Prakash Sahu · **Verified Engine Requirement (27 Dec 2026):** Official Godot docs for [`Input.vibrate_handheld()`](https://docs.godotengine.org/en/stable/classes/class_input.html) explicitly confirm: **on Android, `vibrate_handheld()` REQUIRES enabling the `VIBRATE` permission (`android.permission.VIBRATE`) in the export preset** — otherwise it silently has no effect! (`VIBRATE` is a **normal** Android permission requiring zero runtime dialog.)

## 1. Haptic Event Catalogue (`Haptics` Toggle in `OVL-03`, Default `ON`)
| Event | Duration | Amplitude (`0..1`, fallback `-1.0`) | Purpose |
| --- | :---: | :---: | --- |
| `tile_rotate` | `12 ms` | `0.35` | Crisp stone-on-brass click |
| `rail_snap` *(post-VS)* | `14 ms` | `0.40` | Slot lock confirmation |
| `chime_ring` | `20 ms` | `0.50` | Subtle resonant pulse |
| `orb_blocked` | `28 ms` | `0.45` | Soft bump feedback |
| `basin_win` | `16 ms` + gap `60 ms` + `24 ms` | `0.45` / `0.60` | Gentle celebratory double tap |

## 2. Fallbacks & Restrictions
- **User OFF:** Zero calls to `vibrate_handheld()` when `settings.haptics_enabled == false`.
- **Android DND / Battery Saver / No Motor:** Android OS automatically suppresses vibration with zero crash or error — **gameplay NEVER relies on haptics alone** to convey state!
- **Reduced Motion:** Optionally respects `haptics_enabled` independently so players sensitive to motion can keep/disable haptics as preferred.
