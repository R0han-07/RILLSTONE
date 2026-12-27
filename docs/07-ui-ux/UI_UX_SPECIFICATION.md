# UI_UX_SPECIFICATION.md — Mobile UI/UX Blueprint: Rillstone

**Orientation:** Portrait (locked)  
**Reference Frame:** `720 × 1280` virtual canvas (`canvas_items` + `expand`; **`1 dp = 2.0 virtual px` baseline on a `360 dp`-wide Android phone**)  
**Safe Areas:** All interactive elements anchored inside `DisplayServer.get_display_safe_area()` margins with `16 dp` (`32 virtual px`) minimum edge buffer.  
**Minimum Touch Target:** `48 × 48 dp` (**`96 × 96 virtual px`**; primary action FAB: `68 × 68 dp` = **`136 × 136 virtual px`**).

---

## 1. Design Tokens

### Typography (SIL OFL 1.1 — `OFL.txt` Directly Verified on GitHub, 27 Dec 2026)
- **Display / Headings / Title:** **Fraunces** (Undercase Type, variable soft-serif) — warm, artisanal, architectural elegance.
- **UI Body / Labels / Counters:** **Plus Jakarta Sans** (Tokotype, geometric sans-serif) — razor-clear legibility on small Android screens, tabular numerals enabled for move counters!
- **Type Scale (dp equivalent):** Title `38–44`, Chapter Heading `26`, Card Label `18`, HUD Metric `16`, Caption/Licence `12–13`.

### Colour Tokens
- `surface_card`: `#FAF4EC` (92% opacity frosted parchment)
- `surface_elevated`: `#FFFBF6`
- `border_brass`: `#D4A24C` (`1 dp` hairline / `2 dp` focus)
- `ink_primary`: `#2B2520` (contrast >11:1 on `surface_card`)
- `ink_secondary`: `#665B52` (contrast >5.6:1 on `surface_card`)
- `accent_primary` (**Release FAB / Play**): `#C96F4E` (terracotta) with `#FFFBF6` icon
- `accent_chime`: `#D4A24C` (gold bell active) / `#CFC5B8` (unlit slot)
- `accent_water`: `#2EA39D` (progress bars & active chapter badge)

### Spacing & Radius
- Base unit: `4 dp` grid (`8`, `12`, `16`, `24`, `32`).
- Card radius: `20 dp`. Secondary pill button radius: `14 dp`. Primary FAB: circular (`50%`).

---

## 2. Screen Inventory & Navigation Map

**Reconciled Exact Inventory: 10 Distinct Views** (`5 full screens` + `5 overlay/modal/dialog views`, plus diegetic in-world tutorial hint glyph):
- **Full Screens (5):** Boot/Splash, Title, Chapter Select, Level Select, Gameplay HUD.
- **Overlays / Modals / Dialogs (5):** Pause Dialog, Results Sheet, Settings Modal, Credits & Licences View, Reset Confirmation Dialog.

```text
[Boot / Splash (instant)]
        ↓
[Title Screen — Live Rotating 3D Courtyard]
   ├── Play / Continue ──────────────────► [Active Gameplay HUD]
   ├── Chapters ──► [Chapter Select] ────► [Level Select Grid] ──► [Gameplay HUD]
   └── Settings Gear ──► [Settings Modal] ──► [Credits & Licences View]
                                                
[Gameplay HUD]
   ├── Pause Icon / Back Gesture ──► [Pause Dialog] (Resume / Restart / Levels / Settings)
   └── Orb Enters Lotus Basin ─────► [Results Card] (Next / Replay / Levels)
```

---

## 3. Screen-by-Screen Specifications

### 3.1 Splash / Boot
- Warm `#F4DFC4` background with minimalist arch emblem. No fake loading bar; fades smoothly into Title Screen as soon as `courtyard_world.tscn` mounts (target **`≤ 3.0s`** warm-cached boot; cold first-launch shader compile logged separately).

### 3.2 Title Screen (Live 3D Scene!)
- **Background:** Full-bleed live-rendered **Morning Courtyard** gently auto-orbiting (`4°/s`).
- **Top Third:** `RILLSTONE` wordmark (Fraunces) + tiny subtitle `3D Courtyard Puzzle`.
- **Bottom Thumb Zone:**
  - Large pill CTA: **`PLAY`** (or **`CONTINUE · L7`** if save exists) — `56 dp` tall, `#C96F4E`.
  - Secondary row: **`CHAPTERS`** pill + icon button for **`SETTINGS`**.
- **No login, no popups, no store icon, no "rate us" spam.**

