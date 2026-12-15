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
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文中的 Illustration 行保留为文字说明，未配图。已翻译。

**内容摘要**：Permissions 控制 ChatGPT（桌面 app）和 Codex（CLI 或 IDE）如何处理编辑文件、运行命令和使用互联网等本地操作，所选模式设定 ChatGPT 可自主执行与需要复核的边界。原文建议多数工作从 Ask for approval 开始，它让 ChatGPT 在当前工作区内工作，在超出该边界前暂停。在 composer 下方的权限控件中选择 Approve for me，可将符合条件的审批请求发送到 automatic review；可用模式取决于 app 版本、执行环境、本地配置和组织要求，管理模式也可能限制 Ask for approval。权限机制由两项控制共同作用：sandbox 定义 ChatGPT 可访问的文件和网络资源，Approvals 决定 ChatGPT 何时暂停或发送请求到 automatic review；更换审查者不会扩大 sandbox，例如 Approve for me 与 Ask for approval 保持相同的工作区边界。在 ChatGPT 桌面 app 或 IDE 扩展中使用 composer 下方的权限控件，CLI 中输入 /permissions。

**保留理由**：该页是 Codex/ChatGPT 官方对权限模式、sandbox 与审批两项控制关系的说明，明确 Approve for me 不扩大沙箱边界。

---

权限

## 权限模式

权限控制 ChatGPT（桌面 app 中）和 Codex（CLI 或 IDE 中）如何处理本地操作，例如编辑文件、运行命令和使用互联网。你选择的模式设定了边界：ChatGPT 能自主做什么，以及什么需要复核。

对大多数工作，从**请求批准（Ask for approval）**开始。它让 ChatGPT 在当前工作区内工作，并在超出该边界之前暂停。

## 选择模式

打开输入框（composer）下方的权限控件，选择**代我批准（Approve for me）**，将符合条件的审批请求发送到自动评审（automatic review）。请检查当前对话所选中的模式；某个模式可用并不意味着它已被选中。

> 示意图：交互式权限模式示例，初始显示已选中「代我批准（Approve for me）」并启用「完全访问（Full access）」。

可用模式取决于你的 app 版本、执行环境、本地配置以及你所在组织的要求。当某个模式不可用时，它可能被禁用或省略。托管要求（Managed requirements）也可能限制**请求批准**。

如果**代我批准**缺失或被禁用，见[权限故障排查](https://learn.chatgpt.com/docs/reference/troubleshooting#approve-for-me-is-missing-or-disabled)。

## 权限如何工作

两项控制共同起作用：

- **沙箱（sandbox）**定义 ChatGPT 可以访问哪些文件和网络资源。
- **审批（Approvals）**决定 ChatGPT 何时在操作前暂停，或何时将请求发送到自动评审。

更换审查请求的主体不会扩大沙箱。例如，**代我批准**与**请求批准**保持相同的工作区边界；它会将跨越该边界的请求发送到自动评审。

在 ChatGPT 桌面 app 或 IDE 扩展中，使用输入框下方的权限控件。

在 CLI 中，输入 `/permissions`。技术细节见[沙箱](https://learn.chatgpt.com/docs/sandboxing)、[自动评审](https://learn.chatgpt.com/docs/sandboxing/auto-review)或[权限配置文件](https://learn.chatgpt.com/docs/permissions)。
