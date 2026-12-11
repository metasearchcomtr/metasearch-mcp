# Tools and targets

## Feed preparation

### `detect_feed_format`
Detect JSON, NDJSON, XML, CSV, or TSV.

### `normalize_hotel_feed`
Parse a supplier/platform feed and map common field aliases into the canonical hotel record surface without rewriting the source payload.

## Validation

### `validate_feed`
Validate against a selected target.

Target-specific aliases:

- `validate_google_hotel_center_list`
- `validate_wego_hotel_feed`
- `validate_trivago_hotel_data`
- `validate_meta_catalog`
- `validate_criteo_catalog`
- `validate_hotel_master_data`

## Comparison and remediation

### `compare_feed_readiness`
Run one payload through several rule packs and compare scores/issues.

### `compare_platform_requirements`
Compare known published/readiness requirements before designing a mapping.

### `suggest_feed_fixes`
Return deterministic remediation steps derived from validation issue codes.

## AI Search (GEO/AEO) readiness

### `audit_travel_ai_readiness`
Audit a travel, hotel, OTA or airline website's readiness for AI assistants (ChatGPT, Gemini, Claude, Perplexity) across 25 verifiable signals in 5 weighted axes:

1. **AI Bot & Crawl Access (25%)** — `robots.txt` directives (`OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Claude-SearchBot`, `GPTBot`, `ClaudeBot`, `Google-Extended`), HTTP status, WAF/bot-challenge walls, meta robots.
2. **Travel Schema & Entities (25%)** — JSON-LD validity, travel types (`Hotel`, `LodgingBusiness`, `TravelAgency`, `Airline`, `Offer`, `AggregateRating`, `FAQPage`, `BreadcrumbList`), pricing/geo signals and `Organization.sameAs`.
3. **SSR & Content Readability (20%)** — non-JS word density, H1/H2/H3 structure, semantic landmarks, SPA shell detection, alt-text coverage.
4. **AI & Agent Discovery (15%)** — `/llms.txt`, `sitemap.xml`, `Content-Signal` / `Link` headers, `Accept: text/markdown` negotiation, `/.well-known/mcp/server-card.json` / `ai-catalog.json` / `agent-card.json`.
5. **Technical SEO & Trust (15%)** — HTTPS, redirect hops, TTFB, title/meta hygiene, canonical/hreflang, E-E-A-T trust links and Open Graph metadata.

Accepts either a public `url` (live SSRF-safe scan) or a raw `html` snapshot (offline scan, capped at 250 KB), plus optional `locale` (`en` or `tr`).

## Knowledge base & glossary

### `get_glossary_term`
Look up a travel metasearch and distribution term (e.g. `ARI`, `CPC`, `Rate Parity`, `NDC`, `Idempotency Key`) with its definition, canonical URL, main article link and related terms.

### `search_docs`
Search metasearch.com.tr guides, platform profiles, integration companions, architecture playbooks, troubleshooting runbooks, tools and glossary entries by keyword, locale and optional content type.

### `get_article`
Retrieve the Markdown body and metadata of a metasearch.com.tr page by localized path (for example `/en/metasearch/hotels/google-hotels`).

## Evidence levels

Google Hotel Center, Wego, trivago and Meta Hotel Catalog rule packs use published platform documentation where documented. Criteo is a readiness/mapping pre-check and is not represented as official certification. `audit_travel_ai_readiness` reports verifiable HTTP, HTML, `robots.txt` and JSON-LD signals only.
