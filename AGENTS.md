# Agent rules — Browser Extension Engineering Standard

## Skill routing

1. Unknown scope → `/engineering-audit` first; it produces the scored baseline and identifies which skills apply.
2. Then route by task:

- New feature / refactor / "clean this up" → `/code-quality`
- Manifest permissions, host patterns, "do we need this permission?" → `/permission-governance`
- "Add language X" / hardcoded strings / locale issues → `/i18n`
- "Make it accessible" / a11y audit / keyboard/screen reader issues → `/accessibility`
- HTML/metadata/structured content changes → `/seo-in-code`
- `chrome.*`/`browser.*` APIs, manifest portability, Firefox/Edge issues, store submission prep → `/cross-browser`
- "Track usage" / "prove value" / KPIs / instrumentation / impact reports → `/product-analytics`
- Before release / after changes / regressions → `/testing`
- "How good is this extension?" / scored assessment → `/engineering-audit`
- "Ready to release?" / version bump / store submission → `/release-audit` FIRST, then `/versioning`

## Execution hierarchy

For non-trivial changes, run skills in dependency order — later skills verify earlier ones:

```
code-quality → permission-governance → i18n → accessibility → security
→ cross-browser → seo-in-code → product-analytics → testing
→ engineering-audit → release-audit → versioning
```

Skip skills that don't apply (a README-only change doesn't need a full compatibility audit), but **never skip `/release-audit` + `/versioning` before a release**.

## Binding rules

- Every finding carries evidence (file/line, test output, report) + confidence label
- The three pillars are mandatory: cross-browser readiness, permission governance, product analytics — a release missing any of them is incomplete, not just unscored
- Semver is binding: version bump type must match the actual change
- Accessibility claims require WCAG criteria references — no vibes
- Analytics never collects URLs, history, page content, or identifiers — privacy-standard.md is binding
- Compatibility claims require executed functional tests per browser — "it installed" is not evidence
- Nothing publishes to a store without explicit human approval — `/release-audit` PASS is necessary, not sufficient
- Every real-world bug found → propose a skill improvement (reproducible example + justification); standards enter only after validation
