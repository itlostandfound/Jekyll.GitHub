---
layout: single
title: SearXNG
permalink: /ai/infrastructure/searxng/
---

## SearXNG

SearXNG is a free, open-source metasearch engine that answers every query by fanning it out to dozens of upstream engines (Google, Bing, DuckDuckGo, Brave, Wikipedia, and hundreds more), merging and de-duplicating the results, and serving them back with no tracking and no profiling. There are no user accounts, there are no query logs by default, and the whole stack is self-hostable. The project's own tagline says it best: "Search without being tracked."

| | |
|---|---|
| **License** | AGPL-3.0 |
| **GitHub** | [github.com/searxng/searxng](https://github.com/searxng/searxng) (about 40k stars, very active) |
| **Docs** | [docs.searxng.org](https://docs.searxng.org) |
| **Public instances** | [searx.space](https://searx.space) (roughly 70 well-maintained instances) |
| **Language** | Python, fronted by common WSGI servers (uWSGI or Granian) |

### What SearXNG Does

| Capability | What it does |
|------|--------------|
| **Aggregation** | Fans a single query out to up to 261 configured search services, then merges and re-ranks the results locally. |
| **Categories** | Every query runs per category: general, news, images, videos, files, music, IT, maps, science, and social media, each with its own engine set. |
| **Search syntax** | Bangs and prefixes (`!gh`, `!w`, `!news`) jump straight to an engine or category, which is exactly the granularity an agent needs. |
| **Search API** | The same UI query can return JSON, CSV, or RSS via the `format=` parameter. JSON output is the hook that makes SearXNG an agent search backend. |
| **Limiter** | Bot detection and rate limiting for when an instance faces the public internet; you disable it behind a trusted LAN. |
| **Valkey caching** | A Valkey (Redis-compatible) store backs result caching and limiter state, so repeated queries stay cheap. |
| **Answerers** | Small instant-answer plugins can satisfy certain queries before any engine round-trip. |

### Privacy Model

The privacy story has two layers. Between SearXNG and its users: no cookies, no accounts, no stored queries by default. Between SearXNG and upstream engines: queries are submitted by the instance, not by the user, so search engines cannot build a profile of the person asking. A public instance puts you into a shared anonymity pool with everyone else using it. A self-hosted instance keeps every query inside your network, with the trade-off being that upstream engines now see only your instance's IP instead of a crowd's. SearXNG can also run over Tor for instances that want to hide even their own identity.

### Public Instance vs Self-Hosted

| | Public instance | Self-hosted |
|---|---|---|
| **Privacy from upstream** | Shared with the whole instance | Queries come from your IP only |
| **JSON API** | Usually disabled by operators | You enable and own it |
| **Rate limits / CAPTCHAs** | Operator policies vary | You set the policies |
| **Engine and category tuning** | Fixed by the operator | Full control of `settings.yml` |
| **Data path** | Third-party server | Your infrastructure |

### Self-Hosting

The standard deployment path is the upstream Docker image with a Valkey sidecar:

1. Run the container from `ghcr.io/searxng/searxng` (or `searxng/searxng`) with `SEARXNG_BASE_URL` set for your host, and a Valkey container beside it
2. Mount a local `settings.yml` and enable JSON output under `search.formats` (add `json` alongside the default `html`); this is required by every MCP integration and by Firecrawl's Search provider option
3. Expose it behind a reverse proxy (Traefik in this lab) and leave the limiter plugin disabled as long as the instance stays on a trusted internal network
4. For a bare-metal install instead of containers, the maintainers ship an install script (`utils/searxng.sh`) with uWSGI, Granian, NGINX, and Apache guides

Operational reading worth having on hand: the maintenance guide for updates, and the instance admin API. Public-facing instances should also read the limiter docs carefully since they are the main defense against scrapers and bots when JSON is enabled.

### MCP Server (Agent Integration)

There is no single official MCP server, but the community ecosystem is mature. The two most complete options:

**mcp-searxng** ([github.com/ihor-sokoliuk/mcp-searxng](https://github.com/ihor-sokoliuk/mcp-searxng), npm): featured in the GitHub MCP registry. Needs a SearXNG instance with JSON search enabled and no API key or paid plan, which is the entire point next to the Brave/Exa/Firecrawl MCP servers. Tools: `searxng_web_search`, `searxng_search_suggestions`, `searxng_instance_info`, `web_url_read`.

**searxng-mcp-server** ([github.com/bumbaRasch/searxng-mcp-server](https://github.com/bumbaRasch/searxng-mcp-server)): thirteen tools, including web, image, news, video, music, and paper search; a `doctor` tool that diagnoses an instance (JSON API state, limiter state, unresponsive engines); and a `deep_search` dossier mode that chains search, fetch, and synthesis with citations.

Example config pointing an MCP-capable agent at it:

```yaml
mcp_servers:
  searxng:
    command: npx
    args: ["-y", "mcp-searxng"]
    env:
      SEARXNG_URL: "http://searxng.your-lab.lan"
```

### How It Fits the Lab

The connection point is already documented on the [Firecrawl page](/ai/infrastructure/firecrawl/): Firecrawl's self-hosted Search tool accepts a `SEARXNG_ENDPOINT` environment variable, so a local SearXNG instance becomes the search engine behind Firecrawl's agent pipeline instead of Google. Beyond that, a JSON-enabled SearXNG is the cheapest way to give any model or agent real-time web search with zero API keys.

### Use Cases

- **Private agent search:** Give LLMs and MCP clients live web results with no tracking and no paid API
- **Firecrawl Search backend:** Replace upstream Google usage in self-hosted Firecrawl via `SEARXNG_ENDPOINT`
- **Category-specific lookups:** News, images, videos, and academic search through one endpoint
- **Fallback aggregation:** When individual engines rate-limit scraping or block queries, the instance still reaches many others
