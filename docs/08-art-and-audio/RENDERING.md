# RENDERING.md — Lighting, Shaders, Camera & Mobile vs Compatibility Spec: Rillstone

**Developer:** Jaya Prakash Sahu · **Renderer Lock Status:** `UNDECIDED — pending physical Vivo benchmark (W-06 / M1)`.

## 1. Camera & Lighting Rig
- **Camera:** Perspective `FOV = 34°`, near `0.5 m`, far `120.0 m`, default Hero Angle `yaw = 35°, pitch = 42°`, pitch clamp `[22°, 62°]`, auto-framed from courtyard AABB with portrait safe-area offset.
- **Lights:** Exactly **1 `DirectionalLight3D`** (sun key light, azimuth `45°`, elevation `52°`, soft shadow PCF low). **ZERO shadow-casting `OmniLight3D`/`SpotLight3D`!** (Chapter IV lanterns use emissive surfaces + additive billboard sprite.)
- **Environment:** Procedural vertical gradient sky (`Sky` material) + optional downscaled `512×256` equirectangular bake from Poly Haven `1K .hdr` Courtyard HDRI for subtle brass specular glint only. Exponential distance fog matched to horizon hue.

## 2. Mobile (`Vulkan`) vs Compatibility (`GLES3`) Parity Matrix
| Feature / Effect | Essential? | `mobile` (Vulkan) | `gl_compatibility` (GLES3) | Cost | Fallback & Test Method |
| --- | :---: | --- | --- | :---: | --- |
| Core 3D geometry & PBR albedo/normal/rough | **Yes** | Full R10G10B10A2 linear | sRGB single-pass forward | Low | Adjust chapter sun/ambient tint slightly for sRGB parity! |
| 1 `DirectionalLight3D` shadow (`1024`) | **Yes** | Crisp PCF soft | Supported (1 dir shadow) | Med | `512` map or tighter `max_distance=30m` on budget |
| `mat_water_stylized` (`spatial` shader) | **Yes** | Animated UV sine + Fresnel rim | Identical (`NO SCREEN/DEPTH TEXTURE!`) | Low | Solid turquoise shimmer if shader compile issue |
| `Trail3D` ribbon (Godot 4.8) | Optional | Supported | **Docs state supported on ALL renderers** | Low | Disable or swap simple quad strip if Vivo artifact |
| `Decal` nodes | **NO — BANNED** | Supported | **Conflicting official docs!** | — | Use flat alpha-blended `MeshInstance3D` quad ring! |
| `Glow` / `SSAO` / `SSR` / `SDFGI` / `VolumetricFog` | **NO — BANNED** | OFF | Unsupported / heavy | High | Fake chime halo with additive billboard quad |
| `2× MSAA` | Optional | Low–Med | Off on `Balanced` | Med | `Balanced` preset sets MSAA = `0` |
| `GPUParticles3D` (max 32–48 total) | Optional | Supported | Supported (simple unshaded/alpha) | Low | Off under `Reduced Motion` |

**Core Identity Guarantee:** Turning OFF every optional effect (`Trail3D`, particles, MSAA, HDRI) **still preserves** warm travertine, brass rings, turquoise pool, sunlit shadows, and razor-clear puzzle readability!
