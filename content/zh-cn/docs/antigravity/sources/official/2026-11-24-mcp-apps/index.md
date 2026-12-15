---
title: "将 MCP Apps 带入 Antigravity"
linkTitle: "MCP Apps"
date: 2026-11-24
originalTitle: "Bringing MCP Apps to Antigravity"
sourceUrl: "https://antigravity.google/blog/mcp-apps-in-antigravity/"
altUrls: []
author: "Nohe"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [扩展机制, 产品形态]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：Antigravity 新增 MCP Apps 支持，基于开放的 MCP Apps 扩展（SEP-1865，io.modelcontextprotocol/ui），让 MCP 工具在工作区内渲染交互式 HTML 界面并保留纯文本输出。标准 MCP Apps 无需改代码即可使用，可选的 Antigravity 扩展（com.google.antigravity/ui）支持在侧边面板打开、在左侧边栏作为整页视图，或作为自定义文件查看器与编辑器。展示位置包括聊天内联（默认，通过 _meta.ui.resourceUri）、侧边面板（aux_pane，可保留最多 5 个隐藏标签）、左侧边栏全页（global）和文件查看器（file，通过不透明的 antigravity-file:// URI 访问）。Better Stack、CodeRabbit、Datadog、monday.com、Qodo、Vercel 等插件已支持，另有 /mcp-app-development skill 可生成插件脚手架。

**保留理由**：说明 MCP Apps 的四种渲染入口及元数据/URI 机制、宿主限制（5 个隐藏标签）和内置脚手架 skill。

---

将 MCP Apps 带到 Antigravity

