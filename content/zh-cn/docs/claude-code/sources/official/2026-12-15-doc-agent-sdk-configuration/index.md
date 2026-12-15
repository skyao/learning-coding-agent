---
title: "文档：配置你的智能体（Agent SDK）"
linkTitle: "配置你的智能体"
date: 2026-12-15
originalTitle: "Configure your agent"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/configuration"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 模型]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Agent SDK 会话从设置文件、环境变量和启动时传入的 `options` 对象（TypeScript 的 `Options`、Python 的 `ClaudeAgentOptions`）读取配置，每个字段都可选。`model` 可设别名或完整模型名，`fallbackModel`/`fallback_model` 可设备用模型或逗号分隔列表；Messages API 的 `temperature`、`top_p`、`max_tokens` 在 options 对象上没有对应字段。`env` 选项为会话进程设置环境变量，TypeScript 中会替换子进程环境，Python 中合并并覆盖继承值；`cwd` 决定项目设置、技能发现和会话存储所属项目。`maxTurns`/`max_turns` 与 `maxBudgetUsd`/`max_budget_usd` 限制轮数和花费，达到上限时结果消息的 subtype 分别为 `error_max_turns` 和 `error_max_budget_usd`。流式输入会话可在运行中通过 `setModel()`/`set_model()` 和 `setPermissionMode()`/`set_permission_mode()` 切换模型和权限模式；TypeScript 还提供 `applyFlagSettings()` 和 `updateSettings()`。

**保留理由**：汇总 SDK 会话 options 的组成、模型与环境变量设置、轮数与预算上限及会话中修改配置的语言差异，并给出各功能对应的选项表。
