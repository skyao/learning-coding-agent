---
title: "IDE 浏览器概览"
linkTitle: "IDE 浏览器"
date: 2026-12-16
originalTitle: "IDE browser overview"
sourceUrl: "https://antigravity.google/docs/ide/browser/"
altUrls: ["https://antigravity.google/docs/ide/browser.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：在 Antigravity IDE（v2.6.0+）和 Google Antigravity VS Code 扩展（v1.9.0+）中，agent 可通过 /browser 打开、读取并操作本地 Google Chrome，用于测试本地开发站点、阅读文档和验证视觉改动。该功能把任务委派给 browser 子代理，由它通过 Antigravity IDE 用 npx 启动的 Chrome DevTools MCP server 驱动 Chrome：需要在 PATH 中有 npx（安装 Node.js）、在同一台机器上运行 Chrome 144 或更高版本并在 chrome://inspect/#remote-debugging 开启远程调试，运行后在 Chrome 弹窗出现时于 60 秒内点击 Allow。由于 MCP server 与工作区 agent 进程同机运行，仅本地工作区可用，在 Remote-SSH、Dev Containers 或云端工作站会话中远程 agent host 无法连接本地 Chrome。连接后可导航页面、点击与填写表单、检查控制台消息和网络请求、运行性能追踪和 Lighthouse 审计、截图以及可选录制 WebM 交互视频，但共享单个 Chrome 连接和活动配置文件，一次只能运行一个浏览器会话；设置中提供 Enable Browser Tools 开关、Browser Javascript Execution Policy（Request Review 默认、Always Proceed 或 Disabled）以及 Browser Actuation Rules 对打开 URL 与下载文件的站点允许/拒绝配置。Antigravity App 在 v2.30.0+ 的个人 Google 账号下另有内置侧栏浏览器、自然语言自动调用等零配置自动化，IDE 不包含内置浏览器。

**保留理由**：说明 IDE 与扩展中 /browser 的版本要求、本地 Chrome 准备步骤、仅本地工作区限制、子代理能力和三项浏览器设置，并区分其与 Antigravity App 内置浏览器的差异。

---

IDE 浏览器概览

适用于：IDE 扩展、Antigravity IDE

在 Antigravity IDE（`v2.6.0+`）和 Google Antigravity VS Code 扩展（`v1.9.0+`）中，智能体可以通过 [`/browser`](https://antigravity.google/docs/commands/browser) 打开、读取并操作本地 Google Chrome 浏览器，以测试本地开发站点、阅读文档和验证视觉更改。

提示

寻找零设置的内置浏览器自动化？内置侧边栏浏览器、自然语言自动调用、并行浏览器标签页、实时动画光标以及暂停并恢复的登录交接仅在 **[Antigravity App](https://antigravity.google/docs/browser)**（`v2.30.0+`，个人 Google 账号）中提供。Antigravity IDE 不包含内置浏览器，当你调用 [`/browser`](https://antigravity.google/docs/commands/browser) 时始终在本地 Google Chrome 中运行浏览器任务。

* * *

## 先决条件和设置

在 Antigravity 面板中输入 [`/browser`](https://antigravity.google/docs/commands/browser) 后跟你的任务，即可将网页检查委派给 `browser` 子智能体（在 IDE 中，自然语言提示词不会自动启动浏览器子智能体）。该子智能体通过 Chrome DevTools MCP 服务器驱动你的本地 Google Chrome，Antigravity IDE 使用 `npx` 启动该服务器：

1.  安装 [Node.js](https://nodejs.org/)，使 `npx` 在 `PATH` 中可用。
2.  在与你的工作区**同一台机器**上打开 Google Chrome（版本 144 或更高），前往 `chrome://inspect/#remote-debugging`，并开启 **允许对此浏览器实例进行远程调试（Allow remote debugging for this browser instance）**（参见[设置 Chrome](https://antigravity.google/docs/commands/browser#set-up-chrome)）。
3.  在 Antigravity 面板中运行 `/browser <task>`，当 Chrome 询问是否允许远程调试时，在 60 秒内点击 **允许（Allow）**。

注意

**仅限本地工作区**：因为 Chrome DevTools MCP 服务器与工作区智能体进程一起运行，`/browser` 只在 Antigravity IDE 和 Google Chrome 运行在同一台计算机上的本地工作区中可用。在 Remote-SSH、Dev Containers 或云工作站会话中，远程智能体主机无法连接到你的本地机器上的 Chrome。

## 能力与设置

一旦连接到 Chrome，`browser` 子智能体可以导航页面、点击并填写表单、检查控制台消息和网络请求、运行性能追踪和 Lighthouse 审计、截图，并可选择将页面交互录制为 WebM 视频（参见[浏览器录制](https://antigravity.google/docs/ide/browser-recordings)）。因为 `/browser` 共享单个实时 Chrome 连接和你活动的 Chrome 配置文件（profile），请一次运行一个浏览器会话；参见 [Chrome 配置文件](https://antigravity.google/docs/ide/separate-chrome-profile)。

要控制子智能体可以做什么，点击状态栏中的 **Antigravity** 并选择 **打开设置（Open Settings）> Browser**（或点击 Antigravity 面板标题中的 **更多操作…（More Actions…）> 打开设置**，或从命令面板运行 **Antigravity: Open Settings**）：

*   **Enable Browser Tools**：打开或关闭智能体浏览器工具。
*   **Browser Javascript Execution Policy**：控制 `/browser` 子智能体是请求审阅（**Request Review**，默认）、自动运行（**Always Proceed**），还是阻止页面中的自定义 JavaScript（`evaluate_script`）（**Disabled**）。
*   **Browser Actuation Rules**：点击 **Edit** 配置允许和拒绝打开 URL 及下载文件的站点；参见[允许列表和拒绝列表](https://antigravity.google/docs/ide/allowlist-denylist)。
