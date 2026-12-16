---
title: "部署 Agent SDK 项目"
linkTitle: "Agent SDK 部署"
date: 2026-12-16
originalTitle: "Deploy an Agent SDK project"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/deployment"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [扩展机制, 运行环境, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：可将已推送的 Git ref 部署为 Grok Build 托管主机上的稳定服务，或在需要自有网络或进程控制时自托管。托管部署使用 `agent-sdk deploy`，可用 `--repo`、`--ref`、`--path`、`--slug` 指定来源，且构建的是已推送 ref，未提交改动不会发布；隐私设置为 Privacy Mode 时可用，Privacy Mode (Legacy) 时不可用，`deploy`、托管会话和 eval 运行都会拒绝。文档详述了 `hosting.egressDomains` 与 `hosting.secretNames` 的声明、各通道自带出口域名、团队出口策略、托管会话验证命令、别名令牌只在首次部署时打印一次及 `deployment rotate-token` 轮换。状态方面，会话、`ctx.host.kv` 和 `ctx.host.files` 在重启和重部署后仍保留，其余写入磁盘的内容可能丢失；托管部署启动时会先运行一次快照，此时密钥尚不可用，因此不要在启动阶段调用 Grok Build API、托管存储或提醒。自托管需 Node 22.13 或更新版本、不要使用 Bun，并通过 `--bearer-token`、`--state-root` 等参数及持久卷保护服务。

**保留理由**：记录了 Agent SDK 托管部署与自托管的流程、隐私模式限制、出口与密钥配置、状态持久化和启动阶段密钥边界。

---

部署 Agent SDK 项目

将已推送的 Git ref 部署为 Grok Build 托管主机上的稳定服务；需要自有网络或进程控制时，可以自托管。

## 从 Git 部署

提交并推送你想运行的 ref，然后部署它：

```bash
cd my-agent
agent-sdk login
agent-sdk validate
agent-sdk deploy
```

