# INPUT-SYSTEM.md — Touch Routing, Priority & Multi-Touch Spec: Rillstone

**Developer:** Jaya Prakash Sahu · **Script:** `res://scripts/core/TouchInputRouter.gd`  
**Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`)

## 1. Input Priority Order (Highest → Lowest)
1. **System Overlay / Back Request** (`NOTIFICATION_WM_GO_BACK_REQUEST = 1007`).
2. **Modal / HUD Controls** (`Control` nodes consume touch first via `mouse_filter = STOP`; `is_transitioning` blocks all input).
3. **Active Multi-Touch Pinch** (`active_touches.size() >= 2` immediately cancels any pending single-finger tap/orbit!).
4. **Rail-Slider Drag** *(post-VS)* — locks pointer `index` to slider axis until released.
5. **Turntable Pending Tap** — raycasts physics Layer `1` on touch-down; switches to Orbit immediately if drag distance `>= threshold_px` (`clamp(18.0 * dpi / 160.0, 14.0, 48.0)` — exact Vivo DPI verified during `W-09`!).
6. **Camera Orbit** — fallback on empty sky, plinth, or promoted drag.

## 2. Input Locking & Safety Rules
- **`RUNNING` / `BLOCKED` / `PAUSED` / `WON`:** Tile taps and rail drags are **hard-locked**; camera orbit remains allowed during `RUNNING`/`BLOCKED` so players can admire/inspect the orb!
- **Pointer Cancellation:** Clear `active_touches` dictionary completely on `NOTIFICATION_APPLICATION_PAUSED`, `NOTIFICATION_WM_WINDOW_FOCUS_OUT`, or `InputEventScreenTouch.canceled == true` so fingers never get "stuck".
- **Orientation:** Locked portrait (`display/window/handheld/orientation = 1`). Ignore sensor rotation changes.
- **Avoid `emulate_touch_from_mouse` on exported Android builds** (`false`); keep `emulate_mouse_from_touch = true` for standard Godot `Button` widgets.
