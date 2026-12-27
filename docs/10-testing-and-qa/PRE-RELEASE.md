# PRE-RELEASE.md — Hard Release-Readiness Gate: Rillstone

**Developer:** Jaya Prakash Sahu · **Status:** `NOT READY — 0% implemented / 0% tested`. **Every mandatory gate below must hold REAL evidence before public release.**

- [ ] **Scope & Content:** All shipped levels (VS = 3; v1.0 = final locked count) pass `LevelSolver.gd` AND real human playtests.
- [ ] **Zero Fake Content:** Zero `TODO`/`FIXME`/`TBD`, zero dummy data, zero placeholder text/assets/screens, zero developer/premium screens.
- [ ] **QA Sign-Off:** 0 P0/P1 defects open; full `QA_TEST_PLAN.md` + `VISUAL-QA.md` marked `PASS` with real device model & Android version.
- [ ] **Offline & Privacy:** Airplane-mode end-to-end pass; `aapt2 dump permissions` confirms **NO `INTERNET`** (only `VIBRATE` if haptics ON); static grep confirms zero `HTTPRequest`/URL fetches.
- [ ] **Performance:** Measured on Vivo phone (and secondary device if accessible); steady ≥30 FPS (mid-range target 55–60), acceptable 20-min thermals, both renderers tested.
- [ ] **Android Compliance:** `targetSdkVersion = 36` (API 36), `arm64-v8a`, **`bundletool dump config --bundle=<app>.aab | grep alignment` → `PAGE_ALIGNMENT_16K`**, ELF `.so` 16 KB check passed, predictive back (`NOTIFICATION_WM_GO_BACK_REQUEST`) passed.
- [ ] **Licences & Legal:** Every bundled binary asset has verified CC0/OFL/MIT archive evidence in `LICENSES.md` (`ambientBell.wav` & `Calm Loop` excluded unless verified!); credits screen shows **Jaya Prakash Sahu**, Godot MIT, OFL 1.1; formal trademark check completed if registering commercial brand.
- [ ] **Signing & Backup:** Release `.keystore` backed up offline in 2 locations; source + signed `.aab`/`.apk` + SHA-256 checksum archived.
- [ ] **Store Readiness (if Google Play):** US$25 account verified, ≥12 opted-in testers × 14 consecutive days closed test passed (new personal accounts), real screenshots, `512×512` icon, `1024×500` feature graphic, Privacy Policy HTML hosted free (GitHub Pages), Data Safety = Zero collection/sharing, IARC rating completed.
