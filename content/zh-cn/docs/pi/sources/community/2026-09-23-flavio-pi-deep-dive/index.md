---
title: "深入了解 Pi"
linkTitle: "Flavio Copes 深度介绍"
date: 2026-09-23
originalTitle: "A deep dive into Pi"
sourceUrl: "https://flaviocopes.com/pi/"
altUrls: ["https://flaviocopes.com/pi.md"]
author: "Flavio Copes"
publisher: "flaviocopes.com（Flavio Copes 个人网站）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [实测评测, 扩展机制, 安全, 产品形态]
products: [pi]
updatedAt: "2026-10-02"
dateNote: "date 与 updatedAt 取页面 article:published_time、article:modified_time。"
---

{{< source-info >}}

**收录说明**：个人技术网站的长文，含作者自己 2026 年 4 月底以来的使用记录。下载站点提供的 Markdown 版（pi.md），与网页正文相同；删去与 frontmatter 重复的标题和作者、日期、标签信息行，开头的介绍视频改为视频占位行，图片地址去掉版本参数后下载到 images/。原文存为 original.md。待翻译。

**内容摘要**：Flavio Copes 介绍 Pi 是运行在终端的小型开源（MIT）编程智能体，只有 `read`、`write`、`edit`、`bash` 四个工具，其余靠 TypeScript 扩展或 Pi 包添加，并说明文中内容按 2026 年 10 月的 1.0 版核对过。文章依次讲安装、选模型（订阅、API key、本地模型）、会话树、skills 与提示模板、扩展、Pi 包、MCP（1.0 起内置）、脚本调用与 SDK 嵌入，并指出 1.0 起默认全屏运行。安全一节称 Pi 以用户权限运行、没有沙箱，项目信任（project trust）也不是沙箱，列出 Docker、Gondolin 扩展、OpenShell、Docker Sandboxes 等隔离做法。文末有 Pi 与 fx（Vercel Labs）、Claude Code、Codex CLI、OpenCode 的功能对比表，以及作者用 ChatGPT 订阅、在 GPT-5.5 与 Claude Opus 4.7 间切换完成的几个实际任务（整理 skills、做 Three.js 小游戏、排查 Astro + PocketBase 项目等）。

**保留理由**：已收的第三方评测对应 0.84 版，这篇是基于 1.0 的完整上手说明，附有第三方用户的真实使用记录和与 fx、Claude Code、Codex CLI、OpenCode 的对比表。
