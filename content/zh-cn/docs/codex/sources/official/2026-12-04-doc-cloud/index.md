---
title: "Codex 文档：Codex Cloud"
linkTitle: "Codex Cloud"
date: 2026-12-04
originalTitle: "Codex Cloud"
sourceUrl: "https://learn.chatgpt.com/docs/cloud"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [产品形态, 运行环境]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Codex Cloud 让用户把编码任务交给云端处理，从排查 bug 到构建功能，并可在网页、移动端或桌面应用中查看变更并继续。每个任务有自己的工作区，电脑休眠时仍可继续运行；默认环境可用时无需选择仓库，也可让 Codex 检出用户通过 GitHub 或 GitLab 账号可访问的仓库。入门步骤是登录 ChatGPT、选择 Work in > Cloud、选择环境、发送第一个任务，并可创建并发布可复用环境。页面还链接到互联网访问配置、环境变量与 network secrets、saved state 以及 Slack 用法，并提到可从 CLI 启动云端任务。

**保留理由**：Codex Cloud 当前的入口页，说明云端形态的使用流程和适用场景，并与各配置页相互链接。

---

Codex Cloud

## 在云端运行编码任务

把编码任务交给 Codex 在云端处理，从排查 bug 到构建功能。在 web、移动端或桌面应用中审阅改动并继续。

> 插图：一个已发布的环境与一个新任务 composer 并排显示，后者选中了同一个环境

### 从这里开始

- [开始使用](#getting-started)

### 为什么使用 Codex Cloud

- **有仓库或没有仓库都能开始：**如果默认环境可用，你可以不选择仓库就开始。你也可以让 Codex 检出它通过你连接的 GitHub 或 GitLab 账号可访问的任何仓库。
- **让工作持续进行：**每个任务有自己的工作区，并且可以在你的电脑休眠时继续工作。
- **审阅工作成果：**查看改动的文件、检查结果、请求后续修改，并在准备好时提交或开一个 pull request。

## 开始使用

**开始使用 Codex Cloud。**

选择在哪里运行你的第一个任务。如果你希望以后的任务沿用相同的仓库和工具，可以创建并发布一个可复用的环境。

### 1. 选择 Cloud

登录 ChatGPT。在 web 或桌面应用中，开始一个对话并选择 Work in > Cloud。在移动端，打开 Codex。

### 2. 选择一个环境

如果你看到默认环境，选择它即可在不选仓库的情况下开始。要使用别人已经准备好的设置，选择一个已发布的环境。在 Enterprise 工作区中，选择一个你有权限访问的已发布环境。

### 3. 发送你的第一个任务

试一个不需要仓库的任务，例如「写一个按内容找出重复文件的 Python 脚本。在示例文件上测试它。」审阅脚本和测试结果，然后在同一个对话中提出任何修改。

### 后续步骤

- [创建并发布可复用的环境](https://learn.chatgpt.com/docs/environments/cloud-environments#create-and-publish-an-environment)
- [配置互联网访问](https://learn.chatgpt.com/docs/environments/cloud-environments#connect-to-services)
- [设置环境变量与 network secrets](https://learn.chatgpt.com/docs/environments/cloud-environments#configure-environment-variables-and-network-secrets)
- [了解保存的状态](https://learn.chatgpt.com/docs/environments/cloud-environments#reuse-and-update-saved-state)
- [在 Slack 中使用 ChatGPT](https://learn.chatgpt.com/docs/third-party/slack)

## 看看 Codex Cloud 能做什么

借助项目工具和服务访问权限运行编码任务，然后审阅结果。

- [准备好你的开发工作流](https://learn.chatgpt.com/docs/environments/cloud-environments#create-and-publish-an-environment)：让 Codex 检查你的仓库并准备其依赖和工具。发布前审阅这些检查。
- [复用你的项目设置](https://learn.chatgpt.com/docs/environments/cloud-environments#reuse-and-update-saved-state)：在不同任务间复用你的仓库、依赖和工具。每个任务有自己的工作区。项目变化时更新这套设置。
- [连接你的工具和服务](https://learn.chatgpt.com/docs/environments/cloud-environments#connect-to-services)：让 Codex 访问你的项目所需的包注册表、API 和私有服务。在环境设置中配置网络访问并提供凭据。

## 在这些情况下使用 Codex Cloud……

- [工作需要远程运行](https://learn.chatgpt.com/docs/environments/cloud-environments)：给 Codex 一个配备所需仓库和工具的云端环境。
- [多个任务需要相同的设置](https://learn.chatgpt.com/docs/environments/cloud-environments)：从已发布的环境启动任务，同时让每个任务的工作状态相互独立。
- [你的工作流需要服务凭据](https://learn.chatgpt.com/docs/environments/cloud-environments#connect-to-services)：对允许的 HTTPS 服务使用 network secrets，并限制环境的网络目标。
- [从 CLI 发起云端工作](https://learn.chatgpt.com/docs/developer-commands?surface=cli#cli-codex-cloud)：从终端启动任务，或列出最近的云端对话并查看其状态。
