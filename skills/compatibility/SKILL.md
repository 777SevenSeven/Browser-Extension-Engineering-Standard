---
name: compatibility
description: Ensure browser extensions work across Chrome, Edge and Firefox (and MV2/MV3 realities) — manifest differences, API availability, polyfills, feature detection, per-browser testing. Use when adding features that use extension APIs, changing the manifest, or as part of pre-release cross-browser validation.
---

# Cross-Browser Compatibility

## Objective

One codebase, multiple engines. Chrome/Edge (Chromium) share APIs; Firefox (Gecko) diverges on manifest details, API names and behaviors. Changes that work in Chrome can silently break Firefox.

## When to use

- Any change touching `manifest.json`
- Using extension APIs (`chrome.*` vs `browser.*`)
- Adding features (new APIs have uneven support)
- Pre-release cross-browser check
- Bug reports specific to one browser

## When not to use

- Pure logic refactors with no API/manifest impact

## Workflow

### 1. Know the targets

Confirm which browsers the extension ships to (check repo docs/store presence). Default assumption: **Chrome + Edge + Firefox**. Safari only if the project targets it.

### 2. Manifest compatibility

| Area | Chrome/Edge | Firefox |
|---|---|---|
| Manifest version | MV3 only (MV2 deprecated) | MV2 still supported; MV3 supported |
| `browser_specific_settings` | n/a | `applications.gecko` (id, strict_min_version) |
| Action API | `chrome.action` | `browser.action` |
| Promises | callbacks (MV3 still supports, promises increasingly) | `browser.*` returns promises natively |

Decide: **MV3-only** (simplest, Chrome-future-proof, requires Firefox MV3 support check) vs **dual-manifest build** (only if Firefox MV2 is genuinely needed — adds build complexity).

### 3. API layer

- Prefer `browser.*` promise API with a thin wrapper, or callbacks consistently — don't mix styles
- Check API existence before use: `if (chrome.sidePanel)` — feature detection over UA sniffing
- APIs with uneven support: `sidePanel` (Chrome-only until recently; Firefox status varies), `offscreen` documents, declarativeNetRequest rules limits, `chrome.debugger`
- Polyfill only when the API is core to the feature — each polyfill is maintenance debt

### 4. Behavior differences

- Extension ID differs per store → don't hardcode it
- CSP differs (Firefox MV3 stricter in places)
- Content script injection timing/ordering can differ
- `storage` areas and sync quotas differ
- i18n: `chrome.i18n` vs `browser.i18n` — same shape, different namespace

### 5. Validate per browser

- Load unpacked in each target browser and smoke-test critical flows
- Check browser consoles for API-not-found errors
- Verify store-specific assets (`icons`, `browser_specific_settings`)

## Rules

- Feature detection, never user-agent sniffing
- Unsupported feature → graceful degradation, not crash
- Document per-browser limitations in README/known-issues
- If a feature is Chrome-only, say so explicitly in the manifest/docs rather than letting it fail silently

## Validation

- Smoke test passes on every declared target browser
- No `chrome.*`/`browser.*` namespace errors in consoles
- Manifest validates against each target's requirements
- `engineering-audit` compatibility score reflects tested reality

## References

- `developer.chrome.com/docs/extensions/develop/concepts/browser-compatibility` (compatibility tables)
- MDN WebExtensions docs (`developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions`)
- `references/browser-differences.md` — quick-diff table (create on first real divergence found)
