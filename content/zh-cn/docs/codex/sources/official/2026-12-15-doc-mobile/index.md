---
title: "Codex 文档：移动端"
linkTitle: "移动端"
date: 2026-12-15
originalTitle: "Codex on mobile"
sourceUrl: "https://learn.chatgpt.com/docs/mobile"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [产品形态, 运行环境]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文中的多行 Illustration 文字说明保留，未配图。已翻译。

**内容摘要**：页面介绍在 ChatGPT 移动 app 中使用 Codex：从手机跟进进度、批准操作并发送指令，Codex 在云端或已连接的电脑上运行任务。使用需在 iOS 或 Android 设备上使用最新 ChatGPT 移动 app，并通过 Cloud 或已连接的 Mac 或 Windows PC 运行，可用性取决于逐步推送和工作区设置。设置时先在 Mac 或 Windows PC 的 ChatGPT 桌面 app 中打开 Settings > Connections > Control this Mac or PC 并选择 Set up 或 Add，批准远程访问，然后用手机扫描二维码、登录同一 ChatGPT 账号和工作区并批准连接，最后在 iOS 的 ChatGPT 移动 app 中打开 Codex 选择已连接的电脑，若仍显示 Remote 则打开 Remote。手机端可查看 Cloud 和已连接电脑上的活动任务，复核命令和操作请求后再让 Codex 继续，检查改动文件和 diff，并选择 Cloud 及环境或已连接的电脑及项目来启动新任务。

**保留理由**：该页是 Codex 移动端官方使用文档，给出手机连接电脑、批准操作和审阅改动文件的操作步骤与前置条件。

---

移动端上的 Codex

## 在手机上启动、引导和审查任务

在手机上跟进进度、批准操作并发送指令。Codex 在云端或已连接的电脑上运行任务。

将 ChatGPT 移动 app 与 Cloud 或已连接的 Mac 或 Windows PC 配合使用。可用性取决于逐步推送（rollout）和你的工作区设置。[在普通移动聊天中使用 ChatGPT 处理任务。](https://learn.chatgpt.com/docs/quickstart?setup=mobile#setup-mobile-sign-in)

> 插图：ChatGPT 移动 app 中的交互式 Codex 体验，展示 Cloud、已连接的电脑、任务、对话、审批和已更改的文件

### 从这里开始

- [设置移动端访问](#set-up-remote)
- [远程连接指南](https://learn.chatgpt.com/docs/remote-connections)

## Codex 移动端的优势

- **从手机启动任务：** 选择 Cloud 和环境，或已连接的电脑和项目，然后描述任务。
- **在工作进行时引导它：** 打开任务，跟进其进度，并发送新指令，无需回到办公桌。
- **批准请求的操作：** 在 Codex 于你已连接的电脑上继续之前，审查请求的命令和操作。
- **审查结果：** 检查响应、已更改的文件、差异和测试结果，然后决定下一步做什么。

## 在移动端开始使用

连接你的电脑、批准访问，并启动你的第一个任务。

1. **在你的电脑上开始设置。** 在你的 Mac 或 Windows PC 上打开 ChatGPT 桌面 app。转到 **Settings** > **Connections** > **Control this Mac or PC**，然后选择 **Set up** 或 **Add**。批准远程访问并完成任何要求的验证。
2. **扫描二维码。** 用手机扫描代码，登录同一个 ChatGPT 账号和工作区，并批准连接。只连接你拥有且信任的设备。
3. **从手机开始工作。** 在 iOS 的 ChatGPT 移动 app 中，打开 **Codex** 选择你已连接的电脑，并启动或继续任务。如果你的移动 app 仍显示 Remote，改为打开它。保持你的电脑唤醒并在线。

## 随时随地保持工作推进

在手机上启动、批准和审查任务。Codex 在你的组织的安全策略下运行工作。

### 1. 查看各主机上的任务

跟进 Cloud 中和已连接电脑上的活动任务，接续现有对话，并查看何时需要你的输入。

> 插图：Codex 移动端任务列表，展示 Cloud 和已连接的电脑

### 2. 批准请求

在 Codex 在你已连接的电脑上继续工作之前，审查命令和请求的操作。

> 插图：Codex 移动端针对终端命令的审批请求

### 3. 审查已更改的代码

在决定下一步之前，在手机上检查已更改的文件和差异。

> 插图：Codex 移动端的已更改文件审查，带代码差异

### 4. 启动新任务

选择 Cloud 和环境，或已连接的电脑和项目，然后描述任务。

> 插图：Codex 移动端针对已连接电脑的新任务输入框

## 探索设置与安全

了解电脑要求、设备管理、权限和故障排除。

[阅读远程连接指南](https://learn.chatgpt.com/docs/remote-connections)
