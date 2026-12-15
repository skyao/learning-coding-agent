---
title: "permissions.json 参考"
linkTitle: "permissions.json"
date: 2026-12-15
originalTitle: "permissions.json reference"
sourceUrl: "https://docs.grok.com/build/agents-window/reference/permissions"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全, 扩展机制, 功能更新]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：`permissions.json` 用于配置 MCP 工具和终端命令白名单，并引导 Auto-review 模式的分类器，使工具无需审批即可运行；定义白名单时会覆盖 Grok Build 设置中的对应应用内白名单，使其变为只读。文件可从 `~/.cursor/permissions.json`（每用户）和 `<workspace>/.cursor/permissions.json`（每仓库）读取，同时存在时各字段数组拼接，支持 JSONC，启动时读取并自动重读变更。顶层可选字段为 `mcpAllowlist`、`terminalAllowlist` 和 `autoRun`，优先级严格为团队管理员（dashboard）> permissions.json（per-user ∪ per-repo）> IDE 设置 UI。MCP 白名单条目为 `server:tool` 格式，支持大小写不敏感匹配和 `*` 通配符；终端白名单按大小写敏感的前缀语义匹配；`autoRun` 的 `allow_instructions` 和 `block_instructions` 仅在 Auto-review 模式生效且属于引导而非强制。白名单与 `autoRun` 不属于安全边界，文件仅在启用 Run Mode 时生效，Grok Build 3.5 之前已废弃的 Ask Every Time 模式不参考白名单。

**保留理由**：给出 permissions.json 的完整字段、文件合并与优先级规则、MCP/终端白名单匹配语法、autoRun 配置示例以及生效条件与局限。

---
