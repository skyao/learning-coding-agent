---
title: "从 Firebase Studio 迁移"
linkTitle: "Firebase 迁移"
date: 2026-12-16
originalTitle: "Firebase Studio migration"
sourceUrl: "https://antigravity.google/docs/firebase-studio-migration/"
altUrls: ["https://antigravity.google/docs/firebase-studio-migration.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 协作流程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：该文档说明 Google 以本地、agent 优先的 Antigravity IDE 取代 Firebase Studio 的 Web 代码视图，并给出项目迁移步骤。迁移前需在本机安装 Antigravity IDE、Node.js 20 或更高版本以及 Firebase CLI 15.10.0 或更高版本。导出有两种方式：在 Firebase Studio 点击 Move now 下载 zip 后在 Antigravity 中输入 `@fbs-to-agy-export` 由 agent 自动转换（原文建议选 Gemini Flash 模型），或用 `npx firebase-tools@latest studio:export <path>` 手动导出（目前针对 Next.js、Flutter 和 Angular 优化）。迁移后可在 Run and Debug 中启动本地预览，在聊天中输入 `Publish my app` 由 agent 通过 Firebase 技能部署，已有的 Firebase Studio 工作流可迁移为 skills。

**保留理由**：集中给出 Firebase Studio 到本地 Antigravity 的迁移前置条件、自动与手动导出命令、模型建议及发布流程，并说明 Firebase 服务在新形态下的对应位置。

---

从 Firebase Studio 迁移

Antigravity 是 Google 的下一代、agent 优先平台。它被设计为高速自主开发工作流的主要阵地。Antigravity 不再依赖基于云的 Web 编辑器，而是将 AI 的强大能力直接带入你的本地开发环境。

## 为什么选择 Antigravity？

相比 Firebase Studio 中基于 Web 的 Code 视图，Antigravity 提供了显著增强：

*   **本地环境控制**：Antigravity 在你的机器上本地运行，这意味着你可以完全控制文件系统、版本和终端。
*   **真正的 agent 化开发**：超越基础的代码补全。Antigravity 提供 agent 化开发工作流，能够自主跨代码库格式化、测试并实现整个任务。
*   **无缝的 Firebase 支持**：你仍然可以轻松地将项目部署到 Firebase，使用 Firebase CLI 与 Firebase 服务交互，并像以往一样在本地测试你的函数。

## 了解如何在 Antigravity 中导航

为了帮你顺利过渡，以下是在 Antigravity 中找到你熟悉的 Firebase Studio 功能的位置：

**云端 IDE 代码视图**

享受熟悉的 VS Code 界面，由 AI 增强，并在你的硬件上本地运行。

**Agent 化聊天（Agentic chat）**

你在 Firebase Studio 中使用的 AI 聊天现已原生集成到你的 IDE 中，能够跨本地文件采取自主操作。

**App Hosting 部署**

你仍然可以使用 Firebase CLI 或内置 IDE 集成无缝部署和管理你的 App Hosting URL。

**基于浏览器的模拟器**

直接在机器上运行 Firebase Local Emulator Suite，实现更快的离线测试。

## 将你的 Firebase Studio 项目迁移到 Antigravity

Antigravity 是一个本地、agent 优先的 IDE，将 AI 的强大能力带入你的本地开发环境。

### 前提条件

请确保你已在本地安装以下内容并保持完全更新：

*   [Google Antigravity IDE](https://antigravity.google/download)
*   [Node.js](https://nodejs.org/en)（20 或更高版本）
*   [Firebase CLI](https://firebase.google.com/docs/cli)（15.10.0 或更高版本）

### 导出并初始化你的应用

**选项 1：自动迁移**

此工作流使用 Antigravity agent 自主处理项目转换：

1.  在 Firebase Studio 中，点击工作区顶部的 **Move now** 按钮。
2.  根据出现的窗口执行相应的导出方法：
    *   如果出现 **Zip and Download** 按钮，点击它。
    *   否则，打开命令面板（macOS 上为 Cmd + Shift + P，ChromeOS、Windows 或 Linux 上为 Ctrl + Shift + P）并运行 **Firebase Studio: Zip & Download** 命令。
3.  在本地解压该文件夹并在 Antigravity 中打开它。
4.  在 Antigravity 的 Agent 窗格中输入以下提示词。为了优化工作流并节省 token，我们建议选择 **Gemini Flash** 模型，它专为文件转换这类大批量转换任务的速度和效率而设计：

    ```prompt
    @fbs-to-agy-export
    ```

    Antigravity agent 会开始项目迁移，并在过程中请求你的协助。按照 agent 的指引完成迁移过程。如果遇到任何错误，请提示 agent 重试。

注意

如果下载窗口未出现，请检查浏览器地址栏中的弹出窗口拦截图标，并确保允许弹出窗口。

**选项 2：手动导出**

如果你更愿意在不使用 AI token 的情况下自行管理迁移，可以使用 Firebase CLI 手动导出项目。此方法直接，不需要 agent 交互。

打开终端并运行以下命令，将 `<path>` 替换为已解压项目文件夹或原始 `.zip` 文件的文件路径：

```bash
npx firebase-tools@latest studio:export <path>
```

注意

`studio:export` 命令目前针对 Next.js、Flutter 和 Angular 工作区进行了优化。虽然你可以将此命令用于其他工作区类型，但迁移可能不会完全成功。我们正在积极改进迁移流程。

### 预览你的应用

解压项目并在 Antigravity 中打开后，你可以在本地查看应用：

1.  在 Antigravity 中，导航到左侧边栏的 **Run and Debug** 菜单。
2.  点击播放按钮启动本地开发服务器。
3.  按照终端中的说明预览你的应用。

注意

要完善应用或排查问题，请使用自然语言与 agent 聊天。如果 Agent 窗格被隐藏，点击窗口顶部的 **Toggle Agent** 图标将其重新打开。

### 发布你的应用

Antigravity 使用 agent 技能（agent skills）按 Firebase 最佳实践发布你的应用：

1.  在聊天面板中输入以下提示词：

    ```prompt
    Publish my app
    ```

2.  当提示运行 `firebase deploy` 时，选择 **Yes**。如果你之前发布过到 App Hosting，agent 会发布到现有 URL。如果这是你首次发布到 App Hosting，agent 会引导你完成整个过程。
3.  对于以后的更新，在 Antigravity 聊天面板中指示 agent 执行 `publish my app`。

## 继续你的工作

在 Antigravity 中有几种方式可以继续你的开发：

*   **运行技能（skills）**：在 Antigravity 中，你可以在 agent 聊天面板中输入 `/<skill-name>` 来运行技能并继续与模型协作。如果你已有工作流，请[将它们迁移为技能](https://antigravity.google/docs/migration/workflows-to-skills)。
*   **App Hosting 部署**：你可以使用 agent 技能直接通过 agent 无缝部署应用，或使用平台无关的 Firebase CLI 和 GitHub。
*   **故障排查**：如果你遇到部署问题，请尝试重新使用 Firebase CLI 身份验证，或核实项目密钥。

感谢你参与 Firebase Studio 之旅。你的原型和反馈直接塑造了 Google 的 AI 工具，我们期待看到你在 Antigravity 中接下来构建的内容！

## 需要帮助？

在我们的 [GitHub Issues](https://github.com/firebase/firebase-tools/issues) 中提交任何迁移 bug。
