---
title: "在自有评测中运行 Grok Build"
linkTitle: "评测集成（Evals）"
date: 2026-12-15
originalTitle: "Run Grok Build in your evals"
sourceUrl: "https://docs.grok.com/build/agents-window/evals"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [实测评测, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：使用 Grok Build SDK（`npm install @cursor/sdk`，并设置 `CURSOR_API_KEY`）可在自己的 eval harness 中运行 Grok Build 的 agent loop，评估 Grok 4.7 及其他目录内模型；Artificial Analysis 和 SWE-rebench 等基准作者已用它为自己的榜单打分。SDK 提供 Local（本地工作树）和 Cloud（隔离托管 VM，克隆仓库）两种运行时，`Agent.prompt()` 用于无状态单任务，也可通过 `Agent.create()` 流式读取 `SDKMessage` 事件、按步骤 delta 和带 model、duration、git 信息的 `RunResult`。同一 harness 只需更换 `model.id` 即可比较 `grok-4.7`、`composer-2.5`、`claude-opus-5`、`gemini-3.1-pro` 等模型，因为 agent loop、工具 schema、prompts 和流结构保持一致。云端每任务在独立 VM 运行可并行扩展，还支持内联配置 MCP 工具、具名子 agent、`run.cancel()` 取消与超时以及 `onStep`/`onDelta` 回调。计费、请求池与 Privacy Mode 规则与 IDE 和 Cloud Agents 相同，eval 流量在 usage dashboard 标注为 SDK；默认 API 速率限制面向开发工作负载，大规模榜单评测需联系支持提高限额。

**保留理由**：提供 SDK 评测的安装与 API 示例、Local/Cloud 运行时区别、跨模型对比方式，以及隐私和限流说明。

---
