---
title: "文档：使用 mods API"
linkTitle: "mods API"
date: 2026-12-16
originalTitle: "Use the mods API"
sourceUrl: "https://code.claude.com/docs/en/plugins/mods/api"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：mods API 是 mod 用来执行操作的方法集合，每个 hook 都以 `$` 作为第一个参数接收，方法按 `$.ui`、`$.fs` 等命名空间分组。mod 可在 `session.start` hook 中注册用户命令（`$.command.register`）和给 Claude 调用的工具（`$.tool.register`），工具对外的全名为 `mcp__` 加插件名再加注册名。`$.model.complete` 和 `$.model.fork` 可调用模型，其中 `$.model.complete` 支持 prompt caching：数组块写法需 Claude Code v2.1.292 或更高，缓存 TTL 默认 5 分钟（设置 `subagentPromptCacheTtl` 为 `1h` 可延长到一小时），每次请求最多 4 个缓存断点。后台工作可用 `$.clock.every` 和 `$.clock.after` 定时，`$.prompt.submit` 可从后台任务发起新轮次。文件、进程和网络通过 `$.fs`、`$.process`、`$.http`、`$.store`、`$.env`、`$.settings`、`$.session`、`$.mcp`、`$.wasm` 访问，权限与运行 Claude Code 的用户相同；`$.process.run` 默认超时 30 秒，`$.http.fetch` 最多跟随 5 次重定向，`$.wasm.compile` 可编译最大 64 MiB 的文件。

**保留理由**：系统列出了 mod 可调用的全部 API 命名空间、命令与工具注册方式、模型调用与缓存限制、后台定时任务，以及文件、进程、网络和设置读取的权限与规则。
