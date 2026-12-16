---
title: "构建 3D 弹出式海报工作室"
linkTitle: "构建 3D 海报工作室"
date: 2026-12-16
originalTitle: "Build a 3D pop-out poster studio"
sourceUrl: "https://antigravity.google/docs/learn/build-3d-pop-out-poster-studio/"
altUrls: ["https://antigravity.google/docs/learn/build-3d-pop-out-poster-studio.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [上下文工程, 模型]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md。

**内容摘要**：这篇教程从空文件夹构建 3D Pop-Out Poster Studio，使用 Antigravity App 或 Antigravity CLI 中的 /rewind（CLI 别名 /undo）、/btw 和 /copy，把一张平面京都海报拆成四个可倾斜、重新打光、逐层编辑并保存为独立 3D 网页卡片的浮动图层。示例由 Nano Banana 3 驱动，对个人 Google 账号无需额外设置即可使用；在本地工作室中实时调用 gemini-nano-banana-3 拆分海报和编辑图层是可选的，需要启用 API 计费的 GEMINI_API_KEY，内置 Kyoto 样本无需 API key 即可使用。构建要求 Node.js 22+、无外部 npm 包，使用 /v1beta/interactions，本地服务监听 127.0.0.1:4180，带 CSP 头和 /api/health、/api/samples、/api/decompose、/api/edit-layer、/api/export-html 接口，并用 node --test 测试。教程演示先构建干净的第 1 轮迭代，再测试霓虹 CRT 扫描线故障滤镜并用 /rewind 或 App 的 Undo 连文件带对话回滚到第 1 轮，用 /btw 起草把第 2 层三花猫换成柴犬的提示词并以 /copy btw 复制原始 Markdown，最后运行测试、启动服务器并逐项验证。可用性部分说明 /rewind 和 /btw 在所有套餐可用，该轻量构建可在所有套餐用 Gemini 4 Hydrogen（Medium），或在付费 Google AI Pro、Google AI Ultra 和 Gemini Enterprise 套餐用 Orchestrator。

**保留理由**：提供完整分步构建流程、起始提示词全文、/rewind 与 /btw、/copy btw 的具体操作、前提条件表、端口与鉴权排错，以及该任务的模型和套餐适用信息。

---

构建 3D 弹出式海报工作室

适用于：Antigravity App、Antigravity CLI

从空文件夹开始，使用 [`/rewind`](https://antigravity.google/docs/cli/conversations#rewinding-a-conversation-with-rewind)（或 Antigravity App 中的 **撤销（Undo）**）、[`/btw`](https://antigravity.google/docs/commands/btw) 和 [`/copy`](https://antigravity.google/docs/cli/reference) 构建一个 **3D 弹出式海报工作室（3D Pop-Out Poster Studio）**。该工作室由 [Nano Banana 3](https://antigravity.google/blog/nano-banana-3) 驱动（[Google DeepMind 发布](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/)和 [Gemini API 图像生成指南](https://ai.google.dev/gemini-api/docs/image-generation)），把一张平面海报拆成四个浮动的 3D 图层，你可以倾斜、重新打光、逐个编辑图层，并保存为独立的 3D 网页卡片。

3D 弹出式海报工作室演示：从一张平面京都海报开始，展开为四个可编辑的 3D 图层，用一条提示构建并测试工作室，测试霓虹 CRT 故障滤镜并用 /rewind 把文件和对话一起回退到干净的第 1 轮迭代，用 /btw 和 /copy btw 起草第 2 层柴犬替换提示，切换到月光薄雾（Moonlit Mist），并保存可分享的 3D 网页卡片。视频带声音。

可用性与前提条件

*   **回退一轮（Rewinding a turn）**：在 **Antigravity CLI** 中通过 [`/rewind`](https://antigravity.google/docs/cli/conversations#rewinding-a-conversation-with-rewind)（别名 `/undo`）在**所有套餐**可用，或在 **Antigravity App** 中悬停在某一轮上并点击**撤销（Undo）**。
*   **侧问题与剪贴板复制（Side questions and clipboard copy）**：[`/btw`](https://antigravity.google/docs/commands/btw) 在 **Antigravity App** 和 **Antigravity CLI** 中面向**所有套餐**可用。在 CLI 中，`/copy btw` 会把最新的 `/btw` 回答以原始 Markdown 直接复制到系统剪贴板。
*   **Nano Banana 3 访问（Nano Banana 3 access）**：内置于 Google Antigravity，供拥有个人 Google 账号的用户使用，无需额外设置（智能体在构建期间用它生成素材）。在你的本地工作室应用中实时运行 `gemini-nano-banana-3` 海报拆分和图层编辑是可选的，需要来自 Google AI Studio 且已启用 API 计费的 `GEMINI_API_KEY`；内置的 Kyoto 样本可在本地无 API 密钥的情况下使用。
*   **模型与配额配置（Model & quota profile）**：轻量单线程构建，可在所有套餐（Free、Google AI Plus、Google AI Pro、Google AI Ultra 和 Gemini Enterprise）的 **Gemini 4 Hydrogen（`Medium`）** 上顺利运行，或在付费的 Google AI Pro、Google AI Ultra 和 Gemini Enterprise 套餐上使用 [**Orchestrator**](https://antigravity.google/docs/models#orchestrator)。

* * *

## 开始之前

| 要求 | 详情 |
| --- | --- |
| **形式（Format）** | 单条起始提示 + `/rewind` 视觉实验 + `/btw` 和 `/copy btw` 图层编辑 |
| **Antigravity 入口** | [Antigravity App](https://antigravity.google/download) 或 Antigravity CLI（`agy`） |
| **本地工具** | Node.js `22+`（用于内置 `http`、`fetch` 和 `node --test`）。无需任何外部 npm 包。 |
| **API 密钥（可选）** | 来自 Google AI Studio 的 `GEMINI_API_KEY`（已启用 API 计费），如果你想在自己的海报上实时运行 `gemini-nano-banana-3` 图层拆分和图层编辑。内置的 Kyoto 样本无需 API 密钥即可使用。 |
| **MCP 或插件** | 无。一切开箱即用，无需额外 MCP 设置。 |

## 你将练习的内容

*   **[提示与指令（Prompting and instructions）](https://antigravity.google/docs/learn/prompting)**：预先指定精确的 API 负载约束（`v1beta/interactions`、不透明背景的第 0 层（Layer 0）、透明抠图的第 1 到 3 层（Layers 1 to 3））、回环地址绑定和内置样本回退。
*   **[上下文窗口与 token](https://antigravity.google/docs/learn/context-and-tokens)**：用 `/rewind`（或**撤销（Undo）**）让创意死胡同远离活动上下文，并把侧提示交给 `/btw`。
*   **[AI 智能体如何工作（How AI agents work）](https://antigravity.google/docs/learn/how-agents-work)**：将快速创意实验与干净的文件和对话回滚配对，而不是在已被否决的视觉编辑之上打补丁。
*   **[验证与护栏（Verification and guardrails）](https://antigravity.google/docs/learn/verification-and-guardrails)**：在花费 API 调用之前，使用零依赖的 `node --test` 覆盖来检查请求负载、图层提取、经 HTML 转义的网页卡片导出和 CSP 头。

* * *

## 分步构建

要从零构建并自定义 3D 弹出式海报工作室，请执行以下操作：

1.  **创建一个空项目文件夹**，名为 `popout-poster-studio`，并在 Antigravity 中打开它：
    
    **Antigravity App：**
    
    使用 Finder、文件资源管理器或文件夹选择器创建一个空的 `popout-poster-studio` 文件夹，然后在 **Antigravity App** 中将其作为新项目打开：点击左侧边栏的**新建项目（New Project）**图标，点击**添加文件夹（Add Folder）**选择 `popout-poster-studio`，然后点击**创建（Create）**（参见[项目](https://antigravity.google/docs/projects)）。
    
    **Antigravity CLI：**
    
    在终端中创建并进入该文件夹：
    
    ```bash
    mkdir popout-poster-studio && cd popout-poster-studio
    ```
    
    然后在其内部启动 `agy`：
    
    ```bash
    agy
    ```
    
2.  **运行起始提示。** 先确保 `popout-poster-studio` 是你的活动项目。点击下方卡片上的**在 App 中打开（Open in App）**，或点击**复制提示（Copy prompt）**并粘贴到工作区输入框或 `agy` 中：
    
    ```prompt
    Build a 3D Pop-Out Poster Studio in this folder with zero-dependency Node.js 22+ (ESM) and plain HTML/CSS/JS:
    1) src/nanoBananaClient.mjs calling gemini-nano-banana-3 on the v1beta Interactions API (/v1beta/interactions) to split a flat poster into 4 PNG layers (Layer 0 opaque background, Layers 1-3 transparent cutouts) and edit one layer in place using GEMINI_API_KEY;
    2) server.mjs on 127.0.0.1:4180 with CSP headers, /api/health, /api/samples, /api/decompose, /api/edit-layer, and /api/export-html;
    3) a dark gallery browser UI with mouse-tilted 3D depth, Flat 2D Original, Spread 3D Layers, Edit Any Layer (with an editable swap prompt box, Edit Layer Live button, and bundled zero-key Calico Cat / Shiba Inu Layer 2 sample preview), Warm Lantern / Moonlit Mist / Studio Print lighting, layer toggles, and Save Web Card export;
    4) a bundled 4-layer Kyoto sample poster (plus the Shiba Inu Layer 2 variant) for zero-key preview and node:test unit tests.
    Run npm test and confirm everything passes.
    ```
    
    | 工作室模块 | Antigravity 构建的内容 |
    | --- | --- |
    | **`src/nanoBananaClient.mjs`** | 针对 `/v1beta/interactions` 上的 `gemini-nano-banana-3`，在图层拆分时不强制设置 `background: "transparent"`，使第 0 层保持不透明背景，而第 1 到 3 层返回透明 PNG 抠图。 |
    | **`server.mjs`（`127.0.0.1:4180`）** | 带严格 CSP 头的回环地址静态与 API 服务器，提供 `/api/health`、`/api/samples`、`/api/decompose`、`/api/edit-layer` 和 `/api/export-html`。 |
    | **浏览器画廊 UI 与测试** | 平滑的 3D 鼠标倾斜、**平面 2D 原图（Flat 2D Original）**、**展开 3D 图层（Spread 3D Layers）**、**编辑任意图层（Edit Any Layer）**（包括内置的 Calico Cat 和 Shiba Inu 第 2 层预览）、三种光照预设、**保存网页卡片（Save Web Card）**以及 `node --test` 覆盖。 |
    
3.  **尝试大胆的视觉实验并干净地回滚。** 干净的第 1 轮迭代运行后，用以下后续提示测试一个夸张的视觉改动：
    
    ```text
    Add a loud neon CRT scanline glitch filter over the whole poster.
    ```
    
    当第 2 轮迭代压过你的海报时，直接回滚到干净的第 1 轮迭代，让被否决的视觉编辑同时离开你的文件和活动上下文：
    
    **Antigravity App：**
    
    在对话中悬停**故障轮（the glitch turn）**，点击**撤销（Undo）**，并保持勾选**还原文件更改（Revert file changes）**，以将聊天记录和工作区文件一起回滚到干净的第 1 轮迭代（或取消勾选**还原文件更改（Revert file changes）**，保留代码编辑而只回退对话）。
    
    ![Antigravity App 中的 popout-poster-studio 项目，使用 Gemini 4 Hydrogen Medium，显示在霓虹 CRT 扫描线故障轮上打开的确认撤销（Confirm Undo）弹窗，已勾选「还原文件更改」，列出 studio.test.mjs、app.js 和 index.html 的文件差异，以及蓝色的确认（Confirm）按钮](images/img-01-27f243.webp)
    
    **Antigravity CLI：**
    
    运行 `/rewind`（别名 `/undo`），用 ↑/↓ 选择**故障提示本身（the glitch prompt itself）**，然后按 Enter。Antigravity 会将工作区文件和对话历史都回退到该轮之前的状态（干净的第 1 轮迭代），然后在输入框中预填故障提示，以便你微调一行（例如从霓虹扫描线改为温暖的画廊光照）并重新运行。要保留代码编辑而只回退对话，在空提示框中按两次 Esc 打开仅聊天的回退选择器（↑/↓ 和 Enter；在 `altScreenMode: "always"` 全屏模式下，按两次 Esc 打开转录模式，在那里按两次 r 回退）。
    
    ![Antigravity CLI 使用 Gemini 4 Hydrogen medium，显示回退对话（Rewind Conversation）选择器，其中高亮显示霓虹 CRT 扫描线故障提示（6 个文件更改，+392 -5），位于 7 项通过的 npm test 验证摘要和键盘导航快捷键下方](images/img-02-87a98c.webp)
    
4.  **在侧边起草图层替换提示。** 使用 [`/btw`](https://antigravity.google/docs/commands/btw) 编写针对性的第 2 层替换提示，而不打乱主编码线程：
    
    **Antigravity App：**
    
    运行 `/btw Write a one-line Nano Banana 3 prompt to swap the calico cat on Layer 2 for a smiling Shiba Inu.` 打开[侧问题（Side Question）](https://antigravity.google/docs/commands/btw)标签页，然后复制定制后的提示，准备好粘贴到工作室的**编辑图层提示（Edit Layer Prompt）**框中。
    
    **Antigravity CLI：**
    
    在主线程之外提出侧问题，并将原始 Markdown 回答直接复制到剪贴板：
    
    ```text
    /btw Write a one-line Nano Banana 3 prompt to swap the calico cat on Layer 2 for a smiling Shiba Inu.
    /copy btw
    ```
    
    你定制的图层替换提示现在已在剪贴板中，可直接粘贴到工作室的**编辑图层提示（Edit Layer Prompt）**框中。
    
5.  **在本地验证并启动工作室：**
    
    **Antigravity App：**
    
    Antigravity 在构建期间运行单元测试，并可直接从对话中启动或重启本地服务器。如果工作室尚未运行，请在对话中要求 Antigravity 在端口 `4180` 上启动或重启 `popout-poster-studio`（如需实时 Nano Banana 3 拆分和图层编辑，请在启动前导出 `GEMINI_API_KEY`）。
    
    **Antigravity CLI：**
    
    在你的 `popout-poster-studio` 文件夹中运行单元测试并启动本地服务器：
    
    ```bash
    npm test
    node server.mjs
    ```
    
    在浏览器中打开 `http://127.0.0.1:4180` 并确认各项控件：
    
    *   移动光标会让 Kyoto Twilight 海报平滑地以 3D 倾斜，控制台零错误
    *   点击**展开 3D 图层（Spread 3D Layers）**会把四个透明海报层在 3D 空间中展开，**平面 2D 原图（Flat 2D Original）**则翻回平面海报
    *   在**编辑任意图层（Edit Any Layer）**中，将你的 `/copy btw` 提示粘贴到**编辑图层提示（Edit Layer Prompt）**并点击**实时编辑图层（Edit Layer Live）**（或使用内置的零密钥样本预览），将第 2 层的三花猫换成微笑的柴犬，同时天空（第 0 层）、鸟居（第 1 层）和 KYOTO 标题（第 3 层）保持不变
    *   调整**图层间距（Layer Spacing）**、**倾斜强度（Tilt Strength）**和 **3D 角度（3D Angle）**，在**暖灯笼（Warm Lantern）**、**月光薄雾（Moonlit Mist）**和**工作室印刷（Studio Print）**之间切换，并点击**保存网页卡片（Save Web Card）**导出独立 HTML 文件
    *   可选的实时拆分与编辑：上传任意 PNG、JPEG 或 WebP 海报，添加你的 `GEMINI_API_KEY`，点击**实时拆分（Split Live）**或**实时编辑图层（Edit Layer Live）**即可对你的作品运行 `gemini-nano-banana-3`

* * *

## 为什么 `/rewind` 和 `/copy` 适合这次构建

*   **创意应用欢迎大胆的视觉尝试，而其中一半会失败。** 霓虹故障着色器、重光照滤镜或夸张动画值得实时测试。如果你要求智能体在同一线程中在已被否决的视觉轮次上打补丁，过时的 CSS 和假设会留在你的上下文窗口中，并可能渗入后续编辑。在 `/rewind` 中选择故障轮（或在 Antigravity App 中在故障轮上点击**撤销（Undo）**并勾选**还原文件更改（Revert file changes）**）会同时把工作区文件和聊天记录恢复到干净的第 1 轮迭代，并把提示放回输入框，让你可以调整一个短语。
*   **`/btw` + `/copy btw` 让侧提示保持干净且可直接从剪贴板使用。** 用鼠标拖过换行的终端行会破坏多行提示和 Markdown。通过 `/btw` 提问可以让图层替换提示的构思远离主编码历史，而 `/copy btw` 即使在关闭 `/btw` 卡片后也能把准确的原始 Markdown 放到你的剪贴板。

* * *

## 为什么这个提示有效

起始提示中的三条护栏让构建从第一轮起就可靠：

*   **第 0 层使用不透明背景，前景使用透明抠图**：在图层拆分调用中不设置 `background: "transparent"`，同时设置 `mime_type: "image/png"`，让 `gemini-nano-banana-3` 在第 0 层返回填充好的不透明天空，同时在第 1 到 3 层返回干净的透明抠图，这样你可以倾斜图层或就地编辑某个主体，而不会在背景上打洞。
*   **零密钥的内置样本与单元测试**：包含内置的四层 Kyoto 样本（外加 Shiba Inu 第 2 层变体）和 `node --test` 覆盖，让 Antigravity 在花费任何 API 调用之前就能立即验证 API 请求构造器、图层提取、经 HTML 转义的卡片导出和本地路由。
*   **内置安全的回环默认值**：指定 `127.0.0.1:4180`、严格的 CSP 头和转义的网页卡片导出，引导 Antigravity 自动接入安全的 DOM 渲染、路径防护和内存中的 API 密钥处理。

* * *

## 打造你自己的版本

工作室运行后，将下面的任意后续提示复制并粘贴到你已打开的 `popout-poster-studio` 对话中，或在该项目处于活动状态时点击**在 App 中打开（Open in App）**：

### 浮动立体纸剧场（快速调整）

```prompt
Add a Paper Theater toggle that puts a dark wooden shadow-box frame around the poster and casts soft paper-theater shadows from each floating cutout onto the layer behind it as you move the mouse.
```

### 手机倾斜动作模式（快速调整）

```prompt
Add a Phone Tilt toggle that tilts the 3D pop-out poster automatically using the motion sensors on phones and tablets, plus a Center View button to reset the angle.
```

### 一键前后对比图层条（中级）

```prompt
Add a Save Layer Strip button that draws a clean horizontal breakdown image showing the original flat poster on the left followed by each separated transparent layer on a dark checkerboard card, ready to save as a PNG and share online.
```

* * *

## 故障排除

*   **端口 `4180` 已被占用**：构建步骤的验证服务器可能仍在监听，或其他本地应用绑定到了 `4180`。直接打开 `http://127.0.0.1:4180`，在对话中要求 Antigravity 在另一个端口重启工作室，或在终端中运行 `PORT=4181 node server.mjs`。
*   **实时海报拆分返回鉴权错误**：确认在启动 `server.mjs` 的同一个 shell 或会话中导出了 `GEMINI_API_KEY`（如果你的 UI 包含密钥输入框，也可将其粘贴到实时拆分面板）。没有密钥时你仍可继续预览内置的 Kyoto Twilight 海报和 Calico Cat 到 Shiba Inu 的替换。
*   **在 `/rewind` 或 App 的撤销中选择了第 1 轮而非故障轮**：`/rewind` 和**撤销（Undo）**都会回退到你所选轮次*之前*的状态。始终选择**故障轮本身**（第 2 轮）以回到干净的第 1 轮迭代；选择第 1 轮会回退到最初构建工作室之前。
*   **重启服务器后浏览器未更新**：确认本地服务器仍在监听（在 **Antigravity App** 中，要求 Antigravity 重启 `popout-poster-studio`；在 **Antigravity CLI** 中，检查运行 `node server.mjs` 的终端），并强制刷新 `http://127.0.0.1:4180`。

* * *

## 后续步骤

[

CLI 指南

管理 CLI 对话

了解 /rewind、/fork 和 /resume 如何跨文件和聊天记录保持长会话整洁。

](https://antigravity.google/docs/cli/conversations/)[

功能指南

侧问题命令（/btw）

在智能体工作时提出只读的侧问题，并用 /copy btw 干净地复制回答。

](https://antigravity.google/docs/commands/btw/)[

博客

Nano Banana 3 在 Google Antigravity 中

了解 Nano Banana 3 如何驱动透明抠图、参考引导的视觉生成和多轮一致性。

](https://antigravity.google/blog/nano-banana-3/)