今天，我们为 **Google Antigravity** 添加了 **MCP Apps** 支持。如今，当智能体调用 [Model Context Protocol（MCP）](https://antigravity.google/docs/mcp) 工具时，响应通常以文本或原始 JSON 返回。MCP Apps 构建于开放的 [MCP Apps 扩展（SEP-1865）](https://github.com/modelcontextprotocol/ext-apps)（`io.modelcontextprotocol/ui`）之上，让任何 MCP 工具都能在工作区内直接渲染交互式 HTML 界面，与其纯文本输出并存，从而使图数据、时间序列图和其他非标准响应出现在为任务量身定制的可读 UI 中。标准 MCP Apps 无需代码更改即可开箱即用，而可选的 Antigravity 扩展（`com.google.antigravity/ui`）允许工具在[侧边面板](https://antigravity.google/docs/side-panel)中打开、在左侧边栏中作为整页视图打开，或作为自定义文件查看器和编辑器打开。

## 为什么需要 MCP Apps？

MCP Apps 为 MCP 服务器的工具结果提供了一致的表面，以准确呈现插件为用户做的事情。标准 MCP 工具调用返回 JSON 或 Markdown 摘要，迫使智能体想办法传达这些信息。使用 MCP App，用户会得到一个标准、可重复的 UI，它基于工具调用返回的数据呈现信息。无论工具显示的是文件查看器、状态更新还是其他结构化输出，这些信息都会以一致的 UI 到达，用户能够更好地理解。

## MCP Apps 出现的位置

每个 MCP App 都来自用户安装或构建的插件或 MCP 服务器，每个工具通过其元数据控制它出现的位置（完整分解见 [MCP Apps 出现的位置](https://antigravity.google/docs/mcp-apps#where-mcp-apps-appear)）：

### 聊天内联

默认渲染表面。当工具声明 `_meta.ui.resourceUri` 时，其视图直接在聊天中已完成的工具步骤下方渲染，取代原始 JSON 包装器并垂直自动调整大小。内联视图最适合用户可以在对话流程中直接查看的聚焦预览、指标图、检查清单和图表。

![Antigravity App 高亮显示一个直接在对话线程内渲染的内联 MCP App 卡片](images/img-01-d09729.png)

### 侧边面板

通过 `com.google.antigravity/ui` 下的 `aux_pane` 入口点，工具会作为持久标签页在活动对话旁边打开。它会在智能体调用该工具时、用户点击已完成步骤上的 **在侧边面板中打开** 时，或通过 **概览** > **插件**、侧边面板 **`+`** 菜单，或 **更多操作**（`⋯`）> **插件** 手动打开。智能体的重复调用会原地实时更新已打开的标签页，而不是用重复卡片弄乱线程；当用户切换标签页或对话时，Antigravity 会在内存中保留最多 5 个隐藏标签页挂载。

![Antigravity App 高亮显示一个停靠在右侧边面板中的持久标签页里的 MCP App 发布看板，位于活动对话旁边](images/img-02-c6b85d.png)

### 侧边栏中的整页

通过 `global` 入口点，工具会注册到左侧边栏的 **插件** 下，并在任何单个对话之外以全宽打开。此表面适合工作区范围的仪表盘、看板和目录，用户无需将它们绑定到单个聊天线程即可浏览。

![Antigravity App 高亮显示左侧边栏中的插件，以及由 global MCP App 入口点打开的整宽工作区画布](images/img-03-a06a9b.png)

### 自定义文件查看器与编辑器

通过 `file` 入口点，工具会认领特定文件扩展名（例如 `.stl` 3D 网格、原理图或自定义可视化格式），并在用户在侧边面板标签页或 artifact 视图中打开匹配文件时替换内置查看器。Antigravity 传递一个不透明的每视图 `antigravity-file://` URI，而不是暴露文件系统路径；它通过宿主读取文件字节，并且只有在编辑磁盘上的本地文件时才授予本地保存回写权限（见[自定义文件查看器与编辑器](https://antigravity.google/docs/mcp-apps#custom-file-viewers-and-editors)）。

![Antigravity App 高亮显示一个自定义文件查看器 MCP App，它使用不透明的 antigravity-file URI 在侧边面板标签页中渲染 prod-cluster.acmetopo](images/img-04-8118ab.png)

## 实际效果

### Vercel MCP App

观看 Vercel 插件如何将纯文本的 `open_deployments` 响应变成聊天内联的交互式 **预览部署（Preview Deployment）** 卡片，将预览 URL 直接附加到下一条提示中，并启动一个实时共享的 **Vercel Sandbox Desktop**，让开发者和智能体可以并排测试桌面和移动宽度的店面。

![](images/img-05-080177.png)

Google Antigravity 中的 Vercel MCP App：聊天内联的预览部署状态卡片，以及用于测试桌面和移动宽度的实时共享 Vercel Sandbox Desktop。

### 全部四个表面演练

以下是 Acme Cloud Deployments MCP App 在 Google Antigravity 平台全部四个表面运行的演练：在聊天中检查内联部署卡片、在侧边面板中打开发布看板以推进金丝雀发布并将上下文附加到输入框、从左侧边栏的 **插件** 切换到整页仪表盘，以及在自定义文件查看器标签页中编辑自定义 `.acmetopo` 文件。

![](images/img-06-8d6501.png)

Antigravity App 中的 MCP Apps：在聊天中检查内联部署卡片、打开侧边面板发布看板以推进金丝雀发布、从侧边栏的插件切换到整页视图，以及在文件查看器标签页中编辑自定义文件类型。

## 已经拥有 MCP Apps 的插件

![Better Stack 标志](images/img-07-f63b27.svg)可观测性

### Better Stack

「在 Antigravity 中使用 MCP Apps，Better Stack 可以把你日志和指标以图表形式直接显示在聊天中。你询问为什么结账变慢了，就能在答案旁边看到延迟峰值，而无需离开编辑器。」

**Šimon Let**，Better Stack 产品工程师

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/betterstack "在 Antigravity Marketplace 中打开 Better Stack")

![CodeRabbit 标志](images/img-08-367b25.svg)开发者工具

### CodeRabbit

「在 Antigravity 中使用 CodeRabbit，你可以直接在编写代码的地方审查并保护代码。MCP 为你的智能体提供了同样的审查工作流。如果你能用 CodeRabbit 做某件事，现在你的智能体也能做到。」

**Nehal Gajraj**，CodeRabbit 研究工程师

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/coderabbit "在 Antigravity Marketplace 中打开 CodeRabbit")

![Datadog 标志](images/img-09-294723.svg)可观测性

### Datadog

「发布变更后，开发者可以问 Antigravity 为什么结账延迟飙升，并得到内联的实时 Datadog 图表，而不是描述该图表的文字段落。他们可以看到回归、追问以缩小到某个服务，并在他们工作的同一处查看更新。」

**Vanessa Siriwalothakul**，Datadog 高级软件工程师

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/datadog "在 Antigravity Marketplace 中打开 Datadog")

