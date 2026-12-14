---
title: "配置沙箱化的 Bash 工具"
linkTitle: "Bash 沙箱"
date: 2026-12-02
originalTitle: "Configure the sandboxed Bash tool"
sourceUrl: "https://code.claude.com/docs/en/sandboxing"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [安全, 运行环境]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：Bash 沙箱是操作系统在 Claude 运行的 shell 命令外围强制执行的边界，适用于 Bash、PowerShell 和 Monitor 命令及其子进程，默认关闭，通过 `/sandbox` 或 `sandbox.enabled` 开启。它在 macOS 上使用 Seatbelt，在 Linux 和 WSL2 上使用 bubblewrap，原生 Windows 不支持；底层是开源包 `@anthropic-ai/sandbox-runtime`。默认可写范围是工作目录、临时目录和已添加目录，读取范围是机器上的大部分位置，网络没有直接出口，需经本机代理按允许域名放行，允许域名初始为空。Read、Edit、WebFetch 等文件和网络工具、hooks 与本地 MCP 服务器运行在沙箱之外；命令在沙箱内失败时 Claude 可请求不加沙箱重试，由权限模式决定如何批准。沙箱有 auto-allow 与常规权限两种模式，管理员可用托管设置强制启用沙箱并禁用重试。

**保留理由**：详细描述沙箱的实现原语、文件与网络隔离默认值、不受沙箱约束的组件和 unsandboxed 重试机制，是研究运行环境隔离与权限分层的主要资料。

---

配置沙箱化的 Bash 工具

> 用内置沙箱限制 Claude Code 的 shell 命令可以触达的文件和网络主机。开启它、设定边界，并修复它造成的故障。

