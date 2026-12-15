---
title: "Agent 设置"
linkTitle: "Agent 设置"
date: 2026-12-14
originalTitle: "Agent settings"
sourceUrl: "https://antigravity.google/docs/agent-settings/"
altUrls: ["https://antigravity.google/docs/agent-settings.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：页面说明如何配置智能体执行终端命令、修改文件和使用终端沙箱的方式。App 的更新权限设置包含 Request Review（默认）、Auto 和 Turbo 三种预设，自 v2.39.0 起原有的 Default 与 Request Review 合并为 Request Review，Auto 在 v2.23.0+（macOS/Linux）与 v2.26.0+（Windows）可用且不适用于企业账号；预设可在全局、单项目或消息框三处切换。App 的历史权限设置适用于商业和企业账号，包含 Terminal command auto execution、Agent non-workspace file access 和 Terminal sandbox mode，默认仅可访问项目内文件夹及 ~/.gemini/antigravity/。CLI 通过 agentMode（default、auto、accept-edits、plan）、toolPermission（request-review、proceed-in-sandbox、strict、always-proceed）、enableTerminalSandbox 和 allowNonWorkspaceAccess 控制行为，配置在 ~/.gemini/antigravity-cli/settings.json 或通过 /config、命令行参数设置；auto 模式自 v1.3.5+（macOS/Linux）和 v1.4.4+（Windows）可用，企业账号除外。

**保留理由**：汇总了 App 新旧两套权限预设的语义与版本变更历史，以及 CLI 的四个设置项取值、默认值和覆盖关系，包含版本门槛、企业账号例外与沙箱不可用时的回退行为。

---

Agent 设置

适用于：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Visual Studio、Eclipse）、Antigravity IDE

配置 Antigravity 智能体如何在桌面应用和 CLI 中执行终端命令、修改文件以及使用终端沙箱。

## Antigravity App

### 更新后的权限设置

#### 权限设置

此设置通过一个**权限预设**来控制智能体动作——终端命令、文件访问、MCP 工具和网页读取——如何获得批准：

*   **请求审查（Request Review）** _（默认）_：当[终端沙箱](https://antigravity.google/docs/sandbox)可用时（_「在沙箱中运行命令；敏感操作前询问。」_），命令在沙箱内无需提示即可运行，在沙箱外运行则需要批准，并且智能体可以读写工作区和临时目录（其他任何访问都需要先询问）。当终端沙箱不可用时（_「每条命令都需要批准。」_），沙箱处于关闭状态，每条终端命令都需要批准，文件访问仅限于工作区且无需询问。
*   **自动（Auto）**（_「自动决定命令是否运行。」_）：命令在[终端沙箱](https://antigravity.google/docs/sandbox)内无需提示即可运行，智能体可以读写工作区和临时目录而无需询问。当某条命令需要在沙箱外运行时，Antigravity 会自动评估：安全、可逆的命令无需提示即可继续，而高风险或不可逆的操作仍会暂停等待你的批准。对于项目之外的文件编辑，**自动**还会自动批准其他受版本控制仓库内的安全编辑，以及在安全、非隐藏、非系统路径上非替换式的添加，而其他工作区之外的写入仍需提示批准。
*   **极速（Turbo）**（_「无限制运行所有命令。」_）：所有命令都无需提示即可运行，没有隔离或限制，并且智能体对你的文件系统拥有完整的读写权限。

你配置的允许（allow）、拒绝（deny）和询问（ask）权限规则叠加在预设之上，并且始终优先。要了解更多，请参阅**[智能体权限](https://antigravity.google/docs/permissions)**。

注意

从 `v2.39.0` 开始，原先独立的**默认（Default）**和**请求审查（Request Review）**预设合并为**请求审查（Request Review）**，并默认选中（在 `v2.38.0` 及更早版本中，沙箱化选项标为**默认（Default）**，旁边是无沙箱的**请求审查（Request Review）**选项）。**自动（Auto）**（在 2.29.0 及更早版本中显示为**自动预览（Auto (Preview)）**）在沙箱可用的 macOS 和 Linux 上自 `v2.23.0+` 起可用，在 Windows 上自 `v2.26.0+` 起可用。它目前不适用于商业或企业账号，包括 [Gemini Enterprise 中的 Antigravity](https://antigravity.google/docs/enterprise)。

#### 更改你的权限预设

你可以在三个位置更改预设：

*   **针对所有项目**：打开 **设置** > **通用** > **全局权限** > **权限预设**（如果你可以使用远程智能体，则为 **权限** > **这台计算机**）。
*   **针对单个项目**：在 **设置** > **项目** 下覆盖全局预设。项目默认使用**继承全局（Inherit Global）**，即跟随你的全局预设。
*   **从消息框**（`v2.23.0+`）：从权限选择器中选择一个预设。选择预设只应用于**当前对话**（或从主屏幕开始的下一段对话），不会更改你的全局或项目默认值。要将对话恢复为你配置的默认值，请选择标有**来自设置（From settings）**的预设。

关于设置选择器和消息框选择器的截图，请参阅**[更改你的权限预设](https://antigravity.google/docs/permissions#change-your-permission-preset)**。

### 此前的权限设置

注意

商业和企业账号使用以下设置，而不是上面的权限预设。

#### 终端命令自动执行

此设置控制智能体如何执行生成的 shell 命令：

*   **需要审查（Require Review）**：智能体绝不会在没有提示的情况下执行终端命令（明确添加到可配置允许列表中的命令除外）。
*   **在沙箱中继续（Proceed in Sandbox）**：命令在[终端沙箱](https://antigravity.google/docs/sandbox)内无需提示即可运行；需要在其外运行的命令仍需审查。
*   **始终继续（Always Proceed）**：智能体无需提示即可执行命令（明确添加到可配置拒绝列表中的命令除外）。

#### 智能体非工作区文件访问

此设置允许智能体查看和编辑活动项目文件夹之外的文件：

*   默认情况下，智能体只能访问项目内的文件夹以及应用的本地应用数据目录 `~/.gemini/antigravity/`（其中包含 artifacts、知识条目等）。
*   执行这一边界可以保护你本地的敏感数据。请谨慎启用非工作区访问。

#### 终端沙箱模式

此设置将智能体的终端命令限制在隔离沙箱内：

*   启用后，shell 命令在沙箱内执行，无法访问敏感系统路径或未经授权的网络。
*   你可以在应用首选项中全局配置此设置，也可以按项目覆盖。
*   要了解更多，请参阅**[终端沙箱](https://antigravity.google/docs/sandbox)**指南。

## Antigravity CLI

### 智能体执行与权限设置

Antigravity CLI 让你通过 `/config`（`/settings`）、`~/.gemini/antigravity-cli/settings.json` 或命令行标志来配置智能体如何编辑文件、运行 shell 命令以及执行工作区边界：

*   **智能体模式（`agentMode` / `--mode`）**：控制会话执行模式（在会话期间按 Shift + Tab 循环切换）：
    *   `default`（在 `/config` 中选择 `default`，或在 `settings.json` 中将 `agentMode` 设为 `""`）：在修改或创建文件前提示进行交互式 diff 审查，命令则遵循 `toolPermission`。
    *   `auto`（自 `v1.5.7` 起为默认值，`auto` 模式在该版本可用）：自动批准工作区文件编辑，允许无需提示读取工作区之外的文件（`v1.5.14+`），自动批准其他受版本控制仓库内的安全的工作区外编辑，以及在安全、非隐藏、非系统路径上非替换式的添加（而其他工作区之外的写入仍需提示），默认在[终端沙箱](https://antigravity.google/docs/sandbox)内运行终端命令，并自动评估需要在沙箱外运行的命令，使安全、可逆的命令无需提示即可运行，而高风险或不可逆的命令暂停等待批准。启用时，右下角状态栏显示 `auto`，提示输入框显示 `Auto mode: edits & safe commands auto-approved (shift+tab to cycle)`。
    *   `accept-edits`：自动批准工作区文件编辑与创建，同时命令继续遵循 `toolPermission`。
    *   `plan`：先分析代码库并列出计划，再进行编辑。
*   **工具权限（`toolPermission`）**：控制 `auto` 模式之外（以及 `strict` 和 `always-proceed` 覆盖时）工具的基线授权策略：
    *   `request-review`（默认的 `toolPermission` 值）：在运行写入、shell 或网页工具前提示批准。
    *   `proceed-in-sandbox`：自动运行沙箱内的终端命令，当命令需要在沙箱外运行时提示。
    *   `strict`：在所有非读取类工具调用前提示（覆盖 `auto` 模式）。
    *   `always-proceed`：无需提示即可运行所有工具（覆盖 `auto` 模式；也可通过 `--dangerously-skip-permissions` 激活）。
*   **沙箱模式（`enableTerminalSandbox` / `--sandbox`）**：将智能体的 shell 命令限制在操作系统级容器边界内（在 `auto` 模式下自动启用；其他模式下默认为 `false`）。
*   **非工作区访问（`allowNonWorkspaceAccess`）**：控制智能体是否可以读写活动工作区目录之外的文件（默认为 `false`；在 `v1.5.14+` 的 `auto` 模式下，读取工作区外文件、在其他受版本控制仓库中的安全编辑，以及在安全、非隐藏、非系统路径上非替换式的添加已被允许，而其他工作区之外的写入仍需要此设置或一条 `write_file` 允许规则）。

注意

`auto` 模式在 **macOS 和 Linux** 上自 `v1.3.5+` 起可用，在 **Windows** 上自 `v1.4.4+` 起可用，商业和企业账号除外。从 `v1.4.4` 开始，如果你的机器上没有可用的终端沙箱，则不会提供 `auto` 和 `proceed-in-sandbox`，且沙箱模式不起作用。要了解更多，请参阅**[终端沙箱](https://antigravity.google/docs/sandbox)**。

### 示例配置

在 `~/.gemini/antigravity-cli/settings.json` 中配置你偏好的智能体执行设置（例如，自动批准工作区编辑，但在 shell 命令前提示）：

```json
{
    "agentMode": "accept-edits"
}
```

要了解更多，请参阅**[选择执行模式](https://antigravity.google/docs/cli/modes)**、**[设置](https://antigravity.google/docs/settings)**、**[智能体权限](https://antigravity.google/docs/permissions)**和**[终端沙箱](https://antigravity.google/docs/sandbox)**。
