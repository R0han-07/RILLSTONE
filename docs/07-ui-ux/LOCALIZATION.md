# LOCALIZATION.md — Language, Text Management & Unicode Readiness: Rillstone

**Developer:** Jaya Prakash Sahu · **Initial Launch Language:** **English (`en`) only**.  
**Policy:** **NO fake/untested machine translations.** Never claim multilingual support until translated strings and responsive layouts are actually tested on device.

## 1. String Externalisation Architecture (v1.0 Ready)
- Store all visible UI text inside Godot's built-in **CSV translation resource** (`res://data/localization/strings.csv`, loaded via `TranslationServer` / `tr("KEY")`) rather than hardcoding literals inside `.gd` scripts or `.tscn` labels!
- Because Rillstone uses **diegetic zero-text gameplay tutorials**, total v1.0 UI string count is very tiny (~45–60 short keys: button labels, chapter names, pause/results headers, settings labels, reset confirmation, error banners).

## 2. Font, Unicode & Wrapping Standards
- **Plus Jakarta Sans** & **Fraunces** cover Latin + common punctuation cleanly (`OFL.txt` verified 27 Dec 2026).
- **Future Regional Scripts** (e.g., Hindi/Devanagari, Odia, Spanish, French — **post-v1.1 only**): will require bundling verified OFL fallback fonts (e.g., Noto Sans Devanagari / Noto Sans Oriya) before enabling those locales.
- **Line Wrapping & Overflow:** Every `Label` / `Button` must enable `autowrap_mode` or flexible minimum width with `>=25%` horizontal breathing room to tolerate longer translations (e.g. German/Spanish `+25–35%` string length) without clipping.
- **Right-to-Left (RTL) Readiness:** Avoid concatenating `"Level " + str(n)` in code — use format placeholders (`tr("HUD_LEVEL_FMT") % [chapter_roman, index]`) and anchor layouts using Godot container flow rather than hardcoded absolute `position.x`.
- **Numbers & Symbols:** Enable `tabular_nums` on Plus Jakarta Sans for counters; keep Roman numerals (`I`, `II`, `III`, `IV`) and icon-based chime counts language-neutral.
