---
title: "Harnesses（其他 harness 接入控制台）"
linkTitle: "其他 harness"
date: 2026-11-28
sourceUrl: "https://opencode.ai/zh/docs/console/harnesses/"
altUrls: ["https://opencode.ai/zh/docs/console/harnesses.md", "https://opencode.ai/docs/console/harnesses/"]
publisher: "OpenCode（Anomaly）"
language: zh
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-14
tags: [商业与规模, 扩展机制]
products: [opencode]
updatedAt: "1a7af0f7ab"
dateNote: "文档页不标发布日期，date 取仓库 services/site/src/docs/content/zh/ 下该文件最后提交的日期（UTC），updatedAt 记提交号。"
---

{{< source-info >}}

**收录说明**：取自 opencode.ai 官方文档的中文版（`/zh/docs/console/harnesses.md`，与站内渲染同源），正文为官方中文原文，未翻译；标题取自页面原标题，个别英文标题加了中文括注。为本站渲染，代码块的路径标题写成 `{title=…}` 属性，`jsonc` 代码块标为 `json`（本机高亮器没有 jsonc），除此之外未改动正文。

**内容摘要**：控制台可配合 OpenCode 以外的编程 agent 使用：用 API 密钥把 harness 指向控制台网关即可调用任意付费或 Go 模型，用量计入所在工作区。免费层级对话模型只在 OpenCode 内可用，其他 harness 即便持有控制台密钥也会收到 HTTP `403`。控制台 CLI 需 Node.js 22 或更高版本，一条命令完成接入（如 `npx @opencode/console setup codex`）；接入后 harness 获得工作区模型、每次工具调用前检查的工作区策略，以及工作区的 MCP 服务器、技能和指令，CLI 保持同步并自动更新；加 `--keep-provider` 可保留 harness 自己的登录和模型。手动接入时按量付费用 `https://opencode.ai/inference`、Go 用 `https://opencode.ai/inference/go`，再追加 `/openai/v1/responses`、`/openai/v1/chat/completions`、`/anthropic/v1/messages` 或 `/google/v1beta/models/<model>:generateContent`；每个请求携带稳定的 `x-opencode-session` 头以便一致路由并复用提示词缓存，Go 强制要求。控制台 MCP 位于 `https://opencode.ai/console/mcp`，使用 OAuth 和动态客户端注册。

**保留理由**：揭示跨 harness 兼容层的做法：把模型、策略、MCP、技能和指令从网关统一下发，用会话 ID 维持路由与缓存复用，并把策略检查放在每次工具调用之前，对理解「同一套 harness 基础设施服务不同 agent 前端」很有参考价值。

---

控制台可以配合 OpenCode 以外的编程 agent 使用。用 API 密钥让 harness 指向控制台网关，即可使用任何付费或 Go 模型，用量会像其他请求一样计入你的工作区。

