# PRIVACY.md — Player Privacy Statement & Data Safety Spec: Rillstone

**Developer:** Jaya Prakash Sahu · **Last Updated:** 27 December 2026

## 1. Plain-Language Privacy Guarantee
Rillstone is built as a **fully offline, single-player game** that:
- Collects **NO** personal information (no name, email, phone, location, contacts, photos, or device IDs).
- Uses **NO** user accounts or sign-ins.
- Uses **NO** advertising SDKs, analytics SDKs, crash-reporting SDKs, or cloud trackers.
- Transmits **NO** data over the internet (`INTERNET` permission disabled!).

## 2. What Stays Strictly On the Player's Device
Only one tiny local file (`user://save_v1.json` + `.bak`, `< 8 KB`) inside Android's private app storage containing:
- Completed level IDs, chime counts, best move counts, par flags, unlock index.
- Player audio/haptics/reduced-motion/graphics preferences.
- Dismissed tutorial hint IDs.

Uninstalling the app or tapping **Settings → Reset All Progress** erases all local data permanently.

## 3. Google Play Data Safety Readiness
- **Data collected:** *No*
- **Data shared with third parties:** *No*
- **Static Privacy Policy URL:** Required if listing publicly on Google Play — host a clean HTML page on free GitHub Pages referencing **Jaya Prakash Sahu** and a developer-supplied contact email *(email address `UNKNOWN — requires user input` before publishing!)*.
