# ACCESSIBILITY.md — Integrated Accessibility Specification: Rillstone

**Developer:** Jaya Prakash Sahu · **Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`)

**Core Rule:** Accessibility is baked into Rillstone's visual and interaction grammar — **NOT** bolted on as removable toggles!

| Pillar | Mandatory Specification | Removable via Toggle? | Verification Method |
| --- | --- | :---: | --- |
| **Colour-Independent Communication** | Every switch↔bridge pair uses a unique **geometric shape emblem** (diamond, triangle, hexagon, ring) *plus* hue; chimes use engraved `I / II / III` arc markers; locked tiles show a padlock icon + 50% opacity; blocked tiles show an amber ring + `"Blocked"` text icon | **NO — Permanently ON** | Grayscale screenshot inspection (`QA-22`) |
| **Text & Icon Contrast** | HUD ink `#2B2520` on `#FAF4EC` (`>11:1`), secondary `#665B52` (`>5.6:1`); button glyphs `#FFFBF6` on `#C96F4E` (large bold/icon) | **NO** | Contrast checker ratio verification |
| **Touch Target Sizes** | Every interactive control ≥ **`48 × 48 dp`** (`96 × 96 virtual px` @ `720×1280`); primary FAB `68 dp`; level cards ≥ `88 dp` | **NO** | Layout bounds audit (`VQA-05`) |
| **Text Readability** | Plus Jakarta Sans (tabular numerals), minimum `12 dp` captions, zero walls of tutorial text, clean wrapping | **NO** | Small-screen `360 dp` audit |
| **Reduced Motion** | Stops title auto-orbit, ambient pollen, camera sway/follow, overshoot bounce, chime swing, and micro-shake | **YES** (`Reduced Motion` toggle in `OVL-03`) | Manual test checking motion stops immediately |
| **Audio-Independent Play** | 100% playable with volume = `0`! Chime hits, win, blocked edge, and rotation all have crisp visual signifiers | **YES** (SFX & Ambient sliders) | Play through full level muted |
| **Haptic Control** | Optional gentle vibration pulses (`VIBRATE` perm); disabled completely when `Haptics = OFF` or Android DND blocks it | **YES** (`Haptics` toggle) | Verify silence when OFF |
| **Cognitive Load & Zero Timers** | **Zero timers, zero forced ads, zero energy limits, zero brutal Game Over**; unlimited Undo & instant Reset; diegetic 1-time tutorial glyphs | **NO** | Playtest observation (`VERTICAL_SLICE_GATE.md`) |
| **Control Alternatives** | Double-tap/pinch has single-tap **`Recenter`** button; dragging sky works from *anywhere* outside rail sliders (even starting on turntables > `18 dp` threshold) | — | One-handed portrait thumb test |
| **Error Comprehension** | Plain-language concise messages (`"Blocked"`, `"Saved data could not be read; starting fresh."`) — zero raw stack traces or hex error codes shown to players | **NO** | Trigger error states during QA |
