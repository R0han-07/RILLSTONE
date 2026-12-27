# LEVEL-PRODUCTION.md — Repeatable Level Production & Approval Pipeline: Rillstone

**Developer:** Jaya Prakash Sahu · **Rule:** A solver-valid level is **NOT** automatically an enjoyable level — BOTH technical solver verification AND real human playtesting are mandatory!

## 9-Step Level Production Pipeline
1. **Concept & Learning Objective:** Write 1 sentence (*"Teach player that a corner detour captures an optional chime before the chute drop"*).
2. **Paper / Text Grid Draft:** Sketch exact `(x, y, z)` layout, spout, basin, chime(s), locked vs movable tiles, and intended `"aha!"` moment.
3. **Check Tutorial Dependency:** Confirm player has already seen every mechanic used (never introduce 2 new mechanics in 1 level!).
4. **Author JSON Spec:** Save under `res://data/levels/` following `DATA-SCHEMA.md` v1 strictly.
5. **Run `LevelSolver.gd` (Technical Gate):** Verify `win_reachable`, `all_chimes_reachable`, exact `par_clear`/`par_perfect`, no `ERR_*` codes, and record port-topology uniqueness count (diagnostic).
6. **Check Alternative Solutions:** If unintended trivial shortcut bypasses the puzzle's core insight, tighten locked tiles or reposition chime — re-run solver!
7. **On-Device Visual & Orbit Check:** Open on Vivo phone; confirm default Hero Angle shows the puzzle clearly, shadows don't hide ports, and tiles aren't frustratingly occluded.
8. **Silent Human Playtest:** Observe real tester(s) without verbal hints; record completion, confusion points, and chimes attempted verbatim.
9. **Regression Lock & Approval:** Add level ID to `REGRESSION-TESTING.md` suite, commit cleanly (`feat(level): add ...`), and update chapter metadata only when approved.

## Quality Checklist — What Makes a *Good* Rillstone Level?
- **Instant read:** Player spots Spout + Basin within 2 seconds.
- **Zero unfair guesswork:** No hidden back-side switches or un-signposted drops.
- **Crisp "aha!" moment:** Every non-tutorial level teaches or twists 1 clear spatial relationship.
- **Rewarding visual run:** Pressing `RELEASE` feels kinetic and joyful even on simple levels.
- **No filler padding:** Prefer **24–36 unforgettable levels** over 48 repetitive ones!
