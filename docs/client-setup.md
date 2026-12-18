# Client Setup

All examples connect to the public unauthenticated Streamable HTTP endpoint:

```text
https://metasearch.com.tr/mcp
```

## Claude Code Plugin & Skill

Add the MCP server directly:

```bash
claude mcp add --transport http metasearch https://metasearch.com.tr/mcp
claude mcp list
```

Or install the full Claude Code Plugin (MCP server + `travel-ai-geo-audit` skill) from this repository's `.claude-plugin/marketplace.json`:

```text
/plugin marketplace add metasearchcomtr/metasearch-mcp
/plugin install metasearch-mcp@metasearch-marketplace
```

Or install the `travel-ai-geo-audit` skill standalone via:

```bash
npx skills add metasearchcomtr/metasearch-mcp
```

## Claude Desktop

### Native Custom Connector (recommended when available)

In Claude Desktop **Settings → Connectors → Add custom connector**:

- **Name:** `metasearch`
- **Remote MCP server URL:** `https://metasearch.com.tr/mcp`
- **Authentication:** None (public read-only endpoint)

### Fallback stdio bridge via `mcp-remote`

For Claude Desktop setups that configure local stdio entries in `claude_desktop_config.json`, bridge the remote Streamable HTTP endpoint via `npx -y mcp-remote`:

```json
{
  "mcpServers": {
    "metasearch": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://metasearch.com.tr/mcp"]
    }
  }
}
```

## Cursor

Project configuration (`.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "metasearch": {
      "url": "https://metasearch.com.tr/mcp"
    }
  }
}
```

## Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "metasearch": {
      "serverUrl": "https://metasearch.com.tr/mcp"
    }
  }
}
```

## VS Code / GitHub Copilot

Workspace configuration (`.vscode/mcp.json`):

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

## ChatGPT Apps & Connectors (Remote MCP)

1. Open **Settings → Apps & Connectors → Add custom MCP server** (or Developer Mode MCP connectors).
2. Set **Server URL** to `https://metasearch.com.tr/mcp`.
3. Choose **No authentication** (public read-only validation & reference server).
4. Save and verify that all 21 tools (`validate_feed`, `validate_feed_url`, `audit_travel_ai_readiness`, `search_docs`, etc.) and interactive MCP Apps UI cards appear.
5. For ChatGPT Apps directory submission on `platform.openai.com`, `https://metasearch.com.tr/.well-known/openai-apps-challenge` serves the verification token when `OPENAI_APPS_CHALLENGE_TOKEN` is configured.

## Direct JSON-RPC 2.0 via `curl`

List available tools:

```bash
curl -sS https://metasearch.com.tr/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

Validate a CSV snippet for Google Hotel Center:

```bash
curl -sS https://metasearch.com.tr/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "validate_google_hotel_center_list",
      "arguments": {
        "content": "id,name,address,city,country,phone,latitude,longitude,url\nH1,Aegean Hotel,Main St 1,Izmir,TR,+902325550101,38.4237,27.1428,https://example-hotel.com"
      }
    }
  }'
```

The endpoint is currently public and unauthenticated. If authentication is introduced later, this guide will be updated together with protected-resource discovery metadata.
