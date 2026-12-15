---
title: "Codex 文档：Model Context Protocol（MCP）"
linkTitle: "MCP"
date: 2026-12-04
originalTitle: "Model Context Protocol"
sourceUrl: "https://learn.chatgpt.com/docs/extend/mcp"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [codex]
updatedAt: "2026-12-15"
dateNote: "文档页不标发布日期，date 取收集日期。2026-12-15 发现原文更新：把 ChatGPT Work 改为 ChatGPT（Work task、Work 中的提示词与插件使用说明），并将 MCP 示例图链接改回已存档的本地图片；旧译文由 git 保留。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。示意图下载到 images/。待翻译。

**内容摘要**：页面分两条路径：用 Plugin Creator 与 Sites 构建封装 MCP 连接的插件（示例为 Support Ticket Lookup，含创建、连接、发布安装、使用四步，并给出 GPT 自定义 action 的迁移步骤），以及把现有 MCP 服务器接入各端。ChatGPT 桌面应用、Codex CLI 和 IDE 扩展共享同一份 MCP 配置，支持 STDIO 与 Streamable HTTP 服务器，认证含 bearer token、OAuth（含 CIMD 与 DCR）和 ChatGPT 会话认证，并读取服务器的 `instructions` 字段。配置在 `~/.codex/config.toml` 或项目级 `.codex/config.toml` 的 `[mcp_servers.<server-name>]` 表中，列出 `startup_timeout_sec`（默认 10）、`tool_timeout_sec`（默认 60）、工具白名单黑名单、审批模式等选项，以及 OAuth 预注册客户端与回调 URL 的选择规则；另有 `codex mcp add`、`codex mcp login` 等命令和常用 MCP 服务器清单。

**保留理由**：MCP 配置项、OAuth 回调规则与企业插件构建路径的完整官方参考，覆盖了其他篇只是顺带提到的 MCP 细节。
