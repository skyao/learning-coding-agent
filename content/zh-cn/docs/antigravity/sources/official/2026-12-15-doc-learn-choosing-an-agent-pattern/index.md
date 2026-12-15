---
title: "选择 agent 执行模式"
linkTitle: "选择 Agent 模式"
date: 2026-12-15
originalTitle: "Choosing an agent pattern"
sourceUrl: "https://antigravity.google/docs/learn/choosing-an-agent-pattern/"
altUrls: ["https://antigravity.google/docs/learn/choosing-an-agent-pattern.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [多智能体, 模型, 开放与价格]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：官方按任务形态给出五种模式：小范围任务用单线程（单 agent、单模型）；跨多文件的关联改动选 Orchestrator（规划模型加快速执行模型，同处一个对话）；单点难题用 `/boost`；可拆分且需协调的并行任务用 `/swarm`；可重复的分阶段批量检查用 `/run-workflow`（Dynamic Workflows 生成 Python 脚本并行或分阶段运行 agent）。文档给出各模式的速度与配额、套餐和界面可用性对照，并建议先用 `/grill-me` 和 `/plan` 理清需求，再增加额外 agent。省配额做法包括从轻量模型如 Gemini 4 Hydrogen 起步、把 `/swarm` 控制在两到三个 helper、批量检查让 `/run-workflow` 使用较轻模型，以及用 `/compact` 压缩长对话。

**保留理由**：提供五种 agent 模式的适用场景、速度与配额、套餐和界面可用性对照，以及模式选择的速查表与省配额建议。

---

选择 agent 模式

在[AI agent 如何工作](https://antigravity.google/docs/learn/how-agents-work)中学习基础知识后，将 Antigravity 的配置对应到你面前的任务：

*   **小型、有边界的任务：** 留在**单线程（single thread）**（一个普通聊天）中。
*   **跨多个文件的关联改动：** 选择 **Orchestrator**。
*   **一个棘手复杂的问题：** 运行 **`/boost`**。
*   **需要多个 helper 协调的独立部分：** 运行 **`/swarm`**。
*   **需要对许多条目执行的重复检查或分阶段步骤：** 运行 **`/run-workflow`**。

* * *

## 五种模式

### 单线程（一个 agent，一个模型）

![单线程示意图：一个助手和一个模型在一个对话中逐步从提示经读取、规划、编辑和检查走到完成](images/img-01-e2da72.svg)

一个助手在一个聊天中逐步处理你的任务。它是最快的选项，使用最少的 quota（你的套餐的使用额度），也最容易引导或撤销。

在增加额外 agent 之前，尝试调高**推理深度（reasoning depth）**（让助手在行动前花额外时间思考）。选项见[选择模型](https://antigravity.google/docs/models)和 [`/effort`](https://antigravity.google/docs/cli/commands/effort)。

### Orchestrator（两个模型，一个聊天）

![Orchestrator 示意图：在一个对话中把一个规划模型和一个更快的模型配对，交接步骤并在棘手问题上回环](images/img-02-f60603.svg)

**[Orchestrator](https://antigravity.google/docs/models#orchestrator)** 留在一个聊天中，在同一次回复内在更强的规划模型和更快的执行模型（处理例行编辑和检查的较快模型）之间切换。普通问题交给规划模型。

*   **对比单个顶级模型：** 保持强规划能力，同时运行更快、使用更少 quota。
*   **对比单个快速模型：** 当事情变棘手或失败两次时交回规划模型。
*   **对比 `/boost`、`/swarm` 或 `/run-workflow`：** 没有额外的 helper 需要协调或等待。

查看[选择模型](https://antigravity.google/docs/models#orchestrator)了解你套餐可用的模型，或在 **Settings** > **Models** > **Orchestrator Settings** 或 `/model` 中更改它们（[Gemini Enterprise](https://antigravity.google/docs/enterprise#supported-models-in-gemini-enterprise) 上是固定组合）。

![Antigravity App 中的 Orchestrator Settings，显示规划模型和执行模型菜单](images/img-03-fd2560.png)

### Boost（`/boost`，在单个问题上的深度）

![Boost 示意图：专家检查与改进轮次构建修复、质疑它并重新测试，最后进行最终抽查](images/img-04-145d00.svg)

当一个问题深而不广时，例如一个难缠的 bug，使用 **[`/boost`](https://antigravity.google/docs/boost)**。专家 helper 轮流尝试修复、找出漏洞并重新运行检查，直到修复经得起检验。

### Swarm（`/swarm`，跨多个部分的广度）

![Swarm 示意图：一个协调者、一块共享任务板、三个在各自切片上并行工作的 helper，以及一个审查结果的检查者](images/img-05-f7265d.svg)

当工作可以清晰地划分为仍需要拼合的独立部分时，使用 **[`/swarm`](https://antigravity.google/docs/swarm)**。你的聊天充当协调者，分配各自全新开始的 helper（避免[拥挤的聊天记忆](https://antigravity.google/docs/learn/context-and-tokens)），并通过共享任务板使用 `@mentions` 发布更新。

它通常会增加一个 `@verifier` 来检查工作，你可以要求为并行编辑提供单独的文件副本，或为每个 helper 选择另一个模型。

### Dynamic Workflows（`/run-workflow`，可重复的多步脚本）

![Dynamic Workflows 示意图：你的提示生成一个 Python 脚本，无需共享任务板即可并行或分阶段运行 agent，然后把一致的输出收集为一个合并结果](images/img-06-fa8e56.svg)

当你有可重复的多步任务时使用 **[Dynamic Workflows（`/run-workflow`）](https://antigravity.google/docs/dynamic-workflows)**，例如用同一清单检查文件夹中的每个文件、按顺序运行分阶段步骤，或检查并重试修复。

你用通俗英语描述步骤，Antigravity 会编写并运行一个简短的 Python 脚本（使用其内置 Python，因此你无需安装 Python 或编写代码）。脚本并行或一次一个阶段地运行 agent，从每个 agent 收集一致的答案（例如每个文件一行通过/失败说明），并在你的主聊天中汇总结果。与 `/swarm` 不同，工作流 agent 遵循固定轨道并向脚本回报，而不是在共享任务板上相互交流。除非你的权限已允许，Antigravity 会在运行前显示脚本供你批准，你也可以保存脚本以便之后再次运行。

### 快速抉择

*   **Orchestrator 对比 `/boost`：** 一个聊天中稳定的多文件工作选 **Orchestrator**；一个棘手的 bug 需要质疑与重试轮次时选 **`/boost`**。
*   **`/boost` 对比 `/swarm`：** 深度对比广度。所有部分紧密交互时选 **`/boost`**；独立部分可以并排推进时选 **`/swarm`**。
*   **`/run-workflow` 对比 `/swarm`：** 固定脚本对比对等协作。可重复步骤或对许多条目运行相同检查且不需要 agent 相互发消息时选 **`/run-workflow`**；helper 需要共享任务板来协调、就各部分如何拼合达成一致或随进展调整时选 **`/swarm`**。

* * *

## 一览对比

下面的可用性列出桌面 **App**、终端 **CLI**（command-line interface，命令行界面）、**IDE extensions**（用于代码编辑器）、**Remote Agents**（云端聊天）和 **Python SDK**（开发者库）：

| 模式 | 工作方式 | 速度与 quota | 可用性 |
| --- | --- | --- | --- |
| **单线程** | 1 个 helper，1 个模型 | 最轻；随推理深度扩展 | 所有套餐；App、CLI、IDE 扩展 |
| **[Orchestrator](https://antigravity.google/docs/models#orchestrator)** | 规划模型 + 快速执行模型，1 个聊天 | 比单个顶级模型更快 | 符合条件的 Pro、Ultra、Enterprise；App、CLI |
| **[`/boost`](https://antigravity.google/docs/boost)** | 轮流构建、质疑、检查 | 较慢；用量更高 | 付费套餐；App、CLI、IDE 扩展 |
| **[`/swarm`](https://antigravity.google/docs/swarm)** | 并行 helper + 共享任务板 | 整体更快；空闲 helper 不消耗额度 | 所有套餐（预览）；App、CLI、Remote Agents |
| **[Dynamic Workflows（`/run-workflow`）](https://antigravity.google/docs/dynamic-workflows)** | Python 脚本运行并行或分阶段 agent；无共享任务板 | 快速批量运行；可为每步使用较轻模型 | 所有套餐；App、CLI、[Python SDK](https://antigravity.google/docs/sdk/workflows)（`agent.beta.run_workflow`） |

管理员设置在工作账户上管理 `/swarm`；套餐规则见[选择模型](https://antigravity.google/docs/models#orchestrator)，IDE 扩展见[选择界面](https://antigravity.google/docs/learn/choosing-a-surface)。

对于单个专注的旁支任务（如快速研究、浏览，或在[扩展 Antigravity](https://antigravity.google/docs/learn/extending-antigravity)中的自定义角色），[Subagents](https://antigravity.google/docs/subagents) 会在后台处理并直接回报。对于需要事先范围访谈和里程碑评审关卡的多日项目、大型迁移或深度研究，见 [Teamwork（`/teamwork`）](https://antigravity.google/docs/teamwork)_（付费套餐；App、CLI、IDE 扩展）_。

* * *

## 匹配你的任务

| 任务 | 从何开始 | 原因 |
| --- | --- | --- |
| 编辑文档或修复小错别字 | **单线程** | 范围有界；无需交接。 |
| 在关联文件中添加功能 | **Orchestrator** | 规划模型引导；执行模型快速推进。 |
| 追查罕见棘手的 bug | **`/boost`** | 需要由测试支撑的质疑轮次。 |
| 构建一个功能中三个相互交互的部分 | **`/swarm`** | helper 在共享任务板上协调，`@verifier` 检查结果。 |
| 检查启动缓慢的三个原因 | **`/swarm`**（只读） | 调查者在任务板上共享线索，避免重复走入死胡同。 |
| 用同一清单审查文件夹中的每个文件 | **`/run-workflow`** | 脚本并行运行 agent，并为每个文件收集一致的通过/失败说明。 |

* * *

## 在增加更多 agent 前先规划

在增加额外 agent 前，先在一个聊天中解决悬而未决的问题。把 **[`/grill-me`](https://antigravity.google/docs/commands/grill-me)** 和 **[`/plan`](https://antigravity.google/docs/plan)** 作为分开的步骤运行。从 `/grill-me` 开始，让 Antigravity 一次问一个问题：

```prompt
/grill-me Add a monthly spending summary to our budget tracker, and pause before editing so we can review a plan.
```

答案确定后，请求一份可审查的[计划](https://antigravity.google/docs/implementation-plan)：

```prompt
/plan Turn our agreed decisions into a short plan with files to edit and checks to run.
```

对于明确、较长且不应提前停止的工作，加上 **[`/goal`](https://antigravity.google/docs/commands/goal)**（见[权限与无人值守运行](https://antigravity.google/docs/learn/permissions-and-unattended-runs)）。

* * *

## 如何开始

### 运行 Orchestrator

### Antigravity App

打开消息框下方的模型菜单并选择 **Orchestrator**（在 **Settings** > **Models** > **Orchestrator Settings** 中保存默认值）。

在 Antigravity App 的模型菜单中选择 Orchestrator 并选择规划模型。

### Antigravity CLI

在终端（命令行窗口）中运行 `/model` 并选择 **Orchestrator**。快捷键和选项见[选择模型](https://antigravity.google/docs/models#orchestrator)。

在 Antigravity CLI 中打开 /model，选择 Orchestrator，并选择规划模型。

### 运行 Boost（`/boost`）

### Antigravity App

在消息框中输入 `/boost <task>`。

在 Antigravity App 中用 /boost 把一个棘手的 bug 交给专家 helper，并重新检查修复。

### Antigravity CLI

在提示符处输入 `/boost <task>`。批准快捷键见 [`/boost`](https://antigravity.google/docs/boost)。

在 Antigravity CLI 中，后台专家 helper 用 /boost 修复并验证一个棘手的 bug。

### 运行 Swarm（`/swarm`）

### Antigravity App

输入 `/swarm <task>` 并点击 **Open the Swarm UI** 来跟踪 **Board**、**Members** 和 **Graph**。

在 Antigravity App 中跨 Board 和 Graph 标签页跟踪 /swarm 更新（加速播放）。

### Antigravity CLI

输入 `/swarm <task>`，然后运行 `/swarm board` 查看实时任务板。快捷键见 [`/swarm`](https://antigravity.google/docs/swarm)。

在 Antigravity CLI 中启动 /swarm，并用 /swarm board 浏览实时任务板（成员、帖子和选中的消息）。

### 运行动态工作流（`/run-workflow`）

### Antigravity App

在消息框中输入 `/run-workflow <task>`，如有提示则批准生成的脚本，并展开工作流步骤以跟踪每个阶段和 agent 卡片。模型选项和保存可复用脚本见 [Dynamic Workflows](https://antigravity.google/docs/dynamic-workflows)。

```prompt
/run-workflow Review every file in docs/ for broken links or missing summaries, and return a one-line pass/fail note per file.
```

在 Antigravity App 中启动 /run-workflow，批准生成的脚本，并跟踪 Discover 和 Review 阶段（加速播放）。

### Antigravity CLI

在提示符处输入 `/run-workflow <task>`，如有提示则批准生成的脚本，并按 Ctrl + O（或打开 `/tasks`）检查阶段和 agent。快捷键和保存脚本见 [Dynamic Workflows](https://antigravity.google/docs/dynamic-workflows)。

```text
/run-workflow Review every file in docs/ for broken links or missing summaries, and return a one-line pass/fail note per file.
```

在 Antigravity CLI 中启动 /run-workflow，批准脚本，并按 Ctrl+O 展开阶段和 agent（加速播放）。

节省你的 quota

在单线程中用较轻的模型（如 **Gemini 4 Hydrogen**）开始，把 `/swarm` 控制在两到三个 helper，让 `/run-workflow` 在批量检查中使用较轻模型，并用 [`/compact`](https://antigravity.google/docs/commands/compact) 压缩长聊天。在 **Settings**、[`/usage`](https://antigravity.google/docs/cli/commands/usage) 和 [Plans](https://antigravity.google/docs/plans) 中查看用量。

* * *

## 常见陷阱

*   不要让 `/swarm` 编辑同一个文件；使用 **Orchestrator** 或单线程，以免 helper 相互冲突。
*   日常写作或没有测试可运行的快速编辑不要用 `/boost`。
*   在增加额外 helper 前，用 `/grill-me` 或 `/plan` 澄清模糊请求。
*   给 `/boost` 和 `@verifier` 一个具体的检查，例如测试或清单。

* * *

## 后续步骤

[

Learn 下一步

远程工作

当你的文件或设备在别处时工作。

](https://antigravity.google/docs/learn/working-remotely/)[

构建指南

构建一个可玩的 3D 浏览器世界

看 /swarm 并行构建一个实时 3D Web 应用。

](https://antigravity.google/docs/learn/build-3d-browser-world/)[

模型

选择模型

比较模型、推理深度和 Orchestrator 配对。

](https://antigravity.google/docs/models/)
