---
title: "自托管机器（Self-Hosted Machines）"
linkTitle: "自托管机器"
date: 2026-12-15
originalTitle: "Self-hosted machines"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/self-hosted"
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

**内容摘要**：Self-Hosted Machines 把 Cloud Agent 的工具执行移到团队管理的机器：Grok Build 云端负责 agent loop、推理和规划，worker 通过 `cursor-agent worker start` 建立长连接执行文件编辑、终端命令、computer use 和本地 MCP，无需入站端口、公网 IP 或 VPN。worker 分 My Machines（个人/一次性）和 Pools（团队共享、服务账号认证、每机器一个 agent），可用 controller 按需扩缩容量；每用户和每团队最多连接 10,000 个 worker。完整 checkout、构建缓存和机器本地凭据留在机器上，仅发送文件内容、终端输出、diff、截图、本地 MCP 结果等；worker 需出站 HTTPS 访问 `api2.cursor.sh`、`api2direct.cursor.sh`、`api3.cursor.sh`、`downloads.cursor.com`、`agent-stores.s3.us-east-1.amazonaws.com` 和 `cloud-agent-artifacts.s3.us-east-1.amazonaws.com`。Linux worker 传 `--connect-workspace` 可开启 live workspace，需 Grok Build 3.25 或更高版本、校验服务端构建签名，并以 worker 的 OS 用户身份提供终端和文件访问。Pool worker 需要 Enterprise 计划和 service account API key，环境仅沿用仓库设置，secret 可由 `--sync-dashboard-secrets` 和团队管理员开启的 Secret sync 同步。

**保留理由**：记录自托管 worker 的网络端点与数量上限、环境设置映射、live workspace 的 Linux/版本/签名前提，以及 pool 的 Enterprise 和凭据门槛。

---
