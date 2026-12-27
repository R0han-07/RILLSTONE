# ART_BIBLE.md — Visual Identity & Art Direction: Rillstone

**Visual Direction:** **Warm Architectural Stylised 3D** — sunlit miniature courtyard dioramas carved from matte travertine, warm terracotta, brushed brass inlays, and luminous turquoise water, floating in soft atmospheric morning/midday/dusk/moonlight skies.

*(Explicitly NOT hyperrealistic PBR sludge, NOT dark neon laser grid, NOT noisy plastic hypercasual slop.)*

---

## 1. Visual Pillars

1. **Tactile Materiality:** Stone looks cool, dusty, and carved; brass gleams crisply at grazing angles; turquoise water shimmers softly without expensive real-time screen-space reflections.
2. **Instant Figure-Ground Readability:** Interactive rotatable/sliding blocks carry a clear **warm gilded brass trim/rail**, distinguishing them in <0.5s from matte cream fixed sandstone blocks.
3. **Zero Visual Clutter:** Rounded chamfers (`bevel` feel), generous open arches, clean soft shadows, and airy negative space around the floating diorama plinth.

---

## 2. Chapter Colour Palettes

### Chapter I — Morning Courtyard *(Primary Brand Palette)*
- **Primary Sandstone / Travertine:** `#E9DCC9` (albedo sunlit faces), `#CBB79C` (recessed sides)
- **Terracotta Accent (Spout, Arches, Trim):** `#C96F4E`
- **Brushed Brass (Interactive Rails, Rings, Orb):** `#D4A24C` (metallic `0.85`, roughness `0.28`)
- **Turquoise Basin Water:** `#2EA39D` (deep `#1A6D6C`, shallow foam `#7FD6CE`)
- **Lotus Blossom Accent:** `#E98EA2` / `#FBF5EE`
- **Sky Zenith → Horizon Gradient:** `#7BAFD4` → `#F4DFC4`
- **HUD Dark Ink (≥4.5:1 contrast):** `#2B2520` on `#FAF4EC` frosted pill cards

### Chapter II — Canal Terrace *(Crisp Midday)*
- Limestone `#EFECE4`, Cobalt Tile Accent `#3D6E96`, Polished Copper `#C87D55`, Water `#2F9EB8`, Sky `#5C9ED9` → `#DCEEF8`.

### Chapter III — Saffron Dusk *(Golden Hour)*
- Ochre Sandstone `#E3B98E`, Deep Plum Shadow `#5B455B`, Warm Gold `#E2AF4A`, Water `#2A7F8A`, Sky `#5C5D8A` → `#F0A475`.

### Chapter IV — Moonlit Stepwell *(Cool Lantern Night)*
- Cool Slate Stone `#8E95A6`, Warm Lantern Amber `#F2B857` (emissive accent only — no dynamic shadow-casting point lights!), Teal Pool `#1F727C`, Sky `#1D2742` → `#3C4B6E`.

---

## 3. Lighting, Shadows & Atmosphere (Mobile-Safe)

- **Lights:** Exactly **1 `DirectionalLight3D`** (warm sun key light, rotated ~45° azimuth / 52° elevation to cast crisp diagonal stepwell shadows into carved grooves).
- **Fill / Bounce:** `WorldEnvironment` with **procedural sky gradient** (optional downscaled `512×256` equirectangular bake from Poly Haven `1K .hdr` Courtyard HDRI for subtle brass reflection IBL only; skip HDRI entirely if APK impact > 1 MB!) + soft warm sky/ground ambient colour tint (`ambient_light_energy = 0.45`).
- **Forbidden Mobile Heavyweights:** NO `SDFGI`, NO `SSAO`, NO `SSR`, NO `VolumetricFog`, NO `Glow` bloom pass (fake subtle chime glow using additive billboard halo sprite instead!).
- **Atmospheric Depth:** Lightweight `fog_enabled` exponential distance haze matched to horizon colour (only affects distant background sky plinth/clouds, keeps diorama razor crisp).

---

## 4. Material Unification Strategy (Solving Mixed CC0 Assets!)

Even when combining modular pieces from **Kenney Marble Kit (CC0)** and **Godot procedural `ArrayMesh`/`BoxMesh` blocks**, **NEVER** leave default vertex-only toy colours next to detailed PBR maps!
- Strip/override default Kenney vertex colours with **6–8 shared `StandardMaterial3D` resources**:
  1. `mat_travertine.tres` — `ambientCG Travertine009` 512–1K JPG albedo tinted per chapter + subtle normal map (strength `0.45`).
  2. `mat_terracotta.tres` — `ambientCG Bricks008` / desaturated warm tint, roughness `0.85`, matte clay feel.
  3. `mat_marble_channel.tres` — `ambientCG Marble012` smooth interior trough (roughness `0.32`) so the path visually gleams inside matte carved stone!
  4. `mat_brass_interactive.tres` — `ambientCG Metal048A` (metallic `0.88`, roughness `0.26`) — unmistakable interactive cue!
  5. `mat_iron_locked.tres` — `ambientCG Metal055A` dark bronze/iron rivets for fixed blocks & gears.
  6. `mat_pool_tiles.tres` — `ambientCG Tiles020` cyan mosaic floor beneath water plane.
  7. `mat_water_stylized.tres` — Custom lightweight GLES3+Vulkan compatible **`spatial` shader ONLY** *(NOT `canvas_item`!)*: gentle sine ripple normals + shallow-edge alpha rim + animated subtle caustics pattern (no depth-texture refraction lag on low-end GLES3!).
  8. `mat_orb_hero.tres` — Mirror-warm gilded brass orb with subtle lapis-blue equatorial stripe band so rolling rotation is clearly visible!

