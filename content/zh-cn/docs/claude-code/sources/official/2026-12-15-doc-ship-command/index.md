---
title: "文档：用 /ship 和 /steward 准备 pull request"
linkTitle: "/ship 与 /steward"
date: 2026-12-15
originalTitle: "Get a pull request ready with /ship and /steward"
sourceUrl: "https://code.claude.com/docs/en/ship-command"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 协作流程, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：/ship 是 Claude Code 终端命令，可在分支尚无 PR 时提交、推送并创建 GitHub pull request，运行 /code-review 评审，然后进入 watch 持续处理失败检查、合并冲突、评审意见和评审发现并推送修复；/steward 跳过前两步，直接对已打开的 PR 启动 watch。两者在用户会话中运行并计入用量，前提为 Claude Code v2.1.330 或更高、GitHub CLI 2.63 或更高（gh auth login 登录）、git 2.38 或更高；原生 Windows 的 watch 还需 Git for Windows 和 Claude Code v2.1.339+，在 GitLab、Bitbucket、Azure DevOps 等非 GitHub 主机上 watch 最长七天。在 auto mode 下，watch 会无需询问地处理评审发现、推送提交、合并基分支、处理并重跑失败检查、回复评论和重新请求评审；它使用用户的 gh 和 git 登录，因此 GitHub 上的操作以用户名出现。运行中的 watch 可在 /tasks 中显示为名称以 /steward --tend 开头的计划任务，用 /ship stop 停止，用 /steward 重新开始；PR 合并或关闭、被 PR Steward 打标签、七天到期、切换分支或修改 git 设置、按 Esc/Ctrl+C、会话结束或执行 /clear、/resume、/branch 等都会结束它。无人消息时 Claude Code 会在 watch 中阻止 Claude 的 gh/git 合并、批准、开启自动合并或强推等命令并限制工具；组织可用 skillOverrides 将 ship-local 和 steward 设为 off，或设 CLAUDE_CODE_DISABLE_SHIP=1（需 v2.1.331+）关闭两个命令，参数支持 low、medium、high、xhigh、max 等级（/ship 默认 high）、PR 编号/URL、+botname、远程分支（需 v2.1.331+）、stop 与 terms。

**保留理由**：详述 /ship 与 /steward 的流程、版本前提、watch 的自动操作与结束条件、安全限制、组织关闭方式和命令参数。

---

用 /ship 和 /steward 准备 pull request

> 运行 `/ship` 打开 GitHub pull request、获得评审，并让 Claude 处理反馈和失败的检查；或者对已打开的 pull request 运行 `/steward` 跳过评审。

`/ship` 是一个 Claude Code 命令，如果你的分支还没有 GitHub pull request，它会为你的改动打开一个。Claude 会评审你的改动，并处理反馈和失败的检查，帮助它准备好合并。

