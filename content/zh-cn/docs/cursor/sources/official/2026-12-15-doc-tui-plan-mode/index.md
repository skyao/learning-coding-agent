---
title: "Terminal UI 的 Plan 模式"
linkTitle: "TUI Plan 模式"
date: 2026-12-15
originalTitle: "Terminal UI plan mode"
sourceUrl: "https://docs.grok.com/build/features/plan-mode"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Plan 模式下 agent 先探索代码库并起草计划，待你批准后再修改文件。可用 `/plan` 或 `Shift+Tab` 进入，结束时 TUI 打开计划预览，支持 `a` 批准开始构建、`s` 请求修改、`c` 对选中行评论、`q` 退出、`Tab` 在预览与输入框间切换，`/view-plan` 可重新打开已保存预览。审批前只允许编辑 Markdown 文件，其他编辑在 auto 或 always-approve 下也会被拒绝；子 agent 的编辑同样被拒绝。Plan 模式只限制编辑工具而不限制 shell，bash 仍可通过重定向写入。

**保留理由**：给出 Plan 模式在 TUI 中的进入方式、审批快捷键、编辑门禁范围与状态标记等具体交互细节。

---

Terminal UI 的 Plan 模式

本页介绍终端 UI（Terminal UI）。关于 Agents Window，见 [Agents Window 中的 Plan 模式](https://docs.grok.com/build/agents-window/agent/plan-mode)。

在 Plan 模式下，agent 在编辑任何内容之前先探索代码库并起草计划供你批准。

## 何时使用

| | |
| --- | --- |
| **用于（Use for）** | 不明确的架构、不清楚的需求或高影响的重构 |
| **不用于（Skip for）** | 只有单一路径的明确更改、显而易见的 bug 修复、重命名、格式化、纯研究（改用[探索](https://docs.grok.com/build/features/subagents)） |

## 进入 Plan 模式

* **`/plan`**：进入 Plan 模式（在下一条提示词时生效）。`/plan <description>` 进入并开始一个回合。
* **`Shift+Tab`**：循环切换模式。从 Agent 开始，按一次进入 Plan（然后依次是 Ask、可用时的 Auto、Always-approve）。

当任务看起来不明确时，agent 可以自行进入 Plan 模式。这不是权限提示。空闲时用 `Shift+Tab` 退出，或在审批界面用 `q` 退出。

## 审查并批准

规划结束时，TUI 打开计划预览。Auto 和 always-approve 不会跳过此审查。使用 **`/view-plan`**（别名 `/show-plan`、`/plan-view`）重新打开已保存的预览。

| 快捷键 | 操作 |
| -------- | ------ |
| `a` | 批准并开始构建（或带待处理评论批准） |
| `s` | 请求修改（输入备注，然后按 Enter） |
| `c` | 对选中的行或范围评论 |
| `q` | 退出计划并关闭 Plan 模式 |
| `Tab` | 在计划预览和提示词输入框之间切换焦点 |

空计划仍会打开此界面。Plan 模式会保持开启，直到你批准或退出。

## 注意事项

* 在你批准之前，只允许编辑 Markdown 文件。其他编辑会被拒绝，包括在 auto 或 always-approve 下。读取、bash 和 MCP 仍遵循[权限模式](https://docs.grok.com/build/features/permissions)。Plan 模式只门控编辑工具，而不门控 shell——bash 仍可通过重定向写入。
* [Subagents（子 agent）](https://docs.grok.com/build/features/subagents)的编辑会以相同方式被拒绝。它们继承权限模式（包括 auto 和 always-approve）。
* 规划时状态显示 `plan`，在审查界面显示 `plan approval`。在 auto-review 和 always-approve 关闭时，`Shift+Tab` 总能进入 Plan 模式。在已打开的会话中执行 `/plan` 后，或当 agent 自行进入 Plan 模式时，`auto-review` 或 `always-approve` 标志会保留在 `plan` 和 `plan approval` 旁。
