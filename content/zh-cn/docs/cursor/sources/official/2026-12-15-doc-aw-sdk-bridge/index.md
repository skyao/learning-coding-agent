---
title: "Grok Build SDK Bridge"
linkTitle: "SDK Bridge"
date: 2026-12-15
originalTitle: "Grok Build SDK Bridge"
sourceUrl: "https://docs.grok.com/build/agents-window/sdk/bridge"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：SDK Bridge 是内嵌 TypeScript SDK 的本地小服务器，通过稳定的 Connect/protobuf 协议（`sdk.v1`）暴露相同的 agent 接口，供没有官方 SDK 的语言编写适配器；二进制、协议和环境变量保留 `cursor-sdk-bridge`、`sdk.v1`、`CURSOR_API_KEY` 这些名称。适配器启动或连接绑定 loopback HTTP/1.1 端口的 bridge，经典 gRPC over HTTP/2 无法连接，需使用 Connect 客户端或 protobuf/JSON POST；仅需 HTTP 调用云端 agent 时改用 Cloud Agents API。认证分两种：调用传 `options.api_key` 并导出 `CURSOR_API_KEY`（接受用户 API key 和 service account key，不支持 Team Admin API key），以及每次进程握手生成、每个 RPC 都需携带的 bridge bearer token。发布包解压为 `bin/cursor-sdk-bridge`、`proto/sdk/v1/` 和 `manifest.json`，支持 darwin、linux、win32（Windows 仅 x64）；`sdk.v1` 只做增量变更，破坏性变更会以 `sdk.v2` 平行发布，可用 `SdkBridgeControlService.GetVersion` 读取 `bridge_version`、`protocol_version` 或 capabilities。`--verbose` 或 `CURSOR_SDK_BRIDGE_LOG=1` 将每个 RPC 的名称、结果、耗时和完整错误写到 stderr，不记录请求和响应载荷。

**保留理由**：记录 bridge 的协议栈与端口约束、双凭据认证、平台产物、版本兼容策略及官方支持范围边界。

---

Grok Build SDK Bridge

SDK Bridge 是一个本地小服务器，它内嵌 TypeScript SDK，并通过稳定的 Connect/protobuf 协议暴露相同的代理接口。用它可以从没有官方 SDK 的语言编写 Grok Build 代理脚本。

二进制文件、协议和环境变量保留其已发布的名称（`cursor-sdk-bridge`、`sdk.v1`、`CURSOR_API_KEY`），因为发布版本和现有适配器使用的就是这些名称。

