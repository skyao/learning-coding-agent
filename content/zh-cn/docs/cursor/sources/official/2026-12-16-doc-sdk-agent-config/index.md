---
title: "Agent 配置（defineAgent）"
linkTitle: "Agent 配置"
date: 2026-12-16
originalTitle: "Agent config"
sourceUrl: "https://docs.grok.com/build/agents-window/agent-sdk/reference/agent-config"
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

**内容摘要**：`bot/agent.ts` 默认导出 `defineAgent(config)`，用于设置运行 agent 的模型和本地运行的默认值，根 agent 的每个字段都是可选的。模型默认 `grok-4.7`，带 `reasoning_effort=high` 和 `fast=true`，子 agent 省略则继承。`tools` 是内置工具白名单，省略时获得完整标准工具集，空列表会关闭所有内置工具；`fs` 可挂载 tempFs、unionFs、readOnlyFs 等自定义文件树，`workspace` 须为 `/tmp` 之外的绝对路径且默认 `/`。`local.sandbox` 默认关闭，开启后 shell 命令没有网络访问，工作区外的写入和删除被拒绝，需要审批的工具调用 fail closed。`concurrency.maxRunningTurns` 取 1 到 200 的正整数，槽位满时新轮次按到达顺序排队并记录 `turn.queued`；`persistent` 字段已移除，发现阶段会拒绝仍设置它的配置。

**保留理由**：记录 agent 级配置字段、模型与工具默认值、沙箱和自定义文件系统的行为边界，以及并发排队和已移除字段的处理方式。

---

Agent 配置（Agent config）

`bot/agent.ts` 默认导出 `defineAgent(config)`，用于设置运行该 agent 的模型以及本地运行的默认值。根 agent 上的每个字段都是可选的。

```typescript
import { defineAgent } from "@grok/agent-sdk";

export default defineAgent({
  model: {
    id: "grok-4.7",
    params: [
      { id: "reasoning_effort", value: "high" },
      { id: "fast", value: "true" },
    ],
  }, // optional; this is the default
});
```

## Agent 字段

