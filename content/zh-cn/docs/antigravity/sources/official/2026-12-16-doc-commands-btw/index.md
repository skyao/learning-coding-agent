---
title: "旁问命令（/btw）"
linkTitle: "旁问命令"
date: 2026-12-16
originalTitle: "Side question command (/btw)"
sourceUrl: "https://antigravity.google/docs/commands/btw/"
altUrls: ["https://antigravity.google/docs/commands/btw.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [上下文工程, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：文档介绍 /btw 命令：在 agent 继续执行主任务时提出快速问题，旁问可读取文件、搜索工作区并运行只读命令，但其问题和回答不会写入主对话。实现上 Antigravity 会创建以当前对话历史副本开头的新对话，并在指令上要求模型保持只读（除非用户明确要求，否则不改文件、不启动子 agent 或后台任务），同时沿用主对话的模型、权限、终端沙箱、MCP 服务器和管理员策略。Antigravity App（v2.32.0+）在侧边面板以 Side Question 标签页展示旁问，支持追问、审批工具调用、继续为新对话或删除；Antigravity CLI（v1.5.0+）在提示框上方显示 /btw 卡片，一次一个问题且不支持追问，需要审批的工具调用会被自动拒绝，并且不适用于 -p/--print 无头模式或远程 agent 会话。文档还列出 App 与 CLI 在答案位置、工具调用展示、后续问题与保留方式上的对照表，以及 CLI 卡片导航快捷键和 /copy btw 复制答案的用法。

**保留理由**：给出 /btw 旁问的行为规则（只读指令非独立沙箱、CLI 自动拒绝需审批调用、无头与远程会话限制）及 App 与 CLI 的逐项差异表。

---

旁问命令（/btw）

适用平台：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

使用 `/btw` 在 agent 继续工作时提出一个快速问题。旁问（side question）可以读取文件并搜索你的工作区来核实答案，它所做的任何事都不会加入你的主对话。

## Antigravity App

在 Antigravity App 中，/btw 会打开一个 **Side Question** 标签页，在搜索代码、读取两个文件并在主任务继续运行的同时给出回答。加速的部分会显示速度徽章（speed badge）。

## Antigravity CLI

在 Antigravity CLI 中，/btw 卡片会在主任务继续运行的同时实时显示每次工具调用，随后显示 `Called 4 tools` 摘要和回答。加速的部分会显示速度徽章。

## 概述

在长任务执行期间，你经常需要快速确认一个事实：某个函数定义在哪里、某项设置使用什么值，或者 agent 之前做了什么决定。在主对话中提问会打断 agent，并增加后续每一轮都要承担成本的轮次。旁问可以同时避免这两点：

*   **了解你的对话**：它从对话到目前为止说过的和做过的所有内容开始。
*   **检查你的代码**：它可以读取文件、搜索你的工作区并运行只读命令，而不是凭记忆回答。
*   **与 agent 并行运行**：你可以在 agent 正在回复、运行测试或使用长时间运行的工具时提问。
*   **保持你的历史干净**：问题、它的工具调用和答案都不会进入主对话。

## 旁问的工作方式

当你发送 `/btw` 时，Antigravity 会执行以下操作：

1.  **分叉对话**：Antigravity 创建一个新对话，以你的对话历史副本作为开头。主 agent 继续运行，分叉中的任何内容都不会写回主对话。
2.  **要求模型保持只读**：模型会被告知它正在回答一个旁问。它可以读取文件、搜索代码并读取外部上下文，但不会编辑文件、更改你的工作区或外部状态、启动子 agent 或工作流，或安排后台任务，除非你明确要求它这样做。
3.  **保留你的设置**：分叉使用与主对话相同的模型、[权限设置](https://antigravity.google/docs/permissions)、[终端沙箱](https://antigravity.google/docs/sandbox)、MCP 服务器和管理员策略。只读是在这些控制之上对模型的指令，而不是单独的沙箱，因此如果你要求旁问做出更改，例如 `/btw fix that typo`，它可以在你的权限范围内这样做。
4.  **运行一个 agent 轮次**：模型调用工具，直到完成回答或你将其停止。与普通轮次一样，它没有时间限制。

旁问因界面而异：

| 行为 | Antigravity App | Antigravity CLI |
| --- | --- | --- |
| 答案出现位置 | 侧边面板中的 **Side Question** 标签页。 | 提示词框上方的 `/btw` 卡片。 |
| 工具调用 | 像在对话中一样，在标签页中显示为步骤。 | 在卡片上实时显示为多行，然后合并为一行摘要。 |
| 需要批准的工具调用 | 批准请求显示在标签页中。 | 自动拒绝，因为卡片无法显示批准提示。 |
| 后续问题 | 在标签页中继续发送消息。 | 不支持。每个 `/btw` 都启动新的分叉。 |
| 保留或丢弃 | 将旁问提升为对话，或删除它。 | 关闭卡片。答案在本次会话的卡片历史中保留。 |

## 提出旁问

### Antigravity App

在 Antigravity App（`v2.32.0+`）中，每个旁问都会作为 [侧边面板](https://antigravity.google/docs/side-panel)中的 **Side Question** 标签页打开。

1.  在已经至少发送过一条消息的对话中，输入 `/btw`，后接你的问题，然后按 Enter：
    
    ```text
    /btw Where's the retry logic for API calls, and what's the max retry count?
    ```
    
    一个 **Side Question** 标签页会打开，标题根据你的问题简短生成。它的第一条消息显示 **Started from** 或 **Started during**，以及在主对话中旁问所分支自的那条消息。工具调用（例如搜索和读取文件）显示为步骤。旁问完成后，这些步骤会折叠为可展开的 **Worked for** 摘要。
    
2.  可选：如果要追问，请在标签页底部的输入框中输入。追问会延续旁问，而不是主对话。
    

你也可以通过以下方式开始旁问：

*   **新标签页**：在侧边面板中点击 **New Tab**（**+**），然后点击 **Side Question**。主对话有一条消息后此选项才可用。
*   **选中的文本**：在对话中选择文本，然后点击 **Ask /btw** 将其引用到新的旁问中。

要停止正在运行的旁问，请点击标签页标题栏中的 **Stop Side Question**。如果工具调用需要你的批准，请求会显示在标签页中，与在对话中相同。

注意

在远程对话以及早于 `v2.32.0` 的 Antigravity App 版本中，旁问无法调用工具。答案会在输入框上方浮动的 **Side Question** 面板中打开，而不是标签页。

### Antigravity CLI

在 Antigravity CLI（`v1.5.0+`）中，在提示词框中输入 `/btw`，后接你的问题。如果你还没有开始对话，CLI 会创建一个：

```text
/btw Which port and timeouts does server.go configure? Read the file to check.
```

一个 `/btw` 卡片会在提示词框上方打开，同时主对话继续进行。卡片会实时显示每次工具调用（`✓` 表示完成，`⋯` 表示运行中，`✗` 表示失败）。答案准备好后，工具调用会折叠为一行摘要，例如 `Called 4 tools (3 read_file, 1 run_command)`。

请记住以下几点：

*   **每张卡片一个问题**：每个 `/btw` 都会启动主对话的新分叉，并且看不到之前的旁问。
*   **一次只能一个**：如果你在第一个旁问完成前又提出另一个旁问，CLI 会要求你等待，或按 Esc 取消正在运行的旁问。
*   **没有批准提示**：需要你批准的工具调用（例如尚未被允许的 shell 命令）会被拒绝。如果旁问最终还是进入了等待批准的状态，它会停止并告诉你改为在主对话中提问。
*   **仅限交互式会话**：`/btw` 在无头模式（`-p` 或 `--print`）或[远程 agent](https://antigravity.google/docs/remote-agents)会话中不可用。

提示

旁问通常使用只读 shell 命令（例如 `grep` 或 `find`）进行搜索。如果你的设置中这些命令需要批准，卡片会拒绝它们，旁问便无法完成搜索。要让旁问能够运行这些命令，请将 `command(grep)` 和 `command(find)` 之类的允许规则添加到你的[权限设置](https://antigravity.google/docs/permissions)。

## 管理旁问

在 Antigravity App 中，旁问会随对话一起保存，直到你删除它们。在 Antigravity CLI 中，`/btw` 答案会在当前会话期间保留。

### Antigravity App

#### 重新打开或重命名旁问

关闭 **Side Question** 标签页不会删除该旁问。要重新打开它，请执行以下任一操作：

*   在[**总览（Overview）**面板](https://antigravity.google/docs/side-panel#the-overview-panel)中，点击 **Side Questions** 分区里的旁问。
*   在侧边面板中点击 **New Tab**（**+**）并搜索该旁问。匹配项会显示在 **Side Questions** 下。

要重命名旁问，请双击标签页标题栏中的名称，输入新名称，然后按 Enter。

#### 提升或删除旁问

要将旁问转为完整对话，请等待它完成，然后点击标签页标题栏中的 **Continue as a New Conversation**。如果系统询问在哪里创建对话（例如当前文件夹或新的工作树（worktree）），请选择一个位置。Antigravity 会打开新对话并关闭旁问标签页。你无法提升仍在运行的旁问，也无法提升在子 agent 的对话中提出的旁问。

要永久删除旁问，请点击标签页标题栏中的 **Delete Side Question**，然后点击 **Delete** 确认。此操作无法撤销。

### Antigravity CLI

#### 重新打开之前的 `/btw` 答案

要重新打开最近一次 `/btw` 卡片而不提出新问题，请运行不带参数的 `/btw`：

```text
/btw
```

注意

如果你在当前会话中尚未提出任何 `/btw` 问题，运行不带参数的 `/btw` 会显示 `Usage: /btw <question>`。

#### 卡片导航控制

当 CLI 中显示 `/btw` 卡片时，可使用以下键盘快捷键：

| 按键 | 操作 |
| --- | --- |
| Tab | 展开被截断的答案，或折叠已展开的卡片。 |
| ↑ / ↓ | 当答案超出视口高度时，在已展开的卡片内向上或向下滚动一行。否则，这些按键保持其通常的提示历史行为。 |
| PgUp / PgDn | 在已展开的卡片内向上或向下滚动一页。 |
| ← / → | 在当前会话中循环切换上一条和下一条 `/btw` 响应。 |
| Esc | 关闭 `/btw` 卡片，或取消仍在运行的旁问。 |
| Enter | 当提示词框为空时，关闭 `/btw` 卡片或取消正在运行的旁问。如果你已输入提示词，Enter 会像往常一样提交它。 |

#### 将 `/btw` 响应复制到剪贴板

要复制最新的 `/btw` 答案而不是主 agent 的上一条响应，请运行：

```text
/copy btw
```

CLI 会复制屏幕上答案的完整 Markdown，或你已关闭卡片时最近一次答案的完整 Markdown，即使卡片已折叠或已滚动也是如此。

## 后续步骤

*   **[分叉对话](https://antigravity.google/docs/fork)**：将对话分支为当前文件夹、新的 Git worktree 或 CLI 中的完整并行会话。
*   **[上下文命令（`/context`）](https://antigravity.google/docs/cli/commands/context)**：可视化查看你的主对话如何占用模型的上下文窗口。
*   **[侧边面板与总览面板](https://antigravity.google/docs/side-panel)**：在 Antigravity App 中于对话旁打开旁问和其他标签页。
*   **[权限](https://antigravity.google/docs/permissions)**：控制 agent 以及任何旁问无需询问即可进行哪些工具调用。
*   **[斜杠命令概览](https://antigravity.google/docs/slash-commands)**：浏览 Google Antigravity 中所有跨界面的斜杠命令。
*   **[CLI 参考](https://antigravity.google/docs/cli/reference)**：查看所有可用的 CLI 斜杠命令和键盘快捷键。
