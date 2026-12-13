---
name: product-analytics
description: Design and implement privacy-first product analytics for browser extensions — event taxonomy tied to business questions, Verified Value Events (VVE), cross-marketplace data normalization, stakeholder-ready impact reports. Use when adding instrumentation, defining KPIs, proving product value, or building metrics for store/portfolio reporting. Analytics must never collect browsing history, URLs, or page content.
---

# Product Analytics & Measurement

## Objective

Prove the extension delivers value with **verifiable, privacy-respecting metrics** — not installs, but outcomes. Connects engineering instrumentation to product management and stakeholder reporting.

## Core concept — Verified Value Events (VVE)

Distinguish intent from outcome:

| Stage | Example | Counts as value? |
|---|---|---|
| Impression/click | user clicked the action | No — intent |
| Attempt | feature executed | No — attempt |
| Confirmed success | outcome verified in code | Yes — candidate |
| Deduplicated success | same value not double-counted | **Yes — VVE** |

10,000 clicks ≠ 10,000 problems solved. VVEs are the unit of "value delivered".

## When to use

- Adding analytics instrumentation to an extension
- Defining what to measure for a new feature
- Building stakeholder/portfolio reports
- Evaluating whether a feature is used enough to keep
- Part of `/release-audit` (events instrumented + privacy reviewed)

## When not to use

- Store-provided install/user stats (those come from marketplace dashboards — this skill covers first-party event instrumentation and normalization)
- A/B testing infrastructure (out of scope unless asked)

## Workflow

### 1. Event taxonomy — every event answers a business question

Don't instrument everything. For each candidate event ask: **what decision does this data inform?** If no answer, don't track it.

Typical funnel: `installed` → `activated` (first meaningful use) → `feature_used` → `value_delivered` (VVE) → `retained`.

### 2. Design events privacy-first

Hard rules (`references/privacy-first-analytics.md` has the full policy):

- **Never transmit**: URLs, browsing history, page content, form data, document text
- Aggregate and deduplicate where possible (counts, not per-site logs)
- Anonymous/random IDs only — no fingerprinting, no cross-site tracking
- Local-first option: compute metrics on-device, transmit only aggregates
- Disclosure in privacy policy; respect store data-collection forms (AMO requires explicit disclosure)
- Retention limits + user controls where feasible

### 3. Implement instrumentation

- Event emission at the right layer: service worker for lifecycle, feature code for VVEs
- Schema per event: `{product, browser, event, timestamp, count}` normalized envelope (see `references/event-taxonomy.md`)
- Backend or endpoint decision: self-hosted collector vs. privacy-respecting analytics (Plausible-style) vs. local-only export — document choice
- Offline queueing where appropriate; never block UX on telemetry
- Dedupe VVEs (per domain+session+event-type window) before counting
- **Instrumentation is not done until someone can see the numbers** — a collector endpoint without a dashboard, or a dashboard without defined access, means the loop is open. See `references/dashboard-visualization.md` for dashboard requirements, store-vs-product analytics separation, and the audit-first handoff checklist when delegating to an agent

### 4. Cross-marketplace normalization

Store dashboards give different data per marketplace (Chrome Web Store, AMO, Partner Center). Normalize into the common envelope so reports aggregate across stores. Store stats and first-party events are different sources — label them separately in reports.

### 5. KPI framework

Per product define: acquisition (installs/store), engagement (WAU, feature usage), **value delivered (VVEs, success rate, unique domains helped — only if privacy-safe)**, quality (errors by browser). See `references/kpi-framework.md`.

### 6. Stakeholder reporting

Transform events into a Product Impact Report (`templates/product-impact-report.md`): acquisition · engagement · value delivered · quality · next decisions. Numbers must be traceable to instrumentation — label `[verified]` vs `[store-reported]` vs `[estimate]`.

## Rules

- No event without a named business question
- No PII, no URLs, no page content — ever. When in doubt, aggregate more
- VVEs must be confirmed outcomes, not intentions
- Store-reported stats and first-party events never mixed without source labels
- Instrumentation must degrade silently — analytics failure never breaks the product
- Every new event type updates the taxonomy doc + privacy disclosure if data shape changes

## Validation

- Event schema validates; envelope fields complete
- Privacy review: confirm no URL/content/identifier leakage in payloads
- VVEs deduplicated and counted correctly (test with repeated triggers)
- Report numbers reconcile with raw event counts
- `engineering-audit` analytics dimension reflects instrumented reality

## References

- `references/event-taxonomy.md` — envelope schema + naming conventions
- `references/kpi-framework.md` — metric definitions per funnel stage
- `references/value-measurement.md` — VVE design patterns per feature type
- `references/privacy-first-analytics.md` — data minimization policy
- `references/dashboard-visualization.md` — turning instrumentation into a viewable dashboard; store vs. product analytics
- `references/stakeholder-reporting.md` — report structure for non-technical audiences
