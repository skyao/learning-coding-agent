---
title: "浏览器使用"
linkTitle: "浏览器使用"
date: 2026-12-14
originalTitle: "Browser use"
sourceUrl: "https://antigravity.google/docs/browser/"
altUrls: ["https://antigravity.google/docs/browser.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：Antigravity 智能体可打开网页、与运行中的应用交互、检查控制台错误和失败的网络请求、截图并在完成任务前验证视觉修复。App 内置浏览器智能体在 v2.30.0+ 面向个人 Google 账号（Free、Plus、Google AI Pro、Google AI Ultra）逐步推出，无需额外浏览器或设置，但不适用于企业账号和 SSH 工作区窗口；CLI、App 的企业账号及 IDE 中则通过 /browser 调用基于本地 Chrome v144+ 与 Chrome DevTools MCP 的浏览器子智能体。每个 browser 子智能体使用独立上下文窗口，默认运行在 Gemini Flash 模型上，若 Flash 配额耗尽则停止并询问用户而非自动切换模型。App 内置浏览器支持并行标签页（每个子智能体独占标签且不能操作他人标签）、不抢占焦点、Stop 接管按钮以及登录暂停后恢复的交接流程，并维护按 Antigravity 账号隔离的持久 Cookie 配置。安全护栏包含 execute_url 站点导航审批（localhost 按端口隔离、敏感 Google 子域需独立规则）、单次文件上传确认（每次最多 20 个文件、每个 50 MiB、总计 100 MiB，即使在 Turbo 下也需确认）、download_url 下载审批与可执行/脚本/活动标记文件类型自动拦截，以及禁止凭据/支付/CAPTCHA 输入、屏蔽付款与登录 iframe、剥离日志中的 Cookie 与认证头等始终生效的保护。

**保留理由**：对比各入口的浏览器后端与配置要求，说明子智能体模型与配额行为、并行标签与登录接管细节，以及上传配额、下载类型黑名单、Turbo 例外项等具体安全限制。

---

浏览器使用

适用于：Antigravity App、Antigravity CLI、Web、IDE 扩展、Antigravity IDE

在 Google Antigravity 中，智能体可以打开网页、与你正在运行的应用交互、检查控制台错误和失败的网络请求、截图，并在完成任务前验证视觉修复。

注意

**各入口和账号的可用性**：

*   **内置浏览器智能体（Antigravity App `v2.30.0+`）**：在 macOS、Windows 和 Linux 上面向 **个人 Google 账号**（Free、Plus、Google AI Pro 和 Google AI Ultra 套餐）逐步推出。无需单独安装或设置浏览器。尚未面向商业或企业账号或 SSH 工作区窗口提供。远程环境内的浏览器自动化参见[远程智能体](https://antigravity.google/docs/remote-agents#browser-use)。
*   **Chrome DevTools 浏览器子智能体（[`/browser`](https://antigravity.google/docs/commands/browser)）**：在 **Antigravity CLI**、Antigravity App 中的商业和企业账号（除非被管理员禁用），以及 [Antigravity IDE](https://antigravity.google/docs/ide/browser) 的本地工作区（`v2.6.0+`，以及 Google Antigravity VS Code 扩展 `v1.9.0+`）中可用。手动**内置浏览器**侧面板在所有桌面端 Antigravity App 账号（`v2.26.0+`）上可用。

Antigravity App 中的浏览器使用：让智能体试玩测试本地 checkout 页面，观察浏览器子智能体在内置浏览器中打开 localhost:5174/checkout 并复现一个计算错误，检查代码修复后的 Review 差异，并验证更新后的总计且控制台零错误。

* * *

## 启动浏览器任务

### Antigravity App

#### 用自然语言提问或运行 `/browser`

使用个人 Google 账号登录时（`v2.30.0+`），你不需要先设置 Chrome 或输入斜杠命令。在消息框中描述你想验证、测试或研究的内容，主智能体就会在内置浏览器中自动启动一个 `browser` 子智能体：

```prompt
Playtest Annual billing with promo code LAUNCH15 on http://localhost:5174/checkout, fix any bug you hit, and verify the updated total in the browser.
```

你也可以随时显式调用 [`/browser`](https://antigravity.google/docs/commands/browser)，将请求直接发给浏览器子智能体：

```prompt
/browser Open http://localhost:3000, switch to a 390px mobile viewport, verify that the navigation drawer opens and closes cleanly, and report any console errors.
```

任务运行时，内置浏览器会保持在你对话旁边的侧面板中打开——例如实时打开 `https://antigravity.google` 以验证首屏布局、主要按钮和导航链接，同时内联报告控制台和网络检查结果：

![Antigravity App 在内置浏览器侧面板中实时验证 antigravity.google，旁边是智能体对话和 Gemini 4 Neon Medium 消息框](images/img-01-e75d48.webp)

对于可通过静态文档文本回答的快速问题，智能体会直接读取页面而不打开浏览器标签页。当任务需要实时渲染、点击或表单输入、响应式布局检查、视觉截图、控制台或网络检查，或需要访问你已登录的页面时，它才会委派给 `browser` 子智能体。

注意

**检查当前启用的是哪个浏览器后端**：打开 **设置** > **浏览器**，查看 **浏览器操作规则** 下方。当内置浏览器智能体在你的账号上活跃时，会显示「它运行在内置浏览器中，因此无需单独安装浏览器。」在商业和企业账号上——或者如果逐步推出尚未覆盖你的个人账号，或者你使用的版本早于 `v2.30.0`——会显示「需要 Google Chrome」，此时输入 [`/browser`](https://antigravity.google/docs/commands/browser) 会连接到已开启远程调试的本地 Google Chrome（参见[设置 Chrome](https://antigravity.google/docs/commands/browser#set-up-chrome)）。

#### 模型使用

每个 `browser` 子智能体都在其独立的上下文窗口中运行，因此页面快照和截图不会挤占你的主对话：

*   **默认模型**：浏览器子智能体默认运行在 Gemini Flash 模型上，以保持 UI 交互快速并节省更高级别配额。若要在模型选择器中的特定模型上运行浏览器子智能体，请在提示中提出要求。
*   **配额回退**：如果 Gemini Flash 配额耗尽或不可用，智能体将停止并询问你希望如何继续，而不是自动切换到另一个模型。

### Antigravity CLI

#### 连接 Chrome 并运行 `/browser`

在 Antigravity CLI 中，`browser` 子智能体通过 Chrome DevTools MCP 服务器（使用 `npx` 启动）驱动同一台机器上的本地 Google Chrome（版本 144 或更高）：

1.  确保运行 `agy` 的机器上已安装 [Node.js](https://nodejs.org/)（`npx` 在你的 `PATH` 中）和 Google Chrome（`v144+`）。
2.  打开 Google Chrome 并访问 `chrome://inspect/#remote-debugging`。
3.  打开 **允许对此浏览器实例进行远程调试**。
4.  在你的 `agy` 会话中，运行 `/browser`，后跟任务和明确的完成检查：
    
    ```prompt
    /browser Open http://localhost:3000/dashboard, verify that the analytics charts render, and report any console or failed network requests.
    ```
    
5.  当 Chrome 提示你允许远程调试时，请在 60 秒内点击 **允许**。
6.  运行 [`/agents`](https://antigravity.google/docs/cli/commands/agents) 或按 Alt + J 监控浏览器子智能体或响应站点权限提示，或按 Ctrl + K 从主对话中批准待处理的请求。

有关 Chrome 中 DevTools 性能分析、Lighthouse 和模拟功能的完整列表，参见[浏览器命令（`/browser`）](https://antigravity.google/docs/commands/browser)指南。

* * *

## 观看、并行浏览和接管

在 Antigravity App 中，内置浏览器位于[侧面板](https://antigravity.google/docs/side-panel)中，紧挨着你的对话，因此你可以看到每次点击、滚动和输入的发生过程：

*   **标签页和光标指示器**：当智能体控制一个标签页时，标签页的图标会变成智能体光标箭头（页面加载时带有旋转圆环）。在页面上，动画光标会在目标之间移动，适应滚动和输入，并显示描述当前步骤的状态胶囊（或在子智能体规划下一步时显示 **思考中…**）。
*   **不抢占焦点**：浏览器子智能体运行时不会把键盘焦点从你的对话输入框或其他标签页抢走。在智能体控制的标签页内滚动或点击不会中止运行，打开你自己的手动标签页也能正常工作。
*   **前台标签页保护**：如果你在智能体开始浏览时正在侧面板中阅读某个标签页，新的浏览器子智能体会在后台打开自己的标签页，而不会导航离开你正在查看的页面。

### 运行并行浏览器标签页

对于多页面审计、环境比较或广泛的文档扫描，智能体可以并发启动多个 `browser` 子智能体。每个子智能体在侧面板中拥有自己的专用标签页，并且不能导航、检查或关闭另一个子智能体的标签页，也不能关闭你自己打开的标签页。

Antigravity App 中的并行浏览器子智能体：三个浏览器子智能体同时打开 Pricing、Docs 和 Changelog 标签页，以发现配额不匹配问题；与此同时，你在对话中键入后续提示而不会失去焦点。

### 暂停、接管和登录

*   **停止并接管**：点击任何智能体控制标签页底部的红色 **停止** 按钮，立即停止该浏览器子智能体并将标签页交还给你手动控制（**浏览器：你已接管**）。停止主对话也会停止其活跃的浏览器子智能体。
*   **登录并继续**：内置浏览器会为你在 Antigravity 中登录的每个账号保留一个隔离的持久 Cookie 配置——与你的 Chrome 配置分开——因此你的站点会话在标签页之间以及应用重启后都能保持登录。当浏览器任务遇到 Google Sign-In、第三方 OAuth 或 SSO 提供商（例如 Microsoft、Apple、Okta 或 Auth0）、多因素认证、通行密钥提示或 CAPTCHA 时：
    1.  智能体会在内置浏览器标签页中保持登录页面打开，暂停并请你完成登录。
    2.  直接在该标签页中登录（或提前在任何内置浏览器标签页中登录）。
    3.  在对话中回复——例如 `Signed in, continue`——浏览器子智能体就会重新接管已认证的标签页，并从停止处继续。

* * *

## 手动使用内置浏览器

你可以在任何桌面端账号上使用 Antigravity App 的内置浏览器来预览本地服务器、在代码旁边阅读文档，并将页面上下文发回给智能体：

*   **打开页面或标签页**：
    *   点击智能体响应或 artifact 中的链接，在内置浏览器中打开它。
    *   按住 Cmd（macOS）或 Ctrl（Windows 和 Linux）并点击链接——或中键点击——在**后台**内置浏览器标签页中打开它（`v2.30.0+`）。按住 Cmd + Shift（macOS）或 Ctrl + Shift（Windows 和 Linux）在新**前台**标签页中打开它。
    *   按住 Shift（或 macOS 上的 Option / Windows 和 Linux 上的 Alt）并点击链接，在系统的**默认外部浏览器**中打开它（`v2.30.0+`）。
    *   按 Cmd + T（macOS）或 Ctrl + T（Windows 和 Linux），或在侧面板中点击 **新建标签页**（**+**），然后选择 **浏览器**（或直接在 **搜索或输入 URL** 中输入 URL 或搜索查询）。对于本地 HTTP 服务器，请包含 `http://`，例如 `http://localhost:3000`。
*   **工具栏控件**：使用 **后退**、**前进** 和 **重新加载** 进行导航；点击地址栏中的连接安全图标查看 TLS 证书详情，或选择 **Cookie 和站点数据** > **清除 Cookie 和站点数据** 来清除该站点的数据（`v2.30.0+`）；打开 **下载** 查看已下载的文件；点击 **将截图添加到对话**（相机图标）将可见视口的快照附加到提示中；或点击 **在外部浏览器中打开**。
*   **评论或引用所选文本**：在页面上选择文本并右键点击，选择 **评论** 或 **引用**（`v2.30.0+`）：
    *   **评论**（或按 C）：将锚定到该段落的反馈附加到你的下一条消息中一起发送。
    *   **引用**（或按 macOS 上的 Cmd + L / Windows 和 Linux 上的 Ctrl + L）：将所选段落和页面 URL 插入消息框。
*   **连接硬件设备**（`v2.30.0+`）：手动浏览期间，使用 WebUSB、WebHID 或 Web Serial 的站点会在地址栏下方显示设备选择器，以便你选择设备并点击 **连接**。

* * *

## 权限和安全护栏

浏览器子智能体将你的[权限预设](https://antigravity.google/docs/permissions)与专用的站点、上传、下载和页面隔离保护结合起来：

*   **站点导航审批（`execute_url`）**：在 **请求审查** 和 **自动** 预设下，导航到未批准的站点时会暂停，并显示 **允许对此 URL 执行操作？**，以便你选择 **是，仅此次允许**、**是，在此对话中允许** _domain_，或 **是，始终允许** _domain_（或在批准前编辑目标域名）。在智能体读取或与目标交互之前，会检查每一个跨源重定向跳转：
    *   **按端口隔离 `localhost`**：回环地址（`localhost`、`127.0.0.1`、`[::1]`）按端口隔离——批准 `localhost:3000` 不会授予对 `localhost:8080` 的访问权限。要允许 `localhost` 上的所有端口，请在 **浏览器操作规则** 中输入不带端口的 `localhost`。
    *   **敏感的 Google 子域**：敏感的 Google 属性——例如 `mail.google.com`、`docs.google.com`、`drive.google.com`、`calendar.google.com`、`chat.google.com` 和 `console.cloud.google.com`——永远不会被通用的 `google.com` 或 `cloud.google.com` 授权覆盖，始终需要它们自己的显式规则。
*   **一次性文件上传确认**：浏览器子智能体不能附加磁盘上的任意文件。只能选择为任务暂存的文件（最多 20 个文件，每个 50 MiB，总计 100 MiB），并且每次上传都会暂停并显示 **允许将** _files_ **上传到** _origin_ **？**（**是，仅此次允许**）——即使在 **Turbo** 预设下也是如此。
*   **文件下载审批（`download_url`）**：预先在 **浏览器操作规则** 中配置 **下载文件** 规则（`v2.30.0+`）。当内置浏览器子智能体触发文件下载时（`v2.31.0+`），下载会暂停并显示 **允许浏览器智能体下载文件？**，其中显示文件名、来源、任何重定向源、MIME 类型和目标文件夹。你可以允许在本次运行中、本次对话中或始终允许来自该域名的下载（`data:` 和 `blob:` 下载需要一次性批准，包括在 **Turbo** 下）：
    *   已批准的下载会保存到你配置的 **下载位置**，在 **下载** 抽屉中带有 **智能体** 标记显示（仅提供 **在文件夹中显示**，因此智能体下载的文件无法通过单击直接启动），并使导出的安全文件对子智能体可读。
    *   可执行文件、安装程序、脚本和活动标记下载——包括 `.exe`、`.dmg`、`.pkg`、`.msi`、`.bat`、`.cmd`、`.ps1`、`.sh`、`.dll`、`.so`、`.dylib`、`.html`、`.svg`、`.xml` 和 `.wasm`——对智能体控制的标签页自动阻止。
*   **Turbo 预设改变了什么**：**Turbo** 会自动批准通用的 `execute_url` 站点导航和标准 HTTP(S) `download_url` 下载，但你拒绝列表中的站点或管理员允许域名之外的站点除外。即使在 **Turbo** 下，文件上传、`data:`/`blob:` 下载、登录页面、支付界面和被阻止的文件类型仍然受限或被阻止。
*   **始终启用的保护**：
    *   **不输入凭据、支付信息或 CAPTCHA**：身份提供商页面（`accounts.google.com`、`myaccount.google.com`、Microsoft、Apple、Okta、Auth0）和支付处理商（例如 Stripe、PayPal、Adyen、Braintree 和 Google Pay）被阻止由智能体操作。支付、登录和未经批准的跨源 iframe 会在进入模型前自动从截图和快照中遮蔽。
    *   **隔离的浏览器操作和清理过的日志**：在内置浏览器中，子智能体通过隔离 worker 内的结构化浏览器操作行事，没有工作区/shell 工具，也不进行任意的页面内 JavaScript 求值；网络诊断会剥离 Cookie、`Authorization` 头和 OAuth/JWT token。
    *   **禁止全屏、指针锁定或本地网络劫持**：智能体控制的页面不能进入全屏、锁定鼠标指针或键盘（`v2.31.0+`）、将外部站点重定向到 `localhost` 或私有 LAN IP，也不能访问云元数据和链路本地地址。

* * *

## 配置浏览器设置

在 Antigravity App（`v2.30.0+`）中，打开 **设置** > **浏览器**，同时管理内置浏览器和浏览器子智能体：

![Antigravity App 设置中的浏览器页面，上方内置浏览器首选项显示打开链接位置、下载位置和浏览历史，下方为带浏览器操作规则的浏览器子智能体](images/img-02-dc6eee.png)

### 内置浏览器

*   **打开链接位置**：选择在聊天中点击网页链接时是在**内置浏览器**（默认）还是你的**外部浏览器**中打开。
*   **下载位置**：查看、**更改…** 或**重置**内置浏览器下载保存的文件夹（默认为 `~/Downloads`）。
*   **浏览历史**：点击**清除**以移除已访问的 URL 和地址栏自动补全建议。（要清除特定站点的 Cookie 和存储，请点击该站点地址栏中的安全图标，然后选择 **Cookie 和站点数据** > **清除 Cookie 和站点数据**。）

### 浏览器子智能体

*   **浏览器操作规则**：点击**编辑**打开**浏览器操作权限**，你可以在**执行 URL**（子智能体可打开的站点）和**下载文件**（子智能体可从中下载的站点）下添加**允许**、**询问**或**拒绝**规则。有关匹配规则和企业域名限制，参见[允许列表和拒绝列表](https://antigravity.google/docs/ide/allowlist-denylist)。
*   **浏览器 JavaScript 执行策略** _（使用 Chrome DevTools MCP 时显示）_：控制基于 Chrome 的 `/browser` 子智能体在运行 `evaluate_script` 前是否询问（**请求审查**，默认）、是否不询问直接运行（**始终继续**），还是阻止自定义页面内脚本（**已禁用**）。内置浏览器智能体活跃时不使用任意页面内 JavaScript 执行，因此隐藏此设置。
*   **组织控制**：如果你组织的管理员禁用了浏览器子智能体，**浏览器子智能体** 部分会显示一则通知而不是这些控件。IDE 浏览器设置（**Antigravity** > **打开设置** > **浏览器**）参见 [IDE 浏览器概览](https://antigravity.google/docs/ide/browser)。

* * *

## 比较各入口的浏览器模式

| 能力 | Antigravity App（内置浏览器，个人账号 `v2.30.0+`） | Antigravity CLI 和 App 商业/企业账号（[`/browser`](https://antigravity.google/docs/commands/browser)） | Antigravity IDE `v2.6.0+` 和 VS Code `v1.9.0+`（[IDE 浏览器](https://antigravity.google/docs/ide/browser)） |
| --- | --- | --- | --- |
| **浏览器引擎与设置** | 内置侧面板浏览器（无需外部浏览器或 Node.js 设置） | 通过 Chrome DevTools MCP 使用本地 Google Chrome（`v144+`）（CLI 中使用 `npx` / Node.js；App 中使用捆绑运行时） | 通过 Chrome DevTools MCP 使用本地 Google Chrome（`v144+`）（`npx` / Node.js；本地工作区） |
| **如何启动** | 自然语言提示（自动调用）或 `/browser <task>` | `/browser <task>` | `/browser <task>` |
| **并行浏览器子智能体** | 是，每个子智能体位于各自隔离的内置浏览器标签页中 | 每个实例单个活跃的 Chrome 调试连接 | 每个实例单个活跃的 Chrome 调试连接 |
| **Cookie 和登录配置** | 每个 Antigravity 账号隔离的持久配置，具有暂停并继续的登录交接 | 你正在运行的 Google Chrome 配置 | 你正在运行的 Google Chrome 配置 |
| **视觉回放和 artifact** | 在侧面板中实时观看，带动态光标和 **停止** 按钮；可让智能体将截图保存为 artifact | 子智能体步骤中的截图和可选的会话录制（Antigravity CLI `v1.5.9+` 中的 MP4） | 截图和可选的 [WebM 浏览器录制](https://antigravity.google/docs/ide/browser-recordings) |
| **DevTools 性能分析和 Lighthouse** | 控制台错误以及清理过的失败/近期网络请求 | 完整的 DevTools 性能跟踪、Lighthouse 审计、堆快照、网络/CPU 节流和 `evaluate_script` | 完整的 DevTools 性能跟踪、Lighthouse 审计、控制台/网络日志、节流和 `evaluate_script`（按 JS 策略） |

## 后续步骤

*   [验证与护栏](https://antigravity.google/docs/learn/verification-and-guardrails)：了解实时浏览器检查如何融入分层智能体验证循环。
*   [构建可玩的 3D 浏览器世界](https://antigravity.google/docs/learn/build-3d-browser-world)：查看 `/browser` 如何在实时 Three.js 应用上检查光照预设、控制台日志和相机取景。
*   [浏览器命令（`/browser`）](https://antigravity.google/docs/commands/browser)：设置 Chrome 远程调试，并探索 Chrome DevTools MCP 能力和示例提示。
*   [允许列表和拒绝列表](https://antigravity.google/docs/ide/allowlist-denylist)：在**浏览器操作规则**中预配置站点和文件下载规则。
*   [智能体权限](https://antigravity.google/docs/permissions)：了解权限预设、`read_url`、`execute_url` 和 `download_url` 如何协同工作。
*   [侧面板和 Overview 面板](https://antigravity.google/docs/side-panel)：与你的对话并排管理浏览器、文件、artifact 和审查标签页。
*   [截图](https://antigravity.google/docs/screenshots)：将浏览器截图保存为 artifact，并为智能体留下区域评论。
