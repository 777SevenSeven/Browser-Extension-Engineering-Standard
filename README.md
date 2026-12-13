# Browser Extension Engineering Standard

> *Every feature must be measurable. Every release must be recoverable. Every change must preserve the product's integrity.*

A modular system of Agent Skills that governs browser extensions as **products**: technically sound, permission-minimal, cross-marketplace ready, measurable — and releasable only through evidence-backed gates.

The **build-quality and measurement** layer of the standard. The delivery-safety layer (git governance, feature lifecycle, release management, disaster recovery) lives in [Release-Safety-Standard](https://github.com/777SevenSeven/Release-Safety-Standard). Complements [Growth-Engineering-Standard](https://github.com/777SevenSeven/Growth-Engineering-Standard) and [README-Engineering-Standard](https://github.com/777SevenSeven/README-Engineering-Standard).

## The mandatory pillars

Three pillars are **non-negotiable** in this repo (two more — release safety, feature governance — live in Release-Safety-Standard):

1. **Cross-Browser & Marketplace Readiness** — Chrome, Edge and Firefox are designed-in targets. Technical compatibility ≠ store approval.
2. **Permission Governance** — every permission has a functional, technical, verifiable justification.
3. **Product Analytics & Measurement** — value proven with Verified Value Events (VVEs), privacy-first.

## The pipeline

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
                 │ versioning           │  semver, changelog,
                 │                      │  tags, release notes
                 └──────────────────────┘
```

Upstream (Release-Safety-Standard): `git-workflow` → `feature-management` → `experimentation`. Downstream: `release-management` (freeze/rollout/rollback) → publish → `disaster-recovery` if needed.

## Skills

| Skill | Role |
|---|---|
| `/code-quality` | Architecture, modularity, maintainability — the foundation layer |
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
| `/versioning` | Semantic versioning, changelog, manifest version, release checklist |

## Relationship to sibling repos — the value chain

- **Browser-Extension-QA** — proves the product actually works: functional/UI/storage/analytics/accessibility/cross-browser/regression testing with evidence-backed reports.
- **Release-Safety-Standard** — the delivery-safety layer: git governance, feature lifecycle, experimentation, release management, disaster recovery.
- **Growth-Engineering-Standard** decides *where* to grow — researches **all three marketplaces**.
- **This repo** decides *how well* the product is built and *whether it proves its value*.
- **README-Engineering-Standard** decides how it's *presented* — turning verified metrics into portfolio evidence.

Chain: Engineering instruments VVEs → QA proves behavior with evidence → Growth uses data for market decisions → README presents verified impact → Release-Safety governs how changes ship and recover.

## Status

v0.4 — safety-layer skills extracted to Release-Safety-Standard; this repo is now purely build-quality + measurement (12 skills).
