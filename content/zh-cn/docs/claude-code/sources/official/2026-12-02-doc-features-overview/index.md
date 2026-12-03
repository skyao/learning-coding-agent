---
title: "扩展 Claude Code"
linkTitle: "扩展机制总览"
date: 2026-12-02
originalTitle: "Extend Claude Code"
sourceUrl: "https://code.claude.com/docs/en/features-overview"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [扩展机制, 上下文工程, 多智能体]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：页面讲扩展层：CLAUDE.md、output style、skills、code intelligence、MCP、subagents、dynamic workflows、跨会话消息、hooks、plugins 与 marketplace，以及 artifact。对照表说明各自作用、适用场景和示例，并给出何时添加的触发条件（如 Claude 同一约定出错两次就写进 CLAUDE.md）。多层定义的规则不同：CLAUDE.md 叠加，skills 与 subagents 按名称覆盖，MCP 按 local、project、user 覆盖，hooks 合并。上下文成本表显示：CLAUDE.md 每次请求都加载，skills 启动时只加载描述、调用时才加载全文，MCP 启动时只加载工具名、完整 schema 按需加载，subagent 在隔离上下文中运行，hooks 不占上下文除非返回附加内容。建议 CLAUDE.md 保持在 200 行以内。

**保留理由**：把 Claude Code 各扩展机制放在同一框架下比较加载时机、上下文成本和优先级规则，是扩展机制与上下文工程的概览资料。
