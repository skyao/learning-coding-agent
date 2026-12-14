---
title: "解锁 Codex harness：我们如何构建 App Server"
linkTitle: "Codex App Server"
date: 2026-02-04
originalTitle: "Unlocking the Codex harness: how we built the App Server"
sourceUrl: "https://openai.com/index/unlocking-the-codex-harness/"
author: "Celia Chen"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 产品形态, 扩展机制]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面中带行号的代码查看器先还原为普通代码块再抽取。已翻译。

**内容摘要**：作者 Celia Chen 介绍 Codex App Server，这是客户端与服务端之间的 JSON-RPC 协议，也是承载 Codex core 线程的长驻进程，使网页、CLI、IDE 扩展和 macOS 应用共用同一个 Codex harness。协议的基本单元为 Item、Turn、Thread，其中 item 有 started、delta、completed 的生命周期；服务端可发起审批请求并暂停 turn。接入模式包括本地应用与 IDE（如 VS Code 扩展、Xcode）、在容器中运行的 Codex Web，以及计划重构为使用 App Server 的 TUI；传输为基于 stdio 的 JSONL。文中还比较了 codex mcp-server、跨提供商 harness 协议、codex exec 与 Codex SDK 等集成方式。

**保留理由**：官方对 Codex harness 对外协议与各形态集成方式的架构说明，补充 agent loop 之外的线程生命周期、审批与客户端集成细节。

---

解锁 Codex harness：我们如何构建 App Server

作者：Celia Chen，技术团队成员（Member of the Technical Staff）

