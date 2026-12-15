---
title: "Schedule 命令（/schedule）"
linkTitle: "Schedule 命令"
date: 2026-12-15
originalTitle: "Schedule command (/schedule)"
sourceUrl: "https://antigravity.google/docs/commands/schedule/"
altUrls: ["https://antigravity.google/docs/commands/schedule.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：`/schedule` 让 agent 用内置 `schedule` 工具在当前对话中设置一次性计时器或循环 cron 任务，等待期间不阻塞对话。它支持两种互斥模式：一次性计时器的参数包括 `DurationSeconds`、`Prompt` 和可提前取消的 `TimerCondition`（`never`、`any` 或指定子 agent/后台任务 ID）；循环 cron 模式支持五字段表达式、`MaxIterations`（默认无限）和可选 `IsDaemon`。触发时以高优先级通知唤醒 agent，任务只属于创建它的当前会话，长期任务应改用自动化或 sidecar。该命令覆盖 Antigravity App、CLI、VS Code/Visual Studio/Eclipse IDE 扩展和 Antigravity IDE，并可在 `/tasks` 面板中管理或终止。

**保留理由**：给出 `/schedule` 与 `/automation` 的分工以及 `schedule` 工具的参数细节（`TimerCondition`、`MaxIterations`、`IsDaemon`），补足会话内计时器和 cron 循环的机制说明。

---

Schedule 命令（/schedule）

适用于：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

设置一次性计时器或循环 cron 计划，用一条指令唤醒智能体，同时在等待期间不阻塞对话。

## 概述

有些任务需要智能体稍后回来：检查 CI 运行是否完成、每隔几分钟轮询一次部署，或在设定时间发送状态摘要。`/schedule` 命令请智能体使用其内置的 `schedule` 工具创建该计时器或计划。

计划在当前对话中作为后台任务运行：

*   **非阻塞**：智能体在创建计划后结束本轮，而不是在 shell 的 `sleep` 中空等，因此你可以继续聊天或让它处理其他步骤。
*   **唤醒提示词**：当计时器触发或 cron 触发时，智能体收到你的指令作为高优先级通知并据此行动。
*   **对话作用域**：计时器和计划属于创建它们的对话。对于比会话更长久的常驻任务，请改用持久化的 [sidecar](https://antigravity.google/docs/sidecars) 或[自动化](https://antigravity.google/docs/commands/automation)。

## 创建计划

输入 `/schedule`，后面跟上智能体应在何时唤醒以及应做什么。智能体会解释自然语言、时长或五字段 cron 表达式，并为你填写工具参数。

### Antigravity App

在输入框中输入该命令：

```prompt
/schedule in 10 minutes, check whether the deploy to staging finished and summarize any errors
```

计划会作为对话中的一个 **Timed** 或 **Scheduled** 步骤出现，其状态在运行时从 **Pending** 更新为 **Fired**，或从 **Active** 更新为 **Completed**。

### Antigravity CLI

在交互式提示词中输入该命令：

```prompt
/schedule every weekday at 9am, run git fetch, list stale local branches, and summarize open PR reviews
```

定时器和循环任务会与后台 shell 命令一起出现在 `/tasks` 面板和状态线的任务计数中。

## 计划类型

`schedule` 工具支持两种互斥模式。智能体会根据你的指令选择模式，但如果需要精确控制，你可以直接指定参数名。

### 一次性计时器

计时器等待固定时长，然后触发一次：

| 参数 | 描述 |
| --- | --- |
| `DurationSeconds` | 触发前等待的秒数。 |
| `Prompt` | 计时器触发时传递给智能体的指令。 |
| `TimerCondition` | 可选的提前取消条件：`never`（默认）、`any`（任何传入消息），或特定子智能体或后台任务的 ID。 |

计时器适用于「N 分钟后回来检查」的工作流。使用 `TimerCondition` 时，当匹配的消息到达（例如某个子智能体完成），计时器会提前取消，而该消息本身会唤醒智能体，因此无需不必要地等待完整时长。

```prompt
/schedule wait up to 5 minutes for the test subagent to report back, then check its results either way
```

### 循环 cron 计划

cron 计划按标准五字段 cron 表达式重复触发：

| 参数 | 描述 |
| --- | --- |
| `CronExpression` | 标准五字段 cron 表达式，例如 `*/5 * * * *` 表示每五分钟。 |
| `Prompt` | 每次触发时传递的指令，后缀附上迭代次数。 |
| `MaxIterations` | 可选的触发次数上限。默认为无限。 |
| `IsDaemon` | 可选。为 `true` 时，计划在智能体当前任务完成后仍继续触发。 |

只为独立的常驻任务设置 `IsDaemon`。非守护进程计划绑定到创建它们的任务。达到 `MaxIterations` 时，智能体会收到计划已完成的通知。

```prompt
/schedule every 2 minutes for the next 30 minutes, poll the CI status for PR #482 and tell me when it goes green
```

## 管理活动计划

你可以从任一界面检查并取消计划：

*   **请智能体处理**：告诉智能体列出或取消它的计划。它会使用任务管理器工具显示活动的计时器和任务，并终止你指定的那个。
*   **CLI 任务面板**：运行 `/tasks` 打开 Task Manager。使用方向键选择计时器或循环任务，按 k 终止它，按 x 移除已完成的条目，按 Enter 查看详情。

## `/schedule` 与自动化的对比

`/schedule` 在你仍在当前对话中工作时运行任务。对于无人值守、在没有对话打开时也应持续运行的循环任务，请使用 [`/automation`](https://antigravity.google/docs/commands/automation) 让智能体设置后台自动化。并排对比请参阅 [`/automation` 与 `/schedule` 的对比](https://antigravity.google/docs/commands/automation#automation-compared-with-schedule)。

## 后续步骤

探索相关文档：

*   [Automation 命令（`/automation`）](https://antigravity.google/docs/commands/automation)：在智能体的帮助下设置持久化后台自动化。
*   [Sidecar](https://antigravity.google/docs/sidecars)：了解如何配置自动化和其他 sidecar。
*   [Goal 命令（`/goal`）](https://antigravity.google/docs/commands/goal)：把计时器与长时间运行的自主目标结合起来。
*   [子智能体](https://antigravity.google/docs/subagents)：了解 `TimerCondition` 可以等待的后台工作。
*   [斜杠命令概览](https://antigravity.google/docs/slash-commands)：浏览所有可用的斜杠命令。
