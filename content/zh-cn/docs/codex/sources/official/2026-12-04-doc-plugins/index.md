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
collectedAt: 2026-12-04
tags: [扩展机制, 产品形态]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：插件把 skills、MCP 服务器等能力打包成 ChatGPT 与 Codex 共用的可复用工作流，两个产品使用同一个插件目录。插件可含 Skills、MCP servers、Browser extensions 和 Hooks 四类部分；在 Chat 与 Work 的网页、桌面、移动端以及桌面应用的 Codex 中可用，Codex CLI 用 `/plugins` 打开插件浏览器，IDE 扩展不支持插件。目录分为 OpenAI、工作区、Personal 三个标签，安装后新对话中可描述任务或用 `@` 指定插件；Sign in with ChatGPT 处于 beta，支持 Airtable、GitLab、HubSpot、Notion、Supabase、Vercel 等合作方。页面还介绍了 macOS 上的 Apple Messages 插件及其发送审批、API key 登录下的可用范围、卸载方式，并指向构建与提交插件的文档。

**保留理由**：官方对插件构成、安装入口、各端支持差异和权限边界的说明，补充 MCP 与 hooks 页之外的插件整体视图。

---

插件

## 概述

插件把各种能力打包成 ChatGPT 和 Codex 中的可复用工作流。它们可以包含技能（skills）和 MCP 服务器。两个产品使用同一个通用插件目录，因此同一批公开插件可以在它们支持的界面上被发现。

