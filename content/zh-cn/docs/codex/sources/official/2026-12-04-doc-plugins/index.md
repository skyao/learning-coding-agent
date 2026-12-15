---
title: "Codex 文档：插件"
linkTitle: "插件"
date: 2026-12-04
originalTitle: "Plugins"
sourceUrl: "https://learn.chatgpt.com/docs/plugins"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 产品形态]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：新增「Check a plugin in an existing Codex Cloud chat」小节（在 Cloud 会话中检查插件，Cloud 与本地共享公共插件目录，Cloud 无法访问仅本机安装的插件），加入 Capture 说明与 ChatGPT Work 改为 ChatGPT 的措辞更新；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：页面新增 **Check a plugin in an existing Codex Cloud chat** 一节：可在当前对话中问 Codex「Which plugin tools are available here?」或针对具体任务提问，例如“Can you search Google Drive in this chat? Don't run a search.”。本地与 Cloud 对话共享公开插件目录，Codex Cloud 可使用在当前工作区为账户安装并启用的受支持插件；若缺少工具，可在同一工作区的 **Plugins** 标签查看 **Installed** 或工作区标签、安装并在提示时连接服务，再在同一对话重试或新建 Cloud 对话。页面提醒桌面云对话也不能让云环境访问仅安装在本机的插件、本地文件、凭证或桌面工具，并列出检查插件启用、管理员控制、连接账户权限和云环境权限的排查项。概述中还加入 Capture 示例，并保留插件四类组成、通用插件目录、Apple Messages、API key 可用性、卸载和构建插件等原有内容。

**保留理由**：新增 Codex Cloud 对话中检查、安装和排查插件工具的官方步骤，并补充 Capture 插件示例。

---

插件

## 概述

插件把能力打包成 ChatGPT 和 Codex 中可复用的工作流。它们
可以包含 skills 和 MCP 服务器。两款产品使用同一个通用插件
目录，因此相同的公开插件可以在各自支持的
界面中发现。

