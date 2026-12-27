# GDD.md — Game Design Document: Rillstone

**Title:** Rillstone  
**Genre:** 3D Spatial Puzzle / Diorama Logic  
**Orientation:** Portrait (9:16 – 9:21 adaptive)  
**Session Target:** 1–5 minutes per courtyard (0 timers, unlimited undo/retry)

---

## 1. Core Concept & Player Fantasy

You are restoring silent, sunlit courtyard water-chimes carved into floating stone terraces inspired by timeless stepwells, sandstone cloisters, and ceramic aqueducts. By turning and sliding precision-carved stone channels, you reconnect the **Sun Spout** to the **Lotus Basin** so a gleaming **Brass Orb** runs its melodic course, striking hanging **Bronze Chimes** and triggering hidden **Counterweight Bridges**.

**Design Pillars:**
1. **Total Spatial Honesty:** No hidden underground tunnels, no blind camera traps. Every path segment, bridge, arch, and drop point is legible from the hero angle or one effortless thumb-orbit.
2. **Tactile Certainty:** Every tap snaps crisply like heavy carved travertine settling on brass bearings; every orb run is 100% deterministic.
3. **Calm Mastery:** Solving the path finishes the courtyard with **1 chime or direct finish**; routing through all **3 Bronze Chimes** (and hitting par moves) delivers rich optional brain-teaser mastery—with **zero timers** and **zero failure penalties**.

---

## 2. Three-Tier Gameplay Loop

1. **Immediate Loop (5–15 seconds):** Inspect open channel ends → tap a carved turntable (rotates 90°) or slide a rail-block → hear stone-clack + see brass inlaid groove align & preview pulse extend → feel instant micro-satisfaction.
2. **Session Loop (1–5 minutes):** Solve a multi-tier courtyard layout → tap **Release** → watch the brass orb roll, drop between tiers, cross arches, ring pentatonic chimes, trigger counterweight gates, and splash gently into the turquoise lotus basin → celebrate with blooming petals & move/chime tally → advance immediately to the next courtyard.
3. **Long-Term Target Loop (v1.0 vision — NOT YET BUILT):** Complete **48 courtyards** across **4 sunlit chapters** (each introducing fresh architectural mechanics & time-of-day lighting moods), collect **all Bronze Chimes** (`total_chimes = sum(level.chimes.len)` declared per level — NOT hardcoded to 144; Vertical Slice has 1 optional chime on `vs_02`/`vs_03`!), earn optional **Par Master Seals**, and revisit solved courtyards at any time.

---

## 3. Controls & Touch Input Specification

Designed specifically for **one-handed Android portrait play** with zero conflicting gestures:

| Gesture | Target Surface | Result | Feedback |
| --- | --- | --- | --- |
| **Single Tap** | Turntable tile (carved brass ring around base) | Rotates tile **+90° clockwise** around Y-axis (0.18s cubic ease-out) | Soft stone-clack SFX + subtle haptic tick + brass glint sweep |
| **Single-Finger Drag** | Rail-slide tile (visible recessed brass track groove beneath) | Slides tile strictly along its allowed rail axis; snaps to closest valid grid slot on release | Stone-grind slide SFX + magnetic snap clunk |
| **Single-Finger Drag** | Empty sky / non-interactive outer plinth / background | Smoothly orbits diorama camera (`yaw`: 360°, `pitch`: clamped `22°–62°`) | Inertial ease-out damping |
| **Two-Finger Pinch** | Anywhere | Optional gentle zoom (`orthographic/FOV-safe distance clamp`) | Smooth zoom clamp |
| **Tap "Release" FAB** | Lower-right/center thumb zone | Launches brass orb from Sun Spout (`EDITING → RUNNING`) | Chime-gong start + spout dust puff + subtle camera pull-in |
| **Hold/Tap Speed Toggle** | Appears during `RUNNING` | Toggles `1× ↔ 2×` playback speed | Crisp icon swap + higher pitch roll hum |
| **Tap "Recall / Edit"** | Appears during `RUNNING` | Instantly stops & returns orb to spout without altering tile states | Soft reverse whoosh |
| **Tap Undo / Reset / Hint** | Lower thumb bar | Undo last tile move / Reset level to start / Free Hint highlights 1 tile in target orientation | Subtle visual pulse |

