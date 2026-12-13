---
name: engineering-audit
description: Produce a scored engineering assessment of a browser extension across five dimensions — accessibility 25%, security 25%, code quality 20%, compatibility 15%, i18n 15%. Use for baseline audits, pre-release gates, or "how good is this extension?" questions. Scores derive from verifiable criteria, never vibes.
---

# Engineering Audit

## Objective

Give an objective, repeatable score for extension engineering health — and a concrete punch list of what to fix, in priority order.

## When to use

- First contact with a new extension repo (baseline)
- Before a major release
- After a large change (verify improvement)
- "Audit this extension" requests

## When not to use

- Single-bug debugging (just fix the bug)
- Store listing quality (that's Growth-Engineering-Standard `/discoverability-review`)

## Scoring model

| Dimension | Weight | Core criteria |
|---|---|---|
| Accessibility | 25% | Keyboard nav, focus, names/roles, contrast, ARIA correctness, reduced motion, error announcement |
| Security | 25% | Permission minimality, message validation, CSP, storage hygiene, dependency audit, content-script safety |
| Code Quality | 20% | Structure, separation of concerns, dead code, error handling, dependency sanity |
| Compatibility | 15% | MV3 correctness, cross-browser API usage, feature detection, manifest portability |
| Internationalization | 15% | Key coverage, hardcoded strings, plural/RTL handling, pseudo-locale resilience |

Each dimension scores 0-100 from **checklist items that are verifiable in code**. See `templates/audit-report.md` for the full checklist per dimension.

## Workflow

### 1. Scope

Confirm target browsers and which surfaces exist (popup/options/content/docs). An audit covers what exists — don't score absent features as failures, note them as gaps.

### 2. Collect evidence per dimension

For each dimension, gather findings with file/line evidence. Use the other skills' checklists as the audit criteria — this skill orchestrates, it doesn't duplicate their depth.

### 3. Score honestly

- 90-100: exemplary, minor polish only
- 70-89: solid, some real gaps
- 50-69: functional but meaningful barriers/risks
- <50: significant issues; prioritize before feature work

**Rules**: automated-scan-only dimensions cap at ~70 unless manual checks were also done. Missing evidence → score conservatively and label `[needs-manual-test]`.

### 4. Weighted total

`total = 0.25·a11y + 0.25·sec + 0.20·qual + 0.15·compat + 0.15·i18n`

### 5. Report

Use `templates/audit-report.md`. Include: per-dimension score + top findings · overall score · prioritized fix list (impact × effort) · what was tested vs. assumed.

### 6. Track history

Save each audit report dated in the project (e.g., `audits/YYYY-MM-DD.md`). Score deltas across releases are the feedback loop — a score that never moves means the audit isn't driving work.

## Rules

- Scores are computed from criteria, not holistic impression
- Every finding has evidence or is labeled `[needs-manual-test]`
- A dimension that couldn't be assessed gets a range + reason, not a fake number
- Audit output feeds `/versioning` (release gate) and skill-improvement proposals (CONTRIBUTING.md)

## Validation

- Report follows template; every score traceable to checklist items
- Top findings are actionable (file/line + suggested fix)
- Compared against previous audit when one exists — regressions flagged loudly
