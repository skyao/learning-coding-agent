---
title: "Agent 权限"
linkTitle: "Agent 权限"
date: 2026-12-14
originalTitle: "Agent permissions"
sourceUrl: "https://antigravity.google/docs/permissions/"
altUrls: ["https://antigravity.google/docs/permissions.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [安全]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：Antigravity 使用统一细粒度权限引擎，把敏感操作表示为 action(target) 权限资源，并依 Deny > Ask > Allow 的优先级在 Deny、Ask、Allow 三个列表中评估；默认回退中文件读写在工作区内自动允许，网页读取、个别域名操作、命令和 MCP 默认询问。App 提供 Request Review（默认）、Auto、Turbo 三种权限预设，v2.39.0 起合并旧的 Default，并支持 read_file、write_file、read_url、execute_url、download_url、command、mcp 等动作，其中 command 支持前缀、regex: 正则与通配符，遇到命令替换、重定向、可执行子命令工具参数或设置 PATH、HOME 等环境变量时整行必须精确匹配，否则回退 Ask。CLI 在 ~/.gemini/antigravity-cli/settings.json 中配置 allow/ask/deny 规则，覆盖 read_file、write_file、read_url、execute_url、command、unsandboxed、mcp，并结合执行模式与 toolPermission 判断，v1.5.8+ 中 Windows 所有命令默认要求整行精确匹配。插件权限按 hooks.json、MCP 环境变量和 sidecar 声明变更触发重新确认，v2.38.0+ 在开启终端沙箱时对个人账号运行经摘要校验的固定可信 CLI，并仅授予其对应插件凭据。

**保留理由**：完整给出权限动作的 target 格式、匹配规则、默认回退与优先级示例，说明了命令精确匹配触发条件、URL/沙箱联动方式以及插件与可信 CLI 的凭据隔离机制。

---

Agent 权限

适用于：Antigravity App、Antigravity CLI、Web、IDE 扩展（VS Code、Visual Studio、Eclipse、JetBrains、Android Studio、Zed）、Antigravity IDE

Antigravity 使用统一的细粒度权限引擎，跨 Deny（拒绝）、Ask（询问）和 Allow（允许）三个访问列表评估敏感工具操作。如果你通过 Gemini Enterprise 使用 Antigravity，请参阅 [Gemini Enterprise 中的 Antigravity](https://antigravity.google/docs/enterprise#autonomous-tool-permissions-and-human-in-the-loop-controls)。

远程智能体

远程智能体（Remote Agents）使用单独的全局权限设置（**Settings** > **General** > **Permissions** > **Remote**，或在 CLI 中为 `/config` > **Remote Agent**），默认为 **Always proceed (Turbo)**，且尚不支持 **Auto** 权限预设。[了解更多](https://antigravity.google/docs/remote-agents#permissions-and-settings)。

## Antigravity App

### 更新后的权限设置

Antigravity 使用稳健、统一的权限引擎，在支持自主工作流的同时保护你的环境。智能体执行的每一项敏感操作都表示为一个格式为 `action(target)` 的**权限资源**。

权限在三个不同的访问列表中评估：

*   **Deny**：该操作立即被阻止。
*   **Ask**：智能体暂停并请求你的明确批准，然后才继续。
*   **Allow**：该操作无需提示即被允许。

注意

**优先级规则**：冲突规则严格按照优先级顺序评估：**Deny > Ask > Allow**。例如，如果你在 Ask 中配置 `command(*)`，在 Allow 中配置 `command(git)`，Ask 规则优先，会在每条命令前提示。

#### 权限预设

**权限预设**控制智能体操作如何获得批准。你配置的 allow、deny 和 ask 规则叠加在预设之上，并且始终优先：

| 预设 | [终端沙箱](https://antigravity.google/docs/sandbox) | 终端命令 | 文件访问 | MCP 与 Web |
| --- | --- | --- | --- | --- |
| **Request Review** _（默认）_ | 可用时启用 | 沙箱内允许；沙箱外询问 _（无沙箱时每条命令都询问）_ | 工作区 + 临时目录 _（无沙箱时仅工作区）_ | 询问 |
| **Auto** | 启用 | 沙箱内允许；沙箱外自动检查 | 工作区、临时目录、安全的 VCS 仓库以及非替换性新增 | 询问 |
| **Turbo** | 禁用 | 允许（不受限制） | 完整文件系统 | 允许 |

使用沙箱的两个预设的工作方式如下：

*   **Request Review** _（默认）_：当**[终端沙箱](https://antigravity.google/docs/sandbox)**可用时（_“在沙箱中运行命令；敏感操作前询问。”_），终端命令在隔离沙箱内运行，访问范围限于你的工作区和临时目录，且**无网络访问**。当命令需要网络连接或主机资源时，智能体会请求在沙箱外运行——除非有 `command(...)` allow 规则覆盖，否则会提示你批准。在终端沙箱不可用的系统上（_“每条命令都需要批准。”_），沙箱关闭，每条终端命令都需要批准。
*   **Auto**（_“自动决定命令是否运行。”_）：命令默认同样在终端沙箱内运行。当命令需要在沙箱外运行时，Antigravity 会自动评估它，使安全、可逆的命令无需提示即可运行，而高风险或不可逆的命令仍会请求你的批准。对于项目外的文件编辑，**Auto** 还会自动批准在其他受版本控制的仓库中的安全编辑，以及在安全、非隐藏、非系统路径上的非替换性新增（创建新文件、追加或纯插入，不删除或替换现有内容）；覆盖非 VCS 文件，或修改隐藏、系统或配置路径（例如 `.git`、`.vscode`、`hooks.json` 或 `mcp_config.json`）仍会请求批准。

关于每个预设的更多细节，请参阅**[智能体设置](https://antigravity.google/docs/agent-settings)**。

注意

从 `v2.39.0` 开始，单独的 **Default** 和 **Request Review** 预设合并为 **Request Review**，并默认选中（在 `v2.38.0` 及更早版本中，沙箱预设标记为 **Default**，旁边还有一个不带沙箱的 **Request Review** 选项）。**Auto**（在 2.29.0 及更早版本中显示为 **Auto (Preview)**）在 `v2.23.0+`（macOS 和 Linux）和 `v2.26.0+`（Windows）上可用，前提是沙箱可用。它目前不适用于商业或企业账号，包括 [Gemini Enterprise 中的 Antigravity](https://antigravity.google/docs/enterprise)。

#### 更改权限预设

你可以为所有项目设置一个预设，为单个项目覆盖它，或从消息框切换预设。

##### 针对所有项目

要更改所有项目的预设，打开 **Settings** > **General** > **Global Permissions** > **Permission Preset**（如果你可以使用远程智能体，则为 **Permissions** > **This Computer**）：

![The Permission Preset list open under Global Permissions in Settings > General, with Default checked and the options Request Review, Default, Auto, and Turbo](images/img-01-833110.png)

_勾号标记你当前的全局预设。截图显示的是 `v2.39.0` 之前的菜单，当时单独的 **Default** 行尚未合并到 **Request Review** 中。_

##### 针对单个项目

要为单个项目覆盖全局预设，请在 **Settings** > **Projects** 下更改该项目的预设。新项目默认使用 **Inherit Global**，即遵循你的全局预设。

##### 从消息框更改

在 `v2.23.0+` 中，你也可以从消息框中的权限选择器选择预设：

![The permissions picker open above the message box, with Default checked and the options Request Review, Default, Auto, and Turbo](images/img-02-a46dea.png)

_截图显示的是 `v2.39.0` 之前的选择器，当时单独的 **Default** 行尚未合并到 **Request Review** 中。_

从消息框选择预设会应用于**当前对话**（或从主屏幕启动的下一个对话），而不会更改你的全局或项目默认值。选择器会用 **From settings** 标记你配置的默认预设，并在被覆盖时将标题切换为 **This Conversation**。要将对话恢复为你配置的默认值，选择标记为 **From settings** 的预设。

#### 支持的操作与匹配规则

下表列出支持的权限操作、它们的目标格式以及默认行为：

| 操作 | 目标格式 | 默认回退 |
| --- | --- | --- |
| `read_file` | `read_file(/path)`、`read_file(dir)` 或 `read_file(*)` | **Ask**（工作区内允许） |
| `write_file` | `write_file(/path)` 或 `write_file(*)` | **Ask**（工作区内允许） |
| `read_url` | `read_url(domain)` 或 `read_url(*)` | **Ask** |
| `execute_url` | `execute_url(domain)` 或 `execute_url(*)` | **Ask** |
| `download_url` | `download_url(domain)` 或 `download_url(*)` | **Ask** |
| `command` | `command(prefix)`、`command(regex:pattern)` 或 `command(*)` | **Ask**（在 Request Review 和 Auto 下，沙箱可用时在沙箱内允许） |
| `mcp` | `mcp(server/tool)`、`mcp(server/*)` 或 `mcp(*)` | **Ask** |

每个操作按如下方式匹配其目标：

*   **`read_file`**：匹配绝对路径或相对于项目工作区根目录的路径（启用[终端沙箱](https://antigravity.google/docs/sandbox)时，在 `allow` 和 `deny` 规则中请使用绝对路径或 `*`）。授予对其中所有文件和文件夹的递归读取权限。使用 `read_file(*)` 会匹配系统上的所有文件。
*   **`write_file`**：与 `read_file` 相同。会隐式授予对完全相同目标路径的 `read_file` 权限。
*   **`read_url`**：匹配主机名和子域名（例如，`google.com` 覆盖 `mail.google.com`）。忽略 URL 路径段。使用 `read_url(*)` 会匹配任意域名。
*   **`execute_url`**：涵盖[浏览器子智能体](https://antigravity.google/docs/browser)打开或重定向到某个域名上的页面。匹配主机名和常规子域名，忽略 URL 路径段，同时按 `:port` 隔离 `localhost`（例如，`localhost:3000` 与 `localhost:8080` 相互独立），并且对敏感的 Google 子域名（如 `mail.google.com`、`docs.google.com`、`drive.google.com` 和 `console.cloud.google.com`）要求显式规则。`read_url` 授权不覆盖此操作。
*   **`download_url`**：涵盖 Antigravity App 中的内置浏览器智能体从某个域名下载文件（`v2.30.0+` 可在 **Browser Actuation Rules** 下配置，`v2.31.0+` 提供交互式下载提示）。使用与 `execute_url` 相同的域名、`localhost:port` 和敏感 Google 子域名匹配规则（`data:` 和 `blob:` 下载总是询问一次，可执行文件或活动标记文件类型会被阻止）。请参阅[浏览器使用权限与安全护栏](https://antigravity.google/docs/browser#permissions-and-safety-guardrails)。
*   **`command`**：在 POSIX shell 上，默认按完整的词或词元前缀进行字面匹配。若要按正则表达式匹配，请在目标开头加上 `regex:` 前缀（每个以空白分隔的词元都会作为锚定正则表达式 `^(?:pattern)$` 评估，例如 `command(regex:npm run (build.*))`）。涵盖沙箱内和沙箱外的执行。
*   **`mcp`**：匹配确切的 MCP 工具或指定服务器上的所有工具（对本地和远程 MCP 服务器同等适用）。使用 `mcp(*)` 会匹配任何工具。

注意

**全局通配符语法（`*`）**：在所有支持的操作类型中（如 `read_file(*)`、`command(*)` 和 `mcp(*)`），传入全局通配符 `*` 会匹配该整个操作命名空间内的所有目标。

##### 命令何时需要精确匹配

某些 shell 构造可以将任意命令执行隐藏在看似无害的前缀之后，例如命令替换或进程替换（`$(...)`、反引号、`<(...)`）、算术上下文（`$((...))`）、花括号展开（`{a,b}`）、非字面命令名、网络或文件描述符重定向、会执行子命令的开发者工具标志（如 `git -c core.pager=<cmd>` 或 `tar --to-command`），以及在 POSIX shell 上直接或通过 `env` 等包装器设置或导出会劫持执行的环境变量的命令（如 `PATH`、`HOME`、`LD_*`、`DYLD_*`、`BASH_ENV`、`GIT_CONFIG*`、`GIT_SSH_COMMAND`、`GIT_EXTERNAL_DIFF`、`NODE_OPTIONS`、`PYTHONPATH` 或 `LESSOPEN`）。在 Windows shell（`PowerShell`、`pwsh` 和 Command Prompt）中执行的所有命令同样需要精确匹配（`v2.33.0+`），因为它们的引号和语句链接规则与 POSIX shell 不同。当 Antigravity 检测到上述任何一种情况（或无法干净地解析命令）时，它会为整条命令行禁用前缀匹配：只有当某条规则与整行**逐字符**匹配（对于 `regex:` 规则，则与完整原始行匹配，例如 `command(regex:git( .*)?)`）时，命令才会无需提示地运行，否则回退到 **Ask**。

标准的 shell 组合仍正常进行前缀匹配：管道、`&&`/`||`/`;` 链、带引号的字面量、无害的环境变量赋值、普通的 `$VAR` 参数、简单的文件重定向以及透明包装器（`timeout`、`nohup`、`nice`、`env`，其内部命令会单独评估，除非它设置了会劫持执行的变量）。例如，当 Allow 列表中有 `command(git)` 时，`git status && git log` 无需提示即可运行，而 `git log $(whoami)` 或 `GIT_SSH_COMMAND=/tmp/script.sh git fetch` 会提示请求批准。

##### 跨平台理解 read_url 与 execute_url

Antigravity 在三个方面检查 `read_url` 和 `execute_url`：

1.  **网页读取**：当智能体抓取网页 Markdown 用于研究时，会检查你的 `read_url` 授权。
2.  **浏览器子智能体**：当浏览器子智能体打开页面或触发文件下载时，会检查你对该域名的 `execute_url` 和 `download_url` 授权，而不是 `read_url`（并且每次文件上传都需要一次性批准，即使在 **Turbo** 中也是如此）。详情请参阅[浏览器使用](https://antigravity.google/docs/browser#permissions-and-safety-guardrails)和[允许列表与拒绝列表](https://antigravity.google/docs/ide/allowlist-denylist)。
3.  **终端沙箱**：在 `read_url` 下授予的任何域名都会直接编译进沙箱的出站网络允许列表，允许 `curl` 或 `npm` 等命令连接到已授权的宿主。

##### 跨平台命令与路径匹配

Antigravity 确保无论你在 macOS、Linux 还是 Windows 上开发，你的权限规则都能一致地工作。在 macOS 和 Linux 上，路径使用标准正斜杠（`/`）。在 Windows 上，Antigravity 会在规则评估前自动规范化路径：去掉盘符（例如 `C:`），并将所有反斜杠（`\`）转换为正斜杠（`/`）。

#### 隐式权限规则

Antigravity 应用以下隐式权限规则：

*   **写入即隐含读取**：允许对某个路径执行 `write_file`，会自动授予该路径上的 `read_file` 权限。
*   **拒绝读取即隐含拒绝写入**：拒绝对某个路径执行 `read_file`，会立即阻止该路径上的 `write_file`。

#### 交互式权限提示

当智能体遇到需要批准的操作（**Ask** 模式）时，编辑器中会出现一个交互式卡片。在点击 **Allow** 授予文件、URL 或 MCP 权限之前，你可以直接编辑提示卡片中的目标字符串以扩大授予范围（例如，将类似 `/project/file.txt` 的单文件请求扩大为父目录 `/project`）。Antigravity 会验证你编辑后的目标安全地覆盖该操作，并在本轮剩余时间内应用扩展后的授权，从而避免对相关操作反复提示。_（注意：终端命令不支持范围编辑。）_

#### 终端命令与沙箱

当在 **Request Review** 和 **Auto** 预设下[终端沙箱](https://antigravity.google/docs/sandbox)可用时，智能体在隔离沙箱内运行终端命令；沙箱默认只能访问你的工作区和系统临时目录，且无网络访问。命令可以在沙箱内无需手动批准地运行，而你的权限授权可以进一步塑造沙箱可访问的范围：

*   在 `read_file` 下授予的路径会动态填充沙箱的只读文件系统允许列表。
*   在 `write_file` 下授予的路径会动态填充沙箱的读写文件系统允许列表。
*   在 `read_url` 下授予的域名定义出站网络访问策略。

由于某些命令无法在沙箱内运行——例如需要网络访问的命令——智能体仍然可以选择在沙箱外运行命令：

*   **Request Review** _（默认）_：沙箱外的命令会提示请求你的批准，除非已被 `command` 规则允许或拒绝。在没有终端沙箱的宿主机上，每条命令都需要批准。
*   **Auto**：Antigravity 会自动评估需要在沙箱外运行的命令，使安全、可逆的命令无需提示即可继续，而高风险或不可逆的命令仍需批准。

#### 插件权限与受信任 CLI

Antigravity 对插件权限进行作用域限定，以避免不必要的提示，同时隔离插件凭据：

*   **Marketplace 插件升级**：升级已安装的 Marketplace 插件时，仅当更新版本新增或修改 `hooks.json`、声明额外的 MCP 服务器环境变量，或更改已声明的 sidecar 权限（参数、参数类型或默认值、工作区或访问授权）时，才会重新提示进行设置或权限审查。
*   **面向个人 Google 账号的固定受信任 CLI**：在 macOS、Linux 和 Windows（`v2.38.0+`）上，当终端沙箱启用时，已认证的插件——包括 Google Workspace 插件——会以**受信任 CLI** 的形式运行其固定的、经摘要校验的 CLI。每个受信任 CLI 都在自己独立的沙箱中运行，只能访问该插件的凭据，而主终端沙箱被拒绝直接访问这些凭据和提供商域名。如果固定二进制文件缺失或未通过摘要校验，Antigravity 会扣留其凭据和宿主访问权限。细粒度权限规则控制这些受信任 CLI 执行的操作。

#### 默认系统行为与护栏

当某项操作未显式列在你的 Allow、Deny 或 Ask 列表中时，Antigravity 回退到安全的系统默认值：

1.  **命令**：在 **Request Review** 预设下，命令在沙箱可用时无需提示地运行在沙箱内，在沙箱外运行则需要批准（如果沙箱不可用，则每条命令都需要批准）。在 **Auto** 下，沙箱外的安全命令无需提示即可运行，而敏感或不可逆的命令会暂停等待批准。
2.  **工作区文件**：读取和写入当前项目目录内的文件无需提示即被允许。非工作区文件需要批准，**Auto** 除外——它还会批准其他受版本控制仓库中的安全编辑，以及在安全、非隐藏、非系统路径上的非替换性新增。
3.  **网页浏览默认询问**：`read_url` 和 `execute_url` 的操作默认为 **Ask**。在智能体读取或打开网页之前，除非配置了 allow 规则，否则它会暂停并请求你的明确批准。
4.  **MCP 工具默认询问**：未配置的 MCP 工具调用会提示请求批准。

注意

显式规则始终优先于默认值。诸如 `command(rm)` 的 Ask 规则即使在沙箱中该命令本可无需提示地运行，也会提示请求批准。

#### 配置示例

以下示例展示 **Allow list** 的规则，它定义无需提示即可运行的操作：

```text
command(git)                             # Standard git commands
command(regex:npm run (build|lint|test)) # Allow safe npm scripts using regex
command(git push)                        # Allow git push, inside or outside the sandbox
read_file(/var/log/app)                  # Read external log paths
write_file(/tmp/build-output)            # Write to external build directory
read_url(google.com)                     # Fetch Google subdomains
mcp(linter/*)                            # Run linter MCP tools
```

以下示例展示 **Deny list** 的规则，它定义被永久阻止的操作：

```text
command(rm -rf)                    # Block destructive deletions
command(regex:curl .*)             # Block unvetted curl downloads
command(sudo)                      # Block sudo privileges
read_file(/home/user/.aws)         # Block AWS credentials
write_file(/home/user/.ssh)        # Safeguard SSH keys
```

以下示例展示 **Ask list** 的规则，它定义暂停等待手动确认的操作：

```text
command(*)                         # Prompt all commands
execute_url(aws.amazon.com)        # Prompt before opening AWS pages
mcp(sql/execute_mutation)          # Prompt modifying SQL queries
```

### 之前的权限设置

注意

商业和企业账号使用本节所述的权限系统。

Antigravity 使用稳健、统一的权限引擎，在支持自主工作流的同时保护你的环境。智能体执行的每一项敏感操作都表示为一个格式为 `action(target)` 的**权限资源**。

权限在三个不同的访问列表中评估：

*   **Deny**：该操作立即被阻止。
*   **Ask**：智能体暂停并请求你的明确批准，然后才继续。
*   **Allow**：该操作无需提示即被允许。

注意

**优先级规则**：冲突规则严格按照优先级顺序评估：**Deny > Ask > Allow**。例如，如果你在 Ask 中配置 `command(*)`，在 Allow 中配置 `command(git)`，Ask 规则优先，会在每条命令前提示。

#### 支持的操作与匹配规则

下表列出之前的权限设置中支持的权限操作、它们的目标格式以及默认行为：

| 操作 | 目标格式 | 默认回退 |
| --- | --- | --- |
| `read_file` | `read_file(/path)`、`read_file(dir)` 或 `read_file(*)` | **Ask**（工作区内允许） |
| `write_file` | `write_file(/path)` 或 `write_file(*)` | **Ask**（工作区内允许） |
| `read_url` | `read_url(domain)` 或 `read_url(*)` | **Ask** |
| `execute_url` | `execute_url(domain)` 或 `execute_url(*)` | **Ask** |
| `download_url` | `download_url(domain)` 或 `download_url(*)` | **Ask** |
| `command` | `command(prefix)`、`command(regex:pattern)` 或 `command(*)` | **Ask** |
| `unsandboxed` | `unsandboxed(prefix)`、`unsandboxed(regex:pattern)` 或 `unsandboxed(*)` | **Ask** |
| `mcp` | `mcp(server/tool)`、`mcp(server/*)` 或 `mcp(*)` | **Ask** |

每个操作按如下方式匹配其目标：

*   **`read_file`**：匹配绝对路径或相对于项目工作区根目录的路径（启用[终端沙箱](https://antigravity.google/docs/sandbox)时，在 `allow` 和 `deny` 规则中请使用绝对路径或 `*`）。授予对其中所有文件和文件夹的递归读取权限。使用 `read_file(*)` 会匹配系统上的所有文件。
*   **`write_file`**：与 `read_file` 相同。会隐式授予对完全相同目标路径的 `read_file` 权限。
*   **`read_url`**：匹配主机名和子域名（例如，`google.com` 覆盖 `mail.google.com`）。忽略 URL 路径段。使用 `read_url(*)` 会匹配任意域名。
*   **`execute_url`**：涵盖[浏览器子智能体](https://antigravity.google/docs/browser)打开或重定向到某个域名上的页面。匹配主机名和常规子域名，忽略 URL 路径段，同时按 `:port` 隔离 `localhost`（例如，`localhost:3000` 与 `localhost:8080` 相互独立），并且对敏感的 Google 子域名（如 `mail.google.com`、`docs.google.com`、`drive.google.com` 和 `console.cloud.google.com`）要求显式规则。`read_url` 授权不覆盖此操作。
*   **`download_url`**：涵盖 Antigravity App 中的内置浏览器智能体从某个域名下载文件（`v2.30.0+` 可在 **Browser Actuation Rules** 下配置，`v2.31.0+` 提供交互式下载提示）。使用与 `execute_url` 相同的域名、`localhost:port` 和敏感 Google 子域名匹配规则（`data:` 和 `blob:` 下载总是询问一次，可执行文件或活动标记文件类型会被阻止）。请参阅[浏览器使用权限与安全护栏](https://antigravity.google/docs/browser#permissions-and-safety-guardrails)。
*   **`command`**：在 POSIX shell 上，默认按完整的词或词元前缀进行字面匹配。若要按正则表达式匹配，请在目标开头加上 `regex:` 前缀（每个以空白分隔的词元都会作为锚定正则表达式 `^(?:pattern)$` 评估，例如 `command(regex:npm run (build.*))`）。
*   **`unsandboxed`**：在 POSIX shell 上默认逐词字面匹配命令前缀（或使用 `regex:`）。启用终端沙箱时，匹配此授权的命令会在容器隔离之外执行。
*   **`mcp`**：匹配确切的 MCP 工具或指定服务器上的所有工具（对本地和远程 MCP 服务器同等适用）。使用 `mcp(*)` 会匹配任何工具。

注意

**全局通配符语法（`*`）**：在所有支持的操作类型中（如 `read_file(*)`、`command(*)` 和 `mcp(*)`），传入全局通配符 `*` 会匹配该整个操作命名空间内的所有目标。

##### 命令何时需要精确匹配

某些 shell 构造可以将任意命令执行隐藏在看似无害的前缀之后，例如命令替换或进程替换（`$(...)`、反引号、`<(...)`）、算术上下文（`$((...))`）、花括号展开（`{a,b}`）、非字面命令名、网络或文件描述符重定向、会执行子命令的开发者工具标志（如 `git -c core.pager=<cmd>` 或 `tar --to-command`），以及在 POSIX shell 上直接或通过 `env` 等包装器设置或导出会劫持执行的环境变量的命令（如 `PATH`、`HOME`、`LD_*`、`DYLD_*`、`BASH_ENV`、`GIT_CONFIG*`、`GIT_SSH_COMMAND`、`GIT_EXTERNAL_DIFF`、`NODE_OPTIONS`、`PYTHONPATH` 或 `LESSOPEN`）。在 Windows shell（`PowerShell`、`pwsh` 和 Command Prompt）中执行的所有命令同样需要精确匹配（`v2.33.0+`），因为它们的引号和语句链接规则与 POSIX shell 不同。当 Antigravity 检测到上述任何一种情况时，它会为整条命令行禁用前缀匹配：只有当某条规则与整行**逐字符**匹配（对于 `regex:` 规则，则与完整原始行匹配，例如 `command(regex:git( .*)?)`）时，命令才会无需提示地运行，否则回退到 **Ask**。

标准的 shell 组合仍正常进行前缀匹配：管道、`&&`/`||`/`;` 链、带引号的字面量、无害的环境变量赋值、普通的 `$VAR` 参数、简单的文件重定向以及透明包装器（`timeout`、`nohup`、`nice`、`env`，其内部命令会单独评估，除非它设置了会劫持执行的变量）。例如，当 Allow 列表中有 `command(git)` 时，`git status && git log` 无需提示即可运行，而 `git log $(whoami)` 或 `GIT_SSH_COMMAND=/tmp/script.sh git fetch` 会提示请求批准。

##### 跨平台理解 read_url 与 execute_url

Antigravity 在三个方面检查 `read_url` 和 `execute_url`：

1.  **网页读取**：当智能体抓取网页 Markdown 用于研究时，会检查你的 `read_url` 授权。
2.  **浏览器子智能体**：当浏览器子智能体打开页面或触发文件下载时，会检查你对该域名的 `execute_url` 和 `download_url` 授权，而不是 `read_url`（并且每次文件上传都需要一次性批准，即使在 **Turbo** 中也是如此）。详情请参阅[浏览器使用](https://antigravity.google/docs/browser#permissions-and-safety-guardrails)和[允许列表与拒绝列表](https://antigravity.google/docs/ide/allowlist-denylist)。
3.  **终端沙箱**：在沙箱模式下，`read_url` 下授予的任何域名都会直接编译进容器的出站网络允许列表（`AllowedDomains`），允许 `curl` 或 `npm` 等命令连接到已授权的宿主。

##### 跨平台命令与路径匹配

Antigravity 确保无论你在 macOS、Linux 还是 Windows 上开发，你的权限规则都能一致地工作。在 macOS 和 Linux 上，路径使用标准正斜杠（`/`）。在 Windows 上，Antigravity 会在规则评估前自动规范化路径：去掉盘符（例如 `C:`），并将所有反斜杠（`\`）转换为正斜杠（`/`）。

#### 隐式权限规则

Antigravity 应用以下隐式权限规则：

*   **写入即隐含读取**：允许对某个路径执行 `write_file`，会自动授予该路径上的 `read_file` 权限。
*   **拒绝读取即隐含拒绝写入**：拒绝对某个路径执行 `read_file`，会立即阻止该路径上的 `write_file`。

#### 交互式权限提示

当智能体遇到需要批准的操作（**Ask** 模式）时，编辑器中会出现一个交互式卡片。在点击 **Allow** 授予文件、URL 或 MCP 权限之前，你可以直接编辑提示卡片中的目标字符串以扩大授予范围（例如，将类似 `/project/file.txt` 的单文件请求扩大为父目录 `/project`）。Antigravity 会验证你编辑后的目标安全地覆盖该操作，并在本轮剩余时间内应用扩展后的授权，从而避免对相关操作反复提示。_（注意：终端命令不支持范围编辑。）_

#### 终端沙箱（预览）

启用沙箱时，权限授权同样适用于命令：

*   在 `read_file` 下授予的路径会动态填充沙箱的只读文件系统允许列表。
*   在 `write_file` 下授予的路径会动态填充沙箱的读写文件系统允许列表。
*   在 `read_url` 下授予的域名定义出站网络访问策略。

注意

架构、预设配置和安全详情请参阅**[终端沙箱](https://antigravity.google/docs/sandbox)**。

#### 默认系统行为与护栏

当某项操作未显式列在你的 Allow、Deny 或 Ask 列表中时，Antigravity 回退到安全的系统默认值：

1.  **命令默认询问**：未配置的终端命令（`command` 和 `unsandboxed`）需要手动批准，除非你的设置中配置为无需提示即可运行。
2.  **工作区文件**：读取和写入当前项目目录内的文件无需提示即被允许，而非工作区文件需要批准。
3.  **网页浏览默认询问**：`read_url` 和 `execute_url` 的操作默认为 **Ask**。在智能体读取或打开网页之前，除非配置了 allow 规则，否则它会暂停并请求你的明确批准。
4.  **MCP 工具默认询问**：未配置的 MCP 工具调用会提示请求批准。

注意

显式规则始终优先于默认值。

#### 配置示例

以下示例展示 **Allow list** 的规则，它定义无需提示即可运行的操作：

```text
command(git)                             # Standard git commands
command(regex:npm run (build|lint|test)) # Allow safe npm scripts using regex
unsandboxed(git push)                    # Allow git push outside sandbox
read_file(/var/log/app)                  # Read external log paths
write_file(/tmp/build-output)            # Write to external build directory
read_url(google.com)                     # Fetch Google subdomains
mcp(linter/*)                            # Run linter MCP tools
```

以下示例展示 **Deny list** 的规则，它定义被永久阻止的操作：

```text
command(rm -rf)                    # Block destructive deletions
command(regex:curl .*)             # Block unvetted curl downloads
command(sudo)                      # Block sudo privileges
read_file(/home/user/.aws)         # Block AWS credentials
write_file(/home/user/.ssh)        # Safeguard SSH keys
```

以下示例展示 **Ask list** 的规则，它定义暂停等待手动确认的操作：

```text
command(*)                         # Prompt all commands
execute_url(aws.amazon.com)        # Prompt before opening AWS pages
mcp(sql/execute_mutation)          # Prompt modifying SQL queries
```

## Antigravity CLI

### CLI 细粒度权限

为了在支持自主工作流的同时保护你的工作站，Antigravity CLI 集成了稳健的**细粒度权限引擎**。这些规则同样适用于基于 ACP 的 IDE 集成（JetBrains IDE、Android Studio、Zed 以及自定义 [`agy acp`](https://antigravity.google/docs/ide/extensions/acp) 客户端）。智能体执行的每一项敏感操作都表示为一个格式为 `action(target)` 的**权限资源**。

权限在配置于全局设置（`~/.gemini/antigravity-cli/settings.json`）中的三个不同访问列表里评估：

*   **`deny`**：该操作立即被阻止。
*   **`ask`**：智能体暂停并请求你的明确批准，然后才继续。
*   **`allow`**：该操作自动批准，无需提示。

注意

**优先级规则**：冲突规则严格按照优先级顺序评估：**Deny > Ask > Allow**。例如，如果你在 `ask` 列表中配置 `command(*)`，在 `allow` 列表中配置 `command(git)`，`ask` 规则优先，会在每条命令前提示。

### 支持的 CLI 操作与匹配规则

细粒度权限遵循标准模式：

```text
action(target)
```

下表列出支持的操作、目标格式规范和默认回退：

| 操作 | 目标格式 | 默认回退 |
| --- | --- | --- |
| **`read_file`** | `read_file(/path)`、`read_file(dir)` 或 `read_file(*)` | **Ask**（工作区内自动允许；在 `v1.5.14+` 的 `auto` 模式下，工作区外也自动允许） |
| **`write_file`** | `write_file(/path)` 或 `write_file(*)` | **Ask**（工作区内自动允许） |
| **`read_url`** | `read_url(domain)` 或 `read_url(*)` | **Ask** |
| **`execute_url`** | `execute_url(domain)` 或 `execute_url(*)` | **Ask** |
| **`command`** | `command(prefix)`、`command(regex:pattern)` 或 `command(*)` | **Ask** |
| **`unsandboxed`** | `unsandboxed(prefix)`、`unsandboxed(regex:pattern)` 或 `unsandboxed(*)` | **Ask** |
| **`mcp`** | `mcp(server/tool)`、`mcp(server/*)` 或 `mcp(*)` | **Ask** |

各操作的匹配算法如下：

*   **`read_file`**：匹配绝对路径或相对于工作区根目录的路径（启用[终端沙箱](https://antigravity.google/docs/sandbox)时，在 `allow` 和 `deny` 规则中请使用绝对路径或 `*`）。授予对其中所有文件和文件夹的递归读取权限。`read_file(*)` 匹配系统上的所有文件。
*   **`write_file`**：与 `read_file` 相同。会隐式授予对完全相同目标路径的 `read_file` 权限。
*   **`read_url`**：匹配主机名和子域名（例如，`google.com` 覆盖 `mail.google.com`）。忽略 URL 路径段。`read_url(*)` 匹配任意域名。
*   **`execute_url`**：涵盖浏览器子智能体在某个域名上打开页面，例如导航到某个 URL 或打开新页面时。匹配主机名和子域名，忽略 URL 路径段。`read_url` 授权不覆盖此操作。
*   **`command`**：在 POSIX shell 上默认逐词字面匹配命令前缀。如果想使用正则表达式，请加上 `regex:` 前缀（例如 `command(regex:npm run (build|lint|test))`）。无论命令在终端沙箱内还是沙箱外运行，都会涵盖。
*   **`unsandboxed`**：仅适用于商业和企业账号。其他账号会忽略 `unsandboxed` 规则并显示警告；请改用 `command`。在 POSIX shell 上默认逐词字面匹配命令前缀（或使用 `regex:`）。启用终端沙箱时，匹配此授权的命令会在容器隔离之外执行。
*   **`mcp`**：匹配确切的 MCP 工具或指定服务器上的所有工具（适用于本地和远程 MCP 服务器）。`mcp(*)` 匹配任何工具。

#### CLI 全局通配符语法

在所有支持的操作类型中，传入全局通配符 `*`（如 `read_file(*)`、`command(*)` 和 `mcp(*)`）会匹配该整个操作命名空间内的所有目标。

#### CLI 隐式权限规则

Antigravity CLI 应用以下隐式权限规则：

*   **写入即隐含读取**：允许对某个路径执行 `write_file`，会自动授予该路径上的 `read_file` 权限。
*   **拒绝读取即隐含拒绝写入**：拒绝对某个路径执行 `read_file`，会立即阻止该路径上的 `write_file`。

#### CLI 跨平台路径规范化

Antigravity 确保无论你在 macOS、Linux 还是 Windows 上开发，你的权限规则都能一致地工作。在 macOS 和 Linux 上，路径使用标准正斜杠（`/`）。在 Windows 上，Antigravity 会在规则评估前自动规范化路径：去掉盘符（例如 `C:`），并将所有反斜杠（`\`）转换为正斜杠（`/`）。

#### CLI 跨平台命令匹配

在 POSIX shell 上，当命令直接或通过 `env` 等包装器设置或导出会劫持执行的环境变量（如 `PATH`、`HOME`、`LD_*`、`DYLD_*`、`BASH_ENV`、`GIT_CONFIG*`、`GIT_SSH_COMMAND`、`GIT_EXTERNAL_DIFF`、`NODE_OPTIONS`、`PYTHONPATH` 或 `LESSOPEN`）时，前缀 allow 规则要求整行精确匹配；而无害的变量赋值继续正常进行前缀匹配。

在 Windows shell（`PowerShell`、`pwsh` 和 Command Prompt）上，所有命令默认要求整行精确匹配（`v1.5.8+`），因为它们的引号和语句链接规则与 POSIX shell 不同。要在 Windows 上匹配某条命令及其子命令，请在整个命令行上使用 `regex:` 前缀（例如，用 `command(regex:git( .*)?)` 允许 `git` 及任何 `git` 子命令）。

* * *

### 默认 CLI 系统行为与护栏

当某项操作未显式列在你的 `allow`、`deny` 或 `ask` 列表中时，系统回退到安全的系统默认值：

1.  **工作区自动允许**：在标准操作中，读取和写入当前项目目录内的文件会自动允许（并在 `auto` 和 `accept-edits` 模式下无需交互式差异提示即获批准）。
2.  **命令在 `auto` 模式下于沙箱中运行**：当 `auto` 模式激活时，命令在[终端沙箱](https://antigravity.google/docs/sandbox)内运行而无需提示，需要在沙箱外运行的命令会被自动评估，因此只有高风险或不可逆的操作才会暂停等待批准。
3.  **网页浏览默认询问**：`read_url` 和 `execute_url` 的操作默认为 **Ask**。在智能体读取或打开网页之前，除非配置了 allow 规则，否则它会暂停并请求你的批准。
4.  **其他未配置操作默认询问**：未配置的 `mcp` 工具、非工作区文件写入（以及 `v1.5.14+` 中 `auto` 模式下的非工作区文件读取）和 `auto` 模式之外的命令默认使用 **Ask**，具体取决于你当前生效的执行模式和 `toolPermission` 设置。

### 执行模式与终端沙箱

你的细粒度 `allow`、`ask` 和 `deny` 规则始终优先（**Deny > Ask > Allow**）。对于显式规则未覆盖的操作，Antigravity CLI 会评估你当前生效的[执行模式](https://antigravity.google/docs/cli/modes)（`--mode` 或 `settings.json` 中的 `agentMode`）和 `toolPermission` 策略：

*   **`auto` 模式（`--mode=auto` 或 `"agentMode": "auto"`，`v1.5.7+` 中在可用之处为默认）**：自动批准工作区文件编辑，允许无需提示地读取工作区外文件（`v1.5.14+`），自动批准在其他受版本控制的仓库中的安全工作区外编辑，以及在安全、非隐藏、非系统路径上的非替换性新增（创建新文件、追加或纯插入）；覆盖非 VCS 文件、触及隐藏或受保护路径（如 `.git`、`hooks.json` 或 `mcp_config.json`）、访问其他项目的对话，或触发组织审查策略仍会请求批准；命令默认在[终端沙箱](https://antigravity.google/docs/sandbox)内运行。当命令需要在沙箱外运行时，Antigravity CLI 会自动评估它，使安全、可逆的命令无需提示即可运行，而高风险或不可逆的命令仍会暂停等待你的批准。激活时，右下角状态栏显示 `auto`，输入框占位符显示 `Auto mode: edits & safe commands auto-approved (shift+tab to cycle)`。
*   **`accept-edits` 模式（`--mode=accept-edits`）**：自动批准工作区文件编辑和创建，同时继续依据你的 `toolPermission` 策略和细粒度规则评估 shell 命令。
*   **`default` 模式（在 `/config` 中选择 `default`，或将 `agentMode` 设为 `""`）**：在修改或创建文件前提示进行交互式差异审查，并依据你的 `toolPermission` 策略（默认 `request-review`）评估 shell 命令。
*   **`toolPermission` 覆盖**：`strict` 和 `always-proceed`（`--dangerously-skip-permissions`）优先于 `auto` 模式。在 `auto` 模式之外，`proceed-in-sandbox` 会无需提示地运行沙箱内命令，而在执行沙箱外命令前询问。从 `v1.4.4` 开始，如果你的机器上没有可用的沙箱，`proceed-in-sandbox` 的行为与 `request-review` 相同（请参阅[终端沙箱](https://antigravity.google/docs/sandbox)）。

有关使用 Shift + Tab、`--mode` 或 `/config` 切换模式的详情，请参阅**[选择执行模式](https://antigravity.google/docs/cli/modes)**。

注意

从 `v1.5.7` 起，CLI 在可用时以 `auto` 模式启动，否则以 `default` 模式（`request-review`）启动，除非你选择了其他模式。在**macOS 和 Linux** 上，`auto` 模式从 `v1.3.5+` 起可用；在 **Windows** 上从 `v1.4.4+` 起可用，前提是终端沙箱可用。它不适用于商业或企业账号。

* * *

### 交互式 CLI 权限提示

当智能体遇到需要批准的操作（**Ask** 模式）时，你的 TUI 中会出现一个交互式提示卡片。

在确认 **Allow** 授予文件、URL 或 MCP 权限之前，你可以直接编辑提示卡片中的目标字符串以扩大授予范围（例如，将类似 `/project/file.txt` 的单文件请求扩大为父目录 `/project`）。CLI 会验证你编辑后的目标安全地覆盖该操作，并在本轮剩余时间内应用扩展后的授权，从而避免对相关操作反复提示。_（注意：终端命令不支持范围编辑。）_

* * *

### CLI 配置示例

将这些规则添加到你的 `~/.gemini/antigravity-cli/settings.json` 文件中：

```json
{
    "permissions": {
        "allow": [
            "command(git)",
            "command(regex:npm run (build|lint|test))",
            "read_file(/var/log/app)",
            "write_file(/tmp/build-output)",
            "read_url(google.com)",
            "mcp(linter/*)"
        ],
        "deny": [
            "command(rm -rf)",
            "command(regex:curl .*)",
            "command(sudo)",
            "read_file(/home/user/.aws)",
            "write_file(/home/user/.ssh)"
        ],
        "ask": ["command(*)", "execute_url(aws.amazon.com)", "mcp(sql/execute_mutation)"]
    }
}
```

## 相关资源

浏览相关文档和指南：

*   **[验证与护栏](https://antigravity.google/docs/learn/verification-and-guardrails)**：结合权限规则、沙箱、单元测试和实时浏览器检查。
*   **[权限命令](https://antigravity.google/docs/cli/commands/permissions)**：在 TUI 中交互式管理规则。
*   **[沙箱自定义](https://antigravity.google/docs/sandbox)**：强制执行操作系统级容器隔离边界。
*   **[插件与技能](https://antigravity.google/docs/plugins)**：创建你自己的自定义技能和 slash 命令。
*   **[设置、渲染与快捷键](https://antigravity.google/docs/settings)**：自定义键盘热键和缓冲区。
