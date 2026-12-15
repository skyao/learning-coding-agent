---
title: "文档：用 /code-review 本地评审"
linkTitle: "本地 /code-review"
date: 2026-12-15
originalTitle: "Review locally with /code-review"
sourceUrl: "https://code.claude.com/docs/en/code-review-local"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新, 协作流程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：/code-review 是 Claude Code 会话中的命令（/review 是其别名），用于评审分支变更、查找正确性 bug 并在对话中报告；任何计划均可使用，评审运行在用户自己的会话中，按该计划用量或 API 计费。无目标时它评审当前分支相对上游的提交及未提交更改，也可接受 PR 编号、分支名、路径或提交范围；支持 --fix（经权限模式应用修复）、--comment（在 GitHub PR 发内联评论，或经 glab CLI 在 GitLab MR 发单条评论）、--post、--max-findings（通过 ReportFindings 工具最多报告 32 条）及 --include-nits/--include-pre-existing 等参数。终端会话中评审作为后台子代理运行，拥有独立上下文窗口；它遵循 CLAUDE.md、origin 默认分支的根 REVIEW.md（需 v2.1.333 或更高），在传入提交范围或省略目标时还遵循多数子目录的 REVIEW.md（需 v2.1.334 或更高）。发现分 Important、Pre-existing、Nit 三级；在 Claude Opus 5.5 和低于 max effort 的 Fable 模型上默认隐藏 pre-existing 与 nit，可用 --include-nits --include-pre-existing 显示，从 v2.1.347 起 claude -p 与 Agent SDK 也适用该默认，而安全问题和 REVIEW.md 违规即使属于 nit 或 pre-existing 仍会显示。可传 low 到 max 的 effort 级别权衡覆盖率与置信度，未指定时复用上次从 low 到 max 输入的级别（非交互 -p 中的级别不更新记忆，ultra 既不使用也不更新）；ultra 参数会升级到云端 ultrareview，而 /code-review 在 v2.1.147 之前名为 /simplify 且默认应用修复。

**保留理由**：列出 /code-review 的目标选择、参数、报告方式、effort 级别、REVIEW.md 支持版本和 ultrareview 升级等操作细节。

---

用 /code-review 在本地评审

> 在 Claude Code 会话中运行 `/code-review`，找出你分支中的变更里的 bug，把评审指向某个 pull request 或路径，并让 Claude 应用修复。

`/code-review` 是你在 Claude Code 提示符下、你正在工作的会话中输入的命令。Claude 评审你分支上的变更，查找正确性 bug，并在你的对话中报告发现的问题。

该命令适用于任何计划。评审在你自己的会话中运行，因此它计入你计划的用量或 API 计费的方式与会话其余部分相同。

