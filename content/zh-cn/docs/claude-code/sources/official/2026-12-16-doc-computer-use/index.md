---
title: "文档：在 CLI 中使用 computer use"
linkTitle: "CLI computer use"
date: 2026-12-16
originalTitle: "Let Claude use your computer from the CLI"
sourceUrl: "https://code.claude.com/docs/en/computer-use"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [功能更新, 运行环境, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code CLI 的 computer use 让 Claude 打开应用、点击、输入并查看 macOS 屏幕，可用于构建并验证原生应用、端到端 UI 测试、调试视觉布局问题或操作仅有 GUI 的工具。它要求 macOS 14 或更新版本和交互式会话，适用于 Pro、Max、Ultra 套餐，Team 和 Enterprise 为 public beta 且需 Claude Code v2.1.336 或之后并由 Owner 开启；通过 /mcp 启用内置 computer-use MCP 服务器并授予 Accessibility 与 Screen Recording 权限，不适用于 -p 非交互模式或 Amazon Bedrock 等第三方提供商。每个会话首次控制某应用时需按应用批准（Allow for this session 或 Deny），终端/IDE、Finder、System Settings 等高影响应用会显示额外警告，浏览器和交易平台仅可查看、终端和 IDE 仅可点击；同一时间只有一个会话能控制电脑，其他可见应用在工作时隐藏、终端窗口不进入截图，16 英寸 MacBook Pro 的 Retina 截图从 3456×2234 自动缩小到约 1372×887 且没有设置可改。安全上 computer use 直接运行在真实桌面上而非沙箱，提供按应用批准、sentinel 警告、终端不进入截图、全局 Esc 停止和锁文件；CLI 仅支持 macOS，与 Desktop（macOS 和 Windows）共用引擎，但启用方式、拒绝应用列表（需 v2.1.339 或之后）和自动取消隐藏有所不同。

**保留理由**：说明 CLI 中 computer use 的平台与套餐要求、按应用审批与控件层级、屏幕隐藏/截图缩放/单会话锁等运行机制，以及相对 Desktop 的差异，是配置和安全评估该功能的参考。

---

> 在 Claude Code CLI 中启用计算机使用（computer use），让 Claude 可以在 macOS 上打开应用、点击、输入并查看你的屏幕。无需离开终端即可测试原生应用、调试视觉问题并自动化仅提供 GUI 的工具。

> [!NOTE]
>
> 在 CLI 中，计算机使用需要 macOS 14 或更高版本以及交互式会话。计算机使用适用于 Pro、Max 和 Ultra 计划，并在 Team 和 Enterprise 计划上处于公开测试版（public beta）。在 Team 和 Enterprise 上，需要 Claude Code v2.1.336 或更高版本，并且必须由 Owner 为你的组织开启计算机使用。

计算机使用让 Claude 可以像你一样打开应用、控制屏幕并在你的机器上工作。在 CLI 中，Claude 可以在编写代码的同一个对话里编译一个 Swift 应用、启动它、逐个点击每个按钮，并对结果截图。

本页介绍计算机使用在 CLI 中如何工作。macOS 或 Windows 上的 Desktop 应用见 [Desktop 中的计算机使用](https://code.claude.com/docs/en/desktop.md#let-claude-use-your-computer)。

## 用计算机使用可以做什么

计算机使用处理需要图形界面（GUI）的任务：任何你通常不得不离开终端手动完成的事情。

* **构建并验证原生应用**：让 Claude 构建一个 macOS 菜单栏应用。Claude 会编写 Swift 代码、编译它、启动它，并逐个点击每个控件以验证它在你打开之前就能正常工作。
* **端到端界面（UI）测试**：让 Claude 指向一个本地 Electron 应用并说「测试引导流程」。Claude 打开应用、点击完成注册并截取每一步的屏幕截图。不需要 Playwright 配置，不需要测试框架。
* **调试视觉和布局问题**：告诉 Claude「模态框在窄窗口中会被裁剪」。Claude 调整窗口大小，复现 bug，截取屏幕截图，修补 CSS 并验证修复。Claude 能看到的和你看到的一样。
* **操作仅有 GUI 的工具**：与设计工具、硬件控制面板、iOS Simulator 或没有 CLI 或 API 的专有应用交互。

## 计算机使用何时适用

Claude 有几种方式与应用或服务交互。计算机使用是覆盖面最广、也最慢的方式，因此 Claude 会先尝试最精确的工具：

* 如果你有该服务的 [MCP 服务器](https://code.claude.com/docs/en/mcp.md)，Claude 会使用它。
* 如果任务是 shell 命令，Claude 会使用 Bash。
* 如果任务是浏览器工作，并且你已配置 [Claude in Chrome](https://code.claude.com/docs/en/chrome.md)，Claude 会使用它。
* 如果以上都不适用，Claude 会使用计算机使用。

屏幕控制保留给其他方式都无法触及的对象：原生应用、诸如 iOS Simulator 的模拟器，以及没有 API 的工具。

## 启用计算机使用

计算机使用以一个名为 `computer-use` 的内置 MCP 服务器形式提供。它默认关闭，直到你启用它。

如果 Claude Code 在任务期间询问 **Turn on computer use?**，选择 **Turn on** 即可在你所有项目中允许它，除非你在某个项目中已在 `/mcp` 中禁用它。然后在下面最后一步授予 macOS 权限。如果你选择其他任一答案，计算机使用保持关闭：

* **Not now**：Claude Code 以后可以再次询问
* **Turn off**：在你于 `/mcp` 中启用计算机使用之前，Claude Code 不会在任何项目中再次询问

要自行开启它，请在 `/mcp` 将 `computer-use` 显示为已禁用的任何项目中执行以下步骤：

**1. 打开 MCP 菜单**

在交互式 Claude Code 会话中运行：

```text
/mcp
```

在服务器列表中找到 `computer-use`。它显示为已禁用。

**2. 启用服务器**

选择 `computer-use` 并选择 **Enable**。如果 Claude Code 询问 **Turn on computer use?**，选择 **Turn on**。

**3. 授予 macOS 权限**

Claude 第一次尝试使用你的电脑时，你会看到一个提示，要求授予两项 macOS 权限：

* **Accessibility**：让 Claude 可以点击、输入和滚动
* **Screen Recording**：让 Claude 可以查看你屏幕上的内容

该提示包含打开相关 System Settings 面板的链接。授予两项权限，然后在提示中选择 **Try again**。授予 Screen Recording 后，macOS 可能要求你重启 Claude Code。

设置完成后，让 Claude 做一些需要 GUI 的事情：

```text
Build the app target, launch it, and click through each tab to make
sure nothing crashes. Screenshot any error states you find.
```

## 按会话批准应用

启用 `computer-use` 服务器并不会让 Claude 访问你机器上的每个应用。在一个会话中 Claude 第一次需要某个特定应用时，你的终端中会出现提示，显示：

* Claude 想要控制哪些应用
* 请求的任何额外权限，例如剪贴板访问
* Claude 工作期间将隐藏多少个其他应用

选择 **Allow for this session** 或 **Deny**。

影响范围较广的应用会在提示中显示额外警告，让你知道批准它们会授予什么：

| 警告 | 适用于 |
| :- | :- |
| 可以在你的电脑上运行命令 | Terminal、iTerm、VS Code、Warp 以及其他终端和 IDE |
| 可以打开、更改或删除任何文件，并运行应用和脚本 | Finder |
| 可以更改系统设置 | System Settings |

批准 Finder 可让 Claude 点击桌面、Dock 或 Finder 窗口。

Claude 的控制级别也因应用类别而异：浏览器和交易平台仅可查看，终端和 IDE 仅可点击，大多数其他应用为完全访问。关于每个级别让 Claude 能做什么，见 [Desktop 中的应用权限](https://code.claude.com/docs/en/desktop.md#app-permissions)。

## Claude 如何在你的屏幕上工作

了解这一流程有助于你预料 Claude 会做什么以及如何干预。

### 一次只有一个会话

同一时间只有一个会话可以使用你的电脑。会话在第一次执行计算机使用操作时取得锁，并在会话退出时释放，而不是在任务完成时释放。第二个会话的计算机使用会失败，错误中会指出持有锁的会话。请先退出那个会话。

### Claude 工作期间应用会被隐藏

当 Claude 开始控制你的屏幕时，其他可见应用会被隐藏，因此 Claude 只与你批准的应用交互。你的终端窗口保持可见，并被排除在屏幕截图之外，因此你可以观看会话，而 Claude 永远不会看到它自己的输出。

当 Claude 完成本轮工作时，隐藏的应用会自动恢复。

### 屏幕截图会自动缩小

Claude Code 会在把每张屏幕截图发送给模型之前将其缩小。你不需要在 Retina 或其他高分辨率显示器上降低显示分辨率或调整窗口大小。一台 16 英寸 MacBook Pro 在原生 Retina 分辨率下以 3456×2234 截取，并缩小到约 1372×887，同时保持宽高比。

没有设置可以更改目标尺寸。如果缩小后屏幕上的文字或控件对 Claude 来说太小而无法阅读，请在应用中增大它们的大小，而不是更改显示分辨率。

### 随时停止

要停止本轮并恢复隐藏的应用，请按 `Esc`。如果 Claude 继续工作，请在终端中按 `Ctrl+C`。会话会一直持有[计算机使用锁](#one-session-at-a-time)，直到它退出。

## 安全与信任边界

> [!WARNING]
>
> 与[沙箱化的 Bash 工具](https://code.claude.com/docs/en/sandboxing.md)不同，计算机使用运行在你的实际桌面上，并可访问你批准的应用。Claude 会检查每个操作，并标记来自屏幕内容的潜在提示注入（prompt injection），但信任边界不同。最佳实践见[计算机使用安全指南](https://support.claude.com/en/articles/14128542)。

内置的防护措施无需配置即可降低风险：

* **按应用批准**：Claude 只能控制你在当前会话中批准过的应用。
* **Sentinel 警告**：授予 shell、文件系统或系统设置访问权限的应用会在你批准前被标记。
* **终端排除在屏幕截图之外**：Claude 永远不会看到你的终端窗口，因此你会话中的屏幕提示无法反馈给模型。
* **全局逃逸**：你可以在任意位置按 `Esc` 来[停止正在执行的操作](#stop-at-any-time)。
* **锁文件**：同一时间只有一个会话可以控制你的机器。

## 示例工作流

这些示例展示了将计算机使用与编码任务结合的常见方式。

### 验证原生构建

对 macOS 或 iOS 应用做出更改后，让 Claude 一次完成编译和验证：

```text
Build the MenuBarStats target, launch it, open the preferences window,
and verify the interval slider updates the label. Screenshot the
preferences window when you're done.
```

Claude 运行 `xcodebuild`，启动应用，与 UI 交互，并报告它的发现。

### 复现布局 bug

当视觉 bug 只在某些窗口尺寸下出现时，让 Claude 找出它：

```text
The settings modal clips its footer on narrow windows. Resize the app
window down until you can reproduce it, screenshot the clipped state,
then check the CSS for the modal container.
```

Claude 调整窗口大小，捕获损坏状态，并读取相关样式表。

### 测试模拟器流程

无需编写 XCTest 即可驱动 iOS Simulator：

```text
Open the iOS Simulator, launch the app, tap through the onboarding
screens, and tell me if any screen takes more than a second to load.
```

Claude 像你用鼠标一样控制模拟器。此流程适用于 CLI；在 Desktop 应用中，同样的请求会打开 [iOS Simulator 窗格](https://code.claude.com/docs/en/desktop-ios-simulator.md)而不是屏幕控制。

## 与 Desktop 应用的差异

CLI 和 Desktop 界面共享同一个计算机使用引擎，只有一些差异：

| 功能 | Desktop | CLI |
| :- | :- | :- |
| 平台 | macOS 和 Windows | 仅 macOS |
| 启用 | [设置](https://code.claude.com/docs/en/desktop.md#enable-computer-use)中的开关 | 在 `/mcp` 中启用 `computer-use` |
| 你拒绝的应用 | 在[设置](https://code.claude.com/docs/en/desktop.md#app-permissions)中的 **Denied apps** 下设置 | 使用 Desktop 应用的列表。需要 Claude Code v2.1.339 或更高版本。 |
| 自动取消隐藏开关 | 可选 | 始终开启 |

## 故障排查

### 「Computer use is in use by another Claude session」

另一个 Claude Code 会话持有锁，并且会一直持有到它退出。请退出那个会话。如果另一个会话崩溃了，当 Claude 检测到该进程不再运行时，锁会自动释放。

### macOS 权限提示反复出现

授予 Screen Recording 后，macOS 有时要求重启发起请求的进程。完全退出 Claude Code 并启动一个新会话。如果提示仍然存在，打开 **System Settings > Privacy & Security > Screen Recording**，确认你的终端应用已列出并已启用。

### `computer-use` 不出现在 `/mcp` 中

该服务器只出现在符合条件的设置中。请检查：

* 你使用的是 macOS 14 或更高版本。在 Windows 上，请改用 [Desktop 中的计算机使用](https://code.claude.com/docs/en/desktop.md#let-claude-use-your-computer)。
* 你的计划[包含计算机使用](https://code.claude.com/docs/en/feature-availability.md#availability-by-subscription-plan)。运行 `/status` 确认你的订阅。
* 你通过 claude.ai 进行身份验证。计算机使用不适用于 Amazon Bedrock、Google Cloud 的 Agent Platform 或 Microsoft Foundry 等第三方提供商。如果你完全通过第三方提供商访问 Claude，则需要单独的 claude.ai 账户才能使用此功能。
* 你处于交互式会话中。计算机使用在带 `-p` 标志的非交互模式下不可用。
* 在 Team 或 Enterprise 上，你已更新到 Claude Code v2.1.336 或更高版本。运行 `claude --version` 检查，如果更旧请[更新 Claude Code](https://code.claude.com/docs/en/setup.md#update-claude-code)。
* 在 Team 或 Enterprise 上，Owner 已为你的组织开启计算机使用。请 Owner 确认你有访问权限，然后启动一个新会话。如果 `computer-use` 仍然缺失，再启动另一个会话。

## 另请参见

* [Desktop 中的计算机使用](https://code.claude.com/docs/en/desktop.md#let-claude-use-your-computer)：同样能力，配有图形化设置页面
* [Claude in Chrome](https://code.claude.com/docs/en/chrome.md)：面向基于网页任务的浏览器自动化
* [MCP](https://code.claude.com/docs/en/mcp.md)：将 Claude 连接到结构化工具和 API
* [沙箱（Sandboxing）](https://code.claude.com/docs/en/sandboxing.md)：Claude 的 Bash 工具如何隔离文件系统和网络访问
* [计算机使用安全指南](https://support.claude.com/en/articles/14128542)：安全使用计算机使用的最佳实践
