---
title: "提示词与指令"
linkTitle: "提示词与指令"
date: 2026-12-16
originalTitle: "Prompting and instructions"
sourceUrl: "https://antigravity.google/docs/learn/prompting/"
altUrls: ["https://antigravity.google/docs/learn/prompting.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍编写有效提示词的方法，把提示词视为清晰的技术写作，开头说明目标、约束和完成定义。提出有效提示词的四个要素：Goal（目标）、Scope and inputs（范围与输入）、Constraints（约束）和 Verification（验证），并对比模糊提示与具体规格的差异。建议分层放置指令：工作区规则（AGENTS.md、GEMINI.md 或 .agents/rules/*.md）、全局规则（~/.gemini 下对应文件与 rules）、规则激活模式（always_on、glob、model_decision、manual）、按需加载的 SKILL.md，以及用 /learn 把纠正沉淀为规则或技能。给出四项约束与反馈习惯：明确负面约束、为自定义格式给一个具体示例、以可运行检查结尾、尽早纠偏（CLI 按 Esc 并运行 /rewind，App 点击 Stop 并点击 Revert）。还用表格列出提示词失败的常见症状、可能缺失项与修复方法，并建议复杂任务先用 /grill-me 或 /plan。

**保留理由**：给出提示词四要素表格、规则分层路径与激活模式、失败模式对照表及具体纠偏操作，其他资料未集中提供这些提示词书写规则。

---

提示词与指令

好的提示词就是清晰的技术写作。预先说明目标、约束和完成定义。这样模型就会把推理预算花在解决真正的问题上，而不是猜测你的意思。

关于超出编程智能体范围的模型层面指导，请参见[提示词设计策略](https://ai.google.dev/gemini-api/docs/prompting-strategies)和 [Vertex AI 中的提示词设计简介](https://cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/introduction-prompt-design)。

* * *

## 有效提示词的四个部分

你不需要为每条消息套用固定模板。有力的任务提示词通常回答四个问题：

| 要素 | 它告诉智能体的内容 | 示例 |
| --- | --- | --- |
| **目标** | 你想要的确切结果。 | 为 `/api/export` 端点添加限流。 |
| **范围与输入** | 哪些文件、模块或日志是相关的。 | 编辑 `src/routes/export.ts` 并复用 `src/lib/limiter.ts` 中的辅助函数。 |
| **约束** | 边界、要避免的库或风格规则。 | 不要添加新的 npm 依赖。保持响应为 JSON 格式。 |
| **验证** | 如何证明工作已完成。 | 为突发和窗口重置行为添加单元测试，然后运行 `npm test`。 |

### 模糊提示与具体规格

模糊的提示会迫使智能体猜测架构、文件路径和边界情况：

```text
Fix the search page so it works better on mobile.
```

具体的规格会缩小影响范围，并增加一项智能体可以自行运行的检查：

```text
Fix horizontal overflow on the search results table below 480px in src/styles/search.scss without changing desktop column widths, then verify at 390px viewport width with /browser.
```

试试一条在任意仓库中都能使用的自包含提示词：

```prompt
Inspect this repository's build scripts, test runner, and code style config, then draft a concise AGENTS.md with our real commands and conventions without editing any other files.
```

* * *

## 分层放置你的指令

在每条提示词中重复项目约定既浪费时间又浪费上下文。把每条指令放在正确的层级，让 Antigravity 自动加载它：

*   **工作区规则（`AGENTS.md`、`GEMINI.md` 或 `.agents/rules/*.md`）**：团队约定、测试命令、禁止的依赖和架构说明。Antigravity 会从你的工作区文件夹及其上级文件夹（直到仓库根目录）加载这些规则。参见[规则](https://antigravity.google/docs/rules)。
*   **全局规则（`~/.gemini/AGENTS.md`、`~/.gemini/GEMINI.md`、`~/.gemini/config/AGENTS.md`、`~/.gemini/config/GEMINI.md` 或 `~/.gemini/config/rules/*.md`）**：跟随你跨所有项目的个人偏好。
*   **规则激活模式**：独立的 `AGENTS.md` 和 `GEMINI.md` 文件始终保持开启。`rules/*.md` 中的模块化文件使用带 `trigger` 键的 YAML frontmatter。选择 `always_on`（每轮）、`glob`（匹配文件模式）、`model_decision`（根据其 `description` 加载）或 `manual`（在 Antigravity App 中用 `@` 提及）。
*   **可复用技能（`SKILL.md`）**：按需加载的分步流程，在任务匹配时加载，或通过 `/<skill-name>` 显式运行。参见[技能](https://antigravity.google/docs/skills)。
*   **用 [`/learn`](https://antigravity.google/docs/commands/learn) 记录会话中的修正**：在纠正智能体或解决棘手的设置问题之后，运行 `/learn`。Antigravity 会起草一份可供审阅的提案，将这条经验保存为规则或技能。
*   **本轮提示词**：当前任务的具体目标、目标文件和验收标准。

从计划开始处理复杂任务

当需求存在未定的权衡时，运行 [`/grill-me`](https://antigravity.google/docs/commands/grill-me) 逐一解决设计问题。运行 [`/plan`](https://antigravity.google/docs/plan) 在开始编辑前审阅书面计划。你也可以在一条提示词中叠加 `/plan /grill-me <task>`，先访谈再起草计划。

* * *

## 编写约束和反馈循环

四个习惯可以在智能体写出错误 diff 之前发现歧义：

*   **明确陈述负面约束。** 告诉智能体哪些内容要保持不变，例如保持数据库迁移不变或保留公共函数签名。
*   **为自定义格式展示一个具体示例。** 加入简短的 JSON schema、日志行或布局片段，而不是用文字描述格式。
*   **以可运行的检查结束提示词。** 包含 `npm test`、`pytest` 或 `/browser`，让智能体在回报前发现并修正自己的错误。
*   **尽早纠偏。** 当一轮运行开始偏离时及时停止，而不是等它完成。在 Antigravity CLI 中，按 Esc 并运行 `/rewind`。在 Antigravity App 中，点击 **Stop**，并在较早的提示词上点击 **Revert**。

### 提示词失败模式

| 症状 | 可能缺失项 | 修复方法 |
| --- | --- | --- |
| 智能体编辑了无关文件 | 缺少范围或负面约束 | 指明确切的目标文件，并列出要保持不变的内容。 |
| 智能体猜测库 API 或标志 | 缺少一手来源依据 | 指向工作区清单（`package.json`、`pyproject.toml`）或通过 MCP 获取的文档。 |
| 智能体报告完成但实际有问题 | 缺少验证步骤 | 以可运行的测试命令或 `/browser` 检查结束提示词。 |
| 你重复同样的纠正 | 长期约定困在聊天中 | 把它移到 `AGENTS.md` 中，或运行 [`/learn`](https://antigravity.google/docs/commands/learn) 保存它。 |

* * *

## 后续步骤

[

Learn 中的下一篇

上下文窗口与 token

了解提示词大小、文件提及和长会话如何影响准确性与速度。

](https://antigravity.google/docs/learn/context-and-tokens/)[

Antigravity

规则

在 AGENTS.md 和规则文件中存储持久的工作区和全局指令。

](https://antigravity.google/docs/rules/)[

构建指南

构建可玩的 3D 浏览器世界

了解一条范围明确的提示词如何协调四个并行智能体。

](https://antigravity.google/docs/learn/build-3d-browser-world/)
