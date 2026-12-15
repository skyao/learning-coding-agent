---
title: "无头模式与脚本"
linkTitle: "无头与脚本"
date: 2026-12-15
originalTitle: "Headless & scripting"
sourceUrl: "https://docs.grok.com/build/cli/headless-scripting"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：无头模式用 `grok -p "..."` 面向脚本、bot 等自动化任务，支持 `-m`、`-s`、`-r`、`-c`、`--cwd`、`--output-format`、`--always-approve`、`--no-alt-screen` 等参数，运行会保存为会话；自动化环境中可传 `--no-auto-update` 或在 `[cli]` 下设 `auto_update = false` 跳过更新检查。输出格式有 `plain`、`json`（结束时一个 JSON 对象）和 `streaming-json`（按行 JSON 事件流）。ACP 模式通过 `grok agent stdio` 以 JSON-RPC 在 stdin/stdout 上运行，示例展示 Node.js 客户端流程：`initialize`、按 `XAI_API_KEY` 或 `cached_token` 选择认证方式并 `authenticate`、`session/new`、`session/prompt`，assistant 文本以 `session/update` 的 `agent_message_chunk` 分块返回。

**保留理由**：补充无头模式完整参数、三种输出格式以及可直接参考的 ACP JSON-RPC 客户端交互与认证流程。

---
