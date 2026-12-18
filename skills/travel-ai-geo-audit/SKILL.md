---
name: travel-ai-geo-audit
description: Run a complete Travel AI Search (GEO/AEO) and agentic discovery audit for hotel, OTA, airline or travel-tech websites using metasearch.com.tr MCP tools, separating core AI Search Readiness from Agentic Bonus signals and producing copy-paste remediations.
version: 1.0.0
license: MIT
author: metasearch.com.tr
---

# Travel AI & GEO/AEO Audit Skill

Use this workflow whenever a user asks to audit a hotel, OTA, airline, tour operator or travel-tech website for AI search visibility (ChatGPT Search, Perplexity, Gemini, Claude), crawler/WAF access, Travel JSON-LD structured data, SSR HTML readability or agentic discovery (`/llms.txt`, MCP Server Card, Markdown negotiation).

## Rules

1. **Always separate the two scores (v2.0 Dual-Score model):**
   - **AI Search Readiness (0–100 main score)** covers the 4 core axes: AI Crawler & WAF Access (30%), Travel Structured Data (30%), SSR & HTML Readability (20%) and Technical AEO & Trust (20%).
   - **Agentic Readiness (0–100 bonus score)** has 0% weight in the main score and tracks emerging signals (`/llms.txt`, `sitemap.xml`, `/.well-known/mcp/server-card.json`, `Accept: text/markdown`). Never penalize a hotel's main score for lacking `/llms.txt`.
2. **Distinguish live AI search bots from training crawlers:**
   - Blocking `OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot` or `Claude-SearchBot` hurts live AI citation visibility.
   - Blocking training-only bots (`GPTBot`, `ClaudeBot`, `Google-Extended`) is neutral and should be reported as an intentional policy choice, not an error.
3. **Never fabricate entity facts or social URLs:**
   - When generating JSON-LD templates, clearly flag placeholder `sameAs`, address, phone or price fields that the site owner must replace with verified production data.
4. **Always include Google rich-result caveats:**
   - Note that self-serving `AggregateRating` and `FAQPage` JSON-LD generally do not trigger Google SERP rich snippets, though they remain valuable machine-readable entity signals for LLMs.

## Step-by-Step Audit Procedure

1. **Detect vertical and locale:**
   - Pick `vertical`: `hotel`, `ota`, `airline` or `travel-tech` (default `hotel`).
   - Pick `locale`: `tr` or `en` matching the user's language.
2. **Run `audit_travel_ai_readiness`:**
   - Pass `url` for a live public scan, or pass `html` (offline snapshot) when the site is on localhost/staging or behind auth.
   - If the live scan fails due to WAF/bot challenge or timeout, ask the user for the raw HTML or run `npx @metasearch/ai-readiness@^0.2.0 --html ./page.html`.
3. **Diagnose high-impact blockers first:**
   - Check `AI Crawler & WAF Access` for Cloudflare/Akamai bot challenges or `robots.txt` disallows targeting live search bots.
   - Check `SSR & HTML Readability` for empty client-side SPA shells (`<div id="root"></div>`).
   - Check `Travel Structured Data` for missing `Hotel` / `TravelAgency` / `Airline` / `Offer` / `sameAs` JSON-LD.
4. **Generate deterministic starter templates:**
   - If JSON-LD is missing or incomplete, call `generate_jsonld` with the site's `url`, `vertical` and `locale`.
   - If `robots.txt` blocks live search bots or `/llms.txt` is requested, call `generate_llms_txt`.
5. **Ground technical explanations in primary docs:**
   - When citing distribution or metasearch concepts (e.g., Google Hotel Center, rate parity, MCP, drip pricing), call `search_docs` or `get_article` on `metasearch.com.tr` rather than guessing.
6. **Deliver an actionable executive + engineering report:**
   - Lead with both scores (`AI Search Readiness` + `Agentic Bonus`) and pass/warn/fail counts.
   - List Top 5 P0/P1 fixes ordered by score impact.
   - Provide copy-paste JSON-LD and `robots.txt` / `/llms.txt` snippets with explicit placeholder warnings.
