---
title: "Codex 文档：用 Codex 评审 GitHub 拉取请求"
linkTitle: "GitHub PR 评审"
date: 2026-12-15
originalTitle: "Review GitHub pull requests with Codex"
sourceUrl: "https://learn.chatgpt.com/docs/third-party/github"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文中的插图位置保留为文字说明行（Illustration: ...），未含图片文件；另含一个指向 YouTube 的视频链接行。待翻译。

**内容摘要**：文档说明如何使用 Codex 代码评审对 GitHub pull request 进行额外评审：Codex 阅读 PR diff、遵循仓库指引，并发布聚焦严重问题的标准 GitHub 代码评审。用户可在 PR 评论中 @codex review 触发评审，也可在 Codex 设置中开启 Automatic review 并选择触发时机；在 GitHub 中 Codex 只标记 P0 和 P1 问题。可通过在 AGENTS.md 中添加 ## Code Review Rules 段落定制评审规则，文档给出规则编写建议和示例。Security Review 处于研究预览阶段，可检查 PR diff、仓库上下文及配置的威胁模型或安全指引，通过自动安全评审或 @codex security review 触发。文档最后列出评审未触发时的排查步骤。

**保留理由**：这是 Codex 代码评审接入 GitHub 的官方配置和使用说明，包含触发方式、AGENTS.md 评审规则格式和 Security Review 设置，补充了已收资料中的 PR 评审流程细节。
