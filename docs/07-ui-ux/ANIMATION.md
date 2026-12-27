# ANIMATION.md — Motion, Timing & Reduced-Motion Specification: Rillstone

**Developer:** Jaya Prakash Sahu · **Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`)

**Core Motion Principle:** Weighted, tactile, calm architecture — crisp stone snaps, graceful orb roll, zero frantic hypercasual bounce. **Visual animations NEVER alter deterministic `SimTrace` logic!**

| Animation | Trigger | Duration | Easing / Curve | Interruption Behaviour | Reduced Motion Override |
| --- | --- | :---: | --- | --- | --- |
| **Title Auto-Orbit** | `SCR-02` mounted | Continuous `4°/s` yaw | Linear | Stops immediately on `PLAY`/`CHAPTERS`/Settings | Static hero angle (`yaw 35°, pitch 42°`) |
| **Splash Fade-Out** | World mounted | `0.25s` | Cubic ease-out | Non-interruptible (short) | `0.10s` cross-fade |
| **Screen Transition** | `SceneRouter` switch | `0.20s` out + `0.20s` in | Smoothstep | Blocks re-entrant taps until complete | Instant cut / `0.08s` alpha |
| **Tile Selection Highlight** | Tap down / Hint | `0.12s` rim glow | Ease-out | Releases cleanly on drag-handoff | Static brass highlight |
| **Tile Rotate (`+90°` CW)** | Valid tap in `EDITING` | `0.18s` (+`2°` micro-settle) | Cubic ease-out | **Queues next `+90°` target** cleanly (`(rot + 1) % 4`)! | `0.08s` linear snap, zero overshoot |
| **Rail Slide Snap** *(post-VS)* | Release drag on rail | `0.10s` | Ease-out | Re-grabs immediately on new touch | Instant snap to slot |
| **Orb Release Launch** | Tap `RELEASE` | `0.15s` spout exit ease | Ease-in | Recall cancels immediately & resets orb | Same deterministic path (no dust burst) |
| **Orb Travel (`1×` / `2×`)** | `RUNNING` along `SimTrace` | `length / 2.6 m/s` (`5.2` at `2×`); chute `3.4 m/s` | Constant speed (chute slight accel); roll `angle += ds / r` | Recall / Pause freezes or resets cleanly | Identical timing (no micro-shake!) |
| **Camera Follow** | `RUNNING` | Smooth damp (`weight 0.25`) | Exponential ease | Recenter / drag overrides follow | Fixed hero angle |
| **Camera Recenter** | Tap `Recenter` | `0.45s` | Cubic ease-in-out | Cancelled immediately if user drags | Instant snap |
| **Chime Bell Ring** | Orb crosses chime `t_event` | `24°` swing damping over `0.90s` + flat alpha quad ring | Damped sine | Re-hit resets phase smoothly | Brief glow pulse only (no swing/sparks) |
| **Water Ripple / Lotus Bloom** | `WON` basin entry | `0.65s` petals unfold + ripple ring | Ease-out | Skip via `NEXT`/`REPLAY` anytime | Simple open bloom + fade |
| **Blocked Bump & Pulse** | `BLOCKED` terminal step | `0.45s` pause + `1.0s` amber pulse | Sine pulse | Manual `Recall` cancels immediately | Static amber highlight ring |
| **Overlay / Results Sheet** | Open `OVL-01` / `OVL-02` | `0.22s` slide-up / fade | Cubic ease-out | Back/tap button overrides | `0.08s` fade only |
| **UI Button Press** | Touch down | `0.08s` (`scale 0.96`) | Ease-out | Restores on release/cancel | Colour darken only (no scale) |
