---
title: "随时随地使用 Codex"
linkTitle: "手机上的 Codex"
date: 2026-05-14
originalTitle: "Work with Codex from anywhere"
sourceUrl: "https://openai.com/index/work-with-codex-from-anywhere/"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [产品形态, 运行环境, 扩展机制, 安全]
products: [codex]
---

{{< source-info >}}

**收录说明**：直接下载 openai.com 页面，用 extract.py 抽取正文，原文存为 original.md。删去页首的日期与栏目链接、页尾的标签列表和「Keep reading」推荐，唯一的一级标题降为普通文本。页面内嵌的 1 个 Vimeo 视频只在页面数据中，补为占位行，位置按页面数据中前一段文字推断。已翻译。

**内容摘要**：Codex 进入 ChatGPT 移动 app（预览），可连接运行 Codex 的笔记本、devbox 或远程环境，在手机上查看线程、审批命令、切换模型或新建任务。文件、凭据、权限和本地配置留在运行 Codex 的机器上，更新通过安全 relay 层实时同步回手机。OpenAI 称每周有超过 400 万人使用 Codex。Remote SSH 正式可用，桌面 app 自动检测 SSH 配置中的主机；同时发布 programmatic access tokens、已正式可用的 hooks，以及面向 ChatGPT Enterprise 本地环境（CLI、IDE、App）的 HIPAA 合规使用支持。移动端在 iOS 和 Android 的所有套餐（含 Free 和 Go）中预览，Windows 版 Codex app 连接手机即将支持。

**保留理由**：提供 Codex 向移动端和远程环境扩展的官方发布记录，以及 relay 架构、Remote SSH GA、hooks GA 的时间点。

---

随时随地使用 Codex

Codex 即将来到你的手机。现已在 ChatGPT 移动 app 中预览。

[视频：展示 Codex 现在可通过 ChatGPT 移动 app 在你的手机上使用的视频](https://vimeo.com/1192355275)

[下载 ChatGPT 移动版](https://chatgpt.com/codex/mobile)

Codex 现在已进入 ChatGPT 移动 app，这样当 Codex 在你的笔记本、devbox 或远程环境中工作时，你可以随时随地跟进情况。

随着智能体承担越来越长时间运行的工作，一种新的协作节奏正在形成。为了让工作持续推进，你需要能够方便地回答一个问题、查看 Codex 发现了什么、改变方向、批准接下来的步骤，或加入一个新想法。

现在每周有超过 400 万人使用 Codex，我们也看到这些小小的瞬间有多重要。一次快速查看可以让线程继续推进、避免不必要的返工，或帮助 Codex 带着正确的上下文取得进展。现在你可以在手机上做这些事。从[这里](https://developers.openai.com/codex/remote-connections)开始。

## 随时随地与进行中的工作保持连接

ChatGPT 移动 app 中的 Codex 是一个功能完整的移动体验，用来通过 Codex 完成工作。当你连接到任何运行着 Codex 的机器（无论是你的笔记本、一台专用的 Mac mini，还是受管的远程环境），该 app 会加载那个环境的实时状态，让你可以在活跃线程、审批、插件和项目上下文之间流畅工作。

这不仅仅是远程控制单个任务或向你的电脑派发新任务的能力。在手机上，你可以跨所有线程工作、审阅输出、批准命令、切换模型或开始新任务。你的文件、凭据、权限和本地配置都留在 Codex 运行的那台机器上，同时更新会实时流回你的手机，包括截图、终端输出、diff、测试结果和审批。

在底层，Codex 使用一个安全的中继（relay）层，让受信任的机器可以跨设备访问，而不必把它们直接暴露在公网上。这个中继还会让你在已登录 ChatGPT 的任何地方保持活动会话状态与上下文同步。

## 在关键时刻介入

随着 Codex 在更长时间跨度上处理工作，及时的指导成为让工作保持有用的更重要部分。在手机上，你可以在事情最挂心的时候开始工作，在需要你判断时解除阻塞，并在结果成形过程中持续跟进。

把 Codex 放在口袋里，现在你可以：

- **在等咖啡时开始排查一个缺陷。** 由于 Codex 从你的开发环境运行，它可以开始检查相关文件、在浏览器里复现问题、运行测试，并开始朝修复推进。如果 Codex 需要澄清或权限才能继续，你可以用手机回答或批准。它工作时，你可以通过截图、终端输出、测试结果跟进，最终在你回到电脑前查看生成的 diff。
- **在通勤途中到达一个决策点。** 出门去办公室之前，你让 Codex 接手一项需要时间完成的重大重构，打算到工位再查看结果。通勤途中，Codex 找到两种可行方案，需要你指明方向才能继续。在手机上，你审视这两者的取舍，选定一条路径，等你到达时，任务已经朝着你想要的方向继续推进。
- **更有准备地进入一场节奏很快的客户沟通。** 你开完一连串会议出来，发现一个支持问题在 Slack、邮件、文档和浏览器工具之间不断演变，而接下来还有一场客户电话。在手机上，你让 Codex 汇总最新进展、标出关键待解问题，并为这场沟通准备一份简明简报。如果有新细节进来，你可以在加入之前让 Codex 刷新摘要。
- **在想法还新鲜时把它变成前进的动力。** 无论你是在吃午饭、出门散步，还是在听什么触发了灵感，你都可以用手机把它发给 Codex——开一个新线程或加入正在进行的工作。在你回到工位之前，任务就可以开始成形，而不会把你完全从激发它的那一刻中拉出来。

## 在企业环境中运行 Codex

许多团队已经在受管的远程环境中开发，这些环境提供获批的依赖、凭据、安全策略和计算资源。

随着 Remote SSH 现已正式可用，Codex 可以直接连接到这些环境。桌面 app 会自动从你的 SSH 配置中检测主机，让你像在本地一样在远程机器里创建项目、运行线程。

连接之后，这些环境可以通过同一套安全中继基础设施，在你已授权的 ChatGPT 设备上访问。这意味着你可以在桌面上开始工作、在手机上引导执行，并让长时间运行的任务持续推进，而不必绑在某一台机器上。

我们还发布了若干更新，扩展团队大规模自动化、定制和管理 Codex 的方式：

- [**程序化访问令牌（Programmatic access tokens）**](https://developers.openai.com/codex/enterprise/access-tokens)提供作用域化的凭据，可以直接从 ChatGPT 工作区设置中签发，用于 CI 流水线、发布工作流和内部自动化。
- [**Hooks**](https://developers.openai.com/codex/hooks)现已正式可用，可用于扫描提示词中的密钥、运行校验器、记录对话、创建记忆，或为特定仓库和目录定制 Codex 的行为。
- **在本地环境（CLI、IDE、App）中支持符合 HIPAA 的 Codex 使用**，面向 ChatGPT Enterprise 工作区，使医疗机构能够以更快的速度和更强的信心支持患者护理与运营工作流。

## 可用性

ChatGPT 移动 app 中的 Codex 在 iOS 和 Android 上以预览形式向所有套餐（包括 Free 和 Go）在所有支持地区推出。更新 ChatGPT 移动 app 和 macOS 上的 Codex app 即可试用。把手机连接到 Windows 上 Codex app 的支持即将推出。

Remote SSH 和 Hooks 也在所有套餐中可用。程序化访问令牌在 Enterprise 和 Business 套餐中可用。符合 HIPAA 的使用仅在符合资格的 ChatGPT Enterprise 工作区中、且 Codex 用于本地环境时得到支持。

## 作者

OpenAI
