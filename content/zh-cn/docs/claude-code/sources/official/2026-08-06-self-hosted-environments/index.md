---
title: "在自有算力上运行 Claude Code 会话"
linkTitle: "自托管环境"
date: 2026-08-06
originalTitle: "Run Claude Code sessions on your own compute"
sourceUrl: "https://claude.com/resources/articles/run-claude-code-sessions-on-your-own-compute"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [运行环境, 产品形态, 安全]
products: [claude-code]
dateNote: "date 取页面元数据 article:published_time。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的分类、阅读时间、分享按钮和页尾的相关文章。原文存为 original.md。待翻译。

**内容摘要**：自托管环境进入公开 beta，让 Claude Code 会话运行在自有基础设施上：从 web、移动端、桌面或 routine 发起的会话在内网中运行，可访问内部服务、数据库和仓库。仓库检出、构建产物、密钥和会话创建或修改的文件留在自有基础设施，但对话（提示词、回复、工具结果）会发送到 Anthropic 做推理，会话转录也由 Anthropic 存储。部署方式是运行一组 runner：长驻进程领取会话并为每个会话启动 Claude Code 进程，分固定数量和按需（由 orchestrator 按排队会话启停 runner）两种模式，每个会话在独立的 checkout 中运行。Anthropic 仍建议大多数企业使用托管方案；该功能面向 Team 和 Enterprise，默认关闭，不支持启用 ZDR 的组织；与 Remote Control 的区别是后者会话绑定在用户本机。

**保留理由**：描述云端会话执行层的自托管架构（runner、orchestrator、会话隔离）以及数据边界：代码和产物留在本地，对话内容仍发往 Anthropic。
