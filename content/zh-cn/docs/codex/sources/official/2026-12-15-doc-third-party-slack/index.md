---
title: "Codex 文档：在 Slack 中使用 ChatGPT"
linkTitle: "Slack 集成"
date: 2026-12-15
originalTitle: "Use ChatGPT in Slack"
sourceUrl: "https://learn.chatgpt.com/docs/third-party/slack"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [协作流程, 产品形态, 安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文正文保留了三个 HTML 锚点（start-a-task、start-a-chat、enterprise-data-controls）和一段纯文本示例，无图片文件。待翻译。

**内容摘要**：文档说明在 Slack 频道中提及 @ChatGPT 即可发起请求；若工作区启用了 Cloud delegation，ChatGPT 可以把仓库工作交给单独的 Codex Cloud 任务，并把结果返回线程。工作区管理员负责 Slack 应用的部署，Cloud delegation 需要工作区内有已发布并共享的环境，启用 Codex Cloud 基于角色的访问控制时部署的服务账号和用户账号都需要 Codex Cloud 访问权限。文档介绍账号连接、在同一线程中继续请求、环境与仓库选择、审批卡片和结果返回，以及 Follow along 和 Cancel 控件。数据与隐私部分说明发到频道的结果可被有频道访问权限的人看到，私密审批卡片不会使频道回复变为私密；Tips and troubleshooting 列出无响应、环境不可用、任务无法启动等情形的处理方式。文档还指出如果之前使用 @Codex，管理员启用 ChatGPT 应用后应改用 @ChatGPT。

**保留理由**：这是 Codex 接入 Slack 的官方说明，记录了通过 Slack 线程把仓库工作委托给 Codex Cloud 的前提条件、环境选择和审批交互，是已收资料中没有的团队协作渠道细节。