[观看：ChatGPT 中的插件](https://www.youtube.com/watch?v=pKwRNdDtai0)

插件可用于网页版、桌面端和移动端的 ChatGPT，
以及 ChatGPT 桌面应用中的 Codex。Codex CLI 也有一个面向 Codex 环境的插件浏览器。
IDE 扩展不支持插件。

**面向工作区管理员：** 请参阅[工作区连接](https://learn.chatgpt.com/docs/enterprise/shared-connections)来配置公司管理的应用账户并控制谁可以使用它们。认证方式决定了请求使用哪个外部身份和权限。

标记为 **Desktop only**（仅桌面端）的插件需要 ChatGPT 桌面应用。你可以在网页版中发现这些插件，
但必须打开 ChatGPT 桌面应用才能安装和使用它们。它们
在移动端不可用。

    {"有关安装和使用插件的帮助，请参阅帮助中心的 "}
    [{"ChatGPT 和 Codex 中的插件"}](https://help.openai.com/articles/20001256)
    {"。"}
  

<ContentModeSwitch group="codex-surface" id="app">

打开 **Plugins** 标签来浏览和安装插件。安装后，你
可以在 ChatGPT 或 Codex 中使用插件。已安装的插件可以
为新的聊天添加 skills 和 MCP 工具。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

打开 **Plugins** 标签来浏览和安装插件。安装后，你
可以在聊天中使用它们。插件可能会提示你连接外部
服务，然后其工具才可用。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

在 Codex CLI 中，输入 `/plugins` 打开插件浏览器。从
已配置的 marketplace 安装插件，然后启动新会话，再使用其捆绑的
skills 或工具。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

<a id="plugin-directory-in-the-ide-extension"></a>

### 从受支持的界面使用插件

插件在 IDE 扩展中不可用。要为 Codex 浏览和安装插件，
请使用 ChatGPT 桌面应用或 Codex CLI。

</ContentModeSwitch>

扩展 ChatGPT 和 Codex 可以做的事情，例如：

- 安装 Codex Security 插件来扫描已获授权的代码并确认
  可能的漏洞发现。
- 安装 Gmail 插件来处理 Gmail。
- 安装 Google Drive 插件来跨 Drive、Docs、Sheets 和
  Slides 工作。
- 安装 Slack 插件来总结频道或起草回复。
- 在桌面应用中使用 Capture 来[获取代码的视觉演示](https://learn.chatgpt.com/docs/code-review?surface=app#app-show-a-visual-change-with-capture)。
- 使用 SVG & 3D Design 插件来[创建可编辑的 SVG 图形和 3D 场景](https://learn.chatgpt.com/guides/svg-3d-design)。

插件可以包含以下一个或多个组成部分：

- **Skills：** 用于特定类型工作的可复用指令。ChatGPT 和
  Codex 可以在需要时加载它们，以便针对任务遵循正确的步骤并使用
  合适的参考资料或辅助脚本。
- **MCP 服务器：** 把 ChatGPT 和 Codex 连接到 GitHub、Slack 或 Google Drive 等系统中工具和
  信息的服务。它们定义
  工具、执行认证、返回结构化数据，并对外部系统执行操作。
  它们可以选择性地包含自定义 UI。
- **浏览器扩展：** 插件工作流所需的浏览器能力。
- **Hooks：** 在 Codex 运行时的已配置生命周期节点运行的命令。
  插件 hooks 不支持在云中协调的 ChatGPT 任务。
  同步的 Work 仅支持在 Agent Security 中配置的管理员定义的 MCP hooks；
  请参阅 [Work 对话同步兼容性](https://learn.chatgpt.com/docs/enterprise/cloud-local-access#check-compatibility-and-data-requirements)。
  Hook 脚本必须在执行环境中可用；在网页版安装
  插件不会
  部署这些脚本。企业管理员可以通过
  移动设备管理（MDM）部署所需脚本。在插件 hooks 运行前审阅并信任它们。
  设置和托管 hook 策略请参阅 [Hooks](https://learn.chatgpt.com/docs/hooks)。

你可以通过 marketplace 来源发布插件来共享它们，例如某个项目或团队使用的
repo marketplace。关于 marketplace 设置、打包和分发指南，请参阅
[构建插件](https://developers.openai.com/plugins/build/plugins)。

如果你正在构建集成，请从
[构建 MCP 服务器](https://developers.openai.com/plugins/build/mcp-server)开始。
如果插件需要自定义 UI，请使用
[可选的 UI 指南](https://developers.openai.com/plugins/build/chatgpt-ui)。

## 在现有 Codex Cloud 对话中检查插件

在当前对话中询问 Codex：「这里有哪些可用的插件工具？」
你也可以询问具体任务，例如「你能在这个聊天中
搜索 Google Drive 吗？不要运行搜索。」

本地对话和 Cloud 对话共享公开插件目录。Codex Cloud 可以使用在当前工作区中
为你的账户安装并启用的受支持插件。

如果 Codex 没有列出你需要的工具，请寻找提供该工具的插件。

1. 在网页版或 ChatGPT 桌面应用中，打开同一工作区的 **Plugins** 标签，
   即使该对话没有显示 **Sources**。查看
   **Installed** 或浏览以你的工作区名称标记的标签。
2. 如果你需要安装该插件，打开其详情并选择加号
   按钮。在提示时连接该服务。
3. 在同一个对话中重复你的问题。如果新的工具或 skills 仍然缺失，
   尝试新建一个 Cloud 对话。返回原对话继续处理
   其中的文件。

**Desktop only** 表示你需要 ChatGPT 桌面应用。在那里打开 Cloud 对话
并不会让云环境访问仅安装在你
计算机上的插件，也不会让它访问你的本地文件、凭证或桌面工具。

如果插件缺失或工具无法完成任务，请检查以下设置。

- 如果插件出现在 **Installed** 下，检查它是否已启用。
- 如果你的工作区阻止了该插件
  或操作，请让你的管理员审阅[插件控制](https://learn.chatgpt.com/docs/enterprise/apps-and-connectors)。
- 即使 Codex 列出了该工具，也要检查已连接的账户是否有权限
  执行该任务。
- 对于在云中运行的工具，请检查[云环境的权限](https://learn.chatgpt.com/docs/enterprise/apps-and-connectors#review-permissions-for-the-computer-or-cloud-environment)。

## 使用和安装插件

<a id="plugin-directory-in-the-codex-app"></a>

<ContentModeSwitch group="codex-surface" ids="app,web">

### 通用插件目录

ChatGPT 和 Codex 使用相同的公开插件目录。在网页版或
ChatGPT 桌面应用中，打开 **Plugins** 标签来浏览和安装插件。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web">

插件目录把插件组织到各个标签中：

- **OpenAI：** OpenAI 构建的插件。
- **你的工作区名称：** 你的工作区提供的插件。
- **Personal：** 个人 marketplace 插件，在这些插件可用时包含 **Created by me** 和
  **Shared with me** 分区。

使用单独的 **Installed** 行来查看你已经安装的插件。

工作区管理员可以为团队导入并同步 GitHub marketplace。设置和访问
要求请参阅[从 GitHub 导入和同步插件](https://learn.chatgpt.com/docs/enterprise/plugin-management)。

### 安装和使用插件

打开插件目录后：

<WorkflowSteps>

1. 搜索或浏览一个插件，然后打开其详情。
2. 选择加号按钮安装该插件。
3. 如果插件需要 MCP 服务器连接，在提示时连接它。有些插件
   在安装期间要求你进行认证。其他插件会等到你第一次
   使用它们时再要求。
4. 安装后，开始一个新聊天，让 ChatGPT 或 Codex 使用
   该插件。

</WorkflowSteps>

### 通过 Sign in with ChatGPT 连接受支持的合作伙伴

**Sign in with ChatGPT** 正在受支持的插件和
合作伙伴网站中以 beta 版逐步推出，包括 Airtable、GitLab、HubSpot、Notion、Supabase 和
Vercel。当该选项可用时，在
连接插件时选择 **Sign in with ChatGPT**，以创建或关联你与该服务的账户。

登录只会与合作伙伴分享你的姓名、电子邮件地址和个人头像（在
可用时）。它不会授予插件访问你数据的权限，也不会
自动批准操作。在使用该连接之前，作为单独的一步审阅并批准插件请求的
权限。

安装插件后，你可以直接在提示窗口中使
用它：

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web">

#### 直接描述任务

请求你想要的结果，例如「总结今天未读的 Gmail 讨论串」
或「从 Google Drive 获取最新的发布说明。」

当你希望 ChatGPT 为任务选择合适的已安装工具时，
使用这种方式。

#### 选择特定插件

输入 `@` 显式调用插件或其某个捆绑的 skill。

当你希望明确指定 ChatGPT 应使用哪个插件或 skill 时，
使用这种方式。请参阅 [Skills 与插件](https://learn.chatgpt.com/docs/skills-and-plugins)。

</ContentModeSwitch>

<a id="bring-your-own-plugins-in-sites"></a>

### Sites 中的插件

在 Sites 中使用插件来构建一个使用每位
访客自己已连接账户和权限的 Site。设置和访客
访问要求请参阅[通过插件把用户数据带入你的 Site](https://learn.chatgpt.com/docs/sites/data-and-connections#bring-user-data-to-your-site-with-plugins)。

<ContentModeSwitch group="codex-surface" id="app">

### 从 Codex 使用 Apple Messages

Apple Messages 插件在 macOS 上的 ChatGPT 桌面应用中可用于所有套餐。
它可以读取和搜索你 Mac 上的 iMessage、SMS 和
RCS 聊天，并通过 Messages 应用代表你发送消息。
在有权访问你 Mac 的聊天中使用它。该插件不通过 Messages 为 ChatGPT 提供远程访问。

在此版本中，Messages 插件仅包含在 ChatGPT 桌面应用的 Apple Silicon
（arm64）构建中。

<WorkflowSteps>

1. 打开 **Plugins**，找到 Apple Messages 插件并安装它。
2. 在 ChatGPT 或 Codex 中开始一个新聊天。让它查找、总结、起草或发送消息。
3. 在 ChatGPT 读取 Messages 之前，授予所请求的 macOS 权限。
4. 在允许发送之前，审阅消息及其收件人。

</WorkflowSteps>

默认情况下，ChatGPT 只在你批准消息及其收件人之后才发送消息。
选择 **Allow once** 只批准该次发送。如果你选择
**Always allow sending to this chat**，ChatGPT 可以在无需再次发送批准的情况下向该
Messages 聊天发送以后的消息。

对于可能包含不受信任或误导性指令的聊天，请保留逐次发送批准。
永久批准会移除你在 ChatGPT 以你的身份发送消息之前
审阅消息的最后机会。仅在你接受该风险时使用它。

要恢复逐次发送批准，请打开 **Settings** > **Computer use** 并选择
**Messages** 旁边的 **Manage**。在 **Always allowed to send** 下，选择
该聊天旁边的垃圾桶图标，然后确认 **Remove**。ChatGPT 之后
在向该聊天发送时再次询问。

**已知问题：** 如果你的任务设置为 **Full access** 或通过其他方式禁用了
审批提示，Apple Messages 可能无法显示发送所需的确认。
切换到 **Ask for approval** 或 **Approve for me** 并重试。

Apple Messages 在你的 Mac 上运行。它不能直接在网页版或移动端的 ChatGPT、
Codex CLI 或 IDE 扩展中使用。

在托管工作区中，管理员可以通过
现有的 Computer Use 控件禁用 Apple Messages。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

<a id="plugin-directory-in-codex-cli"></a>

### Codex CLI 中的插件浏览器

在 Codex CLI 中，运行以下命令打开插件浏览器：

```text
codex
/plugins
```

CLI 插件浏览器按 marketplace 对插件分组。使用 marketplace 标签
切换来源、打开插件查看详情、安装或卸载
marketplace 条目，并在已安装的插件上按 <kbd>Space</kbd> 将其开启
或关闭。

</ContentModeSwitch>

<a id="api-key-availability"></a>

<ContentModeSwitch group="codex-surface" ids="app,cli">

### API key 可用性

如果你[使用 OpenAI API key 登录
Codex](https://learn.chatgpt.com/docs/auth#sign-in-with-an-api-key)，你可以在 Codex CLI 和 ChatGPT 桌面应用中的 Codex 中浏览、安装和管理
受支持的 OpenAI 精选插件。部分插件在
使用 API key 认证时不可用，因为它们的
连接流程需要不受支持的 OAuth 能力。请前往
[平台用量页面](https://platform.openai.com/usage)查看插件用量。

</ContentModeSwitch>

### 权限和数据共享的工作方式

<ContentModeSwitch group="codex-surface" id="web">

在网页版中，插件使用你的 ChatGPT 工作区中可用的权限和工具。MCP 服务器仍然需要授权以及访问
已连接服务的权限。个人连接使用你自己的账户。受支持的
体验可以复用已授权的共享账户连接，而无需你每次
输入该账户的凭证。有些方式还要求
经过验证的请求方。请检查连接将使用哪个身份。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli">

当插件能力通过 Codex 主机运行时，主机的[沙箱与
审批策略](https://learn.chatgpt.com/docs/agent-approvals-security)适用。
与外部服务的连接使用该服务自身的认证和
访问控制。

</ContentModeSwitch>

- 捆绑的 skills 会在你安装后开始新的聊天或 CLI 会话时
  变得可用。
- 如果插件包含 MCP 服务器，在你能够使用它们之前可能需要额外的设置或
  认证。
- 当 ChatGPT 通过 MCP 服务器发送数据时，该服务的条款和隐私
  政策适用。

### 移除插件

要移除插件，请从受支持的插件浏览器中打开它，并在该操作
可用时选择 **Uninstall plugin**。工作区安装的或
默认插件可能不提供该操作；你的工作区管理员
控制它们。

卸载插件会从该 ChatGPT 或 Codex
环境中移除插件包。单独连接的 MCP 服务器集成在
ChatGPT 中保持连接，直到你在那里断开它们。

## 构建你自己的插件

要通过 ChatGPT 中的对话创建或编辑插件，请从
[构建插件](https://learn.chatgpt.com/docs/build-plugins)开始。该指南说明了
如何描述工作流、添加参考文件、测试，以及当 Plugin Creator
在你的工作区中可用时如何做出更改。

如果你想创建、测试或分发自己的插件，请参阅
[我们关于构建插件的开发者指南](https://developers.openai.com/plugins/build/plugins)。该页面涵盖本地脚手架、
手动 marketplace 设置、工作区共享、插件清单以及打包
指南。

如果你的插件包含由服务器支持的能力，请参阅
[构建 MCP 服务器](https://developers.openai.com/plugins/build/mcp-server)。
MCP 工具可以不带自定义 UI 工作，也可以在视觉界面有助于
工作流时返回 UI。

当你的插件准备好接受审阅时，请参阅
[提交插件](https://developers.openai.com/plugins/deploy/submission)了解 OpenAI Platform 提交流程、
所需权限、审阅材料、MCP 检查以及测试用例
要求。

## 插件指南

- [录制与回放](https://learn.chatgpt.com/docs/extend/record-and-replay)：向 ChatGPT 演示工作流
  一次，并将其变成可复用的 skill。
- [Codex Security 插件](https://learn.chatgpt.com/docs/security/plugin)：扫描已获授权的代码，
  确认发现，并准备经过审阅的修复。
