# KPI framework

## Funnel stages

```
Acquisition → Activation → Engagement → Value Delivered → Retention
(installs)   (first use)  (repeat use)  (VVEs)           (still active)
```

## Metric definitions

### Acquisition
- Installs per marketplace per period — **store-reported**, label source
- Growth rate MoM
- Geographic/locale distribution (store dashboards)

### Activation
- % of installs reaching first VVE within 7 days
- Time-to-first-value

### Engagement
- Weekly/monthly active users (WAU/MAU) — define "active" precisely (opened popup? used feature?)
- Feature usage distribution (which features carry the product)
- Sessions per user

### Value Delivered
- **VVE count** (deduplicated confirmed outcomes)
- Success rate = VVEs / eligible attempts
- Unique domains/items helped — only if collectible without identifying URLs (e.g., hashed domain buckets, or on-device counting)
- Value per browser (chrome/firefox/edge breakdown)

### Quality
- `feature_failed` rate by browser
- Error events by version
- Store review sentiment (qualitative)

### Retention
- D1/D7/D30 retention where measurable
- Uninstall rate (store dashboards)

## Rules

- Every KPI maps to a decision: "if this drops, we will…"
- Vanity metrics (raw installs, pageviews) reported only alongside outcome metrics
- Denominators stated: "1,110 installs" ≠ "1,110 users" ≠ "1,110 active"
