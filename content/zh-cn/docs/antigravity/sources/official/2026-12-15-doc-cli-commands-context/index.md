---
title: "CLI /context 命令：查看上下文窗口用量"
linkTitle: "/context 命令"
date: 2026-12-15
originalTitle: "Context command (/context)"
sourceUrl: "https://antigravity.google/docs/cli/commands/context/"
altUrls: ["https://antigravity.google/docs/cli/commands/context.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：`/context` 命令打开 Context Usage 面板，以按比例网格和分类明细显示当前模型上下文窗口的 token 消耗与剩余容量。明细以 `◉` 和 `□` 等标记区分用户消息、agent 回复、工具调用、系统提示词、系统工具与开销、规则、Skills、子 agent、Workflows、插件、MCP 工具和系统消息，并列出检查点与工作区跟踪文件及其 token 数。面板把已被压缩的旧轮次摘要计入 checkpoint buffer，单独于网格之外统计，避免历史摘要推高当前活跃用量百分比；在 `/config` 的 Usage Indicators 中启用 Context window 后，提示符分隔线会显示如 `ctx 42%` 的实时百分比。文档还给出用 `/compact`、`/btw`、`/clear`、`/fork` 以及禁用未使用 MCP 服务器来控制上下文增长的做法。

**保留理由**：给出上下文 token 的分类口径、检查点缓冲的单独计量方式与压缩管理命令，是分析 Antigravity 上下文工程和自动压缩机制的直接依据。

---

Context 命令（/context）

适用于：Antigravity CLI

检查当前活跃对话的 token 消耗和上下文窗口用量。

## 概览

`/context` 命令在 Antigravity CLI 中打开交互式 **Context Usage** 面板。它显示模型总上下文窗口的按比例可视化网格，旁边是逐类别的 token 明细、压缩检查点（compaction checkpoints）和被跟踪的工作区文件。

## 打开上下文用量面板

要检查你当前的上下文窗口用量，运行以下命令：

```text
/context
```

提示

要在不打开 `/context` 的情况下，把实时上下文窗口用量以四舍五入的百分比（与模型的自动压缩上限对齐，例如 `ctx 42%`）显示在底部提示符分隔线上，请在 `/config` 的 **Usage Indicators** 下启用 **Context window**。参见[内置用量指示器](https://antigravity.google/docs/cli/statusline#built-in-usage-indicators)。

## 理解上下文明细

在宽终端中，**Context Usage** 面板在左侧渲染按比例的单元格网格，在右侧显示 token 摘要。在较窄终端中，摘要会堆叠在网格上方，使每个指标都清晰可读。

### 可视化网格指示器

网格中的每个单元格代表当前模型上下文窗口限制的一个比例份额：

*   **`◉`（已填充单元格）**：表示当前正在使用的 token，按类别着色（系统说明、用户消息、智能体回复、工具调用和已加载的自定义项）。
*   **`□`（空闲单元格）**：表示模型上下文窗口中剩余的可用容量。

### Token 用量类别

摘要面板把你的 token 消耗拆成以下行。**User messages**、**Agent responses** 和 **Tool calls** 行始终显示；其余行只在对应类别消耗 token 时出现。每行前缀一个标记：对话行用 `◉`，系统提示词、系统工具、系统开销和自定义项行用 `⛁`，空闲空间用 `□`，检查点缓冲用 `⊠`。

*   **User messages**：来自你的提示词和内联附件的 token。
*   **Agent responses**：模型回复和推理步骤生成的 token。
*   **Tool calls**：工具参数和命令输出消耗的 token。
*   **System prompt**、**System tools** 和 **System overhead**：内置系统说明、内置工具定义和其他系统级开销使用的 token。
*   **Rules**、**Skills**、**Subagents**、**Workflows** 和 **Plugins**：各类已加载自定义项使用的 token。
*   **MCP tools**：已连接 MCP 服务器的工具模式使用的 token。
*   **System messages**：对话中系统生成消息的 token。
*   **Free space**：达到模型上下文限制前的剩余 token 容量。
*   **Checkpoint buffer**：检查点摘要占用的 token，它们替代已经被压缩的较早轮次。面板在网格之外单独跟踪这些 token，因此摘要过的历史不会推高活跃用量百分比。

### 检查点和被跟踪文件

在摘要网格下方，`/context` 面板列出活跃会话状态：

*   **Checkpoints**：显示活跃的上下文内检查点，以及已经被摘要的历史检查点数量。使用 `/rewind` 回滚到较早的检查点。
*   **Tracked file sections**：列出已加载的 **Knowledge files**、**Artifact files** 和 **Skill files** 及各自的 token 数，之后是自动检测到的 **System files**（例如 `~/.gemini/GEMINI.md` 或 `.agents/rules/`），它们只按路径列出。每个小节标题显示相关提示（`/rules`、`/artifact`、`/skill`）；对应的可运行命令是 `/rules`、`/artifact` 和 `/skills`。

### 导航控件

在 **Context Usage** 面板内使用以下键盘快捷键：

| 按键 | 操作 |
| --- | --- |
| ↑ / ↓（或 k / j） | 向上或向下滚动一行。 |
| PgUp / PgDn | 向上或向下滚动一页。 |
| Ctrl + U / Ctrl + D | 向上或向下滚动半页。 |
| g / Shift + G | 跳到面板顶部或底部。 |
| Esc | 关闭面板并返回提示词。 |

## 管理上下文增长

随着对话增长，Antigravity 会自动把较早轮次压缩为检查点摘要，让你的会话可以继续而不触及模型的 token 限制。面板的 **Checkpoints** 小节显示这已经发生过多少次。

为了在长会话中保持上下文窗口精简且响应迅速，可以考虑这些做法：

*   **用 `/compact` 按需压缩**：完成研究或里程碑后立即运行 [`/compact`](https://antigravity.google/docs/commands/compact)（或 `/compact <message>`），按你的节奏把较早轮次总结为检查点。
*   **用 `/btw` 问旁支问题**：使用 [`/btw`](https://antigravity.google/docs/commands/btw) 提出快速的旁支问题，使问题和回答不加入主对话历史。
*   **在不相关的任务之间重置**：切换到不需要先前对话上下文的新任务时，运行 `/clear`（别名 `/new`）。
*   **分支对话**：运行 `/fork`（别名 `/branch`）或 `/rewind`，从较早的检查点探索另一种做法。
*   **禁用未使用的 MCP 服务器**：如果 `MCP tools` 占用了上下文窗口的很大份额，打开 `/mcp` 禁用当前项目不需要的服务器。

## 下一步

探索用于管理对话历史和工作区状态的相关命令：

*   **[上下文窗口与 token](https://antigravity.google/docs/learn/context-and-tokens)**：了解各界面中的 token 预算、活跃工作集和上下文卫生。
*   **[压缩命令（`/compact`）](https://antigravity.google/docs/commands/compact)**：把较早轮次总结为检查点，以释放上下文窗口空间。
*   **[旁支问题命令（`/btw`）](https://antigravity.google/docs/commands/btw)**：提出后台问题而不向活跃轨迹添加 token。
*   **[恢复命令（`/resume`）](https://antigravity.google/docs/cli/commands/resume)**：在已保存的对话线程之间切换。
*   **[CLI 参考](https://antigravity.google/docs/cli/reference)**：查看所有可用的斜杠命令和键盘快捷键。
