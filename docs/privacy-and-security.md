# Privacy and security

Validation payloads and HTML snapshots are processed to perform the requested MCP tool call and are not intentionally persisted by the server.

Do not send API keys, passwords, payment data, secrets, access tokens, or unrelated sensitive data.

Hosted usage telemetry may record the tool name and explicit validation target. It does not intentionally log feed payloads, scanned HTML bodies, or the rest of the tool arguments.

## Limits and SSRF safeguards

- Feed validation tools enforce payload size limits (256 KB over the public HTTP endpoint; up to 2 MB in the core engine).
- `audit_travel_ai_readiness` accepts either a public HTTP/HTTPS `url` or an offline `html` snapshot (capped at 250 KB). Live URL scans enforce DNS-level SSRF protection (blocking localhost, RFC1918 private networks, CGNAT, link-local / cloud metadata addresses, and IPv6 private ranges), redirect caps, request timeouts, and streaming byte limits.
- Documentation and glossary tools (`get_glossary_term`, `search_docs`, `get_article`) read only published public assets from `metasearch.com.tr`.
