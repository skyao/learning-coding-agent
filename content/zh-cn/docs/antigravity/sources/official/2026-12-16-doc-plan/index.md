---
title: "计划命令（/plan）"
linkTitle: "计划命令（/plan）"
date: 2026-12-16
originalTitle: "Plan (/plan)"
sourceUrl: "https://antigravity.google/docs/plan/"
altUrls: ["https://antigravity.google/docs/plan.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：/plan 命令适用于 Antigravity App、Antigravity CLI、多个 IDE 扩展（VS Code、Visual Studio、Eclipse、JetBrains、Android Studio、Zed、Xcode）和 Antigravity IDE，在直接进入代码执行前先做结构化规划、代码库探索和需求发现。工作流包括无副作用的探索、需求不明确时通过交互式提问和结构化选项澄清、生成 Implementation Plan artifact，以及由用户添加行内评论、调整任务或点击 Proceed 后开始实现，并在每个里程碑用测试验证。可在 /plan 后加具体任务，也可不带参数启动开放式发现会话，App 会检查当前活动文件和近期对话历史后提问，CLI 则在终端界面渲染结构化计划。文档还给出规划与推理命令对比表：/plan 侧重需求发现与可审查计划，/grill-me 用于苏格拉底式设计访谈，/swarm 用于并行看板协调，三者所有套餐可用；/boost 做多智能体深度推理，/teamwork 用于协作 agent 团队，二者需付费套餐。适用场景包括复杂重构、模糊需求、高风险改动和需要先对齐策略的协作。

**保留理由**：给出 /plan 的多阶段工作流、两种调用方式与适用场景，并用表格对比 /plan、/grill-me、/boost、/swarm、/teamwork 的侧重点、适用任务和套餐限制。

---

计划（/plan）

适用于：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse、JetBrains、Android Studio、Zed、Xcode）、Antigravity IDE

`/plan` 命令有助于在直接进入代码执行前进行结构化规划、代码库探索和需求发现。对于非平凡任务，`/plan` 确保复杂变更在被修改文件之前得到充分理解、合理界定范围并有序组织。

---

## 概述

在澄清边界情况之前编写代码可能导致徒劳的工作、不必要的差异或回归。标准提示会立即开始修改文件，而 `/plan` 引入一个有意的规划阶段，探索工作区、识别依赖，并呈报架构决策供你审查。

`/plan` 工作流有助于弥合最初想法与代码执行之间的差距：

1.  **无副作用的探索**：agent 读取文件、检查调用图并分析依赖，而不会过早编写代码。
2.  **交互式发现**：如果需求说明不充分，agent 会提出有针对性的问题以澄清权衡。
3.  **可审查的产物**：agent 起草结构化的 [Implementation Plan 产物](https://antigravity.google/docs/implementation-plan)，包含清晰的任务分解和验证检查点。
4.  **用户引导的执行**：你保留完全控制权，可以留下行内评论、请求调整，或点击 **Proceed** 开始实现。

---

## `/plan` 如何工作

当你调用 `/plan` 时，Antigravity 会运行一个多阶段的规划与发现工作流，旨在产出可执行的实现计划：

*   **分析与发现**：agent 分析你的提示，检查工作区配置，并检查受影响的文件。
*   **澄清与访谈**：如果规范含糊或存在多种可行的技术方法，agent 会通过交互式问题提示和结构化选项发起有针对性的访谈。
*   **结构化计划创建**：需求明确后，agent 生成 `Implementation Plan` 产物。
*   **用户审查与批准**：agent 在审查窗格中展示计划产物。你可以审查建议的步骤、留下行内注释，或调整单个任务。

---

## 何时使用 `/plan`

`/plan` 命令在以下开发场景中特别有价值：

*   **复杂重构**：跨多个文件重构模块、升级库或重构接口时。
*   **需求模糊**：开始一个带有未决问题、未知约束或相互竞争的架构方案的功能时。
*   **高风险变更**：数据库迁移、身份验证改造或安全敏感补丁，这些场景下前期检查清单至关重要。
*   **协作对齐**：你想在任何代码修改发生前审查并塑造 agent 的策略时。

---

## 如何使用 `/plan`

你可以在 `/plan` 后附带具体任务提示，或不带参数调用以开始开放式探索会话。

### Antigravity App

在提示输入框中输入 `/plan` 后跟你的目标：

```prompt
/plan Refactor our authentication middleware to support OIDC token verification with JWKS caching
```

若要针对当前工作区上下文启动交互式发现会话而不提供预定义提示：

```prompt
/plan
```

agent 会检查你当前的活动文件和最近的对话历史，然后提出澄清问题以帮助制定计划。

### Antigravity CLI

直接在交互式提示中输入 `/plan`：

```prompt
/plan Add rate limiting middleware to all public API endpoints using Redis token buckets
```

也可以不带参数运行 `/plan`：

```bash
/plan
```

CLI 进入规划模式，执行代码库分析，并直接在终端界面中渲染结构化计划。

---

## 与计划产物交互

由 `/plan` 生成的计划使用标准 Antigravity 产物格式。你可以通过多种方式与计划交互：

*   **行内评论**：高亮文本或选择特定的计划步骤以添加有针对性的反馈。
*   **范围调整**：请 agent 在继续之前将任务分解为更小的步骤或移除可选工作项。
*   **产物审查策略**：使用你项目的 [产物审查策略](https://antigravity.google/docs/artifact-review) 配置 agent 是否暂停等待计划批准。
*   **继续（Proceed）**：点击 **Proceed** 将 agent 切换到执行模式。agent 会逐步遵循已批准的计划，并通过测试验证每个里程碑。

有关产物导航和评论工作流的详细说明，请参阅 [Implementation plan 指南](https://antigravity.google/docs/implementation-plan)。

---

## 规划与推理模式对比

Antigravity 根据任务范围和复杂度提供互补的规划命令和多 agent 编排器：

| 命令 | 主要关注点 | 最适合 | 套餐层级 |
| --- | --- | --- | --- |
| **`/plan`** | **需求发现和可审查的计划** | 在修改代码前界定复杂任务、重构和多文件变更的范围 | 所有套餐 |
| **[`/grill-me`](https://antigravity.google/docs/commands/grill-me)** | **苏格拉底式设计访谈** | 在起草设计前深入对齐需求和探查边界情况 | 所有套餐 |
| **[`/boost`](https://antigravity.google/docs/boost)** | **多 agent 深度推理** | 困难的并发 bug、竞态条件和算法优化 | 付费套餐 |
| **[`/swarm`](https://antigravity.google/docs/swarm)** | **并行看板协调** | 可清晰拆分到独立文件、包或调查轨道的广泛任务 | 所有套餐 |
| **[`/teamwork`](https://antigravity.google/docs/teamwork)** | **协作式 agent 团队** | 长期战役、仓库迁移和开放式研究 | 付费套餐 |

---

## 后续步骤

探索相关的规划和自动化文档：

*   [构建一个实时弹跳球赔率游戏](https://antigravity.google/docs/learn/build-live-bouncing-ball-odds-game)：按照分步构建指南，在构建前使用 `/plan` 锁定服务器物理、实时赔率流和对手机器人，然后用 `/browser` 验证应用。
*   [Implementation plan 产物](https://antigravity.google/docs/implementation-plan)：了解如何审查、评论和批准计划产物。
*   [产物审查策略](https://antigravity.google/docs/artifact-review)：配置审查行为和自动继续设置。
*   [斜杠命令目录](https://antigravity.google/docs/slash-commands)：探索斜杠命令的完整目录。
*   [Boost 深度推理（`/boost`）](https://antigravity.google/docs/boost)：利用多 agent 推理循环应对艰难的工程挑战。
*   [Swarm（`/swarm`）](https://antigravity.google/docs/swarm)：在共享消息板上协调命名 worker 和验证者以执行并行任务。
*   [Teamwork agent 团队（`/teamwork`）](https://antigravity.google/docs/teamwork)：为仓库级项目运行协作式 agent 团队。
