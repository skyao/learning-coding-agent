---
title: "基于 IntelliJ 的 IDE"
linkTitle: "IntelliJ 系 IDE"
date: 2026-12-16
originalTitle: "IntelliJ-based IDEs"
sourceUrl: "https://antigravity.google/docs/ide/extensions/jetbrains/"
altUrls: ["https://antigravity.google/docs/ide/extensions/jetbrains.md"]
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

**内容摘要**：介绍 Antigravity 对基于 IntelliJ 的 IDE（包括 IntelliJ IDEA、PyCharm、WebStorm、GoLand、CLion、Rider 等）的支持，要求 IDE 版本 2026.2.1 及以上（macOS、Linux 或 Windows），并具备任意 Antigravity 套餐（含免费层）或 Gemini Enterprise 的 Google Account。安装步骤为在 JetBrains AI > Settings > Agents 中搜索 Antigravity 并安装，然后在 AI Chat 工具窗口的 agent 选择器中选择 Antigravity 并登录。从早期 ACP 扩展升级的说明指出，JetBrains IDE 现改用 Antigravity CLI 的 ACP 服务器（agy acp），更新后登录一次即可自动导入已有对话。权限和文件访问沿用 Antigravity CLI 权限模型。

**保留理由**：给出 IntelliJ 系 IDE 扩展的版本门槛、安装入口、登录方式，以及从旧 ACP 扩展迁移到 agy acp 服务器的说明。

---

基于 IntelliJ 的 IDE

Antigravity 支持全套 **基于 IntelliJ 的 IDE（IntelliJ-based IDEs）**——包括 IntelliJ IDEA、PyCharm、WebStorm、GoLand、CLion、Rider 等——从版本 **2026.2.1+** 开始。

---

## 前提条件

安装扩展前，请确保满足以下前提条件：

*   **基于 IntelliJ 的 IDE**：macOS、Linux 或 Windows 上任意 2026.2.1 或更高版本的 IntelliJ-based IDE。
*   **Antigravity 授权**：拥有任意 Antigravity 套餐（包括免费层）或 **Gemini Enterprise** 的 Google 账号。

---

## 安装与设置

完成以下步骤以安装 Antigravity 扩展：

1.  打开你的 IntelliJ 系 IDE。
2.  打开 **JetBrains AI** > **Settings** > **Agents**。
3.  搜索 **Antigravity**。
4.  点击 **Install**。
5.  打开 **AI Chat** 工具窗口，在 agent 选择器中选择 **Antigravity**，并在提示时使用你的 Google 账号或 **Gemini Enterprise** 凭据登录。

![JetBrains IDE 中的 Antigravity](images/img-01-20bd30.png)

提示

**从较早的 ACP 扩展发行版升级？** JetBrains IDE 现在运行在 Antigravity CLI ACP server（`agy acp`）上。更新后按提示登录一次；重新打开现有对话时会自动导入。

---

## 权限与文件访问

JetBrains IDE 中的 Antigravity 使用 Antigravity CLI 权限模型来控制 agent 可以访问哪些文件、目录和工具。

要配置允许/拒绝规则或限制对敏感文件的访问，请参阅 [Permissions](https://antigravity.google/docs/permissions?tab=cli)。

---

## 后续步骤

*   **[Agent Client Protocol（ACP）](https://antigravity.google/docs/ide/extensions/acp)**：了解 ACP 会话、钩子、标志、自定义 `agy acp` 设置和故障排查。
*   **[Hooks](https://antigravity.google/docs/hooks?tab=cli)**：在工具调用、模型调用和轮次之前或之后运行自定义脚本。
*   **[Gemini Enterprise](https://antigravity.google/docs/enterprise)**：配置企业登录、许可证选择和治理。
