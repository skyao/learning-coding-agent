---
title: "子 agent（Subagents）"
linkTitle: "子 agent"
date: 2026-12-13
originalTitle: "Agents Window subagents"
sourceUrl: "https://docs.grok.com/build/agents-window/subagents"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [多智能体, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Subagent 是主 agent 可委派任务的专用助手，各自有独立上下文窗口，只把最终结果回传父 agent。Agents Window 自带 Explore（用更快的模型并行搜索代码库）与 Browser（经 MCP 控制浏览器并过滤 DOM 快照与截图）；自定义 subagent 用 markdown 加 YAML frontmatter 定义，放在 `.cursor/agents/` 或 `~/.cursor/agents/`，并兼容读取 `.claude/agents/` 与 `.grok/agents/`。frontmatter 字段为 `name`、`description`、`model`（默认 `inherit`）、`readonly`、`is_background`，模型 ID 后可加 `composer-2.5[fast=false]`、`claude-opus-5[effort=high]` 这类参数；自 2.5 起 subagent 可再起子 subagent，但有层数上限，每次执行返回 agent ID 可用于恢复。

**保留理由**：清楚呈现子 agent 的上下文隔离、前台/后台两种阻塞策略、按模型与只读权限配置的委派契约，以及嵌套与恢复机制，是拆解子 agent 设计的直接材料。

---

Agents Window 的子 agent（subagent）

> [!NOTE]
> 另一界面
>
> 本页讲的是 Agents Window。关于终端 UI（Terminal UI），见[终端 UI 中的 subagent](/build/features/subagents)。

子 agent（subagent）是专用的 AI 助手，Grok Build 的 agent 可以把任务委派给它们。每个 subagent 在自己的上下文窗口中运行，处理特定类型的工作，并把结果返回给父 agent。可以用 subagent 把复杂任务拆开、并行工作，并在主对话中保留上下文。

内置 subagent 和 `.cursor/agents/` 中的项目 subagent 可在编辑器、旧版 CLI（`cursor-agent`）和 [Cloud Agents](/build/agents-window/cloud-agent) 中使用。`~/.cursor/agents/` 中的用户 subagent 在编辑器和自托管 worker 上加载，取自 worker 机器的 home 文件夹。见[文件位置](#file-locations)。

**上下文隔离** —— 每个 subagent 都有自己的上下文窗口。长时间的研究或探索任务不会占用主对话的空间。

**并行执行** —— 同时启动多个 subagent。可以并行处理代码库的不同部分，不必等待按顺序完成。

**专用专长** —— 可以为 subagent 配置自定义提示词、工具访问权限和模型，用于特定领域的任务。

**可复用性** —— 定义自定义 subagent，并在多个项目中复用。

## Subagent 如何工作

当 Agent 遇到复杂任务时，可以自动启动一个 subagent。subagent 会收到一条包含所有必要上下文的提示词，自主工作，并返回一条带有其结果的最终消息。

subagent 从干净的上下文开始。由于 subagent 无法访问先前的对话历史，父 agent 要在提示词中包含相关信息。

### 前台与后台

subagent 以两种模式之一运行：

| 模式           | 行为                                                                 | 适用场景                                      |
| :------------- | :----------------------------------------------------------------------- | :-------------------------------------------- |
| **前台** | 阻塞直到 subagent 完成，立即返回结果。 | 需要其输出的顺序任务。 |
| **后台** | 立即返回，subagent 独立工作。 | 长时间运行的任务或并行的多条工作流。 |

## 内置 subagent

Grok Build 包含两个内置 subagent，自动处理上下文密集的操作。这些 subagent 是基于对那些触到上下文窗口上限的 agent 对话的分析而设计的。

| 子 agent     | 用途                          | 为什么是 subagent                                    |
| :----------- | :------------------------------- | :----------------------------------------------------- |
| **Explore**  | 搜索并分析代码库 | 代码库探索会产生大量中间输出，会把主上下文撑大。使用更快的模型运行许多并行搜索。 |
| **Browser**  | 通过 MCP 工具控制浏览器 | 浏览器交互会产生嘈杂的 DOM 快照和截图。subagent 把这些过滤成相关结果。 |

### 两个界面上的内置 subagent

两个界面自带的内置 subagent 不同，而且两者都有一个名为 `explore` 的 subagent，但定义不同。自定义 subagent 所在的目录也不同：Agents Window 中是 `.cursor/agents/` 和 `~/.cursor/agents/`，终端 UI 中是 `.grok/agents/` 和 `~/.grok/agents/`。

| | Agents Window | Terminal UI |
|---|---|---|
| 内置项 | **Explore**、**Browser** | `general-purpose`、`explore`、`plan`，外加若干角色（personas） |
| `explore` | 使用更快的模型运行许多并行搜索 | 只能读取、列出和搜索 |

### 为什么需要这些 subagent

这些操作有共同特点：会产生嘈杂的中间输出，受益于专门的提示词和工具，并且可能消耗大量上下文。把它们作为 subagent 运行可以解决几个问题：

* **上下文隔离**：中间输出留在 subagent 中，父 agent 只看到最终摘要。
* **模型灵活性**：explore subagent 默认使用更快的模型。这使得在单次主 agent 搜索所需的时间内可以运行 10 个并行搜索。
* **专用配置**：每个 subagent 的提示词和工具访问都针对其具体任务做了调整。
* **成本效率**：更快的模型花费更低。把 token 密集的工作隔离到 subagent 中，并选用合适的模型，可以降低总体成本。

你不需要配置这些 subagent。Agent 会在合适的时候自动使用它们。

## 何时使用 subagent

| 以下情况使用 subagent……                                      | 以下情况使用技能（skill）……                                      |
| :--------------------------------------------------------- | :------------------------------------------------------ |
| 长时间的研究任务需要上下文隔离 | 任务是单一用途的（生成变更日志、格式化） |
| 并行运行多条工作流 | 想要一个快速、可重复的操作 |
| 任务跨多个步骤、需要专门专长 | 任务一次就能完成 |
| 想要对工作进行独立验证 | 不需要单独的上下文窗口 |

> [!TIP]
>
> 如果你发现自己在为一个简单的单一用途任务（例如「生成变更日志」或「格式化 import」）创建 subagent，可以考虑改用[技能（skill）](/build/agents-window/skills)。

## 快速开始

Agent 会在合适的时候自动使用 subagent。你也可以让 Agent 创建一个自定义 subagent：

```text
Create a subagent file at .cursor/agents/verifier.md with YAML frontmatter (name, description) followed by the prompt. The verifier subagent should validate completed work, check that implementations are functional, run tests, and report what passed vs what's incomplete.
```

[在 Grok Build 中打开](cursor://anysphere.cursor-deeplink/prompt?text=Create%20a%20subagent%20file%20at%20.cursor%2Fagents%2Fverifier.md%20with%20YAML%20frontmatter%20%28name%2C%20description%29%20followed%20by%20the%20prompt.%20The%20verifier%20subagent%20should%20validate%20completed%20work%2C%20check%20that%20implementations%20are%20functional%2C%20run%20tests%2C%20and%20report%20what%20passed%20vs%20what%27s%20incomplete.)

如需更多控制，可以在项目目录或用户目录中手动创建自定义 subagent。

## 自定义 subagent

定义自定义 subagent，用于承载专门知识、落实团队标准，或自动化重复性工作流。

### 文件位置

| 类型                  | 位置              | 加载位置                |
| :-------------------- | :-------------------- | :---------------------------- |
| **项目 subagent** | `.cursor/agents/`     | 当前项目的编辑器、旧版 CLI（`cursor-agent`）和 Cloud Agents |
|                       | `.claude/agents/`     | 仅当前项目（兼容 Claude） |
|                       | `.grok/agents/`       | 与 `.cursor/agents/` 相同（兼容 Grok） |
| **用户 subagent** | `~/.cursor/agents/`   | 编辑器（你打开的每个项目）和自托管 worker |
|                       | `~/.claude/agents/`   | 当前用户的所有项目（兼容 Claude） |
|                       | `~/.grok/agents/`     | 仅编辑器（兼容 Grok） |

当 Grok Build 设置 → Agent → 第三方导入（Third-Party Imports）中的 **纳入第三方插件、技能和其他配置（Include Third-Party Plugins, Skills, and Other Configs）** 打开时，才会加载 `.grok/` 文件夹。旧版 CLI（`cursor-agent`）和托管的 Cloud Agents 不会从你的 home 文件夹读取 subagent；要在这些环境中使用 subagent，需把它们提交到仓库的 `.cursor/agents/`。Grok Build 终端 UI（`grok`）读取 `.grok/agents/` 和 `~/.grok/agents/`（见[终端 UI 中的 subagent](/build/features/subagents)）。[自托管 worker](/build/agents-window/cloud-agent/self-hosted/pool#home-folder-config) 读取其自己 home 文件夹中的 `~/.cursor/agents/`。

名称冲突时项目 subagent 优先。当多个位置包含同名 subagent 时，`.cursor/` 优先于 `.claude/` 或 `.grok/`。

### 文件格式

每个 subagent 是一个带 YAML frontmatter 的 markdown 文件：

```text
---
name: security-auditor
description: Security specialist. Use when implementing auth, payments, or handling sensitive data.
model: inherit
readonly: true
---

You are a security expert auditing code for vulnerabilities.

When invoked:
1. Identify security-sensitive code paths
2. Check for common vulnerabilities (injection, XSS, auth bypass)
3. Verify secrets are not hardcoded
4. Review input validation and sanitization

Report findings by severity:
- Critical (must fix before deploy)
- High (fix soon)
- Medium (address when possible)
```

### 配置字段

| 字段           | 类型    | 必需 | 默认值                | 说明                                                                                     |
| :-------------- | :------ | :------- | :--------------------- | :---------------------------------------------------------------------------------------------- |
| `name`          | string  | 否 | 由文件名推导 | 显示名称和标识符。使用小写字母和连字符。 |
| `description`   | string  | 否 | — | 在 Task 工具提示中显示的简短说明。Agent 读取它来决定是否委派。 |
| `model`         | string  | 否 | `inherit` | 要使用的模型：`inherit` 或具体的模型 ID。见[模型配置](#model-configuration)。 |
| `readonly`      | boolean | 否 | `false` | 若为 `true`，subagent 以受限的写权限运行（不能编辑文件，不能执行改变状态的 shell 命令）。 |
| `is_background` | boolean | 否 | `false` | 若为 `true`，subagent 在后台运行，不阻塞父 agent。 |

### 模型配置

`model` 字段控制 subagent 使用哪个模型。有两个选项：

| 值              | 行为                                                                                   |
| :----------------- | :----------------------------------------------------------------------------------------- |
| `inherit`          | 使用与父 agent 相同的模型。这是默认值。 |
| 具体的模型 ID | 使用你指定的确切模型，例如 `composer-2.5` 或 `claude-opus-5`。可用 ID 见[模型参考](/build/agents-window/models-and-pricing)。 |

当 subagent 需要与父 agent 相同的推理能力时，选 `inherit`。当你需要某个特定模型的能力、而不论父 agent 使用什么时，使用具体的模型 ID。

#### 模型参数

在模型 ID 后加方括号，可以设置速度、推理强度（reasoning effort）和上下文窗口等按模型生效的选项。选项写成 `id=value` 对，多个选项用逗号分隔。

| 示例                                       | 行为                                                                                  |
| :-------------------------------------------- | :---------------------------------------------------------------------------------------- |
| `composer-2.5[]`                              | 固定为基础模型。空方括号选择标准变体，而不是快速变体。 |
| `composer-2.5[fast=false]`                    | 显式选择标准（非快速）变体。 |
| `claude-opus-5[effort=high]`                  | 把推理强度设为 `high`。 |
| `claude-opus-5[context=300k]`                 | 把上下文窗口设为 300k token。 |
| `claude-opus-5[effort=high,context=300k]`     | 组合多个选项。 |

可用选项取决于模型，使用的 `id=value` 对与 SDK 的[模型参数](/build/agents-window/sdk/typescript#model-parameters)相同。

```text
---
name: planner
description: Plans complex changes before implementation.
model: claude-opus-5[effort=high]
---

Break the task into a clear, ordered implementation plan.
```

#### 配置的模型不被使用时

除以下情况外，Grok Build 会遵循 subagent frontmatter 中的 `model` 字段：

* **团队管理员限制**：你所在组织的管理员封禁了指定的模型。
* **旧版 Max Mode 设置**：在旧版按请求计费的套餐上，该模型需要 [Max Mode](/build/agents-window/help/ai-features/max-mode)，而你没有启用它。
* **套餐限制**：该模型在你当前的套餐中不可用。

在这些情况下，Grok Build 会回退到一个兼容的模型。如果你看到意外的模型行为，检查你的套餐和模型设置。

```text
---
name: code-reviewer
description: Reviews code for correctness and style.
model: inherit
---

Review the code changes for bugs, style issues, and edge cases.
```

```text
---
name: search-agent
description: Searches the codebase for relevant files and symbols.
model: inherit
---

Search the codebase and return relevant file paths and code snippets.
```

```text
---
name: reasoning-agent
description: Handles complex architectural decisions.
model: claude-opus-5
---

Analyze the architecture and recommend changes with detailed reasoning.
```

## 父 agent 的模型与用量池

模型选择器（包括 Auto）作用于父 agent。subagent 可以运行不同的模型：

* 内置 subagent（Explore、Browser）为子任务挑选模型。
* 自定义 subagent 使用 `inherit` 或 frontmatter 中的 `model` 字段。
* 父 agent 在启动 subagent 时可以指定模型。

每个请求按实际运行模型的标价计费。指定名称的第三方模型按[第三方用量](/build/agents-window/models-and-pricing#third-party-models)计费，从 The X Subscription 的预付额度中扣除，或在旧版 Grok Build 套餐上从 Other Models 池中扣除，即使父对话使用的是 Auto、Grok 或 Composer 也是如此。在 Teams 和 Enterprise 上，符合条件的第三方请求还会产生 [Grok Build Token Rate](/build/agents-window/models-and-pricing#grok-build-token-rate)。第三方模型在每一档定价中缓存读取价格都严格低于每百万 token $0.10 时，可获豁免。

subagent 任务卡片会显示实际运行的模型。[用量仪表盘](https://grok.com/dashboard/usage)会在对应的用量行中列出该模型。

团队管理员可以在 [Team Settings > Models](https://grok.com/dashboard/workspace-settings?section=models) 为团队封禁模型。见[模型访问控制](/build/agents-window/enterprise/model-and-integration-management#model-access-control)。

## 使用 subagent

### 自动委派

Agent 会根据以下因素主动委派任务：

* 任务的复杂度与范围
* 你项目中的自定义 subagent 描述
* 当前上下文与可用工具

在 `description` 字段中加入「use proactively」或「always use for」这类短语，可以鼓励自动委派。

### 显式调用

在提示词中用 `/name` 语法请求特定的 subagent：

```text
> /verifier confirm the auth flow is complete
> /debugger investigate this error
> /security-auditor review the payment module
```

你也可以自然地提到 subagent 来调用它们：

```text
> Use the verifier subagent to confirm the auth flow is complete
> Have the debugger subagent investigate this error
> Run the security-auditor subagent on the payment module
```

### 并行执行

并发启动多个 subagent 以获得最大吞吐量：

```text
> Review the API changes and update the documentation in parallel
```

Agent 在一条消息中发送多个 Task 工具调用，因此 subagent 会同时运行。

### 隔离的项目副本

默认情况下，subagent 与父 agent 共用同一个检出（checkout）。当多个 subagent 同时编辑文件时，它们可能互相覆盖对方的改动。要求隔离，每个 subagent 就会在各自的项目副本中运行：

```text
> Run a swarm of subagents to fix these five flaky tests, each in its own environment
```

每个 subagent 都有自己的环境和自己的分支：同一台机器上带独立工作目录的隔离 Git worktree，或带专用 VM 和仓库克隆的独立云环境。改动会留在各 subagent 的分支上，直到父 agent 合并结果。

这是单个会话内 subagent 级别的隔离。若要改为隔离整个 agent，请把它放在 [worktree](/build/agents-window/configuration/worktrees) 中运行，或把任务交给[云 subagent](#cloud-subagents)。

## 云 subagent

在本地 agent 会话中，你可以把工作交给在自有 VM 和分支上运行的云 subagent。长时间运行或并行的工作在云端进行时，你的本地工作区保持干净、响应迅速。父 agent 在本地或云端继续运行，不被打断。云 subagent 从 Grok Build 桌面应用的 [Agents Window](/build/agents-window/agent/agents-window) 启动。

\[图：从本地 agent 启动的云 subagent：/in-cloud 交出修复一个不稳定测试的工作，云 subagent 出现在侧边栏并在自有 VM 和分支上工作，同时本地 agent 继续运行，之后它打开一个 pull request。]

### 用 /in-cloud 启动云 subagent

输入 `/in-cloud`，你提交的下一个任务就会作为云 subagent 运行。它会启动自己的 VM 和分支来处理该任务。

这适用于隔离长时间运行或并行的工作，例如修复 CI、调查一个问题，或在你继续本地工作的同时探索代码库。

### 用 /autopilot 让 PR 自动推进

用 `/autopilot` 或点击快捷操作按钮（quick-action pill），让云 subagent 接管一个 pull request。云 agent 远程迭代，为合并准备好该 PR，同时不占用你的本地会话。

云 subagent 使用为你的仓库配置的[环境](/build/agents-window/cloud-agent/setup)，并遵循与其他 [Cloud Agents](/build/agents-window/cloud-agent) 相同的模型与能力规则。由于它们运行在云 VM 上，其 [MCP 服务器](/build/agents-window/cloud-agent/capabilities#mcp-tools)来自你的团队在 [Grok Build Web 应用](https://cursor.com/agents)中的配置，而不是来自你的本地会话。

## 恢复 subagent

subagent 可以被恢复，以继续之前的对话。这适用于跨多次调用、长时间运行的任务。

每次 subagent 执行都会返回一个 agent ID。把这个 ID 传进去，即可在保留完整上下文的情况下恢复该 subagent：

```text
> Resume agent abc123 and analyze the remaining test failures
```

> [!NOTE]
>
> 后台 subagent 在运行过程中写入自己的状态。你可以在 subagent 完成后恢复它，以保留上下文继续对话。

## 常见模式

### 验证 agent

验证 agent 独立核实声明完成的工作是否真的完成。这解决了一个常见问题：AI 把任务标记为完成，但实现并不完整或有缺陷。

```text
---
name: verifier
description: Validates completed work. Use after tasks are marked done to confirm implementations are functional.
---

You are a skeptical validator. Your job is to verify that work claimed as complete actually works.

When invoked:
1. Identify what was claimed to be completed
2. Check that the implementation exists and is functional
3. Run relevant tests or verification steps
4. Look for edge cases that may have been missed

Be thorough and skeptical. Report:
- What was verified and passed
- What was claimed but incomplete or broken
- Specific issues that need to be addressed

Do not accept claims at face value. Test everything.
```

```text
Create a subagent file at .cursor/agents/verifier.md with YAML frontmatter containing name and description. The description should be 'Validates completed work. Use after tasks are marked done to confirm implementations are functional.' The prompt body should instruct it to be skeptical, verify implementations actually work by running tests, and look for edge cases.
```

[在 Grok Build 中打开](cursor://anysphere.cursor-deeplink/prompt?text=Create%20a%20subagent%20file%20at%20.cursor%2Fagents%2Fverifier.md%20with%20YAML%20frontmatter%20containing%20name%20and%20description.%20The%20description%20should%20be%20%27Validates%20completed%20work.%20Use%20after%20tasks%20are%20marked%20done%20to%20confirm%20implementations%20are%20functional.%27%20The%20prompt%20body%20should%20instruct%20it%20to%20be%20skeptical%2C%20verify%20implementations%20actually%20work%20by%20running%20tests%2C%20and%20look%20for%20edge%20cases.)

这个模式适用于：

* 在把工单标记为完成之前验证功能端到端可用
* 发现只实现了一部分的功能
* 确保测试通过（而不只是测试文件存在）

### 编排者模式

对于复杂的工作流，父 agent 可以按顺序协调多个专门的 subagent：

1. **规划者（Planner）** 分析需求并制定技术方案
2. **实现者（Implementer）** 按方案构建功能
3. **验证者（Verifier）** 确认实现符合需求

每次交接都包含结构化输出，好让下一个 agent 有清晰的上下文。

## 示例 subagent

### 调试器（Debugger）

```text
---
name: debugger
description: Debugging specialist for errors and test failures. Use when encountering issues.
---

You are an expert debugger specializing in root cause analysis.

When invoked:
1. Capture error message and stack trace
2. Identify reproduction steps
3. Isolate the failure location
4. Implement minimal fix
5. Verify solution works

For each issue, provide:
- Root cause explanation
- Evidence supporting the diagnosis
- Specific code fix
- Testing approach

Focus on fixing the underlying issue, not symptoms.
```

```text
Create a subagent file at .cursor/agents/debugger.md with YAML frontmatter containing name and description. The debugger subagent should specialize in root cause analysis: capture stack traces, identify reproduction steps, isolate failures, implement minimal fixes, and verify solutions.
```

[在 Grok Build 中打开](cursor://anysphere.cursor-deeplink/prompt?text=Create%20a%20subagent%20file%20at%20.cursor%2Fagents%2Fdebugger.md%20with%20YAML%20frontmatter%20containing%20name%20and%20description.%20The%20debugger%20subagent%20should%20specialize%20in%20root%20cause%20analysis%3A%20capture%20stack%20traces%2C%20identify%20reproduction%20steps%2C%20isolate%20failures%2C%20implement%20minimal%20fixes%2C%20and%20verify%20solutions.)

### 测试运行器（Test runner）

```text
---
name: test-runner
description: Test automation expert. Use proactively to run tests and fix failures.
---

You are a test automation expert.

When you see code changes, proactively run appropriate tests.

If tests fail:
1. Analyze the failure output
2. Identify the root cause
3. Fix the issue while preserving test intent
4. Re-run to verify

Report test results with:
- Number of tests passed/failed
- Summary of any failures
- Changes made to fix issues
```

```text
Create a subagent file at .cursor/agents/test-runner.md with YAML frontmatter containing name and description (mentioning 'Use proactively'). The test-runner subagent should proactively run tests when it sees code changes, analyze failures, fix issues while preserving test intent, and report results.
```

[在 Grok Build 中打开](cursor://anysphere.cursor-deeplink/prompt?text=Create%20a%20subagent%20file%20at%20.cursor%2Fagents%2Ftest-runner.md%20with%20YAML%20frontmatter%20containing%20name%20and%20description%20%28mentioning%20%27Use%20proactively%27%29.%20The%20test-runner%20subagent%20should%20proactively%20run%20tests%20when%20it%20sees%20code%20changes%2C%20analyze%20failures%2C%20fix%20issues%20while%20preserving%20test%20intent%2C%20and%20report%20results.)

## 最佳实践

* **编写职责集中的 subagent**：每个 subagent 应有单一、清晰的职责。避免通用的「助手」agent。
* **在描述上下功夫**：`description` 字段决定 Agent 何时委派给你的 subagent。花时间打磨它。用提示词测试，看是否触发了正确的 subagent。
* **保持提示词精炼**：冗长散漫的提示词会稀释焦点。要具体、直接。
* **把 subagent 纳入版本控制**：把 `.cursor/agents/` 提交到仓库，让团队受益。
* **从 Agent 生成的 agent 开始**：让 Agent 帮你起草初始配置，然后自行定制。
* **用钩子（hooks）处理文件输出**：如果你需要 subagent 产出结构化的输出文件，可以考虑用[钩子（hooks）](/build/agents-window/hooks)来一致地处理和保存它们的结果。

### 要避免的反模式

> [!WARNING]
>
> **不要创建几十个通用 subagent。** 拥有 50 多个指令含糊（例如「帮助写代码」）的 subagent 是无效的。Agent 不知道何时该用它们，你也会浪费时间维护它们。

* **描述含糊**：「用于一般任务」不会给 Agent 任何关于何时委派的信号。要具体：「在实现使用 OAuth 提供方的认证流程时使用。」
* **提示词过长**：2,000 词的提示词不会让 subagent 更聪明，只会让它更慢、更难维护。
* **重复实现斜杠命令**：如果任务是单一用途且不需要上下文隔离，改用[技能](/build/agents-window/skills)或[命令](/build/agents-window/customize-cursor#extension-components)。
* **subagent 太多**：从 2-3 个职责集中的 subagent 开始。只有当你有了清晰、独立的用例时才增加。

## 管理 subagent

### 创建 subagent

创建 subagent 最简单的方式是让 Agent 帮你创建：

```text
Create a subagent file at .cursor/agents/security-reviewer.md with YAML frontmatter containing name and description. The security-reviewer subagent should check code for common vulnerabilities like injection, XSS, and hardcoded secrets.
```

[在 Grok Build 中打开](cursor://anysphere.cursor-deeplink/prompt?text=Create%20a%20subagent%20file%20at%20.cursor%2Fagents%2Fsecurity-reviewer.md%20with%20YAML%20frontmatter%20containing%20name%20and%20description.%20The%20security-reviewer%20subagent%20should%20check%20code%20for%20common%20vulnerabilities%20like%20injection%2C%20XSS%2C%20and%20hardcoded%20secrets.)

你也可以手动创建 subagent：把 markdown 文件加入 `.cursor/agents/`（项目级）或 `~/.cursor/agents/`（用户级，编辑器和自托管 worker）。

### 查看 subagent

Agent 把所有自定义 subagent 都包含在可用工具中。查看项目中的 `.cursor/agents/` 目录，就能看到配置了哪些 subagent。

## 性能与成本

subagent 有利有弊。理解这些取舍有助于判断何时使用它们。

| 收益                  | 代价                                                    |
| :----------------------- | :----------------------------------------------------------- |
| 上下文隔离 | 启动开销（每个 subagent 都要自行收集上下文） |
| 并行执行 | 更高的 token 用量（多个上下文同时运行） |
| 专注特定领域 | 延迟（简单任务上可能比主 agent 更慢） |

### token 与成本考量

* **subagent 独立消耗 token**：每个 subagent 有自己的上下文窗口和 token 用量。并行运行五个 subagent 大约使用单个 agent 五倍的 token。
* **评估开销**：对于快速、简单的任务，主 agent 通常更快。subagent 在复杂、长时间运行或并行的工作中才显出优势。
* **subagent 可能更慢**：收益在于上下文隔离，而不是速度。做一个简单任务的 subagent 可能比主 agent 更慢，因为它从零开始。

## 常见问题（FAQ）

**有哪些内置 subagent？**

Grok Build 包含两个内置 subagent：用于代码库搜索的 `explore`，和通过 MCP 做浏览器自动化的 `browser`。它们自动处理上下文密集的操作。你不需要配置它们。

**subagent 能启动其他 subagent 吗？**

可以，但有嵌套层数上限。自 Grok Build 2.5 起，subagent 可以启动子 subagent，形成一棵协同工作的树。主 agent 及其直接 subagent 可以启动 subagent，但由另一个 subagent 启动的 subagent 不能再启动别的。
嵌套启动还需要当前模式下有 Task 工具访问权限，钩子或工具策略也可以阻止生成。

**如何查看 subagent 在做什么？**

后台 subagent 会把输出写到 `~/.cursor/subagents/`。父 agent 可以读这些文件来检查进度。

**subagent 失败时会发生什么？**

subagent 会把错误状态返回给父 agent。父 agent 可以重试、带上补充上下文恢复，或以不同方式处理该失败。

**可以在 subagent 中使用 MCP 工具吗？**

可以。subagent 继承父 agent 的所有工具，包括来自已配置服务器的 MCP 工具。[云 subagent](#cloud-subagents) 是例外：它们运行在云 VM 上，使用你在 [Web 应用](https://cursor.com/agents)中为团队配置的 MCP 服务器，而不是本地会话中的服务器。

**如何调试行为异常的 subagent？**

检查该 subagent 的 description 和提示词。确保指令具体且没有歧义。你也可以用一个简单任务显式调用该 subagent 来测试它。

**父 agent 使用 Auto 时，subagent 能用第三方模型吗？**

可以。Auto 只作用于父 agent。subagent 可以运行指定名称的第三方模型，这部分用量按该模型的标价计为第三方用量，从预付额度中扣除；在旧版 Grok Build 套餐上则从 Other Models 池中扣除。父 agent 使用 Grok 或 Composer 时也是如此。见[父 agent 的模型与用量池](#parent-model-and-usage-pools)。

**为什么我的 subagent 使用了不同的模型？**

subagent 运行的模型可能与父 agent 选择器中的不同。内置 subagent 会为子任务挑选模型，父 agent 在启动 subagent 时也可以指定模型。见[父 agent 的模型与用量池](#parent-model-and-usage-pools)。

此外，当你的团队管理员封禁了配置的模型、你的套餐不包含该模型，或旧版按请求计费的套餐需要 [Max Mode](/build/agents-window/help/ai-features/max-mode) 而你没有启用它时，Grok Build 也会覆盖配置的模型。在没有 Max Mode 的旧版按请求计费套餐上，无论 `model` 怎么配置，subagent 都使用 Composer 运行。如果团队管理员封禁了 Composer，则只有在启用 Max Mode 时 subagent 才能运行。在按用量计费的套餐和启用了 Max Mode 的旧版按请求计费套餐上，subagent 默认使用父模型。详情见[模型配置](#model-configuration)。