**Touch-Disambiguation Rule (Anti-Fiddliness):**
- On `InputEventScreenTouch` down, raycast from camera against physics layer `1` (interactive tiles).
- If hitting a **Turntable**, wait for drag threshold (`> 18 px` scaled by DPI): if released under threshold → rotate; if dragged above threshold → hand gesture off seamlessly to **Camera Orbit**! Players can NEVER accidentally rotate a tile while trying to look around.
- If hitting a **Rail-Slider**, lock drag strictly to the rail's screen-projected axis (`dot(drag_delta, rail_screen_dir)`).

---

## 4. Camera Behaviour

- **Projection:** Clean shallow-telephoto **Perspective** (`FOV = 34°`) or **mild isometric feel** — avoids extreme distortion while preserving true 3D depth parallax beneath open viaduct arches.
- **Default Hero Angle:** `yaw = 35°`, `pitch = 42°`, auto-framed from courtyard AABB bounding sphere with safe padding above the lower thumb HUD and below the top status bar/notch.
- **Orbit:** Smooth inertial damping; zero gimbal flip; clamps pitch between `22°` and `62°` so players never look awkwardly under floating undersides.
- **Run Framing:** During `RUNNING`, gently tracks toward the orb's centroid with low weight (`0.25` follow factor) so players never lose sight of the whole multi-tier diorama.
- **Reset Angle:** Single tap on compact Recenter icon smoothly tweens back to Hero Angle in `0.45s`.

---

## 5. Formal Modular Tile & Deterministic Routing Specification

### 5.1 Coordinate System & Direction Enum
- Discrete 3D integer grid: `Vector3i(x, y, z)` where **1 horizontal unit = `2.0 m`**, `y ∈ {0, 1, 2}` (**tier step = `1.6 m`**).
- Directions (viewed from above, `+X` East, `+Z` South, `+Y` Up):
  - `NORTH = 0` `(0, 0, -1)` · `EAST = 1` `(+1, 0, 0)` · `SOUTH = 2` `(0, 0, +1)` · `WEST = 3` `(-1, 0, 0)`
  - `opposite(d) = (d + 2) % 4`
  - **CW rotation transform (`rot ∈ {0,1,2,3}`):** `world_port = (local_port + rot) % 4`, `local_port = (world_port - rot + 4) % 4`.
- **Two-tier crossing representation (NO dual-layer ambiguity!):** An **Open-Arch Viaduct Overpass** occupies **two stacked integer cells**: `(x, y, z)` = `arch_underpass` (ground channel + tall open side pillars, e.g. `E ↔ W`) AND `(x, y + 1, z)` = `viaduct_deck` (elevated straight bridge above, e.g. `N ↔ S`). Every `(x, y, z)` cell holds at most **one** tile!

### 5.2 Complete Deterministic Routing Table (Local `rot = 0` Ports)

