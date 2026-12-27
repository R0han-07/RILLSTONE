# ARCHITECTURE.md — High-Level Godot 4.8 Architecture: Rillstone

**Developer:** Jaya Prakash Sahu · **Companion:** `TECHNICAL_DESIGN.md` (concrete paths/settings)  
**Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`)

## 1. Layered Architectural Principle
Rillstone strictly separates **pure logic**, **local persistence**, **presentation/audio/VFX**, and **UI routing** so `LevelSolver.gd` runs headless with zero scene dependencies and Android builds remain clean and maintainable on phone-only tooling.

```mermaid
flowchart TB
    subgraph UI[UI & Navigation Layer]
        Router[SceneRouter Autoload]
        Screens[SCREENS: SCR-01..05, OVL-01..05]
        Safe[SafeAreaPadding]
    end
    subgraph Input[Input Layer]
        Touch[TouchInputRouter]
        Back[OS Back: NOTIFICATION_WM_GO_BACK_REQUEST]
    end
    subgraph Core[Pure Logic Layer — Zero Scene/Audio/VFX Refs!]
        State[GameState Autoload]
        Data[LevelData Parser]
        Sim[OrbSimulator RefCounted]
        Solver[LevelSolver Headless Tool]
    end
    subgraph Pres[3D Presentation & Feedback Layer]
        Builder[LevelBuilder]
        Tiles[TileController Nodes]
        Cam[CameraRig]
        Play[OrbPlaybackController]
        Prev[PreviewTracer]
        Audio[AudioManager]
        Hapt[HapticManager]
        VFX[VfxPool]
    end
    subgraph Persist[Local Offline Persistence]
        Save[SaveManager Atomic JSON]
        Files[(user://save_v1.json + .bak)]
        Levels[(res://data/levels/*.json)]
    end

    Levels --> Data --> Builder
    Data --> Sim
    Solver --> Data
    Solver --> Sim
    Touch --> Tiles
    Touch --> Cam
    Back --> Router
    Tiles --> State
    Tiles --> Sim
    Sim --> Play
    Sim --> Prev
    Play --> Audio
    Play --> Hapt
    Play --> VFX
    Play --> State
    State --> Save --> Files
    Screens --> Router
    Screens --> State
```

## 2. Scene Tree Ownership
- **Persistent Root (`main_app.tscn`):** Hosts `SceneHost`, `TransitionOverlay` (`ColorRect`), and `GlobalBanner` (corrupt-save notice).
- **Autoload Singletons (4 only — no bloat!):** `GameState`, `SaveManager`, `AudioManager`, `SceneRouter` *(optional `HapticManager` helper folded into `AudioManager` or tiny standalone utility)*.
- **Persistent World (`courtyard_world.tscn`):** Reused across levels (1 `DirectionalLight3D`, `WorldEnvironment`, `CameraRig`, `GridContainer3D` swapped per level `<100 ms`).

## 3. Error Handling & Boundary Rules
- Pure core returns explicit status enums/codes (`ERR_*`); NEVER crashes on malformed JSON or missing optional audio.
- UI never mutates `TileController` directly — emits intent signals handled by gameplay controller.
- Zero singletons queried from `OrbSimulator.gd` or `LevelSolver.gd`.
