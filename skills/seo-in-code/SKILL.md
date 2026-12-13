---
name: seo-in-code
description: Technical SEO and discoverability of code-level surfaces in browser extensions — semantic HTML, metadata, structured content, internal links, performance budgets affecting ranking-adjacent surfaces. Use when touching HTML pages, docs rendered by the extension, or when store listing pages link to extension-hosted content. Does NOT cover store listing optimization (that's Growth-Engineering-Standard).
---

# SEO in Code

## Objective

Apply technical SEO and discoverability best practices to the HTML/content surfaces an extension controls — while respecting that **extension store ranking is not won in code**.

## Boundary — read first

Store listing SEO (title, description, keywords, screenshots for Chrome Web Store/AMO/etc.) belongs to `Growth-Engineering-Standard` (`/store-optimization`, `/multilingual-seo`, `/discoverability-review`). This skill covers only what's in the code: pages the extension serves, documentation pages, landing pages shipped in the repo, structured data, and technical hygiene that affects how crawlers and assistive tech interpret content.

## When to use

- Extension ships HTML pages (new tab, options hosted publicly, docs site in repo)
- Adding structured data, sitemap, robots.txt
- "Improve SEO" requests scoped to code
- Performance work that affects page experience metrics

## When not to use

- Store listing fields/keywords → Growth-Engineering-Standard
- README optimization → README-Engineering-Standard `/seo`

## Workflow

### 1. Inventory crawlable surfaces

List every HTML page the extension or repo serves publicly: options page (if web-accessible), docs, landing page, support pages. Popup is not indexed — skip unless publicly reachable.

### 2. Audit per page

| Area | Check |
|---|---|
| Semantics | One `<h1>`, logical heading order, semantic landmarks, lists for list content |
| Metadata | Unique `<title>` + meta description per page; canonical where appropriate; `lang` attribute set (ties to `/i18n`) |
| Structured data | JSON-LD `SoftwareApplication`/`WebApplication` schema where a public page represents the product; validate syntax |
| Links | Descriptive anchor text; no `click here`; internal linking structure sane |
| Performance | Reasonable page weight; no render-blocking chains on hosted pages; Core Web Vitals hygiene |
| Images | Descriptive `alt`, modern formats, dimensions set (CLS) — overlaps `/accessibility` |
| Indexability | `robots.txt`/`sitemap.xml` where a public site exists; no accidental `noindex` on pages that should rank |

### 3. Align with i18n

Localized pages need `hreflang` annotations and per-locale titles/descriptions — coordinate with `/i18n` and the market decisions from Growth-Engineering-Standard. Don't generate localized SEO pages for markets with no demand evidence.

### 4. Validate

- Structured data passes Google's Rich Results test (or validator)
- Every page has unique title/description — no duplicates
- HTML validates; heading outline is logical

## Rules

- Never keyword-stuff meta tags or hidden text — platform policies and trust apply
- SEO in code complements, never substitutes, store listing optimization
- Technical SEO effort follows evidence: prioritize pages with actual search demand (data from Growth-Engineering-Standard)
- Extension-internal UI (popup/options behind `chrome-extension://`) is not crawlable — don't waste effort

## Validation

- Metadata uniqueness check across pages
- Structured data validates
- No regressions in `/accessibility` (semantic HTML helps both)

## References

- Google Search Central docs (search.google.com/docs)
- Schema.org `SoftwareApplication`
