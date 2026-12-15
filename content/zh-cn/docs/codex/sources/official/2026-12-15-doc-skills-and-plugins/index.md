---
title: "Codex 文档：Skills 与插件"
linkTitle: "Skills 与插件"
date: 2026-12-15
originalTitle: "Skills & Plugins"
sourceUrl: "https://learn.chatgpt.com/docs/skills-and-plugins"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：Skills 和 plugins 帮助 ChatGPT 与 Codex 以正确的指令、资源和工具完成可重复工作，减少每次对话重复粘贴相同提示词、模板、要求或流程的需要。Skill 是为特定任务或工作流打包指令与支持资源的可复用工作流，可包含名称和描述、工作流指令以及模板、示例、品牌指南、schema 或已连接工具等资源；ChatGPT 支持用 @ 提及 skill，Codex 支持用 $ 提及，页面给出使用 skill-creator 构建、测试、安装并复用 skill 的步骤。Plugin 是可安装的捆绑包，可包含 skills 和提供工具、可选自定义 ChatGPT UI 的 MCP servers，也可包含面向 Codex 运行时（包括 ChatGPT 和 Codex）的 lifecycle hooks，且 ChatGPT 与 Codex 共享一个通用 plugin 目录。页面建议需要聚焦任务的可复用指令时用 skill，需要可安装且可结合已连接服务或其他工具的包时用 plugin，并链接了 Record & Replay、自定义 GPT 迁移以及插件构建、MCP server 构建和公开提交等指南。

**保留理由**：官方页面集中说明 skills 与 plugins 的定义、组成、调用方式和适用分工，并给出构建、安装、迁移与提交入口。
