---
title: "插件（Plugins）"
linkTitle: "插件 Plugins"
date: 2026-12-15
originalTitle: "Plugins"
sourceUrl: "https://docs.grok.com/build/agents-window/plugins"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 开放与价格]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Plugins 把 rules、skills、agents、commands、MCP servers 和 hooks 打包为可分发的 bundle，同时支持 Agent Plugins 开放标准（根目录 `plugin.json`，仅 skills 和 MCP servers）和 Grok Build Plugins（`.cursor-plugin/plugin.json`，新增 rules、agents、commands、hooks 与 variables）。官方市场插件以 Git 仓库分发、全部开源且每个版本经人工审核；团队市场在 Teams 和 Enterprise 计划可用，Teams 最多 1 个（Default 市场不计入）、Enterprise 无限，提供 Default Off、Default On、Required 三种安装模式，可按 Organization Groups 限制访问、在 Dashboard 配置变量，并允许成员把 `~/.cursor/skills/` 的个人 skill 发布到 Default 市场（管理员可关闭 Allow Members to Publish）。GitHub 导入可开 Enable Auto Refresh，最多每 10 分钟重建一次索引，运行中的 Cloud Agent 保留启动时的插件版本；本地插件放在 `~/.cursor/plugins/local` 测试，Enterprise 默认关闭 Allow local plugin imports 且该设置同时控制 Import from Disk。

**保留理由**：涵盖两种插件格式的组件差异、团队市场套餐上限与安装模式、变量和刷新机制、skill 发布流程，以及本地插件的加载范围与符号链接限制。

---
