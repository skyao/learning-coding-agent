---
title: "浏览器命令（/browser）"
linkTitle: "浏览器命令 /browser"
date: 2026-12-16
originalTitle: "Browser command (/browser)"
sourceUrl: "https://antigravity.google/docs/commands/browser/"
altUrls: ["https://antigravity.google/docs/commands/browser.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [多智能体, 扩展机制]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：`/browser` 把网页任务交给独立的 `browser` 子 agent，在隔离的上下文窗口中打开页面、操作应用、检查控制台与网络活动、截图并验证修复。该命令支持 Antigravity App、Antigravity CLI、IDE 扩展和 Antigravity IDE；个人 Google 账号的 App（`v2.30.0+`）使用内置侧边栏浏览器，CLI、IDE（`v2.6.0+`）及商业/企业账号改用 Chrome DevTools MCP 控制本机 Chrome（`v144+`），需先在 `chrome://inspect/#remote-debugging` 开启远程调试并在 60 秒内允许连接。通过 Chrome DevTools MCP 时可使用性能 trace、Lighthouse 审计、堆快照、设备与网络限速、`evaluate_script` 和可选的会话录制（CLI `v1.5.9+` 为 MP4）。使用 Gemini Enterprise 许可登录时浏览器访问默认关闭，需管理员在 Google Cloud 控制台开启 **Browser access**。App 的 **Settings > Browser** 下可设置 Browser Actuation Rules 和 **Browser Javascript Execution Policy**（默认 Request Review）。

**保留理由**：对比了 App 内置浏览器与 Chrome DevTools MCP 两种引擎的版本要求、能力差异、Chrome 远程调试步骤和浏览器权限策略设置，是 `/browser` 的完整运行条件说明。

---

浏览器命令（/browser）

适用于：Antigravity App、Antigravity CLI、IDE 扩展、Antigravity IDE

将网页任务直接交给 **`browser` 子智能体（subagent）**：打开页面、与正在运行的应用交互、检查控制台和网络活动、截取屏幕截图并验证视觉修复。

## 概述

许多开发任务的最后一步都在浏览器中完成：确认布局修复已渲染、复现控制台错误、端到端填写表单，或验证已登录流程。输入 `/browser` 会指示主智能体（main agent）将你的请求委派给专门的 `browser` 子智能体，在其自身隔离的上下文窗口中执行：

*   **Antigravity App（内置浏览器，个人 Google 账号 `v2.30.0+`）**：直接在 App 的内置侧边面板浏览器中运行，无需任何外部浏览器设置，支持跨并发子智能体的并行标签页、动画实时光标、一键 **Stop** 接管按钮，以及可暂停恢复的登录交接（sign-in handoff）。在这些账号上，主智能体也会根据自然语言提示词自动启动 `browser` 子智能体——除非你想强制运行浏览器子智能体，否则不必输入 `/browser`。完整的 App 走查和演示参见[浏览器使用](https://antigravity.google/docs/browser)。
*   **Antigravity CLI、Antigravity IDE（`v2.6.0+`），以及 Antigravity App 中的商业/企业账号（Chrome DevTools MCP）**：通过 Chrome DevTools MCP 服务器控制你正在运行的本地 Google Chrome（`v144+`），Antigravity 在调用 `/browser` 时会自动启动该服务器（在 CLI 和 IDE 中使用 `npx`，在 App 中使用其捆绑的 Node.js 运行时）。支持 Chrome DevTools 性能跟踪、Lighthouse 审计、堆快照、设备/网络限速、自定义脚本求值（`evaluate_script`），以及在与页面交互时可选录制会话（Antigravity CLI `v1.5.9+` 为 MP4；早期 CLI 版本和其他形态为 WebM）。Chrome 必须已在同一台机器上运行并启用远程调试；参见[设置 Chrome](#set-up-chrome)。

注意

如果你使用 Gemini Enterprise 许可登录，浏览器访问默认关闭。在你的管理员于 Google Cloud 控制台的 **Gemini Enterprise > Settings > AI developer tools** 中开启 **Browser access** 之前，`/browser` 不会出现在命令菜单中，而且即使你没有设置任何拒绝规则，Chrome DevTools MCP 工具（包括 Chrome DevTools 插件）也会因权限错误而失败。`/browser` 也支持本地工作区中的 Antigravity IDE（`v2.6.0+`）和 Google Antigravity VS Code 扩展（`v1.9.0+`）；参见 [IDE 浏览器概览](https://antigravity.google/docs/ide/browser)。

## 运行浏览器任务

输入 `/browser` 后跟任务内容。描述清晰的结束条件，让子智能体知道何时返回，例如「报告 X 是否渲染」或「截取 Y 的屏幕截图」。

### Antigravity App

在消息框中输入 `/browser`（或者，在 `v2.30.0+` 的个人 Google 账号上，用自然语言提出请求）：

```prompt
/browser Open http://localhost:3000, resize to a 390px-wide mobile viewport, verify the navigation drawer opens and closes, and capture a screenshot of each state
```

在个人 Google 账号（`v2.30.0+`）上，内置浏览器会在侧边面板中打开一个标签页，你可以实时观看子智能体工作，或点击 **Stop** 接管，也可以点击对话中的子智能体名称查看其步骤日志：

在 Antigravity App 中运行浏览器子智能体（通过 /browser，或在 v2.30.0+ 的个人账号上用自然语言）：观看子智能体在内置浏览器标签页中打开 localhost:5174/checkout，用实时动画光标复现计算错误，并在应用代码修复后验证更新后的总计。

要为屏幕截图添加评论，请让智能体将其保存到对话的产物中，或点击浏览器工具栏中的 **Add screenshot to conversation**。关于并行标签页和登录交接演示，参见[浏览器使用](https://antigravity.google/docs/browser)和[屏幕截图](https://antigravity.google/docs/screenshots)。

### Antigravity CLI

确保已启用 Chrome 远程调试（参见[设置 Chrome](#set-up-chrome)），然后在交互式提示词中输入命令：

```prompt
/browser Open http://localhost:3000/dashboard, verify that the analytics charts render, and report any console errors
```

按 Alt + J 或运行 [`/agents`](https://antigravity.google/docs/cli/commands/agents) 切换到子智能体的对话并观看其工作，或按 Ctrl + K 从主对话中批准站点请求。

## 设置 Chrome

提示

如果你使用个人 Google 账号登录 Antigravity App（`v2.30.0+`），请跳过本节——`/browser` 在内置浏览器中运行，无需设置 Chrome 或 Node.js。

在 Antigravity CLI、Antigravity IDE（`v2.6.0+`，或 Google Antigravity VS Code 扩展 `v1.9.0+`）中，或在 Antigravity App 中的商业或企业账号上运行 `/browser` 时，子智能体会连接到一台已经在与你工作区**同一本地机器**上运行的 Google Chrome（版本 144 或更高）（远程 SSH、Dev Container 和云工作站会话无法连接到本地计算机上的 Chrome）。它不会为你启动 Chrome，Chrome 也不需要登录。在运行 `/browser` 之前：

1.  **在 Antigravity CLI 或 IDE 中**：确保已安装 [Node.js](https://nodejs.org/)，以便 `npx` 在 `PATH` 中（用于启动 `chrome-devtools-mcp`；桌面版 Antigravity App 自带捆绑运行时）。
2.  打开 Google Chrome（`v144+`）。
3.  前往 `chrome://inspect/#remote-debugging`。
4.  开启 **Allow remote debugging for this browser instance**。

如果远程调试处于关闭状态，Antigravity 会显示 **Remote Debugging Required** 及这些步骤。当子智能体连接时，Chrome 会请你允许远程调试——在 60 秒内点击 **Allow**，以便子智能体连接到浏览器。在 [SSH 窗口](https://antigravity.google/docs/ssh)中，`/browser` 连接的是远程 SSH 主机上运行的 Chrome，而不是你本地计算机上的 Chrome。

## 浏览器子智能体可以做什么

两个浏览器引擎都能导航页面、点击、悬停、拖拽、输入、上传已批准的文件、捕获屏幕截图和页面快照、调整视口大小，以及检查控制台错误和网络请求。通过 Chrome DevTools MCP 连接到 Chrome 时，子智能体还会额外提供 DevTools 性能分析和审计工具：

| 能力 | 内置浏览器（App `v2.30.0+`，个人账号） | Chrome DevTools MCP（CLI、IDE，以及 App 商业/企业版） |
| --- | --- | --- |
| **导航与管理标签页** | 打开 URL、等待页面，并在并行隔离的标签页中运行多个 `browser` 子智能体。 | 打开 URL、创建或关闭页面、切换标签页，以及等待元素或文本。 |
| **与页面交互** | 点击、双击、右键点击、悬停、拖拽、滚动、按键、输入文本、选择选项，以及上传或下载已批准的文件，带实时光标可视化和 **Stop** 接管。 | 点击、悬停、拖拽、按键、输入文本、填写字段或表单、上传文件，以及处理对话框。 |
| **检查状态** | 捕获页面快照和屏幕截图，读取控制台消息和脱敏后的网络请求。 | 捕获无障碍快照和屏幕截图，列出控制台消息和网络请求，并录制可选的交互视频（Antigravity CLI `v1.5.9+` 为 MP4）。 |
| **调试、性能分析与模拟** | 调整视口大小并验证实时热重载变化，无需外部设置。 | 求值 JavaScript（`evaluate_script`）、运行性能跟踪和 Lighthouse 审计、获取堆快照，以及模拟慢速网络或 CPU 限速。 |

在 Antigravity App（`v2.30.0+`）中，打开 **Settings** > **Browser**，进入 **Browser Subagent** 部分配置浏览器权限：

*   **Browser Actuation Rules**：点击 **Edit** 管理 **Execute URLs**（子智能体可以不经询问打开的网站，或绝不能打开的网站）和 **Download files**（子智能体可从中下载文件的网站）。关于匹配规则、`localhost:port` 隔离和企业域名策略，参见[允许列表与拒绝列表](https://antigravity.google/docs/ide/allowlist-denylist)。
*   **Browser Javascript Execution Policy** _（仅 Chrome DevTools MCP）_：选择基于 Chrome 的子智能体是否可以在页面中运行自定义 JavaScript（`evaluate_script`）。**Request Review**（默认）会先请求你的批准，**Always Proceed** 不经询问即运行脚本，**Disabled** 则阻止运行。当内置浏览器智能体处于活动状态时，不会使用任意页面内 JavaScript 执行，因此该设置会隐藏。

如果你的组织的管理员已禁用浏览器子智能体，该部分会显示一条通知而不是这些设置。在 Antigravity IDE（`v2.6.0+`）中，点击状态栏中的 **Antigravity**，选择 **Open Settings** > **Browser** 管理相同的控件；参见 [IDE 浏览器概览](https://antigravity.google/docs/ide/browser)。

## 示例任务

以下提示词展示典型的 `/browser` 工作流：

*   **验证 UI 修复**：
    
    ```prompt
    /browser Reload http://localhost:5173/settings and confirm the save button is no longer disabled after editing the display name
    ```
    
*   **复现控制台错误**：
    
    ```prompt
    /browser Go to http://localhost:3000/checkout, add any item to the cart, and report the full text and stack of any console errors
    ```
    
*   **检查响应式与慢速网络行为**：
    
    ```prompt
    /browser Load http://localhost:3000 with a Slow 3G network profile and a 375px viewport, then screenshot the hero section once it finishes loading
    ```
    
*   **调研文档**：
    
    ```prompt
    /browser Open the Astro docs for content collections and summarize how to define a schema with zod
    ```
    

## 后续步骤

探索相关文档：

*   [验证与护栏](https://antigravity.google/docs/learn/verification-and-guardrails)：将单元测试、实时浏览器检查和权限规则搭配使用，交付可靠的代码。
*   [构建可玩的 3D 浏览器世界](https://antigravity.google/docs/learn/build-3d-browser-world)：尝试一个用 `/browser` 验证实时 WebGL 场景的分步构建指南。
*   [浏览器使用](https://antigravity.google/docs/browser)：观看 Antigravity App 中的实时内置浏览器工作流、并行浏览器标签页、登录交接和浏览器设置。
*   [子智能体](https://antigravity.google/docs/subagents)：了解内置和自定义子智能体如何在隔离上下文中运行。
*   [权限](https://antigravity.google/docs/permissions)：控制哪些浏览器工具自动运行，哪些会先询问。
*   [产物](https://antigravity.google/docs/artifacts)：查找子智能体生成的屏幕截图和会话录制。
*   [斜杠命令概览](https://antigravity.google/docs/slash-commands)：浏览所有可用的斜杠命令。