该命令会等到 agent 运行后打印其 URL。打开[已部署的 Agent（Deployed Agents）](https://grok.com/dashboard/cloud-agents/deployed-agents) 查看该 agent 并进行管理。

`deploy` 构建的是已推送的 ref，因此未提交的改动不会发布。如果当前检出目录不是你想要的那个，就传入来源：

```text
agent-sdk deploy \
  --repo https://github.com/acme/agents \
  --ref main \
  --path agents/weather \
  --slug weather-agent
```

### 连接已部署的对等方（peer）

要调用你团队部署的另一个 agent，在调用方的代码中加上 `defineConnection({ agent: "weather-agent" })`，然后重新部署它。见[对等 agent（Peer agents）](https://docs.grok.com/build/agents-window/agent-sdk/guides/agent-to-agent)。

### 隐私模式（Privacy Mode）

托管会存储你的仓库和 agent 的数据，因此能否使用取决于你的隐私设置：

| 隐私设置 | 托管 |
| - | - |
| 隐私模式（Privacy Mode） | 可用。Grok Build 存储部署数据的方式与未开启 Privacy Mode 时相同，agent 的模型请求也获得与你其他 Grok Build 请求相同的 Privacy Mode 处理。 |
| 旧版隐私模式（Privacy Mode (Legacy)） | 不可用。`deploy`、托管会话和 eval 运行都会拒绝。 |

切换到隐私模式；如果团队强制执行该设置，请联系团队管理员。

## 添加出口与密钥

声明你的代码要调用的主机和密钥名称（secret name）。`agent-sdk info --dir .` 会把它们与已挂载扩展添加的内容合在一起显示。

```typescript
// bot/agent.ts
import { defineAgent } from "@grok/agent-sdk";

export default defineAgent({
  hosting: {
    egressDomains: ["api.weather.example.com"],
    secretNames: ["WEATHER_API_KEY"],
  },
});
```

部署之后，在隐藏提示处设置每个值。下一个任务就会使用新值，无需再次部署。

```bash
agent-sdk secret set weather-agent WEATHER_API_KEY
agent-sdk secret list weather-agent
```

提交密钥名称，绝不提交值。不要向 `secret set` 传入 `NAME=VALUE`，也不要使用以 `CURSOR_` 开头的名称。

托管密钥会在你的模块加载之后才到达，所以请在需要它的处理函数（handler）、工具或回调中读取。改为给 MCP 连接一个 [`${NAME}` 模板](https://docs.grok.com/build/agents-window/agent-sdk/reference/connections#credentials-in-headers-and-env)。

如果要在不使用静态密钥的情况下向云提供商或外部服务认证，声明 `hosting.oidc.audiences`，并用 `getOidcToken` 签发短期 JWT。见[工作负载身份（Workload identity (OIDC)）](https://docs.grok.com/build/agents-window/agent-sdk/guides/workload-identity)。

SCM 通道（SCM channel）把每个凭据作为命名密钥接收，例如 `{ secretName: "GITHUB_WEBHOOK_SECRET" }`。该通道在本地读取同名环境变量，在 Grok Build 托管上读取部署密钥。在 Grok Build 托管上，Grok Build 会在签名错误的投递到达你的 agent 之前将其拒绝。`validate` 遇到字面量或 getter 会失败。

每个出口主机写成小写主机名，不带协议和路径，例如 `api.example.com`；只有原始 TCP（raw TCP）才添加端口，例如 `clickhouse.example.com:9440`。`agent-sdk deploy` 会拒绝其他任何形式，并在错误中引用该主机。

### 出口如何工作

已部署的 agent 只能访问其出口列表上的主机。对任何其他主机的调用都会失败，通常表现为连接重置或代理返回的 403。出口允许列表（egress allowlist）的构建方式如下：

1. **Agent SDK 平台出口（Agent SDK Platform Egress）：** 有些主机是 Agent SDK 工作所必需的，包括 Grok Build API。
2. **你的 Agent 的出口（Your Agent's Egress）：** `hosting.egressDomains` 中定义的主机，加上已挂载扩展添加的任何主机。如果你的 Grok Build 团队启用了团队级出口策略，那么这些主机中的每一个也必须出现在团队的出口允许列表中。如果有主机不在其中，`agent-sdk deploy` 会失败并指出该主机，而已经在运行的 agent 不会改变。
3. **通道出口（Channel Egress）：** 每个通道自行添加它所需的主机，因此你不必把它们列在 `hosting.egressDomains` 中。Slack 应用会添加 `slack.com` 和 `files.slack.com`，自托管实例上的 GitHub 或 GitLab 绑定会添加该实例主机。团队允许列表不适用于这些主机。Microsoft Teams 通道会添加 `login.microsoftonline.com`、`login.botframework.com` 和 `smba.trafficmanager.net`，但团队允许列表仍适用于它们：如果你的团队限制出口，需把这三个都加进去，否则 agent 的回复会失败。见[部署 Teams agent](https://docs.grok.com/build/agents-window/agent-sdk/guides/teams#deploy)。MCP 连接不会添加任何主机，所以务必自己在 `hosting.egressDomains` 中声明它们的主机。

Grok Build 会在你部署时保存 agent 的列表，因此出口变更只有在再次部署后才生效。先用 `agent-sdk info --dir .` 检查你声明的主机和扩展主机。

团队条目 `*.example.com` 允许 `example.com`、每个子域以及 `*.api.example.com` 这类更窄的通配符。agent 条目 `*.example.com` 会跳过根域，因此当 agent 调用 `example.com` 时也要把它列出来。

像 `db.example.com:5432` 这样的原始 TCP 主机需要一条团队 `CIDR:port` 条目，覆盖它解析到的每一个公网 IPv4 地址。如果你的团队限制出口，PlanetScale Postgres 主机（`*.pg.psdb.cloud`）需要为其 5432 和 6432 端口提供团队 `CIDR:port` 条目。

## 使用托管 agent

### 验证一次托管轮次

```bash
agent-sdk session create --slug weather-agent --message "Forecast for Paris" --wait
agent-sdk session get ses_... --prod --slug weather-agent
agent-sdk session get ses_... --prod --slug weather-agent --view events
agent-sdk logs --prod --slug weather-agent
```

不带 `--wait` 时，命令会在会话存在之前返回，因此输出里还没有 `sessionId`。一个较长的轮次可能显示 `running` 且几分钟没有日志。如果事件计数持续上升，说明该轮次仍在工作。

### 向部署发送工作

用别名令牌（alias token）在稳定的别名 URL 上调用自定义路由：

```bash
curl -X POST "$AGENT_ALIAS_URL/v1/channels/tickets/ticket" \
  -H "X-Agent-Alias-Token: $AGENT_ALIAS_TOKEN" \
  -H 'content-type: application/json' \
  -d '{"ticketId":"ENG-142","message":"CSV export returns 500"}'
```

见[路由响应（Route responses）](https://docs.grok.com/build/agents-window/agent-sdk/reference/channels#route-responses) 了解调用方会收到什么。要确认工作已经开始，运行 `agent-sdk session list --prod --slug weather-agent`。

### 保护别名令牌

首次部署会打印别名令牌一次。如果它泄露或你丢失了它，运行 `agent-sdk deployment rotate-token weather-agent`。`deployment --json` 的输出可能包含访问头，因此也要同样妥善保管。

只有对无法发送令牌、且其签名由通道验证的 webhook 提供商，才使用 [`publicEndpoint()`](https://docs.grok.com/build/agents-window/agent-sdk/guides/webhooks)。

## 更新部署

推送新的 ref 并部署相同的 slug。每次重新部署都会替换被监视的仓库，因此要再次传入所有 `--cursor-events-repo` 值，否则部署只会监视其 GitHub 源仓库。运行 `agent-sdk deployment get weather-agent` 检查发布情况。

## 在替换之间保留状态

会话、`ctx.host.kv` 和 `ctx.host.files` 在重启和重新部署后依然存在。agent 写入磁盘的其他任何内容都可能消失。

## 启动在密钥可用之前运行

托管部署会先启动你的 agent 一次以拍摄快照，此时它的密钥（包括 `CURSOR_API_KEY`）尚不可用。密钥在会话启动时才到达。不要在启动时调用 Grok Build API、托管存储或提醒（reminders）。请在处理函数中调用它们。像 `requires CURSOR_API_KEY (deployment pod credential on Cursor hosting)` 这样的启动日志行来自这一步，属于预期现象。

## 安全地自托管

在 Node 22.13 或更新版本上运行 Agent SDK，绝不要用 Bun。一个进程可以为目录下的所有 agent 提供服务：

```bash
export CURSOR_API_KEY="<cursor-api-key>"
export AGENT_SDK_BEARER_TOKEN="$(openssl rand -hex 32)"

agent-sdk serve \
  --dir /srv/agents \
  --host 127.0.0.1 \
  --port 3000 \
  --state-root /var/lib/agent-sdk \
  --bearer-token "$AGENT_SDK_BEARER_TOKEN"
```

在向主机暴露服务之前：

* 在服务器前面放上 TLS 或认证代理。
* 除非代理会对每个调用方进行认证，否则保留 `--bearer-token`。
* 把 `--state-root` 放在仓库之外、有备份的持久卷上。
* 每个项目只在一个进程中开启计划任务（schedules）。

在容器中，在认证网络边界之后使用 `--host 0.0.0.0`。
