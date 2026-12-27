# ANDROID-LIFECYCLE.md — OS Interruption, Resume & Process-Kill Spec: Rillstone

**Developer:** Jaya Prakash Sahu · **Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`)

| Android OS Event | Godot Notification / Trigger | Required Game Behaviour | Data / State Safety |
| --- | --- | --- | --- |
| **Home button / App switch** | `NOTIFICATION_APPLICATION_PAUSED` (2015) | Pause active playback (`RUNNING → PAUSED`), mute/duck `AudioServer`, clear `active_touches`, show `OVL-01` if in gameplay | Flush pending settings save immediately; completed levels already persisted |
| **Incoming call / Alarm** | `NOTIFICATION_APPLICATION_PAUSED` + audio focus loss | Pause audio + gameplay cleanly; zero desynced chime playback on hang-up | Same as above |
| **Screen lock / Power button** | `NOTIFICATION_APPLICATION_PAUSED` | Halt render work & audio; keep `PAUSED` | Same as above |
| **Notification shade pull** | `NOTIFICATION_WM_WINDOW_FOCUS_OUT` | Clear stuck touch pointers; optionally keep/pause cleanly | No lost input state |
| **Device rotation attempt** | Locked portrait (`orientation = 1`) | Ignore rotation; safe-area unchanged | No layout distortion |
| **App Resume** | `NOTIFICATION_APPLICATION_RESUMED` (2014) | Restore audio bus levels (respecting mute settings!), stay on `OVL-01` so player taps `RESUME` calmly | Never jump straight into moving orb unexpectedly! |
| **Low-Memory Kill (LMK) / Force-Close** | Process terminated (`SIGKILL`, no callback!) | **Do NOT assume OS saves RAM state.** On next cold launch, load `user://save_v1.json` cleanly; re-open Title with all completed wins/chimes/settings intact | Atomic `.tmp` write ensures zero half-written save! |
| **Storage unavailable / full** | `FileAccess.get_error() != OK` | Keep progress in RAM, warn player briefly (`ERR-05`), never crash | Existing valid save untouched |
| **Unexpected crash** | OS restart | Clean boot via `SaveManager` recovery (`save_v1.json` → `.bak` → defaults) | Zero crash loop |
| **Audio focus regained** | Android audio focus callback / resume | Restore playback only if NOT muted by user | Respects `sfx_volume`/`ambient_volume` |
