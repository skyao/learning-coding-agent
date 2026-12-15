---
title: "SDK 接入 MCP 服务器"
linkTitle: "SDK MCP"
date: 2026-12-15
originalTitle: "MCP"
sourceUrl: "https://antigravity.google/docs/sdk/mcp/"
altUrls: ["https://antigravity.google/docs/sdk/mcp.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：SDK 仅通过 Python 的 `mcp_servers=[...]` 配置 MCP 服务器，支持 `types.McpStdioServer`（`type="stdio"`）和 `types.McpStreamableHttpServer`（`type="http"`），不提供独立 SSE 服务器配置类，也不自动加载工作区的 `mcp_config.json`。默认按需懒加载工具模式，将工具模式写入 `<app_data_dir>/mcp/<server>/<tool>.json`，可设置 `force_all_tools_eager=True` 改为首轮全部加载。MCP 工具调用或资源读取超过 10240 字节（10 KiB）时，运行时会写入磁盘而非全部内联到上下文；可用 `CapabilitiesConfig.mcp_max_output_bytes` 调高上限，最大为 2**31 - 1。`timeout_seconds` 默认 300 秒，用于连接和列出工具的超时。

**保留理由**：说明 SDK 中 MCP 的两种传输、懒加载与急切加载切换、大输出落盘门槛和策略强制等实现细节，是产品 MCP 文档之外的编程接口约束。
