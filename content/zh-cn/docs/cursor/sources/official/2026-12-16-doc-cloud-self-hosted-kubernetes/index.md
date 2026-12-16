---
title: "在 Kubernetes 上部署 pools（operator，已弃用）"
linkTitle: "K8s 部署 pools"
date: 2026-12-16
originalTitle: "Deploy pools on Kubernetes (operator, deprecated)"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/kubernetes"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：页面记录已弃用的 Grok Build Kubernetes operator、`WorkerDeployment` CRD 和 `worker-set-controller` Helm chart，并建议新部署改用 `anysphere/k8s-workers` Helm 示例。operator 路径要求 Kubernetes v1.24+、helm v3 和 Enterprise 计划，集群需能出站 HTTPS 访问列出的 `cursor.sh` 域名、`downloads.cursor.com` 和 S3 地址。控制器通过标签绑定的 Kubernetes secret 鉴权，将服务账号 API key 换成短期 token 挂载到 `/var/run/cursor/token`，chart 默认监听所有命名空间，可设 `rbac.singleNamespace=true` 仅在发布命名空间运行。worker 以 `--pool`、`--idle-release-timeout 600` 和 `--auth-token-file` 启动，扩缩容依据 `readyReplicas`，滚动更新和缩容都不会终止忙碌的 worker；健康检查通过 `--management-addr` 暴露 `/readyz` 和 `/healthz`。

**保留理由**：记录了已弃用 operator 的安装前置条件、鉴权挂载、扩缩容与滚动更新以及健康检查机制。
