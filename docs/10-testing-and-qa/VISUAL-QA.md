# VISUAL-QA.md — Visual & Responsive UI QA Specification: Rillstone

**Developer:** Jaya Prakash Sahu · **Status:** `NOT TESTED` *(Zero screenshots exist — never fabricate screenshot results!)*

| Check ID | Area | Verification Procedure | Pass Criterion | Status |
| --- | --- | --- | --- | :---: |
| **VQA-01** | Aspect Ratios | Resize/test across `16:9` (`720×1280`), `20:9` (`1080×2400`), `21:9`, and foldable/tablet width (`≥600 dp`) | Zero letterboxing bars; cards clamp `<= 560 dp` centered; diorama fills cleanly | NOT TESTED |
| **VQA-02** | Densities & Font Scaling | Check `mdpi`/`hdpi`/`xxhdpi`/`xxxhdpi` (`2×`–`3.5×` density) | Sharp text; no blurry bitmap UI; tabular numerals aligned | NOT TESTED |
| **VQA-03** | Safe Areas & Cutouts | Inspect hole-punch notch, status bar, bottom gesture pill | `>= 16 dp` margin inside `get_display_safe_area()`; 0 occluded buttons | NOT TESTED |
| **VQA-04** | Text Overflow & Clipping | Check long labels & recovery banner on narrow `360 dp` width | Clean wrap, zero truncation/overlap | NOT TESTED |
| **VQA-05** | Touch Target Sizes | Measure rendered bounds of every button/card | Every button ≥ `48 dp` (`96 px` @ `720w`); FAB `68 dp`; cards ≥ `88 dp` | NOT TESTED |
| **VQA-06** | Camera Framing | Load smallest (`3×3`) & largest (`6×5` 3-tier) dioramas | Full puzzle visible inside middle `65%` unobstructed zone from Hero Angle | NOT TESTED |
| **VQA-07** | Contrast & Grayscale | Convert real gameplay + UI captures to grayscale | `ink_primary` `>11:1`, `ink_secondary` `>5.6:1`; all linked emblems distinct | NOT TESTED |
| **VQA-08** | Modal / Results Framing | Open `OVL-01`, `OVL-02`, `OVL-03`, `OVL-04`, `OVL-05` | Results sheet keeps blooming basin visible above lower `42%`; crisp scrim | NOT TESTED |
| **VQA-09** | Renderer Visual Parity | Compare `mobile` (Vulkan) vs `gl_compatibility` (GLES3) on same level | Consistent palette warmth, shadows, water readability, zero black glitches | NOT TESTED |
| **VQA-10** | Visual Regression | Store baseline real screenshots per major milestone & compare side-by-side after shader/UI edits | No unintended layout shifts, z-fighting, or missing textures | NOT TESTED |
