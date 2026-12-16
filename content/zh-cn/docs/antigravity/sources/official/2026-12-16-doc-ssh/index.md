---
title: "通过 SSH 连接"
linkTitle: "通过 SSH 连接"
date: 2026-12-16
originalTitle: "Connect over SSH"
sourceUrl: "https://antigravity.google/docs/ssh/"
altUrls: ["https://antigravity.google/docs/ssh.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity App 通过 OpenSSH 连接远程 Linux 主机并在独立窗口中运行的方式。本地需 Antigravity App v2.33.0+ 与 OpenSSH，远端需 64 位 Linux（x86_64 或 arm64）和 glibc 2.26+（如 Ubuntu 18.04+、Debian 10+、RHEL 8+），不支持 macOS、Windows 和 musl Linux，并要求开启 AllowTcpForwarding 及可写可执行的 $HOME。连接后项目、agent、Git worktrees、终端沙箱、权限、技能、规则、hooks、MCP 服务器和插件均在主机上运行，服务器目录为 ~/.antigravity-hub-server/，agent 数据在 ~/.gemini/；关闭窗口、重启或更新 App、休眠断网后远端 agent 仍继续运行，可自动重连。文档比较了 Connect over SSH、Remote Control 和 Remote Agents 三种远程方式，说明 SSH 窗口与本地窗口在侧栏浏览器、/browser、语音与本地文件操作上的差异，并给出 OpenSSH 配置覆写细节以及 INVALID_DESTINATION、AUTH_FAILED、FORWARDING_PROHIBITED 等错误码的排查表。

**保留理由**：提供 SSH 远程连接的版本与系统要求、服务端目录与环境加载规则、窗口与隧道生命周期对照表、OpenSSH 覆写项及完整错误码排查表。
