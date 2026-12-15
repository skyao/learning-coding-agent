---
title: "MCP Apps"
linkTitle: "MCP Apps"
date: 2026-12-15
originalTitle: "MCP Apps"
sourceUrl: "https://antigravity.google/docs/mcp-apps/"
altUrls: ["https://antigravity.google/docs/mcp-apps.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：MCP Apps 让 MCP 工具在纯文本输出之外附带交互式 HTML 界面：Antigravity 实现开放规范 `io.modelcontextprotocol/ui`，并扩展 `com.google.antigravity/ui` 的侧边栏（`aux_pane`）、全屏（`global`）与自定义文件查看器（`file`）入口，视图可内嵌聊天、打开在侧边栏、全屏或文件查看器。交互 `ui://` 视图在 Antigravity App `v2.34.0+` 渲染，CLI、IDE 等非 UI 客户端仍将其作为普通纯文本 MCP 工具运行。文档列出宿主限制：`ui://` HTML 与文件读写上限 10 MiB，持久化的工具结果 1 MiB，每个视图最多 4 个并发 `tools/call`，最多保留 5 个隐藏后台帧，内嵌卡片高度为 150 px 回退、800 px 上限，且关闭视图时不发送 teardown 通知。

**保留理由**：提供 Antigravity 对 MCP Apps 的扩展入口、声明字段、自定义文件读写协议以及精确的尺寸、并发、内存与缓存上限，是分析交互式 MCP 插件能力的独有细节。

---

MCP Apps

适用于：Antigravity App

**MCP Apps** 让 [Model Context Protocol (MCP)](https://antigravity.google/docs/mcp) 工具在纯文本模型输出之外附带交互式 HTML 界面。Antigravity 实现开放的 [MCP Apps 规范](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx)（`io.modelcontextprotocol/ui`），并为侧边栏、全页面和自定义文件查看器界面增加 Antigravity 特定的入口（`com.google.antigravity/ui`）。

关于完整协议规范、iframe 桥接生命周期、主题化 token 和 SDK 参考，参见 [MCP Apps 概览](https://modelcontextprotocol.io/extensions/apps/overview)和 [`@modelcontextprotocol/ext-apps` API 参考](https://apps.extensions.modelcontextprotocol.io/api/)。

可用性

当客户端在 MCP `initialize` 期间声明 `capabilities.extensions["io.modelcontextprotocol/ui"]` 时，交互式 `ui://` MCP App 视图会在 **Antigravity App**（`v2.34.0+`）中渲染。在 **Antigravity CLI**、**Antigravity IDE** 和其他非 UI MCP 客户端上，同一插件会连接到 MCP 服务器，并作为标准纯文本 MCP 工具运行其工具，而不挂载 `ui://` iframe。请始终在 `structuredContent` 旁返回清晰的纯文本 `content`，以便非 UI 客户端正常工作。

Antigravity App 中的 MCP Apps：在聊天中检查内嵌部署卡片，打开侧边栏发布看板以提升金丝雀发布（canary rollout），从侧边栏的插件切换到全页面视图，并在文件查看器标签页中编辑自定义文件类型。

## MCP Apps 出现的位置

每个 MCP App 都来自你安装或构建的[插件](https://antigravity.google/docs/plugins)或 MCP 服务器。每个工具通过 `_meta` 控制其视图渲染的位置：

### 聊天中内嵌

![在 Antigravity App 会话中内嵌渲染的交互式 Acme Cloud Deployments MCP App 卡片，显示服务状态行、「提升」和「回滚」按钮，以及「附加到提示词」](images/img-01-8d6501.png)

### 侧边栏

![在 Antigravity App 侧边栏中与会话并排打开的 Acme Deployments MCP App，显示发布清单、区域流量推出条、操作按钮，以及输入框上方附加的上下文标签](images/img-02-3b7c13.png)

### 全页面

![从 Antigravity App 左侧边栏的插件以全宽打开的 Acme Deployments MCP App，显示 KPI 卡片、环境筛选器和多服务部署表格](images/img-03-0f1104.png)

### 文件查看器

![在 Antigravity App 中与会话并排打开的 prod-cluster.acmetopo 自定义文件查看器 MCP App 标签页，显示交互式服务拓扑图、读取和写入徽章、所选节点详情，以及「保存更改」按钮](images/img-04-dd3b68.png)

| 界面 | 声明方式 | 打开方式与行为 |
| --- | --- | --- |
| **聊天中内嵌** | `_meta.ui.resourceUri` | 直接在会话流中替换折叠的 MCP 工具步骤卡片。自动调整大小，最高 `800 px`（回退 `150 px`）。带 `aux_pane` 或 `global` 入口的工具不会内嵌渲染。 |
| **侧边栏**  
`aux_pane` | `aux_pane` 入口 | 当 agent 完成工具调用后，从 **在侧边窗格中打开**、从 **概览** > **插件**、侧边栏 **`+`** 菜单，或 **更多操作**（`⋯`）> **插件** 打开在会话旁。每个 `(server, tool)` 一个标签页。手动启动传入 `{}`；重复的 agent 调用会就地更新已打开的标签页。 |
| **全页面**  
`global` | `global` 入口 | 从左侧边栏的 **插件** 打开全宽页面，位于任何会话之外。手动启动传入 `{}`。会话专属能力（`message`、`updateModelContext`）会被省略。 |
| **文件查看器**  
`file` | `file` 入口 | 替换匹配所声明扩展名的文件的内置查看器。使用插件的 `logo` 作为标签图标，无论 `visibility` 如何都对模型隐藏，并接收 `{"file": {"name", "resourceUri"}}`。 |
| **Antigravity CLI**  
`agy` | `mcp_config.json` | 通过 `/mcp` 连接到 `<plugin>_<server>`，不渲染 iframe。忽略 `_meta.ui.visibility`（向模型暴露所有列出的工具，包括 `visibility: ["app"]` 辅助工具和 `file` 入口工具），并直接读取纯文本 `content`。 |

对于由实时 MCP 服务器支持的可复用工具或插件 UI、侧边栏视图或自定义文件查看器，使用 **MCP Apps**。对于为单个会话即时生成的一次性图表、图形或原型，使用 [`/generative_ui`](https://antigravity.google/docs/commands/generative-ui)。

## 入门

Antigravity App 包含内置的 [`/mcp-app-development`](https://antigravity.google/docs/commands/mcp-app-development) 命令。让 agent 直接在你的工作区搭建一个入门 MCP App 插件：

```prompt
/mcp-app-development Build an MCP App plugin for Antigravity that tracks release checklist items inline in chat and in a side panel board using @modelcontextprotocol/ext-apps.
```

要通过手动方式构建 MCP App，请执行以下操作：

1.  遵循 [MCP Apps 规范](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx)和 [`@modelcontextprotocol/ext-apps` API 参考](https://apps.extensions.modelcontextprotocol.io/api/)打包单个文件的 `ui://` HTML 资源（`text/html;profile=mcp-app`），并从 `_meta.ui.resourceUri` 链接它。
2.  将你的服务器打包进一个[插件](https://antigravity.google/docs/build-plugins)，在插件根目录放置 `mcp_config.json`（本地 `stdio` 服务器使用 `${PLUGIN_ROOT}` 和 `${PLUGIN_DATA}`，或远程 Streamable HTTP 服务器使用 `serverUrl`）。
3.  使用 `agy plugin validate <path> --strict` 和 `agy plugin install <path>` 在本地校验并安装。

## Antigravity 扩展

在 MCP `initialize` 期间，Antigravity App 会声明 `com.google.antigravity/ui`（`{"entrypoints": ["aux_pane", "global", "file"]}`），与 `io.modelcontextprotocol/ui` 并列。

### 入口

在同时声明了有效 `ui://` `resourceUri` 的工具上添加 `_meta["com.google.antigravity/ui"].entrypoints`，以在会话内嵌流之外打开视图。将 `file` 入口放在单独的独立工具上：任何带 `file` 入口的工具都会无条件对模型隐藏，并接收 `{"file": {"name", "resourceUri"}}` 而不是 `{}`：

```json
// Tool 1: model-callable side panel + full-page view
{
  "_meta": {
    "ui": { "resourceUri": "ui://acme-cloud/deployments.html" },
    "com.google.antigravity/ui": {
      "entrypoints": [
        { "type": "aux_pane", "title": "Acme Deployments" },
        { "type": "global", "title": "Acme Deployments" }
      ]
    }
  }
}

// Tool 2: separate host-invoked custom file viewer
{
  "_meta": {
    "ui": { "resourceUri": "ui://acme-cloud/topology-viewer.html" },
    "com.google.antigravity/ui": {
      "entrypoints": [
        { "type": "file", "title": "Acme Topology Viewer", "extensions": [".acmetopo", ".jsonc"] }
      ]
    }
  }
}
```

| 类型 | 额外字段 | 宿主行为 |
| --- | --- | --- |
| `aux_pane` | `title`（可选 `string`） | 当被 agent 调用时，自动在活跃会话旁打开；手动菜单启动传入 `{}`。不内嵌渲染。每个 `(server, tool)` 一个标签页。 |
| `global` | `title`（可选 `string`） | 从左侧边栏的 **插件** 以 `{}` 打开全宽页面。不内嵌渲染。 |
| `file` | `title`（可选 `string`）  
`extensions`（**必填** `string[]`） | 无论 `visibility` 如何都始终对模型隐藏。扩展名会规范为小写并带前导点。第一个声明某个扩展名的已启用服务器生效。 |

### 自定义文件查看器和编辑器

当用户打开匹配某个 `file` 入口扩展名的文件时，Antigravity 会使用每个视图不透明的 URI（`{"file": {"name": "bracket.stl", "resourceUri": "antigravity-file://<uuid>/bracket.stl"}}`）调用该工具，而不暴露原始文件系统路径：

*   **读取**：从 iframe 针对该确切的 `resourceUri` 发送 `resources/read`。Antigravity 直接应答（不调用你的 MCP 服务器），返回 base64 `blob`（`application/octet-stream`，最大 **10 MiB**）。
*   **写入（仅本地文件）**：在启用保存控件之前检查 `hostContext["com.google.antigravity/resources"]?.write`。存在时，发送 `com.google.antigravity/resources/write`，载荷为 `{ uri, text }`（UTF-8）或 `{ uri, blob }`（base64），上限 **10 MiB**。

### 其他宿主操作

*   **在侧边栏中打开文件**：以方法 `com.google.antigravity/toggle-aux-pane` 和参数 `{ "tabType": "fileView", "uri": "file:///path/to/file" }` 调用 `app.request()`。在不支持此扩展的宿主上处理 JSON-RPC `-32601`。
*   **启动后台会话**：在 `ui/message`（`app.sendMessage()`）中传入 `_meta: { "com.google.antigravity/message": { "target": "new" } }`，以在同一项目中启动新会话，而不是发布到当前线程。

## Antigravity 宿主限制与说明

| 限制 | 值 | 说明 |
| --- | --- | --- |
| **HTML 和文件大小** | `10 MiB` | 适用于 `ui://` HTML 文档以及 `antigravity-file://` 读和写。 |
| **持久化的工具结果** | `1 MiB` | 存储在轨迹步骤上的 `CallToolResult` 载荷；通过仅应用可见的工具加载更大的数据集。 |
| **并发 `tools/call`** | 每个视图 `4` 个 | 严格限定在视图所属的 MCP 服务器；进行中的调用在关闭时中止。 |
| **隐藏的后台帧** | `5`（LRU） | 隐藏的 `aux_pane` 和 `global` 帧保留在内存中挂载，直至达到 5 帧上限。 |
| **内嵌卡片高度** | `150 px` 回退  
`800 px` 最大 | 如果在 `100 ms` 内没有收到 `size-changed`，则回退到 `150 px`；更高的视图内部滚动。 |
| **拆除** | 无通知 | Antigravity 在关闭时不发送 `ui/resource-teardown`；请及时持久化编辑。 |
| **隔离与 CSP** | 默认拒绝 | 隔离的 iframe，无持久浏览器存储。仅在资源 `_meta.ui.csp` 中允许裸源，并优先使用 `tools/call` 而不是 `connectDomains`。 |

### 在本地插件上迭代

Antigravity 将插件服务器命名为 `<plugin-name>_<server-key>`，并仅当 `"command": "node"` 时回退到其捆绑的 Node.js 运行时。侧边栏、全页面和文件查看器视图每次打开时都会重新获取 `ui://` 资源，因此 HTML 编辑在关闭并重新打开视图时生效。内嵌视图在重新挂载之间复用缓存副本约 30 秒。编辑本地 `stdio` 服务器代码后，从 **自定义** > **已安装** > 选择插件 > **MCP** > **更多操作**（`⋮`）> **重启** 重启服务器。

## 后续步骤

*   **[MCP Apps 概览](https://modelcontextprotocol.io/extensions/apps/overview)**：modelcontextprotocol.io 上的概念、架构和宿主指南。
*   **[MCP Apps 规范](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/2026-01-26/apps.mdx)**：完整的 `io.modelcontextprotocol/ui` 协议规范。
*   **[`@modelcontextprotocol/ext-apps` API 参考](https://apps.extensions.modelcontextprotocol.io/api/)**：客户端和服务器 SDK 文档。
*   **[Model Context Protocol (MCP)](https://antigravity.google/docs/mcp)**：在 Antigravity 中连接和配置本地 `stdio` 与远程 Streamable HTTP MCP 服务器。
*   **[构建插件](https://antigravity.google/docs/build-plugins)**：打包 `plugin.json`、`mcp_config.json` 和技能，并发布到 Marketplace。
*   **[侧边栏与 Overview 面板](https://antigravity.google/docs/side-panel)**：使用侧边栏标签页和 **插件** 菜单。
*   **[生成式 UI（`/generative_ui`）](https://antigravity.google/docs/commands/generative-ui)**：无需 MCP 服务器即可构建一次性交互式 HTML 产物。
