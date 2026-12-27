# PERMISSIONS.md — Android Manifest Permissions Specification: Rillstone

**Developer:** Jaya Prakash Sahu · **Verified Against Official Godot 4.8 & Android Docs (27 Dec 2026)**

| Android Permission | Requested? | Protection Level | Reason & Source Evidence | Runtime Popup? |
| --- | :---: | --- | --- | :---: |
| **`android.permission.VIBRATE`** | **YES** *(only if `Haptics` stays in v1.0)* | Normal | Official Godot [`Input.vibrate_handheld()`](https://docs.godotengine.org/en/stable/classes/class_input.html) docs confirm Android vibration silently does nothing without `VIBRATE` | **No** (granted automatically) |
| `android.permission.INTERNET` | **NO — DISABLED** | Normal | 100% offline; no network/ads/cloud/APIs | — |
| `ACCESS_NETWORK_STATE` | **NO** | Normal | No online checks | — |
| `READ/WRITE_EXTERNAL_STORAGE` / `MANAGE_EXTERNAL_STORAGE` | **NO** | Dangerous/Special | App saves solely inside sandboxed `user://`! *(Note: only the Godot **Editor** app needs All Files Access during development — **NOT** the shipped game!)* | — |
| `CAMERA` / `MICROPHONE` / `LOCATION` / `CONTACTS` / `NOTIFICATIONS` | **NO** | Dangerous | Completely unused | — |

**Release Verification Rule:** Run `aapt2 dump permissions <app.apk>` (or Android Studio APK Analyzer) on every release build (`QA-14`) and confirm **zero unexpected permissions** merged by Gradle templates!
