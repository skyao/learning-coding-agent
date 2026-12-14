---
title: "MCP"
linkTitle: "MCP"
date: 2026-12-13
originalTitle: "Model context protocol (MCP)"
sourceUrl: "https://docs.grok.com/build/agents-window/mcp"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：MCP 让 Grok Build 连接外部工具与数据源，服务器可从 Customize 安装或写进 `mcp.json`；支持 `stdio`、`SSE`、`Streamable HTTP` 三种传输，stdio 由 Grok Build 托管、单用户，HTTP 形态部署成服务、支持多用户与 OAuth。能力上支持 Tools、Prompts、Resources、Roots、Elicitation，以及让工具返回交互 UI 的 MCP Apps 扩展。配置位于 `.cursor/mcp.json` 与 `~/.cursor/mcp.json`，支持 `${env:NAME}`、`${workspaceFolder}` 等插值。MCP 工具默认需要批准并沿用 Run Modes；企业管理员可用 allowlist 限定工具，并为本地 MCP 服务器选择 Allow all、Allowlist、Deny all、No sandbox 四种网络模式。

**保留理由**：同时交代了工具接入的传输层、鉴权与配置合并方式，以及「默认审批 + 企业 allowlist + 网络模式」这套权限模型，是观察外部工具如何被纳入 harness 边界的样本。

---

模型上下文协议（Model Context Protocol，MCP）

> [!NOTE]
> 另一界面
>
> 本页讲的是 Agents Window，它在 `mcp.json` 中配置服务器。终端 UI 在 `config.toml` 的 `[mcp_servers]` 中配置服务器，并使用 `grok mcp add`——见[终端 UI 中的 MCP 服务器](/build/features/mcp-servers)。为兼容起见，终端 UI 也会读取 `.cursor/mcp.json`，因此你在 Agents Window 中配置的服务器在那里也会被读到。

## 什么是 MCP？

