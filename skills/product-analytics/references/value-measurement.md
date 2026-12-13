# Value measurement — VVE design patterns

How to define a Verified Value Event per feature type.

## Pattern: confirmed outcome

The code verifies the result actually happened — not that the user clicked.

- Ad-blocker analogy: request blocked AND page rendered without it = VVE
- DevTools Enabler: site attempted to block (preventDefault intercepted) AND native behavior restored = VVE candidate

## Deduplication

Same value counted once:

- Per (feature, domain-bucket, session) window — e.g., 50 right-click blocks on tiktok.com in one session = 1 VVE for "unblocked tiktok.com", or count attempts separately as engagement
- Decide granularity explicitly: per-event VVEs vs per-target VVEs — document which the KPI means

## Privacy-safe "unique domains helped"

If the metric matters:

- Hash domain with a rotating daily salt → count uniques, discard mapping
- Or compute on-device: store `Set<domain>` locally, transmit only `count` periodically, clear storage
- Never transmit the domain list itself

## Anti-patterns

- Counting clicks as value
- Counting attempts as successes (no confirmation)
- Per-keystroke/per-request event spam — aggregate client-side first
- "Success" defined as "no error thrown" when the outcome wasn't verified

## VVE checklist per feature

1. What's the user-visible outcome? (unblocked devtools, ad removed, translation applied)
2. How does code confirm it? (event not preventDefault'd, element removed, locale rendered)
3. What's the dedup window? (session? day? per domain?)
4. What's the privacy-safe aggregate? (count, hashed buckets)
5. Which business question does it answer?
