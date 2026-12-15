---
title: "实现计划（Implementation plan）"
linkTitle: "实现计划"
date: 2026-12-14
originalTitle: "Implementation plan"
sourceUrl: "https://antigravity.google/docs/implementation-plan/"
altUrls: ["https://antigravity.google/docs/implementation-plan.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 协作流程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：实现计划是智能体用于规划代码库改动的产物，包含所需修订的技术细节并供用户审阅。用户可随时通过 /plan 斜杠命令显式触发结构化规划并生成实现计划产物。无论产物审阅策略如何，智能体都会在执行改动前请求用户审阅实现计划，点击计划卡片上的 Proceed 即可继续执行。用户还可以在计划上添加评论以反馈范围调整、技术栈替换或差异修正等意见，评论会附加到下一条消息并以如 2 Comments 的标签显示在输入框上方。用户点击 Proceed 或提交审阅后，智能体会继续工作，要么迭代计划并再次请求审阅，要么开始实现。

**保留理由**：补充了实现计划的触发方式（/plan）、与 artifact review policy 无关的强制审阅时机、Proceed 按钮流程以及评论标签汇入下一条消息的具体交互细节。

---

实现计划

适用于：Antigravity App、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

智能体使用实现计划（implementation plan）产物来规划代码库中为完成任务所需的更改架构。这些计划包含需要哪些修订的技术细节，并供你审阅。

注意

**规划模式**：你可以随时使用 [`/plan`](https://antigravity.google/docs/plan) 斜杠命令显式触发结构化规划并生成实现计划产物。

以下示例展示了智能体生成的一份计划：

![Antigravity App 左侧显示 /plan 请求和智能体回复，末尾是带 Proceed 按钮的 Implementation Plan 卡片，右侧侧边面板打开添加 GET /v1/bookmarks/ 端点的实现计划，显示其目标描述、拟议更改和 diff](images/img-01-af8de2.png)

无论你的[产物审阅策略](https://antigravity.google/docs/artifact-review)是什么，智能体都会在做出完成任务所需的更改之前请求你审阅实现计划。点击对话中计划卡片上的 **Proceed**，即可立即按智能体的计划继续。

![Antigravity App 中智能体的回复，询问计划是否看起来不错，随后是带蓝色 Proceed 按钮及其键盘快捷键的 Implementation Plan 卡片](images/img-02-270e2f.png)

通常，智能体创建的计划会与你的期望略有不同。Antigravity 支持对这些产物发表评论，让你可以出于任何原因向智能体提供反馈，例如缩减更改范围、使用不同的技术栈或修正任何差异。

![Antigravity App 侧边面板中打开了一份实现计划，其中两段文字被高亮。第二处高亮下方有一个评论框，写着「使用与 DELETE 相同的 404 响应体，以便客户端只处理一种结构」，带有 Cancel 和 Add Comment 按钮；消息框显示一个 1 Comment 标签](images/img-03-b93170.png)

你的评论会附加到你的下一条消息，并以标签形式显示在消息框上方，例如 **2 Comments**。将鼠标悬停在标签上可查看所有评论。你仍然可以点击 **Proceed**，按智能体的计划和你的评论继续，或者发送消息提供反馈，而不是直接继续。

![指针悬停在 Antigravity App 消息框上方的 2 Comments 标签上，预览列出了实现计划上的两条评论及其各自引用的行](images/img-04-be936b.png)

一旦你继续或提交审阅，智能体会继续工作，要么迭代实现计划并再次请求审阅，要么开始实现。

![在 Antigravity App 中点击 Proceed 后的对话，显示 Proceeded with 2 Comments、智能体对其添加的端点和测试的总结、一张 Walkthrough 卡片，以及带 Review 按钮的 3 files changed +38 -0 行](images/img-05-3832ea.png)
