---
title: "Antigravity IDE 扩展"
linkTitle: "IDE 扩展"
date: 2026-12-15
originalTitle: "IDE extensions"
sourceUrl: "https://antigravity.google/docs/ide/extensions/"
altUrls: ["https://antigravity.google/docs/ide/extensions.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：Antigravity IDE 扩展支持 Visual Studio Code、Visual Studio 2026、JetBrains 系列 IDE、Android Studio、Zed、Xcode 和 Eclipse。集成方式分两类：VS Code、Visual Studio 与 Eclipse 使用内置面板扩展直接运行 Antigravity App 的 agent 界面；JetBrains、Android Studio、Zed 与 Xcode 通过 Agent Client Protocol（ACP）接入编辑器原生 AI 聊天面板，其中 JetBrains、Android Studio 和 Zed 运行 Antigravity CLI 的 ACP 服务器 `agy acp`。所有 IDE 扩展、CLI 和桌面 App 共用统一认证系统，个人开发者可用任意 Google 账号登录，企业用户可接入 Gemini Enterprise 和 Google Cloud 治理。企业保证包括代码、提示和 agent 记录不用于训练 Google 基础模型，并遵守 IAM、VPC-SC 等策略。

**保留理由**：汇总各受支持 IDE/编辑器的两种接入方式（内置面板与 ACP），并给出跨 App、CLI 和扩展的统一认证与企业治理细节。

---

IDE 扩展

Antigravity IDE 扩展将 Google 的智能体开发平台直接带入你喜爱的编辑器。无需切换开发环境，你就可以在专用侧面板中与 agent 对话、审阅细粒度的内联差异、检查交互式计划，并在日常工作流程中原生地执行多步工程任务。

* * *

## 支持的 IDE 和编辑器

### Visual Studio Code

VS Code Marketplace 中面向 macOS、Linux 和 Windows 的轻量级扩展。

[安装与 VS Code 指南](https://antigravity.google/docs/ide/extensions/vscode/)

![Visual Studio Code 中的 Antigravity](images/img-01-6d2501.png)

### Visual Studio

面向 Visual Studio 2026 和 .NET 解决方案架构的官方 VSIX 扩展。

[安装与 Visual Studio 指南](https://antigravity.google/docs/ide/extensions/visual-studio/)

![Visual Studio 2026 中的 Antigravity](images/img-02-333f81.png)

### JetBrains

一键安装，适用于 IntelliJ IDEA、PyCharm、WebStorm、GoLand、CLion、Rider 等。

[安装与 JetBrains 指南](https://antigravity.google/docs/ide/extensions/jetbrains/)

![JetBrains IDE 中的 Antigravity](images/img-03-4afc20.png)

### Android Studio

通过 ACP Registry 在 Android Studio 的 Agent 工具窗口中用 Google Antigravity 进行智能体编码。

[安装与 Android Studio 指南](https://antigravity.google/docs/ide/extensions/android-studio/)

![Android Studio 中的 Antigravity](images/img-04-9405ca.png)

### Zed

在 Zed 编辑器中进行高性能的原生智能体编辑。

[安装与 Zed 指南](https://antigravity.google/docs/ide/extensions/zed/)

![Zed 中的 Antigravity](images/img-05-57431e.png)

### Xcode

在 Xcode 中为 macOS、iOS、iPadOS、watchOS 和 visionOS 进行原生智能体开发。

[安装与 Xcode 指南](https://antigravity.google/docs/ide/extensions/xcode/)

![Xcode 中的 Antigravity](images/img-06-781eb4.png)

### Eclipse

在 macOS、Linux 和 Windows 上的 Eclipse 中进行智能体工作流、多步任务执行和差异审阅。

[安装与 Eclipse 指南](https://antigravity.google/docs/ide/extensions/eclipse/)

Antigravity 以两种方式与编辑器集成：

*   **内置面板扩展**（**Visual Studio Code**、**Visual Studio** 和 **Eclipse**）：直接在编辑器中运行 Antigravity App 的 agent 界面。
*   **代理客户端协议（Agent Client Protocol，ACP）集成**（**JetBrains IDE**、**Android Studio**、**Zed** 和 **Xcode**）：通过编辑器原生 AI 聊天面板中的 [Agent Client Protocol（ACP）](https://agentclientprotocol.com)连接。JetBrains IDE、Android Studio 和 Zed 运行在 Antigravity CLI 的 ACP 服务器（`agy acp`）上，共享你的 CLI [权限](https://antigravity.google/docs/permissions?tab=cli)和[钩子](https://antigravity.google/docs/hooks?tab=cli)。

### Agent Client Protocol（ACP）与其他编辑器

Antigravity 也可用于其他支持 [Agent Client Protocol（ACP）](https://agentclientprotocol.com)的编辑器。Antigravity CLI 包含一个 ACP 服务器 `agy acp`，JetBrains IDE、Android Studio、Zed 和其他 ACP 客户端会启动它（通过 ACP Registry 或直接配置 `agy acp`），以在它们自己的聊天面板中运行 agent。可用功能取决于编辑器。

[Agent Client Protocol（ACP）](https://antigravity.google/docs/ide/extensions/acp)将 JetBrains IDE、Android Studio、Zed 和其他 ACP 客户端连接到 Antigravity CLI。

* * *

## 认证与许可

Antigravity 在所有 IDE 扩展、Antigravity CLI 和 Antigravity App（桌面版）之间使用统一认证系统。你的登录决定你的模型权益、配额限制和数据隐私政策。

注意

**从较早的 ACP 扩展版本升级？** JetBrains IDE、Android Studio 和 Zed 现在运行在 Antigravity CLI ACP 服务器（`agy acp`）上。以前存储的凭据不会保留——更新后请在提示时登录一次。你现有的对话会在重新打开时自动导入。

### 个人开发者

如果你是个人开发者，可以使用任何个人 Google 账号登录：

1.  打开 Antigravity 面板（或在编辑器的 AI agent 面板或设置中选择 **Antigravity**），然后点击 **Sign In**。
2.  在默认 Web 浏览器中完成认证。
3.  你的会话会自动连接到你的账号，以使用你所在计划的模型积分和速率限制（包括免费层级）。

[Antigravity 定价与计划](https://antigravity.google/pricing)探索可用的计划、积分限制和开发者定价。

### 企业团队与组织

对于企业开发者，Antigravity 直接与 **Gemini Enterprise** 和 Google Cloud 治理集成：

1.  在 VS Code、Visual Studio 或 Eclipse 中，打开 Antigravity 面板并选择 **Use Business Account**。在基于 IntelliJ 的 IDE、Android Studio 和 Zed 中，当提示打开浏览器登录页面时选择 **Continue with Google**，然后选择 **Use Business Account**（或者为 ADC 选择 **Gemini Enterprise Agent Platform**）。在 Xcode 中，在 **Xcode** > **Settings** > **Intelligence** 下选择 **Antigravity**，然后点击 **…** 登录。
2.  在 **Business Account Sign In** 下，选择你组织的登录方式：
    *   **标准 Google Cloud、Google Workspace 或 Cloud Identity 账号**：点击 **Continue with Google Cloud**。
    *   **BYOID / 员工身份联合（Workforce Identity Federation，WIF）**：跳过 **Continue with Google Cloud**，展开 **Use Advanced SSO Config**，将你的管理员提供的提供方资源名称粘贴到 **WIF Config** 中，然后点击 **Sign In with SSO**。
3.  完成浏览器认证，然后选择你的计费模型和许可证（或者在提示时选择目标 **Google Cloud Project** 和 **Region**）。
4.  **企业保障**：请查看以下企业保护措施：
    *   **数据隐私**：你的代码、提示词和 agent 记录**绝不会**用于训练 Google 基础模型。
    *   **合规**：所有 agent 交互均在面向企业的 Google Cloud 服务条款下运行。
    *   **安全**：遵守你组织的 IAM 策略、VPC Service Controls（VPC-SC）以及自定义双区域或主权云边界。

[Gemini Enterprise 文档](https://antigravity.google/docs/enterprise)进一步了解企业部署、IAM 角色映射、VPC Service Controls 和数据驻留。
