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
translation: 已翻译
collectedAt: 2026-12-16
tags: [协作流程, 安全, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：除环境中的仓库（单个、多个或仓库依赖）外，Cloud Agent 和 Projects 可在工作过程中申请访问其他仓库和环境。仓库在用户有推送权限时自动允许；环境在用户可使用且已在 Cloud Agents dashboard 命名时自动允许；自托管机器和池需在 agent 聊天中获得批准，除非团队在设置中开启 **Automatically allow agents to use self-hosted machines**。授权覆盖整个 Cloud Agent 或 Project，包括之后启动的 agent，并持续到手动移除；可在 Agents Window 聊天输入旁的 **Run on** 菜单查看或移除。原文的安全提示指出访问即同意，因此可到达用户能推送的任意仓库，且在其他仓库启动的 agent 会运行那个仓库自己的 hooks，并携带机器的 git 凭证和环境的 secrets。

**保留理由**：记录跨仓库和环境访问的自动批准条件、授权范围与撤销入口，以及随之带来的 hooks 和凭证边界。

---

访问其他仓库

工作常常跨越不止一个仓库。Cloud Agent 和 Projects 可以在工作时获得所需的仓库和环境访问权限，因此对 Web 应用及其调用的 API 的改动可以在同一项工作中完成，而无需你先设置新环境。

每个 cloud agent 从它环境中的仓库开始：一个仓库、[多个仓库](https://docs.grok.com/build/agents-window/cloud-agent/setup#multi-repo-environments)或[仓库依赖](https://docs.grok.com/build/agents-window/cloud-agent/setup#repository-dependencies)。Cloud Agents 和 [Projects](https://docs.grok.com/build/agents-window/agent/projects)可以在工作时获得超出这些的访问权限。

## 工作方式

当 Cloud Agent 或 Project 需要另一个仓库或环境时，它首先申请访问。

* **仓库**：当你可以向它们推送时自动允许。
* **环境**：当你可以使用它们，并且它们在 [Cloud Agents dashboard](https://grok.com/dashboard/cloud-agents)中有名称时自动允许。
* **[自托管](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted)机器和池**：需要在智能体聊天中获得你的批准，除非你的团队在[设置](https://docs.grok.com/build/agents-window/cloud-agent/settings#security-settings)中开启 **Automatically allow agents to use self-hosted machines**。

授权覆盖整个 Cloud Agent 或 Project，包括它之后启动的智能体，并持续到你移除为止。获得授权后，它可以在该仓库上启动智能体、在使用该环境密钥和网络设置的该环境中启动，或在该机器上启动。

要查看或移除授权，打开 [Agents Window](https://docs.grok.com/build/agents-window/agent/agents-window)中聊天输入旁的 **Run on** 菜单。

**示例。** `acme/web` 中的 Cloud Agent 或 Project 需要在 `acme/api` 中新增一个端点。它获得对 `acme/api` 的访问权，然后在那里启动一个智能体来添加该端点。

## 安全

* **访问即同意。** 仓库和环境会自动允许，因此 Cloud Agent 或 Project 可以到达任何你可以推送的仓库。请给它们来自可信来源的任务。
* **仓库运行自己的 hooks。** 在另一个仓库上启动的智能体会运行那个仓库的 [hooks](https://docs.grok.com/build/agents-window/hooks#cloud-agent-support)，并携带机器的 git 凭据和环境的密钥。

## 相关页面

* [云环境设置](https://docs.grok.com/build/agents-window/cloud-agent/setup)
* [Projects](https://docs.grok.com/build/agents-window/agent/projects)
* [自托管机器](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted)
