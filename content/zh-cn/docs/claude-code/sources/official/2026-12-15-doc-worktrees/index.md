---
title: "文档：用 worktree 运行并行会话"
linkTitle: "Worktree 并行会话"
date: 2026-12-15
originalTitle: "Run parallel sessions with worktrees"
sourceUrl: "https://code.claude.com/docs/en/worktrees"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 多智能体, 协作流程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：这篇文档说明如何用 git worktree 隔离并行 Claude Code 会话，使每个会话拥有独立的工作目录和分支，共享同一仓库历史与远程。通过 claude --worktree 或 -w 加名称可在 .claude/worktrees/<name>/ 下创建 worktree 并新建 worktree-<name> 分支，省略名称时自动生成名称；自定义子代理可在 frontmatter 设置 isolation: worktree 以使用独立 worktree。.worktreeinclude 使用 .gitignore 语法把被 git 忽略的文件（如 .env）复制到新 worktree，WorktreeCreate 和 WorktreeRemove 钩子可替换默认 git 逻辑以支持 SVN、Perforce、Mercurial 等非 git 版本控制。会话在 worktree 中处于隔离时，Claude Code 会阻止编辑主检出中的文件、阻止工作目录指向主检出的命令以及可识别的 git 重定向命令，并说明清理、恢复与故障排查行为。

**保留理由**：提供了 worktree 的创建、隔离执行、子代理隔离、.worktreeinclude 复制、清理、恢复和非 git 钩子配置等操作细节。

---

用 worktree 运行并行会话

> 在彼此独立的 git 工作树（worktree）中隔离并行的 Claude Code 会话，让改动互不冲突。涵盖 `--worktree` 标志、子代理隔离、`.worktreeinclude`、清理以及非 git 版本控制（VCS）钩子。

