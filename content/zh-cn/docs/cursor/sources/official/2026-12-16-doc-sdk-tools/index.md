---
title: "工具定义（defineTool）"
linkTitle: "工具定义"
date: 2026-12-16
originalTitle: "Tools"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/reference/tools"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, Agent 循环]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：`bot/tools/` 下的每个文件定义一个工具，文件名即模型看到的名称；`execution` 默认 `"server"`，在服务宿主进程内执行，设为 `"agent"` 则把脚本复制到工作区运行。工具可声明 `outputSchema`（只向 MCP 客户端广告，不校验结果）、`effect`（"read"、"write"、"idempotent" 或输入谓词）与 `dryRunResult`，未声明 effect 的工具视为 write。读或幂等调用遇到瞬时错误时，Agent SDK 最多重试 3 次；写工具和未声明 effect 的工具只运行一次，MCP 工具在标注只读或同时设置 `idempotentHint: true` 与显式 `destructiveHint` 时也会重试。`timeArgs` 在带 `asOf` 的会话中要求指定参数为不晚于冻结时刻、带时区的绝对 ISO-8601 时刻。服务端工具可经 HTTP `POST /<slug>/v1/tools/<name>`、CLI `agent-sdk tool call` 或 `callTool()` 不经模型轮次直接调用，并受 `tools` 白名单约束。

**保留理由**：记录工具的执行位置、返回与结构化输出契约、dry-run 效果声明、重试规则、asOf 时间参数约束和直接调用接口。
