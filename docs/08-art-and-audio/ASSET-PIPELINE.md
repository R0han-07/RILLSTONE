# ASSET-PIPELINE.md — Cherry-Picking, Import & Compression Pipeline: Rillstone

**Developer:** Jaya Prakash Sahu · **Status:** `0` external binaries downloaded/imported yet!

## 1. Strict Ingestion Workflow
1. **Licence Gate:** Verify exact asset page & licence (`ASSET_MANIFEST.md` & `LICENSES.md`). **NEVER** import `ambientBell.wav` (`#198416`) or `Calm Loop` without visually verifying CC0 badges first.
2. **Download to Scratch Folder (OUTSIDE `res://`):** Extract ZIP on phone → cherry-pick **only listed files** → delete unused 95% of pack immediately!
3. **Import Rules inside Godot 4.8:**
   - **Models (`.glb`):** Extract external materials OFF / override with `res://assets/materials/mat_*.tres`; disable physics auto-generation (use explicit clean `BoxShape3D` colliders).
   - **Textures (`.jpg`/`.png`):** Compress Mode = `VRAM Compressed` (`ETC2/ASTC` enabled in Android export), Mipmaps = `ON`, Max Size = `512` (or `1024` for hero travertine).
   - **Audio SFX (`.ogg`):** Trim leading/trailing silence, mono, `44.1 kHz`, Vorbis Q`4` (~20–35 KB per clip), Loop = `OFF`.
   - **Ambient Audio (`.ogg`):** Stereo, `96 kbps`, Loop = `ON`, trimmed seamless.
   - **Fonts (`.ttf`):** Bundle static weights only (`Fraunces SemiBold/Bold`, `Plus Jakarta Sans Regular/Medium/SemiBold`); enable `Subpixel/MSDF` cleanly in Godot 4.8 import & test readability on Vivo display!
4. **Naming & Folders:** Lowercase `snake_case`, no spaces, no leading `_` folders (Gradle exclusion rule!).
5. **Re-Verify APK Size:** Check `.import` footprint and exported APK size delta after every new asset batch.
