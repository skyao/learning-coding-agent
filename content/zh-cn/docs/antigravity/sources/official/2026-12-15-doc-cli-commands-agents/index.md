---
title: "CLI /agents 命令：agent 选择与子 agent 监控"
linkTitle: "/agents 命令"
date: 2026-12-15
originalTitle: "Agents command (/agents)"
sourceUrl: "https://antigravity.google/docs/cli/commands/agents/"
altUrls: ["https://antigravity.google/docs/cli/commands/agents.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [多智能体, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：`/agents` 命令打开交互式 Agent Manager 面板，用于选择默认或自定义 agent，并监控、检查和终止后台子 agent。CLI 会在 `.agents/agents/` 和 `~/.gemini/config/agents/` 下一层扫描 `<name>.md` 与 `<name>/agent.md`，其他目录需在 `.agents/agents.json` 或 `~/.gemini/config/agents.json` 注册。自定义 agent 通过带 YAML frontmatter 的 `agent.md` 定义；在已有会话中切换 agent 会自动 fork 当前会话，全新会话则直接新建会话。面板可显示子 agent 的 running、done、error、killed 生命周期状态和完整详情，按 K 终止运行中的子 agent，按 A 或 D 处理内联审批。

**保留理由**：给出 `/agents` 面板的完整键位、自定义 agent 目录扫描与注册规则，以及子 agent 监控和会话 fork 机制，是 CLI 多智能体管理的操作参考。
