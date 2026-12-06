# Hacker News Startup & Show HN Signal Extractor — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://news.ycombinator.com/show` in seconds — with **zero headless browser overhead** (`cheerio` engine) and **Pay-Per-Event** pricing (`$0.006` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/hn-tech-signals
- **Apify Actor ID:** `furkan_orbeyi/hn-tech-signals`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-hn-tech-signals": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/hn-tech-signals"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "title": "",
  "link": "https://news.ycombinator.com/vote?id=50782797&how=up&goto=show",
  "meta": "1.",
  "_sourceUrl": "https://news.ycombinator.com/show",
  "_extractedAt": "2026-12-06T12:27:03.969Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~hn-tech-signals/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
