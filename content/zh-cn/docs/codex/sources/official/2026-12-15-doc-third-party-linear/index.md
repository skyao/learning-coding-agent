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
translation: 已翻译
collectedAt: 2026-12-15
tags: [协作流程, 多智能体, 扩展机制]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文中的插图位置保留为文字说明行（Illustration: ...），未含图片文件；保留了用于定位 Linear MCP 小节的 HTML 锚点 connect-linear-for-local-tasks-mcp。已翻译。

**内容摘要**：文档说明在 Linear 中使用 Codex 从 issue 委托工作：把 issue 分配给 Codex 或在评论中提及 @Codex，Codex 会创建一个 cloud chat 并回复进度和结果。Codex in Linear 在付费套餐上可用；Enterprise 套餐需管理员在工作区设置中开启 Codex cloud chats，并在连接器设置中启用 Codex for Linear。设置包括连接 GitHub 并创建环境、安装 Codex for Linear、通过评论中的 @Codex 关联 Linear 账号，之后可用分配 issue、@Codex 评论或 Triage 规则自动分配来委托工作，其中 triage 规则使用 issue 创建者的账号运行 chat。文档解释 Codex 如何根据 issue 上下文选择环境和仓库，以及通过 Activity 或 chat 链接跟踪进度。数据与隐私部分说明 Codex 接收 issue 内容并遵循 OpenAI 的相关政策，结尾还介绍在 ChatGPT 桌面应用、Codex CLI 或 IDE 扩展中配置 Linear MCP 服务器的方法。

**保留理由**：这是 Codex 接入 Linear 的官方说明，包含 issue 委托、triage 自动分配、环境选择规则和 Linear MCP 配置，是已收资料没有的第三方任务管理集成细节。

---

在 Linear 中使用 Codex

在 Linear 中使用 Codex 可以从 issue 委派工作。把 issue 分配给 Codex，或在评论中提及 `@Codex`，Codex 就会创建一个云端对话（cloud chat），并回复进度和结果。

Codex in Linear 在付费套餐上可用（见[定价](https://learn.chatgpt.com/docs/pricing)）。

如果你使用的是 Enterprise 套餐，请让 ChatGPT 工作区管理员在[工作区设置](https://chatgpt.com/admin/settings)中开启 Codex 云端对话，并在[连接器设置](https://chatgpt.com/admin/ca)中启用 **Codex for Linear**。

## 设置 Linear 集成

1. 在 [Codex](https://chatgpt.com/codex) 中连接 GitHub，并为你希望 Codex 在其中工作的仓库创建一个[环境](https://learn.chatgpt.com/docs/environments/cloud-environment)，以设置 [Codex 云端对话](https://learn.chatgpt.com/docs/cloud)。
2. 前往 [Codex 设置](https://chatgpt.com/codex/settings/connectors)，为你的工作区安装 **Codex for Linear**。
3. 在 Linear issue 的评论线程中提及 `@Codex`，以关联你的 Linear 账号。

## 向 Codex 委派工作

你可以通过两种方式委派：

### 将 issue 分配给 Codex

安装集成后，你可以像把 issue 分配给队友一样把它分配给 Codex。Codex 会开始工作，并把更新发布回该 issue。

  

> 插图：将 Codex 分配给一个 Linear issue

  

### 在评论中提及 `@Codex`

你也可以在评论线程中提及 `@Codex` 来委派工作或提问。Codex 回复后，在该线程中继续追问，即可延续同一个对话。

  

> 插图：在 Linear issue 评论中提及 Codex

  

Codex 开始处理某个 issue 后，会[选择要工作的环境和仓库](#how-codex-chooses-an-environment-and-repo)。
如果要指定某个仓库，请在评论中写明，例如：`@Codex fix this in openai/codex`。

要跟踪进度：

- 在 issue 上打开 **Activity** 查看进度更新。
- 打开对话链接以更详细地跟进。

Codex 完成后，会发布一份摘要以及已完成对话的链接，以便你创建拉取请求。

### Codex 如何选择环境和仓库

- Linear 根据 issue 上下文推荐一个仓库。Codex 选择与该推荐最匹配的环境。如果请求含糊，它会退回到你最近使用的环境。
- 对话针对该环境仓库映射（repo map）中列出的第一个仓库的默认分支运行。如果你需要不同的默认仓库或更多仓库，请在 Codex 中更新仓库映射。
- 如果没有可用的合适环境或仓库，Codex 会在 Linear 中回复，说明如何解决此问题后再重试。

## 自动将 issue 分配给 Codex

你可以使用分诊（triage）规则自动将 issue 分配给 Codex：

1. 在 Linear 中，前往 **Settings**。
2. 在 **Your teams** 下选择你的团队。
3. 在工作流设置中，打开 **Triage** 并启用它。
4. 在 **Triage rules** 中创建一条规则，选择 **Delegate** > **Codex**（以及你想设置的其他属性）。

Linear 会自动将进入分诊的新 issue 分配给 Codex。
使用分诊规则时，Codex 使用 issue 创建者的账号运行对话。

  

> 插图：Linear 分诊规则自动将 issue 分配给 Codex

  

## 数据使用、隐私与安全

当你提及 `@Codex` 或把 issue 分配给它时，Codex 会收到你的 issue 内容，以理解你的请求并创建一个对话。
数据处理遵循 OpenAI 的[隐私政策](https://openai.com/privacy)、[使用条款](https://openai.com/terms/)以及其他适用的[政策](https://openai.com/policies)。
有关安全的更多信息，见 [Codex 安全文档](https://learn.chatgpt.com/docs/agent-approvals-security)。

Codex 使用可能出错的大语言模型。请始终检查回答和差异（diff）。

## 提示与故障排查

- **缺少连接**：如果 Codex 无法确认你的 Linear 连接，它会在 issue 中回复一个用于关联账号的链接。
- **意外的环境选择**：在线程中回复你想要的环境（例如 `@Codex please run this in openai/codex`）。
- **代码位置不对**：在 issue 中添加更多上下文，或在你的 `@Codex` 评论中给出明确指示。
- **更多帮助**：见 [OpenAI 帮助中心](https://help.openai.com/)。

<a id="connect-linear-for-local-tasks-mcp"></a>

## 为本地工作连接 Linear（MCP）

如果你使用 ChatGPT 桌面应用、Codex CLI 或 IDE 扩展，并希望它在本地访问 Linear issue，请配置 Linear 模型上下文协议（MCP）服务器。

了解更多信息，请[查看 Linear MCP 文档](https://linear.app/integrations/codex-mcp)。

无论使用 IDE 扩展还是 CLI，MCP 服务器的设置步骤都相同，因为二者共享同一份配置。

### 使用 CLI（推荐）

如果你已安装 CLI，请运行：

```bash
codex mcp add linear --url https://mcp.linear.app/mcp
```

这会提示你使用 Linear 账号登录并将其关联到 Codex。

### 手动配置

1. 在编辑器中打开 `~/.codex/config.toml`。
2. 添加以下内容：

```toml
[mcp_servers.linear]
url = "https://mcp.linear.app/mcp"
```

3. 运行 `codex mcp login linear` 登录。
