---
title: "MCP 服务器可直接分发 Skills"
linkTitle: "MCP 服务器分发 Skills"
date: 2026-11-24
originalTitle: "MCP servers now deliver skills"
sourceUrl: "https://claude.com/changelog/mcp-servers-now-deliver-skills"
author: "未署名"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 安全, 功能更新]
products: [claude-code]
dateNote: "date 取页面标注的发布日期。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页面导航、产品与部门标签、页尾“Earlier updates”列表。原文存为 original.md。

**内容摘要**：MCP 服务器现在可以随工具一起提供 skills，该功能处于 beta，在 Claude Code v2.1.331 及以上版本的终端与桌面 Code 标签页、Pro/Max/Ultra 套餐默认开启，并正在 VS Code 扩展推出。使用 `/login` 登录的 Team 和 Enterprise 成员需由 Owner 打开 Connectors 下的 Skills over MCP 开关和已有 Skills 开关；Enterprise 网页版、云平台、claude.ai/code、SDK 及部分模型和敏感配置在 beta 期间暂不可用。auto 模式和 bypass 模式下 skill 可无需询问加载（内容变更后亦然），其他模式下首次加载和新版本需批准；ask 规则或 connector 的 Ask 设置仍可拦截，应只连接可信服务器，因为服务器可随时更改 skills 且 skill 可指示运行代码。

**保留理由**：详细列出 Skills over MCP 的版本、套餐、审批方式与例外范围，补充了扩展机制与权限模型的官方细节。

---
