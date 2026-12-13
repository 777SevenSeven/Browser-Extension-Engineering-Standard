---
name: onboarding
description: Design and implement the extension lifecycle page — the bundled page opened in a new tab on first install (onboarding) and on version updates (what's-new), carrying changelog, honest social-proof metrics, and a review CTA. Use when adding install/update pages, release-note surfaces, or in-product conversion moments. Pairs with Growth-Engineering-Standard /store-reviews for the review funnel and /product-analytics for the events.
---

# Onboarding & Lifecycle Pages

## Objective

Turn the mandatory `runtime.onInstalled` moment into the highest-leverage surface in the product: orient first-time users, prove ongoing value to returning users, and route happy users to a store review — all in one bundled, offline-safe page opened in a new tab.

## When to open the page

```js
chrome.runtime.onInstalled.addListener((details) => {
  if (details.reason === 'install' || details.reason === 'update') {
    const firstRun = details.reason === 'install';
    chrome.tabs.create({
      url: chrome.runtime.getURL(firstRun ? 'onboarding.html' : 'whats-new.html'),
    });
    // chrome.tabs.create opens a foreground tab by default — that IS the
    // "new_blank" behavior. Do NOT use active:false unless the product
    // intentionally backgrounds it.
  }
});
```

- `install` → onboarding flow; `update` → what's-new for that version; `chrome_update`/`shared_module_update` → never show UI.
- Chrome may throttle tab creation during install — acceptable; the page is also reachable from the popup ("What's new" link) as fallback.

## Page anatomy (one page, mode-switched)

Single bundled HTML page (`onboarding.html` or `whats-new.html`) that renders by mode — keeps package small and code shared.

### 1. Onboarding mode (first install)

- What the product does in one sentence + the single most important action (for DevTools Enabler: "click the icon on a site that blocks F12")
- 3-step visual: enable → reload → devtools back
- Privacy statement matching store disclosures exactly
- Link to full docs / community

### 2. What's-new mode (update)

- **Changelog for THIS version only** — never a raw dump of the whole CHANGELOG.md. Source: a bundled `release-notes.json` generated at release time (offline-safe, versioned, CSP-clean). Do not fetch GitHub at runtime — adds a host permission and a failure mode for zero benefit.
- Highlight user-facing changes; group as Added / Fixed / Changed.

### 3. Social proof (both modes)

Show recent value metrics — but only numbers you can actually source:

| Metric | Honest source | Refresh |
|---|---|---|
| Installs / WAU | Store analytics export, snapshotted at release | Per release |
| Value delivered (unblocks, VVEs) | Aggregated local counter or telemetry dashboard | Per release |
| Version adoption | Store "active users by version" | Per release |

Rules:

- **Bundled snapshot, labeled**: `metrics.json` generated during release packaging (e.g. `{ "asOf": "2026-12-13", "chromeWAU": 79, "unblocks30d": 12400 }`). Always display the "as of" date.
- **Never fabricate or inflate.** If no fresh data exists, omit the section — a missing social-proof block beats a stale or invented one.
- **Never fetch metrics at runtime** from your own server unless the product already has a telemetry endpoint AND privacy disclosures cover it — an extra host permission for a marketing number is a bad trade.
- Copy framing: "X attempts restored this month" / "used by N people weekly" — outcome language, not vanity installs.

### 4. Review CTA (both modes, after value context)

- Only after the user has seen what's-new or completed onboarding — the page itself is the "value moment" for update viewers; for first installs keep the CTA secondary (they haven't experienced value yet — see `/store-reviews` timing rules).
- Honest copy: "Enjoying it? A review helps others find it." — never pre-select a rating, never imply the choice.
- Deep-link to the correct store per browser (detect via `navigator.userAgent`: Edg → Edge Add-ons, Firefox → AMO, else Chrome Web Store). Deep-linking is allowed; never intercept.
- Dismissible, remembered (`reviewPromptShown`/`onboardingCompleted` in `storage.local`), never gates functionality — store policies prohibit incentives and gating.

## Frequency & state rules

- `storage.local`: `onboardingCompleted`, `lastSeenVersion`, `reviewCtaDismissed`, `pageOpenCount`.
- Show what's-new at most once per version (skip if `lastSeenVersion === manifest.version`).
- Cap total auto-opens (e.g. ≤1 per version, and suppress if user closed 2+ consecutive what's-new pages without interacting).
- Always provide a permanent "What's new" / "Help" entry point in the popup so the page is reachable on demand.

## Telemetry events (feed `/product-analytics` + `/store-reviews` funnel)

`onboarding_shown` · `onboarding_completed` · `whats_new_viewed` · `review_cta_shown` · `review_cta_clicked` · `page_dismissed`

These join the store-reviews funnel: install → onboarding → activation → value → review CTA → store review.

## Technical requirements

- Page is an **extension page** (`chrome-extension://` URL) — no host permissions needed, full `chrome.*` API access.
- Localize with `_locales` like the popup (`__MSG_` or `getMessage`); set `document.documentElement.lang`/`dir` from `chrome.i18n.getUILanguage()`.
- Manifest V3 CSP: inline scripts/styles must be avoided or use `chrome.runtime.getURL` resources; keep it static HTML+CSS+JS.
- Must work fully offline — it is the fallback when network/store pages are unreachable.
- Keyboard accessible: logical tab order, visible focus, Escape-to-close affordance where applicable.

## Anti-patterns

- Fetching changelog/metrics from GitHub or a custom endpoint at runtime
- Showing fake, rounded-up, or unsourced numbers ("trusted by thousands")
- Review CTA on first install before any value moment, or gating features behind it
- Re-showing the same what's-new on every browser restart
- A separate page per locale or per store — one page, runtime detection

## Validation

- Fresh profile install → onboarding opens once, never again on restart
- Version bump → what's-new shows that version's notes only, once
- All 11 locales render (no `__MSG_` leaks, RTL ok for ar)
- Review link resolves to the correct store per user agent
- Events fire exactly once per real view/click; payloads privacy-clean
