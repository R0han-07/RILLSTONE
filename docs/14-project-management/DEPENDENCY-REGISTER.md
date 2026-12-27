# DEPENDENCY-REGISTER.md — External Tool, Engine, Asset & Policy Dependencies: Rillstone

**Developer:** Jaya Prakash Sahu · **Cost Rule:** $0 mandatory dev dependencies.

| ID | Dependency | Role | Current Version / Rule | Licence / Cost | Status | Fallback if Unavailable |
| --- | --- | --- | --- | --- | --- | --- |
| **DEP-01** | **Godot Engine 4 (Android Editor)** | Core engine + editor | `4.8-stable` (10 Dec 2026) | MIT / $0 | Verified online — NOT installed | Official APK download; pin 4.8-stable |
| **DEP-02** | **Godot 4.8 Android Export Templates** | APK/AAB packaging | Matching `4.8-stable` | MIT / $0 | NOT downloaded | Manual `.tpz` import |
| **DEP-03** | **GABE Companion App** | On-device Gradle builds | `v1.0.1` (24 Jun 2026) | GPL-2.0 (separate app) / $0 | Verified online — **#126048 OPEN** | Free GitHub Actions CI *(with user consent)* |
| **DEP-04** | **Termux + Git** | Phone-only version control & sync | Latest F-Droid / GitHub | GPL / $0 | Optional — NOT installed | Manual ZIP sync via Google Drive / Files |
| **DEP-05** | **Fraunces & Plus Jakarta Sans** | Display & UI typography | Static `.ttf` | SIL OFL 1.1 (`OFL.txt` verified 27 Dec 2026) / $0 | Licence verified — NOT downloaded | Godot default sans fallback in VS |
| **DEP-06** | **Kenney Kits (`marble`, `nature`, `ui`, `icons`, `impact`, `interface`)** | Optional v1.0 models/icons/SFX | v1.0–v2.0 | CC0 1.0 / $0 | Online verified — NOT downloaded | Procedural meshes / procedural tones |
| **DEP-07** | **ambientCG PBR Sets (`Travertine009` etc.)** | Surface maps | 1K-JPG downscaled `512px` | CC0 1.0 / $0 | Online verified — NOT downloaded | Procedural flat/noise `StandardMaterial3D` |
| **DEP-08** | **Poly Haven `courtyard` HDRI** | Subtle brass IBL | 1K `.hdr` → `512×256` | CC0 1.0 / $0 | Online policy verified — NOT downloaded | Procedural sky gradient only |
| **DEP-09** | **Freesound `#210428` & OGA `wind-chimes`** | Splash & ambient loop | FLAC/OGG → OGG | CC0 1.0 / $0 | Online verified — NOT downloaded | Exclude until downloaded & checked |
| **DEP-10** | **Freesound `#198416` & OGA `Calm Loop`** | Chime & calm bed | WAV / MP3 | **UNVERIFIED CC0** | **EXCLUDED until checked** | Procedural `AudioStreamGenerator` bell / Kenney ping |
| **DEP-11** | **Google Play API 36 & 16 KB Policy** | Play publishing rules | API 36 (31 Aug 2026); 16 KB (1 Feb 2027) | Mandatory for Play | Verified 27 Dec 2026 | Free direct APK / itch.io ($0) |
| **DEP-12** | **Google Play Developer Account** | Public Play Store | US$25 one-time + 12 testers / 14 days | **Optional publishing fee** | Not registered | Free itch.io / direct APK / limited ≤50 devices |
| **DEP-13** | **`bundletool`** | 16 KB AAB inspection | Official Android tool | Apache 2.0 / $0 | NOT installed | Play Console App Bundle Explorer / later PC |
| **DEP-14** | **Vivo Android 15 Physical Device** | Solo dev & primary test target | **Exact specs `UNKNOWN`** | Owned | **Awaiting specs** | Stop if below GLES3 / <3 GB free |
