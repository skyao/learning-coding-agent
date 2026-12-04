---
title: "Codex 文档：非交互模式"
linkTitle: "非交互模式"
date: 2026-12-04
originalTitle: "Non-interactive mode"
sourceUrl: "https://learn.chatgpt.com/docs/non-interactive-mode"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [产品形态, 协作流程, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：`codex exec` 让 Codex 在脚本和 CI 中运行而不打开交互 TUI，进度输出到 `stderr`，只有最终消息写入 `stdout`。默认使用只读沙箱，可用 `--sandbox workspace-write` 或 `danger-full-access` 放宽，`--full-auto` 已不再支持。`--json` 输出 JSONL 事件流，`--output-schema` 让最终响应符合 JSON Schema，`-o` 将最终消息写入文件。认证方面推荐 API key（`CODEX_API_KEY`），GitHub Actions 推荐用 `openai/codex-action`，也介绍了在 CI 中使用 ChatGPT 托管认证的高级做法；还有 `codex exec resume`、要求在 Git 仓库内运行（可用 `--skip-git-repo-check` 覆盖）、CI 失败后自动修复并开 PR 的 workflow 示例，以及 stdin 管道用法。

**保留理由**：官方对 headless 与 CI 场景下 Codex 用法的完整说明，含安全默认值和自动修复 CI 的完整工作流，其他篇未覆盖。
