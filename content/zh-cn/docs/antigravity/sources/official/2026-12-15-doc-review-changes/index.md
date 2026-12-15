---
title: "审查并提交更改"
linkTitle: "审查更改"
date: 2026-12-15
originalTitle: "Review changes"
sourceUrl: "https://antigravity.google/docs/review-changes/"
altUrls: ["https://antigravity.google/docs/review-changes.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [协作流程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：页面说明如何在 Antigravity App、Antigravity CLI 和 Web 中检查 agent 的改动并回传反馈，Remote Agents 连接 GitHub 仓库时也支持 Git 源控制。Antigravity App 的 Review 面板作为侧边标签打开，可按 Uncommitted（默认）、Branch 或 Agent Edits 比较更改，支持逐行添加 inline 评论或 Quote 行范围，评论随下一条消息发给 agent（附带文件和行号）。可在 Uncommitted 视图中暂存、取消暂存和丢弃文件，并直接在面板提交、Amend 或 Push；丢弃未暂存更改立即生效且会删除未跟踪文件。CLI 中 /diff 打开全屏 diff 查看器，可在 All Changes、Per Turn、Commit Tree 视图间切换，按 C 评论，退出时在 Unsent Comments 屏决定是否发送。

**保留理由**：给出 App 端 Review 面板的比较范围、提交与 force push 安全边界（Amend 后需自行 force push），以及 CLI /diff 的视图切换与评论流程，是唯一描述 diff 审查与 Git 提交流程的资料。

---

审查更改

适用于：Antigravity App、Antigravity CLI、Web

保留之前先检查智能体改了什么。逐个文件审查 diff，向智能体发送逐行反馈，并在 Antigravity App 中把结果提交到 Git，无需离开 Antigravity。

Remote Agents

Git 源代码管理（状态、diff、暂存、丢弃、提交和推送）也适用于 Antigravity App 和 `antigravity.google.com` 中连接到 GitHub 仓库的 Remote Agents 项目。[了解更多](https://antigravity.google/docs/remote-agents#git-source-control)。

## Antigravity App

在 Antigravity App 中，**Review** 面板显示项目 Git 仓库中的更改，包括智能体的编辑。

### 打开 Review 面板

在对话中执行以下任一操作：

*   在 **Overview** 面板中，点击 **Review**。如果面板隐藏，请点击对话右上角的 **Toggle Overview Panel**，或在 macOS 上按 Cmd + Option + O，在 Windows 和 Linux 上按 Ctrl + Alt + O。
*   在更改了文件的智能体回复下方，点击汇总更改的卡片上的 **Review**，例如 **2 files changed**。面板会打开并按该轮次筛选，如[审查单个轮次](#review-a-single-turn)所述。

面板作为侧边面板中的 **Review** 标签页打开，位于对话旁边。要把它展开到对话上方，请点击 **Maximize Pane**，或在 macOS 上按 Cmd + Shift + M，在 Windows 和 Linux 上按 Ctrl + Shift + M。要列出已更改的文件，请点击面板右上角的 **Toggle sidebar**。

在此示例中，智能体添加了一条路由和一个测试。路由文件已暂存，测试文件有未暂存的更改：

![Antigravity App 的 Review 面板，选中 Uncommitted。bookmarks.js 的 diff 标记为 Staged，显示 +10 -0，在 +6 more lines 按钮下方以绿色显示一条新路由。该路由按 ID 返回一条书签，若无匹配则返回 404 not\_found 错误。侧边栏在 Staged Changes 下列出 bookmarks.js，在 Changes 下列出 bookmarks.test.js，各自带 M 状态字母](images/img-01-b47734.png)

侧边栏中的每个文件都有一个状态字母。将鼠标悬停在字母上可查看其含义：

| 字母 | 含义 |
| --- | --- |
| **M** | 已修改（Modified） |
| **A** | 已添加（Added，已暂存的新文件） |
| **U** | 未跟踪（Untracked，未暂存的新文件） |
| **D** | 已删除（Deleted） |
| **R** | 已重命名（Renamed） |

点击侧边栏中的文件可滚动到其 diff。

### 选择要比较的内容

使用 **Review** 旁边的菜单选择面板显示的更改：

| 选项 | 显示内容 |
| --- | --- |
| **Uncommitted** | 工作树中已暂存和未暂存的更改，分组在 **Staged Changes** 和 **Changes** 下。这是默认选项。 |
| **Branch** | 当前分支自其基础分支（如 `origin/main`）分叉以来的所有更改，包括未提交的更改。仅当 Antigravity 能找到基础分支时显示此选项。 |
| **Agent Edits** | 智能体在此对话中修改的文件，无论是否已提交。 |

只能在 **Uncommitted** 视图中暂存、取消暂存和丢弃文件。

#### 审查单个轮次

只查看智能体在某一轮次中的更改，点击该轮次 **N files changed** 卡片上的 **Review**。要跳转到某个文件，点击卡片列出其文件，然后点击该文件。

面板标题显示 **For Turn** 以及该轮次的提示词。要返回所有更改，点击提示词旁边的 **Clear filter**（**X**）。

### 调整 diff 视图

使用 Review 面板顶部的这些控件更改 diff 的显示方式：

| 控件 | 作用 |
| --- | --- |
| **⋮** > **View Split Diff** | 并排显示旧版本和新版本。选择 **View Stacked Diff** 返回单列。 |
| **⋮** > **Hide Whitespace Changes** | 隐藏仅影响空白的更改。选择 **Show Whitespace Changes** 再次显示它们。 |
| **⋮** > **Collapse All** | 折叠每个文件的 diff。选择 **Expand All** 再次展开它们。 |
| **Search** | 在 diff 中查找文本。 |
| **+N more lines** | 显示更改之间隐藏的未更改行，例如 **+6 more lines**。当隐藏 10 行或更多时，也会出现 **+10** 按钮，每次显示 10 行。 |

要折叠或展开单个文件，点击其标题右侧的箭头。

### 向智能体发送反馈

对特定行添加评论，告诉智能体要更改什么：

1.  将鼠标悬停在某一行上，点击行首的 **Add inline comment**（**+**）。要对多行评论，选中它们并在弹出的菜单中点击 **Comment**。

2.  输入反馈，然后点击 **Add Comment**。

评论显示在其所指行的下方，你可以在那里编辑或删除它：

![Antigravity App 的 Review 面板中的内联评论。在返回 404 not\_found 错误的 bookmarks.js 第 18 行下方，评论卡片写着「Return 400 with error invalid\_id when the id is not a number」，带有 Delete 和 Edit Comment 按钮](images/img-02-1f6041.png)

评论会附加到你的下一条消息，消息框上方会出现 **1 Comment** 这样的标签。将鼠标悬停在标签上可预览评论。发送消息（可附带更多文本），智能体会收到每条评论及其文件和行号。

若要引用行而不评论，选中它们并在弹出的菜单中点击 **Quote**，或在 macOS 上按 Cmd + L，在 Windows 和 Linux 上按 Ctrl + L。消息框中会添加行范围引用，例如 `bookmarks.js #L13-16`。

### 暂存、取消暂存和丢弃文件

在 **Uncommitted** 视图中，将鼠标悬停在侧边栏的文件上可显示其操作：

*   **Stage change**（**+**）：将文件移到 **Staged Changes**。
*   **Unstage change**（**−**）：将已暂存的文件移回 **Changes**。
*   **Discard unstaged changes**：还原该文件的未暂存编辑。

如果文件同时有已暂存和未暂存的更改，它会在两个组中都列出。

小心

**Discard unstaged changes** 立即生效，不会要求你确认。它还会从磁盘删除未跟踪的文件。已暂存的更改会保留。

### 提交更改

要从 Review 面板提交，请执行以下操作：

1.  点击面板顶部的 **Commit**。**Commit** 对话框显示将提交多少个文件更改以及提交到哪个分支。

2.  如果你有已暂存的更改，只会提交这些更改。要同时提交未暂存的更改，请选择 **Include unstaged changes**。如果没有暂存任何内容，此选项已选中。

3.  输入提交消息，或将输入框留空，让智能体根据对话和你正在提交的文件编写一条。

4.  点击 **Commit** 或按 Enter。要在消息中开始新行，按 Shift + Enter。

下面是针对一个已暂存文件的 **Commit** 对话框：

![Antigravity App 中的 Commit 对话框，显示 Commit 1 file change to add-get-bookmark，Include unstaged changes 复选框未选中，提交消息框为空，占位文本为 Describe your changes, or leave empty to auto-generate，带有 Cancel 和 Commit 按钮](images/img-03-c5c005.png)

在 Antigravity 工作期间，按钮显示 **Committing…**；如果你把消息留空，之前会显示 **Generating commit message…**。

点击 **Commit** 旁边的箭头可执行更多操作：

*   **Amend**：把更改加入最新提交并保留其消息。如果没有暂存任何内容，会先暂存所有更改。如果你已经推送过该提交，之后请自行 force push，例如使用 `git push --force-with-lease`。Review 面板中的 **Push** 不会 force push。
*   **Push**：把分支的提交推送到其上游分支；如果分支还没有上游，则把分支发布到 `origin`。如果无法推送，菜单会显示原因，例如 **No commits to push** 或 **No remote configured**。

当没有剩余内容可提交但分支有提交需要推送时，按钮会从 **Commit** 变为 **Push**。

## Antigravity CLI

在 Antigravity CLI 中，`/diff` 命令会打开一个全屏 diff 查看器，显示工作区和对话中的更改。

### 打开 diff 查看器

在提示框中输入 `/diff` 并按 Enter。查看器会以 **All Changes** 视图打开。选择文件并按 Enter 打开其 diff，按 Esc 返回。

### 切换视图

按 ←/→ 在以下视图之间切换：

| 视图 | 显示内容 |
| --- | --- |
| **All Changes** | 工作区中的未提交更改。这是默认视图。 |
| **Per Turn** | 对话每个轮次的更改。 |
| **Commit Tree** | 仓库的提交历史。在提交上按 Enter 列出它更改的文件。 |

### 对行评论

要给智能体反馈，打开文件的 diff，将光标移到某一行，按 C，输入评论，然后按 Enter。

退出 `/diff` 时如果有未发送的评论，会出现 **Unsent Comments** 屏幕。按 Y 把评论作为下一条提示词发送给智能体，或按 N 退出而不发送。

所有按键请参阅 [Diff 命令（`/diff`）](https://antigravity.google/docs/cli/commands/diff)。

## 后续步骤

探索相关文档：

*   [验证与护栏](https://antigravity.google/docs/learn/verification-and-guardrails)：把 diff 审查与自动化测试、实时浏览器检查和沙箱结合起来。
*   [Diff 命令（`/diff`）](https://antigravity.google/docs/cli/commands/diff)：在 Antigravity CLI 中审查更改、轮次和提交。
*   [产物（Artifacts）](https://antigravity.google/docs/artifacts)：审查并对智能体的计划、演练和其他交付物发表评论。
*   [项目（Projects）](https://antigravity.google/docs/projects)：选择智能体在你的本地检出中工作，还是在新的 Git 工作树中工作。
*   [功能概览](https://antigravity.google/docs/features)：探索其他 Antigravity App 功能。
