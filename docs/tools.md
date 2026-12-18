# Tools, Limits, MCP Apps, Skills, Prompts & Resources (v1.5.0)

## Payload & Rate Limits

- **Inline HTTP POST envelope:** `256 KB` (`262,144` bytes) maximum JSON-RPC body (`~180 KB` raw feed payload or inline HTML; `diff_feeds` caps each side at `90 KB`). Exceeding this returns HTTP `413` with a JSON-RPC 2.0 error envelope.
- **Remote feed URLs (`validate_feed_url`):** Fetches public `http(s)` URLs up to **2 MB** under SSRF (private IPv4/IPv6 CIDR and pre-fetch DNS private-IP rejection; note that DNS resolution is check-then-use) and XXE (`<!DOCTYPE>`/`<!ENTITY>` block) protections. For larger feeds up to **20 MB**, use `@metasearch/feed-validator` CLI (`--max-bytes`) or the browser file upload validator.
- **Record pagination & bounded rows:** `normalize_hotel_feed` and `map_feed_to_target` default to `limit: 100` and cap each page at `500` records (`offset`, `limit`, `hasMore`). Validation `issues[].rows` arrays are capped at `50` indices per issue alongside an exact `rowCount` field.
- **Rate limits & batch safety:** Live outbound scanning tools (`audit_travel_ai_readiness` with `url`, `validate_feed_url`) share a stricter per-client budget than pure inline tools and cannot be batched (JSON-RPC batches are capped at 10 items and reject >1 live-scan call). Throttled calls return HTTP `429` with a JSON-RPC 2.0 error envelope and `Retry-After: 60`.

## Feed Preparation & Mapping

### `detect_feed_format`
Detect `JSON`, `NDJSON`, `XML`, `CSV`, or `TSV` from inline `content` (optional `format` override).

### `normalize_hotel_feed`
Parse a supplier/platform feed and map common field aliases into the canonical hotel record surface without rewriting the source payload. Supports `offset` (default `0`) and `limit` (`1–500`, default `100`), returning `recordCount`, `offset`, `limit`, `hasMore` and `truncated`.

### `map_feed_to_target`
Normalize a feed and project each canonical property into the target platform's expected column/field names (`google_hotel_center`, `wego`, `trivago`, `meta_catalog`, `criteo`, `hotel_master_data`), returning `columns`, paginated `records` and `unpopulatedTargetFields`.

### `diff_feeds`
Compare two static feed snapshots (`before` vs `after`) and return `addedIds`, `removedIds`, `changedRecords` (with changed canonical field names) and optional `targetComparison` (`beforeScore`, `afterScore`, `scoreDelta`, `beforeErrors`, `afterErrors`).

## Validation

### `validate_feed`
Validate inline feed `content` against `target`:
- `google_hotel_center` (`published-contract`)
- `wego` (`published-contract`)
- `trivago` (`published-contract`)
- `meta_catalog` (`published-contract`, Feb 2027 migration checks)
- `criteo` (`readiness` pre-check)
- `hotel_master_data` (`generic` master-data audit)

Every issue in `issues[]` includes `level`, `code`, `message`, optional `rows`, and an actionable `helpUrl`.

### `validate_feed_url`
Fetch a public static hotel feed URL (up to 2 MB) under SSRF/XXE guards and validate it against `target`, returning the standard validation result plus `fetchedUrl` and `bytesFetched`. For larger feeds up to 20 MB, use `@metasearch/feed-validator` CLI.

### Target-Specific Aliases
- `validate_google_hotel_center_list`
- `validate_wego_hotel_feed`
- `validate_trivago_hotel_data`
- `validate_meta_catalog`
- `validate_criteo_catalog`
- `validate_hotel_master_data`

## Comparison & Remediation

### `compare_feed_readiness`
Run one payload through multiple rule packs and compare scores, errors, warnings and issues. Per-target XML tag mismatches (for example `<listing>` vs `<hotel>`) are isolated per target instead of failing the entire call.

### `compare_platform_requirements`
Compare published and readiness field requirements across targets before designing a canonical mapping.

### `suggest_feed_fixes`
Validate a feed for one target and turn deterministic validation issues into prioritized remediation actions.

## AI Search (GEO/AEO) Readiness & Generators

### `audit_travel_ai_readiness`
Audit a travel, hotel, OTA, airline or travel-tech website across **25 verifiable signals** using the **v2.0 Dual-Score model**:

