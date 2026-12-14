---
title: "OpenCode 2.0"
linkTitle: "OpenCode 2.0"
date: 2026-10-12
originalTitle: "OpenCode 2.0"
sourceUrl: "https://anoma.ly/notes/opencode-2-0/"
altUrls: []
publisher: "Anomaly"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [发布, 扩展机制, 多智能体, 上下文工程]
products: [opencode]
---

{{< source-info >}}

**收录说明**：取自 Anomaly 团队官方笔记站 anoma.ly 的正文。该页把文字拆成逐词 span 排版，用脚本按词还原为文本，行内链接保留，装饰性图示与上标脚注未保留。

**内容摘要**：2.0 把原本只在高级用户手中使用的 client/server 模型变成默认形态：server 自动作为单个后台进程运行，TUI、Web 界面和桌面应用都连同一个进程，`@opencode/client` 可自动发现本地服务，也可用 `opencode api` 调用，或通过 `/pair`、`opencode pair` 开放给其他主机。API 从零重写，OpenCode 会调用自己的 API 做「把当前会话移入 git worktree」这类事，新客户端包提供 vanilla JavaScript 与 Effect 两套客户端。Code Mode 在 `@opencode/codemode` 中实现极简 JavaScript 解释器，把 MCP server 或 OpenAPI 端点转成脚本里可调用的函数，无需 Node.js VM 或 QuickJS，单次往返即可串联多个工具调用；2.0 中所有 MCP server 默认启用 codemode，因此可添加上千个而上下文膨胀很小。新增后台子 agent（主 agent 派出工作后继续）和后台 shell 命令（可异步调用、完成时通知，也可用快捷键把前台任务移到后台）；1.0 的插件系统被重做，几乎所有 2.0 功能都以内部插件实现，共 80+ 个，TUI 插件从实验转为稳定，所有内容支持热重载。

**保留理由**：记录 2.0 的架构级改动（单后台服务、Code Mode 把 MCP 与 OpenAPI 转成脚本函数、后台子 agent 与后台 shell）及破坏性变更清单，是判断 harness 取舍与演进方向的直接依据。

---
