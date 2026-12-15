---
title: "插件市场（Marketplace）"
linkTitle: "插件市场"
date: 2026-12-15
originalTitle: "Marketplace"
sourceUrl: "https://antigravity.google/docs/marketplace/"
altUrls: ["https://antigravity.google/docs/marketplace.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：Marketplace 用于发现、安装和管理 Google 官方（`antigravity-plugins-official`）与合作方（`antigravity-plugins-partners`）的插件，插件可打包 skills、MCP servers、rules、lifecycle hooks 与 subagents。Antigravity App 可通过 Customizations > Marketplace 浏览安装，用 `antigravity://` 深度链接打开市场或指定插件详情页，且在 App 安装的插件会自动同步到 Antigravity CLI 的 Installed 标签。CLI 提供 `/plugin` 交互面板（Tab 切换 Installed 与 Discover，Ctrl+S 安装或卸载，Space 启用或停用）以及 `install`、`uninstall`、`enable`、`disable`、`list` 内联子命令，在 shell 中也可用 `agy plugin install` 从市场、GitHub 仓库或本地目录安装并管理插件。

**保留理由**：集中记录了 Marketplace 的 App 与 CLI 安装管理流程、深度链接格式、市场标识和已安装插件的使用方式，并附有官方与合作方插件目录。
