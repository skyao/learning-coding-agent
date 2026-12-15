---
title: "动态工作流（/run-workflow）"
linkTitle: "动态工作流"
date: 2026-12-14
originalTitle: "Dynamic Workflows (/run-workflow)"
sourceUrl: "https://antigravity.google/docs/dynamic-workflows/"
altUrls: ["https://antigravity.google/docs/dynamic-workflows.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [协作流程, 多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：Dynamic Workflows 让智能体编写并运行一段短 Python 脚本协调多个智能体，适用于拆成许多独立项或分阶段步骤的任务，所有计划均可用。脚本用 `parallel()` 或 `pipeline()` 组织并发或顺序阶段，每个工作流智能体在独立会话中运行，并通过遵循 JSON Schema 的 `finish` 工具返回结构化结果。Antigravity 内置自带的 Python，也可通过 `ANTIGRAVITY_PYTHON` 指定 Python 3.8 或更高版本的解释器。运行前会展示脚本并请求批准（除非权限预设允许），工作流在后台运行，可在 App 或 CLI 中查看阶段、日志和各智能体状态并单独处理审批。

**保留理由**：提供了工作流脚本的完整构建块（phase、agent、parallel、pipeline、trajectory、args）、模型/智能体类型/工作区参数的取值语义，以及脚本审批与后台监控流程。

---

动态工作流（/run-workflow）

适用平台：Antigravity App、Antigravity CLI

借助**动态工作流（Dynamic Workflows）**，智能体会编写并运行一段简短的 Python 脚本，为你协调许多智能体。当一项任务拆分为许多独立部分（每个更改的文件一次审查、每个包一次审计），或拆分为分阶段的步骤（先编写一个会失败的测试，再修复代码），并且你希望获得可预测的脚本化控制流而不是一段冗长的对话时，请使用 `/run-workflow`。

注意

**计划可用性**：动态工作流在 Google Antigravity App 和 Antigravity CLI 的**所有计划**上均可用。

动态工作流为你提供：

*   **并行和顺序阶段（Parallel and sequential phases）**：脚本使用 `parallel()` 并发运行智能体，或使用 `pipeline()` 逐个运行智能体，并将它们归入具名阶段，你可以实时跟进。
*   **整洁的主对话（A clean main conversation）**：工作流启动的每个智能体都在自己的对话中工作，并返回符合 JSON Schema 的结构化结果。文件读取、搜索和测试日志不会进入主对话的上下文。
*   **单次和多轮智能体（Single-use and multi-turn agents）**：工作流可以启动一次性智能体（例如每个文件一位审查者），也可以让单个智能体跨多轮持续工作，这样发现缺陷的同一位审查者之后可以确认缺陷已修复。
*   **可复用脚本（Reusable scripts）**：让智能体把可用的脚本保存到项目中的文件，之后再次运行。

注意

工作流脚本在单独的 Python 进程中运行。Antigravity 为工作流内置了自己的 Python，因此你无需安装 Python。首次运行工作流时会解包它，这需要一点时间。

若要使用其他 Python（例如安装了你自己软件包的 Python）运行工作流，请将 `ANTIGRAVITY_PYTHON` 环境变量设置为该解释器在 `PATH` 中的名称或其完整路径。该解释器必须是 Python 3.8 或更高版本；如果无法工作，工作流会停止并报错，错误信息中会指出该变量。在 macOS 上，如果从 Dock 打开 Antigravity App，它看不到你 shell 中的环境变量。

如果 Antigravity 自带的 Python 无法启动（例如因为安全软件阻止了它），工作流会回退到 `PATH` 中或常见安装位置中的 Python 3.8 或更高版本，例如 macOS 上的 Homebrew 和 python.org 安装，以及 Windows 上的 `py` 启动器。如果 Antigravity 找不到合适的 Python，工作流会停止，并给出一条消息，列出它尝试过的位置以及如何在你的操作系统上安装 Python。

## 工作原理

当你运行 `/run-workflow <task>`，或用你自己的话请求一个工作流时，会发生以下情况：

1.  智能体读取内置的 `run-workflow` 技能，并为你的任务编写一段 Python 脚本。
    
2.  Antigravity 向你展示该脚本并请求你批准，除非你的[权限预设](https://antigravity.google/docs/permissions#permission-presets)已允许它（例如 **Turbo**）。若要更改计划，请拒绝该请求并告诉智能体需要调整什么。
    
3.  工作流在后台运行，因此你可以继续在同一对话中工作。随着脚本推进，工作流步骤会显示每个阶段、日志行和智能体。
    
4.  当脚本结束时，主智能体接收工作流的日志和输出，并为你总结结果。
    

由工作流启动的智能体是拥有各自对话的完整智能体。它们看不到脚本，也看不到彼此，因此脚本会在提示词中为每个智能体提供所需的一切，并要求返回简短、定义明确的结果。

## 启动并监控工作流

### Antigravity App

Antigravity App 中的动态工作流：输入 /run-work，按 Tab 插入 run-workflow 命令，添加你的任务，批准脚本，跟进 Discover 和 Review 阶段，并打开某个智能体的对话以批准其请求。视频的部分内容经过加速处理。

#### 启动工作流

在任意对话中，输入 `/run-workflow`，后接你的任务。输入时，菜单会提示匹配的命令：输入 `/run-work` 并按 Tab 插入高亮的 **run-workflow** 命令，然后在后面输入你的任务：

```prompt
/run-workflow Find every TypeScript file changed on this branch, review each one in parallel for missing error handling, and give me a one-line verdict per file.
```

你也可以用自己的话提出请求，例如“Run a workflow that audits each package in parallel.”。在工作流开始之前，智能体会在一个 **Allow running this workflow script?** 提示中向你展示生成的脚本。选择 **Yes, allow this time** 运行它，或选择 **No** 并告诉智能体要更改什么：

![Antigravity App 中的 Allow running this workflow script? 提示，显示一段 Python 工作流脚本的开头，其 Discover 阶段启动了一个 List modules in src/bookstore 智能体，选项为 Yes, allow this time；Yes, and always allow in this conversation；Yes, and always allow；以及 No](images/img-01-6b4e9c.png)

#### 跟进阶段和智能体

工作流在你的对话中显示为单个步骤，标题包含工作流的描述、当前阶段以及已有多少智能体完成（例如 `workflow · Review · 3/4 agents`）。与其他工具调用一样，该步骤可能被归入一个折叠的摘要下，例如 **Worked for 19s**；展开该摘要即可找到它。工作流会继续在后台运行：对话中显示 **1 task running**，并且该工作流会列在侧边面板 **Overview** 的 **Background Tasks** 下。

展开该步骤即可看到以下内容：

*   **工作流脚本（Workflow script）**：正在运行的 Python 脚本，默认折叠。
*   **阶段（Phases）**：脚本中每个具名阶段对应一个分区。
*   **日志（Logs）**：脚本在该阶段记录的日志行。
*   **智能体卡片（Agent cards）**：该阶段启动的每个智能体各一张卡片，标题为智能体的角色，并带有表示其状态的图标，例如运行中、等待你的批准或已完成。
*   **输出（Output）**：脚本打印的任何内容，折叠在步骤末尾。

![Antigravity App 中展开的工作流步骤，位于一段以 run-workflow 命令开头的提示下方：Discover 阶段有一条日志记录和一个已完成的 List modules in src/bookstore 智能体，Review 阶段有两个仍在运行的 Review 智能体](images/img-02-e6267f.png)

点击智能体卡片可在侧边面板中打开该智能体的对话，你可以在那里阅读其提示词、查看其工具调用、批准其待处理请求，或给它发送消息。工作流智能体不会出现在你的主对话列表中；你需要从它们的卡片打开它们。

![Antigravity App 中左侧为工作流步骤，右侧为 List modules in src/bookstore 智能体的对话，显示其提示词以及一条待处理的 Allow read access to this path? 请求](images/img-03-120821.png)

当工作流结束时，主智能体会读取其结果并在对话中回复。若要提前停止工作流，请停止该对话。停止父对话也会停止所有正在运行的工作流智能体。

### Antigravity CLI

Antigravity CLI 中的动态工作流：输入 /run-work，按 Tab 补全 /run-workflow，添加你的任务，批准脚本，在智能体运行时按 Ctrl+O 展开阶段树，并读取结果。视频的部分内容经过加速处理。

#### 启动工作流

在提示符处，输入 `/run-workflow`，后接你的任务。为了少打字，可输入 `/run-work` 并按 Tab 补全命令名，然后加一个空格和你的任务：

```prompt
/run-workflow Find the Python modules in src/bookstore, then review each module in parallel for unhandled exceptions (read files only) and give me a one-line verdict per module.
```

除非你的权限预设已允许，否则 CLI 会在 **Requesting permission for:** 下显示生成的 Python 脚本，并询问 **Run this command?**。选择 **Yes, run command** 启动工作流，或选择 **No, cancel** 停止它。

#### 跟进阶段和智能体

工作流继续在后台运行，因此它工作时提示符是空闲的。提示符上方的状态行显示工作流的描述、当前阶段和智能体数量，状态栏显示 **1 task(s) · /tasks**。

在对话记录中，工作流步骤显示当前阶段以及已有多少智能体完成。按 Ctrl+O 可将该步骤展开为一棵树，包含可折叠的 `▸ Workflow script`、`▸ Logs` 和 `▸ Output` 行（带有各自的行数或条目数），以及每个阶段的智能体及其状态，例如 **Running**、**Idle**、**Needs approval**、**Canceled** 或已完成：

![Antigravity CLI 中展开的 RunWorkflow 步骤：Workflow script 和带 Logs 的 Discover 阶段，以及一个包含三个已完成智能体和一个标记为 Running 的智能体的 Review 阶段，上方状态行显示 Review · 3/4 agents running](images/img-04-b48307.png)

当工作流结束时，步骤标题从 **Running** 变为 **Ran**，智能体会回复结果。

#### 检查工作流及其智能体

要打开工作流的完整树，请执行以下操作：

1.  运行 `/tasks`（或按 Ctrl+T），高亮该工作流任务，然后按 Enter 打开 **Task Details**。
    
2.  按 ↑/↓（或 j/k）在 `Workflow script`、各个阶段的 `Logs` 和智能体行以及任何最终的 `Output` 之间移动：
    
    *   在 `Workflow script`、`Logs` 或 `Output` 上按 Enter，可原地展开或折叠其内容。
    *   在某个智能体行上按 Enter，可打开该智能体的对话。
3.  按 Esc 返回。
    

当某个工作流智能体正在等待你的批准时，按 Alt+J 跳转到它，或按 Ctrl+K 在不离开主对话的情况下批准待处理请求。

## 示例提示词

当任务拆分为许多独立条目、分阶段步骤或审查并修复循环时，`/run-workflow` 效果最好。描述你想要的结果；智能体会编写脚本。

### 并行审查更改的文件

一个阶段发现条目，第二个阶段同时处理所有条目：

```prompt
/run-workflow List the Python files changed since main, then review each file in parallel for unhandled exceptions using the flash model, and log a one-line verdict per file.
```

### 审查、并行修复并验证

多轮审查者跨阶段保留其笔记，同时并行修复者处理其发现的问题：

```prompt
/run-workflow Have a persistent Reviewer agent list the bugs in src/billing, fan out one Fixer agent per bug in parallel, and then ask the same Reviewer to confirm that every bug it found is fixed.
```

### 在隔离工作区中编辑

当多个并行智能体同时编辑代码并运行测试时，为每个智能体提供各自隔离的工作区：

```prompt
/run-workflow For each package under packages/, start one agent in an isolated branch workspace to replace the deprecated request() helper with fetchJson(), run npm test in that package, and log a diff summary and the test result.
```

### 测试后修复，一次一项

当多个条目会触及共享文件或测试套件时，按顺序处理它们：

```prompt
/run-workflow Process BUG-1.md and BUG-2.md one at a time: for each bug, have one agent write a failing pytest test and a second agent fix the code until the new test passes.
```

## 阅读并引导工作流脚本

使用动态工作流不需要会写 Python。由于 Antigravity 会在运行前向你展示脚本，了解构建块有助于你审查工作流将要做什么，并在提示词中要求特定选项。

### 示例脚本

以下脚本就是智能体为上面的并行审查提示词编写的那类脚本：

```python
phase("Discover")
files = await agent(
    "List the Python files changed since main. Paths only.",
    schema={"type": "array", "items": {"type": "string"}},
)

phase("Review")
# parallel() runs one agent per file at the same time.
# role titles each agent's card.
reviews = await parallel(
    files,
    lambda f: agent(
        f"Review {f} for unhandled exceptions. Reply with a one-line verdict.",
        schema={"type": "string"},
        role=f"Review {f}",
        model="flash",
    ),
)
for r in reviews:
    log(r)
```

### 脚本构建块

每个工作流脚本都可以使用以下函数和值：

| 构建块 | 作用 |
| --- | --- |
| `phase(name)` | 开始一个具名阶段。之后的日志、工具调用和智能体卡片都归入该阶段下。 |
| `log(*args)` | 向工作流步骤中的当前阶段以及主智能体收到的结果添加一行。 |
| `agent(prompt, schema, role, type_name, workspace, model)` | 定义一个智能体。`await agent(prompt, schema)` 运行它一次并返回其结果。`a = agent(...)` 后接 `await a(prompt, schema)` 运行跨多次调用持续对话的一轮。 |
| `parallel(items, fn)` | 同时对每个条目运行 `fn(item)`，并按条目顺序返回结果。如果某个条目失败，其他条目会被取消。 |
| `pipeline(items, fn)` | 每次处理一个条目地运行 `fn(item)`，并按条目顺序返回结果。 |
| `await trajectory(...)` | 返回当前对话（工作流开始之前）的先前步骤，可按步骤类型、工具名、索引范围或最后 N 个步骤进行筛选。 |
| `args` | 智能体传给脚本的可选参数字典（没有参数时为空）。 |
| `CONVERSATION_ID`, `STEP_INDEX`, `WORKSPACES` | 对话 ID、工作流步骤的索引，以及你的工作区文件夹（主工作区在前）。脚本在你的主工作区文件夹中运行。 |

智能体的 `schema` 是其结果的 JSON Schema。智能体通过 `finish` 工具返回结果，该工具会根据 schema 检查结果，然后脚本接收解析后的值。对于自由格式的回答，使用 `{"type": "string"}`。

当你提示 `/run-workflow` 时，可以要求智能体自定义其智能体的运行方式：

*   **模型（Model，`model`）**：默认情况下，工作流智能体使用你对话的模型（`inherit`）。若要对许多文件进行快速、大批量的检查，可要求较轻的层级，例如 `flash_lite` 或 `flash`；或要求 `pro` 进行更深入的推理。如果某个层级对你不可用，智能体会失败并列出有效选项。
*   **智能体类型（Agent type，`type_name`）**：`self`（默认）使用当前智能体的配置和工具。你也可以使用用于只读代码库研究的内置 `research` 智能体，或你的某个[自定义子智能体](https://antigravity.google/docs/subagents#custom-subagents)的名称。
*   **工作区（Workspace，`workspace`）**：`inherit`（默认）使用你当前的工作区。`branch` 为每个智能体提供其各自隔离的 Git worktree，这在智能体并行编辑代码时很有用。`share` 为每个智能体提供一个新工作副本，共享底层仓库存储。

## 重新运行工作流脚本

如果你经常运行同一种工作流，可以保留该脚本，而不必每次让智能体重新生成。让智能体把脚本保存为工作区中的 `.py` 文件，然后使用类似 `/run-workflow Run scripts/review-changes.py` 的提示词再次运行它。除非你选择了始终允许，否则 Antigravity 每次运行脚本时都会要求你批准。

## 权限

动态工作流遵循你的[权限设置](https://antigravity.google/docs/permissions)：

*   **批准脚本**：除非你的权限预设已允许，否则 Antigravity 会在每个工作流脚本运行前要求你批准。你可以允许一次、在本次对话的剩余时间内允许，或始终允许。一次批准只覆盖该确切脚本；命令前缀规则无法覆盖 Python 脚本。
*   **智能体在自己的对话中请求**：工作流启动的每个智能体都遵循你的权限预设，并在自己的对话中请求批准。智能体会等待你回答。

## 在动态工作流、子智能体和智能体团队之间选择

Antigravity 提供多种将工作拆分给多个智能体的方式：

| 用途 | 适用时机 |
| --- | --- |
| **[Orchestrator](https://antigravity.google/docs/models#orchestrator)** | 在单个对话中，由顶级规划模型（例如 `Gemini 4 Neon`、`Gemini 4 Carbon` 或 `Claude Opus 5.5`）进行规划和审查，同时将常规工具执行交给更快的执行模型（例如 `Gemini 4 Hydrogen`）。 |
| **[子智能体（Subagents）](https://antigravity.google/docs/subagents)** | 委托一项任务（例如一个研究问题或一次构建），同时你可以继续工作。 |
| **动态工作流（`/run-workflow`）** | 可预测的脚本化控制流：对一列文件或包执行相同的检查、按顺序进行分阶段步骤，或审查者与修复者循环，其中智能体将结构化结果返回给脚本而不是相互对话。 |
| **[`/swarm`](https://antigravity.google/docs/swarm)** | 同伴在共享留言板上协作，拆分一项功能、进行缺陷清剿或调查，并直接（`@name`）协调。 |
| **[`/boost`](https://antigravity.google/docs/boost)** | 对困难的缺陷、竞态条件或算法进行深入推理，并进行独立验证。 |
| **[`/teamwork`](https://antigravity.google/docs/teamwork)** | 面向大型、多里程碑项目的协作智能体团队，从范围界定访谈开始。 |

如果你的智能体需要在工作时彼此协调（例如就接口达成一致，或在共享留言板上互相审查各自的差异），请使用 [`/swarm`](https://antigravity.google/docs/swarm) 而不是工作流。

## 相关文档

*   [自定义子智能体](https://antigravity.google/docs/subagents)：了解智能体如何在后台运行，并定义你自己的智能体类型以用作 `type_name`。
*   [智能体集群（`/swarm`）](https://antigravity.google/docs/swarm)：协调在共享留言板上协作的智能体团队。
*   [模型与 Orchestrator](https://antigravity.google/docs/models#orchestrator)：比较可用模型，并了解 Orchestrator 如何将前沿规划者与 Gemini 4 Hydrogen 配对。
*   [斜杠命令](https://antigravity.google/docs/slash-commands)：浏览 Antigravity 中的每个斜杠命令。
*   [技能（Skills）](https://antigravity.google/docs/skills)：打包可复用的指令。若要转换旧版 Markdown 工作流，请参阅[工作流到技能的迁移指南](https://antigravity.google/docs/migration/workflows-to-skills)。
*   [自定义发现](https://antigravity.google/docs/customization-discovery)：了解 Antigravity 在哪里查找工作区和个人自定义项。
*   [权限](https://antigravity.google/docs/permissions)：配置预设以及允许、询问和拒绝规则。
