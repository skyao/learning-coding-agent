---
title: "用 Claude Code 交付 PR 后续工作的实用指南"
linkTitle: "PR 后续工作指南"
date: 2026-11-24
originalTitle: "A practical guide to shipping with Claude Code"
sourceUrl: "https://claude.dev/blog/the-work-after-you-open-a-pr/"
author: "Addy Osmani"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [协作流程, 功能更新]
products: [claude-code]
dateNote: "date 取页面 article:published_time。claude.dev 是 Anthropic 的开发者博客。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（博客页提供 `.md` 地址），删去开头的 Author/Published/URL 列表和其中的分隔线，一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文章介绍打开 pull request 后如何用 Claude Code 的 `/ship` 等命令接手后续工作。Claude Ship 由三个 agent 组成：已正式可用的 Code Review，以及 beta 的 PR Steward 和 Claude Approvals；`/code-review`、`/ship`、`/steward` 可在个人会话中手动运行。`/ship` 会提交待处理改动（不提交疑似密钥的文件及 `CLAUDE.md`、`REVIEW.md`、`.claude/`、`.github/` 等规则文件）、推送并创建 PR、执行代码评审，并最长监视 PR 七天以处理失败的检查、冲突和评审意见，对同一问题最多推送 3 次后上报。监视以用户身份在本机运行并消耗用户的套餐额度，需要登录 GitHub CLI，关闭笔记本即停止，作者提醒只在自己信任所有可合并到基础分支者的仓库上本地运行监视。文章还建议把重复出现的规则写入 `CLAUDE.md`、`REVIEW.md`、`.claude/skills/verify/SKILL.md` 和 `.claude/skills/steward/SKILL.md`，并给出团队先在 observe 模式下配置 `.claude/approvals.yml` 审批策略、再转为强制执行的步骤。

**保留理由**：提供 Claude Ship 发布后个人仓库如何配置 `/ship`、规则文件和审批策略的实操细节，包括本地监视限制、安全边界和 observe 模式过渡步骤。

---

用 Claude Code 交付的实用指南

打开拉取请求（pull request）后，用 `/ship` 把后续工作交给 Claude Code。下面介绍如何调校你的偏好设置，让自己保持专注状态。

当你打开一个拉取请求时，通常有一堆后续工作要做：

- CI 失败
- 评审（review）返回了六条意见
- 主干合并（main merge）产生了冲突

它们都是很小的任务，但每一个都会让你从专注的工作中分心。

在 Claude Code 团队，智能体（agent）通常承担这些后续工作。例如，它可以处理评审者发现的一个问题，这样作者回来时，PR 已经更新过一次。

以我的经验，这是一种更高产、更有趣的编码方式。它最大限度地减少了上下文切换（context switching），让我保持心流状态（flow state）。

