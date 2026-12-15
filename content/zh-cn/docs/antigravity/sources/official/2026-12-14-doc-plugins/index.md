---
title: "插件（Plugins）"
linkTitle: "插件（Plugins）"
date: 2026-12-14
originalTitle: "Plugins"
sourceUrl: "https://antigravity.google/docs/plugins/"
altUrls: ["https://antigravity.google/docs/plugins.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [扩展机制, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：插件把技能、MCP 服务器、自定义智能体与子智能体、规则和生命周期钩子打包成带版本的单一条目，可从 Marketplace、GitHub 仓库或本地目录安装。插件可在 Antigravity App、CLI 与 IDE 中管理，清单为 `plugin.json` 或 `.antigravity-plugin/plugin.json`，本地目录放在 `.agents/plugins/` 或 `~/.gemini/config/plugins/`。CLI 提供 `agy plugin install`、`import`、`list`、`enable`、`disable`、`uninstall` 与 `validate` 子命令，并可从 `~/.gemini/extensions/` 或 `~/.claude/plugins/` 导入扩展。App 与 CLI 的已安装插件会自动同步，远程会话只支持支持的 Marketplace 插件，本地 stdio 或需浏览器登录的插件不会迁移过去。

**保留理由**：列出插件打包的五类组件及其启用后的行为、CLI 完整子命令（含导入 Gemini CLI/Claude Code 与校验选项）以及跨表面同步和远程会话限制。

---
