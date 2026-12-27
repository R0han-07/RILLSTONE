# APP-FLOW.md — Navigation & State-Machine Diagrams: Rillstone

**Developer:** Jaya Prakash Sahu · **Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`)

## 1. Screen & Overlay Navigation Graph

```mermaid
flowchart TD
    Boot[SCR-01: Boot / Splash] -->|World Ready| Title[SCR-02: Title Screen — Live 3D]
    Title -->|PLAY / CONTINUE| Gameplay[SCR-05: Gameplay Screen & HUD]
    Title -->|CHAPTERS| Chapters[SCR-03: Chapter Select]
    Title -->|Gear Icon| Settings[OVL-03: Settings Modal]
    Title -->|OS Back| ConfirmExit[OVL-05: Exit Confirm]
    ConfirmExit -->|Cancel| Title
    ConfirmExit -->|Confirm| Quit([Exit App])

    Chapters -->|Unlocked Chapter| Levels[SCR-04: Level Select]
    Chapters -->|Back| Title
    Levels -->|Unlocked Level| Gameplay
    Levels -->|Back| Chapters

    Gameplay -->|Pause / OS Back / App Pause| Pause[OVL-01: Pause Dialog]
    Pause -->|Resume / OS Back| Gameplay
    Pause -->|Restart| Gameplay
    Pause -->|Levels| Levels
    Pause -->|Settings| Settings

    Gameplay -->|Orb Hits Basin = WON| Results[OVL-02: Results Bottom Sheet]
    Results -->|Next Level| Gameplay
    Results -->|Replay| Gameplay
    Results -->|Levels / OS Back| Levels

    Settings -->|Credits & Licences| Credits[OVL-04: Credits & Licences]
    Credits -->|Back| Settings
    Settings -->|Reset Progress| ConfirmReset[OVL-05: Reset Confirm]
    ConfirmReset -->|Cancel| Settings
    ConfirmReset -->|Confirm Wipe| Title
    Settings -->|Back| Title
```

*(In the 3-level Vertical Slice, `SCR-03` Chapter Select is bypassed: `SCR-02` → `SCR-04` shows `vs_01`, `vs_02`, `vs_03` directly.)*

## 2. Gameplay App-Phase State Machine (`GameState.gd`)

```mermaid
stateDiagram-v2
    [*] --> BOOT
    BOOT --> TITLE : resources ready
    TITLE --> SELECT : open chapters/levels
    TITLE --> EDITING : play / continue
    SELECT --> TITLE : back
    SELECT --> EDITING : level loaded

    EDITING --> RUNNING : release orb
    EDITING --> PAUSED : pause / back / OS pause
    EDITING --> EDITING : rotate / slide / undo / reset

    RUNNING --> WON : SimTrace ends WON
    RUNNING --> BLOCKED : SimTrace ends BLOCKED or CYCLE
    RUNNING --> EDITING : manual Stop / Recall
    RUNNING --> PAUSED : pause / back / OS pause

    BLOCKED --> EDITING : auto-recall or manual tap

    WON --> EDITING : next / replay
    WON --> SELECT : levels / back

    PAUSED --> EDITING : resume (from editing/blocked)
    PAUSED --> RUNNING : resume (from running)
    PAUSED --> SELECT : levels
```

## 3. Pure Simulation vs Presentation Data Flow

```mermaid
flowchart LR
    Touch[TouchInputRouter] -->|Tap / Slide| Tile[TileController]
    Tile -->|Pure Grid State Snapshot| Sim[OrbSimulator RefCounted]
    Tile -->|3-Hop Query| Preview[PreviewTracer]
    Preview --> Sim
    Sim -->|Immutable SimTrace| Play[OrbPlaybackController Node3D]
    Play -->|Events: chime / splash / blocked| Audio[AudioManager]
    Play -->|Events: chime / splash / blocked| VFX[VfxPool]
    Play -->|Events: tap / chime / won| Haptic[HapticManager]
    Play -->|WON Only| Save[SaveManager JSON Atomic]
```
