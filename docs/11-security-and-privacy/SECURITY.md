# SECURITY.md — Local Integrity, Signing & Zero-Network Security: Rillstone

**Developer:** Jaya Prakash Sahu · **Attack Surface:** Minimised radically by **zero backend, zero accounts, zero network, zero ads, zero third-party SDKs!**

| Security Domain | Requirement & Control | Verification Method |
| --- | --- | --- |
| **Network Posture** | Disable `INTERNET` permission completely; zero `HTTPRequest`/`WebSocket`/URL fetches | Static grep + `aapt2 dump permissions` |
| **Local Save Integrity** | Validate JSON parse, `save_version`, types, and numeric ranges (`DATA-SCHEMA.md`); atomic `.tmp` → rename + `.bak` | Corrupt/truncate test (`QA-15`, `QA-16`) |
| **Resource Integrity** | Read-only bundled `res://data/levels/*.json` inside signed APK/AAB; reject unknown tile types safely | `LevelSolver.gd` + runtime guard |
| **File Access Scope** | Save strictly inside Android app-private sandbox (`user://`); zero external storage requests needed at runtime! | Manifest inspection |
| **Dependencies** | Pure GDScript + official Godot `4.8-stable` runtime only; zero random `.aar`/ad/analytics plugins | Repo & `LICENSES.md` audit |
| **Release Signing** | Generate unique RSA-2048 release keystore (`keytool`) once; alphanumeric password; enroll Play App Signing if publishing on Play | Keystore backup verified offline in 2 locations |
| **Secret Hygiene** | **NEVER** commit `.keystore`, passwords, or signing configs in `export_presets.cfg` to public Git or paste secrets into AI chats! | `.gitignore` check before every commit |
| **Permission Minimisation** | Only `android.permission.VIBRATE` (if haptics enabled) — see `PERMISSIONS.md` | Final APK/AAB manifest dump |
