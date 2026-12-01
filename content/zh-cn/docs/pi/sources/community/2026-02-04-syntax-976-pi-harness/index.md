---
title: "Pi：驱动 OpenClaw 的 AI harness（Syntax #976）"
linkTitle: "Syntax 播客 #976"
date: 2026-02-04
originalTitle: "Pi - The AI Harness That Powers OpenClaw W/ Armin Ronacher & Mario Zechner - Syntax #976"
sourceUrl: "https://syntax.fm/show/976/pi-the-ai-harness-that-powers-openclaw-w-armin-ronacher-and-mario-zechner/transcript"
altUrls: ["https://syntax.fm/976"]
author: "Mario Zechner、Armin Ronacher（嘉宾）；Wes Bos、Scott Tolinski（主持）"
publisher: "Syntax"
language: en
fidelity: 字幕整理
translation: 待翻译
collectedAt: 2026-12-01
tags: [Agent 循环, 安全]
products: [pi]
dateNote: "date 取文字稿页显示的日期（February 4th, 2026）。"
---

{{< source-info >}}

**收录说明**：Syntax 播客第 976 期，嘉宾是 Pi 作者 Mario Zechner 和 Armin Ronacher（当时 Pi 尚未归 Earendil），节目页提供官方文字稿。直接下载文字稿页，用 extract.py 抽取；删去主持人与嘉宾头像、Show Notes/Transcript 切换链接和页尾分享按钮。文字稿是站方提供的转写，嘉宾标为 Guest 1、Guest 2，个别模型名有转写错误，照录。原文存为 original.md。待翻译。

**内容摘要**：Syntax 第 976 期，主持人 Wes Bos 和 Scott Tolinski 访谈 Mario Zechner 与 Armin Ronacher。内容为：Pi 是带四个工具的 while 循环；一方认为权限弹窗是“charade”，YOLO 才是实际默认；讨论提示注入（网页内容诱使 agent 外传本地数据）和 OpenClaw 的“绑定”风险，提到 Google 的 CaMeL 论文的双 LLM 思路；Mario 用“首个 issue 并获人工回复后才放行 PR”的机器人应对涌入的低质量 PR，已运行两周；讨论 agent 记忆（编码不需要记忆系统，代码即事实，用 grep 与 jq）、bash 是模型训练的主要环境、skill 比 MCP 更易热重载与自我修复，以及 Pi 的系统提示不到 1,000 token（说话者不确定）、其中约四分之一是让它读自己手册的部分。后段谈各人的日常配置（一位嘉宾约 80% Opus、20% Codex）、OpenAI 允许 Pi 作为官方认可的 harness 后可去掉 Codex 的大系统提示，以及 Anthropic 与 OpenAI 对第三方 harness 和数据的不同态度。

**保留理由**：已收资料中唯一的口语化双人访谈，覆盖安全、记忆、MCP 取舍、Codex 接入等其他资料较少谈的话题，并带有 2026 年 2 月初的时间点证据；注意是自动转写，说话人和个别词有错。
