# GESTURES.md — Purposeful Android Touch & Gesture Design: Rillstone

**Developer:** Jaya Prakash Sahu · **Policy:** Minimal purposeful set only (**6 gestures** — zero filler!). Every gesture has a clear purpose and accessible alternative where appropriate.

| # | Gesture | Where | Action | Dead Zone / Sensitivity | Conflict Protection & Alt |
| :---: | --- | --- | --- | --- | --- |
| **1** | **Single Tap** | Unlocked turntable tile | Rotate **`+90°` CW** | Travel `< 18 dp` (`18 * dpi/160`), duration `< 450 ms` | Exceeding `18 dp` seamlessly cancels tap & orbits camera |
| **2** | **Rapid Double-Tap** | Unlocked turntable tile | Queues **`+180°` total** (2 logical `+90°` steps) | Inter-tap inside `EDITING` tween | Never drifts off-axis (`TileController` integer `rot`) |
| **3** | **Single-Finger Drag** | Sky / non-interactive plinth / anywhere > `18 dp` on turntable | Smooth camera orbit (`yaw 360°`, `pitch 22°–62°`) | `18 dp` dead zone; sensitivity `0.28°/dp` | Single-tap **`Recenter`** button resets camera anytime |
| **4** | **Rail-Axis Drag** *(post-VS)* | Brass rail-slider tile | Slides strictly along recessed rail slot | Dot-product projection onto screen rail vector | Locks orbit while dragging slider; releases cleanly on finger-up |
| **5** | **Two-Finger Pinch** | Anywhere on playfield | Gentle zoom inside `[min_dist, max_dist]` | `>= 2` active finger IDs; cancels active orbit/tap | Optional; default framing already readable; `Recenter` resets zoom |
| **6** | **Android Swipe Back** | OS edge gesture | Pops 1 logical layer (`UX-FLOWS.md` §1) | Handled natively via `NOTIFICATION_WM_GO_BACK_REQUEST` | On-screen `<` Back / `Pause` buttons always present |

**Deliberately Excluded:** No long-press mystery menus, no two-finger pan (unneeded on compact dioramas), no twist-rotate gestures, no shake-to-reset (accidental drops!).
