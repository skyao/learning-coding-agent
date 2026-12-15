---
title: "动态工作流（/run-workflow）"
linkTitle: "动态工作流"
date: 2026-12-14
originalTitle: "Dynamic Workflows (/run-workflow)"
sourceUrl: "https://antigravity.google/docs/dynamic-workflows/"
altUrls: ["https://antigravity.google/docs/dynamic-workflows.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [协作流程, 多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：Dynamic Workflows 让智能体编写并运行一段短 Python 脚本协调多个智能体，适用于拆成许多独立项或分阶段步骤的任务，所有计划均可用。脚本用 `parallel()` 或 `pipeline()` 组织并发或顺序阶段，每个工作流智能体在独立会话中运行，并通过遵循 JSON Schema 的 `finish` 工具返回结构化结果。Antigravity 内置自带的 Python，也可通过 `ANTIGRAVITY_PYTHON` 指定 Python 3.8 或更高版本的解释器。运行前会展示脚本并请求批准（除非权限预设允许），工作流在后台运行，可在 App 或 CLI 中查看阶段、日志和各智能体状态并单独处理审批。

**保留理由**：提供了工作流脚本的完整构建块（phase、agent、parallel、pipeline、trajectory、args）、模型/智能体类型/工作区参数的取值语义，以及脚本审批与后台监控流程。

---
