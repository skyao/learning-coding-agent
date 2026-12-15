---
title: "在自有基础设施中运行云 Agent"
linkTitle: "自托管云 Agent"
date: 2026-03-25
originalTitle: "Run cloud agents in your own infrastructure"
sourceUrl: "https://cursor.com/blog/self-hosted-cloud-agents"
author: "Katia Bazzi"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 发布, 安全]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 将 self-hosted cloud agents 正式 GA，代码库、工具执行与构建产物留在自有网络内，Cursor 负责编排、模型接入与界面体验。架构上 worker 通过 HTTPS 出站连接 Cursor 云端，无需入站端口、防火墙改动或 VPN；Cursor agent harness 负责推理与规划，把工具调用发给 worker 在本机执行并返回结果。每个 agent 会话有独立 worker，用 `agent worker start` 启动，可长驻或单次使用；大规模场景提供 Helm chart 和 Kubernetes operator，通过 `WorkerDeployment` 资源管理池大小、滚动更新与生命周期，非 K8s 环境可用 fleet management API 监控利用率与做自动扩缩。功能上保留隔离远程环境、多模型（Composer 2 或 frontier model）、plugins（skills、MCPs、subagents、rules、hooks）和团队权限，未来将支持演示产物、远程桌面接管与 automations。

**保留理由**：提供自托管云 agent 的出站 worker 架构、启动命令与 Kubernetes 扩展方式，以及企业安全隔离边界。

---
