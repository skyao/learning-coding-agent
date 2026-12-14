---
title: "Codex 文档：代码评审"
linkTitle: "代码评审"
date: 2026-12-04
originalTitle: "Code review"
sourceUrl: "https://learn.chatgpt.com/docs/code-review"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [协作流程, 产品形态]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：ChatGPT 或 Codex 可用于理解代码变更、排查潜在问题和准备评审反馈。Code Review 插件展示 pull request 的描述、变更文件、评论和检查结果；GitHub 代码评审已正式可用，GitLab merge request 支持处于预览，配置后 Codex 还能在用户打开前自动评审 GitHub PR，也可用 `@codex review` 触发。本地变更用内置 `/review` 命令评审，可选择对比基准分支、未提交变更、指定提交或自定义指令，Codex 只报告按优先级排序的发现而不改动工作区。桌面应用的评审面板支持行内评论，以及按整个 diff、文件、hunk 三级 stage、unstage 或 revert，并可在设置中写入评审指令。

**保留理由**：官方对 PR 评审与本地 `/review` 在各客户端上的工作方式的完整说明，是协作流程中代码评审环节的依据。

---

代码评审

用 ChatGPT 或 Codex 理解代码变更、排查潜在问题，并准备评审反馈。

<ContentModeSwitch group="codex-surface" ids="app,web">

## Pull request 评审

代码评审（Code Review）插件展示一个 pull request 的描述、变更文件、评论和检查。用它可以在批准之前排查潜在问题。

