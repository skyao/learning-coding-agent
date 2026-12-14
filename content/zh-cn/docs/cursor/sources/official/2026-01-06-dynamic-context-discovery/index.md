---
title: "动态上下文发现"
linkTitle: "动态上下文发现"
date: 2026-01-06
originalTitle: "Dynamic context discovery"
sourceUrl: "https://cursor.com/blog/dynamic-context-discovery"
author: "Jediah Katz"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [上下文工程, Agent 循环]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取，删去导航、作者头像与阅读时长行；图片下载到 images/。

**内容摘要**：文章介绍 Cursor 采用的「动态上下文发现」（dynamic context discovery）模式——与总是随提示附上的静态上下文相对，只在需要时把相关上下文拉进窗口。文中列出五处用法：把长工具响应写成文件让 agent 自行读取、摘要时把聊天历史作为文件引用、支持 Agent Skills 开放标准、只按需加载 MCP 工具、把集成终端会话当作文件。A/B 测试显示，在调用了 MCP 工具的运行中，该策略把 agent 总 token 减少了 46.9%（统计显著，方差随安装的 MCP 数量变化）。文章还说明 MCP 按服务器建文件夹而非扁平索引，以便按服务器成组查看工具并支持 `rg`、`jq` 过滤。作者认为文件未必是 LLM 工具的最终接口，但目前是简单、强大且更安全的选择，这些改进将在数周内向所有用户上线。

**保留理由**：Cursor 官方对动态上下文这一 harness 模式的完整拆解，含按服务器组织 MCP 工具文件的实现选择，以及 46.9% 的 A/B 实测数字；其他资料多只提到「动态上下文」概念，没有这层机制细节。
