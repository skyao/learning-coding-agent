---
title: "Grok Build 推出 workflows 工作流"
linkTitle: "workflows 工作流"
date: 2026-07-23
originalTitle: "Workflows in Grok Build"
sourceUrl: "https://grok.com/news/workflows"
reprintUrl: "https://web.archive.org/web/20261209214658/https://grok.com/news/workflows"
author: "未署名"
publisher: "Grok（SpaceXSI）"
language: en
fidelity: 转载全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [功能更新, 多智能体, 扩展机制]
products: [cursor]
dateNote: "原站直接下载返回 403，使用 Wayback 快照（2026-12-09 21:46:58 UTC）存档，date 取页面标注的发布日期；快照时间见收录说明。"
---

{{< source-info >}}

**收录说明**：原站直接下载返回 403（Cloudflare 验证页），改用 Internet Archive 的 Wayback 快照（2026-12-09 21:46:58 UTC）取得 HTML，用 extract.py 按 article div.prose 抽取正文；原文存为 original.md，按转载存档。删去页面中脚本渲染的终端界面演示与文末的安装引导。

**内容摘要**：Grok Build 现在可以运行 workflows：用自然语言描述大型任务后，Grok 会规划任务、在后台把任务分发到数百个并行智能体，并在全部完成后汇报，期间会话保持空闲。工作流面向单个对话无法容纳的复杂多面任务，例如审查大型 PR 的每个功能、分诊最近 100 个 issue、审计某类 bug。Grok 会把任务规划为一个小脚本，包含工作阶段、每阶段智能体和结果汇总方式，每个智能体从干净聚焦的上下文开始，并可内置独立怀疑者验证每项发现等检查。每次运行有 128 个智能体的预算，大型任务最高 1,024 个；进度会随运行保存，暂停恢复不会重做已完成工作，`/workflows` 可实时按阶段查看并显示每个智能体的 token 数。保存到 `.grok/workflows/` 的工作流可团队共享，保存到 `~/.grok/workflows/` 的跟随个人；每个保存的工作流会成为可接收参数的斜杠命令，并内置 `/deep-research`，Grok 会从请求生成脚本、启动前做冒烟检查并在运行之间改进它。

**保留理由**：介绍工作流的适用场景、并行规模与预算、脚本机制、保存共享目录和内置命令。

---
