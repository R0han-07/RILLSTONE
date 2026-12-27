# ANDROID_PERFORMANCE.md — Optimisation & Performance Specification: Rillstone

**Important:** No benchmark numbers below are claimed as measured results. All figures are **conservative engineering budgets / design targets** that **must be measured on physical Android hardware** (including the developer's Vivo Android 15 device once exact model/SoC/RAM are confirmed).

---

## 1. Renderer Strategy

- **Primary:** Godot 4.8 **`mobile` renderer** (Vulkan 1.0+).
- **Fallback:** Godot 4.8 **`gl_compatibility` renderer** (OpenGL ES 3.0) with `rendering/rendering_device/fallback_to_opengl3 = true`.
- **Rejected:** `forward_plus` (excessive GPU bandwidth & thermal throttling on Android).
- **Mandatory Parity Gate (Milestone 1):** Test the greybox diorama under **both** `mobile` and `gl_compatibility` on the actual Vivo Android 15 device. If Vulkan exhibits visual artifacts, black frames, or worse frame pacing than GLES3, lock `gl_compatibility` as default!

---

## 2. Target Hardware Profiles

| Tier | Representative Hardware Profile | Target Frame Rate | Quality Preset | Notes |
| --- | --- | :---: | :---: | --- |
| **Low-End / Budget** | Android 8–12, 3–4 GB RAM, entry MediaTek/Snapdragon GPU, GLES3 / limited Vulkan | Steady **30 FPS** (locked `Engine.max_fps = 30` option if drops occur) | **Balanced** (shadows 512–1024, MSAA OFF, reduced motes) | Common across Indian budget Android segment |
| **Mid-Range (Primary Target)** | Android 13–16, 6–8 GB RAM, modern Vulkan 1.1+ mobile GPU (e.g., Vivo T/Y/V/iQOO mid-range class) | Target **60 FPS** | **Balanced** or **High** | Primary test baseline *(exact dev Vivo specs unknown!)* |
| **High-End / Foldable** | Flagship Snapdragon/Dimensity, 8–16 GB RAM, high-refresh OLED | **60 FPS cap** (saves battery vs 120 Hz!) | **High** (shadows 2048, 2× MSAA) | Avoid draining battery unnecessarily on a calm puzzle |

---

## 3. Strict Resource Budgets (Per Active Courtyard)

| Metric | Budget Ceiling (Design Target) | Strategy |
| --- | :---: | --- |
| **Total triangles visible** | **≤ 25,000 tris** (typical: 8k–15k) | Compact `3×3` to `6×5` grids, simple bevels, no high-poly sculpts |
| **Draw calls** | **≤ 45 draw calls** (typical: 18–35) | Only **6–8 shared `StandardMaterial3D` resources** across entire diorama |
| **Active dynamic lights** | **1 `DirectionalLight3D`** (0 dynamic shadow point lights) | Use emissive materials/billboard sprites for Chapter IV lanterns! |
| **Directional shadow map** | `1024×1024` (Balanced) / `2048×2048` (High) | Tighten shadow `max_distance` tightly around diorama AABB (`~30 m`) for razor-sharp shadows! |
| **VRAM (Textures)** | **≤ 24 MB** compressed | 512–1024 px max texture dimensions, ETC2/ASTC VRAM compression, mipmaps ON, NO 4K maps |
| **HDRI size** | **1K `.hdr`** max | Downscale / pre-convolve for subtle brass reflection IBL only |
| **Physics bodies** | Static pickable `Area3D` / `StaticBody3D` boxes ONLY | **ZERO `RigidBody3D` simulation** (deterministic spline orb!) |
| **Particles (`GPUParticles3D`)** | Max **32–48 active particles** total on screen | Simple low-overdraw billboard quads; respect Reduced Motion toggle |
| **Runtime RAM footprint** | Target **≤ 250–350 MB** PSS *(to measure)* | Only 1 active courtyard loaded at a time; cherry-picked audio/textures |
| **APK / AAB installed size** | Target **≤ 55–80 MB** *(to measure)* | `arm64-v8a`, stripped unused kit files, mono OGG SFX |

---

## 4. Battery, Thermal & Loading Best Practices

- **No expensive fullscreen post-processing:** Disable `Glow`, `SSAO`, `SSR`, `SDFGI`, `Depth of Field`, `VolumetricFog`.
- **Single-pass stylized water shader:** Use animated UV sine ripples + vertex tint + simple Fresnel rim; avoid `SCREEN_TEXTURE` / `DEPTH_TEXTURE` refraction reads that stall tile-based mobile GPUs (Mali/Adreno/PowerVR).
- **Avoid transparency overdraw:** Keep sky, plinth, stone blocks, and distant clouds **opaque**; limit alpha blending strictly to lotus splash, chime halo, preview dotted line, and tiny pollen motes.
- **Cap framerate at 60 FPS** (`application/run/max_fps = 60`): prevents 120 Hz phones from running needlessly hot during calm puzzle thinking.
- **Fast level switching:** Reuse the persistent `courtyard_world.tscn` lighting rig & `CameraRig` across all 48 levels — only clear and rebuild `GridContainer3D` child tiles (`< 100 ms` target swap).
- **Garbage/allocation hygiene:** Zero `Array`/`Dictionary` allocations inside `_process()` during idle/run loops.

---

## 5. Physical Device Test Matrix (Awaiting Execution)

| Test Category | Measurement Method | Pass Criterion | Status |
| --- | --- | --- | --- |
| **Cold boot time** | Stopwatch from launcher tap → interactive Title | ≤ 3.0s warm-cached target (cold first-launch shader compile logged separately!) | Not run |
| Frame pacing (idle edit + orb run) | Godot built-in profiler / Perfetto / on-screen FPS overlay | Stable ≥ 55–60 FPS (mid) / ≥ 30 FPS (budget); no >50 ms hitches | Not run |
| Sustained thermal session | 20 consecutive minutes playing Ch. III–IV | Comfortable phone temperature; no severe FPS drop/throttle | Not run |
| Touch latency & disambiguation | 50 rapid tap-rotates + 50 drags starting on tiles | 0 missed taps, 0 accidental rotates during orbit | Not run |
| Memory leak check | Cycle load/reset across 20 levels continuously | Flat RSS/VRAM growth (no climb > 15 MB) | Not run |
| Screen sizes & aspect ratios | `16:9`, `20:9`, hole-punch cutout, gesture bar, tablet/foldable (`≥600dp`) | No clipped buttons; diorama cleanly centered | Not run |
| Background / Resume / Calls | Switch apps, lock screen, trigger airplane mode mid-run | Clean resume with intact board state & audio | Not run |
| **16 KB AAB Alignment** | `bundletool dump config --bundle=<app>.aab \| grep alignment` + ELF check on extracted `.so` | `PAGE_ALIGNMENT_16K` & 16 KB ELF LOAD alignment (NOT APK-only `zipalign`!) | Not run |
