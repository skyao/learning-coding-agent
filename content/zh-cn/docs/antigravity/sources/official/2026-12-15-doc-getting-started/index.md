---
title: "Antigravity 入门指南"
linkTitle: "入门指南"
date: 2026-12-15
originalTitle: "Get started"
sourceUrl: "https://antigravity.google/docs/getting-started/"
altUrls: ["https://antigravity.google/docs/getting-started.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：页面介绍 Antigravity 各形态的安装与上手流程：Antigravity App（macOS 13+、Windows 10/11、Linux 需 glibc >= 2.28，另提供 Googlebook 预装与 Web）、Antigravity Web、Antigravity CLI（命令为 `agy`，默认安装到 `~/.local/bin/agy`）、VS Code 1.90+ 等 IDE 扩展与独立 Antigravity IDE，以及 Python 3.10+ 的 `google-antigravity` SDK。App 首次登录会按工作类型选择 Software Engineering 或 Knowledge Work 等界面布局（`v2.30.0+` 个人账号），Web 的云端 Remote Agents 需要 Google AI Pro 或 Google AI Ultra 账号。文档随后按各形态说明创建项目、核心快捷键与斜杠命令，并列出 SDK 的 `LocalAgentConfig` 默认工具策略 `policy.confirm_run_command()`。

**保留理由**：这是唯一集中列出所有 Antigravity 形态的安装要求、最低版本、首次启动流程和基础命令的官方入口页，也是核对各形态支持平台与版本门槛的基准资料。

---

开始使用

欢迎使用 Google Antigravity！按照本指南的说明，在你偏好的形态上开始使用。

## 安装设置

### Antigravity App

1.  下载适用于你操作系统的 Google Antigravity 安装程序（或访问 [antigravity.google/download](https://antigravity.google/download) 查看所有版本）：

    **macOS：**

    [下载 Apple Silicon 版](https://storage.googleapis.com/antigravity-public/antigravity-hub/2.41.0-4809739280973824/darwin-arm/Antigravity.dmg) · [下载 Intel 版](https://storage.googleapis.com/antigravity-public/antigravity-hub/2.41.0-4809739280973824/darwin-x64/Antigravity.dmg)

    **要求：** macOS 13 (Ventura) 或更高版本（Apple Silicon 或 64 位 Intel）

    打开下载的 `Antigravity.dmg` 磁盘映像，将 **Antigravity** 拖入 **Applications** 文件夹。如果你是在升级现有安装，请在提示时选择 **Replace** 而非 **Keep Both**。

    **Windows：**

    [下载 x64 版](https://storage.googleapis.com/antigravity-public/antigravity-hub/2.41.0-4809739280973824/windows-x64/Antigravity-x64.exe) · [下载 ARM64 版](https://storage.googleapis.com/antigravity-public/antigravity-hub/2.41.0-4809739280973824/windows-arm/Antigravity-arm64.exe)

    **要求：** Windows 10（64 位）或 Windows 11

    运行下载的 `.exe` 安装程序，按引导向导完成安装。

    **Linux：**

    [下载 x64 版](https://storage.googleapis.com/antigravity-public/antigravity-hub/2.41.0-4809739280973824/linux-x64/Antigravity.tar.gz) · [下载 ARM64 版](https://storage.googleapis.com/antigravity-public/antigravity-hub/2.41.0-4809739280973824/linux-arm/Antigravity.tar.gz)

    **要求：** Linux，glibc >= 2.28，glibcxx >= 3.4.25（Ubuntu 20+、Debian 10+、Fedora 36+、RHEL 8+）

    用 `tar -xzf Antigravity.tar.gz` 解压归档并启动 `./Antigravity`。

    **Googlebook：**

    [在 Google Play 获取](https://play.google.com/store/apps/details?id=com.google.android.apps.antigravity)

    **要求：** Googlebook OS（Googlebook 预装；通过 Google Play 更新或重新安装）

    Google Antigravity 预装在 Googlebook 上。打开 Google Play 安装更新或重新安装应用。

    **Web：**

    [打开 Web 应用](https://antigravity.google.com) · [Remote Agents 指南](https://antigravity.google/docs/remote-agents/)

    **要求：** 任何现代桌面或移动浏览器（云端 Remote Agents 需要 Google AI Pro 或 Google AI Ultra 个人账号）

    打开 [antigravity.google.com](https://antigravity.google.com) 即可在无需本地安装的情况下启动云端 [Remote Agents](https://antigravity.google/docs/remote-agents/)，或通过 [Remote Control](https://antigravity.google/docs/remote-control/) 连接到你的桌面与 CLI 会话。

2.  从应用启动器或菜单中启动 Google Antigravity。

3.  登录并选择你想如何设置工作区：

    *   **个人 Google 账号**（`v2.30.0+`）：在浏览器中登录后，Antigravity 会询问什么最能描述你的工作——**Software Engineering**、**Knowledge Work**、**Data & Analytics**、**Science**、**Design** 或 **Other**（点击 **Skip** 以默认的 **Software Engineering** 设置开始）：

        ![Antigravity App 的首次启动角色选择界面，询问 What best describes your work?，已选中 Knowledge Work 并带有 Continue 按钮](images/img-01-bfff5e.png)

        你的选择会设定初始的[界面布局](https://antigravity.google/docs/settings#interface-layout)（_Knowledge Work_、_Science_、_Design_ 和 _Other_ 对应 **Knowledge Work**；_Software Engineering_ 和 _Data & Analytics_ 对应 **Software Engineering**），并在你确认 **Terms & Data Use** 通知后，在 Home 消息框上方显示最多三个可关闭的入门提示词：

        ![Antigravity App 的 Home 消息框，带有针对 Google Calendar、Google Drive 和 Google Slides 的三个入门提示词](images/img-02-04d7a1.png)

        选择角色时不会安装任何插件——点击某个入门提示词会在需要时于后台安装其配对的 [Marketplace](https://antigravity.google/docs/marketplace) 插件，预填 `@<Plugin>` 和提示词但不发送，并选中第一个 `<...>` 占位符以便你先编辑（Google Calendar、Drive、Slides 或 Figma 等已连接服务会在你运行提示词时提示你登录）。选择 **Software Engineering** 还会包含 **Bring over my setup from other Agentic Developer Tools**，用于从 [Claude Code](https://antigravity.google/docs/migration/claude-code)、[Codex](https://antigravity.google/docs/migration/codex)、[Cursor](https://antigravity.google/docs/migration/cursor) 和 [Gemini CLI](https://antigravity.google/docs/cli/gcli-migration) 导入 MCP 服务器、技能、规则和指令。你可以随时在 **Settings** > **General** > **[Interface Layout](https://antigravity.google/docs/settings#interface-layout)** 中忽略任意建议或切换布局。如果你选择 **Knowledge Work**，请按照 [Knowledge Work 入门](https://antigravity.google/docs/learn/knowledge-work) 完成引导式的第 1 天演练，包含 Google Workspace 和行内文档审阅。

    *   **Gemini Enterprise 与 Google Cloud 账号**：在[登录](https://antigravity.google/docs/install)时选择 **Use Business Account**，选择分配给你的许可证和 Google Cloud 项目，或使用自己的项目按量付费。使用 Google Workspace 账号？请参阅 [Google Workspace 账号](https://antigravity.google/docs/workspace)。

### Antigravity Web

1.  在任何现代桌面或移动浏览器中打开 **[antigravity.google.com](https://antigravity.google.com)**——无需本地安装：

    [打开 Web 应用](https://antigravity.google.com)

    **要求：** 任何现代桌面或移动浏览器。[Remote Agents](https://antigravity.google/docs/remote-agents) 云端会话需要 **Google AI Pro** 或 **Google AI Ultra** 的个人 Google 账号；[Remote Control](https://antigravity.google/docs/remote-control) 可连接到任何本地 Antigravity App 或 CLI 会话。

2.  用你的 Google 账号登录，打开 Antigravity Web 工作区：

    ![Antigravity Web 工作区，显示左侧导航栏、云端项目选择器、Set up my environment 快捷方式和消息框中的 Gemini 4 Neon Medium](images/img-03-6e8ece.webp)

3.  选择你想如何从浏览器运行会话：

    *   **Remote Agents（云端环境）**：立即开始一条提示词或创建云端项目——即使你关闭浏览器标签页或切换设备，会话仍会在由 Google 管理的隔离云端环境中继续运行。
    *   **Remote Control（已连接的机器）**：如果你已经在运行桌面端 **Antigravity App** 或 **Antigravity CLI**，可使用实例切换器（桌面侧栏中 **Settings** 下方，或移动端顶栏）在 **Remote Conversations** 与已连接的本地机器之间切换。在移动设备上，你还可以把 Web 应用安装到主屏幕以接收推送通知。

### Antigravity CLI

1.  使用适用于你操作系统的自动安装器安装 Antigravity CLI（`agy`）二进制文件：

    **macOS / Linux / Googlebook：**

    ```bash
    curl -fsSL https://antigravity.google/cli/install.sh | bash
    ```

    默认二进制位置：`~/.local/bin/agy`

    **Windows (PowerShell)：**

    ```powershell
    irm https://antigravity.google/cli/install.ps1 | iex
    ```

    默认二进制位置：`C:\Users\<username>\AppData\Local\agy\bin`

    **Windows (CMD)：**

    ```cmd
    curl -fsSL https://antigravity.google/cli/install.cmd -o install.cmd && install.cmd && del install.cmd
    ```

    默认二进制位置：`C:\Users\<username>\AppData\Local\agy\bin`

2.  打开终端窗口并验证安装：

    ```bash
    agy --version
    ```

3.  首次启动时完成交互式终端配置：

    *   **配色方案**：选择你的视觉偏好（Dark、Solarized Dark、Solarized Light 或终端默认）。
    *   **渲染模式**：选择 **Alt-Screen** 模式（全屏缓冲区）或 **Inline** 模式（在终端历史中顺序输出）。
    *   **工作区信任**：确认你信任该仓库目录，然后智能体才会开始文件索引。

注意

关于身份验证选项或企业配置，请查阅 **[Authenticate 指南](https://antigravity.google/docs/install?tab=cli)** 和 **[Enterprise 指南](https://antigravity.google/docs/enterprise)**。

### 面向 IDE

1.  为你偏好的编辑器安装 Google Antigravity 官方扩展，或下载独立的 **Antigravity IDE**：

    **VS Code：**

    [从 VS Code Marketplace 安装](https://marketplace.visualstudio.com/items?itemName=Google.google-antigravity)

    **要求：** 在 macOS、Linux 或 Windows 上的 Visual Studio Code 1.90 或更高版本。

    打开扩展侧栏（macOS 上 Cmd + Shift + X，Windows/Linux 上 Ctrl + Shift + X），搜索 **Google Antigravity**，点击 **Install**。参见 [VS Code 扩展指南](https://antigravity.google/docs/ide/extensions/vscode)。

    **JetBrains：**

    **要求：** 任何基于 IntelliJ 的 IDE（IntelliJ IDEA、PyCharm、WebStorm、GoLand、CLion、Rider）2026.2.1 或更高版本。

    打开 **JetBrains AI** > **Settings** > **Agents**，搜索 **Antigravity**，点击 **Install**。参见[基于 IntelliJ 的 IDE 指南](https://antigravity.google/docs/ide/extensions/jetbrains)。

    **Android Studio：**

    **要求：** 支持 [Bring Your Own Agent](https://developer.android.com/studio/releases#bring-your-own-agent)（ACP）的 Android Studio 版本。

    打开 **Agent** 工具窗口，点击面板顶部的智能体选择器，选择 **Google Antigravity**（或在 **Settings** > **Tools** > **AI** > **Agents** 的 **Marketplace** 标签页中安装）。参见 [Android Studio 指南](https://antigravity.google/docs/ide/extensions/android-studio)。

    **Visual Studio：**

    [从 Visual Studio Marketplace 下载](https://marketplace.visualstudio.com/items?itemName=Google.GoogleAntigravity)

    **要求：** Windows 10/11 上的 Visual Studio 2026（版本 17.8 或更高）。

    依次打开 **Extensions** > **Manage Extensions**，搜索 **Google Antigravity**，点击 **Download**，然后重启 Visual Studio 以完成 VSIX 安装。参见 [Visual Studio 指南](https://antigravity.google/docs/ide/extensions/visual-studio)。

    **Zed：**

    **要求：** macOS 或 Linux 上的 Zed 0.140.0 或更高版本。

    打开命令面板（Cmd + Shift + P / Ctrl + Shift + P），运行 `agent: open settings`，进入 **External Agents** > **Add** > **Install from Registry** 安装 **Antigravity**。参见 [Zed 指南](https://antigravity.google/docs/ide/extensions/zed)。

    **Xcode：**

    **要求：** macOS 上的 Xcode 27 beta 6 或更高版本。

    打开 **Xcode** > **Settings**（Cmd + ,），选择 **Intelligence** 面板，点击 **Antigravity** 旁边的 **Get**。参见 [Xcode 指南](https://antigravity.google/docs/ide/extensions/xcode)。

    **Eclipse：**

    [从 Eclipse Marketplace 安装](https://marketplace.eclipse.org/content/google-antigravity)

    **要求：** macOS、Linux 或 Windows 上的 Eclipse 2026-06 或更高版本。

    选择 **Help** > **Eclipse Marketplace…**，搜索 **Google Antigravity**，点击 **Install**，并在提示时重启 Eclipse。查看 [Eclipse 指南](https://antigravity.google/docs/ide/extensions/eclipse)。

    **Antigravity IDE：**

    [下载 Antigravity IDE](https://antigravity.google/download#antigravity-ide)

    **要求：** macOS 12 (Monterey)+、Windows 10（64 位）+，或 Linux / Googlebook（glibc >= 2.28，glibcxx >= 3.4.25）。

    从 [antigravity.google/download](https://antigravity.google/download) 下载适用于你平台的独立 **Antigravity IDE** 安装程序。当 macOS 或 Windows 上有新版本可用时，Antigravity IDE 会在后台下载并提示你点击 **Restart to Update**（系统级 Windows 安装则显示 **Install Update**）。在 Linux 上，标题栏中会出现 **Update Available** 按钮，账号图标上会出现角标。点击 **Update Available** 查看说明：如果你通过 apt 等包管理器安装 Antigravity IDE，请通过系统的更新流程更新；如果你从 tarball 安装，请自行下载新的 tarball：

    ![Linux 上的 Antigravity IDE 标题栏，账号图标上带有一个 1 角标，旁边是 Update Available 按钮](images/img-04-d5887f.png)

    **基本导航（Editor 与 Agent 面板）：** 智能体运行在编辑器右侧的 **Agent** 侧面板中。按 Cmd + L（Windows/Linux 上为 Ctrl + L）将焦点移到该面板。从编辑器中按下时，这还会把选中的行（或当前行）作为上下文加入提示词。按 Cmd + Shift + L（Ctrl + Shift + L）开始新对话。要显示或隐藏面板，点击标题栏中的 **Toggle Agent**：

    ![Antigravity IDE 编辑器，右侧打开 Agent 侧面板，显示一个新对话，模型选择器中选中了 Gemini 4 Argon Medium](images/img-05-ecaa25.png)

2.  在 Antigravity 面板或设置中收到提示时，使用你的个人 Google 账号或 **Gemini Enterprise** 凭据登录（企业支持覆盖各 IDE 扩展——VS Code、Visual Studio、JetBrains、Android Studio、Zed、Xcode 和 Eclipse）。

### Antigravity SDK

1.  在 Python 3.10+ 虚拟环境中从 PyPI 安装 `google-antigravity`。请始终从 PyPI 安装，而不是直接克隆仓库，因为 macOS、Linux 和 Windows 的平台 wheel 包内附带了编译好的本地运行时二进制文件：

    ```bash
    pip install google-antigravity
    ```

    若要使用 Poetry 或 uv，或包含可选的 OpenTelemetry 追踪依赖：

    ```bash
    # Poetry
    poetry add google-antigravity

    # uv
    uv add google-antigravity

    # Optional OpenTelemetry extra
    pip install "google-antigravity[otel]"
    ```

2.  在启动智能体之前配置身份验证（参见 [SDK 身份验证](https://antigravity.google/docs/sdk/authentication)）：

    对于 Gemini Developer API，导出 `GEMINI_API_KEY`（或传入 `LocalAgentConfig(api_key="...")`）：

    ```bash
    export GEMINI_API_KEY="your_api_key_here"
    ```

    注意

    **Gemini Enterprise Agent Platform 与本地模型**：对于 Gemini Enterprise Agent Platform（原 Vertex AI），可使用快速模式（Express Mode）并配置 `LocalAgentConfig(vertex=True, api_key="your_api_key_here")`，或使用应用默认凭证（Application Default Credentials）配置标准模式（Standard Mode）：

    ```bash
    # Either GOOGLE_GENAI_USE_VERTEXAI or GOOGLE_GENAI_USE_ENTERPRISE enables Standard Mode.
    export GOOGLE_GENAI_USE_VERTEXAI=True
    export GOOGLE_CLOUD_PROJECT="your-gcp-project"
    export GOOGLE_CLOUD_LOCATION="us-central1"
    gcloud auth application-default login
    ```

    要在没有 API 密钥的情况下离线运行，可使用 `LiteRTAgentConfig`（配合 `litert-lm`）或 `LocalOpenAIAgentConfig`（Ollama、LM Studio 或 vLLM）。参见[本地模型](https://antigravity.google/docs/sdk/local-models)。

## 创建项目

### Antigravity App

智能体在**项目（Projects）**中运行，项目定义了你工作区的仓库边界、文件范围和安全权限。

1.  点击左侧边栏中的 **New Project** 图标（带加号的文件夹）。

2.  点击 **Add Folder** 选择一个或多个本地 Git 仓库或工作目录。

3.  点击 **Create**。

4.  在提示词输入框中输入指令（例如：`Add unit tests for the authentication handlers`）并按 Enter。

5.  在设置弹窗中选择一个**模式（Mode）**来启动智能体（在 **Software Engineering** [界面布局](https://antigravity.google/docs/settings#interface-layout)中）：

    *   **本地模式（Local mode）**：智能体直接在你的活动文件夹中运行。
    *   **新工作树模式（New worktree mode）**：智能体在隔离的 Git 工作树（worktree）中运行。

    在 **Knowledge Work** [界面布局](https://antigravity.google/docs/settings#interface-layout)中，对话直接在项目的文件夹中运行，不会提示创建 Git 工作树——你也可以直接从 **Home** 开始聊天，无需先创建项目。

### Antigravity Web

Antigravity Web 中的项目会把外部**资源（Resources）**直接挂载到隔离的云端工作区：

1.  打开消息框上方的项目选择器，选择 **Create Project**。

2.  点击 **\+ Add Resource** 连接 **GitHub** 仓库、**Google Drive** 文件，或从设备**上传文件**（也可以点击 **Skip** 以空云端环境开始）：

    ![Antigravity Web 的 Create Project 对话框，Add Resource 已打开，显示 Google Drive、Upload Files 和 GitHub 连接](images/img-06-6dcb65.webp)

3.  输入项目名称并点击 **Create**。

4.  *（可选）*点击 **Set up my environment**（或运行 `/env-setup`）自动配置项目包、运行时和 `.agents/environment.json`，或浏览左侧边栏中的 **Plugins** 添加 Google Workspace 和 Build with Google 集成：

    ![Antigravity Web 的 Customizations Marketplace，Featured 中显示 Firebase，旁边还有 Google Workspace 和 Build with Google 插件](images/img-07-097316.webp)

5.  在消息框中输入指令，确认你的模型（例如 **Gemini 4 Neon**）和权限预设，然后按 Enter。

### Antigravity CLI

在终端中进入任意代码库目录并开始会话：

1.  创建或进入一个项目目录并启动 TUI：

    ```bash
    mkdir agy-demo && cd agy-demo
    agy
    ```

2.  输入你的第一个任务提示词并按 Enter：

    ```prompt
    Write a simple python script to fetch web page text
    ```

    智能体会索引工作区并在工作区中创建 `main.py`。在提示时按 Y 批准创建文件（在 `auto` 模式下，工作区编辑和沙箱内命令会自动运行）。

3.  随时检查差异或审阅产物：

    *   运行 `/diff` 打开交互式差异查看器，检查每一轮的改动；或在收到通知时按 Ctrl + R 审阅生成的产物（例如实施计划）（按 Esc 返回提示词）。
    *   如果你想在 `auto`、`plan`、`default` 和 `accept-edits` [执行模式](https://antigravity.google/docs/cli/modes)之间切换，请在提示词框内按 Shift + Tab。

4.  让智能体执行一条测试命令以验证输出：

    ```text
    Run the python script and show me the output
    ```

    按 Y 确认并运行 `python3 main.py`（在 `auto` 模式下，智能体会自动在终端沙箱内运行它）。完成后，按 Ctrl + D（或输入 `/exit`）关闭 TUI 会话。

### 面向 IDE

1.  在你偏好的编辑器中打开工作区文件夹、仓库或解决方案。
2.  打开 IDE 中的 Antigravity 面板或智能体视图（例如，点击 VS Code 活动栏中的 Antigravity 图标，在 Visual Studio 中按 Ctrl + \\、Ctrl + Alt + L，在 Eclipse 中选择 **Antigravity** > **Toggle Chat**，或在 JetBrains AI、Android Studio、Zed External Agents 或 Xcode Intelligence 中选择 Antigravity）。
3.  在对话面板中输入任务提示词，启动一个与其他 Antigravity 生态共享上下文和[自定义项](https://antigravity.google/docs/skills)的智能体会话。
4.  直接在编辑器内检查交互式实施计划、审阅细粒度行内差异，并执行多步骤工程任务。

### Antigravity SDK

1.  创建一个名为 `hello_agent.py` 的文件，初始化 `LocalAgentConfig` 并运行 `Agent` 会话（参见 [SDK 快速入门](https://antigravity.google/docs/sdk/quickstart)）：

    ```python
    import asyncio
    from google.antigravity import Agent, LocalAgentConfig


    async def main():
        config = LocalAgentConfig()
        async with Agent(config) as agent:
            response = await agent.chat(
                "Summarize README.md and highlight the main entry points."
            )
            print(await response.text())


    if __name__ == "__main__":
        asyncio.run(main())
    ```

2.  在终端中运行智能体脚本：

    ```bash
    python hello_agent.py
    ```

3.  配置声明式工具策略：

    默认情况下，`LocalAgentConfig` 会应用 `policy.confirm_run_command()`，它允许内置工具，但 `run_command` 除外（除非你传入审批处理程序，否则拒绝执行）。使用 `from google.antigravity import policy` 收紧或自定义访问权限：

    ```python
    from google.antigravity import LocalAgentConfig, policy

    config = LocalAgentConfig(
        policies=[
            policy.deny_all(),
            policy.allow("view_file"),
        ]
    )
    ```

## 快捷键与命令

### Antigravity App

#### 导航快捷键

| 操作 | macOS | Windows / Linux | 描述 |
| --- | --- | --- | --- |
| **对话选择器** | Cmd + K | Ctrl + K | 按标题或全文搜索过往对话并切换到其中一个 |
| **文件搜索** | Cmd + P | Ctrl + P | 按名称搜索当前项目中的文件并打开 |
| **命令** | Cmd + Shift + P | Ctrl + Shift + P | 搜索并运行应用命令 |
| **查找** | Cmd + F | Ctrl + F | 在当前对话或打开的文件中查找文本 |
| **聚焦输入框** | Cmd + L | Ctrl + L | 将光标焦点直接移到消息框 |
| **新对话** | Cmd + N | Ctrl + N | 开始全新的自主智能体会话 |
| **上一个或下一个对话** | Option + ↑ / ↓ | Alt + ↑ / ↓ | 移到侧栏中的上一个或下一个对话 |

关于搜索对话、文件和命令的更多内容，参见[搜索与命令面板](https://antigravity.google/docs/search)。

#### 核心斜杠命令

| 命令 | 描述 |
| --- | --- |
| [`/goal`](https://antigravity.google/docs/commands/goal) | 自主运行任务直到完成，不会为中间输入而暂停。 |
| [`/grill-me`](https://antigravity.google/docs/commands/grill-me) | 提示智能体在开始实施前向你访谈以了解需求。 |
| [`/schedule`](https://antigravity.google/docs/commands/schedule) | 将指令作为一次性延时任务或重复 cron 计划运行。 |
| [`/browser`](https://antigravity.google/docs/commands/browser) | 将实时 UI 测试、截图和网页检查委派给[浏览器子智能体](https://antigravity.google/docs/browser)（个人账号 `v2.30.0+` 使用内置浏览器，或使用 Google Chrome）。 |
| [`/plugin`](https://antigravity.google/docs/plugins) | 管理已安装的 [Marketplace](https://antigravity.google/docs/marketplace) 插件，或创建并配置自定义插件包。 |

### Antigravity Web

#### 核心 Web 命令与控件

| 功能 / 命令 | 描述 |
| --- | --- |
| [`/env-setup`](https://antigravity.google/docs/remote-agents#setup-scripts-and-env-setup) | 检查附加的仓库或文件，并配置 `.agents/environment.json` 或云端项目设置脚本。 |
| [`/automation`](https://antigravity.google/docs/commands/automation) | 配置在云端 **Automations** 下运行的重复计划自动化。 |
| [`/swarm`](https://antigravity.google/docs/swarm) | 将复杂任务拆分给云端环境中一个在共享消息板上协作的并行智能体团队。 |
| **Plugins** | 直接从左侧边栏浏览并添加精选的 Google Workspace 和 Build with Google 集成。 |
| **实例切换器** | 通过 [Remote Control](https://antigravity.google/docs/remote-control) 在云端 **Remote Conversations** 与已连接的本地桌面 App 或 CLI 机器之间切换。 |

### Antigravity CLI

#### 常用 CLI 命令

| 命令 | 描述 |
| --- | --- |
| `agy` | 在当前目录中启动交互式 TUI。 |
| `agy -i "prompt"` | 带初始提示词启动交互式会话。 |
| `agy -p "prompt"` | 以非交互方式运行单条提示词并打印响应。 |
| `/agents` | 在活动的后台子智能体之间切换。 |
| `/statusline` | 切换或配置终端状态栏显示。 |
| `/usage` | 显示当前模型积分消耗和配额限制。 |
| `/exit` | 关闭 TUI 并恢复你原来的 shell 会话。 |

#### 键盘快捷键

| 快捷键 | 操作 |
| --- | --- |
| Ctrl + R | 打开 **Artifact Review** 屏幕以检查计划和差异 |
| Tab | 检查文件差异和工具执行详情 |
| Ctrl + C | 中断当前智能体生成 |
| Ctrl + O | 展开或折叠活动的工具执行胶囊 |
| Ctrl + D | 退出活动的 Antigravity CLI 会话 |
| Esc | 退出差异检查器或关闭活动浮层 |

### 面向 IDE

#### 编辑器命令与快捷键

| IDE | 快捷键 / 命令 | 操作 |
| --- | --- | --- |
| **VS Code** | Cmd + Shift + X / Ctrl + Shift + X | 打开扩展侧栏以安装或管理 **Google Antigravity** |
| **Visual Studio** | Ctrl + \\、Ctrl + Alt + L | 打开 Antigravity 工具窗口 |
| **Zed** | Cmd + Shift + P / Ctrl + Shift + P → `agent: open settings` | 打开 Agent 设置以配置 **External Agents** |
| **JetBrains** | **JetBrains AI** > **Settings** > **Agents** | 安装或配置 **Antigravity** 智能体 |
| **Android Studio** | **Agent** 工具窗口 | 从智能体选择器中选择 **Google Antigravity** |
| **Xcode** | Cmd + , → **Intelligence** | 在 Xcode 设置中管理和验证 **Antigravity** |
| **Eclipse** | Cmd + Option + E / Ctrl + Alt + K | 切换 **Antigravity** 聊天视图 |

#### 身份验证

在编辑器的 Antigravity 面板或 AI 智能体设置中，使用个人 Google 账号或 **Gemini Enterprise** 凭据直接登录。关于各编辑器的设置和企业登录步骤，参见[身份验证与许可](https://antigravity.google/docs/ide/extensions#authentication-and-licensing)。

### Antigravity SDK

#### 常用 SDK 方法与配置

| 方法 / 配置 | 描述 |
| --- | --- |
| `await agent.chat(prompt)` | 开始一轮并返回可流式读取的 `ChatResponse`（`async for token in response` 或 `await response.text()`）。 |
| `LocalAgentConfig(model=..., workspaces=...)` | 配置目标模型（`str` 或 `ModelTarget`）和工作区目录（默认为当前目录）。 |
| `LocalAgentConfig(policies=...)` | 使用 `google.antigravity.policy` 设置声明式工具策略（默认为 `policy.confirm_run_command()`）。 |
| `LocalAgentConfig(system_instructions=...)` | 设置纯字符串、`TemplatedSystemInstructions` 或 `CustomSystemInstructions` 人格设定。 |
| `LocalAgentConfig(vertex=True, ...)` | 使用 `api_key`（Express Mode）或 `project` 与 `location`（配合 ADC 的 Standard Mode）连接到 Gemini Enterprise Agent Platform。 |
| `LiteRTAgentConfig` / `LocalOpenAIAgentConfig` | 使用设备端 `.litertlm` 检查点或本地 OpenAI 兼容服务器离线运行智能体。 |

继续阅读 [SDK 快速入门](https://antigravity.google/docs/sdk/quickstart)、[身份验证](https://antigravity.google/docs/sdk/authentication)、[模型与配置](https://antigravity.google/docs/sdk/models) 和 [API 参考](https://antigravity.google/docs/sdk/reference)。

## 更多资源

### Antigravity App

[

Learn

Learn with Antigravity

AI 工程基础与可动手实践的构建指南，附可运行的提示词。

](https://antigravity.google/docs/learn/)[

Core

功能指南

自主子智能体、可视化产物和工具集成。

](https://antigravity.google/docs/features/)[

Security

权限

本地安全边界、沙箱和执行闸门。

](https://antigravity.google/docs/permissions/)[

Models

选择模型

推理投入级别、思考预算和受支持的前沿模型。

](https://antigravity.google/docs/models/)

### Antigravity Web

[

Cloud

Remote Agents

使用 GitHub 仓库、Google Drive 文件和实时预览运行云端智能体会话。

](https://antigravity.google/docs/remote-agents/)[

Remote

Remote Control

从桌面或移动浏览器连接到活动的本地 App 和 CLI 会话。

](https://antigravity.google/docs/remote-control/)[

Plugins

Plugin Marketplace

在 Antigravity Web 内添加 Google Workspace 和 Build with Google 集成。

](https://antigravity.google/docs/marketplace/)[

Models

选择模型

比较 Gemini 4 模型、推理级别和套餐可用性。

](https://antigravity.google/docs/models/)

### Antigravity CLI

[

Learn

Learn with Antigravity

提示技巧、上下文卫生和可在 CLI 中运行的动手构建指南。

](https://antigravity.google/docs/learn/)[

Workflow

最佳实践

验证闭环、规则文件和会话检查点。

](https://antigravity.google/docs/cli/best-practices/)[

Debug

CLI 故障排查

路径解析、keyring 身份验证和 SSH 转发。

](https://antigravity.google/docs/cli/troubleshooting/)[

Reference

CLI 参考

命令、键绑定和 JSON schema 的目录。

](https://antigravity.google/docs/cli/reference/)

### 面向 IDE

[

Extensions

IDE 扩展概览

受支持的编辑器、统一身份验证和跨 IDE 的企业许可。

](https://antigravity.google/docs/ide/extensions/)[

VS Code

Visual Studio Code

从 VS Code Marketplace 安装并配置本地工作区。

](https://antigravity.google/docs/ide/extensions/vscode/)[

JetBrains

基于 IntelliJ 的 IDE

在 IntelliJ IDEA、PyCharm、WebStorm、GoLand 和 Rider 中设置 Antigravity 智能体。

](https://antigravity.google/docs/ide/extensions/jetbrains/)[

Enterprise

企业治理

配置 Gemini Enterprise 登录、IAM 策略和 VPC Service Controls。

](https://antigravity.google/docs/enterprise/)

### Antigravity SDK

[

Start here

SDK 快速入门

安装 google-antigravity，运行你的第一个单轮、流式或交互式智能体。

](https://antigravity.google/docs/sdk/quickstart/)[

Auth

身份验证

配置 Gemini API 密钥、Gemini Enterprise Express 与 Standard 模式，或离线执行。

](https://antigravity.google/docs/sdk/authentication/)[

Configuration

模型与配置

选择模型、端点、思考级别、服务层级和 LocalAgentConfig 选项。

](https://antigravity.google/docs/sdk/models/)[

Reference

API 参考

查询导出的类、配置类型、工具、策略、钩子、触发器和错误。

](https://antigravity.google/docs/sdk/reference/)

## 按用例探索

从安装配置直接进入跨 Antigravity App、CLI、IDE 和 SDK 的端到端工程、研究和团队工作流。

[全部 21 个用例→](https://antigravity.google/use-cases/)

*   *   App
    *   CLI
    *   IDE

    ### 前端与实时浏览器 QA

    构建响应式 UI，然后让浏览器子智能体点击走查流程、截取屏幕截图并报告控制台错误。

    使用

    *   浏览器子智能体

    [查看用例→](https://antigravity.google/use-cases/frontend/)[浏览器使用指南](https://antigravity.google/docs/browser/)

*   *   App
    *   CLI
    *   IDE
    *   SDK

    ### 全栈与实施计划

    通过可审阅的实施计划和行内差异审阅协调多文件的后端与前端改动。

    使用

    *   实施计划

    [查看用例→](https://antigravity.google/use-cases/fullstack/)[实施计划指南](https://antigravity.google/docs/implementation-plan/)

*   *   App
    *   CLI
    *   SDK

    ### 遗留迁移与智能体集群

    将框架升级和多模块重构拆分给有名称的 swarm 工作单元，并由一个运行你的测试的验证者进行校验。

    使用

    *   /swarm

    [查看用例→](https://antigravity.google/use-cases/legacy-migrations/)[Swarm 指南](https://antigravity.google/docs/swarm/)

*   *   App
    *   CLI
    *   IDE

    ### 自动化测试与沙箱

    在操作系统级终端沙箱中运行测试套件，让智能体命令远离你的敏感文件。

    使用

    *   终端沙箱
    *   /goal

    [查看用例→](https://antigravity.google/use-cases/automated-testing/)[终端沙箱指南](https://antigravity.google/docs/sandbox/)

*   *   App
    *   CLI
    *   SDK

    ### 数据管道与 SQL 工程

    使用 Data Agent Kit 包编写 BigQuery SQL 和 dbt 转换，然后在 Jupyter notebooks 中分析结果。

    使用

    *   Notebooks
    *   MCP

    [查看用例→](https://antigravity.google/use-cases/data-pipelines/)[Build with Google 指南](https://antigravity.google/docs/build-with-google/)

*   *   App
    *   CLI
    *   IDE
    *   SDK

    ### 企业治理与团队工作流

    借助 Gemini Enterprise 许可证、集中式管理控件和 Google Cloud 上的 VPC Service Controls 在团队间推广。

    使用

    *   Google Cloud

    [查看用例→](https://antigravity.google/use-cases/enterprise/)[Enterprise 指南](https://antigravity.google/docs/enterprise/)