1. **AI Bot & Crawl Access (30% of AI Search Readiness)** — live AI search bots (`OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`, `Claude-SearchBot`), HTTP status, WAF/bot-challenge walls, meta robots. *(Blocking training-only bots like `GPTBot`/`ClaudeBot` is scored neutrally.)*
2. **Travel Schema & Entities (30%)** — vertical-aware JSON-LD (`Hotel`, `TravelAgency`, `Airline`, `SoftwareApplication`, `Offer`, `FAQPage`, `BreadcrumbList`), pricing currency, geo/address and `Organization.sameAs`.
3. **SSR & Content Readability (20%)** — non-JS word density, single H1 & H2/H3 hierarchy, semantic landmarks, SPA empty-shell detection, image alt coverage.
4. **Technical AEO & Trust (20%)** — HTTPS, redirects, TTFB, title/meta hygiene, canonical/hreflang, OpenGraph and trust links.
5. **AI & Agent Discovery (Bonus — 0% weight on main score, separate `agenticReadinessScore`)** — `/llms.txt`, `sitemap.xml`, `Content-Signal`/`Link` headers, `Accept: text/markdown`, `/.well-known/mcp/server-card.json` / `ai-catalog.json`.

Returns `searchReadinessScore`, `agenticReadinessScore`, `potentialScore`, `vertical`, `methodologyVersion: "2.0"`, `businessImpact`, `platformAccess`, `botMatrix`, `categories` and `topFixes`. Accepts either a public `url` (live SSRF-safe scan) or inline `html` (up to ~180 KB), plus optional `vertical` (`hotel`, `ota`, `airline`, `travel-tech`) and `locale` (`en`, `tr`).

### `generate_jsonld`
Generate a domain- and vertical-tailored Travel JSON-LD starter snippet (`Hotel`, `TravelAgency`, `Airline` or `SoftwareApplication`) accompanied by Google's self-serving `AggregateRating` and `FAQPage` SERP restriction caveats.

### `generate_llms_txt`
Generate a domain- and vertical-tailored `/llms.txt` (emerging community proposal) starter file alongside `robots.txt` directives allowing live AI search crawlers.

## Knowledge Base & Glossary

### `get_glossary_term`
Look up a travel metasearch/distribution term (`ARI`, `CPC`, `Rate Parity`, `NDC`, `Idempotency Key`, etc.) with definition, canonical URL, `mainArticle` and `relatedTerms`.

### `search_docs`
Search metasearch.com.tr guides, platform profiles, integrations, architecture playbooks, runbooks, tools and glossary entries by keyword, `locale` (`en`/`tr`), `type` and `limit` (`1–20`).

### `get_article`
Retrieve Markdown content and frontmatter metadata for a localized path (e.g. `/en/metasearch/hotels/google-hotels`). Supports `offset` (default `0`) and `maxChars` (`500–24,000`, default `16,000`), returning `nextOffset` and `hasMore` when an article spans multiple pages.

## MCP Apps, Skills, Prompts & Resources

- **MCP Apps (SEP-1865, `text/html;profile=mcp-app`):**
  - `ui://metasearch/ai-readiness-card.html` — interactive Dual-Score AI readiness scorecard for `audit_travel_ai_readiness`
  - `ui://metasearch/feed-audit-card.html` — interactive feed validation & multi-target readiness card for `validate_*` and `compare_feed_readiness`
- **Skills (SEP-2640, `skills/list` & `skills/get`):**
  - `skill://travel-ai-geo-audit/SKILL.md` — SHA-256 verified travel AI / GEO-AEO audit workflow
- **Prompts (5):**
  - `audit_hotel_feed`
  - `audit_travel_ai_site`
  - `migrate_meta_2027_feed`
  - `select_turkish_hotel_channels`
  - `debug_metasearch_price_mismatch`
- **Static Resources:** `metasearch://about`, `metasearch://schema/canonical-hotel`, `metasearch://platform/{google-hotel-center|wego|trivago|meta-catalog|criteo|hotel-master-data}`
- **Resource Templates:**
  - `metasearch://article/{locale}/{+path}` (for example `metasearch://article/en/learn/what-is-ari`)
  - `metasearch://examples/{target}` (minimal 100/100 passing starter feeds using hyphenated slugs such as `metasearch://examples/google-hotel-center`; underscore target names are also accepted on read)

## Evidence Levels

Google Hotel Center, Wego, trivago and **Meta Hotel Catalog (2027)** rule packs use published platform documentation where documented. Criteo is a readiness/mapping pre-check and is not represented as official certification. `audit_travel_ai_readiness` reports verifiable HTTP, HTML, `robots.txt` and JSON-LD signals only.
