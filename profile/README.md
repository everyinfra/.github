<!-- ph-launch-banner -->
> **We launched on Product Hunt on December 12.** Try it and tell us what to add next: https://www.producthunt.com/posts/everyinfra

<p align="center"><img alt="EveryInfra — The public web, as JSON, for AI applications and agents" src="assets/banner-en.jpg" width="100%"></p>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img alt="The public web, as JSON, for AI agents. A line spider walks across a Xiaohongshu note, a TikTok video and an Amazon product; each field it lands on is typed out as JSON. 1,914 data APIs across 184 platforms, platform-native video transcripts, 17 search tools and an AI API with one API key." src="assets/hero-light.svg" width="100%">
  </picture>
</p>

**Structured public web data, platform-native video transcripts, web search and an OpenAI-compatible AI API for AI applications and agents. One API key, through REST, MCP, n8n or SDK. Pay per call — failed synchronous calls are not charged.**

> **No-signup Bearer API key from `$10 USD` in seconds**: [everyinfra.com/en/prepaid](https://everyinfra.com/en/prepaid?ref=d1-payfirst-org-b1) · Autonomous agents: [everyinfra.com/auth.md](https://everyinfra.com/auth.md) (`POST /api/v1/prepaid-keys`).

<a href="https://everyinfra.com/en/prepaid?ref=d1-payfirst-org-b1"><img src="https://img.shields.io/badge/Instant_Key_($10_No_Signup)-0A7F73?style=for-the-badge" alt="Instant API key from $10 USD, no signup"></a>
<a href="https://everyinfra.com/en/docs?ref=d1-org-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=btn_get_key#quickstart"><img src="https://img.shields.io/badge/Get_API_key-0F766E?style=for-the-badge" alt="Get API key"></a>
<a href="https://everyinfra.com/en/docs?ref=d1-org-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=btn_docs"><img src="https://img.shields.io/badge/Docs-2F363D?style=for-the-badge" alt="Docs"></a>
<a href="https://github.com/everyinfra/everyinfra-agent-plugins"><img src="https://img.shields.io/badge/Agent_plugin-2F363D?style=for-the-badge&logo=github&logoColor=white" alt="Agent plugin"></a>
<a href="https://www.npmjs.com/package/n8n-nodes-everyinfra"><img src="https://img.shields.io/badge/n8n_Node_0.2.12-EA4B71?style=for-the-badge" alt="n8n Node"></a>
<a href="https://badges.n8n.io/954ad268-fdc3-4491-8810-1a9c19dab55f"><img src="https://img.shields.io/badge/n8n-Verified_Node_Partner-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n Official Verified Node Partner"></a>
<a href="https://chromewebstore.google.com/detail/gnmkblkcbedikacekhcbjklafgdifknk"><img src="https://img.shields.io/badge/Chrome_Extension-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Official Chrome Extension"></a>
<a href="https://addons.mozilla.org/addon/everyinfra-json-mcp/"><img src="https://img.shields.io/badge/Firefox_Add--on-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="Official Firefox Add-on"></a>
<a href="https://marketplace.dify.ai/plugins/everyinfra/everyinfra"><img src="https://img.shields.io/badge/Dify_Marketplace-155EEF?style=for-the-badge" alt="Official Dify Plugin"></a>

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp \
  --header "Authorization: Bearer <API Key>"
```

<sub>Cursor, VS Code and Codex: one-click buttons in [everyinfra-agent-plugins](https://github.com/everyinfra/everyinfra-agent-plugins#quick-start).</sub>

**English** · [简体中文](https://github.com/everyinfra/.github/blob/main/profile/README.zh-CN.md) · [Español](https://github.com/everyinfra/.github/blob/main/profile/README.es.md)

| Product | What you get |
| --- | --- |
| [Data](https://everyinfra.com/en/market?ref=d1-org-data-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=table_data) | 1,914 capabilities across 184 platforms, pay-as-you-go USD from $0.56 per 1,000 calls (per-key spend caps & RPM limits) |
| [Video Transcripts](https://everyinfra.com/en/youtube-api?ref=d1-org-video-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=table_video) | Platform-native transcripts across 9 video platforms (YouTube, TikTok, Douyin, Bilibili, X, Reddit, Facebook, LinkedIn, Youku): $0.56/1K native captions; $2.50/1K min long-video ASR |
| [Search](https://everyinfra.com/en/market/search-seo?ref=d1-org-search-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=table_search) | 17 web search, read, map & crawl tools with source links |
| [AI](https://everyinfra.com/en/market/ai?ref=d1-org-ai-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=table_ai) | OpenAI-compatible chat completions, free after a top-up |
| [Cloud CLI](https://github.com/everyinfra/everyinfra-cli) | Official `@everyinfra/cli` (Node & PyPI `uvx`) + 8 AI Agent Skills & 10-host `setup --agent` — zero local Chrome or personal cookies |
| [Chrome & Firefox Extensions](https://chromewebstore.google.com/detail/gnmkblkcbedikacekhcbjklafgdifknk) ([Firefox](https://addons.mozilla.org/addon/everyinfra-json-mcp/)) | Official **EveryInfra: Page Data to JSON & MCP** Chrome extension — turn any live page into structured JSON or MCP snippets |
| [n8n Node](https://github.com/everyinfra/n8n-nodes-everyinfra) | Official `n8n-nodes-everyinfra@0.2.12` community node & AI Agent tool with flat zero-JSON inputs and async job polling |

## Security, Budget Guardrails & Read-Only Remote MCP

- **Zero-install remote HTTPS MCP (`POST https://api.everyinfra.com/mcp`):** no local daemon, no third-party wrapper package, and no shell or filesystem access. Exposes `10` fixed meta-tools (`9/10` annotated `readOnlyHint: true`, `10/10` annotated `destructiveHint: false`; only `everyinfra_create_ticket` creates a support ticket).
- **Per-request cost ceiling (`max_cost_usd`):** `POST /api/v1/social` rejects any call exceeding your ceiling pre-execution with **`HTTP 422 max_cost_exceeded`** (`$0.00` charged).
- **Per-key spend cap & instant revocation (`spend_limit_usd`):** provision scoped tenant/agent keys via `POST /api/v1/customer-keys` (`order_id`, `customer_id`, `spend_limit_usd`) and revoke via `POST /api/v1/customer-keys/{key_id}/disable`; once reached, further calls return **`HTTP 403`**.
- **24-hour idempotent retries (`Idempotency-Key`):** safely retry timed-out calls (`HTTP 503`, `$0.00` charged); reusing a key with different parameters returns **`HTTP 409 idempotency_conflict`**.

Verify the live read-only MCP tool annotations yourself with zero auth or installs:

```bash
curl -sS https://api.everyinfra.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}' \
  | python3 -c 'import sys,json; ts=json.load(sys.stdin)["result"]["tools"]; ro=sum(t["annotations"]["readOnlyHint"] for t in ts); nd=sum(not t["annotations"]["destructiveHint"] for t in ts); print(f"tools={len(ts)} readOnly={ro}/{len(ts)} nonDestructive={nd}/{len(ts)}")'
# -> tools=10 readOnly=9/10 nonDestructive=10/10
```

[MCP Server](https://everyinfra.com/en/mcp-server?ref=d1-org-sec-0102) · [Customer Keys](https://everyinfra.com/en/customer-keys?ref=d1-org-sec-0102) · [API Docs](https://everyinfra.com/en/docs?ref=d1-org-sec-0102) · [Pricing (USD)](https://everyinfra.com/en/pricing?ref=d1-org-sec-0102)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/listed-en-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="assets/listed-en-light.jpg">
  <img alt="Listed on 9 directories: ModelScope, Cursor, MCP Registry, Glama, ClawHub, LobeHub, Qoder, RapidAPI, integrations.sh" src="assets/listed-en-light.jpg" width="100%">
</picture>

<p align="center"><a href="https://everyinfra.com/en/mcp-server?ref=d1-gh-org-0101"><img src="assets/launch-cards/modelscope-en.webp" width="33.33%" alt="EveryInfra on ModelScope"></a><a href="https://cursor.directory/plugins/everyinfra-tiktok-instagram-amazon-data"><img src="assets/launch-cards/cursor-en.webp" width="33.33%" alt="EveryInfra on Cursor Directory"></a><a href="https://clawhub.ai/skills/everyinfra"><img src="assets/launch-cards/clawhub-en.webp" width="33.33%" alt="EveryInfra on ClawHub"></a><a href="https://registry.modelcontextprotocol.io/v0/servers?search=everyinfra"><img src="assets/launch-cards/mcp-registry-en.webp" width="33.33%" alt="EveryInfra on MCP Registry"></a><a href="https://glama.ai/mcp/connectors/com.everyinfra/everyinfra"><img src="assets/launch-cards/glama-en.webp" width="33.33%" alt="EveryInfra on Glama"></a><a href="https://lobehub.com/mcp/everyinfra"><img src="assets/launch-cards/lobehub-en.webp" width="33.33%" alt="EveryInfra on LobeHub"></a><a href="https://qoder.com/en/marketplace/skill?id=ed671cc1-a1c5-400e-9179-9fa7c097a3da"><img src="assets/launch-cards/qoder-en.webp" width="33.33%" alt="EveryInfra on Qoder"></a><a href="https://everyinfra.com/en/xiaohongshu-api?ref=d1-gh-org-0101"><img src="assets/launch-cards/rapidapi-en.webp" width="33.33%" alt="EveryInfra on RapidAPI"></a><a href="https://integrations.sh/everyinfra.com"><img src="assets/launch-cards/integrations-sh-en.webp" width="33.33%" alt="EveryInfra on integrations.sh"></a></p>

## Live numbers and activity

<!-- readme-stats: charts are regenerated weekly, do not edit by hand -->

Both charts are regenerated every day: the first from the live catalogs, the second from the git history of all EveryInfra repositories, including the private gateway (counts only). Each chart prints its update time.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme-stats/coverage-en-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme-stats/coverage-en-light.svg">
  <img alt="Platforms and data APIs by category, read from the live catalog" src="assets/readme-stats/coverage-en-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme-stats/activity-en-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme-stats/activity-en-light.svg">
  <img alt="Commits per day across all EveryInfra repositories and releases per week" src="assets/readme-stats/activity-en-light.svg" width="100%">
</picture>

## Engineering team

This team builds, tests and ships the gateway, billing, data pipelines for 184 platforms, the console, the docs and the SDKs.

| What we check | How |
|---|---|
| Charges and refunds | Regression tests for balances, charges and refunds run before every release. If one fails, the release stops. |
| API descriptions | The docs, SDKs and MCP have to describe the same API. If they disagree, the release stops. |
| Returned data | We check fields against samples to catch platform redesigns. |
| After launch | API pages show the success rate over the last 24 hours. |

[About EveryInfra](https://everyinfra.com/en/about) · Purchasing and high volume: sales@everyinfra.com · Security issues: security@everyinfra.com

<details>
<summary><b>SDK releases and open-source tools</b></summary>

- [Official Browser Extensions (`EveryInfra: Page Data to JSON & MCP`)](https://chromewebstore.google.com/detail/gnmkblkcbedikacekhcbjklafgdifknk) ([Firefox Add-on](https://addons.mozilla.org/addon/everyinfra-json-mcp/)): One-click structured JSON extraction & MCP config generator right in Chrome.
- [Official Cloud CLI (`@everyinfra/cli`)](https://github.com/everyinfra/everyinfra-cli): Node (`npx @everyinfra/cli`) & Python (`uvx everyinfra-cli`) cloud CLI with 8 AI Agent Skills and 10-host `everyinfra setup --agent`.
- [n8n Community Node (`n8n-nodes-everyinfra@0.2.12`)](https://github.com/everyinfra/n8n-nodes-everyinfra): Official n8n node & AI Agent tool with SLSA v1 provenance.
- [AI Framework SDKs (PyPI)](https://everyinfra.com/en/docs?ref=d1-org-sdk-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=sdk_docs): **15 official PyPI packages** — `langchain-everyinfra`, `crewai-everyinfra`, `llama-index-tools-everyinfra`, `everyinfra-haystack`, `openai-agents-everyinfra`, `pydantic-ai-everyinfra`, `autogen-everyinfra`, `semantic-kernel-everyinfra`, `google-adk-everyinfra`, `smolagents-everyinfra`, `dspy-everyinfra`, `strands-everyinfra`, `agno-everyinfra`, `everyinfra-cli`, and core `everyinfra` (plus `npm install everyinfra`).
- Standalone skills: [Router](https://github.com/everyinfra/everyinfra-router-plugin) · [EveryData](https://github.com/everyinfra/everydata-plugin) · [EverySearch](https://github.com/everyinfra/everysearch-plugin) · [EveryAI](https://github.com/everyinfra/everyai-plugin) · [EveryMail](https://github.com/everyinfra/everymail-plugin) · [EveryProxy](https://github.com/everyinfra/everyproxy-plugin) · [Research](https://github.com/everyinfra/everyinfra-research-plugin) · [Data Export](https://github.com/everyinfra/everyinfra-data-export-plugin)

</details>

## Free Open Datasets (Hugging Face)

Explore 70+ free public-web datasets (Parquet & CSV) on our official [EveryInfra Hugging Face Hub](https://huggingface.co/everyinfra?ref=d1-gh-datasets):

- [`retail-grocery-price-dataset`](https://huggingface.co/datasets/everyinfra/retail-grocery-price-dataset) (157.4M rows) — retail grocery pricing & inflation tracking
- [`amazon-1-4m-products-pricing-dataset`](https://huggingface.co/datasets/everyinfra/amazon-1-4m-products-pricing-dataset) (1.42M rows) — e-commerce product taxonomy & pricing intelligence
- [`xiaohongshu-notes-comments-sample-2026`](https://huggingface.co/datasets/everyinfra/xiaohongshu-notes-comments-sample-2026) (5,819 rows) — consumer sentiment & social-commerce NLP
- [`linkedin-ai-data-jobs-skills-2026`](https://huggingface.co/datasets/everyinfra/linkedin-ai-data-jobs-skills-2026) (36.6K rows) — AI hiring demand & extracted skill signals

Need fresh live data beyond static snapshots? Query 180+ platforms / 1,900+ APIs + 17 AI search tools via [EveryInfra Data APIs](https://everyinfra.com/en/market?ref=d1-gh-datasets) (pay-as-you-go USD from `$0.56/1K`; failed synchronous calls are not charged).

<!-- company-info -->
## Company

EveryInfra LLC · 30 N Gould St, Ste N, Sheridan, WY 82801, USA · +1 (307) 418-3419 · [everyinfra.com/en/docs](https://everyinfra.com/en/docs?ref=d1-org-co-b1)
<!-- /company-info -->

[Docs](https://everyinfra.com/en/docs?ref=d1-org-footer-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=footer_site) · [MCP Server](https://everyinfra.com/en/mcp-server?ref=d1-org-mcp-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=footer_mcp) · [Pricing](https://everyinfra.com/en/pricing?ref=d1-org-price-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=footer_pricing) · [<img src="assets/icons/discord.svg" width="16" height="16" alt=""> Discord](https://discord.gg/9f6KmfekZC) · [<img src="assets/icons/telegram.svg" width="16" height="16" alt=""> Telegram: Everyinfra bot](https://t.me/everyinfra_bot) · [Terms](https://everyinfra.com/terms) · [Privacy](https://everyinfra.com/privacy)
