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
collectedAt: 2026-12-02
tags: [实测评测, 扩展机制, 安全, 产品形态]
products: [pi]
updatedAt: "2026-10-02"
dateNote: "date 与 updatedAt 取页面 article:published_time、article:modified_time。"
---

{{< source-info >}}

**收录说明**：个人技术网站的长文，含作者自己 2026 年 4 月底以来的使用记录。下载站点提供的 Markdown 版（pi.md），与网页正文相同；删去与 frontmatter 重复的标题和作者、日期、标签信息行，开头的介绍视频改为视频占位行，图片地址去掉版本参数后下载到 images/。原文存为 original.md。已翻译。

**内容摘要**：Flavio Copes 介绍 Pi 是运行在终端的小型开源（MIT）编程智能体，只有 `read`、`write`、`edit`、`bash` 四个工具，其余靠 TypeScript 扩展或 Pi 包添加，并说明文中内容按 2026 年 10 月的 1.0 版核对过。文章依次讲安装、选模型（订阅、API key、本地模型）、会话树、skills 与提示模板、扩展、Pi 包、MCP（1.0 起内置）、脚本调用与 SDK 嵌入，并指出 1.0 起默认全屏运行。安全一节称 Pi 以用户权限运行、没有沙箱，项目信任（project trust）也不是沙箱，列出 Docker、Gondolin 扩展、OpenShell、Docker Sandboxes 等隔离做法。文末有 Pi 与 fx（Vercel Labs）、Claude Code、Codex CLI、OpenCode 的功能对比表，以及作者用 ChatGPT 订阅、在 GPT-5.5 与 Claude Opus 4.7 间切换完成的几个实际任务（整理 skills、做 Three.js 小游戏、排查 Astro + PocketBase 项目等）。

**保留理由**：已收的第三方评测对应 0.84 版，这篇是基于 1.0 的完整上手说明，附有第三方用户的真实使用记录和与 fx、Claude Code、Codex CLI、OpenCode 的对比表。

---

> Pi 是一个运行在终端里的极简开源编程智能体。安装它，选一个模型，用 TypeScript 扩展它，并与 Claude Code 和 Codex 对比。

