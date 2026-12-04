---
title: "OpenAI Codex CLI 是怎么工作的？"
linkTitle: "Codex CLI 工作原理"
date: 2025-04-17
originalTitle: "OpenAI Codex CLI, how does it work?"
sourceUrl: "https://www.philschmid.de/openai-codex-cli"
author: "Philipp Schmid"
publisher: "philschmid.de（个人博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 运行环境, 上下文工程]
products: [codex]
---

{{< source-info >}}

**收录说明**：Philipp Schmid 的个人博客；原文注明概述由 Gemini 2.5 Pro 生成、再与作者协作迭代。分析的是 Codex CLI 最初的 TypeScript 版本（后来改写为 Rust）。直接下载网页，用 extract.py 抽取；删去标题与日期行。原文存为 original.md。待翻译。

**内容摘要**：文章按源码拆解随 o3/o4-mini 发布的 Codex CLI：终端界面用 ink 和 react 构建，核心是 agent-loop.ts 里的 AgentLoop 类，以流式方式调用 Responses API，默认模型为 o4-mini。主要工具是 shell，执行前按 suggest、auto-edit、full-auto 三种审批策略判断；文件编辑由模型输出 apply_patch 格式，由 handleExecCommand 识别后改走 execApplyPatch。沙箱方面，macOS 用 sandbox-exec（Seatbelt），Linux 用 Docker 容器加 iptables/ipset 防火墙，只放行 OpenAI API。上下文由硬编码的系统提示、~/.codex/instructions.md 与项目 codex.md、完整对话历史组成；文末用一次假想的重构会话逐步演示 API 调用过程。

**保留理由**：TypeScript 版 Codex CLI 的源码级走读，给出文件位置与调用链，是早期实现的第三方记录。
