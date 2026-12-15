---
title: "文档：用工具搜索扩展到大量工具"
linkTitle: "工具搜索"
date: 2026-12-15
originalTitle: "Scale to many tools with tool search"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/tool-search"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：工具搜索让智能体按需发现和加载工具定义，而不是事先把所有定义放入上下文窗口，可处理数百到数千个工具。文档指出 50 个工具可能占用 10-20K tokens，一次加载超过 30-50 个工具会降低工具选择准确率；默认每次搜索加载最多 5 个最相关工具，目录上限为 10,000 个工具。工具搜索默认开启，可用 `ENABLE_TOOL_SEARCH` 环境变量控制：`true`、`auto`、`auto:N` 或 `false`；`auto` 在可延迟定义达到模型上下文窗口的 10% 时启用，`auto:5` 则在 5% 时启用。在 Microsoft Foundry 的 Azure 托管部署以及部分旧模型上不受支持或回退为预加载；Claude Code v2.1.221 之前，Google Cloud Agent Platform 上的所有模型默认禁用工具搜索，v2.1.304 之前经 `ANTHROPIC_BASE_URL` 网关时默认禁用。搜索匹配工具名和描述，可通过系统提示的 `claude_code` 预设配合 `append` 添加可用工具类别说明来优化发现。

**保留理由**：给出工具搜索的上下文与准确率数据、ENABLE_TOOL_SEARCH 各取值与平台/版本回退条件，以及工具命名与系统提示优化建议。
