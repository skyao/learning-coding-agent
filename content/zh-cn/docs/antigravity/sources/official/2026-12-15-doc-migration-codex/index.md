---
title: "从 Codex 迁移配置"
linkTitle: "从 Codex 迁移"
date: 2026-12-15
originalTitle: "Migrate from Codex"
sourceUrl: "https://antigravity.google/docs/migration/codex/"
altUrls: ["https://antigravity.google/docs/migration/codex.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：Antigravity App 内置的 `migrate-agent-settings` 技能可将 Codex 的 `config.toml` MCP 服务器、skills、自定义 prompts 和全局 `AGENTS.md` 指令导入到 `~/.gemini/config/plugins/<plugin-name>/` 下的单个插件中，且不改动 `~/.codex/`。工作区中的 `AGENTS.md` 由 Antigravity 原生发现，无需迁移。Codex 的 `bearer_token_env_var`、`env_http_headers` 和 `${VAR}` 占位符会转换为插件 MCP 配置中的 `${VAR}` 引用与 `variables` 声明，需要变量时插件初始为禁用状态。旧版 SSE MCP 服务器、超过 24 KB 的规则文件不会自动迁移，同名 MCP 服务器会加上 `codex-` 前缀。

**保留理由**：说明 Codex 配置到插件 MCP 配置及变量声明的转换规则、自动迁移边界和 24 KB 规则文件上限，是从 Codex 切换时的官方对照。
