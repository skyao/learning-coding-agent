---
title: "Antigravity 功能总览"
linkTitle: "Antigravity 功能总览"
date: 2026-12-14
originalTitle: "Antigravity features"
sourceUrl: "https://antigravity.google/docs/features/"
altUrls: ["https://antigravity.google/docs/features.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [产品形态, 多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：Antigravity App 与 Antigravity CLI 运行同一个智能体，项目定义可访问文件夹及设置与权限，App 支持 Git worktree、按项目作用域配置和多文件夹访问，CLI 默认使用 default-cli-project 并支持 /resume 与 /fork。权限方面 App 默认采用 Request Review 预设，sandbox 外命令需批准，Auto 预设自动评估安全可逆命令，Turbo 提供完全读写权限；CLI 默认 toolPermission 为 request-review，auto 模式在 v1.5.14+ 允许读取工作区外文件。Orchestrator 由规划模型与执行模型协作，子智能体在独立上下文中并行运行，Dynamic Workflows 通过 /run-workflow 生成 Python 编排脚本，browser 子智能体可驱动内置浏览器或 Chrome DevTools MCP。页面还区分了 App 专属能力（如 Knowledge Work 布局、SSH 远程连接、内置浏览器、PDF 与 Jupyter 预览、VCS Review 面板、Automations）和 CLI 专属能力（TUI、/diff、headless 模式 -p、settings.json）。

**保留理由**：按 App 与 CLI 两个入口逐项列出共享及专属功能的开关、版本要求和命令，补充了项目默认值、权限预设行为、Remote Control/Remote Agents 启用方式以及 CLI 配置示例等具体机制。

---

Antigravity 功能

适用平台：Antigravity App、Antigravity CLI、Web

Antigravity App 与 Antigravity CLI 运行同一个智能体，因此大多数功能在两者上都能使用。本页先介绍它们共有的功能，然后介绍 [Antigravity App](#antigravity-app-features) 与 [Antigravity CLI](#antigravity-cli-features) 特有的功能。

## App 与 CLI 共有的功能

如果某项功能在 App 和 CLI 中的工作方式不同，请在标签页中选择你使用的入口。你的选择会应用于本页所有标签页，并在整个文档中记住。

### 项目

智能体在**项目（projects）**中工作，项目定义了智能体可以访问的文件夹，以及它使用的设置和权限。

### Antigravity App

*   **Worktree 支持**：项目原生支持 Git worktree（工作树），允许智能体在隔离的后台文件夹中操作。
*   **作用域设置**：设置带有作用域，允许你为每个项目设置不同的安全设置。这意味着你可以为受信任的项目使用更宽松的设置，为不受信任的文件夹使用更严格的安全设置。可用预设请参阅[权限预设](https://antigravity.google/docs/permissions#permission-presets)。
*   **作用域权限**：将权限授予附加到项目，以控制智能体被允许访问的内容。对话期间手动授予的权限可以持久保留，让智能体随时间学习可信任的操作。
*   **多文件夹访问**：你可以将项目配置为在多个文件夹中工作，使智能体可以在同一对话中跨不同代码库操作。

### Antigravity CLI

*   **默认项目**：除非使用 `--project=<project_id>` 或 `--new-project` 启动 CLI，否则对话在 `default-cli-project` 中运行。
*   **恢复的对话**：使用 `/resume` 或 `--conversation` 恢复对话时，CLI 使用该对话所属的项目。
*   **分叉对话**：运行 [`/fork <project_id>`](https://antigravity.google/docs/fork?tab=cli)，在另一个项目中继续当前对话的副本。

[进一步了解项目](https://antigravity.google/docs/projects)。

### 默认安全

默认情况下，智能体在执行敏感操作前会先询问，并将其文件访问限制在项目文件夹内。具体细节因入口而异：

### Antigravity App

*   **交互式审批**：默认情况下，命令在隔离的[终端沙箱](https://antigravity.google/docs/sandbox)内运行而无需询问，智能体在运行沙箱外的终端命令前会请求你的明确许可。在 **Auto** 预设下，沙箱外的命令会被自动评估，因此安全、可逆的命令会继续执行，而高风险或不可逆的操作会请求你的批准。使用[先前的权限设置](https://antigravity.google/docs/agent-settings#previous-permission-settings)时，智能体在运行任何终端命令前都会询问。
*   **受限访问**：默认情况下，你的智能体只能读写项目提供的文件夹。如果你放宽权限设置（例如选择 **Turbo** 预设），智能体将拥有对整台机器的读写权限。

### Antigravity CLI

*   **交互式审批**：默认的 `request-review` 权限会在智能体写入文件、运行 shell 命令或使用 Web 工具前询问，除非你的某条允许规则匹配。在 [`auto` 模式](https://antigravity.google/docs/cli/modes)下，CLI 会批准工作区文件编辑，允许读取工作区外的文件（`v1.5.14+`），在[终端沙箱](https://antigravity.google/docs/sandbox)内运行 shell 命令，并评估沙箱外的命令，因此只有高风险或不可逆的操作会请求你的批准。
*   **终端沙箱**：[终端沙箱](https://antigravity.google/docs/sandbox)默认关闭。可通过 `settings.json` 中的 `enableTerminalSandbox` 或 `--sandbox` 标志开启。`auto` 模式会自动开启它。
*   **工作区外的文件**：在 `auto` 模式（`v1.5.14+`）下，智能体无需询问即可读取工作区文件夹外的文件（受你的 `ask` 和 `deny` 规则、受保护的配置文件和组织的策略约束），但在创建工作区外的文件或编辑它们之前会先询问。在其他模式下，除非你开启 `allowNonWorkspaceAccess`，否则智能体在读取或编辑工作区外的文件前都会询问。

[进一步了解权限](https://antigravity.google/docs/permissions)和[终端沙箱](https://antigravity.google/docs/sandbox)。

### 编排器

在模型选择器中选择 **Orchestrator**（或在 CLI 中使用 `/model`），即可获得更大规划模型的品质，同时加快周转并减少 token 消耗。规划器探索代码库、规划工作并审查进度，而更快的执行模型（例如 Gemini 4 Hydrogen）负责执行搜索、编辑、构建和测试运行，并在计划需要修复时把控制权交还给规划器。在 Google AI Ultra 和 Google AI Pro 上，你可以在 Antigravity App 的 **设置** > **模型** > **编排器设置** 中自定义默认的 **Orchestrator Model**（编排器模型）和 **Executor Model**（执行器模型），或者从 **Orchestrator** 子菜单中为单个对话选择规划器，并在 CLI 的 `/model` 中调整 **Orchestrator** 行上的 **Planner** 条（译注：原文为 "step the **Planner** bar on the **Orchestrator** row in `/model` in the CLI"）；在 Gemini Enterprise 中，Orchestrator 只能将 Gemini 4 Carbon 与 Gemini 4 Hydrogen 配对运行（不支持自定义角色选择）。Orchestrator 在 Google AI Ultra、Google AI Pro（付费计划，或符合条件的 premium 设备试用）以及 [Gemini Enterprise](https://antigravity.google/docs/enterprise#supported-models-in-gemini-enterprise) 上可用。

[进一步了解 Orchestrator](https://antigravity.google/docs/models#orchestrator)。

### 子智能体

主智能体可以将研究、构建或测试运行等工作委派给子智能体。每个子智能体都从干净的上下文开始，在各自独立的对话中与你的主对话并行运行。

### Antigravity App

在侧边面板的 **Overview**（概览）中打开 **Subagents**（子智能体），选择某个子智能体即可跟踪其对话。

### Antigravity CLI

*   **监控与批准**：打开 `/agents` 面板以监控子智能体并批准它们的请求。
*   **跳转到审批**：按 Alt + J 跳转到下一个正在等待批准的子智能体。
*   **就地批准**：按 Ctrl + K 批准待处理的请求，而无需离开主对话。

[进一步了解子智能体](https://antigravity.google/docs/subagents)。

### 动态工作流

运行 `/run-workflow <task>`，让智能体编写一个简短的 Python 脚本，用于编排多个智能体，例如为每个更改的文件安排一个审查者，或组成先测试再修复的流水线。你批准该脚本、实时跟踪其阶段和智能体，并可以保存脚本以便之后再次运行。

[进一步了解动态工作流](https://antigravity.google/docs/dynamic-workflows)。

### 浏览器子智能体

让 `browser` 子智能体打开页面、点击走完流程、检查控制台和网络错误、截图，并在完成任务前验证视觉修复：

### Antigravity App

*   **内置浏览器自动化**（`v2.30.0+`，个人 Google 账号）：用自然语言提问，或运行 [`/browser`](https://antigravity.google/docs/commands/browser) 直接在内置浏览器中启动 browser 子智能体——无需安装或设置 Chrome。
*   **并行标签页与实时交接**：在隔离的标签页中同时运行多个 `browser` 子智能体，带有动画实时光标、不抢占焦点、一键 **Stop**（停止）接管按钮，以及暂停与恢复的登录交接。
*   **商业和企业账号上的 Chrome DevTools**：运行 [`/browser`](https://antigravity.google/docs/commands/browser)，通过 Chrome DevTools MCP 驱动你本地的 Google Chrome（`v144+`）。

### Antigravity CLI

*   **按需通过 `/browser` 调用**：运行 [`/browser`](https://antigravity.google/docs/commands/browser)，在隔离的子智能体上下文中通过 Chrome DevTools MCP 驱动本地 Google Chrome（`v144+`）。
*   **DevTools 性能分析与录制**：捕获截图、控制台和网络日志、性能追踪、Lighthouse 审计，以及可选的 MP4 会话录制。

[进一步了解浏览器使用](https://antigravity.google/docs/browser)。

### 斜杠命令

在 App 的消息框或 CLI 的提示框中输入 `/`，即可运行 [`/plan`](https://antigravity.google/docs/plan)、[`/grill-me`](https://antigravity.google/docs/commands/grill-me)、[`/goal`](https://antigravity.google/docs/commands/goal)、[`/boost`](https://antigravity.google/docs/boost)、[`/schedule`](https://antigravity.google/docs/commands/schedule)、[`/swarm`](https://antigravity.google/docs/swarm) 和 [`/teamwork`](https://antigravity.google/docs/teamwork) 等命令。有些命令只在某一个入口可用，并且 `/boost` 和 `/teamwork` 需要付费计划。

[浏览所有斜杠命令](https://antigravity.google/docs/slash-commands)。

### 提及与引用

将智能体指向正确的上下文，这样它就不必自己去搜索。

### Antigravity App

在消息框中输入 `@` 可提及文件、文件夹、规则和过去的对话，或者在响应、文件、差异或产物中选择文本并点击 **Quote**（引用），将其添加到你的下一条消息。

### Antigravity CLI

在提示框中输入 `@` 可提及文件和目录，或者以 `@` 加子智能体的名称开头，向该子智能体发送消息。

[进一步了解提及与引用](https://antigravity.google/docs/at-mentions)。

### 语音转写

Antigravity 提供内置的实时语音转写，让你可以用自然语音向智能体发送提示并留下反馈。

### Antigravity App

*   **开始或停止**：点击消息框旁边的麦克风按钮开始录音，再次点击停止。你也可以按 Ctrl + M 开始录音，再次按下停止。
*   **实时视图**：说话时，你的话语会实时转写到消息框中。
*   **对话感知**：Antigravity 会将你最近的对话和光标附近的文本提供给语音识别器，因此项目特定术语更有可能被正确识别。
*   **适用范围**：在消息框中使用语音开始对话并发送提示更新，在产物评论中留下针对计划、代码差异和交付物的精确行内反馈。
*   **与智能体交谈**：若要与智能体进行口头双向对话而非口述，请使用[语音模式](https://antigravity.google/docs/voice-mode)。

### Antigravity CLI

*   **与智能体交谈**：运行 `/voice live` 或按 F6 启动[语音模式](https://antigravity.google/docs/voice-mode)，与智能体进行口头双向对话。
*   **开始口述**：运行 `/voice dictate` 或 `/record`，或按 F5。你的话语会出现在提示框中，发送前可以编辑。
*   **通过 SSH 口述**：当 CLI 运行在远程机器上时，在本地机器上运行 `agy mic-serve`，将麦克风输入流式传输到远程机器。
*   **可用性**：CLI 中的语音口述目前不适用于商业或企业账号。

[进一步了解 CLI 中的语音口述](https://antigravity.google/docs/cli/commands/voice)。

### 远程控制

远程控制（Remote Control）允许你从任意 Web 浏览器驱动和监控多台机器上的 Antigravity App 会话和 Antigravity CLI 实例：

*   **在任何设备上工作**：在工作站上启动长时间运行的智能体工作，然后从手机或笔记本电脑监控它或批准操作。
*   **保留本地环境**：智能体保留对工作站文件、工具链、凭据和 Git worktree 的完全访问权限，无需单独的环境。
*   **获取通知**：当任务完成或需要你输入时，接收浏览器推送通知。

开启远程控制：

### Antigravity App

在 **设置** 中打开 **应用** 并开启 **启用远程控制**。然后可以输入 **设备名称** 来标识这台机器。

### Antigravity CLI

*   **当前会话**：运行 `/remote-control` 为当前终端会话开启远程控制，运行 `/remote-control off` 关闭。
*   **新会话**：使用 `--remote-control` 标志启动 CLI。
*   **常开机器**：运行 `agy remote-control start` 让无头 CLI 实例在后台保持可用。

[进一步了解远程控制](https://antigravity.google/docs/remote-control)。

### 远程智能体

远程智能体（Remote Agents）在隔离的、由 Google 管理的远程环境中运行你的智能体会话和工具，因此即使本地机器休眠或离线，任务也能继续执行：

*   **工作区与资源**：将项目连接到 GitHub 仓库、Google Drive 文件以及上传的文件，并连接 [Marketplace 插件](https://antigravity.google/docs/marketplace)，例如 GitHub、Google Workspace 应用和合作伙伴集成。
*   **可重复的环境、凭据与技能**：通过 `/env-setup`（`.agents/environment.json` 或 **项目设置** > **环境**）配置设置脚本，存储全局或按项目的**网络密钥**和**环境变量**，并使用仓库规则（`AGENTS.md` / `GEMINI.md`）、`.agents/skills` 以及上传的个人技能。
*   **源代码管理、终端、预览、浏览器与自动化**：暂存、提交和推送 Git 更改，打开交互式终端，检查实时应用和交互式 HTML 预览，运行浏览器自动化，安排周期性自动化任务，并协调并行的 `/swarm` 团队。
*   **从任何地方访问**：从 Antigravity App、Antigravity CLI，或任何桌面或移动浏览器访问 [antigravity.google.com](https://antigravity.google.com)，启动和监控远程对话。
*   **可用性**：面向使用个人 Google 账号登录的 **Google AI Pro** 和 **Google AI Ultra** 订阅者提供（逐步推出）。

要启动远程对话：

### Antigravity App

在左侧边栏中，点击 **项目** 旁的新建项目按钮以创建远程项目，或在任意浏览器中打开 [antigravity.google.com](https://antigravity.google.com)。

### Antigravity CLI

使用 `agy --remote-agent` 启动 CLI。添加 `--project` 可打开指定项目，运行 `/projects` 可创建项目并附加资源。

[进一步了解远程智能体](https://antigravity.google/docs/remote-agents)。

### 技能、规则与 MCP 服务器

扩展智能体的知识和能力。这些自定义在 App 和 CLI 中都能使用：

*   **[技能](https://antigravity.google/docs/skills)**：为智能体提供包含指令的文件夹，每个文件夹都有一个 `SKILL.md` 文件，智能体在处理特定任务时会遵循其中的指令。
*   **[规则](https://antigravity.google/docs/rules)**：设置适用于每个对话的持久指令、编码标准和架构约束。
*   **[MCP 服务器](https://antigravity.google/docs/mcp)**：通过 Model Context Protocol 将智能体连接到本地开发工具、数据库和远程 API。
*   **[MCP Apps](https://antigravity.google/docs/mcp-apps)**：在 Antigravity App 中为 MCP 工具扩展交互式 HTML 视图，同时在 Antigravity CLI 中作为纯文本 MCP 工具运行相同的工具。

### JSON 钩子

JSON 钩子（hooks）允许你在 Antigravity 智能体执行周期的关键阶段执行自定义的本地 shell 脚本。你可以在工具调用之前、模型响应之后或循环停止条件处拦截并控制智能体的行为——通过简单的 JSON 文件进行全局配置或按工作区配置。

[进一步了解钩子](https://antigravity.google/docs/hooks)。

### 插件

插件是带命名空间的捆绑包，可以将技能、智能体、规则、MCP 服务器和钩子作为单个可部署单元包含在内。

### Antigravity App

在左侧边栏中，点击 **自定义**，然后打开 **Marketplace** 标签页浏览和安装插件。你在 App 中安装的插件也会出现在 CLI 中。

### Antigravity CLI

*   **插件管理器**：运行 `/plugin` 打开插件管理器，按 Tab 在 **已安装** 和 **发现** 标签页之间切换。
*   **从 shell 操作**：运行 `agy plugin install <plugin-name>` 安装插件，并使用 `agy plugin list`、`enable`、`disable` 和 `uninstall` 管理插件。

[进一步了解插件](https://antigravity.google/docs/plugins)和 [Marketplace](https://antigravity.google/docs/marketplace)。

## Antigravity App 特有的功能

这些功能为 Antigravity App 特有。

### 知识工作与界面布局

使用个人 Google 账号，可以在 **设置** > **通用** > **界面布局**（`v2.30.0+`）中，在 **知识工作（Knowledge Work）**布局（专注于对话、文档、产物和文件夹输出）与 **软件工程（Software Engineering）**布局（包含 Git worktree、更改审查、终端和子智能体卡片）之间切换。两种界面布局共享相同的智能体、模型、权限、技能、MCP 服务器和插件。

按照[开始使用知识工作](https://antigravity.google/docs/learn/knowledge-work)完成第一天演练，或查看[界面布局设置](https://antigravity.google/docs/settings#interface-layout)了解完整的面板对比。

### 项目之外的对话

在任何项目之外启动快速的一次性对话。这些会话在本地临时文件夹中运行。除了继承全局权限外，它们还有自己的设置和权限。

### 通过 SSH 连接

通过 OpenSSH 在专用的 **`(SSH: <host>)`** 窗口中打开远程 64 位 Linux 机器（`v2.33.0+`）：

*   **自动设置**：点击 **项目** 旁的 **创建新项目**（**+**）并选择 **SSH 主机…**，或从命令面板运行 **连接到 SSH 主机…**。Antigravity 会使用你的 `~/.ssh/config`、密钥和 `ProxyJump` 主机自动安装其远程服务器。
*   **远程执行**：项目、Git worktree、智能体、终端、[终端沙箱](https://antigravity.google/docs/sandbox)和 `~/.gemini/` 自定义都在主机上运行。
*   **持久智能体**：关闭窗口会断开 SSH，但会保持正在运行的智能体活动，直到你重新连接或运行 **停止 SSH 服务器…**。

[进一步了解通过 SSH 连接](https://antigravity.google/docs/ssh)。

### 搜索与命令面板

按 Cmd + K（macOS）或 Ctrl + K（Windows 和 Linux），可按标题、项目和全文搜索过去的对话，包括你的提示和智能体的响应。同一个命令面板还能查找项目中的文件、运行应用命令，以及在另一个项目中开始对话。

[进一步了解搜索与命令面板](https://antigravity.google/docs/search)。

### 左侧边栏与对话导航

跨项目组织进行中的工作，并在长对话中快速移动：

*   **左侧边栏**：按状态对对话分组，支持固定工作区和对话，并包含一个内联的 **插件** 部分。打开 **自定义侧边栏** 可配置 **自动固定**、排序、活动筛选器和可选徽章（如 **拉取请求**）。要重新排列已聚焦的侧边栏行，在 macOS 上按 Option + Shift + ↑ / ↓，在 Windows 和 Linux 上按 Alt + Shift + ↑ / ↓。
*   **对话导航器**：在多轮对话中，导航栏会显示带有 AI 生成的章节标题的轮次分组，以便你在各节之间跳转。向下滚动时，点击 **滚动到顶部** 可回到会话开头。
*   **仅对话回退**：回退到较早的轮次时，可以选择仅回退对话历史，同时保留工作区文件编辑。
*   **提示深链接**：使用 `antigravity://open?prompt=<text>` 打开应用并预填提示。

### 侧边面板与概览面板

将产物、文件、差异、终端、子智能体对话和网页作为标签页在对话旁边的侧边面板中打开。每个对话右上角的 **Overview**（概览）面板列出该对话产生的更改、产物、子智能体、拉取请求和链接，因此你可以一键打开其中任何一项。最大化侧边面板以全宽工作，此时底部会出现一个浮动的输入区胶囊，或者使用 **拆分视图**（**向右拆分**或**向下拆分**）并排处理两个对话。

[进一步了解侧边面板与概览面板](https://antigravity.google/docs/side-panel)。

### MCP Apps

插件和 MCP 服务器可以使用开放的 MCP Apps 扩展（SEP-1865）将交互式 HTML 视图附加到 MCP 工具。视图可以在聊天中内联渲染、在对话旁的侧边面板中渲染、从左侧边栏全页渲染，或作为特定文件扩展名的自定义文件查看器和编辑器，同时在具有严格内容安全策略（Content Security Policy）的隔离 iframe 中运行。

[进一步了解 MCP Apps](https://antigravity.google/docs/mcp-apps)。

### 语音模式

与智能体大声交谈，并实时听到它的回答。在 Antigravity 中由 **Gemini Live** 支持的语音模式下，在空消息框中点击 **开始语音模式** 开始口头对话，在此过程中你可以：

*   **给出并引导任务**：请求工作，在智能体工作时补充细节或更正，或让它停止。
*   **用语音回答**：允许或拒绝权限请求，并回答智能体的问题，而无需点击。破坏性操作仍然需要在屏幕上点击。
*   **按需听取进展**：智能体默认安静工作。你可以要求它向你通报进展，以及通报的频率。

[进一步了解语音模式](https://antigravity.google/docs/voice-mode)。

### 自动化

自动化（以前称为计划任务）让你可以提前为项目做计划，按计划向智能体发送消息，即使你不在场也可以。从左侧边栏的 **自动化** 打开：

*   **可重复**：设置基于时间的触发器，定期启动对话。
*   **模型层级**：每个自动化运行在你选择的模型层级上：Flash Lite、Flash（默认）或 Pro。
*   **大致时间**：运行会在接近计划时间时开始，而不是精确到分钟。Antigravity 最多会将运行时间分散在间隔的 10% 范围内，且不超过 15 分钟。
*   **按需运行**：从自动化菜单中点击 **立即运行** 立即运行，或选择 **通过提示创建** 让智能体引导你设置新的自动化。

如果要在单个对话中设置定时器或周期性检查（在 App 或 CLI 中均可），请使用 [`/schedule` 命令](https://antigravity.google/docs/commands/schedule)。

### 内置浏览器

使用内置浏览器在对话旁边的侧边面板中检查正在运行的应用或阅读文档，并将智能体准确指向你在页面上看到的内容。

![Antigravity App 左侧是一个对话，智能体在其中总结 Gemini 4 Argon 公告并附上链接，右侧边栏面板中的内置浏览器显示 antigravity.google 上的该博客文章及其主图](images/img-01-6abe37.png)

*   **打开页面**：点击智能体响应中的网页链接，在内置浏览器中打开（`v2.30.0+`：在 macOS 上按住 Cmd 或在 Windows 和 Linux 上按住 Ctrl——或单击鼠标中键——可在后台标签页中打开；按 Cmd + Shift 或 Ctrl + Shift 可在新的前台标签页中打开；按 Shift 可在默认的外部浏览器中打开）。要打开空白浏览器标签页，按 Cmd + T（macOS）或 Ctrl + T（Windows 和 Linux），或点击侧边面板中的 **+**，然后选择 **浏览器**。
*   **前往 URL 或搜索**：在地址栏中输入。对于不使用 HTTPS 的本地服务器，请包含 `http://`，例如 `http://localhost:3000`。
*   **导航与捕获**：使用工具栏中的 **后退**、**前进**、**重新加载**、**下载** 抽屉、**添加截图到对话** 或 **在外部浏览器中打开**。按 Cmd + F（macOS）或 Ctrl + F（Windows 和 Linux）在页面中搜索，右键单击图像并选择 **保存图像**。点击地址栏中的连接安全图标，可检查证书详情或删除该站点的 Cookie 和站点数据（`v2.30.0+`）。
*   **保持登录隔离**：内置浏览器为每个 Antigravity 账号保留自己的 Cookie 和登录状态，与你的 Chrome 配置文件分开。在 **设置** > **浏览器**（`v2.30.0+`）中配置链接行为、下载文件夹、浏览历史和操作规则。

要将智能体指向页面的一部分（`v2.30.0+`），选择文本并右键单击选择 **评论**（或按 C）留下锚定反馈，或选择 **引用**（或在 macOS 上按 Cmd + L，在 Windows 和 Linux 上按 Ctrl + L）将所选段落和页面 URL 插入消息框。

在个人 Google 账号上（`v2.30.0+`），智能体还可以直接在单个或并行标签页中驱动内置浏览器——用自然语言提问或运行 [`/browser`](https://antigravity.google/docs/commands/browser)。在商业和企业账号上，`/browser` 会连接到 Google Chrome。[进一步了解浏览器使用](https://antigravity.google/docs/browser)。

### PDF 查看器

PDF 文件在侧边面板中打开，因此你可以在对话旁边阅读规范或论文，并将智能体指向特定段落。要从项目中打开 PDF，可以在智能体响应中点击它，或点击侧边面板中的 **+**，选择 **打开文件**，然后搜索该 PDF。指向网络上 PDF 的链接会在内置浏览器中打开。

![Antigravity App 侧边面板中打开的 Bookmarks API 指南 PDF，底部工具栏用于页面缩略图、页面导航、缩放和适应模式](images/img-02-9a3a91.png)

*   **导航**：使用 PDF 底部的工具栏显示页面缩略图、切换页面、缩放以及适应页面或宽度。要搜索 PDF、下载它或复制其路径，请使用顶部的 **更多操作** 菜单。
*   **评论或引用**：选择文本并点击 **评论**（C）或 **引用**（macOS 上 Cmd + L，Windows 和 Linux 上 Ctrl + L），与网页上的操作相同。

### Jupyter 笔记本

在侧边面板中打开 `.ipynb` 文件，查看渲染后的 Markdown 单元格、带执行计数的语法高亮代码单元格，以及行内的文本、图像和错误输出。使用标题栏中的 **预览** / **原始** 切换开关检查底层 JSON，或在单元格上添加行内评论以向智能体发送反馈。

[进一步了解 Jupyter 笔记本](https://antigravity.google/docs/jupyter-notebooks)。

### 集成终端

在侧边面板中打开终端：点击 **+** 并选择 **终端**。要随时显示或隐藏终端，按 Cmd + J（macOS）或 Ctrl + J（Windows 和 Linux）。

### 版本控制系统（VCS）面板

Antigravity App 为项目中的更改提供 Git 原生的 **审查** 面板。可从任意对话中点击 **Overview**（概览）面板中的 **Review**（审查）（）打开（译注：原文在 Review 后仅有一对空括号，疑为界面图标未在文本中呈现），然后执行以下操作：

*   **对比视图**：
    *   **未提交**：查看所有已暂存和未暂存的工作树更改。
    *   **分支**：审查当前分支上所做的所有更改。
    *   **智能体编辑**：检查智能体在对话中修改的文件。
*   **文件操作**：按文件暂存、取消暂存或丢弃未暂存的更改。
*   **仓库操作**：
    *   **提交**：创建本地提交；如果将提交信息留空，会生成一条提交信息。
    *   **修补**：将更改添加到最新提交。
    *   **推送**：将分支提交发送到远程仓库。
*   **反馈**：在差异中的行上添加评论以向智能体发送反馈。

[进一步了解审查更改](https://antigravity.google/docs/review-changes)。

## Antigravity CLI 特有的功能

这些功能为 Antigravity CLI 特有。

### 终端 UI 与命令

运行 `agy` 在交互式终端 UI 中与智能体协作。除了共享的斜杠命令外，CLI 还提供管理会话的命令，例如 `/resume`、`/rewind`、`/model`、`/context`、`/tasks` 和 `/usage`。

*   **键盘快捷键**：使用 `/keybindings` 自定义快捷键，或在 [Vim 编辑器模式](https://antigravity.google/docs/cli/vim-editor-mode)中使用模态 Vim 键位编辑提示。
*   **执行模式**：选择[执行模式](https://antigravity.google/docs/cli/modes)来控制 CLI 在修改文件或运行命令之前是否暂停询问。

[浏览所有 CLI 命令](https://antigravity.google/docs/cli/reference)。

### 使用 `/diff` 审查更改

运行 `/diff` 打开交互式差异查看器，你可以在其中检查工作区更改、提交历史以及每个智能体轮次的更改，并添加逐行评论以引导智能体的后续步骤。

[进一步了解差异查看器](https://antigravity.google/docs/cli/commands/diff)。

### 无头模式

以非交互方式运行 CLI，以编写智能体任务脚本、集成到 CI 流水线并捕获机器可读的输出。使用 `-p`（或其别名 `--print` 和 `--prompt`）传入提示，以运行一次并退出。

[进一步了解无头模式](https://antigravity.google/docs/cli/headless)。

### 使用 `settings.json` 自定义

在 `~/.gemini/antigravity-cli/settings.json` 中配置 CLI。例如，除了权限模式外，你还可以定义允许或拒绝智能体运行的具体命令：

```json
{
  "permissions": {
    "allow": ["command(git)", "command(npm test)"],
    "deny": ["command(rm -rf)"]
  }
}
```

你还可以将实时的智能体元数据（包含当前工作目录、活动模型、token 使用量、状态等信息的 JSON）通过管道传入你自己的 shell 脚本，以生成自定义的[状态行](https://antigravity.google/docs/cli/statusline)或[终端窗口标题](https://antigravity.google/docs/cli/title)。

[进一步了解 CLI 设置](https://antigravity.google/docs/settings?tab=cli)。
