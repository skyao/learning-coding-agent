---
title: "Grok Build 开源"
linkTitle: "开源"
date: 2026-07-15
originalTitle: "Grok Build is Now Open Source"
sourceUrl: "https://grok.com/news/grok-build-open-source"
reprintUrl: "https://web.archive.org/web/20261209214809/https://grok.com/news/grok-build-open-source"
author: "未署名"
publisher: "Grok（SpaceXSI）"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 扩展机制, 运行环境]
products: [cursor]
dateNote: "原站直接下载返回 403，使用 Wayback 快照（2026-12-09 21:48:09 UTC）存档，date 取页面标注的发布日期；快照时间见收录说明。"
---

{{< source-info >}}

**收录说明**：原站直接下载返回 403（Cloudflare 验证页），改用 Internet Archive 的 Wayback 快照（2026-12-09 21:48:09 UTC）取得 HTML，用 extract.py 按 article div.prose 抽取正文；原文存为 original.md，按转载存档。删去文末的 Get started 引导链接。

**内容摘要**：Grok Build（SpaceXSI 的编程智能体和 TUI）现已开源，源码托管在 GitHub。官方称公开代码是打造稳健可靠 harness 的最直接方式，可查看从上下文组装到工具调用分发的实现。开源也让 skills、plugins、hooks、MCP servers 和 subagents 的加载与调用方式有权威参考。Grok Build 现在可以完全本地优先运行：自行编译、指向本地推理，并通过 `config.toml` 驱动全部功能。公开的代码库包括智能体循环、工具（读取、编辑、搜索代码及运行命令）、终端 UI（渲染、输入处理、计划审查和内联 diff 查看器）以及扩展系统。

**保留理由**：说明开源仓库包含的代码范围、本地推理配置方式和扩展系统的参考价值。

---

我们正在开源 Grok Build，这是 SpaceXSI 的编码智能体和 TUI。源码现已在 [GitHub](https://github.com/xai-org/grok-build) 上提供。

发布代码是打造稳健可靠 harness（运行框架）的最直接方式。你可以阅读源码，准确了解它如何工作，从上下文组装到工具调用分发。

开源也让运行框架更易于探索和扩展：如果你正在使用 skills（技能）、plugins（插件）、hooks（钩子）、MCP servers（MCP 服务器）或 subagents（子代理），源码是每种扩展如何加载和调用的权威参考。

最后，Grok Build 现在可以完全本地优先运行：自行编译，将其指向你自己的本地推理，并通过你的 `config.toml` 驱动全部功能。

## [关于代码库](#about-the-codebase)

发布的源码包括：

- 智能体循环：上下文如何组装、模型响应如何解析，以及工具调用如何分发
- 工具：智能体如何读取、编辑和搜索代码，以及如何运行命令
- 终端 UI：渲染、输入处理、计划审查和内联 diff 查看器
- 扩展系统：技能、插件、钩子、MCP 服务器和子代理

在 [GitHub](https://github.com/xai-org/grok-build) 上探索源码。
