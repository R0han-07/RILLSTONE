# PROGRESSION.md — Player Progression, Onboarding & Ethical Replay Design: Rillstone

**Developer:** Jaya Prakash Sahu · **Status:** `DOCUMENTED — NOT IMPLEMENTED` (`NOT TESTED`)

## 1. Ethical Design Boundaries (NO Dark Patterns!)
Explicitly **BANNED** from Rillstone:
- ❌ Daily login streaks / FOMO rewards
- ❌ Artificial timers / move limits that force failure
- ❌ Energy / stamina hearts
- ❌ Paywalls, ads, rewarded hints, or account requirements
- ❌ Internet-dependent progression or cloud locks

## 2. Mechanic Introduction Order
- **Vertical Slice (`vs_01`–`vs_03`):**
  1. `vs_01`: Single turntable `straight` (tap → release → win).
  2. `vs_02`: `straight` + `corner` + **1 optional Bronze Chime detour**.
  3. `vs_03`: 2-tier **`chute` drop** (+ optional open-arch showcase) + 1 optional Bronze Chime.
- **Post-Gate Full v1.0 (conditional target, 4 chapters):**
  - Ch. I (*Morning Courtyard*): Turntables, Chimes, Open-Arch Overpass, Chute Drop.
  - Ch. II (*Canal Terrace*): Brass Rail Sliders, Pressure Switches & Counterweight Bridges.
  - Ch. III (*Saffron Dusk*): Redirect Bumpers, Auto-Flip Fork *(if validated fun)*, multi-tier dual passes.
  - Ch. IV (*Moonlit Stepwell*): Dual-Pass Turnstile + synthesis finale.

## 3. Unlock & Completion Rules
- **Sequential Level Unlock:** Completing level `N` (reaching `basin` with ≥0 chimes!) unlocks `N + 1` immediately.
- **Early Chapter Unlock:** Clearing any **9 / 12** levels in a chapter unlocks the next chapter early so stuck players never rage-quit! *(If v1.0 ships with 8 or 10 levels/chapter, rule scales proportionally at `75%` rounded up.)*
- **Optional Mastery Goals:** Collecting all chimes per level + matching/beating `par_perfect` awards a **Brass Par Seal** — purely intrinsic satisfaction & visual shimmer.
- **Interrupted Gameplay Recovery:** If Android kills the app mid-puzzle, all **completed** levels, best chimes, best moves, and settings remain intact via atomic `SaveManager.gd` writes. Unsubmitted mid-edit tile positions are not persisted across full process kills (re-opens cleanly to level start — avoids corrupt half-edited states!).
