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
translation: 待翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 协作流程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：实现计划是智能体用于规划代码库改动的产物，包含所需修订的技术细节并供用户审阅。用户可随时通过 /plan 斜杠命令显式触发结构化规划并生成实现计划产物。无论产物审阅策略如何，智能体都会在执行改动前请求用户审阅实现计划，点击计划卡片上的 Proceed 即可继续执行。用户还可以在计划上添加评论以反馈范围调整、技术栈替换或差异修正等意见，评论会附加到下一条消息并以如 2 Comments 的标签显示在输入框上方。用户点击 Proceed 或提交审阅后，智能体会继续工作，要么迭代计划并再次请求审阅，要么开始实现。

**保留理由**：补充了实现计划的触发方式（/plan）、与 artifact review policy 无关的强制审阅时机、Proceed 按钮流程以及评论标签汇入下一条消息的具体交互细节。

---
