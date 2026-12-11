# metasearch MCP

[![Validate MCP metadata](https://github.com/metasearchcomtr/metasearch-mcp/actions/workflows/validate.yml/badge.svg)](https://github.com/metasearchcomtr/metasearch-mcp/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[![MetaSearch MCP MCP connector – tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/tr.com.metasearch/metasearch-mcp/badges/score.svg)](https://glama.ai/mcp/connectors/tr.com.metasearch/metasearch-mcp)

Remote Model Context Protocol (MCP) server for **hotel and travel feed validation, normalization, platform requirement comparison, 25-signal Travel AI Search (GEO/AEO) readiness audits, and travel-distribution docs/glossary lookup**.

Operated by [metasearch.com.tr](https://metasearch.com.tr) and published under the domain-owned MCP Registry identity:

```text
tr.com.metasearch/metasearch-mcp
```

Remote endpoint:

```text
https://metasearch.com.tr/mcp
```

> The server is independent and is not an official certification service for Google, Wego, trivago, Meta, or Criteo.

## What it does

The server gives AI agents deterministic tools for hotel-feed, AI search readiness, and travel-distribution workflows:

- detect structured feed formats,
- normalize common hotel field aliases,
- validate hotel feeds,
- compare readiness across platforms,
- compare platform requirements,
- suggest remediation steps,
- audit travel/hotel websites for AI Search (GEO/AEO) readiness across 25 verifiable signals,
- look up travel metasearch glossary terms and technical integration guides.

## Validation targets

| Target | Mode |
| --- | --- |
| Google Hotel Center | Published-contract validation |
| Wego Hotels | Published-contract validation |
| trivago hotel data | Published-contract validation |
| Meta Hotel Catalog | Published-contract validation |
| Criteo Catalog | Readiness / mapping pre-check |
| Generic hotel master data | Platform-independent quality check |
| Travel AI / GEO-AEO Readiness | 25-signal live URL or offline HTML audit |

Published-contract validation and readiness checks are deliberately kept separate. Undocumented mandatory fields are not invented.

## Connect

### Claude Code

```bash
claude mcp add --transport http metasearch https://metasearch.com.tr/mcp
claude mcp list
```

### Cursor

Add to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "metasearch": {
      "url": "https://metasearch.com.tr/mcp"
    }
  }
}
```

### VS Code / GitHub Copilot

Add to `.vscode/mcp.json`:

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

Additional setup examples live under [`examples/`](examples/).

## Available tools (16)

| Tool | Purpose |
| --- | --- |
| `detect_feed_format` | Detect supported structured feed formats |
| `normalize_hotel_feed` | Normalize common hotel field aliases |
| `validate_feed` | Run target-aware validation |
| `validate_google_hotel_center_list` | Validate Google Hotel Center hotel-list data |
| `validate_wego_hotel_feed` | Validate Wego hotel-feed data |
| `validate_trivago_hotel_data` | Validate trivago hotel data |
| `validate_meta_catalog` | Validate Meta Hotel Catalog feed data |
| `validate_criteo_catalog` | Run Criteo catalog readiness checks |
| `validate_hotel_master_data` | Run generic hotel master-data quality checks |
| `compare_feed_readiness` | Compare feed readiness across targets |
| `compare_platform_requirements` | Compare target requirements |
| `suggest_feed_fixes` | Produce deterministic remediation guidance |
| `audit_travel_ai_readiness` | Audit a travel/hotel URL or HTML snapshot across 25 GEO/AEO signals |
| `get_glossary_term` | Look up a travel metasearch & distribution glossary term |
| `search_docs` | Search metasearch.com.tr guides, platform profiles and runbooks |
| `get_article` | Retrieve full Markdown content of a metasearch.com.tr page |

See [docs/tools.md](docs/tools.md) for details.

## Example prompts

Examples include:

- "Validate this hotel CSV for Google Hotel Center."
- "Compare this feed against Wego and trivago requirements."
- "Run `audit_travel_ai_readiness` on `https://example-hotel.com` and list top AI crawler and JSON-LD fixes."
- "Search metasearch.com.tr docs for trivago FastConnect and summarize the required fields."

See [examples/prompts.md](examples/prompts.md).

## Privacy and data handling

The validation workflow is designed not to persist submitted feed payloads. Operational telemetry records tool name and explicit target only; it does not intentionally record feed contents.

Do not send credentials or secrets as feed content. See [docs/privacy-and-security.md](docs/privacy-and-security.md) and [SECURITY.md](SECURITY.md).

## Registry and discovery

The canonical registry descriptor is [`server.json`](server.json).

Registry identity:

```text
tr.com.metasearch/metasearch-mcp
```

The namespace is authenticated using ownership of `metasearch.com.tr`.

For third-party registry and directory submissions, use the canonical metadata in [docs/discovery.md](docs/discovery.md). This keeps names, descriptions, categories, endpoint details and privacy claims consistent across listings.

## Companion CLIs and Node.js SDKs

For local development and CI pipelines:

```bash
# Hotel feed validation
npx @metasearch/feed-validator validate hotels.csv --target google-hotel-center

# Travel AI Search (GEO/AEO) readiness audit
npx @metasearch/ai-readiness https://example-hotel.com --min-score 75
```

Sources:
- [metasearchcomtr/feed-validator](https://github.com/metasearchcomtr/feed-validator) ([npm](https://www.npmjs.com/package/@metasearch/feed-validator))
- [metasearchcomtr/ai-readiness](https://github.com/metasearchcomtr/ai-readiness) ([npm](https://www.npmjs.com/package/@metasearch/ai-readiness))

## Documentation

- [MCP documentation](https://metasearch.com.tr/en/mcp)
- [Hotel Feed Validator](https://metasearch.com.tr/en/tools/hotel-feed-validator)
- [Travel AI Readiness Checker](https://metasearch.com.tr/en/tools/travel-ai-readiness-checker)
- [Hotel feed requirements comparison](https://metasearch.com.tr/en/compare/hotel-feed-requirements)
- [Validate hotel feeds with MCP](https://metasearch.com.tr/en/resources/validate-hotel-feeds-with-mcp)
- [Client setup](docs/client-setup.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Discovery metadata](docs/discovery.md)
- [Changelog](CHANGELOG.md)

## Contributing

Issues and focused pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
