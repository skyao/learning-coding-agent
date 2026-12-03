---
title: "我在构建一个有主见的极简编程智能体时学到的东西"
linkTitle: "作者：构建 Pi 的经验"
date: 2025-11-30
originalTitle: "What I learned building an opinionated and minimal coding agent"
sourceUrl: "https://mariozechner.at/posts/2025-11-30-pi-coding-agent/"
author: "Mario Zechner"
publisher: "mariozechner.at（Mario Zechner 个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [Agent 循环, 上下文工程, 实测评测]
products: [pi]
dateNote: "date 取文章页显示的日期；正文提到「December 2nd, 2025」的排行榜，作者发布后更新过。"
---

{{< source-info >}}

**收录说明**：Pi 作者 Mario Zechner 的个人博客；作者是 Pi 的维护者，按 tracking.md 归 official。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题、日期行、开头的「Table of contents」目录和页尾的隐私声明；多个一级标题降为二级。原文存为 original.md。已翻译。

**内容摘要**：Mario Zechner 记录构建 Pi 的过程，分 pi-ai、pi-agent-core、pi-tui、pi-coding-agent 四部分。pi-ai 部分讲统一四类 LLM API（OpenAI Completions、Responses、Anthropic Messages、Google Generative AI）的坑、跨提供商上下文交接、可中止与返回部分结果、工具结果拆为给 LLM 与给 UI 两份，以及没有最大步数设置的 agent 循环；他称 pi-ai 已用于 7 个生产项目。pi-tui 部分讲保留模式（retained mode）组件和差分渲染，并使用同步输出转义序列 `CSI ?2026h`/`CSI ?2026l` 防闪烁。pi-coding-agent 部分给出完整系统提示词和四个工具定义，称两者合计不到 1000 tokens，并解释为何默认 YOLO、没有内置 to-do、计划模式、MCP、后台 bash 和子 agent（改用文件、tmux、让 Pi 通过 bash 启动自己）；还举了 Playwright MCP（21 个工具、13.7k tokens）和 Chrome DevTools MCP（26 个工具、18k tokens）占 7% 至 9% 上下文的例子。末尾用 Terminal-Bench 2.0 和 Claude Opus 4.5 跑出 Pi 的成绩，并注明排行榜截至 2025 年 12 月 2 日。

**保留理由**：Pi 设计取舍的原始出处，每个「不做」都附了理由；已收资料其他资料对这些取舍多是转述或评论，这篇是源头，并含系统提示词和工具定义的原文及基准测试方法。

---

![](images/img-01-9a4842.png)

不算多，但这是我自己的。