| 字段 | 类型 | 含义 |
| - | - | - |
| `model` | string 或 `{ id, params }` | 各轮次使用的模型。默认为 `grok-4.7`，带 `reasoning_effort=high` 和 `fast=true`。子 agent 省略该字段即继承。 |
| `name` | string | 显示名称。默认为包名或目录名。 |
| `description` | string | 该 agent 的用途。在子 agent 上为必填，父模型会读取它来决定何时委派。 |
| `instructions` | string | 用于子 agent 和生成的配置的内联指令。优先使用 `instructions.md`。 |
| `local` | `{ cwd?, workspaceDir?, sandbox? }` | 本地运行的默认值。见[本地选项](#local-options)。 |
| `hosting` | `{ egressDomains?, secretNames?, oidc? }` | `agent-sdk deploy` 读取的出站允许列表（egress allowlist）、预期的密钥名称，以及 [OIDC 令牌受众](https://docs.grok.com/build/agents-window/agent-sdk/guides/workload-identity)（OIDC token audiences）。挂载的[扩展](https://docs.grok.com/build/agents-window/agent-sdk/reference/extensions#build-an-extension)会添加自己的出站主机和密钥。 |
| `concurrency` | `{ maxRunningTurns? }` | 整个 agent 的并发轮次上限。见[并发](#concurrency)。 |
| `builtinTools` | `{ reminders? }` | Agent SDK 提供的需显式启用的工具。见[内置工具](#built-in-tools)。 |
| `tools` | `ToolName[]` | 内置工具的允许列表。省略可获得完整的标准工具集。见[Harness 工具](#harness-tools)。 |
| `fs` | `FileSystem` 或 `(ctx) => FileSystem` | 会话的自定义文件树。`root` 是已弃用的名称。见[自定义文件系统](#custom-filesystem)。 |
| `workspace` | string | 与 `fs` 一起使用时，是 agent 在其中工作的树内文件夹，也是项目规则的加载位置。默认为 `/`。对于没有 shell 的沙箱 agent，是会话工作区的挂载位置，默认为 `/workspace`。 |
| `skills` | `false` 或 `(ctx) => FileSystem` | 替换挂载在 `/agent/skills` 的技能树，或关闭该挂载。 |

`persistent` 字段已移除。发现阶段（discovery）会拒绝仍设置该字段的配置，错误为 `persistent was removed. Delete it from defineAgent.`，因此在删除该字段之前，`validate`、`dev` 和 `deploy` 都会失败。已经在运行的部署会继续提供服务，直到你停止或删除它。

## 模型

用 params 设置工作强度（effort）和速度，而不要写在 id 里。使用上面所示的对象形式设置 params，不需要任何参数时使用纯字符串：

```typescript
model: "composer-2.5",
```

## 本地选项

`local.workspaceDir` 把每个会话指向同一个共享工作目录，适用于在现有检出（checkout）内工作的 agent。它的优先级高于 `cwd`，而每次发送时的 `workspaceDir` 又高于两者。会话共享该树，因此一个轮次写入的文件对下一个轮次可见。

`local.sandbox` 让 agent 在 Grok Build 的本地沙箱（sandbox）中运行。它默认关闭，因此 shell 命令会自动批准，并继承 serve 进程的环境，包括主机上的凭据。当轮次读取不受信任的输入（如 webhook 载荷、PR diff 或入站聊天）时，请开启它。沙箱限制的是工具本身，因此被注入的提示词无法说服模型越过沙箱。

开启 `local.sandbox` 后，shell 命令在没有网络访问的情况下运行，会话工作区之外的写入和删除会被拒绝，需要审批的工具调用（如外部 MCP 调用）会默认拒绝（fail closed）。agent 能读取什么取决于它的 `tools`：

* **有 shell**（或省略 `tools`，此时包含 shell）：agent 在主机磁盘上运行。shell 命令和文件工具（`read`、`grep`、`glob`、`ls`）可以读取 serve 进程能读取的任何文件，包括主机上的凭据。
* **只有文件工具、没有 shell**，例如 `tools: ["read", "grep"]`：agent 在自己的会话工作区这棵树上运行，挂载于 `/workspace`。设置 [`workspace`](#custom-filesystem) 可将其挂载到别处。每个文件工具只能看到工作区，并拒绝工作区之外的路径，包括通过符号链接访问的路径。在树上运行还会关闭只有主机磁盘才能提供的功能：Agents Window 的钩子（hooks）不会运行，因此 Slack 跟进消息会等待轮次结束后再处理，而不是触达正在运行的轮次；工作区或外层检出中的 `.cursor/mcp.json` 不会被加载（`bot/` 中的连接仍会加载）；主机的 git 状态不会传给模型；技能位于 `/agent/skills` 而不是 `.cursor/skills`。工作区中的 `AGENTS.md` 和 `.cursor/rules/` 仍会加载。树无法运行的工具（如 `readLints`）会被略去并给出警告。

如果想让 agent 的读取限制在你选定的树内，请为它提供 [`fs`](#custom-filesystem)。

对主机磁盘 agent 的[直接工具调用](https://docs.grok.com/build/agents-window/agent-sdk/reference/tools#call-a-tool-without-a-model-turn)会拒绝会话工作区之外的路径（在解析符号链接之后），错误为 `Path is outside the workspace`，无论 `local.sandbox` 是否开启。

### 本地 cwd

`local.cwd` 设置本地会话工作区的父目录。除非每次发送时的 `workspaceDir` 覆盖它，否则每个会话使用 `<cwd>/<sessionId>`。

会话工作区是真实的 Grok Build 项目目录，因此本地 agent 会从每个祖先目录读取 `AGENTS.md` 和 `.cursor` 配置。如果省略 `cwd` 且 agent 位于另一个 git 仓库内（例如 monorepo 中的一个包），Agent SDK 会改用 `~/.cache` 下的按项目目录，从而让外层检出的规则、技能和 MCP 服务器不进入轮次。位于自身 git 根目录的 agent 会把工作区保留在项目内。只有当 agent 应当继承该树时，才把 `cwd` 指向某个检出。

## 自定义文件系统

设置 `fs` 后，agent 的文件工具（Read、Write、StrReplace、LS、Grep、Glob、Delete）及其子 agent 会在你的树上而不是主机磁盘上工作。可用 `tempFs`、`unionFs`、`overlayFs`、`readOnlyFs` 或你自己的 `FileSystem` 构建它。

```typescript
import { defineAgent, readOnlyFs, tempFs, unionFs } from "@grok/agent-sdk";

export default defineAgent({
  fs: unionFs({
    "/repo": readOnlyFs(repoFs),
    "/notes": tempFs({ "/todo.md": "- check the rollout" }),
  }),
  workspace: "/repo",
});
```

`fs` 挂载在 `/`，Agent SDK 会在其上覆盖挂载 `/tmp` 和 `/agent/skills`。设置 `fs` 或已弃用的 `root`，不要同时设置两者。如果树中已经存在 `/agent/skills`，会话启动会失败，除非 `skills` 为 `false`。

每个轮次都会得到一个空的 `/tmp`，大型网页结果会落到那里。下一个轮次需要的东西请写到树中的其他位置。子 agent 在同一棵树上工作，因此它们的写入会立即对 agent 可见，正如没有 `fs` 时子 agent 共享主机工作区一样。

`workspace` 是模型工作的文件夹。相对路径基于它解析，当调用未指定路径时，LS、Grep 和 Glob 会在其中搜索。它必须是 `/tmp` 之外的绝对路径，默认为 `/`。

与主机上一样，工作区的 `AGENTS.md` 和 `.cursor/rules/` 会作为项目规则加载。不要把你不信任的检出（例如正在审查的拉取请求）设为工作区。把它挂载到工作区旁边，例如挂载在 `/repo` 而把 `workspace` 保留为 `/`，这样它的规则不会被加载。

`fs` agent 没有 shell，在 `tools` 中列出 `"shell"` 会导致校验失败。树无法运行的工具（如 `readLints` 或 `computerUse`）会被略去：省略的 `tools` 永远不会包含它们，而列出它们的 `tools` 列表会收到警告。`tools` 列表只会得到它列出的文件工具。省略 `tools` 可获得全部文件工具。`fs` 仅对本地轮次有效。

使用 `fs` 时，`local.sandbox` 只影响审批：需要审批的工具调用（如外部 MCP 调用）会默认拒绝，与没有 `fs` 时一样。它不会改变文件访问，因为文件工具本来就只能看到这棵树。

## Harness 工具

使用 `tools` 限制模型可以调用哪些 Grok Build 内置工具。设置后，模型只能获得你列出的工具。空列表会关闭所有内置工具，新的平台工具在你添加之前也保持关闭。

```typescript
export default defineAgent({
  model: "composer-2.5",
  // Read-only triage: no shell, no edits, no subagents.
  tools: ["read", "grep", "glob", "ls"],
});
```

Agent SDK 始终会把 `"mcp"` 添加到已配置的允许列表中，因为 `bot/tools/` 中的服务器工具通过 MCP 到达模型。开启 `local.sandbox` 时，MCP 工具调用会默认拒绝。外层检出也可以添加 MCP 服务器，如[本地 cwd](#local-cwd) 所述。

请使用 Grok Build SDK 的公开工具名称，例如 `"shell"`、`"read"`、`"edit"`、`"grep"`、`"glob"`、`"ls"` 和 `"task"`。未知名称会让轮次以 `ConfigurationError` 失败，而 `"SemanticSearch"` 或 `"semSearch"` 会导致校验失败。

有两个名称有更广泛的影响：

* `"shell"` 还会授予 shell 输入。带有 `execution: "agent"` 的工具需要它来运行脚本，当你的允许列表阻止它们时，发现阶段会给出警告。
* `"task"` 让根 agent 可以启动子 agent。每个子 agent 保留自己的工具集。

允许列表不能隔离 serve 主机，因此处理不受信任的输入时请与 `local.sandbox` 搭配使用。

## 从语义搜索迁移

语义搜索（semantic search）已移除，当项目仍在使用时，`agent-sdk validate` 会报告 `Semantic search has been removed. Use Grep.`。[轮次失败或行为异常](https://docs.grok.com/build/agents-window/agent-sdk/troubleshooting#a-turn-fails-or-misbehaves) 列出了需要删除的内容以及应改用的替代方案。

## 并发

`concurrency.maxRunningTurns` 限制该 agent 各会话同时运行的模型轮次数量。它接受不超过 200 的正整数。省略则不限制。

当所有槽位都忙时，新轮次会按到达顺序排队而不是失败。流中会记录带队列位置的 `turn.queued` 事件，`GET /v1/sessions` 会报告 `queued: true`，轮次会在有槽位空出后立即开始。

排队中的轮次仍算作运行中。跟进消息（follow-up）会抢占它，而直接的写效果工具调用会收到 `409 session_busy`。

```typescript
export default defineAgent({
  concurrency: { maxRunningTurns: 3 },
});
```

## 内置工具

`builtinTools` 用于启用 Agent SDK 提供的工具。它们在轮次、直接调用、`info` 和 playground 中的行为与你自己的服务器工具相同。你编写的同名工具会胜出，并给出警告。

`builtinTools: { reminders: true }` 会添加 `reminders_create`、`reminders_list` 和 `reminders_cancel`，它们绑定到当前对话。没有续接密钥（continuation key）的会话无法设置提醒。见[计划与提醒](https://docs.grok.com/build/agents-window/agent-sdk/reference/schedules#reminders)。

## 以编程方式提供服务

`serve(dirOrProject, options)` 把服务器嵌入到你自己的进程中：

```typescript
import { serve } from "@grok/agent-sdk";

const handle = await serve("./my-agent", {
  port: 3000,
});
console.log(`listening on ${handle.url}`);
// handle.callTool(...), handle.dispatchSchedule("heartbeat"),
// handle.createReminder(...), handle.agents, await handle.close()
```

`handle.agents` 将每个挂载列为 `{ slug, url, info }`。`handle.project` 已弃用。

`serve()` 接受与 [CLI](https://docs.grok.com/build/agents-window/agent-sdk/reference/cli) `serve` 标志相同的主机设置，外加用于项目加载选项的 `discovery` 和 `mode: "single" | "multi"`。传入 `apiKey`，或按[环境变量](https://docs.grok.com/build/agents-window/agent-sdk/reference/cli#environment-variables)所述的方式登录，与 CLI 相同。

## 在测试中检查项目

`loadProject(dir)` 读取一个项目而不为其提供服务。它的 `info` 与 `GET /v1/info` 响应体一致。

```typescript
import { loadProject } from "@grok/agent-sdk";

const { info } = await loadProject("./my-agent", { strict: true });
expect(info.tools.map((t) => t.name)).toContain("inspect_pr");
```

当发现阶段报告错误时，`loadProject` 会抛出 `ProjectLoadError`，而 `{ strict: true }` 会让它在出现警告时也抛出。`error.diagnostics` 列出发现结果，每个 `path` 都相对于项目目录。`serve` 接受已加载的项目或目录路径。

## 相关

* [指令](https://docs.grok.com/build/agents-window/agent-sdk/reference/instructions)
* [会话](https://docs.grok.com/build/agents-window/agent-sdk/reference/sessions)
