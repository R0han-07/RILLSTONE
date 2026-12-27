# DEPLOYMENT.md — Free vs Paid Distribution, Updates & Rollback: Rillstone

**Developer:** Jaya Prakash Sahu · **Note:** Separate **$0 development costs** from optional publishing fees!

| Distribution Route | Fee | Audience / Limit | Mandatory Gates |
| --- | :---: | --- | --- |
| **Direct APK (friends/testers)** | **$0** | Manual sideload | Airplane-mode test + release signature *(note: Android developer verification expands globally in 2027)* |
| **itch.io Android page** | **$0** | Indie web/mobile community | Verified licences, clean APK, real screenshots |
| **GitHub Releases** | **$0** | Direct download + SHA-256 checksum | Public repo **must contain zero keystores/secrets!** |
| **Android Developer Console (Limited)** | **$0** | Up to **50 devices** (hobbyist/student, no gov ID) ([Google Help](https://support.google.com/android-developer-console/answer/16561738?hl=en)) | Account setup + device rules |
| **Google Play Console (Full Public)** | **US$25 one-time** *(+ tax/FX)* | Global Android store | Signed **AAB**, `targetSdk 36`, **16 KB `PAGE_ALIGNMENT_16K`**, **≥12 testers × 14 consecutive days** closed test (new personal account), Privacy Policy URL, Data Safety, IARC, dev verification |

## Update & Rollback Strategy
- Increment Android `versionCode` strictly (`1, 2, 3...`) and semantic `versionName` (`1.0.0`, `1.0.1`) on every release.
- **Never** break older `save_v1.json` files — always ship deterministic `migrate_vX_to_vY()`.
- Store **signed `.aab`/`.apk` + exact Git tag + SHA-256 hash** for every public build. On critical bug: halt Play staged rollout immediately, revert offending commit from Git tag, bump `versionCode`, re-verify `PRE-RELEASE.md`, and ship hotfix.
