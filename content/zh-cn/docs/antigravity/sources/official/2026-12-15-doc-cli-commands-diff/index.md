---
title: "CLI /diff 命令：交互查看变更并逐行评论"
linkTitle: "/diff 命令"
date: 2026-12-15
originalTitle: "Diff command (/diff)"
sourceUrl: "https://antigravity.google/docs/cli/commands/diff/"
altUrls: ["https://antigravity.google/docs/cli/commands/diff.md"]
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

**内容摘要**：`/diff` 命令打开全屏 Interactive Diff Viewer，包含 All Changes、Per Turn 和 Commit Tree 三个视图，分别查看当前工作区修改与未跟踪文件、每轮 agent 引入的改动和仓库提交历史图。All Changes 自动支持 Git、Mercurial（Hg）和 Jujutsu（JJ）仓库，详细视图显示语法高亮统一 diff，可用 N/Shift + N 跨文件跳转变更块，按 F 切换仅显示变更或完整文件。在详细视图中按 C 可对具体行添加评论，退出 `/diff` 时经 Unsent Comments 屏按 Y 将评论格式化并作为下一条提示词发送给 agent，从而引导其下一轮工作。文档还给出文件列表、文件详情、Commit Tree 和 Unsent Comments 各视图的完整键盘快捷键表，并说明 `/diff` 仅用于 Antigravity CLI。

**保留理由**：给出 CLI 内逐行评论并提交给 agent 的评审闭环，以及三个 diff 视图和完整键位表，是 CLI 与代码评审流程集成的操作依据。

---

Diff 命令（/diff）

适用于：Antigravity CLI

在 TUI 中以交互方式查看和审查工作区更改、提交历史以及 agent 轮次 diff。

注意

