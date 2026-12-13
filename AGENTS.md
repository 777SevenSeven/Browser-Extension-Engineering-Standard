# Agent rules — Browser Extension Engineering Standard

## Skill routing

1. Unknown scope → `/engineering-audit` first; it produces the scored baseline and identifies which skills apply.
2. Then route by task:

- New feature / refactor / "clean this up" → `/code-quality`
- "Add language X" / hardcoded strings / locale issues → `/i18n`
- "Make it accessible" / a11y audit / keyboard/screen reader issues → `/accessibility`
- HTML/metadata/structured content changes → `/seo-in-code`
- Permissions, CSP, messaging, storage, dependencies → `/security`
- Chrome/Firefox/Edge differences, manifest issues → `/compatibility`
- Before release / after changes / regressions → `/testing`
- "Bump version" / release / changelog → `/versioning`

## Execution hierarchy

For non-trivial changes, run skills in dependency order — later skills verify earlier ones:

```
code-quality → i18n → accessibility → security → compatibility → seo-in-code → testing → engineering-audit → versioning
```

Skip skills that don't apply (a README-only change doesn't need a full compatibility audit), but never skip `testing` + `versioning` before a release.

## Binding rules

- Every finding carries evidence (file/line) + confidence label
- Semver is binding: version bump type must match the actual change
- Accessibility claims require WCAG criteria references — no vibes
- Nothing publishes to a store without explicit human approval
- Every real-world bug found → propose a skill improvement (reproducible example + justification); standards enter only after validation
