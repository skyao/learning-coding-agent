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
translation: 待翻译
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
