# Privacy and security

Validation payloads and HTML snapshots are processed in memory to perform the requested MCP tool call and are not intentionally persisted by the server.

Do not send API keys, passwords, payment data, secrets, access tokens, or unrelated sensitive data.

## Telemetry, IP processing & operational logs

- **Operational telemetry:** Hosted tool-call telemetry records only allowlisted MCP tool names and explicit validation targets (`google_hotel_center`, `wego`, `trivago`, `meta_catalog`, `criteo`, `hotel_master_data`). It does not intentionally log feed payloads, scanned HTML bodies, or arbitrary tool arguments.
- **IP-based rate limiting:** Client IP addresses (`cf-connecting-ip`) are processed transiently at the Cloudflare edge by rate-limiting bindings (`MCP_RATE_LIMITER` and `MCP_LIVE_SCAN_RATE_LIMITER`) to enforce per-minute abuse limits.
- **Cloudflare Workers Logs:** Cloudflare Workers observability logs request metadata and structured telemetry events under Cloudflare's default Workers Logs retention window (up to 7 days on standard observability settings) for reliability and abuse diagnostics.
- **Site privacy policy & terms:** For full details on `metasearch.com.tr` data handling and usage rules, see [Privacy Policy](https://metasearch.com.tr/en/privacy) and [Terms of Service](https://metasearch.com.tr/en/terms).

## Limits and SSRF safeguards

- Inline HTTP MCP POST bodies are capped at **256 KB** (`262,144` bytes; `~180 KB` raw inline feed/HTML payload; `diff_feeds` caps each side at `90 KB`).
- `validate_feed_url` fetches remote public HTTP(S) feeds up to **2 MB** (`2,000,000` bytes) on default HTTP/HTTPS ports (`80`/`443`). For feeds up to **20 MB**, use `@metasearch/feed-validator` CLI locally or browser file upload.
- `audit_travel_ai_readiness` accepts either a public HTTP/HTTPS `url` or an offline `html` snapshot (capped at `180 KB`). Live URL scans enforce DNS-level SSRF protection (blocking localhost, RFC1918 private networks, CGNAT, link-local / cloud metadata addresses, IPv6 private/documentation/SIIT/NAT64/Teredo/IPv4-mapped/IPv4-compatible ranges), manual redirect caps (max 3 hops), streaming byte caps, and a **20-second total deadline** across all hops.
- Live URL scans (`validate_feed_url` and `audit_travel_ai_readiness` with `url` and no inline `html`) cannot be batched (`> 1` live scan per JSON-RPC batch is rejected) and use a dedicated strict per-minute rate limit (`15/min`).
- **DNS rebinding caveat:** Pre-fetch DoH validation does not pin the resolved socket IP (`check-then-use`). Production relies on Cloudflare Workers egress isolation from private networks as a defense-in-depth platform control; self-hosted deployments should also enforce egress firewall rules.
- Documentation and glossary tools (`get_glossary_term`, `search_docs`, `get_article`) read only published public assets from `metasearch.com.tr`.
