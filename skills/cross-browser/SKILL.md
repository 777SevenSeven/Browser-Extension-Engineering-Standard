---
name: cross-browser
description: Ensure browser extensions work across Chrome, Edge and Firefox from day one — API differences, Manifest V3 portability, chrome.* vs browser.*, service worker vs background script, marketplace packaging and readiness. Use when adding features using extension APIs, changing the manifest, targeting a new browser/store, or pre-release cross-browser validation. Compatibility ≠ marketplace approval — this skill prepares and validates, never guarantees acceptance.
---

# Cross-Browser & Marketplace Readiness

## Objective

One codebase, three ecosystems — designed for portability from the start, not retrofitted. Technical compatibility and store approval are different things: this skill prepares and validates; no architecture guarantees approval or ranking.

## Targets

| Browser | Engine | Store | Notes |
|---|---|---|---|
| Chrome | Chromium | Chrome Web Store | MV3 only; strictest review automation |
| Edge | Chromium | Edge Add-ons (Partner Center) | Shares Chromium APIs; own review pipeline |
| Firefox | Gecko | Firefox Add-ons (AMO) | MV2 still accepted; MV3 supported; `browser.*` promises native |

## When to use

- Any change touching `manifest.json` or extension APIs
- Adding a feature (check API support per browser BEFORE implementing)
- Store submission prep for a new marketplace
- Bug reports specific to one browser
- Pre-release cross-browser validation

## When not to use

- Pure logic refactors with no API/manifest impact
- Store listing copy/keywords (→ Growth-Engineering-Standard)

## Workflow

### 1. API compatibility check

Before using any `chrome.*` API, check per-browser support (see `references/api-compatibility.md`). Rules:

- **Feature detection over UA sniffing**: `if (chrome.sidePanel)`, never `if (isFirefox)`
- Prefer `browser.*` promise API behind a thin wrapper, or pick one style consistently
- Uneven-support APIs (`sidePanel`, `offscreen`, `declarativeNetRequest` rule limits, `chrome.debugger`): gate behind detection + graceful degradation
- Polyfill only when the API is core to the feature — each polyfill is debt

### 2. Manifest portability

- MV3 target for all three (Firefox MV3 supported since FF 109+); MV2 only if a legacy Firefox requirement is documented
- `browser_specific_settings.gecko` block (`id`, `strict_min_version`) for AMO
- Top-level `icons` (store listing icon source) + `action.default_icon`
- Per-browser manifest differences: see `references/manifest-differences.md` (create on first divergence)

### 3. Runtime differences

- Extension ID differs per store → never hardcode
- CSP strictness differs (Firefox MV3 stricter in places)
- Content script timing/ordering can differ
- `storage.sync` quotas and behaviors differ
- Service worker lifecycle: Chrome MV3 SW vs Firefox event pages — persistent state must live in `chrome.storage`, not module globals

### 4. Test in all three — mandatory

**Installing successfully in three browsers proves nothing.** Run functional smoke tests in each: popup opens, main action works, options persist, no console errors, content script behaves. Produce the deliverables below.

### 5. Deliverables (required for release claims)

| Deliverable | Content |
|---|---|
| Compatibility Matrix | API/feature × browser support table |
| Browser Test Report | Functional results per browser (what ran, what passed, `[needs-manual-test]` items) |
| Manifest Validation | Per-platform manifest check results |
| Build Artifacts | Packages/zips per store if formats differ |
| Marketplace Readiness | Per-store submission checklist status |

Use `templates/compatibility-report.md`.

## Rules

- Declare compatibility only for browsers with **executed functional tests** — label untested ones `[untested]`
- Unsupported feature → graceful degradation, documented — never silent failure
- Document per-browser limitations in README/known-issues
- Coordinate with `/permission-governance`: broader host permissions don't fix API gaps

## Validation

- Functional smoke test executed per declared target browser
- No `chrome.*`/`browser.*` namespace errors in consoles
- Manifest validates against each target's requirements
- `engineering-audit` compatibility dimension reflects **tested** reality

## References

- `references/chrome.md` — Chromium/Chrome Web Store specifics
- `references/firefox.md` — Gecko/AMO specifics
- `references/edge.md` — Edge Add-ons specifics
- `references/api-compatibility.md` — API support matrix
- `references/marketplace-readiness.md` — per-store packaging & review notes
