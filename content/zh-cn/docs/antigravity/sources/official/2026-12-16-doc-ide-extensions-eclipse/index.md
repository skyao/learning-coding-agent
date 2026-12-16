---
title: "Eclipse 中的 Antigravity 扩展"
linkTitle: "Eclipse 扩展"
date: 2026-12-16
originalTitle: "Eclipse"
sourceUrl: "https://antigravity.google/docs/ide/extensions/eclipse/"
altUrls: ["https://antigravity.google/docs/ide/extensions/eclipse.md"]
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

**内容摘要**：Google Antigravity 的 Eclipse 扩展已上架 Eclipse Marketplace，把 Antigravity agent 直接带入 Eclipse，可委派编码任务、运行多步骤工作流并在工作区内审阅文件改动。使用前提是 Eclipse 2026-06 或更高版本（macOS、Linux、Windows），以及带任意 Antigravity 套餐（含免费版）的 Google 账号或启用 Gemini Enterprise 的企业账号。安装从 Help 菜单的 Eclipse Marketplace 搜索 Google Antigravity 完成，首次启动后 Antigravity 视图自动出现在编辑器右侧，可用菜单 Antigravity > Toggle Chat 或 Cmd + Option + E（macOS）、Ctrl + Alt + K（Windows/Linux）开关。首次启动需在浏览器完成登录，个人账号使用 Google 账号，企业账号可选 Continue with Google Cloud 或在高级 SSO 配置中填入 WIF Config 后使用 Sign In with SSO。

**保留理由**：提供 Eclipse 扩展的版本门槛、Marketplace 安装步骤、快捷键以及企业和 WIF/SSO 登录分支，是其他 IDE 扩展页面没有的 Eclipse 专属配置。

---

Eclipse

**Google Antigravity** 扩展已在 [Eclipse Marketplace](https://marketplace.eclipse.org/content/google-antigravity) 上架，它将 Antigravity 智能体直接带入 Eclipse。无需离开 Eclipse 工作区，即可委派复杂的编码任务、运行多步智能体工作流，并审阅建议的文件更改。

* * *

## 前提条件

安装扩展前，请确保满足以下前提条件：

*   **Eclipse**：[Eclipse](https://www.eclipse.org/downloads/) 2026-06 或更高版本，运行于 macOS、Linux 或 Windows。
*   **Antigravity 授权**：拥有任意 Antigravity 套餐（含免费层）的 Google 账号，或已启用 **[Gemini Enterprise](https://antigravity.google/docs/enterprise)** 的企业账号。

* * *

## 安装和设置

按以下步骤在 Eclipse 中安装 Google Antigravity 扩展：

1.  打开 Eclipse。
2.  点击顶部菜单栏中的 **Help**，然后从下拉菜单中选择 **Eclipse Marketplace…**。
3.  搜索 **Google Antigravity**（发布者为 **Antigravity Eclipse Publisher**）。
4.  点击 **Install** 并完成安装向导。
5.  按提示重启 Eclipse。安装后首次启动时，**Antigravity** 视图会自动在编辑器区域右侧打开。确认你信任该项目文件夹以继续。

要随时打开或隐藏 **Antigravity** 视图，请在顶部菜单栏中选择 **Antigravity** > **Toggle Chat**（或在 macOS 上按 Cmd + Option + E，在 Windows 和 Linux 上按 Ctrl + Alt + K）。

* * *

## 身份验证和登录

首次启动时，按照 Antigravity 面板中的登录提示在浏览器中进行身份验证：

*   **个人账号**：使用你的个人 Google 账号登录。
*   **企业账号**：选择 **Use Business Account**，然后在 **Business Account Sign In** 下：

    *   **标准 Google Cloud、Google Workspace 或 Cloud Identity 账号**：点击 **Continue with Google Cloud**。
    *   **BYOID / Workforce Identity Federation (WIF)**：跳过 **Continue with Google Cloud**，展开 **Use Advanced SSO Config**，将管理员提供的提供商资源名称粘贴到 **WIF Config** 中，然后点击 **Sign In with SSO**。

    在浏览器中完成身份验证后，选择你的计费模式和许可证（或在提示时选择 **Google Cloud Project** 和 **Region**）。

要稍后切换账号、更改身份验证方法，或配置 AI 模型和 MCP 服务器偏好设置，请在顶部菜单栏中选择 **Antigravity** > **Settings…**。

[Gemini Enterprise 身份验证](https://antigravity.google/docs/enterprise)了解企业开发人员和管理员如何配置使用 Google Cloud 凭据和 IAM 策略的登录。

[Antigravity App 概览](https://antigravity.google/docs/overview)了解登录和账号权限在 Antigravity App 与各开发者界面中如何工作。
