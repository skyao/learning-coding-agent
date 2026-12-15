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
collectedAt: 2026-12-15
tags: [协作流程, 产品形态]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：新增「Show a visual change with Capture」小节（安装 Capture 插件，在 Codex 中录制演示视频或截图并附到 PR），另有 ChatGPT Work 改为 ChatGPT 的措辞更新；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：页面在 PR 评审部分新增 **Show a visual change with Capture**：从 **Plugins** 安装 Capture 后，可在 Codex 对话中描述项目变更并请求一段短视频或截图；也可从新建的 GitHub pull request 的 **Summary** 中选择 **Record a demo**，Codex 会安装 Capture 并开始新对话录制草稿视频。页面给出 `@Capture` 示例提示词，并提醒分享前检查视频或截图中的隐私内容，若在 pull request 中可让 Codex 将其添加进去。其余内容保持原有说明：Code Review 插件展示 PR 描述、变更文件、评论和检查，支持 GitHub 与 GitLab merge request，提供自动云端评审与本地 `/review`，评审面板支持行内评论以及按 diff、文件或 hunk 暂存、取消暂存或还原。

**保留理由**：新增 Capture 可视演示的官方入口与工作流，补充了代码评审中视频或截图辅助说明变更的能力。

---

代码评审

使用 ChatGPT 或 Codex 理解代码变更、调查潜在问题并准备评审反馈。

<ContentModeSwitch group="codex-surface" ids="app,web">

## Pull request 评审

代码评审（Code Review）插件显示 pull request 的描述、变更文件、评论和检查。用它来在批准前调查潜在问题。

