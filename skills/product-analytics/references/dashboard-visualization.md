# Dashboard & Visualization

Instrumentation alone does not produce numbers anyone can see. This guide covers the gap between "events are emitted" and "someone can look at a dashboard".

## Two different sources of analytics

| Source | What it shows | Where to look |
|---|---|---|
| **Store analytics** | installs, uninstalls, impressions, weekly users, countries, versions | Chrome Web Store Developer Dashboard, Microsoft Edge Partner Center, AMO stats |
| **Product analytics (first-party)** | in-product events: unlocks, clicks, feature usage, errors | Requires a collector backend + dashboard — **not** provided by store instrumentation alone |

Never mix the two without source labels (see `stakeholder-reporting.md`). Keep them in one panel for product health, but clearly separate origins.

## The visualization gap

Defining events and KPIs is not enough. Before claiming analytics is "done", answer:

- Where are events stored? (self-hosted collector, privacy-respecting analytics service, or local-only export)
- What dashboard renders them? (web UI, BI tool, CSV export)
- Who can access it and how?
- When did collection start? (empty dashboard ≠ broken pipeline)

If these aren't defined, instrumentation is half-finished — events may be emitted into the void.

## Dashboard requirements

A complete product-analytics dashboard should provide:

- **KPI cards**: value-delivered count, success rate, activations, failures, feature usage
- **Time-series charts**: daily/weekly evolution of VVEs and failures
- **Filters**: date range, browser, (optionally) store/marketplace
- **Source separation**: store-reported vs first-party metrics side by side, labeled
- **Export**: aggregated data export (CSV/JSON) for reports
- **Methodology notes**: what each metric means, how it's computed, known limitations
- **Validation view**: raw event counts to reconcile against aggregated metrics
- **Privacy statement**: what is and is not collected

The dashboard must be a standalone web interface — not tied to opening the extension popup.

## Choosing infrastructure

Before picking a backend, present alternatives with cost, limitations, and maintenance burden:

- Self-hosted collector (e.g. simple event endpoint + SQLite/Postgres + Grafana/Metabase)
- Privacy-respecting hosted analytics (Plausible, Umami, PostHog self-hosted)
- Local-only: metrics computed on-device, exported on demand (max privacy, weakest visibility)

Document the choice and rationale in the repo.

## Agent handoff checklist

When delegating analytics completion to an agent, require an **audit first**:

1. Audit current instrumentation — which events exist, where they go, whether anything stores/renders them
2. Don't assume instrumentation = data flowing to a dashboard
3. Implement or wire the visualization layer per requirements above
4. Validate events match real occurrences (test with repeated triggers)
5. Deliver: dashboard URL/access, setup instructions, evidence events arrive correctly
6. If no historical data exists, show the empty dashboard and state when collection began — never fabricate numbers

## Anti-patterns

- Claiming "analytics implemented" when events only exist as `console.log`
- Dashboard showing demo/fake data presented as real
- Per-URL or per-domain breakdowns that leak browsing behavior
- Metrics without a named business question behind them
