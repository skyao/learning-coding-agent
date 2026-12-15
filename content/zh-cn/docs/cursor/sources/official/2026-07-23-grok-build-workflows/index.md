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
translation: 已翻译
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

Grok Build 现在可以运行 **workflows**（工作流）：用自然语言描述一个大型任务，Grok 会规划它，在后台把它分发到数百个并行智能体（agents），并在全部完成后汇报。整个过程中你的会话保持空闲。

## [何时使用工作流](#when-to-use-a-workflow)

工作流是为单个对话无法容纳的复杂、多面任务而构建的：评审大型 PR 中的每个功能、分诊最近 100 个 issue、审计代码库中某一类 bug。如果工作可以拆成许多独立部分，并应以一份清晰的报告收尾，就请使用工作流。

## [工作原理](#how-it-works)

Grok 把任务规划为一个小脚本：工作的各个阶段、每个阶段中的智能体，以及它们的结果如何汇总。每个智能体都从干净、聚焦的上下文开始，而且计划中可以内置单遍无法做到的检查，比如由独立的怀疑者（skeptic）在每项发现进入最终报告之前进行验证。

每次运行有 128 个智能体的预算，大型任务最高可达 1,024 个。进度会随运行保存，因此暂停和恢复不会重做已完成的工作。运行 `/workflows` 可以按阶段实时查看它，并显示每个智能体的 token 数。

## [保存并复用工作流](#saving-and-reusing-workflows)

Grok 根据你的请求编写工作流，在启动前进行冒烟检查（smoke check），并在运行之间改进它；你永远不需要自己写脚本。当某个工作流好用时，就保留它：`.grok/workflows/` 中的工作流与你的团队共享，`~/.grok/workflows/` 中的则跟随你到各处。每个保存的工作流都会成为自己的斜杠命令，可以接收参数，所以一旦你保留了上面演示中的 PR 评审，下一次评审就只需要 `/pr-review 5137`。

`/deep-research` 是内置的：它把研究问题分发到并行的调查者，对照来源验证每项主张，并返回一份带引用的报告。

## [立即试用](#try-it-today)

一些可以尝试的例子：

- 「用工作流评审这个 PR 中的每个功能」
- 「分诊最近 100 个 Linear issue，并给我一份前 10 项行动清单」
- 「审计每个路由处理器是否缺少认证检查，并验证每项发现」
