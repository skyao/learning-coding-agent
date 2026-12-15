---
title: "文档：处理审批与用户输入"
linkTitle: "处理审批与用户输入"
date: 2026-12-15
originalTitle: "Handle approvals and user input"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/user-input"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 协作流程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文档介绍如何通过 `canUseTool` 回调向用户展示 Claude 的工具使用审批请求和 `AskUserQuestion` 澄清问题，并暂停执行直到返回决定。回调接收工具名、输入与上下文，可返回允许、拒绝或修改后的输入；允许时可用 `updatedPermissions` 回写 `suggestions` 中的规则，在 v2.1.207 之前省略 `updatedInput` 的允许结果会被拒绝。若用户响应时间较长，可注册返回 `defer` 决定的 `PreToolUse` hook 让进程退出并在之后恢复会话。`AskUserQuestion` 的输入包含 `questions` 数组（`header` 最多 12 个字符、每题 2-4 个选项），限制为每次调用 1-4 个问题且子代理中不可用；TypeScript 还可用 `previewFormat` 生成 `markdown` 或 `html` 预览，其中 HTML 会拒绝 `<script>`、`<style>` 和 `<!DOCTYPE>`。此外还介绍了流式输入和自定义工具等其他获取用户输入的方式。

**保留理由**：说明用 `canUseTool` 回调处理工具审批和 `AskUserQuestion` 澄清问题的方式、返回格式与限制，并给出 Python/TypeScript 示例。
