---
title: "我在构建一个有主见的极简编程智能体时学到的东西"
linkTitle: "作者：构建 Pi 的经验"
date: 2025-11-30
originalTitle: "What I learned building an opinionated and minimal coding agent"
sourceUrl: "https://mariozechner.at/posts/2025-11-30-pi-coding-agent/"
author: "Mario Zechner"
publisher: "mariozechner.at（Mario Zechner 个人博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [Agent 循环, 上下文工程, 实测评测]
products: [pi]
dateNote: "date 取文章页显示的日期；正文提到「December 2nd, 2025」的排行榜，作者发布后更新过。"
---

{{< source-info >}}

**收录说明**：Pi 作者 Mario Zechner 的个人博客；作者是 Pi 的维护者，按 tracking.md 归 official。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题、日期行、开头的「Table of contents」目录和页尾的隐私声明；多个一级标题降为二级。原文存为 original.md。待翻译。

**内容摘要**：Mario Zechner 记录构建 Pi 的过程，分 pi-ai、pi-agent-core、pi-tui、pi-coding-agent 四部分。pi-ai 部分讲统一四类 LLM API（OpenAI Completions、Responses、Anthropic Messages、Google Generative AI）的坑、跨提供商上下文交接、可中止与返回部分结果、工具结果拆为给 LLM 与给 UI 两份，以及没有最大步数设置的 agent 循环；他称 pi-ai 已用于 7 个生产项目。pi-tui 部分讲保留模式（retained mode）组件和差分渲染，并使用同步输出转义序列 `CSI ?2026h`/`CSI ?2026l` 防闪烁。pi-coding-agent 部分给出完整系统提示词和四个工具定义，称两者合计不到 1000 tokens，并解释为何默认 YOLO、没有内置 to-do、计划模式、MCP、后台 bash 和子 agent（改用文件、tmux、让 Pi 通过 bash 启动自己）；还举了 Playwright MCP（21 个工具、13.7k tokens）和 Chrome DevTools MCP（26 个工具、18k tokens）占 7% 至 9% 上下文的例子。末尾用 Terminal-Bench 2.0 和 Claude Opus 4.5 跑出 Pi 的成绩，并注明排行榜截至 2025 年 12 月 2 日。

**保留理由**：Pi 设计取舍的原始出处，每个「不做」都附了理由；已收资料其他资料对这些取舍多是转述或评论，这篇是源头，并含系统提示词和工具定义的原文及基准测试方法。
