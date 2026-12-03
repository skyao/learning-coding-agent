---
title: "配置沙箱化的 Bash 工具"
linkTitle: "Bash 沙箱"
date: 2026-12-02
originalTitle: "Configure the sandboxed Bash tool"
sourceUrl: "https://code.claude.com/docs/en/sandboxing"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [安全, 运行环境]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。待翻译。

**内容摘要**：Bash 沙箱是操作系统在 Claude 运行的 shell 命令外围强制执行的边界，适用于 Bash、PowerShell 和 Monitor 命令及其子进程，默认关闭，通过 `/sandbox` 或 `sandbox.enabled` 开启。它在 macOS 上使用 Seatbelt，在 Linux 和 WSL2 上使用 bubblewrap，原生 Windows 不支持；底层是开源包 `@anthropic-ai/sandbox-runtime`。默认可写范围是工作目录、临时目录和已添加目录，读取范围是机器上的大部分位置，网络没有直接出口，需经本机代理按允许域名放行，允许域名初始为空。Read、Edit、WebFetch 等文件和网络工具、hooks 与本地 MCP 服务器运行在沙箱之外；命令在沙箱内失败时 Claude 可请求不加沙箱重试，由权限模式决定如何批准。沙箱有 auto-allow 与常规权限两种模式，管理员可用托管设置强制启用沙箱并禁用重试。

**保留理由**：详细描述沙箱的实现原语、文件与网络隔离默认值、不受沙箱约束的组件和 unsandboxed 重试机制，是研究运行环境隔离与权限分层的主要资料。
