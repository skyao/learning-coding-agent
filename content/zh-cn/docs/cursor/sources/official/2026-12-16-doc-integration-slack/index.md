---
title: "Slack 集成"
linkTitle: "Slack 集成"
date: 2026-12-16
originalTitle: "Slack"
sourceUrl: "https://docs.grok.com/build/agents-window/integrations/slack"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, 协作流程, 上下文工程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：在 Slack 中提及 `@Build` 可启动并协作操控 Cloud Agent，应用在 Slack 中显示为 Build (fka Cursor)；支持 `@Build settings`、`@Build agent`、`@Build list my agents`、`@Build pool` 等命令，以及 repo、env、branch、model、autopr、worker、pool、self_hosted、channel 等选项，代码块内的 `key=value` 选项会被忽略。Slack 中启动的智能体默认以团队服务账号运行以便同事共同跟进，但每条消息使用发送者自己的 MCP 连接、审批、PR 与提交归属和计费，能否跟进由 Team Follow-ups 设置控制，`@Build agent` 可在已有智能体的线程中强制新建智能体。默认模型、基础分支、路由规则（关键词映射到仓库或环境）、频道设置和团队/频道默认池均可配置，频道设置仅适用于公开频道，池需要 Enterprise 计划且仅在 Cloud Agents dashboard 开启 Enable self-hosted machines 时生效。Reply mode 默认 Follow threads，团队管理员可改为 Mentions only；隐私方面支持 Privacy Mode，但不支持 Privacy Mode (Legacy)，Slack 链接预览默认开启。

**保留理由**：记录 Slack 中调用 Cloud Agent 的命令与选项优先级、线程协作与服务账号归属规则，以及频道、路由、默认池和隐私配置。

---

Slack