`/diff` 命令用于 Antigravity CLI。要在 Antigravity App 中审查 diff、对行评论并提交更改，见[审查更改](https://antigravity.google/docs/review-changes)。

## 概述

`/diff` 命令打开 **Interactive Diff Viewer（交互式 diff 查看器）**，这是一个全屏面板，可让你检查工作区和对话历史中的更改。它有三个视图（**All Changes**、**Per Turn** 和 **Commit Tree**），并提供交互式审查流程，你可以逐行添加评论来引导 agent 的下一步。

## 交互式 diff 查看器面板

要打开 diff 查看器，请按以下步骤操作：

1.  在提示框中输入 `/diff`。
2.  按 Enter。

```text
/diff
```

### 导航与控制

diff 查看器有三个视图，可用 ← / →（或 Tab）切换：

*   **All Changes**：显示当前工作区中所有已修改和未跟踪文件的列表：
    *   自动支持 Git、Mercurial（Hg）和 Jujutsu（JJ）。
    *   使用 ↑/↓ 浏览文件列表，按 Enter 打开详细视图。
*   **Per Turn**：显示当前对话每一轮中 agent 引入的更改：
    *   便于逐步审查 agent 的工作。
    *   使用 ↑/↓ 浏览，按 Enter 查看详情。
*   **Commit Tree**：渲染仓库的交互式提交图/树：
    *   使用 ↑/↓ 浏览提交链。
    *   按 Enter 在 **All Changes** 视图中列出所选提交更改的文件。

* * *

## 分步演练

下面说明如何使用 diff 查看器审查更改、添加评论并引导 agent。

### 审查工作区更改（All Changes 视图）

运行 `/diff` 时，它打开在 **All Changes** 视图，列出已修改和未跟踪文件（如果没有，则显示 **No uncommitted changes**）：

![ /diff 的 All Changes 视图列出一个已更改文件 file1.txt，其中有一行新增 ](images/img-01-d1dd2d.png)

在文件上按 Enter 打开其 **Detail View（详细视图）**，显示匹配你配色方案、带语法高亮的统一 diff，修改行有词级高亮并自动换行。右上角标题跟踪你的位置，显示为 `change A/B · file X/Y`（搜索激活时为 `match A/B`；只有文件发生更改时省略 `file X/Y`）。要在 diff 中移动，可使用以下按键：

*   使用 ↑/↓（或 K/J）逐行移动光标。
*   使用 ←/→ 在文件之间切换而不返回列表。每个文件打开在第一个更改处并显示前导上下文，且在切换文件或返回文件列表时会记住你的光标和滚动位置。
*   使用 N/Shift + N 跳到下一个或上一个更改块，自动延续到下一个或上一个文件的更改，并在文件列表内回绕。
*   在 **Per Turn** 视图中，使用 \[/\] 跳到上一轮或下一轮的 diff，而无需离开详细视图。

![ /diff 的详细视图显示 file1.txt 的 diff，光标位于第 4 行（一个新增行），下方有按键提示 ](images/img-02-a912e6.png)

### 添加评论并引导 agent

在 **Detail View** 中，你可以审查代码并直接把反馈写到特定行：

1.  **定位行**：把光标移到想评论的行。
2.  **打开评论输入**：按 C。该行下方会打开评论输入：

![ /diff 的详细视图，file1.txt 第 4 行下方打开评论输入，写着「这看起来不错，但我们加一个单元测试吧」 ](images/img-03-373338.png)

3.  **写入反馈**：输入反馈并按 Enter 保存（或按 Esc 取消）。
4.  **管理评论**：已保存的评论会在 diff 中标记。你可以高亮该行并按 D 删除评论。
5.  **退出并提交**：按 Esc 返回文件列表。再按一次 Esc 退出 `/diff`。如果有未发送的评论，会出现 **Unsent Comments（未发送评论）** 屏幕：
    *   按 Y 发送评论并退出。你的评论会被格式化并作为下一条提示词发送给 agent，使你能够引导其下一轮工作。
    *   按 N 不发送直接退出，丢弃评论。

### 审查轮次历史（Per Turn 视图）

按 →（或 Tab）切换到 **Per Turn** 视图。它按引入更改的对话轮次对更改分组，使你能够检查 agent 在之前步骤中做了什么：

![ /diff 的 Per Turn 视图显示向 file1.txt 添加第 4 行的那一轮，有一个已更改文件 my-project/file1.txt ](images/img-04-88c7be.png)

### 浏览提交树（Commit Tree 视图）

再次按 →（或 Tab）切换到 **Commit Tree** 视图。它把仓库的提交历史渲染为交互式图。使用 ↑/↓ 在链上上下浏览：

![ /diff 的 Commit Tree 视图，光标位于工作副本（未提交更改）上，上方有三个提交：第三次提交（新文件）、第二次提交（hunk 修改）和初始提交 ](images/img-05-43e321.png)

高亮任意提交并按 Enter，在 **All Changes** 视图中列出它更改的文件，然后对文件按 Enter 审查其 diff：

![提交 9af53ab 的 /diff 文件列表，显示一个已更改文件 file2.txt，其中有一行新增 ](images/img-06-fae2ea.png)

* * *

## 键盘快捷键参考

### 文件列表视图（All Changes 和 Per Turn 视图）

| 按键 | 操作 |
| --- | --- |
| ← / →（或 Tab） | 切换视图（All Changes > Per Turn > Commit Tree） |
| ↑ / ↓（或 K / J） | 浏览文件列表 |
| \[ / \] | 跳到上一轮或下一轮的第一个文件（Per Turn 视图） |
| Enter | 打开所选文件的 Detail View |
| / | 搜索所有列出文件的 diff，然后打开第一个匹配项 |
| Esc | 清除搜索，或退出 Diff Viewer |

### 文件详细视图

| 按键 | 操作 |
| --- | --- |
| ↑ / ↓（或 K / J） | 光标上移或下移一行 |
| Shift + ↑ / ↓（或 Ctrl + U / Ctrl + D） | 按半页滚动 diff |
| PgUp / PgDn | 按页滚动 diff |
| → / ← | 切换到下一个或上一个文件（保留每个文件的光标和滚动位置） |
| \[ / \] | 打开上一轮或下一轮的 diff（Per Turn 视图） |
| N / Shift + N | 跨文件跳到下一个或上一个更改块，搜索激活时跳到下一个或上一个匹配项 |
| / | 搜索 diff |
| F | 在仅更改和完整文件之间切换 |
| Ctrl + O | 显示或隐藏光标附近折叠的未更改行 |
| C | 在当前行添加/编辑评论 |
| D | 删除当前行的评论 |
| Esc | 清除搜索，或返回 File List View |

### Commit Tree 视图

| 按键 | 操作 |
| --- | --- |
| ↑ / ↓（或 K / J） | 浏览提交历史 |
| ← / →（或 Tab） | 切换视图 |
| Enter | 在 **All Changes** 视图中列出所选提交更改的文件 |
| Esc | 退出 Diff Viewer |

### Unsent Comments 屏幕

| 按键 | 操作 |
| --- | --- |
| Y | 发送评论给 agent 并退出 |
| N | 不发送评论退出 |
| Esc | 返回 File List View |

## 另见

浏览以下指南，了解 CLI 自定义和对话管理：

*   **[审查更改](https://antigravity.google/docs/review-changes?tab=cli)**：比较 `/diff` 与 Antigravity App 中的 Review 面板。
*   **[设置、渲染与键位绑定](https://antigravity.google/docs/settings?tab=cli)**：自定义 TUI 主题、备用屏幕偏好和键位绑定。
*   **[对话](https://antigravity.google/docs/cli/conversations)**：了解如何管理、分叉和回退对话线程。
*   **[CLI 参考](https://antigravity.google/docs/cli/reference)**：所有斜杠命令和默认快捷键的速查参考。
