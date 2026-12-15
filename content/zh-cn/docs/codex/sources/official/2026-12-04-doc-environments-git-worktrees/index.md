---
title: "Codex 文档：Worktrees（工作树）"
linkTitle: "Worktrees"
date: 2026-12-04
originalTitle: "Worktrees"
sourceUrl: "https://learn.chatgpt.com/docs/environments/git-worktrees"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [运行环境, 多智能体, 协作流程]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Worktrees 让 Codex 在同一项目里并行运行多个互不干扰的对话，底层使用 Git worktree，因此只适用于 Git 仓库；定时任务也可在后台专用 worktree 中运行。页面说明 Local checkout、Worktree、Handoff 的术语，以及从 worktree 创建分支、或用 Handoff 在 Local 与 Worktree 之间移动对话和代码的两条路径；Git 一个分支同一时间只能在一处检出。Codex 托管的 worktree 默认建在 `$CODEX_HOME/worktrees`，以所选分支的 `HEAD` 为起点，默认 detached HEAD；被 `.gitignore` 忽略的文件可通过仓库根目录的 `.worktreeinclude` 复制进本地托管 worktree。默认保留最近 15 个托管 worktree，删除前会保存快照，可在重新打开对话时恢复。

**保留理由**：官方对 worktree 并行工作方式、Handoff 机制和清理策略的完整说明，是其他篇中没有的并行编码隔离细节。

---

工作树（Worktrees）

