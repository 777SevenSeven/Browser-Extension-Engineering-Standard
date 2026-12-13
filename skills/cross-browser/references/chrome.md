# Chrome / Chromium specifics

## Store

Chrome Web Store — review combines automated checks + human review for permissions-sensitive items. MV3 mandatory for new submissions.

## Key points

- `manifest_version: 3` required; MV2 deprecated for new extensions
- Service worker (`background.service_worker`) — ephemeral, may be killed; no persistent globals
- `chrome.*` callback-style APIs; promises supported for many APIs but callbacks remain canonical
- `chrome.scripting` + `activeTab` preferred over broad static content scripts where feasible
- `host_permissions` trigger prominent permission warnings at install — justify each host pattern
- Remote code execution forbidden; all code must be bundled
- `web_accessible_resources` should list minimal resources with narrow `matches`
- CSP: `script-src 'self'` default; `wasm-unsafe-eval` only if required
- Store listing icon comes from manifest `icons` (16/48/128)
- `minimum_chrome_version` field available for gating features
