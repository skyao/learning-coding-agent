---
title: "构建安全有效的沙箱，让 Codex 在 Windows 上可用"
linkTitle: "Windows 沙箱工程"
date: 2026-05-13
originalTitle: "Building a safe, effective sandbox to enable Codex on Windows"
sourceUrl: "https://openai.com/index/building-codex-windows-sandbox/"
author: "David Wiesen"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [安全, 运行环境]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。待翻译。

**内容摘要**：作者 2025 年 9 月加入 Codex 工程团队时，Codex for Windows 没有沙箱，用户只能在几乎每条命令都审批与 Full Access 之间二选一。文章评估了 AppContainer、Windows Sandbox 和 Mandatory Integrity Control 三种现有 Windows 机制，认为都不合适。第一版原型是无需提权的 unelevated sandbox，用合成 SID 和 write-restricted token 限制写入，网络则靠环境变量覆盖，只是建议性的，较弱。最终的 elevated sandbox 在设置阶段需要管理员权限，创建 CodexSandboxOffline 与 CodexSandboxOnline 两个本地用户、配置防火墙规则，并由 codex-windows-sandbox-setup.exe 和 codex-command-runner.exe 等独立二进制完成，最终架构为四层。

**保留理由**：官方对 Windows 沙箱设计取舍与迭代过程的一手工程说明，记录了为什么放弃无提权方案，与后来向 MXC 迁移的文章构成前后对照。
