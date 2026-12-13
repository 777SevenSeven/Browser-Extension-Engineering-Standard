---
name: testing
description: Design and run tests for browser extensions — unit, integration, accessibility, cross-browser and regression. Use before releases, after non-trivial changes, or when asked to verify something works. Emphasizes regression detection (before/after behavior) over coverage metrics.
---

# Testing & Regression

## Objective

Prove the change works and nothing broke. Extension testing has a specific problem: much behavior lives behind `chrome.*` APIs that don't exist in plain jsdom/node — tests must mock or use real browser contexts.

## When to use

- Before every release (mandatory gate)
- After any non-trivial change
- When a bug is fixed (write the failing test first if infrastructure allows)
- "Does this still work?" verification requests

## When not to use

- Trivial copy changes (still eyeball them, but no test suite needed)

## Test layers

### 1. Unit

Pure logic: utilities, parsers, message handlers' core logic. Mock `chrome.*` APIs at module boundary. Framework-agnostic — Vitest/Jest both fine; check what the project already uses.

### 2. Integration

Message passing (popup ↔ background ↔ content script), storage round-trips, options persistence. Use `web-ext`/Playwright with real extension loading where possible — mocked `chrome.*` misses real API behavior.

### 3. Accessibility

axe-core scan on popup/options pages; keyboard-navigation pass on critical flows. Findings feed `/accessibility`.

### 4. Cross-browser

Smoke-test critical flows in each target browser (Chrome/Edge/Firefox). Minimum: popup opens, main action works, options save, no console errors.

### 5. Regression

For every bug fix: a test (or documented manual checklist item) that fails before the fix and passes after. Keep a `test-plan.md` or checklist for manual flows that resist automation.

## Workflow

### 1. Detect infrastructure

Check `package.json` for existing test setup. If none exists, propose minimal setup (Vitest + chrome-mock or Playwright extension testing) — don't impose a framework unprompted on a project that has none; match conventions.

### 2. Run existing suite first

Baseline before changes. If baseline is already red, report it — don't let new failures hide in old ones.

### 3. Test the change

Write/adjust tests for new behavior. For bug fixes, reproduce first.

### 4. Manual checklist for the untestable

Maintain a checklist of flows that need human/browser verification: store submission flow, real-page content script behavior, payment flows. Execute or explicitly mark `[needs-manual-test]`.

### 5. Report

**What ran · Result · Coverage of the change · What was NOT tested and why.** Never claim "all tests pass" without saying which tests exist.

## Rules

- No test deleted or weakened to make a suite pass
- Mocks must mirror real API shapes — a wrong mock is worse than none
- Flaky tests are bugs: fix or quarantine with a tracked issue
- Regression tests are mandatory for bug fixes
- Never report manual verification as automated

## Validation

- Suite green (or pre-existing failures documented)
- New behavior has at least one test or checklist item
- `engineering-audit` reflects verified testing state

## References

- Playwright browser-extension testing docs
- `web-ext` (Mozilla) for Firefox loading/linting
- `references/testing-strategy.md` — create on first real test-infra decision
