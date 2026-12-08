# Oxylabs Agent Skills
[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/banners/147-agent-skills.png)](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=agent-skills&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=agent-skills&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=agent-skills&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=agent-skills&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

Official agent skills for Oxylabs products. Each skill provides structured instructions that AI agents can use to interact with Oxylabs services.

- [What are Oxylabs Agent Skills?](#what-are-oxylabs-agent-skills)
- [Available Skills](#available-skills)
- [Product Routing](#product-routing)
- [Installation](#installation)
- [Configuration](#configuration)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What are Oxylabs Agent Skills?

An agent skill is a directory of instructions an AI coding assistant loads before it writes code.
With a skill installed, the assistant knows a product's real connection strings, request payloads and
parameters instead of guessing at them, so the code it produces runs against the actual API rather
than an invented one.

This repository holds the official skills for **Proxies, Agent Browser, Web Unblocker, Video Data and
Web Scraper API**. Each one authenticates with that product's own username and password, listed under
[Configuration](#configuration). Skills for the Oxylabs Web API live in a separate repository,
[oxylabs/web-api-skills](https://github.com/oxylabs/web-api-skills), and use a Web API key.

Skills teach an agent *how* to work with a product. To let an agent call Oxylabs products directly as
tools, see the [MCP documentation](https://developers.oxylabs.io/ai-workflows/mcp?utm_source=github&utm_medium=referral&utm_content=agent-skills&groupid=877) — the two
compose, and installing both is a reasonable default.

## Available Skills

| Skill | Directory | Description |
|-------|-----------|-------------|
| Proxies | [`skills/proxies`](skills/proxies/SKILL.md) | Residential, Mobile, Datacenter, Dedicated Datacenter, ISP and Dedicated ISP proxy network with geo-targeting, IP rotation, and session persistence |
| Web Unblocker | [`skills/web-unblocker`](skills/web-unblocker/SKILL.md) | AI-powered proxy that handles fingerprinting, JavaScript rendering, CAPTCHAs, and improves access reliability automatically |
| Web Scraper API | [`skills/web-scraper-api`](skills/web-scraper-api/SKILL.md) | Production-grade web scraping with structured JSON parsing for 40+ targets and geo-targeting |
| Agent Browser | [`skills/agent-browser`](skills/agent-browser/SKILL.md) | Remote agent browsers via CDP (Playwright/Puppeteer) with built-in request handling and residential proxies |
| Video Data | [`skills/video-data`](skills/video-data/SKILL.md) | Video data extraction (metadata, subtitles, search, channels) and high-bandwidth proxy video downloads |
| HOL Guard | [`skills/hol-guard`](skills/hol-guard/SKILL.md) | Local agent-runtime protection before credential-bearing, cost-bearing, or state-changing Oxylabs workflows |

> **About the Web Scraper API skill:** Web Scraper API is currently available to existing customers only — the documentation now lists it as *Web Scraper API (Classic)*. The skill stays here for customers who already use it. For a new integration, use the Web API skills in [oxylabs/web-api-skills](https://github.com/oxylabs/web-api-skills) instead.

## Product Routing

| Need | Use |
|------|-----|
| Protect the local AI harness before credential-bearing, cost-bearing, or state-changing Oxylabs work | HOL Guard first, then the most specific Oxylabs skill below |
| Bring your own HTTP client, proxy auth, IP rotation, sticky sessions, or raw geo-targeted proxy traffic | Proxies |
| Fetch protected pages without browser interactions | Web Unblocker |
| Get structured data from supported targets, search results, e-commerce pages, or parsed JSON | Web Scraper API |
| Clicks, forms, screenshots, browser state, or Playwright/Puppeteer automation | Agent Browser |
| YouTube metadata, subtitles, search, channel data, or video/audio downloads | Video Data |

Start with the most specific product that fits the task. Validate one small request first, confirm auth, status, and expected output, then scale with explicit limits.


## Installation

### Claude Code (plugin marketplace)

Inside Claude Code, run:

```
/plugin marketplace add oxylabs/agent-skills
/plugin install oxylabs@oxylabs-agent-skills
```

This installs all 6 skills as a single plugin. To update later:

```
/plugin marketplace update oxylabs-agent-skills
```

### Other agents (generic)

```bash
npx skills add https://github.com/oxylabs/agent-skills.git
```

## Configuration

All Oxylabs product skills authenticate via environment variables defined in a `.env` file.

| Variable | Used By | Description |
|----------|---------|-------------|
| `OXY_RES_USERNAME` | Residential/Mobile Proxies | Residential or Mobile proxy username |
| `OXY_RES_PASSWORD` | Residential/Mobile Proxies | Residential or Mobile proxy password |
| `OXY_DC_USERNAME` | Datacenter/ISP Proxies | Datacenter or ISP proxy username |
| `OXY_DC_PASSWORD` | Datacenter/ISP Proxies | Datacenter or ISP proxy password |
| `OXYLABS_USERNAME` | Web Unblocker | Web Unblocker username |
| `OXYLABS_PASSWORD` | Web Unblocker | Web Unblocker password |
| `OXY_WSA_USERNAME` | Web Scraper API, Video Data | Web Scraper API username |
| `OXY_WSA_PASSWORD` | Web Scraper API, Video Data | Web Scraper API password |
| `OXY_AB_USERNAME` | Agent Browser | Agent Browser username |
| `OXY_AB_PASSWORD` | Agent Browser | Agent Browser password |
| `OXY_HB_ENDPOINT` | Video Data | Dedicated high-bandwidth proxy endpoint (for video downloads) |

Read more on our [agent skills documentation](https://developers.oxylabs.io/ai-workflows/agent-skills?utm_source=github&utm_medium=referral&utm_content=agent-skills&groupid=877)

## Practical use cases

| Use case | Which skill does the work |
| --- | --- |
| Writing a proxy connection string that actually authenticates | `proxies` — entry nodes, geo-targeting, IP rotation and session persistence |
| Building a Web Scraper API payload for a supported target | `web-scraper-api` — payload fields, custom parsing and geo-targeting for 40+ targets |
| Automating a real browser from agent code | `agent-browser` — CDP connection, fingerprints, Playwright and Puppeteer |
| Reaching a page that blocks plain requests | `web-unblocker` — gateways, custom headers, JavaScript rendering and SSL |
| Collecting video metadata, subtitles or channel data | `video-data` — search, metadata and High-Bandwidth Proxy downloads |
| Keeping agent-written integrations correct over time | Skills ship with the products, so the agent stops writing parameters that no longer exist |

## Why choose Oxylabs?

- **Official and maintained:** published by Oxylabs alongside the products themselves, so the parameters an agent writes are the parameters the API accepts.
- **Five products, one install:** Proxies, Agent Browser, Web Unblocker, Video Data and Web Scraper API in a single plugin.
- **Your credentials stay yours:** skills are instructions in your own workspace; they carry no keys and send nothing anywhere.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/scraper-api/web/pricing?utm_source=github&utm_medium=referral&utm_content=agent-skills&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### What exactly does a skill give my agent?

Instructions, not credentials and not a server. The skill tells the assistant how a product is
addressed — endpoints, parameter names, authentication shape, output format — so the code it writes
is valid on the first run.

### Which agents can use these?

Any skills-aware agent. Claude Code installs the whole set as one plugin from the marketplace; other
agents load the repository with `npx skills add`. Both commands are under
[Installation](#installation).

### Do I need an Oxylabs account to use the skills?

To read them, no. To run what they produce, yes — each skill calls a product that authenticates with
its own username and password. The full variable list is under [Configuration](#configuration).

### Should I use skills or the MCP server?

They solve different halves. Skills give the agent judgment — when to use a product and how to
address it — and need no running process. An MCP server gives the agent typed tools it can call
directly, and does need a process. Installing both is a reasonable default.

### Where are the Web API skills?

In [oxylabs/web-api-skills](https://github.com/oxylabs/web-api-skills). That repository covers the
Oxylabs Web API and uses a Web API key; this one covers the five products listed above.

## Learn more

- [Agent Skills documentation](https://developers.oxylabs.io/ai-workflows/agent-skills?utm_source=github&utm_medium=referral&utm_content=agent-skills&groupid=877) — install steps, the skill list and the skills-versus-MCP comparison.
- [MCP documentation](https://developers.oxylabs.io/ai-workflows/mcp?utm_source=github&utm_medium=referral&utm_content=agent-skills&groupid=877)
- [All Oxylabs integrations](https://oxylabs.io/resources/integrations?utm_source=github&utm_medium=referral&utm_content=agent-skills&groupid=877)

Related repositories: [Web API Skills](https://github.com/oxylabs/web-api-skills), [Web API MCP](https://github.com/oxylabs/web-api-mcp), [Oxylabs MCP](https://github.com/oxylabs/oxylabs-mcp), [Web API](https://github.com/oxylabs/web-api)

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=agent-skills&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
