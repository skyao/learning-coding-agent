---
title: "状态栏"
linkTitle: "状态栏"
date: 2026-12-15
originalTitle: "Status line"
sourceUrl: "https://docs.grok.com/build/features/status-line"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：状态栏是可选的一行实时会话信息，可显示模型、上下文窗口用量、花费或自定义脚本输出，默认关闭，在 `~/.grok/config.toml` 的 `[ui.status_line]` 中配置并重启 Grok 生效。`type` 可选 `builtin`、`command`、`disabled`，内置项包括 `cwd`、`model`、`context`、`cost`、`turn-timer`、`session-name`，默认按 `cwd`、`model`、`context` 顺序显示。`command` 模式运行脚本并从 stdin 传入包含 `model.display_name`、`context_window.used_percentage`、`workspace.branch`、`cwd` 等字段的 JSON，可用 `refresh_interval` 定时刷新。Grok 只从用户或管理员配置读取该节，克隆仓库无法设置状态栏；可用 `grok inspect` 排查配置问题，脚本失败时显示退出码、超时或信号信息。

**保留理由**：记录状态栏的内置项含义、脚本 JSON 输入字段、刷新与错误提示等配置细节。

---
