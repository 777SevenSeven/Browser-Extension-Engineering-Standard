# Event taxonomy

## Normalized envelope

Every first-party event uses this shape (fields may be extended, never weakened):

```json
{
  "product": "devtools-enabler",
  "browser": "chrome|firefox|edge",
  "event": "snake_case_event_name",
  "timestamp": "ISO-8601",
  "count": 1,
  "props": { }
}
```

- `browser` derived from `navigator.userAgent`/API detection at emission time — needed because store dashboards don't share data
- `props` allowed only for non-identifying dimensions: locale (`pt-BR`), platform (`win/mac/linux`), app version. **Never**: URL, domain, tab title, page content, user ID, IP-derived identity
- `count` supports batched aggregates (`count: 47` for "47 blocks today")

## Naming conventions

`<object>_<action>` or `<object>_<action>_<result>`:

- `extension_installed`, `extension_activated`
- `feature_attempted` → `feature_succeeded` / `feature_failed`
- `setting_changed` (with `props.setting` non-sensitive key only)

## Standard funnel events

| Event | Stage | Notes |
|---|---|---|
| `extension_installed` | acquisition | fires once per install; dedupe by install ID or omit if store stats suffice |
| `extension_activated` | activation | first VVE-capable action completed |
| `feature_attempted` | engagement | user invoked the feature |
| `value_delivered` (VVE) | value | confirmed outcome, deduplicated |
| `feature_failed` | quality | error path taken |
| `session_started` | engagement | optional; respect retention concerns |

## Product-specific example (DevTools Enabler)

| Event | Business question |
|---|---|
| `devtools_protection_enabled` | how many sites get protection? |
| `devtools_block_detected` | is the site trying to block? (attempt) |
| `devtools_value_delivered` | confirmed unblock, deduped per site+session (VVE) |
| `devtools_extreme_mode_toggled` | adoption of advanced mode |
| `popup_opened` | engagement depth |

Note: block events aggregate per session — sending every keystroke would be noise and a privacy problem.