[观看：ChatGPT 中的插件](https://www.youtube.com/watch?v=pKwRNdDtai0)

插件可在网页、桌面和移动端的 ChatGPT 中用于 Chat 和 Work，也可用于 ChatGPT 桌面应用中的 Codex。Codex CLI 也为 Codex 环境提供了插件浏览器。IDE 扩展不支持插件。

在移动端，你可以在 Chat 或 Work 中使用你账户可用的插件。

**致工作区管理员：** 见[工作区连接](https://learn.chatgpt.com/docs/enterprise/shared-connections)，了解如何配置公司管理的应用账户并控制谁可以使用它们。认证方式决定了请求使用哪个外部身份和权限。

标记为 **Desktop only**（仅桌面）的插件需要 ChatGPT 桌面应用。你可以在网页上发现这些插件，
但必须打开 ChatGPT 桌面应用才能安装和使用它们。它们在移动端不可用。

    {"有关安装和使用插件的帮助，见 "}
    [{"ChatGPT 和 Codex 中的插件"}](https://help.openai.com/articles/20001256)
    {"，位于帮助中心。"}
  

<ContentModeSwitch group="codex-surface" id="app">

打开 **Plugins** 标签页来浏览和安装插件。安装后，你可以在 ChatGPT 的 Chat 或 Work 中使用插件，也可以在 Codex 中使用。已安装的插件可以为新对话添加技能和 MCP 工具。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

打开 **Plugins** 标签页来浏览和安装插件。安装后，你可以在 Chat 或 Work 中使用它们。插件可能会提示你连接某个外部服务，之后它的工具才可用。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

在 Codex CLI 中，输入 `/plugins` 打开插件浏览器。从已配置的插件市场安装插件，然后启动一个新会话，再使用它打包的技能或工具。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="ide">

<a id="plugin-directory-in-the-ide-extension"></a>

### 从受支持的界面使用插件

插件在 IDE 扩展中不可用。要浏览和安装 Codex 的插件，请使用 ChatGPT 桌面应用或 Codex CLI。

</ContentModeSwitch>

扩展 ChatGPT 和 Codex 能做的事，例如：

- 安装 Codex Security 插件，扫描已授权的代码并确认可能的漏洞发现。
- 安装 Gmail 插件，以处理 Gmail。
- 安装 Google Drive 插件，以在 Drive、Docs、Sheets 和 Slides 中工作。
- 安装 Slack 插件，以总结频道或起草回复。
- 使用 SVG & 3D Design 插件[创建可编辑的 SVG 图形和 3D 场景](https://learn.chatgpt.com/guides/svg-3d-design)。

一个插件可以包含以下部分中的一个或多个：

- **技能（Skills）：** 用于特定类型工作的可复用指令。ChatGPT 和
  Codex 可以在需要时加载它们，让它们按正确的步骤行事，并为任务使用
  正确的参考资料或辅助脚本。
- **MCP 服务器：** 把 ChatGPT 和 Codex 连接到 GitHub、Slack 或 Google Drive 等系统中工具和
  信息的服务。它们定义工具、强制执行认证、返回结构化数据，并对外部系统
  执行操作。它们可以选择性地包含自定义 UI。
- **浏览器扩展：** 插件为其工作流所需的浏览器能力。
- **Hooks：** 在 Codex 运行时中配置的生命周期节点上运行的命令。插件 hooks 在云编排的 ChatGPT Work 中不受支持。
  同步的 Work 仅支持在 Agent Security 中配置的管理员定义的 MCP hooks；
  见[Work 线程同步兼容性](https://learn.chatgpt.com/docs/enterprise/cloud-local-access#check-compatibility-and-data-requirements)。
  hook 脚本必须存在于执行环境中；在网页上安装插件不会
  部署这些脚本。企业管理员可以通过
  移动设备管理（MDM）部署所需的脚本。在插件 hooks 运行之前，请审查并信任它们。
  设置和管理 hook 策略见 [Hooks](https://learn.chatgpt.com/docs/hooks)。

你可以通过插件市场来源发布插件来分享它们，例如为某个项目或团队准备的仓库市场。关于市场设置、打包和分发指引，见[构建插件](https://developers.openai.com/plugins/build/plugins)。

如果你在构建一个集成，从[构建 MCP 服务器](https://developers.openai.com/plugins/build/mcp-server)开始。
如果插件需要自定义 UI，使用[可选的 UI 指南](https://developers.openai.com/plugins/build/chatgpt-ui)。

## 使用和安装插件

<a id="plugin-directory-in-the-codex-app"></a>

<ContentModeSwitch group="codex-surface" ids="app,web">

### 通用插件目录

ChatGPT 和 Codex 使用同一个公开插件目录。在网页上或 ChatGPT 桌面应用中，打开 **Plugins** 标签页来浏览和安装插件。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web">

插件目录把插件组织成几个标签页：

- **OpenAI：** 由 OpenAI 构建的插件。
- **你的工作区名称：** 由你的工作区提供的插件。
- **Personal：** 个人市场插件，在可用时包括 **Created by me** 和
  **Shared with me** 两个区域。

用单独的 **Installed** 行查看你已经安装的插件。

工作区管理员可以为团队导入并同步一个 GitHub 市场。设置和访问要求见[从 GitHub 导入和同步插件](https://learn.chatgpt.com/docs/enterprise/plugin-management)。

### 安装和使用插件

打开插件目录后：

<WorkflowSteps>

1. 搜索或浏览找到一个插件，然后打开它的详情。
2. 选择加号按钮安装该插件。
3. 如果插件需要 MCP 服务器连接，在提示时连接它。有些插件
   会在安装时要求你认证。另一些会等到你第一次
   使用时才要求。
4. 安装后，开始一个新对话，让 ChatGPT 或 Codex 使用该
   插件。

</WorkflowSteps>

### 用 Sign in with ChatGPT 连接受支持的合作伙伴

**Sign in with ChatGPT**（使用 ChatGPT 登录）正在以 beta 形式向受支持的插件和
合作伙伴网站推出，包括 Airtable、GitLab、HubSpot、Notion、Supabase 和
Vercel。当该选项可用时，在连接插件的过程中选择 **Sign in with ChatGPT**，以创建或关联你在该服务中的账户。

登录只会把你的姓名、电子邮件地址和个人头像（在可用时）分享给合作伙伴。它不会授予插件访问你
数据的权限，也不会自动批准操作。在使用该连接之前，作为单独的步骤审查并批准插件请求的权限。

安装插件后，你可以直接在提示词窗口中使用它：

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,web">

#### 直接描述任务

说出你想要的结果，例如「总结今天的未读 Gmail 会话」或「从 Google Drive 取出最新的发布说明」。

当你想让 ChatGPT 自己为任务选择合适的已安装工具时，用这种方式。

#### 选择一个特定的插件

输入 `@` 来显式调用某个插件或它打包的某个技能。

当你想明确指定 ChatGPT 应该使用哪个插件或技能时，用这种方式。见[技能与插件](https://learn.chatgpt.com/docs/skills-and-plugins)。

</ContentModeSwitch>

<a id="bring-your-own-plugins-in-sites"></a>

### Sites 中的插件

在 Sites 中使用插件，可以构建一个使用每位访问者自己的已连接账户和权限的 Site。设置和访问者
访问要求见[用插件把用户数据带入你的 Site](https://learn.chatgpt.com/docs/sites/data-and-connections#bring-user-data-to-your-site-with-plugins)。

<ContentModeSwitch group="codex-surface" id="app">

### 从 Codex 使用 Apple Messages

Apple Messages 插件在 macOS 版 ChatGPT 桌面应用的所有套餐中可用。
在 Codex 和 ChatGPT Work 中，它可以读取和搜索你 Mac 上的 iMessage、SMS 和
RCS 会话，并通过 Messages 应用代表你发送消息。
它不允许你通过 Messages 远程与 ChatGPT 交互，也不
能在常规的 ChatGPT 对话中工作。

在这个版本中，Messages 插件只包含在 ChatGPT 桌面应用的 Apple Silicon
（arm64）构建中。

<WorkflowSteps>

1. 打开 **Plugins**，找到 Apple Messages 插件并安装它。
2. 开始一个新的 Codex 或 ChatGPT Work 对话，让它查找、总结、起草
   或发送一条消息。
3. 在 ChatGPT 读取 Messages 之前，授予所请求的 macOS 权限。
4. 在允许发送之前，检查消息及其收件人。

</WorkflowSteps>

默认情况下，ChatGPT 只在你批准消息及其收件人之后才发送。选择 **Allow once** 只批准那一次发送。如果你选择
**Always allow sending to this chat**，ChatGPT 就可以向该 Messages 会话发送未来的消息，而无需再次获得发送批准。

对于可能包含不可信或误导性指令的会话，请保留逐次批准。持续批准会移除你在 ChatGPT 以你的名义发送消息之前
最后一次检查消息的机会。只有在你接受这一风险时才使用它。

要恢复逐次批准，打开 **Settings** > **Computer use**，在 **Messages** 旁选择
**Manage**。在 **Always allowed to send** 下，选择该会话旁的垃圾桶图标，然后确认 **Remove**。ChatGPT 之后向该会话发送时
会再次询问。

**已知问题：** 如果你的任务被设为 **Full access** 或以其他方式禁用了
审批提示，Apple Messages 可能无法显示发送所需的确认。请切换到 **Ask for approval** 或 **Approve for me** 后重试。

Apple Messages 在你的 Mac 上运行。它不能直接在网页端或移动端的 ChatGPT、Codex CLI 或 IDE 扩展中使用。

在受管工作区中，管理员可以通过现有的 Computer Use 控制项禁用 Apple Messages。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="cli">

<a id="plugin-directory-in-codex-cli"></a>

### Codex CLI 中的插件浏览器

在 Codex CLI 中，运行以下命令打开插件浏览器：

```text
codex
/plugins
```

CLI 插件浏览器按市场对插件分组。用市场标签页切换来源、打开插件查看详情、安装或卸载市场条目，
并在某个已安装插件上按 <kbd>Space</kbd> 来打开或关闭它。

</ContentModeSwitch>

<a id="api-key-availability"></a>

<ContentModeSwitch group="codex-surface" ids="app,cli">

### API key 可用性

如果你[用 OpenAI API key 登录
Codex](https://learn.chatgpt.com/docs/auth#sign-in-with-an-api-key)，你可以在 Codex CLI 和 ChatGPT 桌面应用中的 Codex 里浏览、安装和管理
受支持的由 OpenAI 精选的插件。部分插件在使用 API key 认证时不可用，因为它们的
连接流程需要不受支持的 OAuth 能力。在 [Platform Usage 页面](https://platform.openai.com/usage)查看插件用量。

</ContentModeSwitch>

### 权限与数据共享如何运作

<ContentModeSwitch group="codex-surface" id="web">

在网页端 ChatGPT 中，Chat 和 Work 使用该对话可用的工作区权限和工具。MCP 服务器仍然需要授权以及对
已连接服务的访问权限。个人连接使用你自己的账户。受支持的
体验可以复用已授权的共享账户连接，而无需你每次输入该账户的凭据。有些方法还要求
经过验证的请求者。检查该连接将使用哪个身份。

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" ids="app,cli">

当一个插件能力通过 Codex 宿主运行时，该宿主的[沙箱与审批策略](https://learn.chatgpt.com/docs/agent-approvals-security)适用。
到外部服务的连接使用该服务自己的认证和
访问控制。

</ContentModeSwitch>

- 打包的技能会在安装后你开始新对话或 CLI 会话时可用。
- 如果插件包含 MCP 服务器，它们可能需要额外设置或
  认证才能使用。
- 当 ChatGPT 通过 MCP 服务器发送数据时，该服务的条款和隐私
  政策适用。

### 移除插件

要移除一个插件，从受支持的插件浏览器中打开它，并在该操作可用时选择
**Uninstall plugin**。工作区安装的插件或默认插件可能不提供该操作；它们由你的工作区管理员
控制。

卸载插件会从该 ChatGPT 或 Codex 环境中移除插件包。单独连接的 MCP 服务器集成在
ChatGPT 中会保持连接，直到你在那里断开它们。

## 构建你自己的插件

要通过 ChatGPT 中的对话创建或编辑插件，从
[构建插件](https://learn.chatgpt.com/docs/build-plugins)开始。当你的工作区可以使用 Plugin Creator 时，这份指南会带你走一遍
描述工作流、添加参考文件、测试它以及在需要时做出修改的过程。

如果你想创建、测试或分发你自己的插件，见
[我们关于构建插件的开发者指南](https://developers.openai.com/plugins/build/plugins)。那一页涵盖本地脚手架、
手动市场设置、工作区共享、插件清单和打包指引。

如果你的插件包含由服务器支撑的能力，见
[构建 MCP 服务器](https://developers.openai.com/plugins/build/mcp-server)。
MCP 工具可以在没有自定义 UI 的情况下工作，也可以在可视化界面有助于工作流时返回 UI。

当你的插件准备好接受评审时，见
[提交插件](https://developers.openai.com/plugins/deploy/submission)，了解 OpenAI Platform 提交流程、所需权限、评审材料、MCP 检查和测试用例
要求。

## 插件指南

- [录制与回放（Record & Replay）](https://learn.chatgpt.com/docs/extend/record-and-replay)：给 ChatGPT 演示一次工作流，
  把它变成一个可复用的技能。
- [Codex Security 插件](https://learn.chatgpt.com/docs/security/plugin)：扫描已授权的代码，
  确认发现，并准备经过评审的修复。
