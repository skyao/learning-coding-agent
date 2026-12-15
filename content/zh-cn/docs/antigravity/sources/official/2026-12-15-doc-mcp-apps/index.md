---
title: "MCP Apps"
linkTitle: "MCP Apps"
date: 2026-12-15
originalTitle: "MCP Apps"
sourceUrl: "https://antigravity.google/docs/mcp-apps/"
altUrls: ["https://antigravity.google/docs/mcp-apps.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：MCP Apps 让 MCP 工具在纯文本输出之外附带交互式 HTML 界面：Antigravity 实现开放规范 `io.modelcontextprotocol/ui`，并扩展 `com.google.antigravity/ui` 的侧边栏（`aux_pane`）、全屏（`global`）与自定义文件查看器（`file`）入口，视图可内嵌聊天、打开在侧边栏、全屏或文件查看器。交互 `ui://` 视图在 Antigravity App `v2.34.0+` 渲染，CLI、IDE 等非 UI 客户端仍将其作为普通纯文本 MCP 工具运行。文档列出宿主限制：`ui://` HTML 与文件读写上限 10 MiB，持久化的工具结果 1 MiB，每个视图最多 4 个并发 `tools/call`，最多保留 5 个隐藏后台帧，内嵌卡片高度为 150 px 回退、800 px 上限，且关闭视图时不发送 teardown 通知。

**保留理由**：提供 Antigravity 对 MCP Apps 的扩展入口、声明字段、自定义文件读写协议以及精确的尺寸、并发、内存与缓存上限，是分析交互式 MCP 插件能力的独有细节。
