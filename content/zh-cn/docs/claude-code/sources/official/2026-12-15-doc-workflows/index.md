---
title: "文档：用动态工作流编排大规模子代理"
linkTitle: "动态工作流"
date: 2026-12-15
originalTitle: "Orchestrate subagents at scale with dynamic workflows"
sourceUrl: "https://code.claude.com/docs/en/workflows"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [多智能体, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：动态工作流是由 Claude 编写的 JavaScript 脚本，用于同时编排多个子代理，运行时在后台执行脚本而会话保持可响应；它适用于代码库审计、500 文件迁移和交叉核对研究等场景。Claude Code 内置 /deep-research 工作流，会从多个角度发起网络搜索、抓取并交叉核对来源、对每条主张投票，最后返回带引用的报告。用户可以在提示词中加入 ultracode 关键字，或通过 /effort ultracode 让 Claude 为每个实质性任务规划工作流，CLI 启动参数 claude --effort ultracode 还会把 effort 设为 xhigh。保存的工作流可放在项目 .claude/workflows/ 或 ~/.claude/workflows/，通过 /<name> 作为命令运行，也可放入插件的 workflows/ 目录并以插件名命名空间调用。运行时默认最多 16 个并发代理（可设 1 到 256），单次 parallel() 或 pipeline() 最多 4,096 项，每次运行最多 1,000 次 agent() 调用。

**保留理由**：给出了动态工作流的脚本编排方式、触发与审批选项、保存与插件分发方式，以及并发、规模和成本限制等细节。

---

用动态工作流大规模编排子代理

> 动态工作流（Dynamic workflows）通过 Claude 编写的脚本编排许多子代理，你可以重新运行该脚本。用于代码库审计、大规模迁移和交叉核对的研究。

> [!NOTE]
>
> 动态工作流在所有付费套餐、Anthropic API 访问，以及 Amazon Bedrock、Google Cloud 的 Agent Platform 和 Microsoft Foundry 上均可用。在 Pro 套餐上，可在 `/config` 的 Dynamic workflows 一行中开启。

动态工作流是一个 JavaScript 脚本，用于同时编排许多[子代理（subagents）](https://code.claude.com/docs/en/sub-agents.md)。Claude 会根据你描述的任务编写脚本，运行时（runtime）在后台执行该脚本，而你的会话保持可响应。

当一项任务需要的代理超过一次对话能协调的数量，或你希望把编排固化为可读、可重跑的脚本时，就适合使用工作流。示例包括全代码库的缺陷排查、500 个文件的迁移、需要让多个来源相互交叉核对的研究问题，以及值得从多个独立角度起草后再定案的困难计划。

## 何时使用工作流

[子代理](https://code.claude.com/docs/en/sub-agents.md)、[技能（skills）](https://code.claude.com/docs/en/skills.md)、[代理团队（agent teams）](https://code.claude.com/docs/en/agent-teams.md)和工作流都能执行多步骤任务。区别在于谁持有计划：

| | 子代理 | 技能 | 代理团队 | 工作流 |
| :- | :- | :- | :- | :- |
| 它是什么 | Claude 生成的一个执行者 | Claude 遵循的指令 | 监督对等会话的领头代理 | 运行时执行的脚本 |
| 谁决定下一步运行什么 | Claude，逐轮决定 | Claude，按提示词执行 | 领头代理，逐轮决定 | 脚本 |
| 中间结果存放在哪里 | Claude 的上下文窗口 | Claude 的上下文窗口 | 共享任务列表 | 脚本变量 |
| 什么可重复 | 执行者定义 | 指令 | 团队定义 | 编排本身 |
| 规模 | 每轮少量委派任务 | 与子代理相同 | 少数长时间运行的对等代理 | 每次运行数十到数百个代理 |
| 中断 | 重新开始该轮 | 重新开始该轮 | 队友继续运行 | 可在同一会话中恢复 |

工作流把计划搬进代码。使用子代理、技能和代理团队时，Claude 是编排者：它逐轮决定接下来生成或分配什么，每个结果都进入某个上下文窗口。工作流脚本自己持有循环、分支和中间结果，因此 Claude 的上下文只保存最终答案。

把计划搬进代码还让工作流能够应用可重复的质量模式，而不仅仅是运行更多代理：它可以让相互独立的代理在汇报前对抗性地评审彼此的发现，或从多个角度起草计划并相互权衡，从而得到比单次执行更可信的结果。

## 运行内置工作流

快速观看工作流运行的方式是运行 `/deep-research`，这是 Claude Code 内置的、用于跨多个来源调查一个问题的工作流（[内置工作流](#bundled-workflows)）。你会看到代理在后台按一系列阶段推进，而你的会话保持空闲，最后得到一份报告，而不是逐轮的对话记录。

**1. 运行工作流**

带上你想调查的问题运行 `/deep-research`。它会从多个角度并行发起网络搜索，抓取并交叉核对找到的来源，然后综合生成一份带引用的报告。

```text
/deep-research What changed in the Node.js permission model between v20 and v22?
```

**2. 允许工作流**

Claude Code 会询问是否允许该工作流。选择 **Yes** 继续。具体提示取决于你的权限模式。各模式的选项见[在运行前批准计划](#approve-the-plan-before-it-runs)。

**3. 查看进度**

运行在后台开始。运行 `/workflows` 打开它的进度视图：

```text
/workflows
```

如果 `/workflows` 显示的是运行列表，选择你刚刚启动的运行并按 Enter。视图中会显示每个阶段及其代理数量。可下钻到任意阶段查看其中的代理以及每个代理发现了什么。全部控制项的说明见[查看运行](#watch-the-run)。

你也可以在输入框下方的任务面板中查看：运行进行时，那里会出现一行进度摘要。按向下箭头将焦点移到它上面，再按 Enter 展开。

**4. 阅读报告**

运行结束后，报告会出现在你的会话中。它会引用每条主张的来源，未能通过交叉核对的主张已经被过滤掉。

当验证代理（verifier agents）无法检查某条主张时（例如遇到速率限制或 API 错误），报告会把该主张列为未验证，而不是算作已被反驳。

要为你自己的任务运行工作流，[让 Claude 编写一个](#have-claude-write-a-workflow)；一旦某次运行实现了你想要的结果，你可以把它[保存](#save-the-workflow-for-reuse)为你自己的命令。

### 内置工作流

Claude Code 包含 `/deep-research` 作为内置工作流：

| 命令 | 作用 |
| :- | :- |
| `/deep-research <question>` | 从多个角度就一个问题并行发起网络搜索，抓取并交叉核对找到的来源，对每条主张投票，并返回带引用的报告，其中未能通过交叉核对的主张会被过滤掉。要求 [WebSearch 工具](https://code.claude.com/docs/en/tools-reference.md#websearch-tool-behavior)可用 |

你[自己保存的工作流](#save-the-workflow-for-reuse)也会以同样方式成为命令，并出现在 `/` 自动补全中，与内置命令并列。

### 查看运行

工作流在后台运行，因此代理工作时会话保持可响应。随时运行 `/workflows` 可列出正在运行和已完成的工作流，然后选择一个打开它的进度视图。当会话只有一个运行时，`/workflows` 会跳过列表并直接打开该运行。要从列表中停止某个正在运行的工作流而不打开它，选择它并按 `x`。

进度视图会显示每个阶段及其代理数量。页脚列出各操作的按键：

| 按键 | 操作 |
| :- | :- |
| `↑` / `↓` | 选择阶段或代理 |
| `Enter` 或 `→` | 下钻到所选阶段，再进入某个代理的详情。在详情中，`Enter` 展开或折叠 |
| `Esc` 或 `←` | 返回上一层 |
| `j` / `k` | 当代理详情超出屏幕时在其中滚动 |
| `f` | 按状态筛选所选阶段中的代理列表。再次按下循环切换 |
| `p` | 暂停或恢复运行 |
| `x` | 停止所选代理；当焦点在运行上时停止整个工作流 |
| `r` | 重启所选运行中的代理 |
| `s` | 把该运行的脚本[保存](#save-the-workflow-for-reuse)为命令 |

代理详情列出该代理的提示词、它最近的工具调用及其结果。每次调用都会显示其状态，例如仍在运行或已失败。当代理自己维护任务列表时，详情中也会显示该列表及每个任务的状态。

按 `Enter` 展开详情。随后提示词和结果会完整显示，列出的每次调用会显示其输入及结果的开头部分。

## 让 Claude 编写工作流

你可以用两种方式让 Claude 为你的任务编写工作流：

* 在提示词中[要求使用工作流](#ask-for-a-workflow-in-your-prompt)，可以用你自己的话，或包含关键字 `ultracode`，Claude 就会为该任务编写一个工作流。
* [用 ultracode 让 Claude 决定](#let-claude-decide-with-ultracode)：设置 `/effort ultracode`，Claude 会为会话中的每个实质性任务规划工作流。

你也可以运行已存在的工作流命令：类似 `/deep-research` 的[内置工作流](#bundled-workflows)，或你已[保存](#save-the-workflow-for-reuse)的工作流。

### 在提示词中要求使用工作流

要在不改变会话强度（effort）级别的情况下把单个任务作为工作流运行，请在提示词中包含关键字 `ultracode`。用你自己的话提出要求，例如「use a workflow」或「run a workflow」，也同样有效：Claude 会把直接请求视为同样的启用方式。

```text
ultracode: audit every API endpoint under src/routes/ for missing auth checks
```

Claude Code 会在你的输入中高亮该关键字，Claude 会为该任务编写工作流脚本，而不是逐轮处理。该关键字只决定 Claude 如何组织工作：代理的工具调用会接受与会话中任何其他工具调用相同的权限检查和[沙箱化（sandboxing）](https://code.claude.com/docs/en/sandboxing.md)。

如果这次运行实现了你想要的结果，之后可以把它[保存为命令](#save-the-workflow-for-reuse)。如果你已经以其他方式构建了编排器，例如一个子代理提示词文件夹或一个分发工作的技能，可以把它指点给 Claude，并要求编写一个做同样事情的工作流。

#### 忽略或关闭关键字

若想在不请求工作流的情况下使用单词 `ultracode`，可以在单条提示词中跳过该关键字，或对所有提示词关闭该关键字：

* **单条提示词，在输入时**：把该词放在反引号中。

  例如，下面这条提示词是搜索文件的普通请求：

  ```text
  find every file that mentions `ultracode`
  ```
* **单条提示词，已在终端中高亮**：在该词后紧接着按 Backspace，或按 `Alt+W`。在 macOS 上，该按键是 `Option+W`，需启用 [Option 作为 Meta](https://code.claude.com/docs/en/terminal-config.md#enable-option-key-shortcuts-on-macos)。
* **对所有提示词**：在 `/config` 中关闭 [**Ultracode keyword trigger**](https://code.claude.com/docs/en/settings-reference.md#workflowkeywordtriggerenabled)。

#### 关键字在哪些地方生效

该关键字仅在你亲自输入的提示词中作为启用方式：交互式提示符中、IDE 扩展面板中、[Remote Control](https://code.claude.com/docs/en/remote-control.md) 客户端中，或在把键盘输入的 [`origin`](https://code.claude.com/docs/en/agent-sdk/typescript#sdkmessageorigin) 标记为 `{ kind: "human" }` 的 Agent SDK 应用中。当它通过其他途径到达会话时，不会启动工作流：

* 用 `-p` 传入的提示词
* Agent SDK 应用发送但未标记为人类输入的提示词
* 定时任务的提示词
* 被转发进对话的 webhook 负载或 pull request 评论

### 用 ultracode 让 Claude 决定

Ultracode 是 Claude Code 的一项设置，会在会话运行的任意[强度级别（effort level）](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)上，为该会话开启自动工作流编排。开启后，Claude 会为每个实质性任务规划工作流，而无需等待你要求。在 Claude Code 提示符中开启：

```text
/effort ultracode
```

要以已开启 ultracode 的状态启动会话，用 `claude --effort ultracode` 启动，它还会把强度级别设为 `xhigh`。

要从 `/effort` 滑块中开启，按 `Tab` 切换 **Ultracode** 开关，再按 `Enter` 应用。[调整强度级别](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)列出了开启 ultracode 的途径。

开启 ultracode 后，Claude 会判断何时某个任务值得使用工作流。单个请求可能连续变成多个工作流：一个用来理解代码，一个用来做修改，一个用来验证。这适用于会话中的每个任务，因此每个请求都会比没有工作流时消耗更多 token、耗时更长。在订阅套餐上，这些 token 会占用你的用量限额，因此开启 ultracode 的会话会比关闭时更快达到会话限额或每周限额。

开启 ultracode 已经表示你同意大规模运行，因此以下检查在它开启时不适用：

* 工作流运行不会出现 [`Large workflow` 警告](#cost)
* 会话的[并发子代理上限](https://code.claude.com/docs/en/sub-agents.md#concurrent-subagent-limit)不对 Claude 用 Agent 工具生成的子代理强制执行
* 在自动权限模式下，不会要求你[批准首次工作流启动](#approve-the-plan-before-it-runs)

`/effort ultracode` 在当前会话内有效；若要让每个会话启动时都开启，请设置 [`ultracode`](https://code.claude.com/docs/en/settings-reference#ultracode) 设置项。回到常规工作时用 `/effort ultracode off` 关闭。`/effort` 滑块只在 [ultracode 可用时](https://code.claude.com/docs/en/model-config.md#when-ultracode-is-available)提供该开关。在 v2.1.284 之前，`/effort ultracode` 会把会话设为 `xhigh`，而 `/effort ultracode off` 会以 `Invalid argument` 失败。

### 在运行前批准计划

在 CLI 中，每次运行的提示会显示计划的阶段以及以下选项：

* **Yes, run it**：启动运行
* **Yes, and don't ask again for `<name>` in `<path>`**：启动，并从此在该项目中不再询问此工作流。当你按名称运行内置、已保存或插件工作流时，Claude Code 会提供此选项；对 Claude 为当前任务编写的脚本则不提供。
* **View raw script**：在决定前阅读脚本
* **No**：取消

`Ctrl+G` 会在编辑器中打开脚本。选中 **Yes, run it** 或 **No** 时，按 `Tab` 为你的回答[添加注释](https://code.claude.com/docs/en/permissions.md#add-a-comment-when-you-answer-a-permission-prompt)。

是否看到此提示取决于你的[权限模式](https://code.claude.com/docs/en/permission-modes.md)：

| 权限模式 | 何时提示 |
| :- | :- |
| Auto | 仅首次启动。任何 **Yes** 都会在你的用户设置中记录同意，之后启动时不再提示。开启 ultracode 时完全跳过 |
| Manual、accept edits | 每次运行都提示，除非你已在该项目中为该工作流选择 **Yes, and don't ask again** |
| Bypass permissions | Claude Code 不提示。运行立即开始 |
| `claude -p`、Agent SDK | Claude Code 不提示 |

在 `claude -p` 和 Agent SDK 中，Workflow 工具调用会经过与会话其余部分相同的[权限评估](https://code.claude.com/docs/en/agent-sdk/permissions.md#how-permissions-are-evaluated)。拒绝规则、询问规则和 `dontAsk` 模式都会作用于该调用。要让工作流在这些运行中启动，请使用以下任一方式：

* **权限规则**：把 `Workflow` 加入允许规则以批准所有工作流，或用 `Workflow(<name>)` 按名称批准一个已保存的工作流。
* **自动权限模式**：在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下运行，分类器会审查该调用并可批准它。
* **绕过权限模式**：在 bypass permissions 模式下运行。
* **hook**：从 [`PreToolUse`](https://code.claude.com/docs/en/hooks#pretooluse) hook 为该调用返回 `"allow"`。在[计划模式（plan mode）](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)下，工作流不会仅凭 hook 的批准启动，因此请在那里改用权限规则或宿主（host）的批准。
* **你的宿主**：[`--permission-prompt-tool`](https://code.claude.com/docs/en/cli-reference#cli-flags)，或在使用 Agent SDK 时由 [`canUseTool`](https://code.claude.com/docs/en/agent-sdk/permissions) 回调批准。

在 Desktop 应用中，批准卡片会显示工作流名称、阶段列表和 token 用量提醒，并提供 **Once**、**Always** 和 **Deny** 操作。进度视图出现在 Background tasks 侧边窗格中。

工作流生成的子代理使用你的[权限规则](https://code.claude.com/docs/en/settings-reference.md#permission-settings)，Claude Code 会按照[子代理在哪种权限模式下运行](https://code.claude.com/docs/en/sub-agents.md#permission-modes)下的规则选择它们的权限模式。为避免长运行中反复提示，请在开始前把代理需要的工具加入允许规则。

### 保存工作流以便复用

当 Claude 为你会重复执行的任务编写工作流时，你可以把该次运行的脚本保存为命令。这样，类似每次分支都要跑的评审流程，每次都会运行同样的编排。

运行 `/workflows`，选择要保留的运行，按 `s`。在保存对话框中，Tab 在两个保存位置之间切换：

* 项目中的 `.claude/workflows/`：与每个克隆该仓库的人共享
* 主目录中的 `~/.claude/workflows/`：在所有项目中可用，仅你可见。如果你设置了 [`CLAUDE_CONFIG_DIR`](https://code.claude.com/docs/en/env-vars)，此位置是该路径下的 `workflows/` 目录。

保存对话框会显示个人位置的解析后路径。按 Enter 保存。之后从任一位置保存的工作流都会在后续会话中以 `/<name>` 运行。

Claude Code 在写入前会检查保存位置是否有符号链接，若遇到则显示错误而不是透过符号链接写入：

* 项目位置：若 `.claude`、`.claude/workflows` 或目标文件是符号链接，Claude Code 会拒绝。
* 个人位置：仅当目标文件本身是符号链接时 Claude Code 才拒绝，因此由 dotfiles 工具管理的 `~/.claude` 目录仍可使用。

在有多个 `.claude/` 目录的 monorepo 中，你可以把工作流放在它们所适用的包旁边。保存到项目位置时，会写入工作目录与仓库根之间已存在的、最近的 `.claude/workflows/` 目录；若还没有，则写入仓库根。项目工作流也会从这条路径上的每个 `.claude/workflows/` 加载，当多个目录定义了相同名称时，Claude Code 运行最接近工作目录的那个。

如果项目工作流和个人工作流同名，运行项目工作流。

### 通过插件分发工作流

要在团队或仓库之间共享工作流，可把它包含在[插件（plugin）](https://code.claude.com/docs/en/plugins/overview.md)中。把脚本放在插件根目录的 `workflows/` 目录下，或用 [`workflows` 清单字段](https://code.claude.com/docs/en/plugins/manifest-reference#fields)指向其他位置。

插件工作流以插件名作为命名空间。名为 `acme-tools` 的插件中若有一个 `meta.name` 为 `release-audit` 的脚本，会以 `/acme-tools:release-audit` 运行。

### 向已保存的工作流传入输入

已保存的工作流可以通过 `args` 参数接受输入。脚本以名为 `args` 的全局变量读取它。这可用于在调用时提供研究问题、目标路径列表或配置对象，而不必每次运行都编辑脚本。

下面这条提示词用一组 issue 编号运行已保存的工作流：

```text
Run /triage-issues on issues 1024, 1025, and 1030
```

Claude 会以结构化数据传递该列表，因此脚本可以直接对 `args` 调用数组和对象方法。如果省略 `args`，脚本中的该全局变量为 `undefined`。

## 工作流提示词示例

当任务大到单个代理的上下文放不下，或同一步骤需要跨许多条目运行时，工作流最合适。下面的提示词展示常见形态。每一条都让 Claude 为该任务编写并运行工作流；你不需要自己写脚本。

### 按同一问题审计许多文件

为每个文件分发一个代理，然后收集并验证发现。

```text
use a workflow to audit every route handler under src/routes/ for missing authentication checks, and adversarially verify each finding before reporting it
```

### 持续修复直到检查通过

运行检查器，修复失败项，重复直到通过或不再有进展。

```text
use a workflow to run tsc --noEmit and keep fixing the reported errors until the type check passes or two rounds in a row make no progress
```

### 并行迁移许多文件

发现要迁移的文件，在隔离副本中逐个转换，使编辑不冲突，并验证每个结果。

```text
use a workflow to migrate every component under src/components/ from JavaScript to TypeScript, working on each file in its own isolated copy
```

### 评审每个变更文件并写一份摘要

为每个文件运行一个评审者，然后把所有发现交给一个代理进行排序和去重。

```text
use a workflow to review every file changed in this PR for correctness issues, then merge the per-file findings into one ranked summary
```

### 跨多个来源研究一个主题

把阅读者分发到变更日志、issue 和文档上，然后综合。内置的 `/deep-research` 工作流就是这样做的；你也可以描述一个更窄的版本。

```text
use a workflow to research how our three competitors handle rate limiting: read their public docs and recent changelog entries in parallel, then compare the approaches
```

### 查找问题直到列表不再增长

分轮持续搜索，当新一轮没有新发现时停止。

```text
use a workflow to find flaky tests in this repo: run the suite repeatedly, record which tests fail intermittently, and stop once two rounds in a row find nothing new
```

### 保存的脚本长什么样

当你[保存工作流](#save-the-workflow-for-reuse)时，`.claude/workflows/` 中的文件包含一个 `meta` 块，后面是编排子代理的脚本主体。

下面是一个小型工作流的形态，便于你辨认 Claude 生成的内容：

```javascript
export const meta = {
  name: 'audit-routes',
  description: 'Audit every route handler for missing auth checks',
}

const found = await agent('List every .ts file under src/routes/.', {
  schema: { type: 'object', required: ['files'], properties: { files: { type: 'array', items: { type: 'string' } } } },
})

const audits = await pipeline(found.files, file =>
  agent(`Audit ${file} for missing authentication checks.`, { label: file }),
)

return audits.filter(Boolean)
```

主体是带顶层 `await` 的普通 JavaScript。`agent()` 生成一个子代理，`pipeline()` 为列表中的每一项运行一个，`parallel()` 同时运行一组代理任务并等待它们全部完成。

如果你在运行中途停止某个 `agent()` 调用，或它遇到不可恢复的 API 错误，该调用会解析为 `null`。`pipeline()` 会把每个 `null` 保留在结果数组中，这就是示例最后用 `.filter(Boolean)` 丢弃这些条目（包括[每次尝试都卡住的代理](#when-an-agent-stalls-and-restarts)所占的位置）的原因。

在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下，分类器审查子代理的操作时，脚本传给 `agent()` 的提示词不算作来自你的请求，因为 Claude Code 把它标记为脚本计算出的文本。

如果在 `agent()` 调用上传入 `schema`，该子代理会返回符合该形态的 JSON，而不是散文。Claude Code 在启动子代理前会检查 schema：当它能够证明 schema 自相矛盾时，该调用会失败并给出指出矛盾之处的错误，子代理不会启动。它能证明的一种矛盾是被 `additionalProperties: false` 排除的 `required` 键。

如果子代理的输出在五次尝试后仍未通过验证，该调用会失败，错误中包含最后一次验证失败的信息。要更改尝试次数，请设置 [`MAX_STRUCTURED_OUTPUT_RETRIES`](https://code.claude.com/docs/en/env-vars)。

### 编辑已保存的脚本

要更改[你保存的工作流](#save-the-workflow-for-reuse)，编辑其 `.js` 文件或让 Claude 做修改。编辑或要求之前，先运行 `/workflow-authoring` [内置技能](https://code.claude.com/docs/en/skills.md#bundled-skills)加载 Claude 编写脚本所依据的参考。该技能要求 Claude Code v2.1.248 或更高版本。

要在当前会话中运行编辑后的版本，运行 [`/reload-skills`](https://code.claude.com/docs/en/commands#all-commands) 重新读取工作流目录，然后再次运行 `/<name>`。

Claude Code 在加载并运行脚本时对文件的各部分应用以下规则：

* **`meta` 块**：把 `export const meta` 保留为第一条语句，并保持它是只含 `name` 和 `description` 的普通对象字面量。如果它包含字面量以外的内容，例如变量、函数调用或展开（spread），Claude Code 会把 `/<name>` 从 `/` 自动补全中移除。
* **主体**：除 `agent()`、`pipeline()` 和 `parallel()` 外，你可以调用 `phase()` 把后续代理在进度视图中归到一个标题下，调用 `log()` 在阶段上方显示消息，并读取 [`args`](#pass-input-to-a-saved-workflow) 全局变量。如果主体有语法错误，Claude Code 会在你运行工作流时报告。
* **`phases`**：如果你在 `meta` 中列出阶段，每个条目的标题必须与传给 `phase()` 的标题完全一致。没有对应条目的 `phase()` 标题会获得自己的进度分组。
* **时间戳与随机性**：Claude Code 会让 `Date.now()`、`Math.random()` 和无参数的 `new Date()` 在脚本内抛出异常，以便[重新启动的运行](#resume-after-a-pause)重复相同的 `agent()` 调用。请改为通过 `args` 传入时间戳。

你也可以编辑[单次运行的脚本](#how-a-workflow-runs)。[恢复运行](#resume-after-a-pause)说明了重新启动编辑后的脚本时哪些代理会再次运行。Workflow 工具的输入请参阅其 [Agent SDK 参考](https://code.claude.com/docs/en/agent-sdk/typescript.md#workflow)条目。

## 工作流如何运行

工作流运行时在隔离环境中执行脚本，与你的对话分离。中间结果留在脚本变量中，而不进入 Claude 的上下文。

除非 Claude 从脚本文件的路径启动运行，否则 Claude Code 会把本次运行的脚本写入 `~/.claude/projects/` 下你会话目录中的文件。运行开始时 Claude 会收到脚本路径，因此你可以向它询问。你可以打开该文件阅读 Claude 编写的编排，与之前运行的脚本做差异比较，或编辑它并让 Claude 从编辑后的版本重新启动。

Claude 只能从会话已被允许读取的脚本文件启动工作流。要运行工作目录之外的脚本，请先用 [`/add-dir`](https://code.claude.com/docs/en/permissions#working-directories) 或 [Read 允许规则](https://code.claude.com/docs/en/permissions.md#read-and-edit)添加其目录。

运行时随着运行推进跟踪每个代理的结果，这正是运行可在同一会话内[恢复](#resume-after-a-pause)的原因。

### 扇出中的提示词缓存

同一次运行中的代理可以读取彼此的[提示词缓存（prompt cache）](https://code.claude.com/docs/en/prompt-caching.md#subagents-and-the-cache)。两个以相同模型、强度级别、代理类型、工具、输出 schema 和工作目录运行的代理会构建相同的工具与系统提示词前缀，因此在某个匹配的兄弟代理开始响应后启动的代理，会在其首次请求时读取该兄弟代理的缓存。

工作流代理的请求不在主对话的[缓存 TTL 分组](https://code.claude.com/docs/en/prompt-caching.md#which-ttl-each-request-gets)内，因此其缓存默认保留五分钟，Claude 订阅也不例外。要保留一小时，请把 [`subagentPromptCacheTtl`](https://code.claude.com/docs/en/settings-reference#subagentpromptcachettl) 设为 `1h`。API 对 1 小时缓存的写入按更高费率计费。

当一次扇出同时启动多个匹配的代理时，Claude Code 会暂留除第一个之外的所有代理，直到第一个代理的响应开始，然后一起释放暂留的代理，使它们的首次请求读取共享前缀，而不是各自以未缓存方式处理。Claude Code 把暂留上限设为 [`CLAUDE_CODE_WORKFLOW_PREFIX_STAGGER_MS`](https://code.claude.com/docs/en/env-vars) 毫秒，默认 `5000`。设为 `0` 可禁用暂留。

### 行为与限制

运行时应用以下约束：

| 约束 | 原因 |
| :- | :- |
| 运行中不能有用户输入 | 运行只会因代理权限提示和[用量限额等待](#when-a-run-hits-your-usage-limit)而自行暂停。若要在阶段之间签核，请把每个阶段作为单独的工作流运行 |
| 工作流本身不能直接访问文件系统或 shell | 代理负责读取、写入和运行命令。脚本负责协调代理 |
| 不能加载模块：包含 `import()` 的脚本会在运行开始前失败 | 脚本主体是普通 JavaScript。把需要库的工作放进代理的任务中 |
| 默认最多 16 个并发代理；当 Claude Code 可用的 CPU 更少时（包括受 CPU 限制的容器内）会更少。要更改上限，将 [`CLAUDE_CODE_WORKFLOW_MAX_CONCURRENT_AGENTS`](https://code.claude.com/docs/en/env-vars#variables) 设为 1 到 256 的值，需要 Claude Code v2.1.269 或更高版本 | 限制本地资源占用 |
| 在扇出中，与第一个代理共享提示词缓存前缀的代理默认在它之后最多 5 秒内启动 | 除第一个之外都读取[第一个代理缓存的前缀](#prompt-caching-in-a-fan-out)，而不是各自以未缓存方式处理 |
| 单次 `parallel()` 或 `pipeline()` 调用最多 4,096 个条目：更长的列表会被运行时以错误拒绝 | 静默设限会在不告知脚本的情况下丢弃部分工作 |
| 每次运行 1,000 次 `agent()` 调用 | 防止失控循环 |

## 管理运行

运行开始后，你可以从 `/workflows` 视图管理它，或展开输入框下方任务面板中它的进度行。

当你停止一次运行时，只要它的任意代理进程仍在运行，它就会留在任务面板中。若再次停止，Claude Code 会重新向这些进程发信号。

### 恢复运行

要恢复已暂停、已停止或失败的运行，在 [`/workflows`](#watch-the-run) 中打开它并按 `p`。如果进度视图页脚没有列出 `p`，让 Claude 用同一脚本重新启动该工作流。在其代理退出之前，Claude Code 会拒绝恢复运行。已完成的代理通常会[返回其保存的结果](#which-agents-run-again)。

#### 哪些代理会再次运行

Claude Code 按代理启动的顺序重放运行，每个代理要么返回其保存的结果，要么再次运行：

* **已完成**：返回保存的结果。第一个提示词与上次运行不同的代理（因为你编辑了脚本，或更早的代理返回了不同的内容）会再次运行，其后的每个代理也会再次运行，包括已完成的代理。

  在 v2.1.305 之前，如果你重新启动未编辑的脚本，且其 `pipeline()` 条目或 `parallel()` 任务各自运行了多个代理，已完成的代理也可能再次运行。要停止新运行中的这类重跑，请更新 Claude Code。
* **停止时仍在运行**：重新开始。停止整个运行不会把任何代理算作失败。
* **失败**，包括[遇到用量限额](#when-a-run-hits-your-usage-limit)：再次运行，并且在其失败之后启动的已完成代理也可能再次运行。仅停止单个代理（在 [`/workflows`](#watch-the-run) 中选择它并按 `x`）算作失败。

如果你把原本启动 A、B、C、D 的脚本编辑为启动 A、C、B、D，那么第二个启动的代理现在是 C，而上次运行启动的是 B。重新启动时 A 会从缓存返回，C、B、D 会再次运行。

#### 离开会话后恢复

如果你在工作流运行进行中把会话转入后台或退出 Claude Code，运行不会自行继续。只有当 Claude 用 `Workflow` 调用重新启动它时，运行才会继续，该调用会[从其保存的结果重放运行](#which-agents-run-again)。

* **你把会话转入后台，或选择了 [`Move to background and exit`](https://code.claude.com/docs/en/agent-view#from-inside-a-session)**：如果在你查看[后台会话](https://code.claude.com/docs/en/agent-view.md#what-carries-over-when-you-background)时运行尚未继续，在那里让 Claude 重新启动该工作流。根据你的[权限模式](#approve-the-plan-before-it-runs)，Claude Code 会先要求你批准重新启动。如果会话在 agent view 中显示在 `Needs input` 下，[附加到它](https://code.claude.com/docs/en/agent-view.md#attach-to-a-session)以回答批准提示。
* **后台会话中的重新启动失败并显示 `nothing to resume`**：让 Claude 以新运行重新开始该工作流。如果 Claude 是从 `~/.claude/projects/` 之外的脚本文件路径启动该运行的，例如你工作目录中的脚本，Claude 无法在后台会话中重新启动它。
* **你选择了 `Exit and stop tasks`，或没有被提供 `Move to background and exit`**：运行随会话停止，Claude Code 会把该运行保存的结果保留在 `~/.claude/projects/` 下该会话的目录中。在 shell 中用 `claude --resume` 恢复会话，然后让 Claude 重新启动该工作流。在全新会话中，Claude 没有更早的运行可供重新启动，会重新开始该工作流。

在[云会话（cloud session）](https://code.claude.com/docs/en/claude-code-on-the-web.md)中，Claude Code 还会把运行的结果随会话的对话历史一起保存，即使会话的 VM 被回收也能保留。当你[重新打开这样的会话](https://code.claude.com/docs/en/claude-code-on-the-web.md#environment-expired)并让 Claude 重新启动工作流时，已完成的代理仍会返回其保存的结果。

在本地和云会话中都是如此：当 Claude 重新启动更早的运行，而 Claude Code 完全找不到该运行保存的结果时，重新启动会失败并显示 `nothing to resume` 错误，而不是自行从头开始运行。请让 Claude 以新运行重新开始该工作流。

### 运行遇到用量限额时

当某个代理遇到你的 claude.ai [用量限额](https://code.claude.com/docs/en/interactive-mode.md#wait-for-a-usage-limit-to-reset)时，运行会暂停，而不是让该代理失败。遇到限额的代理会等待重置，且不会启动新代理。限额重置后不久，等待中的代理会再次运行，运行自行继续。需要 Claude Code v2.1.271 或更高版本，或在 Desktop 的 [Code 标签页](https://code.claude.com/docs/en/desktop.md)中需要 [v2.1.319 或更高版本](https://code.claude.com/docs/en/desktop.md#claude-code-version-in-the-code-tab)。在更早版本中，受影响的代理会失败。

运行等待期间，其在任务面板中的进度行和 [`/workflows`](#watch-the-run) 标题会显示限额何时重置。在 Code 标签页中，运行会显示一行类似 `Paused at usage limit · continues after 3:45 PM if the app stays open` 的文字。请保持应用打开。

只有当以下条件全部成立时运行才会暂停；任一条件不成立时，受影响的代理会失败：

* 会话使用 claude.ai 订阅登录，且未启用[按用量计费](https://code.claude.com/docs/en/interactive-mode.md#start-a-wait-yourself)，并且属于以下会话类型之一：
  * 交互式终端会话。在 [非交互模式](https://code.claude.com/docs/en/headless.md)（使用 `claude -p` 或 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md)）、[后台会话](https://code.claude.com/docs/en/agent-view.md)、[Remote Control](https://code.claude.com/docs/en/remote-control.md) 或[代理团队](https://code.claude.com/docs/en/agent-teams.md)队友会话中，运行不会暂停。
  * 你在 Code 标签页中启动的本地会话。在 SSH、WSL 或[定时任务](https://code.claude.com/docs/en/desktop-scheduled-tasks.md)会话中，在从 Remote Control 或通过[企业启动器](https://code.claude.com/docs/en/corporate-launcher.md)启动的会话中，或在设置了 [`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`](https://code.claude.com/docs/en/env-vars#variables) 时，运行不会暂停。
* [`autoContinueAtUsageLimit`](https://code.claude.com/docs/en/settings-reference#autocontinueatusagelimit) 已开启，这与让会话自身[等待用量限额重置](https://code.claude.com/docs/en/interactive-mode.md#wait-for-a-usage-limit-to-reset)的是同一设置。如果你在等待期间关闭它，等待会结束，等待中的代理会失败。
* 在 Code 标签页中，[会话限额卡片](https://code.claude.com/docs/en/errors.md#youve-hit-your-session-limit)上的 **Auto-continue when limits reset** 复选框已勾选（默认已勾选）。如果你取消勾选，Code 标签页会话中的运行将停止暂停，除非托管设置把 `autoContinueAtUsageLimit` 设为 `true`。
* 限额在 24 小时内重置。每周限额的重置时间可能更晚。
* 运行尚未已经等待过两次。当它第三次遇到限额时，该代理会失败。

要完成因限额而代理失败的运行，请在限额重置后让 Claude [重新启动该工作流](#which-agents-run-again)。

### 代理卡住并重启时

输出停止到达足够长时间的代理会从同一提示词重新开始。在 [`/workflows`](#watch-the-run) 中，其名称会添上 `(retry 1)` 后缀，详情会显示 `attempt 2 (stalled)`。重启是自动的，你无需做任何事。

卡住的尝试已经更改的文件会保持更改。卡死窗口（stall window）是 Claude Code 等待代理输出多久后结束该次尝试。代理花在等待自身工具调用或[用量限额重置](#when-a-run-hits-your-usage-limit)上的时间不计入卡死窗口。

代理最多重启五次，包括你用 `r` 请求的任何重启。如果第六次尝试也卡住，`agent()` 调用会失败，错误开头会说明原因：

* `agent stalled on all 6 attempts`：每次尝试在整个窗口内都没有输出。如果该代理的工作会让它沉默那么久，请延长窗口
* `agent lost its reply on all 6 attempts`：每次尝试的响应流都静默了，Claude Code 放弃等待。延长卡死窗口没有帮助，因为[流式空闲看门狗（streaming idle watchdog）](https://code.claude.com/docs/en/network-config.md#streaming-idle-watchdogs)先结束了响应，而 `CLAUDE_STREAM_IDLE_TIMEOUT_MS` 设置该看门狗的超时
* `agent abandoned after 6 attempts`：各次尝试以不同方式结束，错误会按顺序列出

你可以给一个代理或所有代理更多时间在窗口结束前产生输出：

* **单个代理**：在其 `agent()` 调用上传入以毫秒计的 `stallMs`，例如 `agent(prompt, { stallMs: 1800000 })` 表示 30 分钟
* **所有代理**：设置 [`CLAUDE_ASYNC_AGENT_STALL_TIMEOUT_MS`](https://code.claude.com/docs/en/env-vars#variables)，它同样适用于工作流之外的子代理

失败后运行是否继续取决于脚本如何调用该代理：

* **在 [`parallel()` 或 `pipeline()`](#what-the-saved-script-looks-like) 内**：运行继续，用 `null` 代替该代理的结果
* **直接 await**：运行以该错误结束

要重试，让 Claude 重新启动该工作流。[恢复运行](#resume-after-a-pause)说明了哪些会再次运行。

### 成本

工作流会生成许多代理，因此单次运行可能比在对话中处理同一任务消耗明显更多的 token。运行会计入你套餐的用量和速率限制。

要在投入大任务前评估开销，先在小切片上运行工作流，例如一个目录或一个窄问题。你可以随时在 `/workflows` 视图中停止运行，通常还能[保留已完成的工作](#resume-after-a-pause)。要让运行使用更少的代理，请选择 `small` [规模指引](#set-a-size-guideline)。

Claude Code 还会标记异常增大的运行。当工作流计划超过 25 个代理，或预计 token 总量超过 150 万时，其在输入框下方任务面板中的进度行会显示 `Large workflow` 警告。警告会指向 [`/workflows`](#watch-the-run)，你可以在那里停止运行。

该警告是建议性的：它不会暂停或限制运行。有两个设置会改变何时看到它：

* 如果你自己选择了[规模指引](#set-a-size-guideline)，其代理数会取代 25 个代理的阈值。内置默认指引让阈值保持为 25。
* 开启 [ultracode](#let-claude-decide-with-ultracode) 的会话不会显示该警告，因为开启 ultracode 已经表示你同意大规模运行。

Claude Code 按[与子代理相同的顺序](https://code.claude.com/docs/en/sub-agents.md#choose-a-model)为每个工作流代理选择模型。脚本为某个阶段指定的模型在该顺序中算作按调用指定的模型。若没有其他指定，代理运行在你的会话模型上。

你可以通过以下方式控制模型成本：

* 如果你通常为常规工作切换到更小的模型，在大运行前检查 `/model`
* 描述任务时，让 Claude 为不需要最强模型的阶段使用更小的模型

当 [`availableModels` 允许列表](https://code.claude.com/docs/en/model-config#restrict-model-selection)阻止脚本为某个代理请求的模型时，该代理会改用替代模型运行，遵循[与子代理相同的替换规则](https://code.claude.com/docs/en/sub-agents.md#when-an-allowlist-blocks-a-subagent-model)。

### 设置规模指引

规模指引（size guideline）告诉 Claude 在编写动态工作流时目标使用多少个代理。Claude Code 会把指引作为建议而非上限发给 Claude，因此要求不同规模的提示词仍会覆盖它。

每个值对应一个代理数量：

| 值 | Claude 目标代理数量 |
| :- | :- |
| `unrestricted` | 无指引：Claude 按任务调整工作流规模 |
| `small` | 少于 5 个代理 |
| `medium` | 少于 10 个代理 |
| `large` | 少于 50 个代理 |

默认值是 `medium`；若你以 Pro 套餐登录且 Claude Code 为 v2.1.271 或更高版本，默认值是 `small`。在你选择值之前，`/config` 中该行会把该值标为默认值，工作流的 `Running in background` 行会写明当前生效的规模。

要更改指引，在 `/config` 中为 Dynamic workflow size 设置选择一个值，或运行 `/config workflowSizeGuideline=small`。你也可以在任何设置文件中设置 [`workflowSizeGuideline` 键](https://code.claude.com/docs/en/settings-reference#workflowsizeguideline)；该值优先于 `/config`，当设置文件提供了该值时 Claude Code 会隐藏 `/config` 中的该行。

更改在下一条提示词时生效。无论该设置如何，[运行时代理上限](#behavior-and-limits)仍然适用。

### 关闭工作流

工作流在 CLI、Desktop 应用、IDE 扩展、使用 `claude -p` 的[非交互模式](https://code.claude.com/docs/en/headless.md)以及 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 中可用。相同的禁用设置适用于所有入口。

你可以为自己在 `/config`、设置中或通过环境变量关闭工作流：

* 在 `/config` 中把 Dynamic workflows 切到关闭。跨会话持久生效。
* 在 `~/.claude/settings.json` 中设置 `"disableWorkflows": true`。跨会话持久生效。
* 设置 `CLAUDE_CODE_DISABLE_WORKFLOWS=1`。在启动时读取，因此你在哪里设置它都生效。

要为整个组织关闭工作流，在[托管设置（managed settings）](https://code.claude.com/docs/en/server-managed-settings.md)中设置 `"disableWorkflows": true`，或使用 [Claude Code 管理员设置](https://claude.ai/admin-settings/claude-code)页面上的开关。

如果你只使用管理员设置开关或[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)，当 `ANTHROPIC_BASE_URL` 指向 LLM 网关时，工作流仍能运行。要让设置部署生效，见[在网关会话中保持动态工作流关闭](https://code.claude.com/docs/en/llm-gateway#keep-dynamic-workflows-off-in-gateway-sessions)。

关闭工作流后：

* `/workflows` 进度视图、工作流命令和 `/workflow-authoring` 技能不可用
* `ultracode` 关键字不再触发运行，且 `/effort` 中的 **Ultracode** 开关会被移除

已经在进行中的运行会继续。

关闭工作流也会使 [ultracode](#let-claude-decide-with-ultracode) 不可用。没有哪项托管设置能单独排除 ultracode：在它[可用](https://code.claude.com/docs/en/model-config.md#when-ultracode-is-available)的任何地方，用户都可以用 `/effort ultracode` 开启它。[强度上限（effort cap）](https://code.claude.com/docs/en/model-config.md#organization-effort-limits)会降低开启 ultracode 的会话运行的强度级别，但不会关闭 ultracode。

## 相关资源

* [并行运行代理](https://code.claude.com/docs/en/agents.md)：比较子代理、agent view、代理团队和工作流
* [创建自定义子代理](https://code.claude.com/docs/en/sub-agents.md)：工作流编排的执行者原语
* [管理成本](https://code.claude.com/docs/en/costs.md)：多代理运行如何计入用量限额
