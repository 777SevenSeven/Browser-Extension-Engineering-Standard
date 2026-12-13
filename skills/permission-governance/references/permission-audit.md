# Permission audit checklist

## Inventory surfaces

- [ ] `permissions[]` — each entry mapped
- [ ] `optional_permissions[]` — each entry mapped + runtime request path verified
- [ ] `host_permissions[]` — each pattern justified
- [ ] `content_scripts[].matches` — each pattern justified
- [ ] `web_accessible_resources[].matches` — minimal?
- [ ] Implicit needs: `tabs` (for `tab.url/title/favIconUrl`), host perms (for cross-origin fetch), `cookies`, `webNavigation`, etc.

## API → permission quick map

| API | Requires |
|---|---|
| `chrome.tabs.query` + `tab.url` | `tabs` OR matching `host_permissions` |
| `chrome.tabs.reload` | none (tabId known) |
| `chrome.scripting.executeScript` | `scripting` + host perm or `activeTab` |
| `chrome.storage.*` | `storage` |
| `chrome.contextMenus` | `contextMenus` |
| `chrome.notifications` | `notifications` |
| `chrome.cookies` | `cookies` + host perms |
| `fetch()` to arbitrary origin from SW | host permission for that origin |
| `chrome.debugger` | `debugger` (heavy — avoid) |
| `chrome.history` | `history` |

## Removal test

For each removal candidate:

1. Grep for API usage that depends on it
2. Remove from manifest
3. Load unpacked → exercise every feature flow
4. Check console for permission errors
5. Repeat per target browser (`/cross-browser`)

## Report format

See `templates/permission-audit.md`.
