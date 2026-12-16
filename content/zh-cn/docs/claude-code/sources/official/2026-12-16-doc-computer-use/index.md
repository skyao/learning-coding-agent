---
title: "文档：在 CLI 中使用 computer use"
linkTitle: "CLI computer use"
date: 2026-12-16
originalTitle: "Let Claude use your computer from the CLI"
sourceUrl: "https://code.claude.com/docs/en/computer-use"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [功能更新, 运行环境, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code CLI 的 computer use 让 Claude 打开应用、点击、输入并查看 macOS 屏幕，可用于构建并验证原生应用、端到端 UI 测试、调试视觉布局问题或操作仅有 GUI 的工具。它要求 macOS 14 或更新版本和交互式会话，适用于 Pro、Max、Ultra 套餐，Team 和 Enterprise 为 public beta 且需 Claude Code v2.1.336 或之后并由 Owner 开启；通过 /mcp 启用内置 computer-use MCP 服务器并授予 Accessibility 与 Screen Recording 权限，不适用于 -p 非交互模式或 Amazon Bedrock 等第三方提供商。每个会话首次控制某应用时需按应用批准（Allow for this session 或 Deny），终端/IDE、Finder、System Settings 等高影响应用会显示额外警告，浏览器和交易平台仅可查看、终端和 IDE 仅可点击；同一时间只有一个会话能控制电脑，其他可见应用在工作时隐藏、终端窗口不进入截图，16 英寸 MacBook Pro 的 Retina 截图从 3456×2234 自动缩小到约 1372×887 且没有设置可改。安全上 computer use 直接运行在真实桌面上而非沙箱，提供按应用批准、sentinel 警告、终端不进入截图、全局 Esc 停止和锁文件；CLI 仅支持 macOS，与 Desktop（macOS 和 Windows）共用引擎，但启用方式、拒绝应用列表（需 v2.1.339 或之后）和自动取消隐藏有所不同。

**保留理由**：说明 CLI 中 computer use 的平台与套餐要求、按应用审批与控件层级、屏幕隐藏/截图缩放/单会话锁等运行机制，以及相对 Desktop 的差异，是配置和安全评估该功能的参考。
