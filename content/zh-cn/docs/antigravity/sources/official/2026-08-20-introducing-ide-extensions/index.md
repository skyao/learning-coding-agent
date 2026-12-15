---
title: "推出 IDE 扩展"
linkTitle: "IDE 扩展"
date: 2026-08-20
originalTitle: "Introducing IDE extensions"
sourceUrl: "https://antigravity.google/blog/antigravity-ide-extensions/"
altUrls: []
author: "The Antigravity Team"
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [产品形态, 功能更新]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去页首分享按钮、文末下载引导与相关文章，图片下载到 `images/`；YouTube 嵌入改为视频链接行，超过上限的动图改为原图链接。原文存为 original.md，已翻译。

**内容摘要**：推出 Antigravity Extensions，支持 Visual Studio Code、Visual Studio、Zed、JetBrains 和 Xcode。VS Code 可通过 Marketplace 或扩展视图安装；Visual Studio 通过 Marketplace 或扩展管理器；JetBrains 全套 IntelliJ 系 IDE 从 2026.2.1 起支持；Zed 支持一键安装；Xcode 需在 Xcode 27 beta 6 或更晚版本的 Intelligence 设置面板开通。扩展提供共享上下文的对话、自定义与多智能体编排；个人可用 Google 账号登录任意 Antigravity 方案（含免费层），企业可用 Gemini Enterprise 或 Google Cloud 凭据登录，JetBrains 与 Zed 的企业支持处于 Preview。企业会话遵循 Google Cloud 服务条款，数据不用于训练基础模型，并遵循组织的 IAM 策略与 VPC Service Controls。

**保留理由**：列出五类 IDE 的接入方式与版本门槛（JetBrains 2026.2.1、Xcode 27 beta 6），以及个人/企业登录和合规说明。

---

推出 IDE 扩展

当我们推出 Google Antigravity 时，我们的目标是证明当软件开发从底层围绕自主智能体构建时是什么样子。通过 [Antigravity 2.0](https://antigravity.google/blog/introducing-google-antigravity-2)，我们确立了针对端到端多智能体协调优化的旗舰独立应用，并在此后扩展了它对多根工作区（multi-root workspaces）和作用域权限（scoped permissions）的支持。

随着 AI 模型变得更强大，我们相信软件开发将越来越多地发生在 Antigravity 2.0 或 CLI 这样的智能体优先界面中。话虽如此，总有一些时刻你需要深入实现细节、检查特定代码行，或在 IDE 内用交互式调试器单步执行复杂逻辑。

这就是我们为你喜爱的开发环境推出 **Antigravity 扩展（Antigravity Extensions）** 的原因：[**Visual Studio Code**](https://code.visualstudio.com/)、[**Visual Studio**](https://visualstudio.microsoft.com/)、[**Zed**](https://zed.dev/)、[**JetBrains**](https://www.jetbrains.com/products/) 和 [**Xcode**](https://developer.apple.com/xcode/)。

[动图：Antigravity IDE 扩展实际演示](https://antigravity.google/assets/image/blog/ide-extensions-demo.gif)

## 支持的 IDE

在智能体式开发范式中，你的主要工作流从手动输入转变为编排智能体，让它们在 Antigravity 2.0 内阅读代码、运行测试并综合构建完整功能。

然而，编辑器仍然是必不可少的工具。正如开发者依赖调试器进行深入检查，而不是直接操作原始机器指令一样，当你想要检查特定代码路径、查看编译器诊断信息或进行局部调整时，你仍然需要编辑器。

我们没有试图把传统编辑器变成笨重的多智能体中心，而是在所有受支持的编辑器中构建了轻量级、高性能的集成。开发者可以轻松安装 Antigravity，获得与其他 Antigravity 生态系统共享上下文的对话、自定义和多智能体编排能力。

### Visual Studio Code

对于 Visual Studio Code，Antigravity 作为轻量级扩展在 Visual Studio Code Marketplace 中提供。按照以下步骤安装：

1. 在 Visual Studio Code 中打开扩展视图（`Ctrl+Shift+X` / `Cmd+Shift+X`），或访问 [**Visual Studio Code Marketplace**](https://marketplace.visualstudio.com/items?itemName=Google.google-antigravity)。
2. 搜索 **Google Antigravity** 并点击**安装（Install）**。
3. 点击活动栏中的 Antigravity 图标登录并开始设置。

![Visual Studio Code 中的 Antigravity](images/img-02-4744a6.png)

### Visual Studio

对于 Visual Studio，Antigravity 通过 Visual Studio Marketplace 或直接在 IDE 的扩展管理器中安装。按照以下步骤安装：

1. 在 Visual Studio 中打开**扩展（Extensions）** > **管理扩展（Manage Extensions）**，或访问 [**Visual Studio Marketplace**](https://marketplace.visualstudio.com/items?itemName=Google.GoogleAntigravity)。
2. 搜索 **Google Antigravity** 并点击**下载（Download）**。
3. 重新启动 Visual Studio 以完成安装，然后从主工具栏启动 Antigravity。

有关所有 IDE 的详细设置说明、键盘快捷键和配置选项，请查看我们的[文档](https://antigravity.google/docs/ide/extensions)。

![Visual Studio 中的 Antigravity](images/img-03-2674d9.png)

### JetBrains

Antigravity 支持全套[**基于 IntelliJ 的 IDE**](https://www.jetbrains.com/products/)（包括 IntelliJ IDEA、PyCharm、WebStorm、GoLand、CLion、Rider 等），从 2026.2.1 版本开始，可直接在 IDE 内一键安装（企业支持目前处于预览阶段）。

![JetBrains 中的 Antigravity](images/img-04-20bd30.png)

### Zed

Antigravity 直接集成到 [**Zed**](https://zed.dev/) 中，在你的原生工作流内实现高性能的智能体式编辑，可通过编辑器内的一键安装获得（企业支持目前处于预览阶段）。

![Zed 中的 Antigravity](images/img-05-d350bd.png)

### Apple

你现在可以直接在 [Xcode](https://developer.apple.com/xcode/) 内访问 Antigravity，在不离开 Xcode 的情况下为 Apple 生态系统（如 macOS、iOS 和 iPadOS）构建应用。要开始使用，请在 Xcode 27 beta 6 或更新版本中通过 Intelligence 设置面板完成开通。

![Xcode 中的 Antigravity](images/img-06-643efc.png)

## 为个人开发者到企业而构建

Antigravity IDE 扩展支持 Antigravity 平台的全部安全、合规和治理层级。

### 个人开发者

使用你的 Google 账号登录，选择[定价](https://antigravity.google/pricing)页面上的任意 Antigravity 套餐（包括免费层）。

### 企业团队

使用 Gemini Enterprise 或你的 Google Cloud 项目凭据登录（JetBrains 和 Zed 的支持目前处于预览阶段）。会话在 Google Cloud 服务条款下运行——你的数据绝不会被用于训练基础模型，所有交互都遵守你所在组织的 IAM 策略和 VPC Service Controls。

![Antigravity in Gemini Enterprise——客户端登录与设置](images/img-07-d74e2e.jpg)

Antigravity in Gemini Enterprise——客户端登录与设置

![Antigravity in Gemini Enterprise——AI 开发者工具设置](images/img-08-a15926.jpg)

Antigravity in Gemini Enterprise——AI 开发者工具设置
