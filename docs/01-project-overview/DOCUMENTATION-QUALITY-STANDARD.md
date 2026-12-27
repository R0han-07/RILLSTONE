# DOCUMENTATION-QUALITY-STANDARD.md — Completeness & Anti-Fabrication Standard

**Project:** Rillstone · **Owner:** Jaya Prakash Sahu · **Effective:** 27 December 2026

## 1. Purpose
Defines what qualifies a Rillstone specification document as **production-grade and AI-coding-agent-ready**. A document is **NOT** complete merely because it has headings and prose.

## 2. Mandatory Structural Elements (Where Applicable)
1. **Header:** Purpose, Scope, Owner/Developer (`Jaya Prakash Sahu`), Last Updated date, and Current Implementation Status (`NOT IMPLEMENTED`, `NOT TESTED`, `UNKNOWN`, etc.).
2. **Definitions & Constraints:** Exact coordinate units, terminology, dp/px mappings, or hard limits.
3. **Concrete Rules / Logic:** Tables, state machines, Mermaid diagrams, schemas, or explicit conditional expressions (no vague phrases like *"handle properly"* or *"optimise later"*).
4. **Dependencies & Failure Handling:** Upstream inputs, downstream consumers, error codes, and deterministic fallbacks.
5. **Security / Privacy / Legal Check:** Relevant offline, permission, data-integrity, or licence implications.
6. **Acceptance Criteria & Verification Method:** Measurable pass/fail rule plus exact test method or command.
7. **Cross-Document References:** Links to canonical sibling specs (avoiding copy-paste drift!).

## 3. Forbidden Content Markers
- **ZERO** `TODO`, `FIXME`, `TBD`, `lorem ipsum`, fake stats, fake player quotes, fake screenshots, dummy production levels, or unexecuted `"PASS"` marks.
- Use ONLY honest lifecycle labels: `EXISTING AND VERIFIED`, `DOCUMENTED — NOT IMPLEMENTED`, `PROPOSED`, `UNKNOWN`, `NOT VERIFIED`, `NOT TESTED`, `BLOCKED`, `REQUIRES USER APPROVAL`.

## 4. Document Change Discipline
- When any gameplay rule, schema field, SDK rule, or asset status changes, update: (1) canonical spec, (2) `DECISIONS.md`, (3) `REQUIREMENTS-TRACEABILITY.md`, and (4) `CHANGELOG.md`.
- Preserve historical audit findings honestly; never delete unresolved risks just to look clean.
