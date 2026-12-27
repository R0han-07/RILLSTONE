# WIREFRAMES.md — Portrait Text Wireframes: Rillstone

**Note:** Structural layout wireframes only (`720 × 1280` baseline, `1 dp = 2 px`). **NOT screenshots and NOT final artwork.** Zero fake player numbers or dummy scores represented as real data.

## SCR-01: Splash / Boot
```text
+-----------------------------------+
|  [safe-area top inset]            |
|                                   |
|                                   |
|             .-----.               |
|            /  (o)  \              |
|           |   ===   |             |
|           |  ~~~ ~  |             |
|            ---------              |
|           (arch emblem)           |
|                                   |
|                                   |
|  [safe-area bottom inset]         |
+-----------------------------------+
```

## SCR-02: Title Screen (Live 3D Morning Courtyard)
```text
+-----------------------------------+
|  [status bar / cutout safe area]  |
|                                   |
|            RILLSTONE              |
|        3D Courtyard Puzzle        |
|                                   |
|      (live auto-orbiting 3D       |
|       sunlit courtyard diorama    |
|       visible full-bleed)         |
|                                   |
|                                   |
|   +---------------------------+   |
|   |   [ PLAY / CONTINUE ]     |   |  <- 56 dp pill (#C96F4E)
|   +---------------------------+   |
|   +------------------+  +-----+   |
|   |     CHAPTERS     |  | (*) |   |  <- 48 dp min targets
|   +------------------+  +-----+   |
|  [gesture nav bar safe area]      |
+-----------------------------------+
```

## SCR-03: Chapter Select *(v1.0)*
```text
+-----------------------------------+
|  [<]  CHAPTERS      [bell X/tot]  |
+-----------------------------------+
|  +-----------------------------+  |
|  | [stripe] I. Morning Court.  |  |
|  |          Cleared: X / 12    |  |
|  |          Chimes:  X / Y     |  |
|  +-----------------------------+  |
|  +-----------------------------+  |
|  | [stripe] II. Canal Terrace  |  |
|  |   [lock] Clear 9 in Ch. I   |  |
|  +-----------------------------+  |
|  +-----------------------------+  |
|  | [stripe] III. Saffron Dusk  |  |
|  +-----------------------------+  |
|  +-----------------------------+  |
|  | [stripe] IV. Moonlit Step.  |  |
|  +-----------------------------+  |
+-----------------------------------+
```

## SCR-04: Level Select *(3x4 grid; VS = 3 cards)*
```text
+-----------------------------------+
|  [<]  I · Morning Courtyard       |
+-----------------------------------+
|   +-------+  +-------+  +-------+ |
|   |  01   |  |  02   |  |  03   | |  <- >=88 dp cards
|   |  o*   |  |  oo   |  | [lck] | |
|   +-------+  +-------+  +-------+ |
|   +-------+  +-------+  +-------+ |
|   |  04   |  |  05   |  |  06   | |
|   +-------+  +-------+  +-------+ |
|   (rows continue to 12 in v1.0)   |
+-----------------------------------+
```

## SCR-05: Gameplay Screen (EDITING / RUNNING)
```text
+-----------------------------------+
|  [||]   [ I · 04 | o o o ]  [ O ] |  <- Top safe strip (48 dp)
|                                   |
|                                   |
|        (center ~65% PURE          |
|         3D courtyard view —       |
|         tap block / drag sky)     |
|                                   |
|                                   |
|      [optional "Blocked" pill]    |
|  +----+ +----+    +----+   +----+ |
|  | <- | | <> |    | |> |   | ?  | |  <- EDITING: Undo, Reset,
|  +----+ +----+    +----+   +----+ |     Release FAB (68dp), Hint
|  (RUNNING swaps to: [1x/2x] [■])  |
|  [gesture nav bar safe area]      |
+-----------------------------------+
```

## OVL-01: Pause Dialog & OVL-02: Results Sheet
```text
Pause (centered card)                 Results (lower 42% sheet)
+---------------------------------+   +---------------------------------+
|         (dimmed 3D view)        |   |   (blooming lotus basin still   |
|    +-----------------------+    |   |        visible above!)          |
|    |       PAUSED          |    |   +---------------------------------+
|    |  [     RESUME      ]  |    |   |       COURTYARD CLEARED         |
|    |  [     RESTART     ]  |    |   |        [o] [o] [ ]              |
|    |  [     LEVELS      ]  |    |   |    Moves: X  |  Par: Y [Seal]   |
|    |  [    SETTINGS     ]  |    |   |  [   NEXT   ] [R] [Levels]      |
|    +-----------------------+    |   +---------------------------------+
+---------------------------------+
```

## OVL-03: Settings · OVL-04: Credits · OVL-05: Confirm
```text
Settings Modal                        Credits & Licences (OVL-04)
+---------------------------------+   +---------------------------------+
|  [X]       SETTINGS             |   |  [<]  CREDITS & LICENCES        |
|  SFX Volume      [====o--]      |   |  Developer: Jaya Prakash Sahu   |
|  Ambient Volume  [===o---]      |   |  Engine: Godot 4.8 (MIT)        |
|  Haptics            [ ON ]      |   |  Fonts: Fraunces / Plus J. Sans |
|  Reduced Motion     [OFF ]      |   |  (SIL OFL 1.1)                  |
|  Graphics     [Bal | High]      |   |  Assets: Verified CC0 only      |
|  [ Credits & Licences      > ]  |   |  Privacy: 0 data / 0 internet   |
|  [ Reset All Progress!       ]  |   +---------------------------------+
+---------------------------------+
```
