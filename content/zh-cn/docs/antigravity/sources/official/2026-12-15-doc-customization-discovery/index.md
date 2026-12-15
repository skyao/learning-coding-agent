---
title: "自定义配置发现机制"
linkTitle: "配置发现机制"
date: 2026-12-15
originalTitle: "Customization discovery"
sourceUrl: "https://antigravity.google/docs/customization-discovery/"
altUrls: ["https://antigravity.google/docs/customization-discovery.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：页面说明 Antigravity 从工作区与个人两个作用域发现规则、skills、自定义 agent、插件、hooks 和 MCP 服务器的路径：工作区读取 `.agents/`、`AGENTS.md` 与 `GEMINI.md`，个人作用域读取 `~/.gemini/config/`、`~/.gemini/AGENTS.md`、`~/.gemini/GEMINI.md` 及跨工具技能的 `~/.agents/skills/`。它会从工作区文件夹沿父目录检查到仓库根目录，不搜索工作区子文件夹，每个自定义目录只扫描一层深度，超出范围的条目可通过 `skills.json`、`rules.json`、`agents.json`、`plugins.json` 发现清单加载，并支持 `inherits`、`include_only`、`exclude`（不支持通配符）及仓库内 `personal_customization_dir` 个人目录配置。同名 skill 或自定义 agent 按个人仓库目录、工作区、`~/.gemini/config/`、`~/.agents/skills/`、内置项的顺序取舍，CLI 额外加载的 `~/.gemini/antigravity-cli/skills/` 与 `~/.gemini/skills/` 优先级最高。规则和 skills 每个回合前都会重读；App 在设置页与 Customizations 页查看加载结果，CLI 可用 `/skills` 查看并用 `/skills reload` 刷新。

**保留理由**：给出 Antigravity 自定义配置的完整搜索路径、扫描深度、清单字段、优先级冲突规则与各端查看/刷新命令，是理解其上下文和扩展加载机制的关键资料。
