# DESIGN-SYSTEM.md — UI Design Tokens & Component System: Rillstone

**Developer:** Jaya Prakash Sahu · **Baseline:** Portrait `720 × 1280` virtual canvas (`canvas_items` + `expand`, **`1 dp = 2.0 virtual px`** on `360 dp` Android baseline).  
**Visual Rule:** Warm carved-architectural minimalism. **Selective light translucency (soft frosted parchment `#FAF4EC` @ 92–94% alpha)** is allowed on floating HUD pills/cards, **NEVER** full-screen blurry glassmorphism shaders or low-contrast transparent text!

## 1. Colour Palette & Verified Contrast Roles
| Token | Hex | Role | Minimum Contrast Pair |
| --- | --- | --- | --- |
| `surface_parchment` | `#FAF4EC` | Cards, HUD pills, bottom sheets (92–94% alpha) | Pair with `ink_primary` (`>11:1`) |
| `surface_elevated` | `#FFFBF6` | Active chip / pressed highlight | Pair with `ink_primary` |
| `scrim_modal` | `#2B2520` @ 55% | Overlay backdrop (cheap alpha quad, no blur pass!) | Focuses foreground card |
| `ink_primary` | `#2B2520` | Headings, primary labels, icons | `>11:1` on `surface_parchment` |
| `ink_secondary` | `#665B52` | Subtitles, metadata, captions | `>5.6:1` on `surface_parchment` |
| `border_brass` | `#D4A24C` | `1 dp` (`2 px`) hairline borders, focus rings, chimes | Pair with `ink_primary` |
| `accent_terracotta` | `#C96F4E` | Primary CTA (`PLAY`, `RELEASE`, `NEXT`) | Pair with `#FFFBF6` bold/icon |
| `accent_water` | `#2EA39D` | Progress bars, active chapter badge | Large glyph / bar accent |
| `accent_chime_unlit` | `#CFC5B8` | Hollow uncollected chime slot | Structural icon only |
| `feedback_blocked` | `#D98A2B` | Offending tile pulse & soft warning pill | Paired with icon + motion |
| `feedback_disabled` | `#9B9188` | Disabled Undo / locked card tint (50% alpha) | Clearly inactive |

## 2. Typography (SIL OFL 1.1 — `OFL.txt` Verified 27 Dec 2026)
- **Display / Title:** **Fraunces** (static `SemiBold`/`Bold` `.ttf`).
- **UI Body / Labels / Counters:** **Plus Jakarta Sans** (static `Regular`/`Medium`/`SemiBold` `.ttf`, tabular numerals `tnum` ON for move counts!).
- **Scale (`dp` / `virtual px` @ `2.0×`):** Title `38 dp / 76 px` · Heading `26 dp / 52 px` · Button/Card `18 dp / 36 px` · HUD Metric `16 dp / 32 px` · Caption/Licence `12–13 dp / 24–26 px`. Minimum readable body size: `12 dp` (`24 px`).

## 3. Spacing, Radii & Layout Grid
- `4 dp` (`8 px`) base unit: `8 / 12 / 16 / 24 / 32 dp`.
- Outer safe margin: **`16 dp` (`32 px`)** *inside* `DisplayServer.get_display_safe_area()`.
- Radii: Cards/Sheets `20 dp` (`40 px`) · Secondary pills `14 dp` (`28 px`) · Release FAB circular (`50%`).
- Layout zones: Top safe strip ≤`12%` · Unobstructed 3D playfield ≥`65%` · Bottom thumb strip ≤`23%`.

## 4. Component States & Touch Targets
- **Primary Button / FAB:** `≥56 dp` tall (`68 dp / 136 px` FAB). States: Normal / Pressed (`scale 0.96`, darkened 8%) / Disabled (50% alpha, ignores input) / Focus (`2 dp` brass ring).
- **Icon Utility Button (`Pause`, `Recenter`, `Undo`, `Reset`, `Hint`, `Settings`):** `48 × 48 dp` (`96 × 96 px`) hit box minimum even if inner glyph is `24 dp`!
- **Level Card (`SCR-04`):** `≥88 × 88 dp` square; states: Locked (50% alpha + lock glyph), Unlocked/Next (solid `#C96F4E` `2 dp` border), Cleared (chime pips + optional brass corner dot).
- **Progress Indicator:** Filled water-teal `#2EA39D` track + numeric label (`X / Y`) — never colour-only!
- **Icon System:** Rounded minimalist stroke glyphs (monochrome `#2B2520` / `#FFFBF6`); consistent `2 dp` stroke weight.

## 5. Responsive Scaling & Safe Areas
- Use Godot `canvas_items` + `expand` (default in Godot 4.7+/4.8).
- Clamp max card container width to **`560 dp`** centered horizontally on tablets/foldables so buttons never stretch grotesquely wide!
- Query `DisplayServer.get_display_safe_area()` on boot and `NOTIFICATION_WM_SIZE_CHANGED` to offset notch, punch-hole, status bar, and gesture pill dynamically.
