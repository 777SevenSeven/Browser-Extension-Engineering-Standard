# messages.json reference

Spec for `_locales/<locale>/messages.json` used by `chrome.i18n` / `browser.i18n`.

## Basic entry

```json
{
  "appName": {
    "message": "My Extension",
    "description": "Extension name shown in stores"
  },
  "settingsThemeLabel": {
    "message": "Theme",
    "description": "Label for theme selector"
  }
}
```

- Keys: `^[a-zA-Z0-9_]+$` — no dots/hyphens in the JSON key itself; hierarchy lives in naming convention (`section_element_purpose`)
- `description` is for translators — write it well, it's not optional polish
- Max ~100KB per locale file (Chrome limit); plan key structure accordingly

## Placeholders

```json
"itemsSelected": {
  "message": "$1 item(s) selected",
  "placeholders": {
    "count": { "content": "$1", "example": "5" }
  }
}
```

Use: `chrome.i18n.getMessage('itemsSelected', [count])`

## Plurals

Use `chrome.i18n.getMessage` with quantity substitution, or ICU MessageFormat where the platform supports it. Key rule: **never concatenate** — `"You have " + n + " items"` breaks in Russian/Japanese/etc.

## Usage in HTML

```html
<title>__MSG_appName__</title>
<button aria-label="__MSG_settingsThemeLabel__">…</button>
```

Manifest fields (`name`, `description`, `action.default_title`) also use `__MSG_key__`.

## Fallback & coverage

- Missing key in active locale → falls back to `default_locale` → missing there = silent empty string. **Always verify coverage explicitly.**
- Keep `en` (or `default_locale`) as source of truth; other locales mirror its key set exactly.
