# Stakeholder reporting

Turn instrumentation into decisions. Template: `templates/product-impact-report.md`.

## Report structure

### 1. Acquisition
- Installs per marketplace, growth MoM, top countries/locales
- Source: store dashboards (label `[store-reported]`)

### 2. Engagement
- WAU/MAU, feature usage distribution, activation rate
- Source: first-party events `[verified]`

### 3. Value Delivered
- VVEs total, success rate, unique targets helped (privacy-safe), per-browser split
- Source: first-party events `[verified]`
- This is the section that proves product value — lead with it when presenting impact

### 4. Quality
- Failure rates by browser/version, recent errors, a11y audit score trend
- Source: events + `/engineering-audit` reports `[verified]`

### 5. Next decisions
- What the data suggests: feature to double down on, market to enter, UX friction to fix
- Every recommendation cites its metric

## Rules

- Every number has a source label: `[verified]` (our instrumentation), `[store-reported]` (dashboard), `[estimate]`
- Never mix sources in one figure without saying so
- "1,110 installs" is not "1,110 users" — state denominators precisely
- Include what we DON'T know — missing instrumentation is a finding, not an omission
