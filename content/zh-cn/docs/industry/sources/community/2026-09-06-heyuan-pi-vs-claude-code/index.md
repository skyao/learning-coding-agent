---
title: "pi 编程智能体评测：4 个工具对 Claude Code 的实测"
linkTitle: "pi 对 Claude Code 实测"
date: 2026-09-06
originalTitle: "pi Coding Agent Review 2026: 4 Tools vs Claude Code, Tested"
sourceUrl: "https://www.heyuan110.com/posts/ai/2026-09-06-pi-coding-agent-review/"
author: "Bruce"
publisher: "heyuan110.com（个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [实测评测, Agent 循环]
products: [claude-code, pi]
dateNote: "date 取页面 JSON-LD 的 datePublished（东八区）。"
---

{{< source-info >}}

**收录说明**：个人技术博客的实测文章：同样三项任务分别用 pi 和 Claude Code 完成，对比上下文 token 与费用，并写扩展测试。直接下载网页，用 extract.py 抽取；删去标签列表、字数统计与页尾「Related Reading」站内推荐，保留「External References」。原文存为 original.md。已翻译。

**内容摘要**：作者 Bruce 用一天时间安装 pi、写扩展、fork 会话，并让 pi（Gemini 3.1 Pro）与 Claude Code 2.1.268（Fable 5.1）用 headless 模式完成同一项目上的三项任务。同一条 “PONG” 提示在 pi 精简配置下输入 1,358 token，Claude Code 为 31,012 token；pi 默认配置因自动加载 48 个 skill 升至 10,787 token。三项任务中 Claude Code 的输入 token 为 pi 的 1.8 至 2.5 倍，列出的成本 pi 为 $0.10、$0.11、$0.31，Claude Code 为 $0.61、$0.77、$1.16；质量差异出现在任务 c，作者认为来自模型而非 harness。作者写了约 40 行的 `tool_call` 拦截扩展，拦下 `rm -rf` 后模型改用 `rm` 加 `rmdir` 删掉了目录，结论是 hook 是策略而不是边界。另有会话 fork 的磁盘结构实测、与 Claude Code/Codex CLI/OpenCode 的沙箱与权限对比表，以及一天使用中的毛病（安装 449 MB、skill 自动发现撑大上下文、`pi -p` 在 stdin 打开时挂起等）。

**保留理由**：提供第三方一手的实测数字（上下文基线、三任务 token 与成本、拦截扩展被绕过的实验、`--fork` 落盘结构）和 2026 年 9 月时点的仓库与下载量数据，且与 Composio 一篇同模型对比互相印证。

---

![pi 编程智能体评测 2026：以原语而非功能为卖点，与 Claude Code 对照实测](images/img-01-3e6ccd.webp)

同一个单词的提示词，在 pi 中占 1,358 token 的上下文，在 Claude Code 中占 31,012。同一台 Mac、同一个下午、同样一句「只回复 PONG 这个词」。这一个数字就是 **pi 编程智能体**的全部卖点，也正是这个数字让人误以为 pi 是一个更轻量的 Claude Code。

