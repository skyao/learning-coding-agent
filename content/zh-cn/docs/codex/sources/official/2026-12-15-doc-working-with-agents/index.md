---
title: "Codex 文档：与智能体协作"
linkTitle: "与智能体协作"
date: 2026-12-15
originalTitle: "Working with agents"
sourceUrl: "https://learn.chatgpt.com/docs/working-with-agents"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 协作流程, 产品形态]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。页面中的示意图在原文里仅以引用块保留图注文字（Illustration: ...），没有对应图片文件。待翻译。

**内容摘要**：页面把 agent 定义为能代为完成任务的 AI 系统，它可选择下一步、使用可用工具并根据发现调整方法，由 model、tools 以及 guardrails and human oversight 三要素构成。文章用表格对比聊天与委派给 agent 在起点、后续推进、产出和用户角色上的差异，并列出 ChatGPT、dots、Codex Cloud 和 OpenAI developer tools 四类具备 agentic capabilities 的产品或功能。指南建议在任务需要多步且下一步取决于发现时考虑委派，提供包含任务、上下文、可执行动作和输出要求的清晰 brief，通过检查可见步骤、来源、工具动作和结果来审查工作，并按情况选择 Continue、Redirect 或 Pause and decide。文章提醒 agent 工作可能更慢、消耗更多用量或产生额外费用，建议保存有效的 brief、修正和审查清单，并在委托长期工作时定义运行时间、更新内容和停止条件。文末提供 Give ChatGPT a task、Meet dots、Personalize your dot 和 Build your skills 四个学习链接。

**保留理由**：官方对与 agent 协作的方法论总览，明确 agent 的三要素、聊天与委派的区别、OpenAI 各产品的分工，以及委派、审查和复用的操作建议。
