# Browser Extension Engineering Standard

A modular system of Agent Skills that keeps browser extensions **technically sound**: versioned, internationalized, accessible, secure, cross-browser compatible, tested and maintainable.

Not a growth/discovery tool. An engineering quality operating system for browser extensions (Chrome, Edge, Firefox, Safari where applicable). Complements [Growth-Engineering-Standard](https://github.com/777SevenSeven/Growth-Engineering-Standard) and [README-Engineering-Standard](https://github.com/777SevenSeven/README-Engineering-Standard).

## The pipeline

```
                 ┌──────────────────────┐
   change request│   code-quality       │  architecture & structure
                 └─────────┬────────────┘
                           ▼
   ┌────────────┬──────────────────────┬─────────────┐
   ▼            ▼                      ▼             ▼
┌────────┐ ┌──────────┐          ┌───────────┐ ┌──────────┐
│  i18n  │ │accessib. │          │ security  │ │compatib. │
│locale  │ │WCAG/ARIA │          │perms/CSP  │ │MV3/brows.│
└───┬────┘ └────┬─────┘          └─────┬─────┘ └────┬─────┘
    └───────────┴──────────┬───────────┴────────────┘
                           ▼
                 ┌──────────────────────┐
                 │ seo-in-code          │  semantic HTML, metadata,
                 │ (technical SEO)      │  discoverability in code
                 └─────────┬────────────┘
                           ▼
                 ┌──────────────────────┐
                 │ testing              │  unit/integration/a11y/
                 │                      │  cross-browser regression
                 └─────────┬────────────┘
                           ▼
                 ┌──────────────────────┐
                 │ engineering-audit    │  scored report before/after
                 └─────────┬────────────┘
                           ▼
                 ┌──────────────────────┐
                 │ versioning           │  semver bump, changelog,
                 │                      │  manifest version, release
                 └──────────────────────┘
```

Not every change triggers every skill — the agent routes by task (see `AGENTS.md`).

## Skills

| Skill | Role |
|---|---|
| `/code-quality` | Architecture, modularity, maintainability — the foundation layer |
| `/i18n` | `_locales`, `messages.json`, `chrome.i18n`, plurals, RTL, fallback |
| `/accessibility` | WCAG 2.2, ARIA, keyboard nav, screen readers, contrast, focus |
| `/seo-in-code` | Semantic HTML, metadata, technical discoverability — code-side only |
| `/security` | Least-privilege permissions, CSP, message validation, secure storage |
| `/compatibility` | Manifest V3, Chrome/Edge/Firefox differences, feature detection |
| `/testing` | Unit, integration, a11y, cross-browser and regression testing |
| `/engineering-audit` | Scored report across 5 dimensions (a11y 25%, security 25%, quality 20%, compat 15%, i18n 15%) |
| `/versioning` | Semantic versioning, changelog, manifest version, release checklist |

## Non-negotiable rules

1. **Evidence over claims**: no audit finding without a verifiable location (file/line); label everything `[verified]`/`[estimate]`/`[needs-manual-test]`.
2. **Accessibility is measurable**: audits use WCAG criteria and automated tooling (axe-core, Lighthouse) where applicable — never claim conformance from source review alone.
3. **No version bump without reason**: every version change maps to a semver decision documented in the changelog.
4. **Skills evolve**: when a real bug is found in an extension, propose an improvement to the relevant skill with a reproducible example. Standards enter only after validation.
5. **Never auto-publish**: releases and store submissions require explicit human approval.

## Relationship to sibling repos

- **Growth-Engineering-Standard** decides *where* to grow (markets, keywords, listings).
- **This repo** decides *how well* the product is built (code quality, a11y, i18n implementation, security, releases).
- **README-Engineering-Standard** decides how the product is *presented* (READMEs, docs).

## Status

v0.1 — skills scaffolded. First runs: pending real extension audits.