Worktrees（工作树）让 Codex 在同一项目里运行多个互不干扰的独立对话。仓库、worktree 和命令都留在包含该项目的计算机或远程开发环境中。你可以直接在 ChatGPT 桌面应用中工作，或用 ChatGPT 移动应用中的 [Codex](https://learn.chatgpt.com/docs/mobile) 在已连接的计算机上启动、引导、审批和审阅 worktree 对话。

对于 Git 仓库，[定时任务](https://learn.chatgpt.com/docs/automations)可以在专用的后台 worktree 上运行，从而不与你正在进行的工作冲突。在非版本控制的项目中，定时任务直接在项目目录中运行。你也可以手动在 worktree 中启动对话，并用 Handoff（交接）在 Local 与 Worktree 之间移动对话。

Worktrees 不会在你的手机上本地运行。ChatGPT 移动应用控制的是你已连接计算机上的 Codex，仓库和 worktree 留在那台计算机上，或留在该计算机使用的远程开发环境中。下面桌面端特有的说明适用于已连接的计算机。

## 什么是 worktree

Worktree 只适用于属于 Git 仓库的项目，因为它们在底层使用 [Git worktree](https://git-scm.com/docs/git-worktree)。worktree 让你创建仓库的第二份拷贝（「检出」，checkout）。每个 worktree 都有仓库中每个文件的自己的副本，但它们共享同一份关于提交、分支等的元数据（`.git` 文件夹）。这让你可以并行检出并处理多个分支。

## 术语

- **Local checkout（本地检出）**：你创建的仓库。在 ChatGPT 桌面应用中有时直接称为 **Local**。
- **Worktree**：在 ChatGPT 桌面应用中从你的本地检出创建的 [Git worktree](https://git-scm.com/docs/git-worktree)。
- **Handoff（交接）**：在 Local 与 Worktree 之间移动对话的流程。Codex 负责安全地在两者之间移动工作所需的 Git 操作。

## 为什么使用 worktree

1. 与 Codex 并行工作，而不打扰你当前的 Local 设置。
2. 在你专注于前台时，把后台工作排起队来。
3. 当你准备好检查、测试或更直接地协作时，之后再把对话移入 Local。

## 开始使用

Worktrees 需要一个 Git 仓库。确保你选择的项目位于其中。

<WorkflowSteps variant="headings">

1.  选择「Worktree」

    在新的对话视图中，在输入框下方选择 **Worktree**。可选地，选择一个[本地环境](https://learn.chatgpt.com/docs/environments/local-environment)来为 worktree 运行安装脚本。

2.  选择起始分支

    在输入框下方，选择 worktree 基于哪个 Git 分支。这可以是你的 `main` / `master` 分支、一个功能分支，或带有未暂存本地改动的当前分支。

3.  提交你的提示

    提交你的提示，Codex 会基于你选择的分支创建一个 Git worktree。默认情况下，Codex 在 [detached HEAD](https://git-scm.com/docs/git-checkout#_detached_head)（分离头指针）状态下工作。

4.  选择在哪里继续工作

    准备好后，你可以继续直接在 worktree 上工作，或把对话交接给你的本地检出。向 Local 交接或从 Local 交出会同时移动你的对话*和*代码，以便你在另一个检出中继续。

</WorkflowSteps>

## 在 Local 与 Worktree 之间工作

Worktrees 看起来和感觉上都很像你的本地检出。区别在于它们在你的流程中处于什么位置。你可以把 Local 视为前台，把 Worktree 视为后台。Handoff 让你在两者之间移动对话。

在底层，Handoff 负责在两个检出之间安全移动工作所需的 Git 操作。这一点很重要，因为**Git 只允许一个分支在同一时间被检出于一处**。如果你在某个 worktree 上检出了一个分支，你就**不能**同时在你本地的检出中检出它，反之亦然。

实践中，有两条常见路径：

1. [完全在 worktree 上工作](#option-1-working-on-the-worktree)。当你能直接在 worktree 上验证改动时，这条路径最合适，例如你已经用[本地环境安装脚本](https://learn.chatgpt.com/docs/environments/local-environment)安装了依赖和工具。
2. [把对话交接给 Local](#option-2-handing-a-chat-off-to-local)。当你想把对话带到前台时使用，例如你想在常用的 IDE 中检查改动，或你的应用只能运行一个实例。

### 选项 1：在 worktree 上工作

如果你想把自己的改动完全留在 worktree 上，用对话头部的 **Create branch here**（在此创建分支）按钮把 worktree 转成一个分支。

从这里你可以提交改动、把分支推送到远程仓库，并在 GitHub 上打开 pull request。

你可以用头部的「Open」按钮在 IDE 中打开 worktree，使用集成终端，或从 worktree 目录做任何你需要做的事。

  

> 图示：带有分支控制和 worktree 详情的 worktree 对话视图

请记住，如果你在某个 worktree 上创建了分支，就不能在任何其他 worktree（包括你的本地检出）中检出它。

<a id="option-2-handing-a-thread-off-to-local"></a>
<a id="option-2-handing-a-chat-off-to-local"></a>
<a id="option-2-handing-a-task-off-to-local"></a>

### 选项 2：把对话交接给 Local

如果你想把对话带到前台，在对话头部选择 **Hand off**（交接），把它移到 **Local**。

当你想在常用的 IDE 窗口中阅读改动、运行现有的开发服务器，或在你日常已使用的同一环境中验证工作时，这条路径很合适。

Codex 负责在 worktree 和你的本地检出之间安全移动对话所需的 Git 步骤。

每个对话在时间上都保持关联同一个 worktree。如果你之后把对话交回某个 worktree，Codex 会把它送回同一个后台环境，让你从上次中断的地方继续。

  

> 图示：把对话从 worktree 移到 Local 的 Handoff 对话框

你也可以走另一个方向。如果你已经在 Local 中工作，想腾出前台，用 **Hand off** 把对话移到 worktree。当你希望 Codex 在后台继续工作、而你把注意力切回本地其他事情时，这很有用。

由于 Handoff 使用 Git 操作，属于你的 `.gitignore` 文件的任何文件都不会随对话移动，除非 Codex 用 `.worktreeinclude` 把它们复制进本地托管 worktree。

## 高级细节

<a id="codex-managed-and-permanent-worktrees"></a>

### Codex 托管的 worktree

默认情况下，对话使用 Codex 托管的 worktree。它们刻意做得轻量、可丢弃。一个 Codex 托管的 worktree 通常专用于一个对话，如果你之后把对话交回那里，Codex 会把它送回同一个 worktree。

### Codex 如何为你管理 worktree

Codex 在 `$CODEX_HOME/worktrees` 中创建 worktree。起始提交是你启动对话时所选分支的 `HEAD` 提交。如果你选择了一个带有本地改动的分支，Codex 还会把未提交的改动应用到 worktree。worktree 不会作为分支检出。它处于 [detached HEAD](https://git-scm.com/docs/git-checkout#_detached_head) 状态。这使 Codex 可以创建多个 worktree 而不弄脏你的分支。

### 把被忽略的本地文件复制进托管 worktree

本地 Codex 托管的 worktree 从 Git 检出开始，因此受跟踪的文件已经存在。如果你的仓库忽略了新 worktree 需要的本地安装文件，在仓库根目录添加一个 `.worktreeinclude` 文件，列出被忽略的路径或 `.gitignore` 风格的模式，以便在 Codex 创建托管 worktree 时复制。

用它来处理 Git 有意忽略的文件，例如 `.env`、`.env.local` 或 `config/secrets.json`。Codex 只复制匹配 `.worktreeinclude` 的被忽略文件；它不会复制 Git 不跟踪的其他本地文件。不要列出受跟踪的文件。

Codex 会自动把被忽略的 `AGENTS.override.md` 复制进本地托管 worktree，所以你无需在 `.worktreeinclude` 中列出它。

```text
# .worktreeinclude
.env
.env.local
config/secrets.json
```

Codex 会跳过源符号链接，并且不会覆盖新检出中已存在的文件。此行为适用于本地 ChatGPT 桌面应用托管的 worktree，不适用于远程 worktree 或你从命令行自行创建的 Git worktree。

### 分支限制

假设 Codex 在某个 worktree 上完成了一些工作，你选择用 **Create branch here** 在它上面创建一个 `feature/a` 分支。现在你想在你的本地检出上试试它。如果你尝试检出该分支，会得到以下错误：

```text
fatal: 'feature/a' is already used by worktree at '<WORKTREE_PATH>'
```

要解决这个问题，你需要在该 worktree 上改为检出另一个分支，而不是 `feature/a`。

如果你计划在本地检出该分支，请用 Handoff 把对话移入 Local，而不是试图同时让同一个分支在两处保持检出。

<ToggleSection title="为什么存在这个限制">
Git 防止同一个分支在同一时间被检出于多个 worktree，因为分支代表一个可变引用（`refs/heads/<name>`），其含义是工作树的「当前检出状态」。

当某个分支被检出时，Git 把它的 HEAD 视为归该 worktree 所有，并期望 `git commit`、`git reset`、`git rebase` 和 `git merge` 这类操作以明确定义、串行化的方式推进该引用。允许多个 worktree 同时检出同一分支会造成歧义和竞态条件：究竟哪个 worktree 的操作更新分支引用，可能导致提交丢失、索引不一致，或冲突解决不清楚。

通过强制一个分支只属于一个 worktree 的规则，Git 保证每个分支有唯一的权威工作副本，同时仍允许其他 worktree 在 detached HEAD 状态或独立分支上安全地引用相同的提交。

</ToggleSection>

### Worktree 清理

Worktrees 可能占用大量磁盘空间。每一个都有自己的一套仓库文件、依赖、构建缓存等。因此，ChatGPT 桌面应用会尽量把 worktree 数量保持在合理限度内。

默认情况下，Codex 保留你最近的 15 个 Codex 托管 worktree。如果你希望自己管理磁盘用量，可以在设置中更改这个上限或关闭自动删除。

Codex 会尽量避免删除仍然重要的 worktree。在以下情况下，Codex 托管的 worktree 不会被自动删除：

- 有置顶的对话与它关联
- 对话仍在进行中

在更早版本中创建的永久 worktree 仍然可用，并受到保护、不会被自动清理。你已不能再从项目菜单创建永久 worktree。

Codex 托管的 worktree 会在以下情况下被自动删除：

- 你归档了关联的对话
- Codex 需要删除较旧的 worktree 以保持在配置的上限内

在删除一个 Codex 托管的 worktree 之前，Codex 会保存其工作的快照。如果你在 worktree 被删除后打开对话，会看到恢复它的选项。

## 常见问题

<ToggleSection title="我能控制 worktree 创建在哪里吗？">
  能。Codex 默认在 `$CODEX_HOME/worktrees` 下创建托管 worktree。要选择其他位置，打开 **Settings > Worktrees** 并更改 **Worktree root**。
</ToggleSection>

<a id="can-i-move-a-chat-between-local-and-worktree"></a>

<ToggleSection title="我能在 Local 与 Worktree 之间移动对话吗？">
  能。用对话头部的 **Hand off** 在本地检出和 worktree 之间移动对话。Codex 负责在环境之间安全移动对话所需的 Git 操作。如果你之后把对话交回某个 worktree，Codex 会把它送回同一个关联的 worktree。
</ToggleSection>

<a id="what-happens-to-chats-if-a-worktree-is-deleted"></a>

<ToggleSection title="如果 worktree 被删除，对话会怎样？">
  即使底层 worktree 目录被删除，对话仍可以留在你的历史记录中。对于 Codex 托管的 worktree，Codex 会在删除 worktree 前保存快照，并在你重新打开关联对话时提供恢复选项。
</ToggleSection>
