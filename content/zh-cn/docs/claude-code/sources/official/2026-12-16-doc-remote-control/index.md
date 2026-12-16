---
title: "文档：用 Remote Control 从任意设备继续本地会话"
linkTitle: "Remote Control"
date: 2026-12-16
originalTitle: "Continue local sessions from any device with Remote Control"
sourceUrl: "https://code.claude.com/docs/en/remote-control"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态, 运行环境, 协作流程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Remote Control 将 claude.ai/code 或 Claude 的 iOS/Android 应用连接到本机运行的 Claude Code 会话，代码执行和文件系统访问始终留在本地，终端、浏览器和手机之间的消息、子代理和动态工作流进度保持同步。它要求 Pro、Max、Ultra、Team 或 Enterprise 订阅并支持 claude.ai 登录，不支持 API key，也不适用于 Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry 或 `ANTHROPIC_BASE_URL` 指向非 `api.anthropic.com` 的场景。可通过 `claude remote-control`（别名 `claude rc`）、`claude --remote-control` 或 `/remote-control` 在 CLI、VS Code 扩展和 Desktop 应用中启动，server 模式默认最多 32 个并发会话。文档还说明 Trusted Devices（18 小时内的最近登录或生物识别/passkey 确认）、移动端推送通知、停止服务器后约四小时内的会话恢复，以及网络中断、HTTP 403、命令限制等细节。

**保留理由**：系统说明 Remote Control 的本地执行与云端会话差异、订阅/认证/API 端点/特性开关等可用性条件、server 模式启动旗标与容量、Trusted Devices 规则和各类限制。
