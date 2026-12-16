---
title: "云 Agent 能力（Capabilities）"
linkTitle: "云 Agent 能力"
date: 2026-12-16
originalTitle: "Capabilities"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/capabilities"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, 运行环境, 安全, 开放与价格]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：每个云 agent 在带完整桌面环境的独立隔离 VM 中运行，可用鼠标键盘控制桌面和浏览器；自托管机器需以 `--computer-use` 启动 worker，macOS 和 x64 Windows worker 使用 Cursor Computer Use 辅助应用，Linux worker 使用 X11 显示。Agent 生成截图、视频和日志引用等 artifacts 并附加到 PR，开启 **Post artifacts to GitHub** 后会嵌入 GitHub PR 描述；由于 GitHub 图片代理要求公共 URL，PR 描述中的 artifacts 使用无需认证的长不可猜 URL。MCP 支持 HTTP 和 stdio 传输，不支持 SSE 与 `mcp-remote`；`env`、`headers`、`CLIENT_SECRET` 等敏感字段加密静态存储且保存后不可读回，HTTP 配置不进入 VM 环境，stdio 服务器在 VM 内运行，OAuth 按用户生效。内置 Grok Build Cloud MCP 提供 `run-info`、`environment-info`、`get-events`、`list-cloud-agents`、`batch-fetch-details` 等诊断工具，管理员可访问团队内其有权限仓库的运行，非管理员只能查看自己的运行和转录。订阅可等待 GitHub、Slack、Linear 或定时器事件并以跟进消息唤醒同一会话，单次订阅最长 180 天且服务账号拥有的 agent 不提供订阅工具；云 agent 还会自动修复其创建的 PR 中的 GitHub Actions CI 失败，在人工推送新提交、收到跟进消息、基础提交同样失败或已有 10 次 CI 失败跟进时跳过，该功能仅 Teams 和 Enterprise 方案提供。

**保留理由**：记录云 agent 的桌面控制、artifacts、MCP 配置与加密、内置诊断 MCP 权限、事件订阅限制和 CI 自动修复的触发与跳过条件。
