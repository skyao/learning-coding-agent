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
translation: 待翻译
collectedAt: 2026-12-16
tags: [Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍在 Antigravity App、CLI、各 IDE 扩展和 Antigravity IDE 中让 agent 自主执行长时间工程任务的 /goal 命令。使用后进入 goal mode：agent 提前结束轮次时，goal stop hook 会拦截停止并提示 agent 重新审阅原始请求、列出交付物清单并对照真实输出核对（如文件内容、测试结果、构建日志），无迭代上限，直到 agent 宣告完成或用户要求停止。goal mode 不会强行中断仍在该任务依赖下的子 agent 或后台任务，也只改变停止行为，不改变工具权限与 artifact 审核策略。同一会话同时只能有一个活跃 goal，新的 /goal 会取消前一个；文档还给出编写可验证完成标准的建议，以及与 /plan、/grill-me、/schedule 配合的方式。

**保留理由**：说明 goal mode 的停止钩子提醒内容、证据核对流程、单会话单 goal 限制及与子 agent、权限策略的关系。
