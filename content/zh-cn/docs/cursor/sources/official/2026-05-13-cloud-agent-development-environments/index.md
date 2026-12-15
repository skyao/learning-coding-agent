---
title: "云 Agent 的开发环境配置"
linkTitle: "云 Agent 开发环境"
date: 2026-05-13
originalTitle: "Development environments for your cloud agents"
sourceUrl: "https://cursor.com/blog/cloud-agent-development-environments"
author: "Samantha Whitmore, David Wetterau & Nick Bradford"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 功能更新, 安全]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。页面中的 Mux 演示视频在原文对应位置改写为占位行（[视频：…](https://stream.mux.com/<id>.m3u8)）。

**内容摘要**：Cursor 为云 agent 推出开发环境配置工具：云 agent 和 automations 现支持 multi-repo 环境，可在一个环境中配置多个仓库并跨会话复用。环境支持基于 Dockerfile 的配置即代码，新增 build secrets（仅在构建步骤可用、不传入运行中的 agent 环境），并升级 layer caching，命中缓存的构建快 70%；Cursor 还可自动检查仓库并生成 Dockerfile，该功能处于 private beta，将在未来几周向 Enterprise 团队推出。环境具备版本历史与回滚（管理员可限制回滚权限）和审计日志，egress 与 secrets 可按开发环境粒度隔离。环境配置失败时 Cursor 会回退到 base image 并给出警告，保证云 agent 继续运行。

**保留理由**：记录云 agent 多仓库环境、Dockerfile 配置即代码、构建缓存与按环境隔离的治理控制。

---
