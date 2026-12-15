---
title: "Codex 文档：智能体审批与安全"
linkTitle: "审批与安全"
date: 2026-12-04
originalTitle: "Agent approvals & security"
sourceUrl: "https://learn.chatgpt.com/docs/agent-approvals-security"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全, 运行环境]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：把 ChatGPT Work 改为 ChatGPT，包括 untrusted 策略迁移说明、安全监控面和网络隔离段落中的客户端名称；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：默认情况下 agent 运行时网络访问关闭；本地由操作系统强制执行的沙箱限制可触及范围（通常是当前工作区），再加上审批策略决定何时必须停下来询问用户。页面说明 `approval_policy = "untrusted"` 已停用并给出迁移方式，Auto 预设为 `--sandbox workspace-write --ask-for-approval on-request`，默认可写根目录下的 `.git`、`.agents`、`.codex`、`.aws` 保持只读。网络通过 `network_proxy` 的域名规则控制（allowlist 优先，`deny` 总是胜过 `allow`），`approvals_reviewer = "auto_review"` 可让 reviewer agent 先审查需审批的动作。操作系统层面 macOS 用 Seatbelt，Linux 默认用 `bwrap` 加 `seccomp`，并提到 Dev Containers 用法、GPT-6 Astra 的异步安全监控，以及默认关闭的 OpenTelemetry 导出。

**保留理由**：官方对 Codex 沙箱、审批策略、网络代理和自动审批审查的完整配置说明，是安全与运行环境两个维度的一手依据。
