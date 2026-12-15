---
title: "Origin 代码托管"
linkTitle: "Origin 代码托管"
date: 2026-12-15
originalTitle: "Origin"
sourceUrl: "https://docs.grok.com/build/agents-window/origin"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 协作流程, 安全, 商业与规模]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Origin 是 Grok Build 的 Git 代码托管平台，目前处于早期 beta，支持创建仓库、用标准 git 克隆与推送拉取、从 GitHub 镜像仓库、浏览搜索代码、发起评审与合并拉取请求、通过 Code Tours 引导评审，以及管理仓库与 codebase 设置、安装 Origin Apps 和通过 Public API 构建私有 Origin Apps。它还可与 Bugbot 评审、自动化和云智能体连接，并提供 Origin CLI，其他编程智能体（如 Claude Code、Codex）也能用标准 git 和 Origin CLI 访问。Origin 代码存储对 Premium、Super、Ultra、Teams、Enterprise 及旧版 Start、Pro、Pro Student、Pro+、Ultra 计划开放，Free 和 Plus 不可用；隐私遵循命名空间所有者的 Privacy Mode。仓库列表中 Origin 托管仓库以 Origin 为唯一事实来源，GitHub 同步仓库则以 GitHub 为事实来源。

**保留理由**：页面给出 Origin 早期 beta 的功能范围、可用计划、启用步骤与仓库托管模型，并说明与其他编程智能体的兼容和使用入口。

---

Origin

> [!NOTE]
>
> Origin 目前以早期 beta 形式发布。你可以创建代码仓库（repo）、用 git 推送和拉取、从 GitHub 镜像、浏览和搜索代码、发起并合并拉取请求，以及与你的 Grok Build 团队共享。

Origin 是 Grok Build 的 Git 代码托管平台（git forge），用于存储和共享代码。用它来托管代码仓库、从 GitHub 同步项目，以及在浏览器中浏览团队的 Origin 代码仓库。

\[图：在 shell 中把一个项目放到 Origin 上：`origin repo create` 创建仓库，`origin repo doctor` 将检出的 origin 远程指向它，`git push -u origin main` 上传分支并将其设置为跟踪。\]

## 你可以做什么

在早期 beta 中，你可以：

* [创建 Origin 代码仓库](/build/agents-window/origin/create-repository)，包括从 Grok Build 智能体创建
* 用标准 git [克隆、推送和拉取](/build/agents-window/origin/git)
* [将 GitHub 代码仓库镜像](/build/agents-window/origin/mirror-github)到 Origin
* [发起、评审和合并拉取请求](/build/agents-window/origin/pull-requests)，并用 [Code Tours](/build/agents-window/origin/code-tours) 引导评审人逐一了解每个拉取请求
* 在[网页版 Origin](https://cursor.com/codebase) 中[浏览和搜索](/build/agents-window/origin/browse)代码
* 管理[仓库设置](/build/agents-window/origin/settings#repository-settings)和[代码库（codebase）设置](/build/agents-window/origin/settings#codebase-settings)
* 从代码库设置中安装 [Origin Apps](/build/agents-window/origin/apps)
* 创建[私有 Origin Apps](/build/agents-window/origin/apps/build-app)，通过 [Public API](/build/agents-window/api/origin) 在 Origin 上构建集成
* 用 [Bugbot](/build/agents-window/origin/agents#bugbot) 评审拉取请求
* 将[自动化与云智能体](/build/agents-window/origin/agents)连接到 Origin 代码仓库
* [安装 Origin CLI](/build/agents-window/origin/cli) 以用于终端工作流程

## 谁可以使用

Origin 代码存储适用于 Premium、Super、Ultra、Teams 和 Enterprise，以及旧版 Start、Pro、Pro Student、Pro+ 和 Ultra 计划。Free 和 Plus 不可用。

## 在其他编程智能体中使用 Origin

Origin 并不限于 Grok Build 智能体。Claude Code 和 Codex 等编程智能体可以用[标准 git](/build/agents-window/origin/git) 克隆、推送和拉取，并用 [Origin CLI](/build/agents-window/origin/cli) 发起、评审和合并拉取请求。参见[其他编程智能体](/build/agents-window/origin/agents#other-coding-agents)进行设置。

## 隐私

Origin 遵循命名空间所有者（拥有该代码仓库的团队或个人）的[隐私模式（Privacy Mode）](/build/agents-window/help/security-and-privacy/privacy)。

## 启用 Origin

在你的团队可以使用 Origin 之前，需要有人认领一个代码库名称。该代码库名称是存放你的代码仓库的命名空间，即 `https://cursor.com/codebase/{owner}/{repo}` 中的 `{owner}`。

认领之后你可以[重命名代码库](/build/agents-window/origin/settings#rename-the-codebase)；旧的仓库链接和克隆会继续重定向，旧名称也会为它保留。

* 任何团队成员都可以认领代码库名称：打开[网页版 Origin](https://cursor.com/codebase)，选择 **Get Started**，然后按设置流程操作
* 管理员可以随时在仪表板中为团队禁用 Origin
* 使用旧版隐私模式的团队无法启用 Origin，因此如果你需要访问权限，请先切换到[隐私模式](/build/agents-window/help/security-and-privacy/privacy#how-do-i-enable-privacy-mode)

一旦代码库名称被认领，管理员可以从[代码库设置](/build/agents-window/origin/settings#permissions)中创建代码仓库并向团队其余成员授予仓库访问权限。

## 代码仓库列表

启用 Origin 后，你团队的代码仓库会出现在[网页版 Origin](https://cursor.com/codebase) 中。

* 用 **Find repo...** 搜索
* 用 **New** 创建代码仓库，或用 **Sync from GitHub** 从 GitHub 引入一个
* 打开代码仓库以浏览代码、拉取请求和设置

仓库图标显示每个代码仓库的托管方式：Origin 托管的仓库，以及从 GitHub 同步的仓库。对于 Origin 托管的仓库，Origin 是唯一事实来源（source of truth）。对于[同步的仓库](/build/agents-window/origin/mirror-github)，GitHub 仍是唯一事实来源，Origin 只是镜像。

## 后续步骤

* [安装 Origin CLI](/build/agents-window/origin/cli)
* [创建代码仓库](/build/agents-window/origin/create-repository)
* [镜像 GitHub 代码仓库](/build/agents-window/origin/mirror-github)
* [拉取请求](/build/agents-window/origin/pull-requests)
* [浏览与搜索](/build/agents-window/origin/browse)
* [仓库设置](/build/agents-window/origin/settings#repository-settings)
* [代码库设置](/build/agents-window/origin/settings#codebase-settings)
* [智能体与自动化](/build/agents-window/origin/agents)
