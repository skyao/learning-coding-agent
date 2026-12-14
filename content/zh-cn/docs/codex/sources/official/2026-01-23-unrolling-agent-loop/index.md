---
title: "拆解 Codex agent loop"
linkTitle: "拆解 agent loop"
date: 2026-01-23
originalTitle: "Unrolling the Codex agent loop"
sourceUrl: "https://openai.com/index/unrolling-the-codex-agent-loop/"
author: "Michael Bolin"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 上下文工程, 运行环境]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面中带行号的代码查看器先还原为普通代码块再抽取。已翻译。

**内容摘要**：作者 Michael Bolin 解释 Codex CLI 的 agent loop：用户输入组成 prompt，模型推理后要么给出最终助手消息，要么请求工具调用，工具输出追加回 prompt 后继续循环。Codex 通过 HTTP 调用 Responses API，初始 prompt 由 instructions、tools 和 input 构成，input 中依次插入沙箱权限说明、developer_instructions、聚合的 AGENTS.md 与 skills 用户指令（默认上限 32 KiB）以及环境上下文。为保持无状态并支持 Zero Data Retention，Codex 不使用 previous_response_id，而依靠精确前缀匹配的 prompt caching；工具、模型、沙箱配置的变化会导致缓存未命中，配置变化通过追加新消息处理。上下文超过阈值时自动压缩，现使用 /responses/compact 端点，返回包含 encrypted_content 的 compaction 项。

**保留理由**：官方对 Codex harness 内部 agent loop、prompt 构造、缓存与 compaction 的一手工程说明，是理解 Codex 上下文管理最直接的来源。

---

拆解 Codex agent loop

作者：Michael Bolin，技术团队成员

