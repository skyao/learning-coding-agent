---
title: "远程智能体（Remote Agents）"
linkTitle: "远程智能体"
date: 2026-12-14
originalTitle: "Remote Agents"
sourceUrl: "https://antigravity.google/docs/remote-agents/"
altUrls: ["https://antigravity.google/docs/remote-agents.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [多智能体, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：远程智能体在 Google 托管的隔离云环境中运行会话与工具，关闭浏览器或设备休眠后仍可执行长任务。它仅向使用个人 Google 账户的 Google AI Pro 与 Google AI Ultra 订阅者逐步推出，不适用于免费版、Google AI Plus 或 Workspace/Cloud 商业账户。项目通过 Resources 附加 GitHub 仓库、Google Drive 文件与上传文件，支持 `.agents/environment.json` 安装脚本、`/env-setup`、Network secrets 与环境变量。远程会话有独立权限设置，默认预设为 Always proceed (Turbo)，且目前在 CLI 中不支持打印模式、`/diff`、`/fork` 等部分功能。

**保留理由**：给出远程智能体的订阅资格限制、云端资源与凭据/环境配置机制、独立权限预设及 CLI 尚不支持功能的明确清单。

---

远程智能体（Remote Agents）

适用于：Antigravity App、Antigravity CLI、Web

Antigravity 远程智能体（Remote Agents）在隔离的、由 Google 托管的云环境中运行你的智能体会话和工具，而不是在你的本地机器上。

由于执行发生在云端，即使你关闭浏览器、让笔记本电脑休眠或在桌面和移动设备之间切换，远程智能体也能继续处理长时间运行的任务。

可用性

远程智能体面向使用个人 Google 账户登录的 **Google AI Pro** 和 **Google AI Ultra** 订阅者提供，并正在逐步推出。免费版、Google AI Plus 或商业账户（Google Workspace 或 Google Cloud）不可用。

| 目标 | 章节 |
| --- | --- |
| **启动远程会话** | **[快速开始](#getting-started)** —— 从 Web、Antigravity App 或 Antigravity CLI 启动。 |
| **连接仓库和文件** | **[项目与资源](#projects-and-resources)** —— 附加 GitHub 仓库、Google Drive 文件和本地上传文件。 |
| **自动化设置并存储密钥** | **[环境与凭据](#environment-and-credentials)** —— 配置安装脚本、`/env-setup`、网络密钥（Network secrets）和环境变量。 |
| **加载规则、技能和插件** | **[规则与技能](#rules-and-skills)** 和 **[插件](#plugins)** —— 使用 `AGENTS.md`、仓库或上传的技能以及 Marketplace 集成。 |
| **审查代码、运行终端命令、预览和浏览** | **[源代码管理、终端、预览与浏览器](#source-control-terminal-previews-and-browser)** —— 提交 Git 更改、打开交互式终端、预览 Web 应用并运行浏览器自动化。 |
| **计划任务并运行智能体群体** | **[自动化与 Swarm](#automations-and-swarm)** —— 在后台运行周期性的计划自动化和并行 `/swarm` 团队。 |

## 远程智能体与 Remote Control 对比

Antigravity 根据代码和工具所在的位置，提供多种远程使用智能体的方式：

| 功能 | 远程智能体 | [Remote Control](https://antigravity.google/docs/remote-control) |
| --- | --- | --- |
| **执行环境** | 隔离的、由 Google 托管的云环境 | 你自己的桌面工作站或服务器 |
| **主机要求** | 独立运行；无需本地机器保持开启 | 需要你的主机机器保持通电并在线 |
| **工作区与文件** | 附加的**资源**（GitHub 仓库、Google Drive 文件和上传文件） | 本地文件系统文件夹、本地工具链和 Git worktree |
| **最适合** | 仓库任务、移动工作流以及离开时的后台执行 | 需要本地硬件、本地开发服务器或未提交的本地检出的任务 |

要通过 OpenSSH 将 Antigravity App 直接连接到你自己的远程 Linux 机器，参见[通过 SSH 连接](https://antigravity.google/docs/ssh)。

---

## 快速开始

可在任何桌面或移动浏览器通过 [antigravity.google.com](https://antigravity.google.com)、**Antigravity App** 或 **Antigravity CLI** 启动和继续远程智能体会话。

### 在 Web 上启动

无需安装本地应用即可使用远程智能体：

1.  打开 [antigravity.google.com](https://antigravity.google.com) 并使用符合条件的套餐（Google AI Pro 或 Google AI Ultra）的个人 Google 账户登录。
2.  在消息框中输入提示以启动不带项目的快速远程会话，或点击左侧边栏 **Projects** 旁的新建项目按钮创建项目，附加 GitHub 仓库、Google Drive 文件或上传文件。

如果你还使用 [Remote Control](https://antigravity.google/docs/remote-control) 连接本地机器，可在 [antigravity.google.com](https://antigravity.google.com) 上使用实例切换器（桌面侧边栏 **Settings** 下方，或移动端顶栏）在 **Remote Conversations** 和已连接的主机之间切换。

### 在应用或 CLI 中启动

### Antigravity App

将消息框中的运行时选择器从 **This Computer** 切换为 **Remote**，以在云环境中运行对话：

![Antigravity App 的输入框，运行时切换器已打开，显示 This Computer 和 Remote 选项](images/img-01-608730.png)

要创建附带仓库或文件的远程项目：

1.  打开消息框中的项目选择器并点击 **New Project**（或点击左侧边栏 **Projects** 旁的新建项目按钮），然后选择 **Remote**。
2.  _（可选）_ 点击 **+ Add Resource** 附加 GitHub 仓库、Google Drive 文件或上传文件，然后点击 **Next**（或点击 **Skip** 稍后添加资源）。
3.  如果提示，在 **Set Project Name** 中输入名称并点击 **Create**。
4.  选择你的项目并在消息框中发送提示。

![Antigravity App 的创建项目对话框，选择了 Remote 标签页并显示 Add Resource 按钮](images/img-02-b6949b.png)

**快速 GitHub 启动**：打开消息框中的项目选择器，选择 **Remote** > **GitHub Repositories**（如果提示，通过 OAuth 连接 GitHub），然后选择一个仓库来为其选择或自动创建项目。要在你的计算机与远程智能体之间复制基于 GitHub 的项目设置，选择 **Clone from This Computer**（在 **Remote** 下）或 **Clone from Remote**（在 **This Computer** 下）。

### Antigravity CLI

1.  确保你运行的是 Antigravity CLI `1.4.12` 或更高版本（`agy update` 会安装最新版本）。

2.  使用符合条件的套餐的个人 Google 账户登录（可在启动时或通过 `/help` 检查已登录账户和套餐）。

3.  使用 `--remote-agent` 启动 CLI：

    ```bash
    agy --remote-agent
    ```

4.  输入提示以启动远程对话。状态行会显示 `remote` 以及活动项目名称，之后你可以从 CLI、Antigravity App 或 Web 继续同一对话。

首次在机器上运行 `--remote-agent` 时，CLI 会创建一个名为 `CLI Project (<hostname>)` 的默认项目，并在该机器上复用它。

| 任务 | 命令 |
| --- | --- |
| **打开特定项目**（按名称或 ID） | `agy --remote-agent --project="My project"` |
| **以当前文件夹命名创建项目** | `agy --remote-agent --new-project` |
| **在会话中途切换项目** | 运行 `/projects`，选择项目，按 Enter，然后选择 **Switch to project** |
| **继续最近的远程对话** | `agy --remote-agent -c` |
| **搜索或恢复远程对话** | 在会话中运行 `/resume` 以搜索和切换（自动预热远程环境），或传入 `agy --remote-agent --conversation=<conversation_id>` |
| **在提示中引用另一个远程对话** | 在提示框中输入 `@conversation:` 以搜索并附加过去的远程对话 |

注意

远程智能体 CLI 会话在其自己的远程环境中运行，而不是你的本地目录，并且只打开远程对话（不带 `--remote-agent` 运行 `agy` 以打开本地对话）。要给智能体提供代码或文件，请在[项目与资源](#projects-and-resources)下附加它们。

查找已归档的对话

在 Antigravity App 和 Web 上，打开侧边栏显示菜单并选择 **Archived Only** 以查看你已归档的对话。

---

## 项目与资源

本地的[项目](https://antigravity.google/docs/projects)会挂载你工作站中的文件夹，而远程智能体中的项目则在 **Resources** 下附加外部上下文：

*   **GitHub**：通过 OAuth 授权 GitHub 并选择一个或多个仓库附加。对话会自动将你连接的仓库克隆并挂载到云工作区。同一项目内的所有私有仓库必须属于同一个 GitHub 用户或组织所有者；要使用多个所有者的私有仓库，请为每个所有者创建单独的项目。
*   **Google Drive**：附加 Google Drive 中的文件或文件夹（如 Google Docs、Sheets、Slides、PDF 或文件夹）。智能体在对话期间按需读取附加的 Drive 文件。
*   **上传文件**：从你的设备上传本地文件（每个文件最大 8 MiB，每个项目 50 个文件和 100 MiB，整个账户总计 2 GiB），包括源代码、文本和数据文件、图片、PDF 以及 `.zip` 归档。上传的文件在项目中跨对话持久存在，智能体可在 `/home/antigravity/upload` 访问。直接附加到远程对话提示的内联文件和图片也限制为每个文件 8 MiB（在上传前检查；录音除外）。

### Antigravity App

在 Antigravity App 或 Web 上创建项目时，或在任何时候通过 **Project Settings** > **Resources** 点击 **Add Resource** 来附加或移除资源。

要重新整理 Antigravity App 中已有的远程对话，打开对话的菜单并选择 **Move to Project**——或在侧边栏中拖放对话——将其移动到另一个远程项目、创建项目（**New Project…**）或返回独立状态（**Remove from Project**）。

### Antigravity CLI

要从 CLI 创建带资源和可选安装脚本的项目：

1.  运行 `/projects` 并选择列表顶部的 **+ New project…**。
2.  输入项目名称，然后按 → 附加 **GitHub** 仓库、**Google Drive** 链接，或从本机**上传文件**。
3.  _（可选）_ 再按 → 打开 **Setup Script** 步骤，在那里你可以预览脚本、在配置的编辑器中打开 `setup.sh` 或清除它。
4.  按 Ctrl + S 创建项目。

![Antigravity CLI 的新建项目连接界面，显示 Google Drive、GitHub 和上传文件资源选项](images/img-03-710190.png)

要在现有项目上更新资源或安装脚本，运行 `/projects`，选择项目，按 Enter，然后选择 **Edit**。

---

## 环境与凭据

### 安装脚本与 `/env-setup`

每个新的远程对话都在全新环境中启动。要在每个新对话中自动安装项目的包、运行时和构建工具，请通过以下两种方式之一配置安装脚本：

*   **仓库安装（`.agents/environment.json`）**：推荐用于与协作者共享的 GitHub 仓库。在 `<repo>/.agents/environment.json` 中定义 `install` 命令（`{"install": "<command>"}`），以及可选的 `terminals` 数组（`[{"name": "<tab>", "command": "<command>"}]`），用于安装后应在后台终端中自动启动的开发服务器或监视程序。
*   **项目安装脚本**：保存到项目中的 bash 脚本，位于 **Project Settings** > **Environment** > **Setup script**（或在 Antigravity CLI 中用 `/projects` 创建或编辑项目时的 **Setup Script** 步骤下）。它在所有仓库 `.agents/environment.json` 命令之后于 `/home/antigravity/env-setup.sh` 运行。

在任何远程聊天中运行 `/env-setup`，让智能体检查你附加的仓库、上传文件或 Google Drive 文件，验证安装命令，并以交互方式保存 `.agents/environment.json`（会打开一个拉取请求）或你的项目安装脚本。

小心

不要在 `.agents/environment.json` 或项目安装脚本中硬编码密钥、API key 或 token。请改用下文的**网络密钥（Network secrets）**或**环境变量**。

### 网络密钥与环境变量

全局存储凭据（应用于所有远程项目）或按项目存储（继承全局条目，同时允许为特定项目覆盖）：

*   **网络密钥（Network secrets）**：从不在远程环境内部暴露。代理仅在发往你指定的允许主机的出站 HTTP 请求中注入该密钥（使用 Bearer token、自定义 header、Basic auth、cookie 或查询参数）。尽可能对 API key 和 token 使用网络密钥。
*   **环境变量**：以 shell 环境变量（`KEY=VALUE`）的形式直接在远程环境中可用。在环境中运行的代码和命令可以读取这些值。

### Antigravity App

在 Antigravity App 或 [antigravity.google.com](https://antigravity.google.com) 上，在 **Settings** > **Environment** 配置全局凭据，或在 **Project Settings** > **Environment** 配置按项目的凭据。点击 **+ Add secret** 添加网络密钥，或点击 **+ Add variable** 添加环境变量（支持粘贴 `.env`）。

![环境设置界面，显示 Network secrets 及 Add secret 按钮，以及 Environment variables 及 Add variable 按钮](images/img-04-975140.png)

### Antigravity CLI

在 `--remote-agent` 会话中，运行 `/credentials`（别名 `/creds`）打开脱敏的交互式凭据面板——在面板中输入的密钥不会保存到提示历史或对话转录中：

*   选择顶行并按 Enter 添加主机作用域的网络密钥或环境变量（全局或限定于活动项目）。
*   选择已有凭据并按 Enter 查看详情，按 r 轮换其密钥值，或按 d 删除它。
*   运行 `/credentials list` 打印已保存的凭据，或运行 `/credentials delete <credential-id>` 直接删除一个。

当远程智能体在对话中途提示输入凭据时，CLI 会在聊天中内联渲染凭据提示。

---

## 规则与技能

远程智能体自动加载远程环境中的自定义文件：

*   **规则**：附加仓库中以及持久化的 `~/.gemini` 目录中的 `AGENTS.md` 和 `GEMINI.md` 文件会自动加载到每个远程对话中。
*   **仓库技能**：附加仓库中提交在 `.agents/skills` 下的技能在远程对话中可用。
*   **个人技能**：从 **Customizations** > **Skills** 使用 **+**（**Add Skill**）按钮上传你自己的技能文件夹（每个包含一个 `SKILL.md` 文件，最大 2 MiB、100 个文件）。上传的个人技能与你的账户一起存储，并在你的远程对话中可用。

---

## 源代码管理、终端、预览与浏览器

在 Antigravity App 和 [antigravity.google.com](https://antigravity.google.com) 的桌面浏览器中，使用右侧的 **Overview** 面板（以及[侧边面板](https://antigravity.google/docs/side-panel)）打开 **Review**、**Files**、**Terminal** 和 **Plugins**，预览应用并观看远程浏览器。

### Git 源代码管理

在连接到 GitHub 仓库的项目中，直接在 Antigravity App 和 [antigravity.google.com](https://antigravity.google.com) 的[审查更改](https://antigravity.google/docs/review-changes)窗格（**Overview** 面板中的 **Review**）中检查 Git 状态和差异、暂存或取消暂存文件、丢弃更改、提交并推送。

### 交互式终端

一旦远程对话的环境运行，在 Antigravity App 或 [antigravity.google.com](https://antigravity.google.com) 中点击右侧 **Overview** 面板的 **Terminal**（或在侧边面板打开后点击 **+** > **Terminal**），以在云环境内启动交互式 shell。你可以直接在智能体旁运行命令、检查文件，或与由 `.agents/environment.json` 的 `terminals` 启动的后台开发服务器交互。

在 Antigravity CLI 的 `--remote-agent` 会话中，在空提示上按 ! 进入 bash 模式，在具有流式输出和取消功能的全新远程终端中运行 shell 命令（先发送一条消息以让远程环境启动）。

### 预览

*   **实时应用预览** _（桌面 Web）_：当智能体在云环境内的 localhost 端口上启动 Web 服务器时，可在 [antigravity.google.com](https://antigravity.google.com) 的桌面浏览器中直接预览正在运行的 Web 应用。
*   **交互式 HTML 预览** _（App 和 Web）_：远程智能体直接在对话和产物窗格中渲染交互式 HTML 产物和视觉预览。

### 浏览器使用

远程智能体包含一个内置浏览器智能体，它在云环境内运行，使智能体能够作为任务的一部分打开网页、与运行中的应用交互、检查控制台和网络活动并验证视觉更改。在 Antigravity App 和 [antigravity.google.com](https://antigravity.google.com) 的桌面浏览器中，你可以实时观看远程浏览器在智能体导航和测试页面时的画面。关于通用浏览器智能体能力，参见[浏览器使用](https://antigravity.google/docs/browser)。

_（源代码管理 UI、交互式终端标签页、预览和实时浏览器视图不在 Antigravity CLI 中显示；请使用 ! bash 模式从 CLI 在远程环境中运行 shell 命令。）_

---

## 插件

项目的**资源**会将特定仓库和文件附加到你的工作区，而[插件](https://antigravity.google/docs/plugins)让智能体直接与外部服务交互——例如创建 GitHub 拉取请求、搜索 Drive 或连接合作伙伴工具。

### Antigravity App

在 Antigravity App 或 [antigravity.google.com](https://antigravity.google.com)：

1.  打开左侧边栏的 **Customizations** 并选择 **Marketplace** 标签页。已添加的插件显示在 **Installed** 下。
2.  浏览支持的 Marketplace 插件——包括 **GitHub**、**Google Workspace** 应用（如 Drive、Docs 和 Gmail）以及合作伙伴集成。可用插件概览参见 [Marketplace](https://antigravity.google/docs/marketplace) 指南。
3.  点击插件旁的 **`+`**（**Add**）。OAuth 插件会自动打开登录；技能（skills）、无密钥（keyless）和 API key 插件直接安装。

### Antigravity CLI

在 `--remote-agent` 会话中，运行 `/plugin` 打开云端插件面板：

*   **Discover**：浏览支持的远程插件，在浏览器中连接 OAuth 插件，或用内联脱敏表单配置基于凭据的插件。
*   **Installed**：查看已连接的 OAuth 插件、无密钥插件和已配置的基于凭据的插件，检查详情或断开账户。
*   **Subcommands**：运行 `/plugin list` 列出云端插件及其状态，或运行 `/plugin disconnect <plugin-id>` 断开一个。本地磁盘子命令（`install`、`uninstall`、`enable` 和 `disable`）不在远程会话中使用。

新添加的插件在新对话中生效。你的 OAuth 凭据在静态存储时加密，并在智能体向已授权服务发出请求时安全提供。

---

## 自动化与 Swarm

*   **计划自动化（Scheduled Automations）**：在远程环境中按计划运行重复提示——即使你的本地机器休眠或离线。从 **Automations** 管理计划，或在聊天中运行 [`/automation`](https://antigravity.google/docs/commands/automation) 让智能体为你配置计划和提示。在 Antigravity App 中，你可以直接使用在系统浏览器中打开的 Google 登录提示从应用授权云自动化。
*   **Swarm（`/swarm`）**：在远程对话中运行 [`/swarm`](https://antigravity.google/docs/swarm)，将任务拆分到云环境中共享消息板上协调的并行智能体团队。在 Antigravity App 和 Web 上，在 **Swarm** 面板中监控群体（或点击 swarm 回复下方的 **Open the Swarm UI**）。在 Antigravity CLI 的 `--remote-agent` 会话中，用 `/swarm board` 打开实时看板，或在活动项群体托盘（active-items swarm tray）中跟踪进度（后台轮询增量读取更新，不会唤醒已停止的云环境）。

---

## 权限与设置

远程智能体使用与本地机器分开的独立权限设置。除非你更改，否则远程智能体的默认权限预设为 **Always proceed (Turbo)**，它会在隔离的云环境中运行命令而不请求批准。

可用权限预设：

*   **Request Review**（_「在沙箱中运行命令；敏感操作前询问。」_）：在云端沙箱中运行命令，并在敏感操作前请求确认。
*   **Always proceed (Turbo)**（_「无限制运行所有命令。」_）：运行所有命令而不询问。

注意

在 Antigravity App 的 **Remote** 下拉菜单（**Settings** > **General** > **Permissions**）中，在远程下拉标签同步完成前，沙箱预设仍显示为 **Default**，在那里选择 **Request review** 也解析为同一个沙箱预设。

### Antigravity App

*   **全局远程权限**：打开 **Settings** > **General** > **Permissions** 以单独于 **This computer** 配置 **Remote** 权限（在 [antigravity.google.com](https://antigravity.google.com) 上打开 **Settings** > **Permissions**）。
*   **按对话预设**：在对话输入框中覆盖单个远程对话的权限预设，而不更改全局默认。

![Antigravity App 设置中的权限部分，显示分开的 This computer 和 Remote 权限预设](images/img-05-8323b2.png)

### Antigravity CLI

远程智能体 CLI 会话使用你本地 `settings.json` 中的 [CLI 设置](https://antigravity.google/docs/settings?tab=cli)（如配色方案、详细程度和编辑器模式），但权限和执行模式除外，它们来自你的远程设置。

在 `--remote-agent` 会话中，`/config` 将设置分为两个标签页（按 Tab 切换）：

*   **TUI**：你的本地 CLI 界面设置（隐藏 **Agent Mode**、**Tool Permission**、**Artifact Review**、**Sandbox Mode** 和 **Non-Workspace Access**，它们由远程设置管理）。
*   **Remote Agent**：
    *   **Agent Mode**：选择 `default`、`accept-edits` 或 `plan`（CLI `1.5.14+` 可用；也可以用 Shift + Tab 或 `--mode` 切换）。
    *   **Permission Preset**：在 CLI `1.5.24+` 中为 `proceed-in-sandbox`（在远程沙箱中运行命令，敏感操作前询问）或 `always-proceed (turbo)`（无限制运行所有命令）。更早的 CLI 版本列出 `default`、`request review` 和 `always-proceed (turbo)`。
    *   **Plan Review Policy**：控制智能体是否要求你审查文档，例如实现计划（`always ask` 或 `always proceed`）。

![Antigravity CLI 的 /config 面板，选择了 Remote Agent 标签页，显示 Agent Mode、Permission Preset 和 Plan Review Policy](images/img-06-5f280c.png)

_截图显示 CLI `1.5.24` 之前的 `/config` 面板，当时 **Permission Preset** 尚未合并为 `proceed-in-sandbox` 和 `always-proceed (turbo)`。_

在 `--remote-agent` 会话中运行 `/permissions` 管理远程的允许、拒绝和询问规则。

---

## 当前限制

*   **Auto 权限预设**：**Auto** 权限预设（以及 CLI 中的 `auto` 执行模式）在远程智能体上尚不可用。

### Antigravity CLI

以下 CLI 功能在 `--remote-agent` 会话中尚不可用：

*   打印模式（`--print`）和 `--conversation-path`
*   `GEMINI_API_KEY` 认证（需要 Google 账户登录）
*   `/diff`、`/fork`、`/rewind` 和 `/btw`
*   实时语音模式（`/voice live`）；支持使用 `/voice`、`/voice dictate` 和 `/record` 的语音听写
*   用 `@` 向子智能体发送消息（支持用 `@` 引用云环境中的文件，以及用 `@conversation:` 引用过去的远程对话）
*   仅安装在本地机器上的 MCP 服务器、插件和智能体技能（支持仓库 `AGENTS.md`、`GEMINI.md`、`.agents/skills` 和上传的个人技能）

如果运行不支持的斜杠命令，CLI 会报告该命令在远程智能体会话中不可用。

---

## 故障排除

*   **远程智能体选项缺失或对话无法启动**：验证你已使用符合条件的套餐（Google AI Pro 或 Google AI Ultra）的个人 Google 账户登录。在 CLI 中运行 `/help` 检查已登录账户。如果你使用较旧版本登录，请退出（CLI 中 `/logout`）并重新登录以刷新账户权限（CLI `1.5.4+` 在需要刷新时会自动警告）。
*   **`Project Not Found` 警告（CLI）**：没有项目匹配传给 `--project` 的名称或 ID，因此 CLI 回退到此机器的默认 CLI 项目。运行 `/projects` 列出你的项目。
*   **`is a local conversation` 警告（CLI）**：传给 `--conversation` 的 ID 属于本地对话。不带 `--remote-agent` 启动 `agy` 来恢复它。
*   **`@` 提示先发送消息（CLI）**：远程环境从第一条消息开始。发送一条消息后，`@` 会提示云环境中的文件。
*   **`Not available in remote agent sessions.`（CLI）**：该命令尚不支持于 `--remote-agent` 会话。参见[当前限制](#current-limitations)。

---

## 后续步骤

探索相关文档和指南：

*   [通过 SSH 连接](https://antigravity.google/docs/ssh)：通过 OpenSSH 在 Antigravity App 窗口中直接打开远程 Linux 机器。
*   [Remote Control](https://antigravity.google/docs/remote-control)：连接并控制在你自己的机器上运行的本地 Antigravity App 和 CLI 会话。
*   [项目](https://antigravity.google/docs/projects)：了解项目如何组织工作区、限定范围的设置和对话。
*   [插件](https://antigravity.google/docs/plugins)：在 Antigravity 各界面配置插件和外部集成。
*   [权限与安全](https://antigravity.google/docs/permissions)：配置权限预设和细粒度的工具访问规则。
