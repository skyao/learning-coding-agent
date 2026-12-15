---
title: "Grok Build 插件市场发布"
linkTitle: "插件市场"
date: 2026-06-11
originalTitle: "Grok Build Plugin Marketplace"
sourceUrl: "https://grok.com/news/grok-plugin-marketplace"
reprintUrl: "https://web.archive.org/web/20261209214658/https://grok.com/news/grok-plugin-marketplace"
author: "未署名"
publisher: "Grok（SpaceXSI）"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 扩展机制]
products: [cursor]
dateNote: "原站直接下载返回 403，使用 Wayback 快照（2026-12-09 21:46:58 UTC）存档，date 取页面标注的发布日期；快照时间见收录说明。"
---

{{< source-info >}}

**收录说明**：原站直接下载返回 403（Cloudflare 验证页），改用 Internet Archive 的 Wayback 快照（2026-12-09 21:46:58 UTC）取得 HTML，用 extract.py 按 article div.prose 抽取正文；原文存为 original.md，按转载存档。删去代码块后抽取残留的语言标签和文末的 Getting started 引导。

**内容摘要**：Grok Build 推出 Plugin Marketplace，提供一组内置插件。插件可将 skills、斜杠命令、agents、hooks、MCP servers 和 LSPs 打包成一个可安装包，市场内置于 Grok Build，可在终端内浏览、安装和更新。首发合作伙伴插件包括 MongoDB、Vercel、Sentry、Chrome DevTools、Cloudflare 和 Superpowers，分别覆盖数据与查询、部署与域名、堆栈跟踪与生产错误调试、浏览器控制与性能追踪、Workers 与 Durable Objects，以及智能体驱动的工作流。在 Grok Build 内输入 `/marketplace` 浏览目录并按 `i` 安装，或使用 `grok plugin marketplace list` 与 `grok plugin install <name> --trust`。目录中的每个远程插件都固定到特定 commit SHA，Grok Build 在安装时校验该固定版本；市场是开放目录，可通过向 xai-org/plugin-marketplace 提交 PR 发布插件。

**保留理由**：说明插件包组成、首发合作插件清单、安装命令及 commit SHA 校验机制。

---

今天，我们推出 [Grok Build Plugin Marketplace](https://github.com/xai-org/plugin-marketplace)——一组面向 [Grok Build](https://grok.com/product/build) 的内置插件。

一个插件把 [skills](https://grok.com/news/grok-skills)、斜杠命令、agents、hooks、MCP servers 和 LSPs 打包成一个可安装的包。该市场内置于 Grok Build，因此你无需离开终端即可浏览、安装和更新插件。

## [首发时可用的插件](#available-at-launch)

市场首发时提供来自技术栈各环节合作伙伴的插件：

- **[MongoDB](https://www.mongodb.com/docs/mcp-server/overview/)** — 探索数据、管理集合、优化查询。
- **[Vercel](https://github.com/vercel/vercel-plugin)** — 管理部署、检查构建状态、配置域名。
- **[Sentry](https://github.com/getsentry/sentry-for-ai)** — 分析堆栈跟踪、调试生产错误。
- **[Chrome DevTools](https://github.com/ChromeDevTools/chrome-devtools-mcp)** — 控制实时浏览器、记录性能追踪、检查网络请求。
- **[Cloudflare](https://github.com/cloudflare/skills)** — 面向 Workers、Durable Objects 等的技能。
- **[Superpowers](https://github.com/obra/superpowers)** — 流行的智能体驱动工作流。

## [数秒内安装](#install-in-seconds)

在 Grok Build 内输入 `/marketplace` 浏览目录，并按 `i` 安装插件。或者在终端中运行：

```
grok plugin marketplace list
grok plugin install <name> --trust
```


目录中的每个远程插件都固定到一个特定的 commit SHA，Grok Build 在安装时会校验该固定版本。

## [发布你自己的插件](#publish-your-own)

该市场是一个开放目录。如果你构建了想分享的插件，请向 [xai-org/plugin-marketplace](https://github.com/xai-org/plugin-marketplace) 提交 pull request。
