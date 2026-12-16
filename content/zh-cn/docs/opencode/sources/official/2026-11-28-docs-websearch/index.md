---
title: "网页搜索"
linkTitle: "网页搜索"
date: 2026-11-28
sourceUrl: "https://opencode.ai/zh/docs/websearch/"
altUrls: ["https://opencode.ai/zh/docs/websearch.md", "https://opencode.ai/docs/websearch/"]
publisher: "OpenCode（Anomaly）"
language: zh
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-16
tags: [扩展机制, 安全]
products: [opencode]
updatedAt: "1a7af0f7ab"
dateNote: "文档页不标发布日期，date 取仓库 services/site/src/docs/content/zh/ 下该文件最后提交的日期（UTC），updatedAt 记提交号。"
---

{{< source-info >}}

**收录说明**：取自 opencode.ai 官方文档的中文版（`/zh/docs/websearch.md`，与站内渲染同源），正文为官方中文原文，未翻译；标题取自页面原标题。为本站渲染，代码块的路径标题写成 `{title=…}` 属性，`jsonc` 代码块标为 `json`（本机高亮器没有 jsonc），`<Callout>` 转为引用块，除此之外未改动正文。

**内容摘要**：OpenCode 内置五个搜索提供商：Exa、Firecrawl、Parallel、Tavily 和 TinyFish；可通过 `/connect` 或环境变量配置，首次搜索会请求允许并选择提供商。连接 Claude Agent 后会新增 ID 为 `claude-agent` 的搜索提供商，运行 Claude Code 的 WebSearch，搜索计入 Claude 套餐且无需搜索 API 密钥，所有模型均可使用，但不会被自动选中。WebSearch 返回的页面内容会加密，因此必须由 Claude 模型执行，由 Haiku 负责先给出摘要再附链接。提供商可固定配置或设为 `random`；随机模式遇到 HTTP 429 会切换其他可用提供商重试，被限流的提供商会等待 `Retry-After` 指定的时长，如果没有有效时长则等待 60 秒，所有提供商都在冷却时搜索立即失败。搜索使用 `websearch` 权限操作并以查询作为资源，未明确允许会先询问；将 `websearch` 设为 `false` 可从模型请求中移除该工具。

**保留理由**：记录了加密搜索结果必须由 Claude 模型及 Haiku 执行、429 冷却与跨会话共享状态、权限和禁用开关，为分析外部搜索通道及故障降级机制提供具体依据。

---

向 OpenCode 询问最新信息时，它可以搜索网页、阅读搜索结果，并在回答中附上来源链接。

```text
Find the latest Bun release and summarize the changes.
```

首次搜索时，OpenCode 会请你允许网页搜索并选择一个提供商，并记住你的选择供之后的会话使用。

## 提供商

OpenCode 内置五个搜索提供商：

| 提供商 | ID | 环境变量 |
| --- | --- | --- |
| Exa | `exa` | `EXA_API_KEY` |
| Firecrawl | `firecrawl` | `FIRECRAWL_API_KEY` |
| Parallel | `parallel` | `PARALLEL_API_KEY` |
| Tavily | `tavily` | `TAVILY_API_KEY` |
| TinyFish | `tinyfish` | `TINYFISH_API_KEY`（可选） |

在 TUI 中使用 `/connect` 连接账号，或者在启动 OpenCode 之前设置该提供商的环境变量。

```bash
$ TAVILY_API_KEY=your-key opencode
```

### Claude Agent {#claude-agent}

连接 [Claude Agent](https://opencode.ai/zh/docs/claude-agent) 后，它也会提供一个 ID 为 `claude-agent` 的搜索提供商。它运行 Claude Code 的 WebSearch，因此搜索会计入你的 Claude 套餐，无需搜索 API 密钥。所有模型都可以使用它，而不只是 Claude。

OpenCode 不会自动选中 Claude Agent。请在 `opencode.jsonc` 中选择它：

```json {title="opencode.jsonc"}
{
  "$schema": "https://opencode.ai/config.json",
  "websearch": {
    "provider": "claude-agent",
  },
}
```

WebSearch 返回的页面内容是加密的，因此每次搜索都必须由 Claude 模型执行。Haiku 负责执行，先给出结果的简短摘要，然后是链接。搜索使用 Claude Agent 提供商的连接设置，以及你的对话最近使用的账号。

## 选择提供商

在 `opencode.jsonc` 中设置提供商，即可跳过选择提示。

```json {title="opencode.jsonc"}
{
  "$schema": "https://opencode.ai/config.json",
  "websearch": {
    "provider": "tavily",
  },
}
```

使用 `"random"` 可自动选择一个可用的提供商。每个会话会一直使用选中的提供商，直到它触发速率限制。

```json {title="opencode.jsonc"}
{
  "$schema": "https://opencode.ai/config.json",
  "websearch": {
    "provider": "random",
  },
}
```

## 速率限制

当提供商返回 HTTP 429 时，随机选择模式会换用另一个可用的提供商重试搜索。被限流的提供商会等待其 `Retry-After` 指定的时长；如果响应中没有有效的时长，则等待 60 秒。

```text
Exa returns HTTP 429
→ Exa enters cooldown
→ OpenCode retries with another provider
```

如果所有提供商都处于冷却中，搜索会立即失败。移动会话或重启其服务器会清除该会话记住的提供商；冷却状态由同一工作区中的所有会话共享。

## 权限

网页搜索使用 `websearch` 权限操作，并以搜索查询作为资源。未被明确允许的搜索会先询问你。

```json {title="opencode.jsonc"}
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    {
      "action": "websearch",
      "resource": "*",
      "effect": "ask",
    },
  ],
}
```

规则顺序和匹配方式请参阅[权限](https://opencode.ai/zh/docs/permissions)。

## 禁用

将 `websearch` 设为 `false`，即可从模型请求中移除网页搜索工具。

```json {title="opencode.jsonc"}
{
  "$schema": "https://opencode.ai/config.json",
  "websearch": false,
}
```
