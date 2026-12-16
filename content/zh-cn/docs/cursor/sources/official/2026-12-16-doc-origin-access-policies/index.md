---
title: "Origin 自定义访问策略"
linkTitle: "自定义访问策略"
date: 2026-12-16
originalTitle: "Custom access policies"
sourceUrl: "https://docs.grok.com/build/agents-window/origin/access-policies"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：自定义访问策略是团队代码库上的一组命名权限，用于在内置的 Read、Write、Admin 策略之外精确授予权限，目前处于 Preview 阶段。策略分为代码库策略（在代码库上授予，可包含仓库权限和创建仓库、安装应用等代码库权限）和仓库策略（在单个仓库上授予，只包含仓库权限）。该功能仅适用于团队代码库，个人代码库不支持；由拥有内置 Codebase Admin 策略的代码库管理员创建，入口分别在 Grok Dashboard 的 Codebase → Access 和 Origin 网页仓库的 Settings → Access。创建后的策略在授权选择器中以名称后加 (Custom) 显示。

**保留理由**：说明自定义访问策略的两种类型、适用对象、管理员权限要求及配置入口。

---

自定义访问策略（Custom access policies）

> [!NOTE]
>
> Origin 目前处于早期 beta 阶段。你可以创建仓库、用 git 推送和拉取、从 GitHub 镜像、浏览和搜索代码、打开和合并 pull request，并与你的 Grok Build 团队共享。

> [!NOTE]
> Preview
>
> 自定义访问策略处于预览阶段，在正式发布前可能会发生变化。

自定义访问策略（custom access policy）是你为团队代码库定义的一组命名权限。当内置策略（如 Read、Write 和 Admin）给某人或某个组的访问权限多于或少于其需要时，使用自定义访问策略。

## 策略类型

* **代码库策略（Codebase policies）。** 你在代码库上授予代码库策略。它可以包含仓库权限和代码库权限，例如创建仓库或安装应用。
* **仓库策略（Repository policies）。** 你在单个仓库上授予仓库策略。它只包含仓库权限。

## 谁可以使用自定义策略

自定义访问策略适用于团队代码库。个人代码库没有该功能。

代码库管理员创建自定义策略。代码库管理员是拥有内置 **Codebase Admin** 策略的任何人。

## 在哪里找到它们

* **代码库策略。** 在 [Grok Dashboard](https://grok.com/dashboard) 中选择 **Codebase**，然后选择 **Access**。策略列在 **Who Has Access** 下方的 **Codebase Policies** 中。
* **仓库策略。** 在 [Origin on the web](https://cursor.com/codebase) 中打开一个仓库，选择 **Settings**，然后选择 **Access**。策略列在 **Repo Access** 下方的 **Access Policies** 中。

每个列表先显示内置策略，然后显示带有 **Custom** 标记的自定义策略。选择某个策略即可查看其权限。

## 创建策略

代码库管理员在两个列表中都会看到 **New** 按钮。点击它，为策略命名，并选择其权限。

策略创建后，在你授予访问权限时会出现在策略选择器中，名称后带有 **(Custom)**。

## 相关

* [Settings](https://docs.grok.com/build/agents-window/origin/settings) —— 仓库和代码库设置，包括访问控制
* [Origin](https://docs.grok.com/build/agents-window/origin) —— 概览、访问和隐私
