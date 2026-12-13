# Privacy Standard

Binding rules for any data handling in extensions covered by this standard — analytics, storage, telemetry, crash reporting.

## Data classification

| Class | Examples | Rule |
|---|---|---|
| Forbidden | URLs, domains visited, page content, form data, keystrokes, browsing history | Never collect, never transmit, never store remotely |
| Sensitive | Tokens, credentials, personal data | `storage.local` minimum; never `storage.sync`; never logged |
| Operational | Preferences, per-site settings, session logs | `storage.local`/`session`; disclose if synced |
| Analytics | Event names, counts, locale, version, coarse platform | Allowed with disclosure + minimization |

## Binding rules

1. **Minimization**: collect the smallest dataset that answers a named business question
2. **Purpose limitation**: data collected for analytics is never reused for other purposes
3. **No silent collection**: any transmission must be disclosed in privacy policy + store privacy form
4. **Local-first**: prefer on-device computation and aggregate-only export
5. **Retention limits**: raw events expire; aggregates may persist
6. **User control**: opt-out where feasible; deletion path documented
7. **No fingerprinting**: no cross-site IDs, canvas fingerprinting, ever

## Store implications

- Chrome Web Store: privacy practices tab must match actual behavior
- AMO: explicit data-collection disclosure; review checks payloads
- Edge Partner Center: privacy policy URL required

Privacy mismatches are release-blocking (`/release-audit` check #14).
