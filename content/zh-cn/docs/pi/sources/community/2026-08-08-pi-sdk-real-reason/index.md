---
title: "Pi 编程智能体：真正值得关注的是 SDK"
linkTitle: "Pi 的 SDK 才是重点"
date: 2026-08-08
originalTitle: "Pi Coding Agent: The SDK Is the Real Reason to Care"
sourceUrl: "https://thomas-wiegold.com/blog/pi-coding-agent/"
author: "Thomas Wiegold"
publisher: "thomas-wiegold.com（Thomas Wiegold 个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [实测评测, 扩展机制, 安全, 产品形态]
products: [pi]
updatedAt: "2026-08-16"
dateNote: "date 与 updatedAt 取页面 article:published_time、article:modified_time；页面标注 August 8, 2026，Updated August 16, 2026。"
---

{{< source-info >}}

**收录说明**：Thomas Wiegold 个人博客的长文，作者自述用了一周并做了 SDK 文档处理 agent 示例。直接下载网页，用 extract.py 抽取 article；删去返回博客链接、分类/日期行、标题、作者行、标签、订阅链接、作者简介与相关文章，保留正文、代码块与对比表；站内相对链接改为绝对地址。原文存为 original.md。

**内容摘要**：作者用了一周 pi 后认为它的 CLI 与 Claude Code 等已趋于同质，真正特别的是 SDK：pi 以 MIT 许可开源，内置 read、write、edit、bash 四个工具，系统提示加工具定义不到 1,000 个 token（文中对比 Claude Code 约 14k），支持 15+ 供应商，文中称 GitHub 星数超过 8 万。它默认没有权限系统与沙箱，作者亲身遇到 pi 搜遍整台机器找示例、未经询问全局安装 skill，并指出项目信任只管控本地配置加载。作者列出自己安装的六个扩展（ask-user-question、todo、pi-lens、pi-agent-browser、pi-subagents、pi-powerline-footer），并演示用 SDK 构建供应商发票处理智能体：anydoc 将 14 种格式转为 Markdown、每份不到 5 毫秒，扫描件回退到 Firecrawl OCR，以终止工具输出结构化 JSON，再用 `noTools: "builtin"` 禁用内置工具。文中引用 Shopify 的 pi-autoresearch 报告称单测快 300 倍、React 组件挂载快约 20%，并称 OpenClaw 基于该 SDK。

**保留理由**：结合对默认无权限系统与无沙箱的批评和可运行的 SDK 发票处理示例，说明如何用自定义工具与 `noTools` 收紧工具面，并附具体扩展清单与第三方采用案例。

---

我之所以安装 pi coding agent，是因为我的信息流对它唠叨个不停，而且我完全预计当天下午就会把它卸载。这不是冷嘲热讽，而是模式识别。到 2026 年，终端编程智能体（terminal coding agent）已经基本趋同。它们读文件、写文件、运行 bash，在一个漂亮的框里向你流式输出 token。换个 logo，其中一半就难以分辨。

第一天用 pi 并没有改变我的想法。它显得过于稀疏，甚至让人觉得坏掉了。

然后我装了几个扩展（extension），大约一周后我注意到一件事。我原本把工作分散在 Claude Code、OpenCode 和 Grok Build 上，而现在 pi 已经悄悄吸收了其中大部分。Claude Code 是我在明确想要 Claude 模型时才会打开的东西。其他一切都转移了。更让我惊讶的是，CLI 实际上并不是有趣的部分，SDK 才是。一旦你可以从一个 cron 任务里把智能体当作库来调用，并且只交给它你指定的工具，你就不再想着编程助手，而是开始想着一些小型自主程序，只是中间碰巧有个语言模型。

这篇文章涵盖安装、拯救了我对 pi 观感的那些扩展、对安全模型的诚实说明（它其实并没有真正意义上的安全模型），以及一个完整的 SDK 示例：一个把杂乱的供应商发票转换为经过校验的结构化 JSON 的文档处理智能体。

