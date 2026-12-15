---
title: "文档：让 Claude 持续朝目标工作"
linkTitle: "Goal 目标"
date: 2026-12-15
originalTitle: "Keep Claude working toward a goal"
sourceUrl: "https://code.claude.com/docs/en/goal"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 功能更新]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：/goal 命令设置完成条件后，Claude 在每轮结束后由模型检查条件是否满足，未满足则自动开始下一轮，直到确认完成、判定不可能、遇到须由用户修复的错误或执行 /goal clear。一个会话同时只能有一个目标，条件最长 4,000 个字符，无参数运行 /goal 可查看条件、已运行时间、已评估轮数、当前 token 消耗和最近评估理由。评估器是会话级 prompt-based Stop hook 的封装，使用配置的 small fast model，不调用工具，仅根据会话中已呈现的内容给出 Not yet met、Met 或 Impossible 裁决，评估 token 在主轮之外计费。后台任务运行时会推迟评估，默认等待 30 分钟后触发 check-in，之后等待时间翻倍直至首间隔的四倍（默认 1 小时后再每 2 小时），可用 CLAUDE_CODE_GOAL_CHECKIN_MINUTES 调整，设为 0 关闭 check-in 和自动重试。交互式会话在 Claude Code v2.1.269 或更高版本对其他错误最多自动重试三次后暂停，从 claude --resume 选择器恢复目标需 v2.1.239 或更高版本，设置 ANTHROPIC_DEFAULT_HAIKU_MODEL 可更换评估模型。

**保留理由**：说明 /goal 的设置、状态查看与清除，评估流程与所用模型、错误重试与后台工作 check-in 机制、计费、恢复要求与可用条件。
