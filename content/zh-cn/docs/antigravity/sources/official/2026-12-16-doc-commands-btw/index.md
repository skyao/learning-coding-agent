---
title: "旁问命令（/btw）"
linkTitle: "旁问命令"
date: 2026-12-16
originalTitle: "Side question command (/btw)"
sourceUrl: "https://antigravity.google/docs/commands/btw/"
altUrls: ["https://antigravity.google/docs/commands/btw.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [上下文工程, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：文档介绍 /btw 命令：在 agent 继续执行主任务时提出快速问题，旁问可读取文件、搜索工作区并运行只读命令，但其问题和回答不会写入主对话。实现上 Antigravity 会创建以当前对话历史副本开头的新对话，并在指令上要求模型保持只读（除非用户明确要求，否则不改文件、不启动子 agent 或后台任务），同时沿用主对话的模型、权限、终端沙箱、MCP 服务器和管理员策略。Antigravity App（v2.32.0+）在侧边面板以 Side Question 标签页展示旁问，支持追问、审批工具调用、继续为新对话或删除；Antigravity CLI（v1.5.0+）在提示框上方显示 /btw 卡片，一次一个问题且不支持追问，需要审批的工具调用会被自动拒绝，并且不适用于 -p/--print 无头模式或远程 agent 会话。文档还列出 App 与 CLI 在答案位置、工具调用展示、后续问题与保留方式上的对照表，以及 CLI 卡片导航快捷键和 /copy btw 复制答案的用法。

**保留理由**：给出 /btw 旁问的行为规则（只读指令非独立沙箱、CLI 自动拒绝需审批调用、无头与远程会话限制）及 App 与 CLI 的逐项差异表。
