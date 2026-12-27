# TESTING.md — Multi-Layer Testing Strategy: Rillstone

**Developer:** Jaya Prakash Sahu · **Overall Test Status:** **`NOT TESTED`** (0 tests executed; no game code exists yet).

| Layer | Scope | Tool / Method | Pass Criterion | Phase |
| --- | --- | --- | --- | :---: |
| **1. Unit Tests** | `OrbSimulator` port transforms, cycle hashes, `SaveManager` schema validation, `LevelData` parsing | Headless GDScript test runner (`test_runner.gd`) | 100% assertions pass; 0 leaks | VS |
| **2. Solver Tests** | Validate all JSON levels + reject intentionally malformed test fixtures (`ERR_NO_SPOUT`, `ERR_CYCLE_ONLY`, etc.) | `LevelSolver.gd` CLI / tool scene | 100% shipped levels pass; 100% broken fixtures fail with expected code | VS |
| **3. Simulation Determinism** | Same board run headless, `1×`, `2×`, and forced low FPS | Compare `SimTrace` hash & chime list | Bit-identical outcome | VS |
| **4. Integration Tests** | `TouchInputRouter` → `TileController` → `PreviewTracer` → `OrbPlaybackController` → `SaveManager` | Installed Debug APK on Vivo | Seamless end-to-end flow | VS |
| **5. Gameplay / Playtest** | Human comprehension, orbit usability, fun, chime noticeability | Silent observation of **5–8 real Android players** | `≥80%` complete without hints; `≥30%` notice chime | VS Gate |
| **6. Touch & Gesture Tests** | 50 rapid taps + 50 drags starting ON tiles + multi-touch cancel + swipe-back | Physical Vivo Android 15 APK | 0 accidental rotations during orbit; clean back pop | VS |
| **7. UI & Visual QA** | Safe areas, ratios, contrast, grayscale, overlays (`VISUAL-QA.md`) | Physical screenshots + aspect checks | Zero clipped/overlapping controls | VS / RC |
| **8. Save / Load & Corruption** | Cold save, force-kill, truncated `.json` (`.bak`), double corrupt | Manual sandbox file edit / unit test | Zero crash loop; intact recovery | VS |
| **9. Offline Integrity** | Airplane-mode cold boot, play, save, close, reopen + manifest dump | Airplane mode + `aapt2 dump permissions` | Zero `INTERNET` perm; 100% functional offline | VS / RC |
| **10. Performance & Thermals** | FPS/frame-time, boot, PSS RAM, draw calls, tris, APK size, 15–20 min heat | Godot Profiler + on-device test on **both** `mobile` & `gl_compatibility` | ≥30 FPS steady (target 55–60 mid-range); no >50 ms hitches | VS / M10 |
| **11. Device Compatibility** | API 26+ (or 4.8 template floor), `arm64-v8a`, `targetSdk 36`, **16 KB AAB** | `bundletool` + ELF check + Play pre-launch (if Play) | `PAGE_ALIGNMENT_16K` verified | RC |
| **12. Regression Suite** | Re-run impacted cases on every change (`REGRESSION-TESTING.md`) | Automated script + targeted manual check | Zero newly broken cases | Ongoing |
