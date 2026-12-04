---
title: "Codex 文档：沙箱：Auto-review（自动审批评审）"
linkTitle: "Auto-review"
date: 2026-12-04
originalTitle: "Auto-review"
sourceUrl: "https://learn.chatgpt.com/docs/sandboxing/auto-review"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [安全, Agent 循环]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：Auto-review 把符合条件的审批请求交给单独的 reviewer agent，由它决定动作能否继续，仅在审批为交互式时生效（`approval_policy = "on-request"`）。桌面应用中选择 **Approve for me**，CLI 中设置 `approvals_reviewer = "auto_review"`。触发场景包括请求提权的 shell 调用、匹配 `decision = "prompt"` 规则的命令、需审批的网络请求、可写根目录之外的文件编辑和需审批的 MCP 或 app 工具调用；它设计为拦截向不受信目标发送私密数据、探测凭据、削弱安全设置、破坏性操作。reviewer 只看到精简的转录和具体审批请求，看不到隐藏的推理；多数模型下 CLI 在连续 3 次拒绝或最近 50 次评审中 10 次拒绝后中断回合，`/approve` 可对最近拒绝的动作放行一次重试。页面强调它不是确定性的安全保证，并给出授权网络安全工作的 `config.toml` 与 `requirements.toml` 示例。

**保留理由**：官方对自动审批 reviewer 机制的一手说明，含触发条件、拒绝处理、可见信息与局限，是其他篇没有的安全设计细节。
