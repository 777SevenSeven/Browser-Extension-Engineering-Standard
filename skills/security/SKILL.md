---
name: security
description: Security audit and hardening of browser extensions — manifest permissions (least privilege), CSP, externally_connectable, message validation, storage of sensitive data, dependency risks, content script injection safety. Use when changing permissions, messaging, storage, adding dependencies, or pre-release security review.
---

# Security Engineering

## Objective

Extensions run with elevated privileges and touch every page the user visits. Treat them as high-value targets: minimal permissions, validated messages, no sensitive data in content scripts.

## When to use

- Any change to `manifest.json` permissions/host_permissions
- New `chrome.runtime.onMessage`/`onMessageExternal` handlers
- Storing tokens, API keys, user data
- Adding npm dependencies
- Pre-release security pass
- Content scripts that inject/modify page DOM

## When not to use

- Pure styling/copy changes with no trust-boundary impact

## Workflow

### 1. Permissions audit

For every permission in `manifest.json` ask: **which code path requires it?** Remove unused permissions — each one is a review flag for store submission and a user-facing warning.

- `host_permissions`/`content_scripts.matches` → least-broad host patterns
- Prefer `activeTab`/`scripting` over broad `tabs`+static content scripts where feasible
- `externally_connectable` → explicit allowlist only, never `*`

### 2. Message surface

Every `onMessage`/`onMessageExternal` handler must:

- Validate `sender` (id, url, tab origin) before acting
- Validate message schema (type allowlist, field types, size limits)
- Never pass through to `eval`, `innerHTML`, `chrome.scripting.executeScript` with unsanitized input
- Respond async correctly; don't leak internal state in responses

### 3. Content script safety

- Content scripts run in hostile page context — never expose privileged APIs to page JS
- Sanitize anything derived from page DOM before sending to background
- Avoid `innerHTML` with page/user data; use `textContent` or DOM APIs
- Isolate worlds correctly; don't rely on page globals

### 4. Storage & secrets

- No secrets in `chrome.storage.sync` (it syncs across devices — treat as semi-public)
- Sensitive tokens → `chrome.storage.local` at minimum; better: backend-held
- Never log tokens/PII; redact in error paths

### 5. CSP & remote code

- `content_security_policy` in manifest — no `unsafe-eval`; `wasm-unsafe-eval` only if required
- No remote `<script src>` in extension pages
- All fetched content treated as untrusted

### 6. Dependencies

- `npm audit` (or equivalent) before release
- Pin versions; prefer packages published >7 days ago
- Minimize dependency count — every dep is supply-chain surface

## Rules

- Least privilege is binding: a permission without a code path is a finding
- Input validation at every trust boundary (messages, storage reads, page data, network responses)
- Fail closed: unknown message types ignored, malformed data rejected
- Report findings as **Location · Risk · Severity (CVSS-style reasoning) · Fix**

## Validation

- Permissions diff vs. previous version explained in changelog
- Every message handler has sender+schema validation (verified by reading code)
- `npm audit` clean or findings documented
- `engineering-audit` security score improves

## References

- Chrome extension security docs: `developer.chrome.com/docs/extensions/develop/security_guide`
- OWASP Cheat Sheet Series (DOM XSS, injection)
