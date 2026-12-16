---
title: "访问其他仓库"
linkTitle: "跨仓库访问"
date: 2026-12-16
originalTitle: "Access other repositories"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/repo-access"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [协作流程, 安全, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：除环境中的仓库（单个、多个或仓库依赖）外，Cloud Agent 和 Projects 可在工作过程中申请访问其他仓库和环境。仓库在用户有推送权限时自动允许；环境在用户可使用且已在 Cloud Agents dashboard 命名时自动允许；自托管机器和池需在 agent 聊天中获得批准，除非团队在设置中开启 **Automatically allow agents to use self-hosted machines**。授权覆盖整个 Cloud Agent 或 Project，包括之后启动的 agent，并持续到手动移除；可在 Agents Window 聊天输入旁的 **Run on** 菜单查看或移除。原文的安全提示指出访问即同意，因此可到达用户能推送的任意仓库，且在其他仓库启动的 agent 会运行那个仓库自己的 hooks，并携带机器的 git 凭证和环境的 secrets。

**保留理由**：记录跨仓库和环境访问的自动批准条件、授权范围与撤销入口，以及随之带来的 hooks 和凭证边界。
