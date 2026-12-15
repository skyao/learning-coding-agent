---
title: "Terminal UI 的 Plan 模式"
linkTitle: "TUI Plan 模式"
date: 2026-12-15
originalTitle: "Terminal UI plan mode"
sourceUrl: "https://docs.grok.com/build/features/plan-mode"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Plan 模式下 agent 先探索代码库并起草计划，待你批准后再修改文件。可用 `/plan` 或 `Shift+Tab` 进入，结束时 TUI 打开计划预览，支持 `a` 批准开始构建、`s` 请求修改、`c` 对选中行评论、`q` 退出、`Tab` 在预览与输入框间切换，`/view-plan` 可重新打开已保存预览。审批前只允许编辑 Markdown 文件，其他编辑在 auto 或 always-approve 下也会被拒绝；子 agent 的编辑同样被拒绝。Plan 模式只限制编辑工具而不限制 shell，bash 仍可通过重定向写入。

**保留理由**：给出 Plan 模式在 TUI 中的进入方式、审批快捷键、编辑门禁范围与状态标记等具体交互细节。

---