Bash 沙箱是操作系统在 Claude 于你机器上运行的 shell 命令外围强制执行的一道边界。你设定这些命令可以触达哪些文件和网络域名，这些限制适用于 Bash、PowerShell 和 Monitor 命令以及它们启动的进程。沙箱化的命令仍然走常规权限流程，除非你选择[自动放行模式（auto-allow mode）](#sandbox-modes)，该模式可以在不询问你的情况下运行它们。

沙箱只覆盖 shell 命令。Claude 的文件工具、MCP 服务器和 hooks [运行在它之外](#what-runs-outside-the-sandbox)。

沙箱在 macOS、Linux 和 WSL2 上运行。在原生 Windows 上，Claude Code 以不加沙箱的方式运行命令。要在 Windows 机器上使用沙箱，请在 WSL2 发行版中运行 Claude Code。

> [!NOTE]
>
> 本页介绍的是你自己机器上 shell 命令外围的沙箱。相关问题在其他页面中介绍：
>
> * 云会话如何隔离，见[安全与隔离](https://code.claude.com/docs/en/claude-code-on-the-web.md#security-and-isolation)
> * 比较 dev container、自定义容器和虚拟机等其他隔离方式，见[沙箱环境](https://code.claude.com/docs/en/sandbox-environments.md)
> * 减少 Bash 之外工具的权限提示，见[权限模式](https://code.claude.com/docs/en/permission-modes.md)

## 沙箱限制什么

沙箱开启时，Claude 运行的 shell 命令在它的边界内启动，它们启动的进程也是如此。沙箱默认关闭。要开启它，可以在会话中运行 `/sandbox`（如[快速开始](#get-started)所示），或在[设置文件](https://code.claude.com/docs/en/settings.md)（例如 `~/.claude/settings.json`）中把 [`sandbox.enabled`](https://code.claude.com/docs/en/settings-reference#sandbox-enabled) 设为 `true`。

下表列出沙箱化的命令默认可以触达什么，以及改变各项默认值的设置。

| 访问 | 默认值 | 用什么改变它 |
| :- | :- | :- |
| 写入 | 工作目录、每用户临时目录，以及[你添加的目录](https://code.claude.com/docs/en/permissions.md#additional-directories-grant-file-access-not-configuration)。[受保护路径](#protected-paths)保持拒绝写入 | [`filesystem.allowWrite`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowwrite)、[`filesystem.denyWrite`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-denywrite) |
| 读取 | 机器上的大部分位置，包括 `~/.ssh` 和 `~/.aws/credentials` 这类凭据文件 | [`filesystem.denyRead`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-denyread)、[`credentials`](#protect-credentials) |
| 网络 | 没有直接外出的路径。连接经过你机器上的代理，由代理逐个检查主机是否在你允许的域名之内，允许域名初始为空。你的权限模式决定[其他主机如何处理](#hosts-outside-your-allowed-domains) | [`network.allowedDomains`](https://code.claude.com/docs/en/settings-reference#sandbox-network-alloweddomains)、[`network.deniedDomains`](https://code.claude.com/docs/en/settings-reference#sandbox-network-denieddomains) |
| 环境变量 | 从 Claude Code 继承，包括其环境中的任何机密 | [`credentials`](#protect-credentials)、[`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](https://code.claude.com/docs/en/env-vars) |

Claude Code 的沙箱建立在开源包 [`@anthropic-ai/sandbox-runtime`](https://github.com/anthropics/sandbox-runtime) 之上。

### 沙箱之外运行什么

沙箱包裹的是 shell 命令。以下工具和进程在它之外运行：

* **内置文件和网页工具**：Read、Edit、Write、WebFetch 和 WebSearch 等工具改为遵循[权限规则](https://code.claude.com/docs/en/permissions.md)。`denyRead` 条目不能阻止 Read 工具，`allowedDomains` 也不限制 WebFetch
* **Claude Code 启动的其他进程**：命令 [hooks](https://code.claude.com/docs/en/hooks.md)、本地 [MCP 服务器](https://code.claude.com/docs/en/mcp.md)、[插件 monitor](https://code.claude.com/docs/en/plugins/components.md#monitors)、[LSP 服务器](https://code.claude.com/docs/en/tools-reference.md#lsp-tool-behavior)，以及你的[状态栏](https://code.claude.com/docs/en/statusline.md)命令、`apiKeyHelper` 等辅助命令，都以你的完整权限运行
* **Mods**：[mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 在 Claude Code 内部运行自己的代码，所以它的文件访问、网络请求，以及用 [`$.process`](https://code.claude.com/docs/en/plugins/mods/api#reach-files-processes-and-the-network) 启动的程序都不受沙箱约束。见 [Mod 可以触达什么](https://code.claude.com/docs/en/plugins/mods/overview.md#what-a-mod-can-reach)

视你的设置而定，有些 shell 命令也在沙箱之外运行：

* **你自己输入的命令**：在 [`!` shell 模式提示符](https://code.claude.com/docs/en/interactive-mode#shell-mode-with-prefix)中输入的命令，在多数会话中都不加沙箱运行。[严格沙箱模式](#turn-off-the-retry-with-strict-sandbox-mode)列出了你输入的命令会受沙箱约束的会话
* **排除的命令**：匹配 [`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) 的命令不加沙箱运行
* **不加沙箱的重试**：Claude 可以[请求不加沙箱运行某条命令](#the-unsandboxed-retry-escape-hatch)，通常是在它于沙箱内失败之后

要把本节的工具、进程和命令也置于同一道边界之内，请把 Claude Code 进程本身运行在[容器、虚拟机或沙箱运行时](https://code.claude.com/docs/en/sandbox-environments.md)中。

## 快速开始

沙箱内置于 Claude Code。需要安装什么取决于你的平台：

* **macOS**：沙箱使用内置的 Seatbelt 框架，可以直接进入下面的步骤
* **Linux 和 WSL2**：沙箱依赖 `bubblewrap` 和 `socat`，见[设置 Linux 和 WSL2](#set-up-linux-and-wsl2)。即使还没安装，也可以先用 `/sandbox` 开始，因为它的面板会显示是否缺少什么

**1. 运行 /sandbox**

启动 Claude Code 会话并运行 `/sandbox` 命令：

```text
/sandbox
```

这会打开沙箱面板，其中有三个标签页；在 Linux 上缺少可选的 seccomp 过滤器时，还会多一个 Dependencies 标签页：

* **Mode**：选择沙箱化命令如何获得批准，见下一步
* **Overrides**：选择在沙箱下失败的命令是否可以退回到不加沙箱运行。这就是 [`allowUnsandboxedCommands`](https://code.claude.com/docs/en/settings-reference#sandbox-allowunsandboxedcommands) 设置
* **Config**：查看解析后的沙箱设置

如果面板只显示 Dependencies 标签页，说明沙箱还无法启动。按 [设置 Linux 和 WSL2](#set-up-linux-and-wsl2) 所述修复该标签页报告的问题，重启 Claude Code，再次运行 `/sandbox`。

**2. 选择模式**

在 Mode 标签页上，选择自动放行或常规权限。自动放行会在不提示的情况下运行沙箱化命令，常规权限则在命令已沙箱化时仍保留常规的权限提示。[沙箱模式](#sandbox-modes)说明了在自动放行模式下哪些命令仍会提示。

**3. 运行一条 Bash 命令**

让 Claude 运行一条命令，比如一次构建或一轮测试。默认情况下，沙箱内的命令可以写入工作目录、[每用户临时目录](https://code.claude.com/docs/en/env-vars.md)，以及用 `--add-dir`、`/add-dir` 或 `permissions.additionalDirectories` [添加的任何目录](https://code.claude.com/docs/en/permissions.md#additional-directories-grant-file-access-not-configuration)。

某条命令第一次需要新的网络域名时，Claude Code 会请求批准；在[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下，Claude 改为把该命令需要的主机[标在命令本身上](#per-command-allowed-domains-in-auto-mode)，供分类器随命令一同审查。

要放宽或收紧沙箱允许的范围，见[配置沙箱](#configure-sandboxing)。

如果沙箱化的命令在容器内以 `Operation not permitted` 失败，见 [Bubblewrap 在容器内启动失败](#bubblewrap-fails-to-start-inside-a-container)。

在面板中选择模式后，Claude Code 会把它保存到项目本地设置 `.claude/settings.local.json`，该设置适用于当前项目。Claude Code 在该文件中保存设置时，会把这个文件加入你的全局 gitignore。要在所有项目中启用沙箱，请在用户设置 `~/.claude/settings.json` 中把 [`sandbox.enabled`](https://code.claude.com/docs/en/settings-reference#sandbox-enabled) 设为 `true`。要为组织中的每位开发者强制启用沙箱，请使用[托管设置](#enforce-sandboxing-with-managed-settings)。

要在不写入设置文件的情况下为单个会话改变沙箱，请用 [`--settings`](https://code.claude.com/docs/en/settings#change-a-setting-for-one-session) 启动 Claude Code。例如，下面的命令启动一个沙箱化会话，其中 Claude 不能在沙箱之外重试被阻止的命令：

```bash
claude --settings '{"sandbox": {"enabled": true, "allowUnsandboxedCommands": false}}'
```

> [!WARNING]
>
> 默认情况下，当平台不支持沙箱，或启动时的依赖检查失败时，Claude Code 会在不加沙箱的情况下运行命令。要让 Claude Code 改为在启动时退出，请把 [`sandbox.failIfUnavailable`](https://code.claude.com/docs/en/settings-reference#sandbox-failifunavailable) 设为 `true`。把沙箱作为安全门槛的托管部署可以使用这个设置。

### 确认命令确实在沙箱内运行

要检查沙箱是否生效，让 Claude 运行下表中的每一行。你在 [`!` 提示符](#what-runs-outside-the-sandbox)下输入的内容通常运行在沙箱之外，所以自己输入某一行并不能测试它。

| 命令 | 在沙箱内的结果 |
| :- | :- |
| `touch ~/sandbox-probe` | 在 macOS 上以 `Operation not permitted` 失败，在 Linux 和 WSL2 上以 `Read-only file system` 失败 |
| `curl --noproxy '*' https://example.com` | 以 `Could not resolve host` 失败，因为该命令没有绕过沙箱代理的路径 |

如果 Claude 请求在沙箱之外重试失败的命令，请拒绝这次重试。如果 `touch` 成功，且你的主目录不在沙箱允许命令写入的目录之列，请删除 `~/sandbox-probe`。然后运行 `/sandbox`，检查沙箱是否已开启、依赖是否已安装。

### 设置 Linux 和 WSL2

在 Linux 和 WSL2 上，沙箱依赖这些软件包：

* [`bubblewrap`](https://github.com/containers/bubblewrap)：执行文件系统隔离的非特权沙箱工具
* [`socat`](http://www.dest-unreach.org/socat/)：用于让网络流量经由沙箱代理转发的中继

用你发行版的包管理器安装它们：

> [tab] Ubuntu/Debian
>
> ```bash
> sudo apt-get install bubblewrap socat
> ```

> [tab] Fedora
>
> ```bash
> sudo dnf install bubblewrap socat
> ```

当缺少某个依赖时，`/sandbox` 中的 Dependencies 标签页会列出你的平台缺少 `ripgrep`、`bubblewrap`、`socat` 和 seccomp 过滤器中的哪些。如果安装并重启 Claude Code 后看不到该标签页，说明所有依赖都已就绪。

Ripgrep 随 Claude Code 原生二进制一起提供。seccomp 过滤器是可选的，用于增加对 Unix 域套接字的屏蔽。如果缺少，用 `npm install -g @anthropic-ai/sandbox-runtime` 安装。

* **Dependencies 是唯一的标签页**：沙箱无法启动。安装该标签页列出为缺失的项；如果它报告 Ubuntu 的 AppArmor 限制，[为 bubblewrap 添加 AppArmor 配置](#add-an-apparmor-profile-for-bubblewrap)
* **Dependencies 与其他标签页并列出现**：该标签页列出某个缺失的可选项，例如 seccomp 过滤器。没有它沙箱也能启动，所以只在你需要它带来的功能时才安装

依赖检查在启动时运行，因此安装软件包后要重启 Claude Code，`/sandbox` 才能检测到它们。

> [accordion] WSL2 注意事项
>
> 在 PowerShell 中用 `wsl -l -v` 检查你的 WSL 版本。如果看到 `Sandboxing needs WSL2` 或 `Sandboxing requires WSL2`，说明你的发行版运行在 WSL1 上。把它升级到 WSL2，或在不加沙箱的情况下运行 Claude Code。
>
> 在 WSL2 上，WSL 会通过 Unix 套接字把启动 `cmd.exe`、`powershell.exe` 或 `/mnt/c/` 下任何 Windows 二进制这类操作交给 Windows 宿主，因此沙箱化的命令能否启动它们，取决于沙箱的 [Unix 套接字设置](https://code.claude.com/docs/en/settings-reference.md#sandbox-network-allowunixsockets)：必须安装可选的 seccomp 过滤器才能从源头屏蔽该套接字。要允许这类启动，请设置 `allowAllUnixSockets`，它会把所有 Unix 套接字向沙箱化命令开放。

#### 为 bubblewrap 添加 AppArmor 配置

如果 Claude Code 运行的是 `/usr/bin/bwrap`，且出现以下任一情况，请添加该配置：

* Claude Code [报告 Ubuntu 对用户命名空间的 AppArmor 限制](#apparmor-restriction-stops-bubblewrap)
* 在该限制[生效期间](#bwrap-uid-map-permission-denied)，沙箱化的命令以 `bwrap: setting up uid map: Permission denied` 或 `bwrap: loopback: Failed RTM_NEWADDR: Operation not permitted` 失败

Claude Code 运行 `PATH` 上的第一个 `bwrap`，除非托管设置在 [`sandbox.bwrapPath`](https://code.claude.com/docs/en/settings-reference#sandbox-bwrappath) 中指定了某个路径。要查看哪个 `bwrap` 排在前面，请在你启动 Claude Code 所用的 shell 中运行 `which bwrap`。如果 Claude Code 运行的是 `/usr/bin/bwrap` 之外的任何路径，请改为[用 `sysctl` 解除该限制](#apparmor-restriction-stops-bubblewrap)。

要为 `/usr/bin/bwrap` 添加配置，运行这条命令：

```bash
sudo tee /etc/apparmor.d/bwrap > /dev/null <<'EOF'
abi <abi/4.0>,
include <tunables/global>

profile bwrap /usr/bin/bwrap flags=(unconfined) {
  userns,
  include if exists <local/bwrap>
}
EOF
```

重新加载 AppArmor 使其生效：

```bash
sudo systemctl reload apparmor
```

然后重启 Claude Code，并[确认沙箱可用](#confirm-commands-run-inside-the-sandbox)。

### 沙箱模式

Claude Code 提供两种沙箱模式。在两种模式下，沙箱执行的仍是同样的文件系统和网络限制；区别只在于沙箱化的命令是自动批准，还是需要明确的权限。

#### 自动放行模式

当命令在沙箱内运行时，Claude Code 会自动批准它，不做提示。当命令因为匹配 [`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) 而在沙箱之外运行，或因为 Claude [不加沙箱地重试它](#the-unsandboxed-retry-escape-hatch)时，该命令走常规的[权限流程](https://code.claude.com/docs/en/permissions.md)。

连接到未允许主机的沙箱化命令会留在沙箱内。[允许域名之外的主机](#hosts-outside-your-allowed-domains)说明由谁决定连接是否放行。

即使在自动放行模式下，以下规则仍然适用：

* 处于 [`Bash` 拒绝规则可匹配的形式](https://code.claude.com/docs/en/permissions#bash-rule-limits)中的命令仍会被阻止
* 被识别为针对[关键路径](https://code.claude.com/docs/en/permission-modes.md#which-paths-are-critical)的 `rm` 或 `rmdir` 命令，仍走常规权限流程
* 像 `Bash(git push *)` 这种按内容限定的[询问规则](https://code.claude.com/docs/en/permissions.md)，即便对沙箱化命令也仍然强制提示
* 裸 `Bash` 询问规则或等价的 `Bash(*)` 形式，对在沙箱内运行的命令会被跳过；它对在沙箱外运行的命令仍然适用。在[计划模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)下，该规则不会被跳过：它对沙箱化命令也会提示，包括只读命令
* [Monitor 工具](https://code.claude.com/docs/en/tools-reference.md#monitor-tool)命令不会被自动批准，尽管它们仍在沙箱内运行。要跳过提示，请添加一条匹配该命令的[允许规则](https://code.claude.com/docs/en/permissions.md#bash)，例如 `Bash(npm run *)`

有些沙箱化命令也会走常规[权限流程](https://code.claude.com/docs/en/permissions.md)，而不是被自动批准。这发生在 `FOO=bar npm test` 这类命令上，其中放在命令前面的变量可能改变实际运行的程序；也发生在 `make CC=clang` 或 `eval "ls"` 上。这时由你的允许规则和权限模式决定是否出现提示，而命令仍然在沙箱内运行。

对于这三条命令，一条匹配该命令的[允许规则](https://code.claude.com/docs/en/permissions.md#bash)可以免去反复出现的提示。这些规则展示了写法：

* `Bash(make *)` 批准 `make CC=clang`
* `Bash(FOO=bar npm *)` 批准 `FOO=bar npm test`。当命令以变量赋值开头时，要把该赋值写进规则
* `Bash(eval "ls")` 批准 `eval "ls"`。像 `Bash(eval *)` 这样的通配规则不能免去这个提示，所以要写一条匹配整条命令的规则

匹配某条命令的允许规则也会批准对它的[不加沙箱重试](#the-unsandboxed-retry-escape-hatch)，于是该命令可以在沙箱之外运行而无需提示。

> [!NOTE]
>
> 自动放行模式独立于你的权限模式设置运作，但有三个例外：[计划模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)、携带[按命令允许域名](#per-command-allowed-domains-in-auto-mode)的自动模式命令，以及自动模式下对沙箱化命令的[服务端分类器审查](https://code.claude.com/docs/en/permission-modes.md#how-the-classifier-evaluates-actions)。即使你不在「accept edits」模式下，启用自动放行后沙箱化的 Bash 命令也会自动运行。这意味着，在沙箱边界内修改文件的 Bash 命令会不加提示地执行，即使是在 Manual 模式下，而文件编辑工具在该模式下会提示。
>
> 在计划模式下，自动放行不会扩大批准范围；关于 Claude Code 在你做计划时如何把关命令，见[计划模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)。

#### 常规权限模式

所有 Bash 命令都走常规权限流程，即使已经沙箱化。这提供了更多控制，但也需要更多批准。

#### 不加沙箱的重试出口

不加沙箱的重试是为在沙箱内失败的命令准备的出口，比如与沙箱不兼容的工具。当沙箱阻止某个网络连接时，Claude Code 会在命令的结果中指明被拒绝的主机，让 Claude 看到被阻止的是什么。Claude 分析失败原因后，可能带上 `dangerouslyDisableSandbox` 参数重试该命令。

重试的命令不加沙箱运行。在交互式终端会话中，由谁批准取决于你的权限模式：

* **`bypassPermissions` 模式**：重试不加提示直接运行
* **Manual 模式和 `acceptEdits` 模式**：你会看到一个标题为「Bash command (unsandboxed)」的提示
* **[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)**：由一个单独的分类器模型评估底层命令
* **`dontAsk` 模式**：Claude Code 拒绝这次重试
* **计划模式**：见 [Claude Code 在你做计划时如何把关命令](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)

以下规则和设置会改变由谁批准这次重试：

* **匹配的允许规则**：如果 `Bash(curl *)` 这类允许规则匹配该命令，它也会批准重试，于是命令在沙箱之外不加提示地运行
* **针对该参数的询问规则**：为 `Bash(dangerouslyDisableSandbox:true)` 添加一条[询问规则](https://code.claude.com/docs/en/permissions.md#match-by-input-parameter)，即可在 Bash 重试时获得提示。在自动模式和 `bypassPermissions` 模式下你也会看到该提示，且该规则优先于匹配的允许规则
* **[`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories)**：[没有任何模式会自动批准的操作](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)列出了该设置开启时会提示的重试

如果你使用 Code Mode，自动模式下的重试机制有所不同。见[用沙箱限制 shell 命令](https://code.claude.com/docs/en/code-mode.md#limit-shell-commands-with-the-sandbox)。

当命令被以 [`Sandbox is required` 消息](#commands-refused-with-sandbox-is-required)拒绝时，Claude Code 会忽略 `dangerouslyDisableSandbox` 参数，并同样拒绝重试。

#### 用严格沙箱模式关闭重试

你可以在[沙箱设置](https://code.claude.com/docs/en/settings-reference.md#sandbox-settings)中设置 `"allowUnsandboxedCommands": false` 来禁用不加沙箱的重试。禁用重试后，Claude Code 会忽略 `dangerouslyDisableSandbox` 参数。沙箱运行期间，Claude 运行的命令都会被沙箱化，除非它们匹配某个 `excludedCommands` 条目。要防止沙箱无法启动时 Claude Code 不加沙箱地运行命令，还要设置 [`failIfUnavailable`](https://code.claude.com/docs/en/settings-reference#sandbox-failifunavailable)。`/sandbox` 的 **Overrides** 标签页把该设置显示为 **Strict sandbox mode**。

用户设置、`--settings` 或托管设置中的 `false`，即使项目的设置将其设为 `true` 也保持不变。用户设置中的 `false` 不会让沙箱变成管理员强制要求，因此项目的其他沙箱设置仍然生效。在 v2.1.285 之前，项目的 `true` 会覆盖用户设置中的 `false`。

如果你或你的管理员在托管设置中或用 `--settings` 标志禁用重试，沙箱就变成管理员强制要求。此时 Claude Code 会忽略仓库文件中放宽沙箱的设置，包括 `excludedCommands` 条目。[管理员强制沙箱下的仓库设置](#repository-settings-under-an-admin-required-sandbox)列出了这些设置。

严格沙箱模式适用于 Claude 运行的命令。你自己在 [`!` shell 模式提示符](https://code.claude.com/docs/en/interactive-mode#shell-mode-with-prefix)下输入的命令在沙箱之外运行，除非会话属于以下情况：

* **[后台会话](https://code.claude.com/docs/en/agent-view.md)**：严格沙箱模式也覆盖 shell 模式命令
* **设置了 [`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](https://code.claude.com/docs/en/env-vars#variables) 的 Linux 会话**：每条命令都在沙箱内运行，包括 shell 模式命令

在 v2.1.260 之前，严格沙箱模式在所有会话中都会把 shell 模式命令沙箱化。

#### 临时目录

每用户临时目录与工作目录一起，默认可在沙箱内写入。除非你[禁用文件系统隔离](#disable-filesystem-isolation)，Claude Code 会把沙箱化命令的 `$TMPDIR` 设为该目录，因此写临时文件的工具无需额外配置即可工作。

不加沙箱的命令会继承你 shell 的 `$TMPDIR`（若已设置），因此在文件系统隔离开启时，沙箱化和非沙箱化命令把 `$TMPDIR` 解析到不同的目录。如果你的 shell 让 `$TMPDIR` 未设置或为空，引用 `$TMPDIR` 的非沙箱命令会收到你的 [`CLAUDE_CODE_TMPDIR`](https://code.claude.com/docs/en/env-vars) 覆盖值，在你未设置它或该覆盖值是长路径时，则收到操作系统的临时目录，因此该变量不会展开为空字符串。要在两者之间传递临时文件，请把它们写在工作目录下。

## 配置沙箱

通过你的 `settings.json` 文件定制沙箱行为。完整配置参考见[设置](https://code.claude.com/docs/en/settings-reference.md#sandbox-settings)。

默认情况下，沙箱化的命令可以写入当前工作目录、每用户临时目录，以及用 `--add-dir`、`/add-dir` 或 `permissions.additionalDirectories` [添加的任何目录](https://code.claude.com/docs/en/permissions.md#additional-directories-grant-file-access-not-configuration)。如果 `kubectl`、`terraform` 或 `npm` 这类子进程命令需要写到这些目录之外，请用 `sandbox.filesystem.allowWrite` 授予对特定路径的访问：

```json
{
  "sandbox": {
    "enabled": true,
    "filesystem": {
      "allowWrite": ["~/.kube", "/tmp/build"]
    }
  }
}
```

这些路径在操作系统层面强制执行，因此沙箱内运行的所有命令（包括它们的子进程）都会遵守。当某个工具需要对特定位置有写权限时，这是推荐做法，而不是用 `excludedCommands` 把该工具完全排除在沙箱之外。

在 Linux 和 WSL2 上，为尚不存在的路径写的条目不会生效，所以要先创建该路径。

当你在多个[设置作用域](https://code.claude.com/docs/en/settings.md#settings-precedence)中定义同一个文件系统数组时，Claude Code 会把它们合并，合并在路径上，而不是用一个作用域的数组替换另一个。如果[防止开发者放宽策略](#keep-developers-from-widening-the-policy)下的某个锁定覆盖了某条目，Claude Code 会在合并时略去该条目。

如果你在 CLI 上用 [`--setting-sources`](https://code.claude.com/docs/en/cli-reference) 或在 Agent SDK 中用 [`settingSources`](https://code.claude.com/docs/en/agent-sdk/claude-code-features#control-filesystem-settings-with-settingsources) 排除某个设置来源，Claude Code 构建沙箱配置时会忽略它的 `sandbox.filesystem` 条目、`Edit` 权限规则和 `Read` 拒绝规则。需要 Claude Code v2.1.246 或更高版本。

当你在会话期间编辑这些文件系统列表时，Claude Code 会[把改动应用到正在运行的会话](https://code.claude.com/docs/en/settings.md#when-edits-take-effect)，因此下一条沙箱化命令就在新的路径下运行。

沙箱文件系统路径使用常规约定：`/tmp/build` 是绝对路径，`~/.kube` 相对于你的主目录。这与 [Read 和 Edit 权限规则](https://code.claude.com/docs/en/permissions.md#read-and-edit)不同，后者用 `//path` 表示绝对路径、`/path` 表示项目相对路径。关于相对路径、结尾斜杠和通配符，见[沙箱路径前缀](https://code.claude.com/docs/en/settings-reference.md#sandbox-path-prefixes)。

你也可以用 `sandbox.filesystem.denyWrite` 和 `sandbox.filesystem.denyRead` 拒绝写或读访问，并用 `sandbox.filesystem.allowRead` 在被拒绝区域内重新允许特定路径。当读取规则重叠时，路径更窄的规则生效：

| 规则示例 | 结果 |
| :- | :- |
| `"denyRead": ["~/"]` 配合 `"allowRead": ["~/projects"]` | `~/projects` 可读，主目录的其余部分仍被阻止。更窄的允许重新开放了被拒区域的那一部分 |
| `"allowRead": ["~/"]` 配合 `"denyRead": ["~/.env"]` | `~/.env` 仍被阻止，主目录的其余部分可读。拒绝在更宽的允许之内保持有效，因此宽泛的允许无法悄悄重新暴露机密 |
| `"allowRead": ["~/"]` 配合 `"denyRead": ["~/**/.env"]` | 主目录下的每个 `.env` 仍被阻止，其余部分可读。[通配符拒绝](https://code.claude.com/docs/en/settings-reference.md#sandbox-path-prefixes)在更宽的允许之内保持有效，方式与精确路径相同 |

下面的示例阻止读取整个主目录，同时仍允许读取当前项目。请把它放在项目的 `.claude/settings.json` 中，因为当配置位于项目设置中时，相对路径 `.` 解析为项目根目录：

```json
{
  "sandbox": {
    "enabled": true,
    "filesystem": {
      "denyRead": ["~/"],
      "allowRead": ["."]
    }
  }
}
```

如果你把这份配置放在 `~/.claude/settings.json` 中，`.` 条目会解析为 `~/.claude`，而不是项目根目录。

要拒绝沙箱化命令读取主目录和挂载卷，同时保持工作目录可读，请设置 [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories)，而不是编写路径规则。

### 用 `excludedCommands` 在沙箱之外运行命令

在 [`sandbox.excludedCommands`](https://code.claude.com/docs/en/settings-reference#sandbox-excludedcommands) 中列出命令模式，可让匹配的命令在沙箱之外运行，也就是没有文件系统限制，也没有网络代理。对于无法在沙箱内工作、而你又信任其拥有完整权限的工具，请使用它。只需要多一个目录或多一个主机的工具，用 `allowWrite` 或 `allowedDomains` 可能就能工作，并让命令保持沙箱化。

下面的示例把 `docker compose` 命令移出沙箱。把它保存在 `~/.claude/settings.json` 中即可适用于你所有的项目：

```json
{
  "sandbox": {
    "enabled": true,
    "excludedCommands": ["docker compose *"]
  }
}
```

Claude Code 会用你的条目逐条检查每次 Bash 和 Monitor 调用。一次调用是 Claude 发送的整条命令行，它可以串联多条命令。以下规则决定一次调用是否离开沙箱：

* **在模式末尾加 ` *`**：条目使用与 `Bash(...)` [权限规则](https://code.claude.com/docs/en/permissions.md#permission-rule-syntax)相同的语法，其中不带通配符的模式是精确匹配。`docker` 只匹配不带参数的 `docker`。`docker *` 匹配带参数或不带参数的 `docker`
* **调用中的每条命令都必须匹配**：`npm ci && docker compose build` 保持沙箱化，除非另有一个条目覆盖 `npm ci`
* **Claude Code 匹配调用的文本**：在内部调用 `docker` 的脚本或 `make` 目标不匹配，`/usr/local/bin/docker` 也不匹配
* **有些调用保持沙箱化**：重定向到文件、`cd`，或像 `$(...)` 这样的命令替换，会让整个调用保持沙箱化。[参考条目](https://code.claude.com/docs/en/settings-reference.md#sandbox-excludedcommands)列出了更多保持沙箱化的调用
* **`git clone` 需要相对路径**：你的条目不覆盖指定绝对路径、以 `~` 开头的路径，或带 `..` 段的克隆。如果克隆可以放在工作目录内，请让 Claude 使用不带 `..` 段的相对路径，例如 `vendor/lib`
* **条目的保存位置可能有影响**：当沙箱是[管理员强制要求](#repository-settings-under-an-admin-required-sandbox)时，Claude Code 会忽略 `.claude/settings.json` 和 `.claude/settings.local.json` 中的条目

被排除的命令走常规权限流程：

* [只读命令](https://code.claude.com/docs/en/permissions.md#read-only-commands)和你的允许规则覆盖的命令不加提示运行
* 在自动模式下，分类器审查其他被排除的命令
* 在 `bypassPermissions` 模式下，被排除的命令不加提示运行，除非有询问规则匹配它

要确认某个条目确实匹配，请切换到 Manual 模式，让 Claude 运行一条匹配的、会改变某些内容的命令，例如 `docker compose up -d`。权限提示的标题为「Bash command (unsandboxed)」。

> [!WARNING]
>
> 被排除的命令以你的完整权限运行。像 `docker *` 这样的宽泛条目覆盖该工具能做的一切。如果你写的模式覆盖了解释器、工作目录中的脚本，或作用于那里某个文件的工具（就像 `docker compose` 对待它的 compose 文件那样），Claude 可以写入那个文件，然后在沙箱之外运行它。更窄的模式能减少 Claude 可以在沙箱之外运行的东西。

### 禁用文件系统隔离

把 `sandbox.filesystem.disabled` 设为 `true` 可以跳过文件系统隔离，同时保留网络隔离。下面的示例关闭文件系统隔离，同时保留网络域名允许列表：

```json
{
  "sandbox": {
    "enabled": true,
    "filesystem": {
      "disabled": true
    },
    "network": {
      "allowedDomains": ["github.com", "*.npmjs.org"]
    }
  }
}
```

沙箱有两个独立的层次：[文件系统隔离](#filesystem-isolation)控制沙箱化命令可以读写哪些路径，[网络隔离](#network-isolation)控制它们可以触达哪些域名。关闭文件系统层后，沙箱化命令对宿主机文件系统获得不受限制的读写访问。

`sandbox.filesystem.disabled` 默认为 `false`。

> [!WARNING]
>
> 在文件系统隔离关闭且命令被自动放行时，沙箱化的命令可以写入后续命令会运行或读取的文件，例如 shell 启动文件、`$PATH` 上的可执行文件或 `~/.claude/settings.json`，并利用它们在下次运行时扩大自己的访问权限。只有在信任其不会自行提升权限的工作负载上才把 `filesystem.disabled` 设为 `true`。用 [`allowManagedDomainsOnly`](#keep-developers-from-widening-the-policy)锁定网络域名能缩小风险，但不能消除它，因为该锁定只适用于沙箱内运行的命令。

#### 哪些设置可以禁用它

由于关闭文件系统隔离会扩大沙箱化命令的权限，Claude Code 只认可下列设置来源中的 `filesystem.disabled`：

* 用户设置、托管设置和 `--settings` CLI 标志可以设置它。`.claude/settings.json` 和 `.claude/settings.local.json` 中的项目设置不能设置它。
* 当托管设置对 `sandbox.filesystem` 做了任何配置，或列出任何带 `"mode": "deny"` 的 `sandbox.credentials.files` 条目时，只有托管设置可以设置该键。要为所有人关闭文件系统隔离，请在托管设置中设置 `"disabled": true`。
* 当设置了 [`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](https://code.claude.com/docs/en/env-vars) 时，Claude Code 会忽略来自任何来源的 `filesystem.disabled`，包括托管设置。

[有效的](https://code.claude.com/docs/en/settings-reference.md#invalid-credential-entries-in-managed-settings) `mask` 条目不会锁定该键，即使 Claude Code 在启动时对它[回退为 `deny`](#mask-credential-files)。要把无法掩码的路径（例如某个凭据目录）作为托管设置中的显式 `deny` 条目列出，这样才会锁定该键。

#### 文件系统隔离关闭后有哪些变化

设置 `filesystem.disabled` 会解除文件系统层本身执行的那些保护。由其他层次执行的保护继续有效：

| 保护 | 文件系统隔离关闭时 |
| - | - |
| `filesystem.denyRead` 和 [`credentials.files`](#protect-credentials) 的 `deny` 读取阻止 | 不执行。这两者都由文件系统层应用 |
| `credentials.envVars` 的 `deny` 和 `mask` 条目 | 执行。环境变量的清洗独立于文件系统层 |
| 作为掩码应用的 [`credentials.files` `mask` 条目](#mask-credential-files) | 执行：掩码独立于文件系统层。而[回退为 `deny`](#mask-credential-files) 的条目不执行，与任何 `deny` 条目一样 |

沙箱化的命令还会继承你 shell 的 `$TMPDIR`，而不是每用户临时目录，因为每个临时目录都可写，Claude Code 不再把命令重定向到每用户临时目录。

在 Linux 上，该变量在父 shell 中常常未设置。Bash 工具的使用指引让 Claude 用 `mktemp -d` 创建临时目录，而不是依赖 `$TMPDIR`。

### 保护凭据

`sandbox.credentials` 设置声明要保护起来、不受沙箱化命令影响的凭据文件和环境变量。每个条目指定一个文件路径或一个环境变量，以及一个 `mode`。专用的 `credentials` 块把凭据规则集中在一起，与一般文件系统规则分开。

对于 `"mode": "deny"` 的条目，文件路径在沙箱内被拒绝读取，与 `filesystem.denyRead` 施加的限制相同；环境变量则在每条沙箱化命令运行前被取消设置。文件保护是文件系统层的一部分，因此如果你[禁用文件系统隔离](#disable-filesystem-isolation)就不适用；环境变量保护则仍然适用。

下面的示例阻止读取 AWS 凭据文件和 SSH 目录，并从沙箱化命令的环境中移除 `GITHUB_TOKEN` 和 `NPM_TOKEN`：

```json
{
  "sandbox": {
    "enabled": true,
    "credentials": {
      "files": [
        { "path": "~/.aws/credentials", "mode": "deny" },
        { "path": "~/.ssh", "mode": "deny" }
      ],
      "envVars": [
        { "name": "GITHUB_TOKEN", "mode": "deny" },
        { "name": "NPM_TOKEN", "mode": "deny" }
      ]
    }
  }
}
```

环境变量条目和文件条目也接受 `"mode": "mask"`，在[掩码凭据](#mask-credentials)一节中介绍。

文件路径遵循与 `sandbox.filesystem.*` 设置相同的[前缀规则](https://code.claude.com/docs/en/settings-reference.md#sandbox-path-prefixes)。

Claude Code 会合并会话加载的每个[设置作用域](https://code.claude.com/docs/en/settings.md#settings-precedence)中的 `deny` 条目。`deny` 条目只会缩小访问范围，所以任何作用域都可以添加一个，但任何作用域都不能移除另一个作用域添加的 `deny` 条目。

当你[排除某个设置来源](#configure-sandboxing)时：

* **项目或本地设置**：Claude Code 不应用它们的任何 `credentials` 条目。需要 Claude Code v2.1.246 或更高版本。
* **用户设置**：Claude Code 仍会应用 `~/.claude/settings.json` 中的 `deny` 条目，并把它[文件的 `mask` 条目](#mask-credential-files)保留为限制，但不再授权代理替换为真实值，同时丢弃它的[环境变量 `mask` 条目](#mask-environment-variables)。

没有内置的凭据拒绝列表，所以只有你列出的文件和变量才受限。

`sandbox.credentials` 只影响沙箱化的 Bash 命令。要不分沙箱与否地从所有子进程中剥离凭据，请设置 [`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](https://code.claude.com/docs/en/env-vars)。

### 掩码凭据

当你对某个凭据做掩码时，Claude Code 会让沙箱化的命令看到一个每会话的占位值，称为哨兵值（sentinel），而[沙箱代理](#network-isolation)会在发往你允许主机的出站请求中替换为真实值。[保护凭据](#protect-credentials)下的 `deny` 条目则直接阻止该凭据。对于 macOS 上的文件，Claude Code 会[阻止该文件](#mask-credential-files)，而不是对它做掩码。[`sandbox.credentials`](https://code.claude.com/docs/en/settings-reference#sandbox-credentials)参考列出了全部字段。

掩码需要以下条件：

* **TLS 终止**：代理要在请求内容中替换真实值，因此必须能看到这些内容。设置 [`network.tlsTerminate`](https://code.claude.com/docs/en/settings-reference#sandbox-network-tlsterminate)，让代理自行终止 TLS。若不设置，掩码会失败而不暴露任何东西：命令仍然只看到哨兵值，但哨兵值原样到达服务器，认证失败。要检查这种配置错误，请在终端中运行 `claude doctor`，查找 `TLS termination is unavailable` 警告。
* **允许的目标**：每个 `mask` 条目都可以列出 `injectHosts`，即真实值允许发往的主机。代理只对[域名允许列表](#network-isolation)放行的连接做注入，因此每个 `injectHosts` 主机也必须能通过 `network.allowedDomains` 触达。对于多数没有 `injectHosts` 的 `mask` 条目，代理会向 `network.allowedDomains` 中的每个主机替换真实值。
* **可信的设置作用域**：掩码授权代理把你的真实凭据发往某处，因此 Claude Code 只认可来自用户设置、托管设置和 `--settings` 标志的 `mask` 条目、`network.tlsTerminate`、[`credentials.allowPlaintextInject`](https://code.claude.com/docs/en/settings-reference#sandbox-credentials-allowplaintextinject)、`awsPairs` 和 `sigv4`。它会忽略仓库 `.claude/settings.json` 或 `.claude/settings.local.json` 中的这些项。当你的管理员通过服务端管理的设置下发 `mask` 条目、`network.tlsTerminate` 或 `credentials.allowPlaintextInject` 时，它们算作[需要批准的设置](https://code.claude.com/docs/en/server-managed-settings.md#security-approval-dialogs)。

#### 掩码环境变量

要对环境变量做掩码，请在其 `credentials.envVars` 条目上设置 `"mode": "mask"`。该命令及其记录的任何日志从不持有真实凭据，但它的请求仍能通过认证。当同一个变量在任意作用域中以 `deny` 列出时，`deny` 优先。

下面的示例对两个 token 做掩码。`GH_TOKEN` 只在发往 `api.github.com` 的请求中被替换，而 `NPM_TOKEN` 没有 `injectHosts`，会在发往 `network.allowedDomains` 中每个主机的请求中被替换：

```json
{
  "sandbox": {
    "enabled": true,
    "network": {
      "tlsTerminate": {},
      "allowedDomains": ["*.github.com", "registry.npmjs.org"]
    },
    "credentials": {
      "envVars": [
        { "name": "GH_TOKEN", "mode": "mask", "injectHosts": ["api.github.com"] },
        { "name": "NPM_TOKEN", "mode": "mask" }
      ]
    }
  }
}
```

掩码默认替换整个值。对于有结构的值，例如 `DATABASE_URL` 连接字符串或 JWT，请使用 [`extract`、`decode`、`maskClaims` 和 `onExtractNoMatch` 字段](https://code.claude.com/docs/en/settings-reference#sandbox-credentials-envvars)，让解析该值的工具继续可用。

对于 IPv6 目标，两个列表中的地址写法不同：

* **`network.allowedDomains`**：带方括号的形式，例如 `"[::1]"`
* **`injectHosts`**：其规范压缩形式中的裸地址，例如 `"::1"`

代理把每个 `injectHosts` 条目与连接的裸目标地址匹配，忽略端口，因此带方括号、带 zone ID 或压缩方式不同的写法永远不会匹配。`claude doctor` 会用警告 `Sandbox credential injectHosts entries can never match their destination` 标出永远无法匹配的条目。该检查需要 Claude Code v2.1.229 或更高版本。

#### 重新签名 AWS 请求

AWS 请求携带基于请求内容的 SigV4 签名，因此要把 `AWS_ACCESS_KEY_ID` 和 `AWS_SECRET_ACCESS_KEY` 成对掩码。代理通过访问密钥的[哨兵值](#mask-credentials)识别 SigV4 请求。用真实值重新签名请求需要 Claude Code v2.1.221 或更高版本。如果只掩码密钥，请求就会用代理无法识别的占位值签名，从而在 AWS 端失败。

当你掩码它们的完整值时，Claude Code 会自动把常规的 `AWS_ACCESS_KEY_ID`、`AWS_SECRET_ACCESS_KEY` 和 `AWS_SESSION_TOKEN` 变量关联为一个凭据。如果你的 AWS 凭据放在其他名称的变量中，请用 [`credentials.awsPairs`](https://code.claude.com/docs/en/settings-reference#sandbox-credentials-awspairs) 把它们分组，这需要 Claude Code v2.1.224 或更高版本。

流式上传、预签名 URL 和 SigV4A 请求携带代理无法重新计算的签名。当这些请求之一用被掩码配对的占位值签名时，代理会让它失败，而不是转发一个损坏的签名。用未掩码凭据签名的请求不受影响。使用 [`credentials.sigv4`](https://code.claude.com/docs/en/settings-reference#sandbox-credentials-sigv4)（需要 Claude Code v2.1.224 或更高版本）可以改为转发这类请求形式。AWS 仍会拒绝该请求，因此调用工具收到的是 AWS 自己的拒绝响应，而不是代理的错误。

#### 掩码凭据文件

要对凭据文件做掩码，请在其 `credentials.files` 条目上设置 `"mode": "mask"`。掩码文件需要 Claude Code v2.1.221 或更高版本。沙箱化的命令看到什么取决于平台：

* **Linux 和 WSL2**：沙箱化的命令读取该文件的[哨兵值](#mask-credentials)副本，代理在出站请求中替换为真实值。
* **macOS**：沙箱化的命令完全无法读取该文件。Claude Code 不构建哨兵值副本，因此用该文件认证的工具在沙箱内无法工作，效果与 `deny` 相同。即使你[禁用文件系统隔离](#disable-filesystem-isolation)，该读取阻止仍然有效。

下面的示例掩码存放在 `~/.config/gh/hosts.yml` 中的 GitHub token。`extract` 模式标出文件的哪部分是机密，因此在 Linux 和 WSL2 上 `gh` 仍能解析其配置的其余部分：

```json
{
  "sandbox": {
    "enabled": true,
    "network": {
      "tlsTerminate": {},
      "allowedDomains": ["*.github.com"]
    },
    "credentials": {
      "files": [
        {
          "path": "~/.config/gh/hosts.yml",
          "mode": "mask",
          "extract": "oauth_token:\\s*(\\S+)",
          "injectHosts": ["api.github.com"]
        }
      ]
    }
  }
}
```

要确认掩码已生效，让 Claude 在沙箱化命令中运行 `cat ~/.config/gh/hosts.yml`。在 Linux 和 WSL2 上，输出在 token 的位置显示哨兵值，在 macOS 上读取失败。

没有 `extract` 或 `decode` 时，Claude Code 会用单个哨兵值替换整个文件，这适合只含一个裸机密值的文件。使用 [`extract`、`decode`、`maskClaims`、`onExtractNoMatch` 和 `maskDuplicates` 字段](https://code.claude.com/docs/en/settings-reference#sandbox-credentials-files)来控制部分掩码，以及模式匹配不到任何内容时的行为。

> [!WARNING]
>
> 当匹配找不到要掩码的内容时，默认的 `onExtractNoMatch` 值 `warn` 会跳过该条目，于是沙箱化的命令可以读到未掩码的真实文件。在 macOS 上，只要文件系统隔离开启，Claude Code 就会在运行模式之前把 `mask` 条目当作 `deny` 应用，因此无匹配的结果只有在[文件系统隔离关闭](#disable-filesystem-isolation)时才在那里生效。默认值适合可能合法缺失的凭据。如果机密可能存在但模式可能漏掉它，请使用 [`deny`](https://code.claude.com/docs/en/settings-reference#mask-fields-for-files)。

`mask` 只作用于单个文件，因此要逐个列出每个凭据文件。对于无法安全掩码的 `mask` 条目，Claude Code 会回退为 `deny`：目录路径、glob 模式、大于 8 MiB 的文件，或非 UTF-8 文本的文件。

## 沙箱如何工作

### 文件系统隔离

沙箱化的 Bash 工具把文件系统访问限制在特定目录内：

* **默认写行为**：对当前工作目录及其子目录、用 `--add-dir`、`/add-dir` 或 [`permissions.additionalDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-additionaldirectories) 添加的任何目录，以及 `$TMPDIR` 指向的每用户临时目录的读写访问
* **默认读行为**：对整台计算机的读访问，某些被拒目录除外。该默认值仍允许读取凭据文件，所以要[保护你不希望命令读取的凭据](#protect-credentials)。
* **读取阻止**：开启 [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories) 后，沙箱化的命令还会失去对主目录和其他存放用户文件的目录的读访问，[该阻止下的沙箱化命令](https://code.claude.com/docs/en/settings-reference.md#sandboxed-commands-under-the-block)列出的路径除外。那一节还说明了这部分阻止在何时不适用。
* **Git 工作树**：当工作目录是[链接的 git 工作树](https://code.claude.com/docs/en/worktrees.md)时，沙箱还允许写入主仓库共享的 `.git` 目录，以便 `git commit` 这类命令更新引用和索引。对该目录内 `hooks/` 和 `config` 的写入仍被拒绝。

要完全跳过文件系统隔离而保留网络隔离，请设置 [`sandbox.filesystem.disabled`](#disable-filesystem-isolation)。

### 受保护路径

在沙箱化命令可以写入的目录内，沙箱仍拒绝写入 Claude Code 从中加载配置和代码的文件。能编辑这些文件的命令可以给自己授予权限，或添加一个由 Claude Code 在沙箱之外运行的 hook 或 MCP 服务器。权限系统有自己的[受保护路径](https://code.claude.com/docs/en/permission-modes.md#protected-paths)，它控制 Claude Code 在工具运行前批准什么；沙箱的列表则作用于已经在运行的命令。它覆盖四组路径：

* **在你的工作目录及其上级目录中**：`.claude` 设置文件，`.claude/skills`、`.claude/agents`、`.claude/commands` 和 `.claude/hooks` 目录，`.mcp.json`，以及 Claude Code 自行运行的文件，例如 `.claude/workflows` 和 `.claude/scheduled_tasks.json`
* **仅在你的工作目录中**：`.bashrc` 和 `.zshrc` 这类 shell 启动文件、`.gitconfig`、`.vscode` 和 `.idea` 目录，以及 `.git` 内的 `hooks` 和 `config`
* **会把你的工作目录变成裸 git 仓库的文件**：顶层的 `HEAD`、`objects` 和 `refs`，以及当 `HEAD` 文件或符号链接就在旁边时那里已有的 `config` 和 `hooks` 条目。名为 `config` 的文件即使没有 `HEAD` 也被拒绝。[之后出现的 `HEAD`、`objects` 或 `refs` 可能被删除](#when-the-sandbox-deletes-head-objects-or-refs)。在 Linux 和 WSL2 上，沙箱化的命令可以在不存在时创建一个。
* **在 `~/.claude` 或 `CLAUDE_CONFIG_DIR` 指向的目录中**：其中的大部分内容，加上 `~/.claude.json` 和 `.credentials.json` 凭据存储

如果会话期间在某个受保护设置文件的路径上出现符号链接，沙箱也会拒绝写入它指向的文件，从下一条命令开始生效。

如果你添加的 `allowWrite` 条目或 `Edit` 允许规则覆盖了这些路径之一，保护仍然有效。要关闭该保护，请设置 [`filesystem.disabled`](#disable-filesystem-isolation)，这同时也会关闭文件系统隔离的其余部分。

> [!WARNING]
>
> 如果你在 Linux 或 WSL2 上把 [`allowNestedUserNamespaces`](https://code.claude.com/docs/en/settings-reference#sandbox-allownestedusernamespaces) 设为 `true`，不要依赖受保护路径：沙箱化命令中的代码可能最终在沙箱之外运行。

要查看这些路径在你这台机器上解析后的多数结果，请运行 `/sandbox` 并打开 **Config** 标签页，它会把它们与你自己 `denyWrite` 条目混在一起列出。

如果 `git merge` 或 `git checkout` 在其中某个路径上以 `unable to unlink old` 失败，见[某条 git 命令以 `unable to unlink old` 失败](#a-git-command-fails-with-unable-to-unlink-old)。

#### 当沙箱删除 `HEAD`、`objects` 或 `refs` 时

沙箱化的命令结束后，你工作目录中较新的顶层 `HEAD`、`objects` 或 `refs` 条目会被删除，除非它是带内容的文件夹。较新指的是沙箱上次构建其配置时该条目还不存在：会话开始时，或在 [`/cd`](https://code.claude.com/docs/en/commands) 这类改动之后。

如果沙箱上次构建配置时存在 `HEAD` 文件或符号链接，则较新的 `objects` 或 `refs` 文件夹会被改名为 `<name>.claude-sandbox-quarantine-<hex>`，内容保持完好。要保留文件夹或恢复被改名的文件夹，见[名为 `objects` 或 `refs` 的文件夹在命令后消失](#a-folder-named-objects-or-refs-disappears-after-a-command)。

#### 经过符号链接的被拒路径

在 macOS 上，当被拒路径经过符号链接时（例如 `~/.claude` 是指向某个 dotfiles 仓库的链接），沙箱也会拒绝该路径的真实位置。这覆盖沙箱自身的拒绝，以及你字面写出的 `denyWrite` 和 `denyRead` 条目。

包含 `*`、`?` 或 `[` 的 `denyWrite` 条目也被覆盖：当这些字符中第一个字符之前的文件夹是符号链接时同样如此。例如，`~/.claude/*.json` 在 `~/.claude` 的真实位置下也被拒绝。

### 网络隔离

沙箱化的命令没有直通网络的路由：

* **Linux 和 WSL2**：命令在独立的网络命名空间中运行，与你的网络没有连接
* **macOS**：Seatbelt 沙箱框架默认阻止除通往沙箱代理之外的一切连接

Claude Code 在你机器上、沙箱之外运行沙箱代理，并通过 `HTTP_PROXY`、`HTTPS_PROXY`、`ALL_PROXY` 及相关环境变量把命令指向它。代理会用你的允许和拒绝域名检查每个连接的主机名。

工具能触达什么取决于它是否使用代理：

* **读取代理变量的工具**：`curl`、`npm`、通过 HTTPS 的 `git` 及类似工具，在其主机被允许后即可连接。不带端口的 `allowedDomains` 条目允许该主机上的所有端口
* **忽略代理变量的工具**：普通 `ssh`、多数数据库驱动及类似工具无法连接，即使主机已被允许。见[数据库客户端或其他非 HTTP 工具无法触达已允许的主机](#a-database-client-or-other-non-http-tool-fails-to-reach-an-allowed-host)
* **任何非 TCP 的流量**：UDP、基于 QUIC 的 HTTP/3，以及 `ping` 这类 ICMP 工具都无法离开沙箱

以下设置和行为控制代理允许哪些主机：

* **域名限制**：你允许的域名初始为空。[允许域名之外的主机](#hosts-outside-your-allowed-domains)说明某条命令第一次需要新域名时会发生什么。
* **批准选择**：如果提示时你选择 Yes，Claude Code 会在当前会话余下时间内允许该主机。如果选择「Yes, and don't ask again」，Claude Code 会把一条 `WebFetch(domain:...)` 允许规则保存到你的[本地设置](https://code.claude.com/docs/en/permissions.md#permission-system)，使该主机在以后的会话中保持允许。当沙箱是[管理员强制要求](#repository-settings-under-an-admin-required-sandbox)时，Claude Code 把该规则保存到你的用户设置，在那里它适用于每个项目。
* **预允许的域名**：用 [`allowedDomains`](https://code.claude.com/docs/en/settings-reference#sandbox-network-alloweddomains)预允许域名，从而完全避免提示。Claude Code 也会预允许来自 `WebFetch(domain:...)` 允许规则的域名，如[权限规则](#permission-rules)所述。
* **严格允许列表**：如果你在用户、托管或 CLI `--settings` 设置中把 [`strictAllowlist`](https://code.claude.com/docs/en/settings-reference#sandbox-network-strictallowlist) 设为 `true`，Claude Code 会拒绝沙箱化命令访问允许列表之外的任何主机，而不是提示。允许列表是 `allowedDomains` 再加上 `WebFetch(domain:...)` 允许规则中的域名；当设置了 `allowManagedDomainsOnly` 时，则只有托管设置中的条目。[无需管理员强制沙箱即生效的锁定](#locks-that-apply-without-an-admin-required-sandbox)说明了仓库的条目。Claude Code 只对沙箱化命令执行这一项；`WebFetch` 这类进程内工具仍遵循它们的[权限规则](#permission-rules)。在仓库的 `.claude/settings.json` 或 `.claude/settings.local.json` 中设置它没有效果。需要 Claude Code v2.1.219 或更高版本。
* **托管锁定**：如果在托管设置中设置了 [`allowManagedDomainsOnly`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowmanageddomainsonly)，未允许的域名会被自动阻止而不是提示，且只认可托管设置中 `allowedDomains` 和 `WebFetch(domain:...)` 允许规则。
* **企业代理**：当你的网络要求出站流量经过企业代理时，按[代理配置](https://code.claude.com/docs/en/network-config.md#proxy-configuration)所述，在设置的 `env` 块中设置 `HTTPS_PROXY`、`HTTP_PROXY` 和 `NO_PROXY`（这样[后台 agent](https://code.claude.com/docs/en/network-config.md#set-network-variables-in-settings-not-the-shell)也能拿到它们），或在你启动 Claude Code 的环境中设置。Claude Code 执行域名允许列表，然后把允许的连接通过该上游代理隧道转发。`http://` 和 `https://` 代理 URL 都可用，需要时可在 URL 中带基本认证。

在 `WebFetch(domain:...)` 规则中，沙箱认可两种通配符形式：开头的 `*.`，例如 `*.example.com`，以及裸 `*`。裸 `*` 形式需要 Claude Code v2.1.186 或更高版本。其他位置的通配符，例如 `WebFetch(domain:example.*)`，仍能匹配抓取，但对沙箱化命令没有效果。

> [!NOTE]
>
> 内置代理根据请求的主机名执行允许列表，且默认不终止或检查 TLS 流量。实验性的 [`network.tlsTerminate`](https://code.claude.com/docs/en/settings-reference#sandbox-network-tlsterminate) 设置让内置代理自行终止 TLS，[`mask` 凭据条目](#mask-credentials)需要它。默认做法的影响见[安全限制](#security-limitations)；如果你的威胁模型要求 TLS 检查，见[自定义代理配置](#custom-proxy-configuration)。

#### 允许域名之外的主机

当沙箱化的命令连接到不在你允许域名中的主机时，命令留在沙箱内等待决定。在交互式终端会话中，决定取决于你的权限模式：

| 权限模式 | 连接会发生什么 |
| :- | :- |
| `bypassPermissions` 模式，以及[可用绕过权限](https://code.claude.com/docs/en/permission-modes.md#skip-all-checks-with-bypasspermissions-mode)的计划模式 | 不加提示直接允许 |
| Manual 模式、`acceptEdits` 模式，以及其他情况下的计划模式 | 你会看到提示 |
| 自动模式 | 拒绝，除非命令[列出了该主机](#per-command-allowed-domains-in-auto-mode)且分类器批准了该列表 |
| `dontAsk` 模式 | 拒绝 |

开启 [`strictAllowlist`](https://code.claude.com/docs/en/settings-reference#sandbox-network-strictallowlist) 或 [`allowManagedDomainsOnly`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowmanageddomainsonly) 后，内置沙箱代理在每种权限模式下都会拒绝该连接。在 `bypassPermissions` 模式下，允许域名之外的主机默认被允许，除非其中一项已开启。[不加沙箱的重试出口](#the-unsandboxed-retry-escape-hatch)说明了该模式下命令何时可以离开沙箱。连接到 [`deniedDomains`](https://code.claude.com/docs/en/settings-reference#sandbox-network-denieddomains) 中主机的连接在每种权限模式下也被拒绝。

#### 解析到本地地址的主机名

主机名通过允许列表后，沙箱代理会解析它，并在该名称只解析到本地地址时拒绝连接。本地地址包括 `127.0.0.1` 这类回环地址、`169.254.169.254` 云元数据端点这类链路本地地址，以及分配给你自己机器的地址。`localhost` 和 `*.localhost` 允许解析到回环。

解析到 `10.0.0.0/8` 这类私有网段的已允许内网主机名可以连接。要让某个名称解析到被拒地址，请把该 IP 地址加入 `allowedDomains`，例如 `"127.0.0.1:8080"`。

该检查针对主机名。你允许的域名和权限模式决定到某个 IP 地址的连接。对于经上游企业代理发送的连接，代理也会跳过该检查，因为由那个代理解析名称。

#### 自动模式下按命令允许域名

在开启沙箱的[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下，Claude 把命令需要的主机标在命令本身上，而不是为每个连接触发一次网络批准。在沙箱中运行的每条 Bash、PowerShell 或 [Monitor](https://code.claude.com/docs/en/tools-reference.md#monitor-tool) 命令都可以携带一份沙箱允许列表之外的主机列表：域名如 `registry.npmjs.org`、通配符如 `*.pythonhosted.org`，或 IP 地址，每个可带可选的 `:port`。分类器会连同命令一起审查这些主机。需要 Claude Code v2.1.271 或更高版本。

获批的列表只为那一条命令、在其运行期间开放这些主机。不会向会话的已允许主机或你的设置添加任何内容；下一条命令列出自己的主机。

携带主机的命令会交给分类器，而不是由权限规则或沙箱的[自动放行模式](#sandbox-modes)批准。如果有[询问规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)强制对该命令提示，终端中的权限对话框会在旁边列出这些主机，在那里批准即覆盖两者。

按命令列表只放宽沙箱默认拒绝的内容。[`deniedDomains`](https://code.claude.com/docs/en/settings-reference#sandbox-network-denieddomains) 条目仍然阻止。当 [`strictAllowlist`](https://code.claude.com/docs/en/settings-reference#sandbox-network-strictallowlist) 或 [`allowManagedDomainsOnly`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowmanageddomainsonly) 锁定允许列表时，Claude Code 拒绝按命令列表。

在按命令列表生效期间，Claude Code 不带提示、不经分类器检查就拒绝连接到没有获批命令列出的主机。拒绝会在命令结果中指明该主机，Claude 随后带上该主机重新运行命令。

#### 域名列表中的 IPv6 地址

要在 `allowedDomains`、`deniedDomains` 或 `WebFetch(domain:...)` 规则中匹配 IPv6 地址，请把地址写在方括号中：`"[::1]"` 匹配该地址的所有端口，`"[::1]:443"` 只匹配 443 端口。带方括号的形式需要 Claude Code v2.1.229 或更高版本。

像 `::1:443` 这样不带方括号的条目在「地址」和「地址加端口」之间是有歧义的：

* **拒绝列表**：Claude Code 会拒绝该条目能解析成的所有读法，因此无论你想表达哪种读法都会被阻止。对于没有任何可解析读法的条目，Claude Code 不阻止任何东西
* **允许列表**：Claude Code 绝不会允许超出你所写的内容。当歧义条目按「主机加端口」读法能干净解析时，它会改写成该读法，也可能完全丢弃该条目，而不是放宽允许列表

要找出有歧义的条目，请在终端中运行 `claude doctor`，查找 `Sandbox network domain entries have unreliable spellings` 警告。把每个有歧义的条目改写成带方括号的形式。

#### 代理变量中的用户名和密码

如果命令的 `HTTPS_PROXY` 或其他代理 URL 包含用户名和密码，请检查用户名和主机：

* **主机为 `127.0.0.1` 或 `localhost`，用户名为 `srt` 或以 `srt.` 开头**：把它视为内置沙箱代理自己的登录，它不是你的凭据之一
* **任何其他用户名或主机**：把它视为你自己的凭据之一

### OS 级强制执行

沙箱化的 Bash 工具使用操作系统安全原语：

* **macOS**：用 Seatbelt 执行沙箱
* **Linux**：用 [bubblewrap](https://github.com/containers/bubblewrap) 做隔离
* **WSL2**：用 bubblewrap，与 Linux 相同

你也可以单独运行 [`@anthropic-ai/sandbox-runtime`](https://github.com/anthropics/sandbox-runtime) 包来包裹 Claude Code 进程。见[沙箱运行时](https://code.claude.com/docs/en/sandbox-environments.md#sandbox-runtime)。

## 沙箱与权限、权限模式的关系

沙箱、[权限规则](https://code.claude.com/docs/en/permissions.md)和[权限模式](https://code.claude.com/docs/en/permission-modes.md)是互补的层次。下面各节介绍沙箱与每一层的交互。

### 权限规则

权限规则和沙箱控制不同的东西：

* **权限规则**控制 Claude Code 可以使用哪些工具，在工具运行前评估。它们适用于 Bash、Read、Edit、WebFetch、MCP 及其他工具。只要还有其他工具存在，拒绝或询问规则就无法阻止 [`EndConversation`](https://code.claude.com/docs/en/tools-reference#endconversation-tool-behavior)。
* **沙箱**提供操作系统层面的强制，在文件系统和网络层面限制 shell 命令可以访问什么。它适用于 Bash、PowerShell 和 [Monitor](https://code.claude.com/docs/en/tools-reference.md#monitor-tool) 工具命令及其子进程。

这两层在执行方式上也不同。Claude Code 在命令运行前根据命令字符串做出权限决定，在自动模式下还依据一个单独分类器对该命令是否安全的判断。操作系统对运行中的进程执行沙箱边界，因此无论模型选择运行什么，甚至某条被允许的命令做得比其名称所示更多，边界都保持有效。

文件系统和网络限制通过沙箱设置和权限规则两方面配置：

| 设置或规则 | 作用 |
| :- | :- |
| `sandbox.filesystem.allowWrite` | 授予子进程对工作目录之外路径的写访问 |
| `sandbox.filesystem.denyWrite` 和 `sandbox.filesystem.denyRead` | 阻止子进程访问特定路径 |
| `sandbox.filesystem.allowRead` | 在被 `denyRead` 拒绝的区域内重新允许读取特定路径 |
| [`sandbox.filesystem.disabled`](#disable-filesystem-isolation) | 完全关闭文件系统层，同时保留网络隔离 |
| `Edit` 允许规则 | 授予对特定路径的写访问，方式与 `sandbox.filesystem.allowWrite` 相同 |
| `Read` 和 `Edit` 拒绝规则 | 阻止访问特定文件或目录 |
| `WebFetch(domain:...)` 允许和拒绝规则 | 控制域名访问 |
| 沙箱 `allowedDomains` | 为沙箱化命令预允许域名 |
| 沙箱 `deniedDomains` | 阻止特定域名，即使更宽的 `allowedDomains` 通配符本来会允许它们 |

来自沙箱设置和权限规则的路径与域名都会合并进最终的沙箱配置。

[claude-code 仓库的 examples 目录](https://github.com/anthropics/claude-code/tree/main/examples/settings)包含常见部署场景的起步设置配置，其中也有专门针对沙箱的示例。可以把它们当作起点，按你的需要调整。

### 权限模式

`/sandbox` 不是[权限模式](https://code.claude.com/docs/en/permission-modes.md)。权限模式决定工具调用是否运行、是否先提示你，而沙箱限制 Bash 命令在运行后可以访问什么。两者在控制的内容和替代逐动作提示的东西上不同：

| | 控制什么 | 什么替代提示 |
| :- | :- | :- |
| `/sandbox` | Bash 命令运行后可以访问什么 | 沙箱边界本身，在[自动放行模式](#sandbox-modes)下 |
| [自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode) | 每次工具调用是否运行 | 审查动作的分类器 |
| `--dangerously-skip-permissions` | 每次工具调用是否运行 | 无。[受保护路径](https://code.claude.com/docs/en/permission-modes.md#protected-paths)检查也会被跳过；[没有任何模式会自动批准的操作](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)仍然适用 |

沙箱的[自动放行模式](#sandbox-modes)与[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)是分开的：自动放行批准 Bash 命令，是因为沙箱边界把命令限制住；自动模式则用分类器审查动作。两者独立运作，可以组合使用，例外见[沙箱模式](#sandbox-modes)。要为无人值守的运行选择隔离边界，见[沙箱环境](https://code.claude.com/docs/en/sandbox-environments.md#how-isolation-relates-to-permission-modes)。常见权限模式与沙箱搭配及各自启动标志的表格，见[常见配置](https://code.claude.com/docs/en/permission-modes.md#common-setups)。

## 为你的组织配置沙箱

管理员可以为每位用户强制要求沙箱、防止开发者放宽策略，并让沙箱流量经过企业代理。

### 用托管设置强制启用沙箱

要为每位开发者强制要求沙箱，请通过[托管设置](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)下发 `sandbox` 键，可以是由 MDM 管理的文件，也可以是通过 claude.ai 上的[服务端管理的设置](https://code.claude.com/docs/en/server-managed-settings.md)。

下面的托管设置配置启用沙箱、在平台不支持或缺少依赖时拒绝启动 Claude Code，并阻止模型在沙箱之外重试命令：

```json
{
  "sandbox": {
    "enabled": true,
    "failIfUnavailable": true,
    "allowUnsandboxedCommands": false
  }
}
```

`enabled` 之外的两个键控制沙箱无法运行命令时的行为：

* **`failIfUnavailable`**：当平台不支持沙箱，或启动时的依赖检查失败时，Claude Code 拒绝启动，而不是退回到不加沙箱的执行。在 Anthropic 托管的环境中，会话仍可启动
* **`allowUnsandboxedCommands: false`**：Claude Code 忽略 `dangerouslyDisableSandbox` 出口，因此当命令在沙箱下失败时，Claude 无法不加沙箱地重试它

可以考虑在上面这些之外再加几项：

* 为任何组织批准、必须不加隔离运行的工具添加 `excludedCommands`，因为这份配置[会阻止仓库的设置把命令移出沙箱](#repository-settings-under-an-admin-required-sandbox)
* 为 `~/.aws` 和 `~/.ssh` 这类凭据目录以及机密环境变量添加 [`sandbox.credentials`](#protect-credentials) 条目，因为默认读取策略仍然允许它们

这份配置会沙箱化 Claude 运行的命令。开发者仍然可以在 [`!` shell 模式提示符](https://code.claude.com/docs/en/interactive-mode#shell-mode-with-prefix)下输入命令，在沙箱之外运行它，拥有他们在 Claude Code 之外的任何终端里本就有的同等访问权。关于输入的命令会受沙箱约束的会话，见[严格沙箱模式](#turn-off-the-retry-with-strict-sandbox-mode)。

沙箱不在原生 Windows 上运行，所以在设置了 `failIfUnavailable` 时，Claude Code 在那些机器上启动时就会退出。如果你的设备群包含 Windows 主机，你可以：

* **按操作系统下发配置**：通过 MDM 或作为[托管设置文件](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)只部署到 macOS 和 Linux 机器上。[服务端管理的设置](https://code.claude.com/docs/en/server-managed-settings.md#give-groups-different-settings)跟随成员，而不是设备。
* **把 Windows 用户迁到受支持的环境**：让他们在 WSL2 或容器中运行 Claude Code

### 防止开发者放宽策略

当托管设置设置了 `enabled` 或 `failIfUnavailable` 这类布尔键时，Claude Code 使用托管值，忽略开发者在本地设置的一切。对于 `allowRead` 这类数组键，Claude Code 会合并会话加载的各作用域中的条目，因此开发者可以追加条目来放宽策略，除非某个锁定覆盖了该键。

除非托管设置指定，开发者的用户设置或 `--settings` 可以开启下列键。仓库的 `.claude/settings.json` 也可以，除非沙箱是[管理员强制要求](#repository-settings-under-an-admin-required-sandbox)。每一项都会削弱沙箱，所以如果你不希望它被使用，请在托管设置中把它设为 `false`：

* [`enableWeakerNestedSandbox`](https://code.claude.com/docs/en/settings-reference#sandbox-enableweakernestedsandbox)
* [`enableWeakerNetworkIsolation`](https://code.claude.com/docs/en/settings-reference#sandbox-enableweakernetworkisolation)
* [`network.allowAllUnixSockets`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowallunixsockets)
* [`network.allowLocalBinding`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowlocalbinding)
* [`allowAppleEvents`](https://code.claude.com/docs/en/settings-reference#sandbox-allowappleevents)，仓库无法开启它
* [`allowNestedUserNamespaces`](https://code.claude.com/docs/en/settings-reference#sandbox-allownestedusernamespaces)，仓库无法开启它

在托管设置中把 `allowManagedReadPathsOnly` 设为 `true`，只认可托管设置中的 `allowRead` 条目。要用同样方式把网络域名锁定为托管值，请设置 [`allowManagedDomainsOnly`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowmanageddomainsonly)。开启 `allowManagedDomainsOnly` 后，只有托管设置可以设置[代理端口](#custom-proxy-configuration)。

当托管设置对 `sandbox.filesystem` 做了配置，或列出任何带 `"mode": "deny"` 的 `sandbox.credentials.files` 条目时，只有托管设置可以设置 [`filesystem.disabled`](#disable-filesystem-isolation)，因此开发者无法用该键关闭文件系统隔离。[有效的](https://code.claude.com/docs/en/settings-reference.md#invalid-credential-entries-in-managed-settings) `mask` 条目不会锁定该键。见[哪些设置可以禁用它](#which-settings-can-disable-it)。

#### 管理员强制沙箱下的仓库设置

在以下设置之一生效期间，沙箱是管理员强制要求：

* 在托管设置中把 [`allowUnsandboxedCommands`](https://code.claude.com/docs/en/settings-reference#sandbox-allowunsandboxedcommands) 设为 `false`，或用 `--settings` 标志设置（除非托管设置把它设为 `true`）
* 在托管设置中把 [`allowManagedDomainsOnly`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowmanageddomainsonly) 设为 `true`

这些设置不会开启沙箱，所以还要设置 `enabled`。

当沙箱是管理员强制要求时，Claude Code 只从托管设置、`--settings` 标志和每位开发者的 `~/.claude/settings.json` 中获取放宽沙箱的设置。它会忽略仓库 `.claude/settings.json` 和 `.claude/settings.local.json` 中的这些设置：

| 仓库设置 | Claude Code 忽略什么 |
| :- | :- |
| `excludedCommands`、`ignoreViolations`、`network.allowedDomains`、`network.allowUnixSockets`、`network.allowMachLookup`、`network.httpProxyPort`、`network.socksProxyPort` | 每一个条目 |
| `filesystem.allowWrite`、`Edit(...)` 允许规则、`permissions.additionalDirectories` | 每个条目给沙箱化命令的写访问。Claude 的文件工具仍遵循 `Edit(...)` 规则和附加目录 |
| `WebFetch(domain:...)` 允许规则 | 每条规则加入沙箱允许列表的主机。WebFetch 工具仍遵循该规则 |
| `enableWeakerNestedSandbox`、`enableWeakerNetworkIsolation`、`network.allowAllUnixSockets`、`network.allowLocalBinding` | `true`。`false` 仍然生效 |
| `enabled`、`failIfUnavailable` | `false`，当开发者的 `~/.claude/settings.json` 设为 `true` 时 |
| `filesystem.allowRead` | 位于托管设置、`--settings` 或用户设置拒绝读取的路径上或之下的条目，或可能匹配到其中之一的 glob |

沙箱为管理员强制要求时，以下设置仍有效：

* **在仓库文件中**：拒绝条目和 `autoAllowBashIfSandboxed` 的值。在托管设置中设置该键，可防止仓库改动它
* **在开发者自己的设置中**：表中的设置仍从 `~/.claude/settings.json` 或 `--settings` 生效，除非 `allowManagedDomainsOnly` 这类仅托管锁定覆盖了它们。其中多数（例如 `excludedCommands` 和 `filesystem.allowWrite`）没有仅托管锁定

[用托管设置强制启用沙箱](#enforce-sandboxing-with-managed-settings)下的配置会让沙箱成为管理员强制要求。请把获批准工具所需的 `excludedCommands`、`allowWrite` 和套接字条目加到托管设置中，因为仓库无法提供它们。

需要 Claude Code v2.1.285 或更高版本。在 v2.1.282 到 v2.1.284 之间，同样的设置会让 Claude Code 忽略仓库的 `excludedCommands` 条目。

#### 无需管理员强制沙箱即生效的锁定

有些设置会让 Claude Code 忽略仓库中直接覆盖某项限制的键，即使沙箱不是管理员强制要求。只有在它所在行的文件里设置时，每项才有该效果，且仓库的其他沙箱设置仍有效。需要 Claude Code v2.1.285 或更高版本。

| 设置 | 在哪里设置 | Claude Code 忽略仓库设置中的什么 |
| :- | :- | :- |
| `network.deniedDomains` 或 `WebFetch(domain:...)` 拒绝规则 | 托管设置、`--settings` | `httpProxyPort` 和 `socksProxyPort` |
| `network.strictAllowlist` | 托管设置、`--settings`、用户设置 | 代理端口、`allowedDomains` 和 `WebFetch(domain:...)` 允许规则 |
| `filesystem.denyRead`、`Read(...)` 拒绝规则或 `credentials.files` 条目 | 托管设置、`--settings` | 位于托管设置、`--settings` 或用户设置拒绝读取的路径上或之下的 `allowRead`、`allowWrite`、`Edit(...)` 允许或 `additionalDirectories` 条目，或可能匹配到其中之一的 glob |

这些锁定改变沙箱化命令可以触达什么。WebFetch 工具和 Claude 的文件工具仍遵循仓库的规则和附加目录。

### 自定义代理配置

要用你自己的工具检查、过滤或记录沙箱流量，请用你在同一台机器上运行的代理替换内置沙箱代理。

要让沙箱流量经过你网络中其他位置的企业代理，请改为设置 `HTTPS_PROXY`，如[网络隔离](#network-isolation)下的 **Corporate proxy** 条目所述。这样 Claude Code 的允许列表仍然生效。

要把沙箱化命令指向你的代理，请在[沙箱设置](https://code.claude.com/docs/en/settings-reference.md#sandbox-settings)中设置它监听的 localhost 端口：

```json
{
  "sandbox": {
    "network": {
      "httpProxyPort": 8080,
      "socksProxyPort": 8081
    }
  }
}
```

如果你设置了端口，同时也设置了 `HTTPS_PROXY` 或 `HTTP_PROXY`，Claude Code 不会把沙箱化命令发送到你代理的内容再转发给这些变量指定的代理。要触达企业代理，请配置你自己的代理转发到它。

哪些文件可以设置端口取决于你的其他沙箱设置。以第一个匹配的情况为准：

* **`allowManagedDomainsOnly` 开启**：只有托管设置
* **沙箱是[管理员强制要求](#repository-settings-under-an-admin-required-sandbox)，或某个[更窄的网络锁定](#locks-that-apply-without-an-admin-required-sandbox)适用**：托管设置、`--settings` 和用户设置
* **其他情况**：任何设置文件

Claude Code 会忽略在别处设置的端口。在 v2.1.285 之前，任何设置文件都可以设置端口。

> [!WARNING]
>
> 一旦任一端口生效，你的代理就要负责过滤发送给它的一切。Claude Code 自己的网络控制（如 `allowedDomains`、`deniedDomains`、`strictAllowlist`、批准提示和[本地地址检查](#hostnames-that-resolve-to-local-addresses)）就不再适用于那些流量。沙箱化的命令可以连接任一代理，所以如果你只设置一个端口，另一个代理上 Claude Code 的域名列表不会限制命令经由你的代理触达什么。

## 故障排查

有些命令在沙箱内失败，但在沙箱外正常。请找出与你遇到的症状或错误消息相符的小节。

如果你组织的沙箱是[管理员强制要求](#repository-settings-under-an-admin-required-sandbox)，Claude Code 会忽略项目设置文件中这些修复所指的设置，所以请把它们保存在 `~/.claude/settings.json` 中，在那里它们适用于每个项目。如果某个修复仍无效果，你组织的托管设置可能设置了该键。

添加 `excludedCommands` 模式的修复会把匹配该模式的命令移出沙箱。见[被排除的命令能做什么](#run-commands-outside-the-sandbox-with-excludedcommands)。

### 命令以「主机不允许」错误失败

许多 CLI 工具需要触达特定主机。在提示时批准该主机，或把它加入 [`allowedDomains`](https://code.claude.com/docs/en/settings-reference#sandbox-network-alloweddomains)。如果你的组织用 `allowManagedDomainsOnly` 锁定了允许列表，就不会有提示，请让管理员添加该主机。

### `jest` 卡住或失败

`watchman` 与沙箱不兼容。请改为运行 `jest --no-watchman`。

### 基于 Go 的 CLI 在 macOS 上 TLS 验证失败

`gh`、`gcloud` 和 `terraform` 这类工具在 [Seatbelt](#os-level-enforcement) 下可能 TLS 验证失败。要在沙箱之外运行这些工具，请为每个工具向 [`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) 添加一个模式，例如 `gh *`。该工具随后以你的完整权限和它保存的凭据运行。如果你在使用 `httpProxyPort` 搭配 MITM 代理和自定义 CA，请改为把 [`enableWeakerNetworkIsolation`](https://code.claude.com/docs/en/settings-reference#sandbox-enableweakernetworkisolation) 设为 `true`。

### `open`、`osascript` 或基于浏览器的认证流程在 macOS 上以错误 `-600` 失败

沙箱默认阻止 Apple Events。在你用户、托管或 CLI 设置中把 [`allowAppleEvents`](https://code.claude.com/docs/en/settings-reference#sandbox-allowappleevents) 设为 `true` 即可允许它们。Claude Code 忽略项目设置中的这个键。

启用 `allowAppleEvents` 会移除代码执行隔离，因为沙箱化的命令随后可以不询问用户、不加沙箱地启动其他应用，并能向运行中的应用发送 AppleScript 命令（受 macOS 的逐应用自动化同意提示 TCC 约束）。另一种做法是向 [`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) 添加 `open *` 这样的模式。这样每次 `open` 调用都会走权限流程，而 `open` 可以启动任何文件或应用，包括 Claude 写出的文件或应用。

### `docker` 命令失败

`docker` 与沙箱不兼容。请用 `excludedCommands` 模式（例如 `docker compose *`）把需要的 `docker` 命令移出沙箱。[用 `excludedCommands` 在沙箱之外运行命令](#run-commands-outside-the-sandbox-with-excludedcommands)说明了被排除的 `docker` 命令可以触达什么。更窄的模式会把更少的命令移出沙箱。

### Chromium 或无 root 的 Podman 在 Linux 上于沙箱内失败

在 Linux 和 WSL2 上，沙箱中的命令默认不能创建用户命名空间，因此依赖它们的工具会失败：

* Chromium 以 `No usable sandbox!` 退出
* `unshare -U true` 打印 `unshare: unshare failed: Operation not permitted`。开启 [`allowAllUnixSockets`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowallunixsockets) 时，它可能改为打印 `No space left on device`
* 无 root 的 Podman 打印 `cannot clone: Operation not permitted`，或更早地在其某个自有文件夹上以 `read-only file system` 停止

在把 [`CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`](https://code.claude.com/docs/en/env-vars#variables) 设为 `1` 的会话中，请用 `--no-sandbox` 启动 Chromium 或 Electron，并在 Claude Code 之外自行运行任何其他工具。在该会话中，[每条命令都在沙箱内运行](#turn-off-the-retry-with-strict-sandbox-mode)，而下面其他修复所指的设置不起作用。

每种修复只对它点名的工具有效，并且会放弃一些隔离：

* 对于 Chromium 或 Electron，用 `--no-sandbox` 启动浏览器。Claude Code 的沙箱保持不变，但浏览器在运行网页内容时不带自己的沙箱。
* 对于无 root 的 Podman、Buildah，或运行浏览器或 `unshare` 的脚本或测试命令，请向 [`sandbox.excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) 添加一个模式，例如 `podman *`。匹配的命令以你的完整权限在沙箱之外运行，而 Claude 可以先编辑你工作目录中的脚本再运行它。该模式必须匹配 Claude 运行的命令，所以对于浏览器，要匹配测试命令而不是浏览器。
* 要保留 Chromium 或 Electron 自己的沙箱，或运行嵌套的 bubblewrap 或 `unshare`，请在 `~/.claude/settings.json`（而不是项目的 `.claude/settings.json`）中把 [`sandbox.allowNestedUserNamespaces`](https://code.claude.com/docs/en/settings-reference#sandbox-allownestedusernamespaces) 设为 `true`。需要 Claude Code v2.1.305 或更高版本。以 `unshare` 开头的命令无论你列出什么 `excludedCommands` 模式都保持沙箱化，因为 `unshare` 可以启动任何其他程序。仅靠这个设置对无 root 的 Podman 或 Buildah 还不够，沙箱还会以其他方式阻止它们。

> [!WARNING]
>
> 如果把 `allowNestedUserNamespaces` 设为 `true`，你就关闭了一道安全边界：沙箱化命令中的代码可能最终在沙箱之外运行。
>
> 不要依赖沙箱的任何限制（包括[受保护路径](#protected-paths)和 [`credentials.files`](https://code.claude.com/docs/en/settings-reference#sandbox-credentials-files) 条目）来阻止恶意命令。在[自动放行模式](#auto-allow-mode)下，该命令可以不经权限提示就运行。如果你的组织有安全团队，请在开启这个设置前和他们确认。

### `pbcopy`、`xclip` 或 `wl-copy` 不会更新剪贴板

`pbcopy`、`xclip` 和 `wl-copy` 这些剪贴板工具在沙箱内可能无法触达系统剪贴板，此时通过管道传给它们的文本不会到达。

要把 Claude 的输出放到剪贴板，请让 Claude 在回复中打印它，然后运行 [`/copy`](https://code.claude.com/docs/en/commands)。`/copy` 从 Claude Code 进程写入剪贴板，而不是从沙箱化命令写入。

当 Claude 把文本通过管道传给这些工具之一时，把该工具加入 [`excludedCommands`](https://code.claude.com/docs/en/settings-reference#sandbox-excludedcommands) 并不能单独把那次调用移出沙箱。

### 某条 git 命令以 `unable to unlink old` 失败

`git merge`、`git checkout` 及类似命令在需要替换沙箱拒绝写入的文件时，会以 `unable to unlink old` 失败。在 Linux 和 WSL2 上，错误以 `Read-only file system` 结尾。该文件可能位于以下某个位置：

* 在 [受保护路径](#protected-paths)之下，例如 `.claude/skills`
* 在你的某个 `denyWrite` 条目之下
* 在沙箱允许命令写入的目录之外

失败后，Claude 可能[提议在沙箱之外重新运行该命令](#the-unsandboxed-retry-escape-hatch)。批准该重试，或在另一个终端中自己运行这条 git 命令。如果你把 `allowUnsandboxedCommands` 设为 `false`，Claude 就无法提议重试，所以请自己运行该命令。

### 某条 git 命令以 `Unable to create '…/index.lock'` 失败

如果你在仓库的子目录中启动 Claude Code，这个错误可能意味着 `.git` 在[沙箱化命令可以写入的范围](#filesystem-isolation)之外。请改为从仓库根目录启动 Claude Code，或在[链接的工作树](https://code.claude.com/docs/en/worktrees.md)中从该工作树的根目录启动。

### 名为 `objects` 或 `refs` 的文件夹在命令后消失

会话期间出现的顶层 `objects` 或 `refs` 文件夹，可能在[沙箱化命令结束后被改名或删除](#when-the-sandbox-deletes-head-objects-or-refs)。无论它是由命令、Claude 还是你创建的，都一样。

请关闭正在你工作目录中运行的 Claude Code 会话，因为运行中的会话可能再次改名或删除该文件夹。然后在那里查找名为 `<name>.claude-sandbox-quarantine-<hex>` 的条目，例如 `objects.claude-sandbox-quarantine-1a2b3c4d5e6f`，并在开始新会话之前恢复该文件夹：

* **你找到了该条目**：文件夹被改名了，内容完好。把任何顶层 `HEAD` 文件或符号链接移出你的工作目录。然后把该条目改名为 `objects` 或 `refs`。
* **你找不到该条目**：文件夹被删除了，请重新创建它。

要防止新文件夹被改名，请在开始新会话之前把任何顶层 `HEAD` 文件或符号链接移出工作目录。没有 `HEAD` 时，在文件夹里留些内容即可保住它。

在 v2.1.315 之前，文件夹可能连同内容一起被删除。在更早的版本上，请[更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code)。

### Bubblewrap 在容器内启动失败

在非特权容器中，[bubblewrap](#os-level-enforcement) 无法挂载全新的 `/proc` 文件系统，所以沙箱化的命令会以 `bwrap` 错误失败，例如 `Can't mount proc on /newroot/proc: Operation not permitted`。把 [`enableWeakerNestedSandbox`](https://code.claude.com/docs/en/settings-reference#sandbox-enableweakernestedsandbox) 设为 `true`，让沙箱改为绑定挂载容器已有的 `/proc`。只有在外层容器已经提供你所需隔离边界时才使用这个设置，因为该设置会向沙箱化命令暴露那些在全新 `/proc` 挂载下本会隐藏的进程信息。

### Ubuntu 的 AppArmor 限制阻止 bubblewrap

在 Linux 和 WSL2 上，消息 `Ubuntu's AppArmor restriction on user namespaces stops bubblewrap here` 意味着 Ubuntu 的 AppArmor 限制使沙箱无法启动。

要让沙箱启动，请用以下两种方式之一解除该限制：

* 如果 Claude Code 运行的是 `/usr/bin/bwrap`，[为 bubblewrap 添加 AppArmor 配置](#add-an-apparmor-profile-for-bubblewrap)
* 在你的 shell 中运行 `sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0`，这会为机器上的每个程序解除该限制，并持续到重启

然后重启 Claude Code，并[确认沙箱可用](#confirm-commands-run-inside-the-sandbox)。

在你解除限制之前，命令会在常规权限流程下不加沙箱运行；如果 [`sandbox.failIfUnavailable`](https://code.claude.com/docs/en/settings-reference#sandbox-failifunavailable) 为 `true`，Claude Code 则拒绝启动。

### 沙箱化命令以 `bwrap: setting up uid map: Permission denied` 失败

在 Linux 和 WSL2 上，这个错误或 `bwrap: loopback: Failed RTM_NEWADDR: Operation not permitted` 可能意味着 Ubuntu 对用户命名空间的 AppArmor 限制正在阻止 bubblewrap。要检查，请在你的 shell 中运行 `sysctl kernel.apparmor_restrict_unprivileged_userns`：

* `kernel.apparmor_restrict_unprivileged_userns = 1`：限制已开启。如果 Claude Code 运行的是 `/usr/bin/bwrap`，请[添加 AppArmor 配置](#add-an-apparmor-profile-for-bubblewrap)；或运行 `sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0`，这会为每个程序解除限制直到重启。然后重启 Claude Code 并[确认沙箱可用](#confirm-commands-run-inside-the-sandbox)
* 其他任何输出：该限制不是原因。要报告这次失败，请在 Claude Code 提示符下运行 [`/feedback`](https://code.claude.com/docs/en/commands#all-commands)

在 v2.1.310 之前，Claude Code 不在启动时检查这项限制，所以 `/sandbox` 不会报告它。

### 项目中出现了 0 字节的只读文件

在 Linux 和 WSL2 上，沙箱要在一个尚不存在的文件上保持「拒绝写入」，做法是在沙箱化命令运行期间在那里创建一个 0 字节的只读占位文件。沙箱随后会移除该占位文件。

在下列情况下，占位文件可能残留：

* 会话在该清理运行之前被杀掉，例如被 SIGKILL 终止
* 你在一条沙箱化后台命令仍在运行时[把会话移到后台](https://code.claude.com/docs/en/agent-view.md#send-the-session-to-the-background)

在你删除残留的占位文件之前，创建同名文件或文件夹可能失败，即使在之后的会话中也是如此。

要检查残留的占位文件，请在你启动会话的文件夹中于终端里运行 `claude doctor`。要删除它们，请按照 [`Sandbox mask files left behind at write-deny paths`](https://code.claude.com/docs/en/errors#stale-sandbox-mask-files-left-by-a-killed-session) 警告的步骤操作。在 v2.1.257 之前，会话被终止时 Claude Code 也会留下同样的占位文件，并且不会标记出来。

### 开启沙箱后通过 SSH 的 `git` 失败

在 macOS 上，对 SSH 远程执行 `git fetch`、`git pull` 和 `git push` 在沙箱内可能失败，即使主机已被允许。

在 Linux 和 WSL2 上，只要主机被允许它们就能工作。如果连接仍然失败，请检查这些：

* **主机在 22 端口上被允许**：不带端口的 `allowedDomains` 条目，例如 `"git.example.com"`，即可覆盖
* **你的企业代理允许 22 端口**：如果你的网络要求上游代理，连接也会经过它
* **密钥可作为文件读取**：沙箱可能屏蔽 `ssh-agent` 套接字，而针对 `~/.ssh` 的 `denyRead` 或 `credentials` 条目会隐藏你的密钥文件

在 macOS 上，请把远程切换为 HTTPS，这需要使用个人访问令牌等 HTTPS 凭据：

```bash
git remote set-url origin https://git.example.com/example-org/example-repo.git
```

如果你必须保留 SSH 远程，请用 [`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) 把 git 的网络命令移出沙箱：

```json
{
  "sandbox": {
    "excludedCommands": ["git fetch *", "git pull *", "git push *"]
  }
}
```

这些条目匹配 `git push origin main`。加上 `cd`、使用 `git -C` 或含命令替换的调用会保持沙箱化。被排除的 git 命令可以触达任何主机，不只是 `allowedDomains` 中的那些。

普通 `ssh`、`scp` 以及通过 SSH 的 `rsync` 会因[数据库客户端条目](#a-database-client-or-other-non-http-tool-fails-to-reach-an-allowed-host)给出的原因失败。

### 数据库客户端或其他非 HTTP 工具无法触达已允许的主机

忽略代理环境变量的工具无法从沙箱内连接，即使目标是 `allowedDomains` 中的主机。沙箱化的命令[没有直通网络的路由](#network-isolation)，所以自行打开连接的工具会失败。多数数据库驱动、普通 `ssh` 以及使用 UDP 的工具都是如此。

失败看起来像是网络或名称解析错误：

* **macOS**：`Operation not permitted`，或 `Could not resolve host` 这类名称解析错误
* **Linux 和 WSL2**：`Network is unreachable`，或 `Temporary failure in name resolution` 这类名称解析错误

使用代理的工具在其主机未被允许时会以不同方式失败。你会收到网络提示，或者该工具从代理收到 `403` 响应。

要让该工具连接，请用 [`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) 在沙箱之外运行需要它的命令。下面的示例排除一个脚本，并添加一条[询问规则](https://code.claude.com/docs/en/permissions.md)，以便你批准每次运行：

```json
{
  "sandbox": {
    "excludedCommands": ["python scripts/load_orders.py *"]
  },
  "permissions": {
    "ask": ["Bash(python scripts/load_orders.py *)"]
  }
}
```

该脚本以你的完整权限运行，而 Claude 可以编辑你工作目录中的脚本，所以提示出现时请审阅它。

### 命令无法触达 localhost 上的服务器

默认情况下，沙箱化的命令无法直接连接在你机器上、沙箱之外运行的服务器，例如开发服务器或容器中的数据库。你能改变什么取决于平台：

* **macOS**：把 [`network.allowLocalBinding`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowlocalbinding) 设为 `true`。沙箱化的命令随后可以监听网络端口，并连接 localhost 上的任何端口，其中也包括在那里监听的其他所有服务。不需要认证的 localhost 服务（例如调试器）随后可以代表该命令在沙箱之外行动，而监听非回环地址的命令会接受来自其他机器的连接
* **Linux 和 WSL2**：沙箱化命令的 `localhost` 对该命令是私有的。命令可以监听端口，并触达它自己启动的服务器。直接连接 `localhost` 或 `127.0.0.1` 不会触达宿主机上的服务器，`allowLocalBinding` 也没有效果。请用 [`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) 在沙箱之外运行需要宿主机服务器的命令，在那里没有文件系统或网络限制。对于经沙箱代理的连接，见[解析到本地地址的主机名](#hostnames-that-resolve-to-local-addresses)

下面的示例在 macOS 上开启该设置：

```json
{
  "sandbox": {
    "network": {
      "allowLocalBinding": true
    }
  }
}
```

针对 `localhost` 的 `allowedDomains` 条目只适用于经代理的连接，所以它不改变直接连接。Claude Code 为沙箱化命令设置 `NO_PROXY`，让它们直接连接 `localhost` 而不是经过代理。该条目也会把机器 localhost 上的每个端口暴露给确实使用代理的命令。对于指向 `127.0.0.1` 的开发主机名，见[已允许的主机名以 `resolved to a loopback address` 被拒绝](#an-allowed-hostname-is-refused-with-resolved-to-a-loopback-address)。

### 已允许的主机名以 `resolved to a loopback address` 被拒绝

沙箱代理拒绝[解析到本地地址](#hostnames-that-resolve-to-local-addresses)的已允许主机名，这影响 `myapp.test` 这类指向 `127.0.0.1` 的开发用名称。命令会看到 `403` 响应，其正文指明地址类型，例如 `Connection to myapp.test blocked: resolved to a loopback address`。

请在 `allowedDomains` 中把该名称解析到的 IP 地址与主机名一起添加，各自带上你的服务器监听的端口：

```json
{
  "sandbox": {
    "network": {
      "allowedDomains": ["myapp.test:3000", "127.0.0.1:3000"]
    }
  }
}
```

不带端口的 IP 地址条目会让沙箱化的命令可以触达该地址上监听的每项服务。

在 v2.1.284 之前，代理会连接到已允许主机名解析到的任何地址。

### 命令以 `Sandbox is required` 被拒绝

如果你用 [`sandbox.failIfUnavailable`](https://code.claude.com/docs/en/settings-reference#sandbox-failifunavailable) 强制要求沙箱，而它在 Claude Code 启动后以下列方式之一失败，Claude 运行的每条沙箱化命令都会以所示消息被拒绝。会话继续运行，被拒绝的命令不会不加沙箱地运行：

* **`Sandbox is required but failed to initialize: <reason>`**：Claude Code 已启动，但沙箱随后初始化失败。请按消息给出的步骤处理：`Restart to retry.` 或 `Fix the sandbox settings to retry`。
* **`Sandbox is required (sandbox.failIfUnavailable) and stopped being available in this session: <reason>`**：在 Linux 或 WSL2 上，沙箱启动后 Claude Code 发现缺少某个依赖。修复原因中指明的项，例如[安装缺失的依赖](#set-up-linux-and-wsl2)，然后重启 Claude Code。

被排除的命令和你自己输入的命令继续运行，而 Claude 无法不加沙箱地重试被拒绝的命令：

* **被排除的命令**：匹配 [`excludedCommands`](#run-commands-outside-the-sandbox-with-excludedcommands) 条目的命令继续在沙箱之外运行。当其中之一写入工作目录之外的 [`filesystem.allowWrite`](https://code.claude.com/docs/en/settings-reference#sandbox-filesystem-allowwrite) 路径时，该写入走常规权限流程。在[管理员强制沙箱](#repository-settings-under-an-admin-required-sandbox)下，Claude Code 忽略仓库设置中的条目
* **你在 [`!` shell 模式提示符](https://code.claude.com/docs/en/interactive-mode#shell-mode-with-prefix)下输入的命令**：继续在沙箱之外运行。在[后台会话](https://code.claude.com/docs/en/agent-view.md)中，它们也会被拒绝
* **不加沙箱的重试**：Claude Code 忽略[不加沙箱重试](#the-unsandboxed-retry-escape-hatch)的 `dangerouslyDisableSandbox` 参数

在设置了 `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` 的 Linux 会话中，每条命令都在沙箱内运行，因此被排除的命令和你输入的命令也会被拒绝。

### `/sandbox` 以 `Sandbox settings can't be changed here` 失败

当 `sandbox.enabled`、`sandbox.autoAllowBashIfSandboxed` 或 `sandbox.allowUnsandboxedCommands` 在本地[设置层级](https://code.claude.com/docs/en/settings.md#settings-precedence)之上被设置时，`/sandbox` 会打印 `Sandbox settings can't be changed here. Higher-priority settings override them.`，其面板保持关闭。该面板把你的选择保存到 `.claude/settings.local.json`，而保存在那里的值无法覆盖更高层级。

托管设置和 `--settings` 的优先级高于本地设置。要查看本次会话加载了其中哪些，请运行 `/status` 并阅读 `Setting sources` 行：

* **`Command line arguments`**：如果你是用 [`--settings`](https://code.claude.com/docs/en/settings#change-a-setting-for-one-session) 启动 Claude Code 的，请检查你传入的文件或 JSON 是否设置了这些键之一。如果设置了，请在那里改值，或在不带这些键的情况下重新启动 Claude Code。
* **`Enterprise managed settings`**：你组织的托管设置已加载。如果它们设置了这些键之一，你就无法从 `/sandbox` 或你控制的任何设置文件改变该键，因此请询问你的管理员。

### `/sandbox` 打印 `Sandbox settings not changed`

这一行意味着 `/sandbox` 无法把你在其面板中做的选择保存到项目的 `.claude/settings.local.json`：

```text
✗ Sandbox settings not changed: /home/you/project/.claude/settings.local.json couldn't be updated (EACCES). Start Claude Code in a project directory you can write to.
```

如果括号中的原因是 `EACCES`、`EPERM` 或 `EROFS`，请在你可写入的项目文件夹中启动 Claude Code，然后在该会话中再次运行 `/sandbox`。如果原因以 `Invalid JSON syntax in settings file` 开头，请修正项目 `.claude/settings.local.json` 中的 JSON，然后再次运行 `/sandbox`。

如果你没有可写的项目文件夹，请改为从用户设置开启沙箱。把下面的内容加到 `~/.claude/settings.json`：

```json
{
  "sandbox": {
    "enabled": true
  }
}
```

这会开启[常规权限模式](#sandbox-modes)。要使用自动放行模式，还要把 [`sandbox.autoAllowBashIfSandboxed`](https://code.claude.com/docs/en/settings-reference#sandbox-autoallowbashifsandboxed) 设为 `true`。改动会在 Claude 运行的下一条 shell 命令时于运行中的会话里生效，`/sandbox` 的 **Mode** 标签页随后会标出当前生效的模式。

## 限制

沙箱降低风险，但不是完整的隔离边界。在把它当作硬性安全控制依赖之前，请先看下面的限制。

### 安全限制

* **网络过滤**：沙箱限制进程可以连接哪些域名。默认情况下，内置代理不终止也不检查出站流量上的 TLS，因此加密连接的内容不会被检查。实验性的 [`network.tlsTerminate`](https://code.claude.com/docs/en/settings-reference#sandbox-network-tlsterminate) 设置会在代理处终止 TLS，用于[`mask` 凭据替换](#mask-credentials)，但不增加内容过滤。你需要自己负责确保策略中只允许可信域名。

> [!WARNING]
>
> 允许 `github.com` 这类宽泛域名可能形成数据外泄的通道。由于代理只根据客户端提供的主机名、在不检查 TLS 的情况下做出允许决定，沙箱内运行的代码可能利用[域名前置（domain fronting）](https://en.wikipedia.org/wiki/Domain_fronting)或类似技术触达允许列表之外的主机。如果你的威胁模型要求更强的保证，请配置一个终止 TLS 并检查流量的[自定义代理](#custom-proxy-configuration)，并在沙箱内安装它的 CA 证书。更强的、能感知 TLS 的网络隔离仍在积极开发中。

* **通过 Unix 套接字提权**：`allowUnixSockets` 配置可能无意中授予对系统服务的访问，从而导致沙箱被绕过。例如，允许访问 `/var/run/docker.sock` 实际上就是通过 Docker 套接字授予对宿主系统的访问。请仔细考虑你允许穿过沙箱的任何 Unix 套接字。
* **文件系统权限提升**：过于宽泛的文件系统写权限可能带来提权攻击。允许写入 `$PATH` 中含可执行文件的目录、系统配置目录，或 `.bashrc`、`.zshrc` 这类用户 shell 配置文件，可能在其他用户或系统进程访问这些文件时，于不同的安全上下文中执行代码。
* **Linux 沙箱的强度**：Linux 实现提供强大的文件系统和网络隔离，但包含一个 `enableWeakerNestedSandbox` 模式，使其能在没有特权命名空间的 Docker 环境中工作。该选项会明显削弱安全性，只有在外层另有隔离强制执行时才应使用。
* **macOS 上的 Apple Events**：macOS 沙箱默认阻止 Apple Events。`allowAppleEvents` 设置解除这一限制，让 `open` 和 `osascript` 这类工具可用，但它移除了代码执行隔离：沙箱化的命令可以在不询问用户的情况下不加沙箱地启动其他应用，并能向运行中的应用发送 AppleScript 命令，受 macOS 的逐应用自动化同意提示（TCC）约束。它只认可来自用户、托管或 CLI 设置的配置。项目设置无法启用它。
* **macOS 上的 Mach 和 XPC 服务**：沙箱化的命令可以越过沙箱触达你在 [`network.allowMachLookup`](https://code.claude.com/docs/en/settings-reference#sandbox-network-allowmachlookup) 中列出的每项服务，而沙箱不约束这些服务为那些命令做什么。
* **Linux 和 WSL2 上的用户命名空间**：默认情况下，沙箱化的命令不能创建用户命名空间。如果你把 [`allowNestedUserNamespaces`](https://code.claude.com/docs/en/settings-reference#sandbox-allownestedusernamespaces) 设为 `true`，你就关闭了一道安全边界：沙箱化命令中的代码可能最终在沙箱之外运行。开启这个设置前，请阅读 [Chromium 或无 root 的 Podman 在 Linux 上于沙箱内失败](#chromium-or-rootless-podman-fails-inside-the-sandbox-on-linux)中的警告。

### 范围

沙箱隔离 shell 命令及其子进程。[沙箱之外运行什么](#what-runs-outside-the-sandbox)列出了它不覆盖的工具和辅助进程。computer use 和子智能体与沙箱的关系如下：

* **Computer use**：当 Claude 打开应用并控制你的屏幕时，它运行在你真实的桌面上，而不是隔离环境中。逐应用的权限提示会为每个应用把关。见 [CLI 中的 computer use](https://code.claude.com/docs/en/computer-use.md)或[桌面版中的 computer use](https://code.claude.com/docs/en/desktop.md#let-claude-use-your-computer)。
* **子智能体**：[子智能体](https://code.claude.com/docs/en/sub-agents.md)与父会话运行在同一进程中，使用相同的沙箱配置。当父会话启用沙箱时，子智能体内的 Bash 命令也受沙箱约束。
* **后台会话**：[后台会话](https://code.claude.com/docs/en/agent-view.md)在自己的进程中运行，当[它的设置](https://code.claude.com/docs/en/agent-view.md#settings-and-provider)启用沙箱时，它的 Bash 命令受沙箱约束。
* **包裹整个进程的边界**：要让[沙箱之外运行什么](#what-runs-outside-the-sandbox)中的进程也处于边界之内，请把 Claude Code（本地模式）运行在[沙箱运行时](https://code.claude.com/docs/en/sandbox-environments.md#sandbox-runtime)中，并把网络允许列表限制在你批准的主机上；或运行在[dev container](https://code.claude.com/docs/en/devcontainer.md)中，使用它的防火墙脚本。对于后台服务及其托管的会话，见[在企业启动器背后运行 Claude Code](https://code.claude.com/docs/en/corporate-launcher.md)。
* **Mods**：[mod](https://code.claude.com/docs/en/plugins/mods/overview.md) 是在 Claude Code 内部运行自己的代码的插件，mod 启动的进程在沙箱之外运行。见 [Mod 可以触达什么](https://code.claude.com/docs/en/plugins/mods/overview.md#what-a-mod-can-reach)。

> [!WARNING]
>
> 有效的沙箱需要同时具备文件系统和网络隔离。没有网络隔离，被攻陷的 agent 可能外泄 SSH 密钥这类敏感文件。没有文件系统隔离时（无论是因为宽松的策略，还是因为[关闭了文件系统层](#disable-filesystem-isolation)），被攻陷的 agent 可能给系统资源植入后门以取得网络访问。当你放宽默认值时，请检查某个 `allowWrite` 路径、宽泛的 `allowedDomains` 条目或 `excludedCommands` 例外不会抵消另一侧的限制。

## 另见

* [沙箱环境](https://code.claude.com/docs/en/sandbox-environments.md)：比较内置沙箱与 dev container、容器和虚拟机
* [安全](https://code.claude.com/docs/en/security.md)：安全功能与最佳实践
* [权限](https://code.claude.com/docs/en/permissions.md)：权限配置与访问控制
* [全部设置](https://code.claude.com/docs/en/settings-reference.md)：每一个设置键
* [CLI 参考](https://code.claude.com/docs/en/cli-reference.md)：命令行选项