OpenAI 的编程 agent Codex 存在于许多不同的界面形态中：[网页应用](https://chatgpt.com/codex)、[CLI](https://github.com/openai/codex)、[IDE 扩展](https://developers.openai.com/codex/ide/)，以及[新的 Codex macOS 应用](https://openai.com/index/introducing-the-codex-app/)。在底层，它们全都由同一个 Codex harness 驱动——即所有 Codex 体验背后的 agent 循环与逻辑。它们之间的关键纽带是什么？是 [Codex App Server](https://developers.openai.com/codex/app-server)，一个对客户端友好、双向的 JSON-RPC[1](#citation-bottom-1) API。

本文将介绍 Codex App Server；我们会分享到目前为止的心得，说明把 Codex 的能力引入你的产品、帮用户强化其工作流的最佳方式。我们会讲解 App Server 的架构与协议，说明它如何与 Codex 的各个形态集成，并给出利用 Codex 的建议——无论你是想把 Codex 变成代码审阅器、SRE agent，还是编程助手。

## App Server 的由来

在深入架构之前，了解一下 App Server 的背景会有帮助。最初，App Server 是在多个产品间复用 Codex harness 的一种实用手段，后来逐渐演变成我们的标准协议。

Codex CLI 最初是一个 TUI（终端用户界面），也就是说，Codex 要通过终端访问。当我们构建 VS Code 扩展（一种更贴合 IDE 的、与 Codex agent 交互的方式）时，我们需要一种办法来使用同一个 harness，以便从 IDE 界面驱动同一个 agent 循环，而不必重新实现它。这意味着要支持请求/响应之外的丰富交互模式，例如探索工作区、在 agent 推理时流式输出进度，以及发出 diff。我们最初尝试[把 Codex 作为 MCP 服务器](https://github.com/openai/codex/pull/2264)暴露出来，但要以对 VS Code 有意义的方式维持 MCP 语义被证明很困难。于是，我们引入了一个镜像 TUI 循环的 JSON-RPC 协议，它成为 App Server 的[非正式第一版](https://github.com/openai/codex/pull/4471)。当时我们并未预期其他客户端会依赖 App Server，因此它并不是作为稳定 API 来设计的。

随着接下来几个月 Codex 的采用范围扩大，内部团队和外部合作伙伴都希望能把同一个 harness 嵌入自己的产品，以加速用户的软件开发工作流。例如，JetBrains 和 Xcode 想要 IDE 级别的 agent 体验，而 Codex 桌面应用需要并行编排许多 Codex agent。这些需求推动我们设计一个平台级接口，让我们的产品和合作伙伴集成都能长期安全地依赖它。它需要易于集成且向后兼容，也就是说，我们可以在不破坏现有客户端的前提下演进协议。

接下来，我们会介绍我们如何设计架构和协议，让不同的客户端能使用同一个 harness。

## Codex harness 内部

首先，让我们聚焦 Codex harness 内部有什么，以及 Codex App Server 如何把它暴露给客户端。在上一篇 Codex [博客](https://openai.com/index/unrolling-the-codex-agent-loop/)中，我们拆解了编排用户、模型和工具之间交互的核心 agent 循环。这是 Codex harness 的核心逻辑，但完整的 agent 体验还有更多内容：

**1. 线程生命周期与持久化**。线程（thread）是用户与 agent 之间的一次 Codex 对话。Codex 会创建、恢复、分叉和归档线程，并持久化事件历史，以便客户端重新连接并渲染出一致的时间线。

**2. 配置与认证**。Codex 加载配置、管理默认值，并运行「用 ChatGPT 登录」等认证流程，包括凭据状态。

**3. 工具执行与扩展**。Codex 在沙箱中执行 shell/文件工具，并接入 MCP 服务器和 skills 等集成，使它们能在一致的政策模型下参与 agent 循环。

我们在这里提到的所有 agent 逻辑，包括核心 agent 循环，都位于 Codex CLI 代码库中一个名为「[Codex core](https://github.com/openai/codex/tree/main/codex-rs/core)」的部分。Codex core 既是一个库（所有 agent 代码都在这里），也是一个运行时，可以启动起来运行 agent 循环并管理单个 Codex 线程（对话）的持久化。

要发挥作用，Codex harness 需要能被客户端访问。App Server 就在这里登场。

![一张题为「App server process flow」的示意图。客户端向 stdio reader 发送 JSON-RPC 消息，后者把请求分派给 Codex message processor。processor 通过 lookup threads、thread handles、submitted requests 和 events/updates 与线程管理器及核心线程交互，然后把响应返回给客户端。](images/img-01-ab37ac.svg)

App Server 既是客户端与服务器之间的 JSON-RPC 协议，也是一个承载 Codex core 线程的长驻进程。从上图可以看到，一个 App Server 进程有四个主要组件：stdio reader、Codex message processor、线程管理器和核心线程。线程管理器为每个线程启动一个核心会话，Codex message processor 则直接与每个核心会话通信，以提交客户端请求并接收更新。

一个客户端请求可能产生许多事件更新，正是这些细粒度的事件让我们能在 App Server 之上构建丰富的 UI。此外，stdio reader 和 Codex message processor 充当客户端与 Codex core 线程之间的转换层。它们把客户端的 JSON-RPC 请求转换成 Codex core 操作，监听 Codex core 的内部事件流，再把这些底层事件转换成一小套稳定、可直接用于 UI 的 JSON-RPC 通知。

客户端与 App Server 之间的 JSON-RPC 协议是完全双向的。一次典型的线程包含一个客户端请求和许多服务器通知。此外，当 agent 需要输入（例如审批）时，服务器可以主动发起请求，然后暂停该回合，直到客户端回应。

## 对话的基本单元

接下来，我们拆解对话的基本单元（conversation primitives），它们是 App Server 协议的构建块。为 agent 循环设计 API 并不容易，因为用户/agent 的交互并不是简单的请求/响应。一个用户请求可能展开成一连串结构化的动作，客户端需要忠实地呈现它们：用户的输入、agent 的增量进展、过程中产出的工件（例如 diff）。为了让这条交互事件流易于集成，并在不同 UI 上保持稳健，我们最终确定了三个边界清晰、生命周期明确的核心基本单元：

**1. 条目（Item）：** 条目是 Codex 中输入/输出的原子单位。条目是有类型的（例如用户消息、agent 消息、工具执行、审批请求、diff），每个条目都有明确的生命周期：

- `item/started`，条目开始时
- 可选的 `item/*/delta` 事件，内容流入时（针对流式条目类型）
- `item/completed`，条目以最终负载完成时

这个生命周期让客户端可以在 `started` 时立即开始渲染，在 `delta` 时流式接收增量更新，并在 `completed` 时收尾。

**2. 回合（Turn）：** 回合是由用户输入发起的一个 agent 工作单位。它在客户端提交输入（例如「运行测试并总结失败」）时开始，在 agent 完成针对该输入产出时结束。一个回合包含一系列条目，代表过程中产生的中间步骤和输出。

**3. 线程（Thread）：** 线程是用户与 agent 之间持续进行的 Codex 会话的持久容器。它包含多个回合。线程可以创建、恢复、分叉和归档。线程历史会被持久化，以便客户端重新连接并渲染出一致的时间线。

现在，我们来看一个客户端与 agent 之间的简化对话，其中的对话由这些基本单元表示：

![一张标为「Client-server protocol message flow: Initialization handshake」的示意图。客户端向服务器发送携带 clientInfo 的 initialize 请求。服务器以一条包含 userAgent 字符串「my_client/1.0」的 result 事件回复。](images/img-02-ea7c71.svg)

在对话开始时，客户端与服务器需要建立 `initialize` 握手。客户端必须在任何其他方法之前发送一条 `initialize` 请求，服务器以一条响应确认。这让服务器有机会公布能力，并让双方在真正开始工作前就协议版本、功能标志和默认值达成一致。下面是 OpenAI VS Code 扩展的一个示例负载：

#### JSON

```
{
  "method": "initialize",
  "id": 0,
  "params": {
    "clientInfo": {
      "name": "codex_vscode",
      "title": "Codex VS Code Extension",
      "version": "0.1.0"
    }
  }
}
```

这是服务器返回的内容：

#### JSON

```
{
  "id": 0,
  "result": {
    "userAgent": "codex_vscode/0.94.0-alpha.7 (Mac OS 26.2.0; arm64) vscode/2.4.22 (codex_vscode; 0.1.0)"
  }
}
```

![一张题为「Client-server protocol message flow: Thread & turn lifecycle」的示意图。客户端向服务器发送 thread/start 和 turn/start 请求。服务器发出 thread/started、turn/started、item/started 和 item/completed 等事件，展示一个用户消息为「run tests and summarize failures」的回合。](images/img-03-41f236.svg)

当客户端发起新请求时，它会先创建一个线程，再创建一个回合。服务器会发回进度通知（`thread/started` 和 `turn/started`）。它还会把它登记为条目的输入发回，例如这里的用户消息。

![一张题为「Client-server protocol message flow: Tool execution with optional approval」的示意图。在一次工具调用中，服务器发出 item/started，然后发出带原因（「run tests」）的 item/commandExecution/requestApproval。客户端返回一个审批事件（允许/拒绝）。随后服务器发出 item/completed，展示命令执行（「pnpm test」）。](images/img-04-8b9720.svg)

工具调用也会作为条目发回给客户端。此外，服务器在运行某个动作前可能通过发送服务器请求来征求客户端审批。审批会暂停该回合，直到客户端回复「允许」或「拒绝」。VS Code 扩展中的审批流程如下所示：

![一个深色主题界面中的权限提示，询问「Do you want to allow me to run pnpm test for this workspace?」。它列出了选项：1）Yes，2）Yes and don't ask again for commands starting with pnpm test，3）No，底部有一个 Submit 按钮。](images/img-05-5f7c7d.webp)

![一张题为「Client-server protocol message flow: Streaming agent message flow」的示意图。服务器分片流式发送一条 assistant 消息：item/started、两个 agentMessage/delta 事件（「ran 3 tests.」「all passed」），然后 item/completed。回合以 turn/completed 结束。](images/img-06-d83c7f.svg)

最后，服务器发送一条 agent 消息，然后用 `turn/completed` 结束该回合。agent 消息的 delta 事件会持续流回消息的片段，直到消息随 `item/completed` 最终确定。

图中的消息为便于阅读作了简化。如果你想看一个完整回合的 JSON，可以从 Codex CLI 仓库运行测试客户端：

#### Bash

```` ```
1

codex debug app-server send-message-v2 "run tests and summarize failures"
``` ````

## 与客户端集成

现在，我们来看看不同的客户端形态如何通过 App Server 嵌入 Codex。我们会介绍三种模式：本地应用与 IDE、Codex web 运行时，以及 TUI。

![一张题为「Codex clients integrated with Codex harness via app server」的示意图。第一方客户端（Codex Desktop App、TUI/CLI、Web Runtime）和第三方集成（JetBrains IDEs、VS Code、Xcode）通过 JSON-RPC 调用与 Codex harness 通信。](images/img-07-95adfa.svg)

在这三种模式中，传输方式都是基于 stdio 的 JSON-RPC（JSONL）。JSON-RPC 让你可以用自己选择的语言轻松构建客户端绑定。Codex 各形态和合作伙伴集成已用 Go、Python、TypeScript、Swift 和 Kotlin 等语言实现了 App Server 客户端。对于 TypeScript，你可以直接运行以下命令，从 Rust 协议生成定义：

#### Bash

```` ```
1

codex app-server generate-ts
``` ````

对于其他语言，你可以运行以下命令生成 JSON Schema 包，并把它交给偏好的代码生成器：

#### Bash

```` ```
1

codex app-server generate-json-schema
``` ````

#### 本地应用与 IDE

![VS Code 中运行 Codex 扩展的截图。一个 Rust 测试文件已打开，其下方 Codex 面板描述了运行 just fmt 和 cargo test -p codex-app-server，报告格式化和测试正在进行，同时等待最终的通过/失败结果。](images/img-08-73ebd9.webp)

本地客户端通常捆绑或获取特定平台的 App Server 二进制文件，把它作为长驻子进程启动，并保持一条双向 stdio 通道用于 JSON-RPC。例如，在我们的 VS Code 扩展和 Desktop App 中，发布产物包含特定平台的 Codex 二进制文件，并固定到经过测试的版本，因此客户端始终运行我们验证过的确切版本。

并非每个集成都能频繁发布客户端更新。有些合作伙伴（如 Xcode）通过保持客户端稳定、允许其在需要时指向更新的 App Server 二进制文件，来解耦发布周期。这样它们就能采用服务器端的改进（例如 Codex core 中更好的自动压缩，或新支持的配置键），并推出 bug 修复，而不必等待客户端发布。App Server 的 JSON-RPC 接口设计为向后兼容，因此较旧的客户端可以安全地与较新的服务器通信。

#### Codex Web

![Codex web 界面的截图，显示一个题为「Update login success message」的更新。左侧面板概述了改动、测试和修改过的文件，右侧面板显示 login.rs 的代码 diff，其中更新了登录成功消息的措辞。](images/img-09-2cbfbf.webp)

Codex Web 使用 Codex harness，但把它运行在容器环境中。一个 worker 会准备一个带已检出工作区的容器，在其中启动 App Server 二进制文件，并维持一条长驻的、基于 stdio[2](#citation-bottom-2) 的 JSON-RPC 通道。Web 应用（运行在用户的浏览器标签页中）通过 HTTP 和 SSE 与 Codex 后端通信，后者流式传输 worker 产生的任务事件。这使浏览器侧 UI 保持轻量，同时让我们在桌面端和 web 上拥有一致的运行时。

由于 web 会话是短暂的（标签页会关闭、网络会中断），web 应用不能作为长时任务的唯一可信来源。把状态和进度保存在服务器上意味着即使标签页消失，工作也会继续。流式协议和已保存的线程会话让新会话能轻松重连、从上次中断处继续，并在无需重建客户端状态的情况下跟上进度。

#### TUI/Codex CLI

![运行 Codex CLI 的终端截图。它显示 OpenAI Codex 横幅，模型为 gpt-5.2-codex medium，一条用户命令「explain app server to me」，以及「Working」状态。下方出现一条建议：「write tests for @filename」，并带有快捷键选项。](images/img-10-47f1f3.webp)

历史上，TUI 是一个「原生」客户端，与 agent 循环运行在同一进程中，直接与 Rust core 类型对话，而不是走 app-server 协议。这让早期迭代很快，但也让 TUI 成为一个特殊情况的形态。

现在 App Server 已经存在，我们计划[重构 TUI](https://github.com/openai/codex/pull/10192) 以使用它，使其行为与任何其他客户端一样：启动一个 App Server 子进程，通过 stdio 使用 JSON-RPC，并渲染同样的流式事件和审批。这解锁了 TUI 连接到运行在远程机器上的 Codex 服务器的工作流，让 agent 靠近算力，即使笔记本电脑休眠或断开连接也能继续工作，同时在本地提供实时更新和控制。

## 选择合适的协议

Codex App Server 将是我们今后维护的一等集成方式，但还有其他功能更有限的方法。默认情况下，我们建议客户端使用 Codex App Server 与 Codex 集成，不过也值得看看不同的集成方法，了解它们的优缺点。以下是驱动 Codex 最常见的方式，以及各自适合的场景。

### JSON-RPC 协议

#### 把 Codex 作为 MCP 服务器

运行 [`codex mcp-server`](https://developers.openai.com/codex/guides/agents-sdk/)，并从任何支持 stdio 服务器的 MCP 客户端连接（例如 [OpenAI Agents SDK](https://openai.github.io/openai-agents-js/)）。如果你已有基于 MCP 的工作流，并想把 Codex 作为可调用的工具，这是一个合适的选择。缺点是你只能得到 MCP 所暴露的内容，因此依赖更丰富会话语义的 Codex 特有交互（例如 diff 更新）可能无法干净地通过 MCP 端点映射。

#### 跨提供商的 agent harness 协议

一些生态提供了可移植的接口，可以面向多个模型提供商和运行时。如果你想要一个协调多个 agent 的抽象，这可能很合适。代价是这些协议往往收敛于能力的公共子集，这可能使更丰富的交互更难表达，尤其是当提供商特有的工具和会话语义很重要时。这个领域正在快速演进，我们预期随着我们弄清楚表示真实世界 agent 工作流的最佳基本单元，会出现更多通用标准（[skills](https://agentskills.io/home) 就是一个很好的例子）。

#### Codex App Server

当你想要把完整的 Codex harness 作为稳定、对 UI 友好的事件流暴露出来时，选择 App Server。你既能获得 agent 循环的全部功能，也能获得其他配套功能，例如「用 ChatGPT 登录」、模型发现和配置管理。主要成本是集成工作，因为你需要用自己选择的语言构建客户端侧的 JSON-RPC 绑定。不过在实践中，如果你把 JSON schema 和文档交给 Codex，Codex 能承担大量繁重工作。与我们合作过的许多团队都能借助 Codex 快速做出可用的集成。

### 其他嵌入 Codex 的方式

#### [Codex Exec](https://developers.openai.com/codex/cli/reference/#codex-exec)

一种轻量、可脚本化的 CLI 模式，适合一次性任务和 CI 运行。它适合自动化和流水线：你希望一条命令非交互地运行到完成，为日志流式输出结构化结果，并以明确的成功或失败信号退出。

#### [Codex SDK](https://developers.openai.com/codex/sdk/)

一个 TypeScript 库，用于在你自己的应用中以编程方式控制本地 Codex agent。当你想要一个原生的库接口来构建服务器端工具和工作流、而不必另建 JSON-RPC 客户端时，它最合适。由于它比 App Server 发布得更早，目前支持的语言较少，覆盖面也较小。如果有开发者需求，我们可能会增加更多封装 App Server 协议的 SDK，让团队无需编写 JSON-RPC 绑定就能覆盖更多 harness 功能。

## 继续推进

在本文中，我们分享了如何设计一种与 agent 交互的新标准，以及如何把 Codex harness 变成一个稳定、对客户端友好的协议。我们介绍了 App Server 如何暴露 Codex core、让客户端驱动完整的 agent 循环，并支撑包括 TUI、本地 IDE 集成和 web 运行时在内的广泛形态。

如果这激发了你把 Codex 集成到自己工作流中的想法，值得试一试 App Server。所有源代码都在 Codex CLI 的开源[仓库](https://github.com/openai/codex/blob/main/codex-rs/app-server/README.md)中。欢迎分享你的反馈和功能请求。我们很期待听到你的声音，并继续让 agent 对每个人都更易用。

## 作者

Celia Chen

## 致谢

特别感谢为本文做出贡献的 Michael Bolin、Owen Lin、Eric Traut 和 Rasmus Rygaard，以及参与 App Server 工作的整个 Codex 团队。

## 脚注

1. 1

   我们使用一种「JSON‑RPC lite」变体：它保留请求/响应/通知的形态，但省略了 `"jsonrpc": "2.0"` 头，并且以基于 stdio 的 JSONL 作为帧格式，而不是严格的 JSON‑RPC 2.0。
2. 2

   「stdio」指的是容器内 app-server 的 stdin/stdout。在托管环境中，这些流通常通过持久网络连接（例如类 WebSocket）隧道到容器运行时——因此它的行为像 stdio，即使它并非字面意义上的本地管道。
