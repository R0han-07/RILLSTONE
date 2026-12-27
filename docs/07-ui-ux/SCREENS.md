# SCREENS.md — Complete Screen & Overlay Specifications: Rillstone

**Developer:** Jaya Prakash Sahu · **Total Inventory:** **10 distinct UI views** (`5 full screens + 5 overlays/modals/dialogs`) + `1` diegetic world-space tutorial glyph. **No developer screen, no premium/paywall screen, no login screen, no ads screen.**  
**Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`).  
**Baseline:** `720 × 1280` virtual canvas (`canvas_items` + `expand`), **`1 dp = 2.0 virtual px`** on `360 dp`-wide phone. Touch targets ≥ `48 × 48 dp` (`96 × 96 virtual px`).

---

## 1. Full Screens (5)

| View ID | Screen | Entry Conditions | Exit Conditions | Layout & Key Elements | Input, Anim, Error & Offline Rules | Acceptance Criteria |
| --- | --- | --- | --- | --- | --- | --- |
| **SCR-01** | **Boot / Splash** | App process cold start | `courtyard_world.tscn` ready → `SCR-02` | `#F4DFC4` warm cream full-bleed + centered minimalist stone-arch SVG emblem; **no fake progress bar** | Ignores taps; fade-out `0.25s`; 100% offline; error banner only if critical boot failure (`ERR-01`) | Warm-cached boot → `SCR-02` ≤ `3.0s` target (`QA-01`) |
| **SCR-02** | **Title Screen** | From `SCR-01` or back from `SCR-03`/`SCR-05` | `PLAY`/`CONTINUE` → `SCR-05`; `CHAPTERS` → `SCR-03`; Gear → `OVL-03` | Live auto-orbiting (`4°/s`) *Morning Courtyard* 3D diorama full-bleed; top third: `RILLSTONE` (Fraunces) + subtitle `3D Courtyard Puzzle`; bottom thumb zone: primary terracotta pill `PLAY` (or `CONTINUE · L{n}`), secondary `CHAPTERS` + Gear icon | Orbit stops on `Reduced Motion`; back press shows exit confirm (`OVL-05`); offline always | Zero popups/ads/login; live 3D visible; buttons ≥ `48 dp` (`VQA-02`) |
| **SCR-03** | **Chapter Select** *(v1.0; skipped in VS)* | `CHAPTERS` from `SCR-02` or Back from `SCR-04` | Tap unlocked chapter → `SCR-04`; Back → `SCR-02` | Top bar: Back + total chimes (`X / {total_chimes}`); scrollable vertical stack of 4 biome cards (Ch. I–IV) with colour stripe, `Cleared / 12`, `Chimes`, lock badge + exact unlock rule (`"Clear 9 in Ch. I"`) | Locked card tap gives subtle shake + hint text; never crashes if `chapters.json` missing (shows `ERR-03`) | All 4 cards readable in portrait & grayscale (`VQA-03`) |
| **SCR-04** | **Level Select** *(VS shows `vs_01`–`03` row)* | From `SCR-03` or `LEVELS` in `OVL-01`/`OVL-02` | Tap unlocked card → `SCR-05`; Back → `SCR-03` (or `SCR-02` in VS) | Top bar: Back + Chapter title; `3×4` square grid (cards ≥ `88 dp` wide): level number, chime icons (filled gold / hollow), corner brass Par Seal dot, highlighted border on next unsolved, 50% opacity on locked | Locked tap = soft muted click only; Back pops 1 layer cleanly | Cards ≥ `88 dp`; locked states unmistakable (`QA-12`) |
| **SCR-05** | **Gameplay Screen & HUD** | From `SCR-02`, `SCR-04`, or `NEXT`/`REPLAY` | Pause/Back → `OVL-01`; `WON` → `OVL-02` | **Center 65%: unobstructed 3D diorama.** Top safe strip: `Pause` (`48 dp`), `I · 04` + chime slots pill, `Recenter` (`48 dp`). Bottom safe strip (`EDITING`): `Undo`, `Reset`, **`PLAY/RELEASE` FAB (`68 dp`)**, `Hint` *(v1.0)*. (`RUNNING`): `1×/2×` + **`STOP/EDIT`**. | Tap/drag routed via `TouchInputRouter`; safe-area padded; chime slots light live; **no `INTERNET` calls** | 0 overlap with notch/gesture bar; seamless HUD crossfade `0.2s` (`QA-18`) |

