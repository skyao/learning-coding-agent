---
title: "探索上下文窗口"
linkTitle: "上下文窗口"
date: 2026-12-02
originalTitle: "Explore the context window"
sourceUrl: "https://code.claude.com/docs/en/context-window"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [上下文工程, Agent 循环, 多智能体]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：页面用交互时间线演示 Claude Code 会话中上下文如何被填充：启动前加载系统提示词、auto memory、环境信息、MCP 工具名、skill 描述和 CLAUDE.md；工作中每次读文件、路径作用域规则和 PostToolUse hook 输出都会累加；subagent 在独立窗口中读大文件，只回传摘要。示例会话压缩前占用 22,225 个 token，subagent 另用 9,890；/compact 后为 17,095，其中含 1,725 token 的对话摘要。压缩后：根 CLAUDE.md 和 auto memory 从磁盘重新注入，最多重读 5 个文件（超 5,000 token 的只留路径引用），已调用 skill 每个上限 5,000、合计 25,000 token，带 paths 的规则和子目录 CLAUDE.md 按需重载。还列出 /compact 指定焦点、/autocompact、/clear 和委派大读取等应对方式，100 万 token 窗口由部分模型支持。

**保留理由**：给出各类内容的上下文占用数字和压缩后哪些内容保留、重新注入或丢弃的明细，是研究 Claude Code 上下文管理的直接资料。
