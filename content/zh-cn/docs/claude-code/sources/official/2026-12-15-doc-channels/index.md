---
title: "文档：用 channels 把事件推入运行中的会话"
linkTitle: "Channels 通道"
date: 2026-12-15
originalTitle: "Push events into a running session with channels"
sourceUrl: "https://code.claude.com/docs/en/channels"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 协作流程, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：channel 是一个 MCP server，把消息、告警和 webhook 从外部推入正在运行的 Claude Code 会话，使 Claude 在用户不在终端时也能响应；研究预览阶段内置 Telegram、Discord 和 iMessage 插件，事件只在会话打开时到达，可通过同一 channel 双向回复。channel 以插件安装并用 --channels 启用（如 claude --channels plugin:telegram@claude-plugins-official），需要 claude.ai 或 Console API key 认证并保持 feature-flag fetching 开启，不支持 Amazon Bedrock、Google Cloud's Agent Platform 或 Microsoft Foundry。fakechat 是无需认证的 localhost 演示 channel，安装后以 --channels 启动并在 http://localhost:8787 推送消息；Telegram、Discord 和 iMessage 插件按发送者白名单检查私信，Telegram 和 Discord 通过配对码将发送者 ID 加入白名单，iMessage 给自己发消息会绕过访问控制。Team 和 Enterprise 的 claude.ai 组织默认阻止 channels，需 Owner 在 Organization settings > Claude Code > Channels 或管理设置中把 channelsEnabled 设为 true，也可用 allowedChannelPlugins 替换 Anthropic 维护的可注册插件名单；Pro、Max 和 Ultra 计划无需 channelsEnabled，可逐会话用 --channels 启用。

**保留理由**：说明 channels 的用途、Telegram/Discord/iMessage 与 fakechat 的安装配置步骤、--channels 启用方式、安全白名单、企业管控和研究预览限制。
