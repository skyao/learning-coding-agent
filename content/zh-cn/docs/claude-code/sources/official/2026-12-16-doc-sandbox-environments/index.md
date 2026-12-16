---
title: "文档：选择 Claude Code 沙箱环境"
linkTitle: "选择沙箱环境"
date: 2026-12-16
originalTitle: "Choose a sandbox environment"
sourceUrl: "https://code.claude.com/docs/en/sandbox-environments"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全, 运行环境]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code 的隔离方式从按命令限制的 sandboxed Bash tool、包裹整个 Claude Code 进程的 sandbox runtime，到 dev container、custom container、virtual machine 和 cloud sessions，文档按隔离范围、是否需要 Docker 和配置成本进行比较。sandboxed Bash tool 仅约束 Bash、PowerShell 和 Monitor 命令及其子进程，内置文件工具、MCP 服务器和命令 hooks 仍直接在主机运行，且不支持原生 Windows；sandbox runtime（@anthropic-ai/sandbox-runtime，beta research preview）用 Seatbelt 或 bubblewrap 隔离整个进程，默认禁止网络访问并把写入限制在内置路径，配置放在 ~/.srt-settings.json，通过 srt claude 启动。隔离与权限模式互补：--dangerously-skip-permissions 必须在容器、VM 或 sandbox runtime 中运行，Linux 和 macOS 下以 root 运行会被拒绝；auto mode 的分类器只是逐动作控制而不是隔离边界，仍建议叠加隔离。组织可通过托管设置强制内置 Bash 沙箱，dev container 依赖团队约定，自定义容器和 VM 则通过设备管理或软件白名单控制。

**保留理由**：对比各类沙箱与云端会话的隔离范围、依赖和配置方式，并说明与权限模式的配合及组织层强制手段，便于按威胁模型做选择。

---

> 比较 Claude Code 的沙箱选项：内置的沙箱化 Bash 工具、沙箱运行时、dev 容器、Docker 和虚拟机。为你的威胁模型选择合适的隔离方式。

隔离 Claude Code 可以限制会话能更改哪些文件以及能在网络上触达什么。当你让 Claude 在更少权限提示下工作或无人值守运行时，这一点最为重要。

Claude Code 可以在几种隔离环境中运行，从轻量级的按命令沙箱到完全独立的虚拟机。本页按隔离内容和所需条件对它们进行比较，帮助你为你的威胁模型选择一种，并展示如何在组织内强制执行这一选择。