[Codex CLI](https://developers.openai.com/codex/cli) 是我们的跨平台本地软件智能体，旨在在你的机器上安全、高效地运行，同时产出高质量、可靠的软件改动。自[我们 4 月首次发布 CLI](https://openai.com/index/introducing-o3-and-o4-mini/)以来，我们在如何构建世界级软件智能体方面学到了非常多。为了展开这些经验，本文是系列文章的第一篇，我们将探讨 Codex 工作方式的各个方面，以及来之不易的教训。（若想更细致地了解 Codex CLI 的构建方式，可查看我们的开源仓库 [https://github.com/openai/codex](https://github.com/openai/codex)。如果你想了解更多，我们设计决策中的许多细节都记录在 GitHub issue 和 pull request 里。）

作为开篇，我们先聚焦*智能体循环（agent loop）*，它是 Codex CLI 的核心逻辑，负责编排用户、模型以及模型为完成有意义的软件工作而调用的工具之间的交互。我们希望本文能让你清楚了解我们的智能体（或「运行框架（harness）」）在利用 LLM 时扮演的角色。

在深入之前，先简单说明术语：在 OpenAI，「Codex」涵盖一系列软件智能体产品，包括 Codex CLI、Codex Cloud 和 Codex VS Code 扩展。本文聚焦 Codex *运行框架*，它提供支撑所有 Codex 体验的核心智能体循环与执行逻辑，并通过 Codex CLI 呈现。为方便起见，下文将「Codex」与「Codex CLI」互换使用。

## 智能体循环

每个 AI 智能体的核心都是一种被称为「智能体循环」的东西。智能体循环的简化示意如下：

![标题为「Agent loop」的示意图，展示 AI 系统如何处理用户请求、调用工具、观察结果、更新计划并返回输出。箭头连接用户输入、模型推理、工具操作和最终响应等步骤。](images/img-01-ecdfad.svg)

首先，智能体接收用户的*输入*，把它纳入自己为模型准备的一组文本指令中，这组指令称为*提示词（prompt）*。

下一步是查询模型：把我们的指令发送给它，要求它生成响应，这个过程称为*推理*。在推理过程中，文本提示词首先被转换成一串输入[词元（token）](https://platform.openai.com/docs/concepts#tokens)——即用于索引模型词表的整数。然后用这些词元对模型进行采样，产生一串新的输出词元。

输出词元再被转换回文本，成为模型的响应。由于词元是逐步产生的，这种转换可以在模型运行过程中进行，这也是许多基于 LLM 的应用会显示流式输出的原因。在实践中，推理通常封装在一个以文本为操作对象的 API 之后，把分词（tokenization）的细节抽象掉。

作为推理步骤的结果，模型要么（1）针对用户的原始输入给出最终响应，要么（2）请求一次*工具调用*，由智能体执行（例如「运行 `ls` 并报告输出」）。在情况（2）下，智能体执行工具调用，并把其输出追加到原始提示词后面。该输出被用来生成新的输入，再用于重新查询模型；智能体随后可以把这些新信息纳入考虑并再试一次。

这个过程会重复，直到模型不再发出工具调用，而是为用户生成一条消息（在 OpenAI 模型中称为*助手消息*）。在许多情况下，这条消息直接回答用户的原始请求，但也可能是向用户提出的后续问题。

由于智能体可以执行修改本地环境的工具调用，它的「输出」并不限于助手消息。在许多情况下，软件智能体的主要输出是它在你的机器上编写或编辑的代码。不过，每一轮总是以一条助手消息结束——例如「我加好了你要的 `architecture.md`」——这标志着智能体循环进入终止状态。从智能体的角度看，工作已经完成，控制权交还给用户。

图中从*用户输入*到*智能体响应*的整个过程称为对话的一个*轮次*（在 Codex 中称为*线程*）。尽管这个*对话轮次*可能包含**模型推理**与**工具调用**之间的多次迭代。每当你向已有对话发送新消息时，对话历史都会作为新一轮提示词的一部分，其中包含前几轮的消息和工具调用：

![标题为「Multi-turn agent loop」的示意图，展示 AI 智能体如何迭代地接收用户输入、生成操作、查询工具、更新状态并返回结果。图中包含标注步骤、箭头和示例工具输出，用以说明智能体的推理循环。](images/img-02-f0d4bb.svg)

这意味着随着对话增长，用于采样模型的提示词长度也会增长。这个长度很重要，因为每个模型都有一个*上下文窗口*，即单次推理调用最多可使用的词元数。注意，这个窗口同时包含输入*和*输出词元。可以想见，智能体可能决定在单轮中发起数百次工具调用，从而可能耗尽上下文窗口。因此，*上下文窗口管理*是智能体的众多职责之一。现在，让我们深入了解 Codex 如何运行智能体循环。

## 模型推理

Codex CLI 向 [Responses API](https://platform.openai.com/docs/api-reference/responses) 发送 HTTP 请求来运行模型推理。我们将考察信息如何在 Codex 中流动，Codex 借助 Responses API 驱动智能体循环。

Codex CLI 使用的 Responses API 端点[可配置](https://developers.openai.com/codex/config-advanced#custom-model-providers)，因此可用于任何[实现了 Responses API](https://www.openresponses.org) 的端点：

- [使用 ChatGPT 登录](https://github.com/openai/codex/blob/d886a8646cb8d3671c3029d08ae8f13fa6536899/codex-rs/core/src/model_provider_info.rs#L141)使用 Codex CLI 时，端点为 `https://chatgpt.com/backend-api/codex/responses`
- [使用 API 密钥认证](https://github.com/openai/codex/blob/d886a8646cb8d3671c3029d08ae8f13fa6536899/codex-rs/core/src/model_provider_info.rs#L143)使用 OpenAI 托管的模型时，端点为 `https://api.openai.com/v1/responses`
- 以 `--oss` 参数运行 Codex CLI，通过 [ollama 0.13.4+](https://github.com/openai/codex/pull/8798) 或 [LM Studio 0.3.39+](https://lmstudio.ai/blog/openresponses) 使用 [gpt-oss](https://openai.com/index/introducing-gpt-oss/) 时，默认使用在你本机运行的 `http://localhost:11434/v1/responses`
- Codex CLI 也可使用由 Azure 等云服务商托管的 Responses API

下面看看 Codex 如何为对话中的第一次推理调用创建提示词。

### 构建初始提示词

作为最终用户，你在查询 Responses API 时并不会逐字指定用于采样模型的提示词。相反，你在查询中指定各种输入类型，由 Responses API 服务器决定如何把这些信息组织成模型被设计来消费的提示词。你可以把提示词看作「一个条目列表」；本节将解释你的查询如何被转换成这个列表。

在初始提示词中，列表里的每个条目都关联一个角色。`role` 表示关联内容应占多大权重，取值为以下之一（按优先级从高到低）：`system`、`developer`、`user`、`assistant`。

[Responses API](https://platform.openai.com/docs/api-reference/responses/create) 接收一个包含许多参数的 JSON 载荷。我们将重点关注以下三个：

- [`instructions`](https://platform.openai.com/docs/api-reference/responses/create#responses_create-instructions)：插入模型上下文的 system（或 developer）消息
- [`tools`](https://platform.openai.com/docs/api-reference/responses/create#responses_create-tools)：模型在生成响应期间可以调用的工具列表
- [`input`](https://platform.openai.com/docs/api-reference/responses/create#responses_create-input)：发给模型的文本、图片或文件输入列表

在 Codex 中，如果指定了 `~/.codex/config.toml` 里的 [`model_instructions_file`](https://github.com/openai/codex/blob/338f2d634b2360ef3c899cac7e61a22c6b49c94f/codex-rs/core/src/config/mod.rs#L1474-L1483)，`instructions` 字段就从该文件读取；否则使用[与模型关联的 `base_instructions`](https://github.com/openai/codex/blob/338f2d634b2360ef3c899cac7e61a22c6b49c94f/codex-rs/core/src/codex.rs#L279-L288)。针对具体模型的指令存放在 Codex 仓库中，并被捆绑进 CLI（例如 [`gpt-5.2-codex_prompt.md`](https://github.com/openai/codex/blob/e958d0337e98f6398771917867d7de689dab3b7a/codex-rs/core/gpt-5.2-codex_prompt.md)）。

`tools` 字段是一组工具定义，遵循 Responses API 定义的 schema。对 Codex 而言，这包括 Codex CLI 提供的工具、Responses API 提供且应开放给 Codex 的工具，以及用户通常通过 MCP 服务器提供的工具：

#### JavaScript

```
[
  // Codex's default shell tool for spawning new processes locally.
  {
    "type": "function",
    "name": "shell",
    "description": "Runs a shell command and returns its output...",
    "strict": false,
    "parameters": {
      "type": "object",
      "properties": {
        "command": {"type": "array", "description": "The command to execute", ...},
        "workdir": {"description": "The working directory...", ...},
        "timeout_ms": {"description": "The timeout for the command...", ...},
        ...
      },
      "required": ["command"],
    }
  }

  // Codex's built-in plan tool.
  {
    "type": "function",
    "name": "update_plan",
    "description": "Updates the task plan...",
    "strict": false,
    "parameters": {
      "type": "object",
      "properties": {"plan":..., "explanation":...},
      "required": ["plan"]
    }
  },

  // Web search tool provided by the Responses API.
  {
    "type": "web_search",
    "external_web_access": false
  },

  // MCP server for getting weather as configured in the
  // user's ~/.codex/config.toml.
  {
    "type": "function",
    "name": "mcp__weather__get-forecast",
    "description": "Get weather alerts for a US state",
    "strict": false,
    "parameters": {
      "type": "object",
      "properties": {"latitude": {...}, "longitude": {...}},
      "required": ["latitude", "longitude"]
    }
  }
]
```

最后，JSON 载荷的 `input` 字段是一个条目列表。在添加用户消息之前，Codex 会[把以下条目插入](https://github.com/openai/codex/blob/99f47d6e9a3546c14c43af99c7a58fa6bd130548/codex-rs/core/src/codex.rs#L1387-L1415) `input`：

1. 一条 `role=developer` 的消息，描述*仅适用于 Codex 提供的* `shell` *工具*（定义在 `tools` 部分）的沙箱。也就是说，其他工具（例如 MCP 服务器提供的工具）不受 Codex 沙箱限制，需自行负责实施各自的防护措施。

该消息由一个模板构建，其中关键内容来自捆绑进 Codex CLI 的 Markdown 片段，例如 [`workspace_write.md`](https://github.com/openai/codex/blob/1fc72c647fd52e3e73d4309c3b568d4d5fe012b5/codex-rs/protocol/src/prompts/permissions/sandbox_mode/workspace_write.md) 和 [`on_request.md`](https://github.com/openai/codex/blob/1fc72c647fd52e3e73d4309c3b568d4d5fe012b5/codex-rs/protocol/src/prompts/permissions/approval_policy/on_request.md)：

#### 纯文本

```
<permissions instructions>
  - description of the sandbox explaining file permissions and network access
  - instructions for when to ask the user for permissions to run a shell command
  - list of folders writable by Codex, if any
</permissions instructions>
```

2. （可选）一条 `role=developer` 的消息，内容是从用户的 `config.toml` 文件读取的 `developer_instructions` 值。

3. （可选）一条 `role=user` 的消息，内容是「用户指令」，它并非来自单个文件，而是[跨多个来源聚合](https://github.com/openai/codex/blob/99f47d6e9a3546c14c43af99c7a58fa6bd130548/codex-rs/core/src/project_doc.rs#L37-L42)而来。一般来说，越具体的指令出现得越晚：

- `$CODEX_HOME` 中 `AGENTS.override.md` 和 `AGENTS.md` 的内容
- 在限制（默认 32 KiB）之内，从 `cwd` 的 Git/项目根目录（如果存在）逐级向下查找到 `cwd` 本身：加入 `AGENTS.override.md`、`AGENTS.md` 或 `config.toml` 中 `project_doc_fallback_filenames` 指定的任意文件的内容
- 如果配置了任何 [skills](https://developers.openai.com/codex/skills/)：

  - 一段关于 skills 的简短前言
  - 每个 skill 的 [skill 元数据](https://github.com/openai/codex/blob/99f47d6e9a3546c14c43af99c7a58fa6bd130548/codex-rs/core/src/skills/model.rs#L6-L13)
  - 一节关于[如何使用 skills](https://github.com/openai/codex/blob/99f47d6e9a3546c14c43af99c7a58fa6bd130548/codex-rs/core/src/skills/render.rs#L20) 的内容

4. 一条 `role=user` 的消息，描述智能体当前运行所处的本地环境。它[指明当前工作目录和用户的 shell](https://github.com/openai/codex/blob/99f47d6e9a3546c14c43af99c7a58fa6bd130548/codex-rs/core/src/environment_context.rs#L51-L71)：

#### 纯文本

```
<environment_context>
  <cwd>/Users/mbolin/code/codex5</cwd>
  <shell>zsh</shell>
</environment_context>
```

Codex 完成上述全部计算以初始化 `input` 之后，会追加用户消息来开始对话。

前面的例子聚焦每条消息的内容，但请注意，`input` 的每个元素都是一个 JSON 对象，包含 `type`、[`role`](https://www.reddit.com/r/OpenAI/comments/1hgxcgi/what_is_the_purpose_of_the_new_developer_role_in/) 和 `content`，如下所示：

#### JSON

```
{
  "type": "message",
  "role": "user",
  "content": [
    {
      "type": "input_text",
      "text": "Add an architecture diagram to the README.md"
    }
  ]
}
```

Codex 构建好要发送给 Responses API 的完整 JSON 载荷后，会根据 `~/.codex/config.toml` 中 Responses API 端点的配置方式，带上 `Authorization` 头发出 HTTP POST 请求（如果指定了额外的 HTTP 头和查询参数，也会一并添加）。

当 OpenAI Responses API 服务器收到请求时，它会按如下方式用该 JSON 推导出模型的提示词（需要说明的是，Responses API 的自定义实现可能做出不同选择）：

![快照示意图，展示 AI 智能体循环中的单个步骤。用户请求进入模型，模型产生一个思考、一个带工具名称的操作以及一个工具输入。该图突出展示了工具被调用之前的这一中间推理步骤。](images/img-03-17c641.svg)

如你所见，提示词中前三个条目的顺序由服务器而非客户端决定。话虽如此，在这三个条目中，只有 *system 消息*的内容也由服务器控制，因为 `tools` 和 `instructions` 由客户端决定。这些条目之后接着 JSON 载荷中的 `input`，共同组成完整提示词。

现在提示词已经就绪，可以采样模型了。

### 第一轮

这次对 Responses API 的 HTTP 请求启动了 Codex 中对话的第一个「轮次」。服务器以 Server-Sent Events（[SSE](https://en.wikipedia.org/wiki/Server-sent_events)）流的形式回复。每个事件的 `data` 都是一个 JSON 载荷，其 `"type"` 以 `"response"` 开头，可能类似如下内容（完整事件列表见我们的 [API 文档](https://platform.openai.com/docs/api-reference/responses-streaming)）：

#### 纯文本

```
data: {"type":"response.reasoning_summary_text.delta","delta":"ah ", ...}
data: {"type":"response.reasoning_summary_text.delta","delta":"ha!", ...}
data: {"type":"response.reasoning_summary_text.done", "item_id":...}
data: {"type":"response.output_item.added", "item":{...}}
data: {"type":"response.output_text.delta", "delta":"forty-", ...}
data: {"type":"response.output_text.delta", "delta":"two!", ...}
data: {"type":"response.completed","response":{...}}
```

Codex [消费这一事件流](https://github.com/openai/codex/blob/2a68b74b9bf16b64e285495c1b149d7d6ac8bdf4/codex-rs/codex-api/src/sse/responses.rs#L334-L342)，并把它们重新发布为客户端可用的内部事件对象。像 `response.output_text.delta` 这样的事件用于支持 UI 中的流式显示，而诸如 `response.output_item.added` 的其他事件则被转换成对象，追加到后续 Responses API 调用的 `input` 中。

假设对 Responses API 的第一次请求包含两个 `response.output_item.done` 事件：一个 `type=reasoning`，一个 `type=function_call`。当我们带着工具调用的响应再次查询模型时，这些事件必须在 JSON 的 `input` 字段中表示出来：

#### JavaScript

```
[
  /* ... original 5 items from the input array ... */
  {
    "type": "reasoning",
    "summary": [
      "type": "summary_text",
      "text": "**Adding an architecture diagram for README.md**\n\nI need to..."
    ],
    "encrypted_content": "gAAAAABpaDWNMxMeLw..."
  },
  {
    "type": "function_call",
    "name": "shell",
    "arguments": "{\"command\":\"cat README.md\",\"workdir\":\"/Users/mbolin/code/codex5\"}",
    "call_id": "call_8675309..."
  },
  {
    "type": "function_call_output",
    "call_id": "call_8675309...",
    "output": "<p align=\"center\"><code>npm i -g @openai/codex</code>..."
  }
]
```

后续查询中用于采样模型的提示词将如下所示：

![标注为「Snapshot 2」的示意图，展示工具调用之后的 AI 智能体。模型接收一次工具观察结果，并产生新的思考和操作。箭头连接输入、观察结果和输出，用以说明智能体如何迭代其推理循环。](images/img-04-e884fb.svg)

尤其要注意，旧提示词*是新提示词的精确前缀*。这是有意为之，因为这样能让后续请求高效得多，使我们得以利用*提示词缓存*（下一节讨论性能时会提到）。

回顾第一张智能体循环图，可以看到推理与工具调用之间可能发生多次迭代。提示词可能持续增长，直到我们最终收到一条助手消息，标志该轮次结束：

#### 纯文本

```
data: {"type":"response.output_text.done","text": "I added a diagram to explain...", ...}
data: {"type":"response.completed","response":{...}}
```

在 Codex CLI 中，我们把助手消息呈现给用户，并将焦点移到输入框，提示用户现在轮到他们继续对话。如果用户回复，上一轮的助手消息以及用户的新消息都必须追加到 Responses API 请求的 `input` 中，以开始新一轮：

#### JavaScript

```
[
  /* ... all items from the last Responses API request ... */
  {
    "type": "message",
    "role": "assistant",
    "content": [
      {
        "type": "output_text",
        "text": "I added a diagram to explain the client/server architecture."
      }
    ]
  },
  {
    "type": "message",
    "role": "user",
    "content": [
      {
        "type": "input_text",
        "text": "That's not bad, but the diagram is missing the bike shed."
      }
    ]
  }
]
```

同样，由于我们在继续一段对话，发送给 Responses API 的 `input` 长度会不断增加：

![标注为「Snapshot 3」的示意图，展示 AI 智能体循环的最后阶段。模型在收到工具结果后，生成一个总结性思考和一个返回给用户的最终答案。箭头说明从工具输出到完成响应的转变。](images/img-05-7a3471.svg)

下面看看这个不断增长的提示词对性能意味着什么。

### 性能考量

你可能会问自己：「等等，随着对话推进，智能体循环在发送给 Responses API 的 JSON 数量上难道不是*二次方*增长吗？」你说得对。虽然 Responses API 确实支持可选的 [`previous_response_id`](https://platform.openai.com/docs/api-reference/responses/create#responses_create-previous_response_id) 参数来缓解这个问题，但 Codex 目前没有使用它，主要是为了保持请求完全无状态，并支持零数据保留（Zero Data Retention，ZDR）配置。

避免使用 `previous_response_id` 简化了 Responses API 提供方的工作，因为它确保每个请求都是*无状态*的。这也让支持选择加入[零数据保留（ZDR）](https://platform.openai.com/docs/guides/migrate-to-responses#4-decide-when-to-use-statefulness)的客户变得直接，因为存储支持 `previous_response_id` 所需的数据与 ZDR 相冲突。注意，ZDR 客户并不会失去从前几轮的专有推理消息中获益的能力，因为相关的 `encrypted_content` 可以在服务器上解密。（OpenAI 会持久保存 ZDR 客户的解密密钥，但不保存他们的数据。）参见 PR [#642](https://github.com/openai/codex/pull/642) 和 [#1641](https://github.com/openai/codex/pull/1641)，了解 Codex 为支持 ZDR 所做的相关改动。

一般来说，采样模型的成本主导网络传输的成本，因此采样是我们提升效率的主要目标。这就是提示词缓存如此重要的原因，它让我们能够复用上一次推理调用的计算。当缓存命中时，*采样模型是线性的而非二次方复杂度*。我们的[提示词缓存](https://platform.openai.com/docs/guides/prompt-caching#structuring-prompts)文档对此有更详细的说明：

*缓存命中只可能在提示词内实现精确的前缀匹配。要获得缓存收益，请把指令和示例这类静态内容放在提示词开头，把用户特定信息这类可变内容放在末尾。这同样适用于图片和工具，它们在请求之间必须完全相同。*

考虑到这一点，让我们看看哪些类型的操作可能导致 Codex 中出现「缓存未命中」：

- 在对话中途改变模型可用的 `tools`。
- 改变 Responses API 请求的目标 `model`（实际上这会改变初始提示词中的第三个条目，因为其中包含针对具体模型的指令）。
- 改变沙箱配置、审批模式或当前工作目录。

Codex 团队在 Codex CLI 中引入可能破坏提示词缓存的新功能时必须谨慎。例如，我们最初对 MCP 工具的支持引入了一个[按不一致顺序枚举工具的 bug](https://github.com/openai/codex/pull/2611)，导致缓存未命中。注意，MCP 工具可能尤其棘手，因为 MCP 服务器可以通过 [`notifications/tools/list_changed`](https://modelcontextprotocol.io/specification/2025-11-25/server/tools#list-changed-notification) 通知动态改变其提供的工具列表。在长对话中途响应这一通知可能导致代价高昂的缓存未命中。

在可能的情况下，我们处理对话中途发生的配置变化时，会向 `input` 追加一条*新*消息来反映变化，而不是修改较早的消息：

- 如果沙箱配置或审批模式发生变化，我们[插入](https://github.com/openai/codex/blob/99f47d6e9a3546c14c43af99c7a58fa6bd130548/codex-rs/core/src/codex.rs#L1037-L1057)一条 `role=developer` 的新消息，格式与最初的 `<permissions instructions>` 条目相同。
- 如果当前工作目录发生变化，我们[插入](https://github.com/openai/codex/blob/99f47d6e9a3546c14c43af99c7a58fa6bd130548/codex-rs/core/src/codex.rs#L1017-L1035)一条 `role=user` 的新消息，格式与最初的 `<environment_context>` 相同。

为保证性能上的缓存命中，我们做了大量工作。还有另一项必须管理的关键资源：上下文窗口。

我们避免耗尽上下文窗口的总体策略是，一旦词元数超过某个阈值，就*压缩（compaction）*对话。具体来说，我们用一份能代表对话的新而更短的条目列表替换 `input`，使智能体能够带着对迄今所发生情况的理解继续工作。早期的[压缩实现](https://github.com/openai/codex/pull/1527)要求用户手动调用 `/compact` 命令，该命令会用现有对话加上用于[摘要](https://github.com/openai/codex/blob/e2c994e32a31415e87070bef28ed698968d2e549/SUMMARY.md)的自定义指令来查询 Responses API。Codex 把包含摘要的结果助手消息[作为新的 `input`](https://github.com/openai/codex/blob/e2c994e32a31415e87070bef28ed698968d2e549/codex-rs/core/src/codex.rs#L1424)，用于后续对话轮次。

此后，Responses API 已发展出专门的 [`/responses/compact` 端点](https://platform.openai.com/docs/guides/conversation-state#compaction-advanced)，可以更高效地执行压缩。它返回[一个条目列表](https://platform.openai.com/docs/api-reference/responses/compacted-object)，可用来替代先前的 `input` 继续对话，同时释放上下文窗口。该列表包含一个特殊的 `type=compaction` 条目，其中带有一个不透明的 `encrypted_content` 条目，保留模型对原始对话的潜在理解。现在，当超过 [`auto_compact_limit`](https://github.com/openai/codex/blob/99f47d6e9a3546c14c43af99c7a58fa6bd130548/codex-rs/core/src/codex.rs#L2558-L2560) 时，Codex 会自动使用该端点压缩对话。

## 接下来

我们介绍了 Codex 智能体循环，并走查了 Codex 在查询模型时如何构建和管理上下文。在此过程中，我们强调了适用于任何在 Responses API 之上构建智能体循环的人的实用考量和最佳实践。

智能体循环为 Codex 奠定了基础，但这只是开始。在后续文章中，我们将深入 CLI 的架构，探讨工具使用是如何实现的，并进一步了解 Codex 的沙箱模型。

## 作者

Michael Bolin

## 致谢

特别感谢构建 Codex CLI 的整个团队。
