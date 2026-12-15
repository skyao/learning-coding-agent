---
title: "深入了解 Pi"
linkTitle: "Flavio Copes 深度介绍"
date: 2026-09-23
originalTitle: "A deep dive into Pi"
sourceUrl: "https://flaviocopes.com/pi/"
altUrls: ["https://flaviocopes.com/pi.md"]
author: "Flavio Copes"
publisher: "flaviocopes.com（Flavio Copes 个人网站）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [实测评测, 扩展机制, 安全, 产品形态]
products: [pi]
updatedAt: "2026-12-09"
dateNote: "date 与 updatedAt 取页面 article:published_time、article:modified_time。2026-12-15 发现原文更新：文章从「按 1.0 核对」改为追至 1.9，补充 Google AI Ultra 登录与 `pi auth`、Nix 安装、`llama.cpp` 路由与本地分类器、模型标签与排序、`2026-07-28` 无状态 MCP、codemode 的 `api()`/系统提示 `codemode` 区、`pi.appendUsage()`、`pi.registerToolRenderer()`、Mermaid 与 OSC 7501/7577、JSON schema 和新的工具标志等，并更新截图；目录与 date 不改。"
---

{{< source-info >}}

**收录说明**：个人技术网站的长文，含作者自己 2026 年 4 月底以来的使用记录。下载站点提供的 Markdown 版（pi.md），与网页正文相同；删去与 frontmatter 重复的标题和作者、日期、标签信息行，开头的介绍视频改为视频占位行，图片地址去掉版本参数后下载到 images/。原文存为 original.md。已翻译。

**内容摘要**：Flavio Copes 介绍 Pi 是运行在终端的小型开源（MIT）编程智能体，只有 `read`、`write`、`edit`、`bash` 四个工具，其余靠 TypeScript 扩展或 Pi 包添加；文章原按 2026 年 10 月的 1.0 版核对，2026-12-15 更新为追至 1.9，补充几乎每周发布的新版本特性（Google AI Ultra 登录、原生 `llama.cpp` 路由、无状态 MCP、codemode `api()`、终端会话恢复）。文章依次讲安装（新增 Nix 方式）、选模型（订阅、API key、本地模型；1.9 起 `/login google-ai-ultra` 可用 Gemini 4 Hydrogen、Neon、Carbon 与 Gemini 3.5 Flash-Lite，凭据 7 天过期且受 Google 未付费服务条款约束；另有 `pi auth` 命令、`!command` 取密钥、`llama.cpp` 路由与本地分类器）、会话树（新增会话目录迁移、恢复工具集、`/share` 目标设置）、skills 与提示模板、扩展（新增 `pi.appendUsage()`、`pi.registerToolRenderer()`、`blockedKind` 等）、Pi 包（`pi update --extensions`、`pi.dev/schemas/` JSON schema）、MCP（1.0 起内置，支持无状态 `2026-07-28`，codemode 说明与系统提示 `codemode` 区、约一分钟等待连接中服务器）、脚本调用与 SDK 嵌入，并指出 1.0 起默认全屏运行、终端可渲染 Mermaid 图并支持 OSC 7501/7577 状态与会话恢复。安全一节称 Pi 以用户权限运行、没有沙箱，项目信任（project trust）也不是沙箱，列出 Docker、Gondolin 扩展、OpenShell、Docker Sandboxes 等隔离做法；文中另说明 1.7 已完全移除安装/更新遥测。文末有 Pi 与 fx（Vercel Labs）、Claude Code、Codex CLI、OpenCode 的功能对比表，以及作者用 ChatGPT 订阅、在 GPT-5.5 与 Claude Opus 4.7 间切换完成的几个实际任务（整理 skills、做 Three.js 小游戏、排查 Astro + PocketBase 项目等）。

**保留理由**：已收的第三方评测对应 0.84 版，这篇是基于 1.0 的完整上手说明，附有第三方用户的真实使用记录和与 fx、Claude Code、Codex CLI、OpenCode 的对比表。

---

> Pi 是一个面向终端的极简开源编程智能体。安装它、选一个模型、用 TypeScript 扩展它，再把它与 Claude Code 和 Codex 做比较。

