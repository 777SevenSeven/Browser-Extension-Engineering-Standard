# Extension API compatibility quick matrix

Verify against current docs before relying on this — support changes. Sources: developer.chrome.com/docs/extensions/reference, developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions.

| API / feature | Chrome MV3 | Edge | Firefox MV3 | Notes |
|---|---|---|---|---|
| `chrome.action` | ✅ | ✅ | ✅ (`browser.action`) | popup, icons, badge |
| `chrome.scripting.executeScript` | ✅ | ✅ | ✅ | `world`, `injectImmediately` — check FF version |
| `chrome.storage.local/sync` | ✅ | ✅ | ✅ | sync quotas differ |
| `chrome.storage.session` | ✅ | ✅ | ✅ FF115+ | ephemeral, cleared on restart |
| `chrome.sidePanel` | ✅ | ✅ | ⚠️ later | feature-detect |
| `chrome.offscreen` | ✅ | ✅ | ⚠️ check | DOM-needing APIs workaround |
| `declarativeNetRequest` | ✅ | ✅ | ✅ (limits differ) | static ruleset caps differ per browser |
| `chrome.contextMenus` | ✅ | ✅ | ✅ | |
| `chrome.notifications` | ✅ | ✅ | ✅ | |
| `chrome.debugger` | ✅ | ✅ | ⚠️ limited | heavy permission; avoid unless core |
| `chrome.identity` | ✅ | ✅ | ⚠️ partial | OAuth flows differ |
| `chrome.runtime.sendMessage` | ✅ | ✅ | ✅ | promise vs callback style differs |
| `externally_connectable` | ✅ | ✅ | ✅ | allowlist only |
| `chrome.i18n` | ✅ | ✅ | ✅ | `__MSG_` in manifest + `getMessage` |

## Rules

- Never assume parity — check the matrix AND current docs
- Callback vs promise: `browser.*` promises everywhere in FF; Chrome supports promises on many APIs — pick one convention per codebase (see `/code-quality`)
- When an API is missing on one target: feature-detect + degrade, and record in the Compatibility Matrix deliverable
