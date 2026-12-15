---
title: "文档：用 channels 把事件推入运行中的会话"
linkTitle: "Channels 通道"
date: 2026-12-15
originalTitle: "Push events into a running session with channels"
sourceUrl: "https://code.claude.com/docs/en/channels"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 协作流程, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：channel 是一个 MCP server，把消息、告警和 webhook 从外部推入正在运行的 Claude Code 会话，使 Claude 在用户不在终端时也能响应；研究预览阶段内置 Telegram、Discord 和 iMessage 插件，事件只在会话打开时到达，可通过同一 channel 双向回复。channel 以插件安装并用 --channels 启用（如 claude --channels plugin:telegram@claude-plugins-official），需要 claude.ai 或 Console API key 认证并保持 feature-flag fetching 开启，不支持 Amazon Bedrock、Google Cloud's Agent Platform 或 Microsoft Foundry。fakechat 是无需认证的 localhost 演示 channel，安装后以 --channels 启动并在 http://localhost:8787 推送消息；Telegram、Discord 和 iMessage 插件按发送者白名单检查私信，Telegram 和 Discord 通过配对码将发送者 ID 加入白名单，iMessage 给自己发消息会绕过访问控制。Team 和 Enterprise 的 claude.ai 组织默认阻止 channels，需 Owner 在 Organization settings > Claude Code > Channels 或管理设置中把 channelsEnabled 设为 true，也可用 allowedChannelPlugins 替换 Anthropic 维护的可注册插件名单；Pro、Max 和 Ultra 计划无需 channelsEnabled，可逐会话用 --channels 启用。

**保留理由**：说明 channels 的用途、Telegram/Discord/iMessage 与 fakechat 的安装配置步骤、--channels 启用方式、安全白名单、企业管控和研究预览限制。

---

用通道（channels）把事件推入运行中的会话

> 使用通道（channels）从 MCP 服务器将消息、警报和 webhook 推入你的 Claude Code 会话。转发 CI 结果、聊天消息和监控事件，让 Claude 在你离开时也能做出响应。

