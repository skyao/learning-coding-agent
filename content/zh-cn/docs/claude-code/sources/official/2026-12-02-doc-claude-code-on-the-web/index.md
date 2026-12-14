---
title: "在云端使用 Claude Code"
linkTitle: "云端运行"
date: 2026-12-02
originalTitle: "Use Claude Code in the cloud"
sourceUrl: "https://code.claude.com/docs/en/claude-code-on-the-web"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [运行环境, 产品形态, 协作流程, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：云端会话运行在 Anthropic 管理的基础设施上，也可路由到组织自托管环境，合上笔记本后仍继续运行；它计入套餐用量，云 VM 不单独收费，面向 Pro、Max、Ultra、Team 以及部分 Enterprise 席位。可从浏览器 claude.ai/code、移动端 Code 标签、桌面应用、终端 claude --cloud 和云端定时任务启动；会话可用 --teleport 拉回终端，但不能把已有终端会话推到云端。GitHub 通过 GitHub App 或 /web-setup 连接，Anthropic 托管环境中凭据留在服务端，由 GitHub 代理附加，不进入 VM。支持 Auto-fix：监听 PR 的 CI 失败和评论，明确的修复直接推送，含糊的先询问，但 GitHub 不为合并冲突发 webhook。隔离方面，默认在隔离 VM 中运行，网络默认受限，git 凭据和签名密钥留在沙箱外。

**保留理由**：给出云端执行形态的启动入口、本地与云端的会话迁移、凭据代理与网络隔离，以及 PR 自动修复的触发与边界。

---

在云端使用 Claude Code

> 从浏览器、手机、桌面应用或终端在云端运行 Claude Code 会话，用 `--cloud` 和 `--teleport` 迁移会话，并自动修复拉取请求。

> [!NOTE]
>
> 云端会话（cloud session）在 Pro、Max、Ultra 和 Team 套餐上可用，Enterprise 用户需具备高级席位（premium seats）或 Chat + Claude Code 席位。如果[自定义角色](https://support.claude.com/en/articles/13930452)管辖你的访问权限，你还需要一个带云端会话权限的角色，才能从浏览器、应用或终端在 Anthropic 的基础设施上启动会话。请让 Owner 在 [**Organization settings > Roles**](https://claude.ai/admin-settings/roles) 把它加到你的某个角色里。

云端会话是运行在云基础设施上的 Claude Code 会话。默认运行在 Anthropic 管理的基础设施上；被路由过去时，则运行在组织的[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)上。

会话在你合上笔记本后仍会继续运行，你可以从任何设备查看或引导它。它与你其他的 Claude 和 Claude Code 用量一起计入套餐的使用限额，云端 VM 不单独收费。

要让云端会话从 GitHub 克隆你的代码并推送分支，请用下面 [GitHub 连接方式](#github-authentication-options) 之一连接 GitHub。如果你的仓库在 GitLab、Bitbucket 或其他托管平台上，请参阅[平台限制](#limitations)了解哪些能做。

你可以从以下任一界面启动云端会话：

* **浏览器**：[claude.ai/code](https://claude.ai/code)，也叫 Claude Code on the web
* **手机**：[Claude 应用](https://code.claude.com/docs/en/mobile.md)中的 **Code** 标签
* **桌面应用**：在[启动会话](https://code.claude.com/docs/en/desktop.md#run-long-running-tasks-in-the-cloud)时，于环境选择器的 **Cloud** 下选择一个环境
* **终端**：[`claude --cloud`](#from-terminal-to-cloud)
* **云端定时任务**：[定时和触发的运行](https://code.claude.com/docs/en/routines.md)每次都作为云端会话运行

设置好之后，用本页在终端与云端之间移动工作、管理和共享会话、为拉取请求开启自动修复，以及排查问题。

> [!NOTE]
>
> 以下情况在其他页面介绍：
>
> * **启动第一个云端会话**：[云端会话入门](https://code.claude.com/docs/en/web-quickstart.md)会连接 GitHub，并在浏览器中带做一遍任务
> * **为一项工作开多个云端会话**：[项目](https://code.claude.com/docs/en/claude-projects.md)（project）让 Claude 替你启动并跟踪它们
> * **从另一台设备引导本地会话**：终端、IDE 或桌面应用里选择 **Local** 的会话运行在你的机器上，[远程控制](https://code.claude.com/docs/en/remote-control.md)（Remote Control）让你能从手机或浏览器访问它们

## 云端环境

每个云端会话都运行在一个[云端环境](https://code.claude.com/docs/en/cloud-environments.md)中，即控制网络访问、环境变量和安装脚本的已保存配置。

* **你的第一个环境**：如果还没有，引导流程会创建一个网络访问为 [**Limited**](https://code.claude.com/docs/en/cloud-environments.md#access-levels) 的 **Default** 环境。它在你的套餐下如何工作，见[默认环境](https://code.claude.com/docs/en/cloud-environments.md#the-default-environment)
* **会话使用哪个环境**：当你有多个环境时，会话如何选择，见[默认环境](https://code.claude.com/docs/en/cloud-environments.md#the-default-environment)
* **更改会话在启动时能访问或能运行什么**：见[配置云端环境](https://code.claude.com/docs/en/cloud-environments.md)
* **无需任何配置就已安装的内容**：见[已安装的工具](https://code.claude.com/docs/en/cloud-environments.md#installed-tools)

## GitHub 认证选项

云端会话需要访问你的 GitHub 仓库，以克隆代码和推送分支。可以通过两种方式授予访问权限：

| 方式 | 如何连接 | 会话可访问的仓库 | 适用场景 |
| :- | :- | :- | :- |
| **GitHub App** | 在[网页引导](https://code.claude.com/docs/en/web-quickstart.md)中授权 Claude GitHub App | 任何公开仓库，以及安装了 Claude GitHub App 的私有仓库 | 浏览器引导；想用[自动修复](#auto-fix-pull-requests)的团队 |
| **`/web-setup`** | 在终端运行 `/web-setup`，把本地 `gh` CLI 令牌发送到你的 Claude 账户 | 你的 `gh` 令牌能访问的任何仓库，无论是否安装 Claude GitHub App | 已经在用 `gh` 的个人开发者 |

以下功能依赖于在仓库上安装 Claude GitHub App：

* **自动修复**：在仓库上安装 Claude GitHub App 也就为该仓库中的拉取请求启用了[自动修复](#auto-fix-pull-requests)
* **项目**：[项目](https://code.claude.com/docs/en/claude-projects.md)（project）中的线程需要在其克隆的每个仓库上安装 Claude GitHub App，无论你用哪种方式连接。见[设置 GitHub 访问](https://code.claude.com/docs/en/claude-projects.md#set-up-github-access)

在 Anthropic 托管的环境中，你的 GitHub 凭据加密保存在 Anthropic 的服务器上，从不进入会话的 VM。VM 中的 GitHub 操作经由 [GitHub 代理](https://code.claude.com/docs/en/cloud-environments.md#github-proxy)完成，由它在服务端附加凭据。

`/web-setup` 的完整操作步骤，包括它存储什么以及如何移除，见[从终端连接](https://code.claude.com/docs/en/web-quickstart.md#connect-from-your-terminal)。

> [!NOTE]
>
> 启用了[零数据保留](https://code.claude.com/docs/en/zero-data-retention.md)（Zero Data Retention）或应用了 [HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md)的组织，不能使用 `/web-setup` 或其他云端会话功能。使用[客户管理的加密密钥](https://platform.claude.com/docs/en/manage-claude/cmek)（CMEK）的组织也不能启动云端会话。

### Team 和 Enterprise 的快速设置

快速设置（Quick setup）是一项组织设置，可减少成员在 GitHub 和环境设置中的步骤。在 Team 和 Enterprise 套餐上默认关闭。

开启后，对成员来说有以下变化：

* **`/web-setup`**：成员可以用 `/web-setup` 连接 GitHub。该设置关闭时，此命令是隐藏的
* **GitHub App 提示**：浏览器引导会跳过 Claude GitHub App 的安装提示
* **第一个环境**：浏览器引导会为成员创建 [**Default** 环境](https://code.claude.com/docs/en/cloud-environments.md#the-default-environment)，而不是显示环境表单

由 [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control) 在 [**Organization settings > Claude Code**](https://claude.ai/admin-settings/claude-code) 用 **Quick setup** 开关开启。

## 在终端与云端之间移动任务

这些工作流需要登录同一 claude.ai 账户的 [Claude Code CLI](https://code.claude.com/docs/en/quickstart.md)。你可以从终端启动新的云端会话，或把云端会话拉回终端在本地继续。云端会话即使你合上笔记本也会保留，你可以随时从任何地方（包括 Claude 手机应用）查看它们。

> [!NOTE]
>
> 在 CLI 侧，会话交接是单向的：你可以用 `--teleport` 把云端会话拉到终端，但不能把已有的终端会话推到云端。带任务描述的 `--cloud` 会为当前仓库创建一个新的云端会话。配合 `-p` 和会话 ID 或 claude.ai/code URL 使用时，它则是[向该已有会话排队一条消息](https://code.claude.com/docs/en/claude-code-on-the-web.md#send-follow-ups-from-the-cli)。
>
> 要把[桌面应用](https://code.claude.com/docs/en/desktop.md#continue-in-another-surface) Code 标签里的本地会话发送到云端，请在会话菜单中选择 **Continue in cloud**。

### 从终端启动云端会话

在命令行用 `--cloud` 标志启动云端会话：

```bash
claude --cloud "Fix the authentication bug in src/auth/login.ts"
```

这会在 claude.ai 上创建一个新的云端会话。云端 VM 克隆的是当前目录的 GitHub 远程仓库和你当前所在的分支，而不是你的本地检出，所以如果你有本地提交，请先推送。Claude Code 改为上传本地仓库而非克隆的情况，见[发送没有 GitHub 的本地仓库](#send-local-repositories-without-github)。如果终端打印 `Branch <name> is not on GitHub`，见[分支不在 GitHub 上](#branch-is-not-on-github)。

`--cloud` 一次只作用于一个仓库。任务在云端运行，你可以继续在本地工作。旧的 `--remote` 写法仍然有效，作为 `--cloud` 的已弃用别名。

> [!NOTE]
>
> `--cloud` 创建云端会话。`--remote-control` 与它无关：它让你从 claude.ai 或 Claude 应用监控和引导本地 CLI 会话。见[远程控制](https://code.claude.com/docs/en/remote-control.md)。

在 claude.ai 或 Claude 手机应用打开会话，查看进度或直接交互。

如果 Claude 提出问题而会话空闲下来，你回来后仍然可以回答，直到[环境过期](#environment-expired)，会话会从你的回答继续。

#### 云端任务的技巧

**本地规划、云端执行**：对于复杂任务，先以 plan 模式启动 Claude 一起商量做法，再把工作发到云端：

```bash
claude --permission-mode plan
```

在 plan 模式中，Claude 读取文件、运行命令来探索，并提出方案而不编辑源代码。满意之后，把方案保存到仓库、提交并推送，好让云端 VM 能克隆它。然后启动云端会话自主执行：

```bash
claude --cloud "Execute the migration plan in docs/migration-plan.md"
```

**并行运行任务**：每条 `--cloud` 命令都会创建自己的云端会话，独立运行。你可以启动多个任务，它们会在各自的会话中同时运行：

```bash
claude --cloud "Fix the flaky test in auth.spec.ts"
claude --cloud "Update the API documentation"
claude --cloud "Refactor the logger to use structured output"
```

会话完成后，你可以从 claude.ai/code 创建 PR，或[把会话传回](#from-cloud-to-terminal)终端继续工作。

#### 发送没有 GitHub 的本地仓库

当你在一个没有 git 远程仓库的仓库中运行 `claude --cloud`，或在一个未安装 Claude GitHub App 的 github.com 仓库中运行时，Claude Code 会把你的本地仓库打包，直接上传到云端会话。即使你通过 `/web-setup` 连接了 GitHub，也是如此。

为完整克隆时，打包内容包含你所有分支上的仓库历史，以及对已跟踪文件的未提交更改。

敏感文件中的未提交更改如何处理，取决于你的平台：

* **macOS、Linux 和 WSL**：Claude Code 不会上传对名称类似凭据或密钥的文件的未提交更改。这包括 `.env` 文件、Terraform 的 `*.tfvars` 文件，以及 `id_rsa`、`*.pem` 这类密钥文件。由 Git LFS 这类 git filter 管理的文件的未提交更改也不会上传。一条 `Left on this machine:` 提示会列出被留下的文件，会话从每个文件的已提交版本开始，若没有已提交版本则不包含该文件。
* **原生 Windows**：对已跟踪文件的未提交更改会原样上传，无论文件名是什么。不想带进云端会话的编辑，请在启动前 stash 或还原。

若要在 Claude Code 本会从远程克隆时仍上传打包，请设置 `CCR_FORCE_BUNDLE=1`：

```bash
CCR_FORCE_BUNDLE=1 claude --cloud "Run the test suite and fix any failures"
```

打包的仓库必须满足这些限制：

* 该目录必须是至少有一次提交的 git 仓库
* 打包的仓库必须小于 100 MB。更大的仓库会退化为只打包当前分支，再退化为工作区单个压扁的快照，如果快照仍然过大则失败
* 未跟踪的文件不会包含在内；运行 `git add` 加入你想让云端会话看到的文件
* 在 macOS、Linux 和 WSL 上，当 Claude Code 无法沿用某项影响哪些属性规则作用于你的文件的 git 设置时（例如在某个被包含的配置文件中设置的 `core.attributesFile`），它会拒绝上传。[拒绝信息](https://code.claude.com/docs/en/errors.md#the-repository-upload-cant-follow-a-git-setting)会写出该设置和解决办法
* 从打包创建的会话只有在你的 [GitHub 连接](#github-authentication-options)对该仓库有推送权限时，才能推回 GitHub 远程仓库

在 macOS、Linux 和 WSL 上，上传还需要 git 2.31 或更高版本以及它支持的检出布局；而在原生 Windows 上，Claude Code 上传时不做这两项检查。检出不满足这些要求时，Claude Code 不会启动会话。它会打印一条包含 `Not uploading this working tree:` 的错误，写出原因，并说明要改什么。常见原因如下：

* **git 版本过旧**：安装的 git 早于 2.31。升级 git，然后重试。
* **上传不支持的检出布局**：你在子模块中启动，在使用 `git clone --separate-git-dir`、`--shared` 或 `--reference` 创建的克隆中启动，在设置了 `core.worktree` 的检出中启动，或在把引用保存在 reftable 格式中的仓库里启动。请改为从用普通 `git clone` 创建的克隆的主检出启动。
* **带稀疏检出的链接工作树**：`git sparse-checkout` 把设置写到工作树自己的 `config.worktree` 文件，上传不接受该文件，因此带这些设置的工作树不会被上传，Claude Code 用 [`worktree.sparsePaths`](https://code.claude.com/docs/en/settings-reference#worktree-sparsepaths) 创建的工作树同样不会被上传。请改为从仓库的主检出启动。
* **git 配置保存在工作树内**：你的 git 配置包含位于检出内的文件，例如一条指向仓库内部的 `include.path` 条目。把该文件移到工作树之外或去掉这条 include，然后重试。

在 macOS、Linux 和 WSL 上，用 `git clone --filter` 创建的部分克隆会作为其工作区的快照上传，不带历史，只要该克隆在本地保留了每个已跟踪文件。

对于 `claude --cloud`，如果仓库在 GitHub 上，你可以避免上传及其各项要求：推送你的分支，在仓库上安装 Claude GitHub App，然后重新启动会话，让会话从 GitHub 克隆。

### 从 CLI 发送后续消息

云端会话一旦运行起来，无论它在哪执行，你都可以在任何用 `claude auth login` 登录的机器上，从 `claude` CLI 给它发一条后续消息。CLI 用你的 Anthropic 账户凭据认证，不发送任何本地会话状态，所以该命令不需要在启动会话的那台机器上运行。

该命令发送一条消息后退出：

```bash
claude -p "your message" --cloud <session-id>
```

CLI 把消息排入会话后立即退出，不等回复。用它来引导长时间运行的会话、在当前步骤还没完成时排入下一步，或从 [CI 脚本](https://code.claude.com/docs/en/self-hosted-environments-testing.md#run-the-test-loop)发送后续消息。你也可以通过 stdin 管道传入消息，而不作为参数：`echo "your message" | claude -p --cloud <session-id>`。

`<session-id>` 可以传裸 ID，例如 `session_...` 或 `cse_...`，也可以传会话的 `claude.ai/code/<id>` URL，带不带协议和查询串都行。在 claude.ai/code 的会话列表中可找到该 ID。

> [!NOTE]
>
> `--cloud` 需要 Anthropic 账户。当 Claude Code 被配置为使用 Amazon Bedrock、Google Cloud 的 Agent Platform 或其他第三方提供方时，该功能不可用。仅通过 `ANTHROPIC_BASE_URL` 配置的 [LLM 网关](https://code.claude.com/docs/en/llm-gateway)在这项检查中不算第三方提供方，但你仍需用 `claude auth login` 登录。你的组织的 `allow_remote_sessions` 策略也必须启用。Owner 可以在 claude.ai/admin-settings/claude-code 的 Claude Code 管理设置中开启它。

#### 输出

成功时，命令打印会话 ID 和一个查看会话的链接：

```
Sent to cloud session.
Session ID: session_01HJKLMNOPQRSTUVWXYZ
View: https://claude.ai/code/session_01HJKLMNOPQRSTUVWXYZ?from=cli&m=0
```

传入 `--output-format json` 可获得机器可读的结果：成功时为 `{ok, session_id, url}`，发送失败时为 `{ok: false, session_id, error}`，例如会话不存在或已归档。配置错误（例如不受支持的提供方或组织策略被关闭）会打印到 stderr，不输出 JSON。`--output-format stream-json` 不支持与 `--cloud <session-id>` 一起使用。

如果发送失败，见[向云端会话发送时的错误](#errors-when-sending-to-a-cloud-session)。

### 在终端中继续云端会话

用以下任一方式把云端会话拉进终端：

* **使用 `--teleport`**：在命令行运行 `claude --teleport` 打开交互式会话选择器，或运行 `claude --teleport <session-id>` 直接恢复某个会话。[`--resume`](https://code.claude.com/docs/en/sessions#resume-a-session) 是从本机的本地历史重开一段对话，不会列出云端会话。
* **使用 `/teleport`**：在已有的 CLI 会话中运行 `/teleport` 或 `/tp`，打开同一个会话选择器，无需重启 Claude Code。
* **从 `/tasks`**：运行 `/tasks` 查看你的后台会话，然后按 `t` 传送到其中一个。
* **从 claude.ai/code**：在会话菜单中选择 **Open in > Terminal (copy command)**，再把命令粘贴到终端。
* **从云端会话内部**：输入 `/teleport`，Claude Code 会回复该会话对应的确切 `claude --teleport <session-id>` 命令，可直接在仓库的检出中运行。

传送会话时，Claude 会确认你在正确的仓库中，并把对话加载到你的终端。要连会话的分支一起获取，请检查[要求](#teleport-requirements)，然后运行 `claude --teleport`。

> [!NOTE]
>
> 如果 Claude Code 已经[压缩](https://code.claude.com/docs/en/context-window.md#what-survives-compaction)了云端会话（在长会话中它会自动这样做），被它总结的更早消息不会复制到你的终端。Claude 从摘要继续。要读原始消息，请在 claude.ai 或 Claude 手机应用的云端会话中向上滚动。

终端得到的是会话自己的一份副本：那里新做的工作留在本地，不会出现在 claude.ai 或 Claude 手机应用的云端会话中。传送后仍想从手机引导，请在本地会话中启动 [`/remote-control`](https://code.claude.com/docs/en/remote-control)。

#### 传送的要求

传送会话前，请检查这些要求。

| 要求 | 详情 |
| - | - |
| 干净的 git 状态 | 先提交你的更改，或在传送提示你时 stash 它们。 |
| 正确的仓库 | 你必须从同一仓库（不是 fork）的检出中运行 `--teleport`。如果你从其他仓库的检出中运行，Claude Code 会显示一条错误，写出会话所属的仓库和你所用检出的仓库。如果 Claude Code 无法把你的远程解析为主机名，例如 `git@work:owner/repo.git` 这样的 SSH 主机别名，它会请你确认，当远程的 owner 和仓库名与会话的仓库匹配时接受该检出。 |
| 分支可用 | 云端会话用到的分支必须已推送到远程。如果 `claude --teleport` 打印 `was not checked out`，请停掉 Claude 仍在你的检出中运行的命令，然后在你自己的终端中运行它打印的 git 命令。 |
| 同一账户 | 你必须已通过云端会话所用的同一 claude.ai 账户认证。 |

传送时拉取会话的分支，这个拉取绝不在你的终端中等待输入。如果 git 或 ssh 会询问密码、密钥口令或确认新的 SSH 主机，拉取会失败，随后只有你的本地克隆已含该分支时检出才能完成。对于两种 SSH 情况，请把密钥加载到 `ssh-agent`，并先手动运行一次 `git fetch` 记录主机。

#### `--teleport` 不可用

传送需要 claude.ai 订阅认证。找出符合你的情况：

* **你用 API 密钥或 Console 账户登录**：在你的 shell 中运行 `claude auth login`，然后用 claude.ai 登录
* **错误中写出了提供方**：云端会话无法通过第三方提供方使用。见[错误表](#errors-when-sending-to-a-cloud-session)
* **你通过组织登录 claude.ai**：询问 [Owner](https://code.claude.com/docs/en/server-managed-settings.md#access-control)[云端会话是否已开启](https://code.claude.com/docs/en/errors.md#cloud-sessions-are-disabled-by-your-organizations-policy)

## 使用会话

会话出现在 claude.ai/code 的侧边栏中。在那里你可以审查更改、与队友共享、归档已完成的工作，或永久删除会话。

### 云端会话中的权限模式

云端会话的[权限模式](https://code.claude.com/docs/en/permission-modes.md)在[模式下拉菜单](https://code.claude.com/docs/en/permission-modes.md#switch-permission-modes)中选择，创建任务时和会话运行期间都可以选。

在以下两种情况恢复会话时，Claude Code 会用该会话当时所在的权限模式：

* 重新打开一个 Anthropic 托管[环境已过期](#environment-expired)的会话
* 给一个被自托管 runner [在空闲时释放](https://code.claude.com/docs/en/self-hosted-environments-reference.md#runner-cli-flags)的会话发送消息

### 从云端会话使用你电脑上的文件夹

把你的 Mac 或 Linux 电脑连接到云端会话，让 Claude 能使用只在那台电脑上的工具和文件。例如，云端机器没有 Xcode，但 Claude 可以在你的 Mac 上运行 Xcode 构建、读取结果，并继续在云端工作。

会话在云端运行，但通过 Claude Desktop 触达你的电脑。请让应用在你的电脑上保持打开，否则云端会话无法访问你的工具和文件。

> [!NOTE]
>
> 你可以在 Pro、Max 和 Ultra 套餐上，在你自己启动的、不在[项目](https://code.claude.com/docs/en/claude-projects.md)中的会话里连接一台电脑。需要 [Claude Desktop](https://code.claude.com/docs/en/desktop.md) v5.11492.5 或更高版本。
>
> 要在你自己的电脑上运行会话并从其他设备访问它们，请改用[远程控制](https://code.claude.com/docs/en/remote-control.md)。

#### 设置 Claude Desktop

要让云端会话能连接你的电脑，在 Claude Desktop 中打开 **Settings > Code** 或 **Settings > Claude Code**，滚动到 **Remote Control** 分组，做这些更改：

* 打开 **Let your phone and claude.ai start sessions here** 开关。
* 打开 **Let cloud sessions run commands here in auto mode** 开关，然后选择 **Allow** 按钮。即使不在 auto 模式下，也需要这个开关。
* 如果你想让 Claude 在其中工作的文件夹（例如你的 Xcode 项目）不在 **Folders** 列表中，请选择 **Add folder** 按钮。

![Claude Desktop 的设置窗口，侧边栏中选中了 Code，滚动到 Remote Control 分组。Let your phone and claude.ai start sessions here 开关和 Let cloud sessions run commands here in auto mode 开关都已打开。在它们下方，Folders 列表显示一个文件夹 MyApp，以及 Add folder 按钮。](images/img-01-a96fbc.webp)

#### 把会话连接到你的电脑

启动一个新的云端会话，发送一个请求，例如「Run the Xcode build on my Mac」。如果 Claude 询问你是否信任该会话的仓库，请检查列表并确认。随后 Claude 请求使用你电脑上的一个文件夹。在选择 **Allow** 按钮之前，请了解连接会带来什么变化：

* **Claude 使用哪些文件**：Claude 使用该文件夹中的文件，它们与会话在云端的仓库副本是分开的。如果该文件夹是会话可推送的 GitHub 仓库的克隆，请让 Claude 推送它的云端更改，再拉取到该文件夹。
* **Claude 能到达什么**：命令在该文件夹中启动，但 Claude 能触达它之外的文件。在 [auto 模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)下，它不先询问就运行命令和编辑文件；在 [plan 模式](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)下，它可以不询问就运行命令。要限制 Claude，请在你电脑上的 `~/.claude/settings.json` 中加入[拒绝规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)，并为 shell 命令开启[沙箱](https://code.claude.com/docs/en/sandboxing.md)。
* **共享与登录**：你不能共享该会话，它只在[受信任的设备](https://code.claude.com/docs/en/remote-control.md#trusted-devices)上打开，所以尚未受信任的浏览器或桌面应用会要求你重新登录。你断开连接后，这两项限制仍保留在会话上。

要在 claude.ai 或 Desktop 中断开你的电脑，选择会话顶部的它的标签，然后选择 **Disconnect** 按钮。

### 审查更改

Claude 把更改推送到分支后，聊天旁面板中的 **Changes** 卡片会显示增加和删除的行数，例如 `+42 -18`。点击 **Changes** 卡片上的行数可打开 diff 视图。

* 面板隐藏时，点击会话标题栏中的 **Activity panel** 或 **Show session rail**，或点击该栏 **⋮** 菜单中的 **Show session rail** 来显示它。
* 你也可以[把 **Changes** 作为窗格打开](https://code.claude.com/docs/en/desktop.md#arrange-your-workspace)。

在 diff 视图中，你可以对行发表评论，并与其他分支比较：

* **评论**：在特定行上留行内评论，然后把评论随下一条消息发给 Claude
* **比较**：diff 视图默认把会话的更改与其基础分支比较。要与仓库中任何其他分支比较，选择 **Compare against** 并挑一个

Claude Code 从原始 git blob 内容计算这些 diff，所以仓库中配置的 diff 驱动和 `textconv` 过滤器不适用。

这些步骤在其他地方介绍：

* **完整操作过程，包括创建 PR**：见[审查与迭代](https://code.claude.com/docs/en/web-quickstart.md#review-and-iterate)
* **让 Claude 自动监控 PR 的 CI 失败和评审意见**：见[自动修复拉取请求](#auto-fix-pull-requests)

#### 排查 diff 视图中缺失的文件

与基础分支比较时，你预期存在的文件可能不在 diff 视图的文件列表中：

* **还没有推送更改**：列表包含 Claude 自己的编辑，但不含 Claude 运行的命令（例如格式化工具）所做的更改
* **已推送更改**：列表包含已推送的提交，但不含最后一次推送之后的更改

要把缺失的更改加入列表，请让 Claude 提交并推送。

### 管理上下文

云端会话支持会产出文本输出的[内置命令](https://code.claude.com/docs/en/commands.md)。只在终端界面中运行的命令（如 `/resume`）不可用。在终端中打开选择器或面板的命令，在云端会话中行为不同：

* **`/model`、`/effort`、`/color` 和 `/rename`**：把值作为参数传入，例如 `/model sonnet`，而不是打开终端的选择器或滑块。参数形式遵循各命令的[可用性说明](https://code.claude.com/docs/en/commands.md#all-commands)。
* **`/fast`**：当 [fast 模式在你的账户上可用](https://code.claude.com/docs/en/fast-mode.md#requirements)时，为会话切换 [fast 模式](https://code.claude.com/docs/en/fast-mode.md#use-fast-mode-in-cloud-sessions)。需要会话环境中 Claude Code v2.1.271 或更高版本。
* **`/config`**：在 claude.ai/code 的浏览器中，它打开 **Settings > Code** 而不是设置某个值。要为云端会话更改设置，请在环境上设置[环境变量](https://code.claude.com/docs/en/cloud-environments.md#set-environment-variables)。在只有一个仓库、且不在[项目](https://code.claude.com/docs/en/claude-projects.md)线程中的会话里，改为把键提交到该仓库的 `.claude/settings.json`。[云端会话中的设置](https://code.claude.com/docs/en/settings.md#settings-in-cloud-sessions)列出了每个会话会读取什么。

在不在[项目线程](https://code.claude.com/docs/en/claude-projects.md#choose-models-and-let-claude-manage-context)中的云端会话里管理上下文：

| 命令 | 在云端会话中可用 | 说明 |
| :- | :- | :- |
| `/compact` | 是 | 总结对话以释放上下文。接受可选的重点指令，如 `/compact keep the test output` |
| `/context` | 是 | 显示上下文窗口中当前有什么 |
| `/clear` | 是 | 在同一云端会话中开启一个上下文为空的对话 |

在这些模型上，云端会话可能在压缩之前就到达上下文上限：

* Claude Haiku 4.5、Claude Sonnet 4.5、Claude Opus 4.5 及更早的模型
* 启用[扩展上下文](https://code.claude.com/docs/en/model-config.md#extended-context)的 Sonnet 4.6 和 Opus 4.6

在其他模型上，云端会话会在对话填满[自动压缩窗口](https://code.claude.com/docs/en/model-config.md#set-the-auto-compact-window)之前自动压缩。要在任何模型上更早压缩，请在你的[环境变量](https://code.claude.com/docs/en/cloud-environments.md#set-environment-variables)中通过 [`CLAUDE_CODE_AUTO_COMPACT_WINDOW`](https://code.claude.com/docs/en/env-vars) 设置一个更小的窗口，例如 `150000`。

#### 使用子代理和代理团队

Claude 可以用 Agent 工具生成[子代理](https://code.claude.com/docs/en/sub-agents.md)（subagent），把研究或并行工作分到单独的上下文窗口，让主对话更轻。定义在你仓库 `.claude/agents/` 目录中的子代理会自动加载。对于项目，请查看[哪些线程会加载仓库的子代理](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories)。

[代理团队](https://code.claude.com/docs/en/agent-teams.md)（Agent teams）默认关闭，但可以通过在[环境变量](https://code.claude.com/docs/en/cloud-environments.md#set-environment-variables)中加入 `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` 来启用。

### 对话中的插件建议

对话中一张列出若干[插件](https://code.claude.com/docs/en/plugins/overview.md)的卡片（带 **Add** 按钮）表示 Claude 在为你的任务推荐插件。Claude 可以不经你要求就给出这些建议。你不必回应，无论怎样 Claude 都会继续任务。

#### 添加或移除建议的插件

选择插件上的 **Add**，即为你的 claude.ai 账户开启它，会话结束后它仍保持开启。要撤销，请从卡片中打开已添加的插件，选择 **Manage** 进入该插件在 claude.ai 上的页面，然后从该页面移除插件。

#### 关闭插件建议

要阻止 Claude 推荐插件，请用[权限规则](https://code.claude.com/docs/en/permissions.md#manage-permissions)拒绝 `SearchPlugins` 和 `SuggestPluginInstall` 工具。在只有一个仓库、且不在[项目](https://code.claude.com/docs/en/claude-projects.md)中的会话里，把规则提交到该仓库的 `.claude/settings.json`，在 `permissions.deny` 下列出这两个工具名：

```json
{
  "permissions": {
    "deny": ["SearchPlugins", "SuggestPluginInstall"]
  }
}
```

当适用于该会话的[托管设置](https://code.claude.com/docs/en/managed-settings.md)设置了 [`allowManagedPermissionRulesOnly`](https://code.claude.com/docs/en/settings-reference#allowmanagedpermissionrulesonly)时，Claude Code 会忽略仓库 `.claude/settings.json` 中的权限规则，包括这些拒绝规则。这种情况下，请把规则放进那些托管设置。其他配置（例如含多个仓库的会话，或项目中的云端线程）请见[哪些设置能到达云端会话](https://code.claude.com/docs/en/settings.md#settings-in-cloud-sessions)。

### 收回已排队的消息

如果你在 Claude 工作时发送消息，该消息会排队直到 Claude 读取它。要收回已排队的消息，点击它上面的 ✕。文本会回到消息框，你可以编辑它或发送其他内容。

如果 Claude 已经读过该消息，它就留在对话中。

### 共享会话

通过链接共享会话、接收者能读到什么，以及如何停止共享，见[共享云端会话或远程控制会话](https://code.claude.com/docs/en/share-sessions.md)。

### 归档会话

归档会话可把它从侧边栏的会话列表中移除。要归档一个会话，在侧边栏中悬停到它上面，打开它的 **⋯** 菜单，选择 **Archive**。

#### 找到已归档的会话

要查看已归档的会话，前往 [claude.ai/code/sessions](https://claude.ai/code/sessions) 并打开 **Archived** 标签。要把它放回侧边栏的会话列表，在该标签中悬停到它上面，打开它的 **⋮** 菜单，选择 **Unarchive**。

### 删除会话

删除会话会永久移除会话及其数据。此操作无法撤销。你可以从侧边栏、从会话菜单，或在你已归档后从 **Archived** 标签删除会话：

* **从侧边栏**：悬停到会话上，打开它的 **⋯** 菜单，选择 **Delete**
* **从会话菜单**：打开一个会话，选择会话标题旁的下拉菜单，选择 **Delete**
* **从 Archived 标签**：在 [**Archived** 标签](#find-an-archived-session)中悬停到会话上，打开它的 **⋮** 菜单，选择 **Delete**

删除会话前会请你确认。

## 自动修复拉取请求

Claude 可以监视拉取请求，并自动响应 CI 失败和评审意见。

> [!NOTE]
>
> 自动修复（Auto-fix）需要仓库上安装 Claude GitHub App。如果还没安装，请从 [GitHub App 页面](https://github.com/apps/claude)安装。

根据 PR 来自哪里以及你使用什么设备，有几种开启自动修复的方式：

* **在云端会话中创建的 PR**：在 claude.ai/code 打开该会话，在 [**Changes** 卡片](#review-changes)中找到拉取请求。打开 PR 标题旁的 **⋮** 菜单，开启 **Auto-fix**
* **从终端**：在该 PR 的分支上运行 [`/autofix-pr`](https://code.claude.com/docs/en/commands)。Claude Code 用 `gh` 检测到打开的 PR，生成一个云端会话，一步开启自动修复
* **从手机应用**：告诉 Claude 自动修复该 PR，例如「watch this PR and fix any CI failures or review comments」
* **任何已有的 PR**：把 PR URL 粘贴到会话中，告诉 Claude 自动修复它

要停止监视，在会话 [**Changes** 卡片](#review-changes)中该拉取请求的 **⋮** 菜单里关闭 **Auto-fix**，或告诉 Claude 停止监视该 PR。

在 PR Steward 处理你的拉取请求的仓库中，**Auto-fix** 开关不可用。对 PR Steward 正在监视的拉取请求请求自动修复会失败。见[自动修复不可用](https://code.claude.com/docs/en/pr-steward-troubleshooting.md#auto-fix-is-unavailable)。

### Claude 如何响应 PR 活动

自动修复启用后，Claude 会收到该 PR 的 GitHub 事件，包括新的评审意见和 CI 检查失败。对每个事件，Claude 都会调查并决定如何处理：

* **明确的修复**：如果 Claude 确信修复方案，且它与先前的指示不冲突，Claude 就做出更改、推送它，并在会话中说明做了什么
* **含糊的请求**：如果评审者的意见可能有多种解释，或涉及架构上重要的东西，Claude 会在行动前询问你
* **重复或无需操作的事件**：如果事件是重复的或不需要更改，Claude 会在会话中记下并继续

基础分支前进并造成合并冲突时，GitHub 不会发出 webhook，所以自动修复无法自行对冲突做出反应。要解决冲突，请打开会话让 Claude 变基。

作为解决评审意见线程的一部分，Claude 可能会在 GitHub 上回复这些线程。这些回复用你的 GitHub 账户发布，所以显示在你的用户名下，但每条回复都标注为来自 Claude Code，好让评审者知道它是代理写的，而不是你直接写的。

> [!WARNING]
>
> 如果你的仓库使用由评论触发的自动化，例如 Atlantis、Terraform Cloud，或运行在 `issue_comment` 事件上的自定义 GitHub Actions，请注意 Claude 可以代表你回复，从而可能触发这些工作流。启用自动修复前，请审查仓库的自动化，并考虑在 PR 评论可能部署基础设施或运行特权操作的仓库中关闭自动修复。

## 安全与隔离

默认情况下，云端会话在 Anthropic 管理的隔离 VM 中运行 shell 命令和文件编辑。你的组织路由到[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)的会话则运行在你自己的基础设施上，隔离和网络出口由你的部署负责。

* **网络访问控制**：在 Anthropic 托管的环境中，来自会话 VM 的网络访问默认受限，且可以完全关闭。访问级别、[默认允许的域名](https://code.claude.com/docs/en/cloud-environments.md#default-allowed-domains)，以及不经过允许列表的流量，见[网络访问](https://code.claude.com/docs/en/cloud-environments.md#network-access)。网络访问关闭后，Claude Code 仍能与 Anthropic API 通信，这可能让数据离开 VM。
* **凭据保护**：在 Anthropic 托管的环境中，git 凭据和签名密钥留在沙箱之外，由代理用限定范围的凭据代表会话进行认证。在自托管环境中，git 凭据由你的部署提供；见[配置 git](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#configure-git)
* **网络密钥**：在 Anthropic 托管的环境中，你[添加到云端环境](https://code.claude.com/docs/en/cloud-environments.md#add-network-secrets)的密钥同样留在沙箱之外，在请求离开会话后附加到匹配的请求上。自托管环境没有网络密钥

## 排查问题

会话中出现的运行时 API 错误，例如 `API Error: 500`、`529 Overloaded`、`429` 或 `Prompt is too long`，见[错误参考](https://code.claude.com/docs/en/errors.md)。

### 会话创建失败

如果新会话以 `Session creation failed` 启动失败，或在置备时卡住，说明 Claude Code 无法为该会话分配 VM。

* 查看 [status.claude.com](https://status.claude.com) 是否有云端会话故障
* 过一分钟再重试，容量是按需置备的
* 按照[连接 GitHub 后没有出现仓库](https://code.claude.com/docs/en/web-quickstart.md#no-repositories-appear-after-connecting-github)确认你的 GitHub 连接能到达该仓库

### 你的新会话无法启动

你的提示词已回到你发送它的输入框中。

* **连接丢失**：检查你的网络连接以及所用的任何 VPN 或代理，然后重新发送提示词
* **服务器错误**：稍等片刻，然后重新发送提示词。如果提示再次出现，请查看 [status.claude.com](https://status.claude.com)

### 无法回退到这条消息

在 Claude Code 早于 v2.1.246 的[自托管 runner](https://code.claude.com/docs/en/self-hosted-environments)上运行会话时，对最新消息以外的任何消息使用 **Rewind to here** 都会报此错误。请让管理你组织 runner 的人[升级它们](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#pin-the-version)。

### Unable to get organization UUID

`claude --cloud` 和 `claude --teleport` 需要用 claude.ai 账户登录。如果你改用 API 密钥或 Console 登录进行认证，或者存储的账户信息已过期，你会看到类似这样的消息：

* `Unable to get organization UUID`
* ``Cloud sessions need a claude.ai sign-in. Run `claude auth login` (or /login in a local session), then try again.``
* ``Cloud sessions aren't available with this Console sign-in. They need a claude.ai sign-in. Run `claude auth login` (or /login in a local session), then try again.``
* 在会话选择器中显示 `Couldn't load cloud sessions`，发生在你不带会话 ID 运行 `claude --teleport` 时。在 v2.1.328 之前，它显示为 `Couldn't load Claude Code sessions` 或 `Error loading Claude Code sessions`

在你的 shell 中运行 [`claude auth login`](https://code.claude.com/docs/en/cli-reference#cli-commands) 用你的 claude.ai 账户登录，然后重试该命令。在运行中的会话里，`/login` 做同样的事。如果错误改为写出你的提供方，见[错误表](#errors-when-sending-to-a-cloud-session)：云端会话无法通过第三方提供方使用。

### 分支不在 GitHub 上

当 `claude --cloud` 打印以 `Branch <name> is not on GitHub` 开头的一行时，云端会话仍会启动，但不是从你的分支启动。该行写出会话改为从哪里启动：你分支历史中某个已推送的提交，或仓库的默认分支。只存在于你机器上的提交和未提交的更改不在会话中。

例如，你从未推送该分支，或 GitHub 在其拉取请求合并后删除了它时，就会看到这一行。如果该行写出的起点包含你的任务所需的内容，就按现状使用该会话。否则，请推送该分支并启动新会话，好让它克隆你的分支。

### 远程控制会话过期或访问被拒

`--teleport` 通过云端会话所用的同一套远程控制会话基础设施连接，所以认证和会话过期错误会以远程控制的措辞出现。你可能看到 `Remote Control session expired` 或 `Access denied`。连接令牌有效期很短，且限定于你的账户。

* 在本地运行 `/login` 刷新凭据，然后重新连接
* 确认你登录的是拥有该会话的同一账户
* 如果你看到 `Remote Control may not be available for this organization`，说明 Owner 尚未为你的组织启用云端会话

### 向云端会话发送时的错误

这些错误来自运行带 [`--cloud <session-id>`](#send-follow-ups-from-the-cli) 的 `claude`，带不带 `-p` 都会。CLI 会在错误前加 `Error: `。投递失败会包装为 `failed to send message to cloud session <id>: <reason>`。

| 消息 | 含义 |
| - | - |
| `Cloud sessions aren't available with <provider>. They run on Anthropic's infrastructure and require an Anthropic account.` | Claude Code 被配置为使用第三方提供方。消息用你配置中的标签写出提供方，例如 `Amazon Bedrock` 或 `Google Vertex AI`。移除该提供方的配置（例如取消设置 `CLAUDE_CODE_USE_BEDROCK`），并用 Anthropic 账户登录（`claude auth login`）。 |
| `Cloud sessions are disabled by your organization's policy. Contact your organization admin to enable them.` | 你的组织的 `allow_remote_sessions` 策略已关闭；见[云端会话被你的组织策略关闭](https://code.claude.com/docs/en/errors.md#cloud-sessions-are-disabled-by-your-organizations-policy)。如果消息改为写出这个会话正在使用的某种凭据，见[云端会话使用你的 claude.ai 登录](https://code.claude.com/docs/en/errors.md#cloud-sessions-use-your-claude-ai-login)。 |
| `Couldn't verify your organization's policy for cloud sessions. Check your network connection and try again.` | Claude Code 还没加载完你组织的策略，因此拒绝发送，而不是假定允许云端会话。检查网络连接后重试。 |
| `Cloud sessions aren't available:` 后接一个原因 | 加载你组织的策略失败，消息其余部分说明原因。按它写出的原因处理；见[无法验证你组织关于云端会话的策略](https://code.claude.com/docs/en/errors.md#couldnt-verify-your-organizations-policy-for-cloud-sessions)。 |
| `Attaching to an existing cloud session is not enabled for your account.` | 你运行了不带 `-p` 的 `--cloud <session-id>`。请用 `claude -p "your message" --cloud <session-id>` 发送消息。 |
| `Session not found: <id>` | 该 ID 或 URL 不匹配你能访问的会话。请对照会话的 claude.ai/code URL 检查。 |
| `cloud session <id> is archived and cannot accept new messages` | 该会话已归档。请启动新会话。 |
| `--fork-session can't fork a cloud session, so nothing was opened or sent.` | 要给已有的云端会话发消息，请运行不带 `--fork-session` 的 `claude -p "your message" --cloud <session-id>`。 |

### 环境过期

云端会话在一段时间无活动后停止，会话的 VM 被回收。会话在等待你批准 [MCP 连接器](https://code.claude.com/docs/en/cloud-environments.md#network-access)的工具调用，或等待你登录某个 MCP 服务器时，都算作无活动，可能在等待期间过期。

从 [claude.ai/code](https://claude.ai/code) 重新打开会话以置备新的 VM：

* **会恢复**：你的对话历史，以及对仍在连接器上运行的 [MCP 任务](https://code.claude.com/docs/en/mcp.md#mcp-task-results-in-the-cloud)的跟踪
* **不会恢复**：VM 被回收时仍在运行或待处理的其他后台工作，包括：
  * **Shell 命令**：Claude Code 会告诉 Claude 哪些命令停止了。请让 Claude 重新运行你仍需要的命令。
  * **子代理**：Claude Code 会告诉 Claude 哪些子代理停止了，以及其中哪些可以[恢复](https://code.claude.com/docs/en/sub-agents.md#resume-subagents)而不是重新开始。请让 Claude 继续它们的工作。
  * **会话范围的定时任务**：请让 Claude 重新[安排这些任务](https://code.claude.com/docs/en/scheduled-tasks.md)，或重新运行你之前的 `/loop` 命令。

## 限制

在依赖云端会话支撑某个工作流之前，请考虑这些约束：

* **速率限制**：云端会话与你账户内所有其他 Claude 和 Claude Code 用量共享速率限制。并行运行多个任务会按比例消耗更多速率限制。
* **时间限制**：Claude 运行的命令和 SessionStart 钩子有可更改的默认超时，安装脚本只有在大约五分钟内完成才会被缓存。见[时间限制](https://code.claude.com/docs/en/cloud-environments.md#time-limits)
* **平台限制**：在 Anthropic 托管的环境中克隆仓库，以及创建拉取请求，都需要 GitHub。Team 和 Enterprise 套餐支持自托管的 [GitHub Enterprise Server](https://code.claude.com/docs/en/github-enterprise-server.md) 实例。你可以通过设置 `CCR_FORCE_BUNDLE=1`，把 GitLab、Bitbucket 或其他非 GitHub 仓库作为[本地打包](#send-local-repositories-without-github)发送到云端会话，但会话无法把结果推回该远程仓库
  * **自托管环境**：对于其他 git 托管平台上的仓库，见[用 `--environment` 启动会话的要求](https://code.claude.com/docs/en/self-hosted-environments-deploy#start-a-session-on-a-repository-outside-github)。

## 相关资源

* [云端环境](https://code.claude.com/docs/en/cloud-environments.md)：为云端会话配置网络访问、环境变量和安装脚本
* [项目](https://code.claude.com/docs/en/claude-projects.md)：一段对话，Claude 在其中协调你仓库上的多个并行云端会话并回报
* [Ultrareview](https://code.claude.com/docs/en/ultrareview.md)：在云端沙箱中运行深度多代理代码评审
* [云端定时任务](https://code.claude.com/docs/en/routines.md)：按计划、通过 API 调用或响应 GitHub 事件自动化工作
* [钩子配置](https://code.claude.com/docs/en/hooks.md)：在会话生命周期事件中运行脚本
* [全部设置](https://code.claude.com/docs/en/settings-reference.md)：所有配置选项
* [安全](https://code.claude.com/docs/en/security.md)：隔离保证和数据处理
* [数据使用](https://code.claude.com/docs/en/data-usage.md)：Anthropic 从云端会话保留什么
* [Claude Tag](https://claude.com/docs/claude-tag/overview)：组织管理的 Slack 中的 @Claude，运行在同一套云基础设施上