## pi-ai 与 pi-agent-core
我不打算用这个包的 API 细节来烦你。这些都可以在 [README.md](https://github.com/badlogic/pi-mono/blob/main/packages/ai/README.md) 里读到。我倒是想记录一下，在创建一个统一的 LLM API 时遇到的问题，以及我是如何解决的。我并不声称自己的方案是最好的，但它们在各种智能体（agentic）和非智能体（non-agentic）的 LLM 项目里都用得相当好。

### 四个。就是。四个。Ligh…… API
（译注：原文为 "There. Are. Four. Ligh... APIs"，戏仿《星际迷航》中「There are four lights」的台词。）

要跟几乎所有 LLM 提供商对话，你其实只需要四个 API：[OpenAI 的 Completions API](https://platform.openai.com/docs/api-reference/chat/create)、它更新的 [Responses API](https://platform.openai.com/docs/api-reference/responses)、[Anthropic 的 Messages API](https://docs.anthropic.com/en/api/messages)，以及 [Google 的 Generative AI API](https://ai.google.dev/api)。

它们在功能上都很相似，所以在它们之上构建一层抽象并不是什么高深的事。当然，有一些提供商特有的怪癖需要照顾。Completions API 尤其如此：几乎所有提供商都说这门「语言」，但每家对这个 API 应该做什么的理解都不同。例如，OpenAI 的 Completions API 不支持推理轨迹（reasoning traces），而其他提供商在自己版本的 Completions API 里支持。对 [llama.cpp](https://github.com/ggml-org/llama.cpp)、[Ollama](https://ollama.com/)、[vLLM](https://github.com/vllm-project/vllm) 和 [LM Studio](https://lmstudio.ai/) 这类推理引擎也是如此。

例如，在 [openai-completions.ts](https://github.com/badlogic/pi-mono/blob/main/packages/ai/src/providers/openai-completions.ts) 中：

- Cerebras、xAI、Mistral 和 Chutes 不喜欢 `store` 字段
- Mistral 和 Chutes 用 `max_tokens` 而不是 `max_completion_tokens`
- Cerebras、xAI、Mistral 和 Chutes 不支持用于系统提示词的 `developer` 角色
- Grok 模型不喜欢 `reasoning_effort`
- 不同提供商在不同字段返回推理内容（`reasoning_content` 与 `reasoning`）

为确保所有功能在数不清的提供商上都能真正工作，pi-ai 有一套相当详尽的测试，覆盖图像输入、推理轨迹、工具调用，以及你会期望 LLM API 具备的其他功能。测试会在所有受支持的提供商和流行模型上运行。虽然这是一份不错的努力，但仍不能保证新模型和新提供商开箱即用。

另一个重大差异是提供商如何报告 token 以及缓存读取/写入。Anthropic 的做法最合理，但总体上是蛮荒西部。有些在 SSE 流开始时报告 token 数，有些只在结束时报告，这使得请求被中止时无法准确追踪成本。更糟的是，你无法提供一个唯一 ID，以便之后与它们的计费 API 关联，弄清哪个用户消耗了多少 token。所以 pi-ai 以尽力而为（best-effort）的方式做 token 和缓存追踪。对个人使用足够，但如果你有终端用户通过你的服务消耗 token，就不足以精确计费。

特别要提一下 Google，它到今天似乎仍不支持工具调用流式输出，这非常 Google。

pi-ai 也能在浏览器中工作，这对构建基于 Web 的界面很有用。有些提供商让这件事特别容易，它们支持 CORS，具体是 Anthropic 和 xAI。

### 上下文交接
跨提供商的上下文交接是 pi-ai 从一开始就为之设计的功能。由于每个提供商都有自己的方式追踪工具调用和思考轨迹，这只能尽力而为。例如，如果你在会话中途从 Anthropic 切换到 OpenAI，Anthropic 的思考轨迹会被转换为助手消息中的内容块，用 `<thinking></thinking>` 标签分隔。这是否合理可能因人而异，因为 Anthropic 和 OpenAI 返回的思考轨迹并不真正代表幕后发生的事。

这些提供商还会在事件流中插入签名的 blob，你必须在包含相同消息的后续请求中重放它们。在提供商内部切换模型时也是如此。这在后台形成了一条笨重的抽象和转换流水线。

我很高兴地报告，跨提供商上下文交接以及上下文序列化/反序列化在 pi-ai 中工作得相当好：

```
import { getModel, complete, Context } from '@mariozechner/pi-ai';

// Start with Claude
const claude = getModel('anthropic', 'claude-sonnet-4-5');
const context: Context = {
  messages: []
};

context.messages.push({ role: 'user', content: 'What is 25 * 18?' });
const claudeResponse = await complete(claude, context, {
  thinkingEnabled: true
});
context.messages.push(claudeResponse);

// Switch to GPT - it will see Claude's thinking as <thinking> tagged text
const gpt = getModel('openai', 'gpt-5.1-codex');
context.messages.push({ role: 'user', content: 'Is that correct?' });
const gptResponse = await complete(gpt, context);
context.messages.push(gptResponse);

// Switch to Gemini
const gemini = getModel('google', 'gemini-2.5-flash');
context.messages.push({ role: 'user', content: 'What was the question?' });
const geminiResponse = await complete(gemini, context);

// Serialize context to JSON (for storage, transfer, etc.)
const serialized = JSON.stringify(context);

// Later: deserialize and continue with any model
const restored: Context = JSON.parse(serialized);
restored.messages.push({ role: 'user', content: 'Summarize our conversation' });
const continuation = await complete(claude, restored);
```

### 我们生活在一个多模型的世界
说到模型，我想要一种类型安全的方式在 `getModel` 调用中指定它们。为此我需要一个可以转成 TypeScript 类型的模型注册表。我把来自 [OpenRouter](https://openrouter.ai/) 和 [models.dev](https://models.dev/)（由 opencode 的人创建，谢谢，非常有用）的数据解析进 [models.generated.ts](https://github.com/badlogic/pi-mono/blob/main/packages/ai/src/models.generated.ts)。这包括 token 成本和能力，例如图像输入和思考支持。

而如果我需要添加一个不在注册表中的模型，我希望类型系统能让创建新模型变得容易。这在处理自托管模型、尚未出现在 models.dev 或 OpenRouter 上的新版本，或试用一些更冷门的 LLM 提供商时特别有用：

```
import { Model, stream } from '@mariozechner/pi-ai';

const ollamaModel: Model<'openai-completions'> = {
  id: 'llama-3.1-8b',
  name: 'Llama 3.1 8B (Ollama)',
  api: 'openai-completions',
  provider: 'ollama',
  baseUrl: 'http://localhost:11434/v1',
  reasoning: false,
  input: ['text'],
  cost: { input: 0, output: 0, cacheRead: 0, cacheWrite: 0 },
  contextWindow: 128000,
  maxTokens: 32000
};

const response = await stream(ollamaModel, context, {
  apiKey: 'dummy' // Ollama doesn't need a real key
});
```

许多统一的 LLM API 完全忽略提供中止请求的能力。如果你想把自己的 LLM 集成到任何类型的生产系统里，这是完全不能接受的。许多统一的 LLM API 也不向你返回部分结果，这有点荒唐。pi-ai 从一开始就设计为在整个流水线中支持中止，包括工具调用。它这样工作：

```
import { getModel, stream } from '@mariozechner/pi-ai';

const model = getModel('openai', 'gpt-5.1-codex');
const controller = new AbortController();

// Abort after 2 seconds
setTimeout(() => controller.abort(), 2000);

const s = stream(model, {
  messages: [{ role: 'user', content: 'Write a long story' }]
}, {
  signal: controller.signal
});

for await (const event of s) {
  if (event.type === 'text_delta') {
    process.stdout.write(event.delta);
  } else if (event.type === 'error') {
    console.log(`${event.reason === 'aborted' ? 'Aborted' : 'Error'}:`, event.error.errorMessage);
  }
}

// Get results (may be partial if aborted)
const response = await s.result();
if (response.stopReason === 'aborted') {
  console.log('Partial content:', response.content);
}
```

### 结构化的拆分工具结果
我还没在任何统一 LLM API 中见过的另一个抽象，是把工具结果拆分为交给 LLM 的部分和用于 UI 显示的部分。给 LLM 的部分通常只是文本或 JSON，不一定包含你想在 UI 中展示的所有信息。而解析文本形式的工具输出、再为 UI 显示重新组织它们，也极其难受。pi-ai 的工具实现允许同时返回给 LLM 的内容块和用于 UI 渲染的独立内容块。工具还可以返回附件，例如图像，它们会以相应提供商的原生格式附加。工具参数会使用 [TypeBox](https://github.com/sinclairzx81/typebox) schema 和 [AJV](https://ajv.js.org/) 自动校验，校验失败时会给出详细的错误消息：

```
import { Type, AgentTool } from '@mariozechner/pi-ai';

const weatherSchema = Type.Object({
  city: Type.String({ minLength: 1 }),
});

const weatherTool: AgentTool<typeof weatherSchema, { temp: number }> = {
  name: 'get_weather',
  description: 'Get current weather for a city',
  parameters: weatherSchema,
  execute: async (toolCallId, args) => {
    const temp = Math.round(Math.random() * 30);
    return {
      // Text for the LLM
      output: `Temperature in ${args.city}: ${temp}°C`,
      // Structured data for the UI
      details: { temp }
    };
  }
};

// Tools can also return images
const chartTool: AgentTool = {
  name: 'generate_chart',
  description: 'Generate a chart from data',
  parameters: Type.Object({ data: Type.Array(Type.Number()) }),
  execute: async (toolCallId, args) => {
    const chartImage = await generateChartImage(args.data);
    return {
      content: [
        { type: 'text', text: `Generated chart with ${args.data.length} data points` },
        { type: 'image', data: chartImage.toString('base64'), mimeType: 'image/png' }
      ]
    };
  }
};
```

仍然缺少的是工具结果流式输出。设想一个 bash 工具，你想在 ANSI 序列到达时就把它们显示出来。目前做不到，但这是一个简单的修复，最终会进入这个包。

工具调用流式输出期间的部分 JSON 解析对良好的用户体验至关重要。当 LLM 流式输出工具调用参数时，pi-ai 会逐步解析它们，这样你就可以在调用完成前在 UI 中显示部分结果。例如，当智能体重写文件时，你可以显示一个正在流式写入的 diff。

### 最小的智能体脚手架
最后，pi-ai 提供了一个[智能体循环](https://github.com/badlogic/pi-mono/blob/main/packages/ai/src/agent/agent-loop.ts)，负责完整的编排：处理用户消息、执行工具调用、把结果回传给 LLM，并重复直到模型产出不带工具调用的回复。该循环还支持通过回调进行消息排队：每一轮之后，它会询问排队的消息，并在下一条助手回复之前把它们注入。循环为所有事情发出事件，便于构建响应式 UI。

智能体循环不允许你指定最大步数，或其他统一 LLM API 中常见的调节项。我从未找到这么做的用例，那为什么要加？循环就一直循环，直到智能体说它完成了。不过，在循环之上，[pi-agent-core](https://github.com/badlogic/pi-mono/tree/main/packages/agent) 提供了一个 `Agent` 类，带有真正有用的东西：状态管理、简化的事件订阅、两种模式的消息排队（一次一条或一次全部）、附件处理（图像、文档），以及一个传输抽象，让你可以直接运行智能体，或通过代理运行。

我对 pi-ai 满意吗？大部分满意。像任何统一 API 一样，由于抽象泄漏，它永远不可能完美。但它已被用于七个不同的生产项目，为我服务得非常好。

为什么构建这个而不是用 Vercel AI SDK？[Armin 的博客文章](https://lucumr.pocoo.org/2025/11/21/agents-are-hard/)与我的经验相呼应。直接建立在提供商 SDK 之上给了我完全的控制，让我能完全按自己的想法设计 API，且表面积小得多。Armin 的博客对自建的理由有更深入的论述。去读那篇。

## pi-tui
我在 DOS 时代长大，所以终端用户界面是我从小熟悉的东西。从 Doom 那些花哨的安装程序到 Borland 的产品，TUI 一直陪伴我到 90 年代末。天哪，当我最终换到 GUI 操作系统时，我真是他妈的开心。虽然 TUI 大多可移植、容易流式传输，但它们在信息密度上很糟。话虽如此，我认为从终端用户界面开始做 pi 最合理。以后我觉得需要 GUI 时，可以再给它套一个。

那为什么自己写 TUI 框架？我研究过 [Ink](https://github.com/vadimdemedes/ink)、[Blessed](https://github.com/chjj/blessed)、[OpenTUI](https://github.com/sst/opentui) 等替代方案。我相信它们各自都不错，但我绝对不想像写 React 应用那样写自己的 TUI。Blessed 似乎基本没人维护，而 OpenTUI 明确尚未生产可用。另外，在 Node.js 之上写自己的 TUI 框架看起来是个有趣的小挑战。

### 两种 TUI
写终端用户界面本身并不是什么高深的事。你只需要选择自己的毒药。基本上有两种做法。一种是接管终端视口（你能实际看到的终端内容部分），把它当作像素缓冲区。不是像素，而是单元格，里面包含带背景色、前景色以及斜体、粗体等样式的字符。我把这些称为全屏 TUI。Amp 和 opencode 用这种方法。

缺点是你会失去回滚缓冲区（scrollback buffer），这意味着你必须实现自定义搜索。你也会失去滚动，这意味着你必须在视口内自己模拟滚动。虽然这实现起来不难，但意味着你必须重新实现终端模拟器已经提供的所有功能。在这类 TUI 中，鼠标滚动尤其总让人感觉有点不对劲。

第二种做法就是像任何 CLI 程序那样向终端写入，把内容追加到回滚缓冲区，只在偶尔把「渲染光标」在可见视口内往上移一点，重绘动画 spinner 或文本编辑框之类的东西。事情并不完全那么简单，但你懂这个意思。Claude Code、Codex 和 Droid 就是这么做的。

编程智能体有一个很好的性质：它们基本上就是一个聊天界面。用户写提示词，随后是智能体的回复、工具调用及其结果。一切都是漂亮的线性结构，这很适合与「原生」终端模拟器配合。你可以使用所有内置功能，比如自然滚动和回滚缓冲区内的搜索。这在一定程度上也限制了你的 TUI 能做什么，而我觉得这很有魅力，因为约束造就极简的程序，只做该做的事，没有多余的装饰。这就是我为 pi-tui 选择的方向。

### 保留模式 UI
如果你做过 GUI 编程，可能听说过保留模式（retained mode）与立即模式（immediate mode）。在保留模式 UI 中，你构建一棵跨帧持久的组件树。每个组件知道如何渲染自己，并可在没有变化时缓存输出。在立即模式 UI 中，你每一帧都从头重绘所有内容（不过在实践中，立即模式 UI 也会做缓存，否则会崩掉）。

pi-tui 使用简单的保留模式方法。一个 `Component` 就是一个对象，带有一个 `render(width)` 方法，返回字符串数组（水平适应视口的行，带用于颜色和样式的 ANSI 转义码），以及一个可选的 `handleInput(data)` 方法用于键盘输入。一个 `Container` 持有一组垂直排列的组件，并收集它们所有渲染后的行。`TUI` 类本身就是一个容器，负责编排一切。

当 TUI 需要更新屏幕时，它让每个组件渲染。组件可以缓存输出：一条已完全流式传输完毕的助手消息不需要每次都重新解析 markdown 并重新渲染 ANSI 序列。它只返回缓存的行。容器从所有子组件收集行。TUI 收集所有这些行，并与它为上一个组件树渲染过的行比较。它维护一个类似后台缓冲区（backbuffer）的东西，记住写进回滚缓冲区的内容。

然后它只重绘变化的部分，用的方法我称为差分渲染（differential rendering）。我很不擅长命名，这大概有正式名称。

### 差分渲染
这里有一个简化的演示，说明究竟重绘了什么。

算法很简单：

1. **首次渲染**：把所有行输出到终端
2. **宽度变化**：完全清屏并重新渲染所有内容（软换行会变化）
3. **常规更新**：找到与屏幕上内容不同的第一行，把光标移到那一行，从那里重新渲染到末尾

有一个问题：如果第一个变化的行在可见视口之上（用户向上滚动了），我们必须完全清屏并重新渲染。终端不允许你写入视口上方的回滚缓冲区。

为防止更新期间闪烁，pi-tui 把所有渲染包在同步输出转义序列（`CSI ?2026h` 和 `CSI ?2026l`）中。这告诉终端缓冲所有输出并原子地显示。大多数现代终端支持这一点。

它工作得如何，闪烁有多严重？在 Ghostty 或 iTerm2 这类能力足够的终端里，这工作得极好，你永远看不到闪烁。在 VS Code 内置终端这类不那么走运的终端实现中，你会看到一些闪烁，程度取决于一天中的时段、显示尺寸、窗口大小等等。考虑到我非常习惯 Claude Code，我没有再花时间优化这个。我对在 VS Code 中遇到的那点闪烁很满意。不然我反而不自在。而且它闪得比 Claude Code 还少。

这种方法有多浪费？我们存储了相当于整个回滚缓冲区的、先前渲染过的行，而且每次 TUI 被要求渲染自己时都重新渲染这些行。上面说的缓存缓解了这一点，所以重新渲染不是什么大问题。我们仍需要比较大量行。现实中，在不到 25 年的电脑上，这在性能和内存使用上都不是大问题（非常大的会话也就几百 KB）。感谢 V8。我换来的是一个极其简单的编程模型，让我可以快速迭代。

## pi-coding-agent
我不需要解释你应该期望一个编程智能体 harness 具备哪些功能。pi 带上了你从其他工具那里习惯的多数便利功能：

- 运行于 Windows、Linux 和 macOS（或任何有 Node.js 运行时和终端的系统）
- 多提供商支持，可在会话中途切换模型
- 会话管理，支持 continue、resume 和分支
- 项目上下文文件（AGENTS.md），从全局到项目特定分层加载
- 常用操作的斜杠命令
- 自定义斜杠命令，作为支持参数的 markdown 模板
- 对 Claude Pro/Max 订阅的 OAuth 认证
- 通过 JSON 自定义模型和提供商配置
- 可自定义主题，支持实时重载
- 编辑器，支持模糊文件搜索、路径补全、拖放和多行粘贴
- 智能体工作时排队消息
- 对支持视觉的模型支持图像
- 会话的 HTML 导出
- 通过 JSON 流和 RPC 模式进行无头运行
- 完整的成本与 token 追踪

如果你想看完整清单，读 [README](https://github.com/badlogic/pi-mono/blob/main/packages/coding-agent/README.md)。更有意思的是 pi 在理念和实现上与其他 harness 的差异之处。

### 极简系统提示词
系统提示词如下：

```
You are an expert coding assistant. You help users with coding tasks by reading files, executing commands, editing code, and writing new files.

Available tools:
- read: Read file contents
- bash: Execute bash commands
- edit: Make surgical edits to files
- write: Create or overwrite files

Guidelines:
- Use bash for file operations like ls, grep, find
- Use read to examine files before editing
- Use edit for precise changes (old text must match exactly)
- Use write only for new files or complete rewrites
- When summarizing your actions, output plain text directly - do NOT use cat or bash to display what you did
- Be concise in your responses
- Show file paths clearly when working with files

Documentation:
- Your own documentation (including custom model setup and theme creation) is at: /path/to/README.md
- Read it when users ask about features, configuration, or setup, and especially if the user asks you to add a custom model or provider, or create a custom theme.
```

就这样。唯一在底部注入的是你的 AGENTS.md 文件。既有适用于你所有会话的全局版本，也有存放在项目目录中的项目特定版本。你可以在这里按喜好定制 pi。如果你愿意，甚至可以替换整个系统提示词。对比一下，例如 [Claude Code 的系统提示词](https://cchistory.mariozechner.at)、[Codex 的系统提示词](https://github.com/openai/codex/blob/main/codex-rs/core/prompt.md)，或 [opencode 的按模型区分的提示词](https://github.com/sst/opencode/tree/dev/packages/opencode/src/session/prompt)（其中 Claude 那份是他们抄来的 [Claude Code 原始提示词](https://github.com/sst/opencode/blob/dev/packages/opencode/src/session/prompt/anthropic-20250930.txt)的[删减版](https://github.com/sst/opencode/blob/dev/packages/opencode/src/session/prompt/anthropic.txt)）。

你可能会觉得这很疯狂。很可能，这些模型在其原生编程 harness 上受过一些训练。所以使用原生系统提示词，或像 opencode 那样接近它的东西，会是最理想的。但事实证明，所有前沿模型都被 RL 训练了个透，它们天生就理解什么是编程智能体。似乎并不需要 10,000 tokens 的系统提示词，我们稍后会在基准测试部分看到，这也是我过去几周只用 pi 的轶事性发现。Amp 虽然抄了原生系统提示词的一些部分，但用自己的提示词也做得挺好。

### 极简工具集
工具定义如下：

```
read
  Read the contents of a file. Supports text files and images (jpg, png,
  gif, webp). Images are sent as attachments. For text files, defaults to
  first 2000 lines. Use offset/limit for large files.
  - path: Path to the file to read (relative or absolute)
  - offset: Line number to start reading from (1-indexed)
  - limit: Maximum number of lines to read

write
  Write content to a file. Creates the file if it doesn't exist, overwrites
  if it does. Automatically creates parent directories.
  - path: Path to the file to write (relative or absolute)
  - content: Content to write to the file

edit
  Edit a file by replacing exact text. The oldText must match exactly
  (including whitespace). Use this for precise, surgical edits.
  - path: Path to the file to edit (relative or absolute)
  - oldText: Exact text to find and replace (must match exactly)
  - newText: New text to replace the old text with

bash
  Execute a bash command in the current working directory. Returns stdout
  and stderr. Optionally provide a timeout in seconds.
  - command: Bash command to execute
  - timeout: Timeout in seconds (optional, no default timeout)
```

如果你想把智能体限制在不能修改文件或运行任意命令，还有一些额外的只读工具（grep、find、ls）。默认这些是禁用的，所以智能体只得到上面四个工具。

事实证明，这四个工具就是做一个有效编程智能体所需的全部。模型知道如何使用 bash，并且已经在输入 schema 相似的 read、write 和 edit 工具上受过训练。对比一下 [Claude Code 的工具定义](https://cchistory.mariozechner.at)或 [opencode 的工具定义](https://github.com/sst/opencode/tree/dev/packages/opencode/src/tool)（它们显然源自 Claude Code，相同的结构、相同的示例、相同的 git 提交流程）。值得注意的是，[Codex 的工具定义](https://github.com/openai/codex/blob/main/codex-rs/core/src/tools/spec.rs)与 pi 的一样极简。

pi 的系统提示词和工具定义加在一起不到 1000 tokens。

### 默认 YOLO
pi 以完全的 YOLO 模式运行，并假设你知道自己在做什么。它对你的文件系统有不受限制的访问，可以执行任何命令，没有权限检查或安全护栏。文件操作或命令没有权限提示。没有[由 Haiku 对 bash 命令做恶意内容预检查](https://mariozechner.at/posts/2025-08-03-cchistory/#haiku-this-haiku-that)。完整的文件系统访问。可以以你的用户权限执行任何命令。

如果你看看其他编程智能体的安全措施，它们大多是安全表演（security theater）。一旦你的智能体能够写代码并运行代码，基本就游戏结束了。你唯一能防止数据外泄的办法，是切断智能体运行所用执行环境的所有网络访问，而这会让智能体基本无用。另一种选择是域名允许列表，但这也能通过其他手段绕过。

Simon Willison 就这个问题[写了很多](https://simonwillison.net/2023/Apr/25/dual-llm-pattern/)。他的「双 LLM」（dual LLM）模式试图解决混淆代理攻击（confused deputy attacks）和数据外泄，但连他也承认「这个方案相当糟糕」，并引入了巨大的实现复杂度。核心问题依然存在：如果 LLM 能访问可以读取私有数据并发起网络请求的工具，你就是在和攻击向量打地鼠。

既然我们无法解决这三种能力（读取数据、执行代码、网络访问）的三角难题，pi 干脆认了。反正大家都在跑 YOLO 模式才能做出任何有成效的工作，那为什么不把它设为默认且唯一的选择？

默认情况下，pi 没有网页搜索或抓取工具。不过，它可以用 `curl` 或从磁盘读取文件，这两者都为提示词注入攻击提供了充足的表面。文件或命令输出中的恶意内容可以影响行为。如果你对完全访问感到不安，请在容器中运行 pi，或者如果你需要（虚假的）护栏，就换一个工具。

### 不内置 to-do
pi 不支持也不会支持内置 to-do。依我的经验，to-do 列表通常让模型更困惑，而不是更有帮助。它们增加了模型必须追踪和更新的状态，从而带来更多出错的机会。

如果你需要任务追踪，就把它做成外部有状态的，写入一个文件：

```
# TODO.md

- [x] Implement user authentication
- [x] Add database migrations
- [ ] Write API documentation
- [ ] Add rate limiting
```

智能体可以按需读取和更新这个文件。用复选框记录哪些已完成、哪些还剩下。简单、可见、在你掌控之中。

### 没有计划模式
pi 没有也不会有内置的计划模式。让智能体和你一起把问题想透，而不修改文件或执行命令，通常就足够了。

如果你需要跨会话的持久计划，把它写到文件里：

```
# PLAN.md

## Goal
Refactor authentication system to support OAuth

## Approach
1. Research OAuth 2.0 flows
2. Design token storage schema
3. Implement authorization server endpoints
4. Update client-side login flow
5. Add tests

## Current Step
Working on step 3 - authorization endpoints
```

智能体可以在工作时读取、更新和引用这个计划。与只存在于会话中的临时计划模式不同，基于文件的计划可以跨会话共享，还可以随你的代码一起做版本管理。

有趣的是，Claude Code 现在有一个[计划模式](https://code.claude.com/docs/en/common-workflows#use-plan-mode-for-safe-code-analysis)，本质上就是只读分析，最终会往磁盘写一个 markdown 文件。而且你基本上没法在不批准一大堆命令调用的情况下使用计划模式，因为不批准的话，计划基本不可能进行。

与 pi 的不同之处在于，我对一切都有完整的可观测性。我能看到智能体实际查看了哪些来源，又完全漏掉了哪些。在 Claude Code 中，负责编排的 Claude 实例通常会生成一个子智能体，而你对那个子智能体做了什么毫无可见性。我可以立刻看到那个 markdown 文件。我可以和智能体协作编辑它。简而言之，我需要计划过程的可观测性，而 Claude Code 的计划模式给不了我。

如果你必须在计划期间限制智能体，可以通过 CLI 指定它能访问哪些工具：

```
pi --tools read,grep,find,ls
```

这给你一个用于探索和计划的只读模式，智能体既不修改任何东西，也不能运行 bash 命令。不过你不会对此满意的。

### 不支持 MCP
pi 不支持也不会有 MCP 支持。我[就此写过很多](https://mariozechner.at/posts/2025-11-02-what-if-you-dont-need-mcp/)，但简而言之（TL;DR）：对大多数用例来说 MCP 服务器是过度设计，而且它们带来显著的上下文开销。

像 Playwright MCP（21 个工具，13.7k tokens）或 Chrome DevTools MCP（26 个工具，18k tokens）这样的流行 MCP 服务器，会在每个会话把它们的全部工具描述倒进你的上下文。那是在你还没开始工作之前，就占掉上下文窗口的 7-9%。其中许多工具你在某个会话里永远不会用到。

替代方案很简单：构建带 README 文件的 CLI 工具。智能体在需要该工具时读 README，只在必要时付出 token 成本（渐进式披露），并可以用 bash 调用该工具。这种方法可组合（管道输出、串联命令）、易于扩展（再加一个脚本即可）、且节省 token。

下面是我如何给 pi 添加网页搜索：

[
](media/websearch.mp4)

我在 [github.com/badlogic/agent-tools](https://github.com/badlogic/agent-tools) 维护一组这样的工具。每个工具都是一个简单的 CLI，附带一份智能体按需阅读的 README。

如果你绝对必须使用 MCP 服务器，可以看看 [Peter Steinberger 的](https://x.com/steipete) [mcporter](https://github.com/steipete/mcporter) 工具，它把 MCP 服务器包装成 CLI 工具。

### 不支持后台 bash
pi 的 bash 工具同步运行命令。没有内置方式在命令仍在运行时启动开发服务器、在后台跑测试，或与 REPL 交互。

这是有意为之。后台进程管理会增加复杂度：你需要进程追踪、输出缓冲、退出时清理，以及向运行中的进程发送输入的方式。Claude Code 用它的后台 bash 功能处理了其中一部分，但可观测性很差（这是 Claude Code 的常见主题），而且迫使智能体在没有提供查询工具的情况下追踪运行中的实例。在较早的 Claude Code 版本中，智能体在上下文压缩后忘记了自己所有的后台进程，也没有办法查询它们，所以你只能手动杀掉。这个问题后来已修复。

改用 [tmux](https://github.com/tmux/tmux)。下面是 pi 在 LLDB 中调试一个崩溃的 C 程序：

[
](media/tmux.mp4)

这样的可观测性如何？同样的方法适用于长时间运行的开发服务器、监视日志输出以及类似用例。如果你愿意，还可以通过 tmux 跳进上面那个 LLDB 会话，和智能体一起调试。tmux 还给你一个 CLI 参数来列出所有活动会话。多好。

完全不需要后台 bash。Claude Code 也可以用 tmux，你知道的。Bash 就是你需要的一切。

### 没有子智能体
pi 没有专门的子智能体工具。当 Claude Code 需要做复杂的事情时，它常常生成一个子智能体来处理任务的一部分。你对那个子智能体做了什么毫无可见性。那是黑箱中的黑箱。智能体之间的上下文传递也很差。负责编排的智能体决定传给子智能体什么初始上下文，而你通常对此几乎没有控制。如果子智能体犯了错，调试很痛苦，因为你看不到完整对话。

如果你需要 pi 生成自己，只要让它通过 bash 运行自己。你甚至可以让它在 tmux 会话里生成自己，以获得完整的可观测性，并能直接与那个子智能体交互。

![](images/img-02-cc737c.jpg)

但更重要的是：修正你的工作流，至少是那些完全围绕上下文收集的工作流。人们在一个会话里使用子智能体，以为在节省上下文空间，这确实如此。但这是看待子智能体的错误方式。在会话中途用子智能体收集上下文，说明你没有提前规划。如果你需要收集上下文，先在一个自己的会话里做这件事。产出一份工件（artifact），之后你可以在新会话里用它给智能体提供所需的全部上下文，而不用把工具输出污染它的上下文窗口。那份工件对下一个功能也可能有用，而且你能获得完整的可观测性和可引导性，这在上下文收集期间很重要。

因为尽管流行看法不同，模型仍然不擅长找出实现新功能或修复 bug 所需的全部上下文。我把这归因于模型被训练成只读文件的一部分而不是整个文件，所以它们不愿读全部内容。这意味着它们会漏掉重要上下文，看不到正确完成任务所需的东西。

看看 [pi-mono 的 issue 跟踪器](https://github.com/badlogic/pi-mono/issues)和那些 pull request。许多被关闭或修改，因为智能体无法完全把握需要什么。这不是贡献者的错，我真心感谢他们，因为即使不完整的 PR 也能帮我推进得更快。这只是说明我们太信任自己的智能体了。

我并不是完全否定子智能体。有合理的用例。我最常用的是代码审查：我告诉 pi 用一个代码审查提示词生成自己（通过自定义斜杠命令），然后拿到输出。

```
---
description: Run a code review sub-agent
---
Spawn yourself as a sub-agent via bash to do a code review: $@

Use `pi --print` with appropriate arguments. If the user specifies a model,
use `--provider` and `--model` accordingly.

Pass a prompt to the sub-agent asking it to review the code for:
- Bugs and logic errors
- Security issues
- Error handling gaps

Do not read the code yourself. Let the sub-agent do that.

Report the sub-agent's findings.
```

下面是我如何用它审查 GitHub 上的一个 pull request：

[
](media/subagent.mp4)

用一个简单的提示词，我就能选择要审查什么具体的东西、用哪个模型。如果愿意，我甚至可以设置思考级别。我也可以把完整的审查会话保存到文件，然后如果需要，在另一个 pi 会话里打开它。或者我可以说这是一个临时会话，不应保存到磁盘。所有这些都被转换成一个提示词，主智能体读取它，并据此通过 bash 再次执行自己。虽然我对子智能体的内部运作没有完整的可观测性，但我对它的输出有完整的可观测性。其他 harness 并不能真正提供这一点，我觉得这说不通。

当然，这有点像一个模拟的用例。现实中，我会直接开一个新的 pi 会话，让它审查这个 pull request，可能在本地把它拉到一个分支上。看到它的初步审查后，我给出自己的审查，然后我们一起改进直到它足够好。这就是我用来避免合并垃圾代码的工作流。

在我看来，生成多个子智能体并行实现不同功能是一种反模式，而且行不通，除非你不在乎你的代码库退化成一堆垃圾。

## 基准测试
我做了很多宏大的断言，但我有数字证据表明上面那些反直觉的说法真的成立吗？我有亲身经验，但那很难在一篇博客文章里传达，你只能相信我。所以我为 pi 做了一次 [Terminal-Bench 2.0](https://github.com/laude-institute/terminal-bench) 测试运行，使用 Claude Opus 4.5，让它在基准上与 Codex、Cursor、Windsurf 以及其他编程 harness 及其各自的原生模型竞争。显然，我们都知道基准测试不能代表真实世界的表现，但这是我所能提供的最好的东西，用来证明我说的话并非全是胡扯。

我完成了一次完整运行，每个任务五次试验，这使得结果有资格提交到排行榜。我还开始了第二次运行，只在 CET 时段运行，因为我发现一旦 PST 时段上线，错误率（以及随之而来的基准结果）会变差。第一次运行的结果如下：

![](images/img-03-e7dd1a.png)

以下是截至 2025 年 12 月 2 日 pi 在当前排行榜上的位置：

![](images/img-04-0976ad.jpg)

下面是我提交给 Terminal-Bench 团队、用于纳入排行榜的 [results.json](https://gist.github.com/badlogic/f45e8f6e481e5ab7d3a50659da84edaa) 文件。如果你想复现结果，pi 的基准运行器可以在[这个仓库](https://github.com/badlogic/pi-terminal-bench)中找到。我建议你用你的 Claude 套餐，而不是按量付费。

最后，稍微看一眼只在 CET 时段运行的那次：

![](images/img-05-531c9a.png)

那次还需要一天左右才能完成。完成后我会更新这篇博客文章。

另外注意 [Terminus 2](https://github.com/laude-institute/terminal-bench/tree/main/terminal_bench/agents/terminus_2) 在排行榜上的排名。Terminus 2 是 Terminal-Bench 团队自己的极简智能体，它只给模型一个 tmux 会话。模型把命令作为文本发给 tmux，并自己解析终端输出。没有花哨的工具，没有文件操作，只有原始的终端交互。而它与拥有更复杂工具、能配合多种模型的智能体不相上下。这进一步证明极简方法同样可以做得很好。

## 总结
基准测试结果很搞笑，但真正的证明在于结果（the proof is in the pudding）。而我的结果，就是我的日常工作，pi 在其中表现得令人钦佩。Twitter 上满是上下文工程的文章和博客，但我觉得我们目前拥有的 harness 没有哪个真正让你能做上下文工程。pi 是我尝试为自己构建一个尽可能由我掌控的工具。

我对 pi 的现状相当满意。还有几个我想加的功能，比如[压缩](https://github.com/badlogic/pi-mono/issues/92)或[工具结果流式输出](https://github.com/badlogic/pi-mono/issues/44)，但我不认为我个人还需要更多。缺少压缩对我个人来说一直不是问题。不知为何，我能把我和智能体之间[数百次往来](media/long-session.html)塞进一个会话，而用 Claude Code 不压缩就做不到。

话虽如此，我欢迎贡献。但和我所有的开源项目一样，我倾向于独裁。这是我在规模更大的项目上多年来艰难学到的教训。如果我关闭了你发来的 issue 或 PR，希望你不要介意。我也会尽力给你理由。我只想保持专注和可维护。如果 pi 不符合你的需求，我恳请你 fork 它。我是认真的。如果你做出了更符合我需求的东西，我会很乐意加入你的努力。

我认为上面的一些经验也能迁移到其他 harness。告诉我你那边进行得如何。
