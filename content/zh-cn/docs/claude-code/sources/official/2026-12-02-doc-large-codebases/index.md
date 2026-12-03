---
title: "在 monorepo 或大型代码库中配置 Claude Code"
linkTitle: "大型代码库配置"
date: 2026-12-02
originalTitle: "Set up Claude Code in a monorepo or large codebase"
sourceUrl: "https://code.claude.com/docs/en/large-codebases"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [上下文工程, 扩展机制, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：代码库变大后，面向小项目的默认值会让无关的指令和文件读取占满上下文窗口。指南给出把 Claude 限定在任务相关部分的做法：从仓库根或子目录启动决定加载哪些 CLAUDE.md；按目录分层的 CLAUDE.md（祖先目录启动时加载，子目录按需加载）；用 claudeMdExcludes 排除无关文件；用 permissions.deny 的 Read 规则阻止读取生成和第三方代码；安装 LSP 类 code intelligence 插件以减少文件读取；用 worktree.sparsePaths 做稀疏检出并配合 symlinkDirectories；用 additionalDirectories 或 --add-dir 跨包访问；按目录放置 skills。规模继续增大时建议把约定迁到 skills、插件和 MCP，并用 SessionStart hook 推荐插件；跨包改动建议在同一会话内用 plan mode 先写计划文件。

**保留理由**：给出大型代码库下限制上下文的具体机制（分层 CLAUDE.md、排除、deny 规则、稀疏 worktree、per-directory skills、LSP），属于上下文工程的实操资料。
