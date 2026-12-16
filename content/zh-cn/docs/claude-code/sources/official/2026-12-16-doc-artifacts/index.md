---
title: "文档：用 Artifacts 分享会话输出"
linkTitle: "Artifacts 分享输出"
date: 2026-12-16
originalTitle: "Share session output as artifacts"
sourceUrl: "https://code.claude.com/docs/en/artifacts"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [功能更新, 协作流程, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md，图片下载到 images/。

**内容摘要**：Artifacts 是 Claude Code 从会话发布到 claude.ai 私有 URL 的实时交互网页，会随会话更新，并可在页头分享给组织成员、共享文件夹或公开链接；它要求 Pro、Max、Ultra、Team 或 Enterprise 套餐并通过 /login 登录 claude.ai，不支持 Amazon Bedrock、Google Cloud's Agent Platform、Microsoft Foundry 等第三方模型提供方。页面受严格 Content Security Policy 限制，只能加载 Google Fonts 和六个公共 CDN 主机上的脚本等资源且没有后端，源文件须为 .html、.htm 或 .md 并解码为 UTF-8 或带 BOM 的 UTF-16LE，渲染页面不得超过 23 MiB（超过 16 MiB 需 v2.1.348 或之后）。Artifacts 可通过 claude.ai MCP connectors 在页面加载时拉取实时数据（需 v2.1.209+），支持文件下载、评论与 Claude 自动回复、/artifacts 查找、/design 画布、/design-sync 设计系统同步和 Claude Docs 模板。Team 和 Enterprise 的 Owner 可控制 Artifacts 开关、connector 调用、External sharing 和保留策略，并通过 Compliance API 的 Activity Feed 审计及接口列出、获取或删除 artifact，查看器域名 *.claudeusercontent.com 需加入网络白名单。

**保留理由**：完整说明 Artifacts 的创建、更新、分享评论、MCP 实时数据、页面 CSP 与大小限制、可用性条件以及团队管理与 Compliance API，是使用和管控该功能的主要参考。

---

> 制品（Artifacts）把 Claude Code 的工作变成 claude.ai 上的实时、交互式页面，你可以将其保持私有、分享给组织，或发布为公开链接。

> [!NOTE]
>
> 制品在 Pro、Max、Ultra、Team 和 Enterprise 套餐上可用，并且需要已用 [`/login`](https://code.claude.com/docs/en/setup#authenticate) 登录的会话。完整要求见[可用性](#availability)。

[制品（artifact）](https://claude.com/features/artifacts)是 Claude Code 从你的会话发布到 claude.ai 上私有 URL 的实时、交互式网页。你在浏览器中打开它，并随着会话继续而原地更新。当你想让其他人也看到时，从页头分享它。

![一个标题为 Deploy failures by service 的制品，页头右侧有一个 Share 按钮。页面是用示例数据制作的仪表盘，包含指标卡、按服务和原因统计的失败、每日部署图表以及最近的失败记录。](images/img-01-6efaeb.webp)

## 何时使用制品

当终端文本不适合承载 Claude 生成的内容时使用制品：这类输出更适合查看和交互，而不是逐行阅读。Claude 会用你的会话能触及的任何内容来构建页面，包括你的代码库以及它通过[已连接工具](https://code.claude.com/docs/en/mcp.md)拉取的数据，因此页面可以展示需要好几段文字才能描述的东西。例如，让 Claude：

* 用带注释的差异（diff）向评审者讲解一个拉取请求（pull request）
* 根据会话已经拉取的数据渲染仪表盘
* 并排展示几个设计或实施选项
* 在长时间任务运行时维护一份不断补全的调查时间线
* 给队友发送链接，而不是把输出粘贴到 Slack
* 发布一个状态面板，每当有人打开时都[通过 MCP 连接器拉取最新数据](#pull-live-data-with-mcp-connectors)

与这些对应的提示词见[你可以构建什么](#what-you-can-build)，由连接器支持的面板的提示词见[通过 MCP 连接器拉取实时数据](#pull-live-data-with-mcp-connectors)。

### 制品不是什么

制品是对工作的捕获：一个没有后端的自包含页面，因此它无法服务多个路由。对于带后端的托管内部工具，请改为部署在你自己的基础设施上。完整限制见[页面约束](#page-constraints)。

## 创建制品

当输出适合做成页面时，Claude 可能自行发布制品，你也可以直接要求它发布。要提出请求，可以点名该功能，或用平实语言描述你想要的视觉输出。任何比文本更易于查看的内容都是好的候选，例如带注释的差异、图表，或一组可供比较的选项。下面的提示词是两个示例；更多模式见[你可以构建什么](#what-you-can-build)。

```text wrap
Make an artifact that walks through this PR with the diff annotated inline.
```

```text wrap
Build a dashboard artifact of last week's deploy failures by service and keep it updated as you investigate.
```

在你[分享它](#share-an-artifact)之前，制品一直只归你私有。

首次发布后，Claude 会打印 URL，浏览器会打开新页面。

* **重新打开页面**：按 `Ctrl+]` 重新打开会话最近的制品
* **查看此会话的制品**：提示符下方的 `⧉` 胶囊会显示制品的名称，或当会话有多个制品时显示数量。在[全屏模式](https://code.claude.com/docs/en/fullscreen.md)下，点击它可打开 [`/artifacts`](#find-an-artifact-again) 列表
* **阻止浏览器打开**：在环境中设置 `CLAUDE_CODE_ARTIFACT_AUTO_OPEN=0`
* **远程控制（Remote Control）**：如果你是通过 [Remote Control](https://code.claude.com/docs/en/remote-control.md) 从 claude.ai、Claude Desktop 或 Claude 移动应用发送提示词的，则运行会话的机器上不会打开标签页。下一次你从终端输入提示词让 Claude 发布制品时，那里的浏览器会打开它

Claude 会为制品选择标题以及与该页面内容相匹配的浏览器标签页图标，例如图表或日历。标题会出现在你 claude.ai 上的[制品画廊](#find-an-artifact-again)以及共享链接中。如果你想要特定的标题或标签页图标，可以向 Claude 提出。

如果 Claude 回复说无法发布，或者写了一个本地 HTML 文件却没有链接，说明你的会话未启用制品。检查[可用性](#availability)要求。如果终端显示 `Artifacts need a claude.ai login`，请参阅[该错误的条目](https://code.claude.com/docs/en/errors.md#artifacts-need-a-claude-ai-login)了解如何登录。

### Claude Code 何时会在发布前询问

取决于你的权限模式，Claude 在响应你输入的提示词时发布的新制品可能无需权限提示即可通过。

在 `bypassPermissions` 模式之外，以下情况中发布需要你的批准，或在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下由分类器审查：

| 何时 | Claude Code 的行为 |
| :- | :- |
| 会话处于[计划模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode) | 在每个制品首次发布前询问 |
| 发布声明了页面的运行时能力，例如[连接器调用](#pull-live-data-with-mcp-connectors)或[文件下载](#offer-a-file-download) | 在该次发布前询问 |
| 你公开分享了制品 | 在每次会话中修改它之前至少询问一次，并在回复其上的每条评论之前询问 |
| Claude 在由[会话范围内的定时任务](https://code.claude.com/docs/en/scheduled-tasks.md)触发开始的回合中发布，而不是由你输入的提示词触发 | 在每个制品首次发布前询问 |
| Claude 从它在没有你批准时无法读取的文件发布 | 在发布前询问，或拒绝该文件。针对 `Artifact` 工具的允许规则不算批准 |
| 在[手动模式（Manual）](https://code.claude.com/docs/en/permission-modes.md)或 `acceptEdits` 模式下，Claude 对制品文件做了一项没有你批准就不能做的小改动，例如手动模式下的项目文件 | 在发布该改动前询问。即使有允许规则覆盖 `Artifact` 工具，你仍会被询问，因为对文件的编辑需要你的批准 |

要让 Claude 无需你的批准就能读取你的[工作目录](https://code.claude.com/docs/en/permissions.md#working-directories)之外的文件，请在启动时用 [`--add-dir`](https://code.claude.com/docs/en/cli-reference#cli-flags) 将该文件夹添加为工作目录，或在会话期间使用 `/add-dir`。

如果发布提示中包含类似 `Also makes 1 edit to that file on disk.` 的句子，表示 Claude 正在修改制品的文件并在同一步中发布它。当你批准该提示时，Claude Code 会先发布页面，然后把更改写入你的文件。

## 更新制品

让 Claude 修改页面，或让长时间运行的任务在推进时重新发布。Claude 会再次发布到同一个 URL。

```text wrap
Add a per-region breakdown below the summary chart and republish.
```

要从另一个会话更新制品，把它的 URL 给 Claude，或用 [`/artifacts`](#find-an-artifact-again) 附加它。

```text wrap
Update https://claude.ai/code/artifact/5fbea6f3-... with today's numbers.
```

### 关闭一步式制品更新

一步式更新是 Claude 作为发布的一部分对制品文件所做的小改动，而不是通过 `Edit` 或 `Write` 调用完成的。

要关闭一步式更新，请把 [`CLAUDE_CODE_ARTIFACT_PUBLISH_EDITS`](https://code.claude.com/docs/en/env-vars) 设为 `0`。此示例把该变量添加到 `~/.claude/settings.json` 的 `env` 块中：

```json
{
  "env": {
    "CLAUDE_CODE_ARTIFACT_PUBLISH_EDITS": "0"
  }
}
```

然后退出并重新启动 Claude Code，因为运行中的会话不会重新读取该变量。

## 再次找到制品

在 Claude Code 中运行 `/artifacts`，列出你拥有的制品以及分享给你的制品。当前会话的制品排在最前面，位于 **本次会话** 之下。

选择一个制品，然后按以下按键之一：

* **`Enter`**：当制品已附加到当前会话时，在浏览器中打开它；否则附加它
* **`o`**：在浏览器中打开它
* **`c`**：复制其链接
* **`d`**：在[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)之外，经你确认后永久删除你拥有的制品。其链接会对所有人失效，包括你

Claude Code 从你的 claude.ai 账户读取列表，因此 `/artifacts` 在新会话中以及 `/clear` 之后都能用，此时制品的链接可能已经滚出终端。在浏览器中，你在 [claude.ai/code/artifacts](https://claude.ai/code/artifacts) 的画廊会列出你创建的制品。

## 分享制品

新制品只有你可见。要分享它，在浏览器中打开该制品，并使用页头中的 **分享** 控件。

组织中的查看者可以看到页面的发布者：在组织内分享的制品上，你的名字位于标题菜单中；在公开制品上，对于组织中已登录的查看者，你的名字位于页头中。未登录或从组织外打开公开链接的查看者，会看到标签 `Content is user-generated and unverified.` 而不是你的名字。

你能分享给谁取决于你的套餐：

* **组织内**：在 Team 和 Enterprise 套餐上，可以授予组织中的特定人员或所有人访问权限。查看者必须作为你组织的成员登录 claude.ai 才能查看页面。
* **有权访问共享文件夹的人**：在 Team 和 Enterprise 套餐上，把制品移到一个你拥有或你是编辑者的文件夹。从 [Artifacts 页面](https://claude.ai/artifacts)移动它，只要你能够使用 claude.ai 聊天即可访问该页面。之后所有有权访问该文件夹的人都能打开它，文件夹的所有者和编辑者可以修改它。
* **公开**：分享一个互联网上任何人都能打开的链接，无需登录 claude.ai。在 Team 和 Enterprise 套餐上，公开分享默认关闭，直到 Owner [为组织启用它](#control-public-sharing)。

### 链接到特定视图

如果页面有多个视图，例如标签页或小节，你可以直接链接到其中一个。让 Claude 提供这些链接：

```text wrap
Give me a link to each tab of the deploy failures dashboard.
```

每个链接都是制品的链接加上末尾的锚点，例如 `#overview`。

### 允许他人与你共同编辑

在 Team 和 Enterprise 套餐上，你可以把某人设为制品的编辑者。在其[分享对话框](#share-an-artifact)中，添加一个人并选择 **编辑者** 作为其角色。

编辑者发布新版本的方式与你[从另一个会话更新制品](#update-an-artifact)相同：他们把制品的 URL 给 Claude，或从 [`/artifacts`](#find-an-artifact-again) 附加它，然后 Claude 拉取当前内容并用他们的更改重新发布。所有打开该页面的人都会实时看到每次更新。

如果编辑者在 Claude 持有页面较旧副本时发布，Claude Code 会拒绝基于该副本构建的发布。随后 Claude 会把它的更改合并到较新的版本上并再次发布。

## 读取分享给你的制品

当有人与你分享制品时，你可以让 Claude 读取它：把它的 URL 给 Claude，或从 [`/artifacts`](#find-an-artifact-again) 附加它。

Claude Code 可以把页面的完整源文件保存到本地文件，Claude 可以打开该文件。

在以下情况中，除了你的权限模式或规则要求的任何提示外，Claude Code 还可能在 [Artifact 工具](https://code.claude.com/docs/en/tools-reference.md)读取制品之前请求你的批准：

* **无网络访问的云会话**：对于[云环境](https://code.claude.com/docs/en/cloud-environments.md#access-levels)，即 **无（None）** 级别。在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下，分类器可以代为批准；在 [Cowork](https://claude.com/product/cowork) 会话中，只有你能批准。
* **其他组织的公开制品**：该工具会先询问你，即使是在自动模式下。在 Claude Code 无法询问你的地方（例如 `bypassPermissions` 模式），该工具无法读取你在本会话中尚未批准的制品。仅在[功能标志获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)开启时，该工具才能读取这些制品。
* **无法确认的所有者或网络设置**：当 Claude Code 无法确认制品的制作者，或无法确认云会话的网络设置时，它会询问，你的批准仅覆盖这一次请求。在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下，分类器可以代为批准或阻止读取，而不是询问你。
* **计划模式**：在[计划模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)下，在 Artifact 工具读取你组织中其他人制作的制品之前，Claude Code 会先询问。

当 Claude 用 WebFetch 读取制品时，WebFetch 自身的[提示规则](https://code.claude.com/docs/en/tools-reference.md#webfetch-tool-behavior)仍然适用。

## 收集制品上的评论

要让你组织中的人对制品发表评论，打开[分享对话框](#share-an-artifact)并给他们 **评论者** 角色。你可以让 Claude 读取他们的评论并回复。需要 Claude Code v2.1.221 或更高版本。要让 Claude 读取评论，执行以下之一：

* **让 Claude 读取它们**：把制品的 URL 给 Claude，并要求查看评论。
* **向 Claude 发送评论**：在页面上的某个讨论串中，勾选 **发送给 Claude** 复选框发送评论，或在其中提及 `@claude`。无论哪种方式，你都会激活该讨论串。只有能编辑制品的人才能向 Claude 发送评论。

Claude 只能回复或解决你激活的讨论串。无人激活的讨论串会保持打开，直到有人在页面上解决它们。读取讨论串的人会看到你的会话发出的回复带有你的名字，格式为 `Claude · via <your name>`。

如果你公开分享制品，只能通过公开链接访问的人看不到其评论，也无法添加评论。已有的评论讨论串会保留在制品上，你和其编辑者仍然可以读取并回复它们。

要自己请求评论，把 URL 给 Claude：

```text wrap
Read the comments on https://claude.ai/code/artifact/5fbea6f3-... and make the changes the commenters ask for.
```

在 v2.1.326 之前，Claude 需要开启[功能标志获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)才能读取或监视评论。

### 让 Claude 自行回复评论

你的会话发布制品后，Claude Code 会监视该制品的评论。当你向 Claude 发送制品上的评论时，评论会立即到达你的会话，Claude 可以读取讨论串并回复，无需你要求。

需要 Claude Code v2.1.228 或更高版本。

你的[权限模式](https://code.claude.com/docs/en/permission-modes.md)决定当你向 Claude 发送评论时 Claude 的行为：

* **Claude 自行回复**：如果你所在的权限模式允许 Claude 不经询问就发布回复，Claude 会读取讨论串并回复。
* **Claude 等待你**：在计划模式之外，当发布回复[需要你的批准](#when-claude-code-asks-before-publishing)时，你会看到 `Comments are waiting on Artifact: <name>`。随后 Claude 会请求你批准读取讨论串，并在发布回复时再次请求批准。如果你没有看到后续评论的通知，请让 Claude 读取并回复。
* **Claude 在计划模式下暂停**：你会看到 `Comments are waiting on Artifact: <name>`，在你退出计划模式并要求它读取并回复之前，Claude 不会回复。你可能不会看到每条评论的通知。

当另一个编辑者向 Claude 发送评论时，该评论也可能到达你电脑上的会话，Claude 可以无需你要求就读取讨论串。一旦你在那里向 Claude 发送了自己的评论，Claude 就可以在该讨论串中回复。

制品的其他编辑者在一小时内发送 60 条评论或激活讨论串后，Claude 会跳过他们在那里的新评论，直到那一小时的评论过期。

运行 `/tasks` 查看你的会话正在监视的制品。`/tasks` 会把 Claude Code 自行启动的监视归到 **系统任务** 行下。在该行按 `Enter` 可列出它们。

你可以通过以下任一方式阻止 Claude 自行回复：

* **在空闲的空提示符处按一次 Ctrl+C**：Claude 会暂停回复你的会话正在监视的所有制品。你发送下一条消息后，回复会重新开始。
* **在 `/tasks` 中停止该任务**：Claude 会停止回复该制品。再次发布制品不会重新开始回复，而且即使你稍后恢复会话，该停止仍然有效。你可以让 Claude 恢复该制品的回复，但 Claude 并不总能做到。
* **在 3 秒内按两次 `Ctrl+X Ctrl+K`**：[停止所有正在运行的后台子智能体](https://code.claude.com/docs/en/interactive-mode.md#general-controls)的组合键也会阻止 Claude 在本次会话余下时间回复所有制品。让 Claude 恢复回复也无法撤销这一停止。

如果你看到 `Stopped watching Artifact: <name>` 后面跟着 `(idle)`、`(connection lost)` 或 `(made room for a newer watch)`，请让 Claude 重新发布制品以重新启动监视。Claude Code 自行启动的监视在数小时无活动后可能会结束。

## 通过 MCP 连接器拉取实时数据

制品可以在每次有人查看时调用 [MCP 连接器](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai)，因此页面显示当前数据，而不是构建它的会话的快照。制品中的连接器调用在 Pro、Max、Ultra、Team 和 Enterprise 套餐上可用，需要 Claude Code v2.1.209 或更高版本。在更早的版本上，Claude 会用会话在构建期间收集到的数据发布页面。

要创建由连接器支持的页面，在提示词中点名连接器和你想要的数据：

```text wrap
Build a dashboard artifact of our open pull requests that pulls the live list through my GitHub connector when the page loads.
```

使用你 claude.ai 账户中的连接器。你在 Claude Code 中配置的本地 MCP 服务器（例如来自 `.mcp.json` 的服务器）可以在 Claude 构建页面时提供数据，但发布的页面无法调用它们。

页面在加载时拉取数据，并可以按间隔刷新，或在查看者使用页面上的刷新控件时刷新。响应缓存在查看者的浏览器中，因此重新打开的页面会立即从缓存的响应渲染，然后用最新结果更新。

### 连接器调用对查看者如何运作

默认情况下，当已发布的页面调用连接器时，该调用使用查看页面的人的账户，而不是发布者的账户：

* **每个查看者使用自己的连接器**：调用通过查看账户的已连接工具进行，因此打开同一仪表盘的两个人根据各自账户能访问的内容可能看到不同的数据。页面永远不会看到任何人的凭据；claude.ai 代表页面发起调用。
* **查看者先批准访问**：claude.ai 会在页面首次调用连接器之前请求每个查看者授予权限。拒绝或尚未连接页面所用连接器的查看者，仍能看到页面，但没有其实时部分。
* **操作也使用查看者的账户**：页面可以提供控件来调用具有副作用的连接器工具，例如发布消息或更新 issue。该操作通过选择该控件的人的账户进行。

当你计划分享由连接器支持的页面时，让 Claude 在每个实时部分中加入一条回退消息，说明它需要的连接器。这样缺少连接的查看者会看到该连接什么，而不是空的部分。

你可以根据套餐和组织设置允许的范围，在组织内或公开地[分享由连接器支持的页面](#share-an-artifact)。未登录 claude.ai 或从组织外打开公开链接的查看者不会运行连接器调用。该查看者看到的是没有其实时部分的页面。

> [!WARNING]
>
> 如果你为仪表盘开启[实时共享](https://support.claude.com/en/articles/17454700-get-started-with-claude-data#h_9b12806a2a)，你分享的调用会通过你的账户进行。在分享之前检查仪表盘显示的数据。

### 查看者看不到实时数据

当由连接器支持的页面为你的组织中的某个查看者渲染出来，但实时部分保持为空时，请排查以下原因：

* **查看者尚未连接该连接器**：他们可以在 [claude.ai/customize/connectors](https://claude.ai/customize/connectors) 添加它，然后重新加载页面。
* **查看者拒绝了权限请求**：拒绝会在该次页面加载的余下时间持续。重新加载页面会再次弹出权限请求。
* **组织关闭了连接器调用**：Owner 在管理设置中控制 [**启用制品连接器** 开关](#control-connector-calls-from-artifacts)。
* **页面调用了连接器未公开的工具名**：受影响的区域对包括你在内的所有人都保持为空。当页面点名了网关式连接器背后的单个工具，而该连接器只公开自己的少数工具时，可能出现这种情况。让 Claude 修正页面调用的工具名并重新发布。

## 提供文件下载

制品可以向人们提供页面生成的文件，例如表格的 CSV 导出或图表的 PNG。他们通过使用 claude.ai 为制品提供的下载能力的按钮或其他控件来保存文件。

claude.ai 上的制品查看器会阻止页面自行发起的任何下载，包括指向 `data:` 或 `blob:` URL 的链接。如果页面有以这种方式构建的下载按钮，让 Claude 使用下载能力重新构建它们。

要提供文件，在提示词中要求控件和文件格式：

```text wrap
Add a button that downloads this table as a CSV file.
```

Claude 会在发布时声明下载能力。

要让你 Team 或 Enterprise 组织中的某人保存文件，在[分享对话框](#share-an-artifact)中给他们高于 **查看者** 的角色，例如 **评论者**。仅能通过公开链接访问的组织外人员无法保存文件。

## 你可以构建什么

制品是一个 HTML 页面，因此任何你能用 HTML、CSS 和内联 JavaScript 表达的内容都在范围内。以下模式最常出现。

### 讲解一项变更

要求页面渲染差异或设计变更，并在相关行旁边添加注释，这样评审者可以在代码旁阅读你的推理，而不是从描述中去重构它。

```text wrap
Make an artifact that walks through this PR. Render the diff with margin annotations and color-code findings by severity.
```

### 比较备选方案

要求在同一页面上给出多个变体，以便互相评估。这适用于布局、文案、API 形态或实施计划。

```text wrap
Make an artifact with four distinctly different layouts for the settings panel. Vary density and grouping, and lay them out as a grid with a one-line tradeoff under each.
```

### 用交互控件调节

要求滑块、开关或输入字段绑定到你正在调整的内容，这样你可以直接探索取值，而不是用描述来说明。

```text wrap
Build an artifact with sliders for the easing curve, duration, and delay so I can try values on this transition. Show the animation live as I move them.
```

### 把结果带回会话

制品可以充当轻量级编辑器，帮助你做出决定然后把结果发回给 Claude。要求一个导出控件，生成可粘贴到终端的文本，这样与页面交互的结果会流回会话，而不是停留在页面上。

```text wrap
Make a triage board artifact with each open issue as a draggable card across Now, Next, Later, and Cut columns. Add a "Copy as prompt" button that gives me the final ordering to paste back here.
```

### 跟踪进行中的工作

让 Claude 在长时间任务运行期间保持制品最新，这样任何有链接的人都能跟上，无需阅读终端。

```text wrap
Turn this migration plan into a checklist artifact. Check items off as you complete them and add a note for anything you skip.
```

## 改善视觉设计

当 Claude 构建制品时，它会先在你的项目中寻找现有的设计系统，然后再选择自己的调色板、排版和布局。设计令牌（design tokens）是你的设计系统复用的命名颜色、排版和间距值。

要让制品与你产品的品牌保持一致，请把设计令牌记录在 Claude 能找到的地方，例如项目的 [CLAUDE.md](https://code.claude.com/docs/en/memory.md) 或仓库中的主题文件：

```markdown
## Design system

- Colors: primary #1a4d8f, accent #f59e0b, surface #f8fafc
- Typography: Inter for body, JetBrains Mono for code
- Spacing: 8px scale, 6px border radius
```

Claude 将你的设计系统视为比它自己的选择更高的优先级，而你的提示词比两者都高。上面的标题和格式是示例；任何清晰的色彩、字体和间距列表都可以。

对于排版，Claude 可以从 Google Fonts 加载字体。Claude 会把其他任何字体以内联 `@font-face` data URI 的形式嵌入，并为每个字体提供回退字体栈，这样即使某个字体未加载，页面仍能渲染。要使用特定字体，请在提示词或设计系统中点名它。

## 从模板开始创建制品

你 claude.ai 账户上的[制品模板](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them#h_11d5a9a5fa)在 Claude Code 中也可用。例如，使用 [Claude Design](https://support.claude.com/en/articles/14604416-get-started-with-claude-design) 模板进行视觉设计，或使用 [Claude Docs](https://support.claude.com/en/articles/16923645-get-started-with-claude-docs) 模板创建供他人阅读和编辑的文档。你的账户还可能包含其他模板，例如 Sheets、Whiteboards 或 Data。要查看你的会话有哪些模板，让 Claude 列出对你可用的制品模板。

要从 Claude Code 使用模板，你需要：

* 一个[制品可用](#availability)的会话
* 在 Team 和 Enterprise 套餐上，该模板已为你的组织开启。如果它是关闭的，请让 Owner 在 claude.ai 上的 [**组织设置 > 制品**](https://claude.ai/admin-settings/artifacts)中[开启该模板](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans#h_6e06d8f1a8)
* 在具有自定义角色的 Enterprise 套餐上，一个[包含该模板](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans#h_d830917488)的角色
* 对于 Docs 和 Sheets 模板，需要 [Claude Docs 连接器](#write-a-document-with-claude-docs)，Claude 用它来撰写两者的内容。如果你[关闭了该连接器](https://code.claude.com/docs/en/mcp.md#disable-claude-ai-connectors)，请先重新开启它
* 如果你用其 [`/design` 命令](#draft-a-design-canvas)启动 Design 模板，需要 Claude Code v2.1.265 或更高版本

要从模板开始，点名它或描述你想要的内容，例如「把这个计划写成给团队的文档」或「制作一个共享任务表格」。Claude 会选择匹配的模板，根据你的请求和会话已有的内容填充它，并给你链接。如果要得到文件，点名格式，例如 `.csv`。

要自己编辑制品，打开该链接，它会进入 claude.ai 上该模板的编辑器。你也可以继续从会话中让 Claude 做更改。导出格式见[查看与导出](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them#h_1403132eb8)。

### 起草设计画布

要制作 UI、屏幕流程、落地页或海报的模型，而不是构建页面，请带一份简要说明运行 `/design`。Claude 会把设计起草为一块画布上的画板，并把画布作为 Claude Design 制品发布。说明中写明你想绘制的内容：

```text wrap
/design a settings screen for a mobile banking app
```

在桌面浏览器中打开已发布的制品以查看画板。在画板上选择一个元素并修改它，你的编辑会自动保存。你可以把每个画板导出为 PNG 或 PDF。

### 用 Claude Docs 撰写文档

Claude Docs 以 claude.ai [连接器](https://code.claude.com/docs/en/mcp.md#use-mcp-servers-from-claude-ai)而不是命令的形式进入 Claude Code。连接后，`/mcp` 会将其列为 `claude.ai Claude Docs`。面向他人的文档请求随后会发给 Claude Docs 而不是制品页面：规格说明、提案，或对你在会话中梳理出的计划的书面整理。草稿完成后，Claude 会给你文档的链接。

属于代码库的文档（例如 README）仍然是文件。要让 Claude 本会放进 Claude Docs 的东西变成文件，点名格式，例如 `.docx` 或仓库中的 Markdown 文件。要只关闭 `claude.ai Claude Docs` 连接器，见[禁用 claude.ai 连接器](https://code.claude.com/docs/en/mcp.md#disable-claude-ai-connectors)。如果你使用 Sheets 模板，请保持该连接器开启，它同样需要该连接器。

## 从仓库同步设计系统

[`/design-sync`](https://code.claude.com/docs/en/commands#all-commands) 会把 React 设计系统仓库中的组件发布到 claude.ai，作为[设计系统制品](https://support.claude.com/en/articles/14604397)，这样你的设计使用你真实的组件。

在仓库中的 Claude Code 提示符处运行 `/design-sync`，可选地带一个提示，例如设计系统的名称：

```text wrap
/design-sync Acme DS
```

如果仓库之前没有同步过，Claude 会让你确认一个名称，创建一个新制品，并给你链接。首次同步会验证每个组件，在大型仓库上可能需要数小时。在你[分享它](#share-an-artifact)之前，新制品仅你可见。要让同步持续到同一个制品，请执行以下操作：

* **在代码中更改设计系统**：同步后制品的页面是只读的，因此编辑代码并再次运行 `/design-sync`。
* **提交 `.design-sync/artifact.json`**：Claude 在此文件中记录制品的链接，这样你和队友在之后的同步中更新同一个制品。
* **让队友同步**：在 Team 和 Enterprise 套餐上，让他们成为制品的[编辑者](#let-someone-edit-with-you)，这样他们的同步可以发布到它。

### 同步到已从独立版 Claude Design 迁移的设计系统

如果你的仓库曾同步到 claude.ai/design 上的独立版 Claude Design，而它已经关闭，请找到你的设计系统迁到的制品，并把它的链接给 `/design-sync`。

**1. 找到制品的链接**

在 claude.ai 上打开 [**设置 > 设计系统**](https://claude.ai/settings/design-systems)，选择该设计系统，并复制制品的链接。如果设计系统缺失或标记为 **独立版**，你的下一步取决于谁拥有它：

* **你拥有它**：检查[你是否以及如何迁移它](https://support.claude.com/en/articles/17440474-move-from-standalone-claude-design-to-claude)，然后重复此步骤。
* **其他人拥有它**：向其索要链接。如果它尚未迁移，把[迁移指南](https://support.claude.com/en/articles/17440474-move-from-standalone-claude-design-to-claude)发给他们。

**2. 获得制品的编辑权限**

如果制品属于其他人，请其把你设为[编辑者](#let-someone-edit-with-you)。

**3. 启动同步**

运行 `/design-sync`。Claude 会先查找旧设计系统，因此请完成它要求的任何登录或同意步骤，例如输入 `/design-login`。

**4. 把制品的链接给 Claude**

当 Claude 报告无法访问独立项目并询问要同步到哪里时，用制品的链接回答。如果同步在没有询问的情况下停止，检查 [`/design-sync` 要求](#design-sync-requirements)。

**5. 检查文件并确认**

你无法撤销此次同步对制品的更改。当 Claude 显示制品的链接以及要替换或移除的文件时，判断你是否需要这些文件的当前版本：

* **你不需要它们**：确认。
* **你需要它们或不确定**：拒绝，打开制品的链接，并在标题菜单中选择 **复制** 以保留备份。如果 **复制** 不可用，请所有者复制该制品。然后再次运行 `/design-sync` 并确认。

如果想改为同步到新制品，当 Claude 询问同步到哪里时，要求一个新的设计系统制品。如果旧设计系统已经迁移或之后迁移，你会为一个设计系统有两个制品。

### 检查 `/design-sync` 为什么没有发布制品

如果 `/design-sync` 说无法发布、只提供在本地构建，或最后说无法访问独立项目，请修复你缺少的以下任一要求。然后启动新会话并再次运行 `/design-sync`。

| 检查项 | 你需要 |
| :- | :- |
| 版本 | Claude Code v2.1.334 或更高版本，或 v2.1.329 或更高版本且开启[功能标志获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching) |
| 遥测或功能标志关闭 | 在 v2.1.334 或更高版本上，你可以保持设置 `DISABLE_TELEMETRY`、`DO_NOT_TRACK` 或 `CLAUDE_CODE_DISABLE_FEATURE_FLAGS`，所以如果你版本更早，请更新。要在设置其中一个的情况下发布，还要让 `ANTHROPIC_BASE_URL` 未设置或指向 `api.anthropic.com`。 |
| 会话 | 适用于你的套餐和登录、[制品可用](#availability)的本地会话。[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)和 [`claude remote-control`](https://code.claude.com/docs/en/remote-control) 会话无法同步到制品。 |
| Team 或 Enterprise 上的第一个制品 | 在 [**组织设置 > 制品**](https://claude.ai/admin-settings/artifacts)中开启 **设计系统**，如果你的组织使用自定义角色，还需[**设计系统** 能力](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans#h_d830917488)。该设置在 Enterprise 上默认关闭。向 Owner 请求其中任一项。 |
| 已有制品 | 你拥有该制品或是[编辑者](#let-someone-edit-with-you)，且它没有[公开链接](#share-an-artifact)。所有者可以把你设为编辑者或移除公开链接。 |
| 大小 | 最多 4,080 个已发布文件和总计 256 MiB。每个组件最多计两个文件，加上你从[独立版迁移](#move-a-design-system-from-standalone-claude-design)后首次同步时移动的文件。为了符合限制，告诉 Claude 排除哪些组件，并提交 `.design-sync/config.json` 更改。在 v2.1.334 之前，同步可能在约 1,000 个文件时停止，因此请更新 Claude Code。 |

## 页面约束

每个制品都在严格的内容安全策略（Content Security Policy，CSP）下提供，该策略限制页面能做什么。

| 约束 | 影响 |
| :- | :- |
| 外部字体和脚本 | 页面可以从 Google Fonts 加载字体。它可以从[六个公共 CDN 主机](https://code.claude.com/docs/en/network-config.md#third-party-hosts-for-artifact-fonts-and-libraries)加载脚本：cdnjs、Tailwind、jQuery、unpkg、Plotly，以及 jsDelivr 上选定的路径（如 `/npm/`）。 |
| 其他外部请求 | CSP 阻止所有其他第三方脚本。来自你的服务器的图片，或对你的 API 的 `fetch`、XHR 或 WebSocket 调用都会失败。因此 Claude 会从允许的 CDN 之一加载页面所需的任何库，内联所有其他 CSS 和 JavaScript，并把图片嵌入为 data URI。[连接器调用](#pull-live-data-with-mcp-connectors)通过 claude.ai 进行，由它自行发出网络调用。 |
| 无后端 | 制品是静态页面。它自身无法认证查看者。 |
| 下载 | 为让人们保存页面生成的文件，Claude 会声明下载能力。见[提供文件下载](#offer-a-file-download)。 |
| 源文件类型 | 发布的文件必须是 `.html`、`.htm` 或 `.md`，并且必须按 UTF-8 解码，或按其字节顺序标记按小端 UTF-16 解码。Markdown 文件会渲染为带语法高亮代码的样式化文档页面。无法解码或包含替换字符 `U+FFFD` 的文件会[被拒绝，并指出要修复的行和列](https://code.claude.com/docs/en/errors.md#the-source-file-is-not-valid-utf-8-text)。 |
| 源位置 | 位于指明网络主机路径下的文件会被拒绝且不会被读取。哪些路径会被拒绝以及 Windows 上的映射驱动器例外，见[未发布：该文件位于网络共享](https://code.claude.com/docs/en/errors.md#not-published-that-file-is-on-a-network-share)。 |
| 渲染大小 | 渲染后的页面必须为 23 MiB 或更小。超过 16 MiB 的页面需要 Claude Code v2.1.348 或更高版本。发布因大小失败时，通常原因是内嵌的大图片。 |

生成制品会像其他任何响应一样消耗输出 token，而且样式化的页面比相同内容作为终端文本更耗 token。内联 CSS、用于交互控件的 JavaScript，尤其是嵌入为 data URI 的图片是主要消耗来源。要降低制品的 token 成本：

* 对于图表，优先使用 SVG，或 HTML 和 CSS，而不是嵌入的位图
* 省略你不需要的交互性
* 让页面汇总大型数据集，而不是将其完整内联

## 可用性

制品需要满足以下所有条件。当其中一项不满足时，Claude 会写一个本地 HTML 文件，或说明它无法发布。

| 要求 | 何时可用 |
| :- | :- |
| 套餐 | Pro、Max、Ultra、Team 或 Enterprise。在 Pro、Max 和 Ultra 套餐上，制品在你分享前仅你私有，且没有管理控制适用。在 Team 和 Enterprise 套餐上，制品默认开启，Owner 可以在 claude.ai 管理设置中[为组织关闭它们](#manage-artifacts-for-your-organization)。 |
| 身份验证 | 会话由 claude.ai 账户支持：在 CLI 或桌面应用中用 `/login` 登录。Claude Tag 会话无需登录步骤。使用 API key、[网关令牌](https://code.claude.com/docs/en/llm-gateway)或云提供商凭据的会话无法发布。 |
| 模型提供商 | Anthropic API。在 [Amazon Bedrock](https://code.claude.com/docs/en/amazon-bedrock.md)、[Google Cloud's Agent Platform](https://code.claude.com/docs/en/google-vertex-ai.md) 或 [Microsoft Foundry](https://code.claude.com/docs/en/microsoft-foundry.md) 上不可用。 |
| 组织策略 | 组织未启用客户管理的加密密钥（CMEK）、HIPAA 和[零数据保留](https://code.claude.com/docs/en/zero-data-retention.md)。 |
| 入口 | Claude Code CLI，或 Claude 桌面应用 1.13576.0 或更高版本。当 Claude Tag 和制品都为组织启用时，[Claude Tag](https://claude.com/docs/claude-tag/overview) 会话也可以发布制品。由 [`claude remote-control`](https://code.claude.com/docs/en/remote-control)提供服务的会话在你自行启动会话时可以发布制品。需要 Claude Code v2.1.281 或更高版本。在 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md)、GitHub Action 和 MCP 服务器上下文中，当你使用 [`-p`](https://code.claude.com/docs/en/headless) 从自己的终端或脚本运行 Claude Code 时，以及设置了 [`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`](https://code.claude.com/docs/en/env-vars) 时，默认关闭。 |

你的组织是否允许制品取决于组织的策略，Claude Code 从 `api.anthropic.com` 加载该策略。当 Claude Code 无法加载策略时，制品不可用。当你请求制品时，Claude 会说明原因。

如果涉及代理、VPN 或网页过滤器，请让运行它们的人放行 `api.anthropic.com`。Claude Code 会在后台持续重试，策略加载并允许制品后，制品就会变为可用。

## 禁用制品

要为你自己的会话关闭制品，无论组织设置如何，使用以下任一方式：

| 位置 | 做法 |
| :- | :- |
| [`/config`](https://code.claude.com/docs/en/commands) | 关闭 **制品** 行，这会把 [`"enableArtifact": false`](https://code.claude.com/docs/en/settings-reference#enableartifact) 写入你的用户设置 |
| [设置文件](https://code.claude.com/docs/en/settings.md) | 设置 `"enableArtifact": false`。已弃用的 `"disableArtifact": true` 也会关闭制品 |
| [环境变量](https://code.claude.com/docs/en/env-vars.md) | 设置 `CLAUDE_CODE_DISABLE_ARTIFACT=1` |
| [权限规则](https://code.claude.com/docs/en/permissions.md) | 把 `Artifact` 添加到 `permissions.deny` |

一旦你在 [`--settings`](https://code.claude.com/docs/en/cli-reference#cli-flags) 文件中或通过 `CLAUDE_CODE_DISABLE_ARTIFACT` 关闭了制品，或者你的管理员在[托管设置](https://code.claude.com/docs/en/server-managed-settings.md)中关闭了它们，就没有设置文件能重新开启它们。

你也可以在项目的 [`.claude/settings.json` 或 `.claude/settings.local.json`](https://code.claude.com/docs/en/settings#where-claude-code-looks-for-each-file) 中设置 `"enableArtifact": false`，为加载该文件的会话关闭制品。任一文件中的 `"enableArtifact": true` 都不会重新开启它们。在项目设置和本地设置中识别该键需要 Claude Code v2.1.242 或更高版本。

如果你添加不带 `domain:` 部分的 `WebFetch` deny 或 ask 规则，它不会关闭制品或阻止读取制品。`deny` 或 `ask` 中的 [`WebFetch(domain:claude.ai)` 规则确实适用于制品读取](https://code.claude.com/docs/en/permissions#allow-or-deny-every-fetch)。

## 为组织管理制品

Team 和 Enterprise 套餐上的 Owner 通过 [claude.ai 管理设置](https://claude.ai/admin-settings/artifacts)控制制品。制品内容存储在 Anthropic 运营的基础设施上，只有发布组织中经过认证的成员以及他们分享给的人可见，除非该制品被[公开分享](#control-public-sharing)。

### 启用或禁用制品

要为整个组织启用或禁用制品，前往 [**组织设置 > 制品**](https://claude.ai/admin-settings/artifacts)并使用 **制品** 开关。在具有基于角色的访问控制的 Enterprise 套餐上，你还可以把制品限定到特定角色：前往 [**组织设置 > 角色**](https://claude.ai/admin-settings/roles)，编辑一个角色，并设置 **制品** 权限。

### 控制来自制品的连接器调用

[来自制品的连接器调用](#pull-live-data-with-mcp-connectors)有各自的开关，与用于开启或关闭制品的 **制品** 开关分开。前往 [**组织设置 > 能力**](https://claude.ai/admin-settings/capabilities)并使用 **启用制品连接器** 开关。同一个开关也管制来自 claude.ai 对话中创建的制品的连接器调用。

### 控制公开分享

在 Team 和 Enterprise 套餐上，公开分享默认关闭。要让成员把制品发布到任何人都能查看而无需登录的公开链接，前往 [**组织设置 > 制品**](https://claude.ai/admin-settings/artifacts)并在 **制品** 开关下开启 **外部共享**。重新关闭它会阻止通过现有公开链接的访问，但不改变每个制品的受众；如果你重新启用，访问会恢复。

### 在 Enterprise 套餐上设置保留策略

要设置制品在自动删除前保留多久，前往 [**组织设置 > 数据与隐私**](https://claude.ai/admin-settings/data-privacy-controls)。你可以为仍对其作者私有的制品和已分享的制品分别设置保留期。

### 使用合规 API 审计制品活动

在 Enterprise 套餐上，查询合规 API 的 [Activity Feed](https://platform.claude.com/docs/en/manage-claude/compliance-activity-feed) 可查看谁发布、分享或删除了制品。要找到按什么活动类型过滤，展开 [Activity Feed 参考](https://platform.claude.com/docs/en/api/compliance/activities/list)中的 `activity_types`，查找包含 `artifact` 的名称。

### 将查看器域名加入允许列表

claude.ai 上的查看器从沙箱化的 `*.claudeusercontent.com` 源加载每个制品。如果你的组织限制出站网络访问，请把该域名与 `claude.ai` 一起加入允许列表。完整列表见[网络访问要求](https://code.claude.com/docs/en/network-config.md#network-access-requirements)。

制品还可以从[第三方主机](https://code.claude.com/docs/en/network-config.md#third-party-hosts-for-artifact-fonts-and-libraries)加载字体和 JavaScript 库。

### 使用合规 API 列出和删除制品

[合规 API](https://docs.claude.com/en/api/compliance) 提供端点来列出组织的制品、获取特定版本的内容，以及删除制品：

| 方法 | 端点 |
| :- | :- |
| `GET` | `/v1/compliance/apps/code/artifacts` |
| `GET` | `/v1/compliance/apps/code/artifacts/{artifact_id}/versions/{version_id}` |
| `DELETE` | `/v1/compliance/apps/code/artifacts/{artifact_id}` |

请求和响应的模式见[合规 API 参考](https://platform.claude.com/docs/en/api/compliance/apps/code/artifacts)。

## 相关资源

* 浏览与制品搭配的[提示模式和工作流](https://code.claude.com/docs/en/prompt-library.md)
* 把重复使用的制品提示词变成[技能](https://code.claude.com/docs/en/skills.md)，以便作为命令调用
* [连接 MCP 服务器](https://code.claude.com/docs/en/mcp.md)，让 Claude 在构建页面时可以把数据拉入制品
