---
title: "在垃圾代码泛滥的世界里构建 Pi（AI Engineer Europe 2026 演讲）"
linkTitle: "AIE 演讲：构建 Pi"
date: 2026-04-16
originalTitle: "Building pi in a World of Slop"
sourceUrl: "https://ai.engineer/talks/RjfbvDXpFls-pi-coding-agent"
altUrls: ["https://www.youtube.com/watch?v=RjfbvDXpFls"]
author: "Mario Zechner（演讲者）"
publisher: "AI Engineer"
language: en
fidelity: 字幕整理
translation: 待翻译
collectedAt: 2026-12-01
tags: [Agent 循环, 扩展机制]
products: [pi]
dateNote: "date 取演讲页 JSON-LD 的 uploadDate（视频上传日期）；演讲在 AI Engineer Europe 2026 上进行。"
---

{{< source-info >}}

**收录说明**：Mario Zechner 在 AI Engineer Europe 2026 的演讲（约 18 分钟）。演讲页提供文字稿下载（/api/data/transcript?slug=pi-coding-agent&format=json），按段落拼接，每段前保留起始时间；页面上站方生成的要点摘要不收。原文存为 original.md。待翻译。

**内容摘要**：Mario Zechner 在 AI Engineer Europe 2026 的约 18 分钟演讲，分三幕。第一幕讲为何自建 Pi：Claude Code 的系统提示和工具定义每版都变、系统提醒插入上下文、缺少可观测性与模型选择、hook 每次触发新进程；也批评了 OpenCode 的工具输出修剪、LSP 错误注入、每条消息一个 JSON 文件、服务端 CORS 配置；Terminal Bench 上只提供 tmux 键入与读屏的极简 harness 得分很高（2025 年 12 月榜单），Pi 在 10 月榜单（尚无压缩）排第六。Pi 由四个包组成，工具仅 read、write、edit、bash，随附文档和扩展示例让 agent 自行修改，扩展为 TypeScript 模块，打包走 npm/GitHub；第二幕讲 OpenClaw 实例带来的垃圾 issue/PR 及对策（自动关闭 PR、白名单、“OSS Vacation”）；第三幕主张放慢，限制生成代码量，关键代码逐行读或手写。

**保留理由**：Mario 本人对设计动机的第一手陈述，集中给出对 Claude Code 与 OpenCode 的具体不满、Pi 构成与 Terminal Bench 依据，以及开源维护与“放慢”立场，这些在资料中以口述形式留存。
