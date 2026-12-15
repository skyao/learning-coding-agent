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
collectedAt: 2026-12-15
tags: [实测评测, 扩展机制, 安全, 产品形态]
products: [pi]
updatedAt: "2026-12-09"
dateNote: "date 与 updatedAt 取页面 article:published_time、article:modified_time。2026-12-15 发现原文更新：文章从「按 1.0 核对」改为追至 1.9，补充 Google AI Ultra 登录与 `pi auth`、Nix 安装、`llama.cpp` 路由与本地分类器、模型标签与排序、`2026-07-28` 无状态 MCP、codemode 的 `api()`/系统提示 `codemode` 区、`pi.appendUsage()`、`pi.registerToolRenderer()`、Mermaid 与 OSC 7501/7577、JSON schema 和新的工具标志等，并更新截图；目录与 date 不改。"
---

{{< source-info >}}

**收录说明**：个人技术网站的长文，含作者自己 2026 年 4 月底以来的使用记录。下载站点提供的 Markdown 版（pi.md），与网页正文相同；删去与 frontmatter 重复的标题和作者、日期、标签信息行，开头的介绍视频改为视频占位行，图片地址去掉版本参数后下载到 images/。原文存为 original.md。待翻译。

**内容摘要**：Flavio Copes 介绍 Pi 是运行在终端的小型开源（MIT）编程智能体，只有 `read`、`write`、`edit`、`bash` 四个工具，其余靠 TypeScript 扩展或 Pi 包添加；文章原按 2026 年 10 月的 1.0 版核对，2026-12-15 更新为追至 1.9，补充几乎每周发布的新版本特性（Google AI Ultra 登录、原生 `llama.cpp` 路由、无状态 MCP、codemode `api()`、终端会话恢复）。文章依次讲安装（新增 Nix 方式）、选模型（订阅、API key、本地模型；1.9 起 `/login google-ai-ultra` 可用 Gemini 4 Hydrogen、Neon、Carbon 与 Gemini 3.5 Flash-Lite，凭据 7 天过期且受 Google 未付费服务条款约束；另有 `pi auth` 命令、`!command` 取密钥、`llama.cpp` 路由与本地分类器）、会话树（新增会话目录迁移、恢复工具集、`/share` 目标设置）、skills 与提示模板、扩展（新增 `pi.appendUsage()`、`pi.registerToolRenderer()`、`blockedKind` 等）、Pi 包（`pi update --extensions`、`pi.dev/schemas/` JSON schema）、MCP（1.0 起内置，支持无状态 `2026-07-28`，codemode 说明与系统提示 `codemode` 区、约一分钟等待连接中服务器）、脚本调用与 SDK 嵌入，并指出 1.0 起默认全屏运行、终端可渲染 Mermaid 图并支持 OSC 7501/7577 状态与会话恢复。安全一节称 Pi 以用户权限运行、没有沙箱，项目信任（project trust）也不是沙箱，列出 Docker、Gondolin 扩展、OpenShell、Docker Sandboxes 等隔离做法；文中另说明 1.7 已完全移除安装/更新遥测。文末有 Pi 与 fx（Vercel Labs）、Claude Code、Codex CLI、OpenCode 的功能对比表，以及作者用 ChatGPT 订阅、在 GPT-5.5 与 Claude Opus 4.7 间切换完成的几个实际任务（整理 skills、做 Three.js 小游戏、排查 Astro + PocketBase 项目等）。

**保留理由**：已收的第三方评测对应 0.84 版，这篇是基于 1.0 的完整上手说明，附有第三方用户的真实使用记录和与 fx、Claude Code、Codex CLI、OpenCode 的对比表。
