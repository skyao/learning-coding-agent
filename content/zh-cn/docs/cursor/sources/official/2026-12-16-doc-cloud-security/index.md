---
title: "安全概览（Security overview）"
linkTitle: "安全概览"
date: 2026-12-16
originalTitle: "Security overview"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/security"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全, 运行环境, 开放与价格]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Cloud Agents 在 Grok Build 云的隔离 VM 中运行，一次运行经历 Start、Provision、Run、Persist、Hand off、Recycle 六个阶段，空闲后按生命周期计时器休眠再删除 VM 资源，PR 除非要求 draft 否则以 ready for review 打开。访问通过 Cursor GitHub 或 GitLab App 授予：管理员在组织级安装并只选择指定仓库，用户再连接各自的 Git 账号，Cloud Agent 只能访问触发用户原本可访问的仓库，不会扩权，团队可用 Protected Git Scopes 锁定 Git 组织。隔离上每个 agent 有独立 VM，运行时工作区基于 Firecracker microVM，Cloud Agent VM 运行在与 Grok Build 其他生产基础设施分离的 AWS 账户；传输使用 TLS 1.2 或更高，静态使用 AES-256 和每 agent 密钥，Enterprise 团队可映射客户管理的 KMS 密钥（CMEK/BYOK）。数据保留方面，运行工作区空闲后自动回收，VM 快照在 30 天不活动后自动删除，会话状态默认无限期保留且可按需删除，secrets 保留至手动删除；云 agent 运行在 Privacy Mode 下，不支持 Legacy Privacy Mode。Cloud Agents 会自动运行终端命令，原文列出的缓解层包括网络出口控制、Runtime Secrets 脱敏、HTTP secrets 代理注入、`.cursorignore` 文件排除、人工审查 PR 和 HSM 背书的 Ed25519 签名提交。

**保留理由**：记录云 agent 的访问授权链、隔离与加密机制、四类数据的保留期限、隐私模式和提示注入风险控制。
