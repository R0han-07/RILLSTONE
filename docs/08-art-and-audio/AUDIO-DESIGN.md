# AUDIO-DESIGN.md — Audio Architecture, Buses & Event Catalogue: Rillstone

**Developer:** Jaya Prakash Sahu · **Decoupling Rule:** `OrbSimulator.gd` & `LevelSolver.gd` have **ZERO audio dependency**. Audio is driven solely by `AudioManager.gd` responding to `OrbPlaybackController` / UI signals.

## 1. Audio Bus Layout
```text
Master (default 0.90 linear / -0.9 dB; limiter enabled to prevent clipping!)
 ├── SFX     (default 1.00; player slider 0.0–1.0; mute at <=0.01)
 └── Ambient (default 0.65; player slider 0.0–1.0; crossfades 1.2s per chapter)
```
*(No separate "Music" bus needed in v1.0 because ambient wind-chime soundscapes serve as the serene musical bed.)*

## 2. Concurrency, Focus & Android Interruptions
- **SFX Pool:** 8 reusable `AudioStreamPlayer` nodes (cap simultaneous chimes/clacks; steal oldest quiet voice if saturated).
- **Anti-repetition:** `±4%` random pitch jitter on stone clacks; **cooldown `60 ms`** on rapid identical taps.
- **Android Interruptions:** On `NOTIFICATION_APPLICATION_PAUSED` / call / lock → mute `Master` smoothly (`0.1s`) and pause ambient; restore on `RESUMED` respecting saved user sliders!
- **Compression:** Mono `.ogg` Vorbis `44.1 kHz` for SFX (`~20–35 KB`); stereo `.ogg` `96 kbps` for ambient loops.

## 3. Sound Event Catalogue & Licence Status
| Event ID | Trigger | Audio Character | Asset Source Status |
| --- | --- | --- | --- |
| `ui_tap` | Valid button tap | Soft ceramic click | Kenney *Interface Sounds* (CC0 online — NOT downloaded) |
| `tile_rotate` | Valid turntable `+90°` | Weighted stone clack | Kenney *Impact Sounds* (CC0 online — NOT downloaded) |
| `tile_locked` | Tap on locked tile | Muted dull tap | Kenney *Impact Sounds* (CC0 online — NOT downloaded) |
| `rail_slide` / `rail_snap` | Post-VS slider drag/snap | Soft stone slide + brass click | Kenney *Impact Sounds* (CC0 online — NOT downloaded) |
| `orb_release` | Press `RELEASE` FAB | Warm gong/release ping | Kenney *Impact Sounds* (CC0 online — NOT downloaded) |
| `chime_ring_1..5` | Chime hit (`t_event`) | Ascending major pentatonic ratios (`1.0, 1.122, 1.26, 1.498, 1.682`) | **EXCLUDED until CC0 verified:** Freesound `#198416` *(VS fallback: procedural synth bell tone via `AudioStreamGenerator` or Kenney metallic ping!)* |
| `orb_blocked` | Blocked bump | Soft muted brass thud | Kenney *Impact Sounds* (CC0 online — NOT downloaded) |
| `basin_splash` | Orb enters `basin` (`WON`) | Gentle turquoise water splash + harmonic chord | Freesound `#210428` `qubodup` (CC0 verified on page — NOT downloaded) |
| `ambient_courtyard` | Courtyard idle/play | Gentle breeze + distant wind chimes | OpenGameArt `wind-chimes` (CC0 — NOT downloaded); *`Calm Loop` excluded pending CC0 badge check!* |
| `victory_fanfare` | `OVL-02` Results Sheet | Warm staggered pentatonic triad | Same chime asset (pitch-shifted) |
