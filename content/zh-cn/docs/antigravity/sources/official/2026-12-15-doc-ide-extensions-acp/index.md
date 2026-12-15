---
title: "通过 ACP 接入编辑器"
linkTitle: "ACP 接入"
date: 2026-12-15
originalTitle: "Agent Client Protocol (ACP)"
sourceUrl: "https://antigravity.google/docs/ide/extensions/acp/"
altUrls: ["https://antigravity.google/docs/ide/extensions/acp.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：Antigravity CLI 提供 ACP 服务器 `agy acp`，通过 stdin/stdout 上的 JSON-RPC 与编辑器通信，让任意支持 Agent Client Protocol 的客户端在自己的面板中运行 agent。JetBrains IDE、Android Studio 和 Zed 可从 ACP Registry 一键安装，默认以 `agy acp --process-per-session` 启动；其他客户端需手动配置 `agy` 加参数 `acp`，服务器使用 ACP 协议版本 1 并标识为 `Antigravity ACP Server`。服务器暴露模型、`thought_level`（None、Low、Medium、High、Extra、Max）和模式（Default、Accept edits、Auto、Plan）三个会话选项，并支持权限请求、hook、会话加载/恢复/列表/fork/关闭等功能。认证支持 Continue with Google、Gemini API key、Gemini Enterprise Agent Platform（原 Vertex AI）和终端登录；未登录请求返回错误码 `-32000`，加载不存在的或来自其他界面的会话返回 `-32002`。

**保留理由**：完整记录了 `agy acp` 的协议行为、会话选项与错误码、认证方式、命令行标志和旧版 ACP 扩展迁移差异，是编辑器接入的机制细节来源。
