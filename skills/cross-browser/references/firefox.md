# Firefox / Gecko specifics

## Store

Firefox Add-ons (AMO) — listing requires `browser_specific_settings.gecko`:

```json
"browser_specific_settings": {
  "gecko": {
    "id": "extension-id@domain",
    "strict_min_version": "115.0"
  }
}
```

- `id` must be stable and unique (reverse-DNS convention); it becomes the AMO add-on ID — coordinate before first submission
- `strict_min_version` gates install on old Firefox versions

## Key points

- `browser.*` namespace returns promises natively; `chrome.*` also works with callbacks in MV3 (compat layer)
- MV3 supported (FF 109+); MV2 still accepted — choose MV3 unless a documented legacy need exists
- Firefox MV3 CSP is stricter in places — verify `content_security_policy` block
- Background: event pages (non-persistent by default in MV3-compatible mode)
- `storage.session` requires FF 115+
- `sidePanel` support arrived later — feature-detect
- AMO has its own review lints (`web-ext lint`)
- Data collection: AMO requires disclosure of any transmitted user data — critical for `/product-analytics` events
