---
title: "Antigravity 的 Plugin Marketplace"
linkTitle: "插件市场"
date: 2026-10-29
originalTitle: "Plugin Marketplace in Antigravity"
sourceUrl: "https://antigravity.google/blog/plugin-marketplace-in-antigravity/"
altUrls: []
author: "Nohe"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [扩展机制, 产品形态]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，待翻译。

**内容摘要**：推出 Plugin Marketplace，在 Antigravity App 与 Antigravity CLI 中集中发现和安装第三方及 Google 构建的插件。插件是带 plugin.json 清单的版本化自包含包，可打包 skills、MCP servers、rules、hooks 和 custom agents 五类扩展原语，并作为单个单元安装、更新、开关。Skills 使用 SKILL.md 并通过渐进披露按需加载；MCP 配置在 mcp_config.json，支持远程 Streamable HTTP 或本地 stdio、用户变量与 OAuth 2.0；hooks.json 包含 SessionStart、PreToolUse、PostToolUse、PreInvocation、PostInvocation、Stop 等触发点。首批伙伴包括 Atlassian、Canva、CrowdStrike、Databricks、Datadog、Dropbox、Figma、monday.com、Ping Identity、SentinelOne、Stripe、Unity，可用 agy plugin install <plugin-name> 安装。

**保留理由**：给出插件包组成（五类原语与具体文件名、钩子点）、首批 12 家伙伴清单和 CLI 安装/校验命令。

---
