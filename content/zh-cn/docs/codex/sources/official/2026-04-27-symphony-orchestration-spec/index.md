---
title: "Codex 编排的开源规范：Symphony"
linkTitle: "Symphony 编排规范"
date: 2026-04-27
originalTitle: "An open-source spec for Codex orchestration: Symphony"
sourceUrl: "https://openai.com/index/open-source-codex-orchestration-symphony/"
author: "Alex Kotliarskyi, Victor Zhu, Zach Brock"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [多智能体, 协作流程, 扩展机制]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面中带行号的代码查看器先还原为普通代码块再抽取。页面内嵌的 1 个 Vimeo 视频只在页面数据中，补为占位行，位置按页面数据中前一段文字推断。待翻译。

**内容摘要**：在 harness engineering 实践之后，团队遇到上下文切换的瓶颈，多数人同时管理三到五个 Codex 会话就开始吃力。为此他们做了 Symphony：把 Linear 这样的项目管理看板变成编码 agent 的控制面，每个未关闭的任务对应一个独立工作区里运行的 agent，崩溃或停滞会被重启，任务可以形成带依赖的 DAG。OpenAI 部分团队在前三周落地的 PR 增加了 500%；文中也谈到失去中途纠偏能力的代价，最终转向给 agent 目标而非严格状态转移。Symphony 本身基本是一份 SPEC.md，原文包含完整的 Draft v1 规范，覆盖领域模型、WORKFLOW.md 契约、轮询与重试、工作区安全、基于 Codex app server 的 agent runner 协议和 Linear 集成。作者表示不会把 Symphony 作为独立产品维护，而是作为参考实现，并称截至 4 月 23 日已获得超过 15K GitHub stars。

**保留理由**：提供多 agent 以任务看板为控制面的官方编排思路和一份完整的可实现规范，是了解 Codex app server 如何被用于外部编排的一手资料。
