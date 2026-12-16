---
title: "/learn 命令"
linkTitle: "/learn 命令"
date: 2026-12-16
originalTitle: "Learn command (/learn)"
sourceUrl: "https://antigravity.google/docs/commands/learn/"
altUrls: ["https://antigravity.google/docs/commands/learn.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [上下文工程, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：/learn 命令在 App、CLI、VS Code、Visual Studio、Eclipse 的 IDE 扩展和 Antigravity IDE 中可用，用于把本次会话中的纠正、约束或多步操作总结为 rule 或 skill 并持久化。执行时 agent 会从近期消息中识别教训、判断属于 rule 还是 skill、优先更新已有文件而非新建，并先生成 learning_proposal.md 提案 artifact 供审查，只有明确批准后才写入。不带参数时反思最近会话，附带指令时直接捕获指定内容；若没有可复用内容则不提出改动。页面给出工作区与全局作用域下 rule 和 skill 的保存路径表，并提醒 rules/ 目录内的文件需要带有效 trigger 的 YAML frontmatter。

**保留理由**：说明 /learn 的提案审批流程、分类准则以及规则和技能在工作区与全局的具体保存路径和 frontmatter 要求。

---

学习命令（/learn）

适用于：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

捕获智能体在本次会话中学到的内容，例如你做出的纠正、它反复遗漏的约束，或最终成功的一套多步设置，并将其持久化为[规则](https://antigravity.google/docs/rules)或[技能](https://antigravity.google/docs/skills)，以便未来的会话自动受益。

## 概览

智能体不会记住对话。如果你花二十分钟教会智能体你的仓库测试必须使用某个特定标志运行，那么对话结束后这些知识就会消失，除非把它写为自定义项（customization）。

`/learn` 命令让智能体反思最近的交互并提出持久性变更：

*   **找到经验教训**：智能体分析你最近的消息中的明确纠正（「不对」「而是」「那样失败了」），将失败的尝试与最终修复进行对比，并提炼出关键变更及其根本原因。
*   **对其进行分类**：智能体判断该经验教训是**规则**（护栏、约束或格式不变量）还是**技能**（可复用的多步流程、标志组合或速查表）。
*   **优先更新而非新建文件**：如果已有规则或技能被使用过但失败、过时或遗漏了边界情况，智能体会更新它而不是创建重复项。
*   **写入前先提议**：智能体绝不会立即编辑配置文件。它会先起草一个提案产物（proposal artifact）供你审查。

如果本次会话没有揭示任何可复用的内容，智能体会说明这一点并退出，不提出变更。

## 运行 `/learn`

你可以带或不带聚焦点运行 `/learn`。

### 反思最近的会话

在纠正智能体或处理完一个棘手的设置后，输入不带参数的命令：

```text
/learn
```

智能体审查最近的对话，识别出应保留的内容，并提出规则或技能。

### 教授特定的经验教训

要准确告诉智能体应捕获什么，请添加一条指令：

```prompt
/learn always run vitest with --pool=forks in this repo
```

```prompt
/learn save the database transaction retry pattern we just used as a project rule
```

智能体仍会对该经验教训进行分类并确定作用域，但会跳过发现步骤。

## 审查并批准提案

`/learn` 遵循强制性的提案工作流：

1.  **模式检查**：智能体检查你现有的规则和技能，或内置的自定义项指南，使新文件匹配你项目已在使用的准确 frontmatter 和目录约定。
2.  **提案产物**：智能体创建 `learning_proposal.md` 产物，说明其分类（规则或技能）、理由，以及它打算进行的具体文本新增或 diff。
3.  **你的审查**：该产物会请求反馈。添加行内评论以调整范围、措辞或位置。
4.  **应用**：只有在你明确批准后，智能体才会创建或更新文件。

## `/learn` 保存知识的位置

`/learn` 写入的位置与 Antigravity 发现自定义项的位置相同。智能体根据该经验教训是特定于本项目还是适用于所有地方来选择作用域（工作区或全局），并在提案中确认位置。

| 类型 | 工作区作用域 | 全局作用域 |
| --- | --- | --- |
| **规则** | 工作区文件夹或 `.agents/` 中的 `AGENTS.md` 或 `GEMINI.md`，或 `.agents/rules/<name>.md` | `~/.gemini/AGENTS.md`、`~/.gemini/GEMINI.md`、`~/.gemini/config/AGENTS.md`、`~/.gemini/config/GEMINI.md`，或 `~/.gemini/config/rules/<name>.md` |
| **技能** | `.agents/skills/<name>/SKILL.md` | `~/.gemini/config/skills/<name>/SKILL.md` |

注意

`rules/` 目录内的文件需要带有效 `trigger` 的 YAML frontmatter。`AGENTS.md` 和 `GEMINI.md` 文件不使用 frontmatter，且始终处于活动状态。完整的发现规则和优先级，请参阅[规则指南](https://antigravity.google/docs/rules)。

### 规则还是技能？

智能体使用与你手写自定义项时相同的指引：

*   **规则**：「始终使用 `zod` 进行校验」「绝不跨包导入 `internal/`」「提交信息必须遵循 Conventional Commits」。规则是简短的约束，智能体应持续牢记，或在触发器匹配时牢记。
*   **技能**：「如何运行数据库迁移」「如何重新生成 protobuf 绑定并修复其出错的三个位置」。技能是智能体按需加载的流程，可作为 `/<skill-name>` 斜杠命令运行。

## 后续步骤

探索相关文档：

*   [提示与指令](https://antigravity.google/docs/learn/prompting)：在 Learn 指南中了解轮次提示、规则和技能如何协同工作。
*   [规则](https://antigravity.google/docs/rules)：了解规则如何被发现、限定作用域和激活。
*   [智能体技能](https://antigravity.google/docs/skills)：了解 `SKILL.md` 格式以及技能如何变为斜杠命令。
*   [插件](https://antigravity.google/docs/plugins)：打包规则和技能，以便跨项目和团队共享。
*   [斜杠命令概览](https://antigravity.google/docs/slash-commands)：浏览所有可用的斜杠命令。
