---
title: "Grill me 命令（/grill-me）"
linkTitle: "访谈命令 /grill-me"
date: 2026-12-16
originalTitle: "Grill me command (/grill-me)"
sourceUrl: "https://antigravity.google/docs/commands/grill-me/"
altUrls: ["https://antigravity.google/docs/commands/grill-me.md"]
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

**内容摘要**：介绍 /grill-me 命令，让 agent 在开始任务前通过一次一个问题的访谈与用户对齐需求，并为每个问题推荐答案。Agent 会先探索代码库，不询问代码本身能回答的问题，每个答案会影响下一个问题，直到没有开放问题后按用户答案继续任务。在 Antigravity App 中问题以消息框上方的卡片呈现，可选择答案、在 Other (write your answer) 中自行输入后点击 Submit、点击 Skip 跳过或关闭卡片取消；在 2.26.0 之前的版本中问题会替换消息框，Cancel 是卡片底部按钮。在 Antigravity CLI 中问题以编号列表显示，可用方向键或数字选择、Write-in… 输入自定义答案、按 Esc 跳过。可与 /plan 叠加为 /plan /grill-me <task>，先访谈再生成实现计划，并在任何代码改动前等待用户审阅批准；适用于规格不明的功能、设计权衡、有风险的改造以及检验自己的设计。

**保留理由**：说明了 /grill-me 的访谈流程规则、各客户端交互方式及与 /plan 组合使用时的行为，其他资料未覆盖这些细节。

---

Grill me 命令（/grill-me）

适用于：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

让 agent 在开始工作前就一项任务访谈你。使用 `/grill-me` 时，agent 一次提出一个问题，并为每个问题推荐一个答案。它会探索你的代码库，而不是询问任何代码本身能回答的问题，并持续进行，直到你们双方对任务有相同的理解。

## 概述

像「add rate limiting」这样简短的请求会留下许多未决定的点：哪些限制适用于哪些用户、请求计数存储在哪里，以及当客户端被限流时 API 返回什么。如果没有更多细节，agent 会用自己的假设填补这些空白，而这些假设可能与你心中的想法不符。

`/grill-me` 命令要求 agent 在开始工作前与你敲定这些决定。访谈只改变 agent 收集需求的方式。你的[工具权限](https://antigravity.google/docs/permissions)仍然适用，因此在 agent 探索时运行命令，你可能会被要求批准这些命令。

## 开始访谈

输入 `/grill-me`，后跟你想要讨论的任务。描述你想要的结果；访谈会填补细节。

### Antigravity App

在消息框中输入该命令：

```prompt
/grill-me Add per-user rate limiting to the bookmarks API
```

每个问题显示在消息框上方的卡片中，agent 推荐的答案列在第一位：

![Antigravity App 中的一个 /grill-me 问题，显示在消息框上方的卡片中，询问要执行 API 指南中的哪些计划限制，推荐答案在第一位，有一个 Other 字段以及 Skip 和 Submit 按钮，右上角有关闭按钮](images/img-01-710270.png)

选择一个答案，或在 **Other (write your answer)** 中输入你自己的答案，然后点击 **Submit**。点击 **Skip** 跳过问题，或点击卡片右上角的关闭按钮（**X**）取消问卷并停止 agent。

问题打开时，消息框仍然可用，因此你可以输入后续消息并按 Enter 将其排队。

注意

在 2.26.0 之前的版本中，每个问题会替换消息框，**Cancel** 是卡片底部的按钮。

### Antigravity CLI

在交互式提示符中输入该命令：

```prompt
/grill-me Add per-user rate limiting to the bookmarks API
```

每个问题会在终端中打开一个带编号的答案列表，agent 推荐的答案在第一位：

![Antigravity CLI 中的一个 /grill-me 问题，询问应如何在不同用户计划之间组织速率限制，推荐答案在第一位，最后是 Write-in 选项](images/img-02-e395ec.png)

要回答一个问题：

*   按 ↑/↓ 高亮一个答案并按 Enter 选择，或按答案的编号。
*   选择 **Write-in…** 输入你自己的答案，然后按 Enter 提交。
*   按 Esc 跳过问题。

如果你运行 `/grill-me` 时不带任务，agent 通常会探索工作区，并首先询问你想处理什么。

## 访谈如何进行

1.  **agent 探索代码库。**当代码能回答一个问题时，agent 会读取代码而不是询问你，因此它的问题建立在已有内容之上。
2.  **它一次只问一个问题。**每个问题提供几个答案，agent 的推荐列在第一位并标记为 **(Recommended)**，外加一个用于填写你自己答案的字段。
3.  **每个答案会影响下一个问题。**agent 沿着设计的每个分支向下推进，逐一解决决策之间的依赖关系。
4.  **当你们达成一致时，访谈结束。**当没有未解决的问题时，agent 会使用你的答案继续任务。要在任何代码更改之前审阅书面计划，请[将其与 `/plan` 组合](#combine-with-plan)。

## 与 `/plan` 组合

要将你的答案转为可审阅的计划，请在同一提示词中叠加 [`/plan`](https://antigravity.google/docs/plan) 和 `/grill-me`：

```prompt
/plan /grill-me Add per-user rate limiting to the bookmarks API
```

agent 一次一个问题地访谈你，然后根据你的回答编写一份[实现计划](https://antigravity.google/docs/implementation-plan)。之后，无论你的[工件审阅策略](https://antigravity.google/docs/artifact-review)是什么，agent 都会等待你审阅并批准计划后再更改任何代码。在 Antigravity App 中，点击 **Proceed** 批准它。

## 何时使用 `/grill-me`

当一项任务存在代码本身无法决定的开放决策时，`/grill-me` 最有用：

*   **规格不明的功能**：将简短请求转化为具体的端点、数据模型和验证规则。
*   **设计权衡**：在缓存策略、存储后端、并发模型或身份验证流程之间做选择。
*   **有风险的改造**：在共享代码更改之前，就兼容性、迁移和测试预期达成一致。
*   **检验你自己的设计**：在你确定方案之前，让 agent 探查你的假设中是否存在缺口和边界情况。

如果你希望在有任何代码更改之前审阅并批准一份书面计划，请改用 [`/plan`](https://antigravity.google/docs/plan)，或将两者组合。

## 后续步骤

浏览相关的规划和流程文档：

*   [Plan 命令（`/plan`）](https://antigravity.google/docs/plan)：在 agent 修改代码之前获取可审阅的实现计划。
*   [实现计划工件](https://antigravity.google/docs/implementation-plan)：了解如何审阅、评论和批准计划工件。
*   [Goal 命令（`/goal`）](https://antigravity.google/docs/commands/goal)：在设计达成一致后自主运行一项长任务。
*   [斜杠命令概览](https://antigravity.google/docs/slash-commands)：浏览所有可用的斜杠命令。
