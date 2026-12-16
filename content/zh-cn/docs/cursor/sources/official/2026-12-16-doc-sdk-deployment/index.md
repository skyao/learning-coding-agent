---
title: "部署 Agent SDK 项目"
linkTitle: "Agent SDK 部署"
date: 2026-12-16
originalTitle: "Deploy an Agent SDK project"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/deployment"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, 运行环境, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：可将已推送的 Git ref 部署为 Grok Build 托管主机上的稳定服务，或在需要自有网络或进程控制时自托管。托管部署使用 `agent-sdk deploy`，可用 `--repo`、`--ref`、`--path`、`--slug` 指定来源，且构建的是已推送 ref，未提交改动不会发布；隐私设置为 Privacy Mode 时可用，Privacy Mode (Legacy) 时不可用，`deploy`、托管会话和 eval 运行都会拒绝。文档详述了 `hosting.egressDomains` 与 `hosting.secretNames` 的声明、各通道自带出口域名、团队出口策略、托管会话验证命令、别名令牌只在首次部署时打印一次及 `deployment rotate-token` 轮换。状态方面，会话、`ctx.host.kv` 和 `ctx.host.files` 在重启和重部署后仍保留，其余写入磁盘的内容可能丢失；托管部署启动时会先运行一次快照，此时密钥尚不可用，因此不要在启动阶段调用 Grok Build API、托管存储或提醒。自托管需 Node 22.13 或更新版本、不要使用 Bun，并通过 `--bearer-token`、`--state-root` 等参数及持久卷保护服务。

**保留理由**：记录了 Agent SDK 托管部署与自托管的流程、隐私模式限制、出口与密钥配置、状态持久化和启动阶段密钥边界。
