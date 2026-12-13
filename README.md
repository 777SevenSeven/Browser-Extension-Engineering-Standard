# Browser Extension Engineering Standard

A modular system of Agent Skills that governs browser extensions as **products**: technically sound, permission-minimal, cross-marketplace ready, measurable — and releasable only through evidence-backed gates.

Not a growth/discovery tool. An engineering + product governance operating system for browser extensions (Chrome, Edge, Firefox). Complements [Growth-Engineering-Standard](https://github.com/777SevenSeven/Growth-Engineering-Standard) and [README-Engineering-Standard](https://github.com/777SevenSeven/README-Engineering-Standard).

## The three mandatory pillars

Engineering quality alone isn't enough. Three pillars are **non-negotiable**:

1. **Cross-Browser & Marketplace Readiness** — Chrome, Edge and Firefox are designed-in targets, not afterthoughts. Technical compatibility ≠ store approval: this repo prepares and validates; no architecture guarantees acceptance or ranking.
2. **Permission Governance** — every permission has a functional, technical, verifiable justification. Least privilege without functional loss.
3. **Product Analytics & Measurement** — value is proven with Verified Value Events (VVEs), privacy-first. Installs are vanity; confirmed outcomes are value.

## The pipeline

```
                 ┌──────────────────────┐
   change request│   code-quality       │  architecture & structure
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
                 │ accessibility        │  WCAG 2.2
                 │ seo-in-code          │  technical SEO
                 │ product-analytics    │  events, VVEs, KPIs
                 └─────────┬────────────┘
                           ▼
                 ┌──────────────────────┐
                 │ testing              │  unit/integration/a11y/
                 │                      │  cross-browser regression
                 └─────────┬────────────┘
                           ▼
                 ┌──────────────────────┐
                 │ engineering-audit    │  6-dimension scored report
                 └─────────┬────────────┘
                           ▼
                 ┌──────────────────────┐
                 │ release-audit        │  GATE: 15 evidence-backed
                 │                      │  checks → PASS/FAIL
                 └─────────┬────────────┘
                           ▼
                 ┌──────────────────────┐
                 │ versioning           │  semver, changelog,
                 │                      │  release notes (human
                 │                      │  approval to publish)
                 └──────────────────────┘
```

Not every change triggers every skill — the agent routes by task (see `AGENTS.md`). `/release-audit` is the exception: it always runs before a release.

## Skills

| Skill | Role |
|---|---|
| `/code-quality` | Architecture, modularity, maintainability — the foundation layer |
| `/permission-governance` | **Pillar**: permission-to-feature matrix, least privilege, host-pattern narrowing |
| `/i18n` | `_locales`, `messages.json`, `chrome.i18n`, plurals, RTL, fallback |
| `/accessibility` | WCAG 2.2, ARIA, keyboard nav, screen readers, contrast, focus |
| `/security` | CSP, message validation, storage of secrets, dependency risk |
| `/cross-browser` | **Pillar**: Chrome/Edge/Firefox APIs, MV3 portability, marketplace readiness |
| `/product-analytics` | **Pillar**: event taxonomy, Verified Value Events, privacy-first measurement, stakeholder reports |
| `/seo-in-code` | Semantic HTML, metadata, technical discoverability — code-side only |
| `/testing` | Unit, integration, a11y, cross-browser and regression testing |
| `/engineering-audit` | Scored report: a11y 20% · security+permissions 20% · quality 15% · cross-browser 15% · i18n 15% · analytics 15% |
| `/release-audit` | **Gate**: 15-check go/no-go with evidence; blocks on critical failures |
| `/versioning` | Semantic versioning, changelog, manifest version, release checklist |

## Non-negotiable rules

1. **Evidence over claims**: no audit finding or release check without verifiable artifacts; label `[verified]`/`[estimate]`/`[needs-manual-test]`.
2. **Compatibility is tested, not assumed**: "installs in 3 browsers" ≠ compatible — functional tests per browser are required for release claims.
3. **Permissions earn their place**: every permission maps to a feature with code evidence, or it's removed.
4. **Value is measured in outcomes**: VVEs (deduplicated confirmed results), not clicks. No URLs, history, or page content in analytics — ever.
5. **Accessibility is measurable**: WCAG criteria + automated tooling where applicable.
6. **No version bump without reason**: every version change maps to a documented semver decision.
7. **Skills evolve**: real bugs → skill improvements with reproducible examples, validated before entering the standard.
8. **Humans publish**: `/release-audit` PASS ≠ store submission — explicit approval always required.

## Relationship to sibling repos — the value chain

- **Growth-Engineering-Standard** decides *where* to grow — and researches **all three marketplaces** (Chrome Web Store, AMO, Edge Add-ons), not just one.
- **This repo** decides *how well* the product is built and *whether it can prove its value* — compatibility, permissions, analytics instrumentation, quality gates.
- **README-Engineering-Standard** decides how the product is *presented* — including turning verified metrics (VVEs, audit scores) into portfolio evidence.

Chain: Engineering instruments VVEs → Growth uses the data for market decisions → README presents verified impact.

## Status

v0.2 — three mandatory pillars added (cross-browser readiness, permission governance, product analytics) + `/release-audit` gate. First real run: DevToolsEnabler (audit + V8.6 shipped; analytics instrumentation pending).
