---
title: "工具参考"
linkTitle: "内置工具参考"
date: 2026-12-02
originalTitle: "Tools reference"
sourceUrl: "https://code.claude.com/docs/en/tools-reference"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：页面列出 Claude Code 的内置工具及其是否需要权限，包括 Agent、Bash、Edit、Read、Write、Glob、Grep、LSP、Monitor、NotebookEdit、PowerShell、WebFetch、WebSearch、Skill、Workflow，以及任务、定时、worktree、MCP 资源相关的工具。工具名就是权限规则中使用的字符串，自定义工具通过 MCP 服务器添加。Bash 工具每条命令默认超时 2 分钟，上限 10 分钟；输出默认最多约 30,000 字符内联返回，超出部分存为文件并附预览，输出超过 5 GB 的命令会被终止。无人值守会话中的后台命令默认有 30 分钟时限，最长 2 小时，该时限需要 v2.1.285 或更高版本。Read 工具单次最多返回 25,000 token，拒绝整个超过 256 KB 的文本文件，PDF 超过 10 页时按页范围读取，每次最多 20 页。

**保留理由**：给出内置工具集的完整清单及 Bash、Read 等核心工具的超时、输出上限和后台命令规则，是研究工具集设计与 agent 循环细节的参考。