| Harness                                       | 按量付费 | Go        | MCP |
| --------------------------------------------- | ------------- | --------- | --- |
| [Claude Code](https://opencode.ai/zh/docs/console/harnesses/claude-code) | 是           | 是       | 是 |
| [Codex](https://opencode.ai/zh/docs/console/harnesses/codex)             | 是           | 是       | 是 |
| [Hermes](https://opencode.ai/zh/docs/console/harnesses/hermes)           | 内置      | 内置  | 是 |
| [OpenClaw](https://opencode.ai/zh/docs/console/harnesses/openclaw)       | 插件        | 内置  | 是 |
| [Pi](https://opencode.ai/zh/docs/console/harnesses/pi)                   | 内置      | 内置  | 是 |
| [Raycast](https://opencode.ai/zh/docs/console/harnesses/raycast)         | 扩展     | 扩展 | 是 |

免费层级对话模型只能在 OpenCode 内使用。其他 harness 即使带有控制台 API 密钥，对这些模型的请求也会收到 HTTP `403`。请使用付费模型或 Go 订阅。

## 控制台 CLI

[控制台 CLI](https://github.com/anomalyco/opencode-console-cli) 可以用一条命令把 harness 连接到你的工作区。它需要 Node.js 22 或更高版本。

| Harness          | 命令                                        |
| ---------------- | ---------------------------------------------- |
| Claude Code      | `npx @opencode/console setup claude-code`      |
| Codex            | `npx @opencode/console setup codex`            |
| Hermes           | `npx @opencode/console setup hermes`           |
| OpenClaw         | `npx @opencode/console setup openclaw`         |
| Pi               | `npx @opencode/console setup pi`               |
| DeepSeek Harness | `npx @opencode/console setup deepseek-harness` |

浏览器会打开控制台，你可以在其中批准登录并选择工作区。随后 harness 会获得

- 工作区的模型，通过控制台提供
- 工作区的策略，在每次工具调用前检查
- 工作区的 MCP 服务器、技能和指令

CLI 会让 harness 与工作区保持同步，并自动更新自身。

要保留 harness 自己的登录和模型（例如 Claude 或 ChatGPT 订阅），请添加 `--keep-provider`。该 harness 仍会获得工作区的策略、MCP 服务器、技能和指令。它适用于 Claude Code、Codex、Hermes 和 OpenClaw。

```bash
npx @opencode/console setup codex --keep-provider
```

要手动设置 harness，或设置 CLI 未覆盖的 harness，请使用 API 密钥和下面的基础 URL。

## 获取 API 密钥

Harness 使用控制台 API 密钥认证。最快的方式是使用[个人 API 密钥](https://opencode.ai/zh/docs/console/api#personal-api-keys)，它以你的身份调用模型。

1. 在 [控制台](https://opencode.ai/console) 的账号菜单中打开 **Account**。
2. 在 **Personal API keys** 下点击 **Add API key**。
3. 选择工作区，为密钥命名，然后点击 **Create**。
4. 复制密钥。它只显示一次。

```text
oc_sk_1a2b3c4d5e6f_...
```

用量会计入你的[成员预算](https://opencode.ai/zh/docs/console/budgets#member-budgets)。按量付费要用已充值额度的工作区中的密钥，Go 则要用已订阅 [Go](https://opencode.ai/zh/docs/console/go) 的工作区中的密钥。

共享机器或 CI 场景下，所有者和管理员可以改为创建[服务账号](https://opencode.ai/zh/docs/console/api#service-accounts)密钥，这样用量就不会绑定到某个人。

## 基础 URL

按量付费和 Go 使用不同的基础 URL。请使用与你的套餐匹配的那个。

| 套餐          | 基础 URL                           |
| ------------- | ---------------------------------- |
| 按量付费 | `https://opencode.ai/inference`    |
| Go            | `https://opencode.ai/inference/go` |

在后面追加你的 harness 所用 API 的路径。每个 API 都提供所有付费和 Go 文本模型：当模型原生支持该 API 时，控制台会把请求发到模型自己的端点，否则会做转换。

| API                     | 路径                                            |
| ----------------------- | ----------------------------------------------- |
| OpenAI Responses        | `/openai/v1/responses`                          |
| OpenAI Chat Completions | `/openai/v1/chat/completions`                   |
| Anthropic Messages      | `/anthropic/v1/messages`                        |
| Gemini                  | `/google/v1beta/models/<model>:generateContent` |

```text
https://opencode.ai/inference/go/openai/v1/chat/completions
```

## 会话

在每个请求中发送稳定的会话 ID，让控制台能一致地路由对话并复用其提示词缓存。Go [要求这样做](https://opencode.ai/zh/docs/console/go#where-can-i-use-it)。

```text
x-opencode-session: ses_...
```

控制台还能识别 Claude Code、Codex、Hermes 和 Pi 发送的原生会话请求头，OpenClaw 则会自行发送 `x-opencode-session`，因此它们都不需要额外配置。

## 控制台 MCP

支持 MCP 的 harness 可以通过控制台 MCP 服务器管理你的工作区。它使用 OAuth 和动态客户端注册，因此你可以在浏览器中登录，而无需粘贴密钥。

```text
https://opencode.ai/console/mcp
```

每个 harness 页面都会展示如何添加它。当你的工作区启用它时，OpenCode 会自动以 `opencode_console` 添加该服务器，并在首次使用时要求你从浏览器登录。
