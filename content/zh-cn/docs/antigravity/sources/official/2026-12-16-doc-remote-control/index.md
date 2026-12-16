---
title: "远程控制（Remote Control）"
linkTitle: "远程控制"
date: 2026-12-16
originalTitle: "Remote Control"
sourceUrl: "https://antigravity.google/docs/remote-control/"
altUrls: ["https://antigravity.google/docs/remote-control.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity Remote Control：用户可通过任意网页浏览器安全连接并操作本机上的 Antigravity 桌面会话和 CLI 实例。该功能面向个人 Google 账号、Gemini Team plans 以及由管理员启用的 Google Workspace 按量计费账号，不适用于 Google Cloud 上的 Gemini Enterprise 账号。桌面端在 Settings > Application 开启 Enable Remote Control 后从 antigravity.google.com 控制；CLI 提供交互式模式（`/remote-control` 或 `agy --remote-control`，随终端会话结束而断开）和常驻无头守护进程（`agy remote-control start/status/stop`，用 `--name` 或 `cliRemoteControlHostname` 命名）。文中包含两类模式的对比表和 Linux、macOS、Windows 上的守护进程行为与日志排查方法。

**保留理由**：详细对比交互式与无头守护进程两种远程模式的生命周期和适用场景，并给出各平台服务注册、命名配置和排错日志位置。

---

远程控制（Remote Control）

适用于：Antigravity App、Antigravity CLI、Web

Antigravity 远程控制（Remote Control）允许你从任意网页浏览器安全地连接并操作运行在各台机器上的 Antigravity 桌面会话和 CLI 实例。

随着 AI 智能体承担更大范围的任务——例如全子系统重构、大规模测试套件运行和复杂的依赖迁移——操作可能会持续很长时间。远程控制让你摆脱物理桌面的束缚，同时保留完整的本地开发环境。

可用性与组织控制

远程控制适用于个人 Google 账号、**[Gemini Team 套餐](https://antigravity.google/docs/workspace#gemini-team-plans)**，以及由管理员在 [Gemini Admin Console](https://antigravity.google/docs/workspace#configure-antigravity-settings)（**Developer tools > Antigravity > Remote Control**）中启用的 **[Google Workspace 按量付费](https://antigravity.google/docs/workspace#set-up-pay-as-you-go)** 账号。当组织策略禁用该功能时，反向隧道（reverse tunnel）会被阻断，应用中和 `antigravity.google.com` 上的远程交接选项会显示为禁用。它在 Google Cloud 上的 **Gemini Enterprise** 账号中不可用。

## Antigravity App

### 在 Antigravity App 中启用远程控制

你可以直接在 Antigravity App 设置中启用远程控制：

1.  按 Cmd + ,（Linux 和 Windows 上为 Ctrl + ,）打开 **Settings** 面板，或点击左侧边栏底部的 **Settings**。
2.  导航到 **Application** 部分。
3.  将 **Enable Remote Control** 切换为 **On**。
4.  _（可选）_ 输入 **Device Name**（例如 `workstation-primary` 或 `server-machine`），以便在实例列表中轻松识别这台机器。

#### 从网页浏览器连接

要访问你的远程 Antigravity 实例：

1.  在任意设备上打开网页浏览器，导航到 [Antigravity Remote Control Dashboard](https://antigravity.google.com)。（提示：在移动设备上，你可以选择将 Web 应用安装到主屏幕，以便在智能体完成任务或请求输入时接收推送通知。）
2.  使用与桌面应用中相同的 Google 账号登录。
3.  在实例切换器中，选择你要控制的机器。
4.  现在你可以完全访问并查看活跃对话、启动新的智能体任务、审查实施计划以及检查产物（artifacts）。

### 桌面端问题排查

#### Antigravity App 桌面端

如果在连接桌面实例时遇到问题，请查看以下排查步骤：

*   **机器未出现在网页界面中**：
    *   确保主机上的 Antigravity App 设置中已打开 **Enable Remote Control**。
    *   确认主机已连接互联网，且未处于休眠或挂起状态。
    *   检查你在桌面应用和网页浏览器中登录的是同一个 Google 账号。
*   **重新连接与断开连接**：
    *   如果本地网络连接暂时中断，网页界面会自动尝试重新连接。只要主机保持互联网连接，所有正在运行的后台智能体任务和 shell 命令都会在主机上继续执行而不中断。

## Antigravity CLI

### 概述

远程控制让你使用 Antigravity 桌面界面远程与 CLI 实例交互。Antigravity CLI 支持两种使用远程控制的方式：

1.  **交互模式（Interactive mode）**：在活跃的 CLI 实例中使用 `/remote-control` 启动远程控制连接，或使用 `--remote-control` 标志启动 CLI 在新实例中启动它。该隧道仅在该 CLI 实例的生命周期内保持打开。
2.  **无头后台守护进程（Headless background daemon）**：使用 `agy remote-control start` 启动与始终在线的无头 CLI 实例的连接。只要运行该实例的机器开着，你就可以远程与它交互。

* * *

### 交互模式

#### 在活跃会话中启用远程控制（`/remote-control`）

你可以在交互式 `agy` 终端会话期间的任意时刻开启远程控制，无需重启 CLI。

在提示框中，运行 `/remote-control`（或 `/remote-control on`）：

```text
/remote-control
```

CLI 会为当前会话建立反向隧道，并打印该会话的主机名以及用于在另一台设备上打开当前活跃对话的链接：

```text
Remote control on for this session.
Hostname: devbox-swift-falcon
Open https://antigravity.google.com/r/<instance-id>?p=c%2F<conversation-id> on another device to continue this conversation.
```

在任意网页浏览器（笔记本电脑、平板电脑或手机）中打开打印出的 URL，并登录同一个 Google 账号，即可使用 Antigravity 桌面界面与该会话交互。

要在保持本地终端会话继续运行的情况下断开远程隧道，请运行：

```text
/remote-control off
```

```text
Remote control off. This machine is no longer reachable from other devices.
Hostname: devbox-swift-falcon
```

#### 直接以远程控制启动（`--remote-control`）

要在启动交互式 CLI 会话时立即开始远程连接，请使用 `--remote-control` 标志：

```bash
agy --remote-control
```

#### 交互式远程控制的工作原理

##### 会话生命周期

交互式远程控制严格绑定到正在运行的 `agy` 终端进程：

*   **退出时自动清理**：当你退出交互式 CLI（`/exit`、Ctrl + C 或 Ctrl + D）或关闭终端窗口时，远程控制隧道会自动终止，该实例也会从仪表板中消失。
*   **并发终端会话**：由于每个交互式 CLI 进程都会生成自己的会话实例 ID 和会话主机名，你可以同时在多个终端标签页或项目目录中运行 `agy --remote-control`。

##### 实时双向同步

当你使用浏览器中的 Antigravity 桌面界面连接到交互式 CLI 会话时，两端会实时保持同步：

*   **共享实时流**：从远程设备提交的提示会实时流入本地终端 TUI，而终端中生成的思考、工具执行和差异（diff）也会实时显示在远程界面中。
*   **跨设备工具审批与提问**：当智能体暂停以请求工具确认（y/n）或提出交互式澄清问题时，你可以从本地终端或远程界面中任选一方进行回复。
*   **由 CLI 控制的设置**：你无法从远程网页界面切换设置面板中的设置；要更改设置，请使用 CLI。

* * *

### 远程控制无头守护进程

使用 `remote-control` 子命令注册一个始终在线的无头 CLI 实例，它会在后台自动启动，并在你的机器开机时保持连接：

```bash
agy remote-control start
```

该守护进程会注册为操作系统服务（Linux 上的 systemd 用户服务、macOS 上的 LaunchAgent，或 Windows 上的计划任务），并立即启动，无需打开终端窗口。

运行 `agy remote-control status` 查看这台机器的实例名称，然后从 [Antigravity Remote Control Dashboard](https://antigravity.google.com) 中选择它，使用 Antigravity 桌面界面与之交互。

#### 管理守护进程

使用以下命令管理无头守护进程：

```text
agy remote-control start     Register and start the daemon
agy remote-control status    Show the daemon's status and instance name
agy remote-control stop      Stop the daemon and unregister it
```

#### Windows 注意事项

在 Windows 上运行守护进程时，请记住以下行为：

*   将守护进程注册为**开机启动**需要管理员权限提示。PowerShell 和命令提示符均可。
*   在普通提示符下，`start` 仍然可用，但如果你的机器被注销或重启，守护进程只会在你重新登录后恢复；它无法在开机时启动。
*   `status` 和 `stop` 可在普通提示符下使用。

#### 登录

守护进程使用你登录 CLI 时所用的凭据进行身份验证。此登录与同一台机器上的 Antigravity 编辑器相互独立。

#### 为机器命名（无头守护进程）

对于无头守护进程实例，实例名称就是该机器在远程控制中的显示方式：

*   使用 `--name` 标志设置：
    
    ```bash
    agy remote-control start --name "my-workstation"
    ```
    
    用新值重新运行 `start --name` 会重命名该机器。
    
*   如果你从未设置名称，守护进程会在首次启动时生成一个友好的名称（例如 `my-machine-distant-plume`）。`agy remote-control status` 会显示当前名称。
    
*   如果改为通过编辑设置文件来重命名，请在 Linux 或 macOS 上打开 `~/.gemini/config/config.json`，或在 Windows 上打开 `%USERPROFILE%\.gemini\config\config.json`，修改 `cliRemoteControlHostname` 的值，保存后再次运行 `agy remote-control start` 以重启守护进程。服务重启后，新名称会出现在 Antigravity Remote Control 仪表板中；在服务运行期间编辑不会生效。
    

提示

**重要：** 文件中有两个看起来相似的名字。`cliRemoteControlHostname` 是本服务——也就是你要的那个。`remoteControlHostname` 是同一台机器上的 Antigravity 编辑器；在 Antigravity App 中，你可以直接在 **Settings** > **App** 中编辑它。

#### 守护进程的运行方式

| 行为 | Linux | macOS | Windows |
| --- | --- | --- | --- |
| 启动时机 | 开机时，无需任何人登录 | 你登录时 | 开机时（管理员安装）；否则在登录时 |
| 你注销后是否继续运行 | 是 | 否，下次登录时恢复。 | 是，使用开机安装时 |
| 崩溃后是否自行恢复 | 是 | 是 | 是，最多尝试重启三次，之后在下次开机时或再次运行 `agy remote-control start` 时恢复 |

* * *

### 交互模式与无头后台守护进程对比

使用下表在交互式远程控制与持久后台守护进程之间做出选择：

| 功能 | 交互模式（`/remote-control` / `agy --remote-control`） | 无头后台守护进程（`agy remote-control start`） |
| --- | --- | --- |
| **范围** | 单个交互式终端会话 | 整台机器（后台操作系统服务） |
| **生命周期** | 仅在终端会话打开且开启该功能时有效 | 在注销和系统重启后仍然持续 |
| **实例命名** | 每个会话使用新名称（例如 `host-swift-falcon`） | 单个持久机器名称（`--name` 或 `cliRemoteControlHostname`） |
| **并发** | 每台机器支持多个并发终端会话 | 每台机器一个守护进程服务 |
| **直接交接链接** | 直接打印指向活跃对话线程的链接 | 通过 `antigravity.google.com` 上的实例切换器访问 |
| **最适合** | 离开活跃的终端任务，在移动端或网页端继续 | 随时对工作站或服务器进行始终在线的远程访问 |

* * *

### CLI 问题排查

#### 交互模式问题

请查看以下常见交互模式问题的解决方案：

*   **`Remote control is not enabled for your account.`**：账号或组织策略尚未启用远程控制功能。对于使用 **[Gemini Team 套餐](https://antigravity.google/docs/workspace#gemini-team-plans)** 的 Workspace 组织，请管理员在 [Gemini Admin Console](https://antigravity.google/docs/workspace#configure-antigravity-settings) 的 **Developer tools > Antigravity** 下启用 **Remote Control**。否则，请确认你的账号套餐支持远程控制。
*   **实例从网页仪表板中消失**：`/remote-control` 和 `agy --remote-control` 创建的隧道会在交互式终端会话退出（`/exit` 或 Ctrl + C）或运行 `/remote-control off` 时自动断开。要在没有打开终端的情况下保持机器可访问，请运行 `agy remote-control start` 安装无头守护进程。
*   **同一台机器列出多个 CLI 实例**：每个交互式 CLI 会话都使用不同的会话主机名，因此你可以同时控制多个终端窗口。

#### 无头守护进程问题

请查看以下常见无头守护进程问题的解决方案：

*   **机器未出现在 Antigravity Remote Control 仪表板中**：运行 `agy remote-control status`。如果报告登录问题，请运行 `agy`，登录后再次运行 `agy remote-control start`。
*   **检查日志**：检查你所用操作系统的守护进程日志：
    *   **Linux**：`journalctl --user -u antigravity-cli-daemon -n 50`
    *   **macOS**：`~/Library/Logs/antigravity-cli-daemon.log`
    *   **Windows**：`%USERPROFILE%\.gemini\antigravity-cli\log` 下最新的 `cli-*.log`
*   **重命名未生效**：名称在守护进程启动时读取；请再次运行 `agy remote-control start`。
*   **Windows 守护进程只在登录时启动，而不是在开机时**：`start` 是从非管理员提示符运行的。要在开机时启动，请从提升权限的提示符重新运行 `agy remote-control start`。
*   **连接不断断开并重新连接**：一个旧的脚本安装的守护进程可能仍处于注册状态并与此守护进程争抢连接。再次运行 `agy remote-control start`；它会自动移除旧服务。
*   **Antigravity Remote Control 仪表板中有两个相似的条目**：一个是编辑器，一个是此守护进程。它们刻意相互独立；重命名其中任意一个即可区分。

* * *

## 后续步骤

探索相关文档和指南：

*   [通过 SSH 连接](https://antigravity.google/docs/ssh)：通过 OpenSSH 直接在 Antigravity App 窗口中打开远程 Linux 机器。
*   [远程智能体](https://antigravity.google/docs/remote-agents)：在隔离的远程环境中运行智能体会话，无需保持本地机器在线。
*   [设置概览](https://antigravity.google/docs/settings)：探索 Antigravity 各处的配置选项。
*   [权限与安全](https://antigravity.google/docs/permissions)：配置权限预设和工具访问规则。