[视频：Pi 介绍视频](https://images.flaviocopes.com/pi/intro.mp4)

Pi 是一个运行在终端里的小型开源编程智能体。你给它一个任务，模型用四个工具在你的项目上工作：`read`、`write`、`edit` 和 `bash`。其他一切，从子智能体到权限提示，都需要你自己用 TypeScript 扩展或包来添加。

[Mario Zechner](https://mariozechner.at) 发起了它，采用 MIT 许可。2026 年 4 月，他加入了 [Earendil](https://earendil.com)，这家公司由 Armin Ronacher 和 Colin Daymond Hanna 创立，他带着 Pi 一起加入。代码现在位于 [github.com/earendil-works/pi](https://github.com/earendil-works/pi)，网站是 [pi.dev](https://pi.dev)。

![pi.dev 主页，带有安装命令](images/img-01-3a944e.png)

Pi 在 2026 年 10 月达到 1.0，Earendil 的[公告](https://earendil.com/posts/pi-1-0/)称它是一个人们和企业可以依赖的稳定版本。它仍然经常发布新版本，所以这里的一些细节会变化。本文中的所有内容都在 2026 年 10 月对照 1.0 核对过。

## 为什么选 Pi？

大多数编程智能体试图为你做所有事。Claude Code、[Codex](https://flaviocopes.com/codex/) 和 [OpenCode](https://flaviocopes.com/opencode/) 都自带计划模式、[子智能体](https://flaviocopes.com/ai-glossary/subagents/)、MCP 客户端、待办列表和权限对话框。

Pi 有意省去了其中大部分。用 pi.dev 的话说，它「跳过子智能体和计划模式这类功能」，你可以自己构建它们，或安装一个按你的方式实现它们的包：

- 没有子智能体。在 [tmux](https://flaviocopes.com/tmux/) 中生成更多 Pi 实例，或自己构建。
- 没有权限弹窗。在容器中运行它，或编写你想要的确认流程。
- 没有计划模式。把计划写进文件。
- 没有内置待办。使用 `TODO.md` 文件。
- 没有后台 bash。使用 tmux。

MCP 曾经也在这个列表上。旧的 README 让你改为写一个带 README 的 CLI 工具，Earendil 不止一次对 MCP 说不。Pi 1.0 内置了它，Earendil 在[「你说不要 MCP！」](https://earendil.com/posts/you-said-no-mcp/)中解释了态度的转变。后文[有一节专门讲它](#connect-mcp-servers)。

你得到的是一个简短的系统提示词、一个覆盖大多数 provider 的模型选择器、可以像树一样分支的会话，以及一个几乎能触及一切的扩展 API。

理念是让你围绕自己的工作方式来塑造智能体。而智能体也能塑造自己：让 Pi 写一个扩展，输入 `/reload`，新功能就出现了。

pi.dev 主页用一个实时演示展示了这一点：你让 Pi 修改你正在看的网站。

![pi.dev 上的「为什么选 Pi？」部分，带有交互式 Pi 演示](images/img-02-6f8dea.png)

这也是 Pi 出现在其他项目内部的原因。[OpenClaw](https://github.com/openclaw/openclaw) 把它用作自己的智能体，[Flue 框架](https://flaviocopes.com/flue-framework/)运行在它之上。这个编程智能体只是 monorepo 中的一个包，该 monorepo 还包含 `pi-ai`（面向多个 LLM provider 的统一 API）、`pi-agent-core`（agent 循环）和 `pi-tui`（终端 UI）。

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

`--ignore-scripts` 标志会阻止依赖的安装脚本运行。Pi 不需要它们，项目在每条安装命令中都推荐加上它。

或者，官方安装器会检查你的环境，并在缺少 Node 时提出安装。然后它把同一个 npm 包装到 `~/.pi/agent` 下自己的文件夹中，并固定每一个依赖，此后 Pi 用 `pi update` 自我更新。如果它发现你用 npm 安装过 Pi，会提出把它迁移过来：

```bash
curl -fsSL https://pi.dev/install.sh | sh
```

在 Omarchy 上，用 `omarchy pkg add nodejs npm` 安装 Node 和 npm，然后使用 npm 命令。Pi 也有适用于 Windows 的 PowerShell 安装器。

检查是否成功：

```bash
pi --version
```

如果你在 2026 年 5 月之前安装过 Pi，你用的是旧包。它发布为 `@mariozechner/pi-coding-agent`，该名称现已弃用，也不会再获得新版本。要获得当前版本，请移除它并安装新包：

```bash
npm uninstall -g @mariozechner/pi-coding-agent
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

你的设置、登录和会话位于 `~/.pi/agent`，它们会留在原处。

## 选择模型

Pi 使用你自己带来的模型，你有三个选择。

### 使用你已付费的订阅

启动 `pi` 并输入：

```text
/login
```

然后选择一个 provider。Pi 可以用 ChatGPT 套餐、GitHub Copilot、Grok 或 X 订阅、Meta 的 Muse、Kimi Code、OpenRouter 以及 Claude Pro 或 Max 登录。列表中还有 Radius，这是 Earendil 自己的、面向 Pi 的 AI 网关，仍处于早期 alpha。

在 1.0 中，ChatGPT 位于 OpenAI provider 下，所以 `/login openai` 会直接带你到那里。较早的通过 Codex 登录的方式仍以「OpenAI Codex (legacy)」列在列表中，你在我 1.0 之前截的图中看到的就是它：

![较早版本 Pi 中的 /login provider 列表，其中已存储 OpenAI Codex](images/img-03-1b25c0.png)

我选的是 ChatGPT 那个。OpenAI 官方支持从 Pi 使用它，请求会计入你的套餐。我在[如何在其他应用中使用你的 ChatGPT 订阅](https://flaviocopes.com/sign-in-with-chatgpt/)中解释了它的工作原理。如果你完全不想再要一个订阅，[OpenCode 可以使用 DeepSeek 或本地 Ollama 模型](https://flaviocopes.com/coding-agents-without-subscription/)，你只需为用量或硬件付费。

使用 Claude 那个时要小心。当你用该登录使用 Claude 模型时，Pi 会警告你：第三方智能体消耗的是 Claude 的额外用量，按 token 计费，而不是你的套餐额度。你会在账单上看到它。

Token 保存在 `~/.pi/agent/auth.json` 中并自行刷新。在浏览器无法访问 Pi 的机器上（例如你通过 SSH 使用的服务器），Pi 会要求你把最终的重定向 URL 或代码粘贴回终端。

### 使用 API 密钥

每个 provider 都有一个环境变量。导出它并启动 Pi：

```bash
export ANTHROPIC_API_KEY=sk-ant-...
pi
```

这个列表很长：Anthropic、OpenAI、Google Gemini 和 Vertex、Amazon Bedrock、Azure OpenAI、Mistral、Groq、Cerebras、xAI、DeepSeek、OpenRouter、Vercel AI Gateway、Cloudflare Workers AI 和 AI Gateway、Hugging Face、Fireworks、Together AI 等等。`pi --help` 会打印大多数变量名，文档中的 [Providers 页面](https://pi.dev/docs/latest/providers)有全部。

### 使用本地模型

Pi 能与任何使用 OpenAI、Anthropic 或 Google API 的东西通信。这包括运行在你自己机器上的 Ollama、LM Studio 和 vLLM。

你在 `~/.pi/agent/models.json` 中添加它们。这是我为 LM Studio 配置的那份：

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

LM Studio 会忽略 API 密钥，但 Pi 会隐藏没有密钥的模型，所以任何值都可以。

检查 Pi 能否看到它：

```bash
pi --list-models lmstudio
```

```text
provider  model                   context  max-out  thinking  images
lmstudio  google/gemma-4-26b-a4b  128K     16.4K    no        no
```

对于 Ollama，把 `baseUrl` 设为 `http://localhost:11434/v1`。有些本地服务器不理解 Pi 发给推理模型的 `developer` 角色，对于这些服务器，你需要在 provider 中添加 `"compat": { "supportsDeveloperRole": false }`。如果你刚接触本地模型，可以从[如何用 Ollama 运行本地 LLM](https://flaviocopes.com/ollama-local-llm/)或[如何在本地运行 LLM](https://flaviocopes.com/run-llm-locally/)开始。关于在 LM Studio 上使用 OpenCode，见[如何在 LM Studio 中用本地模型使用 OpenCode](https://flaviocopes.com/opencode-lm-studio/)。关于 LM Studio 自己的智能体应用，见[LM Studio Bionic 完整指南](https://flaviocopes.com/lm-studio-bionic/)。

这里要保持合理的预期。用 Gemma 4 26B 时，Pi 正确回答了关于一个小项目的问题，读取了它需要的文件。当我让它写一个测试文件时，模型在其 thinking 中描述了工具调用，却没有实际发起调用，磁盘上也没有出现文件。本地模型必须擅长工具调用，而这正是小模型落后于托管模型的地方。

## 第一次会话

进入一个项目并启动 Pi：

```bash
cd ~/www/flaviocopes.com
pi
```

屏幕有一个头部，列出 Pi 加载的 `AGENTS.md` 文件、skills 和扩展。下面是消息，然后是输入用的编辑器，最后是页脚。

自 1.0 起，Pi 默认全屏运行。编辑器和页脚留在底部，对话在它们上方用鼠标滚轮或 `Page Up`、`Page Down` 滚动。`Ctrl+Shift+F` 会在其中搜索，退出时 Pi 会把转录打印到终端。如果你更想保留终端自己的回滚缓冲，在 `/settings` 中选择普通模式，或用 `--tui-mode regular` 启动 Pi。

在全屏下链接仍然可点击。在 [Ghostty](https://flaviocopes.com/ghostty/) 中，如果你想要 Ghostty 自己的链接预览，请按住 `Shift+Command`（Linux 上是 `Shift+Ctrl`），因为 Pi 捕获了鼠标。

Pi 还从你的终端主题取色，因此与你的配色一致，并会在终端从浅色切换到深色时跟着切换。

输入一个请求并按 Enter：

```text
What does this app do? Don't change any files.
```

模型读取文件并运行命令，你能看到每次工具调用的发生。`Ctrl+O` 折叠和展开长的工具输出。

这是我询问本站仓库时得到的结果：

![Pi 解释 flaviocopes.com 仓库，页脚显示 token、成本、上下文和模型](images/img-04-88c0d8.png)

页脚值得一看。它显示文件夹和 Git 分支、输入和输出 token（`↑` 和 `↓`）、缓存读取（`R`）和缓存命中率（`CH`）、成本，以及上下文窗口已用了多少。`(sub)` 表示成本由订阅覆盖，这里是 ChatGPT 套餐。右侧是模型和思考等级。

这些缓存数字在 Claude 这类模型上很重要，它们的[提示词缓存](https://flaviocopes.com/agent-prompt-caching/)几分钟后过期。在长时间的工具运行中，Pi 会在缓存过期前刷新它，但仅在它预计刷新能省钱时。`/session` 会详细显示会话的成本和缓存使用。

有几项功能让编辑器更快：

- 输入 `@` 模糊搜索文件并把它附加到消息。
- 以 `!` 开头一行来运行 shell 命令并把输出发送给模型。`!!` 运行它但不发送输出。
- `Ctrl+V` 粘贴图片，也可以把图片拖到终端上。
- `Shift+Enter` 添加新行，`Ctrl+G` 为长提示词打开你的 `$EDITOR`。

### 在工作时引导它

你不必等智能体完成。在它工作时输入并按 Enter，Pi 会在当前工具调用一完成就投递该消息。这就是在它再写三个文件之前说「不，用现有的 helper」的方式。

`Alt+Enter` 则会排队一个 follow-up，等智能体完成后再处理。`Escape` 停止一切，并把排队的消息放回编辑器。

### 切换模型和思考等级

`Ctrl+L` 打开模型选择器，你可以在会话中途切换。`Shift+Tab` 循环切换思考等级，从 `off` 到 `max`。

如果你经常使用两三个模型，运行 `/scoped-models` 选择它们，然后用 `Ctrl+P` 在这个短列表中循环。

你最常使用的命令是 `/model`、`/settings`、`/resume`、`/new`、`/compact` 和 `/tree`。`/hotkeys` 显示所有快捷键。

## 给它项目指令

启动时，Pi 会从 `~/.pi/agent/`、每个父文件夹和当前文件夹读取 `AGENTS.md`，并把它们合并在一起。如果没有 `AGENTS.md`，它会读取 `CLAUDE.md`，因此为 Claude Code 设置好的项目可以按原样工作。

你在这里放入你的约定、运行测试的命令，以及智能体绝不应触碰的东西。我在 [AGENTS.md 那篇文章](https://flaviocopes.com/agents-md/)中解释了里面该写什么。

Pi 还允许你修改系统提示词本身。项目中的 `.pi/SYSTEM.md` 会替换默认提示词，`APPEND_SYSTEM.md` 会向其追加内容。默认提示词很短，所以你有空间写自己的。

## 会话是树

Pi 把每个会话保存为 `~/.pi/agent/sessions/` 中的一个 [JSONL](https://flaviocopes.com/jsonl/) 文件，按文件夹分组。用以下命令恢复最新的一个：

```bash
pi -c
```

或选择一个更旧的：

```bash
pi -r
```

与其他智能体不同的是，会话是一棵树，而不是一条线。每个条目指向它的父条目，因此你可以回到任何更早的消息并从那里继续。旧分支留在文件中。

输入 `/tree`（或按两次 `Escape`）查看它。选择一个点，你便从那里继续。在某个条目上按 `Shift+L` 可以把它标记为书签。

其他命令建立在同样的理念上：

| 命令 | 新会话？ | 起点 | 适用场景 |
| ---------- | ------------ | --------------------------- | ------------------------------------ |
| `/new` | 是 | 一个空对话 | 旧上下文不再有用 |
| `/compact` | 否 | 当前点 | 上下文有用但太大 |
| `/tree` | 否 | 此会话中的任意点 | 你想从更早处重试 |
| `/fork` | 是 | 你的一条更早的消息 | 你想重写一个旧请求 |
| `/clone` | 是 | 当前点 | 你想在实验前留一个副本 |

让我困惑的是，这些命令移动的是*对话*，而不是你的文件。

我当时在用 Pi 构建一个小型 3D 游戏，狗拉着雪橇穿过雪地。在请求修改狗转向方式之前，我运行了 `/clone`，以便不喜欢时可以回退。然后我问 Pi 如何回滚。回到克隆点会恢复对话，但不会恢复代码，因为 Pi 已经把改动写到了磁盘。

要撤销文件，请使用 Git。在尝试某些东西之前提交，如果不喜欢就用 `git restore .`。Pi 附带一个示例扩展 `git-checkpoint.ts`，它在每一轮暂存你的改动，并在你在树中移动时恢复它们，如果你想把两者绑定在一起。

还有几个会话工具：

- `/compact` 摘要旧消息以释放上下文。当上下文接近限制时 Pi 也会自动执行。完整历史留在文件中。
- `/export` 把会话保存为 HTML 页面或 JSONL。
- `/share` 上传它并给你一个可渲染的链接。它使用私有的 GitHub gist，或者如果你登录了 Radius，则使用 Radius artifact。
- `--no-session` 运行 Pi 而不保存任何东西。

## Skills 与提示词模板

**skill** 是一个包含 `SKILL.md` 文件的文件夹，该文件告诉模型如何完成一项工作。Pi 遵循 [Agent Skills 标准](https://agentskills.io)，因此同样的 skills 可以在 Claude Code、Codex 和 Cursor 中使用。如果你还没写过，[如何编写 Agent Skill](https://flaviocopes.com/agent-skills/)会带你走一遍。

Pi 在 `~/.pi/agent/skills/`、`~/.agents/skills/`，以及项目内的 `.pi/skills/` 或 `.agents/skills/` 中查找 skills。它会在提示词中列出可用的 skills，模型只在需要时才加载完整文件。你也可以直接调用一个：

```text
/skill:wrangler
```

这第一次让我感到意外。我在主文件夹中启动 Pi，它在头部列出了 `remotion-best-practices` 和 `wrangler` skills，因为它们来自另一个智能体，已经在 `~/.agents/skills/` 中了。要查看你 Mac 上每个智能体拾取了哪些 skills，我使用 [Skill Cabinet](https://flaviocopes.com/apps/skill-cabinet/)。

**提示词模板**是一个用斜杠命令展开的 Markdown 文件。把以下内容保存为 `~/.pi/agent/prompts/review.md`：

```markdown
---
description: Review staged git changes
---
Review the staged changes (`git diff --cached`). Look for bugs,
missing error handling and anything that breaks the tests.
```

现在编辑器中的 `/review` 会展开为该提示词。模板也接受参数，用 `$1`、`$2` 和 `$@`。

## 扩展

扩展是你改变 Pi 行为的方式。一个扩展是一个导出单个函数的 TypeScript 文件。该函数获得 Pi API，借助它可以：

- 注册模型可以调用的工具
- 添加斜杠命令和键盘快捷键
- 监听事件，并在工具调用运行前阻止或修改它们
- 用对话框向用户询问
- 替换 UI 的某些部分，例如页脚或编辑器
- 在对话中途修改系统提示词或活动工具
- 注册虚拟模型和 MCP 服务器

当扩展修改提示词或工具时，Pi 会把改动写入会话。它能经受 `/resume` 和 `/tree`，在支持它的模型上提示词缓存保持有效。

Pi 直接加载 TypeScript 文件，因此没有构建步骤。

### 阻止一条命令

Pi 没有权限提示，所以让我们在重要的地方加一个。这个扩展阻止智能体运行 `git push`。当 Pi 带 UI 运行时，它会先问你。在脚本中，它会阻止 push。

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

`tool_call` 事件在每次工具运行前触发。`isToolCallEventType` 把它收窄到 `bash` 工具，因此 `event.input.command` 是有类型的。返回 `{ block: true }` 会取消调用，模型会收到 `reason` 作为工具结果。

我让 Pi 在脚本中运行 `git push origin main`，bash 工具返回了 `git push is blocked, ask the user to push`。

### 添加一个工具

现在是一个自定义工具。我检查一篇文章有多少个散文单词，不计代码块。把它做成工具，放在 `.pi/extensions/prose-words.ts`：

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

`description` 是模型用来决定何时使用该工具时读的内容，所以要为模型而写。`parameters` 是一个 [TypeBox](https://github.com/sinclairzx81/typebox) schema，Pi 会把它转换成模型所见的 JSON schema。你放进 `content` 的任何内容都会返回给模型。

问「README.md 里有多少个散文单词？」，模型会调用 `prose_words` 而不是手工计数。

### 虚拟模型

扩展也可以注册一个**虚拟模型**。你像任何其他模型一样在 `/model` 中选择它，它在每个请求时决定由哪个真实模型作答，以及用哪个思考等级。路由器可以把快速问题发给小而便宜的模型，把难题发给大模型，而你只需保持选择一个模型。

页脚会同时显示两者，例如 `auto • high → gpt-5.6-luna • medium`，`/session` 会按真实模型拆分成本。Pi 附带一个 `jev-router.ts` 示例，让 TypeSafe 的 [Jev](https://flaviocopes.com/jev/) 决定何时切换，Earendil 的 1.0 公告展示了一个用 Claude Opus 规划、把实现交给 GPT 的路由器。

### 扩展放在哪里

`~/.pi/agent/extensions/` 中的扩展在每个项目中加载。`.pi/extensions/` 中的扩展只在该项目中加载，并且只在你信任它之后（稍后详述）。快速测试时，直接加载一个文件：

```bash
pi -e ./no-push.ts
```

编辑一个扩展并输入 `/reload`，Pi 无需重启就能拾取改动。

记住你可以让 Pi 为你写扩展。它的文档是 npm 包的一部分，智能体知道在哪里找到它们。Pi 还附带 50 多个示例扩展，包括计划模式、子智能体、权限门、受保护路径、SSH 执行、待办列表，以及，没错，Doom。

### 项目信任

克隆的仓库可能附带一个 `.pi/extensions` 文件夹，而扩展以你的完整权限运行。所以你第一次在含有项目设置、MCP 服务器、扩展、skills 或提示词的文件夹中启动 Pi 时，它会问你是否信任它。答案保存在 `~/.pi/agent/trust.json` 中，之后可以用 `/trust` 更改。

脚本不会得到提示。在打印模式下，除非你传入 `--approve`（或 `-a`），Pi 会跳过项目扩展。我在 `prose_words` 工具上就踩过这个坑。没有 `-a` 时工具不存在，模型自己数了单词。加了 `-a` 它才调用工具。

注意，`AGENTS.md` 和 `CLAUDE.md` 无论如何都会加载。信任只保护那些能运行代码或更改设置的文件。

## Pi 包

一个包把扩展、skills、提示词模板和主题打包在一起，因此你可以通过 npm 或 Git 分享它们：

```bash
pi install npm:@foo/pi-tools
pi install git:github.com/badlogic/pi-doom
```

加 `-l` 安装到项目中而不是全局。`pi list` 显示已安装的内容，`pi config` 开启和关闭单个资源，`pi update --all` 更新 Pi 和每个包。

创建一个包意味着在 `package.json` 中添加一个指向你的文件夹的 `pi` 键。你可以在 npm 上通过 [`pi-package` 关键词](https://www.npmjs.com/search?q=keywords%3Api-package)找到包。

使用包时要小心。扩展会运行任意代码，而 skill 可以告诉模型运行任何东西。安装前阅读源码，并通过在来源后加 `@` 和版本或 Git 标签来固定你审阅过的版本。

## 连接 MCP 服务器

MCP（Model Context Protocol）是智能体连接其他应用和服务的常见方式。Pi 过去把它留给扩展，自 1.0 起它已内置。它读取与 Claude Code 和 Cursor 相同的 `mcpServers` 格式，因此你可以从它们的配置文件中复制条目。

你从 shell 添加服务器。这个是 Cloudflare 的文档服务器，无需登录：

```bash
pi mcp add cloudflare-docs --url https://docs.mcp.cloudflare.com/mcp
pi mcp list
```

`pi mcp list` 连接到每个服务器并打印它发现的内容：

```text
cloudflare-docs: connected, 2 tools (codemode, global)
  https://docs.mcp.cloudflare.com/mcp
  tools: search_cloudflare_documentation, migrate_pages_to_workers_guide
```

服务器保存在 `~/.pi/agent/mcp.json` 中。加 `-l` 时它们改放在项目的 `.pi/mcp.json` 中，Pi 只在你信任项目后读取它。对于本地服务器，把它的命令放在 `--` 之后，例如 `pi mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem .`。对于需要登录的服务器（例如 Sentry 的），`pi mcp login <name>` 会打开浏览器。在会话内，`/mcp` 列出服务器，并让你登录、重新连接和开启关闭它们。

默认情况下，Pi 不会在提示词中列出 MCP 工具。当你配置服务器时，它会开启一个名为 **codemode** 的工具，模型在其中写一段简短的 JavaScript 脚本，并把工具当作函数调用，例如 `tools.mcp__cloudflare_docs__search_cloudflare_documentation({ query: '...' })`。只有脚本输出的内容会返回给模型。脚本可以并行运行多个搜索并过滤结果，因此大的 JSON 响应永远不会填满上下文。

如果你想让模型直接看到服务器的工具，用 `--exposure direct` 添加它。使用 `--exposure deferred` 时，模型只有在用 `tool_search` 工具找到某个工具时才加载它。

脚本在一个没有文件系统、网络或 Node API 的 QuickJS 沙箱中运行。它们只能通过 Pi 的工具触达外部世界，而那些工具仍以你的权限运行。调用 `tools.bash()` 的脚本会像任何其他 bash 调用一样运行命令。

Codemode 在没有 MCP 时也有用。要到处开启它，把它添加到 `~/.pi/agent/settings.json` 中的默认工具：

```json
{
  "defaultTools": ["+codemode"]
}
```

`+` 把它添加到 `read`、`bash`、`edit` 和 `write` 旁边，而不是替换它们。脚本还会得到一个 `models` 对象，它用你已有的登录运行像 [Jev](https://flaviocopes.com/jev/) 这样的分类器模型和[图像模型](https://flaviocopes.com/image-generation/)。Earendil 的「你说不要 MCP！」文章有一个示例：从 Linear 的 MCP 服务器拉取 issue，并问 Jev 每个评论者有多沮丧。

如果你不想要这些，`pi config` 有一个 Built-in 部分，你可以在那里关闭 MCP 和 codemode 扩展。

## 从脚本中使用 Pi

你也可以在没有交互屏幕的情况下运行 Pi。`-p`（打印模式）运行一个请求并打印答案：

```bash
pi -p "What does this project do? Answer in two sentences."
```

你可以把文本管道输入，Pi 会把它加到提示词中：

```bash
git diff | pi -p "Write a commit message for this diff"
```

`--tools` 限制模型可以使用什么。这给它只读访问，这也是我在脚本中做审阅时想要的：

```bash
pi --tools read,grep,find,ls -p "Review the code in src/"
```

`--mode json` 把每个事件打印为每行一个 JSON 对象：会话、每一轮、每次流式更新、每次工具调用及其结果。当另一个程序需要跟踪智能体做了什么时很有用，例如一个存储工具调用的 CI 任务。

对于不是用 Node 编写的程序，`--mode rpc` 让 Pi 保持运行，并通过 stdin 和 stdout 使用 JSON 协议通信。文档有一个警告：只按 `\n` 分割记录。Node 的 `readline` 还会按可能出现在 JSON 字符串内部的 Unicode 行分隔符分割。

## 在你的应用中嵌入 Pi

这个 npm 包也是一个 SDK。在一个项目中安装它：

```bash
npm install @earendil-works/pi-coding-agent
```

这个脚本用前面的 LM Studio 模型创建一个会话，给它两个只读工具并流式输出答案：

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

`ModelRuntime` 读取与 CLI 相同的 `models.json` 和登录。`SessionManager.inMemory()` 意味着不会保存任何东西到磁盘。我得到的答案是「`tip.js` 导出了一个名为 `tip` 的函数，它根据账单和百分比计算小费金额。」

会话有比 `prompt()` 更多的方法：`steer()` 和 `followUp()` 完成终端中 Enter 和 Alt+Enter 的功能，`setModel()` 切换模型，`compact()` 缩小上下文。扩展和 skills 也会在 SDK 会话中加载。

SDK 给你的是与终端中相同的智能体，为单个在进程死亡时可以重启它的人而构建。对于在服务器上长时间运行的智能体，Earendil 在 1.0 旁边发布了 [Pi Durable](https://earendil.com/posts/pi-durable/)，作为一个单独的实验性包。它存储每个对话（例如存到 SQLite 中），因此智能体在崩溃或重新部署后能从上次中断处继续，并且不止一个人或应用可以引导同一个智能体。[Pi Durable 教程](https://flaviocopes.com/pi-durable/)构建一个小型智能体并测试其进程崩溃时会发生什么。后来我在 [Pi Durable、Cloudflare Workflows，还是 Vercel Workflow？](https://flaviocopes.com/durable-agent-platforms/)中把它与 Cloudflare Workflows 和 Vercel Workflow 做了比较。

## 保持隔离

Pi 以你的用户权限运行。它可以读取你的 SSH 密钥、删除你的主文件夹，并推送到任何你可以推送的仓库。没有沙箱，文档明确表示项目信任也不是沙箱。来自 README 或构建日志的提示词注入是它们不打算在 Pi 内部解决的风险。

对于你自己的项目，在有你看守的情况下，这与大多数智能体在「完全访问」模式下给你的条件相同。对于其他情况（你不认识的仓库、你不会盯着看的长时间运行），文档描述了几种隔离它的方式：

- 在 Docker 容器中运行整个 `pi` 进程，只挂载项目文件夹。缺点是你的 API 密钥也会进入容器内部。
- 使用 Gondolin 扩展，它把 Pi 和你的登录留在宿主机上，并在一个小型 Linux 虚拟机内运行工具，项目挂载在 `/workspace`。
- 在像 OpenShell 或 [Docker Sandboxes](https://flaviocopes.com/docker-coding-agent/) 这样受策略控制的沙箱中运行它。

远程机器是另一个选择。我在[我的 exe.dev 深度介绍](https://flaviocopes.com/exe-dev/)中试过几种。有趣的是：exe.dev 捐赠了 pi.dev 域名。

Pi 还会在启动时联系 `pi.dev` 检查是否有新版本并刷新模型列表，并在安装和更新后发送匿名 ping。`PI_OFFLINE=1`（或 `--offline`）会关闭所有这些自动网络活动。

## Pi 与其他编程智能体相比如何？

与 Pi 最接近的智能体是 [fx](https://flaviocopes.com/fx/)，Vercel Labs 的智能体。两者都是开源的，都在终端中运行，都读取 `AGENTS.md` 和 skills，也都可以嵌入你自己的应用。自 Pi 1.0 起，两者也都内置了 MCP。fx 还附带子智能体和权限模式，而 Pi 把这些留给扩展。

Claude Code 和 Codex 来自模型公司，因此围绕它们自己的模型和套餐构建。它们开箱即有计划模式、子智能体、MCP、hooks、插件和权限控制。Codex 还默认在沙箱中运行命令。[Grok Build](https://flaviocopes.com/grok-build/) 是另一款来自模型公司的本地终端智能体。

[OpenCode](https://flaviocopes.com/opencode/) 是另一款大型开源终端智能体。它像 Pi 一样支持许多 provider，但自带更多功能：用 `Tab` 切换的 Build 和 Plan 智能体、内置子智能体、按工具的权限规则，以及一个撤销文件改动的 `/undo` 命令。

| | Pi | fx | Claude Code | Codex CLI | OpenCode |
| --- | --- | --- | --- | --- | --- |
| 许可 | MIT | Apache-2.0 | 闭源 | Apache-2.0 | MIT |
| 模型 | 15+ providers，多个订阅，本地 | Vercel AI Gateway、Codex 或 Grok 套餐、本地预览 | Claude | OpenAI | 许多 provider，本地 |
| MCP | 内置，默认 codemode | 内置 | 内置 | 内置 | 内置 |
| 子智能体 | 扩展或包 | 内置 | 内置 | 内置 | 内置 |
| 权限提示 | 扩展 | 内置 | 内置 | 沙箱与批准 | 内置 |
| 定制方式 | TypeScript 扩展、包、MCP | Skills、MCP、`libfx` | Hooks、插件、skills、MCP | 插件、hooks、skills、MCP | 插件、智能体、MCP |
| 嵌入你的应用 | SDK 与 RPC | `libfx` | Agent SDK | SDK | Server 与 SDK |

Cursor 的智能体是另一种工具。它首先生活在编辑器中，终端版本随之而来，两者都运行在你的 Cursor 套餐上。我在 [IDE、CLI 还是 vibe coding 工具](https://flaviocopes.com/ide-cli-or-vibe-coding-tool/)中写了它们如何配合。

我的建议是：如果你喜欢调校工具，并想在一个地方拥有所有模型 provider（包括你的 ChatGPT 套餐和本地模型），选择 Pi。如果你想要围绕某一厂商模型的最精致体验，以及一个无需自己设置的沙箱，选择 Claude Code 或 Codex。如果你想要一个功能已经内置的开源智能体，选择 OpenCode。如果是在 Codex、Claude Code 或 Cursor 之间选择，那是[另一份比较](https://flaviocopes.com/coding-tool-loyalty/)。关于 OpenCode 和 Codex CLI 处理同一个 bug 修复的对比，见 [OpenCode 与 Codex CLI 在同一个 bug 修复上的对比](https://flaviocopes.com/opencode-claude-codex/)。

Pi 与其他工具并排使用也很合适。它是一个普通的终端程序，所以像 [Herdr](https://flaviocopes.com/herdr/) 这样的终端工作区可以在并排的面板中运行 Pi、Claude Code 和 Codex。Herdr 会向 `~/.pi/agent/extensions/` 安装一个小扩展，以便显示 Pi 是在工作还是在等你。

## 我如何使用 Pi

我在 2026 年 4 月底开始使用 Pi，当时还在用旧的 `@mariozechner` 包。

我用 ChatGPT 订阅登录，把 GPT-5.5 设为默认，思考等级设为 `minimal`，因为我问的大多是小任务。我把 Claude Opus 4.7 加入限定范围的模型，这样当任务需要更多能力时，`Ctrl+P` 就能切换过去。

我做的第一件事是问 Pi 关于它自己的问题。我想知道为什么 `remotion-best-practices` 和 `wrangler` skills 会出现在头部，以及它们存储在哪里。然后我用它重新整理我的 skills。它把其中几个复制到 `~/.agents/skills`，并用符号链接替换旧副本，这样每个 skill 只存在于一个地方。

然后是雪橇游戏。我建了一个空文件夹，要求做「一个关于狗在雪地里拉雪橇奔跑的 3D 游戏」。Pi 配置了 Vite、TypeScript 和 Three.js，编写了带车道转向、障碍物、可收集的鱼和分数的游戏，并运行了构建。我从那里继续，要求狗在换道时转向，并要求一个可以四处移动的无限世界。也是在那个会话中，我了解到 `/clone` 不会把你的文件带回来。

那之后，Pi 成了我处理小任务的智能体：

- 在 Backpack（一个 Astro 和 PocketBase 应用）中，我问为什么登录会失败并提示「Something went wrong while processing your request」，以及那几十个 `cli_migration_snapshot_*` 集合是什么。然后我让它删除了它们。
- 在我写的一个用于查找并杀掉本地开发服务器的小型 CLI 中，我让它杀掉残留的 Netlify Edge Functions 辅助进程。
- 在另一个项目中，「在这里创建一个 GitHub 仓库」就是全部提示词。
- 在我的 Notion skill 中，我让它从 Notion MCP 服务器切换到 Notion 的 `ntn` CLI。

Notion 的改动是 Pi 旧哲学的实践。当时 Pi 没有 MCP，一个文档良好的 CLI 能完成与 MCP 服务器相同的工作。

我还添加了你前面看到的 LM Studio provider，这样我可以从同一个选择器切换到 Gemma 4。它适合回答关于我机器上代码的问题。对于修改，我还是用 GPT-5.5。

Pi 并非适合一切。没有容器时，我不会把不认识的仓库交给它，因为没有任何东西能阻止我没预料到的命令。当我想要在任何文件改动前审阅计划时，Codex 的 Plan 模式已经现成，而 Pi 需要一个包。对于长时间无人看管的运行，我更希望智能体有真正的沙箱。

Pi 适合我的地方，是在我熟悉的项目中处理小任务，以及那些我想让智能体行为不同的时候。那时我会写一个扩展，或让 Pi 写，然后 `/reload`。
