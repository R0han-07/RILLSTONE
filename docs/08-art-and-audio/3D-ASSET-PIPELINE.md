# 3D-ASSET-PIPELINE.md — Complete 3D Modelling, PBR & Procedural Asset Spec: Rillstone

**Developer:** Jaya Prakash Sahu · **Constraint:** **NO desktop Blender assumed!** Pipeline prioritizes **Godot procedural `ArrayMesh`/primitive assemblies** + selective cherry-picked CC0 `.glb` imports (`Kenney Marble Kit` / `Nature Kit`).  
**Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`).

## 1. Real-World Unit, Origin & Naming Standards
- **Units:** `1.0 unit = 1.0 m`; **Grid cell = `2.0 m × 2.0 m`**; **Vertical tier step = `1.6 m`**; **Trough width = `0.70 m`**, depth `0.28 m`; **Orb radius = `0.26 m` (`0.52 m` dia)**.
- **Origin / Pivot:** Centered horizontally at `(0, 0, 0)` on the **bottom resting plane** of each tile so `position = Vector3(x*2.0, y*1.6, z*2.0)` seats perfectly flush with zero offsets!
- **Rotation convention:** `local_port 0 (NORTH)` faces **`-Z`**.
- **Naming:** `mesh_<category>_<name>.tres` / `mat_<material>.tres` / `tile_<type>.tscn` (snake_case; never leading `_`).

## 2. Per-Object Topology & Triangle Budgets
| Asset | Source Strategy | Target Tris | Collision | Static / Dynamic | Material Slot(s) |
| --- | --- | :---: | --- | :---: | --- |
| **Travertine base / channel block** | Procedural bevelled `ArrayMesh` or `BoxMesh` assembly | `120–350` | Box `StaticBody3D` Layer 1 (rotatable/rail) | Static / Tween-rotated | `mat_travertine`, `mat_marble_channel` |
| **Brass turntable ring** | `TorusMesh` / chamfered ring (`24–32` radial segs) | `180–320` | Part of tile box | Moves with tile | `mat_brass_interactive` |
| **Brass orb (`orb_actor`)** | `SphereMesh` (`20×12` segs) + equatorial lapis stripe UV | `~440` | **NONE** (deterministic!) | Dynamic visual only | `mat_orb_hero` |
| **Open-arch viaduct / pillars** | Procedural extruded arch + `0.22 m` side columns (`1.45 m` clear opening) | `250–600` | Box Layer 1 | Static | `mat_travertine`, `mat_terracotta` |
| **Chute drop ramp** | Procedural sloped channel + chevron inlay | `180–350` | Box Layer 1 | Static | `mat_marble_channel`, `mat_brass_interactive` |
| **Lotus basin & petals** | Procedural square pool rim + water quad + `6` low-poly curved petals | `300–650` | Box Layer 1 | Petals animate on `WON` | `mat_pool_tiles`, `mat_water_stylized`, `mat_lotus` |
| **Hanging chime bell** | `Lathe` / `CylinderMesh` bell + slim brass arch + flat alpha ring quad | `180–320` | **NONE** | Gentle breeze sway | `mat_brass_interactive` |
| **Plinth flora accents** *(v1.0)* | Cherry-picked Kenney `Nature Kit` (4–6 shrubs/cypress/rocks) | `80–250` each | **NONE** | Static | Overridden sage `StandardMaterial3D` |

## 3. UVs, Textures, PBR & Draw-Call Rules
- **Total scene ceiling:** `≤ 25,000 tris` visible, `≤ 45 draw calls` (`ANDROID_PERFORMANCE.md`).
- **Shared materials (`6–8` max):** Override imported Kenney vertex colours using shared `mat_*.tres` resources so batching stays high and art feels cohesive!
- **PBR workflow:** `Albedo` (sRGB), `Roughness` (linear), `NormalGL` (linear, strength `0.45`), `Metallic` scalar (`0.85–0.88` on brass, `0.0` on stone). **Omit Displacement maps on mobile!**
- **Texture resolution:** `512×512` default (`1024×1024` max on hero travertine only if Vivo VRAM budget allows); **VRAM Compressed (ETC2/ASTC)** with mipmaps ON.
- **Transparency:** Opaque for all stone, sky, plinth, and clouds; alpha blend strictly limited to water plane, chime flat ring quad, preview arc, and tiny pollen motes.
- **LOD & Occlusion:** Compact single-diorama camera view requires **no complex multi-level LOD** (keep base meshes clean and lean!).
