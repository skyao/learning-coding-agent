---
title: "无头模式"
linkTitle: "CLI 无头模式"
date: 2026-12-14
originalTitle: "Headless mode"
sourceUrl: "https://antigravity.google/docs/cli/headless/"
altUrls: ["https://antigravity.google/docs/cli/headless.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [产品形态, 协作流程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：无头模式（print mode）通过 `-p`（别名 `--print`、`--prompt`）向智能体发送单个提示，输出响应后退出，响应走 `stdout`、诊断信息走 `stderr`。`--output-format` 支持 `text`、`json`、`stream-json`（NDJSON 的 `init`、`step_update`、`result` 事件），并可用 `--json-schema` 约束结构化输出。它支持用 `--continue`/`--conversation` 恢复上下文，也可用 `--input-format stream-json`（须配 `--output-format stream-json`）在单个进程中持续从 `stdin` 接收多轮提示。默认无交互审批，无法获得的审批会被软拒绝并继续运行，可用 `permissions.allow` 规则或 `--dangerously-skip-permissions` 预先授权，未知 `--model` 会以退出码 1 失败而非回退。

**保留理由**：提供了完整的输出格式字段、流式事件协议、stdin 多轮输入的校验与退出码规则，以及 CI 场景的权限、超时和模型固定语义。

---
