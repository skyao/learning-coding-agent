---
title: "从 Gemini CLI 迁移"
linkTitle: "Gemini CLI 迁移"
date: 2026-12-14
originalTitle: "Migrating from Gemini CLI"
sourceUrl: "https://antigravity.google/docs/cli/gcli-migration/"
altUrls: ["https://antigravity.google/docs/cli/gcli-migration.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [产品形态, 功能更新]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：Antigravity CLI 保留对 Gemini CLI 核心开发体验构造的向后兼容，首次运行时若检测到旧配置会自动弹出交互式清单，供选择要迁移的扩展和全局配置，将活动会话令牌转入系统原生 keyring，并映射默认视觉参数与渲染缓冲。旧扩展可用 `agy plugin import gemini` 转换为原生插件，导入输出会列出 commands 转 skills、mcpServers 迁往 `mcp_config.json` 等结果。工作区规则仍读取 `GEMINI.md` 和 `AGENTS.md`，全局规则在 `~/.gemini/GEMINI.md`，但项目级自定义 skills 路径需从 `.gemini/skills/` 手动迁移到 `.agents/skills/`。MCP 服务器改为独立配置：全局 `~/.gemini/config/mcp_config.json`、工作区 `.agents/mcp_config.json`，远程 URI 键从 `url` 或 `httpUrl` 改为 `serverUrl`。

**保留理由**：给出了 Gemini CLI 到 Antigravity CLI 的逐项路径映射、插件导入命令及输出、MCP schema 键变更和必须手动执行的迁移项。

---
