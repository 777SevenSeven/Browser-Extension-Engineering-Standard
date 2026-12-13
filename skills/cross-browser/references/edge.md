# Edge / Chromium specifics

## Store

Microsoft Edge Add-ons via Partner Center — separate submission from Chrome Web Store even though the engine is shared.

## Key points

- Same Chromium APIs and MV3 requirements as Chrome
- Separate review pipeline and policies — don't assume Chrome approval transfers
- Partner Center account + publisher profile required before submission
- Store listing, screenshots and description are per-store (coordinate with Growth-Engineering-Standard `/store-optimization` for Edge-specific copy)
- Edge-specific APIs exist (`chrome.edge.*`) — rarely needed; prefer standard WebExtension APIs for portability
- Test on actual Edge, not just Chrome — enterprise policies and default settings differ
- `minimum_edge_version`-style gating is limited; use feature detection instead
