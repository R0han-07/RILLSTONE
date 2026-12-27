# ANALYTICS-PRIVACY-DECISION.md — Analytics & Telemetry Decision: Rillstone

**Developer:** Jaya Prakash Sahu · **Decision:** **ZERO online analytics, telemetry, or remote crash reporting in v1.0.0.**

## Rationale
1. **Constraint Compliance:** Project rules strictly forbid backend servers, paid services, tracking SDKs, accounts, and mandatory internet.
2. **Trust & Store Differentiation:** Negative reviews of competing mobile puzzles repeatedly attack ad/data bloat (*Crossy Road*, *Going Balls*). Zero `INTERNET` permission gives Rillstone an honest, verifiable privacy advantage.
3. **Better Feedback Alternative at Zero Cost:** Structured silent human playtests (`5–8` real players in `VERTICAL_SLICE_GATE.md`), optional Google Play closed-test feedback threads (if published), and local privacy-safe diagnostic logs (`ERROR-LOGGING.md`, never transmitted!).

## Local-Only Diagnostic Record
- Only transient in-memory ring buffer (`≤100` lines) + optional Godot debug console output during development. **No persistent gameplay tracking database** is written to player devices in release builds.
