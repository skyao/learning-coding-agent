---
title: "Android Studio 集成"
linkTitle: "Android Studio"
date: 2026-12-16
originalTitle: "Android Studio"
sourceUrl: "https://antigravity.google/docs/ide/extensions/android-studio/"
altUrls: ["https://antigravity.google/docs/ide/extensions/android-studio.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：说明在 Android Studio 中可从 ACP Registry 直接使用 Antigravity。前提是 Android Studio 版本支持 Bring Your Own Agent（ACP），以及账号拥有任意 Antigravity 计划（含免费层）或 Gemini Enterprise。安装时打开 Agent 工具窗口，在顶部选择 Google Antigravity 并按提示登录，也可在 Settings > Tools > AI > Agents 的 Marketplace 标签页管理。从早期 ACP 扩展升级后改为运行在 Antigravity CLI ACP server（`agy acp`）上，重新登录后旧对话会自动导入。权限沿用 Antigravity CLI 权限模型，agent 内置工具不使用 `.aiexclude` 文件，需改用权限规则限制文件访问。

**保留理由**：记录 Android Studio 中通过 ACP 安装和升级 Antigravity 的具体步骤，以及 `.aiexclude` 在内置工具中不生效的限制。

---

Android Studio

在 **Android Studio** 中，Antigravity 可直接从 [ACP Registry](https://agentclientprotocol.com/get-started/registry) 获取。

---

## 前提条件

安装 agent 前，请确保满足以下前提条件：

*   **Android Studio**：支持 [Bring Your Own Agent](https://developer.android.com/studio/releases#bring-your-own-agent)（ACP）的 Android Studio 发行版。
*   **Antigravity 授权**：拥有任意 Antigravity 套餐（包括免费层）或 **Gemini Enterprise** 的 Google 账号。

---

## 安装与设置

要启动会话：

1.  打开 **Agent** 工具窗口。
2.  点击面板顶部的 agent 选择器，选择 **Google Antigravity**。如果尚未安装，Android Studio 会为你安装。
3.  按提示登录。
4.  输入提示。模型和思考级别选择器会出现在提示框下方。

你也可以在 **Settings > Tools > AI > Agents** 的 **Marketplace** 标签页中安装和管理 agent。了解更多，请参阅 Android Studio 文档中的 [Bring Your Own Agent](https://developer.android.com/studio/releases#bring-your-own-agent)。

提示

**从较早的 ACP 扩展发行版升级？** Android Studio 现在运行在 Antigravity CLI ACP server（`agy acp`）上。更新后按提示登录一次；重新打开现有对话时会自动导入。

---

## 权限与文件访问

Android Studio 中的 Antigravity 使用 Antigravity CLI 权限模型来控制 agent 可以访问哪些文件、目录和工具。

要配置允许/拒绝规则或限制对敏感文件的访问，请参阅 [Permissions](https://antigravity.google/docs/permissions?tab=cli)。

提示

Antigravity agent 的内置工具不使用 `.aiexclude` 文件。请改用 [Antigravity 权限规则](https://antigravity.google/docs/permissions?tab=cli) 限制文件访问。

---

## 后续步骤

*   **[Agent Client Protocol（ACP）](https://antigravity.google/docs/ide/extensions/acp)**：了解 ACP 会话、钩子、标志、自定义 `agy acp` 设置和故障排查。
*   **[Hooks](https://antigravity.google/docs/hooks?tab=cli)**：在工具调用、模型调用和轮次之前或之后运行自定义脚本。
*   **[Gemini Enterprise](https://antigravity.google/docs/enterprise)**：配置企业登录、许可证选择和治理。
