---
title: "设置"
linkTitle: "设置"
date: 2026-12-15
originalTitle: "Settings"
sourceUrl: "https://antigravity.google/docs/settings/"
altUrls: ["https://antigravity.google/docs/settings.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：文档汇总 Antigravity App、CLI 与独立 IDE 的设置体系：App 分为全局、项目、独立会话等作用域，提供 Request Review（默认）、Auto 与 Turbo 权限预设以及 Knowledge Work/Software Engineering 两种界面布局，可选的上下文与配额指示器在上下文使用达到 80% 时改变颜色。CLI 将偏好保存在 `~/.gemini/antigravity-cli/settings.json`，只写入非默认值、以 `0600` 权限一次性替换保存，启动时校验失败会显示 Settings Error 并给出三种处理选项；文档还列出 `/config` 面板、渲染模式、仅存于 JSON 的键及默认值（如 `historySize` 为 2000）、键位配置与三个受保护的导航键。IDE 部分说明终端与文件访问边界、严格模式、终端沙箱（macOS 用 Seatbelt，Linux 用内核命名空间，当前默认关闭）以及开启严格模式后沙箱自动启用并拒绝网络。

**保留理由**：系统收录三端设置项、版本门槛、CLI 配置读写与错误恢复规则、键位和沙箱开关，是分析权限边界、配置持久化机制和安全默认值的直接依据。

---

设置

适用平台：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

在 Antigravity 各端配置偏好设置、执行边界、命令权限与工具遥测。

## Antigravity App

### 设置架构

Antigravity 采用分层设置架构，旨在让你能够对开发环境进行细粒度控制。设置分为全局应用偏好设置和相互隔离的项目级边界，以确保稳健的安全性和灵活的工作区配置。

#### 访问设置

你可以使用以下任意方式打开设置面板：

*   **键盘快捷键**：在应用内任意活动界面上，macOS 按 Cmd + ,，Windows 和 Linux 按 Ctrl + ,。
*   **设置搜索**：在设置侧边栏的**搜索设置（Search settings）**框中输入，或 macOS 按 Option + Cmd + ,、Windows 和 Linux 按 Ctrl + Alt + , 直接跳转到某项设置。匹配的设置也会出现在[命令面板（command palette）](https://antigravity.google/docs/search)中。
*   **侧边栏导航**：点击左侧边栏底部的**设置（Settings）**。
*   **项目设置**：点击特定项目旁边的齿轮图标。

注意

默认情况下，如果你打开了活动项目，点击**设置**会自动打开该项目的配置；否则会打开全局设置。

#### 四类设置

设置分为四个独立作用域，以保持配置整洁且相互隔离：

##### 全局设置

全局设置适用于所有工作区：

*   **界面布局（Interface layout）**（`v2.30.0+`，个人 Google 账号）：在**常规（General）** > **界面布局（Interface Layout）**下，在**知识工作（Knowledge Work）**与**软件工程（Software Engineering）**[界面布局](#interface-layout)之间切换。
*   **账号设置**：管理认证会话，并切换遥测（启用或禁用共享交互日志以改进模型）。
*   **全局权限**：适用于所有对话的集中式默认工具边界：
    *   **权限预设（Permission Preset）**：选择**请求审批（Request Review）**（_默认_；从 `v2.39.0` 起与原来的**默认（Default）**预设合并）、**自动（Auto）**（macOS 和 Linux 为 `v2.23.0+`，Windows 为 `v2.26.0+`）或**极速（Turbo）**。你也可以在消息输入框的权限选择器中选择预设，这会覆盖**当前对话**（或从主页启动的下一个对话）的预设，而不改变全局或项目默认值。要将对话恢复为已配置的默认设置，请选择标有**来自设置（From settings）**的预设。
    *   细粒度的允许、询问和拒绝规则（参见**[Agent 权限（Agent permissions）](https://antigravity.google/docs/permissions)**）。
*   **外观（Appearance）**：在**外观** > **高级设置（Advanced Settings）** > **聊天布局（Chat Layout）**下自定义视觉主题、面板布局，以及诸如[上下文与配额指示器](#context-and-quota-indicator)之类的可选界面控件。
*   **浏览器（Browser）**（`v2.30.0+`）：在**设置** > **浏览器**下配置**打开链接的位置（Open Links In）**、**下载位置（Download Location）**、**浏览历史（Browsing History）**和**浏览器操作规则（Browser Actuation Rules）**（参见**[浏览器使用（Browser use）](https://antigravity.google/docs/browser#configure-browser-settings)**）。
*   **模型（Models）**：查看模型配额，切换 AI 额度超额使用，在**设置** > **模型** > **API 密钥（API Keys）**下配置个人 Gemini API 密钥（`v2.38.0+`，仅限个人 Google 账号；参见**[使用自己的 Gemini API 密钥（Bring your own Gemini API key）](https://antigravity.google/docs/models#bring-your-own-gemini-api-key)**），以及在 Google AI Pro 和 Ultra 上于**设置** > **模型** > **编排器设置（Orchestrator Settings）**下配置默认的**编排器模型（Orchestrator Model）**和**执行器模型（Executor Model）**选项及其思考级别（参见**[选择模型（Choose a model）](https://antigravity.google/docs/models#orchestrator)**）。

要跨工作区安装或管理插件、MCP 服务器、技能、规则和自定义 agent，请打开左侧边栏中的**自定义（Customizations）**，而不是**设置**。

注意

商业和企业账号（包括 [Gemini Enterprise 中的 Antigravity](https://antigravity.google/docs/enterprise)）使用[先前的权限设置（previous permission settings）](https://antigravity.google/docs/agent-settings#previous-permission-settings)，而不是**权限预设**。

##### 项目设置

项目设置仅在特定项目的作用域内适用：

*   **文件夹（Folders）**：定义与项目关联的本地文件夹列表。Antigravity 会自动检测这些文件夹的 Git 配置，以处理对话目标：
    *   **本地（Local）**：在新对话视图中选择此项，直接在现有文件夹中工作。
    *   **工作树（Worktree）**：选择此项，在文件夹中启动一个新的工作树。如果某个文件夹没有 Git，则改用现有的本地文件夹。
*   **Agent 设置**：配置项目特定的 agent 行为：
    *   **权限设置**（更新后的权限系统）：选择项目的**权限预设**——**继承全局（Inherit Global）**、**请求审批**（`v2.39.0+` 与原来的**默认**预设合并）、**自动**（macOS 和 Linux 为 `v2.23.0+`，Windows 为 `v2.26.0+`）或**极速**——控制 agent 如何运行 shell 命令、访问文件以及使用[终端沙箱（terminal sandbox）](https://antigravity.google/docs/sandbox)（参见**[Agent 权限](https://antigravity.google/docs/permissions)**和**[Agent 设置](https://antigravity.google/docs/agent-settings)**）。
    *   **终端执行策略（Terminal execution policy）**（[先前的权限设置](https://antigravity.google/docs/agent-settings#previous-permission-settings)）：控制 agent 如何运行 shell 命令。
    *   **文件夹外文件访问策略（Outside of folder file access policy）**（先前的权限设置）：定义 agent 如何访问项目边界之外的文件（始终允许（Always Allow）、始终询问（Always Ask）或始终拒绝（Always Deny））。
    *   **沙箱模式（Sandbox mode）**（先前的权限设置）：在自定义安全预设中打开或关闭终端沙箱容器（参见**[终端沙箱（Terminal sandbox）](https://antigravity.google/docs/sandbox)**）。
*   **项目级权限**：在项目层级配置权限。与 agent 交互时，你会积累权限请求，这些请求可以自动添加到项目权限中。
*   **自定义（Customizations）**：派生自全局自定义和项目特定的自定义。你可以查看来自添加到项目的每个文件夹的所有技能。

##### 独立对话

你也可以在项目之外启动对话：

*   **行为**：独立对话没有可配置的文件夹，而是在本地临时目录中运行。
*   **设置**：独立对话可以拥有自己的设置（如终端执行、文件访问策略和权限），与项目类似，但独立于任何项目结构运行。

##### 其他

访问快捷键和反馈工具：

*   **快捷键（Shortcuts）**：查看并自定义键盘快捷键配置。
*   **反馈（Feedback）**：访问反馈表单以直接向团队发送报告，或在消息输入框中提交 `/feedback`。

### 常用应用设置

使用这些设置自定义输入框行为、通知、排版和账号隐私：

| 设置 | 分区 | 描述 |
| --- | --- | --- |
| **发送消息（Send message）** | **常规** | 选择在输入框中按 Enter 还是 Cmd + Enter（macOS）/ Ctrl + Enter（Windows 和 Linux）发送消息。 |
| **排队消息（Queued messages）** | **常规** | 选择**排队（Queue）**暂存轮次中途发送的消息直至当前轮次结束，或选择**立即发送（Send Immediately）**在当前工具调用结束后立即送达。 |
| **为 agent 启用通知（Enable notifications for agent）** | **通知（Notifications）** | 在需要你采取操作或 agent 完成时显示系统通知。 |
| **为 agent 启用声音（Enable sounds for agent）**与**音量（Volume）** | **通知** | 在需要你采取操作或 agent 完成时播放提示音，并调整音量滑块。 |
| **字体（Font）**与**字号（Font size）** | **外观** | 选择界面字体族和 UI 字号（`12px`、`14px` 或 `16px`）。 |
| **对话宽度（Conversation width）**与 **Markdown 产物宽度（Markdown artifact width）** | **外观** | 配置面板最大宽度，包括用于全宽布局的**填充（Fill）**。 |
| **屏幕阅读器模式（Screen reader mode）** | **外观** | 针对屏幕阅读器优化界面和终端输出。 |
| **隐藏姓名和邮箱（Hide name and email）** | **账号（Account）** | 在问候语、设置和反馈界面中隐藏你的姓名、邮箱地址和头像。 |

### 界面布局

使用个人 Google 账号登录时，**设置** > **常规** > **界面布局**（`v2.30.0+`）可让你在 Antigravity App 的两种界面配置之间选择：

*   **知识工作（Knowledge Work）**：_用于研究、写作和日常任务的简化界面。_ 保持对对话、文档、产物和文件夹输出的关注，同时隐藏 Git、终端和代码差异控件。
*   **软件工程（Software Engineering）**：_用于编码、开发者工具和管理 agent 的完整界面。_ 展示 Git 工作树和分支控件、内联差异和变更审查、集成终端、子 agent 卡片以及完整的自定义列表。

![Antigravity App 设置中的常规页面，显示“界面布局”下 Knowledge Work 被选中、旁边是 Software Engineering，下方是全局权限和执行设置](images/img-01-32a56d.png)

使用个人 Google 账号进行[首次启动设置（first-launch setup）](https://antigravity.google/docs/getting-started)时，Antigravity 会根据你选择的角色挑选初始布局（选择 _Knowledge Work_、_Science_、_Design_ 和 _Other_ 时为**知识工作**；选择 _Software Engineering_ 和 _Data & Analytics_ 时为**软件工程**），如果点击**跳过（Skip）**则从**软件工程**开始。商业账号和 [Gemini Enterprise](https://antigravity.google/docs/enterprise) 账号始终使用**软件工程**布局，并且设置中不显示**界面布局**。

切换布局会立即更新已打开和新开的对话，无需重启应用。两种布局运行完全相同的 agent，并支持相同的[模型](https://antigravity.google/docs/models)、[权限预设](https://antigravity.google/docs/permissions)、[技能](https://antigravity.google/docs/skills)、[规则](https://antigravity.google/docs/rules)、[MCP 服务器](https://antigravity.google/docs/mcp)和[插件](https://antigravity.google/docs/plugins)——切换只会改变界面中显示哪些控件：

| 区域 | 软件工程 | 知识工作 |
| --- | --- | --- |
| **项目与文件夹** | 在 Git 仓库中提示选择**本地**或**新工作树（New worktree）**模式；显示 Git 分支选择器、GitHub 控件和**在 IDE 中打开（Open in IDE）**；分叉（fork）可以指向新的工作树。 | 直接在项目的文件夹中运行，不提示工作树或 Git 分支；隐藏 GitHub 和**在 IDE 中打开**控件；分叉保留在当前文件夹（_在此文件夹中分叉对话_）。 |
| **对话与审批** | 在线程中保留可展开的 `Worked for` 工具组、内联代码差异、行数和子 agent 卡片；权限提示包含原始命令规则编辑器。 | 在 agent 工作时显示一条实时进度行，响应完成后清除，保持对回复和产物的关注；权限提示以通俗语言给出摘要。 |
| **侧边面板与总览面板** | **总览（Overview）**包含**审查（Review）**、**文件（Files）**、**终端（Terminal）**和**插件（Plugins）**行，一个**自定义分区（Customize Sections）**菜单，以及**子 agent（Subagents）**、**后台任务（Background Tasks）**、**目标（Goals）**、**文档（Documents）**、**产物（Artifacts）**、**链接（Links）**、**修改的文件（Modified Files）**和**上传（Uploads）**分区。 | **总览**在对话产生输出之前保持隐藏，省略**审查**、**终端**和**自定义分区**，将**文件**侧边栏树标记为**文件夹（Folders）**，并聚焦于**文档**、**产物**、**链接**、**上传**和**后台任务**。 |
| **自定义（`已安装（Installed）`标签页）** | 列出已安装的**插件**、**技能与规则（Skills & Rules）**、**自定义 Agent（Custom Agents）**和 **MCP 服务器**。 | 仅列出已安装的**插件**（已安装的技能、规则、自定义 agent 和 MCP 工具仍在后台保持活动）。 |
| **设置** | 直接显示开发者子项（**终端**、**工作区（Workspaces）**和**实验室（Labs）**）以及详细的权限规则。 | 将高级权限规则和开发者子项收在**设置** > **常规**及项目设置中的**高级设置**之后，并隐藏**外观** > **对话步骤（Conversation Steps）**开关和代码语法预览。 |

关于知识工作工作区的引导式第 1 天导览，请参阅[知识工作入门（Getting started with Knowledge Work）](https://antigravity.google/docs/learn/knowledge-work)。

### 上下文与配额指示器

使用个人 Google 账号登录时，你可以在对话输入框中启用可选的实时用量指示器，在不离开对话的情况下监控上下文窗口使用情况和模型配额：

1.  打开**设置** > **外观**并展开**高级设置**。
2.  在**聊天布局**下，打开**上下文与配额指示器（Context and quota indicator）**（默认关闭）。

启用后——并且在对话至少有一次模型响应后——发送按钮旁会出现一个圆形进度环。当上下文使用率达到 80% 或更高时，圆环会变为警告色。

点击圆环可打开用量弹出框：

*   **上下文窗口（Context Window）**：显示已用百分比、token 数、分段进度条，以及**指令与工具（Instructions and tools）**、**对话（Conversation）**和**可用容量（Free）**的明细。如果自上次响应以来对话被压缩过，弹出框会提示 token 数将在下次响应后刷新。
*   **用量（Usage）**：显示各模型组的剩余配额（例如 5 小时和每周上限）。你还可以随时在**设置** > **模型**下查看完整的模型配额卡片并打开或关闭 AI 额度超额使用（参见**[套餐与配额（Plans and quotas）](https://antigravity.google/docs/plans)**）。

![Antigravity App 输入框，发送按钮旁显示上下文与配额圆环，用量弹出框已打开，展示上下文窗口的 token 明细和用量的模型配额上限](images/img-02-09f390.png)

注意

**上下文与配额指示器**仅适用于个人 Google 账号，商业账号或 [Gemini Enterprise](https://antigravity.google/docs/enterprise) 账号不显示。

### 数据收集设置

**启用遥测（Enable Telemetry）**设置位于设置面板的**账号**分区。打开后，Antigravity 会收集交互数据，用于评估、开发和改进 Antigravity 及支持 Antigravity 的模型。

## Antigravity CLI

配置持久偏好设置、自定义键盘快捷键、切换终端显示缓冲区，以及管理运行时 CLI 参数覆盖。

### 设置偏好

Antigravity CLI 将用户偏好存储在一个精简、向前兼容的 JSON 配置文件中。

#### 配置文件位置

持久设置以纯 JSON 格式保存：

```text
~/.gemini/antigravity-cli/settings.json
```

CLI 采用**稀疏持久化（sparse persistence）**，只将不同于系统默认值的值写入磁盘。这使你的配置文件保持整洁、精简，并与未来更新完全向前兼容。

#### 编辑器自动补全与校验

Antigravity 发布了 `settings.json` 的 [JSON Schema](https://antigravity.google/schemas/v1/settings.json)。支持 JSON Schema 的编辑器（如 VS Code 和 JetBrains IDE）会使用它来实现自动补全、悬停说明和校验。要启用它，请在文件顶部添加 `$schema` 键：

```json
{
  "$schema": "https://antigravity.google/schemas/v1/settings.json",
  "agentMode": "accept-edits",
  "colorScheme": "tokyo night",
  "notifications": true
}
```

CLI 会忽略 `$schema`，并在保存文件时保留它。

#### 其他配置文件

键盘快捷键、钩子、MCP 服务器和插件在各自的文件中配置：

*   **键盘快捷键**：`~/.gemini/antigravity-cli/keybindings.json`。`/keybindings` 会在编辑器中打开该文件。参见[键位配置](#keybindings-configuration)。
*   **钩子（Hooks）**：所有工作区使用 `~/.gemini/config/hooks.json`，单个工作区使用 `<workspace>/.agents/hooks.json`。`/hooks` 可添加、编辑以及打开或关闭钩子，并将新钩子保存到全局文件。钩子不放入 `settings.json`：CLI 会在那里保留一个 `hooks` 键，但从不加载它。参见[钩子（Hooks）](https://antigravity.google/docs/hooks?tab=cli)。
*   **MCP 服务器**：所有工作区使用 `~/.gemini/config/mcp_config.json`，可用 `/mcp` 管理；单个工作区使用 `<workspace>/.agents/mcp_config.json`。请使用与全局服务器不同的名称：当两个文件使用相同名称时，已在运行的服务器会保留该名称。参见 [MCP](https://antigravity.google/docs/mcp?tab=cli)。
*   **插件（Plugins）**：安装在 `~/.gemini/config/plugins/<plugin>/`，单个工作区则在 `<workspace>/.agents/plugins/<plugin>/`。每个插件可以有一个 `plugin.json` 清单，其说明见[插件清单 schema（plugin manifest schema）](https://antigravity.google/schemas/v1/plugin.json)。参见[插件（Plugins）](https://antigravity.google/docs/plugins?tab=cli)。

#### CLI 如何读取和保存 settings.json

*   **只保存非默认值。** 当你通过 `/config`、`/model`、`/effort`、`/thinking`、`/statusline`、`/title` 或 `/permissions` 更改设置，或在权限提示中选择始终允许或始终拒绝某个操作时，CLI 只保存值不同于默认值的键。将选项设回默认值会移除对应的键。CLI 会一步替换该文件，并使其仅对你的用户可读（`0600`）。
*   **文件在启动时会被规范化。** 当 CLI 启动时文件有效，它会按自己的格式重写文件，这也会移除设为默认值的键。
*   **未知键会保留。** CLI 会忽略它不认识的键（例如 `$schema` 或来自更新版本的设置），并在保存文件时保留它们。
*   **问题会在会话开始前报告。** 如果某个键类型错误或值无法识别，或者文件不是有效的 JSON，CLI 会打开**设置错误（Settings Error）**界面，指出文件名和问题。在你选择如何处理之前，文件不会被更改。

例如，无法识别的 `colorScheme` 值会打开此界面：

![无法识别的 colorScheme 值所触发的设置错误界面，提供退出、以默认值继续或覆盖文件的选项](images/img-03-ea7bec.png)

该界面提供三种选择：

*   **退出并手动修复**：退出 CLI，以便你编辑文件。
*   **本次会话以默认值继续**：在不更改文件的情况下启动会话。对于无效值，CLI 对该键使用默认值并应用其余设置，下次保存设置时就会丢弃该无效值。如果文件不是有效的 JSON，CLI 会使用所有默认值，并在你修复文件之前不保存任何设置更改。
*   **用默认值覆盖文件**：确认后，将文件的副本保存到其旁边，命名为 `settings.json.corrupted.<timestamp>`，并将所有设置重置为其默认值，包括文件中的权限规则。

#### 交互式设置面板

要在活动的终端会话中直接编辑设置而无需打开原始 JSON 文件：

1.  在提示面板中输入 `/config`（或其别名 `/settings`）并按 Enter。**设置**面板会在提示下方打开，并列出每项设置及其当前值：
    
    ![交互式设置面板](images/img-04-02dc27.png)
    
2.  使用 ↑/↓ 在可用选项之间导航，或直接输入以在**搜索（Search）**中筛选列表。
    
3.  按 ←/→ 更改高亮的设置，或按 Enter 打开其选项，高亮一个值，再按 Enter 保存。更改会立即保存。
    
4.  按 Esc 关闭面板。如果你在**搜索**中输入了内容，第一次按 Esc 会清除它。在打开的选项列表中，Esc 会取消。
    

### 命令行覆盖

你可以使用 CLI 命令行标志为单个终端会话临时覆盖持久偏好设置：

```bash
agy --sandbox --model="Gemini 4 Hydrogen"
```

当某个标志覆盖某项设置时，`/config` 会在该设置的值后注明该标志。例如，使用 `--sandbox` 时：

```text
Sandbox Mode                 on (overridden by --sandbox)
```

标志覆盖仅适用于当前会话，不会保存到 `settings.json`。

要在不编辑磁盘文件的情况下为单个会话覆盖任意 `settings.json` 键，请向 `--settings` 传入一个内联 JSON 对象（以 `{` 开头）或一个 JSON 文件路径：

```bash
agy --settings '{"showThinking": true, "usageIndicators": ["context"]}'
agy --settings ./session-settings.json
```

通过 `--settings` 提供的值会依据 `settings.json` schema 进行校验，仅适用于当前会话，且永远不会保存回磁盘。

### 视觉渲染模式

TUI 以两种视觉模式之一渲染，由 `/config` 中的**渲染模式（Rendering Mode）**（`altScreenMode`）选项设置。

#### 备用屏幕模式（`always`）

此模式使用终端的备用缓冲区打开一个专用显示屏幕，创建一个沉浸式的独立应用界面：

*   **主要特性**：集成回滚缓冲区、支持鼠标滚轮滚动、自定义渲染的滚动条，以及退出时干净地恢复终端状态。
*   **最适合**：在高级终端模拟器（如 iTerm2、Ghostty 或 WezTerm）中的标准本地开发会话。

#### 内联模式（`never`）

此模式直接在终端标准 stdout 管道中顺序渲染输出：

*   **主要特性**：将完整会话历史保留在模拟器的原生回滚缓冲区中，不捕获鼠标输入，并与标准命令输出无缝共存。
*   **最适合**：远程 SSH 终端、终端复用器（如 `tmux` 或 `screen`）以及低带宽远程会话。

注意

**默认渲染**：当渲染模式设为 `default`（在 `/config` 中为**原生终端（内联）**）时，对话以内联方式渲染，差异查看器、产物查看器和 `/help` 等全屏视图在备用屏幕中打开。在 `settings.json` 中将 `altScreenMode` 设为 `never` 会让这些视图也保持内联显示。如果你的终端不支持备用屏幕，CLI 始终以内联方式渲染。

### 配置选项参考

交互式设置面板（`/config`）和 `settings.json` 让你可以在多个类别中自定义 CLI 的行为。每个选项都在括号中列出其 `settings.json` 键。关于所有键及其类型和默认值的统一表格，请参阅 [CLI 参考（CLI reference）](https://antigravity.google/docs/cli/reference#configuration-keys-settingsjson)。

#### 安全与权限

管理 agent 如何与你的系统和代码库交互：

*   **Agent 模式（Agent Mode，`agentMode`）**：控制用于文件编辑、命令评估和规划的会话执行模式（也可以在每个会话中用 `--mode` 设置，或用 Shift + Tab 循环切换；参见[选择执行模式（Choose an execution mode）](https://antigravity.google/docs/cli/modes)）：
    *   `auto`（自 `v1.5.7` 提供 `auto` 模式起为默认值）：自动批准工作区文件编辑，在 `v1.5.14+` 中允许读取工作区外的文件而不提示，自动批准其他 VCS 仓库中的安全编辑以及安全非隐藏、非系统路径上的非替换性新增（其他工作区外写入仍会请求批准），默认在[终端沙箱](https://antigravity.google/docs/sandbox)内运行终端命令，并自动评估需要到沙箱外运行的命令，使安全、可逆的命令无需提示即可运行，而高风险或不可逆的命令则暂停等待批准（右下角状态栏显示为 `auto`，提示输入框中显示 `Auto mode: edits & safe commands auto-approved (shift+tab to cycle)`）。
    *   `default`（在 `/config` 中选择 `default`，或将 `agentMode` 设为 `""`）：在修改或创建文件前提示进行交互式差异审查，并遵循 `toolPermission` 处理命令。
    *   `accept-edits`：自动批准工作区文件编辑和创建，同时继续遵循 `toolPermission` 处理命令。
    *   `plan`：在前面加上 `/plan`，使 agent 在编辑前分析代码库并列出计划。
*   **工具权限（Tool Permission，`toolPermission`）**：控制在 `auto` 模式之外 agent 在使用工具前何时请求你的批准（以及 `strict` 和 `always-proceed` 覆盖项）。[权限](#permissions)中的拒绝规则会在所有模式下阻止操作：
    *   `request-review`（默认 `toolPermission` 值）：在运行写入、bash、web 或 MCP 工具前请求你的批准，除非有允许规则覆盖该操作。
    *   `proceed-in-sandbox`：当沙箱模式开启且命令在终端沙箱内运行时，不提示而直接运行终端命令；否则提示审查。
    *   `strict`：在每个工具操作前都提示，包括文件读取，即使有允许规则匹配（覆盖 `auto` 模式）。
    *   `always-proceed`：不提示而直接运行终端命令、web 请求和 MCP 工具，除非操作匹配询问或拒绝规则（风险最高，谨慎使用；覆盖 `auto` 模式）。
*   **产物审查（Artifact Review，`artifactReviewPolicy`）**：控制当 agent 就某个产物（例如实施计划）征求反馈时，是否停下来等待你的审查后再继续。它不影响由 Agent 模式控制的文件编辑：
    *   `asks-for-review`（默认；在 `/config` 中为**请求审查（asks for review）**）：agent 始终等待你的审查。
    *   `agent-decides`（**由 agent 决定（agent decides）**）：目前行为与 `asks-for-review` 相同。
    *   `always-proceed`（**始终继续（always proceeds）**）：agent 不等待你的审查直接继续。
*   **沙箱模式（Sandbox Mode，`enableTerminalSandbox`）**：启用（`on`）后，将所有由 agent 发起的终端命令限制在安全的操作系统容器中。当 `auto` 模式处于活动状态时，终端沙箱会自动启用，并且只有需要到沙箱外运行的命令才会被评估是否自动批准。
*   **非工作区访问（Non-Workspace Access，`allowNonWorkspaceAccess`）**：启用（`on`）后，允许 agent 读取和编辑工作区文件夹之外的文件，受你的工具权限、Agent 模式和权限规则约束（在 `v1.5.14+` 的 `auto` 模式下，默认已经允许读取工作区外的文件，并且其他 VCS 仓库中的安全编辑以及安全非隐藏、非系统路径上的非替换性新增会自动批准；除非启用此设置或有 `write_file` 允许规则匹配，否则其他工作区外写入仍会请求批准）。为安全起见，默认设为 `off`。

注意

`auto` 模式在**macOS 和 Linux** 上从 `v1.3.5+` 起可用，在 **Windows** 上从 `v1.4.4+` 起可用，商业和企业账号除外。如果在 `auto` 不可用的环境中将 `agentMode` 设为 `auto`，CLI 会以 `default` 模式启动。从 `v1.4.4` 起，如果你的机器上沙箱不可用（例如 Windows 10、较早的 Windows 11 版本，或阻止非特权用户命名空间的 Linux 主机和某些容器），沙箱模式将不起作用，`/config` 会将其与 `proceed-in-sandbox` 和 `auto` 一并隐藏，并且保存的 `proceed-in-sandbox` 行为等同于 `request-review`。

#### 显示与渲染

自定义 TUI 的视觉体验：

*   **渲染模式（`altScreenMode`）**：控制 TUI 如何使用你的终端：
    
    *   `default`（**原生终端（内联）**）：在终端回滚缓冲区中内联渲染对话，并在备用屏幕中打开差异查看器等全屏视图。
    *   `always`（**无闪烁（备用屏幕）**）：在整个备用屏幕中运行 TUI，拥有独立的回滚缓冲区、鼠标滚轮滚动和滚动条。
    *   `never`（仅 `settings.json`）：从不使用备用屏幕，即使是全屏视图。
*   **配色方案（Color Scheme，`colorScheme`）**：选择视觉主题：`terminal`（默认；使用终端自身的颜色）、`light`、`solarized light`、`colorblind-friendly light`、`dark`、`solarized dark`、`colorblind-friendly dark`、`tokyo night` 或 `adaptive`（`v1.5.23+`）。使用 `adaptive` 时，CLI 会在终端背景变化时在浅色方案（`lightColorScheme`，默认 `light`）和深色方案（`darkColorScheme`，默认 `dark`）之间切换。在终端报告其背景之前，`adaptive` 使用 `terminal`。在 `/config` 中选择 `adaptive` 会打开**配色方案**页面，让你同时选择两者。
    
*   **动画速度（Animation Speed，`runningLightSpeed`）**：调整进度指示器动画的速度（`fast`、`medium`（默认）、`slow` 或 `off`）。
    
*   **详细程度（Verbosity，`verbosity`）**：控制对话中显示多少 agent 的工作：
    
    *   `high`：完整显示每次工具调用、命令和思考过程。
    *   `medium`（默认）：将相关工具调用和思考分组成简短摘要，同时保持命令和响应可见。
    *   `low`：仅显示 agent 的响应，并将工具活动折叠为 token 用量摘要。
*   **显示活动任务（Show Active Tasks，`hideActiveItems`）**：在提示框下方显示活动的子 agent 和后台任务。默认开启；关闭会保存 `"hideActiveItems": true`。
    
*   **选择时复制（Copy on Select，`copyOnSelect`）**：在备用屏幕模式下，松开鼠标选择时会将文本复制到剪贴板。默认开启。关闭时，产物查看器使用终端自身的文本选择功能。
    
*   **用量指示器（Usage Indicators，`usageIndicators`）**：围绕提示的可选实时用量读数（默认关闭，`[]`）。在 `/config` 中选择**用量指示器**，用空格切换复选框以在提示周围实时预览，按 Enter 保存（按 Esc 取消并清除预览，或取消勾选所有项／设置 `"usageIndicators": []` 将其关闭）：
    
    *   `context`（**上下文窗口**）：在底部提示分隔线右侧显示活动对话上下文窗口使用率的四舍五入百分比，并与模型的自动压缩上限对齐（例如 `ctx 42%`），即使配置了自定义 `statusLine` 命令也会显示。
    *   `quota`（**模型配额**）：在内置状态栏中模型之后显示活动模型的剩余配额条和百分比（例如 `▇ 82%`）。
    *   `reset`（**配额重置时间**）：在内置状态栏中显示活动模型配额重置前的剩余时间（例如与配额并排显示 `(3h)`，或单独显示 `resets 3h`）。当自定义 `statusLine` 命令替换内置状态栏时，除非 `stack_with_default` 为 `true`，否则不显示 `quota` 和 `reset`。
    
    ![Antigravity CLI 显示可选的用量指示器，底部提示分隔线上为 ctx 25.4k/1M，状态栏中有 78% 配额条和 6h 重置倒计时](images/img-05-96a9d7.png)
    

#### 编辑器与通知

配置与宿主环境的集成：

*   **编辑器（`editor`）**：CLI 为产物和文件打开的外部编辑器，也用于撰写提示词（Ctrl + G）。默认为 `auto`，它会使用 `$EDITOR`；如果未设置，则在 macOS 和 Linux 上回退到 `vim`，在 Windows 上回退到 `edit`，然后是 `notepad`。你也可以选择 `vim` 或 `emacs`，或用**其他…（other…）**输入另一个命令。
*   **编辑器模式（Editor Mode，`editorMode`）**：CLI 提示框本身内部使用的编辑模型。默认为 `default`（扁平文本编辑）；设为 `vim` 可启用模态编辑。参见[Vim 编辑器模式（Vim editor mode）](https://antigravity.google/docs/cli/vim-editor-mode)。这与上面的 `editor` 设置无关，后者只选择外部程序。
*   **编辑器模式 › 插入优先（`vimInsertFirst`）**：当编辑器模式为 `vim` 时出现。启用后，提示以插入模式开始，单独按 Enter 即可提交。默认关闭。
*   **通知（`notifications`）**：启用（`on`）后，当 agent 需要你的批准或回答、或完成一轮时，会响铃并显示桌面通知。默认关闭。
*   **终端进度条（`AGY_CLI_OSC94`）**：在受支持的终端中自动发出 OSC 9;4 进度条序列（本地支持 **Ghostty**、**iTerm2 3.6.6+**、**Windows Terminal** 和 **ConEmu**；通过 SSH 支持 **Ghostty** 和 **iTerm2 3.6.6+**），让终端标签页或任务栏显示会话何时需要输入、遇到错误或正在采集语音。在终端复用器（`tmux`、`screen`、Zellij、`shpool`）和未知终端中会跳过。没有 `/config` 设置；可通过 `AGY_CLI_OSC94=on` 或 `AGY_CLI_OSC94=off` 覆盖自动检测。完整的状态映射参见[终端进度条（OSC 9;4）](https://antigravity.google/docs/cli/statusline#terminal-progress-bar-osc-94)。
*   **终端图形（`AGY_CLI_GRAPHICS`）**：覆盖内联终端图形的自动检测（取代较旧的 `CLI_GRAPHICS` 变量）。设置 `AGY_CLI_GRAPHICS=kitty` 或 `AGY_CLI_GRAPHICS=iterm2` 可强制使用图形协议，或设置 `off`、`none`、`false` 或 `0` 禁用内联图形。在 `tmux` 3.3+ 中，自动检测会让内联图形保持关闭；要启用可选的 Kitty 图形透传，请在 `tmux` 配置中添加 `set -g allow-passthrough on`，并使用 `AGY_CLI_GRAPHICS=kitty` 启动。

#### 对话

控制后续消息如何发送以及过往对话如何列出：

*   **排队消息（`queuedMessages`）**：控制 agent 正在工作时发送的消息如何处理。`queue`（默认，**排队**）将其暂存至当前轮次结束，`send-immediately`（**立即发送**）将其发送到当前轮次中，使 agent 在当前步骤结束后读取。按 Alt + M 可将单条消息以相反方式发送。
*   **对话选择器分组（Conversation Picker Grouping，`pickerGrouping`）**：控制 [`/resume`](https://antigravity.google/docs/cli/commands/resume) 选择器如何列出对话。`none`（默认）显示单个列表，最新的在前；`grouped` 按工作区对对话分组。在选择器中按 Ctrl + F 可仅为该会话切换视图。

#### AI 额度与反馈

管理用量、提示和遥测：

*   **使用 AI 额度（`useG1Credits`）**：启用（`on`）后，允许 CLI 在你的套餐配额用完后使用 AI 额度进行模型请求。默认关闭。商业账号不显示此选项。
*   **启用遥测**：启用（`on`）后，CLI 会收集使用数据以帮助 Google 改进 Antigravity。此选择随你的账号保存，而不是保存在 `settings.json` 中，并且在商业账号中始终关闭。
*   **显示提示（Show Tips，`showTips`）**：切换在 agent 生成响应时显示有用的使用提示。默认开启。
*   **显示反馈调查（Show Feedback Survey，`showFeedbackSurvey`）**：启用任务完成后的定期简短调查，以帮助改进体验。默认开启。

### 仅在 settings.json 中可用的设置

以下键没有对应的 `/config` 选项。将它们添加到 `settings.json` 以更改它们：

*   **`clearScrollbackOnResize`**（布尔值，默认 `true`）：在内联渲染中，当 CLI 重绘对话时（例如你调整窗口大小后）清除终端的回滚缓冲区。设为 `false` 可保留更早的终端输出。
*   **`disableSlashCommands`**（布尔值，默认 `false`）：在[无头模式（headless mode）](https://antigravity.google/docs/cli/headless)（`-p`）下，将以 `/` 开头的提示词按原样发送给模型，而不是作为斜杠命令或技能运行。等同于 `--disable-slash-commands` 标志。
*   **`historySize`**（整数，默认 `2000`）：保存在磁盘上的提示历史记录条目数。CLI 退出时会裁剪历史记录：`-1` 保留所有条目，`0` 清空历史记录。
*   **`model`**（字符串，默认 `""`）：你用 `/model` 选择的模型，按标签保存。如果该模型不再可用，CLI 会使用默认模型并显示警告。
*   **`modelProvider`**（字符串，默认 `""`）：设为 `"gemini"` 可直接使用 `GEMINI_API_KEY` 中的密钥将模型请求发送到 Gemini API。参见[使用 Gemini API 密钥（Using a Gemini API key）](https://antigravity.google/docs/install#using-a-gemini-api-key)。
*   **`showThinking`**（布尔值，默认 `false`）：在模型思考时在记录中流式显示其完整思考过程，并在完成后保持展开。用 `/thinking [on|off]` 切换。
*   **`trustedWorkspaces`**（字符串数组，默认 `[]`）：当 CLI 询问时你选择信任的文件夹。CLI 会为你添加条目。
*   **`useTerminalCursor`**（布尔值，默认 `false`）：使用终端自身的光标形状，而不是块状光标。

对于接受对象的键（例如 `permissions`），参见[对象设置（Object settings）](#object-settings)。

### 对象设置

这些键以 JSON 对象作为值。

#### `permissions`

agent 工具的允许、询问和拒绝规则。每条规则是一个 `action(target)` 字符串，例如 `command(git status)` 或 `read_url(github.com)`，左括号前没有空格。拒绝规则优先于询问规则，询问规则优先于允许规则。CLI 会忽略无法解析的规则。关于支持的操作及目标匹配方式，参见 [Agent 权限（Agent permissions）](https://antigravity.google/docs/permissions?tab=cli)。

```json
{
  "permissions": {
    "allow": ["command(git status)", "read_url(github.com)"],
    "ask": ["command(git push)"],
    "deny": ["write_file(.env)"]
  }
}
```

这些是 [`/permissions`](https://antigravity.google/docs/cli/commands/permissions) 中**全局（Global）**作用域的规则。CLI 会将它们与**项目（Project）**和**共享（Shared）**作用域的规则组合。

#### `statusLine` 与 `title`

运行你自己的脚本，在提示框下方绘制状态栏，或设置终端窗口标题。这两个键都接受一个包含以下属性的对象：

*   **`command`**（字符串）：要通过 `sh -c`（Windows 上为 `cmd /c`）运行的 shell 命令。它通过 `stdin` 接收 JSON 格式的会话状态。开头的 `~` 会展开为你的主目录。
*   **`type`**（字符串，默认 `"command"`）：可选。`"command"` 是唯一支持的类型。
*   **`enabled`**（布尔值，默认 `true`）：`false` 会停止运行 `command`，但将其保留在 `settings.json` 中。对于 `statusLine`，改为显示内置状态栏。
*   **`padding`**（整数，默认 `0`）：仅用于 `statusLine`。状态栏上方的空行数。
*   **`stack_with_default`**（布尔值，默认 `false`）：仅用于 `statusLine`。为 `true` 时，在内置状态栏下方显示你的状态栏，而不是替换它。

不要将这些键设为 `true` 或 `false`。CLI 会将布尔值读取为 `{"enabled": true}` 或 `{"enabled": false}`，其中没有 `command`，因此不会运行任何脚本。要关闭脚本并保留它，请在对象内设置 `"enabled": false`。关于脚本示例和脚本接收到的 JSON，参见[状态栏自定义（Status line customization）](https://antigravity.google/docs/cli/statusline)和[终端标题自定义（Terminal title customization）](https://antigravity.google/docs/cli/title)。

#### `sandboxProxy`

将来自沙箱化终端命令的网络流量通过你自己的 HTTP 代理发送，而不是 CLI 的内置代理。它仅在[终端沙箱](https://antigravity.google/docs/sandbox?tab=cli)开启时适用，此时你的代理必须强制执行任何 `read_url` 规则。

```json
{
  "sandboxProxy": {
    "http": {
      "address": "proxy.example.com:3128",
      "certFile": "/etc/ssl/certs/proxy-ca.pem"
    }
  }
}
```

将 `address`（代理的 `host:port`）与 `certFile`（代理的 CA 证书）一起设置，如果代理需要，再将 `username` 与 `password` 一起设置。如果任一组成对不完整，CLI 会忽略 `sandboxProxy`。

#### `customModelsConfig` 与 `gcp`

*   **`customModelsConfig`**：当你使用 [Gemini API 密钥](https://antigravity.google/docs/install#using-a-gemini-api-key)时，向 `/model` 添加模型。CLI 仅在 `modelProvider` 为 `"gemini"` 且设置了 `GEMINI_API_KEY` 时读取它，而在你使用 Google 账号登录时会忽略它。`customModels` 下的每个条目都需要一个形式为 `gemini-api://<base_url>/models/<model>` 的 `modelName`，并可为 `/model` 设置一个 `label`。
*   **`gcp`**：由**使用 Google Cloud 项目（Use a Google Cloud project）**登录选项保存：`project` 是项目 ID，`location` 是 `global`、`us` 或 `eu`。CLI 使用它们来预填下一次登录，因此你无需编辑它们。

#### `orchestrator`

配置编排器（Orchestrator）模式用于规划和执行的模型。将字段留空（`""`）以使用该角色的默认模型：

```json
{
  "orchestrator": {
    "planner": "",
    "executor": ""
  }
}
```

*   **`planner`**（字符串，默认 `""`）：编排器规划角色的模型标签或 ID。
*   **`executor`**（字符串，默认 `""`）：编排器执行角色的模型标签或 ID。

#### `voice`

跨会话存储 [`/voice`](https://antigravity.google/docs/cli/commands/voice) 的偏好设置。如果旧配置使用遗留的 `live` 键而不是 `voice`，CLI 会在 `voice` 缺失时读取它，并在下次保存 `settings.json` 时将其替换为 `voice`：

```json
{
  "voice": {
    "voiceMode": "auto",
    "voice": "Fola",
    "fullDuplex": false,
    "volume": 80,
    "playbackSpeed": 1
  }
}
```

*   **`voiceMode`**（字符串，默认 `"auto"`）：单独输入 `/voice` 命令时启动的内容：`"auto"`（可用时启动实时语音模式，否则启动听写）、`"live"`（启动实时语音模式）或 `"dictation"`（启动听写）。
*   **`voice`**（字符串，默认 `""`）：语音名称（`Fola`、`Arlo`、`Cleo`、`Finn`、`Gero`、`Lora`、`Neno`、`Olin` 或 `Tari`）。未设置时使用 `Fola` 或与 Antigravity App 共享的语音。
*   **`fullDuplex`**（布尔值，默认 `false`）：agent 说话时保持麦克风打开。
*   **`volume`**（整数，`0`–`100`）：语音输出音量百分比（`0` 为静音）。省略则使用与 Antigravity App 共享的音量。
*   **`playbackSpeed`**（数字，默认 `0`）：语音播放速度倍数。省略或设为 `0` 表示 `1x`。

### 自定义状态栏与终端标题

对于高级 TUI 环境集成，你可以切换活动指标或部署自定义脚本，以生成动态状态栏并修改终端窗口标题：

*   **[状态栏自定义（Status line customization）](https://antigravity.google/docs/cli/statusline)**：了解如何管理状态指示面板，以及编写自定义格式的状态栏 shell 脚本。
*   **[终端标题自定义（Terminal title customization）](https://antigravity.google/docs/cli/title)**：了解如何切换窗口标题输出，并将实时 agent 状态传入窗口标题。

### 键位配置

你可以通过将按键映射到特定的工作区命令，自定义 TUI 中几乎所有的键盘快捷键。

#### 键位文件位置

自定义映射与你的主要设置配置文件存放在一起：

```text
~/.gemini/antigravity-cli/keybindings.json
```

#### 格式与自定义

JSON 结构将单个 TUI 命令操作映射到一个热键序列数组：

```json
{
  "cli.clear_screen": ["ctrl+l"],
  "prompt.insert_newline": ["shift+enter", "ctrl+j"],
  "edit.open_editor": ["ctrl+g"]
}
```

要完全禁用一个默认热键，请将其操作映射为空数组 `[]`。如果你的 JSON schema 格式错误或无效，CLI 会对这些特定操作回退到系统默认值，并加载其余有效的映射。

注意

**受保护的按键**：系统保护三个导航操作，你无法禁用它们：`cli.exit`（Ctrl + D）、`cli.escape`（Esc / Ctrl + C）和 `cli.enter`（Enter）。

#### 恢复默认值

要将所有按键恢复为系统默认值，请删除键位配置文件：

```bash
rm ~/.gemini/antigravity-cli/keybindings.json
```

### 后续步骤

现在你已配置好环境，请查看安全控制和可扩展性选项：

*   **[权限与沙箱（Permissions and sandbox）](https://antigravity.google/docs/sandbox)**：管理安全的执行隔离边界。
*   **[插件与技能（Plugins and skills）](https://antigravity.google/docs/plugins)**：创建你自己的自定义技能并导入旧版插件。
*   **[CLI 参考（CLI reference）](https://antigravity.google/docs/cli/reference)**：获取列出所有配置选项、命令和默认键位映射的快速参考表。

## Antigravity IDE

配置 Antigravity agent 如何与你的环境交互、执行命令以及保护你的工作区。

### 命令执行与文件访问

#### 终端命令自动执行

控制 agent 如何执行生成的 shell 命令：

*   **请求审批（Request Review）**：agent 在执行任何终端命令前始终提示确认（明确添加到可配置允许列表中的命令除外）。
*   **始终继续（Always Proceed）**：agent 自动执行命令而不提示（明确添加到可配置拒绝列表中的命令除外）。自主性高，风险也高。

#### agent 非工作区文件访问

允许 agent 查看和编辑活动项目文件夹之外的文件：

*   默认情况下，agent 只能访问项目内的文件夹以及本地应用数据目录 `~/.gemini/antigravity-ide/`（其中包含产物、知识项和配置文件）。
*   强制执行此边界可保护你的本地敏感数据。请谨慎启用非工作区访问。

### 严格模式

严格模式（Strict mode）为 agent 提供增强的安全控制，让你可以限制其对外部资源和敏感操作的访问。启用严格模式后，会强制执行多项安全措施以保护你的环境。

#### 浏览器 URL 允许列表与拒绝列表

在严格模式下，agent 与外部网站交互的能力由浏览器的允许列表和拒绝列表控制。这适用于：

*   **外部 Markdown 图片**：agent 只渲染来自允许 URL 的图片。
*   **读取 URL 工具**：读取 URL 工具仅对允许的 URL 自动执行。

#### 终端、浏览器和产物审查策略

严格模式对终端、浏览器和产物交互强制执行以下行为：

*   **终端自动执行**：设为「请求审批」。agent 在执行任何终端命令前始终提示许可。启用严格模式时会忽略终端允许列表。
*   **浏览器 JavaScript 执行**：设为「请求审批」。agent 在浏览器中执行 JavaScript 前始终提示许可。
*   **产物审查**：设为「请求审批」。agent 在根据产物中列出的计划行动前始终提示确认。

#### 文件系统访问

严格模式限制 agent 对文件系统的访问，以确保它只与授权的文件交互：

*   **遵循 .gitignore**：agent 遵循 `.gitignore` 规则，防止其访问被忽略的文件。
*   **工作区隔离**：禁止访问工作区之外的文件。agent 只能查看和编辑指定工作区内的文件。

### 终端沙箱

沙箱（Sandboxing）为 agent 执行的终端命令提供内核级隔离。启用后，命令在具有受限文件系统和网络访问的受限环境中运行，保护你的系统免受意外修改。

沙箱目前默认禁用，但在未来版本中可能会改变。它支持 macOS 和 Linux。在 macOS 上，它利用 Seatbelt（`sandbox-exec`），这是 Apple 的内核级沙箱机制。在 Linux 上，它使用内核命名空间进行进程隔离。

#### 启用沙箱

你可以在 Antigravity 用户设置中启用或禁用沙箱。切换「启用终端沙箱（Enable Terminal Sandbox）」即可打开或关闭沙箱。启用后，你还可以使用「沙箱允许网络（Sandbox Allow Network）」开关单独控制网络访问。

![沙箱设置开关](images/img-06-7ba4da.png)

#### 限制

启用沙箱后，agent 的终端命令受以下限制：

*   **文件系统**：命令只能写入你指定的工作区目录和必要的系统位置。这可以防止 agent 意外删除或修改项目之外的文件。
    
    ![被沙箱阻止的文件系统操作](images/img-07-5ce3f6.png)
    
*   **网络访问**：网络连接可以单独控制。使用 Antigravity 用户设置中的「沙箱允许网络」开关，在保持文件系统限制的同时允许或拒绝网络访问。
    

以下是一个因网络限制而被阻止的命令示例：

![沙箱网络拒绝示例](images/img-08-ed986a.png)

#### 与严格模式的交互

启用严格模式时，沙箱会自动激活并拒绝网络访问。这可在严格环境中运行时提供最大程度的保护。

![严格模式下的沙箱设置](images/img-09-ec3cec.png)
