---
title: "文档：Claude Code 如何使用提示缓存（Prompt Caching）"
linkTitle: "Prompt Caching 缓存机制"
date: 2026-12-15
originalTitle: "How Claude Code uses prompt caching"
sourceUrl: "https://code.claude.com/docs/en/prompt-caching"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [上下文工程, 开放与价格]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：Claude Code 每次请求会重发 system prompt、项目上下文、历史消息和工具结果，API 按请求开头的精确前缀复用已处理内容，只处理新增部分，缓存重读按 cached token rate 计费。请求按 system prompt（核心指令和工具定义）、project context（CLAUDE.md、auto memory、unscoped rules）和 conversation 分层；切换模型、改变 effort level、开关 fast mode、增删 MCP server 或 plugin、compact、累积大量图片以及升级 Claude Code 可能使缓存失效，而编辑仓库文件、修改 CLAUDE.md、切换权限模式或输出样式、调用 skill 与 command、运行 /recap、/rewind 和派发 subagent 会保留缓存。缓存位于服务端，TTL 有五分钟和 one-hour 两档，计划内 Claude 订阅的主对话默认 one-hour，可用 promptCacheTtl、subagentPromptCacheTtl、CLAUDE_CODE_PROMPT_CACHE_TTL 等控制（需 v2.1.242 或更高）；缓存作用域实际是单机单目录，可用 /usage、statusline、OpenTelemetry 检查命中，Subagent 从自己的前缀建立独立缓存而 fork 继承父缓存，workflow fan-out 默认等待同前缀 agent 最多 5 秒，也可以用 DISABLE_PROMPT_CACHING 系列环境变量关闭缓存。

**保留理由**：解释了 prompt caching 的前缀匹配与请求分层、导致缓存失效或保留的具体操作、TTL 默认值与配置优先级，以及命中率排查和关闭缓存的方法。
