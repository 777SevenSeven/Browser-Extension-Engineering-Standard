---
name: accessibility
description: Audit and improve WCAG 2.2 accessibility of browser extension UI — popup, options, side panel, content-script overlays. Keyboard navigation, screen readers, ARIA, focus management, contrast, reduced motion. Use when asked to make the extension accessible, fix a11y bugs, or as part of pre-release audit. Code-level only — not store listing accessibility claims.
---

# Accessibility Engineering

## Objective

Make extension UI usable by people with visual, motor, cognitive and auditory disabilities — keyboard-only users, screen reader users, low-vision users, users with vestibular disorders.

## Scope

Apply to: popup, options page, side panel, new-tab overrides, and any DOM injected by content scripts. Service workers have no UI — skip them.

Do **not** claim store "accessibility feature" status from this audit — store featuring criteria are marketplace-specific and decided elsewhere.

## Standards

Primary: **WCAG 2.2** (W3C). Organize findings by Perceivable · Operable · Understandable · Robust. Secondary: WAI-ARIA Authoring Practices Guide for component patterns.

Classify findings: **WCAG requirement** / **best practice** / **context-dependent**.

## When to use

- Any UI change (a11y is cheapest during development)
- "Make it accessible" / accessibility audit requests
- Pre-release gate

## When not to use

- Non-UI changes (service worker logic only)
- README/docs accessibility (→ README-Engineering-Standard `/accessibility`)

## Workflow

### 1. Automated scan

Where tooling exists: run axe-core (or Lighthouse for extension pages) against popup/options. Automated tools catch ~30-50% of issues — treat as floor, not ceiling. **Never report a test as passed if it was not run.**

### 2. Manual audit by area

| Area | Check |
|---|---|
| Keyboard | All functionality reachable by Tab; no keyboard traps; Escape closes overlays; logical focus order |
| Focus | Visible focus indicator on every interactive element; focus moved correctly when dialogs open/close; focus not lost to `body` |
| Names/roles | Every control has accessible name (`<label>`, `aria-label`, `aria-labelledby`); icons-only buttons labeled; custom widgets have correct `role`+state |
| Contrast | Text ≥ 4.5:1, large text/UI components ≥ 3:1 (WCAG AA) — verify rendered colors, not source guesses |
| Structure | Real headings, lists, landmarks (`<main>`, `<nav>`); not `<div>`-soup |
| Feedback | Errors announced (`aria-live`/`role="alert"`); loading states perceivable; success confirmed |
| Motion | `prefers-reduced-motion` respected; no auto-playing content; no flashing |
| Zoom/reflow | Usable at 200% zoom; no horizontal scroll at 320px width |
| i18n interplay | Long translations don't break layout; RTL direction works |

### 3. Prioritize

| Level | Meaning |
|---|---|
| Critical | Functionality impossible without sight/pointer (no keyboard path, no accessible name) |
| High | Significant barrier (missing focus indicator, contrast fail, unlabeled control) |
| Medium | Meaningful improvement (heading structure, live regions) |
| Low | Polish |

### 4. Fix smallest-effective

Prefer native HTML (`<button>`, `<input>`, `<dialog>`) over ARIA-reimplemented widgets. Add ARIA only where native semantics can't express the pattern.

## Rules

- Never remove visible focus styles; never use `outline: none` without replacement
- `aria-hidden="true"` must never wrap focusable elements
- Don't claim WCAG conformance levels from source review alone — state what was actually tested
- Color is never the only carrier of meaning (status, errors, required fields)
- Content-script overlays must not hijack page focus or trap keyboard users

## Validation

- Keyboard-only pass through every popup/options flow
- axe-core/Lighthouse scan: 0 critical, document remaining serious/critical
- Screen-reader spot check (NVDA/VoiceOver) where available — label `[needs-manual-test]` otherwise
- `engineering-audit` accessibility score improves

## References

- WCAG 2.2 quick reference: `references/wcag-quick-reference.md`
- WAI-ARIA APG: `w3.org/WAI/ARIA/apg/`
- axe-core: `github.com/dequelabs/axe-core`
