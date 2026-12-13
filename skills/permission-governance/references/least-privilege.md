# Least-privilege alternatives

Common over-privileged patterns and their narrower replacements.

## "I need to run code on pages the user visits"

- **Over-privileged**: `tabs` + `host_permissions: <all_urls>` + static `content_scripts` on all sites
- **Better**: `activeTab` + `scripting.executeScript` on user gesture (click action, context menu). Access is temporary and per-tab.
- **Trade-off**: doesn't work for passive/always-on features — those legitimately need host perms, but scope them.

## "I need to read tab URLs"

- `tabs` permission exposes url/title/favIconUrl for ALL tabs
- With matching `host_permissions`, `tab.url` is already accessible — `tabs` may be redundant (verify per API: `tabs.query` result filtering by url needs host perms, not `tabs`)

## "I need persistent background behavior"

- `background.scripts` (MV2 persistent page) → `background.service_worker` (MV3, ephemeral). Store state in `chrome.storage`, register listeners at top level so they survive SW restart.

## "I need to modify network requests"

- `webRequest` (blocking) → `declarativeNetRequest` (declarative rules, no request content access). DNR has per-browser rule caps — check `/cross-browser`.

## "I need user data across devices"

- `storage.sync` has quotas (~100KB, sync limits) — use `storage.local` for larger data; sync only true preferences.

## "I need to show notifications"

- `notifications` permission vs `badge`/`action` UI — if an in-extension indicator suffices, skip the permission (notifications also have platform rate limits).

## Decision rule

Replace only when the alternative preserves the feature. Document any case where broad permission is genuinely core to the product — that's a legitimate finding of "necessary", not a failure.
