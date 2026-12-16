---
title: "Chrome 配置文件"
linkTitle: "Chrome 配置文件"
date: 2026-12-16
originalTitle: "Chrome profile"
sourceUrl: "https://antigravity.google/docs/ide/separate-chrome-profile/"
altUrls: ["https://antigravity.google/docs/ide/separate-chrome-profile.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全, 产品形态]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：说明浏览器子 agent 在不同运行位置使用的浏览器配置文件差异。Antigravity App 内置浏览器（个人 Google 账号，`v2.30.0+`）在侧边栏内运行，并为每个 Antigravity 账号维护独立持久的 cookie 配置文件；而通过 `/browser` 连接 Google Chrome 的模式（Antigravity IDE、Antigravity CLI 以及 App 中的 business/enterprise 账号）不创建单独配置文件，而是通过 Chrome 远程调试连接本机已运行的 Chrome，因此共享日常浏览的 cookie 和登录状态。连接步骤要求打开 Chrome 144 或更高版本，在 `chrome://inspect/#remote-debugging` 开启远程调试，并在 60 秒内点击允许，浏览器须与工作区在同一台本机。App 的浏览历史可在 Settings > Browser 中清除，Antigravity IDE 没有内置浏览器。

**保留理由**：交代两种浏览器后端的 cookie 隔离差异、Chrome 远程调试的开启步骤和版本要求，以及共享登录态带来的站点授权范围问题。

---

Chrome 配置文件

适用于：Antigravity App、IDE 扩展、Antigravity IDE

浏览器子智能体使用哪个浏览器配置文件取决于它的运行位置：

*   **Antigravity App 内置浏览器（个人 Google 账号，`v2.30.0+`）**：浏览器子智能体直接在 App 内置的侧面板浏览器中运行，而不是在 Google Chrome 中运行。它为每个 Antigravity 账号维护一个隔离的、持久的 cookie 配置文件，与 Chrome 分开；参见[浏览器使用](https://antigravity.google/docs/browser)。
*   **通过 [`/browser`](https://antigravity.google/docs/commands/browser) 使用 Google Chrome（Antigravity IDE、Antigravity CLI，以及 Antigravity App 中的 business/enterprise 账户）**：子智能体不会创建单独的 Chrome 配置文件。相反，它通过 Chrome 的远程调试连接到你的电脑上已在运行的 Google Chrome，并在该浏览器中工作。

由于基于 Chrome 的 `/browser` 子智能体在你的 Chrome 中工作，它与你的日常 Chrome 浏览共享相同的 cookie 和登录状态。它可以在你已登录的网站上打开页面，因此只允许你希望它操作的网站。详情请参阅[允许列表与拒绝列表](https://antigravity.google/docs/ide/allowlist-denylist)。

## 将子智能体连接到 Chrome

1.  打开 Google Chrome（版本 144 或更高）。
2.  转到 `chrome://inspect/#remote-debugging`。
3.  打开 **Allow remote debugging for this browser instance**。

当子智能体连接时，Chrome 会询问是否允许远程调试——在 60 秒内点击 **Allow**。Chrome 必须与你的工作区运行在同一台本地机器上（在 Antigravity IDE 或 CLI 中，还必须已安装 Node.js，以便 `npx` 在你的 `PATH` 中）。详情请参阅[设置 Chrome](https://antigravity.google/docs/commands/browser#set-up-chrome)。

## Antigravity App 中的内置浏览器配置文件

Antigravity App 的内置浏览器在侧面板中打开网页，为你使用的每个 Antigravity 账号维护各自的 cookie 和登录状态，并在标签页切换和应用重启之间保持。要清除访问过的 URL 和自动补全建议，请转到 **Settings** > **Browser**（`v2.30.0+`）> **Built-in Browser**，然后点击 **Browsing History** 旁边的 **Clear**。要清除特定站点的 cookie 和存储，请点击地址栏中的连接安全图标，并选择 **Cookies and site data** > **Clear cookies and site data**。Antigravity IDE 不包含内置浏览器。
