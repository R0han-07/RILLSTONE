# UX-FLOWS.md — Complete Player Journeys & Back-Button Hierarchy: Rillstone

**Developer:** Jaya Prakash Sahu · **Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`)

## 1. Android Predictive-Back Stack (`NOTIFICATION_WM_GO_BACK_REQUEST = 1007`)
Never rely on raw `KEYCODE_BACK` (deprecated under API 36 predictive back). Every swipe-back pops **exactly one logical layer**:
1. `OVL-05` (Confirm Dialog) → close dialog, keep prior state intact.
2. `OVL-04` (Credits & Licences) → `OVL-03` (Settings).
3. `OVL-03` (Settings) → `OVL-01` (if opened from gameplay) OR `SCR-02` (if opened from Title).
4. `OVL-02` (Results Sheet) → `SCR-04` (Level Select).
5. `OVL-01` (Pause Dialog) → resume `SCR-05` (Gameplay).
6. `SCR-05` (Gameplay) → open `OVL-01` (Pause Dialog) — **never exits level silently!**
7. `SCR-04` (Level Select) → `SCR-03` (Chapter Select) *(in VS: directly `SCR-02`)*.
8. `SCR-03` (Chapter Select) → `SCR-02` (Title).
9. `SCR-02` (Title) → `OVL-05` (Exit confirmation prompt) → safe app quit.

## 2. Core Player Journeys (18 Flows)

| # | Flow | Trigger → Exact Steps → Terminal Result | Edge / Error Behaviour |
| --- | --- | --- | --- |
| **1** | First Launch | Cold launch → `SCR-01` splash (warm fade, 0 network) → `SaveManager` detects missing file → creates fresh defaults → `SCR-02` Title showing `PLAY` | If storage write fails → continue in memory + show subtle warning |
| **2** | Tutorial Intro | Tap `PLAY` → smooth camera entry into L1 (`vs_01`) → pulsing finger-ring on turntable → 1 tap connects preview → `RELEASE` pulses → win | Dismissed glyphs recorded in `tutorials_seen` |
| **3** | Main Menu | Inspect live orbiting *Morning Courtyard* → tap `PLAY`/`CONTINUE` OR `CHAPTERS` OR `Settings` | `CONTINUE` loads `highest_unlocked_level` (clamped safely) |
| **4** | Chapter Select | `CHAPTERS` → scroll 4 cards → tap unlocked chapter → `SCR-04` | Locked card shows exact requirement (`"Clear 9 in Ch. I"`) |
| **5** | Level Select | Tap unlocked level card → loads JSON via `LevelData` → `LevelBuilder` builds diorama → `SCR-05` | Corrupt JSON → shows safe error notice + returns to `SCR-04` |
| **6** | Starting a Level | Clears old tiles → instantiates new grid → resets undo stack & move count = 0 → frames camera AABB → sets `EDITING` | Zero leaked nodes from previous level |
| **7** | Solving / Rotating | Tap turntable (< `18 dp` move) → queues `+90°` CW → updates logical port + `PreviewTracer` → pushes undo entry → `moves += 1` | Drag ≥ `18 dp` starting ON tile transitions smoothly to orbit (0 move added!) |
| **8** | Releasing the Orb | Tap `RELEASE` FAB → `EDITING → RUNNING` → `OrbSimulator.simulate(board)` produces immutable `SimTrace` → `OrbPlaybackController` animates spline + chime/splash | Controls lock tile edits during `RUNNING`; `STOP/EDIT` & `1×/2×` appear |
| **9** | Winning | Orb enters `basin` → lotus bloom + splash + ascending chord → atomic `SaveManager.save()` (best chimes, best moves, unlock next) → `OVL-02` slides up | `save()` fails → still shows win, logs local error, keeps progress in RAM |
| **10** | Blocked State | Orb reaches closed wall / void / raised bridge → soft thud + dust puff + offending tile pulses amber → `Recall` returns orb to spout, tiles untouched | **Chimes hit during blocked run are NOT awarded!** |
| **11** | Undo | Tap `Undo` during `EDITING` → pops last move → restores exact tile `rot`/`slot` → `moves -= 1` → updates `PreviewTracer` | Empty stack → button disabled |
| **12** | Restart / Reset | Tap `Reset` → restores initial JSON board state, clears undo stack, `moves = 0`, keeps unlocked progress/chimes | Never wipes saved high scores |
| **13** | Hint *(v1.0)* | Tap `Hint` → finds first movable tile differing from `solved_rot`/`solved_slot` → highlights softly in target pose | Offline only; 0 ads; if already solved → pulses `RELEASE` FAB |
| **14** | Pause | Tap Pause / Back / OS background → `RUNNING` or `EDITING` transitions to `PAUSED` → audio pauses/ducks → `OVL-01` opens | Board state & mid-run progress preserved cleanly |
| **15** | Resume | Tap `RESUME` → closes `OVL-01` → restores audio & exact paused state | Does NOT reset edited tiles |
| **16** | Settings | Adjust sliders/toggles → applies live (`AudioServer`, haptics flag, motion flag, quality) → atomic save immediately | `Reset All Progress` always requires `OVL-05` confirmation |
| **17** | Save / Load Recovery | Re-open app after force-close → loads `save_v1.json`; if corrupt → recovers `save_v1.bak`; if both corrupt → fresh defaults + banner | Never enters crash loop |
| **18** | Returning Previous | Use UI Back arrow OR Android swipe-back → strictly follows Section 1 hierarchy | Re-entrant taps blocked during `0.2s` scene fade |
