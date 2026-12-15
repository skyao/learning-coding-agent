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
translation: 待翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 模型]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：`/boost` 按需启动多智能体推理流水线，面向复杂 bug、竞态条件和复杂重构，在 Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）和 Antigravity IDE 上向付费计划提供。流程分三阶段：主协调器判断任务需要实现（`DeepCoder`）或根因排查（`DeepInvestigator`），流水线协调器派发隔离上下文中的首轮与改进轮工作智能体，最后由主协调器独立验证、按需追加委派轮次并交付摘要。子智能体继承工作区的文件与命令权限规则，越权操作会在界面请求确认，并在隔离内存空间中执行以保持主对话整洁。

**保留理由**：给出了 Boost 三阶段流水线的角色与循环细节、DeepCoder/DeepInvestigator 的任务路由，以及子智能体继承权限和隔离上下文的限制条件。

---