![monday.com 标志](images/img-10-e7feb0.svg)生产力与项目管理

### monday.com

「AI 驱动开发的未来不只是更快地写代码；而是共同构建正确的东西。在 Google Antigravity 中使用 monday.com，用户可以连接他们的优先事项，同时让开发进展回到视野中，使技术和业务利益相关者保持一致并协作。」

**Eviathar Moussaffi**，monday.com 研发总监

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/monday "在 Antigravity Marketplace 中打开 monday.com")

![Qodo 标志](images/img-11-2efbb9.png)开发者工具

### Qodo

「Google Antigravity 对 MCP Apps 的支持让 Qodo 能够将交互式代码审查带入编程智能体的工作流。我们正在使用这一开放标准，让开发者从智能体工作的摘要直接到其背后的代码和审查发现，全部在同一对话中完成。」

**Tomer Damti**，Qodo 合作工程负责人

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/qodo "在 Antigravity Marketplace 中打开 Qodo")

![Vercel 标志](images/img-12-941494.svg)云托管与部署

### Vercel

「我们很高兴看到 Antigravity 支持 MCP Apps。开发者可以启动 Vercel Sandbox 并直接在编辑器中控制实时桌面，然后通过 Vercel 部署卡片查看实时状态和构建日志来跟踪部署，全程无需离开 Antigravity。」

**Josh Souphanthong**，Vercel 软件工程师

[在 Antigravity 中打开](antigravity://customizations/marketplaces/antigravity-plugins-partners/plugins/vercel-plugin "在 Antigravity Marketplace 中打开 Vercel")

## 开始使用

要从插件市场开始使用 MCP Apps，在 Antigravity 中打开 **自定义项** > **市场**，安装上述任意插件，并在提示时登录。

想构建自定义插件？Antigravity 包含一个内置的 [`/mcp-app-development`](https://antigravity.google/docs/commands/mcp-app-development) 技能，可用单文件 HTML 前端、MCP 服务器和 `mcp_config.json` 搭建完整插件脚手架。运行以下提示即可开始：

没有打开？[在 Web 中打开](https://antigravity.google.com) · [重试](antigravity://open?prompt=%2Fmcp-app-development%20Build%20an%20MCP%20App%20plugin%20for%20Antigravity%20that%20tracks%20release%20checklist%20items%20inline%20in%20chat%20and%20in%20a%20side%20panel%20board%20using%20%40modelcontextprotocol%2Fext-apps.)

[在 App 中打开](antigravity://open?prompt=%2Fmcp-app-development%20Build%20an%20MCP%20App%20plugin%20for%20Antigravity%20that%20tracks%20release%20checklist%20items%20inline%20in%20chat%20and%20in%20a%20side%20panel%20board%20using%20%40modelcontextprotocol%2Fext-apps.)

[Antigravity 应用（已安装应用）](antigravity://open?prompt=%2Fmcp-app-development%20Build%20an%20MCP%20App%20plugin%20for%20Antigravity%20that%20tracks%20release%20checklist%20items%20inline%20in%20chat%20and%20in%20a%20side%20panel%20board%20using%20%40modelcontextprotocol%2Fext-apps.)[Web 应用（在浏览器中打开）](https://antigravity.google.com)[下载应用](https://antigravity.google/download)

```
/mcp-app-development Build an MCP App plugin for Antigravity that tracks release checklist items inline in chat and in a side panel board using @modelcontextprotocol/ext-apps.
```

关于入口点 schema、自定义文件查看器 API、宿主限制和上游协议参考，见 [MCP Apps 文档](https://antigravity.google/docs/mcp-apps)、[构建插件指南](https://antigravity.google/docs/build-plugins) 以及上游的 [SEP-1865 规范](https://github.com/modelcontextprotocol/ext-apps)。
