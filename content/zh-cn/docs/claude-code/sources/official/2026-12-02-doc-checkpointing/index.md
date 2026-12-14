---
title: "检查点（Checkpointing）"
linkTitle: "检查点"
date: 2026-12-02
originalTitle: "Checkpointing"
sourceUrl: "https://code.claude.com/docs/en/checkpointing"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [功能更新, 上下文工程, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：Claude Code 自动跟踪文件编辑工具所做的修改：每个开启一个 turn 的提示创建一个检查点，会话内保留最近 100 个检查点的文件快照，检查点随对话保存，恢复会话后仍可 /rewind。快照默认在会话最后一次保存约 30 天后由清理机制删除，可通过 cleanupPeriodDays 调整。/rewind（或连按两次 Esc）提供恢复代码和对话、仅恢复对话、仅恢复代码、从此处总结、总结到此处等选项，总结类似定向的 /compact。局限：只由 Bash 命令改动的文件不被跟踪，subagent 的编辑通常不被恢复，符号链接和硬链接不恢复，外部改动可能被覆盖；检查点不能替代 Git 等版本控制。

**保留理由**：说明 Claude Code 如何以文件快照实现会话级撤销，及其与上下文压缩、subagent、Bash 的边界。

---

检查点（Checkpointing）

> 跟踪、回退并总结 Claude 的编辑与对话，以管理会话状态。

Claude Code 会在你工作时自动跟踪 Claude 对文件的编辑。要撤销编辑，在会话中运行 `/rewind` 或它的别名 `/undo`，打开[回退菜单](#rewind-and-summarize)。

## 检查点如何工作

检查点是 Claude 所编辑文件的还原点。

### 自动跟踪

Claude Code 跟踪其文件编辑工具所做的更改：

* 你发送的每个开启一个 turn 的提示都会创建一个新检查点
* Claude Code 在一个会话中保留最近 100 个检查点的文件快照。丢弃较旧的检查点时，会删除不再被任何剩余检查点引用的快照文件，但每个文件的第一个快照除外。
* Claude Code 把检查点与对话一起保存，所以恢复会话后你仍可运行 `/rewind`
* Claude Code 在[保留清理](https://code.claude.com/docs/en/claude-directory.md#cleaned-up-automatically)中删除一个会话的文件快照，默认在会话最后一次保存快照约 30 天后进行。回退到快照已不存在的检查点时，可能会以 [`No files were restored`](https://code.claude.com/docs/en/errors#no-files-were-restored) 失败。要让快照保留更久，请设置 [`cleanupPeriodDays`](https://code.claude.com/docs/en/settings-reference#cleanupperioddays)。

### 回退与总结

运行 `/rewind`，或在提示输入框为空时连按两次 `Esc`，打开回退菜单。

> [!NOTE]
>
> 在 [vim 模式](https://code.claude.com/docs/en/interactive-mode.md#vim-editor-mode)下，从 NORMAL 模式连按两次 `Esc`。在 vim 模式之外，如果提示输入框里有文字，连按两次 `Esc` 会清空文字而不是打开菜单。被清空的文字会保存到输入历史，因此在回退菜单中操作完之后按 `Up` 即可找回。

回退菜单列出你在会话期间发送过的提示。选择你想操作的时间点，然后选择一个操作：

* **Restore code and conversation**（恢复代码和对话）：把代码和对话都还原到该时间点
* **Restore conversation**（恢复对话）：回退到那条消息，同时保留当前代码
* **Restore code**（恢复代码）：还原文件更改，同时保留对话
* **Summarize from here**（从此处总结）：把从该时间点往后的对话压缩成摘要，释放上下文窗口空间
* **Summarize up to here**（总结到此处）：把该时间点之前的对话压缩成摘要，保留后面的消息不变
* **Never mind**（算了）：返回消息列表，不做任何更改

两个恢复代码的选项只在所选检查点有可还原的受跟踪文件更改时出现。

恢复对话或选择「从此处总结」后，所选消息的原始提示会还原到输入框中，供你重新发送或编辑。

选择「总结到此处」后，你会停留在对话末尾，输入框为空。使用任一种总结选项时，被压缩消息所在的对话位置会出现一个 **Summarized conversation**（已总结对话）标记。

#### 若在下次发送提示前退出，回退过的消息可能重新出现

要再次移除这些返回的消息，在会话中运行 `/rewind`，选择同一个提示，然后选 **Restore conversation**。退出前先给 Claude 发一个提示，因为 Claude Code 会把回退后的对话与这条提示一起保存。你恢复的文件保持回退后的状态。

#### 回退到已清空对话之前

如果你在同一个 Claude Code 进程里更早运行过 `/clear`，回退菜单会在列表顶部多出一个条目，标签为 `/resume <session-id> (previous session)`。选择它可恢复 `/clear` 运行之前活跃的对话。该条目在你退出 Claude Code 或恢复另一个会话之前一直可用。

#### 引导摘要

总结不会更改磁盘上的文件，原始消息也仍留在会话转录中，因此 Claude 仍可引用其中的细节。要引导摘要关注的内容，用方向键高亮某个 **Summarize** 选项，在显示为 **add context (optional)**（添加上下文（可选））的那一行输入指示，然后按 `Enter`。用数字键选择该选项则会立即总结，不附指示。

> [!NOTE]
>
> 总结让你留在同一会话中并压缩上下文，类似定向的 `/compact`。要在保持原会话完整的同时分出去尝试另一种做法，请改用 [`/branch`](https://code.claude.com/docs/en/sessions#branch-a-session) 或 `claude --continue --fork-session`。

## 常见用例

检查点在以下情况下特别有用：

* **探索可选方案**：尝试不同的实现方式而不丢失起点
* **从错误中恢复**：快速撤销引入 bug 或破坏功能的更改
* **迭代功能**：在知道可以还原到可用状态的前提下试验各种变体
* **释放上下文空间**：从中间点往后总结一次冗长的调试会话，同时保持最初的指示不变

## 局限

### Bash 命令的更改不被跟踪

一旦 Claude 在你的对话中用其文件编辑工具编辑过某个文件，`/rewind` 就会撤销之后 Bash 命令对该文件所做的更改。只被 Bash 命令更改的文件不会被跟踪，保持原状。要还原它，请使用版本控制，例如 Git。

在每个提示下，回退菜单会统计对 Claude 已经编辑过的文件的更改，无论更改是谁做的。在某个提示中，如果 shell 命令更改了这样的文件，该提示也会列出文件更改。

### 子智能体的编辑不被恢复

[子智能体](https://code.claude.com/docs/en/sub-agents.md)会用 Claude 的文件编辑工具做编辑，但 Claude Code 通常不会把这些编辑记入你会话的检查点。回退是否恢复它们取决于子智能体的运行方式：

* **前台分叉技能**：在前台运行的[带 `context: fork` 的技能](https://code.claude.com/docs/en/skills#run-skills-in-a-subagent)会在你自己的 turn 中编辑工作树，因此回退会照常恢复其编辑。设置 `background: false` 可让分叉在前台运行；少数情况见[技能页所列](https://code.claude.com/docs/en/skills.md#run-skills-in-a-subagent)，无论该设置如何都会在那里运行。
* **任何其他子智能体**：回退只会恢复 Claude 已在你的对话中编辑过的文件。子智能体对其他文件的编辑会保留，请用版本控制（例如 Git）还原。这包括在后台运行的分叉技能（默认情形），以及后台的 [`/code-review --fix`](https://code.claude.com/docs/en/code-review-local) 运行。

### 外部更改可能丢失

如果 Claude 在你的对话中用其文件编辑工具处理过某个文件，恢复代码可能会丢弃你或另一个会话在所选检查点之后对该文件所做的更改。恢复前请自行提交或复制该文件。Claude 的文件编辑工具没有碰过的文件保持原状。

### turn 中途发送的消息不建立检查点

在回退菜单中，你在 [Claude 仍在工作时输入](https://code.claude.com/docs/en/interactive-mode.md#queue-messages-while-claude-works)的消息可能被标为 **No code restore**（不恢复代码）。被标记的消息没有自己的[检查点](#how-checkpoints-work)。

要撤销 Claude 在那条消息之后所做的文件编辑，请选择开启该 turn 的提示，然后选 **Restore code** 或 **Restore code and conversation**。这会还原整个 turn 中 Claude 所做的文件编辑，包括你消息到达之前的那些。

### 符号链接和硬链接路径不被恢复

检查点不会回退符号链接或硬链接文件。当你在 `/rewind` 菜单选择 **Restore code** 或 **Restore code and conversation** 时，Claude Code 会跳过任何是符号链接或硬链接的受跟踪路径，并显示 `Restored the code, but skipped N files` 警告。被跳过的文件保持当前内容。要撤销会话对其中某个文件的更改，请让 Claude 反向编辑，或自己编辑该文件。dotfile 管理器符号链接进项目的配置文件，以及 pnpm 硬链接到位的文件，都属于这一类。

要查看某次恢复跳过了哪些路径，请在恢复前用 `/debug` 打开调试日志：位于 `~/.claude/debug/<session-id>.txt` 的调试日志会列出每个被跳过的路径。关于所有跳过原因和恢复步骤，见[错误参考中的跳过文件条目](https://code.claude.com/docs/en/errors.md#restored-the-code-but-skipped-files)。

### 不能替代版本控制

检查点是为快速的会话级恢复设计的。要获得永久的版本历史和协作能力，请继续使用版本控制（例如 Git）来做提交、分支和长期历史记录。

## 另见

* [交互模式](https://code.claude.com/docs/en/interactive-mode.md) - 键盘快捷键与会话控制
* [命令](https://code.claude.com/docs/en/commands.md) - 用 `/rewind` 访问检查点
* [CLI 参考](https://code.claude.com/docs/en/cli-reference.md) - 命令行选项
