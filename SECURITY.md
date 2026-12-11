# Security policy

Do not include credentials, API keys, private feed payloads, customer data, or other sensitive material in public issues or pull requests.

The public MCP endpoint is intended for structured hotel/travel feed analysis, public website AI-readiness audits (`audit_travel_ai_readiness`), and public travel-distribution documentation lookup. Live URL scans enforce DNS-level SSRF protection (blocking localhost, private IP ranges, and cloud metadata endpoints), request timeouts, redirect caps, and byte limits. Treat any data submitted to a remote service according to your own organization’s data-handling requirements.

For security-sensitive reports, contact `hello@metasearch.com.tr` privately rather than publishing exploit details or secrets in a public issue.
