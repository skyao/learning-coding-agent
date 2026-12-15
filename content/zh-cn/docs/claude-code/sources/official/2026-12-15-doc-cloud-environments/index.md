---
title: "文档：配置云环境"
linkTitle: "配置云环境"
date: 2026-12-15
originalTitle: "Configure cloud environments"
sourceUrl: "https://code.claude.com/docs/en/cloud-environments"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [运行环境, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：云环境用于配置云会话的网络访问、环境变量、网络密钥和启动前运行的 setup script，适用于 Pro、Max、Ultra、Team 以及包含 Claude Code 席位的 Enterprise 用户，并在 Desktop、移动端、claude.ai/code、`claude --cloud`、云定时任务和 Claude Tag 等入口通用。新建环境默认采用 Limited 网络访问并勾选 Allow package managers，另有 None 和 Full 两级；网络密钥保存在会话 VM 之外，由 Anthropic agent 代理按允许的主机附加到请求，限 Pro、Max、Ultra、Team 和 Enterprise 使用。Anthropic 托管会话使用全新的 Ubuntu 24.04 x86_64 VM，预装常见工具链，资源上限约为 4 vCPU、16 GB 内存、30 GB 磁盘，前台命令默认等待 2 分钟、最长 10 分钟，SessionStart hook 默认 600 秒超时。setup script 以 root 运行，需退出码为 0 并在约五分钟内完成，才能生成环境缓存；缓存是文件系统快照，约两天后过期，不保留运行中的进程。所有 GitHub 操作经专门的 GitHub 代理，其他出站流量经安全代理；原文还列出了默认允许域名。

**保留理由**：说明云环境的配置方式、网络访问与密钥隔离、托管 VM 的预装工具和资源/时间限制、setup script 与缓存机制。

---

配置云环境

> 为 Claude Code 云会话配置云环境：网络访问级别、环境变量、setup 脚本和环境缓存。

> [!NOTE]
>
> 云环境适用于[云会话（cloud sessions）](https://code.claude.com/docs/en/claude-code-on-the-web.md)，这些会话在 Pro、Max、Ultra 和 Team 套餐上可用，也适用于拥有[包含 Claude Code 的席位](https://support.claude.com/en/articles/11845131-use-claude-code-with-your-team-or-enterprise-plan)的 Enterprise 用户。

每个[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)都在云环境中运行。你可以配置环境以允许或拒绝[网络访问](#access-levels)、为会话[设置环境变量](#set-environment-variables)、存储[网络密钥（network secrets）](#add-network-secrets)，并在 Claude 开始工作前运行[设置脚本（setup script）](#setup-scripts)。

无论你在哪里启动云会话，使用的都是同样的环境：

* [桌面应用（Desktop app）](https://code.claude.com/docs/en/desktop.md)
* [Claude 移动应用](https://code.claude.com/docs/en/mobile.md)
* 浏览器中的 [claude.ai/code](https://claude.ai/code)
* 终端中的 [`claude --cloud`](https://code.claude.com/docs/en/claude-code-on-the-web#from-terminal-to-cloud)
* [云端定时任务（Cloud scheduled tasks）](https://code.claude.com/docs/en/routines.md)
* [Claude Tag](https://claude.com/docs/claude-tag/overview)

这些入口也都可以路由到[自托管环境（self-hosted environment）](https://code.claude.com/docs/en/self-hosted-environments)。[可用性与限制](https://code.claude.com/docs/en/self-hosted-environments#availability-and-limitations)介绍了 Claude Tag 会话在自托管环境中运行时 Claude 尚不能使用什么。

> [!NOTE]
>
> [远程控制（Remote Control）](https://code.claude.com/docs/en/remote-control.md)会话把网页和移动界面连接到你自己机器上的会话，使用的是你机器的网络和文件，而不是云环境。要选择 Claude Tag 频道使用的环境，见[设置 Claude Tag 频道使用的环境](#set-the-environment-a-claude-tag-channel-uses)。

## 默认环境

如果你还没有环境，新手引导会设置一个 **Default**（默认）环境，除非你的组织已经[关闭了个人环境](#if-your-organization-turned-off-personal-environments)。具体方式取决于你在哪里完成引导：

* **CLI 流程，例如 `/web-setup`**：为你创建 **Default**
* **Pro、Max 和 Ultra 上的 Web 引导**：你会自动获得 **Default**
* **Team 和 Enterprise 上的 Web 引导**：在某些组织中，claude.ai/code 会为你创建 **Default**。如果你看到的是 **Create your first cloud environment** 表单，保持表单默认值并点击 **Create & finish** 按钮，即可创建同样的 **Default** 环境

**Default** 本身不带任何配置：

* [**Limited** 网络访问](#access-levels)：会话可访问包注册表和其他[允许列表中的域名](#default-allowed-domains)。
* 没有其他配置：**Default** 不定义环境变量或 setup 脚本，因此会话仅以[预装工具](#installed-tools)启动。

当只有 **Default** 可用时，每个会话都在其中运行。当你有多个环境时，会话按入口选择其一：

* 在桌面应用、移动应用和 claude.ai/code 上，你自己启动的会话使用[选择器](#configure-your-environment)中显示的环境。由 Owner 设置的[组织默认环境](#organization-shared-environments)会在你没有选择时填入。 [项目](https://code.claude.com/docs/en/claude-projects.md#project-settings-reference)中的线程则改用项目设置里设置的环境。
* 从 CLI 启动时，Claude Code 使用你的[`/remote-env` 选择](#select-an-environment-from-the-cli)，没有时回退到 Anthropic 托管环境（如果你的列表里有），否则回退到列表中第一个不是桥接环境的环境——桥接环境是[远程控制](https://code.claude.com/docs/en/remote-control.md)注册的条目，用于表示你自己的机器而非云环境。对于[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)，[在派发会话时](https://code.claude.com/docs/en/self-hosted-environments-testing.md#run-the-test-loop)传入带其 `ccpool_` ID 的 `--environment <environment-id>`，会在该次调用中覆盖 `/remote-env` 选择和回退逻辑。Claude Code 会拒绝传给该标志的 Anthropic 托管 `env_` ID，因此要用 `/remote-env` 来指定这些环境。该标志要求 Claude Code v2.1.224 或更高版本。

当默认环境不够用时配置环境：当 Claude 需要访问[默认允许列表](#default-allowed-domains)之外的域名、需要为会话设置环境变量，或需要在开始工作前安装依赖时。

## 配置你的环境

在 [claude.ai/code](https://claude.ai/code) 中开始新会话的界面上，消息框下方的环境选择器可以添加、编辑和归档环境。要进入该界面，请完成 [Web 新手引导（web onboarding）](https://code.claude.com/docs/en/web-quickstart.md)。桌面应用请见[云会话](https://code.claude.com/docs/en/desktop.md#cloud-sessions)。你创建的环境仅属于你自己的账号；Owner 创建的[共享环境（shared environments）](#organization-shared-environments)也会一并出现在选择器中。无需任何配置即可使用的内容见[已安装工具](#installed-tools)。

选择器只在新会话发送第一条消息之前出现。要编辑你自己正在运行的云会话的环境，打开顶部会话标题后的 **⋯** 菜单，然后选择 **Edit environment**。

**1. 打开环境选择器**

在新会话界面上，选择消息框下方那一行中的第一个控件。

**2. 添加或编辑环境**

* **添加环境**：选择菜单底部的 **New environment** 打开 **New environment** 对话框。填写表单并选择 **Add environment**。你的新会话随后使用你添加的环境。
* **编辑环境**：在 **Cloud** 下找到它的行。如果 **Cloud** 只有一行，选择它打开列表。如果你的环境没有列在 **Cloud** 下，选择该标题下的 **More** 行。将鼠标悬停在环境的行上，选择右侧出现的设置图标打开其对话框。

当你添加环境或编辑自己的环境时，选择对话框中的[**Network access**](#network-access)、[**Setup script**](#add-a-setup-script) 或 [**Environment variables**](#set-environment-variables) 行来打开对应设置。完成最后一次更改后，新环境用 **Add environment** 保存，已有环境用 **Save changes** 保存。要在会话之外存储 API 密钥，见[添加网络密钥](#add-network-secrets)。

### 设置环境变量

环境变量使用 `.env` 格式，每行一个 `KEY=value` 键值对。普通值不需要引号；如果你用成对的引号括起值，引号本身不会成为值的一部分。跨多行或包含 `#` 的值要加引号：在未加引号的值中，`#` 会开始注释，该行其余内容会被丢弃。

下面的示例定义了三个变量。

```text
NODE_ENV=development
LOG_LEVEL=debug
DATABASE_URL=postgres://localhost:5432/myapp
```

会话会把环境中的值读入普通环境变量，Claude 运行的任何命令都可以读取，但 `OTEL_*` 变量除外。Claude Code 用这些变量进行自己的[遥测导出（telemetry export）](https://code.claude.com/docs/en/monitoring-usage.md#telemetry-from-cloud-sessions-and-claude-tag)，不会把它们传给所运行的命令。

在 Anthropic 托管环境中，会话在你创建它时会读取环境的值，此后每当 Claude Code 在该会话的 VM 中启动时都会再次读取，这会在两种情况下发生：

* **VM 在空闲后被恢复**：在没有活动几分钟后，会话的 VM 会暂停并保存文件。你的下一条消息会恢复同一个 VM 并再次启动 Claude Code。
* **VM 被回收并重建**：如果已暂停的 VM 之后被[回收（reclaimed）](https://code.claude.com/docs/en/claude-code-on-the-web.md#environment-expired)，重新打开会话会置备一个全新的 VM。

在你编辑、添加或删除变量后，Anthropic 托管环境中已有会话会保留它上次读取的值，直到其 VM 下次恢复或重建，从那时起使用你的更改。VM 会在会话空闲后自行暂停，你无法手动暂停它。要立即使用新值，请让 Claude 在它运行的命令上设置该变量，例如 `LOG_LEVEL=trace npm test`，或启动新会话。

云会话在启动时也会自行设置一些变量。对于 [`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`](https://code.claude.com/docs/en/env-vars)，会话设置的值会覆盖你在这里添加的值，因此在这里添加该键没有效果。

任何使用该环境的人都能读取这些值。在 Anthropic 托管环境中，如果某个密钥可以由 agent 代理附加到请求上，请改用[网络密钥](#add-network-secrets)。[永远不会获得密钥的请求](#requests-that-never-get-the-credential)在那里列出。

### 添加网络密钥

网络密钥是你存储在云环境上的 API 密钥或令牌，使 Claude 可以调用该 API。密钥存储在会话 VM 之外，在每个请求离开 VM 之后，Anthropic 的 agent 代理会把它添加到发往你列出的主机的请求中。

网络密钥在 Pro、Max、Ultra、Team 和 Enterprise 套餐上可用。要检查你是否可以自行添加，见[要求](#requirements)。

#### 要求

这些要求决定你是否可以添加密钥，以及添加后 agent 代理能否使用它：

* **角色**：在 Team 和 Enterprise 套餐上，如果你在 claude.ai 组织中的角色是 Admin 或 User，则适用以下限制：
  * **你自己的环境**：**Add secret** 按钮会打开一个[更简短的表单](#add-a-secret-without-the-role)
  * **共享环境**：请 Owner 添加密钥。Owner 在管理员设置中[添加和删除其密钥](#add-a-credential)
* **环境类型**：Anthropic 托管的云环境。[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)没有网络密钥
* **API 可达性**：API 接受来自互联网的连接，因为请求从 Anthropic 的网络发出
* **加密密钥**：如果你的组织使用客户管理的加密密钥，则无法保存网络密钥

#### 添加密钥

你每次添加一个密钥。要更改密钥的主机或值，请删除它再重新添加。

要向[共享环境](#organization-shared-environments)添加密钥，请在[管理员设置](https://claude.ai/admin-settings)的 **Cloud environments** 页面打开它进行编辑，选择其 **Network secrets** 行，然后从第 2 步继续。如果你在 Team 或 Enterprise 套餐上拥有 [Admin 或 User 角色](#requirements)，请在你自己的环境上执行第 1 步，然后[填写更简短的表单](#add-a-secret-without-the-role)。

**1. 打开环境的网络密钥**

在 [claude.ai/code](https://claude.ai/code) [打开环境进行编辑](#configure-your-environment)。在 **Edit cloud environment** 对话框中，选择 **Network secrets** 行。你会看到环境中已有的密钥，每个密钥都列出其适用的主机。

**2. 添加密钥**

选择 **Add secret** 并填写表单。对于在请求头中携带的 API 密钥，保留默认的 **Secret type** 为 **Bearer**，并填写以下字段：

* **Allowed websites**：API 的主机，例如 `api.example.com`。开头的 `*.` 匹配所有子域
* **Custom headers**：携带密钥的请求头占一行。该行的 **Header name** 已有 `Authorization`，**Prefix** 已有 `Bearer`；把密钥本身粘贴为 **Value**。对于像 `X-Api-Key` 这样只接收裸值的请求头，修改名称并清空前缀

对于以其他方式认证的 API，选择不同的 **Secret type**。该列表与 [Claude Tag](https://claude.com/docs/claude-tag/overview)（Team 和 Enterprise 套餐的 Slack 集成）为[连接](https://claude.com/docs/claude-tag/admins/add-connections)提供的列表相同。

**3. 保存密钥**

选择 **Add**。密钥会连同其主机一起出现在列表中，无需点击对话框中的 **Save changes** 按钮即已保存。保存后无法再次查看其值。

要确认密钥有效，请在该环境中启动会话，并让 Claude 调用该 API，例如用 `curl`。API 会像请求中带有密钥一样作答，而密钥不会出现在会话的环境变量中。

如果密钥列表把某个密钥标记为 **Not sent**，其下方的说明会指出原因及处理方法。对于两个密钥共用的主机，agent 代理只发送其中一个。

#### 使用 Admin 或 User 角色添加密钥

如果你在 Team 或 Enterprise 套餐上拥有 [Admin 或 User 角色](#requirements)，**Add secret** 表单只能为单个主机添加单个密钥。选择环境的[**Network secrets** 行](#add-a-credential)，然后选择 **Add secret**。填写以下字段并选择表单上的 **Add secret** 按钮：

* **Host**：获得该密钥的一个主机，例如 `api.example.com`。该表单不接受 `*.` 通配符
* **Secret type**：在请求头中携带的密钥选 **Token**，或选 **Username and password**。对于令牌，把密钥粘贴到 **Token** 字段。对于 `Authorization` 以外的请求头，例如 `X-Api-Key`，把 **Header** 改为其名称

#### 哪些请求会获得密钥

当请求的主机与该密钥上列出的某个主机匹配时，agent 代理会把密钥附加到请求中。即使环境的[网络访问级别](#access-levels)原本不允许，会话也能访问这些主机，[不会获得密钥的主机](#requests-that-never-get-the-credential)除外。该密钥适用于该环境中的会话，无论由谁启动。

应用了[统一 HIPAA 配置](#network-access-with-the-unified-hipaa-configuration)后，Owner 必须先允许该主机。

#### 永远不会获得密钥的请求

agent 代理永远不会把你添加的密钥附加到以下请求：

* **GitHub**：[GitHub 代理](#github-proxy)会代为认证对 GitHub 的请求，因此不需要为它设置网络密钥
* **Anthropic API 和公共包注册表**：`api.anthropic.com`、`registry.npmjs.org`、`jsr.io`、`npm.jsr.io`、`pypi.org`、`files.pythonhosted.org`、`index.crates.io` 和 `proxy.golang.org`。如果你的程序使用 Console API 密钥调用 Claude API，见[修复被阻止的 Claude API 调用](#call-the-claude-api)
* **setup 脚本请求**：Claude Code 在启动时连接到 agent 代理，那时[setup 脚本](#setup-scripts)已经运行完毕
* **Claude Code 的遥测导出**：Claude Code 自己发送[遥测导出](https://code.claude.com/docs/en/monitoring-usage.md#telemetry-from-cloud-sessions-and-claude-tag)，而不是通过它运行的命令发送，该请求不经过 agent 代理

### 从 CLI 选择环境

在终端中运行 `/remote-env`，为从 CLI 创建的云会话（例如 [`claude --cloud`](https://code.claude.com/docs/en/claude-code-on-the-web#from-terminal-to-cloud)）选择默认环境。该命令打开一个现有环境的选择器，并把你的选择保存到[用户设置](https://code.claude.com/docs/en/settings.md#where-settings-live)中的 `remote.defaultEnvironmentId` 键，因此在你更改之前，它适用于你机器上的每个项目，除非同一键在优先级更高的[设置层](https://code.claude.com/docs/en/settings.md#settings-precedence)中设置，例如仓库的项目设置。

[自托管环境](https://code.claude.com/docs/en/self-hosted-environments) ID 的形式为 `ccpool_...`，遵循更严格的来源规则。Claude Code 会从哪些设置层接受它，见 [`remote.defaultEnvironmentId`](https://code.claude.com/docs/en/settings-reference#remote-defaultenvironmentid)。

`/remote-env` 只设置默认值：它不会启动会话，也不能添加或编辑环境。请从[环境选择器](#configure-your-environment)管理它们。

### 归档环境

在归档环境之前，请更新使用它的内容，包括：

* **定时任务**：把使用该环境的[云端定时任务](https://code.claude.com/docs/en/routines.md#edit-and-control-scheduled-tasks)指向另一个环境，因为归档会关闭它们。
* **网络密钥**：让正在使用该环境密钥的运行中会话先完成，因为归档可能结束它们的访问。删除不再需要的密钥，因为之后它们可能仍会保留在存储中。
* **CLI 默认值**：如果你曾用 `/remote-env` 保存该环境，请再次运行该命令选择另一个环境。归档后，在你这样做之前，CLI 云会话会在[回退环境](#the-default-environment)中启动。

要归档你创建的环境，请打开它进行编辑，然后选择 **Archive environment** 并确认。Owner 在[管理员设置](https://claude.ai/admin-settings)的 **Cloud environments** 页面归档[共享环境](#organization-shared-environments)。你归档之后，已经在该环境中运行的会话会继续运行。

环境对话框和 **Cloud environments** 页面没有删除 Anthropic 托管环境的选项。Owner 可以从该页面删除[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)。

### 组织共享环境

在 Team 和 Enterprise 套餐上，Owner 可以创建与组织内所有成员共享的云环境。管理 **Cloud environments** 管理员页面上的其他所有内容（包括[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)）也需要相同角色；Admin 角色无法打开该页面。可以打开该页面的完整角色列表，与[管理服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md#access-control)的角色列表相同。

共享环境会出现在每个成员的[环境选择器](#configure-your-environment)中，位于 **Organization** 标题下、成员自己的 **Personal** 环境之后，这样团队可以统一采用一种配置，而无需每个成员重新创建。在那里选择共享环境的设置图标，会为每位成员（包括 Owner）打开其配置的只读摘要。

Owner 可以通过以下两种方式之一将环境提供给组织使用：

* **创建共享环境**：使用[管理员设置](https://claude.ai/admin-settings)中的 **Cloud environments** 页面，Owner 也在这里编辑和归档共享环境。每个环境都有一个名称、一个[网络访问级别](#access-levels)、`.env` 格式的[环境变量](#set-environment-variables)和一个[setup 脚本](#setup-scripts)。
* **共享个人环境**：在环境选择器中，打开你自己的一个非 **Default** 环境进行编辑，然后从 **Who can use it** 行共享它。环境保留其 ID，因此已经使用它的会话和定时任务不受影响，之后每位成员都能看到它并在其中启动会话。

Owner 在 [claude.ai/admin-settings/claude-code](https://claude.ai/admin-settings/claude-code) 单独选择组织的[默认环境](#the-default-environment)。

要让共享环境的会话使用某个 API 密钥，请在 **Cloud environments** 页面编辑环境时添加[网络密钥](#add-network-secrets)。不要把密钥放进其变量中，因为每个成员的会话都能读取这些变量。

### 关闭个人环境

要限制成员在云会话中能做什么，例如会话可以访问哪些域名，请在[共享环境](#organization-shared-environments)上设置这些限制，然后关闭个人环境。个人环境是属于个人的 Anthropic 托管环境，例如他们的 [**Default** 环境](#the-default-environment)。关闭个人环境需要 Team 或 Enterprise 套餐以及 [Owner 角色](https://code.claude.com/docs/en/server-managed-settings.md#access-control)。

关闭期间，新会话、[云端定时任务](https://code.claude.com/docs/en/routines.md)的运行以及[项目](https://code.claude.com/docs/en/claude-projects.md)线程不能在个人环境中启动，Owner 的也不例外。已在其中运行的会话可以继续运行直到[空闲（idle）](#time-limits)，之后无法运行命令或访问其文件，因此请先让所有人推送他们的工作。

**1. 为成员设置环境**

在 [**Organization settings > Cloud environments**](https://claude.ai/admin-settings/cloud-environments) 添加或编辑一个共享环境。要限制其域名，[选择 **Limited** 并列出允许的域名](#allow-specific-domains)。也可以用[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)代替。

**2. 将其设为组织的默认环境**

在 [**Organization settings > Claude Code**](https://claude.ai/admin-settings/claude-code)，在 **Default environment** 列表中选择它。没有默认环境就无法关闭个人环境。

**3. 关闭个人环境**

在 [**Organization settings > Cloud environments**](https://claude.ai/admin-settings/cloud-environments)，关闭 **Allow members to create personal environments** 开关。生效可能需要几分钟。

[代码审查（Code Review）](https://code.claude.com/docs/en/code-review.md)、[Cowork](https://claude.com/docs/cowork/overview)以及未选择环境的项目仍可在 Anthropic 管理的内置环境中运行，而不是在你的共享环境中。

#### 如果你的组织关闭了个人环境

如果你看到「Environments are managed by your organization」或「Your organization doesn't allow sessions in this environment」，可能是 Owner 关闭了个人环境。为你的新会话、[定时任务](https://code.claude.com/docs/en/routines.md#edit-and-control-scheduled-tasks)和[项目](https://code.claude.com/docs/en/claude-projects.md#choose-an-environment-for-threads)选择一个[共享](#organization-shared-environments)或[自托管](https://code.claude.com/docs/en/self-hosted-environments)环境。在 CLI 中，使用 [`/remote-env`](#select-an-environment-from-the-cli)。你的个人环境仍保存在 [**Settings > Code**](https://claude.ai/settings/claude-code#cloud-environments) 中。

### 设置 Claude Tag 频道使用的环境

在 [Claude Tag](https://claude.com/docs/claude-tag/overview) 频道中，Claude 以你组织的共享身份而非任何成员的身份工作，因此频道会话只使用组织级环境，即共享环境或[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)。要赋予频道一个并非[预装](#installed-tools)的工具链（例如 .NET），Owner 可以在 **Cloud environments** 管理员页面创建带[setup 脚本](#setup-scripts)来安装它的[共享环境](#organization-shared-environments)。可以通过以下两种方式之一让频道指向某个环境：

* 在 [claude.ai/admin-settings/claude-code](https://claude.ai/admin-settings/claude-code) 将共享或自托管环境设为组织的[默认环境](#the-default-environment)。
* 在 Claude Tag 管理员设置中[将一个环境固定到频道](https://claude.com/docs/claude-tag/admins/troubleshooting#channel-sessions-use-the-wrong-environment-or-can%E2%80%99t-find-one)。

## 网络访问

每个环境设置一个网络访问级别，控制其会话可以发起的出站连接。新环境初始为 **Limited**，并勾选 **Allow package managers**，因此其会话可以访问包注册表和其他[允许列表中的域名](#default-allowed-domains)。如果你的组织应用了统一 HIPAA 配置，请先阅读[统一 HIPAA 配置下的网络访问](#network-access-with-the-unified-hipaa-configuration)。

要更改环境的网络访问，[打开它进行编辑](#configure-your-environment)，并使用对话框中的 **Network access** 选择器。[共享环境](#organization-shared-environments)在那里以只读方式打开，因此 Owner 改为从[管理员设置](https://claude.ai/admin-settings)的 **Cloud environments** 页面更改其网络访问。打开选择器的控件出现在[默认环境](#the-default-environment)下列出的应用入口，以及[云端定时任务编辑器](https://code.claude.com/docs/en/routines.md#environments-and-network-access)中。

> [!NOTE]
>
> 在你自己的环境中，启用的 MCP 连接器无需把其主机添加到 **Allowed domains** 字段即可工作，因为连接器流量经过 Anthropic 的服务器。关闭任何不需要的连接器，以限制 Claude 可触达的工具。
>
> 在设置为 **None** 的[共享环境](#organization-shared-environments)中，或曾经以 **Limited** 保存且清除了 **Allow package managers** 复选框的环境中，如果某些连接器的主机未列出，会话启动时可能无法使用它们。要保留成员在会话或定时任务中启用的连接器，Owner 应选择 **Limited** 并把其服务器 URL 的主机添加到 **Allowed domains** 字段。之后启动的会话即可获得该连接器。

当你更改 Anthropic 托管环境的网络访问时，对于 `curl` 等命令通过 [agent 代理](#add-network-secrets)发送的请求，已有会话会在约一分钟内遵循新设置。如果之后请求仍被阻止，请启动新会话。

### 访问级别

[环境对话框](#configure-your-environment)中的 **Network access** 字段取三个级别之一：

| 级别 | 出站连接 |
| :- | :- |
| **None** | 不经会话网络发起任何出站网络访问 |
| **Limited** | 勾选 **Allow package managers** 时的包注册表、GitHub 和云 SDK [默认允许列表](#default-allowed-domains)，加上你[列出的任何域名](#allow-specific-domains)。见[被阻止的请求是什么样](https://code.claude.com/docs/en/errors.md#host-not-allowed-in-a-cloud-session)。 |
| **Full** | 任何域名 |

无论选择哪个级别，会话仍然可以访问以下对象，因为每一个都走不经过会话网络允许列表的路径：

* GitHub，通过其[独立代理](#github-proxy)
* 你在自己的环境中启用的 [MCP 连接器](#network-access)，经由 Anthropic 的服务器
* 你在环境[网络密钥](#add-network-secrets)上列出的主机，[永远不会获得密钥的主机](#requests-that-never-get-the-credential)除外
  * 应用了[统一 HIPAA 配置](#network-access-with-the-unified-hipaa-configuration)后，Owner 必须先允许该主机
* Anthropic API，用于 Claude Code 自己的请求，即使在 **None** 级别也如此，如[安全与隔离](https://code.claude.com/docs/en/claude-code-on-the-web.md#security-and-isolation)中所述
* Anthropic API，用于你的代码发起的调用，[被阻止的调用](#call-the-claude-api)除外

保存为 **Trusted** 或 **Custom** 的环境仍可访问相同主机，打开方式如下：

* **保存为 Trusted**：以 **Limited** 打开并勾选 **Allow package managers**
* **保存为 Custom**：以 **Limited** 打开，带上你设置的 **Allowed domains** 列表和 **Allow package managers** 状态，如果列表包含裸 `*` 则以 **Full** 打开

### 允许特定域名

如果应用了统一 HIPAA 配置，请改为遵循[统一 HIPAA 配置下的网络访问](#network-access-with-the-unified-hipaa-configuration)。

要允许不在[默认允许列表](#default-allowed-domains)中的域名，请在环境的 **Network access** 选择器中选择 **Limited**，然后在 **Allowed domains** 字段中每行列一个域名。开头的 `*.` 匹配所有子域。此示例允许内部项目可能需要的三个主机。

```text
api.example.com
*.internal.example.com
registry.example.com
```

勾选 **Allow package managers** 复选框时，此环境中的会话除了你列出的域名外，还可访问[默认允许列表](#default-allowed-domains)。清除该复选框以排除默认允许列表。在共享环境中，清除它[还可能丢弃连接器](#network-access)。再次勾选可能不会把它们带回来。不会经过此允许列表的流量见[访问级别](#access-levels)。

如果你的组织使用[制品（artifacts）](https://code.claude.com/docs/en/artifacts.md#availability)，会话无需在列表中包含 `*.frame.claudeusercontent.com` 即可读取它们。当列表省略该主机时，Claude Code 改为通过会话与 Anthropic 的连接读取制品内容。在以下两种情况下，请在允许列表中保留该主机：

* **此环境中的会话打开另一个组织的公开制品**：Claude Code 直接从该主机获取，因此把它的主机添加到本列表。
* **你正在配置本地 CLI 或自托管 runner**：在该允许列表中保留该主机。见[网络访问要求](https://code.claude.com/docs/en/network-config.md#network-access-requirements)和自托管的[网络要求](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#network-requirements)。

在[统一 HIPAA 配置](#network-access-with-the-unified-hipaa-configuration)之外，每个环境都有自己的允许域名列表，没有管理员可推送到每个成员环境的组织级允许列表。也没有任何[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)会向环境的网络允许列表添加域名。要给团队一份标准列表，Owner 可以创建一个网络访问为 **Limited** 并带有该列表的[组织共享环境](#organization-shared-environments)。

要阻止成员使用自己的列表，Owner 可以[关闭个人环境](#turn-off-personal-environments)。

### 统一 HIPAA 配置下的网络访问

如果你的组织应用了[统一 HIPAA 配置](https://code.claude.com/docs/en/hipaa-setup.md#cloud-sessions-and-remote-control-under-the-hipaa-configuration)，而云会话[无法访问某个域名](https://code.claude.com/docs/en/errors.md#host-not-allowed-in-a-cloud-session)（例如某个包注册表），请让 Owner 允许它。把域名、你的会话运行所在的环境，以及下面与之匹配的流程发给 Owner。

要检查是否应用了该配置，打开 **Default** 或其他个人环境的[环境对话框](#configure-your-environment)并选择 **Network access**。如果对话框显示「Your organization's policy sets which domains cloud sessions can reach.」，则该配置已应用。

#### 为个人环境允许域名

应用了统一 HIPAA 配置后，对于 **Default** 以及成员的其他个人环境中的会话，Owner 执行前两步，开发者执行第三步：

**1. 打开网络出口**

进入 [**Organization settings > Capabilities**](https://claude.ai/admin-settings/capabilities)，打开 **Allow network egress** 开关，如有提示则接受。聊天中的代码执行和 Cowork 也可以访问你在其下允许的域名。

之前保存的值会在开关打开后立即重新生效，因此请马上检查下一步中的各行，并更改任何不再想要的值。

**2. 允许域名**

设置 **Allow network egress** 开关下出现的各行：

* **Domain allowlist**：选择 **Package managers only** 以允许 npm、Yarn、PyPI 和 crates.io 注册表以及少数其他主机，例如 Ubuntu 的软件包归档和 `raw.githubusercontent.com`。会话不会获得整个[默认允许列表](#default-allowed-domains)。选择 **None** 以仅允许 **Additional allowed domains** 下列出的主机。
* **Additional allowed domains**：按精确名称添加每个其他主机，例如 `registry.example.com`。云会话会跳过通配符条目（例如 `*.example.com`）以及以 `.internal` 或 `.local` 结尾的内部名称。

当 **Domain allowlist** 设为 **All domains** 时，云会话无法访问你在这里允许的任何域名，因此请选择 **Package managers only** 或 **None**。更改后如有提示则接受。

**3. 选择 Limited 并启动新会话**

在环境的对话框中，在 **Network access** 选择器中选择 **Limited**，它保持可用。然后保存并启动新会话。**Full** 无法保存，并且 Owner 仍必须先允许[网络密钥](#add-network-secrets)的主机，会话才能访问它。

#### 在共享环境中允许域名

[共享环境](#organization-shared-environments)中的会话不会获得为个人环境允许的域名。要在应用了统一 HIPAA 配置的情况下为某个共享环境中的会话允许域名，Owner 按以下步骤操作：

**1. 在共享环境中选择 Limited**

进入[管理员设置](https://claude.ai/admin-settings)中的 **Cloud environments** 页面，打开环境进行编辑。在 **Network access** 下选择 **Limited**。**Organization settings > Capabilities** 中的 **Allow network egress** 保持原样。

**2. 允许域名**

使用 **Limited** 下出现的以下一个或两个字段：

* **Allow package managers**：勾选它以允许 npm、Yarn、PyPI 和 crates.io 注册表以及少数其他主机，例如 Ubuntu 的软件包归档和 `raw.githubusercontent.com`。会话不会获得整个[默认允许列表](#default-allowed-domains)。
* **Allowed domains**：按精确名称添加每个其他主机。

**3. 保存环境**

保存环境，如有提示则接受。如果一切早已设置好，也请保存，因为在应用统一 HIPAA 配置的情况下，直到 Owner 保存该环境，会话才会获得其中的任何域名。

Owner 保存后，开发者在该共享环境中启动新会话。

### 修复被阻止的 Claude API 调用

自 2026 年 12 月 14 日起，你的代码使用另一个组织的凭证发起的一些 Claude API 调用，会在网络访问为 **None** 或 **Limited** 的 Anthropic 托管会话中失败。你的 Claude Console API 密钥算作另一个组织的凭证，因为会话运行在你的 claude.ai 组织中。被阻止的调用包括 Messages、Files 和 [Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview) 请求，以及[定时任务触发](https://code.claude.com/docs/en/routines.md#trigger-a-scheduled-task)。

使用 API 密钥时，大多数被阻止的调用会返回 HTTP 403，并带有以下消息：

```text
Access restricted by network policy. Contact IT Administrator.
```

文件上传和下载返回 HTTP 404。一些 Managed Agents 错误以 `Requests sent from a sandbox with restricted network access` 或 `The organization that sent this request is not allowed from this sandbox` 开头。

要继续使用 Console API 密钥，请在你的机器、CI 或服务器上运行你的程序。然后从以下位置移除该密钥，使会话停止使用它：

* 环境的[变量](#set-environment-variables)和 [setup 脚本](#setup-scripts)。对于[共享环境](#organization-shared-environments)，请让 Owner 处理。
* 你的[云端定时任务](https://code.claude.com/docs/en/routines.md)的提示词
* 会话使用的 `.env` 文件和仓库

### GitHub 代理

在 Anthropic 托管环境中，所有 GitHub 操作都经过一个专门的代理，它把你的真实 GitHub 凭证保存在会话 VM 之外，独立于环境的[访问级别](#access-levels)。自托管环境中的会话使用你的部署提供的凭证来认证 git 操作；[配置 git](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#configure-git)介绍了各种选项，包括按会话铸造的凭证以及选择启用同一个代理。该代理提供：

* **Git 凭证**：VM 内的 git 客户端使用一个限定范围的凭证，代理会验证它并替换成你实际的 GitHub 令牌。
* **API 请求**：来自内置 GitHub 工具以及来自 [`proxy-injected` 占位符](#work-with-github-issues-and-pull-requests)下 `gh` 的请求，在发出时会替换为你的真实凭证。
* **推送限制**：代理会拒绝删除分支，以及推送除分支以外的东西（例如标签）。它不限制推送可以更新哪些分支。要做到这一点，请使用 GitHub 上的分支保护规则或规则集。
* **仓库范围**：代理为附加到会话的仓库提供 GitHub API 请求。对另一个仓库的 API 请求会得到 403，其消息以 `GitHub access to` 开头并包含 `is not enabled for this session`。通过 `github.com/{owner}/{repo}/archive/` 或 `codeload.github.com` URL 获取的源代码归档，如果仓库未附加，也会得到同样的 403，即使是公开仓库。
* **GraphQL 限制**：代理会拒绝发往 GitHub GraphQL 端点的请求，返回 403，其消息以 `GitHub GraphQL is not available from Claude Code sessions` 开头并指明 REST 回退方式 `gh api repos/{owner}/{repo}/...`。使用 GraphQL 的 `gh` 子命令（例如 `gh pr` 和 `gh issue`）也会得到同样的 403。该限制适用于经过代理的每个请求，无论你提供什么凭证，因此你设置的 `GH_TOKEN` 也会得到同样的 403。Claude 无法通过该代理访问仅存在于 GraphQL 的 GitHub API，例如 Projects v2。

来自公开仓库的已提交文件通过 `raw.githubusercontent.com` 到达，由[安全代理](#security-proxy)处理。该域名在[默认允许列表](#default-allowed-domains)中，因此只要环境的[网络访问](#access-levels)允许该列表，这些文件就仍然可访问。

### 安全代理

Anthropic 托管环境中的云会话运行在 HTTP/HTTPS 网络代理之后，用于安全和防滥用目的。在[自托管环境](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#default-deny-egress)中，出站流量改为经过你自己的网络边界离开。来自 Anthropic 托管会话 VM 的出站互联网流量经过此代理，它提供：

* 对恶意请求的防护
* 速率限制和防滥用

在 Anthropic 托管会话中，如果 `curl` 报告 `CONNECT tunnel failed, response 403` 或 Chrome 报告 `net::ERR_TUNNEL_CONNECTION_FAILED`，请检查[网络访问](#network-access)是否允许该主机。

## 云会话中可用的内容

在 Anthropic 托管环境中，每个会话都会获得一台全新的虚拟机（VM），运行 x86\_64 上的 Ubuntu 24.04，无论你自己的操作系统和 CPU 架构如何，并已克隆你的仓库和预装常见工具链。当依赖提供预编译二进制文件时（例如带原生扩展的 Ruby gem 或预构建的 Python wheel），请使用其 x86\_64 Linux 构建以匹配 VM。本节介绍 Anthropic 托管的默认值、内置 GitHub 工具、如何[运行测试和服务](#run-tests-start-services-and-add-packages)、每台 VM 获得的[资源限制](#resource-limits)，以及长时间运行工作的[时间限制](#time-limits)。

> [!NOTE]
>
> 你的组织路由到[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)的会话改为在你自己的 runner 上运行，使用你的 runner 镜像提供的工具。

### 你的设置中有哪些会延续过来

> [!NOTE]
>
> [项目](https://code.claude.com/docs/en/claude-projects.md)中的云线程加载下表中的仓库配置较少。它启动时不带 `.mcp.json` 服务器或 `.claude/settings.json` 的 hook 和权限规则，并且可能跳过技能、agent 和命令。见[线程从仓库中获取什么](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories)。
>
> [PR Steward](https://code.claude.com/docs/en/pr-steward-pull-requests.md#save-pr-steward-instructions-for-everyone-in-a-repository) 会话和[审批分类器运行（Approvals classifier runs）](https://code.claude.com/docs/en/approvals-classifiers.md#what-a-classifier-run-can-read-and-change)加载的内容也更少。

云会话从你仓库的全新克隆开始。你组织的策略通过[服务器托管设置（server-managed settings）](https://code.claude.com/docs/en/server-managed-settings.md)单独到达。

| | 云会话中可用 | 原因 |
| :- | :- | :- |
| 你仓库的 `CLAUDE.md` | 是 | 克隆的一部分 |
| 你仓库的 `.claude/settings.json` hook，以及 `deny` 和 `ask` 权限规则 | 是，在只有一个仓库的会话中 | 克隆的一部分。对于有多个仓库的会话，见[它读取哪些设置](https://code.claude.com/docs/en/settings.md#settings-in-cloud-sessions) |
| 你仓库的 `.claude/settings.json` `allow` 规则和 [`additionalDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-additionaldirectories) | 否，在 Anthropic 托管环境中 | 这些需要[工作区信任（workspace trust）](https://code.claude.com/docs/en/permissions.md#project-allow-rules-and-workspace-trust)，而会话启动时没有它 |
| 你仓库的 `.mcp.json` MCP 服务器 | 是，在只有一个仓库的会话中 | 克隆的一部分，从会话的工作目录找到。对于自托管环境，见[应用哪个仓库的设置](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#repository-settings-in-sessions-with-several-repositories) |
| 你仓库的 `.claude/rules/` | 是 | 克隆的一部分 |
| 你仓库的 `.claude/skills/`、`.claude/agents/`、`.claude/commands/` | 是 | 克隆的一部分 |
| 你仓库的 `.claude/settings.json` 中声明的 marketplace | 否，在 Anthropic 托管环境中 | 会话不会添加仓库在 [`extraKnownMarketplaces`](https://code.claude.com/docs/en/settings-reference#extraknownmarketplaces) 下列出的 marketplace。对于自托管环境，见[应用哪个仓库的设置](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#repository-settings-in-sessions-with-several-repositories) |
| 你组织的[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md) | 是，[Claude Tag](https://claude.com/docs/claude-tag/overview) 会话和使用 [Amazon Bedrock 或 Google Cloud 的 Agent Platform](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#what-differs-from-sessions-on-the-anthropic-api) 的自托管 runner 除外 | 在会话启动时从 Anthropic 的服务器获取。关于 `availableModels` 在云会话中如何执行，见[入口覆盖范围（Surface coverage）](https://code.claude.com/docs/en/model-config.md#surface-coverage)。通过 MDM 或托管设置文件部署到你设备的设置不会到达云环境。在[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)中，会话还会读取 runner 镜像中的托管设置文件，具体遵循 [Claude Code 如何合并托管来源](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources) |
| 你的用户 `~/.claude/CLAUDE.md` | 否 | 位于你的机器上，不在仓库中。见[添加个人偏好而不提交到仓库](#add-personal-preferences-without-committing-to-the-repo) |
| 你的用户 `~/.claude/skills/`、`~/.claude/agents/`、`~/.claude/commands/` | 否 | 位于你的机器上，不在仓库中。请改为将它们提交到仓库的 `.claude/` 目录。云会话会自动加载[你在 claude.ai 上启用的技能](https://code.claude.com/docs/en/skills.md#skills-in-cowork-and-cloud-sessions) |
| 仅在你的用户设置中启用的插件 | 否 | 用户作用域的 `enabledPlugins` 位于你机器上的 `~/.claude/settings.json`。要使用插件，见[安装插件](https://code.claude.com/docs/en/plugins/install.md#install-a-plugin)下的 **Cloud session** 标签页 |
| 你用 `claude mcp add` 在默认本地作用域或用户作用域添加的 MCP 服务器 | 否 | 在这些作用域下，该命令写入你机器上的 `~/.claude.json`。从仓库根目录运行 `claude mcp add --scope project`，写入仓库的 [`.mcp.json`](https://code.claude.com/docs/en/mcp#project-scope)，然后提交该文件。只有一个仓库的会话会加载它 |
| 你仓库的 `.claude/settings.json` `env` 块中的传输变量，例如 `NODE_EXTRA_CA_CERTS` 和 [mTLS 客户端证书变量](https://code.claude.com/docs/en/network-config.md#mtls-authentication) | 否 | 托管环境管理会话的 API 连接，因此 Claude Code 忽略这些键，并在会话调试日志中记录每个被忽略的键 |
| Claude 调用的服务的 API 密钥和令牌 | 在 Anthropic 托管环境中，作为[网络密钥](#add-network-secrets) | 你在环境上添加一次密钥，agent 代理会把它附加到发往你列出的主机的请求中。agent 代理[无法附加](#requests-that-never-get-the-credential)的密钥仍留在环境变量中 |
| 交互式认证，如 AWS SSO | 否 | 不支持。SSO 需要无法在云会话中运行的基于浏览器的登录 |

要让自己的配置在云会话中可用，请把它提交到仓库。

任何使用该环境的人都能读取其环境变量和 setup 脚本。对话框在 **Environment variables** 下的说明指出了这一点，并警告不要在那里放置密钥。在 Anthropic 托管环境中，可以把 agent 代理能附加的密钥存储为[网络密钥](#add-network-secrets)代替。

#### 添加个人偏好而不提交到仓库

在 Anthropic 托管环境中，添加一个[setup 脚本](#setup-scripts)为你不想放进共享仓库的偏好写入 `~/.claude/CLAUDE.md`。Claude Code 会在会话中把该文件加载为[用户指令](https://code.claude.com/docs/en/memory.md#choose-where-to-put-claude-md-files)。此示例设置提交信息偏好：

```bash
#!/bin/bash
mkdir -p ~/.claude
cat > ~/.claude/CLAUDE.md <<'EOF'
Use conventional commit messages.
EOF
```

把脚本放在你自己的某个环境上，而不是[共享环境](#organization-shared-environments)上。

在下一次云会话中运行 `/context`，确认 `/root/.claude/CLAUDE.md` 出现在 **Memory files** 下。

### 已安装工具

云会话预装了常见语言运行时、构建工具和数据库。下表按类别汇总包含的内容。

| 类别 | 包含 |
| :- | :- |
| **Python** | Python 3.x，含 pip、poetry、uv、black、mypy、pytest、ruff |
| **Node.js** | 22（默认）和 24，含 npm、yarn、pnpm、bun¹、eslint、prettier、chromedriver。要使用 24，请在与 `node` 相同的命令中把 `/opt/node24/bin` 放在 `PATH` 最前面 |
| **Ruby** | 3.1、3.2、3.3，含 gem、bundler、rbenv |
| **PHP** | 8.3，含 Composer |
| **Java** | OpenJDK 21，含 Maven 和 Gradle |
| **Go** | Go，含模块支持 |
| **Rust** | rustc 和 cargo |
| **C/C++** | GCC、Clang、cmake、ninja、conan |
| **Docker** | docker、dockerd、docker compose |
| **数据库** | PostgreSQL 16、Redis 7.0 |
| **浏览器** | 位于 `/usr/bin/google-chrome` 的 Chrome for Testing，`CHROME_PATH` 环境变量设为该路径 |
| **实用工具** | git、gh、jq、yq、ripgrep、tmux、vim、nano |

¹ Bun 已安装，但在获取包时存在已知的[代理兼容性问题](#install-dependencies-with-a-sessionstart-hook)。

要获取此表中大多数工具的版本，请让 Claude 在云会话中运行 `check-tools`。它是安装在各会话 VM 上的 shell 命令，不是用 `/` 输入的斜杠命令；你请 Claude 运行是因为[所有 VM 命令都由 Claude 为你运行](#run-tests-start-services-and-add-packages)。对于它不报告的工具，例如 Ruby、PHP、bun、PostgreSQL 或 Redis，请让 Claude 运行该工具自己的版本命令，例如 `psql --version`。

此列表之外的工具链（例如 .NET SDK）不会预装，即使其包注册表在[默认允许列表](#default-allowed-domains)中也是如此。请用 [setup 脚本](#setup-scripts)安装它们。

### 处理 GitHub issue 和拉取请求

云会话包含内置 GitHub 工具，让 Claude 无需任何设置即可读取 issue、列出拉取请求、获取 diff 和发表评论。这些工具通过 [GitHub 代理](#github-proxy)认证，使用你在 [GitHub 认证选项](https://code.claude.com/docs/en/claude-code-on-the-web.md#github-authentication-options)中配置的任一方法，因此你的令牌永远不会进入容器。

你可以在[环境设置](#set-environment-variables)中自行设置 `GH_TOKEN` 或 `GITHUB_TOKEN`，或者两者都不设置，让 [GitHub 代理](#github-proxy)为你认证：

* 如果你设置了令牌，它会原样传递到容器中，因此你的脚本和 GitHub 的 [`gh` CLI](https://cli.github.com) 可以直接使用它。
* 如果你两者都未设置，且 [GitHub 代理](#github-proxy)正在为你的会话处理认证，那么在 Claude 运行的命令中，这两个变量都会读取为占位字符串 `proxy-injected`，代理会在发往 GitHub 的出站请求中替换为你的真实凭证。针对已附加仓库的 `gh api` 调用无需你自己的令牌即可工作，但直接读取 `GITHUB_TOKEN` 的脚本得到的是占位符，而不是可用的令牌。

你设置的令牌是普通环境变量，因此任何使用该环境的人都能读取它；代理路径则把凭证排除在环境配置和会话 VM 之外。

要检查你的会话属于哪种情况，请让 Claude 运行 `echo $GH_TOKEN`。

GitHub 的 [`gh` CLI](https://cli.github.com) 已预装。如果你需要内置工具没有覆盖的 GitHub 操作，请让 Claude 用 `gh api` 调用 REST API。使用 REST API 的 `gh` 子命令（例如 `gh workflow list`）也能工作。代理会[拒绝使用 GraphQL 的子命令](#github-proxy)，例如 `gh pr` 和 `gh issue`。`gh` 会自动读取 `GH_TOKEN`，因此你无需运行 `gh auth login`。

### 把输出链接回会话

每个云会话在 claude.ai 上都有一个转录 URL，会话可以从 `CLAUDE_CODE_REMOTE_SESSION_ID` 环境变量读取自己的 ID。用它在 PR 正文、提交信息、Slack 帖子或生成的报告中放入可追溯的链接，让评审者可以打开产生它们的运行。

Claude Code 会指示 Claude 在云会话的提交中添加 `Claude-Session: <url>` git trailer。要关闭该 trailer 指示，请在[会话读取的设置文件](https://code.claude.com/docs/en/settings.md#settings-in-cloud-sessions)中把 [`attribution.sessionUrl`](https://code.claude.com/docs/en/settings-reference#attribution-sessionurl) 设为 `false`。

要把会话链接包含在提交或 PR 之外的地方（例如 Claude 发布的 Slack 消息或它编写的报告文件），请让 Claude 运行以下命令并使用其输出。该命令会把环境变量值中的 `cse_` 前缀转换为转录 URL 期望的 `session_` 前缀：

```bash
echo "https://claude.ai/code/${CLAUDE_CODE_REMOTE_SESSION_ID/#cse_/session_}"
```

### 运行测试、启动服务和添加包

你无法获得进入会话 VM 的 shell。Claude 会为你运行每条命令，因此请把本节中的任务写成提示词中的请求。

#### 运行测试

Claude 在完成任务的过程中运行测试。在提示词中提出要求，例如「fix the failing tests in `tests/`」或「run pytest after each change」。随[预装工具链](#installed-tools)提供的测试运行器（如 pytest 和 cargo test）无需额外设置即可工作。你的项目声明为依赖的测试运行器（如 jest）会随依赖一起安装。

#### 启动服务

PostgreSQL 和 Redis 已预装但默认不运行。请让 Claude 启动你需要的那个；它运行以下命令：

```bash
service postgresql start
```

```bash
service redis-server start
```

Docker 可用于运行容器化服务。让 Claude 运行 `docker compose up` 来启动你项目的服务。拉取镜像的网络访问遵循环境的[访问级别](#access-levels)，[默认允许列表](#default-allowed-domains)包含 Docker Hub 和其他常见注册表。

如果你的镜像很大或拉取很慢，请把 `docker compose pull` 或 `docker compose build` 加入你的 [setup 脚本](#setup-scripts)。[环境缓存（environment cache）](#environment-caching)会保留拉取的镜像，因此每个新会话的磁盘上都有它们。缓存只存储文件，不存储运行中的进程，因此 Claude 仍会在每个会话中启动容器。

#### 添加包

要添加未预装的包，请使用 [setup 脚本](#setup-scripts)。[环境缓存](#environment-caching)会保留脚本安装的内容，因此你在那里安装的包在每个会话开始时都可用，无需每次重新安装。你也可以让 Claude 在会话中途安装包，但这些安装不会延续到其他会话。

### 资源限制

Anthropic 托管环境中的云会话以大致如下的资源上限运行，这些上限可能随时间变化：

* 4 个 vCPU
* 16 GB 内存
* 30 GB 磁盘

VM 可能会停止需要显著更多内存的任务，例如大型构建作业或内存密集型测试。对于超出这些限制的工作负载，请使用[远程控制](https://code.claude.com/docs/en/remote-control.md)在你自己的硬件上运行 Claude Code，或在由你组织运营的计算资源上的[自托管环境](https://code.claude.com/docs/en/self-hosted-environments)中运行云会话。

### 时间限制

在 Anthropic 托管环境中，以下时间限制适用于云会话中长时间运行的工作，例如构建、安装或测试运行。每一项都链接到定义该限制的小节。

* **Claude 运行的命令**：云环境不设置自己的命令超时，因此适用 Bash 工具的默认值。Claude 默认等待前台命令 2 分钟，并可要求最长 10 分钟。

  当命令达到其[超时](https://code.claude.com/docs/en/tools-reference.md#timeout-and-output-limits)时，Claude Code 可以[把它移到后台](https://code.claude.com/docs/en/tools-reference.md#foreground-commands-that-move-to-the-background)。这样移动的命令可以继续运行，直到 Claude Code 在其[后台时间限制](https://code.claude.com/docs/en/tools-reference.md#time-limit-for-background-commands)处停止它。把 `BASH_DEFAULT_TIMEOUT_MS` 设为高于 `1800000` 毫秒会同时延长该限制和前台默认值。
* **SessionStart hook**：除非你在 hook 条目上以秒为单位设置 [`timeout`](https://code.claude.com/docs/en/hooks#common-fields)，否则 Claude Code 会在 600 秒后取消 `command` hook。Claude Code 不会对以 [`async: true`](https://code.claude.com/docs/en/hooks#run-hooks-in-the-background) 运行的 hook 强制执行该超时。
* **Setup 脚本**：耗时超过约五分钟的脚本不会被缓存。[脚本要求](#script-requirements)介绍了如何控制在该时间内。
* **空闲会话**：在没有活动几分钟后，会话的 VM 会暂停并保存其文件，暂停的 VM 之后可能被回收。[设置环境变量](#set-environment-variables)描述了每种情况下会话会读取什么，[环境已过期](https://code.claude.com/docs/en/claude-code-on-the-web.md#environment-expired)介绍了如何重新打开 VM 已被回收的会话。如果你的组织[关闭了个人环境](#turn-off-personal-environments)，个人环境中暂停的 VM 无法重启。

要延长环境会话的命令超时，请把 [`BASH_DEFAULT_TIMEOUT_MS` 和 `BASH_MAX_TIMEOUT_MS`](https://code.claude.com/docs/en/env-vars#variables)添加到环境的[环境变量](#set-environment-variables)中。两者都以毫秒为单位。例如，`BASH_DEFAULT_TIMEOUT_MS=600000` 会把默认值变为 10 分钟。

## Setup 脚本

setup 脚本是在新云会话启动时、Claude Code 启动之前运行的 Bash 脚本。使用 setup 脚本安装依赖、配置工具或获取会话需要但未预装的任何内容。

脚本以 root 身份在 Ubuntu 24.04 上运行，因此 `apt install` 和大多数语言包管理器都能工作。

### 添加 setup 脚本

要向你自己的环境添加 setup 脚本，你可以输入或粘贴它，或加载文本文件（例如 `setup.sh`）。[添加或编辑环境](#configure-your-environment)并选择 **Setup script** 行。在打开的框中输入脚本，或选择 **Choose file** 用不超过 64 KB 的文件文本替换框中的内容。然后选择 **Add environment** 或 **Save changes**。

此示例安装 [ShellCheck](https://www.shellcheck.net/)，它未预装。

```bash
#!/bin/bash
apt update && apt install -y shellcheck
```

### 脚本要求

setup 脚本有四条需要留意的约束：

* **退出码为零**：如果脚本以非零退出，会话会[启动失败](https://code.claude.com/docs/en/web-quickstart.md#setup-script-failed)，或在缺少脚本未能安装的内容的情况下启动。给非关键命令追加 `|| true`，这样偶发的安装失败不会导致脚本失败。
* **在五分钟内完成**：把脚本总运行时间控制在约五分钟以内，以便构建[环境缓存](#environment-caching)。如果设置耗时更长，环境不会被缓存。用 `&` 和 `wait` 并行运行相互独立的安装，并把任何无法在时限内完成的单个下载移到在后台启动它的 [SessionStart hook](#setup-scripts-vs-sessionstart-hooks) 中。如果新会话在设置期间卡住或失败，见[新会话在设置期间挂起或超时](https://code.claude.com/docs/en/web-quickstart.md#new-sessions-hang-or-time-out-during-setup)。
* **安装的网络访问**：包安装需要访问注册表。默认 **Limited** 级别并勾选 **Allow package managers** 时，覆盖[常见包注册表](#default-allowed-domains)，包括 npm、PyPI、RubyGems 和 crates.io。网络访问为 **None** 时，安装会失败。
* **环境变量尚未设置**：脚本在会话设置环境的[环境变量](#set-environment-variables)之前运行。请把脚本所需的任何值设置在脚本本身中。

### 环境缓存

setup 脚本在你首次在某个环境中启动会话时运行。当设置在大约[五分钟](#script-requirements)内完成时，Anthropic 会对文件系统进行快照，并把该快照用作之后会话的起点。新会话启动时，你的依赖、工具和 Docker 镜像已在磁盘上，并跳过 setup 脚本步骤。即使脚本安装大型工具链或拉取容器镜像，这也能让启动保持快速。如果设置耗时超过约五分钟，环境不会被缓存。

缓存是文件系统快照，因此它保留 setup 脚本写入磁盘的内容，丢失只运行过的东西。你安装的包、拉取的 Docker 镜像以及写入的文件都会保留。脚本启动的数据库、`docker compose up` 启动的栈或任何其他后台进程不会保留；请在每次会话中让 Claude 启动它们，或使用 [SessionStart hook](#setup-scripts-vs-sessionstart-hooks)。

在以下情况下，setup 脚本会再次运行以重建缓存，例如：

* 你更改环境的 setup 脚本或允许的网络主机
* 缓存在约两天后过期

在 Anthropic 托管环境中，当会话的 VM 在[空闲后被恢复](#set-environment-variables)时，setup 脚本不会运行。对脚本的更改只有在现有托管会话的 VM 被[回收](https://code.claude.com/docs/en/claude-code-on-the-web.md#environment-expired)并重建后才会到达。要立即应用更改，请在会话中运行这些命令，或启动新会话。

你不需要自行启用缓存或管理快照。

### Setup 脚本与 SessionStart hook 的对比

使用 setup 脚本置备 VM 本身：预装工具链和未[预装](#installed-tools)的 CLI 工具。使用 [SessionStart hook](https://code.claude.com/docs/en/hooks.md#sessionstart) 处理应在云和本地都运行的项目设置，例如 `npm install`。

云会话启动时，setup 脚本和 SessionStart hook 按固定顺序运行。下表比较它们在哪里配置、何时运行以及在哪里运行。

| | Setup 脚本 | SessionStart hook |
| - | - | - |
| **在哪里配置** | [claude.ai/code](https://claude.ai/code) 的环境对话框，以及[共享环境](#organization-shared-environments)用的 **Cloud environments** 管理员页面 | [设置文件](https://code.claude.com/docs/en/settings.md#where-settings-live)，例如你仓库的 `.claude/settings.json`；哪些文件能到达云会话见[你的设置中有哪些会延续过来](#what-carries-over-from-your-setup) |
| **何时运行** | Claude Code 启动之前，存在[缓存环境](#environment-caching)时跳过 | Claude Code 启动之后，每个会话（包括恢复的会话）都运行 |
| **在哪里运行** | 仅云会话 | 本地和云会话 |

如果你的用户级 `~/.claude/settings.json` 中有 SessionStart hook，不要指望它们在云中运行。用户级设置留在你的机器上。其他 hook 是否运行取决于会话在哪里运行：

* **Anthropic 托管环境**：Claude Code 运行你组织的[服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)中的 hook，以及在[项目](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories)线程之外来自仓库的 hook。 [Claude Tag](https://claude.com/docs/claude-tag/overview) 会话不会收到服务器托管设置，因此其中的服务器托管设置 hook 不会运行。
* **[自托管环境](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#permissions-and-tool-approval)**：Claude Code 还会运行运营者从 runner 主机的 `~/.claude/` 预置的 hook，以及 runner 镜像的托管设置文件中的 hook（当该文件是 [Claude Code 应用的托管来源](https://code.claude.com/docs/en/managed-settings.md#how-claude-code-combines-managed-sources)之一时）。

### 用 SessionStart hook 安装依赖

要只在[项目](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories)线程之外的云会话中安装依赖，请把一个 SessionStart hook 与一个检查运行位置的脚本配对。

首先，把 SessionStart hook 添加到仓库的 `.claude/settings.json`。此配置告诉 Claude Code 在会话启动或恢复时从仓库运行 `scripts/install_pkgs.sh`：

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "startup|resume",
        "hooks": [
          {
            "type": "command",
            "command": "bash \"$CLAUDE_PROJECT_DIR\"/scripts/install_pkgs.sh"
          }
        ]
      }
    ]
  }
}
```

`matcher` 把 hook 限制在 `startup` 和 `resume` 事件，`$CLAUDE_PROJECT_DIR` 解析为仓库根目录，因此无论会话的工作目录在哪里，hook 都能找到脚本。

接下来，在 `scripts/install_pkgs.sh` 创建脚本。它在云之外会立即退出，否则安装你的依赖。自上次成功安装以来，如果 `package.json`、`package-lock.json` 和脚本本身均未改变，它会跳过 `npm install`：

```bash
#!/bin/bash

if [ "$CLAUDE_CODE_REMOTE" != "true" ]; then
  exit 0
fi

cd "$CLAUDE_PROJECT_DIR" || exit 1
hashes=node_modules/.install_pkgs.sha256

if ! sha256sum --check --status "$hashes" 2>/dev/null; then
  # Delete the old hashes first, so a failed install runs again next time
  rm -f "$hashes"
  if npm install; then
    sha256sum scripts/install_pkgs.sh package.json package-lock.json > "$hashes" || rm -f "$hashes"
  fi
fi

# pip skips requirements that are already satisfied
pip install -r requirements.txt
exit 0
```

`CLAUDE_CODE_REMOTE` 检查把安装限定在云会话：会话 VM 的环境把该变量设为 `true`，它在本地从不为 `true`，因此在你自己的笔记本电脑上，脚本会在安装任何内容之前退出。

要确认 `npm install` 成功，请启动云会话并让 Claude 显示 `node_modules/.install_pkgs.sha256`。该文件列出三个文件各自的哈希。如果文件缺失，请让 Claude 运行 `npm install` 并报告错误。

> [!NOTE]
>
> 如果 `npm install` 还会读取其他文件，例如工作区的 `package.json`、一个 `.npmrc`，或你的 `postinstall` 脚本的输入，请把它们添加到保存哈希的 `sha256sum` 命令中。否则，这些文件之一更改后，你仍会保留旧包。

#### 云会话中的限制

SessionStart hook 在云中的行为与本地相同，但有以下注意事项：

* **每个会话一个仓库**：在 Anthropic 托管环境中，有多个仓库的会话不会加载任何仓库 `.claude/settings.json` 中的 hook，因此你在那里定义的 SessionStart hook 不会运行。请改为用 [setup 脚本](#setup-scripts)为这些会话安装依赖。自托管环境见[应用哪个仓库的设置](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#repository-settings-in-sessions-with-several-repositories)。
* **不在项目的云线程中**：[项目](https://code.claude.com/docs/en/claude-projects.md#what-threads-pick-up-from-your-repositories)中的云线程无论仓库数量多少，都不会运行仓库 `.claude/settings.json` 中的 hook。在 Anthropic 托管环境中，请用 [setup 脚本](#setup-scripts)为线程安装依赖。在自托管环境中，请改用[runner 主机的设置](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#repository-settings-in-sessions-with-several-repositories)中的 hook。
* **没有仅限云的作用域控制**：hook 在本地和云会话中都会运行。要跳过本地执行，除非 `CLAUDE_CODE_REMOTE` 环境变量为 `true`，否则提前退出，就像[依赖安装脚本](#install-dependencies-with-a-sessionstart-hook)所做的那样。
* **需要网络访问**：安装命令需要访问包注册表。如果你的环境使用 **None** 网络访问，这些 hook 会失败。在默认 **Limited** 级别并勾选 **Allow package managers** 时，[默认允许列表](#default-allowed-domains)覆盖 npm、PyPI、RubyGems 和 crates.io。
* **代理兼容性**：在 Anthropic 托管环境中，来自会话 VM 的出站流量经过[安全代理](#security-proxy)，有些包管理器无法与之正常配合；Bun 是一个已知例子。在[自托管环境](https://code.claude.com/docs/en/self-hosted-environments-deploy.md#default-deny-egress)中，出站流量改为经过你自己的网络边界。
* **增加启动延迟**：hook 在每次会话启动或恢复时运行，不像 setup 脚本那样受益于[环境缓存](#environment-caching)。通过跳过已完成的工作来保持安装脚本快速，就像[依赖安装脚本](#install-dependencies-with-a-sessionstart-hook)所做的那样。

要自定义基础镜像，请使用 setup 脚本在[提供的镜像](#installed-tools)之上安装你需要的内容，或用 `docker compose` 让 Claude 与自己的镜像作为容器一起运行。尚不支持完全替换基础镜像。

## 默认允许的域名

如果你的组织应用了统一 HIPAA 配置，会话可访问的域名见[统一 HIPAA 配置下的网络访问](#network-access-with-the-unified-hipaa-configuration)。

在 **Limited** 网络访问下勾选 **Allow package managers**（新环境即如此）时，会话可以访问以下域名。带 `*` 标记的域名表示通配符子域匹配，因此 `*.gcr.io` 允许 `gcr.io` 的任何子域。

> [accordion] Anthropic 服务
>
> * api.anthropic.com
> * docs.claude.com
> * platform.claude.com
> * code.claude.com
> * claude.ai
> * claude.com
> * support.claude.com
> * anthropic.com
> * [www.anthropic.com](http://www.anthropic.com)

> [accordion] 版本控制
>
> * github.com
> * [www.github.com](http://www.github.com)
> * api.github.com
> * npm.pkg.github.com
> * raw\.githubusercontent.com
> * pkg-npm.githubusercontent.com
> * objects.githubusercontent.com
> * release-assets.githubusercontent.com
> * codeload.github.com
> * avatars.githubusercontent.com
> * camo.githubusercontent.com
> * gist.github.com
> * gitlab.com
> * [www.gitlab.com](http://www.gitlab.com)
> * registry.gitlab.com
> * bitbucket.org
> * [www.bitbucket.org](http://www.bitbucket.org)
> * api.bitbucket.org

> [accordion] 容器注册表
>
> * registry-1.docker.io
> * auth.docker.io
> * index.docker.io
> * hub.docker.com
> * [www.docker.com](http://www.docker.com)
> * production.cloudflare.docker.com
> * production.cloudfront.docker.com
> * download.docker.com
> * gcr.io
> * \*.gcr.io
> * ghcr.io
> * mcr.microsoft.com
> * \*.data.mcr.microsoft.com
> * public.ecr.aws

> [accordion] 云平台
>
> * cloud.google.com
> * accounts.google.com
> * gcloud.google.com
> * \*.googleapis.com
> * storage.googleapis.com
> * compute.googleapis.com
> * container.googleapis.com
> * azure.com
> * portal.azure.com
> * microsoft.com
> * [www.microsoft.com](http://www.microsoft.com)
> * \*.microsoftonline.com
> * packages.microsoft.com
> * dotnet.microsoft.com
> * dot.net
> * visualstudio.com
> * dev.azure.com
> * \*.amazonaws.com
> * \*.api.aws
> * oracle.com
> * [www.oracle.com](http://www.oracle.com)
> * java.com
> * [www.java.com](http://www.java.com)
> * java.net
> * [www.java.net](http://www.java.net)
> * download.oracle.com
> * yum.oracle.com
> * \*.r2.cloudflarestorage.com

> [accordion] JavaScript 与 Node 包管理器
>
> * registry.npmjs.org
> * [www.npmjs.com](http://www.npmjs.com)
> * [www.npmjs.org](http://www.npmjs.org)
> * npmjs.com
> * npmjs.org
> * yarnpkg.com
> * registry.yarnpkg.com
> * jsr.io
> * npm.jsr.io

> [accordion] Python 包管理器
>
> * pypi.org
> * [www.pypi.org](http://www.pypi.org)
> * files.pythonhosted.org
> * pythonhosted.org
> * test.pypi.org
> * pypi.python.org
> * pypa.io
> * [www.pypa.io](http://www.pypa.io)

> [accordion] Ruby 包管理器
>
> * rubygems.org
> * [www.rubygems.org](http://www.rubygems.org)
> * api.rubygems.org
> * index.rubygems.org
> * ruby-lang.org
> * [www.ruby-lang.org](http://www.ruby-lang.org)
> * rubyforge.org
> * [www.rubyforge.org](http://www.rubyforge.org)
> * rubyonrails.org
> * [www.rubyonrails.org](http://www.rubyonrails.org)
> * rvm.io
> * get.rvm.io

> [accordion] Rust 包管理器
>
> * crates.io
> * [www.crates.io](http://www.crates.io)
> * index.crates.io
> * static.crates.io
> * rustup.rs
> * static.rust-lang.org
> * [www.rust-lang.org](http://www.rust-lang.org)

> [accordion] Go 包管理器
>
> * proxy.golang.org
> * sum.golang.org
> * index.golang.org
> * golang.org
> * [www.golang.org](http://www.golang.org)
> * goproxy.io
> * pkg.go.dev

> [accordion] JVM 包管理器
>
> * maven.org
> * repo.maven.org
> * central.maven.org
> * repo1.maven.org
> * repo.maven.apache.org
> * maven.google.com
> * jcenter.bintray.com
> * gradle.org
> * [www.gradle.org](http://www.gradle.org)
> * services.gradle.org
> * plugins.gradle.org
> * plugins-artifacts.gradle.org
> * kotlinlang.org
> * [www.kotlinlang.org](http://www.kotlinlang.org)
> * spring.io
> * repo.spring.io

> [accordion] 其他包管理器
>
> * packagist.org (PHP Composer)
> * [www.packagist.org](http://www.packagist.org)
> * repo.packagist.org
> * nuget.org (.NET NuGet)
> * [www.nuget.org](http://www.nuget.org)
> * api.nuget.org
> * pub.dev (Dart/Flutter)
> * api.pub.dev
> * hex.pm (Elixir/Erlang)
> * [www.hex.pm](http://www.hex.pm)
> * cpan.org (Perl CPAN)
> * [www.cpan.org](http://www.cpan.org)
> * metacpan.org
> * [www.metacpan.org](http://www.metacpan.org)
> * api.metacpan.org
> * cocoapods.org (iOS/macOS)
> * [www.cocoapods.org](http://www.cocoapods.org)
> * cdn.cocoapods.org
> * haskell.org
> * [www.haskell.org](http://www.haskell.org)
> * hackage.haskell.org
> * swift.org
> * [www.swift.org](http://www.swift.org)

> [accordion] Linux 发行版
>
> * archive.ubuntu.com
> * security.ubuntu.com
> * ubuntu.com
> * [www.ubuntu.com](http://www.ubuntu.com)
> * \*.ubuntu.com
> * ppa.launchpad.net
> * launchpad.net
> * [www.launchpad.net](http://www.launchpad.net)
> * \*.nixos.org

> [accordion] 开发工具与平台
>
> * dl.k8s.io (Kubernetes)
> * pkgs.k8s.io
> * k8s.io
> * [www.k8s.io](http://www.k8s.io)
> * releases.hashicorp.com (HashiCorp)
> * apt.releases.hashicorp.com
> * rpm.releases.hashicorp.com
> * archive.releases.hashicorp.com
> * hashicorp.com
> * [www.hashicorp.com](http://www.hashicorp.com)
> * repo.anaconda.com (Anaconda/Conda)
> * conda.anaconda.org
> * anaconda.org
> * [www.anaconda.com](http://www.anaconda.com)
> * anaconda.com
> * continuum.io
> * apache.org (Apache)
> * [www.apache.org](http://www.apache.org)
> * archive.apache.org
> * downloads.apache.org
> * eclipse.org (Eclipse)
> * [www.eclipse.org](http://www.eclipse.org)
> * download.eclipse.org
> * nodejs.org (Node.js)
> * [www.nodejs.org](http://www.nodejs.org)
> * developer.apple.com
> * developer.android.com
> * pkg.stainless.com
> * binaries.prisma.sh

> [accordion] 云服务与监控
>
> * http-intake.logs.datadoghq.com
> * \*.datadoghq.com
> * \*.datadoghq.eu
> * api.honeycomb.io

> [accordion] 内容分发与镜像
>
> * sourceforge.net
> * \*.sourceforge.net
> * packagecloud.io
> * \*.packagecloud.io
> * fonts.googleapis.com
> * fonts.gstatic.com

> [accordion] Schema 与配置
>
> * json-schema.org
> * [www.json-schema.org](http://www.json-schema.org)
> * json.schemastore.org
> * [www.schemastore.org](http://www.schemastore.org)

> [accordion] 模型上下文协议（Model Context Protocol）
>
> * \*.modelcontextprotocol.io

## 相关资源

* [云会话参考](https://code.claude.com/docs/en/claude-code-on-the-web.md)：启动、管理和共享云会话
* [云会话快速开始](https://code.claude.com/docs/en/web-quickstart.md)：连接 GitHub 并启动你的第一个云会话
* [Claude Tag](https://claude.com/docs/claude-tag/overview)：Claude 从 Slack 启动的会话运行在同样环境中
* [云端定时任务](https://code.claude.com/docs/en/routines.md)：定时运行使用相同的环境和网络访问级别
* [远程控制](https://code.claude.com/docs/en/remote-control.md)：改为在你自己的机器网络和文件上运行会话
* [自托管环境](https://code.claude.com/docs/en/self-hosted-environments)：在你自己组织的基础设施上运行云会话
* [SessionStart hook](https://code.claude.com/docs/en/hooks.md#sessionstart)：提交在仓库中、在本地和云会话中运行的设置
* [服务器托管设置](https://code.claude.com/docs/en/server-managed-settings.md)：从管理控制台下发的组织策略
