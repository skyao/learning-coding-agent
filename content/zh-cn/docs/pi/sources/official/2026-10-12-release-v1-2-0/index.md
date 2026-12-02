---
title: "Pi 1.2.0 版本说明"
linkTitle: "1.2.0 版本说明"
date: 2026-10-12
originalTitle: "v1.2.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.2.0"
altUrls: ["https://pi.dev/changelog/releases/1.2.0"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [功能更新]
products: [pi]
dateNote: "date 取 GitHub Release 的发布时间（UTC）。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.2.0 的说明正文；pi.dev/changelog 同版本页内容相同。原文存为 original.md。待翻译。

**内容摘要**：v1.2.0 的新功能有：OpenRouter 按密钥列出可用模型（含该密钥的上下文大小、最大输出与价格，并可离线使用）、为 `settings.json`、`models.json`、键位与主题发布配置 schema（`https://pi.dev/schemas/*.schema.json`）、`PI_CLIPBOARD_OSC52=1` 用 OSC 52 把复制内容送到远程客户端剪贴板、codemode 工具声明以 `@` 标签展示整数、范围、默认值等输入约束，以及 `before_agent_start` 对 `pi.sendMessage(..., { triggerTurn: true })` 触发的运行也生效。破坏性变更有四项：主题 schema 迁到 `theme.schema.json` 且启动时即校验，需更新引用、把可复用颜色放入 `vars` 并移除不支持的元数据；`BeforeAgentStartEvent` 变为按 `messageType` 区分的联合类型，只处理用户提示的处理器须检查 `event.messageType === "user"`；运行启动期间会话视为忙碌，`ctx.isIdle()` 为 false，`pi.sendUserMessage()` 需要 `deliverAs`；`pi mcp list --json` 改为报告 `resources: true`。另有工具定义新增 `reachesTools`、命名空间新增 `aliases`，`serializeConversation()` 不再包含 thinking 块以避免摘要请求超出上下文，修复了额外系统提示段在首次工具调用后被移除而两次破坏 prompt cache 的问题，以及 `-p` 模式遇到输出被截断时退出码改为 1。

**保留理由**：展示扩展事件生命周期与并发语义的破坏性调整、工具间可达性声明、compaction 序列化策略以及 prompt cache 稳定性修复。
