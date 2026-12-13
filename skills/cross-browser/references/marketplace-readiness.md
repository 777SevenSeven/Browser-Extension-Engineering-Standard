# Marketplace readiness notes

Compatibility gets you installable; readiness gets you submittable. Approval is never guaranteed — these are preparation checklists, not promises.

## Chrome Web Store

- MV3 mandatory for new listings
- Permission justifications required for sensitive permissions (`tabs`, `history`, `<all_urls>` hosts, `debugger`)
- Single purpose policy: the extension must have one clear purpose
- Privacy practices tab: must disclose data collection/types
- Remote code forbidden
- Review SLA typically days; permission-heavy changes trigger deeper review

## Firefox Add-ons (AMO)

- `browser_specific_settings.gecko.id` required and stable
- `web-ext lint` + `web-ext sign` for self-distribution; AMO submission via Developer Hub
- Data collection disclosure required (especially relevant to `/product-analytics`)
- MV2 still accepted — MV3 recommended for new work
- Source code review possible for listed extensions

## Edge Add-ons (Partner Center)

- Separate account/publisher profile from Chrome
- Similar policies to Chrome Web Store, separate enforcement
- Submission via Partner Center dashboard

## Universal pre-submission checks

- [ ] All permissions justified in permission matrix (`/permission-governance`)
- [ ] Privacy policy page covers analytics collection (if any)
- [ ] Icons: 16/48/128 store icons + action icons
- [ ] Screenshots per store specs (Growth-Engineering-Standard `/store-creative-optimization`)
- [ ] Version + changelog current (`/versioning`)
- [ ] No test/debug code, console.log noise, or dead permissions
- [ ] Works unpacked-loaded in all three browsers (functional test evidence)
