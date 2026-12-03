---
title: "让 Claude Code 更自主地工作"
linkTitle: "更自主的 Claude Code"
date: 2025-09-29
originalTitle: "Enabling Claude Code to work more autonomously"
sourceUrl: "https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [功能更新, 多智能体, 扩展机制, 产品形态]
products: [claude-code]
updatedAt: "2026-10-15"
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。嵌入的视频写为占位行。原文存为 original.md。待翻译。

**内容摘要**：随 Sonnet 4.5 发布，Claude Code 获得三项升级：beta 版原生 VS Code 扩展（侧边栏面板和行内 diff）、2.0 版终端界面（状态可见性改进、Ctrl+r 搜索提示历史）、用于自主运行的 checkpoint。checkpoint 在每次修改前自动保存代码状态，按两次 Esc 或使用 /rewind 回退，可选择恢复代码、对话或两者；只覆盖 Claude 的编辑，不含用户编辑和 bash 命令。Claude Code SDK 更名为 Claude Agent SDK，开放与 Claude Code 相同的核心工具、上下文管理系统和权限框架，并新增对 subagent 和 hooks 的支持。subagent 用于并行开发，hooks 在特定节点触发动作，后台任务让开发服务器等长时进程不阻塞主流程。Sonnet 4.5 成为 Claude Code 默认模型。

**保留理由**：记录 checkpoint、subagent、hooks、后台任务这些自主运行机制首次集中发布时的设计边界（如 checkpoint 不覆盖 bash 命令），以及 SDK 更名。