| Block Type | Local Routing (`entry → exit`) | Vertical / State Rule | First Scope |
| --- | --- | --- | --- |
| **Fixed / Turntable Straight** | `N ↔ S` (other sides → `BLOCKED`) | `rot` changes `+1 mod 4` on tap if unlocked | **Vertical Slice (`vs_01`)** |
| **Fixed / Turntable Corner** | `N ↔ E` (other sides → `BLOCKED`) | `rot` changes `+1 mod 4` on tap if unlocked | **Vertical Slice (`vs_02`)** |
| **Sun Spout (`spout`)** | Origin: exits `N` rotated by `rot` | Always locked; exactly 1 per level | **Vertical Slice (`vs_01`)** |
| **Lotus Basin (`basin`)** | Accepts `open_ports` (default `[N, E, S, W]`) → `WON` | Always locked; ≥1 per level | **Vertical Slice (`vs_01`)** |
| **Chute Drop (`chute`)** | `S → N` AND `y - 1` (`next_pos = pos + dir_vec(exit) + (0, -1, 0)`) | Only descends; opposite uphill entry → `BLOCKED` | **Vertical Slice (`vs_03`)** |
| **Arch Underpass + Viaduct Deck** | Ground cell: `E ↔ W`; Upper cell `y+1`: `N ↔ S` | Separate grid cells; completely independent paths | Ch. I target (`vs_03` visual optional) |
| **Auto-Flip Fork *(replaces ambiguous T-Split)*** | Stem `S` exits active arrow (`N` if `state=0`, `E` if `state=1`), **then flips `state`**; entering `N` or `E` merges out `S` | Deterministic toggle stored in `SimState.fork_states` | Post-Slice (Ch. III–IV only) |
| **Brass Rail Slider (`slider`)** | Straight/corner ports on movable cell | Moves along declared `rail_slots: Array[Vector3i]` (1 move = snap to unoccupied slot; `rot` fixed) | Post-Slice (Ch. II) |
| **Harmonic Bronze Chime** | Attached to tile `pos` (optional) | Collected once when orb traverses tile `pos`; **permanent geometric arc markers + shape glyph** | **Vertical Slice (`vs_02`)** |
| **Pressure Switch Plate (`switch_plate`)** | `N ↔ S` (or cross) | Exiting flips `SimState.switch_states[link_id]` boolean | Post-Slice (Ch. II) |
| **Counterweight Bridge (`bridge`)** | `N ↔ S` **iff** `bridge_open[link_id] == true` | Otherwise returns `BLOCKED` | Post-Slice (Ch. II) |
| **Redirect Bumper (`bumper`)** | `N ↔ E`, `S ↔ W` (45° two-sided brass plate) | Zero dead faces | Post-Slice (Ch. III) |
| **Dual-Pass Turnstile (`turnstile`)** | Corner/straight ports using `SimState.turnstile_rots[pos]` | Increments `turnstile_rots[pos] = (r + 1) % 4` **after** orb exits | Post-Slice (Ch. IV) |

*(Note: Vertical Slice builds ONLY `spout`, `basin`, `straight`, `corner`, `chute`, `chime`, and optional `arch_underpass`/`viaduct_deck` showcase — see `VERTICAL_SLICE_GATE.md`!)*

---

## 6. Deterministic Orb Physics & Win/Stop Conditions

**No rigid-body instability!** The orb moves along exact analytic **per-tile path curves** (`PathCurveData`: straight line, quarter-circle arc, parabolic chute drop, ramp bounce, gentle terminal splash curve):
- Constant comfortable cruise speed: `2.6 m/s` (`5.2 m/s` at `2×`), accelerating slightly down chutes (`3.4 m/s`) and easing out softly into the Lotus Basin.
- Rotational visual spin matches travelled distance divided by orb radius (`angle += ds / r`) for believable rolling weight!
- **Win Condition:** Orb enters the **Lotus Basin** tile from an open side edge. (Even 0 bonus chimes counts as a valid **Complete** — unlocking the next courtyard immediately! Collecting 1–3 chimes awards **1–3 Chime Stars**; matching or beating Par Moves awards a crisp **Brass Seal**.)
- **Blocked / Stop Condition (Non-Punitive):** If the orb reaches a closed block edge, open void, or raised bridge, it **does NOT die brutally or show "GAME OVER"**. It bumps softly against the lip (mini camera micro-shake + muted brass thud + dust puff), pauses 0.45s, and smoothly prompts a gentle glow on the **Recall/Edit** button (or auto-recalls after 1.1s so the player can fix that exact tile immediately!). The **last bumped tile pulses faintly amber** so players instantly spot the mistake.

---

## 7. Chapter Structure & Difficulty Curve (48 Levels)

