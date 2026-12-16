---
title: "通过 SSH 连接"
linkTitle: "通过 SSH 连接"
date: 2026-12-16
originalTitle: "Connect over SSH"
sourceUrl: "https://antigravity.google/docs/ssh/"
altUrls: ["https://antigravity.google/docs/ssh.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：介绍 Antigravity App 通过 OpenSSH 连接远程 Linux 主机并在独立窗口中运行的方式。本地需 Antigravity App v2.33.0+ 与 OpenSSH，远端需 64 位 Linux（x86_64 或 arm64）和 glibc 2.26+（如 Ubuntu 18.04+、Debian 10+、RHEL 8+），不支持 macOS、Windows 和 musl Linux，并要求开启 AllowTcpForwarding 及可写可执行的 $HOME。连接后项目、agent、Git worktrees、终端沙箱、权限、技能、规则、hooks、MCP 服务器和插件均在主机上运行，服务器目录为 ~/.antigravity-hub-server/，agent 数据在 ~/.gemini/；关闭窗口、重启或更新 App、休眠断网后远端 agent 仍继续运行，可自动重连。文档比较了 Connect over SSH、Remote Control 和 Remote Agents 三种远程方式，说明 SSH 窗口与本地窗口在侧栏浏览器、/browser、语音与本地文件操作上的差异，并给出 OpenSSH 配置覆写细节以及 INVALID_DESTINATION、AUTH_FAILED、FORWARDING_PROHIBITED 等错误码的排查表。

**保留理由**：提供 SSH 远程连接的版本与系统要求、服务端目录与环境加载规则、窗口与隧道生命周期对照表、OpenSSH 覆写项及完整错误码排查表。

---

通过 SSH 连接

适用于：Antigravity App

通过 SSH，在独立窗口中将 Antigravity App 连接到远程 Linux 机器。Antigravity 会通过 OpenSSH 自动设置其远程服务器，使你的[项目](https://antigravity.google/docs/projects)、智能体、Git 工作树（worktree）、终端和自定义项直接在主机上运行；即使你关闭窗口或让笔记本电脑休眠，正在运行的智能体也会继续工作。

改用终端工作？

要在你自己的 `ssh` 会话中使用 Antigravity，请在主机上安装 **Antigravity CLI**。参见[远程 SSH OAuth](https://antigravity.google/docs/install?tab=cli#remote-ssh-oauth-flow)和[通过 SSH 语音听写](https://antigravity.google/docs/cli/commands/voice)。

## 选择远程工作方式

使用下表比较 Antigravity 的远程选项：

| 选项 | 智能体运行位置 | 客户端 | 主机设置 |
| --- | --- | --- | --- |
| **Connect over SSH** | 你的远程 Linux 机器 | Antigravity App | 无（通过 OpenSSH 自动完成） |
| **[Remote Control](https://antigravity.google/docs/remote-control)** | 你自己的桌面或服务器 | 网页浏览器（[antigravity.google.com](https://antigravity.google.com)） | 安装并登录 App 或 CLI |
| **[Remote Agents](https://antigravity.google/docs/remote-agents)** _（Pro / Ultra）_ | Google 管理的环境 | App、CLI 或网页浏览器 | 无（附加仓库或文件） |

## 要求

确认两台机器都满足以下要求：

*   **本地计算机**：Antigravity App（macOS、Windows 或 Linux 上 `v2.33.0+`）和 OpenSSH（`PATH` 中有 `ssh` 或 `ssh.exe`，或设置 `ANTIGRAVITY_SSH_BIN`）。
*   **远程操作系统**：64 位 Linux（`x86_64` 或 `arm64`），带 `glibc` 2.26+（如 Ubuntu 18.04+、Debian 10+ 或 RHEL 8+）。不支持 macOS、Windows 和 `musl` Linux（如 Alpine）。
*   **SSH 端口转发**：主机和任何 `ProxyJump` 主机上的 `sshd_config` 中设置 `AllowTcpForwarding yes`（或 `local`）。
*   **存储与网络**：出站 HTTPS 访问权限，以及可写、可执行的 `$HOME` 目录（服务器使用 `~/.antigravity-hub-server/`，智能体数据使用 `~/.gemini/`）。

## 连接到 SSH 主机

从 Antigravity App 侧边栏连接到 SSH 主机，打开远程项目文件夹，并切换或停止远程服务器。

按照以下步骤打开远程主机：

1.  打开 SSH 对话框：
    
    *   **侧边栏**（**Software Engineering** 布局）：点击 **Projects** 旁的 **Create New Project** 并选择 **SSH Host…**，或在消息框中打开 **Select Project**，在 **SSH Host** 下选择主机。
    *   **命令面板**：按 Cmd + Shift + P（macOS）或 Ctrl + Shift + P（Windows 和 Linux），然后运行 **Connect to SSH Host…**。
    *   **命令行**：使用 `--ssh-host=<destination>` 启动 App。
2.  从 **Recent** 或 **SSH Config**（来自 `~/.ssh/config`）中选择主机，或输入 `Host` 别名、`[user@]host[:port]` 或 `ssh://[user@]host[:port]`。点击 **Choose File…** 使用备用配置文件（`ssh -F`），或将鼠标悬停在某一行上以 **Remove from Recent** 或 **Hide from this list**。
    
3.  点击 **Connect** 并完成身份验证。Antigravity 会自动使用你的 OpenSSH 密钥、`ssh-agent` 和 `ProxyJump` 设置。在 macOS 和 Linux 上，主机密钥检查、口令短语、密码、2FA 验证码和安全密钥触碰会显示在应用中；在 Windows 上，如果没有显示交互式提示，请将密钥加载到 `ssh-agent` 中，并在终端中运行一次 `ssh <host>` 以记录 `known_hosts`。
    
4.  当 **`(SSH: <host>)`** 窗口打开时登录。你的本地浏览器会完成 OAuth 流程，并将凭据保存到 `<host>` 上（支持个人 Google 账号、[Google Workspace](https://antigravity.google/docs/workspace)、[按量付费（Pay As You Go）](https://antigravity.google/docs/gemini-api) 和 [Gemini Enterprise](https://antigravity.google/docs/enterprise)）。
    

## 在 SSH 窗口中工作

每个主机都在自己的窗口中打开，标题栏标记为 **`(SSH: <host>)`**，左侧边栏底部标记为 **`SSH: <host>`**：

*   **项目与 worktree**：点击 **Projects** 旁的 **Create New Project** 浏览远程文件系统，并以**本地模式（Local mode）**或**新 worktree 模式（New worktree mode）**运行智能体。
*   **工具、终端与沙箱**：智能体工具、shell 命令、Linux [终端沙箱](https://antigravity.google/docs/sandbox)、[权限](https://antigravity.google/docs/permissions) 以及侧边面板终端（macOS 上 Cmd + J，Windows 和 Linux 上 Ctrl + J）都在主机上运行。
*   **自定义项**：[技能（Skills）](https://antigravity.google/docs/skills)、[规则（rules）](https://antigravity.google/docs/rules)、[钩子（hooks）](https://antigravity.google/docs/hooks)、[MCP 服务器](https://antigravity.google/docs/mcp) 和[插件](https://antigravity.google/docs/plugins) 从主机上的 `~/.gemini/` 和项目文件夹加载，[sidecar 面板](https://antigravity.google/docs/sidecars)以及插件或 MCP 的 OAuth 登录通过 SSH 中继。
*   **Shell 环境**：启动时，服务器从 `$SHELL -l -i` 加载你的环境（10 秒超时）。编辑 `~/.bashrc` 或 `~/.zshrc` 后运行 **Stop SSH Server…** 并重新连接；设置 `ANTIGRAVITY_RESOLVING_ENVIRONMENT=1` 时跳过缓慢的提示符；用 `[ -t 0 ]` 保护 `exec zsh`。

### 与本地窗口的差异

少数本地桌面功能在 SSH 窗口中有所不同：

*   **链接与内置浏览器**：不显示侧边面板浏览器；`http` 和 `https` 链接会在你本地的默认浏览器中打开。
*   **`/browser` 命令**：[`/browser`](https://antigravity.google/docs/commands/browser) 连接到**远程主机上**运行且已启用远程调试（`chrome://inspect/#remote-debugging`）的 Google Chrome，而不是你本地计算机上的 Chrome。
*   **语音与媒体**：[语音模式](https://antigravity.google/docs/voice-mode)和听写会为当前应用会话提示 **Allow `<host>` to use your microphone?**；摄像头和屏幕访问保持禁用。
*   **本地文件操作**：隐藏 **Open in IDE**、**Reveal in Finder**（或 File Explorer）以及本地外部编辑器链接。

## 切换窗口与停止服务器

要在不断开连接的情况下打开本地窗口，请点击侧边栏中的 **`SSH: <host>`** 并选择 **This Computer**（或从命令面板运行 **Switch to This Computer**）。

关闭窗口后，远程服务器和智能体仍会继续运行：

| 操作 | 窗口与 SSH 隧道 | 远程服务器与智能体 |
| --- | --- | --- |
| **关闭窗口** | 关闭并断开 SSH。 | 在 `<host>` 上继续运行；可随时重新连接。 |
| **重启或更新 App** | 重新打开已打开的 SSH 窗口并重新连接；更新忙碌的服务器前会提示 **Restart** 或 **Later**。 | 除非为更新而重启，否则继续运行。 |
| **休眠或网络掉线** | 自动重试（**Reconnecting to `<host>`…**），或点击 **Reconnect**。 | 继续运行，并在恢复联网后重新连接。 |
| **Stop SSH Server…** _（侧边栏、命令面板，或 Windows 和 Linux 上的 **Workspace** 菜单）_ | 关闭并断开 SSH。 | 停止 `<host>` 上的智能体、sidecar 和服务器。 |

## 配置 OpenSSH

`~/.ssh/config` 中的标准 OpenSSH 设置可直接生效：

```text
Host devbox
  HostName 203.0.113.10
  User alice
  Port 2222
  IdentityFile ~/.ssh/id_ed25519
  ProxyJump jump.example.com
```

请记住以下细节：

*   具体的 `Host` 别名（不含 `*`、`?` 或 `!`）会显示在 **SSH Config** 下；像 `Host *` 这样的通配符规则在连接时仍然生效。
*   Antigravity 会在 `ssh` 命令行上覆盖 `ForwardAgent=no`、`ForwardX11=no`、`ControlMaster=no`、`ControlPath=none`、`RemoteCommand=none`、`ServerAliveInterval=15` 和 `ServerAliveCountMax=3`。
*   自定义配置文件（**Choose File…**、`ssh -F`）会跳过系统 `ssh_config`，且不能被其他用户写入（macOS 和 Linux 上为 `chmod 600`；在 Windows 上，使用 `ProxyJump` 时请使用不含空格的本地路径）。

## 故障排查

如果后台连接失败，请点击 **`Couldn't connect to <host>`** 通知上的 **Show Details**。服务器日志位于主机上的 `~/.antigravity-hub-server/data/ls-*.log`。要卸载，请运行 **Stop SSH Server…** 并删除主机上的 `~/.antigravity-hub-server`（另删除 `~/.gemini` 以删除已保存的对话和设置）。

使用下表解决错误码：

| 错误码 | 原因与修复 |
| --- | --- |
| `INVALID_DESTINATION` | 主机格式无效，或 IPv6 端口未加方括号。使用 `[user@]host[:port]`、`user@[ipv6]:port`、`ssh://...`（用户名中的 `@` 写作 `%40`）或 `Host` 别名。 |
| `SSH_CONFIG_INVALID` | `ssh` 拒绝了配置文件（无效选项、不安全的权限、UTF-8 BOM/UTF-16 编码，或 `known_hosts` 这类非配置文件）。修复报告的行或选择另一个文件。 |
| `AUTH_FAILED` | SSH 身份验证失败。在终端中测试 `ssh <host>`，并检查 `IdentityFile` 或 `ssh-add -l`。 |
| `HOSTKEY_REJECTED` | `~/.ssh/known_hosts` 中缺少条目或条目已更改。在运行 `ssh-keygen -R <host>` 之前确认主机变更。 |
| `CONNECTION_FAILED` / `CONNECTION_CLOSED` | `ssh` 二进制文件缺失、主机不可达或隧道断开。检查 `ssh -V`、`ssh <host>` 或 `ANTIGRAVITY_SSH_BIN`，然后点击 **Reconnect**。 |
| `FORWARDING_PROHIBITED` | 端口转发已禁用。在主机和任何跳板机的 `sshd_config` 中设置 `AllowTcpForwarding yes`（或 `local`）。 |
| `UNSUPPORTED_HOST` | 主机不是带 `glibc` 2.26+ 的 64 位 Linux（`x86_64`/`arm64`），或使用 `musl`（如 Alpine）。 |
| `SHARED_HOME_UNSUPPORTED` | 另一个共享同一网络 `$HOME` 的主机正在运行服务器。连接到该主机，在提示时点击 **Take Over** 将服务器移到这里（停止那里的智能体），或为每个主机设置独立的 `$HOME`。 |
| `INSTALL_FAILED` | 安装到 `~/.antigravity-hub-server/` 失败。检查磁盘空间（`df -h ~`），确认 `$HOME` 不是 `noexec`，如果缺少 `curl`/`wget` 则安装 `gzip`，并让 `~/.bashrc` 在非交互式 shell 中保持静默。 |
| `LS_START_FAILED` / `LS_STOPPED` | 远程服务器启动失败或已退出。检查 `~/.antigravity-hub-server/data/ls-*.log` 并重新连接。 |

## 后续步骤

浏览相关文档：

*   [项目](https://antigravity.google/docs/projects)：组织远程文件夹、Git worktree 和限定作用域的设置。
*   [Remote Control](https://antigravity.google/docs/remote-control)：从任何网页浏览器控制 Antigravity App 和 CLI 会话。
*   [Remote Agents](https://antigravity.google/docs/remote-agents)：在 Google 管理的远程环境中运行任务。
*   [权限](https://antigravity.google/docs/permissions)和[终端沙箱](https://antigravity.google/docs/sandbox)：配置审批和 Linux 命令隔离。