通过 Grok Build 的 Slack 集成，你和队友可以直接在 Slack 中协作处理任务并操控多人协作（multiplayer）的[云智能体（Cloud Agents）](https://docs.grok.com/build/agents-window/cloud-agent)，只需在提示词中提及 `@Build`。该应用在 Slack 中显示为 **Build (fka Cursor)**。无需重新安装或重新授权该应用。

\[图：Slack 频道中的 Grok Build：一位队友提及 @Build 报告一个 bug，应用回复其计划和一个 Open in Grok Build 按钮，线程下方显示简短状态，同时云智能体读取、编辑并测试，随后应用带着 pull request 及其通过的检查返回。\]

## 开始使用

### 安装

1. 前往 [Grok Build 集成](https://grok.com/dashboard/integrations)

2. 点击 Slack 旁边的 *Connect*，或从这里前往[安装页面](https://cursor.com/api/install-slack-app)

3. 系统会提示你在工作区中安装 Build for Slack 应用。

4. 在 Slack 中安装后，你会被重定向回 Grok Build 以完成设置

   1. 连接仓库提供商（如果尚未连接）并选择一个默认仓库
   2. 启用按用量计费
   3. 确认隐私设置

5. 提及 `@Build`，开始在 Slack 中使用云智能体

## 如何使用

提及 `@Build` 并给出提示词。Grok Build 会尝试从你的消息中识别仓库、模型、基础分支或具名[云智能体环境（cloud agent environment）](https://docs.grok.com/build/agents-window/cloud-agent/setup)。它在选择仓库时还会参考你最近的智能体活动。

如需使用具名环境，请在提示词中包含其名称。例如：`@Build use the Platform environment to update the shared API`。

在 Slack 中启动的智能体默认以团队拥有的服务账号运行，以便队友共同操控同一线程，而每条消息仍使用发送者自己的 MCP 连接、审批、PR 与提交归属以及计费。

### 命令

运行 `@Build help` 查看最新的命令列表。

| 命令 | 说明 |
| :--- | :--- |
| `@Build [prompt]` | 启动云智能体。在已有智能体的线程中，添加后续指令。谁可以跟进由 [Team follow-ups](https://docs.grok.com/build/agents-window/cloud-agent/settings#team-follow-ups)控制，而不仅仅是归属关系。 |
| `@Build settings` | 配置默认值和频道的默认仓库。还会显示[团队默认池](#team-default-pool)和[频道默认池](#channel-default-pool) |
| `@Build [options] [prompt]` | 为一次运行设置目标、模型、分支、PR 行为、worker 或输出频道 |
| `@Build agent [prompt]` | 在线程中强制新建一个智能体（例如 `@Build start a new agent to fix billing`） |
| `@Build list my agents` | 显示你正在运行的智能体 |
| `@Build pool` | 显示 [Slack 启动所用的团队默认池](#team-default-pool)以及本频道的[默认池](#channel-default-pool) |
| `@Build pool set <name>` | 设置团队默认池（团队管理员） |
| `@Build pool unset` | 清除团队默认池（团队管理员） |
| `@Build pool set <name> channel` | 设置本频道的默认池（任何团队成员） |
| `@Build pool unset channel` | 清除本频道的默认池（任何团队成员） |

#### 选项

用这些选项自定义云智能体的行为：

| 选项 | 说明 | 自然语言示例 | 内联示例 |
| :--- | :--- | :--- | :--- |
| `repo` | 使用特定仓库 | `in acme/backend` | `repo=acme/backend` |
| `env` / `environment` | 使用具名[云智能体环境](https://docs.grok.com/build/agents-window/cloud-agent/setup) | `use the Platform environment` | `env=Platform` |
| `branch` | 使用特定的基础分支 | `work from the dev branch` | `branch=dev` |
| `model` | 使用特定模型 | `with opus` | `model=opus` |
| `autopr` | 启用或禁用自动创建 PR | 必须使用内联选项 | `autopr=false` |
| `worker` / `machine` | 在具名的 [My Machine](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines) 上运行 | 必须使用内联选项 | `worker=my-devbox` |
| `pool` | 在具名的[池（pool）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#triggering-pool-agents)上运行。当频道有[频道默认池](#channel-default-pool)或你的团队有[团队默认池](#team-default-pool)时可选 | 必须使用内联选项 | `pool=my-pool` |
| `self_hosted` / `sh` | 在你的某个池上运行。已设置时使用[频道默认池](#channel-default-pool)或[团队默认池](#team-default-pool)，而 `self_hosted=false` 会跳过两者。接受 `true`/`t`/`1` 或 `false`/`f`/`0` | 必须使用内联选项 | `self_hosted=true` 或 `sh=1` |
| `channel` | 在另一个你和 Grok Build 都可访问的频道中发布智能体更新 | 必须使用内联选项 | `channel=#eng-bots` |

#### 语法格式

自然语言：

```bash
@Build with opus, fix the login bug in backend-api
```

内联：

```bash
@Build env=Platform branch=dev model=opus autopr=false Fix the login bug
```

环境名包含空格时请使用引号：

```bash
@Build env="Platform Services" Update the shared API
```

#### 选项优先级

组合使用选项时：

* **显式值**会覆盖默认值
* **后面的值**在重复时会覆盖前面的值
* **内联选项**优先于设置弹窗中的默认值
* **`env`** 在同时出现时优先于 **`repo`**
* **`pool`、`worker`、`machine` 和 `self_hosted=false`（或 `sh=0`）** 优先于[频道默认池](#channel-default-pool)和[团队默认池](#team-default-pool)

机器人会从消息中的任意位置解析选项，因此可以用自然的写法下命令。

Grok Build 会忽略三反引号代码块内的 `key=value` 选项（即使是一行代码块），并把代码按原样保留在你的提示词中。在下面这条消息中，`pool=None` 位于代码块内，因此不会选择池：

````bash
@Build why does this crash? ```engine = create_engine(db_url, pool=None)```
````

#### 使用线程上下文

云智能体会理解并利用现有线程讨论中的上下文。当团队讨论一个问题并希望智能体基于该对话实现解决方案时，这很有用。

> [!NOTE]
>
> 云智能体在被调用时会读取整个线程作为上下文，
> 理解并基于团队的讨论实现解决方案。

#### 何时使用强制命令

**什么时候需要 `@Build agent`？**

在已有智能体的线程中，`@Build [prompt]` 会添加后续指令。谁可以跟进由 [Team follow-ups](https://docs.grok.com/build/agents-window/cloud-agent/settings#team-follow-ups)控制。如果 Team follow-ups 设为 Disabled，只有启动该智能体的人可以跟进。要启动一个单独的智能体，请使用 `@Build agent [prompt]`，或用自然语言请求：

```bash
@Build start a new agent to refactor billing
```

像「create a new agent」「launch a fresh agent」或「new agent please」这样的说法效果相同。

**什么时候需要 `Add follow-up`（从上下文菜单中）？**

使用智能体回复上的上下文菜单（⋯）添加后续指令。当线程中存在多个智能体、而你需要指定跟进哪一个时，这很有用。

#### 跟进队友的智能体

跟进（follow-up）是发给已在运行或已完成的智能体的一条新消息，就像在其 Slack 线程中回复一样。

默认情况下，在 Slack 中启动的智能体以团队拥有的服务账号运行，而不是你的个人账号。由于智能体以服务账号运行，没有任何人的个人密钥、个人文件或个人令牌会进入机器。这样，当 [Team Followups](https://docs.grok.com/build/agents-window/cloud-agent/settings#team-follow-ups) 允许服务账号智能体时，队友就可以安全地在同一线程中协作。

线程中的每条消息都算作发送该消息的人的工作，而不是启动该线程的人的工作。对于你的回合：

* 智能体使用你自己的 MCP 连接。
* 智能体打开的 pull request 以你的名义打开。
* 智能体提交的 commit 记在你名下。
* 审批提示会发送给你，用量也计入你的账单。

启动智能体的人始终可以跟进它。如果你团队的 [Team Followups](https://docs.grok.com/build/agents-window/cloud-agent/settings#team-follow-ups) 设置不允许你跟进，请在同一线程中用 `@Build agent [prompt]` 启动你自己的智能体。

当智能体在个人自托管机器上启动、使用个人环境、运行在限制 Cloud Agent 访问的团队中，或目标仓库的 GitHub App 未与团队关联时，它会回退为以启动它的人的身份运行。

#### 私信

你也可以直接给 Grok Build 发消息，而不必在频道中提及 `@Build`。新的顶层私信消息会在其自己的线程中启动一个新智能体。在该线程中回复会跟进其智能体，因此在私信中不需要 `@Build`，而且私信上下文菜单不显示 **Add follow-up**。如果回复提出了新的事项，Grok Build 可以在该线程中启动一个新智能体，并替换掉第一个智能体。

智能体工作期间，Grok Build 会在线程下方显示其状态，例如正在阅读代码，直到智能体结束其回合。要同时运行第二个智能体，可以在私信中用新的顶层消息开始新的对话，或在频道中提及 `@Build`，那里每个顶层提及都会启动自己的智能体。

### 状态更新与交接

在 Grok Build 开始修改代码之前，当你正在修复一个 bug 或实现细节有助于你跟进时，它会在线程中发布一份简短计划。简单直接的请求会跳过这条说明。工作期间，Grok Build 会在线程下方更新简短状态。

云智能体运行时，你会先看到一个 **Open in Grok Build** 的选项。

\[图：云智能体运行期间 Grok Build 在 Slack 中的回复：计划、Open in Grok Build 按钮，以及线程下方的状态 Reading code。\]

云智能体完成时，你会在 Slack 中收到通知，以及一个在 GitHub 中查看所创建 PR 的选项。

\[图：云智能体完成时 Grok Build 在 Slack 中的消息：改动了什么、带有通过检查的 pull request，以及 View PR 和 Open in Grok Build 按钮。\]

### 管理智能体

要查看所有正在运行的智能体，运行 `@Build list my agents`。

点击任意智能体消息上的三个点（⋯），通过上下文菜单管理云智能体。

\[图：从消息的三个点打开的 Grok Build Slack 消息菜单：Add follow-up、Switch repository 和 Delete。\]

可用的选项：

* **Add follow-up**：向现有智能体添加指令。私信中不显示此项，在私信中通过线程回复即可跟进
* **Switch repository**：在另一个仓库或[云智能体环境](https://docs.grok.com/build/agents-window/cloud-agent/setup)上，以相同请求启动一个新智能体，从该目标的默认分支开始。第一个智能体的改动不会带过去；其分支和 pull request 保持不变
* **Delete**：停止并归档该云智能体
* **View request ID**：查看用于排查问题的唯一请求 ID（联系支持时请附上）
* **Give feedback**：提供关于智能体表现的反馈

如果智能体需要当前之外的仓库或环境，Slack 还会在启动消息上显示 **Switch repository**。选择新目标会以相同方式启动一个新智能体。

## 配置

从 [Grok Dashboard → Cloud Agents](https://grok.com/dashboard/cloud-agents) 管理默认设置和隐私选项。

### 设置

#### 默认模型

当你的消息中未指定模型时使用。可用选项见[设置](https://grok.com/dashboard/cloud-agents)。

#### 仓库选择

Grok Build 会根据以下依据自动选择正确的仓库：

1. **你的消息内容**：提示词中的仓库名称或关键词
2. **最近的智能体活动**：你最近使用过的仓库
3. **路由规则**：自定义的关键词到仓库的映射（见下文）
4. **默认仓库**：未找到匹配时的回退项

要使用特定仓库，请在消息中包含其名称。例如：`@Build in mobile-app, fix the login bug`。

#### 基础分支

云智能体的起始分支。留空则使用仓库的默认分支（通常是 `main`）

#### Slack 智能体所属团队

如果你属于多个付费 Grok Build 团队，请选择 Slack 智能体在哪个团队下运行。你从 Slack 启动的智能体会在该团队下运行、计费并使用其设置。可以在关联 Slack 账号时于 **Grok Build Team** 下选择，或之后在 [Grok Dashboard → Cloud Agents](https://grok.com/dashboard/cloud-agents) 的 **Team for Slack Agents** 中更改。如果你的 Slack 工作区被限制为只能属于一个 Grok Build 团队，Slack 智能体将始终在该团队下运行。

#### 回复模式

选择 Grok Build 如何处理其 Slack 线程中的普通回复。团队管理员在[仪表盘中的 Integrations](https://grok.com/dashboard/integrations) 的 Slack 部分的 **Preferences** 下设置 **Reply mode**。成员只能只读查看。

* **Follow threads**（默认）：Grok Build 会跟进其线程中的内容，并在回复对它有用时作出响应。
* **Mentions only**：Grok Build 会忽略智能体线程中的普通回复。这些回复不会成为后续指令，也不会操控正在运行的智能体。对智能体在线程中所提问题的回答、`@Build` 提及和私信仍会送达智能体。

适用拥有该智能体的团队的设置。对于没有所属团队的个人智能体，适用启动它的团队的设置。

### 频道设置

使用 `@Build settings` 在频道级别配置默认设置。这些设置按团队生效，会覆盖你在该频道的个人默认值。

> [!NOTE]
>
> 频道设置仅适用于公开频道。

在以下情况特别有用：

* 不同频道处理不同仓库
* 团队希望所有成员使用一致的设置

配置频道设置：

1. 在目标频道中运行 `@Build settings`
2. 设置该频道的默认仓库
3. 所有在该频道中使用云智能体的团队成员都会使用这些默认值

你 Grok Build 团队中的任何人都可以更改频道的默认仓库或[默认池](#channel-default-pool)。Grok Build 会在 `@Build settings` 消息下方的线程中回复谁做了每项更改以及新的值。当更改替换了现有默认值时，回复会同时列出两者，例如「将此频道的默认 Self-Hosted 池从 `secure` 改为 `gpu`」。如果频道本来就是这个值，你会收到一条私密回复，说明没有任何更改。

> [!NOTE]
>
> 频道设置优先于个人默认值，但可以通过在消息中提及
> 特定仓库来覆盖。

### 路由规则

路由规则让你定义会自动映射到目标的关键词。当你的消息包含某个关键词时，Grok Build 会把智能体路由到关联的仓库或[云智能体环境](https://docs.grok.com/build/agents-window/cloud-agent/setup)。环境可以捆绑多个仓库，因此一个关键词就能启动一个已配置好所需全部仓库的智能体。

#### 设置路由规则

1. 前往 [Grok Dashboard → Cloud Agents](https://grok.com/dashboard/cloud-agents)
2. 找到 **Routing Rules** 部分
3. 添加关键词到目标的映射，将每个关键词指向一个仓库或一个环境

#### 示例规则

| 关键词 | 目标 |
| :--- | :--- |
| `frontend` | `acme/web-app` |
| `mobile` | `acme/mobile-app` |
| `api` | `acme/backend-services` |
| `platform` | `Platform` 环境 |

配置这些规则后：

* `@Build fix the frontend nav bug` → 路由到 `acme/web-app`
* `@Build update the mobile onboarding flow` → 路由到 `acme/mobile-app`
* `@Build add a migration across the platform` → 在 `Platform` 环境中启动，其所有仓库均已就绪

> [!NOTE]
>
> 以环境为目标对多仓库环境很有用。在[云智能体文档](https://docs.grok.com/build/agents-window/cloud-agent/setup)中了解如何配置，
> 包括[多仓库环境](https://docs.grok.com/build/agents-window/cloud-agent/setup#multi-repo-environments)。

#### 路由如何工作

Grok Build 按以下顺序评估你的消息：

1. **你的消息内容**：提示词中的仓库名称或关键词
2. **最近的智能体活动**：你最近使用过的仓库
3. **路由规则**：自定义的关键词到目标的映射（仓库或环境）
4. **频道默认值**：为该频道设置的仓库
5. **默认仓库**：未找到匹配时的回退项

### 团队默认池

团队管理员可以设置一个[池（pool）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool)作为 `@Build` 启动的默认池。之后成员无需在每次提及中添加 `pool=<name>` 或 `self_hosted=true` 即可在该池上运行。该默认值适用于整个团队在所有未设置[频道默认池](#channel-default-pool)的频道。

> [!NOTE]
>
> 池需要 Enterprise 计划。团队和频道默认值仅在 [Cloud Agents
> 仪表盘](https://grok.com/dashboard/cloud-agents/machines)中开启 **Enable self-hosted machines** 时生效。如果
> 管理员将其关闭，Slack 会忽略两个默认值，提及会在
> Grok Build 的托管基础设施上运行。

在 Slack 中管理该默认值。设置或清除它所需的权限与在仪表盘中更改 Self-Hosted 设置相同。任何人都可以查看。

```bash
@Build pool set my-pool
@Build pool
@Build pool unset
```

`@Build settings` 也会列出团队默认池。

#### 频道默认池

你 Grok Build 团队中的任何人都可以给频道设置自己的池，方式与设置频道的[默认仓库](#channel-settings)相同。该频道中的 `@Build` 提及随后会使用频道的池而不是团队默认池，其他频道仍使用团队默认池。团队默认池本身仍仅限管理员设置。

在你想更改的频道中运行这些命令：

```bash
@Build pool set my-pool channel
@Build pool
@Build pool unset channel
```

`@Build pool` 会在团队默认池旁显示频道的池。如果要从列表中选择，请运行 `@Build settings`，点击 **Set Pool for Channel**，然后选择你团队的一个池。列表会显示你可以使用的池。选择 **Use the team default (no channel pool)** 即可清除。清除后，该频道中的提及会恢复使用团队默认池。

Grok Build 宣布池变更的方式与其他[频道设置](#channel-settings)相同。回复会在你的 `@Build pool` 命令下方的线程中，或在你从列表中选择时在 `@Build settings` 消息下方，列出是谁设置、更改或移除了池。

#### Grok Build 如何选择提及的运行位置

你消息中的选项总是优先。Grok Build 按以下顺序解析目标：

1. **你消息中的选项。** `pool=<name>` 指向该池。`worker=` 或 `machine=` 指向你的某个 [My Machines](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/my-machines)。`self_hosted=false`（或 `sh=0`）在 Grok Build 的托管基础设施上运行。这些选项都会跳过两个默认池。单独的 `self_hosted=true`（或 `sh=1`）会填入频道默认池，频道没有时则填入团队默认池。
2. **你的默认 My Machines worker。** 如果你为仓库设置了自己的默认 worker，它的优先级高于两个默认池。
3. **频道默认池。** 当你提及 Grok Build 的频道有自己的池时使用。
4. **团队默认池。** 当你的消息没有任何上述选项且频道没有自己的池时使用。

当提及指向[受限池（restricted pool）](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#pool-access)而你不在其名单中时，Slack 会以一条临时回复（ephemeral reply）拒绝并说明原因。无论池来自你的消息还是默认值，都是如此，并且 Slack 不会回退到其他池。

#### 仓库与默认池

[仓库选择](#how-routing-works)在频道或团队默认池下的工作方式相同：消息内容、最近活动、路由规则、频道默认值，然后是个人默认仓库和团队默认仓库。接下来发生什么取决于池的注册方式：

* **任意仓库池，未解析出仓库。** Slack 在该池上启动智能体而不带仓库。源代码控制由 worker 负责，与任何[任意仓库池](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#any-repo-pools)一样。如果确实解析出了默认仓库，智能体会把它作为上下文，但不限制哪些 worker 可以领取该运行。
* **绑定仓库的池，未解析出仓库。** Slack 会以一条临时回复拒绝该提及，而不是回退到托管基础设施。在提及中添加 `repo=` 或 `pool=`，使用 `self_hosted=false` 在托管基础设施上运行，或用 `@Build pool` 和 `@Build settings` 检查默认值。
* **解析出仓库且池提供该仓库。** Slack 以设置好 `repo=` 和 `pool=` 的方式启动，与显式 `pool=<name>` 提及相同。
* **解析出仓库但池的 worker 只提供其他仓库。** Slack 以一条临时回复拒绝该提及。用 `repo=` 选择一个该池提供的仓库，或用 `pool=` 选择一个提供此仓库的池。
* **池尚无 worker 连接。** `@Build pool set` 接受任意名称，因为[池是持久化的](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted/pool#manage-pools)，其 worker 会来也会走。解析出仓库的提及会在池中等待，直到有 worker 加入。未解析出仓库的提及会以一条临时回复被拒绝。

### 隐私

云智能体支持 Privacy Mode。

详细了解 [Privacy Mode](https://www.cursor.com/privacy-overview) 或管理你的[隐私设置](https://grok.com/dashboard/cloud-agents)。

> [!WARNING]
>
> 不支持 Privacy Mode (Legacy)。云智能体在运行期间需要临时
> 存储代码。

#### 链接预览

你在 Slack 中发布的指向 Grok Build 托管 pull request、代码和云智能体产物的链接会显示预览。要为你的链接关闭预览，请在账号设置的 **Pull requests** 下关闭 **Slack link previews**。该设置默认开启。

#### 显示智能体摘要

显示智能体摘要和 diff 图片。可能包含文件路径或代码片段。可开启/关闭。

#### 在外部频道显示智能体摘要

对于与其他工作区的 Slack Connect 或包含 Guests 等外部成员的频道，选择是否在外部频道中显示智能体摘要。

## 权限

Grok Build 请求以下 Slack 权限，以便云智能体在你的工作区中工作：

| 权限 | 说明 |
| :--- | :--- |
| `app_mentions:read` | 检测 @提及 以启动云智能体并响应请求 |
| `channels:history` | 在添加后续指令时读取线程中的先前消息作为上下文 |
| `channels:join` | 在被邀请或请求时自动加入公开频道 |
| `channels:read` | 访问频道元数据（ID 和名称）以发布回复和更新 |
| `chat:write` | 在智能体完成时发送状态更新、完成通知和 PR 链接 |
| `files:read` | 下载共享文件（日志、截图、代码示例）作为补充上下文 |
| `files:write` | 上传智能体改动的可视化摘要以便快速查看 |
| `groups:history` | 在多轮对话中读取私有频道中的先前消息作为上下文 |
| `groups:read` | 访问私有频道元数据以发布响应并保持对话流畅 |
| `im:history` | 在持续对话中访问私信历史作为上下文 |
| `im:read` | 读取私信元数据以识别参与者并维持正确的线程结构 |
| `im:write` | 发起私信以进行私密通知或单独沟通 |
| `mpim:history` | 访问群组私信历史以用于多人对话 |
| `mpim:read` | 读取群组私信元数据以称呼参与者并确保正确送达 |
| `reactions:read` | 观察表情回应（emoji reaction）以获取用户反馈和状态信号 |
| `reactions:write` | 添加表情回应以标记状态：运行中为沙漏，完成为对勾，失败为叉号 |
| `team:read` | 识别工作区详情以区分安装并应用设置 |
| `users:read` | 将 Slack 用户与 Grok Build 账号匹配以进行权限控制和安全访问 |

## 取消关联 Slack

要取消关联你的 Slack 账号，前往 [Grok Dashboard → Cloud Agents](https://grok.com/dashboard/cloud-agents)，点击 **Slack integration** 旁边的 **Unlink Slack**。你需要重新关联后才能从 Slack 启动云智能体。

你也可以从[仪表盘中的 Integrations](https://grok.com/dashboard/integrations)取消关联：点击 Slack 旁边的 **Manage** 并选择 **Unlink**。这会解除你的 Slack 账号在所有已连接工作区中与 Grok Build 的关联。

## 免责声明

Grok Build 可能会出错。请仔细检查代码和回复。

## 隐私政策

有关 Grok Build 如何收集、使用和保护你的数据的信息，请参阅[隐私政策](https://cursor.com/privacy)。