## 什么是 pi coding agent？

Pi 是一个极简的、以 MIT 许可证开源的终端编程智能体，也是一个 TypeScript 智能体工具包。它内置四个工具（read、write、edit、bash），其系统提示词连同这些工具定义总计不到 1,000 个 token。它支持 15 个以上模型供应商并可在会话中切换，而核心之外的一切都意味着要由你自己编写扩展。

它由 Mario Zechner 创建——你可能通过 [libGDX](https://libgdx.com/) 或 Spine 认识他——现在由 Armin Ronacher 联合创办的公司 Earendil Inc. 维护。仓库位于 [earendil-works/pi](https://github.com/earendil-works/pi)。在我写这篇文章时，星数已超过 80,000，不过它涨得如此之快，我在这里写下的任何数字到你读到的时候都会是错的。

其设计主旨是激进的极简主义。没有 MCP。没有子智能体（sub-agent）。没有计划模式（plan mode）。没有内置待办列表。没有权限沙箱。Zechner 的立场大致是「如果我不需要它，它就不会被造出来」，而对于缺少某个功能，预期的回应是你让 pi 帮你把它造出来，然后重新加载。

关于命名快速说明一下，因为搜索引擎在这方面毫无办法：这个 pi 不是 Inflection 的 Pi 聊天机器人，不是树莓派（Raspberry Pi），也不是 `github.com/badlogic/pi`——那是另一个完全不同的、用于管理 vLLM GPU pod 的 CLI。Zechner 说过他开玩笑地挑了一个搜索引擎搜不到的名字，这样就不会有人真的用它。那个计划彻底失败了。

### 安装 pi coding agent

```
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
```

或者，如果你更想要独立二进制文件，可以用 `curl -fsSL https://pi.dev/install.sh | sh`。你需要 Node 20+ 或 Bun。它可在 macOS、Linux、Windows 上运行，显然还有 Android 上的 Termux，不过我没试过，大概也永远不会试。

然后要么用 `/login` 进行订阅 OAuth 登录，要么把 API 密钥放进环境变量或 `~/.pi/agent/auth.json`。

有一个值得知道的坑：这些软件包早在 2026 年 5 月就从 `@mariozechner/*` 作用域迁移到了 `@earendil-works/*`。任何早于那个时间的教程或 Stack Overflow 回答都会把你引向已弃用的包。如果你已经在旧作用域上，`pi update --self` 会处理迁移。

### pi coding agent 设置

上下文文件的工作方式会如你所愿。Pi 按层级加载 `AGENTS.md`，先全局后项目，并且它也会读取 `CLAUDE.md`，所以迁移现有仓库确实无需任何改动（no-op）。很不错。

会话自动保存到 `~/.pi/agent/sessions/`，按工作目录组织。`pi -c` 继续最近的一个会话，`pi -r` 给你一个浏览器，`--fork` 分支。它们是树而不是扁平日志，因此你可以回退到一个糟糕状态，去做个支线任务，再把摘要合并回来。存储为纯 JSONL，这意味着你可以用 grep 搜它，这比我预想的更让我欣赏。

第一次打开带有本地 `.pi/` 配置的项目时，pi 会询问你是否信任它。记住这个提示，因为它比听起来更有限，我们后面会回到这一点。

## 用了一周：缺了什么，以及补上这些的扩展

我最初用 pi 的两个小时有点不舒服。我在不知不觉中内化了一堆来自 Claude Code、OpenCode 和 Grok Build 的便利，却没注意到自己有多依赖它们，而 pi 一个都没有。没有待办列表，所以不知道智能体在长任务里认为自己正在做什么。没有子智能体。状态反馈极少。感觉就像用了五年 IDE 之后，被塞给一个没有语法高亮的文本编辑器。

然后我读了它的理由，其中有些确实不错。MCP 服务器（server）在你键入第一个字符之前就要烧掉 13,700 到 18,000 个上下文 token，而通过一个 CLI 加一份 README 做渐进式披露（progressive disclosure），几乎不花什么代价就能做到同样的事。子智能体是不透明的黑盒，上下文传递很糟。内置的计划和待办状态会让模型困惑，而一个 `PLAN.md` 文件就能完成这项工作，并且能跨会话和跨工具保留。

MCP 这条我完全认同。待办列表这条我没那么信服，所以我要做的第一件事就是加了一个。

我当前的安装清单，大致按我会有多想念它们排序：

- `@juicesharp/rpiv-ask-user-question`。让智能体停下来向我提一个澄清问题，而不是靠猜。这是改变最大的一项。糟糕的智能体运行有一半是模型在前三十秒就认定了错误的理解，而在正确的时机问一个问题能救回整个会话。
- `@juicesharp/rpiv-todo`。讽刺的是，这正是项目故意省掉的功能。这是给模型用的待办列表，以实时浮层渲染，并且能在 `/reload` 和上下文压缩（compaction）后保留。最后这一点比听起来更重要。
- `pi-lens`。实时代码反馈：LSP、linter、格式化器（formatter）、类型检查。没有语言服务器的 pi 有点像在记事本里写代码，而这个扩展弥合了差距，又不必拖进一整个 IDE。
- `pi-agent-browser`。通过 agent-browser 而非 Playwright 做浏览器自动化。我现在几乎所有场景都换用它了。相比让智能体驱动 Playwright——过去这意味着把庞大的 DOM 快照倒进上下文，看着模型被淹没——它的 token 效率高得多。
- `@tintinweb/pi-subagents`。Claude Code 风格的子智能体。我用得很克制，只用来并行分发独立的、偏重读取的工作；在这种场景下，关于上下文传递的反对意见并不太成立。
- `pi-powerline-footer`。纯装饰。我毫不后悔。一眼就能看到模型、思考级别和 token 开销，确实会改变你花上下文的谨慎程度。

安装每项只要一行（`pi install npm:pi-lens` 之类），而这才是真正的重点。单个扩展本身没那么重要，重要的是组装出我理想中的配置只花了一个晚上，而[扩展 API](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md) 就是带热重载的 TypeScript。你可以把自己的扩展打包成一个 Pi Package，再从 npm 或 git 安装到别处。当你的智能体运行框架（agent harness）缺少某个东西时，你不用提 issue 干等。

紧接这种开放性而来的一个警告是：pi 软件包拥有完整的系统访问权限运行，扩展会执行任意代码，技能（skill）也可以指示模型运行任何东西。安装陌生人的包之前先读源码。我后面还会回到这一点。

现在是我无法证明的部分。我的直觉说，在可比任务上 pi 给我的结果比其他 CLI 略好。我最好的猜测是它的系统提示词极小、没有杂物，因为上下文窗口里的垃圾越少，模型越多的注意力就会落在我的实际问题上。这和我写过的关于[AI 智能体的上下文工程（context engineering）](https://thomas-wiegold.com/blog/context-engineering-for-ai-agents/)的内容完全一致。但这是一种感觉，不是测量结果，我不会把它包装成测量结果。让我们改看别人收集的数字吧。

## pi coding agent 对比 Claude Code

|  | Pi | Claude Code |
| --- | --- | --- |
| 许可证 | MIT，开源 | 专有 |
| 模型 | 15+ 供应商，会话中切换 | 仅 Anthropic |
| 系统提示词 | 不到 1k token | 约 14k token |
| 内置工具 | 4 | 10+ |
| 沙箱 / 权限 | 默认无 | 默认拒绝优先加沙箱 |
| 可扩展性 | TypeScript 扩展加 SDK | MCP、hooks |

极简在这里不意味着弱。Pi 使用 Claude Opus 4.5 在 Terminal-Bench 上排名第二，只输给该基准测试自带的极简运行框架，而且它是在没有 MCP、子智能体或计划模式的情况下做到的。不过 Databricks 于 2026 年 8 月 5 日发布的运行框架基准测试更有意思。让同一个模型以同样的思考力度通过不同的运行框架运行，成本差异超过 2 倍，而质量保持不变，像 pi 这样简单的运行框架往往表现最好。那是他们的代码库、他们的任务，所以并非普遍规律。但「运行框架会实质性地改变你的账单」这一点值得好好琢磨。

现在说对大多数人而言真正决定这件事的部分：钱。

2026 年 4 月 4 日，Anthropic 的计费执行上线，第三方工具开始从额外用量而非订阅额度中扣费。Pi 自己的[供应商文档](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/providers.md)仍然直白地写着：Claude Pro/Max 认证可用，但第三方运行框架的使用按 token 计费，不占用你的订阅计划。换句话说，你能登录，只是省不了钱。此后有过部分回退，所以在据此做预算前请核实。Codex、xAI 和 Copilot 的登录都正常工作，仍然能省钱。

这就引出了我的实际配置，因为这是对「它是不是 Claude Code 的替代品」这个问题唯一诚实的回答。我通过 pi 运行 Grok、ChatGPT/Codex、[OpenCode Go](https://thomas-wiegold.com/blog/opencode-go-review/) 和 Qwen。Claude 留在 Claude Code 里，那里仍被我的订阅覆盖。结果是我几乎不再打开 Claude Code，因为我大部分智能体工作现在都跑在我的 OpenCode Go 订阅上，使用 DeepSeek V4 Flash 0731，它非常好而且便宜得离谱。最近发布的版本比我曾在[DeepSeek V4 评测](https://thomas-wiegold.com/blog/deepseek-v4-review/)中测试的预览版好得多。

Pi 并没有为我取代 Claude Code。它让我的 Claude 订阅变成了可选项，这是另一种、也稍微更令人不安的情况。

### 配合 Ollama 和本地模型使用 pi coding agent

本地模型通过 `models.json` 中的一个 OpenAI 兼容条目接入，所以 Ollama、LM Studio、vLLM 和 llama.cpp 都能毫无麻烦地使用。相应地设定预期：在 24GB 的 M4 MacBook Air 上，它们适合有边界的工作，比如编写一个扩展或总结一个文件；而在大仓库上做智能体式工作时，大约四十分钟后上下文窗口撑不住，它们就会崩溃。除非隐私就是全部目的，否则便宜的托管模型是更划算的选择。

## pi 默认就是 YOLO，而且说到做到

（译注：YOLO 是「你只活一次」（You Only Live Once）的缩写，这里指默认不设权限限制、放手运行。）

我第一周里发生了两件事，我想在你安装之前让你知道。

第一：我当时正在一个新项目上做任务，pi 认为它需要我正在尝试构建的东西的示例。于是它去搜索了我机器上的多个文件夹，寻找类似的代码。不是项目目录，而是我的整台机器。它没有问，也没有宣布，就这么做了，然后像什么都没发生一样继续。公平地说，它找到的示例确实相关。这几乎更糟。

第二：我为一个自己用 Go 写的图像生成 CLI 做了一个技能，而 pi 未经事先询问就把它全局安装了，对所有智能体生效。

这两件事都不是 bug。README 里说：pi 没有内置的权限系统来限制文件系统、进程、网络或凭证访问，默认情况下它以启动它的用户和进程的权限运行。Zechner 的理由是，一旦智能体能编写和执行代码，权限对话框多半只是安全表演；你无法在切断网络之外解决读数据、执行代码加联网这三要素的问题，而一旦切断网络，你就只是造了一个非常昂贵的自动补全。他不能说完全错。我写过[关于 `--dangerously-skip-permissions` 的大致相同论点](https://thomas-wiegold.com/blog/claude-code-dangerously-skip-permissions/)，那个设置反正大家到第三天都会打开。Pi 跳过了这出哑剧，直接从那里开始。

还记得那个项目信任提示吗？它只是一个输入加载防护。它阻止仓库在你批准之前悄悄改变你的设置和扩展。它并不限制你开始工作之后任何工具的行为，而且来自仓库文件或命令输出的提示注入被明确视为本地智能体的预期风险。

所以：把任何你不会亲自审查的东西放进容器。 [文档介绍了三种模式](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/docs)。[Gondolin](https://github.com/earendil-works/gondolin) 最漂亮，它把工具和 shell 命令路由到本地 Linux 微虚拟机（micro-VM）中，同时 pi 和你的供应商凭证留在宿主机上。纯 Docker 最简单，需要注意的是你的 API 密钥会进入容器。NVIDIA 的 OpenShell 提供策略层面的控制，并且能把原始密钥完全留在沙箱之外。我的界线很简单：如果你在跑一个你不会阅读每个 diff 的无人值守循环——而[递归智能体循环](https://thomas-wiegold.com/blog/ralph-loop-how-recursive-ai-agents-work/)正是如此——那么沙箱不是可选项。

不过该表扬就表扬。对于一个这么年轻的项目，它的供应链卫生异常认真：精确版本锁定、用 `min-release-age=2` 避免当天发布的依赖、发布 shrinkwrap、文档中的安装命令带 `--ignore-scripts`、定时审计工作流。这里的风险在运行时，而不在依赖树里。

## 用 pi SDK 构建文档处理智能体

这是让 pi 从用着还算舒服变成有意思的转变。

Pi 以四种模式运行。交互模式（Interactive）是你一直在读的 TUI。打印模式（Print mode，`pi -p "..."`）是面向脚本的单次调用。RPC 模式通过标准输入输出收发 JSON，这是你从 Go 或 Python 驱动它的方式。然后还有 SDK，它在你自己的 Node 程序里以进程内方式运行智能体。最后这个就是大家谈得不够多的那个。

它是一个你在进程内调用的库：

```
import { createAgentSession, ModelRuntime, SessionManager } from "@earendil-works/pi-coding-agent";

const modelRuntime = await ModelRuntime.create();
const { session } = await createAgentSession({
  sessionManager: SessionManager.inMemory(),
  modelRuntime,
});

session.subscribe((event) => {
  if (event.type === "message_update" && event.assistantMessageEvent.type === "text_delta") {
    process.stdout.write(event.assistantMessageEvent.delta);
  }
});

await session.prompt("What files are in the current directory?");
```

这就是一个完整、可工作的智能体。九行设置，你就拥有了驱动 CLI 的同一个循环，并把结果流式输出到你的进程中。

`session` 对象是实用接口所在。`prompt()` 发送一轮并在智能体稳定下来时 resolve。`steer()` 在流中途打断并重定向，这是「在它思考时打字」的编程版本。`followUp()` 排队一条消息，在它空闲后消费。`setModel()` 和 `setThinkingLevel()` 可在会话中更改模型，所以你可以先用小模型做便宜的提取，只在某份文档校验失败时才升级到更大的模型。`compact()` 在你运行很久时总结历史。`abort()` 和 `dispose()` 做你预期的事，你会想把两者都接到你的任务超时上。

`SessionManager` 决定对话存放在哪里。`inMemory()` 用于一次性批处理任务，`create(cwd)` 持久化到磁盘，`open(path)` 重新加载一个会话。会话是树，所以 `branch()` 让你分叉对话、尝试一些东西，然后保留或丢弃。这里有一个坑咬过我：会话*替换*（新会话、恢复、分叉、导入）位于 `AgentSessionRuntime` 上，通过 `createAgentSessionRuntime()` 进行，而不是在 `AgentSession` 上。而且由于订阅附着在特定的会话对象上，任何替换之后你都必须重新订阅，否则你的事件处理器会悄无声息地安静下来，没有任何错误。

`ModelRuntime` 负责凭证解析和模型目录。它读取你现有的 `~/.pi/agent/auth.json`，这意味着 SDK 程序会继承你在 CLI 中已经登录过的一切。对本地开发很方便，而在发布到任何地方之前，这值得仔细考虑。

那么你实际能用它构建什么？在 PR 上评论的代码审查机器人。通宵升级依赖的定时维护循环。在智能体循环之上构建的自定义 TUI 和网页 UI。在人工查看之前对失败测试做分诊（triage）的 CI 步骤。Shopify 把 `pi-autoresearch` 构建成一个 pi 扩展——一个自主优化循环，并报告由此实现了单元测试快 300 倍、React 组件挂载快约 20%。最著名的例子是 OpenClaw，它基于 pi 的 SDK 构建，按最近一次统计，它以滑稽的幅度成为 GitHub 上星数最多的仓库。

[SDK 文档](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sdk.md)很扎实，仓库里也有[可运行示例](https://github.com/earendil-works/pi/tree/main/packages/coding-agent/examples)，从最小示例到完全控制都有。不过要锁定你的版本。API 正在稳定但尚未冻结，作用域迁移已经毁掉了一代教程。

我在这里要构建的示例是文档处理，因为这是小企业最不起眼但最普遍有用的事。把一张供应商发票丢进文件夹，得到经过校验的结构化 JSON。这也是我在关于[小企业的 AI 智能体](https://thomas-wiegold.com/blog/ai-agents-for-small-business-2026/)的文章中一直推荐的那类无聊自动化，而且它能检验 SDK 中重要的部分：自定义工具、结构化输出和工具限制。

### 文档处理层，以及先打破的一个误解

[anydoc](https://github.com/firecrawl/anydoc) 是 Firecrawl 用 Rust 写的文档解析器，MIT 许可，可把 14 种办公格式（docx、xlsx、pptx、odt、rtf、epub、csv、pdf 等）转换为干净的 Markdown，每份文档耗时不到 5 毫秒。不用机器学习模型，不用外部服务，完全本地。检测基于内容而不是扩展名，所以一个实际上是 Word 文件的 `.pdf` 仍然可以转换。

它**不**做光学字符识别（OCR），也**不**按 schema 提取。这是关于它最常见的误解，而整个架构都依赖于把它搞对。anydoc 读取 PDF 的文本层。给它一张扫描或拍摄的发票，你拿回的是 `ConvertError::Unsupported`。

所以设计是双路径的。anydoc 作为数字文件的快速本地路径，而 Firecrawl 托管的 `/v2/parse` 端点配 `mode: "ocr"` 作为 anydoc 抛出异常时的回退。要清醒看待这个权衡：一旦你调用 `/parse`，你的供应商发票就离开了这台机器。对于应付账款数据，这是要有意识地做出的决定；如果你想要完全本地方案，你会把 anydoc 与 Docling 或本地视觉模型搭配。另一点值得注意：anydoc 是这个月才发布的，所以真实世界中奇怪文件的边缘情况还会冒出来。

### 让 pi 智能体输出结构化 JSON

Pi 没有原生的响应模式（response-schema）选项。`createAgentSession()` 和 `prompt()` 上都没有 `responseFormat`。我找过了。别浪费我曾经浪费的那二十分钟。

惯用的模式是终止工具（terminating tool）：你定义一个工具，它的参数*就是*你想要返回的 schema，并且它的 `execute()` 返回 `terminate: true`。

```
import { defineTool } from "@earendil-works/pi-coding-agent";
import { Type } from "typebox";

const emitInvoice = defineTool({
  name: "emit_invoice",
  label: "Emit Invoice",
  description: "Return the extracted invoice as your final action.",
  promptGuidelines: [
    "Call emit_invoice exactly once, as your last action.",
    "Do not emit another assistant response after calling it.",
  ],
  parameters: Type.Object({
    supplier: Type.String(),
    abn: Type.String({ description: "11 digit ABN, digits only" }),
    invoiceNumber: Type.String(),
    issueDate: Type.String({ description: "ISO 8601" }),
    subtotal: Type.Number(),
    gst: Type.Number(),
    total: Type.Number(),
  }),
  async execute(_id, params) {
    return {
      content: [{ type: "text", text: `Extracted invoice ${params.invoiceNumber}` }],
      details: params,
      terminate: true,
    };
  },
});
```

这里有三个地方耗费了我的时间，所以让我帮你省一点。

要从裸的 `typebox` 导入，而不是 `@sinclair/typebox`。当前的 `@earendil-works` 包使用裸的那个。较旧的分支和教程使用带作用域的那个，你会得到令人困惑的类型错误，然后会怪你自己。

`terminate` 只有当批次中每个最终确定的工具结果都是终止性的时才会触发。Pi 默认并行运行工具调用，所以如果模型在同一批次中把你的 emit 工具和任何其他工具一起调用，运行还会继续。

还有，`content` 是模型看到的内容，而 `details` 是给你的代码用的。这种分离是整个 SDK 里最漂亮的小设计决定。让面向 LLM 的文本保持简短、有人味，把机器可读的载荷藏在 `details` 里，然后从 `turn_end` 事件的 `toolResults` 或 `tool_execution_end` 事件的 `result` 中读回来。

### 编写真正干活的定制工具

上面的 emit 工具只是一个形状。真正体现价值的工具是那些无聊的确定性工具。

那就看 GST 校验器吧。注意它有多少地方不涉及模型：

```
const validateGst = defineTool({
  name: "validate_gst",
  label: "Validate GST",
  description:
    "Check Australian GST arithmetic on an invoice. Call this before emitting the invoice.",
  parameters: Type.Object({
    subtotal: Type.Number({ description: "Ex-GST amount" }),
    gst: Type.Number(),
    total: Type.Number(),
  }),
  async execute(_id, { subtotal, gst, total }) {
    const problems: string[] = [];
    const round = (n: number) => Math.round(n * 100) / 100;

    if (round(subtotal + gst) !== round(total)) {
      problems.push(`subtotal + GST is ${round(subtotal + gst)}, invoice says ${total}`);
    }
    if (gst !== 0 && round(subtotal * 0.1) !== round(gst)) {
      problems.push(`GST should be ${round(subtotal * 0.1)} at 10%, invoice says ${gst}`);
    }

    return {
      content: [
        {
          type: "text",
          text: problems.length
            ? `GST check failed:\n${problems.join("\n")}`
            : "GST arithmetic checks out.",
        },
      ],
      details: { ok: problems.length === 0, problems },
    };
  },
});
```

有几条规则我会向任何人辩护。

永远不要让模型做你在意的算术。给它一个做数学的函数，让它对结果进行推理。它的工作是解释和边缘情况。ABN（澳大利亚商业编号）校验和、重复检测和日期解析同样如此。

`description` 和 `promptGuidelines` 是写给模型看的，而不是写给你未来的自己看的。这些字段就是你的代码与智能体决策之间全部的接口。「检查澳大利亚的商品及服务税（GST）算术，在输出发票前调用此工具」是一条可用的指令。「校验 GST」则毫无用处。这是工具层面的上下文工程，也是大部分调优时间花的地方。

通过抛出异常来返回错误。返回一个错误形状的对象永远不会在结果上设置错误标志，这是那种你会在晚上 11 点发现的事情。如果工具确实失败了，就从 `execute()` 里抛出。

另外，对于枚举字段，使用 `@earendil-works/pi-ai` 里的 `StringEnum`，而不是 TypeBox 的 `Type.Union` 加字面量。联合形式会破坏 Google 的 API。它在 Anthropic 和 OpenAI 上会运行良好，然后在你换模型的那天倒下，这相当违背模型无关运行框架的初衷。

### 只给智能体你的工具，别的什么都不给

这就是 YOLO 问题得到妥善解决的地方，也是我最喜欢这个 SDK 的一点。

```
const { session } = await createAgentSession({
  sessionManager: SessionManager.inMemory(),
  modelRuntime: await ModelRuntime.create(),
  noTools: "builtin",
  customTools: [validateGst, verifyAbn, checkDuplicate, emitInvoice],
});

const markdown = await toMarkdown("./intake/invoice-4471.pdf");

let invoice: InvoiceRecord | undefined;
session.subscribe((event) => {
  if (event.type === "tool_execution_end" && event.toolName === "emit_invoice") {
    invoice = event.result.details as InvoiceRecord;
  }
});

await session.prompt(`Extract this supplier invoice. Validate it before emitting.\n\n${markdown}`);
```

`noTools: "builtin"` 会彻底去掉 read、write、edit 和 bash。智能体现在物理上无法触碰你的文件系统或运行 shell 命令。它可以调用你写的四个函数，这就是它可用的全部世界。如果你更想要一个仍然能到处探查的只读智能体，还有一个允许列表形式（`tools: ["read", "grep"]`）。

想想这给你带来了什么。同一个会未经提示游荡并扫描我主目录的运行框架，在这种配置下做不到这一点。不是被系统提示词劝阻，而是做不到，因为工具不存在。这比任何权限对话框都是强得多的保证，也是生产环境中选择 SDK 而非 CLI 的理由：你定义盒子，智能体无路可逃。

然后订阅事件流用于你的审计日志。你会得到消息增量、工具执行开始和结束、轮次边界、压缩、重试。把全部都记下来。当客户问为什么智能体标记了他们的供应商发票时，你会想要答案，而且想要不重新运行任何东西就能得到答案。

### 在哪里停下

智能体产出一份经过校验的草稿，然后停下。这就是全部设计。

显而易见的下一步是做一个 `create_draft_bill` 工具，向 Xero 提交 `Type: "ACCPAY"`、`Status: "DRAFT"`，以及由供应商 ABN 加发票号推导出的幂等键（idempotency key），这样网络重试就不会创建重复项。那会是另一篇文章，因为要做得妥当，意味着要覆盖 ATO（澳大利亚税务局）税务发票要求、无 ABN 时 47% 预扣规则、ABN Lookup 验证，以及银行信息变更的带外确认。在 FBI 的 2025 年 IC3 报告中，商业邮件诈骗（business email compromise）占报告损失超过 30 亿美元，而其中几乎所有情况都取决于有人在真实的发票往来中更改银行信息。智能体绝不能自动付款。永远不能。

同样的模式、不同的工具，就是我这个月一直在构建的电商智能体的结构方式。窄工具面、确定性校验、在任何不可逆操作前硬性停止。

## 那么，你应该切换吗？

把它作为第二个智能体运行一周。不要拆掉任何东西。把它指向一个真实仓库，用 `/model` 在会话中切换供应商，并让它构建你缺少的那个工作流功能。如果一周后你默认就会去用它，那就迁移。如果没有，你只损失了一个小时。

如果你熟悉 TypeScript、想自己做上下文工程，并且有非 Claude 的订阅可以花，它很适合你。如果你想要开箱即用的安全护栏，或者你的整个工作流都围绕一个你不愿重构的 Claude 订阅而建，它就不适合。

它也不是广受喜爱。我从那些弃用它的人那里看到最多的抱怨是，它不像 Claude Code 或 OpenCode 那样把活干完。要认真对待这一点，以及 DIY 的负担：极简核心意味着组装由你来做。

作为 CLI，pi coding agent 是一个同级对手。它和 Claude Code、Codex、Grok Build、OpenCode 并排坐着很自在，用其中任何一个我都觉得没问题。差异是真实的但很小，而我关于结果更好的直觉也只是直觉。

作为 SDK，它没有真正等价的东西。一个极简、模型无关、MIT 许可的智能体，可以作为库嵌入，可以限制为你亲手写的那些工具，并且大约五十行就能放进一个 cron 任务——这跟编程助手是不同类别的存在。

CLI 让我安装它。SDK 才是它留在这里的原因。
