# ERROR-LOGGING.md — Privacy-Safe Local Diagnostic Logging: Rillstone

**Developer:** Jaya Prakash Sahu · **Rule:** **ZERO remote crash uploads, ZERO network logs, ZERO personal data!**

## 1. Local Logging Design (`LocalLogger` Helper / Godot Output)
- **Severity levels:** `INFO` (boot/level load), `WARN` (recoverable: `.bak` recovery, missing optional SFX, clamped setting), `ERROR` (level parse fail, save write fail, invalid state transition).
- **Development builds (`OS.is_debug_build()`):** Print structured lines to Godot Output dock (`[RILLSTONE][WARN][SaveManager] Recovered save_v1.bak`).
- **Release builds:** Keep a tiny **in-memory ring buffer (`max 100` entries)** only — **no noisy log files growing forever on player storage**, zero PII, zero device IDs, zero network transmission!
- **Never log:** Keystore paths/passwords, arbitrary user files, or raw stack traces inside player-facing UI banners.
