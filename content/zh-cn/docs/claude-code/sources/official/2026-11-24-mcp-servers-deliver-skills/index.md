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
translation: 已翻译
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

MCP 服务器现在可以在提供工具的同时分发技能（skills），该功能处于 beta。

通过 MCP 分发技能（Skills over MCP）在 Claude 中以及 Claude Code v2.1.331 及以上版本的终端和桌面应用的 Code 标签页中处于 beta，并在 Pro、Max 和 Ultra 套餐上默认开启。该功能也正在 VS Code 扩展中逐步推出。Enterprise 套餐的网页版尚未提供，桌面应用也不支持来自连接器（connectors）的技能。

对于使用 `/login` 登录的 Team 和 Enterprise 成员，通过 MCP 分发技能默认关闭，直到所有者（Owner）打开两个开关：管理员设置中 Connectors 下的通过 MCP 分发技能开关，以及现有的技能开关。

在 Claude Code 的 auto 模式（默认模式）和 bypass 模式下，技能可以无需询问直接加载，即使内容发生变化也是如此，除非有 ask 规则或连接器的 Ask 设置适用。在其他模式下，服务器提供的技能在首次加载前需要批准，出现新版本时也需要再次批准。

服务器可以随时更改其技能，而技能可以指示 Claude 运行代码，因此请只使用你信任的服务器。

通过 MCP 分发技能开关仅适用于你所在组织的连接器，不涵盖成员直接在 Claude Code 中添加的 MCP 服务器。在 Team 和 Enterprise 套餐上，只有托管设置（managed settings）为使用 `/login` 登录的成员开启该功能后，来自这些服务器的技能才可用。

在 beta 期间，部分组织无法使用通过 MCP 分发技能，包括受 HIPAA、零数据保留（zero data retention）或 FERPA 约束的组织。来自连接器的技能也并非对所有组织可用，包括使用客户管理密钥（customer-managed keys）的组织。

在 beta 期间，通过云平台、claude.ai/code 或 SDK 使用的 Claude Code 也不提供该功能。它在 HIPAA 会话中不可用，也不支持 Claude Opus 4.7、Claude Sonnet 4.6 或更早的模型。
