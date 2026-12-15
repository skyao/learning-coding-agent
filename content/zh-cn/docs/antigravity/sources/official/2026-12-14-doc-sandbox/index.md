---
title: "终端沙箱"
linkTitle: "终端沙箱"
date: 2026-12-14
originalTitle: "Terminal sandbox"
sourceUrl: "https://antigravity.google/docs/sandbox/"
altUrls: ["https://antigravity.google/docs/sandbox.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [安全, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：终端沙箱在操作系统级容器边界内隔离智能体执行的 shell 命令，允许写入项目文件夹、临时目录和常见构建缓存并读取系统目录，默认屏蔽 ~/.ssh、.env、~/.git-credentials 和用户配置目录等敏感位置，网络仅限已批准域名。实现上 Linux 使用 Namespaces、macOS 使用 sandbox-exec（Seatbelt/SBPL）、Windows 使用 Process security environments 中的 AppContainer，且 Windows 要求 Windows 11 24H2 及 2026 年 8 月更新或更高版本，不需要虚拟机或 Docker。App 中沙箱由权限预设控制：Request Review 默认在有沙箱时开启，Auto 开启，Turbo 关闭；v2.39.0 起预设合并，Auto 自 v2.23.0+（macOS/Linux）与 v2.26.0+（Windows）可用且企业账号不可用。沙箱边界取自权限配置：read_file 路径只读挂载、write_file 路径读写挂载、read_url 域名加入出站白名单，命令规则允许的命令可在沙箱内外运行。CLI 中 auto 模式自动启用沙箱，其他模式通过 enableTerminalSandbox（默认 false）或 --sandbox 开启，proceed-in-sandbox 让沙箱内命令免提示；v1.4.4 起若沙箱不可用，--sandbox 与 enableTerminalSandbox 无效、auto 不提供。

**保留理由**：给出三平台沙箱底层技术、默认屏蔽路径和 Windows 版本门槛，并详细说明沙箱与权限规则（文件挂载、网络白名单、unsandboxed 逃生通道）的映射关系及 CLI 不可用时的回退行为。

---

终端沙箱

适用平台：Antigravity App、Antigravity CLI、IDE 扩展（VS Code、Eclipse）、Antigravity IDE

终端沙箱在操作系统级容器边界内隔离智能体的 shell 命令，以保护你的工作站和敏感文件。

## Antigravity App

### 更新后的权限设置

#### 概述

Antigravity 包含一个**终端沙箱（terminal sandbox）**，默认启用，用于隔离智能体执行的 shell 命令。沙箱中的命令可以写入你的项目文件夹、临时目录和常见构建缓存，并读取系统目录（例如 macOS 和 Linux 上的 `/usr` 和 `/etc`），以便你的工具继续正常工作。敏感文件和目录（例如 `~/.ssh`、`.env`、`~/.git-credentials`，以及用户配置文件夹，即 `~/.config` 或 `XDG_CONFIG_HOME`、macOS 上的 `~/Library/Application Support`、Windows 上的 `AppData\Roaming`，在 Git、Go、npm 和 Python 等内置开发工具链之外的部分）默认被阻止，网络访问仅限于你已批准的域名。在 macOS 和 Linux 上，沙箱内任何未显式挂载的内容都不可见。在 Windows 上，用户配置文件之外的文件夹在沙箱内可读但不可写，用户配置文件及其他用户配置中的其他文件保持隐藏。

该沙箱构建于原生操作系统原语之上，因此没有虚拟机或 Docker 镜像需要管理，也没有启动延迟：

| 操作系统 | 技术 | 详情 |
| --- | --- | --- |
| **Linux** | Namespaces | 内核命名空间隔离文件系统、隐藏宿主机进程并切断网络。 |
| **macOS** | `sandbox-exec` | Seatbelt 配置文件（SBPL）限制文件系统访问和套接字连接。 |
| **Windows** | Process security environments | 命令在进程安全环境中的 AppContainer 内运行，限制文件系统和网络访问。需要 Windows 11 24H2 或更高版本，并安装 2026 年 8 月更新或更高版本。 |

#### 配置

你的**权限预设**控制是否使用沙箱：

| 预设 | 沙箱 | 命令 |
| --- | --- | --- |
| **Request Review** _（默认）_ | 可用时开启 | 沙箱内允许；沙箱外询问 _（无沙箱时始终询问）_ |
| **Auto** | 开启 | 沙箱内允许；安全、可逆的命令在沙箱外允许 |
| **Turbo** | 关闭 | 无需提示即可允许，不受限制 |

你可以在三个地方更改预设：

*   **对所有项目**：打开 **Settings** > **General** > **Global Permissions** > **Permission Preset**（如果你可以使用远程智能体，则为 **Permissions** > **This Computer**）。
*   **对单个项目**：在 **Settings** > **Projects** 下覆盖全局预设。项目创建时默认为 **Inherit Global**，即遵循你的全局预设。
*   **从消息框**（`v2.23.0+`）：从权限选择器中选择预设。选择预设会应用于**当前对话**（或从主屏幕启动的下一个对话），而不会更改你的全局或项目默认值。要将对话恢复为配置的默认值，请选择标记为 **From settings** 的预设。

请参阅 **[智能体权限（Agent permissions）](https://antigravity.google/docs/permissions)** 了解完整的预设行为，包括文件访问、MCP 工具和网页读取。

注意

从 `v2.39.0` 开始，单独的 **Default** 和 **Request Review** 预设合并为 **Request Review**，并默认选中它（在 `v2.38.0` 及更早版本中，沙箱选项标记为 **Default**）。**Auto**（在 2.29.0 及更早版本中显示为 **Auto (Preview)**）在 macOS 和 Linux 的 `v2.23.0+` 以及 Windows 的 `v2.26.0+` 上，在沙箱可用时提供。它目前不适用于商业或企业账号，包括 [Gemini Enterprise 中的 Antigravity](https://antigravity.google/docs/enterprise)。

#### 非沙箱命令

有些命令无法在沙箱内工作，例如需要网络访问或与系统服务通信的命令。智能体可以请求在沙箱外运行此类命令，届时它们会在你的宿主机上以完整权限运行：

*   **Request Review**：在沙箱外运行的请求始终会暂停并等待你批准，除非该命令已被 `command` 允许或拒绝规则覆盖。（在没有终端沙箱的宿主机上，每条命令都需要批准。）
*   **Auto**（macOS 和 Linux 上 `v2.23.0+`，Windows 上 `v2.26.0+`）：Antigravity 会自动检查需要沙箱外运行的命令，使安全、可逆的命令无需提示即可运行，而风险高或不可逆的命令仍会暂停并等待你批准（除非被 `command` 允许或拒绝规则覆盖）。

若要允许某条特定命令无需提示即可运行（无论在沙箱内还是沙箱外），请添加 `command` 允许规则：

```text
command(git push)
command(regex:docker compose .*)
```

#### 权限集成

沙箱的访问边界来源于你的 **[权限（Permissions）](https://antigravity.google/docs/permissions)** 配置：

*   **文件系统**：你的项目文件夹以读写方式挂载。在 `read_file` 下允许的路径以只读方式挂载，在 `write_file` 下允许的路径以读写方式挂载，这些路径叠加在默认系统挂载之上（启用沙箱时，对 `read_file` 和 `write_file` 规则使用绝对路径或 `*`）。其他所有内容都不可访问，但在 Windows 上，用户配置文件之外的文件夹仍可读取。
*   **网络**：沙箱中的命令默认在无网络访问的情况下运行。在 `read_url` 下允许的域名会被添加到沙箱的出站允许列表。

### 先前的权限设置

注意

商业和企业账号使用本节描述的行为。

#### 概述

Antigravity 包含一个**终端沙箱（terminal sandbox）**，用于隔离智能体执行的 shell 命令。沙箱中的命令可以写入你的项目文件夹、临时目录和常见构建缓存，并读取系统目录，以便你的工具继续正常工作。敏感文件和目录（例如 `~/.ssh`、`.env`、`~/.git-credentials`，以及用户配置文件夹，即 `~/.config` 或 `XDG_CONFIG_HOME`、macOS 上的 `~/Library/Application Support`、Windows 上的 `AppData\Roaming`，在 Git、Go、npm 和 Python 等内置开发工具链之外的部分）默认被阻止，网络访问仅限于你已批准的域名。在 macOS 和 Linux 上，沙箱内任何未显式挂载的内容都不可见。在 Windows 上，沙箱需要 Windows 11 24H2 或更高版本并安装 2026 年 8 月更新或更高版本，且用户配置文件之外的文件夹在沙箱内可读但不可写。

#### 配置

你可以全局或按项目配置沙箱。

##### 全局设置

在 **Settings** > **General** 下的 **Agent Settings** 中，配置以下选项：

*   **Enable Sandbox Mode (Preview)**：在沙箱内运行智能体的终端命令。
*   **Terminal Command Auto Execution**：设置为 **Proceed in Sandbox** 可让沙箱中的命令无需批准即可运行；需要沙箱外运行的命令仍会先询问。其他选项是 **Require Review** 和 **Always Proceed**。

##### 项目设置

在 **Settings** > **Projects** 下选择项目，可为该项目覆盖这些设置。每项设置都会增加一个 **Inherit Global** 选项，而 **Enable Sandbox Mode** 变为下拉菜单：**Inherit Global**、**Enabled** 或 **Disabled**。

#### 安全预设

同一设置区域中的 **Security Preset** 下拉菜单捆绑了终端和文件访问策略：

| 预设 | Terminal Command Auto Execution | 文件夹外文件访问 |
| --- | --- | --- |
| **Default** | Require Review | Always Ask |
| **Full machine** | Require Review | Allow |
| **Turbo mode** | Always Proceed | Allow |

这些预设都不会开启沙箱。启用 **Enable Sandbox Mode** 会将预设切换为 **Custom**，由你自己设置每个选项——一种常见的组合是沙箱搭配 **Proceed in Sandbox**。

#### 非沙箱命令

当命令需要在沙箱外运行时——因为它匹配 `unsandboxed(...)` 规则、智能体请求如此，或沙箱被禁用——该命令会在你的宿主机上以完整权限运行。取决于你的执行策略，智能体会先暂停并等待你批准。

#### 权限集成

沙箱的访问边界来源于你的 **[权限（Permissions）](https://antigravity.google/docs/permissions)** 配置：

*   **文件系统**：你的项目文件夹以读写方式挂载。在 `read_file` 下允许的路径以只读方式挂载，在 `write_file` 下允许的路径以读写方式挂载，这些路径叠加在默认系统挂载之上（启用沙箱时，对 `read_file` 和 `write_file` 规则使用绝对路径或 `*`）。其他所有内容都不可访问，但在 Windows 上，用户配置文件之外的文件夹仍可读取。
*   **网络**：启用网络访问时，在 `read_url` 下允许的域名会被添加到沙箱的出站允许列表。
*   **逃生通道（Escape hatches，`unsandboxed`）**：若要让特定命令在沙箱外运行而不完全禁用沙箱，请添加 `unsandboxed` 允许规则：
    
    ```text
    unsandboxed(git push)
    unsandboxed(regex:docker compose .*)
    ```

## Antigravity CLI

### 工作原理

启用终端沙箱后，Antigravity CLI 在操作系统级隔离边界内执行命令。命令可以写入你的工作区、临时目录和常见构建缓存，并读取系统目录（例如 macOS 和 Linux 上的 `/usr` 和 `/etc`），以便你的工具继续正常工作。敏感文件和目录（例如 `~/.ssh`、`.env`、`~/.git-credentials`，以及用户配置文件夹，即 `~/.config` 或 `XDG_CONFIG_HOME`、macOS 上的 `~/Library/Application Support`、Windows 上的 `AppData\Roaming`，在 Git、Go、npm 和 Python 等内置开发工具链之外的部分）默认被阻止，网络访问仅限于你已批准的域名。在 macOS 和 Linux 上，沙箱内任何未显式挂载的内容都不可见。在 Windows 上，用户配置文件之外的文件夹在沙箱内可读但不可写，用户配置文件及其他用户配置中的其他文件保持隐藏。

该沙箱构建于原生操作系统原语之上，因此没有虚拟机或 Docker 镜像需要管理，也没有启动延迟：

| 操作系统 | 技术 | 详情 |
| --- | --- | --- |
| **Linux** | Namespaces | 内核命名空间隔离文件系统、隐藏宿主机进程并切断网络。 |
| **macOS** | `sandbox-exec` | Seatbelt 配置文件（SBPL）限制文件系统访问和套接字连接。 |
| **Windows** | Process security environments | 命令在进程安全环境中的 AppContainer 内运行，限制文件系统和网络访问。需要 Windows 11 24H2 或更高版本，并安装 2026 年 8 月更新或更高版本。 |

### CLI 配置

`auto` 模式会自动启用终端沙箱。在其他模式下（包括 `default` 模式），请在 `~/.gemini/antigravity-cli/settings.json` 中启用沙箱，或使用 `/config` 交互式启用：

```json
{
    "enableTerminalSandbox": true,
    "toolPermission": "proceed-in-sandbox"
}
```

该配置支持以下设置：

*   **`agentMode`**（字符串，默认值：在 `v1.5.7+` 中可用的位置为 `"auto"`，否则为 `""`，表示 `default` 模式）：设置 `"agentMode": "auto"` 会自动启用终端沙箱，使命令默认在沙箱内运行，并自动评估需要在沙箱外运行的命令，让安全、可逆的命令无需提示即可运行，而风险高或不可逆的命令暂停并等待批准。请参阅[选择执行模式](https://antigravity.google/docs/cli/modes)。
*   **`enableTerminalSandbox`**（布尔值，默认值：`false`）：在沙箱内运行智能体命令。`auto` 模式会自动将其打开。
*   **`toolPermission`**（字符串，默认值：`"request-review"`）：在 `auto` 模式之外，将其设置为 `"proceed-in-sandbox"` 可让沙箱中的命令自动运行，而需要沙箱外运行的命令仍会提示审查。其他模式请参阅[设置](https://antigravity.google/docs/settings)。

注意

`auto` 模式在沙箱可用时，为个人账号在 **macOS 和 Linux** 的 `v1.3.5+` 以及 **Windows** 的 `v1.4.4+` 上提供。

#### CLI 标志

你还可以在启动 CLI 时控制沙箱：

```bash
# Force the sandbox on for this session
agy --sandbox

# Launch in auto mode (enables the sandbox and automatically evaluates commands that need to run outside it)
agy --mode=auto
```

CLI 支持以下沙箱和执行标志：

*   **`--sandbox`**：为本次会话开启沙箱，覆盖 `settings.json`。
*   **`--mode=auto`**：默认在沙箱内运行命令，并自动检查需要沙箱外运行的命令，让安全、可逆的命令无需提示即可继续。

#### 如果沙箱不可用

从 `v1.4.4` 开始，如果你的机器上沙箱不可用（例如 Windows 10、较早的 Windows 11 版本，或阻止非特权用户命名空间的 Linux 宿主机和某些容器），则适用以下情况：

*   `enableTerminalSandbox` 和 `--sandbox` 不起作用。
*   `proceed-in-sandbox` 的行为类似 `request-review`。
*   不提供 `auto` 模式。
*   `/config` 会隐藏 **Sandbox Mode**、`proceed-in-sandbox` 和 `auto`。

你保存的设置不会改变，因此一旦沙箱可用，它们就会生效。

### CLI 权限集成

沙箱的访问边界来源于你的 **[权限（Permissions）](https://antigravity.google/docs/permissions)** 配置：

*   **文件系统**：工作区文件夹和在 `write_file` 下允许的路径以读写方式挂载。在 `read_file` 下允许的路径以只读方式挂载，叠加在默认系统挂载之上。被拒绝的路径会被阻止，其他所有内容都不可访问，但在 Windows 上，用户配置文件之外的文件夹仍可读取。启用沙箱时，对 `read_file` 和 `write_file` 规则使用绝对路径（或 `*`）。
*   **网络**：沙箱中的命令默认在无网络访问的情况下运行。在 `read_url` 下允许的域名会被添加到沙箱的出站允许列表。
*   **沙箱外的命令**：`command` 允许规则可让匹配的命令无需提示即可运行，无论在沙箱内还是沙箱外。这对于无法在隔离边界内工作的工具（例如 Docker 或与系统服务通信的命令）很有用。商业和企业账号为此改用 `unsandboxed` 允许规则。

智能体也可以自行请求在沙箱外运行命令——例如，重试因沙箱限制而失败的命令。在 Windows 上，这包括某些软件包安装以及连接到沙箱外运行的服务器的命令。Antigravity CLI 如何处理这些请求取决于你的模式：

*   **`auto` 模式**（macOS 和 Linux 上 `v1.3.5+`，Windows 上 `v1.4.4+`）：Antigravity CLI 会自动评估需要在沙箱外运行的命令，使安全、可逆的命令无需提示即可运行，而不可逆的命令仍会提示确认。
*   **`auto` 之外的模式**：除非命令匹配 `command` 允许规则（商业和企业账号为 `unsandboxed` 允许规则），否则这些请求始终需要你的批准。

#### 示例

以下示例在 `settings.json` 中配置沙箱允许和拒绝规则：

```json
{
    "permissions": {
        "allow": [
            "command(npm test)",
            "command(git diff)",
            "command(git push)",
            "read_file(/var/log/app)",
            "write_file(/tmp/build-output)"
        ],
        "deny": [
            "command(rm -rf)",
            "command(sudo)",
            "write_file(/home/user/.ssh)"
        ]
    }
}
```

使用此配置：

*   `npm test` 和 `git diff` 在沙箱内运行。
*   通过 `command(git push)`，`git push` 即使需要在沙箱外运行也会无需提示地运行。
*   `/var/log/app` 在沙箱内以只读方式挂载，`/tmp/build-output` 以读写方式挂载。
*   `rm -rf` 和 `sudo` 命令在 POSIX shell 上被阻止（在 Windows PowerShell 或命令提示符中，命令需要精确匹配，请使用 `regex:` 模式，例如 `command(regex:rm -rf( .*)?)`）。

### 交互式提示

当命令需要审查时，你可以批准一次，或将批准转变为常驻规则：

```text
Do you want to proceed?
1. Yes
2. Yes, and always allow in this conversation for commands that start with 'npm test'
3. Yes, and always allow for commands that start with 'npm test' (Persist to settings.json)
4. No
```

对于商业和企业账号，当智能体请求绕过沙箱时，提示会明确说明，以便你判断风险：

```text
🔓 Allow sandbox bypass for command execution?
⚠️ Confirm the command is safe to run outside of the sandbox with full network and disk access.
```

在此处批准“始终允许”会记录一条 `unsandboxed(...)` 规则，而不是普通的 `command(...)` 规则。

对于其他账号，这些请求使用标准命令提示，且“始终允许”会记录一条 `command(...)` 规则。

## 相关资源

探索相关文档和指南：

*   **[验证与护栏（Verification and guardrails）](https://antigravity.google/docs/learn/verification-and-guardrails)**：将操作系统级沙箱与权限、测试和差异审查结合使用。
*   **[智能体权限（Agent permissions）](https://antigravity.google/docs/permissions)**：配置允许、拒绝和询问规则。
*   **[智能体设置（Agent settings）](https://antigravity.google/docs/agent-settings)**：命令执行策略和文件访问控制。
*   **[设置（Settings）](https://antigravity.google/docs/settings)**：全局应用和 CLI 首选项。
*   **[项目（Projects）](https://antigravity.google/docs/projects)**：多文件夹配置和按项目设置。