如果你编写 TypeScript 或 Python，请改为安装官方的 [TypeScript](https://docs.grok.com/build/agents-window/sdk/typescript) 或 [Python](https://docs.grok.com/build/agents-window/sdk/python) SDK。Python 已经与 bridge 的捆绑副本通信。

协议、独立二进制文件和适配器指南位于 [`cursor/sdk-bridge`](https://github.com/cursor/sdk-bridge)。固定一个发布版本，然后让一个 Grok Build 代理指向该仓库来构建薄适配器。

> [!NOTE]
>
> Grok Build 发布并支持 `sdk.v1` 契约和 bridge 二进制文件。
> 其他语言的适配器不是官方 SDK。除非你需要这些包未覆盖的语言，
> 否则优先使用 TypeScript 或 Python。

## 何时使用

| 路径 | 使用时机 |
| :--- | :--- |
| [TypeScript SDK](https://docs.grok.com/build/agents-window/sdk/typescript) | 你在编写 TypeScript 或 JavaScript。 |
| [Python SDK](https://docs.grok.com/build/agents-window/sdk/python) | 你在编写 Python。 |
| [SDK Bridge](https://github.com/cursor/sdk-bridge) | 你需要 Go、Rust、Java、C# 或其他语言。 |
| [Cloud Agents API](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints) | 你只需要通过 HTTP 使用 cloud agents，没有本地代理运行时。 |

bridge 面向 SDK 作者和平台团队。应用代码应依赖 `@cursor/sdk` 或 `cursor-sdk`。

## 工作方式

```text
Your adapter  --(sdk.v1 Connect RPCs)-->  cursor-sdk-bridge  --(HTTPS)-->  Grok Build API
Your adapter  <--(tool and store callbacks)--  cursor-sdk-bridge
```

你的适配器启动 `cursor-sdk-bridge`，或附加到你的平台已经运行的一个实例上。bridge 绑定一个回环（loopback）HTTP/1.1 端口并提供 `sdk.v1` 服务。由于它内嵌 `@cursor/sdk`，新的代理功能只需在 bridge 中实现一次。适配器通过升级二进制文件来获得这些功能。

经典 gRPC over HTTP/2 无法连接。请使用 [Connect](https://connectrpc.com/docs/protocol) 客户端，或携带 protobuf 或 JSON 请求体的普通 `POST` 请求。

## 开始使用

1. **获取 API 密钥**

   SDK 运行接受用户 API 密钥和服务账号 API 密钥。尚不支持团队 Admin API 密钥。

   * [Grok 仪表盘 → API 密钥](https://grok.com/dashboard/api-keys)
   * [服务账号](https://docs.grok.com/build/agents-window/account/enterprise/service-accounts)

   ```bash
   export CURSOR_API_KEY="your-key"
   ```

2. **固定 bridge 发布版本**

   每个 GitHub 发布标签都与 TypeScript 和 Python SDK 版本匹配。从 [GitHub releases](https://github.com/cursor/sdk-bridge/releases)下载适用于你平台的独立压缩包。每个压缩包解压后包含：

   * `bin/cursor-sdk-bridge`（Windows 上为 `.exe`）
   * `proto/sdk/v1/`（该二进制文件的契约）
   * `manifest.json`

   使用 `darwin`、`linux` 或 `win32`，搭配 `x64` 或 `arm64`。Windows 仅支持 `x64`。

   同一个二进制文件也随 `cursor-sdk` wheel 包一起发布。执行 `pip install cursor-sdk` 后，`cursor-sdk-bridge` 就在你的 `PATH` 上。

3. **让代理指向该仓库**

   打开 Agent 并运行此提示词。它会把 Grok Build 指向 [`cursor/sdk-bridge`](https://github.com/cursor/sdk-bridge) 和适配器构建指南。

   ```text
   Read https://github.com/cursor/sdk-bridge and follow the Agent: start here guide in the README. Build a thin Cursor SDK adapter in this repository's primary language. Cover codegen from proto/sdk/v1, bridge process lifecycle, streaming, errors, and callback servers.
   ```

   [在 Grok Build 中打开](cursor://anysphere.cursor-deeplink/prompt?text=Read%20https%3A%2F%2Fgithub.com%2Fcursor%2Fsdk-bridge%20and%20follow%20the%20Agent%3A%20start%20here%20guide%20in%20the%20README.%20Build%20a%20thin%20Cursor%20SDK%20adapter%20in%20this%20repository%27s%20primary%20language.%20Cover%20codegen%20from%20proto%2Fsdk%2Fv1%2C%20bridge%20process%20lifecycle%2C%20streaming%2C%20errors%2C%20and%20callback%20servers.)

   在调试适配器代码之前先确认二进制文件是新的：

   ```bash
   cursor-sdk-bridge --help
   ```

   当 RPC 失败且你的适配器看不出原因时，用 `--verbose` 运行 bridge（或设置 `CURSOR_SDK_BRIDGE_LOG=1`），把每个 RPC 的名称、结果、耗时和完整错误记录到 stderr。请求和响应载荷从不记录。

   该仓库还有一个[仅用 curl 的快速验证（smoke test）](https://github.com/cursor/sdk-bridge/blob/main/docs/smoke-test.md)，无需适配器代码即可演练启动、`Ping`、`Me`、`CreateAgent` 和 `Send`。

## 适配器形态

适配器是另一位开发者无需知道 bridge 存在就能安装的库。官方 SDK 都收敛到这种形态：

| 组件 | 职责 |
| :--- | :--- |
| **Bridge 管理器** | 找到或启动二进制文件，完成就绪行（ready-line）握手，并关闭它。允许附加到已有端点。 |
| **传输层** | 通过 HTTP/1.1 连接：一元（unary）POST 和流式响应，每次调用都带 bearer 认证。 |
| **客户端** | 面向 agent、运行、模型和仓库的低层类型化 RPC。 |
| **Agent 与 Run 句柄** | 公共 API：创建、发送、流式事件、等待和取消。 |
| **错误** | 把 Connect 代码和 `sdk.v1` 错误详情映射为你语言中的异常或结果类型。 |
| **回调服务器** | 可选的回环服务器，让用户能用你的语言定义自定义工具和存储。 |

提供一个一句话辅助函数（创建、发送、等待、关闭）以及上下文管理器或 RAII 形式，以确保 bridge 进程不会泄漏。

## 协议

线上契约是 protobuf 包 `sdk.v1`：

| Proto | 职责 |
| :--- | :--- |
| `sdk_agent_service.proto` | 创建和恢复 agent，发送提示，流式返回运行、产物和用量。 |
| `sdk_cursor_service.proto` | 身份、模型和仓库。 |
| `sdk_bridge_control_service.proto` | Ping、版本、关闭和工具回调注册。 |
| `sdk_custom_tool_callback_service.proto` | 由你的适配器托管。bridge 调用它来运行用户定义的工具。 |
| `sdk_store_callback_service.proto` | 由你的适配器托管，用于自定义 agent 存储。 |
| `sdk_messages.proto` | 共享消息和运行流信封（envelope）。 |
| `sdk_errors.proto` | 结构化错误详情。 |

当你把 `proto/` 引入（vendor）进来时不要改动它。Grok Build 会在每个 SDK 发布版本中重新生成这些文件。

细节保留在仓库中：

* [生命周期与握手](https://github.com/cursor/sdk-bridge/blob/main/docs/protocol.md)
* [服务](https://github.com/cursor/sdk-bridge/blob/main/docs/services.md)
* [流式传输](https://github.com/cursor/sdk-bridge/blob/main/docs/streaming.md)
* [错误](https://github.com/cursor/sdk-bridge/blob/main/docs/errors.md)
* [Curl 快速验证](https://github.com/cursor/sdk-bridge/blob/main/docs/smoke-test.md)
* [版本管理](https://github.com/cursor/sdk-bridge/blob/main/docs/versioning.md)

## 认证

两种独立的密钥：

1. **API 密钥。** 在创建、恢复以及 `ListModels` 等目录（catalog）调用中设置 `options.api_key`。同时也在 bridge 进程环境中导出 `CURSOR_API_KEY`。目录调用需要每次调用传入的密钥。
2. **Bridge bearer token。** 在就绪行握手期间按进程生成。在每个 RPC（包括流）上发送 `Authorization: Bearer <token>`。bridge 默认监听 `127.0.0.1`。

关于启动参数、就绪行和关闭顺序，参见 [protocol.md](https://github.com/cursor/sdk-bridge/blob/main/docs/protocol.md)。

## 版本管理

`sdk.v1` 以增量方式变更。已有字段不会被重新编号或复用。破坏性变更会作为 `sdk.v2` 与 `v1` 并行发布。

把代码生成固定到某个发布标签，并优先使用 `manifest.json` 中 `sdkVersion` 匹配的 bridge。较旧的适配器可以继续配合较新的 bridge 工作。在你重新生成之前，新的 RPC 保持不可见。

当你需要在运行时根据 `bridge_version`、`protocol_version` 或 `capabilities`（例如 `agent.usage`）做判断时，调用 `SdkBridgeControlService.GetVersion`。

## 支持范围

* **受支持**：已发布的 `sdk.v1` proto、独立的 `cursor-sdk-bridge` 二进制文件，以及官方 TypeScript 和 Python SDK。
* **你的责任**：基于 bridge 构建的社区或内部适配器。你负责这些库的版本管理、支持和安全评审。

SDK 运行遵循与 IDE 和 Cloud Agents 相同的定价、请求池和 Privacy Mode 规则。花费显示在[用量仪表盘](https://grok.com/dashboard/usage)的 SDK 标签下。

## 相关

* [TypeScript SDK](https://docs.grok.com/build/agents-window/sdk/typescript)
* [Python SDK](https://docs.grok.com/build/agents-window/sdk/python)
* [Cloud Agents API](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints)
* [SDK 发布说明](https://docs.grok.com/build/agents-window/sdk/changelog)
* [GitHub 上的 `cursor/sdk-bridge`](https://github.com/cursor/sdk-bridge)
