---
title: "上下文窗口与 token"
linkTitle: "上下文窗口与 token"
date: 2026-12-16
originalTitle: "Context windows and tokens"
sourceUrl: "https://antigravity.google/docs/learn/context-and-tokens/"
altUrls: ["https://antigravity.google/docs/learn/context-and-tokens.md"]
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

**内容摘要**：该文档解释 token 与上下文窗口的基本规则：英文中 1 个 token 约为 4 个字符或四分之三个单词，100 行 TypeScript 文件通常占用 400 到 800 个 token，而系统指令、内置工具、MCP 工具 schema、规则、对话历史和推理 token 共用同一个窗口。Antigravity 默认对已连接的 MCP 工具延迟加载，常驻规则共享 20,000-token 预算，超出时自动把最大文件降级为按需指针。文档用表格梳理主动工作集、按需检索代码库和持久规则的分层管理方式，并分 App 与 CLI 列出压缩和上下文管理工具，例如 App 的 `/compact`（`v2.21.0+`）、`/btw`（`v2.32.0+`），CLI 的 `/context`、`/compact`（`v1.2.15+`）、`/btw`（`v1.5.0+`）、`/rewind`、`/fork` 和 `/clear`。

**保留理由**：把抽象上下文概念落到 Antigravity 的具体预算与命令：MCP 延迟加载、规则的 20,000-token 预算、App 与 CLI 各上下文命令的版本要求，以及症状到命令的对照表。

---

上下文窗口与 token

每个语言模型都以称为 **token** 的块来读写文本。每个模型都有它一次能容纳的最大**上下文窗口（context window）**。即使窗口很大，干净的上下文也能让回复更快、更准确，并减少配额消耗。

* * *

## 什么是 token？

模型在处理文本和代码之前，会把它们拆分为子词（subword）单元：

*   在英文散文中，1 个 token 约为 4 个字符或四分之三个单词。
*   在源代码中，缩进、括号和标点通常算作单独的 token。一个 100 行的 TypeScript 文件通常使用 400 到 800 个 token。
*   每一轮都会在系统指令、内置工具、MCP 工具 schema 和活动规则之间共享同一个上下文窗口。对话历史、文件内容、命令输出和模型推理 token 都共享这个窗口。

