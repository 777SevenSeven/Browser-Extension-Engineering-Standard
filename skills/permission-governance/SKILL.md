---
name: permission-governance
description: Audit and minimize browser extension permissions — manifest permissions, optional_permissions, host_permissions, content_scripts.matches. Every permission must map to a verifiable feature. Use when changing the manifest, adding features that need access, preparing store submission, or as part of release-audit. Goal: least privilege without functional loss — narrower permissions can help store review but never guarantee approval.
---

# Permission Governance

## Objective

Every requested permission has a **functional, technical, verifiable justification**. Fewer permissions = smaller attack surface, clearer store review, better user trust.

## Core rule — Permission-to-Feature Mapping

Build a matrix for every permission/host pattern/optional permission:

| Permission | Feature that needs it | Necessary? | Lower-privilege alternative? |
|---|---|---|---|
| `storage` | persist domain prefs | yes/no | — |
| `tabs` | tab URL access in events | depends | covered by `<all_urls>` host perms? |
| `activeTab` | temporary access on click | often sufficient | prefer over `tabs` |
| `scripting` | inject MAIN/ISOLATED scripts | depends | static `content_scripts` alternative? |
| `notifications` | user alerts | only if feature exists | — |
| `<all_urls>` | inject on every site | product-core? justify specifically | narrower host patterns? |

Categories are evaluated separately: `permissions`, `optional_permissions`, `host_permissions`, `content_scripts.matches`, `web_accessible_resources.matches`.

## When to use

- Any `manifest.json` permission/host change
- Store submission prep (permission-heavy listings get deeper review)
- New feature that "might need" broad access
- Periodic hygiene audit
- Part of `/release-audit`

## When not to use

- Code changes that don't touch the manifest

## Workflow

### 1. Inventory

Extract every permission surface from `manifest.json`. Include indirect needs: APIs used in code that silently require permissions (`tabs` for `tab.url`, host perms for fetches to arbitrary origins, etc.). Grep the codebase for `chrome.*` API usage and map each to its required permission.

### 2. Map dependencies

For each permission: which files/features call the APIs it unlocks? A permission with zero code references is an automatic removal candidate.

### 3. Investigate alternatives

- `activeTab` + `scripting` often replaces `tabs` + static content scripts
- Narrow host patterns (`*://*.example.com/*`) replace `<all_urls>` when the feature targets known sites
- `optional_permissions` + runtime request for rarely-used powerful features
- Declarative approaches (`declarativeNetRequest`) over `webRequest` where possible
- `storage.session` over `storage.local` for non-persistent data

### 4. Propose removals with risk assessment

Present: permission · current justification · evidence it's unused/redundant · risk if removed · test needed. **Never remove a permission that's load-bearing for the core function** — least privilege means minimal *necessary*, not minimal *possible*.

### 5. Test regressions

Remove → run `/testing` + `/cross-browser` smoke tests. A permission removal that breaks a flow silently is worse than the permission.

### 6. Validate against store policies

Check current Chrome Web Store / AMO / Partner Center permission policies — requirements change. Sensitive permissions (`debugger`, `history`, broad hosts) trigger justification fields at submission.

## Rules

- Zero code references = removal candidate (verify carefully — some APIs work without the permission in limited ways)
- Broad permissions need a *specific* written justification, not "the product needs it"
- Optional permissions must actually be requested at runtime via `chrome.permissions.request` — declaring without requesting is dead weight
- Document the final matrix in the release notes / audit report
- Removing permissions can itself be a breaking change for users (re-review prompts) — note in changelog

## Validation

- Permission-to-Feature matrix complete, every row justified
- `web-ext lint` / Chrome Web Store validator clean
- Functional tests pass after removals
- `engineering-audit` security dimension uses this matrix as evidence

## Deliverable

Permission audit report — use `templates/permission-audit.md`.

## References

- `references/permission-audit.md` — audit checklist + API→permission map
- `references/host-permissions.md` — match-pattern semantics and narrowing strategies
- `references/least-privilege.md` — alternative APIs per common need
