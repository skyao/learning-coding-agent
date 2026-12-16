---
title: "Slack Agents"
linkTitle: "Slack Agents"
date: 2026-12-16
originalTitle: "Slack agents"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/guides/slack"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Slack agent 在有人提及、发送 DM 或在监听的频道发帖时被唤醒，并可在同一线程内回复；同一线程的后续消息延续同一会话，默认所有 DM 共享一个会话，设置 `continuation: "slack.dmthread/v2"` 可让每个顶级 DM 拥有独立会话和线程。回复支持 `post`（默认，带状态芯片的一条完整回复）、`stream`（实时流式回复）和 `agentic`（由智能体决定何时发布进展）模式，卡片可用 `timeline`（默认）或 `plan` 展示。可通过 `engagement.channelPosts` 监听频道帖子，允许列表为 1 到 10 个以 `C` 或 `G` 开头的频道 ID，示例防抖为 `15_000` 毫秒，托管主机上 `debounceMs` 无效；默认不回复工作区外的人，可用 `respondTo: "author"` 将对话限制在发起者之间。文档还说明了连接 Slack 的 CLI 命令、托管应用的默认 bot scopes（可通过 `slack-manifest.json` 的 `botScopes` 覆盖并须包含必需项）以及禁止的 scope 家族。

**保留理由**：记录了 Slack 的唤醒与线程/DM 会话规则、三种回复模式、频道帖子监听与访问控制，以及应用连接和 scope 配置边界。

---

Slack 智能体（Slack agents）

Agent SDK 让构建在 Slack 中工作的智能体变得简单。

