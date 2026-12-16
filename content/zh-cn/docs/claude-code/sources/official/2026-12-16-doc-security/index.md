---
title: "文档：Claude Code 安全机制与最佳实践"
linkTitle: "安全机制与最佳实践"
date: 2026-12-16
originalTitle: "Security"
sourceUrl: "https://code.claude.com/docs/en/security"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code 的权限架构由会话的权限模式决定：交互式终端和 VS Code 会话默认从 auto mode 启动，由单独的 classifier 模型审查并拦截其判定不安全的操作；Manual mode 从只读权限开始，编辑文件、运行测试或执行命令前会先询问用户。内置防护包括用 /sandbox 配置的文件系统与网络隔离的沙箱 Bash 工具、Manual 模式下的工作目录边界、allowlist 与 Accept Edits mode；针对提示注入还提供权限系统、网络命令批准、WebFetch 页面摘要模型、信任验证、fail-closed 匹配，以及 macOS Keychain、Linux 0600 文件和 Windows 用户目录继承权限等凭据存储方式。文档还说明 MCP 安全、Anthropic 托管 VM 中云会话的网络访问控制、GitHub 凭据代理与推送限制、审计日志，以及 Remote Control 在本地执行并通过 TLS 连接 Anthropic API 的方式，并提醒 Windows 上的 WebDAV 风险。文末列出处理敏感代码和团队安全的实践，以及通过 HackerOne 报告漏洞的流程。

**保留理由**：集中说明 Claude Code 的权限模式、内置防护、提示注入与数据隐私、云会话和 Remote Control 的安全边界，是理解其安全模型与责任划分的官方入口。

---

> 了解 Claude Code 的安全保障措施以及安全使用的最佳实践。

## 我们如何处理安全

### 安全基础