### 3.3 Chapter Select
- Scrollable vertical stack of **4 compact illustrated cards** (Chapter I–IV):
  - Shows Chapter Title, biome colour stripe, `Chimes Collected / 36`, `Cleared / 12`.
  - Locked chapters show subtle lock icon + unlock rule (`"Clear 9 in Ch. I"`).
- Top bar: Back arrow + total chime tally (`X / 144`).

### 3.4 Level Select Grid
- Clean **3×4 grid** of square courtyard cards (`≥ 88 dp` wide each).
- Each card displays: level number, 3 tiny chime bell icons (filled gold / hollow), subtle **Brass Par Seal** corner dot if achieved.
- Current next-unsolved level gently bordered in `#C96F4E`.
- Locked levels muted at 50% opacity.

### 3.5 Gameplay HUD (Ultra-Minimal, Thumb-First)
- **Center 65% of screen:** **100% unobstructed 3D diorama!**
- **Top Safe Strip (lightweight, read-only + utility):**
  - Left: Pause button (`48 dp` rounded icon).
  - Center: Compact pill `I · 04` + 3 small chime bell slots (light up live as orb strikes them!).
  - Right: Recenter Camera icon (`48 dp`).
- **Bottom Safe Thumb Strip (EDITING state):**
  - Left cluster: `Undo` icon button (disabled state faded when stack empty), `Reset` icon button.
  - Center/Right dominant: Circular **`PLAY / RELEASE`** FAB (`68 dp` terracotta with crisp play triangle).
  - Far right: `Hint` lightbulb/spark icon (free offline visual pulse on 1 tile).
- **Bottom Safe Thumb Strip (RUNNING state):**
  - Cross-fades smoothly (`0.2s`): Left shows `Speed 1× / 2×` toggle; Center/Right shows **`STOP / EDIT`** (returns orb instantaneously to spout).
- **Blocked Feedback:** Subtle pulsing amber ring around the offending tile + tiny `"Blocked"` toast icon above bottom bar (auto-recalls after 1.1s).

### 3.6 Pause Dialog (Overlay Card)
- Dimmed blurred/tinted scrim (cheap translucent `#2B2520 @ 55%` alpha — no expensive real-time blur shader!).
- Compact centered card: `RESUME` (primary), `RESTART COURTYARD`, `LEVELS`, `SETTINGS`.

### 3.7 Results Card (Bottom Sheet Overlay — Keeps Celebrating Basin Visible!)
- Slides gently into lower 42% of screen so players still see the blooming lotus pool and shimmering orb above!
- Displays: `COURTYARD CLEARED`, 3 animated chime bell pop-ins (with staggered pentatonic chime shimmer), `Moves: 4 / Par: 4` (lights Brass Seal if met).
- Actions: **`NEXT`** (primary terracotta pill), **`REPLAY`** (icon button if <3 chimes), **`LEVELS`** (icon button).

### 3.8 Settings Modal & Credits/Licences View
- Toggles: `Sound Effects` slider/mute, `Ambient Music` slider/mute, `Haptics` toggle, `Reduced Motion` toggle, `Graphics Quality` (`Balanced` / `High` switch). *(Geometric shape emblems on switches, bridges & chimes are **permanently ON** — non-optional core accessibility!)*
- Links inside modal: `Credits & Licences` (opens scrollable offline viewer rendering `LICENSES.md` content: Godot MIT, CC0 assets, SIL OFL fonts).
- Danger zone at bottom: `Reset All Progress` (requires explicit 2-step confirmation dialog: *"Erase all 48 courtyard records? This cannot be undone."*).

---

## 4. Accessibility & Edge Cases

- **No colour-only puzzles:** Linked switch/bridge pairs share both accent hue AND unique geometric shape emblem (diamond, triangle, hexagon, ring); chimes show engraved `I/II/III` rings.
- **Reduced Motion:** Disables camera gentle sway, ambient pollen, and overshoot bounce; instant snappy fade transitions.
- **Empty / Corrupt Save Recovery Notice:** If `SaveManager` falls back to defaults from corruption, display one unobtrusive non-blocking notice banner: *"Saved data could not be read; starting fresh."*
- **Predictive Back (Android 16 API 36):** Handle Godot's **`NOTIFICATION_WM_GO_BACK_REQUEST` (1007)** (NOT raw `KEYCODE_BACK`). Pressing OS Back pops Reset Confirm → Credits → Settings → Pause → Gameplay (opens Pause dialog) → Level Select → Chapter Select → Title → Exit confirmation prompt.
