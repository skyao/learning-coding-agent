---
title: "Subagents（子智能体）"
linkTitle: "Subagents"
date: 2026-12-16
originalTitle: "Subagents"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/reference/subagents"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [多智能体, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：子智能体是模型可在轮次中途委派的专用子 agent，位于 `bot/subagents/<id>/` 且必须有 `agent.ts`；可添加 `instructions.md` 或在 `agent.ts` 内联 `instructions`，省略 `model` 则继承父模型。父模型读取 `description` 决定是否委派，委派通过 `task` 工具进行，限制内置工具的父 agent 必须把 `"task"` 列入白名单。事件流记录 `subagent.called` 与 `subagent.completed`，子智能体失败或被取消时后者带 `isError: true`。子智能体继承父的执行面，发现阶段会警告并忽略子智能体目录下的 `tools/`、`skills/`、`extensions/`、`mcp-connections/`、`host-connections/`、`channels/`、`schedules/`、`reminders/`、`hooks/`、`sandbox/` 及嵌套 `subagents/`。

**保留理由**：记录子智能体的目录结构、委派入口与事件、工具白名单限制，以及子目录中被忽略的配置类别。

---

子智能体（Subagents）

子智能体（subagent）是模型可以在轮次中途委派任务的专用子 agent。每个子智能体位于 `bot/subagents/<id>/` 下，并需要一个必需的 `agent.ts`。

添加 `instructions.md`，或在 `agent.ts` 中内联 `instructions`，以提供自定义提示词。省略 `model` 则继承父级模型。

父模型读取 `description` 来决定是否委派，因此请像编写[技能描述](https://docs.grok.com/build/agents-window/agent-sdk/reference/skills#skills-instructions-and-tools)那样编写它。

父级通过 `task` 工具进行委派。限制其[内置工具](https://docs.grok.com/build/agents-window/agent-sdk/reference/agent-config#harness-tools)的父级必须把 `"task"` 列入。

流中会记录 `subagent.called` 和 `subagent.completed`。子智能体失败或被取消时，`subagent.completed` 带有 `isError: true`。

```text
bot/subagents/researcher/
├── agent.ts            # description (required), model (optional)
└── instructions.md     # optional custom system prompt
```

```typescript
// bot/subagents/researcher/agent.ts
import { defineAgent } from "@grok/agent-sdk";

export default defineAgent({
  description:
    "Background research: climate history, records, comparisons across many cities.",
  // model: omit to inherit the parent's model
});
```

## 子智能体规则

子智能体继承父级的执行面（execution surface）。发现阶段会对子智能体目录中的以下目录发出警告并忽略：`tools/`、`skills/`、`extensions/`、`mcp-connections/`、`host-connections/`、`channels/`、`schedules/`、`reminders/`、`hooks/`、`sandbox/`，以及嵌套的 `subagents/`。

父级的[指令](https://docs.grok.com/build/agents-window/agent-sdk/reference/instructions)应说明何时委派，例如「当请求需要背景研究时，委派给 `researcher` 子智能体。」

## 子智能体与对等 agent

子智能体把一项工作拆分为单个 agent 内的多个角色。当专用 agent 本身可独立使用时（拥有自己的工具、会话和 playground），应将其做成完整的 agent。见[对等 agent](https://docs.grok.com/build/agents-window/agent-sdk/guides/agent-to-agent#peer-or-subagent)。
