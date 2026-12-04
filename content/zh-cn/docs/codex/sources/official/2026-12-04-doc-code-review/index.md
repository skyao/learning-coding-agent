---
title: "Codex 文档：代码评审"
linkTitle: "代码评审"
date: 2026-12-04
originalTitle: "Code review"
sourceUrl: "https://learn.chatgpt.com/docs/code-review"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [协作流程, 产品形态]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：ChatGPT 或 Codex 可用于理解代码变更、排查潜在问题和准备评审反馈。Code Review 插件展示 pull request 的描述、变更文件、评论和检查结果；GitHub 代码评审已正式可用，GitLab merge request 支持处于预览，配置后 Codex 还能在用户打开前自动评审 GitHub PR，也可用 `@codex review` 触发。本地变更用内置 `/review` 命令评审，可选择对比基准分支、未提交变更、指定提交或自定义指令，Codex 只报告按优先级排序的发现而不改动工作区。桌面应用的评审面板支持行内评论，以及按整个 diff、文件、hunk 三级 stage、unstage 或 revert，并可在设置中写入评审指令。

**保留理由**：官方对 PR 评审与本地 `/review` 在各客户端上的工作方式的完整说明，是协作流程中代码评审环节的依据。
