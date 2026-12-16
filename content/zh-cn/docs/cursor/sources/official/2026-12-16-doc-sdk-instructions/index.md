---
title: "Instructions（常驻指令）"
linkTitle: "Instructions"
date: 2026-12-16
originalTitle: "Instructions"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/reference/instructions"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [上下文工程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Instructions 是每一轮都生效的常驻提示词，根 agent 必须提供，子 agent 可在 `agent.ts` 中内联 `instructions`。编写形式包括 `bot/instructions.md`、默认导出 `defineInstructions({ markdown })` 或字符串的 `bot/instructions.ts`，以及按文件名顺序拼接的 `bot/instructions/` 目录。本地轮次会把 instructions 加上简短身份段作为 system prompt 发送，云端轮次把相同文本放进第一条用户消息；不会在工作区写入 `AGENTS.md`，但父目录的 `AGENTS.md` 仍可进入本地会话。原文建议把 instructions 保持在几行，覆盖身份、何时使用每个工具和输出格式，偶发的多步工作流放到按需加载的 skills。

**保留理由**：记录 instructions 的编写形式、本地与云端投递差异、AGENTS.md 的边界，以及它和 skills 的分工。

---

Instructions（常驻指令）

Instructions 是每一轮都生效的常驻提示词（always-on prompt）。根智能体必须提供它们，子智能体则可以在 `agent.ts` 中内联 `instructions`。

## 编写形式

| 形式 | 适用场景 |
| - | - |
| `bot/instructions.md` | 大多数智能体 |
| `bot/instructions.ts` | 生成的提示词。默认导出 `defineInstructions({ markdown })` 或一个字符串 |
| `bot/instructions/` | 拆分成多个文件的长提示词，按文件名顺序拼接 |

```typescript
// bot/instructions.ts
import { defineInstructions } from "@grok/agent-sdk";

export default defineInstructions({
  markdown: "You are the on-call assistant for the payments team.",
});
```

`markdown` 字符串在文件加载时就已固定。关于在处理器（handler）中读取 secret，参见[添加出口和密钥](https://docs.grok.com/build/agents-window/agent-sdk/deployment#add-egress-and-secrets)。

## 投递

本地轮次会将 instructions 连同简短的身份段作为系统提示词发送，云端轮次则将相同的文本包含在第一条用户消息中。不会以 `AGENTS.md` 的形式写入工作区，但父目录的 `AGENTS.md` 仍可进入本地会话。参见[本地 cwd](https://docs.grok.com/build/agents-window/agent-sdk/reference/agent-config#local-cwd)。

## 内容

将 instructions 保持在几行，覆盖身份、何时使用每个工具以及输出形态。[快速开始](https://docs.grok.com/build/agents-window/agent-sdk/quickstart)中审查者的简短版本：

```text
# PR reviewer

You review GitHub pull requests. Be specific and brief.

1. Call `inspect_pr` first. Never judge a change you haven't fetched.
2. Match your review to the complexity it reports.
3. Never approve a draft.

End with one sentence: the verdict and why.
```

点明工具和决策规则，例如「在回答关于 Y 的问题之前先使用 X」。说明输出约定，包括长度和格式，以便你的[评估（evals）](https://docs.grok.com/build/agents-window/agent-sdk/evals) 可以据此把关。将偶发的多步工作流移到按需加载的 [skills](https://docs.grok.com/build/agents-window/agent-sdk/reference/skills) 中。
