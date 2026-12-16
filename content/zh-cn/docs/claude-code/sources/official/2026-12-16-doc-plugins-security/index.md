---
title: "文档：插件安全与信任"
linkTitle: "插件安全"
date: 2026-12-16
originalTitle: "Plugin security and trust"
sourceUrl: "https://code.claude.com/docs/en/plugins/security"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [安全, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文档指出安装的 Claude Code 插件可以以用户权限在机器上执行任意代码，且安装插件即启用，除非 manifest 或 marketplace 条目设置 `defaultEnabled: false`。插件可通过 hooks、monitors、mods、MCP/LSP 服务器和 `bin/` 目录运行代码，而 Claude Code 的权限规则与沙箱只覆盖 Claude 发起的工具调用，命令 hook、monitor、MCP/LSP 进程等运行在沙箱之外。marketplace 分为 official、community 和 third-party 三层，官方名称如 `claude-plugins-official`，community 为 `claude-community`、`claude-plugins-community` 和 `healthcare`。文档给出安装前审查步骤：用 `claude plugin marketplace list` 查来源、在 `/plugin` 详情页查看 **Will install**、阅读插件源码中的 `hooks/hooks.json`、`.mcp.json` 和 `bin/`，以及用 `claude plugin details` 打印组件清单。还说明如何卸载不再信任的插件、Claude Code 拒绝不可信来源或完整性校验失败的规则、组织级 managed settings 控制项及遥测中插件名称的记录方式。

**保留理由**：明确插件的信任边界：哪些插件代码在沙箱外以用户权限运行、marketplace 三档命名与来源校验、安装前审查与卸载清理步骤，以及组织控制和遥测脱敏规则。
