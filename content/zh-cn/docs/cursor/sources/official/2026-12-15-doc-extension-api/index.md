---
title: "Extension API 参考"
linkTitle: "Extension API 参考"
date: 2026-12-15
originalTitle: "Extension API reference"
sourceUrl: "https://docs.grok.com/build/agents-window/extension-api"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 功能更新]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Grok Build 在 vscode.cursor 下暴露扩展 API，供 VS Code 扩展以编程方式注册 MCP 服务器和插件路径，而无需编辑配置文件。MCP 命名空间提供 registerServer(config) 与 unregisterServer(serverName)，支持 RemoteServerConfig（url 与可选 headers）和 StdioServerConfig（command、args、env）两类配置，用于企业环境、工具引导和自动化设置流程。插件命名空间提供 registerPath(path) 与 unregisterPath(path)，用于运行时注册插件目录；.cursor-plugin/plugin.json 清单可选，缺省时通过文件夹自动发现读取 rules/、skills/、agents/、commands/、mcp.json 和 hooks/hooks.json。页面给出类型定义 declare module 块以及 HTTP/SSE、stdio、Node.js MCP 服务器和捆绑插件目录、工作区相对路径等示例。

**保留理由**：提供 vscode.cursor 扩展 API 的 TypeScript 类型定义、函数签名、配置类型和各场景调用示例。

---

扩展 API 参考

Grok Build 在 `vscode.cursor` 下暴露扩展 API（extension APIs），用于以编程方式配置。你可以在 VS Code 扩展中使用这些 API 来注册 MCP 服务器和插件路径，而无需编辑配置文件。

## 类型定义

把这段 `declare module` 代码块复制到你的扩展项目中以进行类型检查：

```typescript
declare module "vscode" {
  export namespace cursor {
    export namespace mcp {
      export interface StdioServerConfig {
        name: string;
        server: {
          command: string;
          args: string[];
          env: Record<string, string>;
        };
      }

      export interface RemoteServerConfig {
        name: string;
        server: {
          url: string;
          /**
           * Optional HTTP headers to include with every request to this server
           * (e.g. for authentication).
           */
          headers?: Record<string, string>;
        };
      }

      export type ExtMCPServerConfig = StdioServerConfig | RemoteServerConfig;

      /**
       * Register an MCP server that Grok Build can communicate with.
       * Supports HTTP(S) (SSE/streamable HTTP) and local stdio processes.
       */
      export const registerServer: (config: ExtMCPServerConfig) => void;
      export const unregisterServer: (serverName: string) => void;
    }

    export namespace plugins {
      /**
       * Register a directory as a plugin source. Grok Build discovers and loads
       * any valid plugins in this directory.
       */
      export const registerPath: (path: string) => void;
      export const unregisterPath: (path: string) => void;
    }
  }
}
```

## MCP 服务器

在运行时注册和管理 MCP 服务器。这适用于企业环境、入门引导工具以及不便编辑 `mcp.json` 的自动化设置流程。

### `vscode.cursor.mcp.registerServer`

注册一个 MCP 服务器。

**签名：**

```typescript
vscode.cursor.mcp.registerServer(config: ExtMCPServerConfig): void
```

**参数：**

* `config: ExtMCPServerConfig`：服务器配置对象

### `vscode.cursor.mcp.unregisterServer`

注销一个先前已注册的 MCP 服务器。

**签名：**

```typescript
vscode.cursor.mcp.unregisterServer(serverName: string): void
```

**参数：**

* `serverName: string`：要注销的服务器名称

### 配置类型

#### HTTP/SSE 服务器

用于通过 HTTP 或服务器发送事件（Server-Sent Events，SSE）运行的服务器：

```typescript
interface RemoteServerConfig {
  name: string;
  server: {
    url: string;
    headers?: Record<string, string>;
  };
}
```

**属性：**

* `name`：服务器的唯一标识符
* `server.url`：HTTP 端点 URL
* `server.headers`（可选）：用于身份验证或其他用途的 HTTP 标头

#### Stdio 服务器

用于通过标准输入/输出通信的本地服务器：

```typescript
interface StdioServerConfig {
  name: string;
  server: {
    command: string;
    args: string[];
    env: Record<string, string>;
  };
}
```

