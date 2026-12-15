---
title: "OpenCode 评测：开源编程智能体，两周实测"
linkTitle: "两周实测"
date: 2026-03-13
originalTitle: "OpenCode Review: Open Source AI Coding Agent, 2 Weeks In"
sourceUrl: "https://www.heyuan110.com/posts/ai/2026-03-13-opencode-ai-coding-agent-review/"
altUrls: []
author: "Bruce"
publisher: "heyuan110.com"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [实测评测, 运行环境, 安全]
products: [opencode]
---

{{< source-info >}}

**收录说明**：直接下载网页后抽取正文；删去文末的相关阅读与订阅区。

**内容摘要**：作者把 OpenCode 作为主力编程智能体使用两周后，于 2026 年 3 月 13 日写出这篇评测。文中数据：MIT 许可、121K GitHub star、支持 75 个以上模型提供商、内置 LSP（约 40 种语言）、客户端-服务端架构默认端口 4096、桌面端基于 Tauri。正面体验包括：改一个 TypeScript 接口签名后 LSP 捕获了 40 多个文件的下游类型错误，按任务切换模型顺畅，权限可按命令设置（如 `git status` 允许、`git push` 需确认）。问题包括：上下文约 100K token 后响应变慢且不再连贯，两周内 3 次生成的补丁无法干净应用并重试得越来越糟，许多配置项只在 GitHub issue 里有说明，跑 TypeScript LSP 时内存占用约 1.2GB（Claude Code 约 400MB）。作者还提到该客户端-服务端架构曾带来 CVSS 约 10 的未认证 RCE（issue #6355），据称已修复。

**保留理由**：给出两周实测过程与具体故障次数、内存占用的评测，并把 LSP 自纠错、按命令权限、模型自由度与 Claude Code、Aider 逐项对比，还记录了当时 Zen 起价 20 美元、余额低于 5 美元自动充值等价格细节。

---

OpenCode 评测：开源 AI 编程智能体，两周实测

作为主力智能体使用 OpenCode 两周：MIT 许可证、121K star、75 个以上模型提供商、内置 LSP、运行在 4096 端口的客户端-服务端架构。它能取代 Claude Code 吗？

