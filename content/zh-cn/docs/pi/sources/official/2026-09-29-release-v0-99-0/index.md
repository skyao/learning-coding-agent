---
title: "Pi 0.99.0 版本说明"
linkTitle: "0.99.0 版本说明"
date: 2026-09-29
originalTitle: "v0.99.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v0.99.0"
altUrls: ["https://pi.dev/changelog/releases/0.99.0"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [功能更新]
products: [pi]
dateNote: "date 取 GitHub Release 的发布时间（UTC）。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v0.99.0 的说明正文；pi.dev/changelog 同版本页内容相同。原文存为 original.md。待翻译。

**内容摘要**：v0.99.0 的新功能有五项：Codemode 与 MCP（内置扩展，`codemode` 工具在 QuickJS 沙箱中运行模型写的 JavaScript 并调用 Pi 的工具，另有 `tool_search`）、跟随终端调色板的 `system` 主题（成为默认）、`/login openai` 的 Sign in with ChatGPT、实验性的虚拟模型（`pi.registerVirtualModel()`）、分类器模型（Jev 分类器，以及任意 llama.cpp 模型）。其余新增包括扩展工具 API（`exposure`、`namespace`、`ctx.executeTool()` 等）、`defaultTools` 的 `+name`/`-name` 写法、Claude Sonnet 5.5 支持（自适应思考、1M 上下文窗口）。变更包括构建改用 TypeScript 7.0 和 ES2024 目标、`--no-extensions` 同时禁用内置扩展、`bash` 与 `powershell` 结构化结果最多保留 1 MiB 输出。另有大量修复，多项标为继承自上游。

**保留理由**：版本说明提供 Codemode、MCP、虚拟模型进入核心的具体日期（2026-09-29）与落地细节，可与「你们说过不做 MCP」的解释对照。
