---
title: "文档：用技能扩展智能体（Extend agents with skills）"
linkTitle: "用技能扩展智能体"
date: 2026-12-15
originalTitle: "Extend agents with skills"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/skills"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Agent Skills 以包含指令和可选资源的 SKILL.md 文件存在，SDK 从由 settingSources/setting_sources 控制的文件系统位置加载，在启动时发现元数据、调用时加载完整内容。技能既能由 Claude 根据上下文自主调用，也能通过在提示词中发送 /<name> 直接调用，并可用 skills 选项传入技能名列表、"all" 或 [] 控制启用范围。默认 query() 选项会加载用户和项目来源，包括 ~/.claude/skills/、当前目录及仓库根目录之前各级的 .claude/skills/。会话开始时的 init 系统消息包含 skills 数组，slash_commands 字段列出可用命令；文档还介绍 /compact 和 /clear 命令、创建技能、预批准工具，以及技能名非法时的校验：TypeScript Agent SDK 0.3.221 起、Python Agent SDK 0.2.129 起在启动前拒绝。

**保留理由**：说明 SDK 会话中技能的加载、范围控制、初始化确认、斜杠命令分发与排查，以及创建技能和预批准工具的步骤。
