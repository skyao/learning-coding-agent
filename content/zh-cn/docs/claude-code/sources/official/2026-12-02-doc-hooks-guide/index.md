---
title: "用 hooks 自动化操作"
linkTitle: "Hooks 指南"
date: 2026-12-02
originalTitle: "Automate actions with hooks"
sourceUrl: "https://code.claude.com/docs/en/hooks-guide"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [扩展机制, 安全, Agent 循环]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：Hooks 是用户定义的在 Claude Code 生命周期特定节点运行的命令，提供确定性控制，不依赖模型自己选择是否执行。页面给出通知、编辑后自动格式化、阻止编辑受保护文件、压缩后重新注入上下文、审计配置变更、目录或文件变化时重载环境、自动批准特定权限提示等配置示例，并列出 SessionStart、PreToolUse、PostToolUse、Stop、PreCompact、SubagentStart、TeammateIdle、WorktreeCreate 等事件。hook 类型有 command、http、mcp_tool、prompt（单轮 LLM 判断）和 agent（最多 50 个工具 turn，实验性）；多个 hook 同时匹配时并行执行，PreToolUse 取最严格的决定（deny、defer、ask、allow）。PreToolUse 的 deny 在 bypassPermissions 下仍有效；Stop hook 连续阻止八次后被覆盖，可用 CLAUDE_CODE_STOP_HOOK_BLOCK_CAP 调整。

**保留理由**：说明 hooks 事件清单、五种 handler 类型、决策合并规则以及与权限模式的关系，是扩展机制与权限控制的一手资料。
