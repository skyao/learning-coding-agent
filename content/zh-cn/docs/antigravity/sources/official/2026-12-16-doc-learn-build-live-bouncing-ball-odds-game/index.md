---
title: "构建实时弹球赔率游戏"
linkTitle: "构建弹球赔率游戏"
date: 2026-12-16
originalTitle: "Build a live bouncing-ball odds game"
sourceUrl: "https://antigravity.google/docs/learn/build-live-bouncing-ball-odds-game/"
altUrls: ["https://antigravity.google/docs/learn/build-live-bouncing-ball-odds-game.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [Agent 循环]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：这是一篇教程，示范从空文件夹用 `/plan` 和 `/browser` 构建 BounceOdds 弹球预测市场游戏。起始提示词要求零外部 npm 依赖、Node.js 20.19+、服务绑定 127.0.0.1:3000、以 Server-Sent Events 推送实时位置、股价从 $0.50 起并由 Momentum、Contrarian、Late Sniper 三个 bot 参与交易，以及单屏 Canvas UI 和 5-Slot Arcade 模式。`/plan` 在所有计划可用，`/browser` 的内置浏览器需 Antigravity App `v2.30.0+` 的个人账号，CLI 和企业账号需 Chrome `v144+`；教程还给出计划审批、单元测试、浏览器冒烟检查及故障排查步骤。

**保留理由**：提供完整可复用的 starter 提示词、计划验收要点表、扩展提示和故障排查，示范 `/plan` 先行审批与 `/browser` 定向验证的分工。

---

构建实时弹球赔率游戏

适用于：Antigravity App、Antigravity CLI

使用 [`/plan`](https://antigravity.google/docs/plan) 和 [`/browser`](https://antigravity.google/docs/commands/browser)，从空文件夹构建 **BounceOdds**，一个实时弹球预测市场游戏。本构建指南以净室（clean-room）方式从 `mday404` 的 Hacker News 项目 [bouncemarket](https://bouncemarket.minhanhday.com/) 汲取灵感。一条 `/plan` 提示词就能让你在 Antigravity 写入任何代码之前，审阅并批准服务器物理模拟、实时赔率流、对手机器人和 Canvas UI。随后 Antigravity 构建应用，并用单元测试和一次 `/browser` 冒烟检查进行验证。

BounceOdds 演示：在干净的文件夹中输入 /plan，审阅涵盖服务器物理模拟、实时赔率流和对手机器人的实施计划，点击 Proceed 构建并测试应用，再运行一次 /browser 冒烟检查，下达一笔 50 份虚拟货币（play-money）交易。视频有声音。视频部分片段经过加速处理。

可用性与前提条件

*   **`/plan`**：在 **Antigravity App**、**Antigravity CLI** 和 **Antigravity IDE** 的**所有套餐**中可用。Antigravity 起草一份可审阅的[实施计划](https://antigravity.google/docs/implementation-plan)产物，并在编辑文件之前等待你批准。
*   **`/browser`**：内置浏览器检查需要个人 Google 账号上的 **Antigravity App `v2.30.0+`**。在 **Antigravity CLI** 以及商业或企业账号上，`/browser` 连接到本地 **Google Chrome `v144+`**。请先开启 `chrome://inspect/#remote-debugging`（并且在 CLI 中保持 `npx` 在 `PATH` 中）。
*   **模型与配额配置（Model & quota profile）**：可在任意模型上以单线程运行（无并行工作单元），包括所有套餐（Free、Google AI Plus、Google AI Pro、Google AI Ultra 和 Gemini Enterprise）下的 **Gemini 4 Hydrogen（`Medium`）**，或付费的 Google AI Pro、Google AI Ultra 和 Gemini Enterprise 套餐下的 **Orchestrator**。

* * *

## 开始之前

| 要求 | 详情 |
| --- | --- |
| **形式** | 单条 `/plan` 起始提示词 + 审阅 + 定向 `/browser` 冒烟检查 |
| **Antigravity 形态** | [Antigravity App](https://antigravity.google/download)（内置浏览器需 `v2.30.0+`）或 Antigravity CLI（`agy`） |
| **本地工具** | Node.js `20.19+`（用于内置 `http`、`node --test` 和 Server-Sent Events，以及 CLI `/browser` 所需的 `npx`）。无需任何外部 npm 包或 API 密钥。 |
| **浏览器后端** | 个人 App 账号使用内置浏览器（`v2.30.0+`）。CLI 以及商业或企业账号使用已开启 `chrome://inspect/#remote-debugging` 的本地 Google Chrome `v144+`。 |
| **MCP 或插件** | 无。开箱即用，无需任何外部服务。 |

## 你将练习的内容

*   **[提示与指令](https://antigravity.google/docs/learn/prompting)**：预先定义精确的运行时约束（零 npm 依赖、绑定 `127.0.0.1`、虚拟货币结算规则，以及单屏布局）。
*   **[上下文窗口与 token](https://antigravity.google/docs/learn/context-and-tokens)**：将服务器物理、定价数学、机器人逻辑和 Canvas 渲染紧凑地限定在一个聚焦的计划中。
*   **[AI 智能体如何工作](https://antigravity.google/docs/learn/how-agents-work)**：在创建任何文件之前，使用 `/plan` 就多文件架构和边界情况达成一致。
*   **[验证与护栏](https://antigravity.google/docs/learn/verification-and-guardrails)**：先运行确定性的 `node --test` 断言，然后把一次定向的 `/browser` 检查花在真实用户点击和实时 SSE 更新上。

* * *

## 逐步构建

要从零构建并验证 BounceOdds，请执行以下操作：

1.  **创建一个空的项目文件夹**，命名为 `bounce-odds`，并在 Antigravity 中打开它：
    
    **Antigravity App：**
    
    使用 Finder、文件资源管理器（File Explorer）或文件夹选择器创建一个空的 `bounce-odds` 文件夹，然后在 **Antigravity App** 中将其作为新项目打开：点击左侧边栏中的 **New Project** 图标，点击 **Add Folder** 选择 `bounce-odds`，然后点击 **Create**（参见[项目](https://antigravity.google/docs/projects)）。
    
    **Antigravity CLI：**
    
    在终端中创建该文件夹并在其中启动 `agy`：
    
    ```bash
    mkdir bounce-odds && cd bounce-odds
    agy
    ```
    
2.  **运行起始提示词。** 先确保 `bounce-odds` 是你的活动项目。点击下方卡片上的 **Open in App**，或点击 **Copy prompt** 并将其粘贴到你的工作区输入框或 `agy` 中：
    
    ```prompt
    /plan Build a clean-room live bouncing-ball prediction market web game in Node.js and HTML5 Canvas with zero external npm dependencies or API keys. First present a short plan covering: (1) deterministic 2D pegboard physics on a local Node.js server (127.0.0.1, default port 3000 overridable via PORT) with npm start and npm test scripts, streaming live ball positions over Server-Sent Events, (2) dynamic Left vs. Right share pricing starting at $0.50 with three automated bot traders (Momentum, Contrarian, and Late Sniper) reacting on bounces, and (3) a single-screen dark Canvas UI with a glowing ball trail, live odds sparkline chart, buy/sell buttons, play-money balance, and a 5-Slot Arcade board toggle. After I approve the plan, build the app, run unit tests, and run one targeted /browser smoke check to confirm smooth bouncing, shifting odds, working trades, and zero console errors.
    ```
    
    | 计划片段 | 批准前要检查什么 |
    | --- | --- |
    | **1\. 服务器物理模拟与 SSE** | 在 `127.0.0.1` 上使用带种子的随机性进行固定时间步长的 2D 弹珠板（pegboard）模拟、弹珠顶部的防卡推挤，以及实时 Server-Sent Events 流式推送。 |
    | **2\. 实时赔率与对手机器人** | 每股 `$0.50` 起的动态 Left 对 Right 定价、精确的买卖虚拟货币结算，以及 **Momentum**、**Contrarian** 和 **Late Sniper** 在每次弹跳时不同的规则。 |
    | **3\. Canvas UI 与验证** | 带发光球迹、实时赔率迷你折线图、交易单据、**5-Slot Arcade** 开关的单屏深色弹珠板，Node 单元测试，以及一次 `/browser` 冒烟检查。 |
    
3.  **审阅实施计划并批准。** Antigravity 在写完 `implementation_plan.md` 后会暂停，以便你在写入任何源文件之前检查设计：
    
    **Antigravity App：**
    
    在侧边窗格中打开 **Implementation Plan** 产物。高亮任意步骤以留下行内评论（例如调整 **5-Slot Arcade** 中间槽位的赔付规则或初始虚拟货币余额），然后点击 **Proceed**（macOS 上按 Cmd + Enter，Windows 和 Linux 上按 Ctrl + Enter）开始构建。
    
    ![在 Gemini 4 Hydrogen Medium 上于 bounce-odds 工作区运行 /plan 后暂停的 Antigravity App，左侧对话窗格显示 Implementation Plan 卡片和蓝色 Proceed 按钮，右侧 Implementation Plan 侧边窗格显示 Bounce Odds Goal Description 以及针对 package.json 和 src/server.js 的 Proposed Changes](images/img-01-9af4b8.webp)
    
    **Antigravity CLI：**
    
    运行 `/artifact`（或按 Ctrl + R）打开[产物选择器](https://antigravity.google/docs/cli/artifacts)面板，检查 `implementation_plan.md`（如有需要可添加行内评论），然后按 y 批准。在代码写入前，你也可以直接在提示词中回复任何调整意见。
    
    ![在计划模式下于 Gemini 4 Hydrogen medium 上暂停的 Antigravity CLI，Artifact Picker 已打开并显示 1 个等待审阅的产物（新的 implementation\_plan.md，带有 open、approve 和 reject 操作），展开的行内预览显示 Bouncing-Ball Prediction Market Implementation Plan，涵盖 Goal Description 以及连接 127.0.0.1 上 physics.js、server.js 和 bots.js（Momentum、Contrarian、Late Sniper）的 Mermaid 流程图，下方为键盘快捷键栏](images/img-02-f5c092.webp)
    
4.  **在本地验证并启动 BounceOdds：**
    
    **Antigravity App：**
    
    Antigravity 在构建期间已经运行了单元测试，也可以直接从对话中为你启动或重启本地服务器。如果服务器尚未运行，请让 Antigravity 在端口 `3000` 上启动或重启 BounceOdds。
    
    **Antigravity CLI：**
    
    在你的 `bounce-odds` 文件夹中运行单元测试并启动本地服务器：
    
    ```bash
    npm test
    npm start
    ```
    
    在浏览器（或 Antigravity App 的内置浏览器）中打开 `http://127.0.0.1:3000` 并玩几轮：
    
    *   观看球穿过错落排列的弹珠板下落，同时 **Left** 和 **Right** 的份额价格在每次弹跳时更新
    *   选择份额数量（例如 `10`、`25` 或 `50`），然后点击 **Buy Left**、**Buy Right** 或 **Sell**，与 **Momentum**、**Contrarian** 和 **Late Sniper** 进行虚拟货币交易
    *   切换顶栏中的 **5-Slot Arcade**，添加街机挡板和底部五个赔付桶（例如 `L2`、`L1`、`MID`、`R1`、`R2`）
5.  **每次编辑游戏后，随时运行一次定向浏览器冒烟检查。** 将此提示词复制并粘贴到你的 `bounce-odds` 对话中（或在该项目处于活动状态时点击 **Open in App**）：
    
    ```prompt
    /browser Open http://127.0.0.1:3000, confirm the ball bounces smoothly and live odds update over Server-Sent Events, place a 50-share play-money trade, toggle 5-Slot Arcade, and verify zero console errors.
    ```
    

* * *

## 为什么 `/plan` 和 `/browser` 适合本次构建

*   **当模块不同步时，实时游戏会悄无声息地失败。** 物理模拟的 tick 速率、Server-Sent Events 载荷、做市商定价、机器人反应和 Canvas 渲染都共享同一个回合生命周期。`/plan` 在创建任何单个文件之前，在一份简短可审阅的产物中锁定这一契约，使每个模块在首轮就同步构建。
*   **快速的单元测试和一次浏览器检查覆盖两层。** `node --test` 在几毫秒内就能证明确定性物理、归一化赔率和虚拟货币记账。末尾的一次 `/browser` 检查即可确认实时 SSE 流式推送、Canvas 动画、真实交易点击和零控制台错误，而无需在视觉调试循环上耗费额外轮次。

* * *

## 为什么这条提示词有效

起始提示词中内置了四条可复用的护栏，使构建快速、可预测且易于验证：

*   **零外部 npm 依赖（`Node.js` 内置模块 + HTML5 Canvas）**：避免包下载、构建管线和版本漂移，使服务器和客户端通过 `npm start` 立即可启动。
*   **仅回环地址绑定（`127.0.0.1`）**：让本地游戏服务器仅限你的机器访问，同时仍可直接用于 `npm test` 和 `/browser` 检查。
*   **带种子的服务器端物理模拟**：在服务器上运行弹珠板模拟可防止客户端不同步，并让 `node --test` 以确定性方式断言可复现的下落和赔付数学。
*   **在单元测试之后只做一次定向 `/browser` 冒烟检查**：核心逻辑已经证明通过后，再捕获真实的 UI、SSE 和控制台问题。

* * *

## 定制属于你的版本

BounceOdds 运行起来之后，将下面的任意提示词复制并粘贴到已打开的 `bounce-odds` 对话中。你也可以在该项目处于活动状态时点击 **Open in App**：

### 自定义弹珠编辑器（快速调整）

```prompt
Add a Custom Peg Editor mode between rounds so players can click the pegboard to place, move, or remove orange bumper pegs before the ball drops. Add a Reset Board button, keep existing unit tests passing, and verify in /browser that custom pegs deflect the ball and shift live odds with zero console errors.
```

### 弹跳音效与静音开关（快速调整）

```prompt
Add subtle Web Audio API bounce chimes that play on each peg ricochet and shift slightly higher in pitch as the ball approaches the payout slots, plus a clean Mute button in the top bar. Verify in /browser that toggling mute works and console errors stay at zero.
```

### 多球混乱模式（中级）

```prompt
Add a toggleable 3-Ball Drop mode where three color-coded balls drop at once, live odds reflect the combined trajectories, and round settlement pays out across all three landings. Add Node unit tests for multi-ball settlement and confirm smooth rendering in /browser with zero console errors.
```

* * *

## 故障排查

*   **`127.0.0.1:3000` 的站点批准提示**：在 **Default**、**Auto** 或 **Request Review** 下，`/browser` 会询问 **Allow executing actions on this URL?**。选择 **Yes, allow `127.0.0.1:3000` in this conversation**。
*   **端口 `3000` 已被占用**：构建步骤中的验证服务器可能仍在运行，或者有另一个本地应用绑定了 `3000`。直接打开 `http://127.0.0.1:3000`，在对话中让 Antigravity 在另一个端口上重启 BounceOdds，或在终端中运行 `PORT=3001 npm start`。
*   **CLI 或企业版 `/browser` 无法连接**：打开本地 Google Chrome（`v144+`）并前往 `chrome://inspect/#remote-debugging`。开启 **Allow remote debugging for this browser instance**，然后在提示时于 60 秒内点击 **Allow**。
*   **打开页面后没有实时赔率更新**：确认本地服务器仍在监听（在 **Antigravity App** 中，让 Antigravity 重启 BounceOdds；在 **Antigravity CLI** 中，检查运行 `npm start` 的终端），并对浏览器标签页进行强制刷新，让 EventSource 流重新连接到本地服务器。

* * *

## 后续步骤

[

功能指南

Plan (/plan)

了解 /plan 如何起草可审阅的实施计划，并在编辑代码前暂停以等待行内反馈。

](https://antigravity.google/docs/plan/)[

验证

浏览器使用（Browser use）

探索内置浏览器智能体、并行标签页和 Chrome DevTools 检查。

](https://antigravity.google/docs/browser/)[

AI 基础

验证与护栏

将快速单元测试与定向浏览器检查和清晰的权限规则搭配使用。

](https://antigravity.google/docs/learn/verification-and-guardrails/)
