---
title: "OpenCode Code Mode 解析：用 JavaScript 替代重复工具调用"
linkTitle: "Code Mode 解析"
date: 2026-10-17
originalTitle: "OpenCode Code Mode explained: JavaScript instead of repeated tool calls"
sourceUrl: "https://flaviocopes.com/opencode-code-mode/"
altUrls: []
author: "Flavio Copes"
publisher: "flaviocopes.com"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 安全]
products: [opencode]
updatedAt: "2026-11-04"
---

{{< source-info >}}

**收录说明**：直接下载网页后抽取正文；删去作者、更新时间与标签行。原文 2026-11-04 更新。

**内容摘要**：2026 年 10 月 17 日发布（11 月 4 日更新），讲解 OpenCode v2 中的 Code Mode。Code Mode 让智能体写一段短 JavaScript，在脚本里调用工具并处理结果再回复；文中用商品目录的 `get_product` 举例：顺序调用四次要把四条完整记录都送回模型，脚本用 `Promise.all` 批量取回后只返回库存低于 5 的商品。该能力通过 `execute` 工具暴露，解释器实现 JavaScript 的一个子集（`packages/codemode`），脚本内没有文件系统访问、import、定时器与 fetch，也不能安装包，v2 中 MCP 服务器默认包含在 tools 命名空间下。文章提醒：允许 `execute` 并不等于批准会话目录里的所有工具，内置与 MCP 工具被调用时仍各自检查权限；`Promise.all` 中一个请求失败会整体拒绝，但不会撤销已成功的调用，写操作应配幂等键或拆成发现、预览、写入三步。作者建议主要用在只读场景，发布、创建 issue 一类写入仍逐次批准。

**保留理由**：用可运行的对照示例量化 Code Mode 与逐次工具调用的差别，并列出解释器缺少哪些能力、部分失败和权限边界如何表现，这些操作性细节官方发布说明里不会展开。

---
