---
title: "构建可玩的 3D 浏览器世界"
linkTitle: "构建 3D 浏览器世界"
date: 2026-12-16
originalTitle: "Build a playable 3D browser world"
sourceUrl: "https://antigravity.google/docs/learn/build-3d-browser-world/"
altUrls: ["https://antigravity.google/docs/learn/build-3d-browser-world.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：这是一篇在 Antigravity App 或 CLI 中从空文件夹构建可玩低多边形 3D 世界 Skycrest Archipelago 的教程，使用 /swarm 和 /browser。一条启动提示让 @world、@physics、@gameplay、@verifier 四个并行 agent 分别负责地形、滑翔物理、水晶玩法和测试，随后用 /browser 在浏览器中做视觉与 console 检查。教程列出各 worker 负责的文件与职责、App 和 CLI 下的执行步骤、本地端口 4173 的验证命令，以及若干可选扩展提示（如 60 秒环赛、导出 .glb）。前提是 Node.js 22+、Python 3、联网访问 Three.js CDN，内置浏览器需 App v2.30.0+（下载提示需 v2.31.0+），CLI 和企业账号则使用本地 Chrome v144+。

**保留理由**：用完整示例展示 /swarm 的文件边界划分、并行 worker 与 @verifier 协作方式，以及 /browser 视觉检查和常见问题排查步骤。