当有人在 Slack 中提到智能体、给它发送 DM（私信）或在它监听的频道发帖时，Slack 智能体就会被唤醒。此后，它会把对话保持在一个线程中，可以一次性给出完整回复、实时流式输出答案，或自行决定何时发布更新。[连接](#connect) 会设置好 Slack 应用。

## 回应提及或 DM

在频道中提及机器人或给它发送 DM，它就会在该消息的线程中回答。同一线程中的任何后续消息都会从中断处继续对话。默认情况下，一个 DM 中的所有消息共享同一个会话。设置 `continuation: "slack.dmthread/v2"` 可为每个顶级（top-level）DM 分配独立的会话和线程。

```typescript
// bot/channels/slack.ts
import { slackChannel } from "@grok/agent-sdk/channels/slack";

export default slackChannel({
  // Reads TRIAGE_SLACK_BOT_TOKEN and TRIAGE_SLACK_APP_TOKEN, so two bots
  // on one host don't collide.
  envPrefix: "TRIAGE",
});
```

## 发布一条带状态芯片的回复

默认情况下，Slack 会在回合运行期间在线程下方显示一个状态芯片（status chip），并显示空闲消息，直到推理或工具活动提供了更多可展示的内容。回合结束时，状态芯片消失，一条完整的回复落入线程中。

```typescript
export default slackChannel({
  reply: {
    mode: "post",
    status: {
      // First line of each reasoning block on the chip.
      reasoning: true,
      // Tool names as they start ("Running grep, glob...").
      tools: true,
      idle: ["Checking the request...", "Reviewing recent activity..."],
    },
  },
});
```

## 实时流式回复

在流式（stream）模式下，回复会立即出现，并随模型书写而增长。Slack 会显示其通用的「is working...」状态，直到流结束，而可选的推理卡片和工具卡片会在同一条消息内保持进度展示。

```typescript
export default slackChannel({
  reply: {
    mode: "stream",
    // Thinking card inside the streamed message.
    reasoningCard: true,
    // One card per tool in that same message.
    toolCards: true,
  },
});
```

## 让智能体掌控每一条消息

当智能体应当自行决定如何沟通以及说什么时，使用智能体模式（agentic mode）。机器人会用眼睛表情回应父消息并显示一个思考芯片，随后由智能体选择何时发布进展以及如何交付最终回复。

默认情况下，`slack-communication` 会为这些帖子赋予具备 Slack 意识的表达风格（voice）。使用 `tone` 可设置表达风格、细节程度、格式和更新内容的结构。

```typescript
// bot/extensions/slack.ts
import slackCommunication from "@grok/agent-sdk/extensions/slack-communication";

export default slackCommunication({
  tone: "Be concise but warm. Use bullets for evidence and end with the next action.",
});
```

```typescript
export default slackChannel({
  // `post-update` writes mid-turn progress and the final reply.
  reply: { mode: "agentic" },
});
```

### 以卡片或清单展示步骤

智能体调用 `post-card` 来展示其工作的一个步骤，例如「扫描仓库」，包含一个 `id`、一个 `title`、一个 `status` 和可选的 `details`。使用相同的 `id` 再次调用会更新该卡片，例如从 `in_progress` 更新为 `complete`。

`cards` 设置 Slack 如何绘制这些步骤：

| `cards` | Slack 显示的内容 | 适用场景 |
| - | - | - |
| `{ display: "timeline" }`（默认） | 线程中每个步骤一张独立的卡片 | 一到两个简短步骤 |
| `{ display: "plan" }` | 回合中所有步骤合成的一份清单 | 读者需要在一处跟踪的多个步骤 |

```typescript
export default slackChannel({
  reply: {
    mode: "agentic",
    cards: { display: "plan", title: "Release check" },
  },
});
```

* `title` 是可选的，最长可达 256 个字符。
* `pending` 仅在 `display` 为 `"plan"` 时有效。

## 在频道帖子触发时唤醒

此示例监听 `#triage-alerts`，因此任何有实质内容的顶级（top-level）消息都会开启一个线程，即使没有人提及机器人。

在机器人已加入的任何频道中，提及都能生效。若要在没有提及时监听，请列出 1 到 10 个以 `C` 或 `G` 开头的频道 ID，并可为可读性附加可选的 `#name` 项。单独使用时，`"*"` 会监听所有已加入频道中的线程回复，但绝不会在顶级帖子触发唤醒。

```typescript
export default slackChannel({
  engagement: {
    channelPosts: {
      allow: ["C0123ABCDEF", "#triage-alerts"],
      posts: "top-level",
      debounceMs: 15_000,
    },
  },
  onChannelPost: async (_ctx, message) => {
    if (message.markdown.length <= 20) {
      return null;
    }
    // `{}` starts a model turn as the sender.
    return {};
  },
});
```

创建应用时，传入 `--channel-posts` 并将机器人邀请到允许列表中的每个频道。使用 `#name` 项时，添加 `channels:read` 权限范围（scope）。在 Grok Build 托管环境中，`debounceMs` 不起作用。

## 控制谁可以发消息

默认情况下，智能体不会回复工作区之外的人，例如 Slack Connect 访客。仅当这些人应当能够使用该智能体时，才设置 `blockExternals: false`。

默认情况下，线程中的任何人都可以继续其会话。若要将对话限制在智能体与发起者之间，请设置 `respondTo: "author"`。

```typescript
export default slackChannel({
  policy: { blockExternals: false, respondTo: "author" },
});
```

## 事件

提及和 DM 会自动唤醒智能体。声明 `onAppMention` 或 `onDirectMessage` 可对其进行过滤。与 `onChannelPost` 一样，每个处理函数返回 `{}` 以开始一个回合，或返回 `null` 以跳过该消息。此处理函数仅对以 `triage:` 开头的 DM 开始回合：

```typescript
onDirectMessage: async (_ctx, message) => {
  if (!message.markdown.startsWith("triage:")) {
    return null;
  }
  return {};
},
```

## 通过 `ctx` 从确定性代码调用 Slack

钩子（hook）可以在模型回合开始前发布一条固定的确认消息，使用 `ctx.thread.post()`、`ctx.slack.channelId` 和 `ctx.slack.threadTs`；工具则使用 `ctx.host.slack.getClient()` 调用 Slack Web API。

```typescript
onAppMention: async (ctx, message) => {
  if (message.markdown.trim() === "") {
    return null;
  }
  await ctx.thread.post("Looking at this now.");
  return {};
},
```

## 连接

```bash
agent-sdk login
agent-sdk slack create --dir .
agent-sdk slack doctor --prefix TRIAGE
agent-sdk serve --dir . --dev
```

登录后，`slack create` 会在浏览器中打开 **Add Slack to this agent** 并生成令牌（token）写入 `.env.local`，且不会打印它们。你也可以从[已部署智能体（Deployed Agents）](https://grok.com/dashboard/cloud-agents/deployed-agents) 上的 **Integrations** 打开同一向导。`doctor` 会在你启动智能体之前捕获缺失的凭据。[CLI 参考](https://docs.grok.com/build/agents-window/agent-sdk/reference/cli#configure-slack) 涵盖每条 `slack` 命令。

如果你的工作区需要管理员审批，请让 `slack create` 保持运行，并打开它打印的 **Request approval** 链接。从 Deployed Agents 安装不会发送该请求。管理员批准后，请在该处的 **Add Slack** 向导中选择 **Retry**。

### 选择机器人权限范围

Grok Build 托管的（Grok Build-managed）应用默认请求以下机器人权限范围（bot scopes）：

`app_mentions:read`, `assistant:write`, `channels:history`, `channels:read`, `chat:write`,
`files:read`, `files:write`, `groups:history`, `groups:read`, `im:history`, `im:read`, `im:write`,
`mpim:history`, `reactions:read`, `reactions:write`, `usergroups:read`, `users:read`,
`users:read.email`

要请求不同的列表，请在智能体项目根目录的 `slack-manifest.json` 中设置 `botScopes`。应用随后会按该列表精确请求：

```json
{
  "botScopes": [
    "app_mentions:read",
    "assistant:write",
    "channels:history",
    "chat:write",
    "groups:history",
    "im:history",
    "reactions:read",
    "pins:read"
  ]
}
```

然后再次运行 `agent-sdk slack create`（生产应用加上 `--env prod`），Slack 会更新并重新安装应用。

* 列表必须包含 `app_mentions:read`、`assistant:write`、`channels:history`、`chat:write`、
  `groups:history`、`im:history` 和 `reactions:read`。
* Grok Build 会拒绝 Slack Marketplace 禁用家族（forbidden families）中的权限范围：`admin.*`、`identity.*`、
  `search:read*`、`triggers:*`、`apps_configuration:*` 和 `workflow.steps:execute`。

运行 `slack create` 的人会在自己的账户上授予 Grok Build 三个用户权限范围（user scopes），以便它创建并安装应用，而 `botScopes` 不会改变这些权限。

如果你已经拥有该 Slack 应用，请运行 `agent-sdk slack init --manual --dir . --name "Triage"`，并按照 `agent-sdk-setup-slack` skill 进行安装和获取令牌。
