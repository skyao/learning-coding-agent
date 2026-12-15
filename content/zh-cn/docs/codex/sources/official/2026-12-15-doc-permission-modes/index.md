---
title: "Codex 文档：权限模式"
linkTitle: "权限模式"
date: 2026-12-15
originalTitle: "Permissions"
sourceUrl: "https://learn.chatgpt.com/docs/permission-modes"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文中的 Illustration 行保留为文字说明，未配图。待翻译。

**内容摘要**：Permissions 控制 ChatGPT（桌面 app）和 Codex（CLI 或 IDE）如何处理编辑文件、运行命令和使用互联网等本地操作，所选模式设定 ChatGPT 可自主执行与需要复核的边界。原文建议多数工作从 Ask for approval 开始，它让 ChatGPT 在当前工作区内工作，在超出该边界前暂停。在 composer 下方的权限控件中选择 Approve for me，可将符合条件的审批请求发送到 automatic review；可用模式取决于 app 版本、执行环境、本地配置和组织要求，管理模式也可能限制 Ask for approval。权限机制由两项控制共同作用：sandbox 定义 ChatGPT 可访问的文件和网络资源，Approvals 决定 ChatGPT 何时暂停或发送请求到 automatic review；更换审查者不会扩大 sandbox，例如 Approve for me 与 Ask for approval 保持相同的工作区边界。在 ChatGPT 桌面 app 或 IDE 扩展中使用 composer 下方的权限控件，CLI 中输入 /permissions。

**保留理由**：该页是 Codex/ChatGPT 官方对权限模式、sandbox 与审批两项控制关系的说明，明确 Approve for me 不扩大沙箱边界。
