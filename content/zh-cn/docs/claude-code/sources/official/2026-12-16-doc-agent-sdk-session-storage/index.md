---
title: "文档：将会话持久化到外部存储"
linkTitle: "会话外部存储"
date: 2026-12-16
originalTitle: "Persist sessions to external storage"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/session-storage"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Agent SDK 默认把会话转录以 JSONL 文件写到本地 `~/.claude/projects/`，`SessionStore` 适配器可将这些转录镜像到自定义的对象存储、键值存储或数据库，使在一台主机创建的会话可在另一台工作目录匹配的主机上恢复。`SessionStore` 必须实现 `append` 和 `load`，并可选实现 `listSessions`、`listSessionSummaries`、`delete` 和 `listSubkeys`；`SessionKey` 包含 `projectKey`、`sessionId` 和可选的 `subpath`。SDK 采用双写架构：子进程总是先把每批转录写入本地磁盘，再转发给适配器的 `append()`；从存储恢复会话时，本地副本会在运行结束时删除。两个 SDK 仓库提供 S3、Redis 和 Postgres 的参考适配器，并附带一致性测试套件，TypeScript 套件需 Agent SDK v0.3.345 或更高；镜像写入失败时最多重试两次、总计最多 3 次尝试，仍失败则丢弃该批并发出 `{ type: "system", subtype: "mirror_error" }` 消息；SDK 从不自动删除存储中的数据，保留策略由适配器负责；与 `persistSession: false` 或文件检查点（`enableFileCheckpointing`/`enable_file_checkpointing`）组合使用会在启动时抛错。

**保留理由**：给出 `SessionStore` 接口定义、双写与恢复机制、缓存与凭据限制、重试和去重规则、参考适配器及一致性测试方法，是自建外部会话存储的实现依据。
