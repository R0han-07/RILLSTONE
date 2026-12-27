# RISK-REGISTER.md — Complete Project Risk Register: Rillstone

**Developer:** Jaya Prakash Sahu · **Scale:** Likelihood `L` (`Low`/`Med`/`High`) · Impact `I` (`Low`/`Med`/`High`/`Crit`). **No risk is marked resolved without actual evidence!**

| ID | Risk Description | L | I | Mitigation | Verification | Owner | Status |
| --- | --- | :---: | :---: | --- | --- | --- | :---: |
| **R-01** | Unknown Vivo Android 15 SoC/GPU/physical RAM/free storage | High | Crit | Collect specs per readiness guide (exclude Extended RAM!) before coding | `VERTICAL_SLICE_GATE.md` §1 | Jaya Prakash Sahu | **OPEN** |
| **R-02** | **GABE `#126048`** `:copyAndRenameBinary Permission denied` on v1.0.1 | Med–High | Crit | Test non-Gradle APK (`W-07`) + Gradle APK/AAB export inside `Documents/` (`W-11`); free GitHub Actions fallback only with user consent | `W-11` on Vivo phone | Dev | **OPEN** |
| **R-03** | GABE rootfs server outage / mismatch (`#63`, `#67`) | Med | High | Test `Install Rootfs` in `W-10`; check GitHub releases for updated v1.1.0 | `W-10` | Dev | **OPEN** |
| **R-04** | Godot Android Editor usability fatigue without PC/mouse/keyboard | High | High | Declarative JSON + AI-generated GDScript synced via Termux/Git or ZIP; switch to Gboard if IME glitches | `W-03`, `W-04` | Dev | **OPEN** |
| **R-05** | Vulkan (`mobile`) driver artifacts or low FPS on budget Vivo GPU | Med | High | Test **both** `mobile` and `gl_compatibility` on device; avoid `Decal`/heavy shaders | `T-VS-10` benchmark | Dev | **OPEN** |
| **R-06** | Device RAM / storage exhaustion during GABE Gradle build | Med | High | Verify `≥5–6 GB` free; close background apps; prune unused asset packs | `W-10`, `W-11` | Dev | **OPEN** |
| **R-07** | Core loop feels dull ("just a pipe game") or confusing | Med | Crit | Build **3-level Vertical Slice FIRST** (`chute` + open-arch 3D depth); silent playtest with 5–8 users | VS Gate Playtest | Dev | **OPEN** |
| **R-08** | Solver bug misses unsolvable level or hangs on huge BFS state space | Med | High | Pure `OrbSimulator` + broken-fixture unit tests + `50,000` state cap | `TESTING` Layer 1–2 | Dev | **OPEN** |
| **R-09** | Scope creep (building 48 levels / extra mechanics before VS passes) | High | High | Enforce `SCOPE-MATRIX.md` & stop rules strictly | Gate review | Dev | **OPEN** |
| **R-10** | Unverified audio licences (`#198416`, `Calm Loop`) accidentally bundled | Med | High | Explicitly excluded from VS & approved inventory until CC0 badges visually confirmed | `LICENSES.md` check | Dev | **OPEN** |
| **R-11** | `bundletool` 16 KB AAB check blocked on phone-only setup | Med | Med | Attempt via Termux/Play App Bundle Explorer or verify before Play submission (`1 Feb 2027` deadline) | `W-12` | Dev | **OPEN** |
| **R-12** | Google Play 12-tester / 14-day closed test rejection (engagement) | Med | Med | Recruit 15–18 real testers, ship feedback-driven builds, document evidence (`#14151465`) | Play Console | Dev | **OPEN** |
| **R-13** | Project file loss / accidental deletion on phone | Low–Med | Crit | 3-2-1 backup (`PROJECT-BACKUP.md`) + Termux Git (`VERSION-CONTROL.md`) | Verify ZIP extract | Dev | **OPEN** |
| **R-14** | Lost release `.keystore` blocks Play updates | Low | Crit | 2 separate offline encrypted backups + enrol Play App Signing | Manual restore check | Dev | **OPEN** |
| **R-15** | Phonetic adjacency to UK publisher *Ripstone Games* | Low–Med | Med | Preliminary web check done; formal IP India / USPTO search before commercial filing | Legal registry check | Jaya Prakash Sahu | **OPEN** |
| **R-16** | `SaveManager` corruption on OS force-kill mid-write | Low | High | Atomic `.tmp` → `flush()` → `.bak` → rename + double-corrupt test | `QA-15`, `QA-16` | Dev | **OPEN** |
| **R-17** | `Trail3D` or `spatial` water visual mismatch on GLES3 | Low–Med | Low–Med | Verify on Vivo under both renderers; safe ribbon/simple water fallbacks | `VQA-09` | Dev | **OPEN** |
| **R-18** | Zero-marketing organic discoverability yields low downloads | High | Med | Set realistic non-commercial $0 expectations; build strong 5s vertical clip from real gameplay | Post-launch reality | Dev | **OPEN** |
