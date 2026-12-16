---
title: "搜索工具与 Explore 子智能体"
linkTitle: "搜索与 Explore"
date: 2026-12-16
originalTitle: "Search"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/tools/search"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [上下文工程, 多智能体]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Agent 在引用具体符号时会自动使用 grep；Grok Build 内置的 Instant Grep 是一个比 `ripgrep` 更快的自定义搜索引擎，自动运行且无需配置，支持完整正则和单词边界匹配。Instant Grep 在本机构建并查询索引，不上传文件路径或代码来建立搜索索引，也不存储代码库的嵌入向量。Agent 可启动 Explore 子智能体，它在独立上下文窗口中用更快的模型并行执行多次搜索，只返回相关发现以减少主对话的上下文占用。Grok Build 支持多根工作区，但依赖单一 git 根的 worktree 等功能在多根工作区中禁用，Cloud Agents 也不支持多根工作区。

**保留理由**：记录了 Instant Grep 的匹配能力与本地索引隐私边界、Explore 子智能体的上下文管理作用，以及多根工作区限制。

---

搜索

## 即时 Grep（Instant grep）

找到代码最快的方式是精确匹配：函数名、变量、错误字符串或正则表达式模式。当你引用特定符号时，智能体会自动使用 grep。

Grok Build 内置 [Instant Grep](https://cursor.com/changelog/2-1#instant-grep-beta)，这是一个在大型代码库上表现优于 `ripgrep` 的自定义搜索引擎。它自动运行，无需配置。

Instant Grep 支持完整正则表达式和单词边界匹配，因此智能体可以构造像 `import.*PaymentService` 或 `PaymentFailedError` 这样的模式来跨文件追踪引用。

## 隐私与安全

Instant Grep 在你的机器上构建和查询索引。Grok Build 不会上传文件路径或代码来构建搜索索引，也不会为搜索存储代码库的嵌入向量（embeddings）。

当智能体打开某个匹配项时，该文件内容仍可能被包含在模型请求中。[数据使用（Data Use）](https://cursor.com/data-use)说明了 Grok Build 如何处理这些数据。

## Explore 子智能体

智能体可以启动 [Explore 子智能体（Explore subagent）](https://docs.grok.com/build/agents-window/subagents)，它使用更快的模型在独立的上下文窗口中运行。它并行执行多次搜索而不会使主对话膨胀，只返回相关的发现。

当智能体判断任务能从广泛搜索中受益时，会自动使用 Explore 子智能体。你也可以直接请求：「使用子智能体找出我们验证用户输入的所有位置。」

这对上下文管理很有用。搜索许多文件会产生大量上下文。子智能体通过总结结果而不是倾倒原始文件内容，让主对话保持专注。

## 常见问题（FAQ）

**Grok Build 支持多根工作区（multi-root workspaces）吗？**

支持。Grok Build 支持[多根工作区](https://code.visualstudio.com/docs/editor/workspaces#_multiroot-workspaces)。每个工作区文件夹的上下文都可供智能体使用。一些依赖单一 git 根目录的功能（如工作树（worktree））在多根工作区中被禁用。云智能体（Cloud Agents）不支持多根工作区。
