---
title: "Pi 文档：在隔离环境中运行 Pi"
linkTitle: "隔离环境"
date: 2026-09-22
originalTitle: "Run Pi in an isolated environment"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/containerization.md"
altUrls: ["https://docs.pi.dev/latest/containerization"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [运行环境, 安全]
products: [pi]
updatedAt: "提交 25cc5c7bf4（2026-09-22）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/containerization.md；文档站 docs.pi.dev/latest/containerization 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。待翻译。

**内容摘要**：官方文档列出 4 种隔离方式：plain Docker、Docker Sandboxes、OpenShell 和 Gondolin 扩展，并比较 Pi 运行位置、隔离范围和凭据处理。前三种把整个 Pi 进程（含内置工具、`!` 命令和扩展）放进隔离环境；Gondolin 是本地 Linux micro-VM，Pi 留在主机，仅把内置工具和 `!` 命令路由进 VM，且命令会继承主机环境变量，不能当作凭据边界。文档给出 Dockerfile（node:24-bookworm-slim）、`docker run`、`sbx`、`openshell` 等命令，并提醒挂载 `~/.pi/agent`、可写挂载、环境变量和网络都会暴露资源。Gondolin 需要 Node.js 23.6 以上与 QEMU。

**保留理由**：说明官方给出的隔离做法及各自的边界（含凭据暴露与扩展仍在主机运行的限制），可与"安全运行 Pi"文档配合。
