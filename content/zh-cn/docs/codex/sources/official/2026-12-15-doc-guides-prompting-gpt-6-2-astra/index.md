---
title: "Codex 文档：在 Codex 中提示 GPT-6.2"
linkTitle: "提示 GPT-6.2"
date: 2026-12-15
originalTitle: "Prompting GPT-6.2 in Codex"
sourceUrl: "https://learn.chatgpt.com/guides/prompting-gpt-6-2-astra"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [模型, 上下文工程, 多智能体, Agent 循环]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：页面给出在 Codex 中为 GPT-6.2 模型系列（包括 GPT-6.2 Astra 与 GPT-6.2 Sol）编写提示的建议，称相比 GPT-6 Astra，GPT-6.2 Astra 的第一版结果更接近可直接使用，代码更易读易审、文字更直接、视觉作品更丰富。建议像对熟悉项目的同事那样描述需求，并告诉 Codex 审查时会看什么，同时按调查深度选择 reasoning effort：快速调查可用 Medium，追踪一个疑似原因跨多个系统可用 High，多个原因可能相互作用时可考虑 Extra High。任务有多个可独立推进的部分时，让 Codex 按需使用 subagents，也可把这类指令写进相关 skill 或 AGENTS.md，而 Ultra 模式下 Codex 会自行决定何时引入 subagents。视觉任务建议提供参考图或让 Codex 用 GPT Image 创建参考，再让 Codex 按人们实际看到的尺寸审查结果并测试交互；AGENTS.md 应保持精简，只写 Codex 无法从代码、测试或文档推断的项目要求与约定，多 agent 共用机器时要考虑并发构建或测试对 CPU 和内存的占用，并在结束时停止后台任务、删除临时文件。

**保留理由**：官方针对 GPT-6.2 Astra/Sol 的 Codex 提示指南，涵盖 reasoning effort 选择、subagents 并行、视觉参考迭代和精简 AGENTS.md 等具体建议。
