# Discovery and directory metadata

Canonical metadata for MCP registries, directories and curated lists.

## Identity

- Name: `metasearch MCP`
- Registry ID: `tr.com.metasearch/metasearch-mcp`
- Remote endpoint: `https://metasearch.com.tr/mcp`
- Transport: Streamable HTTP
- Authentication: none for the current public endpoint
- Repository: `https://github.com/metasearchcomtr/metasearch-mcp`
- Documentation: `https://metasearch.com.tr/en/mcp`
- License: MIT

## Short description

Hotel feed validation, normalization, Travel AI (GEO/AEO) readiness audits and travel docs lookup.

## Long description

metasearch MCP lets MCP-compatible AI clients detect structured hotel-feed formats, normalize common field aliases, validate feeds against supported target rule packs, compare platform requirements and readiness, generate deterministic remediation guidance, audit travel/hotel websites across 25 AI Search (GEO/AEO) readiness signals, and search bilingual travel-distribution guides and glossary definitions. Google Hotel Center, Wego, trivago and Meta Hotel Catalog use published-contract validation; Criteo is explicitly labeled a readiness pre-check.

## Categories

Prefer the closest available categories in this order:

1. Travel / Hospitality
2. Developer Tools
3. Data Validation / Data Quality
4. Data & Analytics

## Keywords

`hotel`, `travel`, `metasearch`, `feed-validation`, `data-quality`, `geo`, `aeo`, `llms-txt`, `google-hotel-center`, `wego`, `trivago`, `mcp`, `developer-tools`

## Privacy statement

The public endpoint is designed not to intentionally persist submitted feed payloads. Operational telemetry records tool-level metadata rather than raw feed contents. Users should not submit credentials, secrets or private customer data.

## Claims to avoid

Do not describe the server as:

- an official validator for Google, Wego, trivago, Meta or Criteo,
- a certification service,
- an authenticated/private endpoint,
- a live OTA price crawler.

## Canonical setup snippets

### Claude Code

```bash
claude mcp add --transport http metasearch https://metasearch.com.tr/mcp
```

### Cursor

```json
{
  "mcpServers": {
    "metasearch": {
      "url": "https://metasearch.com.tr/mcp"
    }
  }
}
```

### VS Code

```json
{
  "servers": {
    "metasearch": {
      "type": "http",
      "url": "https://metasearch.com.tr/mcp"
    }
  }
}
```

Use this document as the source of truth when submitting the server to third-party directories so descriptions stay consistent across listings.