你代码的安全至关重要。Claude Code 以安全为核心构建，按照 Anthropic 全面的安全计划开发。要了解更多并获取资源（SOC 2 Type 2 报告、ISO 27001 证书等），请访问 [Anthropic Trust Center](https://trust.anthropic.com)。

### 基于权限的架构

会话的权限模式（permission mode）设定 Claude 可以不先询问你就执行哪些操作。自动模式（Auto mode）是交互式终端和 VS Code 会话内置的起始权限模式。[会话以哪种模式启动](https://code.claude.com/docs/en/permission-modes.md#which-mode-a-session-starts-in)介绍了早期版本、其他界面以及改变起始权限模式的设置。

* **自动模式（Auto mode）**：由单独的分类器（classifier）模型代替你审查操作，并阻止它判定为不安全的操作。[分类器如何评估操作](https://code.claude.com/docs/en/permission-modes.md#how-the-classifier-evaluates-actions)列出了哪些操作 Claude Code 直接批准、哪些发送给分类器，以及哪些仍会询问你。你显式的询问（ask）和拒绝（deny）规则仍然适用，你的组织也可以[关闭自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)
* **手动模式（Manual mode）**：Claude Code 从只读权限开始。当它需要编辑文件、运行测试或执行命令时，会先询问你，由你选择是批准这一次操作，还是此后一直允许。它会不经询问运行一组内置的[只读命令](https://code.claude.com/docs/en/permissions.md#read-only-commands)，例如 `ls`、`cat` 和 `git status`

你和你所在的组织直接配置这些权限。详细的权限配置见[权限](https://code.claude.com/docs/en/permissions.md)。

### 内置防护

为了降低智能体（agentic）系统风险：

* **沙箱化的 Bash 工具**：提供文件系统和网络隔离的[沙箱](https://code.claude.com/docs/en/sandboxing.md)，用于 Bash 命令。用 `/sandbox` 配置
* **工作目录边界**：在手动模式下，当它的文件工具读取或写入启动时所在文件夹及其子文件夹之外的位置时，Claude Code 会先询问你。它会在不经询问的情况下读写一些自己的文件，例如自动记忆（auto memory）文件。该边界是一个权限提示，因此你批准的 Bash 命令仍然可以写入你的用户账户能写入的任何位置
  * 要在不提示的情况下读取某个文件夹，将其添加为[附加目录](https://code.claude.com/docs/en/permissions.md#working-directories)
  * 要在操作系统层面限制 Bash 命令，开启[沙箱](https://code.claude.com/docs/en/sandboxing.md#filesystem-isolation)
* **缓解提示疲劳**：支持按用户、按代码库或按组织将常用的安全命令加入允许列表
* **接受编辑模式（Accept Edits mode）**：对工作目录中的路径，自动批准文件编辑以及一组固定的文件系统 Bash 命令，例如 `mkdir`、`touch`、`rm`、`mv`、`cp` 和 `sed`。在你的计算机上，其他不是只读的 Bash 命令以及超出范围的路径仍然会提示。对于云会话，见[权限模式](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes)

### 用户责任

你负责在批准之前审查建议的代码和命令是否安全。

## 防范提示注入

提示注入（prompt injection）是一种攻击者通过插入恶意文本试图覆盖或操纵 AI 助手指令的技术。Claude Code 包含多项针对这些攻击的防护措施：

### 核心防护

* **权限系统**：在手动模式下，敏感操作需要明确批准
* **网络命令批准**：在手动模式下，`curl` 和 `wget` 等命令默认会提示你，因此你可以批准一次，或添加类似 `Bash(curl *)` 的允许规则。要阻止 Claude 运行它们，将它们添加到 [`permissions.deny`](https://code.claude.com/docs/en/permissions#tool-specific-permission-rules)。拒绝规则按命令的[字面写法](https://code.claude.com/docs/en/permissions.md#bash-rule-limits)匹配；对于不依赖命令文本的网络强制执行，见[沙箱网络隔离](https://code.claude.com/docs/en/sandboxing.md#network-isolation)

### 隐私保障

我们实施了多项保障措施来保护你的数据，包括：

* 对敏感信息限制保留期限（详见[隐私中心](https://privacy.anthropic.com/en/articles/10023548-how-long-do-you-store-my-data)）
* 限制对用户会话数据的访问
* 用户对数据训练偏好拥有控制权。消费者用户可以随时更改其[隐私设置](https://claude.ai/settings/privacy)。

完整详情请查看我们的[商业服务条款](https://www.anthropic.com/legal/commercial-terms)（适用于 Team、Enterprise 和 API 用户）或[消费者条款](https://www.anthropic.com/legal/consumer-terms)（适用于 Free、Pro、Max 和 Ultra 用户）以及[隐私政策](https://www.anthropic.com/legal/privacy)。

### 其他防护

* **网络请求批准**：在手动模式下，大多数发起网络请求的工具默认需要用户批准
* **网页摘要**：对于大多数 WebFetch 获取，由单独的模型调用读取页面，Claude 收到该调用的回答而不是原始页面。见 [WebFetch 工具行为](https://code.claude.com/docs/en/tools-reference.md#webfetch-tool-behavior)
* **信任验证**：在交互式会话中，当你在尚未信任的文件夹中启动 Claude Code 时，会显示工作区信任对话框。项目 `.mcp.json` 中的服务器有自己的批准提示，[项目范围](https://code.claude.com/docs/en/mcp.md#project-scope)列出了会跳过该提示的会话
  * 注意：`-p` 会话两个提示都不显示。[在你信任文件夹之前会运行什么](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder)列出了仓库文件在那里可以运行什么
  * 注意：当你直接在主目录启动 Claude Code 时，信任接受仅对当前会话有效，不会写入磁盘，因此每次启动都会重新出现提示。没有持久化它的设置。请改为从项目子目录启动 Claude Code，在那里信任接受按目录保存
* **对 Claude Code 无法分析的命令进行提示**：在手动模式下，Claude Code 在运行它无法完全分析的 Bash 命令前会询问。针对命令一部分的允许规则（例如 `Bash(git *)`）不会跳过该提示。[自动放行模式](https://code.claude.com/docs/en/sandbox-setup.md#auto-allow-mode)下的[沙箱化命令](https://code.claude.com/docs/en/permissions.md#how-permissions-interact-with-sandboxing)可以不经该提示运行
* **故障关闭匹配（Fail-closed matching）**：在手动模式下，未匹配的命令默认需要批准
* **安全的凭据存储**：API key 和令牌在可用时存储在 macOS Keychain 中。在 Linux 上它们存储在模式为 `0600` 的文件中，在 Windows 上存储在继承你用户配置文件目录访问控制的文件中。见[凭据管理](https://code.claude.com/docs/en/authentication.md#credential-management)

> [!WARNING]
>
> **Windows WebDAV 安全风险**：在 Windows 上运行 Claude Code 时，我们建议不要启用 WebDAV，也不要让 Claude Code 访问 `\\*` 这类可能包含 WebDAV 子目录的路径。由于安全风险，[Microsoft 已弃用 WebDAV](https://learn.microsoft.com/en-us/windows/whats-new/deprecated-features#:~:text=The%20Webclient%20\(WebDAV\)%20service%20is%20deprecated)。启用 WebDAV 可能让 Claude Code 绕过权限系统向远程主机发起网络请求。

**处理不受信任内容的最佳实践**：

1. 在批准前审查建议的命令
2. 避免将不受信任的内容直接通过管道传给 Claude
3. 验证对关键文件的建议更改
4. 使用虚拟机（VM）运行脚本和发起工具调用，尤其是在与外部 Web 服务交互时
5. 通过 `/feedback` 报告可疑行为

> [!WARNING]
>
> 虽然这些防护显著降低了风险，但没有系统能完全免受所有攻击。使用任何 AI 工具时，请始终保持良好的安全实践。

## MCP 安全

你可以将 Claude Code 连接到 Model Context Protocol（MCP）服务器。项目范围的服务器在 `.mcp.json` 中定义，你可以将其签入版本控制。位于[其他范围](https://code.claude.com/docs/en/mcp.md#mcp-installation-scopes)的服务器和 [claude.ai 连接器](https://code.claude.com/docs/en/mcp.md#how-connectors-reach-claude-code)在仓库之外配置，插件也可以添加服务器，因此审查 `.mcp.json` 并不能看到会话可以加载的所有服务器。要限制你组织中运行的服务器，见[托管 MCP 配置](https://code.claude.com/docs/en/managed-mcp.md)。

我们鼓励你自行编写 MCP 服务器，或使用来自你信任的提供商的 MCP 服务器。你可以为 MCP 服务器配置 Claude Code 权限。Anthropic 在将连接器加入 [Anthropic Directory](https://claude.ai/directory) 之前会按[收录标准](https://claude.com/docs/connectors/building/review-criteria)审查，但不会对任何 MCP 服务器进行安全审计或管理。

## IDE 安全

关于在 IDE 中运行 Claude Code 的更多信息，见[内置 IDE MCP 服务器](https://code.claude.com/docs/en/vs-code-settings.md#the-built-in-ide-mcp-server)。

## 云执行安全

当你使用[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)时，还有额外的安全控制。默认情况下，会话在 Anthropic 管理的隔离虚拟机（VM）中运行其 shell 命令和文件编辑。你的组织路由到[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)的会话在你自己的基础设施上运行，在那里隔离、网络出口和 git 凭据由你的部署负责。在 Anthropic 托管的环境中：

* **网络访问控制**：会话 VM 的网络访问默认受限，可配置为禁用或只允许特定域名。每个级别下会话可以访问什么，见[访问级别](https://code.claude.com/docs/en/cloud-environments.md#access-levels)
* **凭据保护**：GitHub 凭据加密存储在 Anthropic 的服务器上，绝不会进入会话 VM。VM 持有一个仅作用于该会话的短期凭据，GitHub 流量经过一个在服务器端附加 GitHub 凭据的 [Anthropic 代理](https://code.claude.com/docs/en/cloud-environments.md#github-proxy)。关于你如何授予访问权限，见 [GitHub 认证选项](https://code.claude.com/docs/en/claude-code-on-the-web.md#github-authentication-options)
* **推送限制**：[GitHub 代理](https://code.claude.com/docs/en/cloud-environments.md#github-proxy)拒绝删除分支，以及推送分支以外的任何东西（例如标签）。GitHub 通过将你的仓库分支保护规则和规则集（rulesets）应用于你连接的 GitHub 访问权限，来决定会话可以更新哪些分支。该访问权限可以绕过的规则不会阻止会话推送
* **审计日志**：云会话中的所有操作都会为合规和审计目的记录日志
* **自动清理**：会话 VM 在一段不活动时间后被回收
* **删除**：你可以随时[删除会话](https://code.claude.com/docs/en/claude-code-on-the-web.md#delete-sessions)。Anthropic 为云会话存储什么，见[云执行数据流](https://code.claude.com/docs/en/data-usage.md#cloud-execution-data-flow-and-dependencies)

关于云执行的更多细节，见[在云中使用 Claude Code](https://code.claude.com/docs/en/claude-code-on-the-web.md)。

[远程控制（Remote Control）](https://code.claude.com/docs/en/remote-control.md)会话的工作方式不同：Web 界面连接到在你本地机器上运行的 Claude Code 进程。所有代码执行和文件访问都留在本地，会话流量通过 TLS 经 Anthropic API 传输；连接期间，会话转录存储在 Anthropic 服务器上以跨设备同步对话，详见[连接与安全](https://code.claude.com/docs/en/remote-control.md#connection-and-security)。不涉及云 VM 或沙箱。该连接使用多个短期的、范围很窄的凭据，每个凭据仅用于特定目的并独立过期，以限制任何单个凭据泄露的影响范围。

## 安全最佳实践

### 处理敏感代码

* 在批准前审查所有建议的更改
* 对敏感仓库使用项目特定的权限设置
* 为了获得额外隔离，在[沙箱运行时](https://code.claude.com/docs/en/sandbox-environments.md#sandbox-runtime)或[开发容器](https://code.claude.com/docs/en/devcontainer.md)内运行整个 Claude Code（本地模式）进程
* 定期用 `/permissions` 审计你的权限设置

### 团队安全

* 使用[托管设置](https://code.claude.com/docs/en/settings.md#where-settings-live)强制执行组织标准
* 通过版本控制共享已批准的权限配置
* 对团队成员进行安全最佳实践培训
* 通过 [OpenTelemetry 指标](https://code.claude.com/docs/en/monitoring-usage.md)监控 Claude Code 使用情况
* 用 [`ConfigChange` 钩子](https://code.claude.com/docs/en/hooks#configchange)审计或阻止会话期间的设置更改

### 报告安全问题

如果你发现 Claude Code 中的安全漏洞：

1. 不要公开披露它
2. 通过我们的 [HackerOne 项目](https://hackerone.com/4f1f16ba-10d3-4d09-9ecc-c721aad90f24/embedded_submissions/new)报告
3. 包含详细的复现步骤
4. 在我们处理问题期间给予时间，再公开披露

## 相关资源

* [安全指南插件](https://code.claude.com/docs/en/security-guidance.md)：让 Claude 在会话期间审查并修复其自身代码更改中的漏洞
* [`/security-review`](https://code.claude.com/docs/en/commands#all-commands)：对当前分支上的更改运行按需的安全检查
* [沙箱环境](https://code.claude.com/docs/en/sandbox-environments.md)：比较各种隔离方式，并为你的威胁模型选择一种
* [沙箱](https://code.claude.com/docs/en/sandboxing.md)：为 Bash 命令提供文件系统和网络隔离
* [权限](https://code.claude.com/docs/en/permissions.md)：配置权限和访问控制
* [监控使用情况](https://code.claude.com/docs/en/monitoring-usage.md)：跟踪和审计 Claude Code 活动
* [开发容器](https://code.claude.com/docs/en/devcontainer.md)：安全、隔离的环境
* [Anthropic Trust Center](https://trust.anthropic.com)：安全认证与合规
* [CISO 的智能体 AI 指南](https://claude.com/blog/ciso-guide-to-agentic-ai)：安全负责人评估智能体 AI 部署的框架
