---
title: "Boost 深度推理（/boost）"
linkTitle: "Boost 深度推理"
date: 2026-12-14
originalTitle: "Boost deep reasoning (/boost)"
sourceUrl: "https://antigravity.google/docs/boost/"
altUrls: ["https://antigravity.google/docs/boost.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 模型]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：`/boost` 按需启动多智能体推理流水线，面向复杂 bug、竞态条件和复杂重构，在 Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）和 Antigravity IDE 上向付费计划提供。流程分三阶段：主协调器判断任务需要实现（`DeepCoder`）或根因排查（`DeepInvestigator`），流水线协调器派发隔离上下文中的首轮与改进轮工作智能体，最后由主协调器独立验证、按需追加委派轮次并交付摘要。子智能体继承工作区的文件与命令权限规则，越权操作会在界面请求确认，并在隔离内存空间中执行以保持主对话整洁。

**保留理由**：给出了 Boost 三阶段流水线的角色与循环细节、DeepCoder/DeepInvestigator 的任务路由，以及子智能体继承权限和隔离上下文的限制条件。

---

Boost 深度推理（/boost）

适用于：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

`/boost` 斜杠命令会激活一个按需启动的多智能体推理流水线，专为具有挑战性的软件工程任务而设计。当标准的单轮编码辅助在复杂 bug、竞态条件或错综复杂的重构面前力不从心时，`/boost` 会拆解问题，将聚焦的工作流委派给专业子智能体，并在多轮迭代中独立验证解决方案。

注意

**计划可用性**：`/boost` 命令在 Google Antigravity App 和 Antigravity CLI 中面向**付费计划**提供。

* * *

## 概述

现代软件开发涉及的问题横跨很宽的复杂度谱系：

1.  **日常工程**：交互式功能开发、代码库导航、重构以及通用编程工作流，在这些场景中速度与通用性至关重要。
2.  **深度推理任务**：高难度的并发 bug、算法优化、微妙的回归问题以及涉及多个文件的架构难题，这些任务受益于多智能体探索与迭代验证。
3.  **长周期任务**：仓库规模的迁移、大型子系统构建以及持续多日的探索性研究。

`/boost` 瞄准的是关键的中间地带：**交互式、高强度的开发者生产力**。它直接在你的日常编码会话中提供多智能体深度推理，无需复杂的配置或冗长的范围界定访谈。

* * *

## Boost 的工作方式

当你调用 `/boost` 时，Antigravity 会启动一个三阶段的多智能体推理流水线，将任务路由与迭代执行、验证分离：

### 阶段 1：目标与策略制定

主协调器（orchestrator）接收你的提示词，评估任务需要实现（`DeepCoder`）还是根因分析（`DeepInvestigator`），并将你的逐字任务与相关对话上下文交给流水线协调器。

### 阶段 2：迭代执行与挑战轮次

流水线协调器在隔离的子智能体上下文中派发专业工作智能体：

*   **初步实现或调查**：首轮工作智能体探索代码库，实现候选更改或追踪根因，并运行项目的测试套件与边界情况检查。
*   **改进轮次**：后续的改进工作智能体独立审查原始需求，尝试攻破或找出前任工作智能体输出中的缺口，修复任何缺陷并重新运行测试。

### 阶段 3：独立验证与交付

在呈现最终结果之前，主协调器会独立验证流水线的结果：

*   协调器对照你提示词中的每一项需求，抽查代码更改与测试记录。
*   如果仍存在任何边界情况、限制或测试失败，协调器会带着更新后的进度上下文启动另一轮委派。
*   一旦所有需求与测试都通过，协调器会交付一份已验证解决方案的简要总结。

* * *

## 何时使用 /boost

对于日常编码和快速提问，直接向默认智能体提问即可。当一项任务能从多个智能体中受益时，比较一下 Antigravity 的智能体协调器与后台子智能体：

|  | [子智能体](https://antigravity.google/docs/subagents) | Boost（`/boost`） | [Swarm（`/swarm`）](https://antigravity.google/docs/swarm) | [Teamwork（`/teamwork`）](https://antigravity.google/docs/teamwork) |
| --- | --- | --- | --- | --- |
| **最适合** | 委派一项聚焦的支线任务，例如代码库调研、浏览器检查或测试运行 | **需要深度推理的高难度 bug、竞态条件、算法和棘手重构** | 可以干净地拆分到独立文件、软件包或调查轨道的广泛任务 | 多里程碑项目、仓库规模的迁移、模拟和深度研究 |
| **智能体如何协作** | 每个子智能体在后台运行，并向启动它的智能体汇报 | **由一个协调器运行迭代流水线，工作智能体实现、挑战、修复并重新验证解决方案** | 协调器将任务拆分给具名工作智能体和一个验证者，它们在一个共享留言板上沟通 | 一个 `Sentinel` 和一个 `Project Orchestrator` 通过带评审关卡（review gates）的里程碑计划运行专门角色 |
| **如何启动** | 自动委派或 `@subagent` 提及 | **`/boost <task>`（立即启动）** | `/swarm <task>`（立即启动） | `/teamwork <goal>`，随后进行一次范围界定访谈 |
| **工作区** | 当前工作区（或在需要时使用隔离的分支或工作副本） | **跨隔离子智能体上下文的当前工作区** | 默认使用当前工作区，或对重叠编辑使用每个工作智能体的工作副本 | 专用项目目录（`~/teamwork_projects/{PROJECT_NAME}`），具有独占的文件所有权 |
| **验证** | 父智能体检查子智能体的回复 | **改进工作智能体尝试攻破先前的尝试并运行真实测试，之后由协调器抽查** | 签字确认前，一个专用的 `@verifier` 工作智能体审查 diff 并运行测试 | 独立的 `Critic`、`Challenger`、`Auditor` 和 `Success Auditor` 关卡验证每个里程碑 |
| **典型时间跨度** | 数秒到数分钟 | **数秒到数小时** | 数分钟到数小时 | 数小时到数天 |
| **计划层级** | 所有计划 | **付费计划** | 所有计划 | 付费计划 |

使用以下准则选择合适的方式：

*   **对聚焦的后台委派使用[子智能体](https://antigravity.google/docs/subagents)**：让你的智能体委派一项自包含的支线任务——例如代码库调研、浏览器验证或测试运行——同时你可以在主线程继续工作。
*   **当问题困难而非宽泛时使用 `/boost`**：对于根因调试、竞态条件、算法优化或紧密耦合的重构，若希望初始尝试经过多轮挑战、修复和验证，请选择 `/boost`。
*   **当任务宽泛且能干净地划分时使用 [`/swarm`](https://antigravity.google/docs/swarm)**：当工作可以拆分为跨独立文件、软件包、测试套件或研究问题的独立部分，并且你希望具名工作智能体和验证者在你可以监控和引导的实时留言板上协作时，请选择 `/swarm`。
*   **对长周期、多里程碑项目使用 [`/teamwork`](https://antigravity.google/docs/teamwork)**：当项目跨越数小时或数天——例如全仓库迁移、系统模拟或形式化证明——并且需要前期的范围界定访谈、专用项目目录和里程碑审计关卡时，请选择 `/teamwork`。

* * *

## 如何使用 /boost

你可以在所有 Antigravity 界面中调用 Boost。

### Antigravity App

在任意对话轮次中输入 `/boost`，后接你的任务提示词：

```prompt
/boost Investigate the race condition in the session cache and implement a thread-safe fix with tests.
```

### Antigravity CLI

直接在终端用户界面（TUI）的提示框中输入 `/boost`：

```prompt
/boost Optimize the matrix transposition algorithm to use SIMD vectorization and benchmark throughput.
```

* * *

## 关键用例

### 并发与竞态条件

使用 `/boost` 调试多线程时序问题、死锁和缓存同步 bug，这些问题需要仔细的追踪分析和隔离验证才能复现：

```prompt
/boost Reproduce and fix the intermittent deadlock in the connection pool during high connection turnover.
```

### 算法问题求解

使用 `/boost` 实现高性能算法、自定义数据结构、图遍历或数学例程，并配备严格的边界测试：

```prompt
/boost Implement a lock-free ring buffer for streaming telemetry events and write stress tests.
```

### 非平凡重构

使用 `/boost` 重构紧密耦合的模块、现代化旧接口，或跨多个文件将同步 API 迁移为异步模式：

```prompt
/boost Refactor the authentication middleware to use asynchronous token validation without breaking existing routes.
```

### 深度根因调查

使用 `/boost` 在陌生或大型代码库中追踪执行路径，以隔离意外故障的确切起因：

```prompt
/boost Trace why HTTP request timeouts spike when batch payload size exceeds 2MB, without modifying code.
```

* * *

## 安全与权限

Boost 遵循所有标准的 Antigravity 安全策略：

*   **作用域权限**：子智能体继承为当前活动工作区或项目配置的文件访问规则和命令权限策略。
*   **交互式批准**：当工作智能体提议执行受保护的终端命令或在受信任作用域之外编辑文件时，授权提示会显示在你的界面中等待确认。
*   **上下文隔离**：子智能体在隔离的内存空间中执行，防止冗长的调试日志和临时 diff 弄乱你的主聊天历史。

* * *

## 后续步骤

浏览相关文档和指南：

*   **[斜杠命令目录](https://antigravity.google/docs/slash-commands)**：查看 Antigravity 各界面中所有可用的斜杠命令。
*   **[Swarm（`/swarm`）](https://antigravity.google/docs/swarm)**：在共享留言板上协调具名工作智能体和验证者以处理并行任务。
*   **[Teamwork 智能体团队（`/teamwork`）](https://antigravity.google/docs/teamwork)**：了解协作式智能体团队如何处理大规模迁移。
*   **[子智能体概览](https://antigravity.google/docs/subagents)**：了解异步子智能体工作智能体如何并行运行。
*   **[Antigravity CLI 参考](https://antigravity.google/docs/cli/reference)**：探索终端的键位绑定和 CLI 的命令参考。
