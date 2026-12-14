---
title: "用 skills 扩展 Claude"
linkTitle: "Skills"
date: 2026-12-02
originalTitle: "Extend Claude with skills"
sourceUrl: "https://code.claude.com/docs/en/skills"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [扩展机制, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：Skill 是带 YAML 前置元数据的 `SKILL.md` 文件，Claude 在相关时自动使用，用户也可用 `/skill-name` 直接调用；skill 正文只在使用时载入，而描述常驻上下文。自定义命令已合并进 skills，`.claude/commands/` 下的旧文件仍可用。skill 按企业、个人、项目、嵌套目录、附加目录、插件和 claude.ai 账号等位置加载；`disable-model-invocation` 和 `user-invocable` 控制由谁调用，`context: fork` 让 skill 在子智能体中运行，`allowed-tools` 在调用当轮预批准工具。skill 描述与 `when_to_use` 合计在列表中截断到 1,536 字符，列表总预算为模型上下文窗口的 1%；自动压缩后每个 skill 保留前 5,000 token，所有重附加 skill 共用 25,000 token。skill 遵循 Agent Skills 开放标准，并附带 `/doctor`、`/code-review`、`/batch` 等内置 skill。

**保留理由**：给出 skill 的文件格式、加载位置与优先级、调用控制，以及描述列表预算和压缩后保留额度，用于研究 skills 作为扩展机制对上下文的影响。

---

用 skills 扩展 Claude

> 创建、管理和共享 skills，以扩展 Claude 在 Claude Code 中的能力。包含自定义命令和内置 skills。

Skills 扩展 Claude 能做的事。创建一个带指令的 `SKILL.md` 文件，Claude 就会把它加入自己的工具箱。Claude 在相关时使用 skills，你也可以用 `/skill-name` 直接调用一个 skill。

当你反复把同一段指令、检查清单或多步流程粘贴到对话里，或者 CLAUDE.md 的某一节已经长成一套流程而不是一条事实时，就该创建一个 skill。与 CLAUDE.md 的内容不同，skill 的正文只在使用时才加载，所以长长的参考资料在你需要之前几乎不占成本。

> [!NOTE]
>
> 关于 `/help` 和 `/compact` 这类内置命令，以及 `/debug` 和 `/code-review` 这类内置 skills，参见[命令参考](https://code.claude.com/docs/en/commands.md)。
>
> **自定义命令已合并进 skills。** 你现有的 `.claude/commands/` 文件仍然可用。Claude 可以在你不输入命令的情况下调用它们。编辑命令以阻止 Claude 自行调用，或把需要多个文件的命令转成 skill：
>
> * **阻止 Claude 自行调用某个命令**：在该命令文件的[前置元数据](#frontmatter-reference)中加入 [`disable-model-invocation: true`](#control-who-invokes-a-skill)
> * **添加[支持文件](#add-supporting-files)（如脚本）**：把命令转成 skill。例如把 `.claude/commands/deploy.md` 移到 `.claude/skills/deploy/SKILL.md`。[文件夹名成为命令](#how-a-skill-gets-its-command-name)，所以你仍然输入 `/deploy`。

Claude Code 的 skills 遵循 [Agent Skills](https://agentskills.io) 开放标准，该标准可跨多个 AI 工具使用。Claude Code 在该标准之上扩展了额外特性，如[调用控制](#control-who-invokes-a-skill)、[子智能体执行](#run-skills-in-a-subagent)和[动态上下文注入](#inject-dynamic-context)。哪些前置元数据字段属于标准、哪些是 Claude Code 扩展，参见[在 Claude Code 之外使用 skill 前置元数据](#using-skill-frontmatter-outside-claude-code)。

## 内置 skills

Claude Code 包含一组内置 skills，如 `/doctor`、`/code-review`、`/batch`、`/debug`、`/loop` 和 `/claude-api`。内置 skills 基于提示词：它们给 Claude 详细指令，让 Claude 用自己的工具来统筹工作。多数内置命令则直接执行固定逻辑。

输入 `/` 后跟 skill 名即可调用内置 skill。Claude 会在相关时自动调用某些内置 skill。

多数内置 skills 在每个会话中都可用。少数依赖特定特性：例如只有在启用[动态工作流](https://code.claude.com/docs/en/workflows.md)时，`/workflow-authoring` 才可用。

要关闭内置 skills，使用 [`disableBundledSkills`](https://code.claude.com/docs/en/settings-reference#disablebundledskills) 设置。

> [!NOTE]
>
> 当 `disableBundledSkills` 打开时，[`/doctor`](https://code.claude.com/docs/en/commands#all-commands) 设置检查仍可输入。要隐藏它，设置 `DISABLE_DOCTOR_COMMAND` 环境变量，或在 [`skillOverrides`](#override-skill-visibility-from-settings) 中加一条 `"doctor": "off"`。

内置 skills 与内置命令一起列在[命令参考](https://code.claude.com/docs/en/commands.md)中，在「用途」列标记为 **Skill**。

### 用 `/doctor` 检查你的设置

在 Claude Code 提示符下运行 `/doctor`，做一次设置检查，诊断问题并可以修复问题。Claude 先报告发现，在改动任何东西之前征求确认。检查覆盖这些方面：

* **安装健康**：重复或残留的安装、`PATH` 问题、无法解析的设置文件，以及你的[发布渠道](https://code.claude.com/docs/en/setup.md#configure-release-channel)上是否有更新版本
* **扩展**：未使用的 skills、MCP 服务器和插件相对于其上下文成本的情况，以及缓慢的 [hooks](https://code.claude.com/docs/en/hooks.md)
* **`CLAUDE.md` 文件**：与已提交版本重复的本地 `CLAUDE.md` 文件、Claude 可以从代码库推导出的已提交 [`CLAUDE.md` 内容](https://code.claude.com/docs/en/memory#my-claude-md-is-too-large)，以及仍然常驻加载的指导，Claude 会主动提出把它迁移到 skills 和按需加载的嵌套 `CLAUDE.md` 文件中
* **权限**：提议把[自动模式](https://code.claude.com/docs/en/permissions.md#permission-modes)设为你的默认权限模式，并[预先批准](https://code.claude.com/docs/en/permissions.md)你经常拒绝的只读命令
* **用量**：在 Pro、Max、Ultra、Team 或 Enterprise 套餐上，[`/usage` 建议的改动](https://code.claude.com/docs/en/costs#plan-usage-breakdown)可降低你的套餐用量，按最近 7 天衡量。Claude 会提出它能自己做的改动，其余作为建议报告，例如给你一条要运行的命令。用量检查需要 Claude Code v2.1.305 或更高版本，并且在[远程控制](https://code.claude.com/docs/en/remote-control.md)已连接时，`/doctor` 会略过它。

要只做安装诊断而不启动会话，在终端运行 `claude doctor`。

要审计你的指令而不是设置，在 Claude Code 提示符下运行 `/doctor prompt-audit`。Claude 会[检查你的 `CLAUDE.md` 文件、skills 和其他配置](https://code.claude.com/docs/en/memory#audit-your-instruction-files)是否有过时或冲突的指令，而不做设置检查。`prompt-audit` 子命令需要 Claude Code v2.1.283 或更高版本。

### 运行并验证你的应用

三个内置 skills 协同工作，用来启动你的应用，并对照运行中的应用确认改动，而不只是依赖测试：

| Skill | 用途 |
| :- | :- |
| `/run` | 启动并驱动你的应用，看到某处改动生效 |
| `/verify` | 构建并运行你的应用，确认代码改动达到了预期效果，而不退回到测试或类型检查 |
| `/run-skill-generator` | 教会 `/run` 和 `/verify` 如何构建和启动你的项目 |

`/run` 和 `/verify` 无需设置即可工作。它们从你的项目类型（CLI、服务器、TUI、浏览器驱动）以及 README、`package.json` 或 `Makefile` 中的内容推断启动方式。对于需要超出标准启动之外的东西的项目——数据库、env 文件、图形会话、多步构建——这种推断会变得不可靠。

`/run-skill-generator` 则把配方记录下来。它让应用在干净环境中跑起来，捕捉奏效的做法（安装命令、环境变量、启动脚本），并把它提交为 `.claude/skills/run-<name>/` 下的项目级 skill。此后，`/run`、`/verify` 以及仓库中任何其他 agent 都按记录的配方执行，而不再重新摸索。每个项目运行一次 `/run-skill-generator`，如果构建或启动流程变了再运行一次。

`/verify` 也能记录自己的配方。当它必须在没有记录配方的情况下构建并驱动你的应用时，它会把奏效的做法写到仓库根目录的 `.claude/skills/verify/SKILL.md`，在 monorepo 中则写到被触及的包目录，以便之后的运行和其他 agent 遵循同样的步骤。在仓库根目录，记录下来的 skill 会替代内置的 `/verify`。

只有在某次运行被带错方向时（例如某条命令失败或缺少某个步骤），Claude 才会编辑记录文件，所以你可以提交该文件而不会产生每个会话都不同的 diff。

### 在每次提交前运行你的检查

当一个会话启动时已经有名为 `verify` 或 `simplify` 的 skill 就位，Claude Code 的提交指令会告诉 Claude 在每次提交前运行它，文档或测试的改动除外。这需要 Claude Code v2.1.286 或更高版本。会话开始时若满足这些条件，Claude 就会得到该指令：

* **位置**：该 skill，或 `.claude/commands/` 中同名的文件，从企业、个人或项目[位置](#where-skills-live)加载。内置 skills、插件 skills 和你 claude.ai 账号的 skills 不算。
* **调用**：Claude 可以调用该 skill。如果你已经[阻止 Claude 调用它](#control-who-invokes-a-skill)，例如用 `disable-model-invocation: true`，Claude 就得不到该指令。
* **Git 指令**：你没有关闭 [`includeGitInstructions`](https://code.claude.com/docs/en/settings-reference#includegitinstructions)。关闭它会连同其余内置的提交和 PR 指令一起移除此指令。

### 处理 Claude API 项目

内置的 `/claude-api` skill 会为你的项目语言加载 [Claude API](https://platform.claude.com/docs/en/api/overview) 和 [Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) 参考资料。当你的代码导入 `anthropic` 或 `@anthropic-ai/sdk` 时，Claude 也会自动激活它。

要启动该 skill 的某个工作流，在 Claude Code 提示符下于 skill 名后输入子命令，例如 `/claude-api migrate`。表格列出每个子命令做什么，以及包含它的最早 Claude Code 版本。`migrate` 和 `managed-agents-onboard` 早于 v2.1.221，即表格追踪的最早版本。

| 子命令 | 作用 | 最低版本 |
| :- | :- | :- |
| `migrate` | 把你现有的 Claude API 代码更新到较新的模型 | 早于 v2.1.221 |
| `upgrade` | 把项目的 Anthropic SDK 升级到新的大版本，并为破坏性变更更新代码 | v2.1.236 或更高 |
| `api-version` | 为较新的 [API 版本](https://platform.claude.com/docs/en/api/versioning)更新你的 Claude API 代码，然后把请求切换到该版本 | v2.1.307 或更高 |
| `managed-agents-onboard` | 走一遍创建新 Managed Agent 的流程 | 早于 v2.1.221 |
| `managed-agents-onboard <url>` | 构建 URL 页面所描述的 Managed Agent，例如 [Managed Agents 文档](https://platform.claude.com/docs/en/managed-agents/overview)中的某一页 | v2.1.290 或更高 |
| `managed-agents-onboard <quickstart-name>` | 构建 Console 的某个快速入门模板，例如 `deep-researcher`。如果你给的是一个不是模板名的词，Claude 会列出有效名称 | v2.1.290 或更高 |
| `managed-agents-secure [<agent-id>]` | 读取某个 Managed Agent 的设置，并报告哪些地方符合《[保护你的 Managed Agents 部署](https://platform.claude.com/docs/en/managed-agents/secure-deployment)》指南、哪些地方与之不同。需要 [`ant` CLI](https://platform.claude.com/docs/en/cli-sdks-libraries/cli/quickstart) | v2.1.304 或更高 |
| `prompt-audit` | 标出你的提示词、skills 和工具描述中为旧模型写的指令，并以 diff 形式提出修正 | v2.1.221 或更高 |
| `cost-optimize` | 分析你项目 Claude API 花费的去向，并就提示词缓存、裁剪不需要的输入输出 token、批处理、effort 和模型选择等选项提出节省建议，每次一项改动 | v2.1.247 或更高 |
| `latency-optimize` | 找出你现有 Claude API 代码中时间花在哪里，并提出减少人们等待时间的改动 | v2.1.319 或更高 |
| `build-eval` | 为你的 Claude 驱动应用构建一套 eval 集 | v2.1.259 或更高 |
| `hillclimb` | 针对已有的 eval 反复改进你的应用 | v2.1.259 或更高 |
| `preserved-thinking-migration` | 找出你的集成对早前轮次、系统提示词或工具列表所做的、会使[保留式思考](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking)块失效的编辑，测量每一处丢掉了多少推理，并逐条提出修正，每次改动后重新测量 | v2.1.282 或更高 |

## 入门

### 创建你的第一个 skill

这个示例创建一个 skill，用来汇总你的 git 仓库中未提交的改动，并标出任何有风险的地方。它在 Claude 读取之前把实时 diff 拉进提示词，所以回答基于你实际的工作树，而不是 Claude 从打开的文件里猜测的内容。当你问到自己的改动时，Claude 会自动加载该 skill，你也可以用 `/summarize-changes` 直接调用它。

**1. 创建 skill 目录**

在个人 skills 文件夹中为该 skill 创建一个目录。个人 skills 在你所有项目中都可用。

```bash
mkdir -p ~/.claude/skills/summarize-changes
```

**2. 编写 SKILL.md**

每个 skill 都需要一个 `SKILL.md` 文件，分两部分：`---` 标记之间的 YAML 前置元数据，告诉 Claude 何时使用该 skill；以及 Markdown 内容，包含 skill 运行时 Claude 遵循的指令。目录名，或你设置的 `name` 前置字段，成为你输入的命令，`description` 帮助 Claude 决定何时自动加载该 skill。

把它保存到 `~/.claude/skills/summarize-changes/SKILL.md`：

```yaml
---
description: Summarizes uncommitted changes and flags anything risky. Use when the user asks what changed, wants a commit message, or asks to review their diff.
---

## Current changes

!`git diff HEAD`

## Instructions

Summarize the changes above in two or three bullet points, then list any risks you notice such as missing error handling, hardcoded values, or tests that need updating. If the diff is empty, say there are no uncommitted changes.
```

`` !`git diff HEAD` `` 这一行使用了[动态上下文注入](#inject-dynamic-context)：Claude Code 运行该命令，并在 Claude 看到 skill 内容之前用其输出替换该行，所以指令到达时当前 diff 已经内联其中。

**3. 测试该 skill**

打开一个 git 项目，对任意文件做个小改动，然后运行 `claude` 启动 Claude Code。你可以用两种方式测试该 skill。

**让它自动调用**，问一些与描述匹配的内容：

```text
What did I change?
```

**或者直接调用**，用 skill 名：

```text
/summarize-changes
```

两种方式下，Claude 都应回复一段简短的改动摘要和一份风险清单。

## 选择 skills 从哪里加载

把 skill 保存在哪里，决定了哪些会话会加载它。保存在主目录下，每个项目都能得到它；提交到仓库，与在那里工作的所有人共享；或者通过插件或托管设置分发，覆盖整个团队。

| 位置 | 路径 | 加载于 |
| :- | :- | :- |
| 企业 | [托管设置目录](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)中的 `.claude/skills/<skill-name>/SKILL.md` | 你的组织部署它的机器上的所有用户 |
| 个人 | `~/.claude/skills/<skill-name>/SKILL.md` | 你这台机器上的所有项目，但不包括 [Cowork 或云会话](#skills-in-cowork-and-cloud-sessions) |
| 项目 | `.claude/skills/<skill-name>/SKILL.md` | 此仓库中的会话。对于项目的云线程，查看[哪些线程会加载它](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories)。提交它，让你的团队也能得到 |
| 嵌套 | `<subdir>/.claude/skills/<skill-name>/SKILL.md` | 在 `<subdir>` 中或其下启动的会话。在它之上启动的会话，可以在 Claude 处理该处文件时加载该 skill。参见 [monorepo 与子目录](#discovery-from-parent-and-nested-directories)。对于项目的云线程，查看[哪些线程会加载它](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories) |
| 附加目录 | 你用 `--add-dir` 传入的目录中的 `.claude/skills/<skill-name>/SKILL.md` | 该会话。参见[项目之外的目录](#skills-from-additional-directories) |
| 插件 | `<plugin>/skills/<skill-name>/SKILL.md` | [插件](https://code.claude.com/docs/en/plugins/overview.md)启用的地方，形式为 `/plugin-name:skill-name` |
| claude.ai 账号 | 为你的 claude.ai 账号启用的 skills | Cowork 会话、云会话，以及你用该账号登录的终端会话。参见[从 claude.ai 同步的 skills](#how-synced-skills-behave) |

Skill 文件夹还遵循这些规则：

* **符号链接文件夹**：企业、个人或项目位置中的 `<skill-name>` 条目可以是指向磁盘其他位置目录的符号链接。Claude Code 从目标读取 `SKILL.md`，即使多个位置指向同一目标也只加载一次该 skill。插件 skills [对符号链接的处理不同](https://code.claude.com/docs/en/plugins/host-marketplace.md#share-files-within-a-marketplace-with-symlinks)。
* **保留名 `synced`**：不要把 skill 文件夹命名为 `synced`，任何大小写都不行。Claude Code 用 `~/.claude/skills/synced/` 存放[从 claude.ai 下载的 skills](#where-synced-skills-load)，并会跳过你在企业、个人和项目位置以此名编写的 skill。
* **保留名 `anthropic-skills`**：在插件之外，名为 `anthropic-skills` 或以 `anthropic-skills:` 开头的 skill 文件夹或命令文件不会加载。参见[为同步 skills 保留的名称](#names-reserved-for-synced-skills)。
* **名称中的字符**：在插件之外，名称含零宽空格或 `<` 之类字符的 skill 文件夹不会加载。参见 [skill 名称不能包含的字符](#characters-a-skill-name-cant-hold)。
* **命令文件**：`.claude/commands/` 中的 Markdown 文件是较旧的格式，仍然可用。它支持相同的[前置元数据](#frontmatter-reference)，但 `name` 和 `paths` 除外。要找出你输入以调用它的名称，参见 [skill 如何获得它的命令名](#how-a-skill-gets-its-command-name)。新工作优先用 skill，因为 skills 还支持[支持文件](#add-supporting-files)。
* **把 skill 文件夹当作插件**：在个人或项目 skill 文件夹中加入 `.claude-plugin/plugin.json`，Claude Code 就能把它作为名为 `<name>@skills-dir` 的[插件](https://code.claude.com/docs/en/plugins/loading.md#plugins-shared-through-a-repository)加载，带自己的 agents、hooks 和 MCP 服务器。在项目的 `.claude/skills/` 中，这需要先接受工作区信任对话框；在任一位置，都需要你的管理员没有[阻止 skills 目录插件](https://code.claude.com/docs/en/plugins/loading.md#skills-directory-plugins-blocked-by-managed-settings)。

### 在 monorepo 和子目录中加载 skills

Claude Code 从你启动它的目录以及直到仓库根的每个父目录的 `.claude/skills/` 加载项目 skills，所以在 `packages/frontend/` 启动仍能取到根目录定义的 skills。在 v2.1.246 或更高版本上[用 `/cd` 移动会话](https://code.claude.com/docs/en/permissions#move-the-session-to-another-directory)时，Claude Code 会加上新目录的项目 skills。

在链接的 [git worktree](https://code.claude.com/docs/en/worktrees.md)（你用 `--worktree` 或 `git worktree add` 创建）中运行的会话里，Claude Code 只向上搜索到 worktree 根。在 Claude Code v2.1.277 或更高版本上，当该 worktree 检出在根目录没有 `.claude/skills` 目录时，Claude Code 改为加载主检出的项目 skills。参见 [worktree 与主检出共享什么](https://code.claude.com/docs/en/worktrees.md#what-worktrees-share-with-the-main-checkout)。

位于你启动目录之下的 `.claude/skills/` 目录中的 skills 不会在启动时加载。它们在 Claude 第一次读取或编辑该子目录中的文件时加载，并在会话余下时间保持可用。在此之前，它们不出现在 `/` 菜单里，你也不能按名称调用它们。要更早加载，用该子目录的路径运行 `/add-dir`，这需要 Claude Code v2.1.257 或更高版本。对于从桌面应用启动的 worktree 会话，参见 [worktree 与主检出共享什么](https://code.claude.com/docs/en/worktrees.md#what-worktrees-share-with-the-main-checkout)。

> [!NOTE]
>
> 在[沙箱](https://code.claude.com/docs/en/sandboxing.md)打开期间，以及关闭沙箱后重启之前，当 Claude 处理嵌套 skill 所在子目录中的文件时，这些嵌套 skills 不会加载。要使用它们，在该子目录中启动 Claude Code，或用 `/cd` 切到它的路径。

当嵌套 skill 的目录名与另一个 skill 的名称相同时，两者都保持可用。根目录有一个 `deploy` skill，`apps/web/.claude/skills/` 中还有一个时：

* `/deploy` 运行根 skill。Claude Code 还会向 Claude 列出带目录限定的变体，并附上指令：调用其目录包含它正在处理文件的那个，这样嵌套 skill 仍适用于 `apps/web/` 中的工作。
* `/apps/web:deploy` 单独运行嵌套 skill。它的描述会指明它适用的目录。

### 从项目之外的目录加载 skills

当你用 `--add-dir` 或 `/add-dir` 添加目录时，Claude Code 会加载该目录 `.claude/skills/` 中的 skills，以及它的 `.claude/commands/` 和 `.claude/agents/`。Agent SDK 通过 TypeScript 的 [`additionalDirectories`](https://code.claude.com/docs/en/agent-sdk/typescript#options) 或 Python 的 [`add_dirs`](https://code.claude.com/docs/en/agent-sdk/python#claudeagentoptions) 添加的目录以同样方式加载，因为 SDK 把它们作为 `--add-dir` 传入。`settings.json` 中的 `permissions.additionalDirectories` 设置只授予文件访问，不加载其中任何一项。

Claude Code 会在启动时监视你通过 `--add-dir` 传入的目录中的 `.claude/skills/`，如[在会话期间编辑 skill](#live-change-detection)所述。它不监视所添加目录的 `.claude/commands/` 或 `.claude/agents/`，所以在那里改文件后要重启会话。

这些加载依赖 `project` [设置来源](https://code.claude.com/docs/en/agent-sdk/claude-code-features.md#control-filesystem-settings-with-settingsources)，该来源默认开启。[`strictPluginOnlyCustomization`](https://code.claude.com/docs/en/settings-reference#strictpluginonlycustomization) 策略、[bare 模式](https://code.claude.com/docs/en/headless.md#start-faster-with-bare-mode)和 [`--safe-mode`](https://code.claude.com/docs/en/cli-reference#cli-flags) 各自会进一步限制它们，如那些页面所述。添加的目录会加载什么（包括 `CLAUDE.md` 和插件设置）的完整表格，参见[附加目录授予文件访问，而非配置](https://code.claude.com/docs/en/permissions.md#additional-directories-grant-file-access-not-configuration)。

#### 从附加目录运行同名 skill

当附加目录的 skill 文件夹名与企业、个人或项目 skill，或与更早添加的目录中的 skill 冲突时，该 skill 会得到一个前缀。要运行它，在 Claude Code 提示符下输入 `/<prefix>:<skill-name>`。`/` 菜单会以带前缀的名称列出该 skill，[skill 如何获得它的命令名](#how-a-skill-gets-its-command-name)说明前缀从何而来。该名称需要 Claude Code v2.1.309 或更高版本。

例如，用 `--add-dir ../cli`，且你的项目和 `../cli` 中都有 `verify` skill：

* `/verify` 运行你项目的 skill
* `/cli:verify` 运行 `../cli` 中的 skill

### 处理同名的 skills

当两个 skill 共享目录名或文件名时，每个来自哪里决定了 `/name` 运行哪一个。对于由前置元数据 `name` 字段设定的名称，参见 [skill 如何获得它的命令名](#how-a-skill-gets-its-command-name)。

| 同名出现在 | 运行哪一个 |
| :- | :- |
| 企业、个人、项目中的两个 | 企业优先于个人，个人优先于项目。当 `~/.claude/skills/` 和项目的 `.claude/skills/` 中都有 `deploy` 时，`/deploy` 运行个人那个 |
| 上述任一位置与[内置 skill](#bundled-skills) | 你的 skill，除非 Claude Code 保留了该名称。项目中的 `doctor` skill 替代 `/doctor`，别名 `/checkup` 仍运行内置 skill。要在本地终端会话中确认你的 skill 已加载，去 `/skills` 里找，该菜单不列内置 skills |
| 上述任一位置与[内置命令](https://code.claude.com/docs/en/commands.md) | 在本地终端会话中，你的 skill 替代内置命令，但不替代它的别名。项目中的 `usage` skill 替代 `/usage`，内置别名 `/cost` 仍运行内置命令 |
| 一个 skill 与 `.claude/commands/` 中的一个文件 | 该 skill |
| 你的 skill 或命令名为 `ship`、`ship-local` 或 `steward` | 在 `/ship` 可用的地方，是内置的 `/ship` 或 `/steward`。Claude Code [不加载你的](https://code.claude.com/docs/en/ship-command-troubleshooting.md#a-custom-%2Fship-or-%2Fsteward-command-stopped-loading) |
| 项目根 skill 与嵌套 skill | 两者都加载。参见 [monorepo 与子目录](#discovery-from-parent-and-nested-directories) |
| 企业、个人或项目 skill 与[项目之外附加目录](#skills-from-additional-directories)中的 skill | 企业、个人或项目 skill，而附加目录的 skill 以带前缀的名称运行。参见[从附加目录运行同名 skill](#run-a-same-named-skill-from-an-added-directory) |
| 项目之外的两个[附加目录](#skills-from-additional-directories) | 先添加的目录中的 skill，按 `--add-dir` 或 `/add-dir` 的顺序。另一个以[带前缀的名称](#run-a-same-named-skill-from-an-added-directory)运行 |
| 插件 skill 与上述任一位置的 skill | 两者都加载，因为插件 skills 带命名空间，形式为 `/plugin-name:skill-name` |
| 上述任一项与[从你的 claude.ai 账号同步](#how-synced-skills-behave)的 skill 的短名 | 另一个 skill 或命令。同步的 skill 之后只以完整名称列出和运行。参见[当同步 skill 的名称与另一个命令匹配时](#when-a-synced-skill-name-matches-another-command) |

### 在 Cowork 和云会话中使用 skills

[Cowork](https://claude.com/product/cowork) 会话和[云会话](https://code.claude.com/docs/en/cloud-environments.md#what-carries-over-from-your-setup)，包括[云定时任务](https://code.claude.com/docs/en/routines.md)，不读取你机器上的 `~/.claude/skills/`。交互式和定时 Cowork 会话都加载为你的 claude.ai 账号启用的 skills，在会话开始时同步。在 [claude.ai/customize/skills/yours](https://claude.ai/customize/skills/yours) 管理这些 skills。

如果一个 skill 只存在于你机器上的 `~/.claude/skills/`，当[云定时任务](https://code.claude.com/docs/en/routines.md)调用它时，Claude Code 会报告未找到该 skill。这是因为每次运行都以全新的云会话开始。你可以通过 claude.ai 账号或仓库让某个个人 skill 在这些会话中可用：

* 对于 Cowork 会话、云会话以及[项目](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories)中的云线程，为你的 claude.ai 账号启用该 skill。[自托管环境中的某些会话](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#how-each-session’s-config-is-assembled)不加载你账号的 skills。
* 对于云会话，你也可以把 skill 提交到仓库的 `.claude/skills/`。对于项目，查看[哪些线程会加载它](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories)。只在你用户设置中启用的插件[不会在云会话中加载](https://code.claude.com/docs/en/cloud-environments.md#what-carries-over-from-your-setup)。

[桌面定时任务](https://code.claude.com/docs/en/desktop-scheduled-tasks.md)在你的机器上本地运行，所以它们确实会加载 `~/.claude/skills/`。

### 从 claude.ai 同步的 skills

如果你使用 Cowork 或云会话，或在终端用 claude.ai 账号登录 Claude Code，本节适用于你。在这些会话中，Claude Code 加载为你 claude.ai 账号启用的 skills，你无需做任何设置，如[同步 skills 在哪里加载](#where-synced-skills-load)所述。这些 skills 包括你在 claude.ai 设置中创建或开启的、你的组织在那里提供的，以及 Anthropic 的内置 skills 如 `pdf` 和 `xlsx`。

Claude Code 从你的账号下载同步的 skill，而不是读取你在会话运行机器上写的文件，所以它对同步 skills 施加了一些不适用于你存放在 [skills 位置](#where-skills-live)中的 skills 的规则。

#### 同步 skills 在哪里加载

在 Cowork 或云会话中，Claude Code 加载为你 claude.ai 账号启用的 skills，[Cowork 与云会话中的 skills](#skills-in-cowork-and-cloud-sessions)说明了如何选择这些会话得到哪些 skills。

在终端中，Claude Code 在你用 claude.ai 账号登录的会话里同步这些 skills。会话开始时，Claude Code 在后台把你账号的 skills 下载到 `~/.claude/skills/synced/`，然后在会话运行期间检查 claude.ai 上的变化。当检查发现某个 skill 在 claude.ai 上被添加、编辑或关闭时，Claude Code 会在运行中的会话里添加、更新或移除它，无需重启。终端会话中的同步需要 Claude Code v2.1.273 或更高版本。

会话空闲时，检查频率更低：

* **当你或 Claude 在会话中工作**：大约每 10 分钟检查一次。
* **当会话空闲**：大约每 40 分钟检查一次。当你再次在会话中输入时，如果上次检查已超过 10 分钟，Claude Code 会在几分钟内检查。

同步从不延迟启动，因为 Claude 只在调用某个 skill 时才等待它的下载。因此一次短的[非交互](https://code.claude.com/docs/en/headless.md)运行可能在新增 skill 下载完成前就结束，这种情况下之后的会话会下载它。要让非交互运行下载你的 skills 并在回答提示前等待列表就绪，把 [`CLAUDE_CODE_SYNC_SKILLS`](https://code.claude.com/docs/en/env-vars#variables) 设为 `1`。在 v2.1.273 之前，终端会话只在设置了该变量的 `-p` 运行中下载它们。

要不用 [`CLAUDE_CODE_SYNC_SKILLS`](https://code.claude.com/docs/en/env-vars#variables) 也能同步，终端会话必须[获取功能标志](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)并有一个 claude.ai `/login`。当 [profile 或联邦凭据](https://code.claude.com/docs/en/authentication.md#anthropic-profiles-and-federation-credentials)的优先级高于你的登录，或你设置了 `ANTHROPIC_AUTH_TOKEN`、`CLAUDE_CODE_OAUTH_TOKEN` 或 `apiKeyHelper` 时，该自动同步关闭。无论有没有 `CLAUDE_CODE_SYNC_SKILLS`，不同步的终端会话包括：

* 只有 `CLAUDE_CODE_OAUTH_TOKEN`、`~/.claude.json` 中无账号，或没有 claude.ai 凭据（例如只有 API 密钥）的会话
* [Claude apps 网关](https://code.claude.com/docs/en/claude-apps-gateway)会话、[第三方提供商](https://code.claude.com/docs/en/third-party-integrations.md)（如 Amazon Bedrock）上的会话，或你设置了 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 的会话
* [bare 模式](https://code.claude.com/docs/en/headless.md#start-faster-with-bare-mode)中的会话，或用 `--safe-mode` 启动的会话
* 托管设置[把 skills 锁定到插件来源](https://code.claude.com/docs/en/settings-reference.md#strictpluginonlycustomization-skills)的会话，或用省略 `user` 的 [`--setting-sources`](https://code.claude.com/docs/en/cli-reference#cli-flags) 列表启动的会话

如果你在会话期间用 `/login` 登录，重启 Claude Code 以开始同步。

更早的会话同步过的 skills 会留在磁盘上。Claude Code 在之后登录同一账号的会话中加载它们，即使无法访问 claude.ai。

Claude Code 只下载同步的 skills，从不上传。如果你或 Claude 编辑了 `~/.claude/skills/synced/` 下的文件，改动不会保存到你的 claude.ai 账号，之后的同步可能覆盖或移除它。要修改同步的 skill，在 claude.ai 上更新它；下次同步会下载新版本。

要查看哪些 skills 已同步，运行 `/skills`。菜单会在 `claude.ai sync` 下列出它们。

Anthropic 的一些 skills（如 `pdf` 和 `xlsx`）总是同步。其余的在 claude.ai 的 skills 设置中打开或关闭，以改变它是否同步。

要在某台机器上停止同步，在你的用户设置中把 [`syncClaudeAiSkills`](https://code.claude.com/docs/en/settings-reference#syncclaudeaiskills) 设为 `false`。Claude Code 停止下载，并在下次启动时把已同步的 skills 移到 `~/.claude/skills/.trash/`，不再加载它们。你的组织可以在 claude.ai 上关闭 Skills，从而为所有人关闭同步。要在保留 Skills 的同时停止同步，组织可以在[托管设置](https://code.claude.com/docs/en/managed-settings.md)中设置同一个键。

> [!NOTE]
>
> 如果你的组织在 claude.ai 上关闭 Skills，Claude Code 会移除已下载的 skills，它们不再加载。被移除的 skills 移到 `~/.claude/skills/.trash/`，你可以在 Claude Code [删除它们](https://code.claude.com/docs/en/claude-directory.md#cleaned-up-automatically)之前恢复文件。组织重新打开 Skills 后，Claude Code 会在下次同步时下载你启用的 skills。

#### 当同步 skill 的名称与另一个命令匹配时

你可以用短名 `/<name>` 调用同步的 skill，也可以用完整名称 `/anthropic-skills:<name>`。当另一个命令使用该短名时，`/<name>` 运行另一个命令，同步的 skill 只以 `/anthropic-skills:<name>` 运行。有一个本地 `deploy` skill 和一个同步的 `deploy` 时，`/deploy` 运行本地 skill，`/anthropic-skills:deploy` 运行同步的那个。在 v2.1.269 之前，同步的 skill 只有短名。

在 `/` 菜单、`/skills` 和 `/context` 中，同步的 skill 以短名显示；当另一个命令使用该短名时，以完整名称显示。在你的会话中运行 `/skills`。列表下方的一条说明会解释每个失去短名的同步 skill。如果你 `~/.claude/` 中的某个个人 skill 或命令文件使用了该名称，说明还会指出要重命名或删除什么来释放它。

从 v2.1.269 到 v2.1.280，这些列表以完整名称显示每个同步的 skill，且 `/skills` 没有这类说明；两者在 v2.1.281 中改变。

使用短名的命令可以是以下任一种：

* 内置命令或[内置 skill](#bundled-skills)，包括在你的会话中不可用的那种，例如在你关闭内置 skills 之后
* 任何[本地层级](#where-skills-live)的 skill，或 `.claude/commands/` 中的文件
* 插件 skill
* [MCP 提示词](https://code.claude.com/docs/en/mcp.md#use-mcp-prompts-as-commands)

Claude Code 会给同步的 skills 加标签，让你能看出它们来自哪里。`/skills` 菜单和 `/context` 把同步的 skills 归在 `claude.ai sync` 下，`/` 命令菜单把它们标记为来自 claude.ai。

比较名称时，Claude Code 忽略大小写、空格和不可见字符，并把全角字母和连字符变体这类兼容形式视为其普通等价形式。例如，名为 `Commit` 的同步 skill 和名为 `commit` 的本地 skill 算作同一名称，所以 `/commit` 继续运行你的本地 skill。

仅因与另一字母表中的形近字母不同而不同的名称，算作不同名称，`claude.ai sync` 标签就是区分两者的方式。这些检查和标签需要 Claude Code v2.1.228 或更高版本。

#### 为同步 skills 保留的名称

Claude Code 为从 claude.ai 同步的 skills 保留 `anthropic-skills` 这个名称，以及该命名空间内的每个名称，如 `anthropic-skills:pdf`。该名称在每个会话中都被保留。

* **一个 skill 文件夹、前置元数据 `name`、`.claude/commands/` 中的文件或子文件夹，或一个[已保存的工作流](https://code.claude.com/docs/en/workflows.md#save-the-workflow-for-reuse)**：它不会加载。[启动通知](https://code.claude.com/docs/en/errors.md#a-skill-command-or-workflow-wasnt-loaded-because-its-name-is-reserved)会指出第一个要重命名或编辑的项。
* **名为 `anthropic-skills` 的插件**：它会加载。当它的某个 skill 与同步 skill 都名为 `<name>` 时，`/anthropic-skills:<name>` 运行同步的 skill。
* **名为 `anthropic-skills` 的 MCP 服务器**：它会连接，其工具可用，但[它的提示词不会作为命令出现](https://code.claude.com/docs/en/mcp.md#use-mcp-prompts-as-commands)。在你的 MCP 配置中重命名该服务器即可列出它们。

#### Claude Code 如何处理同步 skill 的前置元数据

Claude Code 对同步 skill 的前置元数据应用两条规则：

* 前置元数据在每种会话中都生效，所以 `allowed-tools` 授权会走正常的[权限流程](https://code.claude.com/docs/en/permissions.md)。如果你的组织设置了 `allowManagedPermissionRulesOnly`，该授权[不生效](#when-only-managed-permission-rules-apply)。
* Claude Code 会清理 skill 提供的显示文本，例如它的描述。它会移除控制字符，并且在到达 Claude 的文本（如描述）中还会转义尖括号，使文本无法模仿 Claude Code 的内部格式。这种清理需要 Claude Code v2.1.228 或更高版本。

#### Claude Code 如何处理同步 skill 的正文

Claude Code 如何处理同步 skill 的正文，取决于会话在哪里运行：

* 在云会话中，正文保持本地 skill 的行为，因为会话在隔离容器中运行。
* 在你桌面上的 Cowork 会话中，正文保持本地 skill 的行为，只是 Claude Code 会把每个 `!` 命令行替换为 [`disableSkillShellExecution` 占位符](#inject-dynamic-context)，就像它对你在那里提供的每个 skill 所做的那样。
* 在终端或 VS Code 会话中，[`!` 命令](#inject-dynamic-context)可以在通常的[权限检查](#permission-checks-on-injected-commands)下运行。要阻止它们，打开 [`disableSkillShellExecution`](https://code.claude.com/docs/en/settings-reference#disableskillshellexecution) 设置，它也会阻止你自己的 skills 和插件中的 `!` 命令。

在终端或 VS Code 会话中，同步 skill 的 `!` 行、`@` 文件引用以及 `${CLAUDE_PROJECT_DIR}` 和 `${CLAUDE_SESSION_ID}` 占位符也可能以字面文本形式到达 Claude。

### 来自 MCP 服务器的 skills

[MCP 服务器可以提供 skills](https://code.claude.com/docs/en/mcp.md#use-skills-from-mcp-servers)。使用它们需要 Claude Code v2.1.331 或更高版本。Claude 以 [MCP 资源](https://code.claude.com/docs/en/mcp.md#use-mcp-resources)的形式从服务器读取 skill 的支持文件。关于提示词和规则，参见 [MCP skills 的审批](https://code.claude.com/docs/en/mcp.md#approvals-for-mcp-skills)。

#### 不适用的 skill 特性

因为内容由服务器提供，你无法在 MCP skill 中使用[本地 skills](#where-skills-live)的这些特性：

* **前置元数据字段**：Claude Code 忽略 `allowed-tools`、`disallowed-tools`、`hooks`、`model`、`effort`、`context`、`agent`、`background`、`shell`、`paths` 和 `metadata`
* **[`!` 命令](#inject-dynamic-context)**：它们不运行
* **`@` 引用**：文件不会被附加
* **`${CLAUDE_PROJECT_DIR}` 和 `${CLAUDE_SESSION_ID}`**：不会被替换

### 在会话期间编辑 skill

Claude Code 会监视 skill 目录的文件变化，[bare 模式](https://code.claude.com/docs/en/headless.md#start-faster-with-bare-mode)除外。当你在 `~/.claude/skills/`、项目的 `.claude/skills/`，或 `--add-dir` 目录内的 `.claude/skills/` 下添加、编辑或移除 skill 时，Claude Code 会在当前会话中拾取改动。

如果新 skill 没有出现，运行 [`/reload-skills`](https://code.claude.com/docs/en/commands#all-commands)。

> [!NOTE]
>
> 实时变更检测覆盖 `SKILL.md` 文本。对于同时也是[插件](https://code.claude.com/docs/en/plugins/loading.md#plugins-shared-through-a-repository)的 skill 文件夹，对 `.mcp.json`、`agents/` 和 `output-styles/` 的改动需要 `/reload-plugins` 才能生效。对 `hooks/` 的改动也需要，例外是 [mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 的模块文件在[自行重载](https://code.claude.com/docs/en/env-vars.md)时。

### 移除 skill

如何移除 skill 取决于它来自哪里：

* **个人或项目 skill**：删除 skill 的目录，`~/.claude/skills/<skill-name>/` 或 `.claude/skills/<skill-name>/`。Claude Code [会在当前会话中把它从 `/skills` 移除](#live-change-detection)；Claude Code 已从它加载的内容遵循 [skill 内容生命周期](#skill-content-lifecycle)。
* **企业 skill**：管理员从[托管设置目录](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)内的 `.claude/skills/` 删除该 skill 的目录，例如 Linux 上的 `/etc/claude-code/.claude/skills/<skill-name>/`。
* **插件 skill**：从 `/plugin` 菜单禁用或卸载提供它的插件，或运行 `/plugin uninstall <plugin-name>@<marketplace-name>`。Claude Code 在[改动生效](https://code.claude.com/docs/en/plugins/cli-reference.md#reload-plugins)时或你重启时卸载该插件的 skills。
* **从 claude.ai 同步的 skill**：在你的 claude.ai 账号中关闭该 skill，位置与你[启用它](#skills-in-cowork-and-cloud-sessions)的地方相同。Claude Code 会在下次[同步你的 skills](#where-synced-skills-load)时把它从 `~/.claude/skills/synced/` 移除。如果你改为手动删除该目录，只要该 skill 在 claude.ai 上仍启用，下次同步就会再次下载它。
* **内置 skill**：把 [`disableBundledSkills`](#bundled-skills) 设为 `true` 以关闭内置 skills，或在 [`skillOverrides`](#override-skill-visibility-from-settings) 中把某个 skill 设为 `"off"` 以隐藏它。

要保留个人或项目 skill 但阻止 Claude 自行调用它，在其前置元数据中设置 [`disable-model-invocation: true`](#control-who-invokes-a-skill)；当你不想编辑文件时，在 [`skillOverrides`](#override-skill-visibility-from-settings) 中设为 `"user-invocable-only"`。

## 配置 skills

Skills 通过 `SKILL.md` 顶部的 YAML 前置元数据和其后的 Markdown 内容来配置。

### skill 内容的类型

Skill 文件可以包含任何指令，但想清楚你打算如何调用它们，有助于决定写什么：

**参考内容**向 Claude 添加适用于你当前工作的知识。约定、模式、风格指南、领域知识。这类内容内联运行，所以 Claude 能在你的对话上下文旁边使用它。

```yaml
---
name: api-conventions
description: API design patterns for this codebase
---

When writing API endpoints:
- Use RESTful naming conventions
- Return consistent error formats
- Include request validation
```

**任务内容**给 Claude 针对具体操作的逐步指令，例如部署、提交或代码生成。这些往往是你想用 `/skill-name` 直接调用、而不是让 Claude 决定何时运行的操作。加上 `disable-model-invocation: true` 可防止 Claude 自动触发它。下面的示例加上 `context: fork`，让 skill 在自己的子智能体上下文中运行；参见[在子智能体中运行 skills](#run-skills-in-a-subagent)。

```yaml
---
name: deploy
description: Deploy the application to production
context: fork
disable-model-invocation: true
---

Deploy the application:
1. Run the test suite
2. Build the application
3. Push to the deployment target
```

让正文本身保持简洁。skill 一旦加载，它的内容会[在后续轮次中留在上下文里](#skill-content-lifecycle)，所以每一行都是会反复产生的 token 成本。说明要做什么，而不是叙述怎么做或为什么，并套用你对 [CLAUDE.md 内容](https://code.claude.com/docs/en/best-practices.md#keep-claude-md-short)所用的同一套简洁标准。

### 前置元数据参考

用 `SKILL.md` 顶部 `---` 标记之间的 YAML [前置元数据](https://code.claude.com/docs/en/glossary.md#frontmatter)配置 skill，并在闭合的 `---` 之后以 Markdown 写 skill 的指令。字段名用小写单词、以连字符分隔，`when_to_use` 除外。`.claude/commands/` 中的[命令文件](#where-skills-live)接受相同字段，但 `name` 和 `paths` 除外。这个示例设置了四个字段：

```yaml
---
name: my-skill
description: What this skill does
disable-model-invocation: true
allowed-tools: Read Grep
---

Your skill instructions here...
```

所有字段都是可选的。只推荐 `description`，好让 Claude 知道何时使用该 skill。字段名必须与表格完全一致，连字符也包括在内：Claude Code 会忽略它不认识的字段而不报错。布尔字段除 `true` 和 `false` 外，还接受任意大小写的 `yes`、`no`、`on`、`off`、`1` 和 `0`。

只有当开头的 `---` 是文件第一行时，Claude Code 才读取前置元数据。否则它把整个文件（包括 `---` 标记）当作 skill 内容。如果标记之间的 YAML 无法解析，skill 仍会加载，但不设置任何字段；参见 [skill 未触发](#skill-not-triggering)以找出并修复错误。

| 字段 | 必填 | 说明 |
| :- | :- | :- |
| `name` | 否 | `/` 菜单中显示的命令名。默认取目录名。该字段与你输入以调用 skill 的名称如何相互作用，参见 [skill 如何获得它的命令名](#how-a-skill-gets-its-command-name)。 |
| `description` | 推荐 | 该 skill 做什么以及何时使用。Claude 用它决定何时应用该 skill。如果省略，使用 Markdown 内容的第一行非空行。把关键用例放在最前：在 skill 列表中，`description` 与 `when_to_use` 合并后的文本会截断到 1,536 个字符，以减少上下文用量。文本中的尖括号会[显示为 `&lt;` 和 `&gt;`](#angle-brackets-in-a-skill-description)。 |
| `when_to_use` | 否 | 关于 Claude 何时应调用该 skill 的额外上下文，例如触发短语或示例请求。在 skill 列表中追加到 `description` 之后，并计入 1,536 字符上限。 |
| `argument-hint` | 否 | 自动补全时显示的提示，指示期望的参数。示例：`[issue-number]` 或 `[filename] [format]`。 |
| `arguments` | 否 | 用于 skill 内容中 [`$name` 替换](#available-string-substitutions)的命名位置参数。接受空格分隔的字符串或 YAML 列表。名称按顺序映射到参数位置。 |
| `disable-model-invocation` | 否 | 设为 `true` 可阻止 Claude 自动加载该 skill。用于你想用 `/name` 手动触发的工作流。它也会阻止该 skill [预加载到子智能体](https://code.claude.com/docs/en/sub-agents.md#preload-skills-into-subagents)，并阻止在以该 skill 为提示词的[会话级定时任务](https://code.claude.com/docs/en/scheduled-tasks.md)触发时运行。默认：`false`。 |
| `user-invocable` | 否 | 当只应由 Claude 调用该 skill 时设为 `false`：Claude Code 会把它从 `/` 菜单隐藏，且在你输入 `/name` 时不运行它。用于用户不应直接调用的背景知识。默认：`true`。 |
| `allowed-tools` | 否 | 在调用该 skill 的那一轮中，Claude 无需请求权限即可使用的工具。你发送下一条消息时授权清除。接受空格或逗号分隔的字符串，或 YAML 列表。参见[为 skill 预先批准工具](#pre-approve-tools-for-a-skill)。 |
| `disallowed-tools` | 否 | 该 skill 活动期间从 Claude 可用工具池中移除的工具，例如后台循环用的 `AskUserQuestion` 工具。接受空格或逗号分隔的字符串，或 YAML 列表。在主对话中，发送消息、结束调用该 skill 的那一轮后，限制清除。与拒绝规则一样，只要还有其他工具存在，该字段就不能移除 [`EndConversation`](https://code.claude.com/docs/en/tools-reference#endconversation-tool-behavior) 工具。 |
| `model` | 否 | 当你[用 `/name` 运行该 skill](#where-you-write-the-skills-name)时，该轮使用的模型。接受 [`/model`](https://code.claude.com/docs/en/model-config) 的值，或 `inherit` 表示当前活动模型。当 Claude 运行该 skill 时，会话保持自己的模型。在计划模式、[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)或[模型限制](https://code.claude.com/docs/en/model-config.md#restrict-model-selection)下也可能如此。配合 `context: fork` 时，该值是分叉出的子智能体的[每次调用模型](https://code.claude.com/docs/en/sub-agents.md#choose-a-model)。 |
| `effort` | 否 | 当前轮余下时间的 [effort 级别](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)。覆盖会话的 effort 级别，但不覆盖 [`CLAUDE_CODE_EFFORT_LEVEL`](https://code.claude.com/docs/en/env-vars#variables) 环境变量。配合 `context: fork` 时，该值设定分叉子智能体的 effort 级别。对在另一模型上分叉的情况，参见[子智能体与队友的 effort 级别](https://code.claude.com/docs/en/model-config.md#effort-level-of-subagents-and-teammates)。可选值：`low`、`medium`、`high`、`xhigh`、`max`；可用级别取决于模型。 |
| `context` | 否 | 设为 `fork` 可在分叉的子智能体上下文中运行。参见[在子智能体中运行 skills](#run-skills-in-a-subagent)。 |
| `agent` | 否 | 设置 `context: fork` 时使用哪种子智能体类型。 |
| `background` | 否 | 仅在 `context: fork` 时适用。设为 `false` 可在调用该 skill 的那一轮中等待分叉子智能体的结果，而不是[在后台运行](#run-skills-in-a-subagent)。默认：`true`。 |
| `hooks` | 否 | hook 定义，为按事件名（如 `PreToolUse`）键控的 YAML 映射。配置格式、`once` 选项和 [skill hooks 的限制](https://code.claude.com/docs/en/hooks.md#limits-on-skill-hooks)，参见[skills 和 agents 中的 hooks](https://code.claude.com/docs/en/hooks.md#hooks-in-skills-and-agents)。 |
| `paths` | 否 | 激活该 skill 的文件的 glob 模式，为逗号分隔的字符串或 YAML 列表。按与[路径特定规则](https://code.claude.com/docs/en/memory.md#path-specific-rules)相同的格式书写，相对于你的[主工作目录](https://code.claude.com/docs/en/permissions.md#working-directories)。[某些情况](#skill-paths-dont-match)改用 Claude 的当前目录。 |
| `shell` | 否 | 本 skill 中 `` !`command` `` 和 ` ```! ` 块使用的 shell。接受 `bash` 或 `powershell`。默认为 `bash`，在没有 Git Bash 的 Windows 上为 `powershell`。设为 `powershell` 时，在 [PowerShell 工具](https://code.claude.com/docs/en/tools-reference.md#powershell-tool)启用的情况下通过 PowerShell 运行这些命令。参见[注入的命令如何运行](#how-injected-commands-run)。 |
| `metadata` | 否 | 供你自己的键值数据使用的自由格式 YAML 映射，例如授权或目录字段，由你自己的工具从 `SKILL.md` 读取。Claude Code 不依据其内容行动，并会丢弃不是映射的值。不要把 `paths` 这类前置元数据字段名复用为键。 |
| `license` | 否 | 覆盖该 skill 的许可证。[Agent Skills](https://agentskills.io) 规范的一部分；参见[在 Claude Code 之外使用 skill 前置元数据](#using-skill-frontmatter-outside-claude-code)。Claude Code 接受该字段但不据此行动。 |
| `compatibility` | 否 | 该 skill 的环境要求，例如目标产品或系统前提，由 [Agent Skills](https://agentskills.io) 规范定义；参见[在 Claude Code 之外使用 skill 前置元数据](#using-skill-frontmatter-outside-claude-code)。接受最多 500 个字符的字符串。Claude Code 接受该字段但不据此行动。 |

#### 在 Claude Code 之外使用 skill 前置元数据

Claude Code 接受上表中的每个字段。在 Claude Code 之外，你只能使用 [Agent Skills](https://agentskills.io) 规范中的字段：

| 分发路径 | 可用的前置元数据字段 |
| :- | :- |
| [任何层级](#where-skills-live)的 Claude Code skills，包括[插件](https://code.claude.com/docs/en/plugins/overview.md) skills | 上表中的每个字段 |
| claude.ai skill 上传、Skills API，以及用 [anthropics/skills](https://github.com/anthropics/skills) 的 `package_skill.py` 打包 | `name`、`description`、`license`、`compatibility`、`metadata`、`allowed-tools` |

当你为 claude.ai 账号启用某个个人 skill（例如为了在 [Cowork 和云会话](#skills-in-cowork-and-cloud-sessions)及定时任务中使用它）时，你把它上传到 claude.ai。同样的规则适用于该上传。

如果你加入了规范不允许的任何字段，打包或上传会以硬错误失败，而不是忽略该字段：

```
Unexpected key(s) in SKILL.md frontmatter: argument-hint. Allowed properties are: allowed-tools, compatibility, description, license, metadata, name
```

把前置元数据限制为规范的六个字段，就能避免上面的意外键错误。[Agent Skills 规范](https://agentskills.io)和 [Skills API 要求](https://docs.claude.com/en/api/skills-guide)定义了那些路径会校验的其他所有内容。仅 Claude Code 支持的正文特性（如[动态上下文注入](#inject-dynamic-context)）在 claude.ai 聊天或通过 API 中不起作用。Claude Code 接受全部六个字段，所以遵循规范的前置元数据在 Claude Code 中无需改动即可加载。

#### skill 如何获得它的命令名

你输入以调用 skill 的命令来自 skill 文件所在的位置，对于 skill 目录和插件 skills，还来自前置元数据的 `name` 字段。在个人或项目 skill 目录中，除非另一个命令已使用该名称，`name` 设定 `/` 菜单显示且你输入的命令。目录名也能调用该 skill。在插件 skill 中，`name` 设定命令的最后一段，插件前缀保持不变。

下表列出每种布局下命令名的来源：

| skill 位置 | 命令名来源 | 示例 |
| :- | :- | :- |
| `~/.claude/skills/` 或 `.claude/skills/` 下的 skill 目录 | 前置元数据 `name` 或目录名 | `.claude/skills/deploy-staging/SKILL.md` → `/deploy-staging`，或配合 `name: deploy` 成为 `/deploy` |
| [嵌套](#where-skills-live)的 `.claude/skills/` 目录，当目录名与另一个 skill 冲突时 | 相对于工作目录的子目录路径，然后是 skill 目录名 | `apps/web/.claude/skills/deploy/SKILL.md` → `/apps/web:deploy` |
| [项目之外附加目录](#skills-from-additional-directories)中的 `.claude/skills/`，当 skill 目录名与企业、个人或项目 skill，或与更早添加的目录中的 skill 冲突时 | 附加目录的文件夹名，然后是 skill 目录名。当两个附加目录共享文件夹名时，前缀从父文件夹的名称开始。需要 v2.1.309 或更高版本 | `../cli/.claude/skills/verify/SKILL.md` 配合 `--add-dir ../cli` → `/cli:verify`。用 `--add-dir ../a/cli --add-dir ../b/cli`，两处各有一个 `verify` skill，别处都没有时，`../a/cli` 中的那个 → `/verify`，另一个 → `/b/cli:verify` |
| `.claude/commands/` 下的文件 | 去掉扩展名的文件名 | `.claude/commands/deploy.md` → `/deploy` |
| `.claude/commands/` 子目录中的文件 | 相对于 `commands/` 的子目录路径，其中每个 `/` 替换为 `:`，然后是去掉扩展名的文件名 | `.claude/commands/frontend/component.md` → `/frontend:component` |
| 插件的 `skills/` 子目录 | 前置元数据 `name` 或目录名，以插件为命名空间 | `my-plugin/skills/review/SKILL.md` → `/my-plugin:review`，或配合 `name: fancy` 成为 `/my-plugin:fancy` |
| 插件根 `SKILL.md` | 前置元数据 `name`，回退到插件目录名 | `my-plugin/SKILL.md` 配合 `name: review` → `/my-plugin:review`。参见[插件根处的单个 skill](https://code.claude.com/docs/en/plugins/components.md#skills) |
| [从 claude.ai 同步](#how-synced-skills-behave)的 skill | 该 skill 在你 claude.ai 账号上的名称，加 `anthropic-skills:` 前缀 | 账号中的 skill `deploy` → `/anthropic-skills:deploy`，或在没有其他命令使用该名称时 → `/deploy` |

在插件 skill 中，前置元数据 `name` 替换命令最后一段的目录名，所以 `my-plugin/skills/review/SKILL.md` 配合 `name: fancy` 变成 `/my-plugin:fancy`。裸的 `/fancy` 也能调用该 skill，除非另一个命令已使用该名称。如果你写的 `name` 已经以插件自己的前缀开头，在 v2.1.246 或更高版本上 Claude Code 不会再加上前缀。例如 `name: my-plugin:fancy` 仍然是 `/my-plugin:fancy`。从 v2.1.216 到 v2.1.245，当 `name` 已带前缀时 Claude Code 会把前缀加倍。

在[非交互会话](https://code.claude.com/docs/en/headless.md)中，名称 `help` 和 `feedback` 不为它们仅限终端的内置命令保留，所以带有这些名称之一的插件 skill 在那里保留裸命令。其他每个仅限终端的内置命令名（如 `/login`）即使该命令无法在这些会话中运行也仍被保留。

对于插件根的 `SKILL.md`，没有 skill 目录可供取名，所以 `name` 提供整个最后一段。没有 `name` 字段时，Claude Code 回退到插件的目录名。

#### skill 名称不能包含的字符

如果某个 skill 或自定义命令没有出现在 `/` 菜单中，或菜单没有显示 skill 的前置元数据 `name`，检查该名称。Claude Code 会拒绝包含如下字符的命令名或前置元数据 `name`：

* 零宽空格或控制字符
* 私用区或未分配字符，例如图标字体中的字形
* 改变周围文本方向的字符
* 词间一个普通空格之外的空白，例如不换行空格、连续两个空格，或开头/结尾的空格
* `<` 或 `>`

当 Claude Code 拒绝某个自定义命令或 skill 的目录名或文件名时，它不会加载。重命名该文件夹或文件以去掉这些字符。当这些字符只出现在插件 skill 文件夹的名称或其前置元数据 `name` 中时，skill 仍会加载：

* **插件 `skills/` 目录或清单 [`skills` 路径](https://code.claude.com/docs/en/plugins/components#skills)中的文件夹**：这些字符在 skill 的命令名中变成连字符，所以输入命令时要带连字符。
* **前置元数据 `name`**：`/` 菜单不显示该 `name` 值，输入它也不会调用该 skill。编辑 `name:` 行去掉这些字符。

要查明 Claude Code 拒绝了哪个名称，从你的 shell 用 [`claude --debug`](https://code.claude.com/docs/en/cli-reference#cli-flags) 启动它，并在[调试日志](https://code.claude.com/docs/en/debug-your-config.md)中搜索 `[names]`。在交互式会话中，[启动通知](https://code.claude.com/docs/en/errors.md#skill-or-command-name-refused)也会告诉你名称被拒绝。重命名或编辑 `name:` 之后，重启会话，除非该文件位于 Claude Code [监视变化](#live-change-detection)的目录中。

#### 可用的字符串替换

Skills 支持在 skill 内容中对动态值做字符串替换：

| 变量 | 说明 |
| :- | :- |
| `$ARGUMENTS` | 调用 skill 时传入的所有参数。当没有占位符接收某个参数时，Claude Code 把它们作为 `ARGUMENTS: <value>` 追加。参见[向 skills 传参数](#pass-arguments-to-skills)。 |
| `$ARGUMENTS[N]` | 按从 0 开始的索引访问特定参数，例如 `$ARGUMENTS[0]` 是第一个参数。 |
| `$N` | `$ARGUMENTS[N]` 的简写，例如 `$0` 是第一个参数，`$1` 是第二个。 |
| `$name` | 在 [`arguments`](#frontmatter-reference) 前置元数据列表中声明的命名参数。名称按顺序映射到位置，所以 `arguments: [issue, branch]` 时，占位符 `$issue` 展开为第一个参数，`$branch` 展开为第二个。 |
| `${CLAUDE_SESSION_ID}` | 当前会话 ID。适合记录日志、创建会话特定文件，或把 skill 输出与会话关联。 |
| `${CLAUDE_EFFORT}` | 当前 effort 级别：`low`、`medium`、`high`、`xhigh` 或 `max`。用它按活动 effort 设置调整 skill 指令。 |
| `${CLAUDE_SKILL_DIR}` | 包含该 skill `SKILL.md` 文件的目录。对于插件 skills，这是插件内该 skill 的子目录，不是插件根。在 bash 注入命令中用它在任意当前工作目录下引用 skill 附带的脚本或文件。 |
| `${CLAUDE_PROJECT_DIR}` | 项目根目录。这与 [hooks](https://code.claude.com/docs/en/hooks.md#reference-scripts-by-path) 和 MCP 服务器作为 `CLAUDE_PROJECT_DIR` 收到的路径相同。用它引用项目本地脚本或文件，如 `${CLAUDE_PROJECT_DIR}/.claude/hooks/helper.sh`，与 skill 安装在哪里无关。 |
| `${CLAUDE_PLUGIN_ROOT}` | 插件的安装目录。仅在插件 skills 中替换。用它引用插件中任意位置附带的脚本或文件，包括插件各 skill 之间共享的资源。参见[插件环境变量](https://code.claude.com/docs/en/plugins/manifest-reference.md#environment-variables)。 |
| `${CLAUDE_PLUGIN_DATA}` | 插件的[持久数据目录](https://code.claude.com/docs/en/plugins/components.md#path-variables-and-persistent-data)，在插件更新后仍然存在。仅在插件 skills 中替换。用它引用必须跨更新存活的已安装依赖、生成文件或缓存。 |

Claude Code 在两处替换 `${CLAUDE_SKILL_DIR}` 和 `${CLAUDE_PROJECT_DIR}`：skill 的 Markdown 内容，以及 [`allowed-tools`](#frontmatter-reference) 前置元数据中的 Bash 规则。在插件 skill 中，Claude Code 在同样两处替换 `${CLAUDE_PLUGIN_ROOT}` 和 `${CLAUDE_PLUGIN_DATA}`。在两处使用同一变量，可以让 skill 运行附带的脚本而无需权限提示。下面的 skill 展示了这个模式：

```yaml
---
name: render-chart
description: Render a chart from a CSV file
allowed-tools: Bash("${CLAUDE_SKILL_DIR}/scripts/render.sh" *)
---

Run `"${CLAUDE_SKILL_DIR}/scripts/render.sh" <csv-file>` to render the chart.
```

如果该 skill 安装在 `~/.claude/skills/render-chart/`，`${CLAUDE_SKILL_DIR}` 的两次出现都展开为该目录。`allowed-tools` 规则于是匹配 skill 正文让 Claude 运行的确切命令，脚本便无需提示即可运行。

带索引的参数使用 shell 风格引号，所以把多词值用引号包起来作为单个参数传入。例如 `/my-skill "hello world" second` 使 `$0` 展开为 `hello world`，`$1` 展开为 `second`。`$ARGUMENTS` 占位符总是展开为按输入原样的完整参数字符串。

没有对应参数的带索引占位符（例如只传了一个参数时的 `$2`）在内容中保持不变。来自 [`arguments`](#frontmatter-reference) 前置元数据、没有匹配参数的命名占位符展开为空字符串。

如果你传入的参数值本身含有 `$1` 或 `$ARGUMENTS` 这类文本，Claude Code 把它作为字面文本插入，不再展开。例如，若某个 skill 的正文包含 `Summarize $0`，你运行 `/summarize "$ARGUMENTS from yesterday"`，Claude 收到的是 `Summarize $ARGUMENTS from yesterday`。在插入参数之后，Claude Code 仍会替换 `${CLAUDE_*}` 变量，如 `${CLAUDE_SKILL_DIR}`。

要在数字、`ARGUMENTS` 或已声明参数名之前包含字面 `$`（例如正文中的 `$1.00`），用反斜杠转义：`\$1.00`。其他 `$` 之前的反斜杠保持不变。只有紧挨 token 前面的单个反斜杠能转义它。双反斜杠如 `\\$1` 会保留两个反斜杠，且 `$1` 仍展开为参数值。反斜杠转义只覆盖这些参数占位符。在 `${CLAUDE_*}` 变量适用之处，反斜杠不能阻止该变量的替换。

**使用替换的示例：**

```yaml
---
name: session-logger
description: Log activity for this session
---

Log the following to logs/${CLAUDE_SESSION_ID}.log:

$ARGUMENTS
```

### 添加支持文件

Skills 可以在其目录中包含多个文件。这让 `SKILL.md` 聚焦要点，同时让 Claude 只在需要时访问详细参考资料。大型参考文档、API 规格或示例集不需要在每次 skill 运行时都载入上下文。

```text
my-skill/
├── SKILL.md (required - overview and navigation)
├── reference.md (detailed API docs - loaded when needed)
├── examples.md (usage examples - loaded when needed)
└── scripts/
    └── helper.py (utility script - executed, not loaded)
```

从 `SKILL.md` 引用支持文件，让 Claude 知道每个文件包含什么、何时加载它：

```markdown
## Additional resources

- For complete API details, see [reference.md](reference.md)
- For usage examples, see [examples.md](examples.md)
```

> [!TIP]
>
> 让 `SKILL.md` 保持在 500 行以内。把详细参考资料移到单独的文件。

### 控制由谁调用 skill

默认情况下，你和 Claude 都能调用任何 skill。你可以输入 `/skill-name` 直接调用它，Claude 可以在与你的对话相关时自动加载它。两个前置元数据字段让你限制这一点：

* **`disable-model-invocation: true`**：Claude 不能自行调用该 skill。用于有副作用或你想控制时机的工作流，如 `/commit`、`/deploy` 或 `/send-slack-message`。你不希望 Claude 因为你的代码看起来就绪就决定部署。

* **`user-invocable: false`**：只有 Claude 能调用该 skill。用于无法作为命令执行、只作背景知识的场景。一个 `legacy-system-context` skill 解释旧系统如何工作。相关时 Claude 应该知道这些，但 `/legacy-system-context` 对用户来说不是一个有意义的操作。

这个示例创建一个 deploy skill。如果你设置 `disable-model-invocation: true`，Claude 就不能自动运行该 skill：

```yaml
---
name: deploy
description: Deploy the application to production
disable-model-invocation: true
---

Deploy $ARGUMENTS to production:

1. Run the test suite
2. Build the application
3. Push to the deployment target
4. Verify the deployment succeeded
```

如果你的消息没有把 `/deploy` 作为[单独的词且不带标点](#where-you-write-the-skills-name)包含进去，而 Claude 仍试图调用，Claude Code 会阻止该调用。要部署，自己运行 `/deploy`。

下面说明这两个字段如何影响调用和上下文加载：

| 前置元数据 | 你可以调用 | Claude 可以调用 | 何时加载到上下文 |
| :- | :- | :- | :- |
| （默认） | 是 | 是 | 描述在上下文中，调用时加载完整 skill |
| `disable-model-invocation: true` | 是 | 不能自行调用 | 描述不在上下文中，调用时加载完整 skill |
| `user-invocable: false` | 否 | 是 | 描述在上下文中，调用时加载完整 skill |

> [!NOTE]
>
> 在常规会话中，skill 描述会加载到上下文中，好让 Claude 知道有哪些可用，但完整 skill 内容只在调用时加载。[预加载了 skills 的子智能体](https://code.claude.com/docs/en/sub-agents.md#preload-skills-into-subagents)工作方式不同：完整 skill 内容在启动时注入。

#### 你把 skill 名写在哪里

要直接运行 skill，把它的名称放在消息开头。在纯文本之后，名称给 Claude 运行该 skill 的许可，但不会运行它：

| 位置 | 示例 | 会发生什么 |
| :- | :- | :- |
| 消息开头 | `/deploy staging` | Claude Code 直接运行该 skill |
| 纯文本之后，作为单独的词且不带标点 | `go ahead and /deploy to staging` | 不会直接运行任何东西。名称算作你对该消息的许可：Claude 可以在回答时运行该 skill，并从你的措辞判断你是否要求它这样做 |

要谈论该 skill 而不允许运行，就别加斜杠。

### skill 内容生命周期

当你或 Claude 调用 skill 时，渲染后的 `SKILL.md` 内容作为一条消息进入对话，并在之后的轮次中留在那里。这种持续性适用于 skill 的指令，而不是它的权限：你发送下一条消息时，[`allowed-tools`](#pre-approve-tools-for-a-skill) 授权会清除。Claude Code 在之后的轮次不会重新读取 skill 文件，所以要把应贯穿整个任务的指导写成常驻指令，而不是一次性步骤。

当 Claude 再次调用某个 skill，而渲染后的内容与已在上下文中的副本完全相同时，Claude Code 会加一条简短说明表示该 skill 已加载，而不是再放一份内容。当渲染结果不同（参数变了，或[动态上下文](#inject-dynamic-context)命令产生了新输出）时，Claude Code 会再次追加完整内容。

[自动压缩](https://code.claude.com/docs/en/how-claude-code-works.md#when-context-fills-up)会在 token 预算内把已调用的 skills 向前携带。当对话被总结以释放上下文时，Claude Code 在总结之后重新附加每个 skill 最近一次调用的内容，保留每个的前 5,000 个 token。重新附加的 skills 共享 25,000 个 token 的总预算。Claude Code 从最近调用的 skill 开始填充这个预算，所以如果你在一个会话中调用过很多 skill，较旧的 skill 在压缩后可能被完全丢弃。

如果 Claude 在会话中途不再遵循某个 skill，参见 [Claude 不再遵循 skill](#claude-stops-following-a-skill)。

### 为 skill 预先批准工具

`allowed-tools` 字段在调用该 skill 的那一轮为所列工具授予权限，让 Claude 使用它们时无需向你请求批准。即使 skill 内容[留在上下文中](#skill-content-lifecycle)，你发送下一条消息时授权也会清除；再次调用该 skill 会为那一轮重新应用它。它不限制哪些工具可用：每个工具仍可调用，你的[权限设置](https://code.claude.com/docs/en/permissions.md)仍管辖未列出的工具。要为整个会话而不是单轮预先批准工具，改为在这些权限设置中添加允许规则。

即使在一个你从未信任过的文件夹中用 `-p` 运行，Claude Code 也会应用项目 skill 的 `allowed-tools`。skill 可以给自己广泛的工具访问权限，所以在某仓库中运行 Claude Code 之前，先审阅签到该仓库的 skills 的 `allowed-tools`。要在整个组织中不让仓库 skills 获得该字段，参见[当只有托管权限规则适用时](#when-only-managed-permission-rules-apply)。

这个 skill 让你每次调用它时无需逐次批准即可运行 git 命令：

```yaml
---
name: commit
description: Stage and commit the current changes
disable-model-invocation: true
allowed-tools: Bash(git add *) Bash(git commit *) Bash(git status *)
---
```

要在 skill 活动期间从 Claude 的可用池中移除工具，把它们列在 skill 的 `disallowed-tools` 字段中。在主对话中，发送消息、结束调用该 skill 的那一轮后，限制清除。与拒绝规则一样，只要还有其他工具存在，该字段就不能移除 [`EndConversation`](https://code.claude.com/docs/en/tools-reference#endconversation-tool-behavior) 工具。要在所有 skills 和提示词中阻止某些工具，在你的[权限设置](https://code.claude.com/docs/en/permissions.md)中添加拒绝规则。

#### 当托管设置把 hooks 锁定到插件时

你组织的托管设置在 `strictPluginOnlyCustomization` 中列出 `hooks` 时，前置元数据声明了 `hooks` 的个人或项目 skill 会失去它的 `allowed-tools` 预批准，[保留它的 skills](https://code.claude.com/docs/en/settings-reference.md#strictpluginonlycustomization-hooks)除外。

* **检查**：在 Claude Code 会话中输入 `/status`。如果 `/status` 显示[`企业管理设置`](https://code.claude.com/docs/en/settings#check-what-your-organization-enforces)，问你的管理员 `strictPluginOnlyCustomization` 是否列出了 `hooks`。
* **修复**：从 skill 的前置元数据中移除 `hooks`，因为在该设置下它的 hooks 不会运行。要保留它们，[把该 skill 移入插件](https://code.claude.com/docs/en/hooks.md#limits-on-skill-hooks)，再从市场安装该插件。

#### 当只有托管权限规则适用时

当你组织在托管设置中设置 `allowManagedPermissionRulesOnly` 时，Claude Code 会忽略项目和个人 skills 中的 `allowed-tools`，以及[该设置的条目所列的其他来源](https://code.claude.com/docs/en/settings-reference.md#allowmanagedpermissionrulesonly)。这需要 Claude Code v2.1.282 或更高版本。

受影响的 skill 所列的工具改为走你组织的托管规则和常规权限提示。运行 `/status` 列出本会话中 Claude Code 迄今忽略过 `allowed-tools` 的每个 skill。skill 中没有任何托管规则允许的注入命令遵循[注入命令的权限检查](#permission-checks-on-injected-commands)。

### 向 skills 传参数

你和 Claude 都可以在调用 skill 时传参数。参数可通过 `$ARGUMENTS` 占位符使用。

这个 skill 按编号修复 GitHub issue。`$ARGUMENTS` 占位符被替换为 skill 名之后的任何内容：

```yaml
---
name: fix-issue
description: Fix a GitHub issue
disable-model-invocation: true
---

Fix GitHub issue $ARGUMENTS following our coding standards.

1. Read the issue description
2. Understand the requirements
3. Implement the fix
4. Write tests
5. Create a commit
```

当你运行 `/fix-issue 123` 时，Claude 收到 `Fix GitHub issue 123 following our coding standards...`（译注：意为「按我们的编码规范修复 GitHub issue 123……」）。

如果你带参数调用 skill，但 skill 内容中没有任何占位符接收参数，Claude Code 会把 `ARGUMENTS: <your input>` 追加到 skill 内容末尾，让 Claude 仍能看到你输入的内容。占位符是 `$ARGUMENTS`、`$1` 这样的带索引形式，或命名参数。

当占位符所在位置没有参数时，只有命名占位符才算收到一个：

* **带索引的占位符，如 `$1`**：保持为字面文本
* **命名占位符，如 `$issue`**：展开为空字符串

要按位置访问单个参数，使用 `$ARGUMENTS[N]` 或更短的 `$N`：

```yaml
---
name: migrate-component
description: Migrate a component from one language to another
---

Migrate the $ARGUMENTS[0] component from $ARGUMENTS[1] to $ARGUMENTS[2].
Preserve all existing behavior and tests.
```

运行 `/migrate-component SearchBar JavaScript TypeScript` 会把 `$ARGUMENTS[0]` 替换为 `SearchBar`，`$ARGUMENTS[1]` 替换为 `JavaScript`，`$ARGUMENTS[2]` 替换为 `TypeScript`。使用 `$N` 简写的同一个 skill：

```yaml
---
name: migrate-component
description: Migrate a component from one language to another
---

Migrate the $0 component from $1 to $2.
Preserve all existing behavior and tests.
```

#### 在一条消息中叠加多个 skills

当你在终端的 Claude Code 提示符下输入时，可以在一条消息开头叠加多个 skills。通过 Agent SDK 或 `claude -p`，Claude Code 只加载第一个 skill，该行其余部分作为它的参数。在终端提示符下，输入 `/write-tests /fix-issue 123` 会加载两个 skills，并把尾部文本 `123` 作为 `$ARGUMENTS` 传给它们各自。

Claude Code 会展开第一个 skill，以及它之后叠加的最多五个 skill。展开在第一个不是内联的用户可调用 skill 的 token 处停止。如果你叠加的 skill 以[分叉子智能体](#run-skills-in-a-subagent)方式运行（如 [`/code-review`](https://code.claude.com/docs/en/code-review-local)），或它的参数可能以另一个命令开头（如 `/loop`），展开在那里结束。该 token 及其后的一切成为每个已展开 skill 的参数文本。

## 高级模式

### 注入动态上下文

`` !`<command>` `` 语法在 skill 内容发送给 Claude 之前运行 shell 命令。命令输出替换占位符，所以 Claude 收到的是实际数据，而不是命令本身。对于从你的 claude.ai 账号同步的 skill，参见 [Claude Code 如何处理同步 skill 的正文](#how-claude-code-handles-the-body-of-a-synced-skill)。

这个 skill 用 GitHub CLI 获取实时 PR 数据来汇总一个 pull request。`` !`gh pr diff` `` 和其他命令先运行，它们的输出被插入提示词：

```yaml
---
name: pr-summary
description: Summarize changes in a pull request
context: fork
agent: Explore
allowed-tools: Bash(gh *)
---

## Pull request context
- PR diff: !`gh pr diff`
- PR comments: !`gh pr view --comments`
- Changed files: !`gh pr diff --name-only`

## Your task
Summarize this pull request...
```

替换只对原始文件运行一次。命令输出作为纯文本插入，不会被再扫描以展开进一步的 `` !`<command>` `` 占位符，所以命令无法为后续轮次输出一个占位符。

内联形式只在 `!` 出现在行首或紧接空白之后时才被识别。如果 `!` 跟在其他字符之后，例如 `` KEY=!`cmd` ``，占位符保持为字面文本，命令不运行。

对于多行命令，用 ` ```! ` 开头的围栏代码块代替内联形式：

````markdown
## Environment
```!
node --version
git status --short
```
````

要为用户、项目、插件、同步或[附加目录](#skills-from-additional-directories)来源的 skills 和自定义命令禁用此行为，在[设置](https://code.claude.com/docs/en/settings.md)中设 `"disableSkillShellExecution": true`。每条命令会被替换为 `[shell command execution disabled by policy]` 而不是运行。内置和托管 skills 不受影响。该设置最适用于[托管设置](https://code.claude.com/docs/en/managed-settings.md)，用户无法覆盖。

> [!TIP]
>
> 要在 skill 运行时请求更深入的推理，在 skill 内容中任意位置包含 `ultrathink`。参见[用 ultrathink 做一次性深度推理](https://code.claude.com/docs/en/model-config.md#use-ultrathink-for-one-off-deep-reasoning)。

#### 注入的命令如何运行

Claude Code 从 skill 前置元数据中的 `shell` 键和你的环境选择运行 skill 注入命令的工具。每种组合都通过 Bash 工具或 PowerShell 工具运行命令，只有一种会直接让调用失败：

* `shell: powershell`，且 [PowerShell 工具](https://code.claude.com/docs/en/tools-reference.md#powershell-tool)启用：命令通过 PowerShell 工具运行。
* `shell: bash`，但 bash 不可用：调用在任何命令运行前失败。这发生在没有 Git Bash 的 Windows 上。Claude Code 显示 ``Skill <name> requires bash (`shell: bash` in frontmatter) but Git Bash was not found``。
* 其他任何组合：bash 可用时命令通过 Bash 工具运行。不可用时，通过 PowerShell 工具运行。

两个工具运行命令的方式与运行 Claude 自己的 shell 命令相同。它们共享工作目录、超时和输出处理：

* **工作目录**：Claude Code 在会话 shell 的当前工作目录中运行每条命令。Claude 运行 `cd` 时该目录会移动。在必须每次都以同样方式解析的路径中使用 [`${CLAUDE_SKILL_DIR}` 或 `${CLAUDE_PROJECT_DIR}`](#available-string-substitutions)。
* **stderr**：在默认 `bash` shell 下，Claude Code 把 stderr 合并到 stdout。命令写入 stderr 的任何内容都会出现在注入文本中。
* **超时**：每条命令在 Bash 工具默认 2 分钟的[超时](https://code.claude.com/docs/en/tools-reference.md#timeout-and-output-limits)下运行。当 Bash 工具[把超时的命令移到后台](https://code.claude.com/docs/en/tools-reference.md#foreground-commands-that-move-to-the-background)时，skill 仍会渲染。注入文本会报告该迁移，并指出后台任务名和收集命令输出的文件。当命令是 Bash 工具从不自动后台化的那种时，Claude Code 在超时点杀掉它。该失败会[中止调用](#when-an-injected-command-fails)。
* **输出大小**：超出 Bash 工具内联上限的输出以文件路径加简短预览的形式到达，而不是截断文本。[输出限制](https://code.claude.com/docs/en/tools-reference.md#output-limits)说明该上限以及如何调整每个边界。

PowerShell 工具对它运行的命令应用相同的超时、后台化和输出上限行为。具体细节参见 [PowerShell 工具](https://code.claude.com/docs/en/tools-reference.md#powershell-tool)一节。

#### 当注入的命令失败时

一条失败的命令会中止整个 skill 调用，而不只是它自己的占位符。Claude 永远不会看到那次调用的 skill 内容。中止显示 `Shell command failed for pattern "..."`。错误消息包含命令的输出。

在默认 `bash` shell 下，任何非零退出码都算失败。有一个例外：Claude Code 把[搜索和比较命令](https://code.claude.com/docs/en/tools-reference.md#output-limits)的退出码 1 当作正常结果并注入它们的输出。对这些命令，退出码 2 或更高仍然失败。

哪些命令获得该例外取决于 shell：

* 默认 `bash` shell：[输出限制](https://code.claude.com/docs/en/tools-reference.md#output-limits)下列出的命令
* `shell: powershell`，且 PowerShell 工具启用：一个[不同的集合](https://code.claude.com/docs/en/tools-reference.md#exit-code-1-from-searches-and-git-diff-in-powershell)，包含 `grep` 和 `git diff`，但不含 `find` 或 `diff`

在默认 `bash` shell 下，对任何你预期会非零退出的其他命令追加 `|| true`。发现问题时以 1 退出的检查脚本就是一个例子。

#### 当没有运行任何 shell 命令时

`No shell command in <name> was run` 表示它的某条 shell 命令含有该工具不接受的字符。要找出并去掉该字符，参见[错误参考](https://code.claude.com/docs/en/errors.md#no-shell-command-was-run)。

#### 注入命令的权限检查

注入命令在 skill 渲染时从不提示权限。Claude Code 先按你的[权限规则](https://code.claude.com/docs/en/permissions.md)检查每一条。命中拒绝规则的命令会以 `Shell command permission check failed for pattern "..."` 中止调用。

在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)之外，当命令的权限检查返回除允许之外的任何结果时，Claude Code 中止调用。要不让未匹配的命令中止，用 [`allowed-tools`](#pre-approve-tools-for-a-skill) 预先批准它，但受这些限制：

* **拒绝和询问规则**：命中其中之一的命令仍会中止。要找到该规则，参见[管理权限](https://code.claude.com/docs/en/permissions.md#manage-permissions)。
* **仅托管规则**：如果会话中的 `/status` 把该 skill 列在 `allowed-tools ignored this session` 下，参见[当只有托管权限规则适用时](#when-only-managed-permission-rules-apply)。
* **裸仓库文件夹**：当文件夹在 `refs` 或 `commondir` 旁边直接放着 `HEAD` 文件时，它看起来是裸的。当工作目录处或其上最近的仓库看起来是裸的时，对于含 `git` 或 Claude Code 无法解析的 Bash 命令，Claude Code 会忽略 `allowed-tools`。如果你信任该文件夹，在会话中用 [`/permissions`](https://code.claude.com/docs/en/permissions#manage-permissions) 允许该命令。

在自动模式中，原本需要你批准的命令不会中止调用。skill 会加载，并附带一条指令让 Claude 先运行该命令，Claude 自己的调用随后走[自动模式通常的检查](https://code.claude.com/docs/en/permission-modes.md#how-the-classifier-evaluates-actions)。在设置了 `agent` 的[分叉 skill](#run-skills-in-a-subagent) 中，以及在 Claude 没有[运行注入命令的 shell 工具](#how-injected-commands-run)的会话中，调用仍会中止。

`PreToolUse` hooks 不会为 skill 加载时运行的注入命令触发。要记录或阻止通过权限检查的那些，使用 [`PreSkillShellCommand` hook](https://code.claude.com/docs/en/hooks#preskillshellcommand)。

### 在子智能体中运行 skills

当你希望 skill 隔离运行时，在前置元数据中加 `context: fork`。Claude Code 启动一个由 `agent` 字段设定类型的新子智能体，并把 skill 内容作为它的提示词。子智能体看不到你的对话历史，所以 skill 的指令必须能独立成立。

> [!NOTE]
>
> 尽管名字如此，带 `context: fork` 的 skill 并不在[当前对话的分叉](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation)中运行，那种方式会把你们迄今讨论的一切交给子智能体。当任务依赖那段历史时，分叉对话，而不是用 `context: fork`。

分叉出的子智能体在[后台](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background)运行：它运行时你继续工作，完成时其结果到达你的对话。在前置元数据中设 `background: false`，改为在调用该 skill 的那一轮等待结果。

在如下情况中，即使 skill 没有设置 `background: false`，Claude Code 也会等待结果：

* 在非交互模式中，用 `-p` 标志或 Agent SDK
* 当你把 [`CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`](https://code.claude.com/docs/en/env-vars) 设为 `1`，这也会关闭其他后台任务特性
* 当你在同一 skill 的早前调用仍在运行时调用分叉 skill
* 当以该 skill 为提示词的[会话级定时任务](https://code.claude.com/docs/en/scheduled-tasks.md)触发时

当[动态工作流](https://code.claude.com/docs/en/workflows.md)中的 agent 调用分叉 skill 时，即使 skill 没有设置 `background: false`，该 agent 也会等待并收到结果。在 v2.1.295 之前，当该 skill 在后台运行时，该 agent 不会等待它。skill 的结果随后到达你的主对话，而不是交给该 agent。

后台化的分叉还以[适用于后台子智能体的较窄工具集](https://code.claude.com/docs/en/sub-agents.md#run-subagents-in-foreground-or-background)运行：skill 的子智能体是常规 agent 类型，所以对分叉对话的子智能体的豁免不覆盖它。如果你的 skill 步骤依赖该集合之外的工具，设 `background: false` 以保留完整工具集。

在后台运行的分叉 skill 所做的编辑不在你会话的[检查点](https://code.claude.com/docs/en/checkpointing.md#subagent-edits-not-restored)之内。经历一个检查点后，`/rewind` 只恢复 Claude 已在你的对话中编辑过的文件。该 skill 对其他文件的编辑会保留，所以用 git 还原它们。

> [!WARNING]
>
> `context: fork` 只对带有明确指令的 skills 有意义。如果你的 skill 只有「使用这些 API 约定」这类指导而没有任务，子智能体会收到指导但没有可执行的提示词，然后毫无有意义的输出就返回。

Skills 和[子智能体](https://code.claude.com/docs/en/sub-agents.md)在两个方向上协同：

| 方式 | 系统提示词 | 任务 | 还加载 |
| :- | :- | :- | :- |
| 带 `context: fork` 的 skill | 来自 agent 类型 | SKILL.md 内容 | CLAUDE.md，按该 agent 的[启动上下文](https://code.claude.com/docs/en/sub-agents.md#what-loads-at-startup) |
| 带 `skills` 字段的子智能体 | 子智能体的 Markdown 正文 | Claude 的委派消息 | 预加载的 skills + CLAUDE.md，按该子智能体的[启动上下文](https://code.claude.com/docs/en/sub-agents.md#what-loads-at-startup) |

用 `context: fork` 时，你在 skill 中写任务，并选一个 agent 类型来执行它。内置的 Explore 和 Plan agents [启动时不带 CLAUDE.md 和 git status](https://code.claude.com/docs/en/sub-agents.md#what-loads-at-startup)，以保持上下文小。把任务需要的一切放进你的 SKILL.md。使用 `agent: Explore` 的分叉 skill 以该内容、agent 自己的系统提示词启动，不带你任何 CLAUDE.md 文件。

反过来，若想定义一个把 skills 当参考资料的自定义子智能体，参见[子智能体](https://code.claude.com/docs/en/sub-agents.md#preload-skills-into-subagents)。

#### 示例：使用 Explore agent 的研究 skill

这个 skill 在分叉的 Explore agent 中做研究。skill 内容成为任务，agent 提供为代码库探索优化的工具：

```yaml
---
name: deep-research
description: Research a topic thoroughly
context: fork
agent: Explore
---

Research $ARGUMENTS thoroughly:

1. Find relevant files using Glob and Grep
2. Read and analyze the code
3. Summarize findings with specific file references
```

该 skill 运行时：

1. 创建新的隔离上下文
2. 子智能体收到 skill 内容作为其提示词（「Research \$ARGUMENTS thoroughly」指令）
3. `agent` 字段决定执行环境（模型、工具和权限）
4. 子智能体总结其结果，完成后返回到你的主对话

`agent` 字段指定使用哪种子智能体配置。选项包括内置 agents（`Explore`、`Plan`、`general-purpose`）或来自 `.claude/agents/` 的任何自定义子智能体。如果省略，使用 `general-purpose`。

### 限制 Claude 的 skill 访问

默认情况下，Claude 可以调用任何没有设置 `disable-model-invocation: true` 的 skill。定义 [`allowed-tools`](#pre-approve-tools-for-a-skill) 的 skills 在调用该 skill 的那一轮为 Claude 授予这些工具的访问权限，无需逐次批准；你发送下一条消息时授权清除。你的[权限设置](https://code.claude.com/docs/en/permissions.md)仍管辖所有其他工具的基线批准行为。对于[来自 MCP 服务器的 skill](#skills-from-mcp-servers)，Claude 得不到 `allowed-tools` 授权。

少数内置命令也可通过 Skill 工具使用，包括 `/init` 和 `/security-review`。其他内置命令如 `/compact` 则不能。

你可以用这些方式控制 Claude 调用哪些 skills：

**禁用所有 skills**，在 `/permissions` 中拒绝 Skill 工具：

```text
# Add to deny rules:
Skill
```

**允许或拒绝特定 skills**，使用[权限规则](https://code.claude.com/docs/en/permissions.md)。添加允许规则时，Claude 不会被限制在它们点名的 skills 内。

```text
# Allow rules: skip the prompt
Skill(commit)
Skill(review-pr *)

# Deny specific skills
Skill(deploy *)
```

权限语法：`Skill(name)` 为精确匹配，`Skill(name *)` 为任意参数的前缀匹配。

表格按规则中名称的种类，展示 `deny` 规则在你写的名称之外还阻止什么。

| 你的 `deny` 规则点名 | 示例规则 | Claude Code 还会阻止 |
| :- | :- | :- |
| 一个别名 | `Skill(review)` | 内置的 `/code-review`，通过其 `/review` 别名 |
| 一个不带限定的名称 | `Skill(deploy)` | 以 `apps/web:deploy` 列出的[嵌套 skill](#where-skills-live) |
| 一个[从 claude.ai 同步的 skill](#how-synced-skills-behave) | `Skill(anthropic-skills:deploy)` | 当 Claude Desktop 把它作为插件投递到会话时的该 skill |
| 同步 skill 的插件形式 | `Skill(deploy:deploy)` | 该同步 skill |
| [参数形式](https://code.claude.com/docs/en/permissions.md#match-by-input-parameter)的 skill | `Skill(skill:deploy)` | 无论 Claude 用它的哪个名称调用，都阻止该 skill，包括其别名和显示名 |

在 v2.1.260 之前，当拒绝规则只点名不带限定的名称时，Claude Code 不阻止以限定名称列出的嵌套 skill。

Claude Code 只把 `allow` 规则与 skill 自己的名称和 Claude 调用中的名称匹配。要在不提示的情况下批准[同步 skill](#how-synced-skills-behave)，就在它的[保留命名空间](#names-reserved-for-synced-skills)内点名：

* `Skill(anthropic-skills:pdf)` 批准同步的 `pdf` skill
* `Skill(anthropic-skills *)` 批准该命名空间中每个同步 skill
* `Skill(anthropic *)` 不覆盖 `anthropic-skills:pdf`，因为命名空间之外的前缀不匹配其内的名称

对于[来自 MCP 服务器的 skill](#skills-from-mcp-servers)，改为[为其服务器设置规则](https://code.claude.com/docs/en/mcp.md#block-a-servers-skills-or-ask-first)。你无法用针对该 skill 名称的 `allow` 规则跳过它的提示。

**隐藏单个 skills**，在其前置元数据中加 `disable-model-invocation: true`。这会把该 skill 完全从 Claude 的上下文中移除。

> [!NOTE]
>
> 用 `user-invocable: false`，你不能调用该 skill，但 Claude 仍可以。要阻止 Claude 通过 Skill 工具调用它，设 `disable-model-invocation: true`。

### 从设置覆盖 skill 可见性

`skillOverrides` 设置从你的[设置](https://code.claude.com/docs/en/settings.md)而不是 skill 自己的前置元数据来控制 skill 可见性。用于你不想编辑其 SKILL.md 的 skills，例如签到共享项目仓库的那些。`/skills` 菜单会替你写：高亮一个 skill 并按 `Space` 循环状态，然后按 `Esc` 保存到 `.claude/settings.local.json`。

每个键是一个 skill 名称，每个值是四种状态之一：

| 值 | 向 Claude 列出 | 在 `/` 菜单中 |
| :- | :- | :- |
| `"on"` | 名称和描述 | 是 |
| `"name-only"` | 仅名称 | 是 |
| `"user-invocable-only"` | 隐藏 | 是 |
| `"off"` | 隐藏 | 隐藏 |

`/skills` 菜单把 `"user-invocable-only"` 状态标为 `user-only`。

`"off"` 除了终端 `/` 菜单，还会把该 skill 从向[远程控制](https://code.claude.com/docs/en/remote-control.md)客户端和 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/skills.md#discover-available-commands) 调用方通告的命令列表中隐藏。按完整名称调用隐藏的 skill 会返回 `skillOverrides` 错误，而不是运行它。

不在 `skillOverrides` 中的 skill 被视为 `"on"`。下面的例子把一个 skill 折叠为仅名称，并把另一个完全关闭：

```json
{
  "skillOverrides": {
    "legacy-context": "name-only",
    "deploy": "off"
  }
}
```

有些内置 skills 有别名，如 `/doctor` 的 `checkup`。如果你在[托管设置](https://code.claude.com/docs/en/managed-settings.md)或用 `--settings` 标志传入的文件中，在别名下设置 `skillOverrides` 条目，Claude Code 会把它应用到该别名背后的 skill。你只能通过别名进一步限制 skill，绝不能让它更可见；如果你还在托管设置中以该 skill 自己的名称设置了条目，该条目优先。在 v2.1.260 之前，Claude Code 在任何设置来源中都不把别名下的条目应用到该 skill。

在用户、项目和本地设置中，Claude Code 只把条目与 skill 名称匹配。如果你在那里为 `review` 设置条目，它适用于名为 `review` 的 skill，而不是通过 `/review` 别名适用的内置 `/code-review`。

插件 skills 不受 `skillOverrides` 影响。改为通过 `/plugin` 管理它们。

### 查找未使用的 skills

[skill 列表](#skill-descriptions-are-cut-short)中的每个 skill 都会在每一轮为你的上下文增加内容，无论 Claude 是否用过它。运行 `/skill-doctor` 查看每个 skill 的成本以及使用频率，以便决定关掉哪些。在交互式会话中，报告在 `/plugin` 管理器的 **Stats** 标签页打开。在带 `-p` 的[非交互模式](https://code.claude.com/docs/en/headless.md)中，Claude Code 以文本打印它。

报告覆盖你会话中除内置 skills 和企业 skills 之外的 skills。它标出列表中从未被调用过的 skills，并说明去哪里关掉它们。在它告诉你去哪儿关掉的 skills 中，从上下文成本最高的开始。报告还会列出你最近没用过的插件。

`/skill-doctor` 需要 Claude Code v2.1.252 或更高版本，且在跳过[功能标志获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)的会话中不可用。如果你从手机或浏览器通过[远程控制](https://code.claude.com/docs/en/remote-control.md)运行 `/skill-doctor`，Claude Code 改为回复 [`Skill usage reports are not available on this connection.`](https://code.claude.com/docs/en/errors#skill-usage-reports-are-not-available-on-this-connection)。请在会话运行所在机器的终端中运行 `/skill-doctor`。

## 评估并迭代 skill

看到 skill 触发，只说明 Claude 找到了它，不说明它做了你期望的事。要知道 skill 是否在起作用，需分别衡量 Claude 是否在应当触发它的提示词上调用它，以及调用时的输出是否符合你的预期。

两者的检查都是基线对比。收集几个真实提示词，在 skill 可用的新会话中运行每一个，再在关闭 skill 的情况下运行一遍，比较结果。新会话很重要，因为编写 skill 时残留的上下文会掩盖写下的指令中的缺口。

如何为第二次运行关闭该 skill 取决于它来自哪里：

* **个人或项目 skill**：在 [`skillOverrides`](#override-skill-visibility-from-settings) 中设为 `"off"`。
* **插件提供的 skill**：`skillOverrides` 不适用于插件 skills。改用 [`claude plugin eval`](https://code.claude.com/docs/en/plugin-evals#the-no-plugin-baseline)，它每次运行都不加载插件。

两个工具能自动完成基线对比。对于随[插件](https://code.claude.com/docs/en/plugins/overview.md)发布的 skill，[`claude plugin eval`](https://code.claude.com/docs/en/plugin-evals) 在隔离会话中分别在有插件和没有插件的情况下运行每个提示词，用你定义的评分器或它替你写的评分器打分，并在低于阈值时以非零码退出，方便你在 CI 中据此设门。要在 Claude Code 对话内迭代单个 skill，下面介绍的 skill-creator 插件用它自己的 `evals/evals.json` 格式跑类似循环。两种格式不可互换。

### 用 skill-creator 运行 evals

[`skill-creator` 插件](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/skill-creator)在 Claude Code 内自动完成对比循环。在 VS Code 扩展或桌面应用中，按[安装插件](https://code.claude.com/docs/en/plugins/install.md#install-a-plugin)从官方市场安装它。在终端中，运行 `claude` 启动 Claude Code，然后在提示符下输入：

```text
/plugin install skill-creator@claude-plugins-official
```

如果安装失败，对照 Claude Code 报告的消息：

* `Marketplace "claude-plugins-official" not found`：用 `/plugin marketplace add anthropics/claude-plugins-official` 添加该市场，然后重试安装。
* `Plugin "<name>" not found in marketplace "claude-plugins-official"`：你本地的市场目录副本可能已过期。用 `/plugin marketplace update claude-plugins-official` 刷新它，然后重试安装。如果重试打印同一条消息，参见[市场中找不到插件](https://code.claude.com/docs/en/plugins/troubleshooting.md#plugin-not-found-in-marketplace)。

如果安装摘要报告 `Run /reload-plugins to apply.`，Claude Code 随后会替你运行该重载。如果重载警告你的下一条消息会重新读取对话，运行 `/reload-plugins --force` 使该插件的 skills 在当前会话中可用。然后让 Claude 评估一个已有的 skill，例如 `evaluate my summarize-changes skill with skill-creator`。插件会带你走一遍编写测试用例的过程，并运行循环：

* **测试用例**：把提示词、输入文件和预期行为存放在 skill 目录内的 `evals/evals.json`
* **隔离运行**：每个测试用例启动一个[子智能体](https://code.claude.com/docs/en/sub-agents.md)，让每次运行都从干净上下文开始，并记录 token 数和耗时
* **评分**：对照输出检查每条断言，并把通过或失败及证据写入 `grading.json`
* **基准**：把有 skill 与无 skill 的通过率、时间和 token 汇总到 `benchmark.json`，便于把通过率提升与 token、时间开销相比较
* **版本对比**：在两个版本的 skill 之间做盲测 A/B，让你在提交前确认某次编辑是改进
* **描述调优**：生成应触发和不应触发的提示词，测量命中率，并在 skill 在错误请求上激活时提出描述修改
* **审阅视图**：打开一份 HTML 报告，你可以检查每个输出并记录定性反馈，供下一轮迭代读取

关于 eval 文件格式和完整迭代工作流，参见 agentskills.io 上的[评估 skill 输出质量](https://agentskills.io/skill-creation/evaluating-skills)。关于基准和对比模式的背景，参见 [skill-creator 发布公告](https://claude.com/blog/improving-skill-creator-test-measure-and-refine-agent-skills)。

## 共享 skills

Skills 可以视受众在不同范围内分发：

* **项目 skills**：把 `.claude/skills/` 提交到版本控制
* **插件**：在你的[插件](https://code.claude.com/docs/en/plugins/overview.md)中创建 `skills/` 目录
* **托管**：通过[托管设置](https://code.claude.com/docs/en/managed-settings.md)在全组织范围部署

## 故障排除

### skill 未触发

如果 Claude 在应当使用你的 skill 时没有使用：

1. 检查描述是否包含用户会自然说出的关键词
2. 确认该 skill 出现在 `What skills are available?` 中
3. 尝试改写请求，使其更贴近描述
4. 如果该 skill 可由用户调用，用 `/skill-name` 直接调用它
5. 如果 `/skill-name` 也无法识别，检查 Claude Code 是否[拒绝了 skill 的名称](#characters-a-skill-name-cant-hold)
6. 如果该 skill 设置了 `paths` 字段，参见 [skill 路径不匹配](#skill-paths-dont-match)

如果前置元数据 YAML 格式有误，Claude Code 会在元数据为空的情况下加载 skill 正文，所以 `/skill-name` 仍可用，但 Claude 无法与你的 `description` 匹配。用 `--debug` 运行以查看解析错误。

如果该 skill 随插件发布，你可以在真实提示词上衡量它触发的频率，而不是逐条检查：写一个带 [`tool_used: Skill` 评分器](https://code.claude.com/docs/en/plugin-evals#create-your-first-eval-suite)的 eval 用例，并在每次修改描述后用 `claude plugin eval` 运行它。

要找出前置元数据无法解析的 `SKILL.md` 文件，在 skills 目录上运行 [`claude plugin validate`](https://code.claude.com/docs/en/plugins/cli-reference#validate-a-directory)，例如项目 skills 用 `claude plugin validate .claude/skills`，个人 skills 用 `claude plugin validate ~/.claude/skills`。需要 Claude Code v2.1.233 或更高版本。

### skill 路径不匹配

如果设置了 `paths` 字段的 skill 没有激活，检查它的模式是否相对于你的[主工作目录](https://code.claude.com/docs/en/permissions.md#working-directories)。还要检查 Claude 读取、编辑或写入的文件是否在该目录内。以下情况改为对照 Claude 的当前目录：

* Agent 工具或工作流中的子智能体处理这些文件时
* 你在 Git 仓库之外时
* Claude `cd` 到了你在主目录之外添加的目录，或嵌套仓库、worktree 中时

要让 skill 对兄弟 git worktree 中的文件激活，在该 worktree 中启动 Claude Code，或[用 `/cd` 把会话移到那里](https://code.claude.com/docs/en/permissions#move-the-session-to-another-directory)。如果你用 `/add-dir` 添加该 worktree，还要让 Claude `cd` 到那里。

### skill 触发过于频繁

如果 Claude 在你不想用 skill 时使用了它：

1. 把描述写得更具体
2. 如果你只想手动调用，加 `disable-model-invocation: true`

### Claude 不再遵循 skill

当 Claude 在第一次回答中遵循了 skill 而之后不再遵循时，修复方式取决于它跳过了什么，或对话是否被压缩：

* **Claude 跳过了每次都必须成立的规则**：把该规则移入[设置文件](https://code.claude.com/docs/en/hooks.md#hook-locations)或插件的 `hooks/hooks.json` 中的 [hook](https://code.claude.com/docs/en/hooks-guide.md)。Claude Code 在其事件发生时运行该 hook，例如编辑文件之前，无论 Claude 是否在遵循 skill。
* **Claude 跳过了应凭判断应用的指导**：把指导措辞得能覆盖整个任务，例如「每次编辑后都运行测试」而不是「运行测试」。Claude Code 在 skill 被调用时把其内容加入对话，并在之后的轮次[不重新读取该文件](#skill-content-lifecycle)。
* **对话被压缩了**：再次调用该 skill 以恢复完整内容。[压缩](https://code.claude.com/docs/en/how-claude-code-works.md#when-context-fills-up)之后，Claude Code [可能只保留被调用 skill 的开头部分](#skill-content-lifecycle)，所以把最重要的指令放在 `SKILL.md` 靠前的位置。

### skill 描述被截短

Claude Code 会把 skill 名称和描述的列表加载到上下文中，好让 Claude 知道有哪些可用。列表总是包含每个 skill 名称，但如果你有很多 skills，Claude Code 会丢掉一些描述以适配列表的字符预算，这会去掉 Claude 匹配你请求所需的关键词。预算按模型上下文窗口的 1% 缩放。当列表溢出时，Claude Code 从你最不常调用的 skills 开始丢弃描述，所以你用得最多的 skills 保留完整文本。

运行 `/doctor` 可得到列表上下文成本及其最大贡献者的估算。要找出值得关掉的 skills，运行 [`/skill-doctor`](#find-unused-skills)。当列表超出预算时，Claude Code 还会向调试日志写一条警告，用 [`--debug`](https://code.claude.com/docs/en/cli-reference#cli-flags) 可见。

`/context` 中的 Skills 一行报告应用预算之后列表的大小，所以它与模型收到的一致。在 v2.1.196 之前，该行统计每个描述的完整文本，可能显示比配置预算大好几倍的值。

要提高预算，设置 [`skillListingBudgetFraction`](https://code.claude.com/docs/en/settings-reference#skilllistingbudgetfraction)（例如 `0.02` = 2%），或把 `SLASH_COMMAND_TOOL_CHAR_BUDGET` 环境变量设为固定字符数。要为其他 skills 腾出预算，在 [`skillOverrides`](#override-skill-visibility-from-settings) 中把低优先级条目设为 `"name-only"`，让它们不带描述列出。你也可以在源头裁减 `description` 和 `when_to_use` 文本：把关键用例放在最前，因为无论预算如何，每个条目的合并文本都封顶在 1,536 个字符。该上限可用 [`skillListingMaxDescChars`](https://code.claude.com/docs/en/settings-reference#skilllistingmaxdescchars) 配置。

### skill 描述中的尖括号显示为 `&lt;` 和 `&gt;`

Claude Code 会把 `description` 和 `when_to_use` 字段中的 `<` 和 `>` 显示为 `&lt;` 和 `&gt;`。要显示 `<branch>` 这样的占位符，使用方括号或 [`argument-hint`](#frontmatter-reference)：

* **方括号**：把 `<branch>` 替换为 `[branch]`，它会按输入原样显示
* **`argument-hint`**：把占位符移到新的 `argument-hint: <branch>` 行。它显示在命令名之后。如果你还要把 skill 上传到 claude.ai 或 Skills API，先[检查那里是否接受 `argument-hint`](#using-skill-frontmatter-outside-claude-code)。

### 个人 skills 消失了

如果你在 `~/.claude/skills/` 创建的 skill 文件夹不见了，去 `~/.claude/skills/.trash/` 里找。当 Claude Code [从 claude.ai 同步 skills](#how-synced-skills-behave)时，它把它们下载到单独的 `synced` 子文件夹，不会移动或删除你创建的文件夹。

在 v2.1.280 之前，`~/.claude/skills/` 中一个名为 `manifest.json` 的文件会让 Claude Code 把该文件列出的 skill 文件夹移到 `~/.claude/skills/.trash/` 下带时间戳的文件夹，那些 skills 便不再加载。

> [!TIP]
>
> 要恢复 skill，把它的文件夹从带时间戳的文件夹移回 `~/.claude/skills/`。请在 Claude Code [删除它](https://code.claude.com/docs/en/claude-directory.md#cleaned-up-automatically)之前操作。

## 相关资源

* **[调试你的配置](https://code.claude.com/docs/en/debug-your-config.md)**：诊断 skill 为何不出现或不触发
* **[评估 skill 输出质量](https://agentskills.io/skill-creation/evaluating-skills)**：agentskills.io 上的 eval 文件格式和迭代工作流
* **[Skill 编写最佳实践](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices)**：编写适用于各 Claude 产品的指导
* **[子智能体](https://code.claude.com/docs/en/sub-agents.md)**：把任务委派给专门的 agents
* **[插件](https://code.claude.com/docs/en/plugins/overview.md)**：把 skills 与其他扩展一起打包和分发
* **[Hooks](https://code.claude.com/docs/en/hooks.md)**：围绕工具事件自动化工作流
* **[记忆](https://code.claude.com/docs/en/memory.md)**：管理 CLAUDE.md 文件以获得持久上下文
* **[命令](https://code.claude.com/docs/en/commands.md)**：内置命令和内置 skills 的参考
* **[权限](https://code.claude.com/docs/en/permissions.md)**：控制工具和 skill 访问
* **[Claude Tag skills](https://claude.com/docs/claude-tag/admins/skills-repo)**：提交到仓库的项目 skills 在该仓库用于 Claude Tag 频道时也会加载
