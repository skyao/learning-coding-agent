---
title: "Pi Coding Agent 1.0 使用教程：安装、接入模型（含 Ollama 本地模型）并跑通第一个任务"
linkTitle: "Pi 1.0.2 中文入门"
date: 2026-10-04
sourceUrl: "https://docs.kanaries.net/zh/topics/AICoding/pi-coding-agent-how-to-use"
author: "Soren Atelier"
publisher: "Kanaries"
language: zh
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-15
tags: [实测评测, 模型, 安全]
products: [pi]
dateNote: "date 取页面 JSON-LD 的 datePublished 与 dateModified；页面标注“更新于 2026/10/4”。"
---

{{< source-info >}}

**收录说明**：Kanaries 文档站（商业数据可视化与 Notebook 工具公司）的中文教程，作者 Soren Atelier。直接下载网页，用 extract.py 抽取正文；删去标题、作者栏、封面图、热门文章列表、末尾空的常见问题与相关指南/推荐列表；站内相对链接改为绝对地址。发布方是 Kanaries，文末推荐其 Notebook 智能体 RunCell，属厂商内容；文中明确区分了实测范围与引自官方文档的部分。中文原文直接保存在分隔线下（不建 original.md）。

**内容摘要**：这篇中文教程基于 Pi 1.0.2：Pi 内置七个工具（read、bash、edit、write，以及默认关闭的 grep、find、ls），没有内置子智能体与 plan 模式。作者在 macOS（Apple M4 Max，Node.js 22.20）上用带 `--ignore-scripts` 的 npm 安装，共装 121 个包、耗时 26 秒，要求 Node.js 22.19+；随后介绍 `/login`、环境变量与 `models.json` 三种接模型方式，并实测用 Ollama 接入 `qwen3-vl:8b`，Pi 显示该模型上下文窗口为 128K 而 Ollama 报告为 262K。测试项目只有六行 `sales.csv`，8B 模型第 2 轮写入字面量 `\n` 导致 `SyntaxError`，第 3 轮修正，第 4 轮输出正确结果；在笔记本 GPU 上总耗时 6 分 54 秒、约 12,000 个输出 token，且写文件和运行 `python3` 前都没有询问。另测得只读 `--tools` 运行耗时 11.5 秒、目录无变化，`pi --export` 生成 390 KB 的独立 HTML 会话记录。

**保留理由**：给出本地 Ollama 8B 模型完成完整任务的轮次、报错、耗时与 token 实测数据，以及只读工具集、导出文件大小、Node 版本与 npm scope 迁移等具体上手信息。

---

## Pi 是什么，适合谁

Pi 的自我定位是「一个极简、可扩展、可以按你自己的方式改造的智能体框架（agent harness）」。实际上它分两层：

- **一个编程智能体 CLI**（`pi`），内置七个工具：`read`、`bash`、`edit`、`write`，以及默认关闭的 `grep`、`find`、`ls`。
- **底层的一套工具包**：多模型供应商的 LLM 库（`pi-ai`）、智能体运行时、终端 UI 库和 TypeScript SDK。其他项目基于它们构建，最有名的是 OpenClaw。

