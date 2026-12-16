---
title: "Xcode 扩展"
linkTitle: "Xcode 扩展"
date: 2026-12-16
originalTitle: "Xcode"
sourceUrl: "https://antigravity.google/docs/ide/extensions/xcode/"
altUrls: ["https://antigravity.google/docs/ide/extensions/xcode.md"]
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

**内容摘要**：介绍在 Apple 的 Xcode 中直接使用 Antigravity 扩展，以便在原生开发环境中构建 macOS、iOS、iPadOS、watchOS 和 visionOS 等 Apple 平台应用。前提是 macOS 上安装 Xcode 27 beta 6 或更高版本，并拥有任意 Antigravity 套餐（包括免费层级）的 Google 账号或 Gemini Enterprise 授权。安装时打开 Xcode，进入 Settings 的 Intelligence 设置面板，点击 Get 安装 Antigravity，安装后选择 Antigravity 并点击省略号开始身份验证。

**保留理由**：提供 Antigravity 在 Xcode 中的安装前提、最低版本要求与具体设置路径，其他资料未涉及该 IDE 扩展。

---

Xcode

你可以在 Apple 的 **Xcode** 中直接访问 Antigravity，从而在不离开原生开发环境的情况下构建跨 Apple 平台（包括 macOS、iOS、iPadOS、watchOS 和 visionOS）的应用。

* * *

## 前提条件

安装扩展前请确保满足以下前提条件：

*   **Xcode**：macOS 上的 Xcode 27 beta 6 或更高版本。
*   **Antigravity 授权（entitlement）**：拥有任意 Antigravity 套餐（包括免费层级）的 Google 账号，或 **Gemini Enterprise**。

* * *

## 安装与设置

完成以下步骤以在 Xcode 中安装 Antigravity：

1.  打开 **Xcode**（Xcode 27 beta 6 或更高版本）。
2.  前往 **Xcode** > **设置（Settings）**（或按 Cmd + ,）。
3.  选择 **Intelligence** 设置面板。
4.  点击**获取（Get）**安装 Antigravity。
5.  Antigravity 安装完成后，选择 **Antigravity** 并点击 **…** 开始身份验证。

![Xcode 中的 Antigravity](images/img-01-643efc.png)

* * *

## 后续步骤

*   **[认证与许可（Authentication and licensing）](https://antigravity.google/docs/ide/extensions#authentication-and-licensing)**：审查各 IDE 扩展的个人和企业登录流程。
*   **[Gemini Enterprise](https://antigravity.google/docs/enterprise)**：配置企业登录、许可证选择和治理。