GitHub 代码评审已正式可用。Code Review 中对 GitLab merge request 的支持处于预览阶段。要使用 `@codex review` 或自动 merge request 评审从 GitLab 触发云端评审，请参阅[用 Codex 评审 GitLab merge request](https://learn.chatgpt.com/docs/third-party/gitlab)。

对于由仓库触发的评审，请参阅 [GitHub 集成指南](https://learn.chatgpt.com/docs/third-party/github)和 [Codex Cloud（旧版）环境设置](https://learn.chatgpt.com/docs/environments/cloud-environment)。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

桌面应用包含 Code Review。你可以从已安装的插件中把它固定到应用侧边栏。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web">

### 查看 pull request

1. 从侧边栏打开 **Code Review**。
2. 在提示时连接你的源代码账户。使用对你要评审的仓库有访问权限的账户。
3. 从侧边栏选择一个 pull request，或在搜索框中输入其链接。
4. 阅读 **Summary** 了解描述、活动、评论和检查。打开 **Changes** 查看变更文件以及 diff 旁边的评论。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

### 用 Capture 展示可视化变更

从 **Plugins** 安装 [Capture](https://chatgpt.com/plugins/plugin_connector_1p_278dbe8efe8881918f033811c3d6c37f?open_in_app)。在 Codex 对话中，描述项目中发生了什么变更，并要求生成展示该变更的短视频或截图。

你也可以从自己创建的 GitHub pull request 开始。打开 **Summary**，如果出现 **Record a demo**，就选择它。Codex 会安装 Capture 并开始一个新对话来录制草稿视频。

```text
@Capture Record a short demo of the new filters on the issue board.
Switch from Open to Closed. Let me review the video before posting.
```

分享前检查视频或截图中是否包含隐私内容。如果你正在处理一个 pull request，可以让 Codex 把它们添加进去。

### 查找需要关注的评审

使用你的个人收件箱查找跨仓库的 GitHub pull request。选择 **Assigned to me** 查看请求你评审的内容，选择 **Assigned to my team** 查看团队请求，或选择 **Authored by me** 回到你自己的变更。查看评审状态，然后打开 pull request 检查反馈和检查结果。

要在稍后回到某个评审，选择其工具栏中的图钉。该 pull request 会出现在侧边栏的 **Pinned** 下。

### 检查变更文件和相关 pull request

在 **Changes** 中，评审完某个文件后选择 **Mark as viewed**。再次选择该控件可清除标记。已查看标记适用于所显示的修订版本。

对于拆分在相互依赖的 pull request 中的变更，使用 **Summary** 中的 **Stack** 打开相关的 pull request，并检查其 diff、评论和检查。当 Code Review 发现一组堆叠的开放 pull request 时，会显示此部分。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web">

### 阅读自动云端评审

启用 ChatGPT Codex 连接器、所需的仓库权限和自动评审后，Codex 可以在你打开 GitHub pull request 之前对其进行评审。评论会显示在 GitHub 和 Code Review 中。

云端评审不需要你创建或管理云端环境。有关连接要求、仓库设置以及用 `@codex review` 触发的评审，请参阅[在 GitHub 中使用 Codex](https://learn.chatgpt.com/docs/third-party/github)。

对照 diff 检查评审发现的问题。自动云端评审与你在 pull request 的对话中启动的评审是分开的。

### 就变更提问

在 pull request 的对话中，描述预期的行为，并让 Codex 解释或调查该变更。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

选择 **Review with Codex** 在新对话中开始评审。如果你在现有对话旁边查看该 pull request，就用那个对话来询问变更。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web">

使用已安装的 skills 和已连接的来源，把你们团队的评审指南或设计文档提供给 Codex。让它总结变更并解释风险，然后核实它引用的上下文和代码。

例如，一个 pull request 给问题看板添加了 **Open** 和 **Closed** 筛选器。你预期 **All** 保持默认，并且在没有匹配问题时显示空状态：

```text
Walk me through this pull request. Focus on the default filter and what
happens when there are no matching issues. All should remain the default.
```

要求提供证据：

```text
Show me the code path and tests for the no-matches case. Explain what is
covered and what still needs verification.
```

对照预期行为检查所引用的 diff 和测试。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

选择一条发现，在 **Changes** 中查看其解释和相关行。在判定它需要修复之前，对照最新的 diff、预期行为和测试进行检查。使用评审对话停止正在运行的评审。

### 自定义你的评审

选择 **Review with Codex** 旁边的 **Review instructions** 齿轮。你也可以在 **Settings** > **Code Review** 中编辑这些指令。

为 Codex 提供适用于你所有评审的标准和报告格式，例如：

```text
Start with a short summary. Prioritize behavior changes, data loss, and
missing edge-case tests. For each finding, explain the triggering input,
expected behavior, and actual behavior. Use our team's concise review style.
```

这些指令适用于你在各仓库中用 **Review with Codex** 启动的评审。在评审运行期间所做的更改会应用到你的下一次评审。针对某一次变更的具体问题，请使用 pull request 对话。

你还可以选择 **Comic book**、**Visualization** 或 **PDF**，添加一条建议指令来用该格式解释变更。根据需要编辑文本，然后选择 **Save** 或 **Run review**。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web">

### 分享反馈并跟进

在对话中评审 pull request 不会发布评论、批准或合并它。由你选择要分享哪些发现。

核实某个疑点后，让 Codex 帮助准备一条评审评论：

```text
Using the team review guidelines we discussed, draft a comment describing
the no-matches behavior we verified, what should happen instead, and the test
that would cover it. Keep the comment as a draft.
```

发布前检查草稿中的文件和行引用。在准备好之前把草稿留在对话中：在 **Summary** 或 **Changes** 中发布评论会立即把评论发送给源代码提供商，而不会等待 **Submit review**。

使用 **Submit review** 选择 **Comment**、**Approve** 或 **Request changes**，并把你的评审发送给源代码提供商。提交前检查所选决定和评审评论。

如果你是作者，回到你的 pull request，让 Codex 处理具体反馈。检查产生的变更并运行相关测试。在批准或合并之前，检查最新的修订版本、检查结果和尚未解决的反馈。

Code Review 不支持编辑带有附加图片的 pull request 描述。请在 GitHub 中打开该 pull request 来编辑这些描述。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

### 在对话中继续

当 **Summary** 显示 **Threads** 时，选择一个链接的对话即可回到该对话。这些是与该 pull request 关联的你的对话。

在 Codex 中，在开放的 pull request 的 **Checks** 里选择 **Fix**，将有失败的检查附加到对话中。这会准备一条消息但不会发送。检查或补充你的提示词，然后发送它，让 Codex 进行调查。在推送修复之前，检查产生的变更并重新运行相关测试。

可用的诊断信息取决于检查提供商。对于第三方 CI，Codex 可以使用报告给 GitHub 的状态和输出。

</ContentModeSwitch>

<a id="start-a-review"></a>

## 评审本地变更

Codex 内置的 `/review` 命令评审你的 Git 检出中的变更，而 Code Review 插件处理 pull request。选择你的客户端，查看适用的步骤。

<ContentModeSwitch group="codex-surface" id="web">

在 ChatGPT 中，上传你想要评审的代码，或者通过已安装的来源[插件](https://learn.chatgpt.com/docs/plugins)使其可用。在提示词中指明 pull request、分支、提交、文件和评审标准。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

### 在应用中评审

打开评审窗格，了解发生了什么变更、给出针对具体行的反馈，并决定要暂存、还原、提交或推送什么。

要请 Codex 评审这些变更，在输入框中输入 `/review`。选择 **Review against a base branch** 或 **Review uncommitted changes**。Codex 会报告按优先级排列的发现，而不修改你的工作树。

评审窗格要求项目位于 Git 仓库中。如果你的项目还不是 Git 仓库，应用会提示你创建一个。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

输入 `/review` 打开 CLI 评审预设。Codex 会启动一个专门的评审器，读取所选 diff，并报告按优先级排列、可操作的发现，而不修改你的工作树。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

在 IDE 扩展的输入框中输入 `/review`。选择 **Review against a base branch** 或 **Review uncommitted changes**。Codex 会报告按优先级排列的发现，而不修改你的工作树。

仅当打开的项目位于 Git 仓库内时，`/review` 命令才会出现。

</ContentModeSwitch>

## 选择评审范围

<ContentModeSwitch group="codex-surface" id="web">

在提示词中指明要检查的 pull request、分支、提交或文件。要评审无法通过已安装的来源插件获取的本地文件，请把它们上传到对话中。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

### 它显示哪些变更

评审窗格反映你的 Git 仓库的状态，而不只是 Codex 编辑的内容。它包括 Codex 所做的变更、你自己所做的变更，以及仓库中任何其他未提交的变更。

默认情况下，评审窗格显示 **Unstaged** 变更。使用 **Staged** 查看 Git 索引，使用 **Commit** 查看选定的提交，使用 **Branch** 查看与基线分支的 diff，或使用 **Last turn** 查看最近一次助手轮次。

### 评审多个仓库

当[本地项目包含多个文件夹](https://learn.chatgpt.com/docs/projects#use-local-projects-for-folders-and-codebases)且由不同的 Git 仓库支撑时，评审窗格可以显示每个仓库的变更。打开评审标题栏中的仓库选择器，即可检查另一个仓库，并在不离开当前评审窗格的情况下查看新增或删除的行。

选择 **Last turn** 查看助手在所有已附加仓库中的最新变更。该视图下仓库选择器显示 **All repos**。其他评审范围（如 **Unstaged**、**Staged** 和 **Branch**）应用于你选择的仓库。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

选择以下 `/review` 范围之一：

- **Review against a base branch** 找到合并基线并评审你的分支 diff。
- **Review uncommitted changes** 包括已暂存、未暂存和未跟踪的文件。
- **Review a commit** 评审选定提交的确切变更集。
- **Custom review instructions** 将评审聚焦于你提供的标准。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

选择以下 `/review` 范围之一：

- **Review against a base branch** 将你的当前分支与你选择的分支进行比较。
- **Review uncommitted changes** 评审你工作树中的变更。

</ContentModeSwitch>

## 使用评审结果

<ContentModeSwitch group="codex-surface" id="web">

评审发现会出现在网页对话中。要求提供证据、请求范围更窄的后续评审，或者让 ChatGPT 准备修订后的文件。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

### 代码评审结果

评审发现以行内评论的形式出现在评审窗格中。

默认情况下，评审在当前对话中运行。在 **Settings** > **General** > **Code review** 下选择 **Detached**，可以开始单独的评审对话。请参阅[开发者设置](https://learn.chatgpt.com/docs/developer-settings?surface=app#app-code-review)。

> 插图：评审窗格中显示的行内代码评审评论

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

评审会作为对话记录中的一个轮次出现。如果你希望评审使用与当前会话不同的模型，请在 `config.toml` 中设置 `review_model`。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

默认情况下，评审在当前对话中运行。如果你希望 `/review` 开始单独的评审对话，请将 `chatgpt.reviewDelivery` 设置为 `detached`。请参阅 [IDE 扩展设置参考](https://learn.chatgpt.com/docs/developer-settings?surface=ide#ide-editor-settings-reference)。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

如果你让 ChatGPT 准备修订后的文件，该对话可用的工具和工作区权限仍然适用。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

如果你让 Codex 应用它发现的修复，你的常规[沙箱和审批设置](https://learn.chatgpt.com/docs/sandboxing)适用。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="app">

## 浏览评审窗格

- 单击文件名通常会在你选择的编辑器中打开该文件。你可以在[开发者设置](https://learn.chatgpt.com/docs/developer-settings?surface=app#app-project-and-terminal-behavior)中选择默认编辑器。
- 单击文件名背景会展开或折叠 diff。
- 按住 <kbd>Command</kbd> 单击某一行，会在你选择的编辑器中打开该行。
- 如果你对某个变更满意，可以[暂存它或还原](#staging-and-reverting-files)你不想要的变更。

## 用行内评论提供反馈

行内评论让你把反馈直接附加到 diff 中的特定行。这通常是指引 Codex 找到正确修复的最快方式。

要留下行内评论：

1. 打开评审窗格。
2. 将鼠标悬停在要评论的行上。
3. 选择出现的 **+** 按钮。
4. 写下你的反馈并提交。
5. 留完反馈后，向对话发送一条消息。

由于评论针对具体行，Codex 可以比对待一般性指令更精确地作出回应。

Codex 把行内评论视为评审指导。留下评论后，发送一条后续消息明确表达你的意图，例如「处理这些行内评论，并把范围保持在最小。」

## 暂存和还原文件

评审窗格包含 Git 操作，让你在提交前整理 diff。

你可以在以下层级暂存、取消暂存或还原变更：

- **整个 diff**：使用评审标题栏中的操作按钮，例如 **Stage all** 或 **Revert all**。
- **单个文件**：暂存、取消暂存或还原单个文件。
- **单个 hunk**：暂存、取消暂存或还原单个 hunk。

当你想要接受部分工作时使用暂存，当你想要丢弃时使用还原。

### 已暂存和未暂存状态

Git 可以在同一个文件中同时表示已暂存和未暂存的变更。发生这种情况时，窗格可以在两个视图中显示同一个文件。这是正常的 Git 行为。

</ContentModeSwitch>