**属性：**

* `name`：服务器的唯一标识符
* `server.command`：可执行命令
* `server.args`：命令行参数
* `server.env`：环境变量

### MCP 示例

#### HTTP/SSE 服务器

注册一个带身份验证的远程 MCP 服务器：

```typescript
vscode.cursor.mcp.registerServer({
  name: "my-remote-server",
  server: {
    url: "https://api.example.com/mcp",
    headers: {
      Authorization: "Bearer your-token-here",
      "X-API-Key": "your-api-key",
    },
  },
});
```

#### Stdio 服务器

注册一个本地 MCP 服务器：

```typescript
vscode.cursor.mcp.registerServer({
  name: "my-local-server",
  server: {
    command: "python",
    args: ["-m", "my_mcp_server"],
    env: {
      API_KEY: "your-api-key",
      DEBUG: "true",
    },
  },
});
```

#### Node.js 服务器

注册一个基于 Node.js 的 MCP 服务器：

```typescript
vscode.cursor.mcp.registerServer({
  name: "nodejs-server",
  server: {
    command: "npx",
    args: ["-y", "@company/mcp-server"],
    env: {
      NODE_ENV: "production",
      CONFIG_PATH: "/path/to/config",
    },
  },
});
```

#### 注销服务器

```typescript
vscode.cursor.mcp.unregisterServer("my-remote-server");
```

#### 条件注册

```typescript
if (!isServerRegistered("my-server")) {
  vscode.cursor.mcp.registerServer({
    name: "my-server",
    server: {
      url: "https://api.example.com/mcp",
    },
  });
}
```

## 插件路径

在运行时注册额外的插件目录。扩展可以使用此 API 告知 Grok Build 插件的位置，而无需用户手动将文件复制到 `~/.cursor/plugins/local/`。

`.cursor-plugin/plugin.json` 清单文件（manifest）是可选的。没有它时，Grok Build 会使用[基于文件夹的自动发现（automatic folder-based discovery）](/build/agents-window/reference/plugins#grok-build-plugin-component-discovery)，从默认位置拾取组件：`rules/`、`skills/`、`agents/`、`commands/`、`mcp.json` 和 `hooks/hooks.json`。例如，要注入技能，你可以注册一个包含 `skills/` 子文件夹的目录；无需清单文件。

```text
my-extension/cursor-plugins/team-tools/
├── skills/
│   └── deploy-helper/
│       └── SKILL.md
└── rules/
    └── coding-standards.mdc
```

关于完整的清单文件架构和所有组件格式，请参见 [插件指南](/build/agents-window/plugins#creating-plugins) 和 [插件参考](/build/agents-window/reference/plugins)。

### `vscode.cursor.plugins.registerPath`

把一个目录路径注册为插件来源。Grok Build 会加载该目录中找到的所有有效插件。

**签名：**

```typescript
vscode.cursor.plugins.registerPath(path: string): void
```

**参数：**

* `path: string`：包含插件的目录的绝对文件系统路径

### `vscode.cursor.plugins.unregisterPath`

移除先前已注册的插件路径。

**签名：**

```typescript
vscode.cursor.plugins.unregisterPath(path: string): void
```

**参数：**

* `path: string`：要注销的路径

### 插件路径示例

#### 注册随扩展捆绑的插件目录

扩展可以捆绑插件，并在激活时注册它们：

```typescript
import * as vscode from "vscode";
import * as path from "path";

export function activate(context: vscode.ExtensionContext) {
  const pluginsDir = path.join(context.extensionPath, "cursor-plugins");
  vscode.cursor.plugins.registerPath(pluginsDir);

  context.subscriptions.push({
    dispose: () => vscode.cursor.plugins.unregisterPath(pluginsDir),
  });
}
```

#### 注册相对于工作区的路径

让 Grok Build 指向 monorepo 中的共享插件目录：

```typescript
const workspaceRoot = vscode.workspace.workspaceFolders?.[0]?.uri.fsPath;
if (workspaceRoot) {
  vscode.cursor.plugins.registerPath(
    path.join(workspaceRoot, ".cursor-plugins")
  );
}
```

#### 注销插件路径

```typescript
vscode.cursor.plugins.unregisterPath("/path/to/plugins");
```
