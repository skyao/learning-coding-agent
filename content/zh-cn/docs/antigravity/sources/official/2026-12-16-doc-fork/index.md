---
title: "对话分叉"
linkTitle: "对话分叉"
date: 2026-12-16
originalTitle: "Fork conversations"
sourceUrl: "https://antigravity.google/docs/fork/"
altUrls: ["https://antigravity.google/docs/fork.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [上下文工程, 协作流程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：文档说明如何把现有对话分叉为独立对话，以测试替代方案、并排比较两种实现或回退到较早回合；App 的分叉和 CLI 的 /fork（别名 /branch）仅支持本地会话，暂不支持远程会话。Antigravity App 2.36.0 及以上可从任意已完成回合、对话头部菜单或左侧会话列表分叉，可选 Fork in Current Folder 或 Fork in New Git Worktree（从当前提交创建 worktree 并复制已暂存、未暂存和未跟踪改动，要求单文件夹仓库且至少有一次提交），并通过 Forked from 横幅并排比较或跳回父对话。CLI 的 /fork 从最新一步复制对话历史、模型选择、活动自定义 agent 和工作区目录到新会话 ID，也可 /fork <project_id> 迁到另一已配置项目，或通过 /resume 在分叉间切换（/fork 不改本地 Git 工作树，回退需用 /rewind）。文档还给出分叉继承内容的对照表（历史、设置、工作区文件、artifacts 最多复制 256 MiB / 2,000 文件，以及子 agent 和后台任务留在原会话），并列出与 fork、/btw、/compact 和 rewind 的选择对照表。

**保留理由**：详细列出 App 与 CLI 分叉的入口、Git worktree 与项目迁移规则、继承内容对照表（含 artifacts 复制上限）以及分叉相关命令的适用场景对比。

---

对话分叉

适用于：Antigravity App、Antigravity CLI

将现有对话分叉为一个新的独立对话，以便你可以测试另一种方案、并排比较两种实现，或回退到较早的轮次，而无需修改原始对话线程。

远程智能体

App 中的对话分叉和 CLI 中的 `/fork`（别名 `/branch`）仅在本地会话中可用，远程对话尚不支持。[了解更多](https://antigravity.google/docs/remote-agents#current-limitations)。

## Antigravity App

在 Antigravity App 中，在已完成的轮次上打开 Fork Conversation 菜单，选择 Fork in New Git Worktree 以在隔离的工作副本中分叉，发送后续提示词，然后点击 Forked from 横幅以并排比较两个对话线程。

对话分叉在 Antigravity App 2.36.0 及更高版本中可用。

## Antigravity CLI

在 Antigravity CLI 中，运行 /fork 可将活动会话分叉为新对话，尝试另一种更改，然后使用原始对话 ID 运行 /resume 切回。

## 概览

分叉让你把一个对话拆分为共享相同起始上下文的并行分支：

*   **从最新回复或较早轮次分叉**：在 Antigravity App 中，可从任意已完成的智能体轮次、对话头部菜单或左侧边栏中的任意对话进行分叉。在 Antigravity CLI 中，在提示符处运行 `/fork`（或 `/branch`）以从当前点分叉。
*   **在 Git worktree 中隔离代码更改**：当你在 Antigravity App 中的项目文件夹是 Git 仓库时，可以在当前文件夹中分叉，或创建新的 Git worktree（工作树），使两个分支独立编辑文件。
*   **比较或切换对话线程**：在 Antigravity App 中，点击分叉对话顶部的 **Forked from** 横幅以并排检查原始对话和分叉对话，或点击父对话标题以打开原始对话。在 Antigravity CLI 中，使用 [`/resume`](https://antigravity.google/docs/cli/commands/resume) 在对话线程之间切换。
*   **将旁支问题转为完整对话**：在 Antigravity App 中，当一次快速查询发展为实际操作时，可将任意已完成的 [`/btw` 旁支问题](https://antigravity.google/docs/commands/btw)继续为顶层对话。

## 分叉对话

### Antigravity App

你可以从任意已完成智能体轮次的操作工具栏、对话头部或左侧边栏的对话列表分叉对话。

1.  从以下三个位置之一打开分叉菜单：
    *   **任意已完成的轮次**：在你想作为分叉起点的智能体回复底部，点击 **Fork Conversation**（**Copy** 和反馈按钮旁的 branch 图标）。从较早轮次分叉只保留截至该轮次的对话历史。
    *   **对话头部**：在对话右上角，点击 **More actions**（**⋮**）并指向 **Fork**。这会从最新一步分叉，包括轮次正在运行时（新分支中会取消所有进行中的步骤）。
    *   **左侧边栏**：将鼠标悬停在侧边栏中的对话上，点击 **More options**（**⋮**）或右键单击该行，然后指向 **Fork**，以从该对话的最新一步分叉。
2.  选择分叉对话的工作位置：
    *   **Fork in Current Folder**：继续在同一项目文件夹中工作，不复制或回退文件。
    *   **Fork in New Git Worktree**：适用于 Git 仓库。从当前提交在同一项目中创建新的 Git worktree，并将你未提交（已暂存、未暂存和未跟踪）的更改复制到其中，而不修改原文件夹。
3.  在新对话中发送下一条提示词。Antigravity 会打开分叉，顶部带有 **Forked from** 横幅，分叉点处带有可折叠的 **Conversation Forked** 通知。

#### 选择文件夹或 worktree 目标位置

分叉菜单中的目标位置取决于你的项目文件夹和当前启用的[界面布局](https://antigravity.google/docs/settings#interface-layout)：

| 菜单选项 | 何时出现 | 最新轮次分叉 | 较早轮次分叉 |
| --- | --- | --- | --- |
| **Fork in Current Folder** | 所有文件夹（Git 仓库和普通文件夹）。在 Knowledge Work 布局中显示为 **Fork conversation in this folder**。 | 在同一文件夹和项目中分叉对话。不复制或更改任何文件。 | 仅回退对话历史。文件夹中的文件保持原样。 |
| **Fork in New Git Worktree** | 默认 Software Engineering 布局中的 Git 仓库。 | 从当前提交在同一项目中创建新的 Git worktree，并将你未提交的更改（已暂存、未暂存和未跟踪）复制到其中，原文件夹保持不变。 | 从当前提交创建新的 Git worktree，并复制你当前未提交的更改而不是回退文件，因此该 worktree 可能包含在分叉轮次之后所做的编辑。 |

提示

选择 **Fork in Current Folder** 用于设计、审查或研究类分支，这些分支读取相同文件但不会产生冲突的编辑。当你希望两个对话同时编辑、构建和测试不同实现时，选择 **Fork in New Git Worktree**。

#### 在父对话和分叉对话之间导航

每个分叉对话都会在对话头部下方显示 **Forked from** 横幅：

*   **打开并排拆分视图**：点击 **Forked from** 横幅栏，左侧查看原始对话，右侧查看分叉对话。
*   **返回原始对话**：点击 **Forked from** 横幅中的父对话标题可直接打开原始对话。如果原始对话已被删除，横幅会显示 *Deleted conversation*。
*   **检查分叉通知**：展开对话中分叉点处的 **Conversation Forked** 以查看父对话 ID、分叉出的产物（artifact）目录以及任何文件夹或 worktree 注记。

#### 将 `/btw` 旁支问题继续为对话

当 [`/btw` 旁支问题](https://antigravity.google/docs/commands/btw)在[侧边面板](https://antigravity.google/docs/side-panel)中完成，而你希望将其转为完整对话时，点击标签页头部中的 **Continue as a New Conversation**。如果你的项目是 Git 仓库，选择 **Continue in Current Workspace** 或 **Continue in Shared Workspace**。Antigravity 会从该旁支问题的历史创建一个新的顶层对话，沿用任何未发送的草稿或附件，并关闭该旁支问题标签页。

### Antigravity CLI

在交互式 CLI 会话中，运行 `/fork`（或其别名 `/branch`）可将活动对话分叉为新的对话 ID：

```text
# Branch the current conversation in the same project and folder
/fork

# Branch using the /branch alias
/branch

# Branch the current conversation into another configured project
/fork <project_id>
```

1.  在提示词框中输入 `/fork`（或 `/fork <project_id>`）并按 Enter。
2.  CLI 会创建一个新的对话 ID，其中复制了你的对话历史、模型选择、活动自定义智能体和工作区目录，并将你的终端会话切换到新分支：

    ```text
    Forked conversation.
    To go back, use: /resume a7c85357-8648-4cf4-b0d1-54d32f828f1c
    ```

3.  在分叉对话中发送下一条提示词。你的原始对话保持不变。

注意

在 CLI 中，`/fork` 分叉的是对话历史，而不是你的本地 Git 工作树。如果你计划在各分支间进行冲突的文件编辑，请先创建单独的 Git 分支或 worktree，或暂存未提交的更改。

#### 分叉到另一个项目

传入 `<project_id>` 可将对话的分支副本移动到另一个已配置的[项目](https://antigravity.google/docs/projects?tab=cli)：

```text
/fork billing-service
```

CLI 会加载 `~/.gemini/config/projects/<project_id>.json`，将分叉对话关联到该项目，把项目的本地文件夹添加到活动会话，并打印原始对话的 `/resume` 命令：

```text
Forked conversation into project "billing-service".
To go back, use: /resume a7c85357-8648-4cf4-b0d1-54d32f828f1c
```

如果 `<project_id>` 不匹配有效的项目配置文件，`/fork` 会报告错误并让你留在当前对话中。

#### 在分支之间切换或从较早轮次分叉

*   **直接跳转到原始对话**：运行 `/fork` 打印的 `/resume <conversation_id>` 命令（或传入任意唯一 ID 前缀，例如 `/resume a7c85357`）。
*   **交互式浏览所有分支**：运行不带参数的 [`/resume`](https://antigravity.google/docs/cli/commands/resume)（别名 `/switch` 和 `/conversation`）打开对话选择器，在原始对话线程和任意分叉之间切换。
*   **从较早消息分叉**：在 CLI 中，`/fork` 始终从最新一步分叉。要改为原地回退对话，请运行 [`/rewind`](https://antigravity.google/docs/cli/conversations#rewinding-a-conversation-with-rewind)（别名 `/undo`），注意 `/rewind` 还会恢复在所选消息之后所做的工作区文件编辑。

## 分叉对话继承的内容

分叉会复制截至分叉点的对话状态，同时保持运行中的后台进程相互隔离：

| 项目 | Antigravity App | Antigravity CLI |
| --- | --- | --- |
| **对话历史** | 复制截至所选轮次的所有消息、推理和工具输出。 | 复制截至最新一步的所有消息、推理和工具输出。 |
| **模型和智能体设置** | 继承活动自定义智能体、项目上下文和对话标题元数据。 | 继承所选模型、活动自定义智能体（从 [`/agents`](https://antigravity.google/docs/cli/commands/agents) 分叉时会切换智能体）、工作区目录和项目。 |
| **工作区文件** | **Fork in Current Folder** 保持不变；**Fork in New Git Worktree** 在当前提交处创建新的 Git worktree，并复制你未提交（已暂存、未暂存和未跟踪）的更改（不修改原文件夹；如果复制失败，会回退到当前提交并给出警告）。 | 保持不变；在当前工作区目录中继续（加上 `/fork <project_id>` 加载的任何文件夹）。 |
| **产物** | 将[产物](https://antigravity.google/docs/artifacts)（例如计划和演练（walkthroughs））、草稿文件和书签从源对话的当前状态复制到新对话的产物文件夹（最多 256 MiB / 2,000 个文件，超出限制时优先跳过 `scratch/`），并更新文本产物中的对话 ID 引用。对于较早轮次的分叉，复制的产物反映的是当前状态而非较早轮次。 | 将产物文件保留在原始对话的产物文件夹中，不重复复制。 |
| **子智能体和后台任务** | 仍附着于原始对话，不会复制到分叉中。如有需要，请在分叉中启动新的[子智能体](https://antigravity.google/docs/subagents)。 | 仍附着于原始对话，不会复制到分叉中。 |

### 限制

*   **仅限本地会话**：App 中的对话分叉和 CLI 中的 `/fork` 在[远程智能体](https://antigravity.google/docs/remote-agents)对话中不可用。在 CLI 中，`/fork` 是交互式 TUI 命令（Google 登录和 Gemini API 密钥均可使用），无头模式（`-p` 或 `--print`）下不可用。
*   **App 中的已完成轮次**：每轮的 **Fork Conversation** 按钮仅出现在已完成的智能体回复上。要在轮次运行时进行分叉，请使用对话头部中的 **More actions**（**⋮**）> **Fork**，或侧边栏中的 **More options**（**⋮**）> **Fork**。
*   **Git worktree 前提条件**：**Fork in New Git Worktree** 要求单文件夹工作区，且其 Git 仓库至少有一次提交。对于多文件夹工作区或尚无提交的仓库，请使用 **Fork in Current Folder**（或先做一次初始提交）。
*   **自定义可执行智能体**：在 App 中，由可执行自定义智能体直接驱动的对话无法分叉。在 CLI 中，`/fork` 会启动新的智能体进程，不携带内存中的进程状态。
*   **并发 CLI 会话**：如果你打开的对话已在该机器的另一个 CLI 窗口中处于活动状态，CLI 会显示建议使用 `/fork` 的横幅，以免两个终端写入同一对话。

## 在 fork、`/btw`、`/compact` 和 rewind 之间选择

| 目标 | 使用什么 | 对历史的影响 |
| --- | --- | --- |
| 在不丢失当前对话线程的情况下探索替代方案 | **Fork Conversation**（App）或 `/fork`（CLI） | 从截至该点的历史副本开始创建新对话。 |
| 在不打断智能体的情况下提出快速问题 | [`/btw <question>`](https://antigravity.google/docs/commands/btw) | 在单独的只读分叉中回答，主对话保持不变。 |
| 在同一任务上释放上下文窗口空间 | [`/compact`](https://antigravity.google/docs/commands/compact) | 将较早轮次总结为检查点，并在同一对话中继续。 |
| 原地撤销错误的一轮 | 较早提示词上的 **Undo**（App）或 [`/rewind`](https://antigravity.google/docs/cli/conversations#rewinding-a-conversation-with-rewind)（CLI） | 删除当前对话中后面的轮次（App 中可选保留文件；CLI 中会恢复文件）。 |

## 后续步骤

*   **[旁支问题命令（`/btw`）](https://antigravity.google/docs/commands/btw)**：在智能体工作时提出只读旁支问题，并在 App 中将其继续为完整对话。
*   **[压缩命令（`/compact`）](https://antigravity.google/docs/commands/compact)**：将长对话总结为检查点，以回收上下文窗口空间。
*   **[恢复命令（`/resume`）](https://antigravity.google/docs/cli/commands/resume)**：在 CLI 中搜索、分组并在原始对话和分叉对话之间切换。
*   **[管理对话](https://antigravity.google/docs/cli/conversations)**：回退、列出、清理和压缩已保存的 CLI 对话。
*   **[项目](https://antigravity.google/docs/projects)**：为 `/fork <project_id>` 组织文件夹、Git worktree 和 CLI 项目配置。
