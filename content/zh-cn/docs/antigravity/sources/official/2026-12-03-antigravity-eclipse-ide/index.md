---
title: "Google Antigravity 登陆 Eclipse IDE"
linkTitle: "Eclipse 扩展上线"
date: 2026-12-03
originalTitle: "Bringing Google Antigravity to Your Eclipse IDE!"
sourceUrl: "https://developers.googleblog.com/en/bringing-google-antigravity-to-your-eclipse-ide/"
altUrls: []
author: "Blanca Delgado"
publisher: "Google Developers Blog"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [产品形态, 功能更新]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文（section.blocks-container）；删去页尾相关项，图片下载到 `images/`。原文存为 original.md。

**内容摘要**：Google 在 Eclipse Marketplace 上线 Google Antigravity 扩展，使 Eclipse 加入此前已支持的 VS Code、JetBrains、Visual Studio、Xcode 和 Zed 行列。扩展原生停靠在 Eclipse perspective 中并与编辑器主题同步，遵循工作区与文件夹信任控制；改动可在 Eclipse 原生 Compare editor 中逐项接受或拒绝并支持单步撤销，未保存缓冲区和并发编辑不会被覆盖，待处理评审在 IDE 重启后保留。在聊天中输入 @terminal 可带入近期命令缓冲、退出码和构建失败信息，生成的产物可在独立标签页预览，并可从扩展视图提交反馈或崩溃报告。安装可在 Eclipse 的 Help > Eclipse Marketplace 搜索 Google Antigravity，面板可用 Cmd+Option+E（macOS）或 Ctrl+Alt+K（Windows、Linux）开关，可用个人 Google 账号或业务账号登录。

**保留理由**：记录 Eclipse 扩展上线日期、Eclipse Marketplace 安装方式，以及 Compare editor、@terminal、信任控制等 Eclipse 特有能力，补全 IDE 扩展系列的第六个编辑器。

---

![Antigravity Eclipse 浅色分隔主视觉图 1600x900](images/img-01-4a2254.png)

Google Antigravity 正式登陆 Eclipse！该扩展现已在 Eclipse Marketplace 上线，将基于 Gemini 的自主 AI 智能体直接带入你的日常工作区。

## 扩展到你所喜爱的 IDE

今年 8 月，我们为 Visual Studio Code、JetBrains（IntelliJ IDEA、PyCharm、WebStorm）、Visual Studio、Xcode 和 Zed 推出了 [Antigravity IDE 扩展](https://antigravity.google/blog/antigravity-ide-extensions/)。我们希望在任何开发者写代码的地方与他们相遇：开发者日常待在他们的编辑器中检查代码细节、单步调试和运行测试套件。

现在，我们将 Eclipse 加入这个大家庭！

## 为什么选择 Eclipse

我们知道 Eclipse 有多么重要。几十年来，Eclipse 一直是数百万企业开发者的可信赖的软件工程主力工具——支撑着庞大的企业级 Java 代码库、复杂的 OSGi 插件、C/C++ 系统以及关键任务的云后端。

企业团队花了多年时间精心调整工作区布局、构建路径和快捷键。你不应该为了使用前沿 AI 而放弃这些。借助 Antigravity for Eclipse，你可以在最关键代码已经所在的环境中，直接获得自主智能体编排、交互式实现计划和后台子智能体沙箱。

## 专为你的 Eclipse 工作流打造

Antigravity 原生地存在于你的 Eclipse 透视图（perspective）中——停靠在编辑器旁边，自动与 IDE 主题同步，并且从第一天起就严格受**工作区和文件夹信任控制**约束。

编码时，你可以在 Eclipse 原生的**比较编辑器（Compare editor）**中并排检查智能体建议，支持单步撤销和内联接受/拒绝控件。你正在进行的工作始终受到保护：未保存的脏缓冲区和并发编辑绝不会被覆盖，待处理的审查在 IDE 重启后也能安全保留。

如果你经常待在终端里，只需在聊天中输入 **`@terminal`**，即可带入最近的命令缓冲区、退出码和构建失败信息，立即进行就地修复。你可以在专用标签页中预览生成的产物，如果遇到问题，也可以直接从扩展视图提交**一键反馈或崩溃报告**。

## 立即试用

今天就试用这个扩展，并告诉我们你的想法——你的反馈将直接塑造我们即将推出的更新。

开始使用：

1. 从 Eclipse Marketplace 安装：在 Eclipse 中，前往 Help > Eclipse Marketplace，搜索「Google Antigravity」，点击 Install，然后重启 Eclipse。
2. 打开视图：Antigravity 面板会自动在右侧打开。你可以随时通过 Antigravity > Toggle Chat 或按 Cmd+Option+E（macOS）/ Ctrl+Alt+K（Windows 和 Linux）来切换它。
3. 使用你的个人 Google 账号或企业账号登录，以连接你的企业 Google Cloud 项目。

## 资源

- [Antigravity Eclipse 文档](https://antigravity.google/docs/ide/extensions/eclipse/)（设置指南与配置）
- [Eclipse Marketplace 页面](https://marketplace.eclipse.org/content/google-antigravity)（安装或收藏该扩展）
- [Antigravity IDE 扩展简介](https://antigravity.google/blog/antigravity-ide-extensions/)（最初的 IDE 扩展发布）
