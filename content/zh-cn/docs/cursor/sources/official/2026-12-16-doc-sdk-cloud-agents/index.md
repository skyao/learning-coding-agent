---
title: "Cloud Agents 扩展"
linkTitle: "Cloud Agents"
date: 2026-12-16
originalTitle: "Cloud Agents"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/guides/cloud-agents"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, 多智能体, 产品形态]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：`cursor-cloud-agents` 扩展让 Agent SDK 智能体把编程工作交给 Grok Build 云智能体，后者在仓库检出中工作并推送分支和 PR，同时你的智能体继续与用户对话。挂载时配置 `cloud.repos` 和 `autoCreatePR` 等默认项；启动使用挂载的 `apiKey` 或宿主的 Grok Build 客户端，并消耗该账户的云智能体额度。当会话启动的云智能体停止时扩展会唤醒该对话一次，唤醒消息给出 agent id 和状态并提示调用 `cloud__get`；在 Grok Build 托管主机上唤醒重试每分钟一次、最多 10 次，扩展在 24 小时后停止等待唤醒。文档说明不会轮询，非托管环境启动、设置了自有 `apiKey` 或使用 `envVars` 的启动可能没有唤醒（`watching: false`），并列出 `cloud.teamMcpServers`（最多 50 个）等配置项以及 `launchCloudAgent`、`getCloudAgent` 和 `agentId`（`bc-<uuid>`）的代码用法。

**保留理由**：记录了云智能体扩展的挂载与配置项、唤醒/重试/超时边界、无唤醒情形及程序化结果读取接口。

---

云智能体（Cloud Agents）

`cursor-cloud-agents` 扩展让 Agent SDK 智能体可以把编程工作交给 Grok Build 云智能体。云智能体在仓库检出（checkout）中工作并推送分支和 pull request，同时你的智能体继续与用户对话。

## 挂载

```typescript
// bot/extensions/cloud.ts
import cursorCloudAgents from "@grok/agent-sdk/extensions/cursor-cloud-agents";

export default cursorCloudAgents({
  cloud: {
    repos: [{ url: "https://github.com/acme/api", startingRef: "main" }],
    autoCreatePR: true,
  },
});
```

启动时，如果挂载配置了 `apiKey`，就使用它。否则使用宿主的 Grok Build 客户端：已登录的账户（`agent-sdk login`、`CURSOR_API_KEY` 或 `CURSOR_SERVICE_ACCOUNT_KEY`），或是在 Grok Build 托管主机上、未绑定密钥或部署已选择启用 pod 令牌时，使用部署的 pod 身份。启动会消耗该账户的云智能体额度。

## 智能体可以做什么

挂载该扩展后，智能体可以在仓库或 pull request 上启动云智能体、检查其状态、读取其对话和编辑内容、引导或停止它，并列出自己启动的智能体。一个内置技能（skill）会教模型何时委派，以及如何编写一份云智能体能单独据此行动的简报。

每个调用者只能查看和引导自己启动的云智能体。如果所有调用者使用同一个 bearer token，扩展会把它们都当作同一个人。使用[作者认证（authored auth）](https://docs.grok.com/build/agents-window/agent-sdk/reference/channels#auth-policies)来区分调用者。

当会话启动的云智能体停止时，扩展会唤醒该对话一次。唤醒消息给出智能体 id 及其状态，并告诉模型调用 `cloud__get`。该工具返回智能体的 `result`，即其最近一次运行的最终答案。

在 Grok Build 托管主机上，智能体运行停止时就会发出唤醒。这也包括被其他人取消的运行。如果唤醒未能到达对话，扩展会每分钟重试一次，最多 10 次。你无需为此做任何配置。

没有任何东西会轮询该智能体。如果没有收到唤醒，请让机器人用 `cloud__get` 检查该智能体。在回合进行中停止还不会唤醒对话。扩展在 24 小时后停止等待唤醒。

有些启动不会收到唤醒：不在 Grok Build 托管主机上的启动、来自自行设置了 `apiKey` 的挂载的启动，以及使用 `envVars` 的启动。Grok Build 托管主机无法监视的启动也不会收到唤醒。对于这些启动，启动结果会给出 `watching: false`。当你需要结果时，请让机器人检查该智能体。

## 在代码中读取结果

你自己的代码（例如工具或提醒）可以用 `launchCloudAgent` 启动云智能体，并用 `getCloudAgent` 读取结果。当智能体已停止且最近一次运行已结束时，`result` 保存该次运行的最终答案。出错或已过期的运行没有 `result`。请让智能体以报告或 JSON 结尾，然后解析 `result`。

```typescript
import { getCloudAgent } from "@grok/agent-sdk/extensions/cursor-cloud-agents";

const agent = await getCloudAgent(agentId);
if (agent.status === "finished" && agent.result !== undefined) {
  const report = JSON.parse(agent.result);
}
```

`getCloudAgent` 不检查是谁启动了该智能体。只传入你的代码启动的 id，绝不要传入模型选择的 id。

`launchCloudAgent` 接受一个可选的 `agentId`，格式为 `bc-<uuid>`。省略时，扩展会生成一个。要重试超时或失败的启动，再次传入相同的 `agentId`。如果第一次启动已创建了智能体，你会拿回同一个智能体，不会启动第二个。只有当该主体通过扩展启动了某个智能体时，扩展才会返回已有的智能体。带有 `cloud.envVars` 的启动不能使用 `agentId`。

## 配置

| 选项 | 控制内容 |
| --- | --- |
| `cloud` | 仓库、环境和 pull request 行为的启动默认项。 |
| `cloud.repos` | 智能体可以交付工作的仓库，每个都指定默认分支或 pull request。不设置时，启动会在没有仓库的情况下运行，因此 `cloud.envVars` 中的密钥绝不会到达你未列出的仓库。 |
| `cloud.teamMcpServers` | 启动的智能体可以使用的团队 MCP 服务器名称，最多 50 个，匹配时不区分大小写。省略则允许使用该账户可使用的所有团队服务器。个人服务器和 `cloud.mcpServers` 不会被过滤。 |
| `model` | 启动的智能体运行的模型。省略则使用账户默认值。 |
| `apiKey` | 用于启动的 Grok Build API key，用来替代宿主自己的密钥。 |

## 调整

若要移除某项能力（例如发送后续消息），可以把扩展作为目录挂载并禁用该工具。见[调整已挂载的扩展](https://docs.grok.com/build/agents-window/agent-sdk/reference/extensions#adjust-a-mounted-extension)。
