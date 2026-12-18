# Troubleshooting

This guide covers connection and validation problems for the public remote MCP server at `https://metasearch.com.tr/mcp`.

## The client cannot connect

1. Confirm the client supports remote Streamable HTTP MCP servers.
2. Use the exact endpoint `https://metasearch.com.tr/mcp`.
3. Do not add an API key or OAuth configuration: the public endpoint is currently unauthenticated.
4. Retry with the minimal client configuration from `docs/client-setup.md`.
5. If the client exposes transport logs, verify that it is attempting Streamable HTTP rather than stdio or legacy SSE.

## The client connects but tools are missing

Reconnect or restart the MCP client so it refreshes the tool list. The v1.5.0 public server exposes **21 read-only tools** (feed detection, normalization, validation, URL validation, comparison, diff/mapping, Travel AI GEO/AEO readiness audits, JSON-LD & `llms.txt` generators, glossary and docs search/retrieval), **5 prompts**, **2 MCP Apps UI cards** (`ui://...`), the `travel-ai-geo-audit` skill (`skill://...`), and passing starter feed examples (`metasearch://examples/{target}`). Full schemas are documented in `docs/tools.md`.

If a directory or third-party catalog shows zero tools while direct MCP clients work, treat that as an indexing lag in the directory rather than as authoritative runtime state.

## A feed fails to parse or returns HTTP 400 / 403 / 405 / 413 / 429

Supported static formats are JSON, XML, CSV, TSV and NDJSON. If automatic format detection is ambiguous, pass `format` explicitly.

Common causes:

- malformed JSON or XML, or XML containing `<!DOCTYPE>` / `<!ENTITY>` declarations (rejected as `unsafe_xml` for XXE protection),
- inconsistent CSV column counts or delimiter mismatch,
- XML tag mismatch (`google_hotel_center` and `meta_catalog` expect `<listing>`, whereas `trivago` expects `<hotel>`),
- HTTP `400` (`batch_too_large` / `live_scan_batch_rejected`): JSON-RPC batches are capped at **10 requests** and reject more than **1 live URL scan** (`validate_feed_url` or `audit_travel_ai_readiness` with `url` and no inline `html`) per POST,
- HTTP `403`: disallowed `Origin` or `Host` header (remote MCP requests from browsers must originate from an allowlisted host; CLI/desktop MCP clients without a browser `Origin` header are accepted),
- HTTP `405`: unsupported HTTP method on `/mcp` (use `POST`, `GET`, `DELETE` or `OPTIONS` per Streamable HTTP),
- HTTP `413` (`request_too_large`): inline MCP HTTP POST bodies are capped at **256 KB** (`262,144` bytes; `~180 KB` raw inline feed/HTML or `90 KB` per side in `diff_feeds`). Use `validate_feed_url` for public URLs up to **2 MB** (`2,000,000` bytes). For feeds up to **20 MB**, run `@metasearch/feed-validator` CLI locally,
- HTTP `429` (`rate_limited` or `live_scan_rate_limited`): wait for the seconds indicated in the `Retry-After` header (JSON-RPC 2.0 error envelope) before retrying. For `live_scan_rate_limited` (`15/min`), wait 60 seconds or pass inline `html` to `audit_travel_ai_readiness`.

## Validation output differs between targets

This is expected. Google Hotel Center, Wego, trivago and **Meta Hotel Catalog (2027)** use target-specific `published-contract` rules. **Criteo** checks are `readiness` pre-checks, not certification. Generic hotel master-data validation is platform-independent.

Do not interpret a readiness score as platform approval.

## A required field seems undocumented

Open an issue with the target, rule code and the first-party source you believe contradicts the current implementation. The project intentionally avoids inventing undocumented mandatory fields.

## Sensitive feeds

Do not send credentials, secrets or private customer data as feed content. The service is designed not to intentionally persist submitted feed payloads, but public endpoints should still be treated as external services.

See `docs/privacy-and-security.md` for the current data-handling model.

## Reporting a problem

When opening an issue, include:

- MCP client and version,
- transport/connect error or tool name,
- target platform,
- input format,
- a minimal synthetic example that reproduces the issue,
- expected versus actual behavior.

Do not attach production feeds or credentials.