[Bruce](https://www.heyuan110.com/about/)

[OpenCode](https://www.heyuan110.com/tags/opencode) [AI Agent](https://www.heyuan110.com/tags/ai-agent) [Coding Tools](https://www.heyuan110.com/tags/coding-tools) [CLI](https://www.heyuan110.com/tags/cli) [Developer Tools](https://www.heyuan110.com/tags/developer-tools)

2151 词

2026-03-13

---

![OpenCode 开源 AI 编程智能体的终端界面与架构概览](images/img-01-2e3d1e.webp)

每个使用 AI 编程智能体进行开发的开发者最终都会撞上同一堵墙：供应商锁定。Claude Code 只能配合 Anthropic 模型使用。Cursor 把你绑定在他们自己的订阅上。GitHub Copilot 活在 VS Code 里面。[OpenCode](https://github.com/anomalyco/opencode) 走了一条不同的路——它采用 MIT 许可，支持 75 个以上模型提供商，并且从你的终端到桌面应用都能运行。凭借 121K GitHub star 和以天计的发布节奏，它是 2026 年增长最快的开源 AI 编程智能体。

但开源真的意味着更好吗？我花了两周时间把 OpenCode 作为我的主要编程智能体，以弄清楚这一点。以下是我学到的东西——真正的优势、粗糙的边缘，以及谁应该真正切换过来。

## 谁构建了 OpenCode（以及为什么这很重要）

OpenCode 由 [Anomaly](https://github.com/anomalyco) 构建，他们也是 [SST](https://github.com/sst/sst)（Serverless Stack，25K+ star）背后的团队。首席开发者是 Dax（thdxr），他也是 terminal.shop 和 OpenAuth 背后的开发者。

README 将创建者描述为“neovim users and the creators of terminal.shop”。这一点值得澄清：他们是 Neovim 的**用户和赞助者**，而不是 Neovim 的核心开发者。terminal.shop 是一个有趣的新奇项目——通过 SSH 终端点咖啡。不过 SST 的背景是真实且重要的：他们交付过被数千家公司使用的生产基础设施工具。

### 命名争议

这里有一段尴尬的往事。“OpenCode”这个名字最初由 [Kujtim Hoxha 基于 Go 的 TUI 工具](https://github.com/opencode-ai/opencode)使用，该工具有 11K+ star。当 Anomaly 以同一名称发布自己的项目时，原项目被归档，并在 Charm 旗下以“Crush”的名字继续。这在社区中引发了摩擦。这是否重要取决于你对开源礼仪的看法，但这是值得了解的背景。

## 架构：客户端-服务端的不同之处

大多数 AI 编程智能体是单体式的——UI 和智能体运行时紧密耦合。OpenCode 通过客户端-服务端架构将它们分离：

```
┌─────────────────┐          ┌──────────────────┐          ┌─────────────────┐
│   Client Layer   │  HTTP   │   Agent Server    │          │  External Tools │
│                  │◄───────►│   (port 4096)     │◄────────►│                 │
│ • Terminal TUI   │         │ • Agent runtime   │          │ • LSP servers   │
│ • Desktop (Tauri)│         │ • Tool execution  │          │ • MCP servers   │
│ • IDE extensions │         │ • Session mgmt    │          │ • Git, Docker   │
│ • Web interface  │         │ • Context mgmt    │          │ • 75+ LLMs      │
└─────────────────┘          └──────────────────┘          └─────────────────┘
```

**这在实践中的意义：**

- 在性能强劲的工作站上运行服务器，从轻量级笔记本连接
- 多个团队成员有可能连接到同一个智能体会话
- 桌面应用（用 Tauri 构建，而非 Electron）和 TUI 共享同一个后端
- 支持 mDNS，用于自动发现局域网

以下是 `opencode.json` 中的服务器配置示例：

```
{
  "server": {
    "port": 4096,
    "hostname": "0.0.0.0",
    "mdns": true,
    "cors": {
      "origins": ["http://localhost:*"]
    }
  }
}
```

**没人谈论的权衡：**这种架构引入了一个[严重的未认证 RCE 漏洞](https://github.com/anomalyco/opencode/issues/6355)（CVSS 约 10）。如果安装了 OpenCode，任何网站都能以当前用户身份执行任意代码，因为本地服务器无需认证即可访问。据报道该漏洞已修补，但它提醒我们，本地开发工具中的客户端-服务端架构会带来单体式工具根本没有的攻击面。

## LSP 集成：真正的差异化因素

这是 OpenCode 真正胜过其他所有终端 AI 编程智能体的地方。大多数工具（包括 [Claude Code](https://www.heyuan110.com/posts/ai/2026-02-28-claude-code-complete-guide/)）依赖读取文件和运行 grep 来理解你的代码。OpenCode 直接连接 Language Server Protocol 服务器——也就是你的 IDE 用于自动补全、转到定义和错误检查的同一协议。

### 它实际如何工作

当你在项目中运行 `/init` 时，OpenCode：

1. 检测你项目的语言和框架
2. 下载并启动合适的 LSP 服务器（支持约 40 种语言）
3. 将实时诊断信息反馈给 LLM

真正的魔法在这里——**自纠错循环（self-correction loop）**：

```
Agent writes code
       ↓
LSP analyzes the change instantly
       ↓
LSP reports: "Type 'string' is not assignable to type 'number' on line 42"
       ↓
Agent sees the diagnostic, fixes the error automatically
       ↓
LSP confirms: no more errors
       ↓
Agent moves on to the next task
```

这与 Claude Code 的做法有根本不同：在 Claude Code 中，你需要手动运行 `tsc` 或你的 linter 来捕获类型错误。使用 OpenCode 时，反馈循环是自动且持续的。

**真实例子**：假设你正在重构一个 TypeScript 函数的签名：

```
// Before: function getUser(id: string): Promise<User>
// After:  function getUser(id: number): Promise<User>
```

没有 LSP 时，智能体完全不知道现在有 15 个调用点传入的是字符串，而期望的是数字。借助 OpenCode 的 LSP 集成，智能体能立即看到 15 个类型错误并全部修复——不需要你运行 `tsc` 或指出它们。

### LSP 配置

LSP 设置在 `opencode.json` 中配置：

```
{
  "lsp": {
    "typescript": {
      "command": "typescript-language-server",
      "args": ["--stdio"],
      "filetypes": ["typescript", "typescriptreact", "javascript"],
      "root_markers": ["tsconfig.json", "package.json"]
    },
    "python": {
      "command": "pyright-langserver",
      "args": ["--stdio"],
      "filetypes": ["python"],
      "root_markers": ["pyproject.toml", "setup.py"]
    }
  }
}
```

**注意事项**：LSP 支持仍标记为实验性。用户反馈说它对 TypeScript 和 Python 效果很好，但对较不常见的语言可能不稳定。它还会增加内存开销——根据语言服务器不同，需额外占用 200-500MB 内存。

## 多智能体系统：专业化工作流

OpenCode 的智能体系统在概念上类似于 [Claude Code 的子智能体](https://www.heyuan110.com/posts/ai/2025-12-26-claudecode-skillsubagent/)，但设计理念不同。

### 内置智能体

| 智能体 | 类型 | 访问级别 | 使用场景 |
| --- | --- | --- | --- |
| **Build** | 主智能体 | 完整（读 + 写 + 执行） | 默认开发智能体 |
| **Plan** | 主智能体 | 只读 | 代码分析、架构审查 |
| **@general** | 子智能体 | 完整 | 复杂的多步骤研究 |
| **@explore** | 子智能体 | 只读 | 快速代码库搜索 |

使用 `Tab` 在 Build 和 Plan 之间切换。在提示词中用 `@general` 或 `@explore` 调用子智能体。

### 自定义智能体示例

在 `~/.config/opencode/agents/security-audit.md` 创建文件：

```
---
description: Security vulnerability scanner
mode: subagent
model: anthropic/claude-sonnet-4-20250514
temperature: 0.1
tools:
  write: false
  edit: false
permission:
  bash:
    "npm audit": allow
    "grep -r": allow
    "*": deny
---

You are a security auditor. Analyze the codebase for:
- SQL injection and XSS vulnerabilities
- Hardcoded secrets and credentials
- Insecure dependency versions
- Authentication/authorization flaws

Report findings with severity levels and remediation steps.
Never modify any files.
```

然后调用它：`@security-audit Review the authentication module`

这确实很强大。细粒度的权限模型意味着你可以创建一个安全审计智能体，它能读取代码并运行 `npm audit`，但永远不能写文件或执行任意命令。Claude Code 也[具有使用自定义子智能体的类似能力](https://www.heyuan110.com/posts/ai/2026-02-28-claude-code-skills-guide/)，但 OpenCode 的按智能体权限模型更明确。

## 权限系统：对比如何

```
{
  "permission": {
    "edit": "allow",
    "write": "allow",
    "bash": {
      "*": "ask",
      "git status": "allow",
      "git diff": "allow",
      "git log *": "allow",
      "git add *": "allow",
      "git commit *": "ask",
      "git push *": "ask",
      "npm test": "allow",
      "npm run build": "allow",
      "rm -rf *": "deny"
    },
    "webfetch": "deny"
  }
}
```

三个权限级别：

- **`allow`** — 无需询问即可执行
- **`ask`** — 提示用户确认
- **`deny`** — 完全阻止

这比 Claude Code 的权限系统更细粒度，后者使用更宽泛的类别（允许所有 bash、询问所有 bash，或拒绝所有 bash）。OpenCode 允许 `git status`，同时要求对 `git push` 进行确认——这对日常使用来说是一个实际的区分。

## 模型支持：自带密钥的优势

OpenCode 集成 [Models.dev](https://models.dev) 以支持 75 个以上 LLM 提供商。这意味着你可以：

```
{
  "provider": {
    "anthropic": {
      "api_key": "sk-ant-..."
    },
    "openai": {
      "api_key": "sk-..."
    },
    "ollama": {
      "base_url": "http://localhost:11434"
    }
  },
  "model": {
    "default": "anthropic/claude-sonnet-4-20250514",
    "plan": "openai/gpt-4o-mini",
    "general": "anthropic/claude-sonnet-4-20250514"
  }
}
```

**实际好处**：使用 Claude Sonnet 处理复杂编码，使用 GPT-4o Mini 进行快速探索，使用本地 Llama 模型处理不能离开你机器的敏感代码——全都在同一个工具中完成。

**GitHub Copilot 技巧**：如果你有 GitHub Copilot 订阅，可以通过它来路由 OpenCode——从而利用现有订阅获得类似 Claude Code 的体验。

### OpenCode Zen

Zen 是 OpenCode 的精选模型服务——一个代理，提供经过预测试、针对编程智能体优化的模型配置。它起价 20 美元（按量付费，余额低于 5 美元时自动充值）。其宣称是“零加价定价”，意味着你支付的费用与模型提供商收取的完全一致。这是否严格属实很难验证，但一个 API 密钥即可使用所有模型确实很方便。

## 诚实对比：OpenCode vs Claude Code vs Cursor vs Aider

在广泛使用过全部四款工具之后，以下是我的诚实评估：

| 方面 | OpenCode | Claude Code | Cursor | Aider |
| --- | --- | --- | --- | --- |
| **开源** | 是（MIT） | 否 | 否 | 是（Apache 2.0） |
| **模型灵活性** | 75+ 提供商 | 仅 Anthropic | 多模型 | 多模型 |
| **界面** | TUI + 桌面 + IDE | 终端 | IDE | 终端 |
| **LSP 集成** | 原生（约 40 个服务器） | 无原生 LSP | 通过 IDE | 无 |
| **多智能体** | 内置 | 内置 | 有限 | 无 |
| **MCP 支持** | 是 | 是（广泛） | 否 | 否 |
| **上下文管理** | 自动压缩 | 良好的手动 + 自动 | 良好 | 最佳（显式） |
| **权限粒度** | 按命令 | 按类别 | 基础 | 每次编辑都确认 |
| **成熟度** | 年轻、快速迭代 | 成熟 | 成熟 | 成熟 |
| **安全记录** | 曾有关键 RCE | 无重大问题 | 无重大问题 | 无重大问题 |
| **桌面应用** | 是（Tauri） | 否 | 是（Electron） | 否 |
| **价格** | 免费 + API 密钥 | Max 计划约 100 美元/月 | 20 美元/月 | 免费 + API 密钥 |

### OpenCode 胜出的地方

1. **LSP 自纠错循环** — 确实能产生更少的类型错误，并捕获 Claude Code 会遗漏直到你手动运行编译器的问题
2. **模型自由度** — 使用任何模型，按任务在它们之间切换，避免供应商锁定
3. **权限粒度** — 按命令的权限对比 Claude Code 更宽泛的类别
4. **桌面应用** — 基于 Tauri（比 Electron 更轻量），外观精致

### Claude Code 胜出的地方

1. **成熟度与可靠性** — 更少崩溃、更好的错误处理、更可预测的行为
2. **上下文管理** — 在长会话中更能保持连贯
3. **MCP 生态** — 更广泛的 [MCP 服务器支持](https://www.heyuan110.com/posts/ai/2026-02-28-claude-code-mcp-setup/)和社区
4. **安全** — 没有关键漏洞的历史
5. **[Hooks 系统](https://www.heyuan110.com/posts/ai/2026-02-28-claude-code-hooks-guide/)** — OpenCode 缺乏的强大自动化能力
6. **文档** — 全面且维护良好

### Aider 胜出的地方

1. **上下文控制** — 你明确决定智能体看到哪些文件，从而获得更可预测的结果
2. **轻量** — 资源占用极少，启动最快
3. **Git 集成** — 每次更改自动提交，使回滚轻而易举

## 真实使用：两周教会了我什么

### 效果好的地方

**TypeScript 重构**：LSP 集成在这里大放异彩。我重命名了一个核心接口，OpenCode 的 LSP 捕获了 40 多个文件中的所有下游类型错误。使用 Claude Code，我需要在更改后运行 `tsc` 并手动把错误反馈回去。

**快速切换模型**：调试一个棘手的异步问题时，我先用 GPT-4o Mini 进行快速探索，然后切换到 Claude Sonnet 进行实际修复。无缝衔接。

**自定义安全智能体**：按智能体的权限系统让创建一个只读安全扫描器变得很容易，它不会意外修改生产代码。

### 效果不好的地方

**长会话退化**：上下文达到约 100K token 后，回复变得更慢且不再连贯。自动压缩虽然存在，但不如 Claude Code 的顺滑。

**补丁失败**：两周内有 3 次，OpenCode 生成的补丁无法干净应用。它会重试，有时让情况更糟。Claude Code 的编辑系统更可靠。

**文档缺口**：许多配置选项没有文档，或只在 GitHub issue 中有文档。我花了 30 分钟才弄明白 LSP 配置，而这本该是 2 分钟的文档查阅就能解决的事。

**内存占用**：运行 TypeScript LSP 时，OpenCode 消耗约 1.2GB 内存，而 Claude Code 约为 400MB。

## 入门

```
# Install (pick one)
curl -fsSL https://opencode.ai/install | bash
npm i -g opencode
brew install opencode

# Start in your project
cd my-project
opencode

# First-time setup
/connect anthropic    # or openai, ollama, etc.
/init                 # Detect project, start LSP servers
```

常用键盘快捷键：

- `Tab` — 在 Build 和 Plan 智能体之间切换
- `@` — 提及子智能体或文件
- `Ctrl+Z` — 撤销上次更改
- `/share` — 分享会话链接

## 你应该切换吗？

**在以下情况下切换到 OpenCode：**

- 你想使用多个模型提供商（尤其是用于敏感代码的本地模型）
- 你是 TypeScript/Python 开发者，会从 LSP 自纠错中受益
- 你想对智能体行为和权限拥有最大程度的自定义
- 你在理念上偏好开源工具

**在以下情况下继续使用 [Claude Code](https://www.heyuan110.com/posts/ai/2026-02-28-claude-code-complete-guide/)：**

- 比起前沿功能，你更看重稳定性和成熟度
- 你大量投入于 [MCP 生态](https://www.heyuan110.com/posts/ai/2026-02-28-claude-code-mcp-setup/)
- 安全是首要任务（Claude Code 的记录更干净）
- 你偏好全面的文档

**在以下情况下考虑 [Aider](https://aider.chat)：**

- 你想明确控制上下文和 token 用量
- 你偏好开销最小的轻量工具
- 对你来说 Git 原生工作流很重要

OpenCode 是当今最有雄心的开源 AI 编程智能体。它的 LSP 集成和模型灵活性是真正的差异化因素。但雄心伴随着粗糙的边缘——安全历史、文档缺口和长会话中的稳定性问题意味着它还不是成熟工具的即插即用替代品。它值得密切关注，而且对许多工作流来说，它已经足够好，可以作为你的主要工具。