GitHub 代码评审已正式可用。代码评审中的 GitLab merge request 支持处于预览阶段。要用 `@codex review` 从 GitLab 触发云端评审，或启用自动 merge request 评审，见[用 Codex 评审 GitLab merge request](https://learn.chatgpt.com/docs/third-party/gitlab)。

关于由仓库触发的评审，见 [GitHub 集成指南](https://learn.chatgpt.com/docs/third-party/github)和 [Codex Cloud（旧版）环境设置](https://learn.chatgpt.com/docs/environments/cloud-environment)。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

桌面应用包含代码评审。你可以从已安装的插件中把它固定到应用侧边栏。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web">

### 查看一个 pull request

1. 从侧边栏打开 **Code Review**。
2. 出现提示时连接你的源账户。请使用对你想评审的仓库有访问权限的账户。
3. 从侧边栏选择一个 pull request，或者在搜索框中输入它的链接。
4. 阅读 **Summary**，查看描述、动态、评论和检查。打开 **Changes**，在 diff 旁边查看变更文件和评论。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

### 找到需要关注的评审

用你的个人收件箱查找各仓库的 GitHub pull request。选择 **Assigned to me** 查看请求你做的评审，选择 **Assigned to my team** 查看请求你团队做的评审，或者选择 **Authored by me** 回到你自己的变更。查看评审状态，然后打开 pull request 检查反馈和检查结果。

以后想回到某个评审，选择它工具栏上的图钉。这个 pull request 会出现在侧边栏的 **Pinned** 下。

### 检查变更文件和相关 pull request

在 **Changes** 中，评审完一个文件后选择 **Mark as viewed**。再次选择该控件可清除标记。已查看标记只对当前显示的修订版本生效。

对于拆分在多个相互依赖的 pull request 中的变更，用 **Summary** 中的 **Stack** 打开相关的 pull request，查看它的 diff、评论和检查。当代码评审发现一组未关闭的 pull request 堆叠时，这个区域会出现。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web">

### 阅读自动云端评审

在启用 ChatGPT Codex connector、配置所需的仓库权限并开启自动评审后，Codex 可以在你打开一个 GitHub pull request 之前就评审它。评论会出现在 GitHub 上，也会出现在代码评审中。

云端评审不需要你创建或管理云环境。关于连接要求、仓库设置以及用 `@codex review` 触发的评审，见[在 GitHub 中使用 Codex](https://learn.chatgpt.com/docs/third-party/github)。

把评审发现与 diff 对照检查。自动云端评审与你在 pull request 的对话中发起的评审是分开的。

### 就变更提问

在 pull request 的对话中，描述预期行为，并让 Codex 解释或调查这次变更。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

选择 **Review with Codex** 在一个新对话中开始评审。如果你正在现有对话旁边查看这个 pull request，就用那个对话来询问变更。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web">

用已安装的技能和已连接的源，把团队的评审指南或设计文档交给 Codex。让它总结变更并解释风险，然后核实它引用的上下文和代码。

例如，一个 pull request 给问题看板添加了 **Open** 和 **Closed** 过滤器。你期望 **All** 保持为默认选项，并且在没有匹配的问题时显示空状态：

```text
Walk me through this pull request. Focus on the default filter and what
happens when there are no matching issues. All should remain the default.
```

（译注：意为「带我过一遍这个 pull request。重点看默认过滤器，以及没有匹配问题时会发生什么。All 应该保持为默认值。」）

要求给出证据：

```text
Show me the code path and tests for the no-matches case. Explain what is
covered and what still needs verification.
```

（译注：意为「给我看无匹配情况下的代码路径和测试。说明哪些已覆盖，哪些还需要验证。」）

把所引用的 diff 和测试与预期行为对照检查。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

选择一条评审发现，在 **Changes** 中查看它的解释和相关行。在判断它需要修复之前，先对照最新的 diff、预期行为和测试。用评审对话停止正在运行的评审。

### 自定义你的评审

选择 **Review with Codex** 旁边的 **Review instructions** 齿轮。你也可以在 **Settings** > **Code Review** 中编辑这些指令。

给 Codex 一套适用于你所有评审的标准和报告格式，例如：

```text
Start with a short summary. Prioritize behavior changes, data loss, and
missing edge-case tests. For each finding, explain the triggering input,
expected behavior, and actual behavior. Use our team's concise review style.
```

（译注：意为「先给一段简短总结。优先关注行为变化、数据丢失和缺失的边界情况测试。对每条发现，说明触发输入、预期行为和实际行为。使用我们团队简洁的评审风格。」）

这些指令适用于你跨仓库用 **Review with Codex** 发起的评审。评审运行期间的修改会应用到你的下一次评审。与某一次变更相关的具体问题，用 pull request 的对话来问。

你也可以选择 **Comic book**、**Visualization** 或 **PDF**，添加一条建议的指令，用来以该格式解释变更。按需编辑文本，然后选择 **Save** 或 **Run review**。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web">

### 分享反馈并跟进

在对话中评审一个 pull request 不会发布评论、批准或合并它。由你选择分享哪些发现。

确认某个疑虑后，让 Codex 帮你准备一条评审批注：

```text
Using the team review guidelines we discussed, draft a comment describing
the no-matches behavior we verified, what should happen instead, and the test
that would cover it. Keep the comment as a draft.
```

（译注：意为「用我们讨论过的团队评审指南，起草一条评论，描述我们验证过的无匹配行为、正确的行为应该是什么，以及能覆盖它的测试。评论先保留为草稿。」）

发布之前，检查草稿引用的文件和行号。在准备好之前，把草稿留在对话里：在 **Summary** 或 **Changes** 中发布，会立即把评论发送给源提供方，而不会等待 **Submit review**。

用 **Submit review** 选择 **Comment**、**Approve** 或 **Request changes**，把你的评审发送给源提供方。提交前检查所选的结论和评审评论。

如果你是作者，回到你的 pull request，让 Codex 处理具体的反馈。检查产生的变更并运行相关测试。在批准或合并之前，检查最新的修订版本、检查结果和尚未处理的反馈。

代码评审不支持编辑带附件的 pull request 描述。请在 GitHub 中打开该 pull request 来编辑这些描述。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

### 在对话中继续

当 **Summary** 显示 **Threads** 时，选择一个关联的对话，回到那段会话。这些是你与该 pull request 关联的对话。

在 Codex 中，对一个未关闭的 pull request 在 **Checks** 中选择 **Fix**，把失败的检查附加到对话中。这会准备好一条消息但不发送。检查或补充你的提示词，然后发送，让 Codex 去调查。推送修复之前，检查产生的变更并重新运行相关测试。

可用的诊断取决于检查提供方。对于第三方 CI，Codex 可以使用上报给 GitHub 的状态和输出。

</ContentModeSwitch>

<a id="start-a-review"></a>

## 评审本地变更

Codex 内置的 `/review` 命令评审你 Git 检出中的变更，而代码评审插件处理 pull request。
选择你使用的客户端，查看对应的步骤。

<ContentModeSwitch group="codex-surface" id="web">

在 ChatGPT Work 中，上传你想评审的代码，或者通过已安装的源[插件](https://learn.chatgpt.com/docs/plugins)让它可用。在你的提示词中指明 pull request、分支、提交、文件和评审标准。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

### 在应用中评审

打开评审面板，理解改了什么、给出针对具体行的反馈，并决定要暂存、还原、提交或推送什么。

要让 Codex 评审变更，在输入框中输入 `/review`。选择 **Review against a base branch** 或 **Review uncommitted changes**。Codex 会给出按优先级排序的发现，而不改动你的工作区。

评审面板要求项目位于一个 Git 仓库中。如果你的项目还不是 Git 仓库，应用会提示你创建一个。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

输入 `/review` 打开 CLI 的评审预设。Codex 会启动一个专门的评审者，读取选中的 diff 并给出按优先级排序、可操作的发现，而不改动你的工作区。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

在 IDE 扩展的输入框中输入 `/review`。选择 **Review against a base branch** 或 **Review uncommitted changes**。Codex 会给出按优先级排序的发现，而不改动你的工作区。

只有当打开的项目位于 Git 仓库中时，`/review` 命令才会出现。

</ContentModeSwitch>

## 选择评审范围

<ContentModeSwitch group="codex-surface" id="web">

在你的提示词中指明要检查的 pull request、分支、提交或文件。要评审无法通过已安装的源插件获取的本地文件，请把它们上传到对话中。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

### 它显示哪些变更

评审面板反映的是你 Git 仓库的状态，而不只是 Codex 编辑过的内容。它包括 Codex 做的变更、你自己做的变更，以及仓库中其他任何未提交的变更。

默认情况下，评审面板显示 **Unstaged** 变更。用 **Staged** 查看 Git 索引，用 **Commit** 查看选定的提交，用 **Branch** 查看与基准分支之间的 diff，或者用 **Last turn** 查看最近一轮助手的输出。

### 评审多个仓库

当[一个本地项目包含多个文件夹](https://learn.chatgpt.com/docs/projects#use-local-projects-for-folders-and-codebases)且这些文件夹由不同的 Git 仓库支撑时，评审面板可以显示每个仓库的变更。打开评审页眉中的仓库选择器，就能在不离开当前评审面板的情况下检查另一个仓库，查看新增或删除的行。

选择 **Last turn** 可查看助手在所有附加仓库中的最新变更。该视图中仓库选择器显示 **All repos**。其他评审范围，例如 **Unstaged**、**Staged** 和 **Branch**，适用于你选定的那个仓库。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

选择以下 `/review` 范围之一：

- **Review against a base branch** 找到合并基点，并评审你的分支 diff。
- **Review uncommitted changes** 包含已暂存、未暂存和未跟踪的文件。
- **Review a commit** 评审选定提交的确切变更集。
- **Custom review instructions** 让评审聚焦于你提供的标准。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

选择以下 `/review` 范围之一：

- **Review against a base branch** 把你当前分支与你选择的一个分支进行比较。
- **Review uncommitted changes** 评审你工作区中的变更。

</ContentModeSwitch>

## 处理评审结果

<ContentModeSwitch group="codex-surface" id="web">

评审发现会出现在网页端对话中。要求给出证据、请求范围更窄的后续评审，或者让 ChatGPT 准备修订后的文件。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

### 代码评审结果

评审发现会以行内评论的形式出现在评审面板中。

评审默认在当前对话中运行。在 **Settings** > **General** > **Code review** 下，选择 **Detached** 可以开启一个单独的评审对话。见[开发者设置](https://learn.chatgpt.com/docs/developer-settings?surface=app#app-code-review)。

  

> 插图：评审面板中显示的行内代码评审评论

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

评审会作为对话记录中的一轮出现。当你希望评审使用与当前会话不同的模型时，在 `config.toml` 中设置 `review_model`。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

默认情况下，评审在当前对话中运行。当你希望 `/review` 开启一个单独的评审对话时，把 `chatgpt.reviewDelivery` 设为 `detached`。见 [IDE 扩展设置参考](https://learn.chatgpt.com/docs/developer-settings?surface=ide#ide-editor-settings-reference)。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

如果你让 ChatGPT 准备修订后的文件，对话可用的工具和工作区权限仍然适用。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

如果你让 Codex 应用它发现的问题修复，你通常的[沙箱与审批设置](https://learn.chatgpt.com/docs/sandboxing)仍然适用。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

## 使用评审面板

- 点击文件名通常会在你选定的编辑器中打开该文件。你可以在[开发者设置](https://learn.chatgpt.com/docs/developer-settings?surface=app#app-project-and-terminal-behavior)中选择默认编辑器。
- 点击文件名背景可以展开或折叠 diff。
- 按住 <kbd>Command</kbd> 的同时点击某一行，会在你选定的编辑器中打开该行。
- 如果你对某个改动满意，可以[暂存它，或者还原](#staging-and-reverting-files)你不想要的变更。

## 用行内评论给反馈

行内评论让你把反馈直接附到 diff 中的具体行上。这通常是引导 Codex 找到正确修复的最快方式。

要留下行内评论：

1. 打开评审面板。
2. 把鼠标悬停在你想要评论的那一行上。
3. 选择出现的 **+** 按钮。
4. 写下你的反馈并提交。
5. 留下反馈后，回到对话发送一条消息。

因为评论是针对具体行的，Codex 能比用笼统的指令回应得更精确。

Codex 把行内评论视为评审指导。留下评论后，再发一条后续消息把你的意图说清楚，例如：「处理这些行内评论，并保持范围最小。」

## 暂存和还原文件

评审面板包含 Git 操作，让你在提交前塑造 diff。

你可以在以下层级暂存、取消暂存或还原变更：

- **整个 diff**：使用评审页眉中的操作按钮，例如 **Stage all** 或 **Revert all**。
- **单个文件**：暂存、取消暂存或还原单个文件。
- **单个 hunk**：暂存、取消暂存或还原单个 hunk。

当你想接受部分工作时用暂存，当你想丢弃部分工作时用还原。

### 已暂存和未暂存状态

Git 可以在同一个文件中同时表示已暂存和未暂存的变更。发生这种情况时，面板可能在两个视图里都显示同一个文件。这是 Git 的正常行为。

</ContentModeSwitch>