---

## 5. Modular Block & Prop Design Guidelines

- **Grid Cell Footprint:** `2.0 m × 2.0 m` (`y_tier` step = `1.6 m`).
- **Trough Groove:** Width `0.70 m`, depth `0.28 m` — generous visual cradle for the **0.52 m diameter** Brass Orb.
- **Open-Arch Viaduct:** Side pillars thin (`0.22 m` wide) framing a `1.45 m` clear interior arch opening — guaranteed sightline!
- **Turntable Base:** Circular recessed brass compass ring seated `0.06 m` proud around the square slab so rotation affordance reads immediately without text.
- **Rail Slider:** Twin parallel brass bars sitting visibly inside a carved recess extending across all valid slide slots.
- **Bonus Bronze Chime:** Suspended gracefully from a slim brass arch above the track; subtle sinusoidal breeze sway; paired **colourblind geometric emblem** etched into the halo ring (`I`, `II`, `III` notches).
- **Foliage Props (sparingly):** Selected minimalist cypress/shrub tufts from **Kenney Nature Kit (CC0)** re-materialised in muted sage `#7A9471` / `#5E7858` on non-interactive outer plinth corners only — never blocking sightlines!

---

## 6. Animation & VFX Direction

- **Rotation Snap:** `0.18s` cubic ease-out + tiny `2°` overshoot settle for tactile stone-on-brass weight.
- **Rail Slide Snap:** Immediate 1:1 thumb tracking along rail, then `0.10s` snap settle to nearest slot.
- **Orb Trail:** Godot 4.8 **`Trail3D`** node attached to the orb emitting a delicate warm ivory/gold ribbon (`lifetime = 0.35s`, soft alpha fade) during runs! *(Official Godot 4.8 docs state `Trail3D` works across ALL renderers including `Compatibility`/GLES3 — unlike `GPUParticles3D` particle trails. Still verify visually on Vivo hardware!)*
- **Chime Impact:** Bell swings outward `24°` and damps over `0.9s`; expanding flat **alpha-blended `MeshInstance3D` quad ring** *(avoid `Decal` nodes due to conflicting Compatibility-renderer documentation!)* + 8 tiny spark particles.
- **Basin Victory:** Gentle turquoise concentric ripple ring expands; floating lotus bud unfolds its 6 low-poly petals over `0.65s`; 16 warm soft droplets arc up and vanish.
- **Ambient Life:** Slow-drifting sunlit dust/pollen motes (12 billboard quads max) + gentle drifting stylized low-poly horizon clouds far below the floating courtyard.

---

## 7. Branding & Launcher Icon Creative Briefs

### Three Logo Directions Considered
1. **Option A — Carved Sun-Chime Monogram *(Recommended Final Direction)*:** Wordmark **"RILLSTONE"** in softly serifed **Fraunces** (high-craft architectural warmth) paired with a minimalist geometric emblem: a rounded sandstone arch cradling a glowing brass orb above three cascading turquoise water ripples. Clean, timeless, works in monochrome & colour at small sizes.
2. **Option B — Isometric Tile Emblem:** Bold geometric sans wordmark beside a tiny axonometric carved corner block with a curved gold groove. Modern & literal, slightly busier at 48 px.
3. **Option C — Pure Calligraphic Inscription:** Minimal serif wordmark only over water-line flourish. Elegant, weaker as an icon symbol without companion graphic.

### Android Adaptive Launcher Icon Brief
- **Symbol (Central 66 dp safe circle):** Overhead 3/4 view of a single sculpted warm-terracotta arch ring, a gleaming **gold brass orb** curving along an inlaid ivory stone channel, dropping toward a **vibrant turquoise semicircle basin** — **ZERO text inside the icon!**
- **Foreground layer:** `108 × 108 dp` transparent PNG (`432 × 432 px` at xxxhdpi); artwork strictly inside central `72 × 72 dp` (`66 dp` diameter circle).
- **Background layer:** Full-bleed `108 × 108 dp` warm sunlit sky-cream to terracotta horizon gradient (`#F2E4CE → #D8A07A`).
- **Play Store listing icon:** `512 × 512 px`, 32-bit PNG, ≤1 MB, full-bleed square (**do NOT pre-round corners**).
- **Contrast check:** Tested at **48 × 48 px** against both light & dark Android launchers and circle/squircle/teardrop OEM masks.

### Additional Art-Generation Briefs (Reference Only — Not Runtime 3D Assets)
1. **Promotional Feature Graphic (1024 × 500 px):** Wide golden-hour angle of a three-tier floating travertine stepwell diorama; brass orb mid-cascade leaving a luminous trail across an open arch; turquoise lotus basin glowing below; crisp "RILLSTONE" Fraunces wordmark on left third.
2. **Environment Concept Sheet:** Four side-by-side mood panels for Morning Courtyard, Canal Terrace, Saffron Dusk, and Moonlit Stepwell establishing sun angle, shadow hue, and sky gradient transitions.
3. **UI Visual Reference:** Warm translucent cream card mockups (`#FAF4EC` @ 90% alpha, `16 dp` rounded corners, subtle `1 dp` brass hairline border), Fraunces headings, Plus Jakarta Sans labels, generous circular thumb FAB for Release.
*(Reminder: Generated 2D concept/promo images are reference/store art ONLY and must never be misrepresented as playable 3D meshes.)*
