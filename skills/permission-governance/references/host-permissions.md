# Host permissions & match patterns

## Pattern semantics

| Pattern | Matches |
|---|---|
| `<all_urls>` | Every http/https/file/ftp URL — maximum breadth, maximum review scrutiny |
| `*://*.example.com/*` | example.com + all subdomains, any path |
| `https://example.com/*` | exact host, any path, https only |
| `*://*.example.com/path/*` | path-scoped |

## Narrowing strategies

1. **Enumerate known targets**: if the feature only needs specific sites, list them — don't use `<all_urls>` "just in case"
2. **Scheme restriction**: `https://` only when http isn't needed
3. **Path restriction**: content scripts that only run on `/watch/*` don't need site-wide injection
4. **optional_host_permissions**: request broad access at runtime only when the user activates the feature on a site
5. **activeTab model**: temporary access granted by user gesture — often eliminates the need for static host perms entirely

## Host permissions vs content_scripts.matches

They overlap but aren't identical: `host_permissions` govern fetch/XHR from extension contexts AND static content script injection eligibility; `content_scripts.matches` control where scripts auto-inject. Both should be minimal and justified separately.

## Warning signs

- `<all_urls>` with no written justification → finding
- Host pattern broader than any feature needs → finding
- `optional_host_permissions` declared but never requested at runtime → dead weight
