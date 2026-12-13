# Checklist — Browser Extension Engineering Standard

Agent checklist for build-quality and measurement work on a browser extension.

**Prerequisites:** product/market context from Growth-Engineering-Standard (or standalone engineering task).
**Next repo:** Browser-Extension-QA (behavioral validation + evidence) → then Release-Safety-Standard (delivery safety) → then README-Engineering-Standard.

## 1. Baseline

- [ ] `/engineering-audit` run → dated report in `audits/`
- [ ] Known gaps listed with evidence (file:line)

## 2. Code quality

- [ ] `/code-quality` assessment done; refactors scoped to branches (Release-Safety `/git-workflow`)
- [ ] No dead code, no debug `console.log` noise in shipped paths

## 3. Permission governance (PILLAR)

- [ ] `/permission-governance` matrix complete — every permission/host pattern justified with code evidence
- [ ] Unused permissions removed; `templates/permission-audit.md` output saved

## 4. Internationalization

- [ ] `/i18n`: zero hardcoded user-facing strings; key coverage equal across locales
- [ ] Programmatic non-empty check passed for all `messages.json`
- [ ] `lang`/`dir` set dynamically; RTL spot-checked

## 5. Accessibility

- [ ] `/accessibility` audit on changed UI: keyboard path, focus visible, names/roles, contrast, `aria-live` for dynamic content
- [ ] axe-core/Lighthouse run where tooling exists; manual items labeled `[needs-manual-test]`

## 6. Security

- [ ] `/security`: message handlers validated, CSP sane, no secrets in `storage.sync`, deps audited

## 7. Cross-browser readiness (PILLAR)

- [ ] `/cross-browser`: API usage feature-detected; `browser_specific_settings.gecko` + top-level `icons` present
- [ ] Functional smoke test evidence per target browser (Chrome/Edge/Firefox) — or labeled `[untested]`

## 8. Product analytics (PILLAR)

- [ ] `/product-analytics`: event taxonomy defined; VVEs instrumented for core features; payloads privacy-clean per `standards/privacy-standard.md`

## 9. Technical SEO (if public pages exist)

- [ ] `/seo-in-code`: metadata unique per page, semantic HTML, structured data valid

## 10. Gates

- [ ] `/testing`: suite green; regressions covered; manual checklist status known
- [ ] `/release-audit`: all applicable checks have evidence (full gate required only before release)
- [ ] `/versioning`: semver decision documented; changelog updated if versioned

## Handoff

✅ This repo's checklist complete.

**Continue to:** [Browser-Extension-QA/CHECKLIST.md](https://github.com/777SevenSeven/Browser-Extension-QA/blob/main/CHECKLIST.md)
— prove features actually work: functional/UI/storage/analytics/accessibility/cross-browser/regression with evidence. Then Release-Safety for delivery.
