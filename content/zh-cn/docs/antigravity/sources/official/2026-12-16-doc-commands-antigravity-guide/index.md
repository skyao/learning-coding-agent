---
title: "Antigravity 指南命令（/antigravity-guide）"
linkTitle: "指南命令"
date: 2026-12-16
originalTitle: "Antigravity guide command (/antigravity-guide)"
sourceUrl: "https://antigravity.google/docs/commands/antigravity-guide/"
altUrls: ["https://antigravity.google/docs/commands/antigravity-guide.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍内置 skill 命令 `/antigravity-guide`，可在 Antigravity App 和 Antigravity CLI 中向 agent 提问如何使用 Antigravity。该命令向 agent 提供 Antigravity CLI、Antigravity IDE、Antigravity App 和 Antigravity SDK 的快速参考以及官方文档站点地图，agent 在用户询问用法时也可自行加载。快速参考未覆盖的问题，agent 会抓取 antigravity.google/docs 对应页面作答，抓取属于网页读取，可能依据权限预设请求批准。创建或调试规则、skill、hook、插件、MCP server 等定制项应使用 `/agy-customizations`。

**保留理由**：说明该内置 skill 覆盖的四个产品形态、自主加载行为、读取文档页的权限影响以及与 `/agy-customizations` 的分工。
