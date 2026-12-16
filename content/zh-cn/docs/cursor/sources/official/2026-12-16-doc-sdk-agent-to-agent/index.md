---
title: "Peer agents：智能体间委派"
linkTitle: "Peer agents"
date: 2026-12-16
originalTitle: "Peer agents"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/guides/agent-to-agent"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [多智能体, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：对等连接（peer connection）让一个智能体向独立的专家智能体求助，专家保留自己的指令、工具和会话；在 Grok Build 托管主机上，团队拥有的智能体按部署 slug 互相访问，Agent SDK 负责任务路由与认证。用 `defineConnection({ agent: "weather-agent", ... })` 定义连接，文件名会成为 MCP 服务器名，并给调用方一条单向路由规则，然后从已推送的 Git ref 分别部署两个智能体。`ask` 首次返回 `{ status, sessionId, reply }` 并可带 `sessionId` 继续专家之前的会话；若专家仍在运行则返回 `status: "running"`，应调用 `check` 直到 `completed`，否则结束回合会丢失回复。也可用 `call_tool` 直接调用对等方工具而不启动模型回合；文档还比较了 subagent 与 peer 的区别，并说明本地可用 `agent-sdk dev ./agents` 在同一进程中运行多个项目。

**保留理由**：记录了智能体间对等连接的配置、路由与认证假设、异步 ask/check 会话机制，以及子智能体与对等智能体的边界差异。

---

Peer agents

对等连接（peer connection）让一个智能体可以向独立的专家智能体求助。专家保留自己的指令、工具和会话。在 Grok Build 托管环境中，团队拥有的智能体按部署 slug 互相访问，Agent SDK 会为你处理路由和认证。

## 将问题委派给专家

向 concierge 询问天气，它会把问题交给 weather 智能体并返回答案。

```typescript
// bot/mcp-connections/weather.ts
import { defineConnection } from "@grok/agent-sdk/connections";

export default defineConnection({
  agent: "weather-agent",
  description: "Delegate weather questions to the weather specialist.",
});
```

文件名 `weather.ts` 会成为 [MCP 服务器名称](https://docs.grok.com/build/agents-window/agent-sdk/reference/connections#peer-mcp-connection)，而 `agent` 是专家的小写部署 slug。给 concierge 一条单向路由规则，这样智能体之间就不会来回传递请求：

```text
When a request needs current weather, ask the `weather` peer. Return its
answer.
```

从已推送的 Git ref 部署两个智能体：

```bash
agent-sdk deploy --dir ./agents/weather-agent --slug weather-agent
agent-sdk deploy --dir ./agents/concierge --slug concierge
```

## 继续专家的会话

第一次 `ask` 以文本形式返回 `{ status, sessionId, reply }`。将 `sessionId` 传给下一次 `ask`，即可继续专家之前的工作。

```typescript
const first = await ctx.host.mcp.callTool("weather", "ask", {
  message: "What's the weather in Paris right now?",
});
const firstText = first.content.find((part) => part.type === "text");
if (firstText?.text === undefined) {
  throw new Error("weather ask returned no text payload");
}
const { sessionId } = JSON.parse(firstText.text) as { sessionId: string };

await ctx.host.mcp.callTool("weather", "ask", {
  message: "How does that compare with tomorrow?",
  sessionId,
});
```

如果专家仍在工作，`ask` 会返回 `status: "running"` 和一个 `sessionId`。不要结束你的回合。用该 `sessionId` 调用 `check`，直到状态为 `completed`。结束回合会丢失回复，因为专家完成时没有其他东西会送达它。

```typescript
await ctx.host.mcp.callTool("weather", "check", {
  sessionId,
  waitSeconds: 20,
});
```

## 直接调用对等方工具

当你想要直接在对等智能体上运行工具、而不在该智能体上启动模型回合时，使用 `call_tool`。对等方需要至少一个服务器工具，并且该调用遵循[直接调用规则](https://docs.grok.com/build/agents-window/agent-sdk/reference/tools#call-a-tool-without-a-model-turn)。

```typescript
const result = await ctx.host.mcp.callTool("weather", "call_tool", {
  toolName: "get_forecast",
  input: { city: "Paris" },
});
const part = result.content.find((item) => item.type === "text");
if (part?.text === undefined) {
  return { ok: false, forecast: null };
}
const payload = JSON.parse(part.text) as {
  isError?: boolean;
  result?: unknown;
};

return {
  ok: result.isError !== true && payload.isError !== true,
  forecast: payload.result ?? null,
};
```

## 本地试用

要在本地试用，请在一个进程中运行两个项目：

```bash
agent-sdk dev ./agents
agent-sdk chat --url http://127.0.0.1:3000/concierge \
  --message "What's the weather in Paris right now?"
```

在本地，`agent` 是专家的挂载 slug，通常是其目录名。

## Peer 还是 subagent？

当你需要把一个智能体的工作拆分为多个角色时，使用[子智能体（subagent）](https://docs.grok.com/build/agents-window/agent-sdk/reference/subagents)。当专家是一个你也会单独运行的完整智能体时，使用 peer。

| | Subagent | Peer |
| - | - | - |
| 上下文 | 单个智能体内部的子角色 | 独立的智能体和会话 |
| 工具与连接 | 继承父项目 | 拥有自己的项目面 |
| 可达范围 | 仅父智能体 | 本地共同托管的智能体，或同一团队中已声明的部署 |

## 其他主机

要自托管，请在一个 `agent-sdk` 进程下运行各个 peer；如果回合在远程 worker 上运行，请用 `--bearer-token` 保护它，并按 [Deployment](https://docs.grok.com/build/agents-window/agent-sdk/deployment) 所述设置 `--public-url`。
