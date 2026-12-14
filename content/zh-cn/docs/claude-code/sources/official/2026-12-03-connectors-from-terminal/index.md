---
title: "从终端添加 connector（claude mcp add --web）"
linkTitle: "从终端添加 connector"
date: 2026-12-03
originalTitle: "Add connectors from your terminal"
sourceUrl: "https://claude.com/changelog/add-connectors-from-your-terminal"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [扩展机制, 功能更新]
products: [claude-code]
dateNote: "date 取页面标注的发布日期。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页面导航、产品与部门标签、页尾「Earlier updates」列表。原文存为 original.md，头图已下载到 images/。

**内容摘要**：付费计划用户可在 Claude Code 终端运行 `claude mcp add --web`，填入名称和远程 MCP 服务器的 `https://` 地址，把服务器加到 claude.ai 账户作为 connector。connector 存在账户上，Claude Code 的配置保持不变，claude.ai 和 Claude Code 都能使用。Claude Code 通常会打开 claude.ai 或打印链接，让用户在浏览器里完成。`--web` 面向以 claude.ai 登录的 Pro、Max、Ultra、Team、Enterprise 计划，需符合所列设置；Team 和 Enterprise 只能连接组织已添加的服务器，Owner 可以另行添加。

**保留理由**：记录 MCP 服务器以账户级 connector 形式从终端添加的做法、计划限制与组织边界，是 MCP 与账户配置结合的一手说明。
