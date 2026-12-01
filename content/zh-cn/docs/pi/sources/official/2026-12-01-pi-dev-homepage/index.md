---
title: "Pi 官网首页"
linkTitle: "官网首页"
date: 2026-12-01
originalTitle: "Pi Coding Agent"
sourceUrl: "https://pi.dev/"
author: "未署名"
publisher: "Pi（pi.dev）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [产品形态, Agent 循环]
products: [pi]
dateNote: "产品主页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：pi.dev 首页。直接下载网页，用 extract.py 抽取 div.page-shell--home；删去日历提醒、滚动提示等装饰行。页面中的演示视频由脚本加载，静态 HTML 只剩标题（形如「Pi - …」）和页首一组视频说明，标题改为占位行，说明文字照录在开头（无法确定与哪段视频对应）。原文存为 original.md。待翻译。

**内容摘要**：pi.dev 首页称 Pi 是极简的 agent harness，让用户把 Pi 适配到自己的工作流，默认不带子智能体和计划模式，并列出四种模式（交互、print/JSON、RPC、SDK），以 OpenClaw 作为集成实例。页面写到支持 15+ 提供商、数百个模型（`/model` 或 `Ctrl+L` 切换，`Ctrl+P` 循环收藏）；会话以树形存储，用 `/tree` 导航，`/export` 导出 HTML，`/share` 上传 GitHub gist；`Enter` 发送 steering 消息，`Alt+Enter` 发送 follow-up。「What we didn't build」一节列出 MCP（现标为「Now with MCP+Codemode」，内置 MCP 并有 Codemode）、子智能体（用 tmux）、权限弹窗（用容器或自建确认流程）、计划模式、内置待办、后台 bash（用 tmux）；还介绍 `AGENTS.md`、`SYSTEM.md`、skills、提示词模板和 `pi install` 包机制，并称有 50+ 扩展示例。

**保留理由**：官方面向用户的定位表述，特别是「No MCP」被改为「Now with MCP+Codemode」的页面措辞，可作为 Pi 立场变化的时间点证据（取文日 2026-12-01）。
