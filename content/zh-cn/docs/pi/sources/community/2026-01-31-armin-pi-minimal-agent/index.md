---
title: "Pi：OpenClaw 里的极简 agent"
linkTitle: "Armin：极简 agent"
date: 2026-01-31
originalTitle: "Pi: The Minimal Agent Within OpenClaw"
sourceUrl: "https://lucumr.pocoo.org/2026/1/31/pi/"
author: "Armin Ronacher"
publisher: "lucumr.pocoo.org（Armin Ronacher 个人博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [Agent 循环, 扩展机制]
products: [pi]
dateNote: "date 取页面 article:published_time。"
---

{{< source-info >}}

**收录说明**：Armin Ronacher（Flask 作者）的个人博客，写他日常使用 Pi 的方式与自写的扩展。发表时 Pi 尚未归 Earendil（2026-04 收购），作者当时是用户而非维护方，归 community。下载博客提供的 Markdown 版本（地址加 .md）。原文存为 original.md。待翻译。

**内容摘要**：Armin Ronacher 在 OpenClaw 走红的那一周写下自己为何几乎只用 Pi：核心极小（据他所知系统提示最短，仅 Read、Write、Edit、Bash 四个工具），再靠能把状态持久化进会话的扩展系统补足。Pi 不支持 MCP，作者认为理念是让 agent 自己扩展自己；会话可以含多个提供方的消息，会话文件里保留自定义消息，支持热重载，会话是树，可分支处理“支线任务”后回退并生成摘要。他介绍了自己写的扩展：`/answer`、`/todos`、`/review`、`/control`、`/files`，以及用 CDP 的浏览器 skill，并提到把 `pip`、`python` 调用拦截并重定向到 `uv` 的扩展。文章说明 OpenClaw、他的 Telegram 机器人和 Mario 的 mom 都建在 Pi 的组件之上。

**保留理由**：已收资料里最早的第一人称使用报告，展示 Pi 扩展和 skill 的日常用法，也是记录作者在 Pi 归 Earendil 之前的角色的时间点证据。
