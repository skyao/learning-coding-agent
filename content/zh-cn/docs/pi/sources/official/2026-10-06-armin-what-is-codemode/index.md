---
title: "什么是 Codemode"
linkTitle: "Codemode 是什么"
date: 2026-10-06
originalTitle: "What is Codemode"
sourceUrl: "https://lucumr.pocoo.org/2026/10/6/codemode/"
author: "Armin Ronacher"
publisher: "lucumr.pocoo.org（Armin Ronacher 个人博客）"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 扩展机制]
products: [pi]
dateNote: "date 取文章地址中的日期。"
---

{{< source-info >}}

**收录说明**：直接下载作者博客提供的 Markdown 版本（文章地址加 `.md`）；唯一的一级标题改为普通文本，正文中的相对链接改为绝对地址，保留代码示例、折叠块和文末链接引用定义。原文存为 original.md。待翻译。

**内容摘要**：Armin Ronacher 回顾自己此前主张不要把自定义工具或 MCP 服务器加载进上下文、而应多用脚本（《Code Is All You Need》《MCP needs code》），并说明 Pi 1.0 通过 Codemode 加入了 MCP 支持。文章区分运行 harness 的「大脑」和执行 bash/工具的「手」（Pi 称之为 execution environment），指出两者运行在不同文件系统且信任级别不同，例如 Gondolin 沙箱只隔离 bash 而不隔离 harness；Codemode 运行在 harness 侧的独立沙箱中，在 Pi 里是 QuickJS + WASM，无网络、无文件系统、无计时器且内存受限，只能通过调用工具接触外部，名称来自 Cloudflare。Codemode 让模型在 LLM 上下文之外组合工具调用、并发执行，并可通过 `store()` 把状态存入会话转录（保存在 harness 宿主机而非沙箱），Pi 还通过它暴露图像生成、Jev 等分类器模型以及 MCP 工具，默认只在启用 MCP 时开启。文章指出当前 MCP 采用 Codemode 的问题：在 MCP 服务器内再嵌 Codemode 造成双层 JSON 转义且内层代码不能调用外层工具；并希望 MCP 提供结构化内容（`outputSchema`）、一致的结果、大二进制数据支持和可组合的工具搜索。结尾认为 Codemode 的持久性较难（或可借鉴持久工作流引擎的快照，或考虑 Starlark），图像、二进制数据和小模型支持仍有待完善。

**保留理由**：作者本人对 Codemode 设计动机、harness 与 execution environment 边界、Pi 中 QuickJS+WASM 沙箱限制的一手阐述，补充了官方文档未展开的「为什么」，并记录了对 MCP 生态的批评与改进建议。