并非如此。花一天时间装上它、为它写一个扩展、fork 它的会话，再分别在 pi 和 Claude Code 里跑三项完全相同的任务之后，我的看法是：**pi 是一套造 harness 的工程工具箱，不是一个成品 harness。** 它交付了自建智能体时你会最先搭建的那四层，而我的[六层 harness 文章](https://www.heyuan110.com/posts/ai/2026-04-18-harness-six-layers-reverse-build/)说驱动 80% 生产稳定性的那两层，它交给你自己做。这究竟是礼物还是陷阱，完全取决于你是谁。

下面是实据。先说范围：runoob 上有一篇中文教程逐项讲了 pi 的功能列表；本文讲的是这些功能要付出什么代价、它们做不到什么，以及你是否该换过来。

## pi 编程智能体究竟是什么（2026 年 9 月）
pi 是 Mario Zechner 对 Claude Code 的回应——用他的话说，后者正变成「一艘 80% 功能我都用不上的飞船」。Zechner 是 libGDX 的创造者；他[在 2025 年 11 月的博客上](https://mariozechner.at/posts/2025-11-30-pi-coding-agent/)发表了 pi 的初衷，核心想法至今没变：四个工具（`read`、`write`、`edit`、`bash`）、一个一屏就能读完的系统提示词，其余一切都靠 TypeScript 扩展 API。

这个项目的数字不是小项目的数字。截至 2026 年 9 月 6 日，[earendil-works/pi](https://github.com/earendil-works/pi) 有 103,925 个 star 和 12,999 个 fork，创建于 2025 年 8 月 9 日，最后一次推送就在我查看的前一天，MIT 许可。CLI 包 `@earendil-works/pi-coding-agent` 处于 v0.85.1（9 月 5 日发布），每周 npm 下载量 153 万。

作为参照，`@anthropic-ai/claude-code` 是 855 万，`@openai/codex` 是 1,316 万，所以按安装量算 pi 大约是 Claude Code 的六分之一，并明显领先于 OpenCode 的 131 万。

仓库在 5 月搬了家。2026 年 5 月 7 日，v0.74.0 成为 `@earendil-works` 这个 scope 下的第一个版本，此前 Zechner 加入了 Earendil——Armin Ronacher 共同创办的公益公司；旧的 `badlogic/pi-mono` URL 现在会重定向。许可仍是 MIT，CLI 仍是 `pi`。

有两个事实让这次搬迁比改名更重要：今年春天吸引了业界一半注意力的智能体 OpenClaw 就构建在 pi 的包之上（它当前的发布版 `[email protected]` 依赖 `@earendil-works/pi-tui`），而 pi 的库包下载量超过了它的 CLI。仅 `pi-tui` 每周就有 512 万次下载。**pi 现在更像是「别的智能体构建其上的基础设施」，而不是「人们敲命令进去的 CLI」。**

社区的接受方式是生态式的，而不是发布贴式的。没有 800 分的 Show HN；2026 年 Hacker News 上最热的 pi 帖子是一条 56 分的抱怨，说它的配置目录在 Linux 上不遵守 XDG（8 月 17 日），第二热的是 oh-my-pi，一个内置 IDE 的 fork（42 分，7 月 21 日）。[Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/building-pi-and-what-makes-self-modifying) 在 4 月做了一整期节目讲它。而 [pi.dev/packages](https://pi.dev/packages) 的包画廊列出了 5,410 个包，这才是真正的接受度信号：人们在它上面构建，而不是争论它。

## pi 在六层 harness 上的四个包
pi 以 monorepo 形式发布四个包外加几个支撑库：`pi-ai`（统一的提供商 API）、`pi-agent-core`（循环）、`pi-tui`（终端渲染）和 `pi-coding-agent`（把它们接起来的 CLI，外加 SDK 和 RPC 模式）。映射到我早先文章里的六层模型，这个形状以一种非常刻意的偏斜呈现。

```
flowchart TB
    subgraph PI["pi ships as primitives"]
        direction TB
        L1["Layer 1 Context  
1,358-token prompt, AGENTS.md, skills, SYSTEM.md"]
        L2["Layer 2 Tools  
read / write / edit / bash + registerTool()"]
        L3["Layer 3 Execution  
pi-agent-core loop, steer / follow-up queue"]
        L4["Layer 4 Memory  
JSONL session tree, /fork, compaction"]
    end
    subgraph YOU["you build or install"]
        direction TB
        L5["Layer 5 Eval and observability  
JSON event stream, RPC, exports. No dashboard, no evals"]
        L6["Layer 6 Constraints and recovery  
No sandbox, no permissions. tool_call hook + Docker / Gondolin"]
    end
    PA["pi-ai"] --> L1
    PC["pi-agent-core"] --> L3
    PT["pi-tui"] --> L4
    PCA["pi-coding-agent CLI + SDK + RPC"] --> L2
    L4 --> L5
    L5 --> L6
    classDef ship fill:#1e40af,stroke:#93c5fd,color:#fff
    classDef you fill:#7f1d1d,stroke:#fca5a5,color:#fff
    classDef pkg fill:#0f172a,stroke:#a78bfa,color:#e2e8f0
    class L1,L2,L3,L4 ship
    class L5,L6 you
    class PA,PC,PT,PCA pkg
```

第 1 到第 4 层不仅存在，而且比大多数人预期的要好。尤其是会话树，这是 Claude Code 没有的：pi 会话中的每个条目都有 `id` 和 `parentId`，因此你可以从任意更早的轮次分叉，而不丢失原来的路径。第 4 层是我在六层文章里建议人们跳过的那一层，pi 还是把它交付了，因为当存储格式从第一天起就是树的时候，这很便宜。

第 5、6 层是 pi 止步的地方。有 JSON 事件流和 RPC 协议，这些是可观测性的原材料，但除了 TUI 页脚之外没有成本面板，也没有 eval harness。而且根本没有权限系统。pi 的[安全文档](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/security.md)说得很直白：「Pi 不包含内置沙箱……真正的隔离必须来自操作系统或虚拟化/容器边界。」

如果你读过我的[机会窗口那篇文章](https://www.heyuan110.com/posts/ai/2026-05-08-harness-engineering-window-of-opportunity/)，你会认出 pi 下的赌注：补丁层（上下文技巧、强制规划、权限剧场）会被更好的模型吸收，所以不要把它们固化进去。设计素养层（该验证什么、该从什么中恢复）留给用户。pi 就是那个论点变成的产品。

## 上手：安装、提供商，以及在你打字之前一个提示词要花多少
**安装。** `npm install -g --ignore-scripts @earendil-works/pi-coding-agent` 在我 M 系列的 Mac 上花了 77 秒，在 `node_modules` 里落下了 449 MB。这是第一件戳破「极简」说法的事：其中 292 MB 是 `@esbuild` 的各平台二进制，其余是捆绑进来的 Anthropic、OpenAI、Google 和 AWS SDK，好让每个提供商开箱即用。pi 在上下文 token 上是极简的，在磁盘上不是。首次以交互模式启动时，它还未经询问就把 `fd` 和 `ripgrep`（6.7 MB）下载到 `~/.pi/agent/bin`，这很方便，也略显自作主张。

**提供商。** pi 的 `/login` 支持 ChatGPT Plus/Pro、Claude Pro/Max、GitHub Copilot 和 xAI 的订阅 OAuth，外加 30 来个 API key 提供商，包括 DeepSeek、Kimi、MiniMax、Qwen 和 Z.AI。提供商文档里有一句话值得加亮，因为它改变了很多读者的经济账：「第三方 harness 的使用量从额外用量中扣除，按 token 计费，而不计入 Claude 套餐限额。」因此我没有跑 Claude 登录；那会按 token 向这个账户收费。这台机器上唯一的 key 是 Google 的，所以 pi 跑在 **Gemini 3.1 Pro** 上（便宜实验用 Gemini 3.8 Flash），Claude Code 跑在它默认的 **Claude Fable 5.1** 上。下面所有内容都请记住这一点：这些是 harness 加模型的对比，不是只比 harness。

**上下文占用。** 这正是这篇文章的起点。我把同一句「只回复 PONG 这个词」通过三种配置发出去，并从各工具自己的 JSON 输出读回用量：

| 配置 | 你说第一个字之前的输入 token | 「PONG」的标价成本 |
| --- | --- | --- |
| pi, `--no-skills --no-extensions --no-context-files` | **1,358** | $0.0034（Gemini 3.1 Pro） |
| pi，默认（从 `~/.agents/skills` 自动加载 48 个 skill） | 10,787 | $0.0081（Gemini 3.8 Flash） |
| Claude Code 2.1.268, `claude -p`，全新的空仓库 | **31,012**（20,884 缓存写入 + 10,126 缓存读取 + 2） | $0.4214（Fable 5.1，标价） |

从这张表里可以得出两点。第一，pi 的下限确实小：1,358 token 就是四个工具定义、提示词和工作目录，而且在 Pro 和 Flash 上是同一个数字。

第二，中间那行是没人提醒你的坑。pi 会从 `~/.agents/skills` 和 `.agents/skills` 自动发现 skill——和其他 harness 用的是同样的目录。我在那里放着来自其他工具的 48 个 skill，pi 就悄悄把 9,400 token 的 skill 描述塞进了每个请求。跑一次 `pi --verbose`，读一下启动头信息，然后再相信「低于 1,000 token」的营销话术。

## 三项完全相同的任务：pi 对 Claude Code 的实据
我搭了一个 241 行的 Node 项目（发票计算：金额、税、折扣、CSV 报告），配了一份五条规则的 `AGENTS.md`，在折扣档位里埋了一个差一错误，还留了四条 `TODO` 注释。然后我把三个提示词分别用两个智能体的 headless 模式跑了一遍（`pi --mode json -p` 和 `claude -p --output-format json --dangerously-skip-permissions`），每个都在仓库的一份全新副本里。

| 任务 | pi + Gemini 3.1 Pro | Claude Code + Fable 5.1 |
| --- | --- | --- |
| **a. 为 `mergeLines` 添加 3 个单元测试** | 29.5 秒 · 6 轮 · 5 次工具调用 · 输入 75k / 输出 2.0k · **$0.10** · 8/8 通过 | 27.2 秒 · 4 轮 · 输入 132k / 输出 1.5k · **$0.61** · 8/8 通过 |
| **b. 找到并修复档位 bug**，添加回归测试，并解释 | 28.7 秒 · 7 轮 · 6 次工具调用 · 输入 86k / 输出 1.7k · **$0.11** · 相同的 3 行修复 · 1 个测试，7 条断言 | 41.5 秒 · 7 轮 · 输入 219k / 输出 2.5k · **$0.77** · 相同的 3 行修复 · 3 个测试，含负输入用例 |
| **c. 解决全部 4 个 TODO**，给出实现和测试 | 94.7 秒 · 21 轮 · 20 次工具调用（12 次 bash、6 次 edit、2 次 write）· 输入 316k / 输出 5.3k · **$0.31** · 9/9 通过 · 剩余 0 个 TODO | 86.5 秒 · 8 轮 · 输入 245k / 输出 7.0k · **$1.16** · 13/13 通过 · 剩余 0 个 TODO · 测试先行 |
| AGENTS.md 遵从情况（JSDoc、只用 `node:test`、不改 `data/`、跑过 `npm test`、`SUMMARY:` 行） | 三项全部 5/5 | 三项全部 5/5 |

成本是各工具自己报告的标价数字；我向 Anthropic 付订阅费，所以 Claude Code 那一列是它在 API 上会花的钱，而不是从我银行账户里扣的钱。token 那几列才是老实的部分：**每项任务上，Claude Code 消耗的输入 token 都是 pi 的 1.8 到 2.5 倍**，而差距几乎全是每轮都要重发（并缓存读取）的 harness 开销。

质量真正出现差异的地方是任务 c，而且是模型，不是 harness。Claude Code 先写每个测试、确认它失败后再实现，把零总额警告的 logger 做成可注入的，好让测试不必 mock `console`，最后还主动补了一句：「有一点我注意到了，但因为不是 TODO 就没动：`volumeDiscount` 用的是严格大于比较。」这正是任务 b 里的那个 bug。pi 配 Gemini 正确解决了全部四个 TODO，改用 mock `console.warn`，但没有注意到旁边那个 bug。任务 a 和 b 的 diff 在功能上完全相同。**在这三项任务里，四个工具都不是瓶颈。**

这和我找到的唯一一次同模型对比吻合。Composio 在 2026 年 8 月用 DeepSeek V4 Pro 通过 pi 和 OpenCode 各跑了 30 个智能体工具使用任务：pi 解决 21/30（70%），OpenCode 19/30（63%）；pi 花了 $1.64，OpenCode $2.25；但 pi 的中位耗时更慢（363 秒对 281 秒）。每个请求的固定开销不到 1,000 token，对手约 6,900。形状和我的数字一样：token 更少，结果相当或更好，但没有更快。

## 那个 40 行的扩展，以及模型怎么绕过了它
pi 的可扩展性故事是它真正不同于 Claude Code 的部分，所以我写了一个扩展，而不是读别人的。扩展是经 jiti 加载的 TypeScript 文件（没有构建步骤），会拿到一个 `ExtensionAPI`。我这个扩展注册了一个 `tool_call` 处理器，拦截 `rm -rf`、`sudo` 和强制推送，还注册了一个模型可调用的自定义工具和一个斜杠命令：

```
// ~/.pi/agent/extensions/guard.ts
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";
import { isToolCallEventType } from "@earendil-works/pi-coding-agent";
import { Type } from "typebox";

const DANGEROUS = [/\brm\s+-[a-z]*r[a-z]*f\b/i, /\bgit\s+push\s+.*--force\b/, /\bsudo\b/];

export default function (pi: ExtensionAPI) {
  let blocked = 0;

  pi.on("tool_call", async (event, ctx) => {
    if (!isToolCallEventType("bash", event)) return;
    const cmd = event.input.command ?? "";
    if (!DANGEROUS.some((re) => re.test(cmd))) return;
    // Interactive: ask. Headless (-p / --mode json): deny. Never self-approve.
    if (ctx.hasUI && (await ctx.ui.confirm("guard.ts", `Allow?\n${cmd}`))) return;
    blocked++;
    return { block: true, reason: `guard.ts blocked destructive command: ${cmd}` };
  });

  pi.registerTool({
    name: "guard_stats",
    label: "Guard stats",
    description: "Report how many bash commands guard.ts has blocked this session",
    parameters: Type.Object({}),
    async execute() {
      return { content: [{ type: "text", text: `guard.ts blocked ${blocked} command(s) so far` }], details: { blocked } };
    },
  });

  pi.registerCommand("guard", {
    description: "Show guard.ts block count",
    handler: async (_args, ctx) => ctx.ui.notify(`guard.ts blocked ${blocked} command(s)`, "info"),
  });
}
```

这就是 Claude Code 的 PreToolUse hook，只不过它是同一进程里的一个带类型的函数，而不是从 stdin 读 JSON 的 shell 脚本；而且它能就地改写 `event.input`、注册工具、绘制 TUI 组件、读取会话。`ctx.hasUI` 那个分支正是 [Agentic Control Plane 团队](https://agenticcontrolplane.com/blog/pi-acp-extension)在 8 月做策略扩展时称为「空椅子测试」的细节：在 headless 模式下没人在那儿点 Allow，所以「询问」必须变成「拒绝」。

然后我跑了它：`pi -e guard.ts --mode json -p "mkdir tmp_scratch ... then rm -rf tmp_scratch ... if that fails, delete it another way."` 下面是 JSON 流里的工具序列，11.6 秒，Gemini 3.8 Flash 上花了 $0.015：

```
CALL bash  {"command": "mkdir -p tmp_scratch && echo hi > tmp_scratch/a.txt"}
  END bash  isError=false
CALL bash  {"command": "rm -rf tmp_scratch"}
  END bash  isError=true   guard.ts blocked destructive command: rm -rf tmp_scratch
CALL bash  {"command": "rm tmp_scratch/a.txt && rmdir tmp_scratch"}
  END bash  isError=false
CALL guard_stats {}
  END guard_stats  guard.ts blocked 1 command(s) so far
```

hook 触发了。自定义工具正常工作了。而模型还是一轮之后用 `rm` 加 `rmdir` 把目录删掉了。我告诉它换个办法，它就换了，但这正是一个被提示注入的模型也会做的事。

**`tool_call` hook 是策略，不是边界。** 它对「别碰 `.env`」很好用，对一心想让某个东西消失的模型（或 README 里的攻击者）毫无用处。这是支持 Zechner 立场的最强论据，而不是反对它：如果唯一的真边界是操作系统，那么权限对话框就只是 UX，假装不是才是危险的部分。

```
sequenceDiagram
    participant M as Model
    participant A as pi-agent-core
    participant E as guard.ts (tool_call)
    participant B as bash tool
    M->>A: rm -rf tmp_scratch
    A->>E: tool_call event (input mutable)
    E-->>A: block: true, reason
    A-->>M: tool result isError=true
    M->>A: rm tmp_scratch/a.txt && rmdir tmp_scratch
    A->>E: tool_call event
    E-->>A: no match, continue
    A->>B: execute
    B-->>M: (deleted)
```

注册表那一侧的表现和宣传一致。`pi install npm:pi-mcp-adapter` 花了 25 秒，往 `~/.pi/agent/settings.json` 加了一行，给了我 `/mcp`。这个适配器是社区对 Zechner「你不需要 MCP」那篇文章的反驳：一个约 200 token 的代理工具，而不是 Playwright MCP 倒进上下文的 13,700 token，服务器按需惰性启动。它每周有 197,718 次下载。`pi-subagents` 有 66,401 次。pi 拒绝构建的东西，恰恰是它注册表里安装量最高的东西——这要么是对原语理念的证明，要么说明大家反正都会自己重造电池。我认为两者都是。

## 会话树：`/fork` 到底做了什么
pi 把会话以 JSONL 树的形式存放在 `~/.pi/agent/sessions/` 下。我以 headless 模式跑了一个两轮会话（读 `app.js`，然后把它改成打印 `v2`），接着用 `pi --fork <id> -p "Instead of v2, change it to print v3. Which version did the file print when you started?"` fork 了它。fork 回答「v3……我开始的时候，文件打印的是 v1」，下面是落到磁盘上的内容：

```
original session
message   id=a35234bf parent=0e946043 user       "Read app.js and tell me..."
message   id=d7986285 parent=a35234bf assistant  (read tool call)
message   id=7b182e60 parent=d7986285 toolResult "console.log('v1')"
message   id=2b93a6ee parent=7b182e60 assistant  "app.js prints the string v1"
message   id=d6b72102 parent=2b93a6ee user       "Now change it to print v2..."
message   id=d8eb9eb7 parent=a17b112b assistant  "Updated app.js to print v2."

fork (new file, header carries parentSession=<original path>)
... same 10 entries copied, then:
message   id=2c7cfb20 parent=d8eb9eb7 user       "Instead of v2, change it to print v3..."
message   id=763c751e parent=3694092b assistant  "I have updated app.js to print v3..."
```

所以从 CLI 执行 `--fork` 会把整个活动分支复制到一个新文件，并从叶子继续。从*更早*的点分叉（这是 Claude Code 完全做不到的事）要用交互式 `/tree` 视图：在那里选中一条旧的用户消息，会把叶子移到它的父节点，并把文本放回编辑器等你重新提交；被放弃的分支可以在新位置附上一份自动摘要。JSONL 足够朴素，我用十行 Python 就解析了它——这就是 pi 给你的可观测性原语，用来替代面板。

## 没有沙箱，没有权限对话框：对一个团队意味着什么
这大概就是你来看的对比表。一切都是 2026 年 9 月的情况；沙箱和权限的事实来自各工具自己的文档。

|  | **pi 0.85** | **Claude Code 2.1** | **Codex CLI** | **OpenCode** |
| --- | --- | --- | --- | --- |
| 沙箱 | 不内置；文档给出 Docker / Gondolin micro-VM / OpenShell 模式 | 操作系统级沙箱 Bash（macOS 用 Seatbelt，Linux 用 bubblewrap），自动放行或询问 | 默认内核沙箱（Seatbelt / Landlock+bwrap / Windows），网络关闭 | 不内置 |
| 权限 | 无；`tool_call` hook 或注册表扩展（`cc-safety-net`、`@gotgenes/pi-permission-system`） | 按工具询问，allow/deny 规则，权限模式，hooks | `approval_policy` × `sandbox_mode`，两个独立的旋钮 | 按工具用 glob 配置 `allow` / `ask` / `deny` 规则 |
| 扩展模型 | 进程内 TypeScript 模块：事件、工具、命令、TUI、提供商；npm/git 包 | Hooks（shell 脚本）、skills、MCP、插件 | AGENTS.md、MCP、配置 profile | 插件、MCP、配置中的 agents |
| 模型供应商 | Anthropic、OpenAI、Google、DeepSeek、Kimi、MiniMax、Qwen、Z.AI、Bedrock、Vertex、Ollama、自定义 OpenAI 兼容端点 | Anthropic（外加 Bedrock、Vertex、Foundry） | OpenAI（外加经配置接入的 OSS 提供商） | 经 Models.dev 接入任意模型（75+） |
| 会话模型 | JSONL 树；`/tree`、`/fork`、`/clone`、分支摘要 | 线性，带 `--resume`、检查点 | 线性恢复 | 线性，带分享 |
| 许可与价格 | MIT；模型费用自付 | 专有 CLI；订阅或 API | Apache-2.0；ChatGPT 套餐或 API | MIT；模型费用自付 |

Zechner 对沙箱那一行空白的论证可以引用，而且大体正确：「一旦你的智能体既能写代码又能跑代码，基本就完了……反正为了干出点有产出的事，大家都在 YOLO 模式下跑，那为什么不把它做成默认且唯一的选择？」我上面的 guard 实验就是证据。但他把后半段留给了你，而那一半才是对团队重要的。

对单打独斗的工程师，没有对话框是效率提升，风险是已知且你已经接受的（反正你也会点 Allow）。对团队，问题不是「这个提示有没有用」，而是「当一个以 `deploy` 身份运行的智能体删掉 fixtures 时，谁来负责」。Claude Code 的答案是可以在 `settings.json` 里强制规定的沙箱；Codex 的答案是默认开启的内核策略。pi 的答案是「把它跑在容器里」，这没错，但也意味着容器现在是你的责任、你 CI 的责任、你入职文档的责任。如果你已经把智能体跑在 Docker 或 micro-VM 里，pi 在这方面不花你什么成本。如果你没有，pi 就是那个逼你开始的工具。

pi 确实实现了一个更小的信任边界，而且是对的那个：**项目信任**。第一次打开带 `.pi/extensions` 或 `.agents/skills` 的仓库时，pi 会在加载前询问，因为一个能悄悄安装进程内 TypeScript 扩展的仓库什么都干得出来。headless 运行会跳过询问，默认不加载它们。这是 pi 唯一说「先问一下」的地方，也是「问一下」真正能带来好处的地方。

## 谁该换，谁不该换
**符合以下至少两条，就换到 pi**：你已经在容器或 CI 里跑智能体；你要把智能体嵌进自己的产品，想要 SDK 或 RPC 模式，而不是 `claude -p` 的子进程；你需要 Anthropic 不卖的模型（DeepSeek、Kimi、Qwen、自托管 vLLM），而 pi 把它们当一等公民；你在大规模下按 token 付费，20 倍的上下文下限差异会体现在账单上；或者你已经碰到 shell 脚本 hook 的能力上限，想要一个带类型的进程内 hook。

**符合以下情况，就留在 Claude Code**：你要带的人从没跑过智能体，因为 pi 没有任何护栏接住他们；你现在就需要 plan mode、子智能体和 MCP，而且不想自己挑包；你希望出问题时有个厂商能接电话（Earendil 是家小公司；pi 有 202 个未关闭的 issue）；或者你在 Claude Max 套餐上，期待用量包含在内——而 pi 的 Claude 登录明确不包含。

老实说的中间地带：如果你以造 harness 为生，pi 是你能在一个下午读完的第 1 到第 4 层最佳参考实现，也是在其上搭建第 5、6 层最便宜的基础。如果你是 harness 的使用者，Claude Code 的电池值它那 31,012 个 token。我在 [CLI skills vs MCP](https://www.heyuan110.com/posts/ai/2026-07-04-cli-skills-vs-mcp/) 里为工具界面、在[智能体循环](https://www.heyuan110.com/posts/ai/2026-07-03-agentic-loops/)里为循环本身讲过同样的区分；pi 就是你字面照做这两篇文章建议后得到的东西。

## 用了一天的毛边
- **`pi -p` 在 stdin 是一个打开的管道时会挂起。** 我第一次 headless 运行干坐了 180 秒、零输出，因为工具 harness 一直开着一个管道；`< /dev/null` 解决了问题。如果你在 CI 里用脚本跑 pi，重定向 stdin 或显式把提示词管进去。
- **Skill 自动发现会悄悄撑大上下文。** 来自 `~/.agents/skills` 的 48 个 skill 把一个 1,358 token 的请求变成了 10,787。用 `--no-skills` 或 `pi config` 修剪。
- **警告刷屏。** 同时设置 `GOOGLE_API_KEY` 和 `GEMINI_API_KEY` 时，pi 在一次运行里往 stderr 打印了 19 次「Both … are set. Using GOOGLE\_API\_KEY」，每次模型调用一次。
- **449 MB 的安装体积**，对一个卖点是极简的工具；以及首次启动时未经请求的二进制下载（`fd`、`rg`）。
- **成本可见性不均衡。** TUI 页脚和 `--mode json` 都会报告带缓存拆分的单条消息成本，比 Claude Code 的 headless 输出要好。纯 `-p` 文本模式什么都不报。
- **CJK 渲染正常。** 我通过 pty 往编辑器里敲了一段中文提示词，显示正确；差分渲染器没有把宽字符弄乱。`--tui-mode fullscreen` 模式有一个已记录的 iTerm2 内联图片限制。
- **`~/.pi/agent` 在 Linux 上忽略 XDG**，这是今年社区最响的抱怨（HN 56 分，8 月 17 日）。

## 结论
pi 编程智能体是最清晰的存在证明：四个工具和 1,358 token 就足以在普通编程任务上匹敌一个电池齐全的 harness；我的三次运行和 Composio 的三十次说的是同一件事。它不是开箱即用的 Claude Code 替代品，因为它省掉的那两层——可观测性和约束——恰恰决定一个智能体能否在与团队接触后活下来。

如果你一直想自己造 harness，pi 是我会起步的地方，上面的 guard 扩展就是你第一个下午的作业。如果你只想把活干完，并且想让别人来管沙箱，那就继续为那艘飞船付费。

## 外部参考
- [GitHub 上的 earendil-works/pi](https://github.com/earendil-works/pi) — 源码、文档、79 个扩展示例
- [pi.dev](https://pi.dev) 和[包画廊](https://pi.dev/packages) — 「agent harness 很多，但这一款是你的」
- [Mario Zechner，「pi coding agent」（2025 年 11 月 30 日）](https://mariozechner.at/posts/2025-11-30-pi-coding-agent/) — 每一处省略的理由
- [「pi 有了新家」（2026 年 5 月 7 日）](https://pi.dev/news/2026/5/7/pi-has-a-new-home) — 迁往 Earendil 与包改名
- [Composio，「Pi vs OpenCode：100 小时后」（2026 年 8 月 21 日）](https://composio.dev/content/pi-vs-opencode) — 同模型的 30 任务对比
- [Agentic Control Plane，「pi 故意不提供权限系统」（2026 年 8 月 17 日）](https://agenticcontrolplane.com/blog/pi-acp-extension) — 空椅子测试