Pi 有意砍掉了很多功能。它**没有内置子智能体，也没有 plan 模式**。官方的态度是：「让 Pi 自己把你想要的东西做出来，或者装一个按你习惯实现的包。」如果你想要开箱即用、打磨完整的产品，[Claude Code](https://docs.kanaries.net/zh/topics/AICoding/claude-code-agents-md)、[Codex](https://docs.kanaries.net/zh/topics/AICoding/codex-how-to-use) 或 [OpenCode](https://docs.kanaries.net/zh/topics/AICoding/opencode-how-to-use) 更合适。Pi 适合这样的人：想要一个小而可读的智能体循环，几乎能接任何模型，并且愿意自己动手扩展。

| 你的需求 | 更合适的选择 |
| --- | --- |
| 一个智能体接多家模型供应商和本地模型 | **Pi** |
| 小内核，用自己写的 TypeScript 工具扩展 | **Pi** |
| 内置 plan 模式、子智能体和操作审批 | Claude Code、Codex 或 OpenCode |
| 托管式、打磨完善的桌面体验 | Claude Code 或 Codex 桌面应用 |
| 完整组装好的个人助理平台 | OpenClaw（见 [NemoClaw vs OpenClaw vs ZeroClaw vs Pi Agent vs Nanobot](https://docs.kanaries.net/zh/topics/openclaw/openclaw-vs-zeroclaw-vs-pi-agent-vs-nanobot)） |

## 第 1 步：安装 Pi

有四种安装方式：

| 方式 | 命令 | 说明 |
| --- | --- | --- |
| 安装脚本（macOS / Linux） | 本页开头的 `curl` 一行命令 | 锁定全部依赖版本。用 `pi update` 更新。必要时会自动安装 Node.js |
| 安装脚本（Windows） | 本页开头的 PowerShell 一行命令 | 同上。shell 命令通过 Git Bash 执行 |
| npm | `npm install -g --ignore-scripts @earendil-works/pi-coding-agent` | 不锁定传递依赖。需要 **Node.js 22.19+** |
| Nix | `nix profile add github:earendil-works/pi/stable` | 从源码构建。无法用 `pi update` 更新 |

我们用的是带 `--ignore-scripts` 的 npm 安装，共装了 121 个包，耗时 26 秒：

```
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
pi --version
```

`pi --version` 输出 `1.0.2`。

**安装时的坑**：

- **Node.js 版本太旧**。Pi 需要 Node 22.19 或更高版本。如果你还在 Node 20，要么用自带 Node 的安装脚本，要么先升级 Node。
- **过时的教程**。很多 1.0 之前的教程指向 `badlogic/pi-mono` 和 `@mariozechner/...` 这个 npm scope。现在的仓库是 [earendil-works/pi (opens in a new tab)](https://github.com/earendil-works/pi)，包名是 `@earendil-works/pi-coding-agent`。
- **Windows 的 shell**。原生 Windows 版 Pi 通过 Git Bash 执行 `bash` 工具。如果在 Pi 里运行 `!printf 'Bash is working\n'` 失败，请安装 Git for Windows，或者在 `~/.pi/agent/settings.json` 里设置 `shellPath`。

## 第 2 步：配置模型

Pi 必须能连上一个模型才能工作。有三种方式。

### 方式 A：通过 `/login` 使用订阅或 API Key

在项目目录里启动 `pi`，然后输入：

```
/login
```

在 Pi 1.0.2 中，`/login` 的供应商列表包括 Anthropic（Claude Pro/Max）、OpenAI（ChatGPT Plus/Pro）、GitHub Copilot、xAI、Kimi Code 和 Meta，另外还有大量供应商支持 API Key 登录。凭据保存在 `~/.pi/agent/auth.json`。这个文件不要外泄，也不要提交到仓库。之后可以用 `/model` 切换模型，或者按 **Ctrl+P** 在 `--models` 指定的模型之间轮换。

订阅登录我们没有实测。在第三方工具里使用个人订阅之前，请先确认供应商的服务条款。

### 方式 B：环境变量

这是适合 CI 的方式。Pi 读取常见的变量名：

```
export ANTHROPIC_API_KEY=sk-ant-...
pi --model sonnet "Explain how this repo is structured"
```

其他变量名同理：`OPENAI_API_KEY`、`GEMINI_API_KEY`、`DEEPSEEK_API_KEY`、`OPENROUTER_API_KEY`、`GROQ_API_KEY` 等。完整列表用 `pi --help` 查看。用 `pi auth check --provider <name>` 可以在不启动会话的情况下确认某个供应商是否配置好。

### 方式 C：通过 Ollama 接入本地模型（已实测）

Pi 内置支持 llama.cpp router（`/llama` 命令）。如果用 Ollama、LM Studio、vLLM 或任何兼容 OpenAI 接口的服务，需要自己把服务加到 `~/.pi/agent/models.json`。下面是我们实际使用的文件：

```
{
  "providers": {
    "ollama": {
      "baseUrl": "http://localhost:11434/v1",
      "api": "openai-completions",
      "apiKey": "ollama",
      "models": [
        { "id": "qwen3-vl:8b" }
      ]
    }
  }
}
```

`apiKey` 是个占位值，Ollama 会忽略它，但 Pi 需要这里有值才会把模型视为可用。检查 Pi 能否看到这个模型：

```
pi --list-models qwen
```

输出为 `ollama qwen3-vl:8b 128K ...`。Pi 显示的上下文窗口是 128K，而 Ollama 报告这个模型是 262K。除非你在 `models.json` 里设置上限，否则 Pi 会使用自己的默认值。

## 第 3 步：跑通第一个任务

在交互模式下，直接输入任务，用 `@` 选择文件。如果要写脚本调用 Pi 或测试模型，用 print 模式（`-p`）：Pi 执行完任务就退出。

我们的测试项目里只有一个六行的 `sales.csv`。提示词如下：

```
pi --model ollama/qwen3-vl:8b -p "Read sales.csv. Write a Python script growth.py that uses only the standard library csv module to print each region's month-over-month sales change in percent. Then run it with python3 and show the output."
```

会话日志记录了整个过程：

1. **第 1 轮**：Pi 调用 `read` 读取 `sales.csv`。
2. **第 2 轮**：调用 `write` 创建 `growth.py`，再调用 `bash` 运行。8B 模型在文件里写入了字面量的 `\n` 转义序列，Python 报了 `SyntaxError`。
3. **第 3 轮**：Pi 读取报错，正确重写文件后再次运行。
4. **第 4 轮**：输出结果：

```
north: 2026-07 to 2026-08 → 12.50%
south: 2026-07 to 2026-08 → -11.11%
east: 2026-07 to 2026-08 → 58.33%
```

三个数字都正确。在笔记本 GPU 上整个运行耗时 **6 分 54 秒**，大部分时间花在一个很长的「思考」轮次上（约 12,000 个输出 token）。换成云端前沿模型，同样的任务几秒就能完成。这次本地运行证明了这套配置可以离线、零 API 成本地跑通，但不能说明本地 8B 模型足以胜任日常编程。

**Pi 在写文件和运行 `python3` 之前都没有询问**。这是默认行为，不是 bug。

## 第一天就该改的安全默认设置

Pi 的[安全文档 (opens in a new tab)](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/security.md)写得很直白：Pi「不会在每次工具调用前请求批准」。文档还指出，盯着对话记录看并不构成安全边界。下面三个习惯可以弥补这一点。

**1. 审查类工作使用只读工具集**。`--tools` 是白名单，下面这次运行只能读，不能写也不能执行：

```
pi --tools read,grep,find,ls -p "Review the code in src/ and list risky functions"
```

我们实测过。让 Pi 创建文件时，它回复说自己没有任何能写文件的工具。整个运行耗时 11.5 秒，目录没有任何变化。

**2. 无人值守或不受信任的任务放进沙箱**。文档给了三种做法：Gondolin 扩展（Pi 的工具在本地 Linux 微型虚拟机里运行）、普通 Docker，以及 NVIDIA OpenShell。在让 Pi 处理不是你自己写的仓库，或者让它长时间独自运行之前，先选一种用上。

**3. 把包和项目目录当作代码对待**。Pi 包可以包含会执行代码的扩展。项目里的 `.pi/settings.json` 只有在你授予**项目信任**（project trust）后才会加载。执行 `pi install` 安装第三方包之前先读一遍源码；刚 clone 下来的目录，拒绝信任。

| 行为 | Pi 1.0 | Claude Code / Codex（默认） |
| --- | --- | --- |
| 执行 shell 命令 / 编辑前询问 | 否 | 是，有审批模式 |
| 只读模式 | `--tools read,grep,find,ls` | Plan / 只读模式 |
| 内置沙箱 | 无，需用容器或扩展 | Codex 默认启用沙箱；Claude Code 有可选沙箱 |
| 加载项目配置 | 仅在授予项目信任后 | 各不相同 |

## 指令文件、会话与成本

- **`AGENTS.md` 和 `CLAUDE.md`**。Pi 会从 agent 目录、当前工作目录及其上级目录加载这两个文件，不需要项目信任。我们用一条单行的 `AGENTS.md` 规则做了测试，模型遵守了。`AGENTS.override.md` 会替换同一目录下的该文件。如果你已经在给其他智能体维护 `AGENTS.md`，Pi 可以直接复用。怎么写一份所有工具通用的文件，可以参考我们的 [Claude Code AGENTS.md 配置指南](https://docs.kanaries.net/zh/topics/AICoding/claude-code-agents-md)。
- **会话自动保存**。运行 `pi --continue` 恢复当前目录最近的会话，或用 `/resume` 选择一个。会话以 JSONL 文件保存在 `~/.pi/agent/sessions/` 下。
- **导出会话**。在我们的测试中，`pi --export <session.jsonl> out.html` 生成了一个 390 KB 的独立 HTML 对话记录，适合用于代码评审或提交 bug 报告。
- **关注成本**。底部状态栏实时显示 token 用量和费用，`/session` 显示当前会话的统计。Pi 1.0 还为 Anthropic 模型加入了缓存预热，长会话中重复提示词的成本会更低。

## 进阶：MCP、codemode 与包

以下功能来自官方文档，我们没有实测。

**MCP 服务器**。在 shell 里添加并检查服务器，然后启动 Pi：

```
pi mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem .
pi mcp list
```

如果要从 Claude Code、Claude Desktop 或 Cursor 迁移服务器，可以把它们的 `mcpServers` 条目几乎原样粘贴到 Pi 的 `mcp.json`。来自 Codex TOML 或 OpenCode `local`/`remote` 块的条目需要先转换格式。

**Codemode**。1.0 新增功能。模型编写一段 JavaScript 脚本，在 QuickJS 沙箱里调用 Pi 的工具、MCP 工具以及非 LLM 模型（比如 Jev 风格的决策模型这类分类器，或图像模型）。只有脚本的输出会返回给模型。在 `~/.pi/agent/settings.json` 中开启：

```
{
  "defaultTools": ["+codemode"]
}
```

**包**。扩展、skills、提示词模板和主题都以 npm 或 git 包的形式分发：

```
pi install npm:@example/pi-tools@1.0.0
pi -e npm:@example/pi-tools
```

第一行是永久安装。第二行只在本次运行中加载，不改动你的设置，试用新包时更安全。子智能体和 plan 模式目前只有社区包提供。

## 常见问题排查

| 现象 | 可能原因 | 解决方法 |
| --- | --- | --- |
| npm 安装后提示 `pi: command not found` | npm 全局 bin 目录不在 `PATH` 中 | 运行 `npm prefix -g`，把其中的 `bin` 目录加入 `PATH`，或改用安装脚本 |
| 安装时报 engine 错误 | Node.js 低于 22.19 | 升级 Node，或改用安装脚本 |
| `/model` 里看不到 Ollama 模型 | 缺少 `models.json`，或模型 `id` 与 Ollama 标签不完全一致 | 使用 `ollama list` 中的准确标签，然后重新打开 `/model`（会重新加载该文件） |
| 本地模型写出损坏的文件 | 小模型有时会输出转义换行符或错误的工具参数 | 让 Pi 根据报错重试，或在编辑任务中换用更大的模型或云端模型 |
| Windows 上找不到 `Bash` | 未安装 Git Bash | 安装 Git for Windows 或设置 `shellPath` |
| 项目设置不生效 | 未授予项目信任 | 重启并接受信任，或单次运行时加 `--approve` |
| 在远程机器上 OAuth 登录卡住 | 回调无法到达本地进程 | Pi 提示时，把最终的重定向 URL 或授权码粘贴回 Pi |

## Pi 在数据工作流中的位置

Pi 很适合处理脚本和代码仓库。Notebook 就难一些：`.ipynb` 本质是 JSON，仓库型智能体只能把单元格源码当文本编辑，看不到实时的内核状态，比如加载了哪些 DataFrame、上一个单元格输出了什么。如果你的大部分工作在 Jupyter 里，像 [RunCell (opens in a new tab)](https://www.runcell.dev) 这样的 Notebook 原生智能体可以直接运行单元格并读取输出，更适合这类工作流。常见的分工是：仓库交给 Pi，探索性分析交给 Notebook 智能体。