[视频：Pi 介绍视频](https://images.flaviocopes.com/pi/intro.mp4)

Pi 是一个运行在终端里的小型开源编程智能体。你交给它一个任务，模型用四个工具在你的项目上工作：`read`、`write`、`edit` 和 `bash`。其他所有东西，从子智能体到权限提示，都要你自己用 TypeScript 扩展或包来添加。

[Mario Zechner](https://mariozechner.at) 发起了它，采用 MIT 许可。2026 年 4 月他加入了 [Earendil](https://earendil.com)，这家公司由 Armin Ronacher 和 Colin Daymond Hanna 创立，Pi 也随之加入。代码现在位于 [github.com/earendil-works/pi](https://github.com/earendil-works/pi)，网站是 [pi.dev](https://pi.dev)。

![pi.dev 首页，带有安装命令](images/img-01-c15097.png)

Pi 于 2026 年 10 月达到 1.0，Earendil 的[公告](https://earendil.com/posts/pi-1-0/)称它是一个人们和企业可以依赖的稳定版本。它仍然几乎每周发布新版本，到 1.9 增加了 Google AI Ultra 登录、原生 `llama.cpp` 路由支持、无状态 MCP、codemode 中的 `api()` 查找，以及终端会话恢复。

## 为什么是 Pi？

大多数编程智能体试图替你做所有事情。Claude Code、[Codex](https://flaviocopes.com/codex/) 和 [OpenCode](https://flaviocopes.com/opencode/) 都带有计划模式、[子智能体](https://flaviocopes.com/ai-glossary/subagents/)、MCP 客户端、待办列表和权限对话框。

Pi 故意省掉了其中大部分。用 pi.dev 的话说，它「跳过了子智能体和计划模式之类的功能」，你可以自己构建，或安装一个按你的方式实现这些功能的包：

- 没有子智能体。在 [tmux](https://flaviocopes.com/tmux/) 中再启动几个 Pi 实例，或者构建你自己的。
- 没有权限弹窗。在容器里运行它，或者编写你想要的确认流程。
- 没有计划模式。把计划写进文件。
- 没有内置待办。用一个 `TODO.md` 文件。
- 没有后台 bash。用 tmux。

MCP 曾经也在这份清单上。旧版 README 让你改写成带 README 的 CLI 工具，Earendil 也多次对 MCP 说不。Pi 1.0 已内置它，Earendil 在[「你们说不做 MCP！」](https://earendil.com/posts/you-said-no-mcp/)一文中解释了这个态度转变。后面有[专门一节](#connect-mcp-servers)讲它。

你得到的反而是一个简短的系统提示词、一个覆盖大多数提供方的模型选择器、可以像树一样分支的会话，以及一个能触及几乎所有内容的扩展 API。

其理念是围绕你的工作方式塑造智能体。而且智能体可以塑造自己：让 Pi 写一个扩展，输入 `/reload`，新功能就出现了。

pi.dev 首页用一个实时演示展示了这一点：在那里你让 Pi 修改你正在看的网站。

![pi.dev 上的「Why Pi?」区域，带有交互式 Pi 演示](images/img-02-fa622a.png)

这也是 Pi 出现在其他项目中的原因。[OpenClaw](https://github.com/openclaw/openclaw) 把它用作自己的智能体，[Flue 框架](https://flaviocopes.com/flue-framework/)也运行在它上面。这个编程智能体只是一个 monorepo 中的一个包，该仓库还包含 `pi-ai`（面向众多 LLM 提供方的统一 API）、`pi-agent-core`（智能体循环）和 `pi-tui`（终端 UI）。

```mermaid
flowchart TD
  accTitle: Extending the Pi core
  accDescr: Pi starts with read, write, edit and bash. TypeScript extensions add custom behavior, and reload brings the new extension into the session.
  A[Pi core] --> B[read, write, edit and bash]
  A --> C[TypeScript extension]
  C --> D[Custom tool or behavior]
  D --> E[Reload extensions]
  E --> F[Use the extension in the session]
```

## 安装

Pi 是一个 Node.js 程序，所以你需要安装较新版本的 Node。

最简单的方式是用 npm：

```bash
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

`--ignore-scripts` 标志阻止依赖安装脚本运行。Pi 不需要它们，项目在每条安装命令中都推荐加上它。

另一种方式是官方安装脚本，它会检查你的环境，在缺少 Node 时提供安装选项。然后它把同一个 npm 包安装到 `~/.pi/agent` 下它自己的文件夹中，固定所有依赖版本，此后 Pi 用 `pi update` 自我更新。如果它发现你用 npm 安装过 Pi，会主动提出把它迁移过去：

```bash
curl -fsSL https://pi.dev/install.sh | sh
```

在 Omarchy 上，用 `omarchy pkg add nodejs npm` 安装 Node 和 npm，然后使用 npm 命令。如果你使用 Nix，`nix run github:earendil-works/pi/stable` 运行最新发布版，`nix profile add github:earendil-works/pi/stable` 安装它。Pi 还为 Windows 提供了 PowerShell 安装器。

检查是否安装成功：

```bash
pi --version
```

如果你在 2026 年 5 月之前安装过 Pi，你用的是旧包。它发布时名为 `@mariozechner/pi-coding-agent`，该名称现已弃用，也不会再有新版本。要获取当前版本，请卸载旧包并安装新包：

```bash
npm uninstall -g @mariozechner/pi-coding-agent
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

你的设置、登录和会话位于 `~/.pi/agent`，它们会留在原地。

## 选择模型

Pi 可以使用你自己带来的模型，有三种选择。

### 使用你已经付费的订阅

启动 `pi` 并输入：

```text
/login
```

然后选择一个提供方。Pi 可以用 ChatGPT 计划、GitHub Copilot、[Google AI Ultra](https://flaviocopes.com/google-ai-ultra/) 计划、Grok 或 X 订阅、Meta 的 Muse、Kimi Code、OpenRouter 以及 Claude Pro 或 Max 登录。它还接受来自 OpenCode Go、Z.AI 的 GLM Coding Plan、Qwen Token Plan 和 Xiaomi MiMo Token Plan 的计划 API key，以及 Radius——Earendil 自家面向 Pi 的 AI 网关。

在 1.0 中，ChatGPT 位于 OpenAI 提供方下，所以 `/login openai` 会直接带你到那里。通过 Codex 的旧登录方式仍在列表中，名为「OpenAI Codex (legacy)」，我截图中看到的就是它（截图拍摄于 1.0 之前）：

![旧版 Pi 中的 /login 提供方列表，已存储 OpenAI Codex](images/img-03-275ebe.png)

我选择的是 ChatGPT 那一个。OpenAI 官方支持从 Pi 使用它，请求会记入你的计划配额。我在[如何在其他应用中使用 ChatGPT 订阅](https://flaviocopes.com/sign-in-with-chatgpt/)中解释了其原理。如果你完全不想再订阅一个服务，[OpenCode 可以使用 DeepSeek 或本地 Ollama 模型](https://flaviocopes.com/coding-agents-without-subscription/)，你只需为用量或硬件付费。

自 Pi 1.9 起，`/login google-ai-ultra` 可以在 Google 的[第三方编程智能体试点](https://flaviocopes.com/google-ai-account-bans/)下登录个人 Google AI Ultra 账户，并给你 Gemini 4 Hydrogen、Gemini 4 Neon、Gemini 4 Carbon 和 Gemini 3.5 Flash-Lite。全部四个模型共享一个月度额度，当用完额度时 Pi 会停下并显示 Google 的重置消息，以便你在那之前切换到 `GEMINI_API_KEY`。

使用该登录方式要记住两件事：Google 每 7 天让它过期，因此你需要重新运行 `/login`；并且请求遵循 Google 的 Unpaid Services 条款，Google 可能记录和审查提示词及响应。

使用 Claude 那个方式要小心。当你用该登录方式使用 Claude 模型时，Pi 会警告你第三方智能体会从 Claude 的额外用量中扣费（按 token 计费），而不是使用你的计划限额。你会在账单上看到它。

Token 保存在 `~/.pi/agent/auth.json` 中并会自动刷新。在浏览器无法访问 Pi 的机器上（比如通过 SSH 使用的服务器），Pi 会要求你把最终的跳转 URL 或代码粘贴回终端。

你也可以不启动会话，直接从 shell 登录和登出：

```bash
pi auth login google-ai-ultra
pi auth logout google-ai-ultra
pi auth check --provider openai --json
```

传入 `--api-key` 可以在不回显的情况下存储密钥，或在 SSH 上使用 `--no-browser` 强制采用设备码或复制代码流程。

### 使用 API key

每个提供方都有一个环境变量。导出它并启动 Pi：

```bash
export ANTHROPIC_API_KEY=sk-ant-...
pi
```

列表很长：Anthropic、OpenAI、Google Gemini 和 Vertex、Amazon Bedrock、Azure OpenAI、Mistral、Groq、Cerebras、xAI、DeepSeek、OpenRouter、Vercel AI Gateway、Cloudflare Workers AI 和 AI Gateway、Hugging Face、Fireworks、Together AI 等等。使用 OpenRouter key 时，Pi 只获取该 key 被允许调用的模型，并带上实际的上下文大小和价格。`pi --help` 会打印大多数变量名，文档中的[提供方页面](https://pi.dev/docs/latest/providers)列出了全部。

如果你不想让原始密钥躺在 `~/.pi/agent/auth.json` 中，给 `key` 字段加上 `!` 前缀并指向你的密钥管理器，例如 `"!security find-generic-password -ws 'anthropic'"`。Pi 在首次需要密钥时运行该命令，并为该进程缓存标准输出。

### 使用本地模型

Pi 可以与任何支持 OpenAI、Anthropic 或 Google API 的东西对话，包括运行在你本机上的 `llama.cpp`、Ollama、LM Studio 和 vLLM。

最顺畅的本地配置是内置的 `llama.cpp` 路由提供方。启动 `llama serve`（或打开 Llama 桌面应用），然后在 Pi 中运行 `/login llama.cpp` 并接受默认的 `http://127.0.0.1:9931` URL，或者在启动 Pi 前导出 `LLAMA_BASE_URL`。

连接后，`/llama` 让你按需加载和卸载模型，或者直接搜索 Hugging Face 并从 Pi 下载 GGUF 量化版本。当路由自动加载模型时，`/model` 还会显示位于 Hugging Face 缓存或 `--models-dir` 中的未加载模型，并在你选择时加载它们。

自 Pi 1.9 起，`/model` 和 `/llama` 会为每个条目标记（`preset`、`models-dir`、`hf cache`、`same repo as <preset>`、`draft for <preset>`），并把已加载模型和预设排在缓存副本与草稿模型前面。这避免了模糊的 `--model` 标志误选一个小型草稿模型。

在 `llama.cpp` 0.6.0 及更高版本上，像 Julia-1、Laya、Kev、lev 和 OpenJev 这样的本地决策模型也会原生作为 codemode 脚本的分类器出现。普通本地聊天模型甚至可以用下一个 token 概率作为分类器运行。

对于 LM Studio、Ollama 或任何其他 OpenAI 兼容服务器，你在 `~/.pi/agent/models.json` 中添加一个提供方。这是我为 LM Studio 配置的：

```json
{
  "providers": {
    "lmstudio": {
      "baseUrl": "http://localhost:1234/v1",
      "api": "openai-completions",
      "apiKey": "lmstudio",
      "models": [{ "id": "google/gemma-4-26b-a4b" }]
    }
  }
}
```

LM Studio 会忽略 API key，但 Pi 会隐藏没有 key 的模型，所以任何值都行。

检查 Pi 是否能看到它：

```bash
pi --list-models lmstudio
```

```text
provider  model                   context  max-out  thinking  images
lmstudio  google/gemma-4-26b-a4b  128K     16.4K    no        no
```

对于 Ollama，把 `baseUrl` 设为 `http://localhost:11434/v1`。有些本地服务器不理解 Pi 发送给推理模型的 `developer` 角色，对这类服务器你在提供方中添加 `"compat": { "supportsDeveloperRole": false }`。如果你是本地模型新手，从[如何用 Ollama 运行本地 LLM](https://flaviocopes.com/ollama-local-llm/)或[如何在本地运行 LLM](https://flaviocopes.com/run-llm-locally/)开始。在 LM Studio 上使用 OpenCode，见[如何在 LM Studio 中用本地模型运行 OpenCode](https://flaviocopes.com/opencode-lm-studio/)。对于 LM Studio 自己的智能体应用，见[LM Studio Bionic 完整指南](https://flaviocopes.com/lm-studio-bionic/)。

在这里要管理好预期。使用 Gemma 4 26B 时，Pi 正确回答了关于一个小项目的问题，并读取了所需的文件。当我让它写一个测试文件时，模型在思考中描述了工具调用却没有真正调用，磁盘上没有出现任何文件。本地模型必须擅长工具调用，而这正是小模型落后于托管模型的地方。

## 第一次会话

进入一个项目并启动 Pi：

```bash
cd ~/www/flaviocopes.com
pi
```

屏幕顶部有一个页眉，列出 Pi 加载的 `AGENTS.md` 文件、skills 和扩展。下面是消息，然后是供你输入的编辑器，再下面是页脚。

自 1.0 起，Pi 默认全屏运行。编辑器和页脚留在底部，对话在它们上方用鼠标滚轮或 `Page Up`、`Page Down` 滚动。`Ctrl+Shift+F` 可以搜索，退出时 Pi 会把 transcript 打印到终端。如果你更想保留终端自己的回滚，在 `/settings` 中选择常规模式，或用 `--tui-mode regular` 启动 Pi。

在全屏模式下链接仍可点击。在 [Ghostty](https://flaviocopes.com/ghostty/) 中，如果你想用 Ghostty 自己的链接预览，请按住 `Shift+Command`（Linux 上是 `Shift+Ctrl`），因为 Pi 捕获了鼠标。

Pi 还会从终端主题中取色，因此与你的配色相配，并在终端从浅色切换到深色时随之切换。它还能直接在终端中渲染 Mermaid 图，包括饼图和可点击的标签（在终端支持的情况下）。

在支持 Program Status 协议（OSC 7501）和 Program Resume（OSC 7577）的终端中（如 [Rex](https://flaviocopes.com/rex/)），Pi 会报告它正在工作、等待对话框、完成还是出错。如果终端重启并关闭了 Pi，它可以在同一文件夹中用原始会话 ID、工具标志和指令重新打开你的会话。在剪贴板检测失败的远程 SSH 或多路复用会话中，设置 `PI_CLIPBOARD_OSC52=1` 可以把复制内容转发回你本地的剪贴板。

输入请求并按回车：

```text
What does this app do? Don't change any files.
```

模型读取文件并运行命令，每个工具调用发生时你都能看到。`Ctrl+O` 折叠和展开长工具输出。

这是我询问本站点仓库时得到的结果：

![Pi 解释 flaviocopes.com 仓库，页脚显示 token、成本、上下文和模型](images/img-04-c80c88.png)

页脚值得一看。它显示文件夹和 Git 分支、输入和输出 token（`↑` 和 `↓`）、缓存读取（`R`）和缓存命中率（`CH`）、成本，以及上下文窗口的使用比例。`(sub)` 表示成本由订阅覆盖，这里是我们的 ChatGPT 计划。右侧显示模型和思考级别。

当模型像 Claude 那样其[提示词缓存](https://flaviocopes.com/agent-prompt-caching/)在几分钟后过期时，那些缓存数字很重要。在长时间工具运行期间，Pi 会在缓存过期前刷新它；在 `/settings` 中启用 `cacheWarming` 后，当轮次之间的空闲期间预计刷新能够回本时，它还能让符合条件的缓存保持温暖最长 30 分钟。在会话中途切换思考级别也会在支持的 OpenAI GPT-6 和 GitHub Copilot 模型上保留缓存。`/session` 详细显示会话的成本和缓存使用，`/settings` 中的 Notices 让你分别开关缓存未命中、缓存预热、压缩成本和丢弃推理项的提醒。

有几样东西让编辑器更快：

- 输入 `@` 来模糊搜索文件并把它附加到消息中。
- 以 `!` 开头的一行运行 shell 命令并把输出发送给模型。`!!` 运行它但不发送输出。
- `Ctrl+V` 粘贴图像，或者你可以把图像拖到终端上。
- `Shift+Enter` 添加新行，`Ctrl+G` 打开 `$EDITOR` 处理长提示词。

### 在它工作时引导它

你不必等智能体完成。在它工作时输入并按回车，Pi 会在当前工具调用一结束就交付那条消息。这就是在它再写三个文件之前说「不，用现有的 helper」的方式。

`Alt+Enter` 则排队一条后续消息，等待智能体完成后再处理。`Escape` 停止一切，并把你排队的消息放回编辑器。

### 切换模型和思考级别

`Ctrl+L` 打开模型选择器，你可以在会话中途切换。切换时，Pi 会丢弃前一个模型的思考块，而不是把它们作为纯文本喂给新模型。`Shift+Tab` 循环切换思考级别，从 `off` 到 `max`（对于其聊天模板声明了特定努力级别的 `llama.cpp` 模型，例如 Qwen3.8 的 `low`、`medium` 和 `xhigh`，`/thinking` 提供那些确切级别，并且即使服务器设置了 `reasoning = off` 也启用思考）。

`/model` 和 `/scoped-models` 显示模型标签（如 `preset` 或 `hf cache`），并按优先级对搜索结果排序，扩展提供方可以设置它们自己的 `label` 和 `rank` 字段。如果你经常使用两三个模型，运行 `/scoped-models` 挑选它们，然后用 `Ctrl+P` 在这个短列表中循环切换。

你最常用的命令是 `/model`、`/settings`、`/resume`、`/new`、`/compact` 和 `/tree`。`/hotkeys` 显示所有快捷键。

## 给它项目指令

启动时，Pi 从 `~/.pi/agent/`、每个父文件夹和当前文件夹读取 `AGENTS.md`，并把它们连接起来。如果没有 `AGENTS.md`，它会读取 `CLAUDE.md`，所以为 Claude Code 设置好的项目可以原样使用。

你在这里放你的约定、运行测试的命令以及智能体绝不能碰的东西。我在[AGENTS.md 那篇文章](https://flaviocopes.com/agents-md/)中解释了应该放什么进去。

Pi 还允许你修改系统提示词本身。项目中的 `.pi/SYSTEM.md` 替换默认提示词，`APPEND_SYSTEM.md` 向其追加内容。默认提示词很短，所以你有空间放自己的内容。

## 会话是树

Pi 把每个会话保存为 `~/.pi/agent/sessions/` 中的 [JSONL](https://flaviocopes.com/jsonl/) 文件，按文件夹分组。用下面的命令恢复最新的会话：

```bash
pi -c
```

或者选一个更早的：

```bash
pi -r
```

与其他智能体不同的是，会话是一棵树而不是一条线。每个条目指向它的父条目，所以你可以回到任何更早的消息并从那里继续。旧分支保留在文件中。

输入 `/tree`（或按两次 `Escape`）查看它。选一个点，你就从那里继续。在某个条目上按 `Shift+L` 可以把它标记为书签。

其他命令建立在同一想法上：

| 命令 | 新会话？ | 从何处开始 | 何时使用 |
| --- | --- | --- | --- |
| `/new` | 是 | 空对话 | 旧上下文不再有用时 |
| `/compact` | 否 | 当前点 | 上下文有用但太大时 |
| `/tree` | 否 | 本会话中的任意点 | 你想从更早处再试一次时 |
| `/fork` | 是 | 你的一条更早消息 | 你想重写旧请求时 |
| `/clone` | 是 | 当前点 | 你想在实验前复制一份时 |

让我困惑的是，这些命令移动的是*对话*，而不是你的文件。

我当时在用 Pi 做一个小型 3D 游戏：狗拉着雪橇穿过雪地。在要求改变狗转弯方式之前，我运行了 `/clone`，以便如果不喜欢可以回退。然后我问 Pi 如何回滚。回到那个 clone 会恢复对话，却不会恢复代码，因为 Pi 已经把修改写入磁盘。

要撤销文件修改，请使用 Git。在尝试之前先提交，如果不喜欢就用 `git restore .`。Pi 自带一个示例扩展 `git-checkpoint.ts`，它在每一轮暂存你的改动并在你在树中移动时恢复它们——如果你想把两者绑定起来的话。

还有几个会话工具：

- `/compact` 总结旧消息以释放上下文，并使用模型的完整输出限制，这样长推理不会截断总结。Pi 也会在接近上限时自动运行它，完整历史仍保留在文件中。
- 如果会话的原始文件夹被移动或删除，你在恢复时可以直接把它 fork 到当前文件夹，这样后续恢复不再询问缺失的路径。
- 恢复的会话记得哪些工具处于活动状态，`--tools +name,-name` 在它们之上进行调整。
- `/export` 把会话保存为 HTML 页面或 JSONL。
- `/share` 上传它并给你一个可以渲染它的链接。在设置中设置 `sessionShareDestination` 可选择 `auto`、私有 GitHub `gist` 或 `radius` artifact。
- `--no-session` 运行 Pi 而不保存任何东西。

## 技能与提示词模板

**技能（skill）** 是一个包含 `SKILL.md` 文件的文件夹，告诉模型如何完成一项工作。Pi 遵循 [Agent Skills 标准](https://agentskills.io)，所以同样的技能可以在 Claude Code、Codex 和 Cursor 中使用。如果你还没有写过，[如何编写 Agent Skill](https://flaviocopes.com/agent-skills/) 会带你上手。

Pi 在 `~/.pi/agent/skills/`、`~/.agents/skills/` 以及项目内的 `.pi/skills/` 或 `.agents/skills/` 中查找技能。它在提示词中列出可用的技能，模型只在需要时加载完整文件。你也可以直接调用一个：

```text
/skill:wrangler
```

第一次这让我很惊讶。我在 home 文件夹启动 Pi，它在页眉中列出了 `remotion-best-practices` 和 `wrangler` skills，因为它们已经通过另一个智能体存在于 `~/.agents/skills/` 中。为了查看你 Mac 上每个智能体拾取了哪些 skills，我使用 [Skill Cabinet](https://flaviocopes.com/apps/skill-cabinet/)。

**提示词模板**是一个用斜杠命令展开的 Markdown 文件。把下面保存为 `~/.pi/agent/prompts/review.md`：

```markdown
---
description: Review staged git changes
---
Review the staged changes (`git diff --cached`). Look for bugs,
missing error handling and anything that breaks the tests.
```

现在在编辑器中输入 `/review` 就会展开成那段提示词。模板也接受参数，用 `$1`、`$2` 和 `$@`。

## 扩展

扩展是你改变 Pi 行为的方式。扩展是一个导出一个函数的 TypeScript 文件。该函数获得 Pi API，借助它可以：

- 注册模型可以调用的工具
- 添加斜杠命令和键盘快捷键
- 监听事件，并在工具调用运行前阻止或修改它们
- 用对话框询问用户某些事情（并用 `blockedKind` 标记，让兼容终端知道这是权限检查、问题还是登录）
- 替换 UI 的部分内容，如页脚或编辑器，或者用 `pi.registerToolRenderer()` 为尚未加载的工具注册自定义渲染器
- 用 `pi.appendUsage()` 记录来自旁路调用或子智能体的额外 token 和成本用量，使页脚和 `/session` 的总计保持准确
- 在对话中途修改系统提示词或活动工具
- 注册虚拟模型、自定义排序提供方和 MCP 服务器

当扩展修改提示词或工具时，Pi 会把改动写入会话。它能在 `/resume` 和 `/tree` 后保留，并且在支持它的模型上提示词缓存保持有效。

Pi 直接加载 TypeScript 文件，所以没有构建步骤。

### 阻止一条命令

Pi 没有权限提示，所以让我们在重要的地方加一个。这个扩展阻止智能体运行 `git push`。当 Pi 在带 UI 的情况下运行时，它会先问你。在脚本中，它阻止 push。

把它保存为项目中的 `.pi/extensions/no-push.ts`：

```ts
import type { ExtensionAPI } from '@earendil-works/pi-coding-agent'
import { isToolCallEventType } from '@earendil-works/pi-coding-agent'

export default function (pi: ExtensionAPI) {
  pi.on('tool_call', async (event, ctx) => {
    if (!isToolCallEventType('bash', event)) return
    if (!/\bgit\s+push\b/.test(event.input.command)) return

    if (!ctx.hasUI) {
      return { block: true, reason: 'git push is blocked, ask the user to push' }
    }

    const ok = await ctx.ui.confirm('git push', `Run "${event.input.command}"?`)
    if (!ok) return { block: true, reason: 'The user said no' }
  })
}
```

`tool_call` 事件在每个工具运行前触发。`isToolCallEventType` 把它收窄到 `bash` 工具，于是 `event.input.command` 有了类型。返回 `{ block: true }` 会取消调用，模型会收到 `reason` 作为工具结果。

我让 Pi 在脚本中运行 `git push origin main`，bash 工具返回了 `git push is blocked, ask the user to push`。

### 添加一个工具

现在来一个自定义工具。我检查一篇文章有多少词散文，不计数代码块。把它做成工具，放在 `.pi/extensions/prose-words.ts` 中：

```ts
import { readFile } from 'node:fs/promises'
import type { ExtensionAPI } from '@earendil-works/pi-coding-agent'
import { Type } from 'typebox'

export default function (pi: ExtensionAPI) {
  pi.registerTool({
    name: 'prose_words',
    label: 'Prose words',
    description: 'Count the words in a Markdown file, skipping code blocks',
    parameters: Type.Object({
      path: Type.String({ description: 'Path to the Markdown file' }),
    }),
    async execute(toolCallId, params) {
      const text = await readFile(params.path, 'utf8')
      const prose = text.replace(/```[\s\S]*?```/g, '')
      const words = prose.split(/\s+/).filter(Boolean).length
      return {
        content: [{ type: 'text', text: `${params.path} has ${words} words of prose` }],
        details: { words },
      }
    },
  })
}
```

`description` 是模型决定何时使用该工具时读取的内容，所以要为模型编写它。`parameters` 是一个 [TypeBox](https://github.com/sinclairzx81/typebox) 模式，Pi 会把它转换成模型看到的 JSON schema。你放进 `content` 的内容都会返回给模型。

问「README.md 里有多少词散文？」，模型就会调用 `prose_words` 而不是手动数。

### 虚拟模型

扩展还可以注册**虚拟模型**。你在 `/model` 中像选择任何其他模型一样选择它，它会在每次请求时决定由哪个真实模型应答，以及以何种思考级别应答。路由器可以把快速问题发给小型、便宜的模型，把难题发给大模型，而你始终只选中一个模型。

页脚会同时显示两者，例如 `auto • high → gpt-5.6-luna • medium`，`/session` 按真实模型拆分成本。Pi 自带一个 `jev-router.ts` 示例，让 TypeSafe 的 [Jev](https://flaviocopes.com/jev/) 决定何时切换，Earendil 的 1.0 公告展示了一个用 Claude Opus 规划、把实现交给 GPT 的路由器。

### 扩展放在哪里

`~/.pi/agent/extensions/` 中的扩展在每个项目中都加载。`.pi/extensions/` 中的扩展只在该项目中加载，而且只在你信任它之后才加载（稍后详述）。做快速测试时，直接加载一个文件：

```bash
pi -e ./no-push.ts
```

编辑扩展并输入 `/reload`，Pi 无需重启就能拾取改动。

记住你可以让 Pi 替你写扩展。它的文档是 npm 包的一部分，智能体知道去哪里找。Pi 还自带超过 50 个示例扩展，包括计划模式、子智能体、权限门、受保护路径、SSH 执行、待办列表，以及——没错——Doom。

### 项目信任

一个克隆来的仓库可能带有 `.pi/extensions` 文件夹，而扩展会以你的完整权限运行。所以第一次在带有项目设置、MCP 服务器、扩展、skills 或提示词的文件夹中启动 Pi 时，它会问你是否信任它。答案保存在 `~/.pi/agent/trust.json` 中，之后可以用 `/trust` 修改。

脚本不会得到这个提示。在打印模式下，Pi 会跳过项目扩展，除非你传入 `--approve`（或 `-a`）。我在 `prose_words` 工具上踩过这个坑。没有 `-a` 时工具不存在，模型自己数了词。加上 `-a` 后它调用了工具。

注意 `AGENTS.md` 和 `CLAUDE.md` 无论如何都会加载。信任只保护那些能运行代码或修改设置的文件。

## Pi 包

包捆绑扩展、skills、提示词模板和主题，因此你可以通过 npm 或 Git 分享它们：

```bash
pi install npm:@foo/pi-tools
pi install git:github.com/badlogic/pi-doom
```

加上 `-l` 可以安装到项目中而不是全局。`pi list` 显示已安装的内容，`pi config` 开关单个资源，`pi update --all` 更新 Pi 和每个包（`pi update --extensions` 打印每个包的版本或提交变化，Pi 会在下次全新启动时显示扩展更新日志）。

Pi 还在 `https://pi.dev/schemas/` 发布 `settings.json`、`models.json`、`keybindings.json`、`mcp.json` 和主题的 JSON schema，因此添加 `"$schema"` 就能在编辑器中获得自动补全和校验。

创建一个包意味着在 `package.json` 中添加一个指向你的文件夹的 `pi` 键。你可以在 npm 上 [`pi-package` 关键词](https://www.npmjs.com/search?q=keywords%3Api-package)下找到包。

使用包要小心。扩展会运行任意代码，skill 可以告诉模型运行任何东西。安装前请阅读源码，并在来源后面加上 `@` 和版本或 Git 标签，以固定你审查过的版本。

## 连接 MCP 服务器

MCP（Model Context Protocol）是智能体连接其他应用和服务的常见方式。Pi 过去把它留给扩展，自 1.0 起已内置。它读取与 Claude Code 和 Cursor 相同的 `mcpServers` 格式，所以你可以从它们的配置文件中复制条目。

你从 shell 添加服务器。这是 Cloudflare 的文档服务器，不需要登录：

```bash
pi mcp add cloudflare-docs --url https://docs.mcp.cloudflare.com/mcp
pi mcp list
```

`pi mcp list` 连接每个服务器并打印它找到的内容：

```text
cloudflare-docs: connected, 2 tools (codemode, global)
  https://docs.mcp.cloudflare.com/mcp
  tools: search_cloudflare_documentation, migrate_pages_to_workers_guide
```

服务器保存在 `~/.pi/agent/mcp.json`，当你传入 `-l` 时保存在项目的 `.pi/mcp.json`（只在你信任项目后才读取）。只包含 `enabled` 或 `exposure` 的项目条目可以为一个仓库覆盖该全局服务器，而无需重复其 URL 或凭据；添加 `"$schema": "https://pi.dev/schemas/mcp.schema.json"` 可获得编辑器校验。

对于本地服务器，把它的命令放在 `--` 后面，如 `pi mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem .`。对于需要登录的服务器（如 Sentry 的），`pi mcp login <name>` 打开浏览器；在会话内 `/mcp` 列出服务器，让你登录、重连和开关它们。

Pi 还会自动与拒绝 `initialize` 的服务器使用无状态的 `2026-07-28` MCP 修订版通信，或者在你设置 `"protocol": "2026-07-28"` 时使用。

默认情况下，Pi 不会把每个 MCP 工具模式都倒进提示词。当你配置一个服务器时，它会启用**codemode**，模型在其中编写简短的 JavaScript 脚本并像函数一样调用工具，例如 `tools.mcp__cloudflare_docs__search_cloudflare_documentation({ query: '...' })`。

只有脚本输出的内容才会返回给模型，因此一个脚本可以并行运行多个搜索，并在结果触及上下文窗口前过滤它们。

`codemode` 工具描述保持简短且在会话间不变，而脚本可调用的工具和 MCP 服务器以每个命名空间一行的形式出现在系统提示词的 `codemode` 区域中（带有 `codemode` 或 `deferred` 工具的服务器在启动时显示为正在连接）。Codemode 脚本启动时不会阻塞在慢速 MCP 服务器上：只有命名了正在连接服务器的工具调用或 `api()` 查找才会等待它（最长一分钟），扩展可以用 `pi.registerPendingNamespace()` 注册晚到的工具。

在脚本内，模型在使用前调用 `await api(...)` 获取某个命名空间、任意拼写的工具（`github`、`github.get_me`、`mcp__github__get_me`），或搜索（`api({ query: 'latest release', namespace: 'github' })`）的紧凑 TypeScript 签名。

当脚本指向单个工具时（如 `tools.Bash`），它们还会容忍轻微的大小写或标点不匹配；`store(key, value)` / `load(key)` 在会话树内的 codemode 调用之间保存小型 JSON 状态，使每个分支只能看到自己的值。

如果你想让模型直接看到服务器的工具，用 `--exposure direct` 添加它。用 `--exposure deferred` 时，模型只有在用 `tool_search` 找到工具时才加载它。

脚本运行在没有文件系统、网络或 Node API 的 QuickJS 沙箱中。它们只能通过 Pi 的工具触及外部世界，这些工具仍以你的权限运行，所以 `tools.bash()` 像任何其他 bash 调用一样运行命令。如果并行脚本或子智能体达到 worker 限制，额外调用会排队而不是失败（`PI_CODEMODE_MAX_WORKERS` 提高上限）。

没有 MCP 时 codemode 也很有用。要在所有地方启用它，把它加到 `~/.pi/agent/settings.json` 的默认工具中：

```json
{
  "defaultTools": ["+codemode"]
}
```

`+` 把它加在 `read`、`bash`、`edit` 和 `write` 旁边，而不是替换它们。脚本还获得一个 `models` 对象，用于运行像 [Jev](https://flaviocopes.com/jev/)、Cloudflare Clef、OpenAI GPT-6 Luna、GitHub Copilot、Radius 和本地 `llama.cpp` 分类器（在支持的模型上包括图像输入）这样的决策模型，以及 OpenRouter 和 Radius 上的[图像生成](https://flaviocopes.com/image-generation/)。

通过 `image()` 返回的每张图像也会保存到临时文件，其路径在结果中打印，以便后续轮次可以复制或移动它。Earendil 的「你们说不做 MCP！」文章有一个示例：从 Linear 的 MCP 服务器拉取 issue，并询问 Jev 每个评论者有多沮丧。

如果你不想要这些，`pi config` 有一个 Built-in 区域，你可以在那里关闭 MCP 和 codemode 扩展。

## 从脚本使用 Pi

你也可以在没有交互式屏幕的情况下运行 Pi。`-p`（打印模式）运行一次请求并打印答案：

```bash
pi -p "What does this project do? Answer in two sentences."
```

你可以通过管道输入文本，Pi 会把它加到提示词中：

```bash
git diff | pi -p "Write a commit message for this diff"
```

`--tools` 限制模型可以使用什么。下面给它只读访问权限，这正是我在脚本中做审查时想要的：

```bash
pi --tools read,grep,find,ls -p "Review the code in src/"
```

你还可以用 `+name` 和 `-name` 调整默认工具而无需重新输入它们（如 `pi --tools +codemode,-write`），用 `*` 模式过滤工具（`--tools read,codemode,'mcp__radius__*'`），用 `--exclude-tools` 禁用特定匹配，或传 `--no-mcp` 在单次运行中跳过 MCP 服务器。

`--mode json` 把每个事件打印为每行一个 JSON 对象：会话、每一轮、每次流式更新、每个工具调用及其结果。当另一个程序需要跟踪智能体做了什么时很有用，比如存储工具调用的 CI 任务。

对于不是用 Node 编写的程序，`--mode rpc` 让 Pi 保持运行，并通过标准输入和标准输出使用 JSON 协议通信。文档对此只有一条警告：只在 `\n` 上拆分记录。Node 的 `readline` 也会在可能出现在 JSON 字符串内部的 Unicode 行分隔符上拆分。

## 在你的应用中嵌入 Pi

这个 npm 包同时也是一个 SDK。在项目里安装它：

```bash
npm install @earendil-works/pi-coding-agent
```

这个脚本用前面提到的 LM Studio 模型创建一个会话，给它两个只读工具并流式输出答案：

```js
import { createAgentSession, ModelRuntime, SessionManager } from '@earendil-works/pi-coding-agent'

const modelRuntime = await ModelRuntime.create()
const model = modelRuntime.getModel('lmstudio', 'google/gemma-4-26b-a4b')

const { session } = await createAgentSession({
  cwd: '/Users/flavio/dev/tip-calculator',
  model,
  modelRuntime,
  tools: ['read', 'ls'],
  sessionManager: SessionManager.inMemory(),
})

session.subscribe((event) => {
  if (event.type === 'message_update' && event.assistantMessageEvent.type === 'text_delta') {
    process.stdout.write(event.assistantMessageEvent.delta)
  }
})

await session.prompt('What does tip.js export? One sentence.')
console.log()
session.dispose()
```

`ModelRuntime` 读取与 CLI 相同的 `models.json` 和登录。`SessionManager.inMemory()` 表示不会向磁盘保存任何内容。我得到的答案是「`tip.js` 导出了一个名为 `tip` 的函数，它根据账单和百分比计算小费金额。」

一个会话拥有的方法比 `prompt()` 更多：`steer()` 和 `followUp()` 执行终端中 Enter 和 Alt+Enter 的功能，`setModel()` 切换模型，`compact()` 缩小上下文。扩展和 skills 也会在 SDK 会话中加载。

SDK 给你与终端中使用的同一个智能体，它是为一个人设计的，这个人在进程死掉时会在场重启它。对于在服务器上长期运行的智能体，Earendil 在 1.0 旁边发布了 [Pi Durable](https://earendil.com/posts/pi-durable/)，作为一个单独的实验性包。它存储每个对话（例如在 SQLite 中），因此智能体在崩溃或重新部署后能从断点继续，并且不止一个人或应用可以引导同一个智能体。[Pi Durable 教程](https://flaviocopes.com/pi-durable/)构建一个小型智能体并测试其进程崩溃时会发生什么。我后来在 [Pi Durable、Cloudflare Workflows 还是 Vercel Workflow？](https://flaviocopes.com/durable-agent-platforms/)中比较了它与 Cloudflare Workflows 和 Vercel Workflow。

## 保持隔离

Pi 以你的用户权限运行。它可以读取你的 SSH key、删除你的 home 文件夹，并推送到任何你可以推送的仓库。没有沙箱，文档也明确说项目信任也不是沙箱。来自 README 或构建日志的提示词注入是它不尝试在 Pi 内部解决的风险。

对于你自己的项目、有你盯着的情况，这与大多数智能体在「完全访问」模式下给你的条件相同。对于其他情况（你不知道的仓库、你不会盯着看的长时间运行），文档描述了几种隔离方式：

- 在 Docker 容器中运行整个 `pi` 进程，只挂载项目文件夹。缺点是你的 API key 也会进入容器。
- 使用 Gondolin 扩展，它把 Pi 和你的登录留在宿主机上，在小型 Linux 虚拟机内运行工具，项目挂载在 `/workspace`。
- 在策略控制的沙箱中运行它，如 OpenShell 或 [Docker Sandboxes](https://flaviocopes.com/docker-coding-agent/)。

远程机器是另一种选择。我在[我的 exe.dev 深度介绍](https://flaviocopes.com/exe-dev/)中试过其中几个。有趣的事实：exe.dev 捐赠了 pi.dev 域名。

Pi 在启动时联系 `pi.dev` 检查更新的版本并刷新其模型列表。安装和更新遥测在 1.7 中已完全移除，`PI_OFFLINE=1`（或 `--offline`）会关闭其余对 `pi.dev` 的启动检查。

## Pi 与其他编程智能体相比如何？

与 Pi 最接近的智能体是 [fx](https://flaviocopes.com/fx/)，Vercel Labs 的智能体。两者都是开源的，两者都运行在终端中，两者都读取 `AGENTS.md` 和 skills，并且都可以嵌入你自己的应用。自 Pi 1.0 起，两者也都内置 MCP。fx 还自带子智能体和权限模式，而 Pi 把它们留给扩展。

Claude Code 和 Codex 来自模型公司，所以它们围绕自己的模型和计划构建。它们开箱即用就有计划模式、子智能体、MCP、钩子、插件和权限控制。Codex 还默认在沙箱中运行命令。[Grok Build](https://flaviocopes.com/grok-build/) 是另一款来自模型公司的本地终端智能体。

[OpenCode](https://flaviocopes.com/opencode/) 是另一款大型开源终端智能体。它像 Pi 一样支持许多提供方，但自带更多功能：用 `Tab` 切换的 Build 和 Plan 智能体、内置子智能体、逐工具权限规则，以及撤销文件改动的 `/undo` 命令。

| | Pi | fx | Claude Code | Codex CLI | OpenCode |
| --- | --- | --- | --- | --- | --- |
| 许可 | MIT | Apache-2.0 | 闭源 | Apache-2.0 | MIT |
| 模型 | 15+ 提供方，ChatGPT / Google AI Ultra / Copilot 计划，本地（`llama.cpp`、LM Studio、Ollama） | Vercel AI Gateway、Codex 或 Grok 计划、本地预览 | Claude | OpenAI | 众多提供方、本地 |
| MCP | 内置，默认 codemode | 内置 | 内置 | 内置 | 内置 |
| 子智能体 | 扩展或包 | 内置 | 内置 | 内置 | 内置 |
| 权限提示 | 扩展 | 内置 | 内置 | 沙箱与审批 | 内置 |
| 自定义方式 | TypeScript 扩展、包、MCP | Skills、MCP、`libfx` | 钩子、插件、skills、MCP | 插件、钩子、skills、MCP | 插件、智能体、MCP |
| 嵌入你的应用 | SDK 和 RPC | `libfx` | Agent SDK | SDK | 服务器和 SDK |

Cursor 的智能体是另一种工具。它首先存在于编辑器中，终端版本随它一起提供，两者都运行在你的 Cursor 计划上。我在[IDE、CLI 还是氛围编程工具](https://flaviocopes.com/ide-cli-or-vibe-coding-tool/)中写了它们如何组合在一起。

我的建议是：如果你喜欢调校自己的工具，并想在一处获得所有模型提供方（包括你的 ChatGPT 计划和本地模型），就选 Pi。如果你想要某个厂商模型最精致的体验以及无需自己设置的沙箱，就选 Claude Code 或 Codex。如果你想要一个功能已经齐全的开源智能体，就选 OpenCode。如果选择在 Codex、Claude Code 或 Cursor 之间，那是[另一篇比较](https://flaviocopes.com/coding-tool-loyalty/)。关于 OpenCode 和 Codex CLI 在同一个 bug 修复上的对比，见 [OpenCode vs Codex CLI on one bug fix](https://flaviocopes.com/opencode-claude-codex/)。

Pi 与其他工具并排使用也很合适。它是一个普通的终端程序，所以像 [Herdr](https://flaviocopes.com/herdr/) 或 [Rex](https://flaviocopes.com/rex/) 这样的终端工作区可以在不同窗格中一起运行 Pi、Claude Code 和 Codex。

Herdr 用 `~/.pi/agent/extensions/` 中的一个小扩展来显示 Pi 是在工作还是在等你，而像 Rex 这样支持 OSC 7501 和 OSC 7577 的终端则原生获得实时状态和会话恢复。

## 我如何使用 Pi

我在 2026 年 4 月底开始使用 Pi，当时还在旧的 `@mariozechner` 包上。

我用 ChatGPT 订阅登录，把 GPT-5.5 设为默认模型，思考级别设为 `minimal`，因为我问的大多是小事情。我把 Claude Opus 4.7 加到 scoped models 中，这样当任务需要更多能力时 `Ctrl+P` 就能切过去。

我做的第一件事是问 Pi 关于它自己的事。我想知道为什么 `remotion-best-practices` 和 `wrangler` skills 出现在页眉中，以及它们存储在哪里。然后我用它重新整理我的 skills。它把其中几个复制到 `~/.agents/skills`，并用符号链接替换旧副本，这样每个 skill 只存在于一个地方。

然后是雪橇游戏。我新建一个空文件夹，要求「一个关于狗在雪地里拉雪橇的 3D 游戏」。Pi 搭建了 Vite、TypeScript 和 Three.js，写好了带车道转向、障碍物、可收集的鱼和分数的游戏，并运行了构建。我从那里继续，要求狗换道时转弯，以及一个可以四处走动的无尽世界。那也是我学到 `/clone` 不会把你的文件带回来的会话。

如果你想把你生成的场景带入 AR，这里是我[用 Three-Live 导出 Three.js 场景](https://flaviocopes.com/three-live-ai-generated-3d/)的方法。

那之后，Pi 成了我处理小任务的智能体：

- 在 Backpack（一个 Astro 和 PocketBase 应用）中，我问为什么登录失败并显示「Something went wrong while processing your request」，以及那几十个 `cli_migration_snapshot_*` 集合是什么。然后我让它删除它们。
- 在我写的一个用来查找和杀掉本地开发服务器的小 CLI 中，我让它杀掉残留的 Netlify Edge Functions 辅助进程。
- 在另一个项目中，「在这里创建一个 GitHub 仓库」就是全部提示词。
- 在我的 Notion skill 中，我让它从 Notion MCP 服务器切换到 Notion 的 `ntn` CLI。

Notion 的改动是 Pi 旧理念的体现。那时 Pi 还没有 MCP，而一个文档良好的 CLI 可以完成与 MCP 服务器相同的工作。

我还添加了你之前看到的 LM Studio 提供方，这样我就能从同一个选择器切换到 Gemma 4。它适合回答关于我机器上代码的问题。对于修改，我仍留在 GPT-5.5 上。

Pi 并非适合所有事情。我不会在没有容器的情况下给它一个我不认识的仓库，因为没有什么能阻止我没预料到的命令。当我想要一个在修改任何文件前可以审查的计划时，Codex 的 Plan 模式已经就绪，而 Pi 需要一个包。对于长时间无人值守的运行，我更愿意用带真正沙箱的智能体。

Pi 适合我的地方是熟悉项目中的小任务，以及我想让智能体以不同方式行事的时候。这时我就写一个扩展，或者让 Pi 来写，然后 `/reload`。