> [!NOTE]
>
> 关于更广泛的安全模型，见[安全](https://code.claude.com/docs/en/security.md)。关于 Agent SDK 部署，见[安全部署](https://code.claude.com/docs/en/agent-sdk/secure-deployment.md)。

## 比较沙箱方案

下表前两种方案在宿主操作系统上运行，不使用容器。其余方案使用容器或虚拟机。

| 方案 | 隔离的内容 | 需要 Docker | 配置成本 |
| :- | :- | :- | :- |
| [沙箱化的 Bash 工具](#sandboxed-bash-tool) | Bash、PowerShell 和 Monitor 工具命令及其子进程 | 否 | macOS 上极少；Linux 和 WSL2 上较低 |
| [沙箱运行时](#sandbox-runtime) | 整个 Claude Code 进程，包括文件工具、MCP 服务器和钩子（hooks） | 否 | 低 |
| [Dev 容器](#dev-containers) | 完整的开发环境 | 是 | 中 |
| [自定义容器](#custom-container) | 完整的开发环境 | 是 | 中到高 |
| [虚拟机](#virtual-machine) | 完整的操作系统 | 否 | 高 |
| [云会话](#cloud-sessions) | 默认情况下，在 Anthropic 托管的虚拟机中运行 shell 命令和文件编辑 | 否 | 无；需要 Claude 订阅，以及要克隆 GitHub 仓库时已连接的 GitHub 账户 |

[沙箱化的 Bash 工具](https://code.claude.com/docs/en/sandboxing.md)内置于 Claude Code，限制 Bash 命令。内置文件工具、MCP 服务器和钩子仍直接在你的主机上运行。沙箱运行时和你自己的容器或虚拟机会把整个 Claude Code 进程放进隔离边界之内，因此文件工具、MCP 服务器和钩子也受到限制。

> [!WARNING]
>
> 任何能选择 Claude 所运行命令的人（例如通过恶意仓库），都能[绕过沙箱化的 Bash 工具](https://code.claude.com/docs/en/sandboxing.md)。无论采用哪种方案，能访问网络的会话都可能泄露 Claude 能读取的数据。能写入你项目目录的会话可能更改其中的代码。
>
> 隔离也不会改变发送给模型的内容。无论是否有沙箱，你的提示词和 Claude 读取的文件都会传输到 Anthropic API 或你配置的提供商。关于 Claude Code 发送哪些内容以及如何减少，见[数据使用](https://code.claude.com/docs/en/data-usage.md)。

## 选择方案

把你的目标对应到下面的一行，然后阅读随后的详细小节。

| 你希望 | 从以下开始 |
| :- | :- |
| 在你自己的机器上减少[自动模式](https://code.claude.com/docs/en/permission-modes.md)之外的权限提示 | 用 `/sandbox` 配置为自动放行模式（auto-allow mode）的[沙箱化的 Bash 工具](https://code.claude.com/docs/en/sandboxing.md) |
| 让 Claude 用 `--dangerously-skip-permissions` 或自动模式无人值守地工作 | 预配置的[dev 容器](https://code.claude.com/docs/en/devcontainer.md)、任何容器或虚拟机，或[沙箱运行时](#sandbox-runtime) |
| 在不用 Docker 的情况下同时隔离 MCP 服务器、钩子和 Bash | 沙箱运行时 |
| 在团队中统一使用沙箱化环境 | 复制到仓库中的预配置 [dev 容器](https://code.claude.com/docs/en/devcontainer.md) |
| 在没有本地配置的设备上使用 Claude Code | [云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)，需要 Claude 订阅，以及要克隆 GitHub 仓库时已连接的 GitHub 账户 |
| 对组织中的每位开发者要求隔离 | [在组织内强制隔离](#enforce-isolation-across-an-organization) |
| 在原生 Windows 主机上工作 | 容器或虚拟机，或在 WSL2 内运行 Bash 沙箱 |

### 隔离与权限模式的关系

[权限模式](https://code.claude.com/docs/en/permission-modes.md)决定工具调用是否运行以及是否先提示你。隔离限制命令运行后能访问什么。两者协同工作：当权限模式允许操作不经询问就运行，隔离边界会限制这些操作能触达的范围。

当你传入 `--dangerously-skip-permissions` 时，Claude 不先询问你就行动。[没有任何模式会自动批准的操作](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)仍然适用。

没有提示来捕获错误时，你选择的隔离边界就是保护你的系统的那个。始终在容器、虚拟机或[沙箱运行时](#sandbox-runtime)中运行 `--dangerously-skip-permissions` 会话，这样文件工具、MCP 服务器和钩子也位于边界之内。在 Linux 和 macOS 上，以 root 运行时 Claude Code 会拒绝用此标志启动，因此请以非 root 用户运行容器、虚拟机或沙箱运行时。

[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)用分类器替代提示来审查操作。分类器是逐动作的控制，而不是隔离边界，因此隔离边界仍为无人值守运行增加纵深防御，但不像 `--dangerously-skip-permissions` 那样必需。

[沙箱化的 Bash 工具](#sandboxed-bash-tool)本身只约束 shell 命令，因此在两种模式下都不足以支持完全无人值守的运行。你可以叠加方案：在容器或虚拟机中运行沙箱化的 Bash 工具，可以在外层环境边界之上再提供操作系统级的命令限制。Bash 沙箱本身如何与权限规则和权限模式交互，见[沙箱与权限及权限模式的关系](https://code.claude.com/docs/en/sandboxing.md#how-sandboxing-relates-to-permissions-and-permission-modes)。

## 沙箱化的 Bash 工具

> [!NOTE]
>
> 此选项不支持原生 Windows。在 Windows 主机上，请使用 WSL2 或下文中的一种容器或虚拟机方案。

沙箱化的 Bash 工具内置于 Claude Code。它使用操作系统原语限制 Claude 运行的 Bash、PowerShell 和 Monitor 工具命令的文件系统和网络访问。

运行 `/sandbox` 命令打开沙箱面板并选择模式。[设置 Bash 沙箱](https://code.claude.com/docs/en/sandbox-setup.md)介绍沙箱模式以及如何更改沙箱化命令能触达的范围。

按命令的沙箱不覆盖会话中运行的所有内容：

* 其他[内置工具](https://code.claude.com/docs/en/tools-reference.md)，例如 Read、Edit 和 WebFetch，在 Claude Code 进程内运行，不会生成任意代码。对路径或域名的[权限规则](https://code.claude.com/docs/en/permissions.md)反而会约束它们。
* [MCP](https://code.claude.com/docs/en/mcp.md) 服务器、[命令钩子](https://code.claude.com/docs/en/hooks.md#command-hook-fields)和[插件监视器（monitors）](https://code.claude.com/docs/en/plugins/components.md#monitors)是独立进程，在主机上不受约束地运行。其他以此方式运行的进程见[沙箱之外运行的内容](https://code.claude.com/docs/en/sandbox-reference.md#what-runs-outside-the-sandbox)。

要把内置工具、MCP 服务器和钩子全部置于一个操作系统边界之后，请把整个 Claude Code 进程运行在[沙箱运行时](#sandbox-runtime)、[dev 容器](#dev-containers)或[自定义容器](#custom-container)中。

## 沙箱运行时

[`@anthropic-ai/sandbox-runtime`](https://github.com/anthropics/sandbox-runtime) 包使用与内置 Bash 沙箱相同的 Seatbelt 或 bubblewrap 隔离包裹整个进程。通过运行时运行 Claude Code 会约束会话的工具、钩子和 MCP 服务器以及 shell 命令。运行时是 beta 研究预览版，其配置格式可能随包的演进发生变化。

本节介绍你配置什么以及运行时自行强制什么。要在 Agent SDK 应用中部署运行时，见[安全部署指南](https://code.claude.com/docs/en/agent-sdk/secure-deployment.md#sandbox-runtime)。

### 设置并启动运行时

在 Linux 和 WSL2 上，运行时依赖与内置沙箱相同的 `bubblewrap` 和 `socat` 包，外加 `ripgrep`：Claude Code 自带 `ripgrep`，但独立的运行时会从你的 PATH 解析它。按[设置 Linux 和 WSL2](https://code.claude.com/docs/en/sandboxing.md#set-up-linux-and-wsl2)所述安装 `bubblewrap` 和 `socat`，并从你的发行版包管理器安装 `ripgrep`。在 macOS 上不需要额外的包。运行时在那里使用内置的 Seatbelt 沙箱。

默认情况下，运行时拒绝网络访问并把写入限制在一小部分内置运行时路径，因此在通过它启动 Claude Code 之前先配置它。把配置放在 `~/.srt-settings.json`，或放在你用 `--settings` 传入的文件中。该包的 [README](https://github.com/anthropics/sandbox-runtime) 记录了配置模式。

至少允许对以下路径写入：

* 你的项目目录。
* Claude Code 的配置路径 `~/.claude` 和 `~/.claude.json`。
* Claude Code 写入运行时文件的目录。除非你设置 [`CLAUDE_CODE_TMPDIR`](https://code.claude.com/docs/en/env-vars)，该目录是：
  * **Linux 和 WSL2**：`/tmp`
  * **macOS**：`/private/tmp`。`/tmp` 是指向该目录的符号链接，Seatbelt 检查解析后的路径。

允许你的会话需要的网络域名：

* `api.anthropic.com`，或你配置的提供商的端点。在第三方提供商上，也要保留 `api.anthropic.com`：除非你设置 `skipWebFetchPreflight: true`，WebFetch 的域名安全检查默认仍会调用它。
* `claude.ai` 和 `platform.claude.com`，[OAuth 登录和令牌刷新](https://code.claude.com/docs/en/network-config.md#network-access-requirements)需要它们。

在 Linux 和 WSL2 上，运行时只对已经存在的路径应用写入授权。在全新环境中，请在首次启动前创建 Claude Code 的配置路径：

```bash
mkdir -p ~/.claude && { [ -f ~/.claude.json ] || echo '{}' > ~/.claude.json; }
```

全局安装运行时，安装前缀要位于你允许写入的每个路径之外：

```bash
npm install -g @anthropic-ai/sandbox-runtime
```

配置文件就位后，从你的项目目录通过运行时启动 Claude Code：

```bash
srt claude
```

Claude Code 在沙箱内启动，使用你配置的文件系统和网络边界。同样的 `srt` 命令也适用于沙箱化独立的 MCP 服务器或其他辅助进程。

### 运行时自行阻止的内容

运行时无需你任何配置就会阻止风险最高的写入：

* `denyWrite` 优先于 `allowWrite`。
* 在项目根目录，运行时拒绝 `.git/hooks`；除非你设置 `filesystem.allowGitConfig: true`，否则拒绝 `.git/config`；并拒绝 `.mcp.json`、`.claude/commands`、`.claude/agents` 和 shell 启动文件。
* 在 macOS 上，这些拒绝在写入发生时检查，因此也覆盖会话期间创建的嵌套文件和仓库。
* 在 Linux 和 WSL2 上，运行时在启动时构建一次拒绝列表。它可靠地覆盖项目根目录，对当时存在的嵌套副本做尽力而为的浅层扫描，但不覆盖会话之后创建的任何内容，例如 `git init`、`git clone` 或脚手架。README 的 `mandatoryDenySearchDepth` 小节描述了扫描的确切语义。
* 如果 `~/.srt-settings.json` 不存在且你没有传入 `--settings`，运行时仍会启动。它阻止网络访问，并把写入限制在内置运行时路径（如 `/tmp/claude`、`~/.npm/_logs` 和 `~/.claude/debug`）内。不要把干净的启动当作设置已加载的证明。
* 如果设置文件存在但为空、不可读或无效，运行时拒绝启动，无论是 `~/.srt-settings.json` 还是你用 `--settings` 传入的文件。如果 `--settings` 文件不存在，它也会拒绝启动。

你的写入授权仍包含 Claude Code 加载配置的其他路径，因此请用 `denyWrite` 拒绝这些路径。能够写入它们的沙箱化会话可以持久化钩子、权限规则或 MCP 服务器，它们会在你下次启动 Claude Code 时不加沙箱地运行。

### 无人值守运行之后

检查你保持可写的路径。在 Linux 和 WSL2 上，还要检查会话创建的任何内容。

## Dev 容器

dev 容器在由 VS Code 或兼容编辑器管理的 Docker 容器内运行 Claude Code，并把你的项目挂载进去。你可以用仓库中的 `.devcontainer/` 目录定义自己的 dev 容器。

claude-code 仓库发布了一个[示例 dev 容器](https://code.claude.com/docs/en/devcontainer.md)，带有默认拒绝的 iptables 防火墙作为起点。把它复制到你的仓库，并调整防火墙允许列表、基础镜像和固定的 Claude Code 版本以适应你的环境。

## 自定义容器

你可以把 Claude Code 运行在任何 Docker 或 OCI 容器镜像中，使用你自己的网络策略、挂载卷和 seccomp 配置。这是已有容器基础设施或 CI 运行器的组织最常用的路径。

几种托管沙箱和远程执行服务可以为你托管容器。无论运行哪种容器，都要使用相同的检查清单：检查什么被以可写方式挂载、其中能触达哪些凭据和令牌，以及网络出口策略允许什么。

> [!NOTE]
>
> 你可以在容器内叠加内置 Bash 沙箱以实施按命令的限制。非特权容器需要 `enableWeakerNestedSandbox` 设置，见 [`Can't mount proc on /newroot/proc`](https://code.claude.com/docs/en/sandbox-troubleshooting#bubblewrap-fails-to-start-inside-a-container)。

## 虚拟机

专用虚拟机提供最强的隔离，拥有自己的内核，在云或微虚拟机（microVM）部署中还有自己的虚拟化硬件。选项包括云实例、本地管理程序以及 Firecracker 等微虚拟机。当你的安全策略要求智能体与主机之间具备内核级隔离，或宿主级方案无法满足合规要求时，使用这种方式。

[Docker Sandboxes](https://docs.docker.com/ai/sandboxes/) 是 Docker 的独立产品，可以在带有自己 Docker daemon 的微虚拟机中运行 Claude Code。

## 云会话

默认情况下，[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)在隔离的、由 Anthropic 管理的虚拟机中运行其 shell 命令和文件编辑。网络代理强制执行默认允许列表，另一个代理把 GitHub 令牌保存在沙箱外，同时为沙箱内的仓库访问签发范围受限的凭据。组织路由到[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)的会话则改为在你配置的基础设施上运行，隔离、出口控制和 git 凭据由你的部署负责。

当你希望命令在虚拟机中运行而不需要配置基础设施，或当你从没有本地开发环境的设备委派任务时，使用这种方式。它需要：

* **订阅**：Claude 订阅
* **GitHub**：已连接的 GitHub 账户，以便在 GitHub 仓库中工作。当你用 `--cloud` 从 CLI 启动时，如果 Claude Code [打包并上传你的本地仓库](https://code.claude.com/docs/en/claude-code-on-the-web.md#send-local-repositories-without-github)，你不需要 GitHub 账户

套餐可用性和 GitHub 身份验证选项见[在云端使用 Claude Code](https://code.claude.com/docs/en/claude-code-on-the-web.md)。

## 在组织内强制隔离

个人开发者可以选择启用本页中的任何沙箱方案。组织可以强制什么以及使用哪些工具，取决于方案：

* **内置 Bash 沙箱**：Claude Code 自己强制执行的唯一方案。通过[托管设置](https://code.claude.com/docs/en/managed-settings.md#delivery-mechanisms)下发 `sandbox` 设置键，可以作为由你的 MDM 管理的文件，或从 claude.ai 作为[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)下发。从[示例沙箱策略](https://code.claude.com/docs/en/sandbox-admin-config.md#enforce-sandboxing-with-managed-settings)开始。
* **Dev 容器**：把[示例 dev 容器](https://code.claude.com/docs/en/devcontainer.md)提交到你的仓库，以在整个团队中统一环境。这是约定而不是强制边界，因为 Claude Code 不要求使用容器。如果开发者不应能在其之外运行 Claude Code，请用组织的设备管理或软件允许列表工具来强制。
* **自定义容器和虚拟机**：通过批准的镜像分发 Claude Code，并使用组织的设备管理或软件允许列表工具防止在其之外安装。

## 另见

这些页面介绍本页各沙箱方案的配置和策略细节。

* [沙箱](https://code.claude.com/docs/en/sandboxing.md)：配置内置的沙箱化 Bash 工具
* [Dev 容器](https://code.claude.com/docs/en/devcontainer.md)：预配置的 Docker 开发容器
* [安全](https://code.claude.com/docs/en/security.md)：完整的 Claude Code 安全模型
* [安全部署](https://code.claude.com/docs/en/agent-sdk/secure-deployment.md)：Agent SDK 应用的隔离指南
* [设置](https://code.claude.com/docs/en/settings-reference.md#sandbox-settings)：所有沙箱配置键，包括托管设置的下发方式
