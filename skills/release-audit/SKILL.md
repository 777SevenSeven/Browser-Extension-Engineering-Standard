---
name: release-audit
description: Mandatory pre-release gate that runs the full skill pipeline and produces a pass/fail release decision with evidence. Use before ANY version bump, store submission, or "ship it" request. Blocks the release recommendation when critical checks fail — failures require correction or explicit human-approved exception.
---

# Release Audit — mandatory gate

## Objective

No release ships on vibes. This skill orchestrates the other skills into a single go/no-go decision backed by evidence. It doesn't redo their work — it verifies their outputs exist and pass.

## When to use

- Before every version bump / store submission
- "Is it ready to release?" questions
- After any large change batch

## When not to use

- Mid-development check-ins (use `/engineering-audit` for those)
- Post-release analysis (that's `/product-analytics` reporting)

## The gate — 5 pillars, 17 checks

| # | Pillar | Check | Evidence required |
|---|---|---|---|
| 1 | Compatibility | Chrome functional test executed | Browser Test Report |
| 2 | Compatibility | Firefox functional test executed | Browser Test Report |
| 3 | Compatibility | Edge functional test executed | Browser Test Report |
| 4 | Permissions | Permission-to-Feature matrix complete | `templates/permission-audit.md` output |
| 5 | Permissions | No unjustified/unused permissions | matrix rows all "necessary" or removed |
| 6 | Accessibility | WCAG audit on changed UI surfaces | a11y findings report |
| 7 | i18n | Key coverage + non-empty messages all locales | programmatic check output |
| 8 | Security | Message handlers validated, CSP sane, deps audited | security findings |
| 9 | Analytics | Events instrumented for changed features; payloads privacy-clean | event schema + privacy review |
| 10 | Testing | Suite green; regressions covered; manual checklist status known | test report |
| 11 | Versioning | Semver bump justified; manifest↔package.json synced; changelog written | changelog entry |
| 12 | Docs | README/docs reflect changes; release notes drafted | release notes draft |
| 13 | Quality | `/engineering-audit` run; no score regression vs. previous | audit report dated |
| 14 | Privacy | Data-collection disclosures match actual payloads | privacy review note |
| 15 | Store readiness | Per-marketplace submission checklist status known | marketplace-readiness checklist |
| 16 | Release safety | Rollback plan documented; previous stable tag identified | `templates/rollback-plan.md` (Release-Safety-Standard) |
| 17 | Release safety | Release freeze honored — only justified fixes since freeze start | branch/commit log |

## Workflow

### 1. Collect evidence

For each check, find the artifact (report, test output, diff). **A check passes only with evidence** — "I think it works" is a fail, not a pass.

### 2. Score the gate

- **PASS**: all 15 checks have passing evidence
- **PASS WITH CONDITIONS**: non-critical items pending, each with owner + deadline
- **FAIL**: any critical check failed → release recommendation BLOCKED

Critical checks (any fail = BLOCK): 1-3 (untested browser = untested release), 4-5 (unjustified permissions), 8 (security), 10 (red tests), 13 (score regression unexplained), 14 (privacy mismatch), 16 (no rollback plan on MINOR/MAJOR or data-migration releases).

### 3. Block or approve

On FAIL: present the failed checks, root cause, and required fixes. **Wait for correction or explicit human-approved exception** — the agent never self-approves waivers.

On PASS: produce the release package — version bump proposal, changelog, release notes, store submission checklist.

### 4. Record

Append the gate result to the release notes / audit trail. Failed gates are data — they feed `/engineering-audit` trends and skill improvements.

## Rules

- Evidence or it didn't happen — no check passes on assertion
- Critical check failure blocks; non-critical failure requires documented exception
- Exceptions require explicit human approval, recorded with reason
- The gate runs BEFORE `/versioning` finalizes the bump — versioning is the last step, not the first
- Store submission itself always requires separate explicit human approval (gate approval ≠ publish approval)

## Validation

- All 15 checks have evidence links
- Decision (PASS/CONDITIONS/FAIL) matches evidence
- If FAIL: blockers listed with owners; no release artifacts produced
