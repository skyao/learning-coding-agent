---
title: "Claude 如何记住你的项目"
linkTitle: "记忆与 CLAUDE.md"
date: 2026-12-02
originalTitle: "How Claude remembers your project"
sourceUrl: "https://code.claude.com/docs/en/memory"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：每个会话从全新的上下文窗口开始，跨会话的知识由两种机制携带：用户编写的 CLAUDE.md，以及 Claude 自己记录的 auto memory。CLAUDE.md 可放在托管策略、用户、项目、本地四种位置，启动目录及其上层目录的文件在启动时按从根到当前目录的顺序拼接载入，子目录的文件在 Claude 读取该目录文件时按需载入；文档建议每个文件不超过 200 行，支持 `@path` 导入和带 `paths` 前置元数据的 `.claude/rules/` 规则。仓库只有 `AGENTS.md` 而没有 CLAUDE.md 时，Claude Code 会读取 AGENTS.md（需 v2.1.277 或更高版本）。auto memory 默认开启，保存 user、feedback、project、reference 四类笔记到 `~/.claude/projects/<project>/memory/`，启动时载入 `MEMORY.md` 的前 200 行或 25KB，主题文件按需读取。CLAUDE.md 和 auto memory 只是上下文而非强制配置，需要强制时应使用 PreToolUse hook。

**保留理由**：具体说明 CLAUDE.md 的分层与加载顺序、AGENTS.md 兼容规则，以及 auto memory 的存储结构和启动时的载入上限，是研究上下文管理和记忆机制的核心资料。