> [!NOTE]
>
> 通道处于[研究预览](#research-preview)阶段。它们需要通过 claude.ai 或 Console API 密钥进行 Anthropic 认证，在 Amazon Bedrock、Google Cloud's Agent Platform 或 Microsoft Foundry 上不可用。Team 和 Enterprise 组织必须[显式启用它们](#enterprise-controls)。
>
> 要使用通道，请保持[功能标志获取](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)开启。

通道是一个 MCP 服务器，它把事件推入你正在运行的 Claude Code 会话，让 Claude 能够对你不在终端时发生的事情做出反应。通道可以是双向的：Claude 读取事件并通过同一通道回复，就像一个聊天桥接。事件仅在会话打开时到达，因此如果需要常驻设置，请将 Claude 运行在后台进程或持久终端中。

与启动全新云会话或等待轮询的集成不同，事件到达的是你已打开的会话：见[通道如何比较](#how-channels-compare)。

你将通道作为插件安装，并用你自己的凭据配置它。研究预览中包含 Telegram、Discord 和 iMessage。

当 Claude 通过通道回复时，你在终端中能看到入站消息，但看不到回复文本。终端显示工具调用和确认信息（如「sent」），实际回复出现在另一平台。

如果你管理 Team、Enterprise 或 Console 组织，请参阅[为你的组织启用通道](#enterprise-controls)。要构建自己的通道，请参阅[通道参考](https://code.claude.com/docs/en/channels-reference.md)。

## 支持的通道

每个受支持的通道都是一个需要 [Bun](https://bun.sh) 的插件。在连接真实平台之前，想动手体验插件流程，可以试试 [fakechat 快速开始](#quickstart)。

> [标签页] Telegram
>
> 查看完整的 [Telegram 插件源码](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/telegram)。
>
> **1. 创建 Telegram 机器人**
>
> 在 Telegram 中打开 [BotFather](https://t.me/BotFather) 并发送 `/newbot`。给它一个显示名称和一个以 `bot` 结尾的唯一用户名。复制 BotFather 返回的 token。
>
> **2. 安装插件**
>
> 在终端中运行 `claude` 启动 Claude Code，然后在其提示符处输入：
>
> ```
> /plugin install telegram@claude-plugins-official
> ```
>
> 如果安装失败，请对照 Claude Code 报告的消息：
>
> * `Marketplace "claude-plugins-official" not found`：使用 `/plugin marketplace add anthropics/claude-plugins-official` 添加市场，然后重试安装。
> * `Plugin "<name>" not found in marketplace "claude-plugins-official"`：你本地的市场目录副本可能已过期。使用 `/plugin marketplace update claude-plugins-official` 刷新它，然后重试安装。如果重试打印相同的消息，请参阅[市场中未找到插件](https://code.claude.com/docs/en/plugins/troubleshooting.md#plugin-not-found-in-marketplace)。
>
> 当安装询问安装范围时，选择 user 范围选项，使插件在你的所有项目中可用。检查安装摘要：如果它报告 `Run /reload-plugins to apply.`，请参阅[不重启应用插件更改](https://code.claude.com/docs/en/plugins/cli-reference.md#reload-plugins)，使插件的 configure 命令可用。
>
> **3. 配置你的 token**
>
> 使用 BotFather 提供的 token 运行 configure 命令：
>
> ```
> /telegram:configure <token>
> ```
>
> 这会将其保存到 `~/.claude/channels/telegram/.env`。你也可以在启动 Claude Code 之前在 shell 环境中设置 `TELEGRAM_BOT_TOKEN`。
>
> **4. 启用通道后重启**
>
> 退出 Claude Code，并使用通道标志重新启动。这会启动 Telegram 插件，它开始轮询来自你机器人的消息：
>
> ```bash
> claude --channels plugin:telegram@claude-plugins-official
> ```
>
> **5. 配对账户**
>
> 打开 Telegram，向你的机器人发送任意消息。机器人会回复一个配对码。
>
> > [!NOTE]
> >
> > 如果你的机器人没有响应，请确保 Claude Code 正使用上一步的 `--channels` 运行。机器人只有在通道处于活动状态时才能回复。
>
> 回到 Claude Code，运行：
>
> ```
> /telegram:access pair <code>
> ```
>
> 然后锁定访问权限，使只有你的账户可以发送私信：
>
> ```
> /telegram:access policy allowlist
> ```

> [标签页] Discord
>
> 查看完整的 [Discord 插件源码](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/discord)。
>
> **1. 创建 Discord 机器人**
>
> 前往 [Discord Developer Portal](https://discord.com/developers/applications)，点击 **New Application** 并命名。在 **Bot** 部分创建一个用户名，然后点击 **Reset Token** 并复制 token。
>
> **2. 启用 Message Content Intent**
>
> 在机器人的设置中，滚动到 **Privileged Gateway Intents** 并启用 **Message Content Intent**。
>
> **3. 邀请机器人加入你的服务器**
>
> 前往 **OAuth2 > URL Generator**。选择 `bot` scope 并启用以下权限：
>
> * View Channels
> * Send Messages
> * Send Messages in Threads
> * Create Public Threads
> * Read Message History
> * Attach Files
> * Add Reactions
>
> 打开生成的 URL 将机器人添加到你的服务器。
>
> **4. 安装插件**
>
> 在终端中运行 `claude` 启动 Claude Code，然后在其提示符处输入：
>
> ```
> /plugin install discord@claude-plugins-official
> ```
>
> 如果安装失败，请对照 Claude Code 报告的消息：
>
> * `Marketplace "claude-plugins-official" not found`：使用 `/plugin marketplace add anthropics/claude-plugins-official` 添加市场，然后重试安装。
> * `Plugin "<name>" not found in marketplace "claude-plugins-official"`：你本地的市场目录副本可能已过期。使用 `/plugin marketplace update claude-plugins-official` 刷新它，然后重试安装。如果重试打印相同的消息，请参阅[市场中未找到插件](https://code.claude.com/docs/en/plugins/troubleshooting.md#plugin-not-found-in-marketplace)。
>
> 当安装询问安装范围时，选择 user 范围选项，使插件在你的所有项目中可用。检查安装摘要：如果它报告 `Run /reload-plugins to apply.`，请参阅[不重启应用插件更改](https://code.claude.com/docs/en/plugins/cli-reference.md#reload-plugins)，使插件的 configure 命令可用。
>
> **5. 配置你的 token**
>
> 使用你复制的机器人 token 运行 configure 命令：
>
> ```
> /discord:configure <token>
> ```
>
> 这会将其保存到 `~/.claude/channels/discord/.env`。你也可以在启动 Claude Code 之前在 shell 环境中设置 `DISCORD_BOT_TOKEN`。
>
> **6. 启用通道后重启**
>
> 退出 Claude Code，并使用通道标志重新启动。这会连接 Discord 插件，使你的机器人能够接收和响应消息：
>
> ```bash
> claude --channels plugin:discord@claude-plugins-official
> ```
>
> **7. 配对账户**
>
> 在 Discord 上向你的机器人发送私信。机器人会回复一个配对码。
>
> > [!NOTE]
> >
> > 如果你的机器人没有响应，请确保 Claude Code 正使用上一步的 `--channels` 运行。机器人只有在通道处于活动状态时才能回复。
>
> 回到 Claude Code，运行：
>
> ```
> /discord:access pair <code>
> ```
>
> 然后锁定访问权限，使只有你的账户可以发送私信：
>
> ```
> /discord:access policy allowlist
> ```

> [标签页] iMessage
>
> 查看完整的 [iMessage 插件源码](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/imessage)。
>
> iMessage 通道直接读取你的 Messages 数据库，并通过 AppleScript 发送回复。它需要 macOS，无需机器人 token 或外部服务。
>
> **1. 授予完全磁盘访问权限**
>
> 位于 `~/Library/Messages/chat.db` 的 Messages 数据库受 macOS 保护。服务器首次读取它时，macOS 会提示访问：点击 **Allow**。提示会列出启动 Bun 的任意应用，例如 Terminal、iTerm 或你的 IDE。
>
> 如果提示未出现或你点击了 Don't Allow，请在 **System Settings > Privacy & Security > Full Disk Access** 下手动授予访问权限，并添加你的终端。否则，服务器会立即退出并显示 `authorization denied`。
>
> **2. 安装插件**
>
> 在终端中运行 `claude` 启动 Claude Code，然后在其提示符处输入：
>
> ```
> /plugin install imessage@claude-plugins-official
> ```
>
> 如果安装失败，请对照 Claude Code 报告的消息：
>
> * `Marketplace "claude-plugins-official" not found`：使用 `/plugin marketplace add anthropics/claude-plugins-official` 添加市场，然后重试安装。
> * `Plugin "<name>" not found in marketplace "claude-plugins-official"`：你本地的市场目录副本可能已过期。使用 `/plugin marketplace update claude-plugins-official` 刷新它，然后重试安装。如果重试打印相同的消息，请参阅[市场中未找到插件](https://code.claude.com/docs/en/plugins/troubleshooting.md#plugin-not-found-in-marketplace)。
>
> 当安装询问安装范围时，选择 user 范围选项，使插件在你的所有项目中可用。
>
> 如果安装摘要报告 `Run /reload-plugins to apply.`，你在这里无需处理，因为下一步的重启会加载插件。
>
> **3. 启用通道后重启**
>
> 退出 Claude Code，并使用通道标志重新启动：
>
> ```bash
> claude --channels plugin:imessage@claude-plugins-official
> ```
>
> **4. 给自己发消息**
>
> 在登录了你 Apple ID 的任意设备上打开 Messages，并给自己发送一条消息。它会立即到达 Claude：与自己的聊天无需设置即可绕过访问控制。
>
> > [!NOTE]
> >
> > Claude 发送的第一条回复会触发 macOS 自动化提示，询问你的终端是否可以控制 Messages。点击 **OK**。
>
> **5. 允许其他发送者**
>
> 默认情况下，只有你自己的消息可以通过。要让其他联系人联系 Claude，请添加他们的 handle：
>
> ```
> /imessage:access allow +15551234567
> ```
>
> Handle 是 `+country` 格式的电话号码或 Apple ID 邮箱，例如 `user@example.com`。

## 快速开始

Fakechat 是一个官方支持的演示通道，在 localhost 上运行聊天 UI，无需认证，也无需配置外部服务。

安装并启用 fakechat 后，你可以在浏览器中输入，消息会到达你的 Claude Code 会话。Claude 回复后，回复会显示回浏览器。测试完 fakechat 界面后，可以试试 [Telegram](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/telegram)、[Discord](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/discord) 或 [iMessage](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/imessage)。

要尝试 fakechat 演示，你需要：

* 已[安装并认证](https://code.claude.com/docs/en/quickstart.md#step-1-install-claude-code)的 Claude Code，使用 claude.ai 账户或 Claude Console API 密钥
* 已安装 [Bun](https://bun.sh)。预构建的通道插件是 Bun 脚本。用 `bun --version` 检查；如果失败，[安装 Bun](https://bun.sh/docs/installation)。
* **Team、Enterprise 或受管理的 Console 组织**：你的管理员必须在管理设置中[启用通道](#enterprise-controls)

**1. 安装 fakechat 通道插件**

在终端中运行 `claude` 启动 Claude Code，然后在其提示符处输入安装命令：

```text
/plugin install fakechat@claude-plugins-official
```

如果安装失败，请对照 Claude Code 报告的消息：

* `Marketplace "claude-plugins-official" not found`：使用 `/plugin marketplace add anthropics/claude-plugins-official` 添加市场，然后重试安装。
* `Plugin "<name>" not found in marketplace "claude-plugins-official"`：你本地的市场目录副本可能已过期。使用 `/plugin marketplace update claude-plugins-official` 刷新它，然后重试安装。如果重试打印相同的消息，请参阅[市场中未找到插件](https://code.claude.com/docs/en/plugins/troubleshooting.md#plugin-not-found-in-marketplace)。

当安装询问安装范围时，选择 user 范围选项，使插件在你的所有项目中可用。

如果安装摘要报告 `Run /reload-plugins to apply.`，你在这里无需处理，因为下一步的重启会加载插件。

**2. 启用通道后重启**

退出 Claude Code，然后使用 `--channels` 重新启动，并传入你安装的 fakechat 插件：

```bash
claude --channels plugin:fakechat@claude-plugins-official
```

fakechat 服务器会自动启动。启动屏幕会显示一条通道通知，说明来自 `plugin:fakechat@claude-plugins-official` 的消息会直接注入此会话。如果插件未安装或不在批准的允许列表中，该通知下方会出现一行警告说明问题所在。

> [!TIP]
>
> 你可以向 `--channels` 传入多个插件，以空格分隔。

**3. 推入一条消息**

在 [http://localhost:8787](http://localhost:8787) 打开 fakechat UI 并输入一条消息：

```text
what's in my working directory?
```

消息会到达你的 Claude Code 会话。终端会将其显示为一行入站通道消息，例如 `← fakechat · web: what's in my working directory?`，而模型会将其作为 `<channel source="plugin:fakechat:fakechat">` 事件接收，使用插件的带作用域服务器名称。Claude 读取它、完成工作，并调用 fakechat 的 `reply` 工具。如果 Claude Code 为第一条回复请求权限，请批准。答案会显示在聊天 UI 中。

如果 Claude 在你离开终端时遇到权限提示，会话会暂停等待你的回答。声明了[权限中继能力](https://code.claude.com/docs/en/channels-reference.md#relay-permission-prompts)的通道服务器可以将这些提示转发给你，以便你远程批准或拒绝。对于无人值守使用，[`--dangerously-skip-permissions`](https://code.claude.com/docs/en/permission-modes#skip-all-checks-with-bypasspermissions-mode) 会绕过大多数提示，但仅在你信任的环境中使用。 [任何模式都不会自动批准的操作](https://code.claude.com/docs/en/permission-modes.md#actions-no-mode-auto-approves)仍然适用。

当你在非交互模式下使用 `-p` 运行通道时，需要终端输入的工具（例如多项选择题和 plan 模式批准）会被禁用，因此会话永远不会因等待输入而卡住。

## 安全

Telegram、Discord 和 iMessage 通道插件会根据发送者允许列表检查直接消息。其他人的直接消息只有在你将那些人加入列表后才会到达你的会话。

Telegram 和 Discord 通过配对来引导该列表：

1. 在 Telegram 或 Discord 中找到你的机器人并向它发送任意消息
2. 机器人回复一个配对码
3. 在你的 Claude Code 会话中，运行 `/telegram:access pair <code>` 或 `/discord:access pair <code>`
4. 你的发送者 ID 会被加入允许列表

iMessage 的工作方式不同：给自己发消息会自动绕过门槛，你通过 `/imessage:access allow` 按 handle 添加其他联系人。

除此之外，你通过 `--channels` 控制每个会话启用哪些服务器，你的组织通过 claude.ai Team 和 Enterprise 计划以及部署管理设置的 Console 组织上的 [`channelsEnabled`](#enterprise-controls) 控制可用性。

仅在 `.mcp.json` 中还不够推送消息：服务器还必须在 `--channels` 中被命名。

如果通道声明了[权限中继](https://code.claude.com/docs/en/channels-reference.md#relay-permission-prompts)，允许列表也会对其设限。任何能通过通道回复的人都可以批准或拒绝你会话中的工具使用，因此只把你信任拥有该权限的发送者加入允许列表。

## 企业控制

管理员通过两个用户无法覆盖的[管理设置](https://code.claude.com/docs/en/settings.md)控制可用性。默认值取决于你的认证方式：

* **claude.ai Team 和 Enterprise**：在所有者[启用通道](#enable-channels-for-your-organization)之前，通道被阻止。
* **使用 API 密钥认证的 Anthropic Console**：默认允许通道。只有当你的组织部署管理设置时才需要此设置。

在所有情况下，在用户通过 `--channels` 为会话选择启用之前，不会有任何通道运行。

| 设置 | 用途 | 未配置时 |
| :- | :- | :- |
| `channelsEnabled` | 总开关。必须为 `true`，任何通道才能传递消息。关闭时会阻止所有通道，包括开发标志。见[为你的组织启用通道](#enable-channels-for-your-organization)。 | claude.ai Team 和 Enterprise：通道被阻止。Console：除非你的组织部署管理设置，否则允许通道；部署了则在该键设置前通道被阻止 |
| `allowedChannelPlugins` | 通道启用后哪些插件可以注册。设置后取代 Anthropic 维护的列表。 | 应用 Anthropic 默认列表 |

在 Pro、Max 和 Ultra 计划上，通道无需 `channelsEnabled` 即可使用，用户逐会话通过 `--channels` 选择启用。

### 为你的组织启用通道

从 [**Organization settings > Claude Code > Channels**](https://claude.ai/admin-settings/claude-code) 为你的组织启用通道，这需要 Owner 角色，或者在管理设置中将 `channelsEnabled` 设置为 `true`。

启用后，组织中的用户可以使用 `--channels` 将通道服务器选择启用至单个会话。如果该设置被禁用或未设置，MCP 服务器仍会连接且其工具可用，但通道消息不会到达。启动警告会提示用户请管理员启用该设置。

### 限制可运行的通道插件

默认情况下，Anthropic 维护的允许列表上的任何插件都可以注册为通道。Team、Enterprise 和 Console 管理员可以通过在管理设置中设置 `allowedChannelPlugins`，用自己的允许列表替换该列表。使用它来限制允许哪些官方插件、批准来自你自己内部市场的通道，或两者兼用。

每个条目指定一个插件及其来源市场：

```json
{
  "channelsEnabled": true,
  "allowedChannelPlugins": [
    { "marketplace": "claude-plugins-official", "plugin": "telegram" },
    { "marketplace": "claude-plugins-official", "plugin": "discord" },
    { "marketplace": "acme-corp-plugins", "plugin": "internal-alerts" }
  ]
}
```

如果设置空数组，你会阻止允许列表中的所有通道插件，但 `--dangerously-load-development-channels` 仍可为本地测试绕过该阻止。如果还要为 Team、Enterprise 和 Console 登录阻止开发标志，请改为不设置 `channelsEnabled`。

此设置需要 `channelsEnabled: true`。如果用户向 `--channels` 传入不在你列表上的插件，Claude Code 会正常启动，但通道不会注册，启动通知会解释该插件不在组织批准列表中。在 v2 MCP 客户端运行时上，通道也可能因为 Claude Code [不注册协商协议修订版 2026-07-28 的通道服务器](https://code.claude.com/docs/en/mcp.md#push-messages-with-channels)而注册失败。

## 研究预览

通道是研究预览功能。`--channels` 标志语法和协议约定可能会根据反馈发生变化。

在功能处于预览期间，`--channels` 和 `--dangerously-load-development-channels` 都不会出现在 `claude --help` 中。即使未列出，这些标志仍可使用。

在预览期间，`--channels` 只接受来自 Anthropic 维护的允许列表的插件，或者如果管理员设置了 [`allowedChannelPlugins`](#restrict-which-channel-plugins-can-run)，则接受来自你组织允许列表的插件。[claude-plugins-official](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins) 中的通道插件是默认批准的集合。如果你传入不在生效允许列表上的内容，Claude Code 会正常启动但通道不会注册，启动通知会告诉你原因。

要测试你正在构建的通道，以 `plugin:<name>@<marketplace>` 或 `server:<name>` 形式将其传给 `--dangerously-load-development-channels`。关于测试你构建的自定义通道的信息，请参阅[研究预览期间测试](https://code.claude.com/docs/en/channels-reference.md#test-during-the-research-preview)。

在 [Claude Code GitHub 仓库](https://github.com/anthropics/claude-code/issues)报告问题或反馈。

## 通道如何比较

若干 Claude Code 功能连接到终端之外的系统，各自适合不同类型的工作：

| 功能 | 作用 | 适合 |
| - | - | - |
| [云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md) | 在从 GitHub 克隆的全新云沙箱中运行任务 | 委派自包含的异步工作，稍后查看 |
| [Claude Tag](https://claude.com/docs/claude-tag/overview) | 从通道或主题中的 `@Claude` 提及启动云会话 | 直接从团队对话开始任务 |
| 标准 [MCP 服务器](https://code.claude.com/docs/en/mcp.md) | Claude 在任务期间查询它；没有任何内容被推送到会话 | 让 Claude 按需访问以读取或查询系统 |
| [Remote Control](https://code.claude.com/docs/en/remote-control.md) | 你从 claude.ai 或 Claude 移动应用驱动本地会话 | 离开办公桌时操控进行中的会话 |

通道通过将来自非 Claude 来源的事件推入你已在运行的本地会话，填补了该列表中的空白。

* **聊天桥接**：通过 Telegram、Discord 或 iMessage 从手机向 Claude 提问，答案会回到同一聊天中，而工作在你的机器上针对你的真实文件运行。
* **[Webhook 接收器](https://code.claude.com/docs/en/channels-reference.md#example-build-a-webhook-receiver)**：来自 CI、错误跟踪器、部署流水线或其他外部服务的 webhook 到达时，Claude 已经打开了你的文件并记得你正在调试什么。

## 后续步骤

一旦你已经运行起一个通道，可以探索这些相关功能：

* [构建你自己的通道](https://code.claude.com/docs/en/channels-reference.md)，用于还没有插件的系统
* [Remote Control](https://code.claude.com/docs/en/remote-control.md)，从手机驱动本地会话，而不是将事件转发到其中
* [会话级计划任务](https://code.claude.com/docs/en/scheduled-tasks.md)，按定时器轮询，而不是响应推送的事件
