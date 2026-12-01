---
title: "dsh-superagent 设计文档 006：部署"
linkTitle: "superagent 部署"
date: 2026-10-31
originalTitle: "006 Deployment"
sourceUrl: "https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/006-deployment.md"
author: "DeepSeek（dsh-superagent 团队）"
publisher: "DeepSeek"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [运行环境, 安全]
products: [deepseek-harness]
updatedAt: "提交 8c32a9dc5d（2026-10-31）"
dateNote: "date 取该文件最后一次提交的日期（与仓库创建同日）。"
---

{{< source-info >}}

**收录说明**：dsh-superagent 仓库 docs/ 下设计文档系列（000–008）的第 006 篇。经 GitHub API 下载，原文存为 original.md；相对链接改为 GitHub 绝对地址，唯一的一级标题降为普通文本。待翻译。

**内容摘要**：006 Deployment 是安装、配置与运维指南：运行体包括专用的 `superagent` DeepSeek Harness profile、一个独立 GitHub 账号（GitHub App 不能充当智能体），以及可选的飞书 bot。前置条件含 Node.js 22.19+ 或 24+、git 2.32+、`gh` 2.48+，仅支持 github.com；安装用 `npm install -g @deepseek-ai/dsh@0.2.1-rc.3`。两个 preset 均以 `danger-full-access` 运行，账号 wrapper 只选凭据，不构成隔离。`scripts/dsh-superagent` 的 `status` 等命令有 0–3 四个退出码，另有本地 Management API、setup checks、升级步骤和故障排查表。

**保留理由**：提供 README 与 007 之外的实际部署步骤、权限边界的明确说明（danger-full-access、wrapper 不是隔离）和运维接口。
