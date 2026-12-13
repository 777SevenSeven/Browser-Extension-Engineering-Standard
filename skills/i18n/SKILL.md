---
name: i18n
description: Implement and audit internationalization of browser extension code — _locales/messages.json, chrome.i18n, hardcoded strings, plurals, date/number formatting, RTL. Use when adding a language, fixing locale bugs, or auditing UI text. Complements Growth-Engineering-Standard's internationalization (which decides WHICH languages — this skill implements HOW).
---

# Internationalization (code-level)

## Objective

Make every user-facing string locale-aware and every layout resilient to translation length, plural rules and RTL scripts.

## Boundary with sibling repo

`Growth-Engineering-Standard/skills/internationalization` decides **which markets/languages deserve investment**. This skill implements the chosen languages correctly in code. Never use this skill to argue for or against a language — that's the orchestrator's job.

## When to use

- "Add support for language X"
- Hardcoded strings found in popup/options/content scripts
- Broken layout in a locale, missing translation keys, plural bugs
- Pre-release i18n audit

## When not to use

- Deciding which languages to support (→ Growth-Engineering-Standard `/internationalization`)
- Translating store listing copy (→ `/store-optimization`)

## Workflow

### 1. Inventory

- Read `manifest.json` → `default_locale`, declared `_locales` folders
- Scan for user-facing strings: HTML text nodes, `alert()`/`confirm()`, `title`/`placeholder`/`aria-label` attributes, JS template literals rendered to UI
- Separate: UI strings (must be localized) vs. internal identifiers/logs (must NOT be localized)

### 2. Architect

- All user-facing strings live in `_locales/<lang>/messages.json`
- HTML uses `__MSG_key__` in text/attributes; JS uses `chrome.i18n.getMessage('key')`
- Dynamic content uses `getMessage` placeholders (`$1`, `$2`) or `chrome.i18n.getMessage` with substitutions — never string concatenation of translated fragments
- Plurals use ICU-style `placeholders` + `chrome.i18n.getMessage` substitution patterns per platform — see `references/messages-json.md`

### 3. Implement

- Add missing keys to `en` (or `default_locale`) first, then target locales
- Keep key names semantic and stable (`settings.themeLabel`, not `text1`)
- Dates/numbers/currency via `Intl.*` APIs, not manual formatting
- RTL: use logical CSS properties (`margin-inline-start`, not `margin-left`); test with `dir="rtl"`

### 4. Validate

- Every declared locale has complete key coverage (missing keys silently fall back — check explicitly)
- **Verify every message is non-empty** — run a programmatic check across all `messages.json` files; empty strings render as blank UI and are worse than fallback
- When bulk-adding keys to many locales: inject via script, then diff key sets AND check for empty/corrupted values. If a locale can't be properly translated in-session, fall back to `default_locale` text and flag `[needs-native-review]` — never ship empty or placeholder strings
- Pseudo-localization test: expand strings ~30-40% length, inject accented chars, verify no truncation/overlap
- Set `document.documentElement.lang`/`dir` from `chrome.i18n.getUILanguage()` — a hardcoded `lang` attribute fails WCAG 3.1.1 for every non-default locale (found in DevToolsEnabler v8.5)
- Switch locale → reload → verify no `__MSG_` leaks in UI

## Rules

- **Translated ≠ internationalized**: layout, plurals and RTL must be verified per locale, not assumed
- Never concatenate translated fragments (`getMessage('a') + getMessage('b')` breaks grammar in most languages)
- `default_locale` must always be complete — it is the fallback for every missing key
- Log messages and error codes stay in English; only user-facing text is localized
- **The package's `_locales/` is the source of truth for store languages.** Stores can only display/update listing locales that exist in the shipped package (`manifest.name`/`description` keys drive the localized store name/summary). A language absent from `_locales` cannot appear on the store listing — coordinate with Growth-Engineering-Standard `/internationalization` for which markets to ship, and flag the package-locale list in the release manifest so `/release-governance` can verify listing coverage

## Validation

- Key-coverage diff across locales = 0 missing keys
- No hardcoded user-facing strings remain (grep for suspicious literals)
- Pseudo-locale layout check passes
- `engineering-audit` i18n dimension improves

## References

- `references/messages-json.md` — messages.json spec, placeholders, plurals
- Chrome docs: `developer.chrome.com/docs/extensions/reference/api/i18n`