如果你的 pull request 已经打开并且想跳过评审，请输入 [`/steward`](#start-a-watch-with-%2Fsteward)。

> [!NOTE]
>
> 请在终端的 Claude Code CLI 中、在你本地克隆的仓库里运行任一命令。

输入 `/ship` 后，你的改动会经过以下步骤：

![输入 /ship 后发生什么的示意图。在你的会话中，Claude Code 打开 pull request 并用 /code-review 评审它。然后监视开始：Claude 将修复推送到你的分支，并回应检查、评论和冲突。当 pull request 准备好后，由你合并它。](images/img-01-cf8301.svg)

1. **Pull request**：`/ship` 可以代表你[提交你的工作、推送你的分支并打开 pull request](#what-%2Fship-commits-and-pushes)
2. **评审**：Claude 用 [`/code-review`](https://code.claude.com/docs/en/code-review-local) 评审你的改动
3. **监视（watch）**：Claude 从你的 Claude Code 会话中持续检查 pull request。它处理失败的检查、合并冲突、评审者的评论以及自身评审的发现，并推送修复。这项持续进行的工作称为监视
4. **合并**：pull request 准备好后，由你自己合并它

`/steward` 跳过步骤 1 和 2，直接开始监视。

## 何时使用 /ship 和 /steward

使用任一命令，Claude 都会处理你 pull request 的反馈和失败的检查。根据你的改动所处的状态在 `/ship` 和 `/steward` 之间选择：

* **`/ship`**：你的改动已完成，你希望 Claude 评审它，然后处理随后的反馈和失败的检查
* **`/steward`**：你的 pull request 已经打开并且你想跳过评审，或者一个[监视](#what-claude-does-during-a-watch)已结束而你想重新开始

两个命令都在你的会话中运行，因此它们的工作会计入你的用量。

如果你想要别的功能，例如只做评审或从云会话获得修复，请使用下列之一：

| 你想要 | 使用 |
| :- | :- |
| 只做评审 | [`/code-review`](https://code.claude.com/docs/en/code-review-local) |
| 从云会话在反馈到达时进行修复 | [自动修复（Auto-fix）](https://code.claude.com/docs/en/claude-code-on-the-web.md#auto-fix-pull-requests)或 `/autofix-pr` |
| 面向整个仓库、按组织计费的代理 | [Claude Ship](https://code.claude.com/docs/en/claude-ship.md) |

## /ship 和 /steward 的前提条件

安装或更新以下工具：

* Claude Code v2.1.330 或更高版本。如果缺少 `/ship`，见 [会话中没有 /ship](https://code.claude.com/docs/en/ship-command-troubleshooting.md#%2Fship-isn’t-available-in-your-session)
* 对于 GitHub 上的仓库，需要 [GitHub CLI](https://cli.github.com) 2.63 或更高版本，并用 `gh auth login` 登录。版本较旧时不会开始监视。在 v2.1.331 之前，会开始监视但 Claude 无法推送修复
* git 2.38 或更高版本，用于把新提交合并到你的分支。git 较旧时，Claude 会把这些合并留给你，并且不会[在另一台主机上](#watch-a-branch-on-another-host)开始监视
* 在原生 Windows 上进行监视，需要 [Git for Windows](https://code.claude.com/docs/en/setup.md#install-on-native-windows) 和 Claude Code v2.1.339 或更高版本

然后准备好你的改动和会话：

* **已完成的改动（用于 `/ship`）**：位于你本地克隆的 GitHub 仓库中。它可以未提交、提交在默认分支之外的分支上，或者已经在你自己的一个已打开 pull request 中。如果仓库托管在 GitHub 以外的位置，`/ship` 不会打开 pull request。Claude 会评审你的改动，然后可以[监视你的分支](#watch-a-branch-on-another-host)。在 v2.1.331 之前，那里不会开始监视
* **只包含你希望出现在 pull request 中的文件（用于 `/ship`）**：`/ship` 可以提交你所有未提交的更改，包括新文件。在你的 shell 中运行 `git status`。删除你不想放进 pull request 的每个新文件，或者用 `git stash push -u -- <file>` 将该文件暂存起来
* **这些文件中没有机密（用于 `/ship`）**：`/ship` 按文件名（例如 `.env`）查找机密，因此请自己检查文件内容。像 `Read(./notes.txt)` 这样的拒绝规则不会阻止文件被提交
* **GitHub 上已打开的 pull request（用于 `/steward`）**：必须是你自己的，且其分支已在本地克隆中检出。在 GitHub 以外的主机上，见[在另一台主机上监视分支](#watch-a-branch-on-another-host)
* **权限模式**：如果你希望 Claude 无人值守地处理 pull request，请选择[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)。在[手动模式和 `acceptEdits` 模式](https://code.claude.com/docs/en/permission-modes#available-modes)下，Claude 会在每个提示处等待。在 `bypassPermissions` 模式下不会开始监视。在 v2.1.331 或更高版本中，`/ship` 不会在计划模式下启动

在[后台会话](https://code.claude.com/docs/en/agent-view.md)中，[不会开始监视](https://code.claude.com/docs/en/ship-command-troubleshooting.md#a-session-setting-blocks-a-watch)。在 v2.1.331 之前，可以在那里开始。

> [!WARNING]
>
> 只有在你信任所有能合并到基分支或推送到你分支的人时，才运行监视。他们中的任何人都可以用你的凭据在你的计算机上运行程序。

## 运行 /ship 或 /steward

在终端中，在你的克隆里打开 Claude Code，然后在提示符处输入 `/ship` 或 `/steward`。两者都接受[参数](#arguments-for-%2Fship-and-%2Fsteward)，例如 pull request 的编号。

### 对已完成的改动运行 /ship

如果你是和 Claude 一起做的改动，请使用同一个会话，因为 Claude 会根据该会话的对话撰写提交信息。任何能看到该 pull request 的人都能读到这条信息。

> [!NOTE]
>
> 按下 Enter 后，`/ship` 可以代表你[提交你的工作、推送你的分支并打开 pull request](#what-%2Fship-commits-and-pushes)。在提交之前以及再次在推送之前，会有一行以 `Esc to cancel` 结尾的文字说明即将发生什么。要取消，请在几秒钟内按 `Esc`，赶在 `/ship` 自动继续之前。

如果你在推送前取消，`/ship` 已做出的提交会保留。要撤销它并保留你的文件，请在你的 shell 中运行 `git reset HEAD~1`。

### /ship 提交并推送什么

在 github.com 上一个不是 fork 的仓库中，`/ship` 可以在评审之前提交你未提交的更改、推送分支并打开 pull request。在默认分支上，它会在新分支上提交，并将你的检出切换到该分支。如果你的工作已经提交在另一个分支上，`/ship` 会推送该分支并打开 pull request。

在这些情况下 `/ship` 会做其他事情。按顺序取第一个符合的：

* **该分支上有别人的 pull request 处于打开状态**：`/ship` 不会提交或推送你的工作，也不会开始监视
* **未提交文件的名称暗示可能是机密，例如 `.env`**：在非公开仓库中，`/ship` 不会提交或推送任何内容。见 [/ship 没有提交或推送任何内容](https://code.claude.com/docs/en/ship-command-troubleshooting.md#%2Fship-committed-or-pushed-nothing)
* **你自己的 pull request 已为该分支打开**：`/ship` 可以提交你未提交的更改，然后将其与未推送的提交一起推送到它上面。[在某些情况下](https://code.claude.com/docs/en/ship-command-troubleshooting.md#your-pull-request-is-already-open)，例如公开仓库或开启了自动合并，它不会提交你的更改。如果随后开始了监视，你未推送的提交[可以随 Claude 的下一次推送一起上去](#keep-working-while-a-watch-runs)。在 v2.1.331 之前，`/ship` 在这里不会提交或推送
* **仓库是公开的**：`/ship` 不会提交你未提交的更改。如果你在默认分支之外的分支上，且该分支本身有提交，`/ship` 会推送这些提交并打开一个不含你未提交更改的 pull request。否则，请在默认分支之外的分支上提交你的工作，然后再次运行 `/ship`
* **你的提交在默认分支上，且没有未提交的内容**：在非公开仓库中，`/ship` 会为这些提交创建新分支，推送该分支，打开 pull request，并将你的检出切换到该新分支。在 v2.1.331 之前，`/ship` 不推送任何内容，因此请把这些提交放到默认分支之外的分支上，然后再次运行 `/ship`

如果你想要以下任一项，请自己打开 pull request，然后运行 `/ship`：

* 草稿 pull request
* 另一个基分支
* 你仓库的 pull request 模板
* [GitHub Enterprise 上](https://code.claude.com/docs/en/ship-command-troubleshooting.md#github-enterprise-and-forks)或来自 [fork 的 pull request](https://code.claude.com/docs/en/ship-command-troubleshooting.md#github-enterprise-and-forks)

对于 `/ship` 把提交或推送留给你处理的其他情况，见 [/ship 没有提交或推送任何内容](https://code.claude.com/docs/en/ship-command-troubleshooting.md#%2Fship-committed-or-pushed-nothing)。

### 用 /steward 启动监视

要跳过评审并开始监视，请在 Claude Code 提示符处输入 `/steward`。在你自己的已打开 pull request 上使用它，或者在监视结束后用它重新开始。在让监视独自运行之前，见[监视在你的计算机上运行的代码](#code-that-a-watch-runs-on-your-computer)。

`/steward` 与组织设置的代理 [PR Steward](https://code.claude.com/docs/en/pr-steward.md) 是分开的。如果你的 pull request 带有 PR Steward 标签，请在开始监视之前[从 PR Steward 接管](https://code.claude.com/docs/en/ship-command-troubleshooting.md#your-pull-request-or-branch-isn’t-ready-for-a-watch)。

## watch 期间 Claude 做什么

监视是 Claude 在你的 pull request 上进行的持续工作，在 `/ship` 的评审之后或你输入 `/steward` 时开始。在 GitHub 以外的主机上，见[在另一台主机上监视分支](#watch-a-branch-on-another-host)。Claude 使用你的 `gh` 和 `git` 登录，因此它在 GitHub 上的工作会以你的名义出现。

在自动模式下，对 GitHub 上的 pull request，Claude 会不经询问采取以下操作：

* 处理它判断为问题的评审发现
* 可以发布一条总结其评审的评论
* 向你的分支推送提交
* 将基分支合并进你的分支，以解决冲突或让你的分支跟上最新状态
* 处理失败的检查，并重新运行失败的检查
* 回复评审评论、解决讨论串，并重新请求评审

在 GitHub 上，Claude 会读取你以及有写权限的人的评论。在 github.com 上，它还会读取 Claude 机器人的评论。要让 Claude 读取其他机器人的评论，请输入 `/steward +` 加上机器人名称，例如 `/steward +my-lint-bot`。

当检查通过且评论都已回复时，Claude 会在会话中说明。由你自己合并 pull request。能合并什么取决于你的权限和仓库的分支规则。见[什么情况下监视可能导致合并](#when-a-watch-can-lead-to-a-merge)。

### 在另一台主机上监视分支

在 GitHub 以外的主机上，例如 GitLab、Bitbucket 或 Azure DevOps，Claude 最多可以监视你的分支七天。监视需要 git 2.38 或更高版本，且无需 GitHub CLI 即可工作。`/ship` 和 `/steward` 启动时不会提交、推送或打开任何东西。在 v2.1.331 之前，`/ship` 会在那里评审你的改动，但不会开始监视。

请先提交你的改动，然后从你的 shell 推送分支并设置上游：

```bash
git push -u origin <branch>
```

在 gitlab.com、bitbucket.org 或 dev.azure.com 上，接下来请打开你的合并请求或 pull request。Claude Code 随后可以[用你的 git 登录读取其检查和评论](#checks-and-comments-on-gitlab-bitbucket-and-azure-devops)。然后在 Claude Code 提示符处输入 `/ship`，或者输入 `/steward` 直接开始监视而不先评审。

借助你的 git 登录，Claude 在自动模式下可以不经询问采取如下操作：

* 将基分支合并进你的分支以解决冲突
* 将其他人推送到你分支的提交合并进来
* 向你的分支推送提交

监视没有给 Claude 提供任何用于回复评论、重新运行检查或读取 CI 日志的命令。要查看 Claude 在那里可能做什么，请在监视运行期间在提示符处输入 `/ship terms`。

#### GitLab、Bitbucket 和 Azure DevOps 上的检查与评论

在终端会话中，Claude Code 可以读取诸如你已打开的合并请求或 pull request、其检查和评论等细节。为此，它会向 git 询问 git 为该分支推送到的远程仓库保存的登录凭证。该凭证会以 `GET` 请求发送到 gitlab.com、bitbucket.org 或 dev.azure.com 的 API。不会先询问你。

在第一次读取之前会出现类似下面的一行，它可能在你运行 `/ship` 或 `/steward` 时立即发出：

```text
Claude Code is about to read gitlab.com's web API with the sign-in that git keeps for it. It only reads.
```

会读取主机的监视会重复这些读取直到结束。要查看它们是否适用于你的检出，请在你的 shell 中运行 `git remote -v`。只有当你的分支推送到的远程仓库的 `(fetch)` 行显示这些主机之一的 `https` 地址时，它们才可能发生。

要阻止这些读取，请在运行 `/ship` 或 `/steward` 之前将远程仓库切换为 SSH，或在设置中拒绝该主机。如果监视正在运行，请先输入 `/ship stop`：

* 让你的分支推送到的远程仓库通过 SSH 获取，例如在你的 shell 中运行 `git remote set-url origin git@gitlab.com:<group>/<project>.git`，其中用该远程仓库的名称代替 `origin`。然后检查 `git remote -v`，确认其 `(fetch)` 行没有 `https` 地址
* 将该主机添加到 [`sandbox.network.deniedDomains`](https://code.claude.com/docs/en/settings-reference#sandbox-network-denieddomains)。`about to read` 通知仍会出现，但 Claude Code 不会向 git 询问登录凭证或调用 Web API。监视自身的 git 命令由 Claude Code 在[沙盒](https://code.claude.com/docs/en/sandboxing.md)外运行，仍会使用 git 的登录凭证联系该主机。开启沙盒后，Claude 也无法从该主机获取或向其推送

在监视开始时，主机可能拒绝登录凭证，或者显示该分支没有你已打开的合并请求或 pull request。监视随后可以仅靠 git 继续，其开始时的行中会包含 `Claude can't see checks or comments on gitlab.com, so watch those yourself`。如果你不合并就关闭了自己的请求，该监视会继续，因此请输入 `/ship stop`。

### 监视运行时继续工作

监视运行时，请保持会话打开、计算机唤醒，并使 pull request 的分支处于检出状态。在 v2.1.331 之前，还要保持会话[在前台](https://code.claude.com/docs/en/agent-view.md#send-the-session-to-the-background)。Claude 会在与你相同的检出中编辑文件。

* **要开始你的下一项改动**：请在另一个文件夹（例如该仓库的第二个克隆）中工作，并在那里打开另一个 Claude Code 会话
* **要推送你自己的提交**：请指明远程仓库和分支，例如 `git push origin <branch>`。如果你更改 git 的设置，例如使用 `git push -u` 或 `git branch -u`，监视会结束
* **你尚未推送的提交**：它们可以随 Claude 的下一次推送一起上去
* **你未提交的工作**：Claude 可以编辑你正在处理的文件，也可以提交它。当 Claude 在没有你发消息的情况下行动时，Claude Code 会拒绝 Claude 执行以下命令：`git stash`、`git reset`、`git checkout`、`git add -A` 和 `git commit -a`

### 让 Claude 先与你确认

要在 Claude 根据 `/ship` 的评审发现或评审者的评论行动之前先看到它们，请在 Claude Code 提示符处的消息中说明。要在 Claude 修复任何内容之前看到发现，请在评审运行期间发送该消息。

下面这个例子要求 Claude 向你展示其发现，并在推送或回复之前先询问：

```text
From now on, don't push code changes or reply to reviewers without asking me first. Show me the review findings and wait.
```

这条消息是对 Claude 的请求，Claude Code 不会强制执行它。

### 把 watch 指令保存在仓库中

要告诉 Claude 如何在一个仓库中照看 pull request，请在仓库的顶层文件夹中保存一个文件 `.claude/skills/steward/SKILL.md`。[PR Steward 读取同一个文件](https://code.claude.com/docs/en/pr-steward-pull-requests.md#save-pr-steward-instructions-for-everyone-in-a-repository)，因此一个文件可以同时服务两者，那一节中有一个示例。

在监视期间，Claude 会读取你检出中的副本，并把它作为指令遵循，例如关于哪些检查重要以及如何运行测试，但有以下限制：

* **安装和下载**：Claude 可以跳过某一行安装或下载内容的指令，例如该示例中的 `npm install` 行
* **被阻止的命令**：[在监视期间 Claude Code 阻止的内容](#what-claude-code-blocks-during-a-watch)保持不变
* **对文件的更改**：如果你在监视运行时自己添加或编辑它，监视会结束。关于其他人的哪些更改可以触及它，见[监视在你的计算机上运行的代码](#code-that-a-watch-runs-on-your-computer)

## 检查、停止或重启监视

监视是 Claude 在你的 pull request 上进行的持续工作，在 `/ship` 的评审之后或你输入 `/steward` 时开始。它在你的会话中运行，因此你在 Claude Code 提示符处检查并停止它。

### 检查监视是否在运行

在 Claude Code 提示符处输入 `/tasks`。评审完成后且 Claude 空闲时，运行中的监视会在列表中显示为一个计划任务，其名称以 `/steward --tend` 开头。

### 什么会结束监视

监视结束后，请查找以 `Stopped watching` 开头的一行。[监视已停止](https://code.claude.com/docs/en/ship-command-troubleshooting.md#a-watch-stopped)列出了它可能给出的原因。

监视在诸如以下情况下结束：

| 位置 | 结束监视的情况 |
| :- | :- |
| 在 GitHub pull request 上 | 它被合并或关闭、被 [PR Steward](https://code.claude.com/docs/en/pr-steward.md) 打上标签，或者七天过去 |
| 在另一台主机上 | 你的分支从远程仓库消失或不再向其基分支添加任何内容，或者七天过去。在 Claude Code 能读取你的合并请求或 pull request 的地方，它被合并或关闭时监视也会结束。否则，如果你不合并就关闭它，[监视可以继续](#checks-and-comments-on-gitlab-bitbucket-and-azure-devops) |
| 在键盘处 | 你在提示符处或 Claude 工作时按 `Esc` 或 `Ctrl+C`。按一次就能结束监视，没有确认 |
| 在你的检出中 | 你检出另一个分支，或更改 git 的设置 |
| 在会话中 | 会话结束；你启动另一个监视或带任务的 `/loop`；你运行 `/clear`、`/resume` 或 `/branch`；或者 Claude 下次检查 pull request 时会话处于计划模式。在 v2.1.331 之前，监视会在计划模式下继续，并在你将会话送到后台时结束 |
| 发生失败后 | 错误、被拒绝的提示或用量限制可能提前结束它 |

### 停止或重启监视

要结束监视，请在运行它的会话中的 Claude Code 提示符处输入 `/ship stop`。如果你输入时 Claude 正在工作，监视会在当前回合结束时结束，因此 Claude 在该回合中推送或发布的内容仍会到达 pull request。要同时停止该回合，请按 `Esc`。

要再次开始监视，请输入 [`/steward`](#start-a-watch-with-%2Fsteward)。在 GitHub 以外的主机上，请加上你指定的任何基分支，例如 `/steward origin/main`。

## 决定在哪里运行监视

监视是 Claude 在你的 pull request 上进行的持续工作，在 `/ship` 的评审之后或你输入 `/steward` 时开始。Claude 使用你的 `gh` 和 `git` 登录工作。在让监视独自运行之前，请检查 Claude Code 阻止什么、哪些代码可以在你的计算机上运行，以及什么仍可能导致合并。

### 在 watch 期间 Claude Code 阻止什么

当 Claude 在没有你发消息的情况下行动时，Claude Code 会阻止合并 pull request、批准它、开启自动合并或强制推送的 `gh` 和 `git` 命令。在这些时候，Claude Code 还会把 Claude 的 `gh` 和 `git` 命令限制在一个很短的列表中，并拒绝监视不需要的工具，例如连接器（connector）、`WebFetch` 和 `WebSearch`。要在 Claude Code 中查看这些限制，请在提示符处输入 `/ship terms`。

> [!WARNING]
>
> 监视使用你的 `gh` 和 `git` 登录，因此如果你的仓库分支规则允许你在没有他人批准的情况下合并 pull request，它仍可能合并。见[什么情况下监视可能导致合并](#when-a-watch-can-lead-to-a-merge)。会话中的设置（例如权限规则或钩子）可以[让命令绕过这些限制](https://code.claude.com/docs/en/ship-command-troubleshooting.md#messages-during-a-watch)。

### watch 在你的计算机上运行的代码

在监视期间，以下每个来源的代码都可能使用你的凭据在你的计算机上运行：

| 来源 | 会发生什么 |
| :- | :- |
| 基分支 | 为解决冲突或让你的分支跟上最新状态，Claude 会将基分支合并进你的分支，包括其中自行运行的脚本 |
| 其他人推送到你分支的内容 | Claude 被指示将其合并进来 |
| 你分支中的程序，例如你的测试 | Claude 会运行它们。它们可以用你的凭据合并或强制推送。Claude Code 只按会话的权限模式检查启动它们的命令 |
| 你的 Claude Code 钩子 | 它们不经询问就会运行，并可能运行 Claude 编辑过的文件 |
| [`.claude/skills/steward/SKILL.md`](https://code.claude.com/docs/en/pr-steward-pull-requests#save-pr-steward-instructions-for-everyone-in-a-repository) | 如果你的检出中有该文件，Claude 会遵循它。任何能合并到该仓库的人都可以写这个文件 |

如果 Claude Code 发现合并基分支或合并其他人推送的内容会更改其设置、`.mcp.json` 或 git 的配置文件，Claude 会将该合并留给你。

### 什么情况下 watch 可能导致合并

诸如以下情况可能导致合并：

| 情况 | 会发生什么 |
| :- | :- |
| 该 pull request 开启了自动合并 | 一旦检查和评审允许，主机会进行合并。Claude 在监视期间所做的工作（例如推送修复）可能促成此事。要在 GitHub 上关闭它，请在你的 shell 中运行 `gh pr merge --disable-auto <number>` |
| 在终端会话中，Claude 空闲时你输入一条消息 | 在 Claude 回答你的消息期间，[Claude Code 的限制](#what-claude-code-blocks-during-a-watch)会关闭。在 Claude 处理在此期间到达的后台任务结果时也会关闭。在自动模式下，Claude 随后可能被允许合并 |
| 在 v2.1.331 之前，你在评审或监视期间把在终端中启动的会话送到后台，例如按 `←` | 监视会结束。正在进行的工作可以不受这些限制地继续。要结束那项工作，[停止该会话](https://code.claude.com/docs/en/agent-view.md#manage-sessions-from-the-shell) |

### 适用于 /ship 和 /steward 的权限规则和钩子

Claude Code 自己运行 `/ship` 的提交、推送和 pull request 命令，[在沙盒之外](https://code.claude.com/docs/en/sandbox-reference.md#what-runs-outside-the-sandbox)。在监视期间，当 Claude 在没有你发消息的情况下行动时，它会以 `git -c core.hooksPath=/dev/null push` 的形式执行其 git 获取、合并、提交和推送。在原生 Windows 上，形式为 `git -c core.hooksPath=//./NUL push`。

无论规则和钩子位于你自己的设置还是托管设置中，它们都按以下方式适用：

| 设置 | 对 /ship 自己的提交和推送 | 在监视期间 |
| :- | :- | :- |
| 诸如 `Bash(git push *)` 的[拒绝规则](https://code.claude.com/docs/en/permissions.md#manage-permissions) | `/ship` 将这些步骤留给你 | 不会开始监视 |
| 对 `Bash(git push *)` 进行询问的规则 | Claude Code 不会咨询它 | 该规则也适用于 `git -c core.hooksPath=/dev/null push`，包括在自动模式下。Claude Code 会在每个回合开始时检查该规则。当规则向你弹出提示时，监视会等待你的回答。需要 Claude Code v2.1.333 或更高版本 |
| 对 `Bash(git *)` 进行询问的规则 | Claude Code 不会咨询它 | 该规则适用，包括在自动模式下。当规则向你弹出提示时，监视会等待你的回答 |
| 自动模式的检查，以及 `PreToolUse` 等工具钩子 | 它们不会运行 | 它们不适用于 Claude Code 自己在沙盒外运行的 `gh` 和 `git` 命令，例如读取 pull request 的命令 |
| 仓库钩子文件夹中的 git 钩子 | 它们会运行 | 在那些回合中，它们不会为 Claude 的获取、合并、提交和推送运行 |

## 为你的组织关闭 /ship 和 /steward

要关闭这两个命令，请在[托管设置](https://code.claude.com/docs/en/managed-settings.md)的 [`skillOverrides`](https://code.claude.com/docs/en/skills#override-skill-visibility-from-settings) 下设置以下键。`ship-local` 是 `/ship` 背后的 skill。

下面这个例子关闭两者：

```json
{
  "skillOverrides": {
    "ship-local": "off",
    "steward": "off"
  }
}
```

你也可以将 [`CLAUDE_CODE_DISABLE_SHIP`](https://code.claude.com/docs/en/env-vars#variables) 设为 `1`，例如在托管设置的 `env` 下设置。需要 Claude Code v2.1.331 或更高版本。

要停止 `/ship` 自身的推送，请在托管设置中放置一个诸如 `Bash(git push *)` 的[拒绝规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)。有了该规则，不会开始监视。

## /ship 和 /steward 的参数

在 Claude Code 提示符处的 `/ship` 或 `/steward` 后面输入参数。要组合参数，请把强度级别放在最前面，例如 `/ship low 41 +my-lint-bot`。

| 你输入的 | 命令 | 作用 |
| :- | :- | :- |
| `low`、`medium`、`high`、`xhigh` 或 `max` | `/ship` | 以该强度级别请求评审。默认为 `high` |
| `41` 或 pull request 的 URL | `/ship`、`/steward` | 在 GitHub 上处理该 pull request。对于监视，它必须是你自己的，且其分支处于检出状态 |
| `+botname` | `/ship`、`/steward` | 在 GitHub 上还会读取该机器人的评论。再次开始监视时请重复指定 |
| `origin/main` 或另一个远程仓库和分支 | `/ship`、`/steward` | 在 [GitHub 以外的主机](#watch-a-branch-on-another-host)上，指定你的改动要进入的分支。需要 Claude Code v2.1.331 或更高版本 |
| `stop` | `/ship`、`/steward` | 结束监视 |
| `terms` | `/ship`、`/steward` | 显示监视期间 Claude 可以做什么以及有哪些限制。在[另一台主机](#watch-a-branch-on-another-host)上，请在监视运行时输入它 |

## 相关资源

* [排查 `/ship` 和 `/steward` 问题](https://code.claude.com/docs/en/ship-command-troubleshooting)：命令打印的消息及应对方法
* [在本地评审代码](https://code.claude.com/docs/en/code-review-local.md)：`/ship` 运行的评审
* [权限模式](https://code.claude.com/docs/en/permission-modes.md)：自动模式及其他权限模式
