---
title: "钩子（Hooks）"
linkTitle: "钩子（Hooks）"
date: 2026-12-14
originalTitle: "Hooks"
sourceUrl: "https://antigravity.google/docs/hooks/"
altUrls: ["https://antigravity.google/docs/hooks.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：钩子在执行循环的特定节点运行自定义脚本或 shell 命令，配置在 `.agents/hooks.json`、`~/.gemini/config/hooks.json` 或插件的 `hooks.json` 中。支持 `SessionStart`、`PreToolUse`、`PostToolUse`、`PreInvocation`、`PostInvocation`、`Stop` 六类事件，处理器当前仅支持 `command` 类型，超时默认 30 秒。钩子通过 stdin 接收 camelCase JSON、向 stdout 返回 JSON，`PreToolUse` 可用 `decision` 控制放行、自动批准、拒绝、询问等，`PostToolUse` 可用 `overwriteResult` 替换输出。用户与工作区钩子执行失败时按 fail open 处理，企业管理员配置的 `PreToolUse` 保持 fail closed，安全门应自行以退出码 0 输出 `{"decision": "deny"}`。

**保留理由**：给出六类事件与 matcher 正则匹配规则、命令处理器超时与失败语义、权限决策取值，以及各事件完整的 stdin/stdout 字段契约和版本引入说明。

---
