---
title: "Teamwork 智能体团队（/teamwork）"
linkTitle: "Teamwork 团队"
date: 2026-12-14
originalTitle: "Teamwork agent teams (/teamwork)"
sourceUrl: "https://antigravity.google/docs/teamwork/"
altUrls: ["https://antigravity.google/docs/teamwork.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：`/teamwork` 命令在 Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）和 Antigravity IDE 上运行协作式多智能体团队，面向大型软件项目、复杂模拟和深度研究任务，付费计划可用。团队分为协同与执行角色（Sentinel、Project Orchestrator、Explorers、Workers）以及对抗式验证门（Critic、Challenger、Auditor、Success Auditor）。流程分两阶段：先由主智能体进行范围访谈并生成可审阅的 prompt artifact，批准后由 Sentinel 交给 Project Orchestrator 自主执行，默认工作目录为 `~/teamwork_projects/{PROJECT_NAME}`。它提供 `development`、`demo`、`benchmark` 三种完整性模式，并通过独占文件所有权和每智能体临时目录隔离并行工作。

**保留理由**：给出了 Teamwork 的角色分工、两阶段流程（范围访谈与自主执行）、三种完整性模式的具体验证规则，以及与 subagents、/boost、/swarm 在适用场景和计划层级上的对比。

---
