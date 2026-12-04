---
title: "Codex 文档：Codex CLI"
linkTitle: "Codex CLI"
date: 2026-12-04
originalTitle: "Codex CLI"
sourceUrl: "https://learn.chatgpt.com/docs/codex/cli"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-04
tags: [产品形态, 运行环境]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：Codex CLI 让用户在终端里检查代码、修改并运行命令，并通过 `codex exec` 接入脚本与 CI。安装方式包括 macOS/Linux 与 Windows 的独立安装脚本、`npm install -g @openai/codex` 和 `brew install --cask codex`；首次运行 `codex` 后可选择 Sign in with ChatGPT 登录。页面列出的 CLI 功能有 `codex resume` 恢复会话、`codex --image` 传入图片、subagents、`codex --search` 实时网络搜索、`codex cloud` 移交云端任务、`codex mcp` 连接 MCP 服务器以及 `/permissions` 设置权限边界。建议在任务前后创建 Git checkpoint 以便回退。

**保留理由**：Codex CLI 形态的入口页，给出官方安装命令和 CLI 能力清单，说明 CLI 与云端、MCP、subagents 的关系。
