# Direct `curl` Streamable HTTP Examples

## List tools

```bash
curl -sS https://metasearch.com.tr/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

## Validate a remote feed URL (up to 2 MB)

```bash
curl -sS https://metasearch.com.tr/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "validate_feed_url",
      "arguments": {
        "url": "https://metasearch.com.tr/examples/hotel-feed-sample.csv",
        "target": "google_hotel_center"
      }
    }
  }'
```

## Audit a travel website for AI Search (GEO/AEO) readiness

```bash
curl -sS https://metasearch.com.tr/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{
    "jsonrpc": "2.0",
    "id": 3,
    "method": "tools/call",
    "params": {
      "name": "audit_travel_ai_readiness",
      "arguments": {
        "url": "https://metasearch.com.tr",
        "vertical": "travel-tech",
        "locale": "en"
      }
    }
  }'
```
