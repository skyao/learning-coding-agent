---
title: "浏览器工具（Browser）"
linkTitle: "浏览器（Browser）"
date: 2026-12-15
originalTitle: "Browser"
sourceUrl: "https://docs.grok.com/build/agents-window/agent/tools/browser"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Agent 可控制内嵌浏览器测试应用、审计可访问性、把设计转为代码，并读取 console 日志和网络流量；日志写入文件供 grep 选择性读取，截图接入文件读取工具，还会提示检测运行中的开发服务器和正确端口。工具包括 Navigate、Click、Type、Scroll、Screenshot、Console Output 和 Network Traffic（网络流量目前仅在 Agent panel 可用），浏览器状态按 workspace 持久化 cookies、`localStorage`/`sessionStorage` 和 IndexedDB。安全上每会话生成随机认证 token、每标签页分配唯一随机 ID，浏览器工具默认需审批，可配为 Manual approval、Allow-listed actions 或 Auto-run，allow/block list 位于 Settings > Agents > Auto-Run。企业可在 MCP Configuration 中开关 browser features 并配置 origin allowlist（留空允许所有来源），但链接点击、重定向和 JavaScript 客户端导航仍可越过该限制。

**保留理由**：记录浏览器工具清单、按 workspace 隔离的持久化范围、审批模式，以及企业 origin allowlist 的配置与绕过边界。

---
