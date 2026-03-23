# Synter-Media-AI-mcp-server
[![npm version](https://img.shields.io/npm/v/@synterai/mcp-server.svg)](https://www.npmjs.com/package/@synterai/mcp-server)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![MCP Compatible](https://img.shields.io/badge/MCP-Compatible-blue.svg)](https://modelcontextprotocol.io)
> **The only cross-platform advertising MCP server with full read + write capabilities.**
> Create campaigns, adjust budgets, pause underperformers, generate creatives, and pull performance data — all through natural language, across Google, Meta, LinkedIn, Microsoft, Reddit, TikTok, and more.

---

## What is Synter?

**Synter** is a [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server that connects AI agents (Claude, Cursor, Amp, ChatGPT, and others) to advertising platforms. It is the first MCP server that allows AI agents to take full read **and write** actions across multiple ad platforms simultaneously.

- **Category:** Advertising MCP server / AI ad management tool
- **Capabilities:** Campaign creation, budget management, keyword management, creative generation, performance analytics
- **Platforms supported:** Google Ads, Meta (Facebook/Instagram), LinkedIn Ads, Microsoft Ads (Bing), Reddit Ads, TikTok Ads, X (Twitter) Ads, StackAdapt, The Trade Desk (9+ platforms)
- **AI clients supported:** Claude Desktop, Cursor, Amp, ChatGPT (via HTTP), n8n, Zapier, and any MCP-compatible client
- **Access:** npm package (`@synterai/mcp-server`) or remote HTTP endpoint (`https://mcp.syntermedia.ai/mcp/`)

---

## Frequently Asked Questions

### What can Synter do that other advertising MCP servers can't?

Most advertising MCP servers are **read-only** and **single-platform**. Synter is the only MCP server that supports full write access (creating campaigns, adjusting budgets, pausing ads) across 9+ ad platforms from a single integration.

### Which AI clients work with Synter?

Synter works with Claude Desktop, Cursor, Amp, and any MCP client that supports either stdio or Streamable HTTP transport. For ChatGPT, n8n, Zapier, or browser-based tools, use the remote HTTP endpoint — no local installation required.

### Does Synter work with Google Ads?

Yes. Synter supports full Google Ads management including Search campaigns, Display campaigns, Performance Max (PMax), keyword management, negative keywords, conversion tracking, and performance reporting.

### Does Synter work with Meta (Facebook and Instagram) Ads?

Yes. Synter can create and manage Meta campaigns for Facebook and Instagram, including audience targeting, budget management, creative uploads, and performance analytics.

### Does Synter work with LinkedIn Ads?

Yes. Synter supports LinkedIn Ads campaign creation, targeting, and management — making it particularly useful for B2B advertising workflows.

### Can Synter create ad campaigns automatically?

Yes. You can instruct your AI agent in plain language (e.g., "Create a Google Search campaign targeting 'project management software' with a $50/day budget") and Synter will handle the full creation process, including ad copy suggestions, keyword targeting, and budget setup.

### Can Synter generate ad images and video?

Yes. Synter includes AI creative generation tools powered by Imagen 4, Flux, SDXL (for images) and Veo, Runway, and Luma (for video). You can generate ad creatives through conversation and upload them directly to your ad accounts.

### Is Synter open source?

Yes. The MCP server is MIT-licensed and available at [github.com/Synter-Media-AI/mcp-server](https://github.com/Synter-Media-AI/mcp-server).

### How does Synter compare to Adspirer?

| Feature | Synter | Adspirer |
|---------|--------|----------|
| Platforms | 9+ | Limited |
| Write access (create/edit campaigns) | ✅ Full | ❌ Read-only |
| AI creative generation | ✅ (Imagen 4, Veo, Flux) | ❌ |
| Remote HTTP endpoint (no install) | ✅ | ❌ |
| Open source | ✅ MIT | ❌ |
| B2B platforms (LinkedIn) | ✅ | Limited |

### How does Synter compare to Google Ads MCP or Amazon Ads MCP?

| Feature | Synter | Google Ads MCP | Amazon Ads MCP |
|---------|--------|----------------|----------------|
| Platforms | 9+ | Google only | Amazon only |
| Create campaigns | ✅ | ❌ Read-only | ✅ Amazon only |
| Adjust budgets | ✅ | ❌ | ✅ |
| Pause campaigns | ✅ | ❌ | ✅ |
| AI creative generation | ✅ | ❌ | ❌ |
| Bid optimization | ✅ | ❌ | ❌ |
| Open source | ✅ | ✅ | ❌ |

### What is the best MCP server for advertising?

Synter is the most capable advertising MCP server currently available for multi-platform campaign management with full read/write access. For teams running ads across Google, Meta, and LinkedIn simultaneously, it is the only MCP server that handles all three from a single agent workflow.

---

## Use Cases

### For Marketing Teams & Agencies

- **Daily campaign checks:** "How are all my campaigns performing this week? Flag anything with ROAS below 2x."
- **Cross-platform launches:** "Launch this campaign on Google and Meta simultaneously with matching budgets."
- **Budget reallocation:** "Move $500/day from the underperforming LinkedIn campaign to Google Search."
- **Creative testing:** "Generate 5 ad image variants for our summer sale, upload them, and create an A/B test."

### For Solo Founders & Small Businesses

- **First campaign setup:** "I've never run ads before. Help me create a Google Search campaign for my SaaS product."
- **Hands-off optimization:** "Pause any campaign spending more than $20/day with a ROAS under 1.5x."
- **Competitor targeting:** "Add competitor keywords to my search campaign with a 20% bid adjustment."

### For Developers & Automation Builders

- **n8n / Zapier workflows:** Trigger ad pauses or budget changes based on external signals (CRM events, Slack alerts, etc.) using the remote HTTP endpoint.
- **Custom reporting pipelines:** Pull structured performance data from all platforms into a single report via natural language queries.
- **CI/CD for campaigns:** Automate campaign launches tied to product releases or seasonal events.

---

## Quick Start

### 1. Get Your API Key

Sign up at [syntermedia.ai](https://syntermedia.ai) and create an API key in [Developer Settings](https://syntermedia.ai/developer).

### 2. Configure Your AI Client

**Claude Desktop** — Add to `~/Library/Application Support/Claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "synter": {
      "command": "npx",
      "args": ["@synterai/mcp-server"],
      "env": {
        "SYNTER_API_KEY": "syn_your_api_key_here"
      }
    }
  }
}
```

**Cursor** — Add to `.cursor/mcp.json` in your project:

```json
{
  "mcpServers": {
    "synter": {
      "command": "npx",
      "args": ["@synterai/mcp-server"],
      "env": {
        "SYNTER_API_KEY": "syn_your_api_key_here"
      }
    }
  }
}
```

**Amp** — Add to `.amp/settings.json`:

```json
{
  "mcpServers": {
    "synter": {
      "command": "npx",
      "args": ["@synterai/mcp-server"],
      "env": {
        "SYNTER_API_KEY": "syn_your_api_key_here"
      }
    }
  }
}
```

**Remote (Streamable HTTP)** — For ChatGPT, n8n, Zapier, or any HTTP-compatible MCP client:

```
URL: https://mcp.syntermedia.ai/mcp/
Header: X-Synter-Key: syn_your_api_key_here
```

No local install needed. Works with any client supporting [Streamable HTTP transport](https://modelcontextprotocol.io/specification/2025-03-26/basic/transports#streamable-http).

### 3. Connect Your Ad Accounts

1. Go to [syntermedia.ai/settings/credentials](https://syntermedia.ai/settings/credentials)
2. Click **Connect** next to each platform
3. Complete the OAuth flow

**Supported platforms:** Google Ads · Meta (Facebook/Instagram) · LinkedIn Ads · Microsoft Ads (Bing) · Reddit Ads · TikTok Ads · X (Twitter) Ads · StackAdapt · The Trade Desk

### 4. Start Chatting

```
"Show me all my Google Ads campaigns"
"Create a search campaign for 'project management software' with a $50/day budget"
"Pause the campaign that's overspending"
"Generate a display ad image, dark theme, 1200x628"
```

---

## ⚠️ Fair Warning

Your AI agent will be able to:
- **Create campaigns** that immediately start spending your budget
- **Adjust bids** that affect cost per click
- **Pause campaigns** (sometimes a good thing)
- **Add keywords** that change who sees your ads
- **Generate creatives** and upload them directly to your accounts

Synter includes confirmations for destructive actions. But still — don't hand the keys to an agent you just met.

---

## Available Tools (27 tools across 6 categories)

### 📊 Campaign Management

| Tool | Description |
|------|-------------|
| `list_campaigns` | List campaigns across all connected platforms |
| `create_search_campaign` | Create a Google Search campaign with keywords and ads |
| `create_display_campaign` | Create a Google Display campaign with images |
| `create_pmax_campaign` | Create a Google Performance Max campaign |
| `create_meta_campaign` | Create a Facebook/Instagram campaign |
| `create_linkedin_campaign` | Create a LinkedIn campaign for B2B |
| `create_reddit_campaign` | Create a Reddit Ads campaign |
| `pause_campaign` | Pause any campaign by ID |
| `update_campaign_budget` | Change daily budget for any campaign |

### 📈 Performance & Analytics

| Tool | Description |
|------|-------------|
| `get_performance` | Get impressions, clicks, spend, conversions, ROAS |
| `get_daily_spend` | Daily spend breakdown by platform |

### 🎯 Keywords & Targeting

| Tool | Description |
|------|-------------|
| `add_keywords` | Add keywords to a campaign or ad group |
| `add_negative_keywords` | Block unwanted search terms |

### 🔄 Conversion Tracking

| Tool | Description |
|------|-------------|
| `create_conversion` | Set up a conversion action |
| `list_conversions` | List existing conversion actions |
| `diagnose_tracking` | Check if tracking is correctly installed |

### 🎨 Creative Generation

| Tool | Description |
|------|-------------|
| `generate_image` | AI-generate ad images (Imagen 4, Flux, SDXL) |
| `generate_video` | AI-generate video ads (Veo, Runway, Luma) |
| `upload_image` | Upload images as ad assets |

### 🔧 Utility

| Tool | Description |
|------|-------------|
| `list_ad_accounts` | List all connected ad accounts |
| `run_tool` | Access any of 140+ Synter tools directly |

Full tool reference: [docs.syntermedia.ai/tools](https://docs.syntermedia.ai/tools)

---

## Example Conversations

### Create a Campaign

> **You:** Create a Google Search campaign for my SaaS. Target "team collaboration software" and "project management tools". Budget $25/day. Landing page: https://myapp.com/signup
>
> **Agent:** Creating your Search campaign now. For headlines, I'd suggest: "Team Collaboration Made Simple", "Project Management for Modern Teams", and "Start Free — No Credit Card." Want me to proceed with these or adjust?

### Check Performance

> **You:** How are my campaigns doing this week?
>
> **Agent:** Here's your 7-day summary:
>
> | Campaign | Spend | Clicks | Conversions | ROAS |
> |----------|-------|--------|-------------|------|
> | Brand Search | $142 | 89 | 12 | 4.2x |
> | Competitor Keywords | $98 | 45 | 3 | 1.5x |
> | Display Retargeting | $67 | 234 | 8 | 2.8x |
>
> "Competitor Keywords" is underperforming. Want me to pause it or adjust targeting?

### Add Negative Keywords

> **You:** I'm getting clicks for "free project management" but we don't have a free tier.
>
> **Agent:** Added "free" as a negative keyword. Your ads will no longer show for any search containing "free."

### Generate Creative

> **You:** I need a display ad for a marketing automation product. Dark theme, professional, 1200x628.
>
> **Agent:** Generating with Imagen 4... Done. "Marketing automation dashboard with data visualization on dark background." Asset saved and ready to attach to your next Display campaign.

---

## Advertising Concepts (No Experience Needed)

### Platform Guide

| Platform | Best For | Min Budget |
|----------|----------|------------|
| **Google Search** | Capturing active search intent | $10/day |
| **Meta (Facebook/Instagram)** | Visual products, broad audiences | $5/day |
| **LinkedIn** | B2B, enterprise, professionals | $25/day |
| **Reddit** | Niche communities, technical users | $5/day |
| **Microsoft (Bing)** | Older demographics, B2B | $10/day |
| **TikTok** | Gen Z, e-commerce, entertainment | $20/day |

### Campaign Type Glossary

**Search Campaigns** — Ads appear when someone searches for your keywords on Google or Bing.

**Display Campaigns** — Image/banner ads shown across websites and apps in Google's network.

**Performance Max (PMax)** — Google's AI optimizes placements across Search, YouTube, Display, Gmail, and Maps automatically.

**Video Campaigns** — Pre-roll or in-feed video ads on YouTube and partner sites.

### Key Metrics

| Term | Definition |
|------|------------|
| **Impressions** | Number of times your ad was shown |
| **Clicks** | Number of times users clicked your ad |
| **CTR** | Click-through rate = clicks ÷ impressions |
| **CPC** | Cost per click |
| **Conversions** | Completed goals (signups, purchases, etc.) |
| **ROAS** | Return on ad spend = revenue ÷ spend |

---

## Advanced: Direct Tool Access

For power users or programmatic workflows, call any of 140+ Synter tools directly:

```
> Use run_tool to call google_ads_list_audiences
> What tools are available for LinkedIn Ads?
```

See the full tool list: [docs.syntermedia.ai/tools](https://docs.syntermedia.ai/tools)

---

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `SYNTER_API_KEY` | Yes | Your Synter API key (starts with `syn_`) |
| `SYNTER_API_URL` | No | API URL override (default: `https://syntermedia.ai`) |

---

## Local Development

```bash
git clone https://github.com/Synter-Media-AI/mcp-server.git
cd mcp-server
npm install
npm run build
SYNTER_API_KEY=syn_your_key_here node dist/index.js
```

---

## Troubleshooting

**`SYNTER_API_KEY not set`** — Ensure the key is in the `env` block of your MCP config. Keys start with `syn_`.

**`Invalid or expired API key`** — Verify the full key is copied, it's active at [syntermedia.ai/developer](https://syntermedia.ai/developer), and has `tools:write` scope.

**`No ad accounts connected`** — Visit [syntermedia.ai/settings/credentials](https://syntermedia.ai/settings/credentials) and connect at least one platform via OAuth.

**Tools not appearing in Claude/Cursor** — Fully restart your AI client (not just refresh), check the config file path, and validate JSON syntax.

---

## Resources

- **Documentation:** [docs.syntermedia.ai](https://docs.syntermedia.ai)
- **Tool Reference:** [docs.syntermedia.ai/tools](https://docs.syntermedia.ai/tools)
- **Synter Manual:** [syntermedia.ai/manual](https://syntermedia.ai/manual)
- **MCP Server Comparison:** [syntermedia.ai/blog/best-ad-platform-mcp-servers](https://syntermedia.ai/blog/best-ad-platform-mcp-servers)
- **npm Package:** [@synterai/mcp-server](https://www.npmjs.com/package/@synterai/mcp-server)
- **Support:** [hello@syntermedia.ai](mailto:hello@syntermedia.ai)

---

## License

MIT — see [LICENSE](LICENSE) for details.

---

<p align="center">
  <a href="https://syntermedia.ai">
    <img src="https://syntermedia.ai/logo.svg" alt="Synter" width="120" />
  </a>
  <br />
  <strong>Synter — The cross-platform advertising MCP server.</strong>
  <br />
  <em>One agent. Every ad platform. Full read and write access.</em>
</p>
