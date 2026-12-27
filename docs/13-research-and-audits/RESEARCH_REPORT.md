# RESEARCH_REPORT.md — Rillstone: Android-First 3D Game Concept Discovery & Competitive Intelligence

**Prepared:** 27 December 2026 (Asia/Calcutta)  
**Target Platform:** Android-first, fully 3D, offline-first  
**Target Engine:** Godot Engine **4.8-stable** (released 10 December 2026), GDScript  
**Selected Winner:** **Rillstone** — 3D Multi-Tier Courtyard Channel & Kinetic Orb-Routing Puzzle  
**Final Recommendation:** **CONDITIONAL GO** (see Section 8 & `DECISIONS.md` for hardware-verification gates)

---

## 1. Research Methodology & Evidence Standards

All claims in this report follow these verification rules:
- Research executed on **27 December 2026**.
- Primary sources prioritised: official Godot documentation and release notes, Android Developers & Google Play Console Help documentation, official Google Play Store listings, Sensor Tower / AppsFlyer / GameAnalytics / Adjust data cited via dated industry reports, verified CC0 asset repositories, and open-source font repositories.
- **Event dates vs publication dates** are separated explicitly.
- **Facts, assumptions, estimates, and unknowns** are labelled clearly. No downloads, active users, revenue, retention, benchmarks, hardware specs, trademarks, or asset download statuses have been invented.
- When exact commercial data (e.g., unit revenue of an individual indie game or exact device specs of the developer's Vivo phone) is unavailable, it is marked **Unavailable / Unknown**.

---

## 2. Phase 0 — Development Environment Feasibility Audit

### 2.1 Developer Hardware & Constraints (Verified vs Unknown)

| Attribute | Status | Notes |
| --- | --- | --- |
| Primary dev device | Known (partial) | Android phone, **Vivo** brand, running **Android 15** |
| Exact Vivo model | **Unknown** | Must be confirmed in *Settings → About Phone* before locking renderer defaults |
| SoC / CPU / GPU | **Unknown** | Vivo Android 15 devices span entry-level MediaTek/Snapdragon chips up to flagship silicon; Vulkan capability and driver stability cannot be assumed |
| RAM / Free storage | **Unknown** | Recommend confirming ≥4 GB free storage for Godot editor + export templates + GABE Rootfs + project |
| Desktop / Laptop PC | None | Zero access to Windows, Linux, macOS, desktop GPU, or desktop Blender |
| Physical mouse / keyboard | None currently | Touch-only input on the phone screen |
| Paid tools / assets / cloud | Strictly prohibited | $0 development tooling budget; no paid plugins, APIs, cloud backends, or asset packs |

### 2.2 Godot Engine Verification (Official Sources, 27 Dec 2026)

- **Latest stable release:** **Godot 4.8-stable**, released **10 December 2026** (archive index checked 27 Dec 2026: [Godot download archive](https://godotengine.org/download/archive/), [Godot 4.8-stable page](https://godotengine.org/download/archive/4.8-stable/)).
- **Pre-release to avoid:** Godot `4.9-dev1` was released **23 December 2026** ([Dev snapshot: Godot 4.9 dev 1](https://godotengine.org/article/dev-snapshot-godot-4-9-dev-1/)). Per [Godot Release Policy](https://docs.godotengine.org/en/stable/about/release_policy.html), pre-release builds are unstable and **must not** be used for production.
- **License:** MIT License ([Godot License](https://godotengine.org/license/)). Commercial use permitted; requires including Godot's copyright/MIT notice in credits/documentation.
- **Key Godot 4.8 features directly relevant to Rillstone:**
  - Built-in **`Trail3D`** node (PR #117107) for smooth marble-orb light trails without plugins ([Godot 4.8 Release Notes](https://godotengine.org/releases/4.8/)).
  - **Automated Android & Java SDK Manager** + automatic Gradle build folder management (PR #121849).
  - **Texture mip-level streaming** on Forward+ and Mobile renderers (PR #113429) — optional, likely unnecessary for our tiny atlas/1K textures, but documented.
  - **VisualShader Node Groups** (PR #99404) for reusable shader subgraphs if needed.
  - Note: Godot 4.7 introduced built-in **`VirtualJoystick`** and **16 KB page size** support arrived in Godot 4.5+ (official release note event: 15 Sep 2025, [Godot 4.5 release notes](https://godotengine.org/releases/4.5/)).

### 2.3 On-Device Android Editor & Export Pipeline Feasibility

- **Can you develop & export APK/AAB entirely on Android without a PC?** **YES — with real UX friction.**
  - Official **Godot Engine 4 Android editor** (4.8, published 10 Dec 2026) runs on Android 5+ with OpenGL ES 3.0 minimum and Vulkan 1.0 recommended ([Download Godot 4 for Android](https://godotengine.org/download/android/)).
  - **GABE (Godot Android Build Environment)** reached **stable release on 2 June 2026** ([Creating games entirely on Android!](https://godotengine.org/article/gabe-stable-release/), [Gradle builds for Android docs](https://docs.godotengine.org/en/stable/tutorials/export/android_gradle_build.html)). GABE runs Gradle builds on-device to generate **Google Play-ready AABs** and Gradle APKs without a PC.
  - Non-Gradle pre-built APK exports have worked directly in the Android editor since Godot 4.4 (without GABE, OpenJDK, or Android SDK) for fast local sideload testing.
- **Known Limitations ([Using the Android editor docs](https://docs.godotengine.org/en/stable/tutorials/editor/using_the_android_editor.html)):**
  - Editor UX is **explicitly not optimised for phone touchscreens**; Godot strongly recommends a Bluetooth keyboard and mouse.
  - **No C#/Mono support** → **GDScript is mandatory.**
  - **No external script editors** inside the Android editor app.
  - **Forward+ renderer is not recommended** due to severe performance issues on mobile.
  - **PiP play window loses touch input** — always test gameplay fullscreen or via exported APK.
  - **All files access (`MANAGE_EXTERNAL_STORAGE`)** permission required; Android Go devices lack it (workaround: `Documents/` or `Downloads/`).
  - **Samsung keyboard bug** (use Gboard on affected devices; Vivo keyboard untested — flag as check item).
  - **AI coding agent workflow:** Arena Agent Mode writes/edits clean text-based `.gd`, `.tscn`, `.tres`, and `.json` files in a structured repository. Syncing files onto the Android device can use **Termux + Git** (official Godot doc recommendation) or cloud/local ZIP transfer (e.g., Google Drive). **Crucial implication:** Heavy manual 3D viewport editing on a phone touchscreen without a mouse is painful; therefore **code-driven / procedural modular scene assembly + simple glTF block placement + JSON level definitions** drastically increases feasibility!

### 2.4 Renderer Selection

| Renderer | Backend | Decision | Justification |
| --- | --- | --- | --- |
| **Forward+** | Vulkan / D3D12 / Metal | **REJECTED** | Explicitly discouraged on Android by Godot docs; high bandwidth & thermal cost |
| **Mobile** (`rendering_method.mobile = "mobile"`) | Vulkan 1.0+ (auto-fallback to GLES3 enabled) | **PRIMARY TARGET** (subject to Vivo benchmark gate) | Recommended default for 3D Android in [Godot 4.8 Renderers docs](https://docs.godotengine.org/en/4.8/tutorials/rendering/renderers.html); unlocks `Trail3D`, better PBR reflections, and cleaner shadows on Vulkan devices |
| **Compatibility** (`gl_compatibility`) | OpenGL ES 3.0 | **VERIFIED FALLBACK** | Widest hardware reach for budget/older Android GPUs without reliable Vulkan drivers; keep shaders GLES3-safe (`RENDER_METHOD` parity tested before M4!) |

### 2.5 Mandatory Feasibility Gate Verdict

An **Android-only, mouse-free, zero-PC workflow** passes **only** if the game:
1. Uses **GDScript only** (zero C#, zero native C++ compilation).
2. Builds 3D scenes **procedurally or from modular grid data (JSON → Godot nodes)** rather than requiring hundreds of hand-sculpted Blender meshes or fiddly touchscreen viewport sculpting.
3. Uses **deterministic grid-spline kinematics** instead of complex 3D rigid-body physics simulation or rigged multi-bone humanoid animation graphs.
4. Keeps assets **small, 1K/512px textures, CC0 `.glb`/`.gltf` + Godot primitive/CSG/ArrayMesh geometry**.
5. Has **zero mandatory backend, accounts, ads SDKs, or external native plugins** for v1.0.

---

## 3. Phase 1 — Global & Indian Mobile Gaming Market Research

### 3.1 Macro Market Context (2025–2026)

| Metric | Figure | Event Period | Source & Pub Date | Limitations |
| --- | --- | --- | --- | --- |
| Global gaming market total revenue | $188.8B (mobile = 49%, ahead of console $45.9B + PC $39.9B) | Full year 2025 | Newzoo via [Quantumrun](https://www.quantumrun.com/consulting/mobile-game-statistics/), pub 23 Feb 2026 | Secondary citation of Newzoo estimate |
| Global mobile gamers | ~3.0B (~83% of all gamers; +4.5% YoY) | 2025 | Newzoo via [Quantumrun](https://www.quantumrun.com/consulting/mobile-game-statistics/), pub 23 Feb 2026 | Estimate across all platforms |
| Global mobile game downloads | 50.4B (-7.2% YoY) | 2025 | Sensor Tower via [Quantumrun](https://www.quantumrun.com/consulting/mobile-game-statistics/), pub 23 Feb 2026 | App Store + Google Play only; excludes third-party Android stores |
| Global mobile game IAP revenue | $81.75B (top 1% publishers capture 92.5% of IAP & 79.8% of installs) | 2025 | Sensor Tower via [Quantumrun](https://www.quantumrun.com/consulting/mobile-game-statistics/), pub 23 Feb 2026 | Highlights extreme winner-take-all concentration at top |
| H1 2026 global IAP revenue | $39.8B (-2% YoY vs $40.6B); downloads 24B (-12% YoY) | H1 2026 | Sensor Tower H1 2026 Index via [Singular](https://www.singular.net/blog/top-mobile-games/), pub 15 Dec 2026 | Macro slowdown rewards focused, high-retention niches |
| H1 2026 genre IAP revenue | Strategy $9.3B; **Puzzle $8.1B (~+20% YoY)**; RPG $6.1B; Casino $5B | H1 2026 | Sensor Tower via [Singular](https://www.singular.net/blog/top-mobile-games/), pub 15 Dec 2026 | Global IAP; excludes ad revenue |
| H1 2026 hybridcasual vs midcore | Hybridcasual +23% to $2.4B; midcore -7% to ~$20.6B; casual ~$16.5B | H1 2026 | Sensor Tower via [Singular](https://www.singular.net/blog/top-mobile-games/), pub 15 Dec 2026 | Segment boundaries vary by analyst |
| Nov 2026 global downloads | 3.47B; **India #1 with 600M (17.3%)**, US 7.9%, Brazil 6.3% | Nov 2026 | Sensor Tower via [Singular](https://www.singular.net/blog/top-mobile-games/), pub 15 Dec 2026 | Single-month snapshot; third-party Android stores excluded |
| Top breakout 2026 puzzle hit | **Arrows Puzzle Escape** (Lessmore): **129.9M downloads (+626.2% YoY)** (#7 globally) | 1 Jan–12 Dec 2026 | Sensor Tower unified data via [Singular](https://www.singular.net/blog/top-mobile-games/), pub 15 Dec 2026 | Massive proof of demand for clean, no-timer spatial logic puzzles |

### 3.2 Indian Android Market Relevance

| Metric | Figure | Event Period | Source & Pub Date | Limitations |
| --- | --- | --- | --- | --- |
| India game downloads | **8.18B** in 2025 (-2.6% YoY; #1 globally) | 2025 | Sensor Tower State of Mobile 2026 via [Oneindia](https://www.oneindia.com/partner-content/india-mobile-gaming-market-value-beyond-downloads-growth-analysis-012-8114483.html), pub 10 Jun 2026 | Partner content citing Sensor Tower |
| India mobile game market outlook | $1.1B (2025) → $1.5B forecast (2026) → **$2.4B projected (2029)**; 600M+ players | 2025–2029F | MIXI / Naavik report via [PocketGamer.biz](https://www.pocketgamer.biz/indias-mobile-games-market-set-to-reach-24bn-by-2029/), pub 10 Jul 2026 | Forecast, not guaranteed actuals |
| India regulatory shift | **Promotion and Regulation of Online Gaming Act** enacted **22 Sep 2025**, banning real-money games (RMG) while encouraging casual/esports play | Sep 2025 | [PocketGamer.biz](https://www.pocketgamer.biz/indias-mobile-games-market-set-to-reach-24bn-by-2029/), pub 10 Jul 2026 | Shifts Indian attention toward clean, non-monetary casual/skill games |
| India puzzle monetisation note | Match-swap held 71% of India's $93M puzzle category revenue, but downloads **fell 18.7%** & engagement **fell 22.9%** in 2025 | 2025 | MIXI / Naavik via [PocketGamer.biz](https://www.pocketgamer.biz/indias-mobile-games-market-set-to-reach-24bn-by-2029/), pub 10 Jul 2026 | Opportunity: classic match-swap skews older/declining; fresh spatial logic puzzles can reach India's young Android majority! |
| India player demographics | 86% male, 77% aged 18–34; **Simulators (22%), Arcade (19%), Puzzle (16%)** lead downloads | Apr 2024–Mar 2025 | Sensor Tower via [GameDev Reports](https://gamedevreports.substack.com/p/sensor-tower-india-mobile-games-market), pub 30 Jun 2025 | Older 12-month window prior to RMG ban |
| **Retention Benchmarks — Puzzle vs Hypercasual (India Android)** | **Puzzle D1 = 32.55%, D7 = 11.17%** vs Hypercasual **D1 = 27.83%, D7 = 4.59%** | Q3 2026 | AppsFlyer via [Futigo](https://futigo.io/insights/mobile-game-retention-benchmarks-2026), pub 15 Nov 2026 | Paid-media cohorts (mean/median not stated); **2.4× higher D7 retention** for Puzzle vs Hypercasual! |
| **Retention Benchmarks — Global All-Genre Median** | D1 ~22%, D7 <4%, D30 0.68%–0.79% | CY 2025 (16,262 games) | GameAnalytics 2026 report via [Futigo](https://futigo.io/insights/mobile-game-retention-benchmarks-2026), pub 15 Nov 2026 | Includes long tail of small titles >1,000 MAU |

**Key Strategic Takeaway:** India leads the world in Android game downloads (600M in Nov 2026 alone) with constrained average storage/data/device hardware and massive post-RMG demand for free, clean, offline-capable games. Globally, **Puzzle** is the fastest-growing non-strategy major IAP genre (+~20% YoY in H1 2026) and enjoys **2.4× stronger Day-7 retention than Hypercasual on Indian Android**. Crucially, classic *match-swap* is declining in India (-18.7% downloads), while *spatial, tactile, no-timer logic puzzles* (*Arrows – Puzzle Escape*, +626.2%) are surging.

### 3.3 Orientation Evidence (Portrait vs Landscape)

- Steven Hoober's foundational field study (2013, UXmatters, cited via [GameDesign.gg](https://gamedesign.gg/articles/mobile-game-ux-design/)) established that phone users hold devices **49% one-handed, 36% cradled, and 15% two-handed**.
- Modern mobile UX guidance ([h-idris.com](https://h-idris.com/blog/mobile-game-ui-design.html), pub 7 Sep 2026; [Lounge Lizard](https://www.loungelizard.com/blog/3-ways-to-boost-your-mobile-game-ux/), pub 22 Jun 2026) confirms **portrait mode** is optimal for short, interruptible, one-handed tap-driven puzzles, lowers friction to start a session, and keeps primary controls in the lower thumb zone while avoiding notches/cutouts.
- Supporting *both* orientations costs roughly +33% extra UI/layout effort without clear benefit for a focused puzzle game.
- **Decision:** Lock **Rillstone** to **Portrait** (with responsive safe-area insets for notches, hole-punches, gesture bars, and tablets/foldables per Android 16 API 36 guidance).

---

## 4. Category Opportunity & Competitor Analysis

### 4.1 Broad Category Scan

| Category | Demand Signal | Competition Intensity | Offline Fit | Asset Burden (Android-Only) | Opportunity Summary |
| --- | --- | --- | --- | --- | --- |
| **3D Spatial / Diorama Puzzle** | High (`Arrows` +626%, `Mekorama` 1Cr+ IN, `MV` 4.9★) | Moderate (few clean sunlit free options) | **Excellent** | **Low–Medium** (modular blocks) | **STRONGEST GAP** — underserved between ad-heavy clones & paid $3.99–$4.99 titles |
| **3D Optical / Laser Mirror Puzzle** | Moderate | **Rising rapidly** (`Raywick`, `Refract`, `Prism Light Labyrinth` all launched Sep–Nov 2026!) | Excellent | Low | Commoditising quickly in late 2026; hard to differentiate visually |
| **3D Physics Marble Slope Runner** | Very High (`Going Balls` 100M+) | **Extreme** (thousands of clones) | Good | Low–Medium | Ad-hated leader, BUT reflex-runner genre has high churn & severe tuning burden |
| **Minimalist 3D City/Island Builder** | Moderate (`Townscaper` 100K+) | Low–Moderate | Excellent | Medium–High (many unique tiles) | Players love calm building but ask for **goals & variety** |
| **3D Turn-Based Stealth / Tactical** | Moderate–High (`Hitman GO`/`Lara Croft GO` 1M+ each, 4.6–4.7★) | Low (few modern free indie entries) | Excellent | Medium–High (rigged characters/AI) | Strong niche, harder on phone-only without desktop Blender |
| **Physics Tower / Cairn Arcade** | Moderate | Moderate–High | Excellent | Low | Fun juice, shallow mid-term retention vs logic puzzles |
| **3D Interlocking Disassembly** | Moderate (`Interlocked` 5M+, 4.4★) | Low | Excellent | **Very High** (custom non-clipping meshes) | Unmet content demand, **blocked** by Android-only modelling limits |
| **3D Time-Trial / Toy Racer** | Very High in India (driving sims 22% of installs) | High | Good | High (suspension, tracks, audio) | Too risky for solo Android-only v1 |
| **3D Atmospheric Glider Exploration** | Moderate | Low–Moderate | Good | Medium (world scale, draw calls) | Gorgeous, weaker repeat-loop & goal clarity |
| **3D Endless Stepping-Stone Hopper** | High (`Crossy Road` 100M+) | **Extreme** | Excellent | Low | Oversaturated clone territory |

### 4.2 Verified Google Play Competitor Matrix (Checked Dec 2026)

| Game & Developer | Play Listing URL | Install Range | Rating & Reviews | Last Updated | Monetisation | Key Positive Themes | Repeated Negative Themes / Unmet Needs |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **Mekorama** (Martin Magni) | [Google Play](https://play.google.com/store/apps/details?id=com.martinmagni.mekorama&hl=en_IN) | 1Cr+ (10M+ IN) | 4.4★ / 4.13L reviews (IN) | 28 Dec 2023 | Free, ads & optional IAP (note: older reviews/articles vary on ads; Play Store lists *Contains ads, IAP*) | Compact 3D dioramas, tiny install size, offline, charming style, level maker | Stale updates (3 yrs since Dec 2023), hidden interior tunnels force guesswork, basic official levels (per MiniReview) |
| **Monument Valley** (ustwo games) | [Google Play](https://play.google.com/store/apps/details?id=com.ustwo.monumentvalley&hl=en) | 5M+ | 4.9★ / 270K reviews | 12 Oct 2026 | Paid ($3.99 US) + expansions / Play Pass | Iconic minimalist sunlit geometry, serene audio, offline, ad-free | Upfront price barrier (especially price-sensitive India), finite campaign length |
| **Monument Valley 2** (ustwo games) | [Google Play](https://play.google.com/store/apps/details?id=com.ustwo.monumentvalley2&hl=en_US) | 1M+ | 4.9★ / 86.2K (US) / 4.5★ (UA) | 11 Oct 2026 | Paid ($3.99 US) / Play Pass | Gorgeous palette, calming wordless experience, offline | Shorter (~2.5 hr) & perceived easier than original |
| **Arrows – Puzzle Escape** (Lessmore GmbH) | [Google Play](https://play.google.com/store/apps/details?id=com.ecffri.arrows&hl=en_US) | 100M+ (129.9M unified 2026) | 4.7★ / 2.38M reviews | 16 Dec 2026 | Free, ads + IAP | Crisp spatial clarity, no timer, always solvable, offline | Visuals are flat/minimal 2D-abstract; occasional post-level progression freeze bugs reported |
| **Smash Hit** (Mediocre AB) | [Google Play](https://play.google.com/store/apps/details?id=com.mediocre.smashhit&hl=en_US) | 100M+ | 4.5★ / 4.62M reviews | 30 Nov 2026 | Free (no ads) + 1-time IAP for checkpoints | Audio-reactive 3D physics, timeless vibe, offline | **Free version does NOT save checkpoints/progress!** Huge player frustration |
| **Going Balls** (Supersonic Studios) | [Google Play](https://play.google.com/store/apps/details?id=com.pronetis.ironball2&hl=en_CA) | 100M+ | 4.2★ / 992K reviews | 17 Dec 2026 | Heavy ads + IAP | Smooth one-finger physics, short bursts | **Severe "ad purgatory"** (ads after every level, even when declining offers); no progress restore after reinstall |
| **Townscaper** (Raw Fury / Oskar Stålberg) | [Google Play](https://play.google.com/store/apps/details?id=com.OskarStalberg.Townscaper&hl=en_US) | 100K+ | 3.8★ (US) / 4.1★ (SG) / 3.74K | 29 Apr 2026 | Paid / Play Pass | Relaxing instant 3D architecture | **No goals/progression**, limited grid on Android, repetitive styles, fiddly long-press touch |
| **Interlocked** (Armor Games Studios) | [Google Play](https://play.google.com/store/apps/details?id=com.wecreatestuff.interlocked&hl=en_IN&gl=US) | 5M+ | 4.4★ / 110K reviews | 15 Feb 2024 | Free + ads | Clever 3D pull-apart spatial puzzles, offline, lightweight | **Fiddly rotation vs drag touch controls**, accidental camera moves, short content (~1.5 hrs) |
| **Lara Croft GO** (Deca Games) | [Google Play](https://play.google.com/store/apps/details?id=com.squareenixmontreal.lcgo&hl=en_US) | 1M+ | 4.7★ / 105K reviews | 3 Nov 2026 | Paid ($5.99 noted in Play cross-link) / Play Pass | Clean low-poly ruins, turn-based calm, offline, no tutorial bloat | Paid upfront + paid hints; some puzzles felt trial-and-error |
| **Hitman GO** (Deca Games) | [Google Play](https://play.google.com/store/apps/details?id=com.squareenixmontreal.hitmango&hl=en_US&gl=US) | 1M+ | 4.6★ / 100K reviews | 12 Jan 2026 | Paid ($5.99 cross-link) / Play Pass | Scale-model diorama art, offline, optional mastery goals | Missing turn counter UI, hard to track 100%ed levels |
| **Shadowmatic** (Triada Studio Games) | [Google Play](https://play.google.com/store/apps/details?id=com.triadastudio.shadowmatic&hl=bn&gl=US) | 1M+ | 4.6★ / 101K reviews | 15 Jul 2020 | Free 14-level trial + IAP / Play Pass | Stunning lighting, creative silhouette concept, offline | Stale (last updated Jul 2020), tedious micro-angle precision, paywall after 14 levels |
| **Vista Golf** (Shallot Games) | [Google Play](https://play.google.com/store/apps/details?id=com.sg.vistagolf&hl=en_US) | Unavailable in snippet | 3.8★ / 7.84K reviews | 15 Jun 2026 | Free + ads + IAP | Crisp drag-and-shoot, low-poly zen, offline | Hidden course sections obscure aiming; awkward camera zoom reset |
| **Raywick** (Mixinfire) | [Google Play](https://play.google.com/store/apps/details?id=com.raywick.game) | 0+ (new Nov 2026) | Unrated | 7 Nov 2026 | Free + ads + IAP | 3D laser/prism board, offline | New entrant in rapidly crowding optical puzzle subgenre |
| **Teeny Tiny Trains** (Short Circuit Studio) | [Google Play](https://play.google.com/store/apps/details?id=com.shortcircuitstudio.teenytinytrains&hl=en_US) | Unavailable in snippet | 4.4★ / 1.28K reviews | 1 Dec 2026 | Free trial / Play Pass + ads + IAP | Charming miniature railway art, level editor | **Fiddly 3D grid drawing on small screens**; reported progress reset bugs! |
| **Poly Bridge 3** (Dry Cactus) | [Google Play](https://play.google.com/store/apps/details?id=com.drycactus.polybridge3&hl=en_NZ) | 100K+ | 4.1★ / 387 reviews | 5 Oct 2025 | Paid / Play Pass | Satisfying engineering physics, offline | Millimetre-fiddly mobile touch controls; tiny buttons on phones |
| **Crossy Road** (Hipster Whale) | [Google Play](https://play.google.com/store/apps/details/Crossy+Road?id=com.yodo1.crossyroad&hl=en_ZA) | 100M+ | 4.4★ / 4.57M reviews | 2 Dec 2026 | Free + ads + IAP | Instant one-tap fun, offline, iconic voxel look | **Ad data bloat** (user reported 6 GB data in 3 days from ads!); extreme clone competition |

*(Limitations: Individual competitor revenue, DAU, and retention figures are proprietary and Unavailable. Play Store ratings/installs reflect regional snapshots fetched Dec 2026.)*

### 4.3 Specific Market White-Space Identified

Across 16 real competitors, **five player pain points recur relentlessly**:
1. **Ad Purgatory & Data Drain** (*Going Balls*, *Crossy Road*, *Bad Bridge*).
2. **Paywalled Saves / Checkpoints** (*Smash Hit* free mode deletes progress on close; *Monument Valley* costs $3.99 upfront).
3. **Hidden / Obscured 3D Geometry** (*Mekorama* blind tunnels, *Vista Golf* obscured holes).
4. **Fiddly 3D Touch Controls** (*Interlocked* camera-vs-piece conflict, *Poly Bridge* & *Teeny Tiny Trains* tiny/imprecise mobile drags).
5. **Stale Classics / Flat Visuals** (*Mekorama* un-updated since 2023; *Arrows – Puzzle Escape* huge demand yet purely 2D flat lines).

**The Opportunity:** A **free, 100% offline, zero-ad, portrait, sunlit 3D architectural diorama puzzle** with **zero blind tunnels**, **snap-crisp non-conflicting touch controls**, **deterministic solver-verified levels**, **generous local autosave**, and **optional mastery depth** (3 harmonic bronze chimes per courtyard).

---

## 5. Phase 2 — Ten Genuinely Distinct Candidate Concepts

*(Summary table below; full concept analyses follow.)*

| ID | Concept Name | Primary / Secondary Genre | Core Mechanic | Session Loop (5–15s / 1–5m / Long-Term) | Content Scope (v1) | Key Tech / Asset / Perf Risk |
| --- | --- | --- | --- | --- | --- | --- |
| **C1** | **Rillstone** | 3D Spatial Puzzle / Diorama Logic | Tap stone turntable blocks to rotate 90°, drag sliding blocks on visible brass rails, orbit empty sky; release a brass orb across **multi-tier open-arch viaducts**, counterweight drop-bridges, and bonus chime bells into a turquoise lotus basin | 5–15s: turn/slide tile, watch brass glint & path arrow. 1–5m: solve courtyard + launch orb + chase chimes. Long-term (v1.0 target, NOT built): 48 courtyards across 4 sunlit biomes, chapter stars, serene zen replay *(Vertical Slice = 3 levels only; daily remix excluded from v1.0)* | 4 sunlit palettes/themes, 0 rigged characters (orb hero), ~12 tile types, 48-level target (3 in Vertical Slice), **10 UI views (5 screens + 5 overlays/dialogs)**, ~14 SFX, 2 ambient loops | Low–Med risk; pure deterministic `OrbSimulator` (no rigid-body jitter); built from procedural meshes + optional cherry-picked CC0 assets |
| **C2** | **Prism Quay** | 3D Optical / Mirror Logic | Rotate brass mirrors, prisms & shutters on a harbour pier to route sunlight to buoy lanterns | 5–15s: click mirror & watch ray update. 1–5m: solve buoy colour mixes. Long-term: 40 piers, par moves | 1 harbour env, 0 chars, 8 optical props, 40 levels, 7 UI screens, ~10 SFX, 1 ambient loop | Crowded late-2026 niche (`Raywick`, `Refract`, `Prism Light Labyrinth`); weaker visual originality |
| **C3** | **Terrace Loom** | 3D Minimalist Strategy / Hex Tile-Stacker | Place modular 3D hex tiles (grove, cottage, canal, mill) on a floating island to meet adjacency score targets with a finite tile deck | 5–15s: rotate & drop hex tile. 1–5m: finish island target score. Long-term: 24 crafted goal islands + endless high-score seed | 1 sky biome (3 lighting moods), 0 chars, ~22 distinct hex meshes, 24 goal islands, 8 UI screens, ~12 SFX, 2 loops | Moderate art variety cost to make hex roofs/trees/bridges feel cohesive; closer to *Dorfromantik*/*Townscaper* |
| **C4** | **Lantern Watch** | 3D Turn-Based Stealth / Tactical | Move courier tile-by-tile in strict turn order dodging rotating guard lantern cones; toss pebbles to lure guards | 5–15s: swipe step & watch guards shift. 1–5m: clear rooftop courtyard. Long-term: 35 levels + ghost/no-alert medals | 2 garden/rooftop themes, 2 rigged characters (player + guard), ~6 animations, 35 levels, 8 UI screens, ~12 SFX | Needs humanoid rigs/animations & clear cone-projection shader on mobile; **feasibility penalty (-2.0)** |
| **C5** | **Cairnfall** | 3D Physics Arcade / Stacking | Orbit a monolith & drop/flick clay rings/blocks to stack balanced cairns or trigger clean collapses | 5–15s: align & release ring. 1–5m: clear wave height / target. Long-term: endless PB height + 20 challenge stacks | 2 desert/cliff lighting moods, 0 chars, ~10 primitive rings/slabs, 20 stacks + endless, 6 UI screens, ~10 SFX | Rigid-body physics jitter across variable Android frame rates; shallower mid-term puzzle retention (-0.5 penalty) |
| **C6** | **Tidefall** | 3D Physics Marble Slope Runner | Drag to steer a marble down suspended coastal viaducts dodging swinging hammers/pendulums | 5–15s: dodge gap/pendulum. 1–5m: beat course timer. Long-term: 30 courses + skin unlocks | 2 viaduct themes, 0 chars, ~12 obstacle pieces, 30 courses, 6 UI screens, ~10 SFX | Extreme *Going Balls* saturation; tough physics feel & reflex tuning on budget touchscreens (**-2.0 penalty**) |
| **C7** | **Windward Isles** | 3D Atmospheric Exploration / Glider | Pilot a paper/wood glider across floating sunlit islands using updrafts to ring sky chimes | 5–15s: bank left/right through thermal. 1–5m: awaken island chimes. Long-term: 6 sky archipelagos + time/chill runs | 6 small island clusters, 1 glider mesh, ~10 nature props, 7 UI screens, ~8 SFX, 2 ambient loops | Larger world draw-distance/LOD pressure; lower repeat-loop tension (**-2.0 penalty**) |
| **C8** | **Driftcart** | 3D Time-Trial Toy Racer | Drive a toy buggy around compact canyon/meadow loops against your local saved ghost replay | 5–15s: drift apex. 1–5m: shave 0.5s off gold medal. Long-term: 10 circuits, ghost medals, 3 buggies | 2 biomes, 10 circuits, 3 buggy meshes, 7 UI screens, engine synth + ~12 SFX | Vehicle physics + two-thumb landscape UX + track authoring on phone-only (**-4.0 penalty**) |
| **C9** | **Clockwork Crate** | 3D Interlocking Disassembly Puzzle | Orbit & slide interlocking wooden/brass blocks apart to expose an inner core | 5–15s: test piece slide. 1–5m: solve crate. Long-term: 25 crates | 1 workshop tabletop, ~25 custom interlocking mesh sets, 6 UI screens, ~10 SFX | **Severe blocker:** requires precision non-clipping custom 3D modelling (impossible without desktop Blender) + fiddly 3D drag vs orbit controls (**-6.0 penalty**) |
| **C10** | **Canopy Hop** | 3D Isometric Endless Hopper | One-tap hop across sinking river stones, moving lily pads & crumbling logs | 5–15s: time hop across gap. 1–5m: chase high score. Long-term: unlockable critters & biomes | 2 river palettes, ~3 voxel critters, ~8 hazard tiles, endless mode, 6 UI screens, ~10 SFX | Oversaturated *Crossy Road* territory; weak differentiation & low brand memorability |

---

## 6. Phase 3 — Strict Weighted Scoring & Ranking

### 6.1 Scoring Weights (Total = 100)
- **Demand** (Evidence of target audience demand): **15**
- **Diff** (Differentiation & competitive opportunity): **15**
- **Solo** (Solo-development feasibility on Android-only + AI agent): **15**
- **Perf** (Android technical performance feasibility): **10**
- **Assets** (Availability of suitable free legal CC0 assets): **10**
- **Offline** (Offline & no-backend compatibility): **10**
- **Gameplay** (Gameplay quality & replayability): **10**
- **Discovery** (Organic discovery & shareability potential): **10**
- **Visual** (Visual identity & brand potential): **5**

Formula: `Raw = Σ(Score_i × Weight_i / 10)` (each score 0–10); `Final = Raw − Feasibility Penalty`.  
All calculations verified programmatically via Python.

### 6.2 Complete Audited Ranked Table *(Updated 27 Dec 2026 — Double-Counted Penalties Removed!)*

> **Audit Correction:** Original table applied ad-hoc `-0.5` to `-6.0` feasibility penalties *on top of* the 15% `Solo` weight (**double-counting feasibility**) and scored `Demand = 9.0` for Rillstone using broad puzzle IAP / paid-media retention instead of direct concept evidence. Below are **unpenalised weighted scores**, **3-scenario sensitivity checks**, and a separate **Hard Feasibility Gate** *(analyst estimates, NOT objective demand measurements — full tier breakdown in `AUDIT_REPORT.md`)*.

| Rank | Concept | Dem (15) | Diff (15) | Solo (15) | Perf (10) | Asst (10) | Off (10) | Play (10) | Disc (10) | Vis (5) | **Baseline** | Market-Heavy | Feas-Heavy | Hard Feasibility Gate |
| :---: | --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | --- |
| **1** | **C1: Rillstone** | 7.0 | 7.0 | 8.5 | 8.5 | 8.0 | 10.0 | 8.0 | 7.5 | 8.5 | **80.00** | **77.00** | **82.00** | **CONDITIONAL (VS Gate)** |
| 2 | C3: Terrace Loom | 6.5 | 6.5 | 6.5 | 7.5 | 6.0 | 10.0 | 7.5 | 7.0 | 8.0 | **71.25** | 69.75 | 70.75 | CONDITIONAL (art load) |
| 3 | C4: Lantern Watch | 6.0 | 7.0 | 5.5 | 8.0 | 6.5 | 10.0 | 8.0 | 7.0 | 8.0 | **71.25** | 69.75 | 70.00 | AT RISK (rigging/anim) |
| 4 | C2: Prism Quay | 5.5 | 4.5 | 8.5 | 9.0 | 7.5 | 10.0 | 7.0 | 5.5 | 7.0 | **70.25** | 64.00 | 75.75 | CONDITIONAL (crowded) |
| 5 | C5: Cairnfall | 5.5 | 5.5 | 8.0 | 7.0 | 8.0 | 10.0 | 6.0 | 6.5 | 6.5 | **69.25** | 64.00 | 73.00 | CONDITIONAL (physics) |
| 6 | C7: Windward Isles | 5.5 | 7.0 | 5.5 | 6.0 | 7.5 | 10.0 | 6.0 | 7.5 | 8.5 | **68.25** | 65.75 | 67.50 | AT RISK (world scope) |
| 7 | C6: Tidefall | 7.5 | 3.5 | 6.5 | 6.5 | 8.5 | 10.0 | 6.0 | 7.0 | 6.0 | **67.25** | 63.75 | 69.25 | AT RISK (clones/phys) |
| 8 | C10: Canopy Hop | 6.5 | 2.5 | 8.5 | 8.5 | 8.5 | 10.0 | 5.5 | 5.0 | 5.5 | **66.50** | 59.25 | 73.75 | PASS (weak diff) |
| 9 | C8: Driftcart | 7.0 | 5.5 | 4.0 | 6.0 | 7.5 | 10.0 | 7.0 | 6.5 | 6.5 | **65.00** | 64.50 | 62.75 | **FAIL** (no-PC tracks) |
| 10 | C9: Clockwork Crate | 6.0 | 6.5 | 2.5 | 7.5 | 4.0 | 10.0 | 7.5 | 6.5 | 7.0 | **61.50** | 62.50 | 56.50 | **FAIL** (no Blender) |

### 6.3 Risk Register Across Top Candidates

- **Rillstone (C1) — Main risks:**
  - *Competitive weakness:* Path-routing puzzles exist historically (*Pipe Mania*, *Roll the Ball*, *Mekorama*). Must lean hard into **multi-tier open-arch 3D viaducts**, **counterweight drop-bridges**, **harmonic bronze chime mastery**, and **sunlit stepwell visual polish** so it never reads as a generic pipe clone.
  - *Development risk:* Level design quality — 48 levels must be genuinely clever and non-repetitive. Mitigated by writing an offline **GDScript solver/validator** and introducing 1 new mechanical element every 8–10 levels.
  - *Asset risk:* Mixing Kenney Marble Kit geometry with custom procedural sandstone blocks could look inconsistent unless unified via shared **ambientCG CC0 PBR materials** and consistent bevel/palette styling (explicitly solved in `ART_BIBLE.md`).
  - *Android performance risk:* Real-time shadows & water reflections on an unknown Vivo GPU. Mitigated by single directional light, baked-feel hemisphere ambient, opaque/stylised water shader, and Mobile→Compatibility parity testing.
  - *Reasons it could fail:* Weak early levels (too easy or confusing), sloppy hit-testing on small rotating tiles, or lack of organic showcase video reach.

### 6.4 Why Rillstone Wins — and Why Runner-Up *Terrace Loom* (C3) Lost

1. **Strongest evidence-to-feasibility ratio (still unvalidated directly!):** Broad Puzzle IAP grew ~20% YoY (H1 2026, $8.1B, Sensor Tower) and AppsFlyer Q3 2026 India *paid-media* Puzzle retention (`D7 11.17%` vs `4.59%` hypercasual) supports the *category* — **NOT** guaranteed organic demand for *Rillstone* itself, which has **zero** playtests or installs yet.
2. **Built for Android-only + AI coding agents:** Declarative JSON grids + pure `RefCounted` `OrbSimulator` + modular procedural 3D nodes allow Arena Agent Mode to write and mathematically validate levels without desktop Blender or rigid-body jitter.
3. **Why #2 *Terrace Loom* lost (`71.25` vs `80.00` Baseline; `+8.75` Base / `+7.25` Market / `+11.25` Feasibility):**
   - Higher art cohesion burden (needs 20+ visually distinct architectural/flora hex tiles that seamlessly border each other without visible seams on phone-only tooling).
   - Closer to established indie brands (*Dorfromantik*, *Townscaper*, *Teeny Tiny Town*).
   - Less satisfying "kinetic payoff moment" in a 5-second vertical social video compared to pressing **Release** and watching a gleaming brass orb spiral down multi-tier sunlit arches ringing a pentatonic chord before splashing into a lotus basin.

---

## 7. Name & Conflict Verification (`Rillstone`)

- **Final Recommended Name:** **Rillstone**  
- **Meaning:** *Rill* (a small carved stream/waterway channel) + *Stone* (architectural carved sandstone/travertine) — pronounceable globally, 2 syllables, evokes tactile architecture and flow without infringing on any genre cliché.
- **Alternative Names:** `Kundara`, `Suncarve`, `Chimecourt`.
- **Conflict Checks Performed (27 Dec 2026):**
  - *Rejected earlier candidate `Baori`*: Search uncovered two active 2026 GitHub projects already using `Baori` (`vbharadwaj2005/Baori` and `tusharch12/baori` released 23 Dec 2026) — excluded immediately!
  - `Rillstone` Google Play / Steam / itch.io / web search: **No exact game title match found** in retrieved results.
  - **Diligence caveat:** Phonetic/visual search returned **Ripstone** (Ripstone Games Ltd, UK console/PC publisher). While distinct in spelling, meaning, and product category, **this report does not constitute legal trademark clearance**. Before commercial filing or brand spend, run formal searches in the **USPTO TESS (Classes 9 & 41)** and **Indian IP India Trademark Registry (Classes 9 & 41)**, and check domain availability (`rillstone.app`, `rillstonegame.com`, etc.).

---

## 8. Final Go / No-Go Assessment *(Audited 27 Dec 2026)*

**Status: CONDITIONAL GO — VERTICAL SLICE ONLY (`VERTICAL_SLICE_GATE.md`)**

Full 48-level production is **NOT approved yet**. Complete `VERTICAL_SLICE_GATE.md` (12-step Android-only workflow test including GABE `#126048` export check + 3-level minimal playable prototype + 5–8 real user playtests) **first**:
1. Confirm exact Vivo Android 15 model, SoC/GPU, **physical RAM** (exclude Virtual RAM!), and free storage (≥5–6 GB recommended).
2. Confirm Godot 4.8 Android editor + **GABE v1.0.1+** install and actually write an exported signed APK/AAB (testing around `#126048 Permission denied`).
3. Measure both `Mobile` (Vulkan) and `Compatibility` (GLES3) renderers on real hardware — lock renderer strictly from measured numbers.
4. Validate **16 KB page alignment** on the final `.aab` via `bundletool dump config` (`PAGE_ALIGNMENT_16K`) + ELF check before any Play upload, and verify CC0 badges for `ambientBell.wav` / `Calm Loop` before bundling.
