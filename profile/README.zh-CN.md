<p align="center"><img alt="EveryInfra：公开网页数据，JSON 直出，给 AI 应用和智能体用" src="assets/banner-zh.jpg" width="100%"></p>

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img alt="面向 AI Agent 的公开网页 JSON。一只线条蜘蛛走过小红书笔记、TikTok 视频和亚马逊商品页，脚落到的字段逐字打成 JSON。184 个平台 1,914 项数据能力、9 平台垂直视频转写、17 个搜索工具和 AI 接口，一个 API Key 全部可用。" src="assets/hero-light.svg" width="100%">
  </picture>
</p>

**给 AI 应用和 Agent 的结构化网页数据、按平台垂直视频转写、网页搜索和 <img src="assets/icons/codex.svg" width="16" height="16" alt=""> OpenAI 兼容 AI 接口。一个 API Key，走 REST、MCP、n8n 或 SDK 都行。按次计费，同步调用失败不收费。**

> **免注册 `$10` 美元秒拿 Bearer API Key**：[everyinfra.com/prepaid](https://everyinfra.com/prepaid?ref=d1-payfirst-org-b1) · AI Agent 自主购 Key：[everyinfra.com/auth.md](https://everyinfra.com/auth.md)（`POST /api/v1/prepaid-keys`）。

<a href="https://everyinfra.com/prepaid?ref=d1-payfirst-org-b1"><img src="https://img.shields.io/badge/免注册秒拿_Key_($10)-0A7F73?style=for-the-badge" alt="免注册先付 $10 秒拿 API Key"></a>
<a href="https://everyinfra.com/docs?ref=d1-org-zh-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=btn_get_key_zh#quickstart"><img src="https://img.shields.io/badge/获取_API_Key-0F766E?style=for-the-badge" alt="获取 API Key"></a>
<a href="https://everyinfra.com/docs?ref=d1-org-zh-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=btn_docs_zh"><img src="https://img.shields.io/badge/文档-2F363D?style=for-the-badge" alt="文档"></a>
<a href="https://github.com/everyinfra/everyinfra-agent-plugins/blob/main/i18n/README.zh-CN.md"><img src="https://img.shields.io/badge/Agent_插件-2F363D?style=for-the-badge&logo=github&logoColor=white" alt="Agent 插件"></a>
<a href="https://www.npmjs.com/package/n8n-nodes-everyinfra"><img src="https://img.shields.io/badge/n8n_节点_0.2.12-EA4B71?style=for-the-badge" alt="n8n 节点"></a>
<a href="https://badges.n8n.io/954ad268-fdc3-4491-8810-1a9c19dab55f"><img src="https://img.shields.io/badge/n8n-Verified_Node_Partner-EA4B71?style=for-the-badge&logo=n8n&logoColor=white" alt="n8n Official Verified Node Partner"></a>
<a href="https://chromewebstore.google.com/detail/gnmkblkcbedikacekhcbjklafgdifknk"><img src="https://img.shields.io/badge/官方_Chrome_扩展-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="官方 Chrome 扩展"></a>
<a href="https://addons.mozilla.org/addon/everyinfra-json-mcp/"><img src="https://img.shields.io/badge/官方_Firefox_扩展-FF7139?style=for-the-badge&logo=firefoxbrowser&logoColor=white" alt="官方 Firefox 扩展"></a>
<a href="https://marketplace.dify.ai/plugins/everyinfra/everyinfra"><img src="https://img.shields.io/badge/Dify_官方插件商店-155EEF?style=for-the-badge" alt="Dify 官方插件"></a>

```bash
claude mcp add --transport http everyinfra https://api.everyinfra.com/mcp \
  --header "Authorization: Bearer <API Key>"
```

<sub>Cursor、VS Code 和 Codex 的一键安装按钮在 [everyinfra-agent-plugins](https://github.com/everyinfra/everyinfra-agent-plugins/blob/main/i18n/README.zh-CN.md)。在中国大陆，可以把地址换成 `https://api-cn.everyinfra.com/mcp`。</sub>

[English](https://github.com/everyinfra) · **简体中文** · [Español](https://github.com/everyinfra/.github/blob/main/profile/README.es.md)

| 产品 | 能做什么 |
| --- | --- |
| [数据](https://everyinfra.com/market?ref=d1-org-data-zh-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=table_data_zh) | 184 个平台 1,914 项能力，按量美元每千次 $0.56 起（支持单 Key 花费上限与 RPM 限流） |
| [视频转写](https://everyinfra.com/en/youtube-api?ref=d1-org-video-zh-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=table_video_zh) | 9 大视频平台按平台垂直字幕/转写（YouTube / TikTok / 抖音 / B 站 / X / Reddit / Facebook / LinkedIn / 优酷）：原生字幕 $0.56/千次，长视频 ASR $2.50/千分钟 |
| [搜索](https://everyinfra.com/en/market/search-seo?ref=d1-org-search-zh-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=table_search_zh) | 17 个网页搜索与 Markdown 抓取工具，结果带来源链接 |
| [AI](https://everyinfra.com/en/market/ai?ref=d1-org-ai-zh-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=table_ai_zh) | <img src="assets/icons/codex.svg" width="16" height="16" alt=""> OpenAI 兼容的对话接口，充值后免费用 |
| [云端 CLI](https://github.com/everyinfra/everyinfra-cli/blob/main/README.zh-CN.md) | 官方 `@everyinfra/cli`（Node & PyPI `uvx`）+ 8 项 Agent Skills 与 10 宿主一键 `setup --agent`，零本地 Chrome 与个人 Cookie |
| [Chrome / Firefox 扩展](https://chromewebstore.google.com/detail/gnmkblkcbedikacekhcbjklafgdifknk)（[Firefox](https://addons.mozilla.org/addon/everyinfra-json-mcp/)） | 官方 **EveryInfra: Page Data to JSON & MCP** 浏览器扩展，一键把当前网页转结构化 JSON 与 MCP 配置 |
| [n8n 节点](https://github.com/everyinfra/n8n-nodes-everyinfra) | 官方 `n8n-nodes-everyinfra@0.2.12` 社区节点与 AI Agent 工具（扁平零 JSON 表单 + 异步轮询） |

## 安全架构、预算硬护栏与只读远程 HTTPS MCP

- **免安装只读远程 HTTPS MCP（`POST https://api.everyinfra.com/mcp`，中国大陆直连 `https://api-cn.everyinfra.com/mcp`）：** 零本地守护进程、零第三方包装器、不碰本地文件系统与 Shell；固定 `10` 个元工具中 **`9/10` 标注 `readOnlyHint: true`**、**`10/10` 标注 `destructiveHint: false`**（仅 `everyinfra_create_ticket` 用于提交工单）。
- **单次限价（`max_cost_usd`）：** `POST /api/v1/social` 超出上限在执行前返回 **`HTTP 422 max_cost_exceeded`**，计费 `$0.00`。
- **单 Key 硬封顶与即时停用（`spend_limit_usd`）：** 通过 `POST /api/v1/customer-keys` 签发独立限额 Key，并可调用 `POST /api/v1/customer-keys/{key_id}/disable` 立即停用；触顶返回 **`HTTP 403`**。
- **24 小时幂等去重（`Idempotency-Key`）：** 同步调用失败不收费（`HTTP 503` 可安全重试），同键换参返回 **`HTTP 409 idempotency_conflict`**。

[MCP 服务](https://everyinfra.com/mcp-server?ref=d1-org-sec-0102) · [文档](https://everyinfra.com/docs?ref=d1-org-sec-0102) · [定价（USD）](https://everyinfra.com/pricing?ref=d1-org-sec-0102)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/listed-zh-dark.jpg">
  <source media="(prefers-color-scheme: light)" srcset="assets/listed-zh-light.jpg">
  <img alt="已上架 9 家平台: ModelScope, Cursor, MCP Registry, Glama, ClawHub, LobeHub, Qoder, RapidAPI, integrations.sh" src="assets/listed-zh-light.jpg" width="100%">
</picture>

<p align="center"><a href="https://everyinfra.com/mcp-server?ref=d1-gh-org-zh-0101"><img src="assets/launch-cards/modelscope-zh.webp" width="33.33%" alt="EveryInfra 已上架 ModelScope"></a><a href="https://cursor.directory/plugins/everyinfra-tiktok-instagram-amazon-data"><img src="assets/launch-cards/cursor-zh.webp" width="33.33%" alt="EveryInfra 已上架 Cursor Directory"></a><a href="https://clawhub.ai/skills/everyinfra"><img src="assets/launch-cards/clawhub-zh.webp" width="33.33%" alt="EveryInfra 已上架 ClawHub"></a><a href="https://registry.modelcontextprotocol.io/v0/servers?search=everyinfra"><img src="assets/launch-cards/mcp-registry-zh.webp" width="33.33%" alt="EveryInfra 已上架 MCP Registry"></a><a href="https://glama.ai/mcp/connectors/com.everyinfra/everyinfra"><img src="assets/launch-cards/glama-zh.webp" width="33.33%" alt="EveryInfra 已上架 Glama"></a><a href="https://lobehub.com/zh/mcp/everyinfra"><img src="assets/launch-cards/lobehub-zh.webp" width="33.33%" alt="EveryInfra 已上架 LobeHub"></a><a href="https://qoder.com/en/marketplace/skill?id=ed671cc1-a1c5-400e-9179-9fa7c097a3da"><img src="assets/launch-cards/qoder-zh.webp" width="33.33%" alt="EveryInfra 已上架 Qoder"></a><a href="https://everyinfra.com/xiaohongshu-api?ref=d1-gh-org-zh-0101"><img src="assets/launch-cards/rapidapi-zh.webp" width="33.33%" alt="EveryInfra 已上架 RapidAPI"></a><a href="https://integrations.sh/everyinfra.com"><img src="assets/launch-cards/integrations-sh-zh.webp" width="33.33%" alt="EveryInfra 已上架 integrations.sh"></a></p>

## 实时数字与活跃度

<!-- readme-stats: charts are regenerated weekly, do not edit by hand -->

两张图每周重新生成：第一张读线上目录，第二张读 EveryInfra 全部仓库（含未公开的网关仓，只统计数量）的 git 记录。图上写着更新时间。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme-stats/coverage-zh-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme-stats/coverage-zh-light.svg">
  <img alt="按类别统计的平台数和数据接口数，读自线上目录" src="assets/readme-stats/coverage-zh-light.svg" width="100%">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme-stats/activity-zh-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/readme-stats/activity-zh-light.svg">
  <img alt="EveryInfra 全部仓库每天的提交和每周的发版" src="assets/readme-stats/activity-zh-light.svg" width="100%">
</picture>

## 工程师团队

网关、计费、184 个平台的数据管线、控制台、文档和 SDK，都由这个团队开发、测试、上线。

| 测什么 | 怎么测 |
|---|---|
| 扣费和退款 | 每次发布前跑一遍余额、扣费、退款的回归测试，没通过不上线。 |
| 接口说明 | 文档、SDK 和 MCP 描述的接口必须一致，对不上不发布。 |
| 返回的数据 | 抽样核对字段，看平台有没有改版。 |
| 上线以后 | 接口页上写着近 24 小时的成功率。 |

[关于 EveryInfra](https://everyinfra.com/about) · 采购、大用量：sales@everyinfra.com · 安全漏洞：security@everyinfra.com

<details>
<summary><b>SDK 发布与开源工具</b></summary>

- [官方浏览器扩展（`EveryInfra: Page Data to JSON & MCP`）](https://chromewebstore.google.com/detail/gnmkblkcbedikacekhcbjklafgdifknk)（[Firefox 扩展](https://addons.mozilla.org/addon/everyinfra-json-mcp/)）：浏览器内一键提取页面结构化 JSON 并导出 MCP 配置。
- [官方云端 CLI（`@everyinfra/cli`）](https://github.com/everyinfra/everyinfra-cli/blob/main/README.zh-CN.md)：支持 `npx @everyinfra/cli` 与 `uvx everyinfra-cli`，内置 8 项垂直 Agent Skills 与 10 宿主一键 `everyinfra setup --agent`。
- [n8n 官方社区节点（`n8n-nodes-everyinfra@0.2.12`）](https://github.com/everyinfra/n8n-nodes-everyinfra)：带 SLSA v1 provenance 认证，支持 AI Agent Tool 与异步自动轮询。
- [AI 框架与核心 SDK](https://everyinfra.com/docs?ref=d1-org-sdk-zh-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=sdk_docs_zh)：**15 个 PyPI 官方包全满编** — `langchain-everyinfra`、`crewai-everyinfra`、`llama-index-tools-everyinfra`、`everyinfra-haystack`、`openai-agents-everyinfra`、`pydantic-ai-everyinfra`、`autogen-everyinfra`、`semantic-kernel-everyinfra`、`google-adk-everyinfra`、`smolagents-everyinfra`、`dspy-everyinfra`、`strands-everyinfra`、`agno-everyinfra`、`everyinfra-cli` 与核心 `everyinfra`（另含 `npm install everyinfra`）。
- 独立 Skill：[Router](https://github.com/everyinfra/everyinfra-router-plugin) · [EveryData](https://github.com/everyinfra/everydata-plugin) · [EverySearch](https://github.com/everyinfra/everysearch-plugin) · [EveryAI](https://github.com/everyinfra/everyai-plugin) · [EveryMail](https://github.com/everyinfra/everymail-plugin) · [EveryProxy](https://github.com/everyinfra/everyproxy-plugin) · [Research](https://github.com/everyinfra/everyinfra-research-plugin) · [Data Export](https://github.com/everyinfra/everyinfra-data-export-plugin)

</details>

## 免费开源数据集（Hugging Face）

在官方 [EveryInfra Hugging Face 主页](https://huggingface.co/everyinfra?ref=d1-gh-datasets) 免费下载 70+ 份公开网页数据集（Parquet / CSV）：

- [`retail-grocery-price-dataset`](https://huggingface.co/datasets/everyinfra/retail-grocery-price-dataset)（1.574 亿行）— 商超零售价格与通胀追踪
- [`amazon-1-4m-products-pricing-dataset`](https://huggingface.co/datasets/everyinfra/amazon-1-4m-products-pricing-dataset)（142 万行）— 亚马逊商品类目与定价情报
- [`xiaohongshu-notes-comments-sample-2026`](https://huggingface.co/datasets/everyinfra/xiaohongshu-notes-comments-sample-2026)（5,819 行）— 小红书消费舆情与社媒电商 NLP
- [`linkedin-ai-data-jobs-skills-2026`](https://huggingface.co/datasets/everyinfra/linkedin-ai-data-jobs-skills-2026)（3.66 万行）— AI 岗位与技能结构化信号

需要超越静态样本的实时线上数据？直接调用 [EveryInfra 数据接口市场](https://everyinfra.com/market?ref=d1-gh-datasets)（180+ 平台 / 1,900+ 接口 + 17 个 AI 搜索工具，纯美元按量计费 `$0.56/1K` 起，同步调用失败不收费）。

<!-- company-info -->
## 公司信息

EveryInfra LLC · 30 N Gould St, Ste N, Sheridan, WY 82801, USA · +1 (307) 418-3419 · [EveryInfra 文档](https://everyinfra.com/docs?ref=d1-org-sec-0102)
<!-- /company-info -->

[文档](https://everyinfra.com/docs?ref=d1-org-footer-zh-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=footer_site_zh) · [MCP 服务](https://everyinfra.com/en/mcp-server?ref=d1-org-mcp-zh-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=footer_mcp_zh) · [定价](https://everyinfra.com/pricing?ref=d1-org-price-zh-b1&utm_source=github&utm_medium=readme&utm_campaign=org-profile&utm_content=footer_pricing_zh) · [<img src="assets/icons/discord.svg" width="16" height="16" alt=""> Discord](https://discord.gg/9f6KmfekZC) · [<img src="assets/icons/telegram.svg" width="16" height="16" alt=""> Telegram：Everyinfra bot](https://t.me/everyinfra_bot) · [条款](https://everyinfra.com/terms) · [隐私](https://everyinfra.com/privacy)
