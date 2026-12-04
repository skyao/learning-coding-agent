---
title: "Codex 文档：子智能体"
linkTitle: "子智能体"
date: 2026-12-04
originalTitle: "Subagents"
sourceUrl: "https://learn.chatgpt.com/docs/agent-configuration/subagents"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [多智能体, 上下文工程]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：ChatGPT Work 和 Codex 可以并行生成专门的 agent 并在一次回复中汇总结果，适合代码库探索、多步骤功能实现等高度并行的任务；每个 subagent 各自做模型与工具工作，因此比单 agent 消耗更多 token。页面以 context pollution 和 context rot 解释其价值，建议并行处理读多写少的任务，并行写入需更谨慎。Codex 内置 `default`、`worker`、`explorer` 三个 agent，自定义 agent 以 TOML 文件放在 `~/.codex/agents/` 或 `.codex/agents/`，必须包含 `name`、`description`、`developer_instructions`。subagent 继承父会话的沙箱与审批设置，`agents.enabled` 默认为 `true`，CLI 用 `/subagents` 切换和查看 agent 线程。

**保留理由**：官方对子 agent 触发方式、线程管理、模型与推理强度选择、权限继承和自定义 agent 文件格式的完整说明。
