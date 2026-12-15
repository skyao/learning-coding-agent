---
title: "文档：托管 Agent SDK"
linkTitle: "托管 Agent SDK"
date: 2026-12-15
originalTitle: "Hosting the Agent SDK"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/hosting"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全, 商业与规模]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：文档介绍在自有基础设施上托管 Agent SDK：调用 `query()` 时 SDK 启动并管理一个 `claude` CLI 子进程，拥有 shell、工作目录和本地会话文件，默认一个会话对应一个子进程，N 个并发会话需要 N 个子进程。会话转录、`CLAUDE.md` 记忆文件和工作目录产物默认存放在本地磁盘，重启或扩缩容会丢失，跨主机持久化需配置 `SessionStore` 适配器。文档给出临时会话、长时会话、混合会话和多代理容器四种会话模式，以及容器沙箱、运行时依赖（Python 3.10+ 或 Node.js 18.14+）、资源起点（每智能体 1 GiB RAM、5 GiB 磁盘、1 CPU）和网络要求。生产事项涵盖 `SessionStore` 只镜像转录、OpenTelemetry 环境变量、认证与密钥、按 `agents per host = (host RAM - overhead) / (per-session RAM ceiling)` 估算并发并用 `sessionId` 一致性哈希路由，以及多租户隔离选项如 `settingSources: []`、`CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` 和按租户的 `CLAUDE_CONFIG_DIR`。另列出无顶层会话超时（用 `maxTurns`/`max_turns` 限制）、长会话内存增长等已知限制。

**保留理由**：系统说明自托管 Agent SDK 的子进程模型、四种会话模式、容器资源与网络配置、扩缩容和多租户隔离的具体选项。