Antigravity 会自动降低后台开销。已连接的 [MCP](https://antigravity.google/docs/mcp) 工具默认**延迟加载（lazy-loaded）**，因此完整参数 schema 会留在磁盘上直到需要时才加载。始终启用的[规则（rules）](https://antigravity.google/docs/rules)共享 **20,000 token 的预算**，如果超出，会自动把最大的文件降级为按需指针。

关于 Gemini 模型上确切的 token 计数行为，请参阅[理解并计算 token](https://ai.google.dev/gemini-api/docs/tokens)。

* * *

## 为什么把上下文塞满会适得其反

把几十个不相关的文件塞进单个提示词很少能提高质量：

*   **注意力被稀释**：不相关的日志、旧的堆栈跟踪和无关文件会与对本次编辑重要的行争夺注意力。
*   **延迟和配额消耗更高**：更大的提示词在每一轮都需要更长的处理时间，并消耗更多模型配额。
*   **过时的假设**：长线程会积累过时的文件快照和被放弃的想法，可能混淆后续轮次。

* * *

## 主动工作集与按需搜索

把上下文当作内存（RAM），而不是硬盘。保持较小的主动工作集，让 agent 只在需要时获取参考代码。

| 上下文层 | 应放在这里的内容 | 如何管理 |
| --- | --- | --- |
| **主动工作集（Active working set）** | 当前任务的目标文件、失败的测试输出和规格说明。 | 使用 [@ 提及（@-mentions）](https://antigravity.google/docs/at-mentions)引用文件，或只粘贴失败的错误行。 |
| **参考代码库（Reference codebase）** | 相邻的包、工具函数和文档。 | 让 agent 按需搜索和读取文件，而不是粘贴整个文件夹。 |
| **持久规则（Durable rules）** | 仓库约定和可重复的工作流。 | 存储在[规则](https://antigravity.google/docs/rules)和[技能](https://antigravity.google/docs/skills)中，而不是写在冗长的聊天开场白里。 |

[@ 提及](https://antigravity.google/docs/at-mentions)传递的是文件或文件夹的**路径**，而不是其原始内容，因此 agent 只读取它需要的内容。在 Antigravity App 中，使用**引用（Quote）**发送精确选中的行（macOS 为 Cmd + L；Windows 和 Linux 为 Ctrl + L）。

* * *

## 在 Antigravity 中保持长会话清晰

当线程接近上下文限制时，Antigravity 会自动压缩较早的轮次。你也可以在两个界面上直接管理上下文：

### Antigravity App

*   **提及与引用**：输入 `@` 引用文件、文件夹、规则或过往对话。在回复、差异或产物中选择文本，然后点击**引用（Quote）**（Cmd + L 或 Ctrl + L）。
*   **按需压缩**：运行 [`/compact`](https://antigravity.google/docs/commands/compact)（`v2.21.0+`）为较早轮次建立检查点。传入 `/compact <focus>` 可在同一轮中总结并继续。
*   **提出旁问**：运行 [`/btw`](https://antigravity.google/docs/commands/btw)（带工具支持需 `v2.32.0+`）打开只读的 **Side Question** 标签页。它的查询不会进入你的主线程。
*   **回退或分叉**：点击较早提示词上的 **Revert** 放弃死胡同。点击 **Fork** 在新线程中测试另一种方法。

### Antigravity CLI

*   **检查 token 用量**：运行 [`/context`](https://antigravity.google/docs/cli/commands/context)打开可视化的 **Context Usage** 网格。查看 token 在消息、工具调用、规则、技能、MCP 工具和检查点之间如何分布。
*   **提及路径**：输入 `@` 以模糊搜索工作区文件和目录，而无需粘贴其内容。
*   **按需压缩**：运行 [`/compact`](https://antigravity.google/docs/commands/compact)（`v1.2.15+`）或 `/compact <focus>` 以缩小上下文并查看 token 节省摘要。
*   **提出旁问**：运行 [`/btw`](https://antigravity.google/docs/commands/btw)（`v1.5.0+`）在提示词框上方进行只读查询，且永远不会进入主历史。
*   **回退、分叉或清空**：运行 `/rewind`（`/undo`）回滚错误的轮次。在无关任务之间，运行 `/fork` 分支实验，或运行 `/clear`（`/new`）。

### 选择正确的上下文工具

| 症状或目标 | Antigravity 工具 | 上下文会发生什么 |
| --- | --- | --- |
| 探索后或达成里程碑后的长线程 | [`/compact <focus>`](https://antigravity.google/docs/commands/compact) | 将较早轮次总结为检查点，并按你的重点继续。 |
| agent 工作时提出快速的题外问题 | [`/btw <question>`](https://antigravity.google/docs/commands/btw) | 在只读分叉中回答，不加入主历史。 |
| 意外的高 token 用量（CLI） | [`/context`](https://antigravity.google/docs/cli/commands/context) | 细分消息、工具、规则和 MCP 服务器之间的 token 占比。 |
| 走进死胡同的调试方向 | `/rewind`（CLI）或 **Revert**（App） | 丢弃失败的轮次，让过时的假设不再残留。 |
| 切换到无关任务 | `/clear`（CLI）或 **New Conversation**（App） | 以空历史开始一个干净的线程。 |
| 跨多个文件的多模块任务 | 子 agent 或 [`/swarm`](https://antigravity.google/docs/swarm) | 为每个工作者提供仅聚焦于自己文件的全新上下文。 |

在完成代码库探索后立即运行压缩并继续：

```prompt
/compact Keep the key architecture decisions, target file paths, and failing test names, and now implement the next step.
```

精简嘈杂的日志和未使用的 MCP 服务器

运行有针对性的测试（单个测试文件或 `--bail`），以免通过的日志淹没你的上下文。在 **Customizations** > **Installed**（App）或 `/mcp`（CLI）中禁用未使用的 MCP 服务器。仅对几乎每一轮都会调用的工具保留 `"eager": true`。

* * *

## 后续步骤

*   **学习中心的下一步（Next in Learn）** · [AI agent 如何工作](https://antigravity.google/docs/learn/how-agents-work/)：了解 agent 循环、工具调用、MCP 和多 agent 协调。
*   **命令（Command）** · [Compact 命令（/compact）](https://antigravity.google/docs/commands/compact/)：总结对话历史，在长会话期间回收上下文空间。
*   **Antigravity** · [提及与引用（Mentions and quoting）](https://antigravity.google/docs/at-mentions/)：在你的提示词中直接引用特定文件、文件夹和引用的段落。
