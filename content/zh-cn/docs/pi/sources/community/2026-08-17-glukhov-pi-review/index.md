---
title: "Pi 编程智能体评测：极简、可改造的 AI 编程 CLI"
linkTitle: "Glukhov 评测"
date: 2026-08-17
originalTitle: "Pi Coding Agent Review: Minimal, Hackable AI Coding CLI"
sourceUrl: "https://www.glukhov.org/ai-devtools/pi/pi-coding-agent-review/"
author: "Rost Glukhov"
publisher: "glukhov.org（Rost Glukhov 个人网站）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [实测评测, 安全]
products: [pi]
updatedAt: "2026-08-29"
dateNote: "date 与 updatedAt 取页面 article:published_time、dateModified。"
---

{{< source-info >}}

**收录说明**：个人技术网站的评测文章，含作者自己的上手过程与评分。直接下载网页，用 extract.py 抽取；删去「Page content」目录提示。原文存为 original.md。待翻译。

**内容摘要**：Rost Glukhov 的 Pi 评测，对应 Pi v0.84.2（2026 年 8 月 14 日发布），并指出 Pi 于 2026 年 5 月迁到 Earendil Works，新安装应使用 `@earendil-works` 包名而非旧的 `@mariozechner`。文章讲了安装（`npm install -g --ignore-scripts @earendil-works/pi-coding-agent`）、默认四个工具 `read`/`write`/`edit`/`bash`、扩展、skills 与 Pi 包、树状会话（`/tree`、`/fork`、`/clone`，JSONL 存储）。作者给出分项评分（架构 9/10、扩展性 10/10、安全默认 5/10、团队治理 6/10 等）和总评 8.4/10，并说明总评是主观结论，不是分项均值。主要负面是没有内置沙箱，文中列出 Gondolin、Docker、NVIDIA OpenShell 三种隔离方式，并说明 `PI_OFFLINE=1` 可关闭启动时的网络操作。

**保留理由**：已收资料中第三方的上手评测，带有评分表、对 Claude Code 和 OpenCode 的对照表，以及对安全模型（项目信任不是沙箱）和 Pi 包名迁移的外部观察，可与官方自述互相印证。