> [!NOTE]
>
> 若要自动在 GitHub 上评审仓库中的每个 pull request，请参阅 [Code Review](https://code.claude.com/docs/en/code-review.md)，这是由 Claude 组织的 Owner 开启的托管服务。

`/review` 是 `/code-review` 的别名。

**1. 运行 /code-review**

运行该命令：

```text
/code-review
```

不指定目标时，评审涵盖你当前分支上的变更。要把评审指向某个 pull request、另一个分支、某个路径或某个提交范围，请参阅[选择评审内容](#choose-what-to-review)。

你也可以添加标志：

* `--fix`：还会在评审后请 Claude 把发现的问题应用到你的工作树。它的编辑会经过你的[权限模式](https://code.claude.com/docs/en/permission-modes.md)。
* `--comment`：在 GitHub pull request 上以行内评论发布发现的问题，或在 [GitLab merge request](#post-findings-to-a-gitlab-merge-request) 上以单条备注发布

**2. 继续工作**

在终端会话中，评审作为后台[子智能体](https://code.claude.com/docs/en/sub-agents.md)运行，拥有自己的上下文窗口，因此不会占满你的对话。评审完成时，发现的问题会到达你的对话中。

**3. 根据发现的问题采取行动**

请 Claude 修复评审发现的问题。使用 `--fix` 或 `--comment` 时，Claude 会在评审过程中应用或发布发现的问题，并且你可能会被要求批准它的编辑。

## 选择评审内容

要评审当前分支之外的内容，请在 effort 级别和任何标志之后输入目标。Claude 会把这段文本作为评审目标。目标可以是 pull request 编号、分支名、文件路径或 Git 修订范围。

下表显示常见目标应输入什么：

| 要指向的评审对象 | 输入 |
| :- | :- |
| 你当前分支和未提交的更改 | `/code-review` |
| 你最近 15 个提交 | `/code-review HEAD~15..HEAD` |
| 一个分支对比另一个分支 | `/code-review main...my-feature` |
| 单个提交，其中 `abc1234` 是该提交的哈希 | `/code-review abc1234^..abc1234` |
| 按编号指定的 pull request | `/code-review 1234` |
| 一个文件或目录路径 | `/code-review src/auth` |

不指定目标时，`/code-review` 评审你分支上领先于其上游分支的提交以及你的未提交更改。如果该分支没有上游分支，Claude 会与 `main` 对比，或与前一个提交对比。

使用 `ultra` 时，Claude Code 会以不同方式读取目标，具体如[effort 级别和标志之后的文本](#text-after-the-effort-level-and-flags)所述。

## 评审读取和编辑什么

在运行评审之前请检查这些内容，尤其是使用 `--fix` 时：

* **编辑**：没有 `--fix` 时，评审的指令只要求 Claude 给出报告。使用 `--fix` 时，指令还会要求它把发现的问题应用到你的工作树。无论哪种方式，任何编辑都会经过你的权限模式。
* **回退**：后台评审会在你会话的 [checkpoints](https://code.claude.com/docs/en/checkpointing.md#subagent-edits-not-restored) 之外应用其 `--fix` 编辑。后台评审之后，`/rewind` 只会恢复 Claude 在你对话中已经编辑过的文件。评审对其他文件的编辑会保留，因此请用 git 还原它们。当评审[在前台运行](#run-in-the-foreground)时，它会在你这一轮内编辑你的工作树，因此 `/rewind` 会像往常一样恢复它的编辑。
* **`CLAUDE.md`**：评审遵循你的 `CLAUDE.md`，在非交互的 `-p` 运行中也是如此。
* **根目录 `REVIEW.md`**：评审遵循来自 `origin` 远程默认分支的根目录 [`REVIEW.md`](https://code.claude.com/docs/en/code-review-customize#use-review-md-for-review-only-rules)，截至你上次 fetch 时的版本。需要 Claude Code v2.1.333 或更高版本。
* **子目录 `REVIEW.md` 文件**：当你传入提交范围或省略[目标](#choose-what-to-review)时，评审还会遵循[大多数子目录](https://code.claude.com/docs/en/code-review-customize.md#when-a-subdirectory-review-md-doesnt-apply)中带有已提交更改的默认分支 `REVIEW.md` 文件。需要 Claude Code v2.1.334 或更高版本。

## 发现的问题如何报告

在以下两种运行中，Claude 都在回复中以文本形式报告发现的问题：

* 在终端会话中，`/code-review` 把评审作为[派生的子智能体](https://code.claude.com/docs/en/skills.md#run-skills-in-a-subagent)运行
* 在以文本或 JSON 输出的 `-p` 运行中

在请求发现列表的宿主应用中，例如[桌面应用](https://code.claude.com/docs/en/desktop.md#review-your-code)，Claude 改为通过 [`ReportFindings` 工具](https://code.claude.com/docs/en/tools-reference)报告评审发现的问题。宿主请求适用于所有 effort 级别。当 Claude 稍后在会话中修复报告的问题时，它会再次报告它们。随后 Claude Code 在更新后的发现列表中将每条发现标记为已修复、已跳过或无需更改。

每条发现可以具有以下严重程度之一，从最严重到最轻：

| 严重程度 | 含义 |
| :- | :- |
| Important | 应在合并前修复的 bug，因为被评审的变更引入或加重了它 |
| Pre-existing | 代码库中已存在、变更未改动的 bug |
| Nit | 值得修复的小问题：违反 `CLAUDE.md` 规则的代码，或不会伤害任何人的 bug，例如误导性的日志消息 |

### 显示 nit 和 pre-existing bug

在 Claude Opus 5.5 以及低于 `max` [effort](#tune-effort-and-arguments) 的 [Fable 模型](https://code.claude.com/docs/en/model-config.md#work-with-fable)上，`/code-review` 默认隐藏 pre-existing bug 和称作 nit 的小问题。要包含这些发现，请运行 `/code-review --include-nits --include-pre-existing`。此默认值适用于终端，从 Claude Code v2.1.347 起也适用于 [`claude -p`](https://code.claude.com/docs/en/headless) 和 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md)。

如果 Claude 将某个 nit 或 pre-existing bug 标记为安全问题或 [`REVIEW.md`](https://code.claude.com/docs/en/code-review-customize#use-review-md-for-review-only-rules) 违规，它仍然会显示。在以文本或 JSON 输出的 `claude -p` 运行中，Claude 会在回复文本中用 `category` 为 `security` 或 `review-md` 标记这些发现。

## 调整 effort 和参数

除了 `--fix` 和 `--comment`，该命令还接受以下标志：

* `--post`：对 `github.com` pull request 的 `ultra` 云端评审，在启动对话框中预选把完成的发现发布到该 PR。见[把发现发布到 pull request](https://code.claude.com/docs/en/ultrareview.md#post-findings-to-the-pull-request)。需要 Claude Code v2.1.227 或更高版本。
* `--max-findings <n>`、`--max-findings all` 或 `--max-findings default`：最多报告 `n` 条发现，替代评审通常的限制，或用 `all` 解除限制。如果评审通过 `ReportFindings` 工具报告，则最多报告 32 条。后续评审会复用你输入的值，直到你传入 `--max-findings default`，但在非交互 `-p` 运行中传入的值不会被记住。需要 Claude Code v2.1.288 或更高版本。
* `--include-nits` 和 `--include-pre-existing`：显示评审默认隐藏的 [nit 和 pre-existing bug](#show-nits-and-pre-existing-bugs)。传入一个或两个。需要 Claude Code v2.1.339 或更高版本。

传入 [effort 级别](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)以在覆盖率和置信度之间权衡。在 `low` 时，评审报告它最有把握的发现，因此你会看到更少的误报。从 `medium` 到 `max`，评审会扩大覆盖面。

当你没有输入级别时，评审会复用你从 `low` 到 `max` 上次输入的级别，即使是在更早的会话中。Claude Code 会显示诸如 `Reusing high effort, the level you typed last time` 的提示。以下规则决定一次运行使用哪个级别：

* **输入级别**：你输入的级别（例如 `/code-review high`）会改变后续运行复用的级别
* **非交互运行**：你在非交互 `-p` 运行中传入的级别不会更新记住的级别
* **`ultra`**：评审既不使用也不更新记住的级别
* **从未输入过级别**：评审使用会话当前的 effort

### 把发现发布到 GitLab merge request

当你为 GitLab merge request 传入 `--comment` 时，Claude Code 通过 GitLab 的 `glab` CLI 发布发现的问题。需要 Claude Code v2.1.257 或更高版本。未安装 `glab` 时，Claude 改为在终端中打印发现的问题。

以 URL 或 `!123` 引用的形式传入 merge request。只有当检出目录的 origin 位于 `gitlab.com` 时，Claude Code 才把裸数字或分支名视为 merge request。在自管理的 GitLab 实例上，请传入 URL 或 `!123` 形式。

### effort 级别和标志之后的文本

在 effort 级别和标志之后，Claude Code 把该行剩余部分读作评审目标。`ultra` 参数会改变这种读取方式：

* **使用 `ultra` 时**：Claude Code 把单个单词读作基础分支或 PR 编号。不指定分支或 PR 的较长文本会成为[附加到评审的备注](https://code.claude.com/docs/en/ultrareview.md#pass-a-request-in-plain-words)。`/code-review ultra check my auth changes` 会评审你当前的分支，Claude 会把发现的问题与你的备注关联起来。
* **不使用 `ultra` 时**：剩下的所有内容都是评审目标，即使它以另一个命令名开头。`/code-review /fix-issue 123` 会以 `/fix-issue 123` 作为目标文本进行评审，而不是把 `/fix-issue` 加载为第二个[堆叠技能](https://code.claude.com/docs/en/skills.md#stack-several-skills-in-one-message)。

## 在前台运行

要让评审在前台运行，请执行以下操作之一：

* 以非交互模式运行，使用 `-p` 标志或 Agent SDK。Claude Code 会等待评审并在回复中包含发现的问题，`ultra` 除外，它[不会等待云端评审](https://code.claude.com/docs/en/ultrareview.md#run-ultrareview-non-interactively)。
* 把 [`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](https://code.claude.com/docs/en/env-vars) 设为 `1`，这也会关闭其他后台任务功能
* 在较早的评审仍在进行时再次运行 `/code-review`

## 让 Claude 启动评审

Claude 可以自行启动 `/code-review`，无需你输入命令：

* **当你用自然语言提出请求时**：请 Claude 评审你的更改，它就可以运行该技能
* **来自计划任务**：一个以 `/code-review` 为提示词的[会话级计划任务](https://code.claude.com/docs/en/scheduled-tasks.md)会运行评审

会话级计划任务永远不会启动[云端评审](#escalate-to-ultrareview)，因此请安排不带 `ultra` 参数的 `/code-review`。

要阻止 Claude 和计划任务启动评审，同时保留 `/code-review` 供你自己输入，请在[设置文件](https://code.claude.com/docs/en/settings.md#where-settings-live)（例如 `~/.claude/settings.json`）中添加一条 [`skillOverrides`](https://code.claude.com/docs/en/skills#override-skill-visibility-from-settings) 条目：

```json
{
  "skillOverrides": {
    "code-review": "user-invocable-only"
  }
}
```

在 v2.1.246 之前，Claude 只能在从 Anthropic 获取的功能标志将其开启的地方自行启动 `/code-review`。在[不获取功能标志的会话](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)中，`/code-review` 只在你输入时运行，而计划任务中的 `/code-review` 会以纯文本形式到达 Claude。

## 升级到 ultrareview

`/code-review ultra --fix` 会在云端运行更深入的 [ultrareview](https://code.claude.com/docs/en/ultrareview.md)，然后当发现的问题返回你的会话时，请 Claude 将其应用到你的工作树。

Ultrareview 使用自己的范围：

* **对比内容**：你当前的分支对比仓库的默认分支，外加工作树中未提交和已暂存的更改
* **敏感文件**：对于名称为凭据或密钥类文件（例如 `.env` 和 `*.tfvars` 文件）的未提交更改，Claude Code 遵循[将本地仓库上传到云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md#send-local-repositories-without-github)的规则
* **不同的基础分支**：传入分支名，例如 `/code-review ultra develop`，以对比不同的基础分支

当目标是 `github.com` pull request 时，你可以让 Claude 从你的 GitHub 账号[把完成的发现作为评论发布到 PR](https://code.claude.com/docs/en/ultrareview.md#post-findings-to-the-pull-request)。需要 Claude Code v2.1.227 或更高版本。

> [!NOTE]
>
> Ultrareview 需要使用 claude.ai 账号进行身份验证。它不适用于 Amazon Bedrock、Google Cloud 的 Agent Platform 或 Microsoft Foundry，也不适用于启用了零数据保留（Zero Data Retention）或应用了 [HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md)的组织。在这些情况下，`/code-review ultra` 改为在你的会话中运行本地评审。使用[客户托管加密密钥](https://platform.claude.com/docs/en/manage-claude/cmek)（CMEK）的组织无法运行 ultrareview。要在本地评审你的更改，请运行 `/code-review`。

要从脚本或 CI 任务运行云端评审，请使用 [`claude ultrareview` 子命令](https://code.claude.com/docs/en/ultrareview#run-ultrareview-non-interactively)，它会等待发现的问题并将其打印到 stdout。

## 用 `/eval-builder` 衡量评审

要查明 `/code-review` 能抓到你仓库过去的哪些 bug，或在合并前测试 `REVIEW.md` 更改，请运行 [`/eval-builder`](https://code.claude.com/docs/en/eval-builder)。

## 更改评审或在其基础上构建

`/code-review` 是一个[捆绑技能](https://code.claude.com/docs/en/skills.md#bundled-skills)：它的指令内置于 Claude Code，因此磁盘上没有可打开或编辑的 `SKILL.md` 文件。要给每次评审提供项目规则去遵循，请把它们添加到你的 `CLAUDE.md`。要进一步定制，可以从这些页面之一开始：

* **替换命令**：编写一个名为 `code-review` 的项目或个人技能来替换 `/code-review`。见[解析同名技能](https://code.claude.com/docs/en/skills.md#resolve-skills-that-share-a-name)。
* **构建你自己的评审器**：编写一个评审[子智能体](https://code.claude.com/docs/en/sub-agents.md)或一个评审[技能](https://code.claude.com/docs/en/skills.md)
* **使用邻近命令**：[`/simplify`](https://code.claude.com/docs/en/commands) 只做清理类评审并应用其修复，[`/verify`](https://code.claude.com/docs/en/commands) 运行你的应用以确认更改有效

该命令在 v2.1.147 之前名为 `/simplify`，当时它默认应用修复。如果你为查找 bug 编写了 `/simplify` 脚本，请改用 `/code-review --fix`。

## 相关资源

* [Code Review](https://code.claude.com/docs/en/code-review.md)：为你的组织评审 GitHub 上每个 pull request 的托管服务
* [Ultrareview](https://code.claude.com/docs/en/ultrareview.md)：更深入的云端评审的设置、限制和费用
* [命令](https://code.claude.com/docs/en/commands.md)：`/code-review`、`/review`、`/simplify` 和 `/verify` 的一行参考
* [技能](https://code.claude.com/docs/en/skills.md)：捆绑技能的工作原理以及如何编写自己的技能
