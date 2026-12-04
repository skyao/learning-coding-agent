---
title: "深入 Codex 沙箱"
linkTitle: "深入 Codex 沙箱"
date: 2026-11-18
originalTitle: "Inside the Codex sandbox"
sourceUrl: "https://openai.com/index/inside-the-codex-sandbox/"
author: "Michael Bolin"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [安全, 运行环境, Agent 循环, 扩展机制]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面中带行号的代码查看器先还原为普通代码块再抽取。待翻译。

**内容摘要**：Michael Bolin 说明 Codex 如何在用户机器上运行命令并让用户控制文件系统和网络限制，这属于 OpenAI 纵深防御做法的一部分。内置 :workspace 权限配置允许在工作区写入但保持 .git 和 .codex 只读，允许广泛读取，并默认禁用网络；文中也指出这仍有局限，例如恶意代码可能被注入 node_modules。Codex 不采用虚拟机或容器，而是用各平台的沙箱机制约束用户现有环境中的命令，并通过统一 API 暴露，harness 以此执行 exec_command 工具调用。文章介绍了在 config.toml 的 [permissions] 下定义权限配置、分层配置与 managed requirements、codex sandbox 命令和给 MCP server 套沙箱的示例，以及共享的 codex-network-proxy（HTTP 和 SOCKS5）。实现部分分述 macOS 的 Seatbelt（sandbox-exec）、Linux 的 bubblewrap 加 seccomp-bpf，以及 Windows 正在迁移到 Microsoft 的 MXC 库，以解决需要管理员权限、ACL 操作慢和主机持久状态等问题。

**保留理由**：官方对当前 Codex 沙箱设计、配置与跨平台实现的最完整说明，并交代了 Windows 沙箱改用 MXC 的最新方向。
