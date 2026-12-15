---
title: "Codex 文档：在 Linear 中使用 Codex"
linkTitle: "Linear 集成"
date: 2026-12-15
originalTitle: "Use Codex in Linear"
sourceUrl: "https://learn.chatgpt.com/docs/third-party/linear"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程, 多智能体, 扩展机制]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文中的插图位置保留为文字说明行（Illustration: ...），未含图片文件；保留了用于定位 Linear MCP 小节的 HTML 锚点 connect-linear-for-local-tasks-mcp。待翻译。

**内容摘要**：文档说明在 Linear 中使用 Codex 从 issue 委托工作：把 issue 分配给 Codex 或在评论中提及 @Codex，Codex 会创建一个 cloud chat 并回复进度和结果。Codex in Linear 在付费套餐上可用；Enterprise 套餐需管理员在工作区设置中开启 Codex cloud chats，并在连接器设置中启用 Codex for Linear。设置包括连接 GitHub 并创建环境、安装 Codex for Linear、通过评论中的 @Codex 关联 Linear 账号，之后可用分配 issue、@Codex 评论或 Triage 规则自动分配来委托工作，其中 triage 规则使用 issue 创建者的账号运行 chat。文档解释 Codex 如何根据 issue 上下文选择环境和仓库，以及通过 Activity 或 chat 链接跟踪进度。数据与隐私部分说明 Codex 接收 issue 内容并遵循 OpenAI 的相关政策，结尾还介绍在 ChatGPT 桌面应用、Codex CLI 或 IDE 扩展中配置 Linear MCP 服务器的方法。

**保留理由**：这是 Codex 接入 Linear 的官方说明，包含 issue 委托、triage 自动分配、环境选择规则和 Linear MCP 配置，是已收资料没有的第三方任务管理集成细节。
