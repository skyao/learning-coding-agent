---
title: "SDK 人设、行为模式与交互"
linkTitle: "人设与系统指令"
date: 2026-12-15
originalTitle: "Personas and instructions"
sourceUrl: "https://antigravity.google/docs/sdk/personas/"
altUrls: ["https://antigravity.google/docs/sdk/personas.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：`system_instructions` 支持纯字符串、`TemplatedSystemInstructions` 和 `CustomSystemInstructions`：字符串自动包装成单个 `user_system_instructions` 段并保留默认脚手架，模板式可覆盖身份并追加命名段落，自定义式替换整个系统提示词并移除全部内置脚手架与环境上下文。`AgentBehavior` 提供默认的 `AUTONOMOUS`、协作并启用规划模式和内置斜杠命令的 `INTERACTIVE`，以及面向小上下文模型的 `MINIMAL`。可通过 `types.SlashCommand` 程序化调用 `/plan`，让代理在 `app_data_dir` 生成 Markdown 实施计划并暂停等待审核。`ask_question` 工具需要显式加入 `BuiltinTools.ASK_QUESTION`、使用 `INTERACTIVE` 模式并注册交互钩子，例如 `AskQuestionHook`、`@hooks.on_interaction` 或 `run_interactive_loop()`。子 agent 的 `CustomSystemInstructions` 只替换默认 `<identity>` 段，保留其余内置子 agent 运行时段落。

**保留理由**：对比了系统指令各格式对默认脚手架的保留或替换差异，并列出 `AgentBehavior` 模式、`/plan` 调用和 `ask_question` 的启用条件，是 SDK 自定义人设与交互流程的配置依据。