## 2. Overlays, Modals & Dialogs (5)

| View ID | Overlay | Entry / Trigger | Exit / Actions | Visual & Accessibility Rules |
| --- | --- | --- | --- | --- |
| **OVL-01** | **Pause Dialog** | Pause icon, `NOTIFICATION_WM_GO_BACK_REQUEST` during `SCR-05`, or OS background (`NOTIFICATION_APPLICATION_PAUSED`) | `RESUME` (primary), `RESTART`, `LEVELS`, `SETTINGS` (`OVL-03`) | Frosted parchment card (`#FAF4EC` 94% alpha, selective glass feel) over cheap `#2B2520 @ 55%` scrim (no heavy blur shader!); freezes playback timer |
| **OVL-02** | **Level Completion Sheet** | `OrbPlaybackController` reaches `WON` state | `NEXT` (primary terracotta), `REPLAY`, `LEVELS` | Lower-42% bottom sheet keeping blooming lotus basin **visible above**! Shows chimes earned (`1..chimes_total`), `Moves / Par`, Par Seal, chapter progress |
| **OVL-03** | **Settings Modal** | Gear icon (`SCR-02`) or `SETTINGS` (`OVL-01`) | `SFX` slider/mute, `Ambient` slider/mute, `Haptics` toggle, `Reduced Motion` toggle, `Graphics Quality` (`Balanced`/`High`), `Credits & Licences` (`OVL-04`), `Reset All Progress` (`OVL-05`), Close/Back | Persists immediately via atomic `SaveManager`; **NO toggle to disable geometric colourblind emblems** (always ON!) |
| **OVL-04** | **Credits & Licences View** | `Credits & Licences` inside `OVL-03` | Scrollable offline reader + Back → `OVL-03` | Displays Developer credit (**Jaya Prakash Sahu**), Godot MIT notice, `Fraunces` & `Plus Jakarta Sans` OFL 1.1 notices, CC0 credits, privacy statement (*"Collects zero data, requires zero internet."*) |
| **OVL-05** | **Confirmation Dialog** *(shared: Reset Progress / Exit App / Restart optional)* | `Reset All Progress` in `OVL-03` (2-step confirm!) or Back on `SCR-02` | `CANCEL` (default safe focus) / `CONFIRM` (destructive terracotta border) | Reset text: *"Erase all saved progress and settings? This cannot be undone."* Cancel leaves save byte-identical (`QA-17`) |

## 3. Contextual In-World Elements (Not Full Screens)
- **Blocked Feedback Toast + Tile Pulse:** Not a blocking modal! Amber ring pulses around offending tile + tiny pill `"Blocked"` above bottom strip; recall prompt/timer restores `EDITING` cleanly (exact timing locked before VS coding).
- **Diegetic Tutorial Glyph (`tutorial_hint_glyph`):** World-projected soft animated ring/arrow teaching tap-rotate, orbit, chime, and release once per mechanic (`tutorials_seen`). Dismisses automatically on first matching action — **zero reading walls!**
- **Corrupt-Save Recovery Notice:** Subtle non-blocking top banner (*"Saved data could not be read; recovered backup"* or *"...starting fresh"*) lasting `4s` with dismiss tap.
- **Privacy Info:** Contained concisely inside `OVL-04` (Credits & Licences & Privacy) — avoids inventing an unnecessary standalone empty screen!