[git 工作树](https://git-scm.com/docs/git-worktree)是一个独立的工作目录，拥有自己的文件和分支，与主检出（main checkout）共享同一份仓库历史和远程。让每个 Claude Code 会话在自己的工作树中运行，就为它提供了单独的待编辑文件副本，因此一个会话可以构建功能，另一个会话可以修复 bug。

> [!NOTE]
>
> 如果你使用其他版本控制系统或桌面应用，请按对应设置的说明操作：
>
> * **其他版本控制系统**：工作树需要 git 仓库；[配置钩子以替换 git 逻辑](#non-git-version-control)
> * **桌面应用**：参见[在自己的工作树中运行会话](https://code.claude.com/docs/en/desktop.md#run-a-session-in-its-own-worktree)

工作树是并行运行 Claude 的几种方式之一。它们隔离文件编辑。[子代理](https://code.claude.com/docs/en/sub-agents.md)在一次会话内部分工，[跨会话消息传递](https://code.claude.com/docs/en/cross-session-messaging.md)让 Claude 在你的各个工作树中的会话之间传递发现。参见[并行运行智能体](https://code.claude.com/docs/en/agents.md)比较这些方式，或跳到[用工作树隔离子代理](#isolate-subagents-with-worktrees)以同时使用工作树和子代理。

大多数会话只需要前两节：先在[工作树中启动 Claude](#start-claude-in-a-worktree)，然后[退出时清理](#clean-up-worktrees)。当你需要[恢复会话](#resume-a-worktree-session)、[更改工作树的创建方式](#customize-worktree-creation)或[调试失败](#troubleshooting)时，再回到本页其余部分。

## 在工作树中启动 Claude

传入 `--worktree` 或 `-w` 加一个名称，即可创建一个工作树并在其中启动 Claude。默认情况下，工作树创建在仓库根目录下的 `.claude/worktrees/<name>/`，位于名为 `worktree-<name>` 的新分支上：

```bash
claude --worktree feature-auth
```

在另一个终端中用不同的名称再次运行该命令，即可启动第二个隔离的会话。如果省略名称，Claude 会生成一个名称，例如 `bright-running-fox`。

交互式运行需要[工作区信任](https://code.claude.com/docs/en/security.md): 如果你之前没有在该目录运行过 Claude，先在那里运行一次 `claude` 以接受信任对话框，否则 `--worktree` 会退出并报错提示你这样做。使用 `-p` 的非交互式运行跳过信任检查，因此 `claude -p --worktree` 无需检查即可继续。

> [!TIP]
>
> 将 `.claude/worktrees/` 添加到 `.gitignore`，这样工作树内容不会在主检出中显示为未跟踪文件。

### 设置工作树环境

工作树是一份全新的检出，因此要在那里初始化开发环境：让 Claude 安装依赖，或者自己在 `.claude/worktrees/` 下的工作树目录中运行项目的设置命令。要把 `.env` 这类被 git 忽略的文件自动带入每个新工作树，请添加 [`.worktreeinclude` 文件](#copy-gitignored-files-into-worktrees)。

### 让 Claude 创建工作树

你也可以在会话中让 Claude「在工作树中工作」，它会使用 [`EnterWorktree`](https://code.claude.com/docs/en/tools-reference#enterworktree-tool-behavior)工具创建一个。进入工作树后，Claude 可以通过用目标路径调用 `EnterWorktree` 直接切换到 `.claude/worktrees/` 下的另一个工作树；之前的工作树原封不动地保留在磁盘上。

当 Claude 进入仓库 `.claude/worktrees/` 目录之外的路径时，Claude Code 会先请求你的批准。这次移动会把该会话的工作目录、写访问权限以及 `CLAUDE.md` 和设置等项目配置带到该位置。`EnterWorktree` [权限规则](https://code.claude.com/docs/en/permissions.md)或选择「不再询问」并不能抑制此提示；只有 `bypassPermissions` 模式会跳过它。

> [!NOTE]
>
> **钩子路径不跟随工作树。** Claude 进入工作树后，Claude Code 让 `${CLAUDE_PROJECT_DIR}` 保持在原来的位置，并以另一种方式把工作树路径传给[钩子](https://code.claude.com/docs/en/hooks.md#reference-scripts-by-path)：
>
> * **`${CLAUDE_PROJECT_DIR}` 保持不变**：它仍指向会话启动时所在的目录，因此 `${CLAUDE_PROJECT_DIR}/.claude/hooks/check-style.sh` 这样的钩子命令仍会在那里运行脚本。
> * **`cwd` 跟随 Claude**：钩子[输入 JSON](https://code.claude.com/docs/en/hooks.md#common-input-fields)中的 `cwd` 字段是工作树根目录，当 Claude 运行 `cd` 时它会再次移动。当钩子需要工作树路径时，读取这个字段。

#### Claude 没有 `EnterWorktree` 工具

如果你让 Claude 在工作树中工作，而它没有 `EnterWorktree` 或 `ExitWorktree` 工具，请检查 [`permissions.blockWritesOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockwritesoutsideworkingdirectories)是否开启。一旦开启该键，Claude Code 会移除这两个工作树工具，或拒绝调用它们。

该键开启时你仍然可以使用工作树：

* **交互式会话**：用 `claude --worktree` 在工作树中启动会话。
* **[后台会话](https://code.claude.com/docs/en/agent-view.md#how-file-edits-are-isolated)**：Claude Code 会拒绝后台会话对主检出的编辑，直到该会话调用 `EnterWorktree`，而它并没有这个工具。以下任一方式可让会话编辑：
  * 用 `claude --bg --worktree` 启动它
  * 将 [`worktree.bgIsolation`](https://code.claude.com/docs/en/settings-reference#worktree-bgisolation)设为 `"none"`
  * 让 Claude 在会话启动目录下用 `git worktree add` 创建的工作树中编辑

要恢复这些工具，在会话中运行 `/status` 列出[它加载的设置来源](https://code.claude.com/docs/en/settings.md#check-what-loaded)，并从每个设置该键的文件中移除它。然后重启 Claude Code。如果托管设置设置了这个键，请询问管理员该策略是否应该更改。

## 清理工作树

当你退出由 Claude 用 git 创建的工作树中的交互式会话时，Claude 会检查是否有工作未完成：已更改或未跟踪的文件、已检出子模块内未提交的工作，以及新提交。被 git 忽略的文件（例如 `.env`）不算在内，因此你可能会在退出时丢失它们。请在退出前复制出需要的文件。对于由你的 [WorktreeCreate 钩子](https://code.claude.com/docs/en/hooks.md#worktreecreate)创建的工作树，参见 [WorktreeRemove](https://code.claude.com/docs/en/hooks.md#worktreeremove)。

* **Claude Code 在工作树中发现另一个会话**：即使你选择移除，工作树和分支也会保留。请按 `Worktree kept at` 消息操作
* **工作树是干净的**：对于未命名会话，Claude 会自动移除工作树及其分支。对于[已命名](https://code.claude.com/docs/en/sessions.md#name-your-sessions)会话，它会先提示你，以便你保留工作树供以后使用
* **工作树中有工作内容**：Claude 会提示你保留还是移除工作树。保留会保存目录和分支，以便你[稍后返回](#resume-a-worktree-session)。移除会删除工作树目录及其分支，以及其中的所有工作
* **检出了另一个分支**：如果该工作树检出的不是它自己的分支，且该分支有超出工作树起始提交的提交，Claude 会提示你保留还是移除工作树。无论哪个回答都会保留那个其他分支及其提交。移除会删除工作树目录以及工作树自己的分支，即 Claude 随它创建的那个分支
* **无法验证工作树的状态**：当 Claude Code 无法统计工作树的更改或无法检查其子模块检出时，它会提示你，而不是自动移除工作树。提示会指出它无法检查的内容

使用 `-p` 的非交互式运行没有退出提示，因此 Claude 不会清理它们的工作树，并且 Claude Code 会保留创建时对每个工作树加的锁，直到之后某个会话的[过期锁清理](#clean-up-subagent-and-background-session-worktrees)释放它。要移除，运行 `git worktree remove`；如果 git 因工作树被锁定而拒绝，先对它运行 `git worktree unlock`。

在 Windows 上，移除工作树不会删除工作树之外的文件。如果工作树内的某个文件夹是指向别处的链接（例如 NTFS 联接或目录符号链接），Claude Code 只删除该链接。

## 恢复工作树会话

要返回到你保留的工作树，从主检出运行 `claude --worktree <name> --resume <session-id>`，使用退出时打印的会话 ID。对于 `<name>`，输入 `.claude/worktrees/` 下的文件夹名，把其中的 `+` 替换为 `/`。

### 不使用 `--worktree` 恢复

当你恢复一个[隔离](#how-claude-code-enforces-isolation)在其工作树中结束且你未[退出](#clean-up-worktrees)的会话时，Claude Code 会把该会话送回该工作树并保持隔离。这适用于交互式恢复、在[非交互模式](https://code.claude.com/docs/en/headless.md)下带 `-p` 的 `--continue` 和 `--resume`，以及 Agent SDK。回到工作树后，Claude 可以在[会话拥有该工具](#claude-has-no-enterworktree-tool)时用 [`ExitWorktree`](https://code.claude.com/docs/en/tools-reference)工具离开。

在将会话送回其工作树之前，Claude Code 会验证该工作树仍是与主检出分开的检出，并拒绝重新进入未通过检查的工作树。对于 git 工作树，检查会读取其 git 元数据。不包含 git 元数据的工作树（例如由 [`WorktreeCreate` 钩子](#non-git-version-control)创建的工作树）可以通过检查；Claude Code 仍会拒绝的情况及其恢复办法列在[Claude Code 拒绝使用工作树](#claude-code-refuses-to-use-a-worktree)下。消息及各自的恢复方法，参见[会话在工作树之外恢复](#the-session-resumes-outside-its-worktree)。

你从哪里启动以及如何恢复，会改变 Claude Code 重新进入哪个工作树：

* **启动目录**：从主检出或仓库的另一个目录用 `--resume` 恢复。Claude Code 会重新进入它在 `.claude/worktrees/` 下用 git 创建的工作树，即使你从该工作树内部启动。当你从任何其他工作树内部启动时，只有当 Claude Code 能从那里为它担保时才会重新进入：本身就是一个仓库的工作树、没有 git 元数据的工作树，以及从你用 `git worktree add` 创建的工作树的子目录启动的情况会被拒绝，所以请从主检出启动这些。
* **`--continue`**：Claude Code 选择你启动目录下记录的最近会话。
* **`--fork-session`**：分叉的会话在你启动 Claude 的目录中开始，Claude Code 让原会话的工作树保持不变。
* **已删除的工作树**：如果工作树目录不再存在，Claude Code 在你启动 Claude 的目录中恢复会话。它会告诉你工作树已不存在，并清除该会话的工作树绑定。

> [!NOTE]
>
> 在 v2.1.212 之前，非交互式恢复会停留在起始目录，`ExitWorktree` 会报告没有活动的工作树会话可退出。

### 在 VS Code 中恢复工作树会话

要在 VS Code 扩展中恢复工作树会话，[重新打开对话](https://code.claude.com/docs/en/vs-code-guide.md#resume-past-conversations)。当你重新打开它，或扩展[在窗口重新加载后重新打开它](https://code.claude.com/docs/en/vs-code-guide.md#continue-conversations-after-a-reload)时，如果该工作树是 Claude Code 在 `.claude/worktrees/` 下创建的且仍然存在，它会在该工作树中恢复。要在新的 VS Code 窗口中打开工作树，点击聊天面板中工作树横幅上的 **Open** 或 **Open worktree** 按钮。

### 对话记录位置

当 Claude 进入或退出由 Claude Code 用 git 创建的工作树时，对话记录（transcript）会跟随。Claude Code 把会话记录在会话新的工作目录下，方式与 [`/cd`](https://code.claude.com/docs/en/commands)相同，因此 `/desktop` 和 `--resume` 会在那里找到它。退出时会以同样方式移回。由 [`WorktreeCreate` 钩子](#non-git-version-control)创建的工作树把对话记录保留在启动目录。

## Claude Code 如何强制隔离

当会话隔离在工作树中时，Claude Code 会阻止以下检查所定义的任何工具调用。当你会话以 `--worktree` 启动但不带 `--tmux`，或 Claude 用 `EnterWorktree` 移动它时，会话就会变为隔离状态。

同样的强制措施也适用于 Claude 从隔离会话中生成的每个子代理。无论会话是交互式还是在[后台](https://code.claude.com/docs/en/agent-view.md#how-file-edits-are-isolated)启动，都适用。[在自己的工作树中运行的子代理](#isolate-subagents-with-worktrees)也带有这些检查。

Claude Code 应用以下检查：

* **文件编辑**：Claude Code 阻止目标路径位于主检出中的 `Edit`、`Write` 或 `NotebookEdit`。要更改主检出中的文件，请自己编辑，或在那里启动一个交互式会话。
* **命令工作目录**：Claude Code 阻止工作目录解析为主检出的 Bash、PowerShell 或 Monitor 命令，或无法验证其工作目录位于主检出之外的此类命令。
* **Git 重定向**：当 Claude Code 能从命令文本判断命令会把 git 重定向到主检出时，它会阻止该 Bash 或 Monitor 命令。重定向可以通过 `git -C`、`--git-dir`、`GIT_DIR` 或 `GIT_WORK_TREE` 变量，或在运行 git 之前 `cd` 到主检出而发生。

命令仍可能通过以下方式访问主检出：

* **不使用 git**：命令在那里写入文件，例如使用 `cp` 或 shell 重定向
* **使用 git 但 Claude Code 无法从文本判断 git 在哪里运行**：例如在脚本内部，或命令在运行时才算出路径

你的[权限](https://code.claude.com/docs/en/permissions.md)和[沙箱](https://code.claude.com/docs/en/sandboxing.md)设置仍适用于这些命令。

这些检查适用于你启动 Claude Code 所在的仓库。它们也覆盖链接工作树所链接自的主检出。对于 PowerShell 命令，Claude Code 只应用工作目录检查。

Claude 把每次拒绝视为工具错误，其中指明工作树并说明如何继续。对于被拒绝的命令，参见[拒绝消息的含义及如何清除它](https://code.claude.com/docs/en/errors.md#command-blocked-by-the-worktree-isolation-checks)。

## 用工作树隔离子代理

子代理可以在自己的工作树中运行，使并行编辑不冲突。让 Claude「为你的 agent 使用工作树」，或在[自定义子代理](https://code.claude.com/docs/en/sub-agents.md#supported-frontmatter-fields)的前置元数据（frontmatter）中添加 `isolation: worktree`。

`.claude/agents/` 中的这个子代理设置了该字段：

```markdown
---
name: refactorer
description: Applies mechanical refactors across many files
isolation: worktree
---

Apply the requested refactor across every affected file, then run the tests
and report the results.
```

如果该子代理的工作树由你的 [WorktreeCreate 钩子](https://code.claude.com/docs/en/hooks.md#worktreecreate)创建，参见 [WorktreeRemove](https://code.claude.com/docs/en/hooks.md#worktreeremove)。否则，Claude Code 在子代理结束时用 git 检查工作树：

* **有更改的文件、未跟踪的文件或新提交**：工作树会保留，直到符合[定期清理](#clean-up-subagent-and-background-session-worktrees)条件。
* **`git status` 干净且没有新提交**：Claude Code 可以立即移除工作树。

子代理工作树使用与 `--worktree` 相同的[基础分支](#choose-the-base-branch)，因此除非 `worktree.baseRef` 设为 `"head"`，它们从仓库的默认分支分叉。

在自己的工作树中的子代理从你的主对话获取它[启动时加载](https://code.claude.com/docs/en/sub-agents.md#what-loads-at-startup)的指令文件，而不是从其工作树获取。当该工作树位于 `.claude/worktrees/` 下的默认位置时，子代理在那里读取文件时也不会加载工作树根目录的 `CLAUDE.md` 文件或 `.claude/rules/` 目录，即使它们在工作树分支上有所不同。

### 清理子代理和后台会话工作树

Claude Code 会运行定期清理，移除 Claude 为子代理和[后台会话](https://code.claude.com/docs/en/agent-view.md#how-file-edits-are-isolated)创建的工作树，条件是它们早于你的 [`cleanupPeriodDays`](https://code.claude.com/docs/en/settings-reference#cleanupperioddays)设置，遵循[保留清理规则](https://code.claude.com/docs/en/claude-directory.md#cleaned-up-automatically)。

当你把一个 `--worktree` 会话[转入后台](https://code.claude.com/docs/en/agent-view.md#send-the-session-to-the-background)时，它的工作树会变成后台会话工作树，可能被清理移除。在以下情况下，清理会让工作树保持原位：

* 工作树仍有工作内容：已更改或未跟踪的文件，或未推送的提交。被 git 忽略的文件不算在内，因此请复制出需要的文件。
* 工作树中检出的子模块有已更改或未跟踪的文件，或 Claude Code 无法检查工作树的子模块。此检查需要 Claude Code v2.1.274 或更高版本。
* [阻止创建工作树的某个 git 配置错误](#git-lfs-content-is-missing-from-a-worktree-claude-code-created)适用。
* 你用 `git worktree add` 在 `.claude/worktrees/` 之外创建了该工作树。

#### 工作树锁与手动移除

Claude Code 会为它为智能体创建的工作树加上 `git worktree lock`，使得并发的清理无法在 agent 首次运行期间、在任何[恢复](https://code.claude.com/docs/en/sub-agents.md#resume-subagents)之前移除它。Claude Code 为转入后台的会话创建的工作树在会话运行期间有同样的锁，因此清理会保留该工作树，`git worktree remove` 也会拒绝它。

清理还会释放 Claude Code 为进程已退出的会话设置的锁，因此被终止的后台会话不会让其工作树永久锁定。清理永远不会释放你自己用 `git worktree lock` 设置的锁。

要清理清理过程保留的工作树，运行 `git worktree remove`，如果工作树有未提交的更改或未跟踪的文件，加上 `--force`。如果 git 因工作树被锁定而拒绝，先对它运行 `git worktree unlock`。

## 自定义工作树的创建

Claude Code 创建工作树的默认设置覆盖大多数会话：在 `.claude/worktrees/` 下创建，从仓库默认分支分叉，并且只检出已跟踪的文件。本节中的选项会更改这些默认值。

### 选择基础分支

新工作树从仓库的默认分支分叉。在[设置](https://code.claude.com/docs/en/settings-reference.md#worktree)中设置 `worktree.baseRef`，改为从你当前的工作分叉。该设置接受两个值：

* `"fresh"`（默认）：从远程上仓库的默认分支分叉，通常是 `main`，因此工作树从一个与远程一致的干净树开始。
* `"head"`：从你当前的本地 `HEAD` 分叉，因此工作树带上了你未推送的提交和功能分支状态。当你隔离需要处理进行中工作的子代理时使用这个。在工作树内部，`"head"` 解析为该工作树的 `HEAD`，而不是主检出的。

你不能把 `worktree.baseRef` 设为分支名。要从某个特定的现有分支启动工作树，[直接用 git 创建它](#manage-worktrees-manually)。

对于 `"fresh"` 基础，Claude Code 会保持 `origin/HEAD` 最新：

* 当仓库在最近 24 小时内未被 fetch 时，它会获取默认分支，最多持续五秒，如果获取失败则使用本地缓存的引用。
* 该获取从不在终端等待输入。当 git 或 ssh 会要求输入密码、密钥口令或确认新的 SSH 主机时，它也会被视为失败。
* 如果没有配置远程，或 `origin/HEAD` 未在本地缓存且无法获取，工作树回退到你当前的本地 `HEAD`。

这个示例让每个新工作树都从你当前的工作分叉：

```json
{
  "worktree": {
    "baseRef": "head"
  }
}
```

### 从拉取请求分叉

要从特定的拉取请求或合并请求分叉，把以 `#` 为前缀的编号、GitHub 拉取请求 URL 或 GitLab 合并请求 URL（例如 `https://gitlab.com/group/repo/-/merge_requests/123`）传给 `--worktree`。Claude Code 从 `origin` 获取该变更的头提交，并在 `.claude/worktrees/pr-<number>` 创建工作树。给参数加引号，以免 shell 把 `#` 当作注释开头：

```bash
claude --worktree "#1234"
```

Claude Code 忽略你传入的 URL 中的主机和仓库，并根据 `origin` 的主机选择获取路径：

* **github.com**：获取 `pull/<number>/head`
* **gitlab.com**：获取 `merge-requests/<number>/head`
* **GitHub Enterprise、自管理的 GitLab 或任何其他主机**：拉取请求 URL 使用 `pull/`，合并请求 URL 使用 `merge-requests/`，`#` 编号则使用两者中存在的那个。如果两者存在于不同的提交，请遵循 `Cannot use PR/MR #<number>` 消息。

该获取从不在终端等待输入。如果 git 或 ssh 会要求输入密码、密钥口令或确认新的 SSH 主机，获取会失败，Claude Code 随后退出并显示 `Error creating worktree: Failed to fetch PR/MR #<number>` 消息。`ssh-agent` 持有的密钥仍然可用，因此把密钥加载到那里，并在开始前手动运行一次 `git fetch` 以记录新主机。

### 将被 git 忽略的文件复制到工作树

工作树是一份全新的检出，因此主仓库中的 `.env` 或 `.env.local` 等未跟踪文件不会存在。要在 Claude 创建工作树时自动复制它们，请在项目根目录添加一个 `.worktreeinclude` 文件。

该文件使用 `.gitignore` 语法。只有既匹配模式又被 git 忽略的文件才会被复制，因此已跟踪的文件永远不会重复复制。

如果你写的模式以 `**/` 开头，而你想要的文件位于整个被 git 忽略的目录中，只有当该目录本身匹配该模式，或者 `**/` 之后的第一个名称是该目录路径中的某个名称时，Claude Code 才会复制它们。例如，如果你写 `**/.claude/skills/*.md`，第一个名称是 `.claude`，因此 Claude Code 会从被忽略的 `.claude/` 目录中复制匹配的文件。要从 `**/` 模式无法到达的被忽略目录中复制文件，请在模式中写出目录名：写 `vendor/**/config.json` 而不是 `**/config.json`。在 v2.1.239 之前，对于 `**/` 模式，只有当整个被忽略的目录本身匹配模式时，Claude Code 才会从该目录复制文件。

这个 `.worktreeinclude` 把两个环境文件和一份密钥配置复制到每个新工作树：

```text .worktreeinclude
.env
.env.local
config/secrets.json
```

这适用于 Claude Code 用 git 创建的每个工作树：`--worktree` 工作树、[子代理工作树](#isolate-subagents-with-worktrees)，以及[桌面应用](https://code.claude.com/docs/en/desktop.md#work-in-parallel-with-sessions)中的并行会话。使用 [`WorktreeCreate` 钩子](#non-git-version-control)时，请在钩子脚本内部复制文件。

### 复用工作树名称

如果与你传给 `--worktree` 的名称同名的工作树已经存在，Claude Code 会打开它，而不是创建新的。如果 Claude Code 停止并报错，错误包含 `belongs to a different repository` 或 `is a leftover worktree`，参见[工作树目录 `belongs to a different repository`](#belongs-to-a-different-repository)。

> [!WARNING]
>
> 如果你用 `git worktree remove` 移除工作树，之后又复用它的名称，Claude Code 会覆盖 `worktree-<name>` 分支而不检查未合并的提交。请先推送或合并它们。如果你已经丢失了提交，让 Claude 用 `git fsck --no-reflogs` 查找。

Claude Code 会在旧的顶端重新打开已有工作树，或将其重置为仓库的默认分支。该重置需要默认的 `"fresh"` [基础](#choose-the-base-branch)以及以下所有条件：

* [沙箱](https://code.claude.com/docs/en/sandboxing.md#filesystem-isolation)没有限制会话中的文件写入，且工作树和主检出的 `.claude` 设置文件都没有启用沙箱。
* 工作树没有 git 报告的未提交更改或未跟踪文件。被 git 忽略的文件不算在内。
* 它仍在 Claude Code 为它创建的分支上。
* 它没有自己的提交，或其工作已合并：其远程分支已删除，且其非合并提交已在默认分支上。

在其他情况下 Claude Code 也会跳过重置，例如无法验证工作树状态时，或名称是拉取请求或合并请求引用时。

如果你在 `"fresh"` 基础下使用沙箱，运行 `git fetch origin`，然后给 `--worktree` 传一个新名称以从最新的默认分支开始。

### 用钩子替换工作树创建

配置 [`WorktreeCreate` 钩子](https://code.claude.com/docs/en/hooks#worktreecreate)以完全替换默认的 `git worktree` 逻辑，包括把工作树放在 `.claude/worktrees/` 以外的位置。完整示例参见[非 git 版本控制](#non-git-version-control)。

## 工作树与主检出共享什么

工作树有自己的文件和分支，但它与主检出共享以下内容：

* **仓库的 `.git` 目录**：工作树中的 git 命令写入主仓库共享的 `.git` 目录。启用[沙箱](https://code.claude.com/docs/en/sandbox-reference.md#filesystem-isolation)时，`git commit` 等命令可在工作树根目录的会话中工作，`--worktree` 就是在那里启动会话的。默认情况下，[如果你在工作树的子目录中运行 `claude`，它们会因 `index.lock` 错误而失败](https://code.claude.com/docs/en/sandbox-troubleshooting#git-index-lock)。
* **插件**：在主检出中以[项目范围](https://code.claude.com/docs/en/plugins/loading.md#find-where-a-plugin-is-enabled)安装的插件也会在同一仓库的工作树中加载。
* **权限批准**：在工作树会话中为 Bash 命令选择「Yes, and don't ask again」会把规则保存到主检出的 `.claude/settings.local.json`。该规则适用于主检出和该仓库的其他每个工作树，并且在移除工作树后仍然存在。

  在 Windows 上以及 Claude Code [不使用仓库根目录](https://code.claude.com/docs/en/settings.md#where-claude-code-looks-for-each-file)的其他情况下，规则会留在该工作树中。参见[批准保存在哪里](https://code.claude.com/docs/en/permissions.md#permission-system)。
* **未跟踪的 skills、agents 和 commands**：当工作树检出在其根目录没有 `.claude/skills` 目录时（例如因为你的 `.claude/skills` 被 git 忽略），Claude Code 会在工作树会话中加载主检出的[项目 skills](https://code.claude.com/docs/en/skills.md#where-skills-live)。在拥有自己 `.claude/skills` 目录的工作树中，只加载那一份副本。

  同样的透读（read-through）适用于 `.claude/agents` 和 `.claude/commands`。对于 skills，透读需要 Claude Code v2.1.277 或更高版本。

无论你是用 `--worktree` 还是用 `git worktree add` 创建工作树，以上都适用。

在你从[桌面应用](https://code.claude.com/docs/en/desktop.md#run-a-session-in-its-own-worktree)启动的工作树会话中，Claude Code 从主检出根目录读取项目配置，如设置、钩子、skills、agents、commands 和 [`.mcp.json`](https://code.claude.com/docs/en/mcp#project-scope) 服务器。钩子命令在该根目录运行，`${CLAUDE_PROJECT_DIR}` 指向它。要访问 Claude 正在处理的文件，从钩子的 [`cwd` 输入字段](https://code.claude.com/docs/en/hooks#common-input-fields)读取工作树路径。`CLAUDE.md` 文件和 `.claude/rules/` 仍从工作树加载。

## 手动管理工作树

当你需要检出特定的现有分支，或把工作树放在仓库之外时，直接用 Git 创建工作树。

在新分支上创建工作树：

```bash
git worktree add ../project-feature-a -b feature-a
```

从现有分支创建工作树，把 `fix-issue-456` 替换为你仓库中已存在的分支：

```bash
git worktree add ../project-bugfix fix-issue-456
```

在工作树中启动 Claude：

```bash
cd ../project-feature-a
claude
```

列出你的工作树：

```bash
git worktree list
```

用完后移除：

```bash
git worktree remove ../project-feature-a
```

完整的命令参考参见 [Git 工作树文档](https://git-scm.com/docs/git-worktree)。

## 非 git 版本控制

工作树隔离默认使用 git。对于 SVN、Perforce、Mercurial 或其他系统，配置 [`WorktreeCreate` 和 `WorktreeRemove` 钩子](https://code.claude.com/docs/en/hooks#worktreecreate)以提供自定义的创建和清理逻辑。由于钩子替换了默认的 git 行为，使用 `--worktree` 时不会处理 [`.worktreeinclude`](#copy-gitignored-files-into-worktrees)。请改为在钩子脚本内部复制任何本地配置文件。

这个 `WorktreeCreate` 钩子用 `jq` 从 stdin 的 JSON 中读取工作树名称，检出全新的 SVN 工作副本，并打印目录路径，以便 Claude Code 将其用作会话的工作目录。将配置添加到你的 [`settings.json`](https://code.claude.com/docs/en/settings#where-settings-live)：

```json
{
  "hooks": {
    "WorktreeCreate": [
      {
        "hooks": [
          {
            "type": "command",
            "command": "bash -c 'NAME=$(jq -r .name); DIR=\"$HOME/.claude/worktrees/$NAME\"; svn checkout https://svn.example.com/repo/trunk \"$DIR\" >&2 && echo \"$DIR\"'"
          }
        ]
      }
    ]
  }
}
```

将它和 `WorktreeRemove` 钩子配对，以便在会话结束时清理。输入模式和移除示例参见[钩子参考](https://code.claude.com/docs/en/hooks.md#worktreecreate)。

`WorktreeCreate` 钩子还让你可以在 git 仓库之外运行 [`/batch`](https://code.claude.com/docs/en/commands#all-commands)。此时每个 `/batch` 子代理用你项目的版本控制命令发布其变更，并且当它无法打开拉取请求时，改为报告它发布了什么。在 git 仓库之外运行 `/batch` 需要 Claude Code v2.1.281 或更高版本。

## 故障排查

当 Claude Code 创建工作树、在启动时进入工作树，或将恢复的会话送回工作树时，会报告以下错误。

### Claude Code 在启动时无法进入工作树

当 Claude Code 在启动时无法进入工作树目录，它会打印指明路径的错误并以代码 1 退出。当 [`WorktreeCreate` 钩子](https://code.claude.com/docs/en/hooks#worktreecreate)打印的不是它创建的目录，或该目录在设置后被删除时，可能发生这种情况。

### 在符号链接路径上创建工作树失败

当 `.claude`、`.claude/worktrees` 或工作树目录本身是符号链接时，Claude Code 拒绝创建工作树，错误会指明符号链接的路径。移除符号链接并重试。在 v2.1.212 之前，如果仓库已在其中一个路径包含已提交的符号链接，创建工作树会跟随该链接，并可能在仓库之外创建文件。

### Claude Code 创建的工作树内容是被替换对象的原始内容

如果你的仓库使用 [`git replace`](https://git-scm.com/docs/git-replace)，Claude Code 创建的工作树中的文件保存的是原始对象的内容，而不是你的 `refs/replace/` 条目所指定的替换内容。Claude Code 使用 `GIT_NO_REPLACE_OBJECTS=1` 运行检出工作树文件的 git 命令，忽略你为该变量导出的任何值。

要获得替换后的内容，[自己创建工作树](#manage-worktrees-manually)（用 `git worktree add`）并在其中启动 Claude Code。

### Git LFS 文件在 Claude Code 创建的工作树中是指针文件

如果你用 `git lfs install --local` 设置 [Git LFS](https://git-lfs.com)，Claude Code 创建的工作树包含 LFS 指针文件而不是真实文件。`--local` 标志把 LFS 过滤器写入仓库自己的 `.git/config`，而不是你的全局 git 配置。普通的 `git lfs install` 写入全局配置，不受影响。这同样适用于在仓库自己的配置中定义的任何其他[过滤器驱动](https://git-scm.com/docs/gitattributes)。

Claude Code 在创建工作树时跳过仓库自己的过滤器驱动，因为过滤器驱动是一个 shell 命令，任何能写入仓库的东西（包括 Claude）都可能在那里放入一个。在 v2.1.247 之前，Claude Code 在创建工作树期间会运行这些驱动。

要获得真实文件，在工作树内运行 `git lfs pull`。

创建工作树可能因以下错误失败，每个都有对应的修复方法：

* **`Could not read the repository git config to neutralize filter drivers`**：Claude Code 无法读取仓库的 `.git/config`，例如因为权限问题。修复后重试。
* **`The repository git config defines a filter driver whose name cannot be neutralized (contains "=" or a newline)`**：在 `.git/config` 中重命名或移除该过滤器驱动并重试。
* **`The repository git config has a conditional include (includeIf)`**：把 `.git/config` 中 `includeIf` 引入的设置直接移到该文件中，移除 `includeIf`，然后重试。全局 git 配置中的 `includeIf` 不会触发此错误。
* **`Git was not run: the repository's own git config sets <key>`**：消息指明一个把 Git LFS 指向要运行程序的键，例如 `lfs.customtransfer.<name>.path` 或 `lfs.standalonetransferagent`。如果该设置是你自己的，把它移到全局 git 配置。如果你不认识它，请从仓库的 git 配置中移除，因为你不信任的工具或检出可能写入了它。该键从仓库配置中消失后重试。

### 在部分克隆中创建工作树失败

包含 `This repository is a partial clone` 的错误意味着 Claude Code 无法获取工作树起始提交所需的每个 git 对象。执行消息中那句话里（以 `try again` 结尾）所说的步骤。然后在你执行该步骤的 shell 中重试：运行 `claude --worktree`，或在那里启动 `claude` 并再次询问。

### `Can only use --worktree in a git repository`

此错误意味着你在不是 git 检出的目录中传入了 `--worktree`，且没有生效的 [`WorktreeCreate` 钩子](#non-git-version-control)。

* 在没有版本控制的文件夹中，在那里运行 `git init`，创建第一个提交，然后重试。
* 在其他版本控制系统的检出中，设置消息建议的钩子。
* 要在该目录中直接工作，不带 `--worktree` 启动 Claude。

### 工作树目录 `belongs to a different repository`

`belongs to a different repository` 和 `is a leftover worktree` 这两个错误都意味着 git 把你传入的工作树名称对应的目录关联到了另一个位置。这在复制或移动项目后可能发生。

传入不同的工作树名称。如果该目录没有要保留的工作，且你没有复制或移动项目，则可以删除该目录并重试相同名称。在复制或移动之后，重试相同名称可能会失败并报 `is already checked out` 错误。

### Claude Code 拒绝使用工作树

以 `Refusing to use <path> as an isolation worktree` 开头的错误意味着 Claude Code 在把该目录采纳为会话或子代理的隔离检出之前检查了它的 git 身份，并拒绝了它。无论 Claude Code 是在创建工作树、进入已有工作树，还是复用之前运行的工作树，都会运行该检查。

大多数情况下，消息的其余部分会说明该目录的 git 元数据解析进了主检出：例如它的 `.git` 文件指向主仓库自己的 `.git` 目录，或 git 通过 `core.worktree` 重定向把它的工作树解析为主检出。从这样的目录执行 `git reset --hard` 这样的普通 git 命令会作用于主检出而不是工作树。当目录有一个无法读取的 `.git` 条目时，Claude Code 也会拒绝，而不是假定工作树是安全的。

完全没有 git 元数据的目录（例如你的 [`WorktreeCreate` 钩子](#non-git-version-control)创建的目录）只有不在任何 git 仓库内时才能通过检查。如果钩子在某个仓库内创建目录，git 会把它解析到该仓库的检出，Claude Code 会以 `git resolves its working tree to` 消息拒绝它，因此请让钩子在任何仓库之外创建目录。

Claude Code 会让被拒绝的目录留在原处，因为它可能保存着工作。无论消息跟在 `Refusing to use <path>` 之后，还是出现在[恢复消息](#the-session-resumes-outside-its-worktree)中，请将消息与对应的恢复方法匹配；某些结尾只出现在恢复消息中：

* **说 `launch from the parent checkout` 或 `Run the resume from the project checkout`**：你从工作树内部启动了 Claude Code。请改为从主检出启动；工作树无需重新创建。
* **说 `it cannot be resumed or re-entered`**：此会话无法从你启动的位置为工作树担保。请重新创建它；该目录及其工作仍保留在磁盘上供手动恢复，当工作树有父检出时，从那里恢复也可以。
* **说 `it contains the protected checkout`**：被拒绝的目录是你主检出的父目录，例如你的主目录。不要删除它。更改工作树路径，例如你的 `WorktreeCreate` 钩子返回的路径或 `EnterWorktree` 目标，使工作树不包含该检出。
* **说 `the protected checkout <path> has a .git entry that could not be examined` 或 `has git metadata that could not be resolved`**：问题在主检出的 git 元数据，不在工作树。不要删除工作树，并忽略消息末尾建议重新创建的提示，它不适用于这两个结尾。修复主检出，例如权限问题或对其 `.git` 的 git `dubious ownership` 拒绝，然后重试。

  在 v2.1.302 之前，使用 git 2.56 或更高版本时，当 `the protected checkout` 后的 `<path>` 含有一个游离的 `.git` 文件时，也会出现 `could not be resolved` 结尾。这里的游离是指该文件 `gitdir:` 行上的路径不指向有效的 git 仓库。要恢复，[更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code)并重试。当该 `gitdir:` 路径不再存在时，你也可以删除 `.git` 文件并重试。
* **说 `its recorded path`**：如果你无法打开该路径上的文件夹，恢复对它的访问。否则在本地路径重新创建工作树。Claude Code 不会恢复到网络路径上的工作树。
* **任何其他结尾**：消息会指明问题及其修复方法，例如移除 `core.worktree` 重定向或重新创建工作树；照做即可。在删除一个消息说其 git 身份无法验证的目录之前，先解决所指出的原因，例如工作树路径中的符号链接或 git 本身无法运行，因为该目录可能是健康的。当你确实要重新创建时，先从旧目录中抢救需要的任何更改；它会留在磁盘上。

### 会话在工作树之外恢复

当你交互式地恢复会话而 Claude Code 无法将其送回工作树时，Claude Code 会用以下消息之一说明。当 Claude Code 清除工作树绑定时，它会在会话对话记录中记录此次清除。如果你[抑制对话记录写入](https://code.claude.com/docs/en/sessions.md#where-transcripts-are-stored)，消息会改为说明绑定无法清除，且 Claude Code 将在之后恢复时重新检查工作树。

| 消息开头 | 发生了什么以及该怎么做 |
| :- | :- |
| `Your worktree <path> no longer exists` | 工作树目录已被移除。会话在当前目录中无隔离地继续，Claude Code 清除工作树绑定。无需操作。 |
| `Could not verify your worktree <path> this time` | Claude Code 无法验证工作树，通常是暂时原因；绑定保留，会话在当前目录中无隔离地继续。再次恢复以重试；如果持续发生，在新的会话中进入该工作树，并对照 [Claude Code 拒绝使用工作树](#claude-code-refuses-to-use-a-worktree)下的拒绝消息匹配，该消息可能指明主检出的元数据而不是工作树的。 |
| `Did not re-enter your worktree <path>` | Claude Code 因不安全而拒绝该工作树绑定；它清除绑定，会话无隔离地继续。消息包含具体的拒绝原因：在 [Claude Code 拒绝使用工作树](#claude-code-refuses-to-use-a-worktree)下与之匹配，因为某些拒绝的修复是重新创建，而另一些是更改路径。 |
| `Could not re-enter your worktree <path>` | Claude Code 无法从你启动的位置为工作树担保，最常见的原因是你从工作树内部启动；绑定保留。消息其余部分指明修复方法；在 [Claude Code 拒绝使用工作树](#claude-code-refuses-to-use-a-worktree)下与之匹配。 |

在带 `-p` 的[非交互模式](https://code.claude.com/docs/en/headless.md)下，以及在 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/sessions.md) 运行的恢复中，除了工作树不存在的情况，Claude Code 对每次拒绝都会用 stderr 错误停止恢复，而不是无隔离地继续。

使用 `--output-format stream-json` 时，拒绝也会以 stdout 上的 `result` 消息到达，其 subtype 为 `error_during_execution`，其 `errors` 数组携带相同的文本，因此 Agent SDK 应用能收到原因，而不只是非零退出。在 v2.1.260 之前，工作树恢复拒绝不会产生 `result` 消息。

这些消息的形状与表中的交互式消息不同：

* `Error: cannot resume into worktree <path>: ...This session was not started.` 对应表中显示为 `Did not re-enter` 的拒绝。Claude Code 在退出前清除工作树绑定，错误也会说明这一点；下次你恢复对话时，会话在当前目录中继续，没有工作树隔离。在 v2.1.260 之前，Claude Code 不写入已清除的绑定，因此每次重试同一恢复都会以同样的错误失败。

  如果你[抑制对话记录写入](https://code.claude.com/docs/en/sessions.md#where-transcripts-are-stored)，清除无法保存。此时错误会说同一命令会再次被拒绝，并指明 `--fork-session` 和开始新对话作为在没有工作树的情况下继续的方法。
* `Error: could not verify worktree <path> for this resume, so the resume was aborted...` 对应 `Could not verify`
* `Error: ...The worktree binding is kept.` 对应 `Could not re-enter`
* `Notice: the worktree <path> for this session no longer exists...` 对应工作树不存在；Claude Code 打印它并继续会话，与交互式恢复一样

每个错误中嵌入的拒绝结尾与交互式通知共享，因此仍可在 [Claude Code 拒绝使用工作树](#claude-code-refuses-to-use-a-worktree)下匹配其条目。

在 stream-json 结果中，[`startup_failure_reason`](https://code.claude.com/docs/en/agent-sdk/typescript#startup_failure_reason)对于 `could not verify worktree` 错误为 `worktree_unverified`，对于 `cannot resume into worktree` 和 `The worktree binding is kept` 错误为 `worktree_resume_refused`。应用可以根据它分支处理，而不是匹配错误文本。在 v2.1.274 之前，结果不携带 `startup_failure_reason` 字段。

## 另见

工作树处理文件隔离。以下相关页面介绍如何把工作委派到那些隔离的检出中、在它们之间传递发现，以及在创建的会话之间切换：

* [子代理](https://code.claude.com/docs/en/sub-agents.md)：把工作委派给会话内隔离的智能体
* [跨会话消息传递](https://code.claude.com/docs/en/cross-session-messaging.md)：让工作树中的会话互相传递发现
* [智能体团队](https://code.claude.com/docs/en/agent-teams.md)：自动协调多个 Claude 会话
* [管理会话](https://code.claude.com/docs/en/sessions.md)：命名、恢复和切换对话
* [在自己的工作树中运行桌面会话](https://code.claude.com/docs/en/desktop.md#run-a-session-in-its-own-worktree)：桌面应用中由工作树支持的会话
