# BUILD_AND_RELEASE.md — Android Export, Signing & Distribution Guide: Rillstone

**Verified Against Official Documentation:** 27 December 2026  
**Engine:** Godot Engine **4.8-stable** (Android Editor + GABE)  
**Developer:** Jaya Prakash Sahu · **Minimal Permissions:** `INTERNET = OFF`, `VIBRATE = ON` *(only if optional haptics enabled — verified via Godot `Input.vibrate_handheld()` docs!)*

---

## 1. Cost Separation (Development vs Publishing)

| Cost Category | Item | Cost | Mandatory? |
| --- | --- | :---: | --- |
| **Development Tools** | Godot 4.8-stable (Android + Desktop), GABE, Arena Agent Mode, Termux + Git | **$0** | Yes |
| **Assets & Fonts** | Kenney CC0, ambientCG CC0, Poly Haven CC0, OpenGameArt/Freesound CC0, Google Fonts OFL | **$0** | Yes |
| **Direct APK / Hobbyist Distribution** | Sideloading APK / itch.io ([fees comparison, 25 Dec 2026](https://redeyes.io/blog/how-to-sell-a-game-on-steam/)) / GitHub Releases | **$0** | Optional free route |
| **Android Developer Console (Limited Distribution, outside Play)** | Limited account (up to 50 devices for students/hobbyists, no gov ID) ([Android Developer Console Help](https://support.google.com/android-developer-console/answer/16561738?hl=en)) | **$0** | Optional |
| **Full Distribution / Google Play Console Account** | One-time developer registration fee (credit/debit card; no prepaid cards; no yearly renewal) ([Play Console Help](https://support.google.com/googleplay/android-developer/answer/6112435?hl=en)) | **US$25 one-time** *(+ taxes/FX)* | Yes for Google Play |
| **Custom Domain / Website** | Optional privacy policy / promo domain | **~$0** (e.g., GitHub Pages) to ~$10–$15/yr | Free host OK for personal account! |
| **Formal Trademark Filing** | USPTO ($350/class) / IP India | Optional | Not required to launch |

---

## 2. Android-Only Build Setup (Vivo Android 15 + Godot 4.8 + GABE)

1. **Install Godot Engine 4 (4.8-stable)** from Google Play (`org.godotengine.editor.v4`) or official APK ([godotengine.org/download/android](https://godotengine.org/download/android/)).
2. Grant **All Files Access** permission (`MANAGE_EXTERNAL_STORAGE`) when prompted so Godot can read/write your project folder freely. *(If using Gboard vs Vivo keyboard, verify script editing input doesn't duplicate characters.)*
3. **Syncing files from AI Coding Agent:** Install **Termux** + run `termux-setup-storage` + `pkg install git` (recommended by official Godot docs), OR transfer zipped repo revisions via local storage/Google Drive.
4. **Fast Local Debug APK (No Gradle needed):**
   - `Project → Export → Add → Android`.
   - Leave `Use Gradle Build` **unchecked** for quick local tests.
   - Export APK → allow "Install unknown apps" → test fullscreen directly on device *(never judge touch controls in PiP mode!)*.
5. **Production AAB / Gradle Build (On-Device with GABE):**
   - Install **GABE v1.0.1+** (Godot Android Build Environment — stable 2 Jun 2026, v1.0.1 released 24 Jun 2026; **GPL-2.0** companion app running **Alpine Linux rootfs + `proot`**, separate from game licence).
   - Open GABE → **Rootfs** tab → tap **Install Rootfs** (requires internet & sufficient free storage).
   - **KNOWN ACTIVE RISK — MUST TEST EARLY (`VERTICAL_SLICE_GATE.md` W-11):** [godotengine/godot#126048](https://github.com/godotengine/godot/issues/126048) (opened 3 Dec 2026) documents Gradle `BUILD SUCCESSFUL` followed by `:copyAndRenameBinary Permission denied` on GABE 1.0.1 when writing to `/storage/emulated/0/Download/`! Test exporting inside Godot-accessible folders first; also note [GABE #63](https://github.com/godotengine/android-editor-buildenv-app/issues/63) (Oct 2026) rootfs update glitches.
   - In Godot 4.8: `Project → Setup Android Build...` (installs automated export templates / Gradle folder under `res://android/build`).
   - Enable **`Use Gradle Build`**, set Export Format to **`AAB`** (required for Google Play new apps since Aug 2021).

---

## 3. Release Keystore & Signing

- Generate a **non-debug release keystore** once and **BACK IT UP in at least 2 secure offline/private locations** (losing it prevents updating your app outside Play App Signing recovery!).
- Example command (via Termux OpenJDK `keytool`, or desktop if later available):
  ```bash
  keytool -v -genkey -keystore rillstone-release.keystore -alias rillstone \
    -keyalg RSA -keysize 2048 -validity 10000
  ```
- Use alphanumeric passwords only (Godot docs note special characters can cause errors; keystore & key passwords must match).
- **NEVER commit `.keystore`, passwords, or `export_presets.cfg` secrets to a public Git repo!** Add them to `.gitignore`.
- Enrol in **Play App Signing** when creating the app in Play Console so Google holds the distribution key and your local key acts as the upload key.

---

## 4. Current Google Play Requirements Checklist (Checked 27 Dec 2026)

| Requirement | Current Rule & Deadline | Rillstone Action |
| --- | --- | --- |
| **Target API Level** | **Android 16 (API 36)** mandatory for all new apps & updates since **31 August 2026** (extension expired 1 Nov 2026) ([Android Developers](https://developer.android.com/google/play/requirements/target-sdk)) | Set `target_sdk = 36` in export preset |
| **16 KB Memory Page Size** | Apps targeting API 35+ must support **16 KB pages** on 64-bit devices; Play blocks non-compliant updates from **1 February 2027** ([Android Developers](https://developer.android.com/guide/practices/page-sizes), updated 9 Dec 2026) | Godot **4.5+ / 4.8** supports 16 KB out of the box — **still verify final `.aab` with `bundletool dump config --bundle=<app>.aab \| grep alignment` (`PAGE_ALIGNMENT_16K`) + ELF `LOAD`/`GNU_RELRO` check on extracted `.so` files** (NOT APK-only `zipalign`!) |
| **Format** | **AAB** required for Google Play submissions | Export `.aab` via Gradle/GABE |
| **64-bit Native Libs** | `arm64-v8a` required since Aug 2019 | Enable `arm64-v8a` |
| **Predictive Back (API 36)** | Back gesture animations enabled by default; `KEYCODE_BACK` changes | Use Godot's `NOTIFICATION_WM_GO_BACK_REQUEST` properly |
| **Personal Account Testing Gate** | Personal accounts created after **13 Nov 2023** must run a **closed test with ≥12 opted-in testers for 14 consecutive unbroken days** before Production access ([Closed Testing Guide](https://toimi.pro/blog/google-play-12-testers-closed-testing/)) | Recruit 14–16 reliable testers early (buffer for accidental opt-outs!) |
| **Device Verification (Personal)** | Must verify access to a physical non-rooted Android 10+ phone via Play Console mobile app | Use the developer's Vivo Android 15 device |
| **Android Developer Verification** | Live since **30 Sep 2026** in Brazil, Indonesia, Singapore, Thailand; **global rollout in 2027** ([Android Developer Console Help](https://support.google.com/android-developer-console/answer/16561738?hl=en)) | Completing Play Console verification covers Google Play apps automatically |
| **Privacy Policy & Data Safety** | Required for Play listings; accurately declare zero collection/sharing | Publish simple static Privacy Policy page (GitHub Pages free) stating zero data collected, zero internet, zero ads/SDKs |
| **Content Rating (IARC)** | Mandatory questionnaire | Expect **Everyone / PEGI 3** |
| **Store Icon & Assets** | Icon: `512×512` 32-bit PNG ≤1 MB (full-bleed square, NO pre-rounded corners); Adaptive Icon (`108×108 dp` fg/bg, `72×72 dp` safe zone); Feature Graphic `1024×500`; ≥2 portrait phone screenshots | Generate original screenshots directly from real Godot build (never mockups!) |

---

## 5. Free Pre-Play Alternative Distribution (Zero Fee!)

Before spending US$25 on Play Console, you can validate Rillstone completely free via:
1. **Direct APK** shared to trusted friends/family *(note: Android developer verification global rollout expands in 2027; limited hobbyist accounts cover ≤50 devices free)*.
2. **itch.io Android page** ($0 entry fee) for early indie puzzle feedback.
3. **GitHub Releases** (free APK + checksums).
