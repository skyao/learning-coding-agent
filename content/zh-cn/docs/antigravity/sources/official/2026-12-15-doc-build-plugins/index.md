---
title: "构建插件"
linkTitle: "构建插件"
date: 2026-12-15
originalTitle: "Build plugins"
sourceUrl: "https://antigravity.google/docs/build-plugins/"
altUrls: ["https://antigravity.google/docs/build-plugins.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：文档说明如何把 skills、MCP servers、自定义 agents/subagents、rules 与 lifecycle hooks 打包成带 `plugin.json` 的版本化插件目录：清单要求 `name` 为小写 kebab-case，`suggestedPrompts` 最多 3 条，插件内可用 `${PLUGIN_ROOT}` 与 `${PLUGIN_DATA}` 路径变量。插件用 `agy plugin validate`（支持 `--strict` 与 `--json`）校验、用 `agy plugin install` 本地安装，或通过合作方表单提交到 Antigravity Marketplace。文档还规定 MCP 的 OAuth 回调地址（本地与 Remote Agents 各一个）、`hooks.json` 的 `PreToolUse`/`PostToolUse`/`Stop` 等事件及命令须以退出码 0 输出 JSON（非零退出记录错误并忽略，fail open），并说明跨客户端 Agent Plugins 规范 1.0.0 与 1.1.0 的支持版本（App `v2.29.0+` / `v2.39.0+`，CLI `v1.5.9+`）以及 `auth.json` 重定向主机白名单规则。

**保留理由**：完整给出插件清单字段、组件规范、校验级别、多工具仓库处理、OAuth 回调差异和 Agent Plugins 兼容版本，是分析 Antigravity 扩展打包与分发机制的核心规范资料。