| Chapter | Title & Lighting Mood | Levels | Footprint | New Mechanics Introduced | Goal |
| --- | --- | :---: | :---: | --- | --- |
| **I** | **Morning Courtyard** *(warm sunlit cream & terracotta)* | 1–12 | `3×3` to `4×4`, 1–2 tiers | Turntables, Chimes, Open-Arch Overpass (L5), Chute Drop (L7) | Effortless onboarding; L1 solvable in 1 tap! |
| **II** | **Canal Terrace** *(crisp midday azure & pale sandstone)* | 13–24 | `4×4` to `5×5`, 2 tiers | Brass Rail Sliders (L13), Pressure Switches & Counterweight Bridges (L17) | Spatial layering + linked cause/effect |
| **III** | **Saffron Dusk** *(golden hour amber & dusty rose)* | 25–36 | `5×5`, 2–3 tiers | Redirect Bumpers (L25), Multi-tier criss-cross dual passes | Vertical thinking & optional chime detours |
| **IV** | **Moonlit Stepwell** *(warm lantern gold against cool indigo sky)* | 37–48 | `5×5` to `6×5`, 3 tiers | Dual-Pass Turnstile (L37), full mechanical synthesis culminating in L48 Grand Stepwell | True mastery & memorable finale |

**Pacing Rule:** Every 4th level is a compact **"Breather Courtyard"** (slightly fewer tiles, super gratifying chain-chime payoff) to keep rhythm joyful and prevent fatigue.  
**Progression Unlocking:** Completing level `N` unlocks `N + 1`. Finishing any 9 levels in a chapter also unlocks the next chapter early so stuck players never rage-quit!

---

## 8. Game Modes (Minimum Complete Set)

1. **Journey Mode (Primary):** All 48 handcrafted courtyards across 4 chapters, saved locally.
2. **Replay / Mastery (Integrated in Level Select):** Replay any cleared level for missing Bronze Chimes (3/3) or the Par Seal.
*(No bloated extra modes in v1.0. Every minute of effort polishes the 48 core courtyards.)*

---

## 9. Diegetic Tutorial & First-Time User Experience (FTUE)

- **Cold boot → First tap ≤ 3.0s target (warm-cached shaders; cold first-launch shader compile logged separately).** Tapping **Play** on the live-rendered rotating title diorama flies the camera smoothly into **Level 1** with zero loading screen cut.
- **Level 1 (1 tap to win):** Single turntable misaligned; animated translucent finger-ring gently pulses on that tile. Rotating it connects the glowing preview pulse straight into the Lotus Basin; **Release** pulses softly.
- **Level 2 (Chime bonus):** Teaches optional chime detour.
- **Level 3 (Orbit):** Gentle background arrow arc suggests swiping empty sky to inspect behind a stone pillar.
- **Level 13 (Rail Slider) & Level 17 (Switch/Bridge):** Contextual 1-time animated glyph right when the new block appears. **Zero paragraphs of tutorial text anywhere.**

---

## 10. Audio & Haptic Feedback Direction

- **Scale:** Warm **major pentatonic** (C–D–E–G–A / D–E–F#–A–B shifted per chapter) so ringing 3 chimes in sequence always sounds harmonious and uplifting!
- **SFX Palette (CC0 sources + Godot `AudioStreamPlayer` pitch variation):**
  - Soft travertine rotate clack (`±4%` pitch jitter).
  - Gritty-smooth rail slide scrape & magnetic snap.
  - Brass orb launch gong + subtle rolling marble hum modulated by speed.
  - Ascending pentatonic bronze bell chime (1st, 2nd, 3rd chime + victory basin chord).
  - Gentle water splash on Lotus Basin entry.
  - Muted thud on blocked edge.
  - Soft UI ceramic tap.
- **Ambient Loop:** Subtle sunlit courtyard breeze + distant faint wind chimes, soft cross-fade per chapter, toggleable in Settings.
- **Haptics (`Input.vibrate_handheld`):** Ultra-light `12 ms` click on tile snap, `20 ms` pulse on chime, double light tap on basin victory (fully toggleable off).

---

## 11. Replayability & Organic Shareability

- **Shareable 5-second visual payoff:** Watching a gleaming brass orb traverse multi-tier sunlit arches, click a counterweight bridge, ring 3 harmonic bells, and bloom a turquoise lotus pool communicates Rillstone's charm *with sound off* in vertical short-form clips (YouTube Shorts / Reels).
- **Optional Mastery Goals:** Dynamic per-level chimes (`total_chimes = sum(level.chimes.len)`) + Par Seals give completionists strong replay pull without punishing casual solvers.
- **Post-Win Card:** Clean, compact summary showing Chimes (1–3), Moves vs Par, and Chapter Progress—no bloated fake coins or pop-up upsells.