我们已经[在这里](https://claude.dev/blog/solving-code-review-at-anthropic/)讨论过 Claude Code 团队使用的代码评审流程，也[在这里](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)讨论过其底层的验证流程。**这篇文章讲的是如何配置你自己的仓库来完成这件事**，用到我们最近随 [Claude Ship 发布](https://claude.com/resources/articles/introducing-claude-ship)新增的一些功能。

本文面向在 GitHub 上协作、且没有管理员权限的开发者或技术负责人。你现在就可以自己动手，运行几条命令开始，并把你的经验保存到仓库中的文件里，交给团队评审。只有当你的团队希望智能体自动处理团队的 PR 时，才需要管理员介入。

你仍然是整个流程的架构师，所以由你来定义要构建什么、如何构建，以及合并的标准是什么。

## PR 打开之后的流程

打开 PR 之后，你需要发现问题、解决问题，并最终决定这次改动能否合并。

Claude Ship 是承担这项工作的三个智能体：Code Review（代码评审）、PR Steward（beta）和 Claude Approvals（beta）。Code Review 已正式可用，另外两个处于 beta 阶段。`/ship` 是你在 Claude Code 中自行运行的命令，用来在自己的拉取请求上试用 Claude Ship。它随最新版 Claude Code 一同提供，即使管理员还没有启用任何智能体，它也能工作。你今天就可以部分自动化前两个步骤。最后一个步骤是一个决定，你通过分支保护（branch protection）以及（如果团队采用了的话）策略文件来设定。下面说明如何用 Claude Ship 的三个智能体来拆分这项工作：

| 你希望 Claude 做的事                             | 运行的命令     | 运行位置                                             |
| ------------------------------------------------ | -------------- | ---------------------------------------------------- |
| 在其他人查看之前找出 bug                         | `/code-review` | 你的会话                                             |
| 打开 PR、评审它，并持续处理返回的结果             | `/ship`        | 你的会话                                             |
| 照看你已经打开的 PR                               | `/steward`     | 你的会话                                             |
| 自动对团队的所有 PR 执行这些工作                   | Claude Ship    | 默认运行在 Anthropic 的云端，由你的团队配置          |

## 在你自己的 PR 上

### 今天就用 `/code-review` 开始

如果你只从这篇文章里做一件事，那就是在推送之前先评审你的分支。在这里发现的 bug 不太可能在之后变成评审意见或失败的检查，把你从下一个任务中拉走。在 Claude Code 的提示符下，输入这条命令：

```text
/code-review
```

它会检查你分支上的提交以及未提交的改动，找出正确性方面的 bug。有几个变体需要记住：

```text
/code-review high 1234       # review PR 1234 at high effort
/code-review --fix           # apply the findings to your working tree
/code-review --comment 1234  # post the findings on the PR
/code-review ultra           # run a deeper review in the cloud
```

力度（effort）从 low 到 max。在 low 级别，你只会看到评审最有把握的发现。级别越高，看到的内容越多，包括一些它不太确定的发现。Claude 会记住你上次使用的级别，所以风险变了就重新设置。

有几点注意事项：

- 使用 ultra 设置时需要格外小心，它在云端运行，需要登录 claude.ai，而且可能在你的套餐之外单独计费。尝试之前请阅读 [ultrareview 文档](https://code.claude.com/docs/en/ultrareview)。
- 后台评审期间由 `--fix` 所做的编辑可能不会被 `/rewind` 捕获。如果你希望方便地回退，请先提交。
- 本地的 `/code-review` 会读取你的 `CLAUDE.md` 文件，但不会读取 `REVIEW.md`。这一点后面会很重要。

你首先应该做的是多运行几次 `/code-review`，了解它能发现什么、在哪些地方会出错。后面你会用到这些经验。

### 下一个 PR 试试 `/ship`

准备好之后，输入：

```text
/ship
```

如果你的分支还没有 PR，`/ship` 会：

1. 提交你待处理的改动。它的行为就像你运行过 `git add -A`，所以会遵循你的 `.gitignore`。如有必要，它会创建一个分支，并用你的会话撰写提交信息。提交之前会通知你，你可以按 Esc 中止。
2. 以你的身份推送并创建 PR。
3. 使用 `/code-review` 执行代码评审，除非该提交已经由 Code Review 评审过。如果代码评审报告了任何问题，它会为你修复它判断为有效的问题。
4. 最多监视该 PR 七天。它会处理失败的检查、冲突和评审意见，如果 PR 被合并或关闭，它就会退出。

第一步中 `/ship` 像你运行过 `git add -A` 一样提交待处理改动，有时会让人措手不及，所以运行 `/ship` 之前请务必先运行 `git status`。

该命令不会提交涉及名称看起来像密钥的文件，或设置规则的文件，例如 `CLAUDE.md`、`REVIEW.md`，以及 `.claude/` 或 `.github/` 目录中的任何文件。你需要事先手动做这些提交。

另外，如果你在公共仓库中工作，该命令不会为你提交任何改动。你需要先手动提交所有待处理的改动才能继续，而且如果 PR 已经存在，它不会包含你待处理的改动。

**可选：指定力度级别、PR 或机器人**

```text
/ship high            # run at high effort
/ship 41              # work on pull request #41
/ship +my-lint-bot    # also read comments from my-lint-bot
/ship stop            # end the watch
```

默认情况下，该命令会读取你、有写权限的人以及 Claude GitHub App 的评论。你可以用 `+name` 的形式指定额外的机器人。如果该机器人发表了评论，它将被视为一条需要对照代码进行检查的断言（assertion）。

#### 让 Claude 监视 PR

Claude 以你的身份、在你的机器上监视 PR，并使用你的配额（quota）。关闭笔记本电脑会使其停止，所以请保持会话打开并让机器保持唤醒。你还需要登录 GitHub CLI（先运行 `gh auth login`），并且它只监视你打开的 PR。

除了[自动模式（auto mode）](https://code.claude.com/docs/en/permission-modes)之外，[监视](https://code.claude.com/docs/en/ship-command#what-claude-does-during-a-watch)会在每个提示处停下来，需要你回应。它不会在绕过权限模式（bypass-permissions mode）下监视。请注意，在 Windows 上，`/ship` 会打开 PR 并进行评审，但不会启动监视。

确保监视有自己的检出（checkout）。你需要把这个分支保持在检出状态。如果你打算直接开始下一个任务，那么务必为其中一个使用单独的工作树（worktree）。

如果监视启动失败，Claude 会解释原因，但仍会评审 PR。例如，如果你的仓库的 `.claude/settings.json` 中对 Bash 设置了 `PreToolUse` 或 `PermissionRequest` 钩子（hook），就无法运行监视。

此外，监视会在你离开时消耗模型轮次（model turns），因此会计入你的套餐用量或 API 账单。第一次使用时，最好待在机器旁边，确保用量在你的预期之内。

#### 只在信任的仓库上运行监视

监视会在必要时把基础分支（base branch）合并到你的分支，然后运行像测试这样的命令。换句话说，任何有能力向基础分支合入改动的人，都有能力在监视期间于你的机器上运行命令。**只在信任所有能向基础分支合入改动的人的仓库上本地运行监视。**

Claude 被告知永远不要合并 PR，Claude Code 也会限制它在无人值守轮次中可以运行的 gh 和 git 命令，防止直接合并或强制推送。监视所做的提交也不包括设置规则的文件：`.github/`、`CODEOWNERS`、`CLAUDE.md`、`.claude/`、git 钩子等。

然而，这并不能防御所有途径。例如，测试脚本也会使用你的凭据运行；如果你在某个轮次中输入了消息，该轮次的限制就会被解除。此外，如果启用了自动合并（auto-merge），监视所做的一次修复可能最终成为让 GitHub 完成合并的那一步。

此外，Claude 在监视期间所做的提交和推送不受仓库中 git 钩子的影响，所以请确保所有必须存在的检查都添加到 CI 和分支规则中。

关于监视的完整条款，请在使用前于产品中运行 `/ship terms`。

### 用 `/steward` 处理已有的 PR

许多 PR 不需要再评审一次，而是需要有人照看它们直到合并。如果你有这样的 PR，检出该分支并运行：

```text
/steward 41
```

它将只运行 `/ship` 的监视组件。它会监视你打开的 PR，并做诸如修复失败的检查、解决冲突和回应评论之类的事情，而不会先评审它。

如果不指定 PR 编号，它会监视当前分支对应的 PR。它同样接受 `+name` 形式的机器人，之前提到的注意事项同样适用。

不过，如果某个 PR 已经被标记为 Steward，它就不会运行本地监视。如果无法运行监视，`/steward` 将什么都不做。

如果你想停止监视，可以使用 `/steward stop` 或 `/ship stop`。由于一个会话一次只能运行一个监视，启动新监视会终止前一个。

不要把 `/steward` 和 PR Steward 混淆，后者是一个团队服务，由管理员启用后以 `claude[bot]` 的身份运行。`/steward` 命令以你的身份在你的会话中运行。

检查显示为红色的 PR 是不错的起点。陷入冲突循环的 PR 也是不错的候选。反过来，正处于设计讨论中的 PR 是个糟糕的选择，因为那是需要你自己解决的讨论。

### Claude 会把更大的决定升级给你

作为监视的一部分，Claude 被告知要做小改动，把更大的改动上报。比如：

- 要求重新设计某样东西，比如新的 API 或更大的范围
- 它无法解决的安全问题

对于某个问题，它最多推送 3 次，然后报告尝试过的解决方案。

这大致相当于我们在[验证博客文章](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)中的说法：如果我们一直运行同样的检查，而它在三轮之后仍然失败，那么方法很可能就是错的。

此时，它会把问题升级给代码的作者。

## 在你的仓库中

当你积累了几个 PR 之后，就会开始注意到一些模式。例如：

- 同一位评审者提出的相同评论
- Claude 必须自己搞清楚的设置说明
- 不稳定的检查

你可以开始为团队把这些写下来，放进下面几个文件之一，取决于哪个工具需要读取它：

| 反复出现的内容                 | 放在哪里                          | 读取者                                                       |
| ------------------------------ | --------------------------------- | ------------------------------------------------------------ |
| 代码应遵循的约定               | `CLAUDE.md`                       | Claude Code、本地 `/code-review`、Code Review 和 PR Steward  |
| 关于 PR 如何评审的规则         | `REVIEW.md`                       | Code Review 和 PR Steward，不包含本地 `/code-review`         |
| 如何启动和演练这个应用         | `.claude/skills/verify/SKILL.md`  | Claude Code 在验证改动时                                      |
| 这里的 PR 应如何照看           | `.claude/skills/steward/SKILL.md` | `/ship`、`/steward` 和 PR Steward                            |

### 重复的评论变成评审规则

假设一位同事两次要求你确保新查询包含租户（tenant）检查。如果你使用本地评审，可以把它写进 `CLAUDE.md`，因为 `/ship` 使用 `/code-review` 来评审。如果你的仓库启用了 Code Review，可以在根目录的 `REVIEW.md` 中写入仅用于评审的规则：

```markdown
# Review instructions

## What Important means here
Wrong results, leaked data or anything that blocks a rollback.
Style and naming are Nit at most.

## Always check
- Database queries are scoped to the caller's tenant.
- New API routes have an integration test.

## Keep it quiet
- Report at most five Nits.
- Skip generated files and lockfiles.
- Behavior claims need a file and line.
```

Code Review 不会读取正在评审的 PR 中的 `REVIEW.md` 文件。而且只有当默认分支（default branch）受到保护时，它才只会遵循其中一部分指示，比如排除路径和限制小问题（nit）数量。

不是每条评论都应该被提升为规则。在我们的团队中，有一条原则：一个模式必须在至少 2 个 PR 中重复出现，才会被考虑写成规则。然后由一个人批准添加该规则的 PR。这是一个值得采纳的标准。你还应该根据需要删除规则。

### 重复的设置变成验证技能（verify skill）

如果你发现自己总是在告诉 Claude 如何启动应用并导航到特定页面，那不如直接写下来。创建 `.claude/skills/verify/SKILL.md`。它可以放在根目录或代码所在的目录中。

```markdown
---
name: verify
description: Run the web app and exercise a change end to end. Use before committing.
---

1. Start the stack with npm run dev:stack.
2. Wait for /healthz on port 3000 to return 200.
3. Sign in with the seeded test account.
4. Exercise the changed flow in the browser and take a screenshot.
5. Report the steps you ran and what you saw. Don't report success without them.
```

务必自定义这些命令。

让 Claude 运行几次，并修复任何不稳定的行为。人们会忽略自己不信任的验证。

### 重复的 PR 维护变成 steward 规则

这一点很容易被忽略。本地监视会从你的工作目录读取 `.claude/skills/steward/SKILL.md` 文件。

运行在 Anthropic 云端的 PR Steward 则从默认分支读取它。

```markdown
---
name: steward
description: House rules for looking after PRs in this repository
user-invocable: false
disable-model-invocation: true
---

- Regenerate the lockfile with npm install; don't edit it by hand.
- `e2e-nightly` is flaky. Re-run it once before looking for a cause.
- Run npm test and npm run lint before pushing a fix.
- Leave comments about API design to the author.
```

在上面的示例中，这两个设置让它不出现在 / 菜单中，也不会被 Claude 自行选中作为技能。

steward 文件无法改变监视的限制。不过，任何能够合并到该仓库的人都可以编辑这个文件，所以要像评审 CI 的任何改动一样仔细评审对它的改动。

如果你的团队之后启用了 PR Steward，只要这些准则位于默认分支上，它们就会在 Anthropic 云端生效。

## 覆盖团队的所有 PR

### 标准化 PR 之后的流程

当你在自己的几个 PR 上运行过 `/ship` 之后，你会对 Claude Ship 能在团队 PR 上做什么有很好的感觉。本文剩余部分是为与管理员的那场对话准备的：该要求什么，以及如何安全地推行。

要[开始使用](https://code.claude.com/docs/en/claude-ship#who-can-use-claude-ship)，你需要向管理员申请一个仓库、几位志愿者，以及有限的时间，在你们自己的拉取请求上测试 Claude Ship。

1. **提前就预算限制达成一致。**
2. **保护仓库的默认分支。** 仓库管理员可以设置这项要求，确保任何更新都需要一个在最新推送上有批准的 PR，并且 Claude GitHub App 不在绕过名单中。
3. **为该仓库启用 Code Review。** Owner（你 Claude 组织中的管理员角色）可以启用 Code Review。
4. **以 Manual 模式启用 PR Steward。** 同一位 Owner 可以启用 PR Steward，使其在有写权限的用户评论 `@claude steward` 时启动，或者在作者选择加入时自动启动。评论 `@claude stop` 可停止 Steward。
5. **创建一个观察模式的审批策略。** 这个文件和其他文件一样；你可以在自己的 PR 中创建它，但由于合并该文件会为仓库启用 Approvals，请先与 Owner 确认。

PR Steward 的设计目的不是批准或合并拉取请求，所以请务必使用分支保护来要求合并前获得你想要的批准。

PR Steward 会读取评审者的评论并根据它们执行一些操作。像任何文本解析智能体一样，它可能被人说的话欺骗。请确保只在有可信协作者的仓库中使用它，并检查 PR Steward 根据不可信用户的评论所做的更改。

### 配置你的第一个审批策略

对于审批策略，Claude Approvals 从默认分支上的 `.claude/approvals.yml` 文件读取。一个简单的初始策略可以是：

```yaml
# .claude/approvals.yml
version: 1
mode: observe
rules:
  - purpose: "A change takes two people."
    paths: ["**"]
    verdict: { claude: comments, seats: 2 }
    advisory: [claude/code_review]
  - purpose: "A change to the review rules takes two people."
    paths: ["**/.claude/**", "**/REVIEW.md", "**/CLAUDE.md", "**/CODEOWNERS", ".github/**"]
    nested: inherit
    verdict: { claude: comments, seats: 2 }
```

`seats` 是必须批准的人数，作者可以占其中一个席位。

有一个问题。监视合并了基础分支之后，最新的提交将是一个合并提交，没有人在其中占据作者席位，所以 PR 作者应该评论 `@claude approve`。

当规则的判定（verdict）是 `claude: comments` 时，Claude 不会批准。如果有多条规则匹配，最严格的一条生效。在观察模式（observe mode）下，检查只会告诉你它本来会做出什么决定。Claude 不会批准任何东西。

不要删掉 advisory 那一行。一旦策略文件位于默认分支上，Code Review 只会在匹配某条点名它的规则的 PR 上自动启动。没有那一行，你的自动评审就会停止。advisory 评审不会改变判定，并且会按你现有的设置运行。点名 Code Review 的策略可能会启动计费评审，即使在 Code Review 已关闭的地方也是如此。

如果你想看看一次通过的 Claude 评审可以在哪里降低某条路径的要求，就把 advisory 行换成 override，并相应地更新规则的目的，例如「当 Claude 的评审通过时，一个人就够了，并由 Claude 批准。」

```yaml
    override:
      - { if: "claude/code_review = pass", verdict: { claude: approves, seats: 1 } }
```

override 也点名了 Code Review，所以那些拉取请求仍然会得到自动评审。当评审通过时，override 会把规则的判定换成：一个席位加上 Claude 的批准。作者可以填上那一个席位，所以检查现在可以报告 Claude 本来会批准。但是拉取请求中的文字可能左右 Claude 的评审；一旦发生这种情况，这个 override 就会降低该拉取请求所需的条件。

如果有些路径必须始终需要人工，就把它们放在没有 override 的规则中（下一节第 1 步）。合并这个之前，请告知预算负责人。**以这种方式使用 Claude 评审的策略会开始对 Code Reviews 计费，即使在观察模式下也是如此。** 你每次推送都可能产生费用，无论你的 Code Review 设置如何。

你也可以为诸如「这个 PR 是否与迁移（migration）有关？」这样的问题构建自己的分类器（classifier）。[自定义分类器](https://code.claude.com/docs/en/approvals-classifiers#add-a-custom-classifier)位于默认分支上的 `.claude/classifiers/<name>/def.yml`，每次运行都会计费，即使在观察模式下也是如此。开始时先专注于路径和 Code Review 结果。

### 监控并过渡到强制执行

我们团队自己的内部提交门禁也使用与观察模式相同的流程。它会在观察模式下记录它本来会做出的决定，这样我们就可以在把它们变成强制之前分析误报（false positive）。你会在 Claude Approvals 检查和相关评论中看到这些决定。

请记住，只有你真正去监控，才能获得观察模式的价值。在启用一两周之后，重新查看已合并的 PR，看看这些决定与你们评审者的行为相比如何。

一旦你添加了 override，前两行就适用了。

| 策略说       | 你的评审者                   | 该怎么做                                                                                 |
| ------------ | ---------------------------- | ---------------------------------------------------------------------------------------- |
| 会批准       | 直接批准，没有补充           | 保留该规则                                                                               |
| 会批准       | 要求修改                     | 添加一条需要人工的路径规则，或者如果评审本应发现该问题，就修复 `REVIEW.md`               |
| 需要两人     | 每次都草草批准               | 看过足够多的例子后考虑收窄规则                                                           |
| 需要两人     | 提出了真正的问题             | 保留该规则                                                                               |

看几个示例 PR。你会怎么决定？是哪条规则做出了决定？你会改什么？最关注第二行，在放宽任何规则之前先修复那些问题。

在执行之前需要知道一件事：Claude 的批准在 GitHub 上算作真实批准。如果规则集（ruleset）只需要一个批准，Claude 的批准本身就可能足够。所以请结合策略和分支规则一起看。

如果你使用自动合并，并且有些策略只有作者才能满足（比如上面的 override），那么 PR 可能在没有人做任何事的情况下就被合并。请针对每条路径明确决定这是否可以接受，并把它写下来。

然后按这个顺序把它锁定下来：

1. 对于始终需要另一双眼睛的路径，使用一条没有 if 或 override 的规则。任何分类器结果都无法覆盖它，而且 `nested: inherit` 会把它带入有自己策略的子目录。

   ```yaml
     - purpose: "Auth, billing and CI take a person who isn't an author."
       paths: ["src/auth/**", "src/billing/**", ".github/**"]
       nested: inherit
       verdict:
         claude: comments
         seats: [{ count: 1, from: [humans, "!pr/authors"] }]
   ```

2. 移除 `mode: observe` 并合并。现在 Claude 可以在规则说它批准的地方批准了。

3. 大约五分钟后，在开放的 PR 上评论 `@claude approvals rerun`，以清理任何过期的结果。重新运行可能会再次对分类器计费。

4. 请仓库管理员把 Claude Approvals 检查设为必需，并把 Claude 应用选为其来源。在此之前，无论检查结果如何，你的 PR 都可能被合并。

Claude Ship 和本地命令使用 AI，它们可能漏掉 bug、安全问题和其他问题，所以请保留你现有的所有测试、扫描器和评审者。

## 本周可以尝试的事情

我想明确一点：对 Claude Code 团队来说，调用智能体的人对一项改动负责。就好像是他们自己输入的一样。

你的团队仍然应该对 PR 的范围、设计、证据，以及何时可以合并的规则负责。带着这些原则，你可以从以下地方开始：

1. **今天：** 在当前分支上运行 `/code-review`。记下它哪里弄错了、哪里漏掉了。
2. **下一个 PR：** 在一个你信任所有能合并的人的仓库中，试试 `/ship`，并且待在旁边。在一个已有的 PR 上试试 `/steward`，用另一个终端和 git 检出（checkout）。
3. **到周五：** 用你重复最多的规则创建一个小的 PR，放在你的 `CLAUDE.md`、`REVIEW.md` 或某个技能中。自己完成提交，因为 `/ship` 不会提交规则文件。把这个 PR 和示例观察模式策略分享给你的团队。

如果你这么做了，我很想知道哪个规则文件最有影响力，以及你选择把哪些任务留给自己做。
