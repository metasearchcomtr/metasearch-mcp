# Changelog

All notable public changes to metasearch MCP are documented here.

The server version is also published in `server.json` and in the official MCP Registry metadata.

## 1.5.0 — 2026-12-15

### Added

- **MCP Apps (`io.modelcontextprotocol/ui`, SEP-1865):** Interactive single-file HTML visual cards (`text/html;profile=mcp-app`) attached via `_meta.ui.resourceUri` to `audit_travel_ai_readiness` (`ui://metasearch/ai-readiness-card.html`) and hotel feed validators / `compare_feed_readiness` (`ui://metasearch/feed-audit-card.html`). Full dark/light host theming and OpenAI ChatGPT Apps compatibility.
- **`travel-ai-geo-audit` Skill (SEP-2640 + repo bundle):** Exposed via `skills/list`, `skills/get`, and `resources/read` (`skill://travel-ai-geo-audit/SKILL.md` with SHA-256 digest) and mirrored in `skills/travel-ai-geo-audit/SKILL.md`.
- **Claude Plugin & Marketplace manifests:** Added `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, `.mcp.json` and `glama.json` maintainer verification.
- **3 additional MCP Prompts (5 total):** `migrate_meta_2027_feed`, `select_turkish_hotel_channels`, `debug_metasearch_price_mismatch`, plus `metasearch://examples/{target}` sample feed resource template and server `instructions`.

### Fixed

- Enforced JSON-RPC batch rate-limit protection and batch size bounds (rejecting >1 live URL scan per batch).
- Aligned remote `validate_feed_url` cap across code and docs to **2 MB** (keeping up to 20 MB in `@metasearch/feed-validator` CLI and browser uploads).
- Bounded `issues[].rows` to 50 indices with an exact `rowCount` field, derived `server-card` `supportedProtocolVersions` from SDK constants, blocked IPv4-compatible IPv6 (`::7f00:1`) SSRF addresses, completed `ERROR_HINTS`, aligned `search_docs` filters, and replaced generated social `sameAs` handles with explicit placeholders.
- Fixed GitHub workflow checksum asset path (`registry_<ver>_checksums.txt`) and pinned `mcp-publisher` `v1.8.33`.

## 1.4.0 — 2026-12-15

### Added

- **5 new MCP tools (21 total):**
  - `validate_feed_url`: SSRF/XXE-protected remote static feed validation (bypassing the 256 KB inline HTTP POST envelope).
  - `diff_feeds`: compares two static feeds for added, removed and changed hotel properties plus optional target score delta.
  - `map_feed_to_target`: maps canonical hotel fields into target platform column names (`google_hotel_center`, `wego`, `trivago`, `meta_catalog`, `criteo`, `hotel_master_data`).
  - `generate_jsonld`: generates vertical-tailored Travel JSON-LD starter snippets with Google self-serving review & FAQPage caveats.
  - `generate_llms_txt`: generates `/llms.txt` (emerging community proposal) and `robots.txt` AI crawler templates.
- **Paginated `normalize_hotel_feed`** (`offset`, `limit` up to 500, `hasMore`).
- **2 MCP Prompts** (`audit_hotel_feed`, `audit_travel_ai_site`) and **resource template** `metasearch://article/{locale}/{+path}`.
- **`helpUrl`** links on every feed validation issue.
- Client setup examples for Claude Desktop (`mcp-remote` stdio bridge), Windsurf, ChatGPT Connectors and raw `curl`.

### Fixed

- Upgraded `audit_travel_ai_readiness` to the **v2.0 dual-score schema** (`searchReadinessScore`, `agenticReadinessScore`, `potentialScore`, `vertical`, `platformAccess`, `businessImpact`, `agent-discovery` bonus axis `weight: 0`).
- Isolated per-target XML parsing failures in `compare_feed_readiness` with `<listing>` / `<hotel>` tag guidance.
- Aligned inline payload docs to the enforced **256 KB** HTTP POST limit, added `OPTIONS` CORS preflight, JSON-RPC 2.0 `413`/`429` error envelopes with `Retry-After`, and XXE/DOCTYPE parser guards on inline payloads.
- Updated `docs/troubleshooting.md` to reflect Meta Hotel Catalog (2027) as a `published-contract` target.

## 1.3.0 — 2026-12-11

### Added

- `audit_travel_ai_readiness` (16th MCP tool) for 25-signal Travel AI Search (GEO/AEO) readiness audits via live SSRF-safe URL scan or offline HTML snapshot.
- `/.well-known/mcp/server-card.json` discovery endpoint alongside `/mcp/server-card` and `/mcp/server.json`.
- Companion CLI and Node.js SDK reference for `@metasearch/ai-readiness`.

## 1.2.0 — 2026-12-08

### Added

- `get_glossary_term`, `search_docs` and `get_article` knowledge-base lookup tools for metasearch.com.tr technical guides and glossary terms.
- Advisory discovery link inside `metasearch://about`.

## 1.1.0 — 2026-10-08

### Added

- Public Streamable HTTP endpoint at `https://metasearch.com.tr/mcp`.
- Domain-owned registry identity `tr.com.metasearch/metasearch-mcp`.
- Feed format detection for JSON, XML, CSV, TSV and NDJSON.
- Canonical hotel-feed normalization.
- Target-aware validation for Google Hotel Center, Wego and trivago published contracts.
- Readiness checks for Meta Catalog and Criteo Catalog.
- Generic hotel master-data quality checks.
- Cross-platform feed-readiness and requirement comparison.
- Deterministic remediation suggestions.
- MCP resources for platform requirements and canonical hotel schema.
- Claude Code, Cursor and VS Code connection examples.
- Privacy-safe operational telemetry that does not intentionally persist submitted feed payloads.

### Discovery

- Official MCP Registry-compatible `server.json`.
- Domain ownership verification for the `tr.com.metasearch` namespace.
- Public discovery surfaces on metasearch.com.tr.

## Versioning

The public remote server follows semantic versioning for externally visible MCP contract changes. Tool additions, removals, renamed arguments or materially changed output semantics should be reflected in this changelog before a registry version is published.
