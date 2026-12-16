---
title: "Agent 配置（defineAgent）"
linkTitle: "Agent 配置"
date: 2026-12-16
originalTitle: "Agent config"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/reference/agent-config"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, 运行环境, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：`bot/agent.ts` 默认导出 `defineAgent(config)`，用于设置运行 agent 的模型和本地运行的默认值，根 agent 的每个字段都是可选的。模型默认 `grok-4.7`，带 `reasoning_effort=high` 和 `fast=true`，子 agent 省略则继承。`tools` 是内置工具白名单，省略时获得完整标准工具集，空列表会关闭所有内置工具；`fs` 可挂载 tempFs、unionFs、readOnlyFs 等自定义文件树，`workspace` 须为 `/tmp` 之外的绝对路径且默认 `/`。`local.sandbox` 默认关闭，开启后 shell 命令没有网络访问，工作区外的写入和删除被拒绝，需要审批的工具调用 fail closed。`concurrency.maxRunningTurns` 取 1 到 200 的正整数，槽位满时新轮次按到达顺序排队并记录 `turn.queued`；`persistent` 字段已移除，发现阶段会拒绝仍设置它的配置。

**保留理由**：记录 agent 级配置字段、模型与工具默认值、沙箱和自定义文件系统的行为边界，以及并发排队和已移除字段的处理方式。
