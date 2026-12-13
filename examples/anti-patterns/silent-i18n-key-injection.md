# Anti-pattern: silent i18n key injection

**Found in:** DevToolsEnabler V8.6 development (2026-12-13)
**Skill updated:** `/i18n`

## What happened

Adding 14 new i18n keys across 11 locales via bulk script. The agent's generation of CJK (zh) and Cyrillic (ru) strings repeatedly produced truncated/corrupted fragments — empty strings and punctuation-only values — which were written to `messages.json` and only caught by a post-write verification pass.

## Root cause

No validation step between "write translations" and "commit". Empty `message` values pass JSON validation and key-coverage checks — they only fail at render time (blank UI).

## Rule produced

`/i18n` validation now requires: programmatic non-empty check across all locales + English/`default_locale` fallback + `[needs-native-review]` flag when a locale can't be properly translated in-session.

## Reproducible check

```python
import json, glob
en = json.load(open("_locales/en/messages.json", encoding="utf-8"))
for f in glob.glob("_locales/*/messages.json"):
    d = json.load(open(f, encoding="utf-8"))
    for k in en:
        assert k in d and d[k].get("message"), f"{f}:{k} empty/missing"
```
