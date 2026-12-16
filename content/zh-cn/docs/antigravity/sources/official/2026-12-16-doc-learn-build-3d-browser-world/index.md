---
title: "构建可玩的 3D 浏览器世界"
linkTitle: "构建 3D 浏览器世界"
date: 2026-12-16
originalTitle: "Build a playable 3D browser world"
sourceUrl: "https://antigravity.google/docs/learn/build-3d-browser-world/"
altUrls: ["https://antigravity.google/docs/learn/build-3d-browser-world.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [多智能体]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：这是一篇在 Antigravity App 或 CLI 中从空文件夹构建可玩低多边形 3D 世界 Skycrest Archipelago 的教程，使用 /swarm 和 /browser。一条启动提示让 @world、@physics、@gameplay、@verifier 四个并行 agent 分别负责地形、滑翔物理、水晶玩法和测试，随后用 /browser 在浏览器中做视觉与 console 检查。教程列出各 worker 负责的文件与职责、App 和 CLI 下的执行步骤、本地端口 4173 的验证命令，以及若干可选扩展提示（如 60 秒环赛、导出 .glb）。前提是 Node.js 22+、Python 3、联网访问 Three.js CDN，内置浏览器需 App v2.30.0+（下载提示需 v2.31.0+），CLI 和企业账号则使用本地 Chrome v144+。

**保留理由**：用完整示例展示 /swarm 的文件边界划分、并行 worker 与 @verifier 协作方式，以及 /browser 视觉检查和常见问题排查步骤。

---

构建可玩的 3D 浏览器世界

适用于：Antigravity App、Antigravity CLI

从空文件夹开始，使用 [`/swarm`](https://antigravity.google/docs/swarm) 和 [`/browser`](https://antigravity.google/docs/commands/browser) 构建 **Skycrest Archipelago**——一个可玩的低多边形 3D 世界。本构建指南从 [Google 的 Three-Live 项目](https://github.com/google/three-live) 和 Three.js 构建者那里获得灵感。一条提示把地形、滑翔物理、水晶和测试拆分给四个并行智能体。然后你无需任何本地 3D 软件即可通过视觉方式验证实时 WebGL 场景。

Skycrest Archipelago 演示：运行一条 /swarm 提示，观看四个并行智能体构建并测试 3D 世界，并在 /browser 中检查三种天空预设。视频带声音。视频部分内容经过加速。

可用性与前提条件

*   **`/swarm`（预览版）**：在 **Antigravity App** 和 **Antigravity CLI** 的**所有套餐**可用（当管理员设置在企业账号中允许时）。并行工作智能体（worker）消耗配额比单线程更快。
*   **`/browser`**：内置浏览器检查需要在个人 Google 账号上使用 **Antigravity App `v2.30.0+`**（下载提示需 `v2.31.0+`）。在 **Antigravity CLI** 和企业账号中，`/browser` 使用本地 **Google Chrome `v144+`**。请先打开 `chrome://inspect/#remote-debugging`（并在 CLI 中保持 `npx` 位于 `PATH` 中）。

* * *

## 开始之前

| 要求 | 详情 |
| --- | --- |
| **形式（Format）** | 单条起始提示 + 实时视觉检查 |
| **Antigravity 入口** | [Antigravity App](https://antigravity.google/download)（内置浏览器需 `v2.30.0+`；下载提示需 `v2.31.0+`）或 Antigravity CLI（`agy`） |
| **本地工具** | Node.js `22+`（用于 `node --test`，CLI 的 `/browser` 还需要 `npx`）和 Python 3（用于提供静态文件）。Three.js CDN 模块需要互联网访问。 |
| **浏览器后端** | 个人 App 账号使用内置浏览器（`v2.30.0+`）。CLI 和企业账号使用本地 Google Chrome `v144+`，并开启 `chrome://inspect/#remote-debugging`。 |
| **MCP 或插件** | 无。不需要 Blender、Unity 或外部纹理包。 |

## 你将练习的内容

*   **[提示与指令（Prompting and instructions）](https://antigravity.google/docs/learn/prompting)**：在一条起始提示内界定目标、文件边界、约束和验收检查。
*   **[上下文窗口与 token](https://antigravity.google/docs/learn/context-and-tokens)**：让每个子系统留在各自干净的工作智能体上下文中，而不是一个过大的线程。
*   **[AI 智能体如何工作（How AI agents work）](https://antigravity.google/docs/learn/how-agents-work)**：在共享的 `/swarm` 看板（board）上协调具名并行工作智能体和独立的 `@verifier`。
*   **[验证与护栏（Verification and guardrails）](https://antigravity.google/docs/learn/verification-and-guardrails)**：将快速的 `node --test` 数学断言与实时 `/browser` 视觉和控制台检查配对。

* * *

## 分步构建

要从零构建并验证 Skycrest Archipelago，请执行以下操作：

1.  **创建一个空项目文件夹**，名为 `skycrest-archipelago`，并在 Antigravity 中打开它：
    
    **Antigravity App：**
    
    使用 Finder、文件资源管理器或文件夹选择器创建一个空的 `skycrest-archipelago` 文件夹，然后在 **Antigravity App** 中将其作为新项目打开：点击左侧边栏的**新建项目（New Project）**图标，点击**添加文件夹（Add Folder）**选择 `skycrest-archipelago`，然后点击**创建（Create）**（参见[项目](https://antigravity.google/docs/projects)）。
    
    **Antigravity CLI：**
    
    在终端中创建该文件夹并在其中启动 `agy`：
    
    ```bash
    mkdir skycrest-archipelago
    cd skycrest-archipelago
    agy
    ```
    
2.  **运行起始提示。** 先确保 `skycrest-archipelago` 是你的活动项目。点击下方卡片上的**在 App 中打开（Open in App）**，或点击**复制提示（Copy prompt）**并粘贴到工作区输入框或 `agy` 中：
    
    ```prompt
    /swarm Build a playable 3D explorer ("Skycrest Archipelago") using a Three.js CDN import map in index.html (no bundler or npm install) in four slices: @world (src/terrain_math.js, src/world.js: island, ocean, pines, rocks, 4 sky islands, clouds, Daylight/Golden Sunset/Starlight presets toggled with T), @physics (src/player.js: glider with WASD or arrow-key movement, Space jump/glide, Shift boost, island landings, terrain-clamped Follow and C-key Orbit camera), @gameplay (src/gameplay.js, index.html, src/main.js: 8 glowing crystals, Web Audio chimes, glass HUD, inline SVG favicon), and @verifier (tests/world_math.test.mjs Node tests for terrain, islands, and crystals, plus local server and /browser check of all 3 sky presets with zero console errors).
    ```
    
    | 工作智能体 | 负责的文件 | 职责 |
    | --- | --- | --- |
    | **`@world`** | `src/terrain_math.js`、`src/world.js` | 程序化群岛、动态海洋、实例化的松树和岩石、4 座漂浮天空岛、云，以及用 `T` 切换的三种天空预设。 |
    | **`@physics`** | `src/player.js` | 带 `WASD` 或方向键移动、`Space` 跳跃与滑翔、`Shift` 加速、岛屿着陆，以及跟随（Follow）和 `C` 键环绕（Orbit）相机的滑翔探索器。 |
    | **`@gameplay`** | `src/gameplay.js`、`index.html`、`src/main.js` | Three.js CDN import map、8 颗发光天空水晶、Web Audio 铃声、玻璃 HUD 和内联 SVG favicon。 |
    | **`@verifier`** | `tests/world_math.test.mjs` | 针对高程、岛屿和水晶的 Node 单元测试，以及本地服务和在全部 3 种天空预设上的 `/browser` 验证。 |
    
3.  **在 Swarm 看板上跟进并行智能体。** 观看 `@world`、`@physics`、`@gameplay` 和 `@verifier` 在共享看板上发布进度、测试运行和截图：
    
    **Antigravity App：**
    
    点击协调者回复中的**打开 Swarm UI（Open the Swarm UI）**，打开 **Swarm** 侧边面板。在**看板（Board）**、**成员（Members）**和**图（Graph）**之间切换，检查实时消息和活动工作智能体。
    
    ![Antigravity App 正在运行 Skycrest Archipelago swarm，左侧协调者对话在 Open the Swarm UI 链接上方列出 world、physics、gameplay、verifier 和 monitor 工作智能体，右侧 Swarm 侧边窗格显示 Board 标签页上的帖子 1 到 9，各工作智能体向 verifier 交接文件，verifier 确认 12 项测试通过且浏览器控制台零错误](images/img-01-a7a194.webp)
    
    **Antigravity CLI：**
    
    运行 `/swarm board` 或按 Alt + S 全屏打开实时看板。按 Alt + J 跳转到待审批项，或按 Ctrl + K 从提示框批准。
    
    ![Antigravity CLI 的 Skycrest Archipelago 全屏 Swarm 看板，显示 Gemini 4 Carbon Medium 上的六名成员名册（Roster）、包含协调者简报及来自 world、physics、gameplay 和 verifier 交接的帖子流（Posts），以及选中的消息 8：verifier 在其中确认全部三种天空预设下 12 项单元测试通过且浏览器控制台零错误](images/img-02-654850.webp)
    
4.  **在本地验证并启动 Skycrest Archipelago：**
    
    **Antigravity App：**
    
    `@verifier` 已在构建期间运行单元测试，并可直接从对话中为你启动或重启本地服务器。如果服务器尚未运行，请让 Antigravity 在端口 `4173` 上启动或重启 Skycrest Archipelago。
    
    **Antigravity CLI：**
    
    在你的 `skycrest-archipelago` 文件夹中运行单元测试并启动本地服务器：
    
    ```bash
    node --test tests/world_math.test.mjs
    python3 -m http.server 4173
    ```
    
    在浏览器（或 Antigravity App 的内置浏览器）中打开 `http://localhost:4173` 并探索：
    
    *   w a s d 或 ↑ ↓ ← → 移动
    *   Space 跳跃，按住 Space 滑翔
    *   Shift 加速
    *   t 在**日光（Daylight）**、**金色日落（Golden Sunset）**和**星光（Starlight）**之间切换
    *   c 在**跟随（Follow）**和**环绕（Orbit）**相机之间切换
5.  **每次编辑场景时都可运行视觉检查。** 将此提示复制并粘贴到你的 `skycrest-archipelago` 对话中（或在项目处于活动状态时点击**在 App 中打开（Open in App）**）：
    
    ```prompt
    /browser Open http://localhost:4173, verify zero console errors, cycle through Daylight, Golden Sunset, and Starlight modes with the T key, test WASD and Space gliding, and show screenshots confirming the camera never clips into terrain.
    ```
    

* * *

## 为什么 `/swarm` 和 `/browser` 适合这次构建

*   **清晰的文件边界防止冲突。** 地形数学、滑翔物理、水晶玩法和测试各自拥有独立的文件。`/swarm` 并行运行 `@world`、`@physics`、`@gameplay` 和 `@verifier`，空闲工作智能体在看板上等待且不消耗 token。
*   **单元测试和视觉检查捕获不同的 bug。** `node --test` 验证有限高度图数学和水晶放置。`/browser` 打开实时 WebGL 场景、检查控制台日志、检查全部三种天空预设，并确认相机取景干净。

* * *

## 为什么这个提示有效

起始提示中内置了四条可复用的护栏，以避免常见的 3D 网页陷阱：

*   **Three.js CDN import map（`index.html`）**：避免打包工具设置，也避免终端沙箱内出现 `npm install` 网络提示。
*   **纯数学模块（`src/terrain_math.js`）**：让 `@verifier` 在启动浏览器前运行快速的 `node --test` 断言。
*   **内联 SVG favicon（`data:image/svg+xml`）**：防止自动化 `/browser` 控制台检查期间出现 `/favicon.ico` 404 噪声。
*   **`@physics` 中的地形钳制相机规则**：让跟随和环绕相机保持在山坡和树木之上，并通过 `/browser` 截图验证。

* * *

## 打造你自己的版本

群岛运行后，将下面的任意提示复制并粘贴到你已打开的 `skycrest-archipelago` 对话中。你也可以在该项目处于活动状态时点击**在 App 中打开（Open in App）**：

### 暴雨模式（快速调整）

```prompt
/swarm Add a toggleable rainstorm mode with falling rain, dark storm waves, and glowing light trails behind the glider when holding Space to glide. Verify with /browser that frame rate stays smooth and console errors stay at zero.
```

### 60 秒环形竞速（中级）

```prompt
/swarm Add 6 floating sky rings linking the four floating islands, a 60-second countdown timer, and a best-time scoreboard in localStorage. Have @verifier add Node unit tests for timer start and reset and verify the HUD stays readable at 390px mobile width with /browser.
```

### 保存为 3D 文件（导出）

将你的岛屿导出为可在其他 3D 应用中打开的标准 3D 模型文件：

```prompt
Add a top-right HUD button that downloads the island as a standard 3D model file (.glb) you can open in other 3D apps using Three.js's built-in GLTFExporter (three/addons/exporters/GLTFExporter.js), then verify in /browser that clicking it triggers a clean download with zero console errors.
```

在 Antigravity App 内置浏览器（`v2.31.0+`）中，`blob:` 文件下载会暂停一次等待批准。出现提示时点击**是的，这次允许（Yes, allow this time）**。

* * *

## 故障排除

*   **`localhost:4173` 的站点批准提示**：在**请求审查（Request Review）**或**自动（Auto）**下，`/browser` 会询问**允许在此 URL 上执行操作？（Allow executing actions on this URL?）**。选择**是的，在本对话中允许 `localhost:4173`（Yes, allow `localhost:4173` in this conversation）**。
*   **端口 `4173` 已被占用**：`@verifier` 可能仍在提供该文件夹。直接打开 `http://localhost:4173`，在对话中让 Antigravity 在另一个端口重启 Skycrest Archipelago，或在终端中运行 `python3 -m http.server 4174`。
*   **CLI 或企业版 `/browser` 无法连接**：打开本地 Google Chrome（`v144+`）并访问 `chrome://inspect/#remote-debugging`。打开**允许此浏览器实例进行远程调试（Allow remote debugging for this browser instance）**，然后在出现提示后 60 秒内点击**允许（Allow）**。
*   **macOS 上 Alt + S 无法打开 CLI 看板**：将终端设置为将 Option 作为 Alt（Meta）发送。你也可以运行 `/swarm board`，它在所有终端中都有效。

* * *

## 后续步骤

[

功能指南

Swarm（/swarm）

了解协调者、具名工作智能体和验证者如何在共享看板上协作。

](https://antigravity.google/docs/swarm/)[

验证

浏览器使用

探索内置浏览器智能体、并行标签页和 Chrome DevTools 检查。

](https://antigravity.google/docs/browser/)[

AI 基础

提示与指令

回顾这次构建背后的提示结构与约束模式。

](https://antigravity.google/docs/learn/prompting/)
