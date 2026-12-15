---
title: "Grok Build SDK Bridge"
linkTitle: "SDK Bridge"
date: 2026-12-15
originalTitle: "Grok Build SDK Bridge"
sourceUrl: "https://docs.grok.com/build/agents-window/sdk/bridge"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：SDK Bridge 是内嵌 TypeScript SDK 的本地小服务器，通过稳定的 Connect/protobuf 协议（`sdk.v1`）暴露相同的 agent 接口，供没有官方 SDK 的语言编写适配器；二进制、协议和环境变量保留 `cursor-sdk-bridge`、`sdk.v1`、`CURSOR_API_KEY` 这些名称。适配器启动或连接绑定 loopback HTTP/1.1 端口的 bridge，经典 gRPC over HTTP/2 无法连接，需使用 Connect 客户端或 protobuf/JSON POST；仅需 HTTP 调用云端 agent 时改用 Cloud Agents API。认证分两种：调用传 `options.api_key` 并导出 `CURSOR_API_KEY`（接受用户 API key 和 service account key，不支持 Team Admin API key），以及每次进程握手生成、每个 RPC 都需携带的 bridge bearer token。发布包解压为 `bin/cursor-sdk-bridge`、`proto/sdk/v1/` 和 `manifest.json`，支持 darwin、linux、win32（Windows 仅 x64）；`sdk.v1` 只做增量变更，破坏性变更会以 `sdk.v2` 平行发布，可用 `SdkBridgeControlService.GetVersion` 读取 `bridge_version`、`protocol_version` 或 capabilities。`--verbose` 或 `CURSOR_SDK_BRIDGE_LOG=1` 将每个 RPC 的名称、结果、耗时和完整错误写到 stderr，不记录请求和响应载荷。

**保留理由**：记录 bridge 的协议栈与端口约束、双凭据认证、平台产物、版本兼容策略及官方支持范围边界。

---
