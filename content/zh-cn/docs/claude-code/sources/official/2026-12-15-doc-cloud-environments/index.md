---
title: "文档：配置云环境"
linkTitle: "配置云环境"
date: 2026-12-15
originalTitle: "Configure cloud environments"
sourceUrl: "https://code.claude.com/docs/en/cloud-environments"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：云环境用于配置云会话的网络访问、环境变量、网络密钥和启动前运行的 setup script，适用于 Pro、Max、Ultra、Team 以及包含 Claude Code 席位的 Enterprise 用户，并在 Desktop、移动端、claude.ai/code、`claude --cloud`、云定时任务和 Claude Tag 等入口通用。新建环境默认采用 Limited 网络访问并勾选 Allow package managers，另有 None 和 Full 两级；网络密钥保存在会话 VM 之外，由 Anthropic agent 代理按允许的主机附加到请求，限 Pro、Max、Ultra、Team 和 Enterprise 使用。Anthropic 托管会话使用全新的 Ubuntu 24.04 x86_64 VM，预装常见工具链，资源上限约为 4 vCPU、16 GB 内存、30 GB 磁盘，前台命令默认等待 2 分钟、最长 10 分钟，SessionStart hook 默认 600 秒超时。setup script 以 root 运行，需退出码为 0 并在约五分钟内完成，才能生成环境缓存；缓存是文件系统快照，约两天后过期，不保留运行中的进程。所有 GitHub 操作经专门的 GitHub 代理，其他出站流量经安全代理；原文还列出了默认允许域名。

**保留理由**：说明云环境的配置方式、网络访问与密钥隔离、托管 VM 的预装工具和资源/时间限制、setup script 与缓存机制。
