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
translation: 待翻译
collectedAt: 2026-12-16
tags: [上下文工程, 多智能体]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Agent 在引用具体符号时会自动使用 grep；Grok Build 内置的 Instant Grep 是一个比 `ripgrep` 更快的自定义搜索引擎，自动运行且无需配置，支持完整正则和单词边界匹配。Instant Grep 在本机构建并查询索引，不上传文件路径或代码来建立搜索索引，也不存储代码库的嵌入向量。Agent 可启动 Explore 子智能体，它在独立上下文窗口中用更快的模型并行执行多次搜索，只返回相关发现以减少主对话的上下文占用。Grok Build 支持多根工作区，但依赖单一 git 根的 worktree 等功能在多根工作区中禁用，Cloud Agents 也不支持多根工作区。

**保留理由**：记录了 Instant Grep 的匹配能力与本地索引隐私边界、Explore 子智能体的上下文管理作用，以及多根工作区限制。
