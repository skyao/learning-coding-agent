---
title: "设置参考"
linkTitle: "设置参考"
date: 2026-12-15
originalTitle: "Reference"
sourceUrl: "https://docs.grok.com/build/settings/reference"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：参考页按类别列出 Terminal UI 的环境变量与 TOML 配置项：环境变量覆盖路径与认证、模型与更新、工具/沙箱/功能开关、界面外观、MCP 与日志代理，以及 `.cursor/` 和 Claude 兼容扫描开关（默认全部开启）。TOML 部分说明项目 `.grok/config.toml` 只接受 `[mcp_servers]`、`[plugins]` 和 `[permission]`，并列出 `[models]`、`[model.<id>]`、`[mcp_servers.<name>]`、`[tools]`/`[toolset.*]`、`[sandbox]` 及 `sandbox.toml` 自定义 profile、`[session]`/`[cli]`/`[hints]`、`[ui]` 及子节、`[permission]`、`[features]`/`[subagents]`/`[memory]`、`[skills]`/`[plugins]`/`[compat.*]` 的键和默认值。权限规则求值顺序为 deny > ask > allow；沙箱 profile 可继承内置 profile，并支持禁止网络、只读/读写路径与内核级 `deny` 通配路径。

**保留理由**：提供 Grok Build 环境变量、全部主要 TOML 配置键、默认值与沙箱/权限规则的集中参考。

---
