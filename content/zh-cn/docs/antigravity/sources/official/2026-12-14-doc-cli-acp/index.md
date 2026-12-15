---
title: "ACP 服务器（agy acp）"
linkTitle: "ACP 服务器"
date: 2026-12-14
originalTitle: "ACP server (agy acp)"
sourceUrl: "https://antigravity.google/docs/cli/acp/"
altUrls: ["https://antigravity.google/docs/cli/acp.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [扩展机制, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：`agy acp` 启动 Agent Client Protocol（ACP）服务器，让支持 ACP 的编辑器（如 JetBrains IDE、Android Studio、Zed）在自己的聊天面板中调用 Antigravity CLI 智能体。编辑器把 `agy acp` 作为子进程启动，通过 `stdin` 和 `stdout` 上的 JSON-RPC 与之通信，智能体、工具、登录状态和设置均来自 Antigravity CLI。使用前需安装包含 ACP 的 CLI、交互式登录一次（或运行 `agy acp --login`），并在编辑器中把 `agy` 带 `acp` 参数注册为自定义智能体。

**保留理由**：补充了 CLI 作为 ACP 服务器的接入方式、JSON-RPC 传输机制和编辑器自定义智能体注册配置样例。

---
