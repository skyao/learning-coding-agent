---
title: "文档：选择 Claude Code 沙箱环境"
linkTitle: "选择沙箱环境"
date: 2026-12-16
originalTitle: "Choose a sandbox environment"
sourceUrl: "https://code.claude.com/docs/en/sandbox-environments"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全, 运行环境]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code 的隔离方式从按命令限制的 sandboxed Bash tool、包裹整个 Claude Code 进程的 sandbox runtime，到 dev container、custom container、virtual machine 和 cloud sessions，文档按隔离范围、是否需要 Docker 和配置成本进行比较。sandboxed Bash tool 仅约束 Bash、PowerShell 和 Monitor 命令及其子进程，内置文件工具、MCP 服务器和命令 hooks 仍直接在主机运行，且不支持原生 Windows；sandbox runtime（@anthropic-ai/sandbox-runtime，beta research preview）用 Seatbelt 或 bubblewrap 隔离整个进程，默认禁止网络访问并把写入限制在内置路径，配置放在 ~/.srt-settings.json，通过 srt claude 启动。隔离与权限模式互补：--dangerously-skip-permissions 必须在容器、VM 或 sandbox runtime 中运行，Linux 和 macOS 下以 root 运行会被拒绝；auto mode 的分类器只是逐动作控制而不是隔离边界，仍建议叠加隔离。组织可通过托管设置强制内置 Bash 沙箱，dev container 依赖团队约定，自定义容器和 VM 则通过设备管理或软件白名单控制。

**保留理由**：对比各类沙箱与云端会话的隔离范围、依赖和配置方式，并说明与权限模式的配合及组织层强制手段，便于按威胁模型做选择。
