---
title: "Hooks"
linkTitle: "Hooks"
date: 2026-12-13
originalTitle: "Agents Window hooks"
sourceUrl: "https://docs.grok.com/build/agents-window/hooks"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [扩展机制, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Hooks 让用户用自定义脚本观察并控制 agent 循环：在 `.cursor/hooks.json` 或 `~/.cursor/hooks.json` 里以 `"version": 1` 配置，hook 是被启动的子进程，双方经 stdio 交换 JSON。事件覆盖会话开始与结束、工具调用前后、子 agent、shell 与 MCP 执行、文件读取与编辑、提交提示、压缩（`preCompact`）与停止等阶段，另有 Tab 补全与工作区打开事件。执行类型分 command（默认）与 prompt（用 LLM 判断）；command hook 退出码 2 表示拒绝（等同 deny），其他退出码默认放行，除非 `failClosed` 为 `true`。多来源配置全部运行并合并，`deny` 优先于 `ask`、`ask` 优先于 `allow`；Cloud Agents 只运行仓库内的 command 类 hook。

**保留理由**：给出 hook 生命周期的完整事件表、退出码与 fail-open/fail-closed 语义、多源合并与 matcher 过滤规则，是研究 harness 如何在工具调用前后插入策略与审计点的核心参考。
