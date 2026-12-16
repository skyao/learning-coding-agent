---
title: "/goal 命令"
linkTitle: "/goal 命令"
date: 2026-12-16
originalTitle: "Goal command (/goal)"
sourceUrl: "https://antigravity.google/docs/commands/goal/"
altUrls: ["https://antigravity.google/docs/commands/goal.md"]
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

**内容摘要**：介绍在 Antigravity App、CLI、各 IDE 扩展和 Antigravity IDE 中让 agent 自主执行长时间工程任务的 /goal 命令。使用后进入 goal mode：agent 提前结束轮次时，goal stop hook 会拦截停止并提示 agent 重新审阅原始请求、列出交付物清单并对照真实输出核对（如文件内容、测试结果、构建日志），无迭代上限，直到 agent 宣告完成或用户要求停止。goal mode 不会强行中断仍在该任务依赖下的子 agent 或后台任务，也只改变停止行为，不改变工具权限与 artifact 审核策略。同一会话同时只能有一个活跃 goal，新的 /goal 会取消前一个；文档还给出编写可验证完成标准的建议，以及与 /plan、/grill-me、/schedule 配合的方式。

**保留理由**：说明 goal mode 的停止钩子提醒内容、证据核对流程、单会话单 goal 限制及与子 agent、权限策略的关系。

---

目标命令（/goal）

适用平台：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

自主执行复杂、长时间的工程目标。agent 会持续工作、验证和修复，直到它确信目标已完全达成，而不是在每个中间步骤后就把控制权交还给你。

## 概述

默认情况下，每当 agent 认为它已经回答你的请求时，它就会结束本轮。对于长时间任务，例如通宵迁移或修复所有失败测试的批量清扫，这意味着 agent 可能提前停止、报告部分进度，并等你来说「继续」。

对于当前请求，`/goal` 命令会让 agent 进入**目标模式（goal mode）**：

*   **不会过早停止**：每当 agent 在目标完成前试图结束本轮时，Antigravity 会阻止停止，并提示 agent 审查自己的工作并继续。
*   **基于证据的完成**：在得出结论之前，会指示 agent 将你原始请求中的每项交付物对应到具体证据，例如文件内容、测试结果和构建日志。
*   **运行到完成或被取消**：没有迭代上限。只有当 agent 宣告完成或你要求 agent 停止时，目标才会结束。
*   **等待辅助任务**：当目标模式依赖的子 agent 或后台任务仍在运行时，goal mode 不会强迫 agent 继续，因此委派的工作会正常完成。

目标模式只改变 agent 的停止行为。它不会改变你的[工具权限](https://antigravity.google/docs/permissions)或[产物审核策略](https://antigravity.google/docs/artifact-review)，因此你通常会被要求确认的任何批准仍然适用。

## 开始一个目标

输入 `/goal`，后接你希望 agent 追求的目标。编写目标时要包含明确、可验证的完成标准，让 agent 知道在得出结论前需要检查哪些证据。

### Antigravity App

在输入框中输入命令：

```prompt
/goal Migrate the auth package from session cookies to OAuth2 and make sure all unit and integration tests pass
```

目标运行期间，输入框上方会出现 **Active Goal** 指示器。对话中较早的目标会列在侧边面板中，并显示其 **Active**、**Completed** 或 **Cancelled** 状态。

### Antigravity CLI

在交互式提示符中输入命令：

```prompt
/goal Migrate the auth package from session cookies to OAuth2 and make sure all unit and integration tests pass
```

agent 会在终端的各个轮次中持续工作。使用 `/tasks` 监控它在此过程中启动的任何后台 shell 命令、定时器或子 agent。

注意

一个对话中同一时间只能有一个活动目标。开始新的 `/goal` 会取消前一个目标。

## 目标模式如何工作

当你开始一个目标时，Antigravity 会在每一轮中跟踪它，直到它结束：

1.  **记录你的目标。** `/goal` 之后的文本会成为目标，并告知 agent 该任务预期需要长时间运行，无需进一步输入。
2.  **拦截停止。** 每当 agent 尝试结束，**目标停止钩子（goal stop hook）**会检查目标是否仍处于活动状态。如果是，agent 会收到一条提醒，其中包含到目前为止花费的时间、继续次数和原始请求。
3.  **agent 审查自己的工作。** 提醒会指示 agent 重新阅读请求，建立交付物清单，并对照真实输出确认每一项，而不是假定付出努力就等于完成。
4.  **目标结束。** 当每项交付物都得到验证时，agent 发出完成信号；或者，如果你明确要求它停止，则取消目标。

## 取消目标

要停止正在运行的目标，请在后续消息中告诉 agent 停止或取消，例如：

```text
Stop the current goal. I'll take it from here.
```

agent 会将目标标记为 **Cancelled**，并正常结束本轮。开始新的 `/goal` 也会取消活动目标。

## 编写有效的目标

目标模式的效果完全取决于你给它的完成标准。以下模式有助于 agent 知道何时真正完成：

*   **指明证据**：「`packages/api` 中的所有测试都通过」、「`npm run build` 以零错误退出」，或「基准测试中的 p95 延迟低于 50 ms」。
*   **限定工作范围**：列出范围内的包、服务或文件，以免 agent 过早停止或无限扩大范围。
*   **大型变更先做计划**：在 `/goal` 之前运行 [`/plan`](https://antigravity.google/docs/plan)或 [`/grill-me`](https://antigravity.google/docs/commands/grill-me)以对齐方法，然后将批准的计划交给目标模式执行。
*   **配合定时器**：对于长目标期间的定期检查，使用 [`/schedule`](https://antigravity.google/docs/commands/schedule)让 agent 按间隔报告进度。

## 后续步骤

探索相关文档：

*   [计划命令（`/plan`）](https://antigravity.google/docs/plan)：在运行长目标之前起草可审查的实施计划。
*   [定时命令（`/schedule`）](https://antigravity.google/docs/commands/schedule)：在长时间运行的工作期间设置定时器和定期检查。
*   [子 agent](https://antigravity.google/docs/subagents)：了解 agent 如何委派目标模式会等待的工作。
*   [斜杠命令概览](https://antigravity.google/docs/slash-commands)：浏览所有可用的斜杠命令。
