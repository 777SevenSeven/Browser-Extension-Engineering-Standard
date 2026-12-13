# Privacy-first analytics policy

Extensions run inside users' browsers with elevated access. Analytics that leaks browsing data is a store-policy violation and a trust violation.

## Never collect

- URLs, domains visited, browsing history
- Page content, DOM text, form inputs
- Keystroke patterns, mouse movements
- Cross-site identifiers, fingerprinting signals
- IP addresses stored long-term (standard request logs aside)
- Precise location

## Allowed (with disclosure)

- Event names + timestamps
- Aggregate counts
- Coarse dimensions: locale, browser, OS, extension version
- Anonymous/random install IDs (rotatable, deletable)
- Hashed/bucketed aggregates when uniqueness matters

## Architecture preferences (in order)

1. **Local-only**: metrics computed on-device, shown to user (like the adblocker counter) — zero transmission
2. **Aggregate export**: user-initiated or periodic anonymous aggregate upload
3. **Privacy-respecting backend**: no cookies, no fingerprinting, short retention
4. **Store dashboards only**: rely on marketplace stats, skip first-party analytics entirely

## Required disclosures

- Privacy policy page describing exactly what's collected, why, retention
- Store submission privacy practices form (Chrome/AMO/Partner Center each have one — AMO is strictest about transmitted data)
- In-product indicator if analytics is active (builds trust, differentiates)

## User controls

- Opt-out toggle in options page where feasible
- Data deletion path (rotate ID, clear storage)
- Retention limits: aggregate and roll up; raw events expire (e.g., 30-90 days)

## Audit questions

- Can any event payload reconstruct a user's browsing? → reject
- Is the install ID linkable across sessions? → justify or rotate
- Does the privacy policy match actual payloads? → diff them