[模型上下文协议（Model Context Protocol，MCP）](https://modelcontextprotocol.io/introduction)让 Grok Build 能够连接外部工具和数据源。你可以从[定制（Customize）](/build/agents-window/customize-cursor)页面安装和管理 MCP 服务器，或在 `mcp.json` 中配置它们。

\[图：一个 agent 通过 MCP 构建一个 issue：它请求运行 issue 跟踪器的 get_issue 工具，工具参数被展开并按下 Run tool，响应显示该 issue，随后 agent 实现它、运行测试并把该 issue 移到 review。]

### 为什么使用 MCP？

MCP 把 Grok Build 连接到外部系统和数据。不必反复解释你的项目结构，直接与你的工具集成即可。

可以用任何能向 `stdout` 打印输出或提供 HTTP 端点的语言编写 MCP 服务器：Python、JavaScript、Go 等。

在 [Grok Build Marketplace](https://cursor.com/marketplace) 浏览官方插件。社区插件和 MCP 服务器可浏览[社区维护的目录](https://cursor.directory)。

### 工作原理

MCP 服务器通过该协议暴露能力，把 Grok Build 连接到外部工具或数据源。

Grok Build 支持三种传输方式：

| 传输方式 | 执行环境 | 部署 | 用户 | 输入 | 鉴权 |
|:----------------|:----------|:------------|:---------------|:----------------|:----------------|
| **`stdio`** | 本地 | 由 Grok Build 托管 | 单用户 | shell 命令 | 手动 |
| **`SSE`** | 本地/远程 | 部署为服务器 | 多用户 | SSE 端点的 URL | OAuth |
| **`Streamable HTTP`** | 本地/远程 | 部署为服务器 | 多用户 | HTTP 端点的 URL | OAuth |

### 协议与扩展支持

Grok Build 支持以下 MCP 协议能力和扩展：

| 功能         | 支持   | 说明                                                     |
| :-------------- | :-------- | :-------------------------------------------------------------- |
| **工具（Tools）** | 支持 | 供 AI 模型执行的函数 |
| **提示词（Prompts）** | 支持 | 供用户使用的模板化消息与工作流 |
| **资源（Resources）** | 支持 | 可读取和引用的结构化数据源 |
| **根（Roots）** | 支持 | 由服务器发起，询问 URI 或文件系统边界 |
| **征询（Elicitation）** | 支持 | 由服务器发起，向用户索取补充信息 |
| **应用（扩展，Apps）** | 支持 | MCP 工具返回的交互式 UI 视图 |

### MCP 应用（MCP Apps）

Grok Build 支持 [MCP Apps 扩展](https://modelcontextprotocol.io/extensions/apps/overview)。MCP 工具可以在标准工具输出之外返回交互式 UI。

MCP Apps 遵循渐进增强。如果宿主无法渲染应用 UI，同一个工具仍可通过普通的 MCP 响应工作。

## 安装 MCP 服务器

### 一键安装

在 [Grok Build Marketplace](https://cursor.com/marketplace) 浏览可从 **定制（Customize）** 一键安装的官方插件，或用 `mcp.json` 配置自定义服务器。社区插件和 MCP 服务器可浏览[社区维护的目录](https://cursor.directory)。在市场条目上点击「Add to Grok Build」即可安装，并通过 OAuth 完成认证。

团队管理员还可以通过[团队市场](/build/agents-window/plugins#team-marketplaces)分发 MCP 服务器。团队分发的服务器会与个人和 workspace 的 MCP 服务器一起出现在定制页中。

### 使用 `mcp.json`

用 JSON 文件配置自定义 MCP 服务器：

`CLI 服务器 - Node.js`

```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "mcp-server"],
      "env": {
        "API_KEY": "value"
      }
    }
  }
}
```

CLI 服务器 - Python

```json
{
  "mcpServers": {
    "server-name": {
      "command": "python",
      "args": ["mcp-server.py"],
      "env": {
        "API_KEY": "value"
      }
    }
  }
}
```

远程服务器

```json
// MCP server using HTTP or SSE - runs on a server
{
  "mcpServers": {
    "server-name": {
      "url": "http://localhost:3000/mcp",
      "headers": {
        "API_KEY": "value"
      }
    }
  }
}
```

### 远程服务器的静态 OAuth

对于使用 OAuth 的 MCP 服务器，你可以在 `mcp.json` 中提供**静态 OAuth 客户端凭据（static OAuth client credentials）**，而不用动态客户端注册。适用于以下情况：

* MCP 提供方给你固定的 **Client ID**（以及可选的 **Client Secret**）
* 提供方要求**把重定向 URL 加入白名单**（例如 Figma、Linear）
* 提供方不支持 OAuth 2.0 动态客户端注册（Dynamic Client Registration）

在使用 `url` 的远程服务器条目中添加 `auth` 对象：

使用静态 OAuth 的远程服务器

```json
{
  "mcpServers": {
    "oauth-server": {
      "url": "https://api.example.com/mcp",
      "auth": {
        "CLIENT_ID": "your-oauth-client-id",
        "CLIENT_SECRET": "your-client-secret",
        "scopes": ["read", "write"]
      }
    }
  }
}
```

| 字段 | 必需 | 说明 |
|:------|:---------|:------------|
| **CLIENT\_ID** | 是 | 来自 MCP 提供方的 OAuth 2.0 Client ID |
| **CLIENT\_SECRET** | 否 | OAuth 2.0 Client Secret（如果提供方使用机密客户端） |
| **scopes** | 否 | 要请求的 OAuth scope。若省略，Grok Build 会用 `/.well-known/oauth-authorization-server` 发现 `scopes_supported` |

#### 静态重定向 URL

Grok Build 为 MCP 服务器使用固定的 OAuth 重定向 URL。为你的用户进行认证的每个界面注册回调：

```text
https://www.cursor.com/agents/mcp/oauth/callback
http://localhost:8787/callback
```

* **Web 和 Grok Build Agents**：`https://www.cursor.com/agents/mcp/oauth/callback`
* **桌面应用**：`http://localhost:8787/callback`

配置 MCP 提供方的 OAuth 应用时，如果用户会同时从 Web 和桌面应用认证，就把这两个 URL 都注册为允许的重定向 URI。服务器通过 OAuth 的 `state` 参数来识别，因此这些重定向 URL 对所有 MCP 服务器都适用。

使用动态客户端注册时，桌面应用会注册这两个 URL，并可以把 Web 回调地址发给提供方。该页面随后把登录交还给桌面应用。若要保持一个只允许桌面应用重定向 URL 的 OAuth 应用，在 `auth` 中设置静态 `CLIENT_ID`。桌面应用随后只把这个 URL 发给提供方。

#### 与配置插值结合

`auth` 的值支持与其他字段相同的插值：

```json
{
  "mcpServers": {
    "oauth-server": {
      "url": "https://api.example.com/mcp",
      "auth": {
        "CLIENT_ID": "${env:MCP_CLIENT_ID}",
        "CLIENT_SECRET": "${env:MCP_CLIENT_SECRET}"
      }
    }
  }
}
```

用环境变量提供 Client ID 和 Client Secret，不要硬编码。

### STDIO 服务器配置

对于 STDIO 服务器（本地命令行服务器），在你的 `mcp.json` 中配置以下字段：

| 字段 | 必需 | 说明 | 示例 |
|:------|:---------|:------------|:---------|
| **type** | 是 | 服务器连接类型 | `"stdio"` |
| **command** | 是 | 启动服务器可执行文件的命令。必须位于系统路径中，或写出完整路径。 | `"npx"`、`"node"`、`"python"`、`"docker"` |
| **args** | 否 | 传给该命令的参数数组 | `["server.py", "--port", "3000"]` |
| **env** | 否 | 服务器的环境变量 | `{"API_KEY": "${env:api-key}"}` |
| **envFile** | 否 | 用于加载更多变量的环境文件路径 | `".env"`、`"${workspaceFolder}/.env"` |

> [!NOTE]
>
> `envFile` 选项只适用于 STDIO 服务器。远程服务器（HTTP/SSE）不支持 `envFile`。对于远程服务器，改用[配置插值](#config-interpolation)，并在 shell profile 或系统环境中设置环境变量。

### 使用扩展 API

对于以编程方式注册 MCP 服务器，Grok Build 提供了扩展 API，可以动态配置而不修改 `mcp.json` 文件。这特别适用于企业环境和自动化安装流程。

[扩展 API 参考](/build/agents-window/extension-api) —— 使用 vscode.cursor.mcp.registerServer() 以编程方式注册 MCP 服务器

### 配置位置

**项目配置** —— 在项目中创建 .cursor/mcp.json，用于项目专用的工具。

**全局配置** —— 在你的 home 目录中创建 ~/.cursor/mcp.json，用于你在编辑器或 Grok Build TUI 中打开的每个项目。

托管的 Cloud Agents 不读取 `~/.cursor/mcp.json`。它们使用在 [Grok Build Web 应用](https://cursor.com/agents)中配置的服务器以及你团队的服务器。[自托管 worker](/build/agents-window/cloud-agent/self-hosted/pool#mcp-servers) 也使用这些，并且还会运行该 worker 本地插件中捆绑的命令（stdio）服务器，以及 worker 机器自己 `~/.cursor/mcp.json` 中的命令服务器和回环 URL 服务器。见[每个界面从你的 home 文件夹读取什么](/build/agents-window/customize-cursor#what-each-surface-reads-from-your-home-folder)。

### 配置插值

在 `mcp.json` 的值中使用变量。Grok Build 会解析以下字段中的变量：`command`、`args`、`env`、`url` 和 `headers`。

支持的语法：

* `${env:NAME}` 环境变量
* `${userHome}` 你的 home 文件夹路径
* `${workspaceFolder}` 项目根目录（包含 `.cursor/mcp.json` 的文件夹）
* `${workspaceFolderBasename}` 项目根目录的名称
* `${pathSeparator}` 和 `${/}` 操作系统路径分隔符

示例

```json
{
  "mcpServers": {
    "local-server": {
      "command": "python",
      "args": ["${workspaceFolder}/tools/mcp_server.py"],
      "env": {
        "API_KEY": "${env:API_KEY}"
      }
    }
  }
}
```

```json
{
  "mcpServers": {
    "remote-server": {
      "url": "https://api.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${env:MY_SERVICE_TOKEN}"
      }
    }
  }
}
```

### 认证

MCP 服务器使用环境变量进行认证。通过配置传入 API 密钥和 token。

Grok Build 为需要 OAuth 的服务器提供 OAuth 支持。登录使用带 PKCE 的授权码流程。Grok Build 读取服务器的受保护资源元数据（RFC 9728）以找到其授权服务器和资源指示符（RFC 8707）。使用动态客户端注册时，Grok Build 以公开客户端身份注册，不带 client secret。

Grok Build 用服务器签发的 refresh token 续订过期的 access token。如果服务器返回带过期时间（`expires_in`）的 access token 而没有 refresh token，你需要在 token 过期后重新登录。如果你的提供方只为 `offline_access` 这类 scope 签发 refresh token，就把该 scope 加到 [`auth.scopes`](#static-oauth-for-remote-servers)。

## 企业管理员控制

MCP 分发和 MCP 策略分别配置。团队管理员可以分发共享的 MCP 服务器。企业管理员可以配置 MCP 策略。

### 团队 MCP 分发

在 **Dashboard > Plugins & MCPs** 下配置共享的 Team MCP 服务器。这些服务器可供 Cloud Agents 使用。

要让 Team MCP 服务器默认只在成员电脑上运行，团队管理员需在 **Dashboard > Plugins & MCPs** 下该团队的 MCP 设置中打开 **Run connectors only on members' computers**。Cloud Agents 无法连接只在成员电脑上运行的服务器。关闭该开关即可让 Cloud Agents 重新使用它们。

Team MCP 服务器的配置和团队插件的变量由整个团队共享。从任何界面（包括自动化的 MCP 设置）编辑它们，都会改变每个使用它们的队友和自动化所取的值。只有团队管理员可以编辑 Team MCP 服务器，或替换团队插件已有的凭据。组织管理员即使没有团队管理员角色，对链接到其[组织](/build/agents-window/enterprise/organizations)的每个团队也有同样的权限。

要让一个已有的独立 Team MCP 服务器在 Agents Window、编辑器和旧版 CLI（`cursor-agent`）中可用，在 **Team servers** 下找到它，并从其 **Add to** 选择器中选择 **Team marketplace**。Grok Build 会把这个服务器链接到默认团队市场，同时不中断 Cloud Agent 的访问。队友随后即可从定制页安装和配置它。

把 MCP 服务器链接到市场并不会为所有人安装或启用它。在 **Dashboard > Plugins & MCPs** 下配置 **Marketplace Access** 和插件安装模式。完整流程见[迁移已有的 Team MCP](/build/agents-window/plugins#migrate-existing-team-mcps)。

### MCP 允许列表（allowlist）

企业管理员可以从 Grok Dashboard 控制用户可运行哪些 MCP 服务器。打开 [Team Settings > MCP Configuration](https://grok.com/dashboard/plugins/mcp) 配置团队可运行哪些服务器和工具。Plugins & MCPs 页面也链接到这里。加入允许列表只是批准某项 MCP 配置，并不会分发或安装该服务器。

用 MCP 允许列表定义获批的服务器：

* **命令条目（Command entries）** 按命令模式批准本地 `stdio` MCP 服务器。
* **URL 条目（URL entries）** 按 URL 条目模式批准远程 HTTP/SSE MCP 服务器。
* **工具允许列表（Tool allowlists）** 限制获批服务器中哪些工具可以自动运行。工具允许列表留空表示允许该服务器的所有工具。

### 网络控制

远程 MCP URL 只允许符合所配置的 URL 条目模式。

本地基于命令的 MCP 服务器使用各自按服务器设置的网络模式：

* **全部允许（Allow all）**：允许对外网络访问。
* **允许列表（Allowlist）**：只允许列出的目标。
* **全部拒绝（Deny all）**：阻止对外网络访问。
* **无沙箱（No sandbox）**：不启用命令或网络沙箱运行。

### 用户 MCP 扩展

管理员可以允许用户在管理员定义的命令或 URL 模式之外配置自己的 MCP 服务器。对于不符合管理员定义模式的用户 MCP，用户 MCP 网络拒绝列表（User MCP Network Denylist）可以阻止匹配的网络目标。

## 在对话中使用 MCP

Grok Build 在相关时会自动使用 `Available Tools` 下列出的 MCP 工具。这包括 [Plan Mode](/build/agents-window/agent/plan-mode)。按名称请求特定工具，或描述你需要什么。在侧边栏的 **定制（Customize）** 中启用或禁用 MCP 服务器。

### 工具审批

默认情况下，Grok Build 在使用 MCP 工具前会请求批准。点击工具名旁的箭头即可查看参数。

\[图：线程中一个等待批准的 MCP 工具：工具名、从旁边箭头展开的参数，以及 Run tool 和 Skip。]

#### 运行模式（Run mode）

MCP [遵循与终端命令相同的运行模式（Run Modes）](/build/agents-window/agent/security/run-modes#run-mode)。例如，在 **Auto-review** 模式下，允许列表中的 MCP 工具会立即运行，其他一切都交给分类器处理。

### 工具响应

Grok Build 在对话中显示响应，参数和响应都可以展开查看：

\[图：线程中一个已完成的 MCP 工具调用，展开后显示调用时使用的参数和返回的响应。]

### 图片作为上下文

MCP 服务器可以返回图片——截图、图表等。以 base64 编码字符串的形式返回：

```javascript
const RED_CIRCLE_BASE64 = "/9j/4AAQSkZJRgABAgEASABIAAD/2w...";
// ^ full base64 clipped for readability

server.tool("generate_image", async (params) => {
  return {
    content: [
      {
        type: "image",
        data: RED_CIRCLE_BASE64,
        mimeType: "image/jpeg",
      },
    ],
  };
});
```

实现细节见这个[示例服务器](https://github.com/msfeldstein/mcp-test-servers/blob/main/src/image-server.js)。Grok Build 会把返回的图片附加到对话中。如果模型支持图片，它会分析这些图片。

## 安全考量

安装 MCP 服务器时，考虑以下安全做法：

* **核实来源**：只安装来自可信开发者和仓库的 MCP 服务器
* **审查权限**：检查该服务器会访问哪些数据和 API
* **限制 API 密钥**：使用带最小必要权限的受限 API 密钥
* **审计代码**：对关键集成，审查服务器的源代码

记住，MCP 服务器可以代表你访问外部服务并执行代码。安装前务必了解一个服务器做什么。

## 真实用例

MCP 的实用示例：

* **[Xcode 集成](/build/agents-window/integrations/xcode)**：把 Grok Build 连接到 Xcode 26.3+，用于构建、测试、SwiftUI 预览和 Apple 文档搜索
* **[Web 开发指南](/build/agents-window/guides/web-development)**：把 Linear、Figma 和浏览器工具集成到你的开发工作流中

## 常见问题（FAQ）

**MCP 服务器有什么意义？**

MCP 服务器把 Grok Build 连接到 Google Drive、Notion 等外部工具，把文档和需求带进你的编码工作流。

**如何调试 MCP 服务器的问题？**

按以下方式查看 MCP 日志：

1. 在 Grok Build 中打开 Output 面板（`Cmd+Shift+U` / `Ctrl+Shift+U`）
2. 从下拉框中选择「MCP Logs」
3. 检查是否有连接错误、认证问题或服务器崩溃

日志会显示服务器初始化、工具调用和错误消息。

**为什么 Cloud Agents 中我的 MCP 登录不一样？**

Cloud Agents 在 Grok Build 的服务器上保留自己的 MCP 登录，与你机器上的登录相互独立。在本地退出登录不会让 Cloud Agents 退出。要让 Cloud Agents 退出，打开 **定制（Customize）**，在该服务器的 **Cloud** 行上退出，有些服务器这一行标为 **Grok Build's servers**。

**可以临时禁用一个 MCP 服务器吗？**

可以。不用删除就能开启或关闭服务器：

1. 打开侧边栏中的 **定制（Customize）**
2. 找到你要改动的 MCP 服务器
3. 用开关启用或禁用它

被禁用的服务器不会加载，也不会出现在对话中。这适用于排查问题或减少工具杂乱。

**MCP 服务器崩溃或超时会怎样？**

如果 MCP 服务器失败：

* Grok Build 在对话中显示错误消息
* 该工具调用被标记为失败
* 你可以重试该操作，或查看日志了解详情
* 其他 MCP 服务器继续正常工作

Grok Build 会隔离服务器故障，避免一个服务器影响其他服务器。

**如何更新 MCP 服务器？**

对于基于 npm 的服务器：

1. 从 **定制（Customize）** 中移除该服务器
2. 清空 npm 缓存：`npm cache clean --force`
3. 重新添加该服务器以获取最新版本

对于自定义服务器，更新你的本地文件并重启 Grok Build。

**可以对敏感数据使用 MCP 服务器吗？**

可以，但要遵循安全最佳实践：

* 用环境变量存放机密，绝不硬编码
* 敏感服务器在本地用 `stdio` 传输运行
* 把 API 密钥权限限制到最小必要
* 连接敏感系统前审查服务器代码
* 考虑在隔离环境中运行服务器

## 相关

* [MCP 帮助](/build/agents-window/help/customization/mcp)
