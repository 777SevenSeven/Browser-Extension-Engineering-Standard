# Browser Extension Engineering Standard

> *Every feature must be measurable. Every release must be recoverable. Every change must preserve the product's integrity.*

A modular system of Agent Skills that governs browser extensions as **products**: technically sound, permission-minimal, cross-marketplace ready, measurable, recoverable — and releasable only through evidence-backed gates.

Not a growth/discovery tool. An engineering + product governance operating system for browser extensions (Chrome, Edge, Firefox). Complements [Growth-Engineering-Standard](https://github.com/777SevenSeven/Growth-Engineering-Standard) and [README-Engineering-Standard](https://github.com/777SevenSeven/README-Engineering-Standard).

## The mandatory pillars

Five pillars are **non-negotiable**:

1. **Cross-Browser & Marketplace Readiness** — Chrome, Edge and Firefox are designed-in targets. Technical compatibility ≠ store approval.
2. **Permission Governance** — every permission has a functional, technical, verifiable justification.
3. **Product Analytics & Measurement** — value proven with Verified Value Events (VVEs), privacy-first.
4. **Release Safety & Rollback** — every release has a tested path back; restorable behavior, preserved user data, reversible features. `git revert` over `reset`; store rollback ≠ git rollback.
5. **Feature Governance** — large features isolated, flaggable, measurable, deprecatable. Experiments have pre-defined keep/kill criteria.

## The lifecycle

```
Plan → Isolate → Develop → Test → Review → Release → Measure → Recover
```

```
                 ┌──────────────────────┐
   change request│   code-quality       │
                 └─────────┬────────────┘
                           ▼
   ┌────────────┬──────────────────────┬─────────────┐
   ▼            ▼                      ▼             ▼
┌────────┐ ┌──────────┐          ┌───────────┐ ┌──────────┐
│permission│ │  i18n    │         │security   │ │cross-brow.│
│governance│ │locales   │         │perms/CSP  │ │3 stores   │
└────┬─────┘ └────┬─────┘          └─────┬─────┘ └────┬─────┘
     └────────────┴──────────┬───────────┴────────────┘
                             ▼
                 ┌──────────────────────┐
                 │ accessibility        │
                 │ seo-in-code          │
                 │ product-analytics    │  events, VVEs, KPIs
                 │ feature-management   │  flags, isolation,
                 │                      │  deprecation
                 └─────────┬────────────┘
                           ▼
                 ┌──────────────────────┐
                 │ testing              │
                 └─────────┬────────────┘
                           ▼
                 ┌──────────────────────┐
                 │ engineering-audit    │  6-dimension scored report
                 └─────────┬────────────┘
                           ▼
                 ┌──────────────────────┐
                 │ release-audit        │  GATE: 17 evidence-backed
                 │                      │  checks → PASS/FAIL
                 └─────────┬────────────┘
                           ▼
                 ┌──────────────────────┐
                 │ release-management   │  freeze, staged rollout,
                 │                      │  rollback plan, monitoring
                 └─────────┬────────────┘
                           ▼
                 ┌──────────────────────┐
                 │ versioning           │  semver, changelog,
                 │                      │  tags, release notes
                 └─────────┬────────────┘
                           ▼
                 ┌──────────────────────┐
                 │ PUBLISH (human       │  explicit approval —
                 │  approval required)  │  never automatic
                 └─────────┬────────────┘
                           ▼
                 ┌──────────────────────┐
                 │ experimentation      │  measure adoption vs.
                 │ disaster-recovery    │  criteria; recover if needed
                 └──────────────────────┘
```

Skills that don't apply get skipped — but `/release-audit` + `/versioning` always run before a release, and rollback planning is mandatory on MINOR/MAJOR or data-migration releases.

## Skills

| Skill | Role |
|---|---|
| `/code-quality` | Architecture, modularity, maintainability — the foundation layer |
| `/git-workflow` | Protected `main`, feature branches, PR policy, commit conventions, merge strategy, revert-over-reset |
| `/feature-management` | Feature isolation, flags (offline/privacy/store-safe), staged exposure, deprecation |
| `/experimentation` | Hypothesis → VVEs → pre-defined keep/iterate/kill criteria → decision log |
| `/permission-governance` | **Pillar**: permission-to-feature matrix, least privilege, host-pattern narrowing |
| `/i18n` | `_locales`, `messages.json`, `chrome.i18n`, plurals, RTL, fallback |
| `/accessibility` | WCAG 2.2, ARIA, keyboard nav, screen readers, contrast, focus |
| `/security` | CSP, message validation, storage of secrets, dependency risk |
| `/cross-browser` | **Pillar**: Chrome/Edge/Firefox APIs, MV3 portability, marketplace readiness |
| `/product-analytics` | **Pillar**: event taxonomy, VVEs, privacy-first measurement, stakeholder reports |
| `/seo-in-code` | Semantic HTML, metadata, technical discoverability — code-side only |
| `/testing` | Unit, integration, a11y, cross-browser and regression testing |
| `/engineering-audit` | Scored report: a11y 20% · security+permissions 20% · quality 15% · cross-browser 15% · i18n 15% · analytics 15% |
| `/release-audit` | **Gate**: 17-check go/no-go with evidence; blocks on critical failures |
| `/release-management` | **Pillar**: release strategy, freeze, rollback procedures, post-release monitoring |
| `/disaster-recovery` | Incident response: feature→code→data→artifact recovery layers, playbooks, drills |
| `/versioning` | Semantic versioning, changelog, manifest version, release checklist |

## Non-negotiable rules

1. **Evidence over claims**: no finding or release check without verifiable artifacts.
2. **Compatibility is tested, not assumed** — functional tests per browser required.
3. **Permissions earn their place** — code evidence or removal.
4. **Value is measured in outcomes** — VVEs, not clicks; no URLs/history/content in analytics.
5. **Every release is recoverable** — rollback plan before publish; tested for high-risk releases.
6. **`main` stays releasable** — features live on branches, merge only through review.
7. **Accessibility is measurable** — WCAG criteria + tooling.
8. **No version bump without reason** — documented semver decision.
9. **Skills evolve** — real bugs → validated skill improvements.
10. **Humans publish** — gate PASS ≠ store approval.

## Relationship to sibling repos — the value chain

- **Growth-Engineering-Standard** decides *where* to grow — researches **all three marketplaces**.
- **This repo** decides *how well* it's built, *whether it proves its value*, and *whether it can be safely released and recovered*.
- **README-Engineering-Standard** decides how it's *presented* — turning verified metrics into portfolio evidence.

Chain: Engineering instruments VVEs → Growth uses data for market decisions → README presents verified impact.

## Status

v0.3 — five mandatory pillars + full lifecycle coverage (17 skills). First real run: DevToolsEnabler (audit + V8.6 shipped; analytics instrumentation pending).
