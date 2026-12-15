---
title: "Teamwork 智能体团队（/teamwork）"
linkTitle: "Teamwork 团队"
date: 2026-12-14
originalTitle: "Teamwork agent teams (/teamwork)"
sourceUrl: "https://antigravity.google/docs/teamwork/"
altUrls: ["https://antigravity.google/docs/teamwork.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：`/teamwork` 命令在 Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）和 Antigravity IDE 上运行协作式多智能体团队，面向大型软件项目、复杂模拟和深度研究任务，付费计划可用。团队分为协同与执行角色（Sentinel、Project Orchestrator、Explorers、Workers）以及对抗式验证门（Critic、Challenger、Auditor、Success Auditor）。流程分两阶段：先由主智能体进行范围访谈并生成可审阅的 prompt artifact，批准后由 Sentinel 交给 Project Orchestrator 自主执行，默认工作目录为 `~/teamwork_projects/{PROJECT_NAME}`。它提供 `development`、`demo`、`benchmark` 三种完整性模式，并通过独占文件所有权和每智能体临时目录隔离并行工作。

**保留理由**：给出了 Teamwork 的角色分工、两阶段流程（范围访谈与自主执行）、三种完整性模式的具体验证规则，以及与 subagents、/boost、/swarm 在适用场景和计划层级上的对比。

---

Teamwork 智能体团队（/teamwork）

适用于：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

`/teamwork` 命令会运行一个协作式多智能体团队，专为大型软件项目、复杂模拟和深度研究任务而设计。当工作跨越数天、涉及重构数十个文件，或处理开放式数学和系统挑战时，Teamwork 会协调专业化的智能体，交付经过充分测试的可用结果。

注意

**计划可用性**：`/teamwork` 命令在 Google Antigravity App 和 Antigravity CLI 上对**付费计划**可用。

* * *

## 概览

软件工程和科学研究经常遇到对于单个智能体会话来说过大或过于复杂、无法可靠处理的问题：

1.  **大规模重构和迁移**：升级框架、现代化旧版 API，或在耦合的子系统间更改数十个文件。
2.  **系统研究和模拟**：构建复杂系统——例如周期精确的 CPU 模拟器、分布式共识引擎或内核子系统——需要对照硬件参照物进行持续测试。
3.  **数学证明和研究**：探索理论证明、推导数学边界，并运行自动化的反例搜索。
4.  **没有上下文膨胀的长期运行项目**：将大任务分解为模块化里程碑，智能体通过干净的产物交接进行协调，而不是使单个对话上下文过载。

Teamwork 通过将专业化的智能体配对、在每个里程碑运行独立验证检查，并在隔离的项目目录中工作来解决这个问题。

* * *

## 多智能体架构和角色

Teamwork 将多智能体协作组织为清晰的协调、实现和验证层级：

![Teamwork 多智能体架构](images/img-01-faaa6c.svg)

### 核心协调与执行角色

以下角色负责任务协调、研究和实现：

*   **Sentinel**：在你批准提示后接手的协调者。Sentinel 记录你的请求、路由任务、发布周期性进度更新，并在收尾前启动[成功审计员（Success Auditor）](#adversarial-verification-gates)。
*   **项目编排器（Project Orchestrator）**：为运行项目而启动的专职管理者。它将已批准的简报分解为结构化里程碑，协调并行工作轨道，委派每一个工作单元，并在里程碑之间交接给全新的继任者以防止上下文退化。
*   **探索者（Explorers）**：只读研究智能体，探索仓库、从入口点追踪调用链，并评估候选解决方案，而不修改任何源文件。
*   **工作者（Workers）**：配备终端和文件工具的实现智能体，在聚焦且互不重叠的轨道中构建组件、重构代码并编写单元测试。

### 对抗式验证门

为了尽早发现错误并确保代码确实能工作，候选更改必须通过独立验证检查，然后才能批准一个里程碑：

*   **批评者（Critic）**：执行独立代码审查，评估正确性、逻辑完整性、健壮性、接口一致性和对项目代码风格的遵循。
*   **挑战者（Challenger）**：通过构建对抗性测试套件、边界情况、故障路径探针和极端输入来主动对代码进行压力测试，以考验运行时和内存。
*   **审计员（Auditor）**：根据选定的完整性模式验证工作，并对照真实命令输出检查测试证据，确保测试真正通过，而不是被模拟或跳过。
*   **成功审计员（Success Auditor）**：由 [Sentinel](#core-orchestration-and-execution-roles) 启动的最终审查者。它运行完整的端到端验证流程，并且必须在 [Sentinel](#core-orchestration-and-execution-roles) 向你展示已完成的项目之前确认一切正常。

* * *

## 执行路径

Teamwork 会根据任务和你的提示自动调整团队组成、验证深度和智能体角色：

| 执行路径 | 最适合 | 触发 / 选择信号 |
| --- | --- | --- |
| **通用（分布式编码）** | 多文件软件工程、大规模重构、系统模拟和研究。 | _默认_（自动选择）。 |
| **迭代编码（较轻量的软件工程任务）** | 一个自包含的更改——错误修复、小型功能或限定范围的重构。此路径无法分解任务。 | 显式提示信号（例如，_「保持小规模」_、_「保持聚焦」_）。 |
| **文档审查** | 对论文、RFC 和设计文档进行多角度批评与综合。 | 审查请求（例如，_「审查这篇论文」_、_「批评这份设计文档」_）。 |
| **数学 / 证明** | 数学问题求解、形式化边界和定理证明。 | 数学提示（例如，_「证明定理 X」_、_「验证数学边界」_）。 |
| **数学 / 证明（大型团队）** | 面向困难猜想和组合搜索的高规模锦标赛网络。 | 显式规模信号（例如，_「使用非常大的智能体团队」_）。 |

* * *

## 两阶段工作流

为了在编写代码之前确保对齐并避免持续的来回打断，Teamwork 将每个项目拆分为两个清晰的阶段。

### 阶段 1：提示构建（范围访谈）

在阶段 1 中，Antigravity 的主智能体会对你进行结构化访谈。访谈遵循一个简单的原则——**说明要做什么，而不是怎么做**：

1.  **范围和目标**：阐明你想构建什么、它的目的（演示、生产、评估、探索）以及受众。
2.  **需求**：草拟若干需求块，只涵盖你真正关心的内容。
3.  **独立验证**：为每项需求商定一个客观检查——测试套件、参考基准或指标脚本，或根据明确评分标准进行判断的独立智能体。
4.  **验收标准**：定义清晰、可测试的标准，用于判定项目是否完成。
5.  **项目工作目录**：建立一个专用工作区文件夹，默认为 `~/teamwork_projects/{PROJECT_NAME}`。

在阶段 1 结束时，Antigravity 的主智能体会创建一个可审阅的**提示产物**。你可以审阅提示、调整细节，并通过一次确认批准执行。

### 阶段 2：自主执行（结构化交接）

一旦批准，[Sentinel](#core-orchestration-and-execution-roles) 会将项目交接给[项目编排器](#core-orchestration-and-execution-roles)，后者自主协调团队，无需逐步提示。

智能体使用工作区中的结构化产物来协调和共享进度：

*   **请求产物**：记录你的初始提示、目标、约束和可测试的验收标准。
*   **项目计划产物**：跟踪里程碑路线图、活跃工作流和依赖流。
*   **进度产物**：记录实时里程碑状态和已完成的轨道。

* * *

## 完整性模式

Teamwork 使用三种内部完整性模式，使验证深度与项目要求保持一致。在阶段 1 访谈中，你的智能体会询问哪些捷径应当被禁止，并将你的回答映射到一种模式，该模式记录在提示产物中：

| 模式 | 用途 | 验证行为 |
| --- | --- | --- |
| `development` | 快速迭代 | 宽松。只标记伪造输出和门面式实现；代码复用、库和预制框架均被允许。（默认。） |
| `demo` | 可复现的演示 | 中等。增加：不得从开源复制核心逻辑、不得将核心工作委派给外部工具，也不得阅读测试源码来逆向推导预期行为。 |
| `benchmark` | 全面评估 | 最严格。完全独立、从零开始的实现；仅使用语言标准库。 |

例如，如果你排除全部四种捷径，运行将使用 `benchmark` 模式，[审计员](#adversarial-verification-gates) 会执行严格的验证规则：不允许模拟测试通过，并对照真实系统执行来验证真值评估。

* * *

## 安全、工作区和隔离

Teamwork 包含内置保障措施，确保并行智能体工作保持安全、可预测且易于审计：

*   **专用项目工作目录**：所有操作都在专用工作区文件夹（默认为 `~/teamwork_projects/{PROJECT_NAME}`）内运行，保持你的主仓库干净并避免意外副作用。
*   **独占文件所有权**：为防止合并冲突和竞态条件，[项目编排器](#core-orchestration-and-execution-roles) 将特定文件分配给各个[工作者](#core-orchestration-and-execution-roles)。多个工作者绝不会同时编辑同一个文件。
*   **每个智能体的临时目录**：每个子智能体都有自己的工作目录，并将其辅助脚本、笔记和日志写在那里，而不是写在项目根目录中。
*   **结构化状态和产物交接**：每次状态变更、命令运行、审查评论和验证日志都连同对话日志一起记录在项目计划和进度产物中。你可以在 UI 的子智能体面板或 CLI 状态栏中监控各智能体轨道的实时进度。
*   **带护栏的自主执行**：一旦你批准初始提示，团队就会自主推进里程碑，由[审计员](#adversarial-verification-gates)和[成功审计员](#adversarial-verification-gates)在最终交接前验证结果。

* * *

## 何时使用 /teamwork

对于日常编码和快速问题，直接向默认智能体提问。当任务受益于多个智能体时，比较 Antigravity 的智能体编排器和后台子智能体：

|  | [子智能体（Subagents）](https://antigravity.google/docs/subagents) | [Boost（`/boost`）](https://antigravity.google/docs/boost) | [Swarm（`/swarm`）](https://antigravity.google/docs/swarm) | Teamwork（`/teamwork`） |
| --- | --- | --- | --- | --- |
| **最适合** | 委派聚焦的附带任务，例如代码库研究、浏览器检查或测试运行 | 需要深度推理的困难错误、竞态条件、算法和棘手重构 | 能清晰拆分到独立文件、包或调查轨道的广泛任务 | **多里程碑项目、仓库级迁移、模拟和深度研究** |
| **智能体如何协调** | 每个子智能体在后台运行，并向启动它的智能体报告 | 编排器运行迭代流水线，工作者在其中实现、挑战、修复并重新验证解决方案 | 协调者将任务分配给具名工作者和验证者，它们在一个共享留言板上交流 | **由 `Sentinel` 和 `Project Orchestrator` 通过带有审查门的里程碑计划运行专业化角色** |
| **如何启动** | 自动委派或 `@subagent` 提及 | `/boost <task>`（立即启动） | `/swarm <task>`（立即启动） | **`/teamwork <goal>`，随后进行范围访谈** |
| **工作区** | 当前工作区（或按请求使用隔离的分支或工作副本） | 跨隔离的子智能体上下文的当前工作区 | 默认使用当前工作区，或对重叠编辑使用每个工作者的工作副本 | **带独占文件所有权的专用项目目录（`~/teamwork_projects/{PROJECT_NAME}`）** |
| **验证** | 父智能体检查子智能体的回复 | 改进工作者尝试打破先前的尝试，并在编排器抽查前运行真实测试 | 专门的 `@verifier` 工作者在签核前审查差异并运行测试 | **独立的 `Critic`、`Challenger`、`Auditor` 和 `Success Auditor` 门槛验证每个里程碑** |
| **典型时间跨度** | 数秒到数分钟 | 数秒到数小时 | 数分钟到数小时 | **数小时到数天** |
| **计划层级** | 所有计划 | 付费计划 | 所有计划 | **付费计划** |

使用以下指南选择正确的方法：

*   **对长期、多里程碑项目使用 `/teamwork`**：当项目跨越数小时或数天——例如仓库范围的迁移、系统模拟或形式化证明——并且需要预先范围访谈、专用项目目录和里程碑审计门时，选择 `/teamwork`。
*   **当任务广泛且划分清晰时使用 [`/swarm`](https://antigravity.google/docs/swarm)**：当工作拆分为跨独立文件、包、测试套件或研究问题的独立部分，并且你希望具名工作者和验证者立即在你能够监控和引导的实时留言板上协调时，选择 `/swarm`。
*   **当问题困难而非广泛时使用 [`/boost`](https://antigravity.google/docs/boost)**：对于根因调试、竞态条件、算法优化或紧密耦合的重构，如果初次尝试应被挑战、修复并跨多轮验证，选择 `/boost`。
*   **对聚焦的后台委派使用[子智能体](https://antigravity.google/docs/subagents)**：让你的智能体委派一个自包含的附带任务——例如代码库研究、浏览器验证或测试运行——同时你继续在主线程中工作。

* * *

## 如何使用 /teamwork

选择你的产品表面以启动 Teamwork 会话：

### Antigravity App

开始新对话并使用你的目标调用 `/teamwork`：

```prompt
/teamwork Migrate our REST API service from Express to Fastify, including full test coverage, TypeScript typing, and benchmark validation.
```

你的智能体会启动阶段 1 范围访谈并生成提示产物。一旦你批准该提示，多智能体团队就开始自主执行。

### Antigravity CLI

在终端界面中，在提示符处运行 `/teamwork`：

```prompt
/teamwork Design and implement a cycle-accurate memory controller with lockstep simulation tests.
```

你可以监控活跃的子智能体，使用 Alt + J 直接跳转到等待批准的子智能体，或实时检查项目计划和进度产物中的里程碑进度。

* * *

## 下一步

探索相关文档和指南：

*   [AI 智能体如何工作](https://antigravity.google/docs/learn/how-agents-work)：理解智能体循环、工具调用，以及何时选择 Teamwork、Swarm 或子智能体。
*   [Swarm（`/swarm`）](https://antigravity.google/docs/swarm)：在共享留言板上协调具名工作者和验证者以实现并行任务。
*   [Boost 深度推理（`/boost`）](https://antigravity.google/docs/boost)：探索用于困难调试和算法挑战的按需深度推理。
*   [子智能体架构](https://antigravity.google/docs/subagents)：了解后台子智能体如何执行并行工作流。
*   [斜杠命令概览](https://antigravity.google/docs/slash-commands)：探索 Antigravity 中斜杠命令的完整目录。
*   [实现计划（`/plan`）](https://antigravity.google/docs/implementation-plan)：掌握可审阅的规划产物和结构化工作流。
*   [规则](https://antigravity.google/docs/rules)：持久化项目范围的模式和约定。
*   [Antigravity 概览](https://antigravity.google/docs/overview)：探索 Antigravity 中的核心功能和工作流。
