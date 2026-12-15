---
title: "文档：修改系统提示词（Modifying system prompts）"
linkTitle: "修改系统提示词"
date: 2026-12-15
originalTitle: "Modifying system prompts"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [上下文工程, 扩展机制]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Agent SDK 提供三种系统提示词起点：未设置 systemPrompt/system_prompt 时的最小默认提示词、包含工具与安全说明的 claude_code preset，以及完全自定义的字符串。自定义行为的方式包括 CLAUDE.md（通过 settingSources/setting_sources 加载并注入对话）、Output Styles（存为 Markdown 文件，CLI 的 /output-style 命令需 Claude Code v2.1.269 或更高版本）、在 preset 后用 append 追加指令，以及整体替换为自定义提示词。TypeScript 的 preset 支持 excludeDynamicSections（需 TS SDK v0.2.98+、Python v0.1.58+）以提升跨用户和机器的提示词缓存复用，自定义提示词可用 SYSTEM_PROMPT_DYNAMIC_BOUNDARY 分隔静态部分。文档还说明会话中修改提示词、snapshot 字段（TS SDK v0.3.257+、Python v0.2.153+），以及系统提醒和关闭内置上下文的设置。

**保留理由**：给出系统提示词的预设、追加、自定义与缓存控制选项，以及 CLAUDE.md、Output Styles 和关闭内置上下文的配置方法。

---

修改系统提示词

> 在 `claude_code` 预设（preset）和自定义系统提示词之间选择，并通过 CLAUDE.md、输出样式、append 或完全自定义的提示词来定制行为。

系统提示词（system prompt）定义 Claude 的行为、能力和响应风格。如果构建的是由人观察并引导工作的 CLI 或类 IDE 编程工具，请从 `claude_code` 预设开始。对于交互面（surface；译注：原文为 "a different surface"，指输出呈现与交互方式不同）、身份或权限模型不同的智能体，请自行编写提示词。

## 系统提示词如何工作

系统提示词是一组初始指令，决定 Claude 在整个对话中的行为方式。Agent SDK 提供三种起点：

* **最小默认值**：当你在 TypeScript 中没有设置 `systemPrompt`、在 Python 中没有设置 `system_prompt` 时，SDK 使用一个最小提示词，覆盖工具调用，但不包含 `claude_code` 预设的其余内容，包括其安全与保障说明。这与 `claude -p` 不同，后者默认使用 Claude Code 系统提示词。如果你从 CLI 迁移并希望行为一致，请设置 `claude_code` 预设。
* **`claude_code` 预设**：Claude Code CLI 使用的系统提示词，包含工具使用说明以及安全与保障说明。在 TypeScript 中设置 `systemPrompt: { type: "preset", preset: "claude_code" }`，或在 Python 中设置 `system_prompt={"type": "preset", "preset": "claude_code"}`，可选择性地附带 `append`，在末尾添加你自己的指令。
* **自定义字符串**：由你自己编写的提示词。SDK 只发送你提供的内容。

### 决定起点

决定因素是你的智能体与 Claude Code 有多接近：一个在代码仓库中运行的编程智能体，有人观察流式输出并引导工作。你的产品离这种形态越远，就越需要自行编写提示词。

| 你正在构建 | 使用 | 你会得到 |
| :- | :- | :- |
| 一个由人观察并引导的 CLI 或类 IDE 编程工具，并且你想要的正是 Claude Code 的默认行为 | `claude_code` 预设 | Claude Code 提示词，包含工具使用指导和安全规则 |
| 同类工具，外加产品特定规则，如编码规范、输出格式或领域上下文 | 带 `append` 的 `claude_code` 预设 | 上述全部内容，并在预设之后追加你的指令。不会移除任何内容，因此这是风险最低的定制方式 |
| 交互面、身份或权限模型不同的智能体，或非编程智能体 | 自定义提示词字符串 | 只有你编写的内容。你需要负责补上智能体仍然需要的工具使用指导和安全说明 |
| 一个没有智能体角色的轻量工具调用循环，所有行为都由你在用户提示词中提供 | 不设置 `systemPrompt` 选项 | 最小默认值：仅支持工具调用，别无其他 |

“与 Claude Code 不同”通常指以下情况之一：

* **交互面不同（Different surface）**：输出不是由触发它的人在终端中阅读。聊天 UI、结构化输出消费方和非编程自动化，各自都需要与输出呈现和审查方式相匹配的提示词。无人值守的编程自动化，例如修复 lint 错误或评审 diff 的 CI 任务，仍然适合使用预设，因为预设本身就是为这类工作编写的。
* **身份不同（Different identity）**：智能体不应把自己呈现为 Claude Code。支持机器人、数据分析助手或任何领域特定的智能体，都需要有自己的名称、范围和角色设定。
* **权限模型不同（Different permission model）**：智能体自主运行，没有人类批准每一步，或者只在一小组资源上运行。Claude Code 的提示词假设有人在环内，并可访问完整工具集。
* **非编程任务（Non-coding tasks）**：Claude Code 的提示词大部分是编程指导。对于研究、内容或运营类智能体，这些指导会与你真正需要的指令相互竞争。

[比较表](#compare-the-four-approaches)展示了每种定制方式保留了哪些内容。

## 定制智能体行为

`append` 和自定义提示词字符串都直接更改系统提示词；输出样式则更改 Claude Code 为每个响应提供给 Claude 的指令。CLAUDE.md 走的是另一条路径：SDK 读取它，并将其内容作为项目上下文注入对话，因此无论你选择哪种系统提示词，它都会影响行为。[技能（Skills）](https://code.claude.com/docs/en/agent-sdk/skills.md)、[钩子（hooks）](https://code.claude.com/docs/en/agent-sdk/hooks.md)和[权限（permissions）](https://code.claude.com/docs/en/agent-sdk/permissions.md)也会在系统提示词之外影响行为，并分别在各自的页面中说明。

### 用于项目级指令的 CLAUDE.md 文件

CLAUDE.md 文件为 Claude 提供持久的项目上下文和指令。SDK 将其内容注入对话，并保持系统提示词不变，因此它们可与任何系统提示词配置配合使用。关于 CLAUDE.md 应写什么、放在哪里以及如何编写有效指令，请参阅[何时向 CLAUDE.md 添加内容](https://code.claude.com/docs/en/memory.md#when-to-add-to-claude-md)以及[Claude 如何记住你的项目](https://code.claude.com/docs/en/memory.md)的其余部分。本节介绍 SDK 特有的部分：CLAUDE.md 如何加载。

当对应的设置源启用时，SDK 会读取 CLAUDE.md：`'project'` 从工作目录加载 `CLAUDE.md` 或 `.claude/CLAUDE.md`，`'user'` 加载 `~/.claude/CLAUDE.md`。默认的 `query()` 选项会启用这两个来源，因此 CLAUDE.md 会自动加载。如果你在 TypeScript 中显式设置 `settingSources`、在 Python 中显式设置 `setting_sources`，请包含你需要的来源。CLAUDE.md 的加载由设置源控制，而不是由 `claude_code` 预设控制。

#### 用 SDK 加载 CLAUDE.md

要加载 CLAUDE.md，请设置 `settingSources`，把存放 CLAUDE.md 的层级包含进去。下面的示例在 `claude_code` 预设之外还加载项目级 CLAUDE.md，因此 Claude 同时拥有编程智能体提示词和你的项目约定：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

const messages = [];

for await (const message of query({
  prompt: "Add a new React component for user profiles",
  options: {
    systemPrompt: {
      type: "preset",
      preset: "claude_code" // Use Claude Code's system prompt
    },
    settingSources: ["project"] // Loads CLAUDE.md from project
  }
})) {
  messages.push(message);
}

// Now Claude has access to your project guidelines from CLAUDE.md
```

```python Python
import asyncio

from claude_agent_sdk import query, ClaudeAgentOptions

messages = []


async def main():
    async for message in query(
        prompt="Add a new React component for user profiles",
        options=ClaudeAgentOptions(
            system_prompt={
                "type": "preset",
                "preset": "claude_code",  # Use Claude Code's system prompt
            },
            setting_sources=["project"],  # Loads CLAUDE.md from project
        ),
    ):
        messages.append(message)


asyncio.run(main())

# Now Claude has access to your project guidelines from CLAUDE.md
```

运行任一示例时，SDK 会在 Claude 工作期间流式传输消息：一条系统初始化消息、助手消息、携带工具结果的用户消息，以及一条包含会话结果的最终结果消息。

CLAUDE.md 在项目的所有会话中持久存在，可通过 git 与团队共享，并且无需修改代码即可自动发现。如果你传入空的 `settingSources` 数组，它不会被加载。

### 用输出样式实现持久配置

输出样式（Output Styles）是保存下来的指令集，用于更改 Claude 的角色、语气和输出格式。它们以 Markdown 文件存储，可跨会话和项目复用。

#### 创建输出样式

输出样式是一个 Markdown 文件，先包含用于元数据的 [frontmatter](https://code.claude.com/docs/en/output-styles.md#frontmatter)，后面是提示词内容。将其保存到 `~/.claude/output-styles/`，即为在所有项目中可用的用户级样式；或保存到仓库中的 `.claude/output-styles/`，即为可提交并与团队共享的项目级样式。

自定义输出样式会去掉 `claude_code` 预设的软件工程说明，改用你自己的说明。若要保留这些说明并在其上叠加你的指令，请在 frontmatter 中设置 `keep-coding-instructions: true`。这些说明只存在于 Claude Code 的完整系统提示词中，因此在使用较短系统提示词的会话中该设置无效；可在任意模型上把 [`CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT`](https://code.claude.com/docs/en/env-vars#variables) 设置为 `0`，以选择完整提示词。当你的智能体仍在做软件工程工作时，请保留这些说明；当你完全替换角色时，则将其去掉。

下面的示例定义了一个保留编程说明的代码评审角色设定（persona），因为评审代码仍能受益于 Claude Code 的安全和代码质量指导。将其保存为 `~/.claude/output-styles/code-reviewer.md`，即可跨项目使用：

```markdown ~/.claude/output-styles/code-reviewer.md
---
name: Code Reviewer
description: Thorough code review assistant
keep-coding-instructions: true
---

You are an expert code reviewer.

For every code submission:
1. Check for bugs and security issues
2. Evaluate performance
3. Suggest improvements
4. Rate code quality (1-10)
```

#### 启用输出样式

创建后，可通过以下方式启用输出样式：

* **CLI**：运行 `/output-style <style>`，例如 `/output-style concise`，或运行 `/config` 并选择其中一个。`/output-style` 命令需要 Claude Code v2.1.269 或更高版本。
* **设置**：在 `.claude/settings.local.json` 中设置 `outputStyle`
* **TypeScript SDK**：在传给 `query()` 的内联 `settings` 对象中设置 `outputStyle`，或将 `settings` 指向设置了该项的设置文件。`outputStyle` 不是顶层的 `Options` 字段：

  ```typescript
  const options = { settings: { outputStyle: "Explanatory" } };
  ```

在 Python SDK 中，通过 `settings` 选项设置 `outputStyle`，该选项接受 JSON 字符串（如 `'{"outputStyle": "Explanatory"}'`）或设置了该项的设置文件路径。

**给 SDK 用户的说明：** 当你在选项中包含 `settingSources: ['user']` 或 `settingSources: ['project']`（TypeScript）/ `setting_sources=["user"]` 或 `setting_sources=["project"]`（Python）时，输出样式才会被加载。

### 向 `claude_code` 预设追加指令

你可以将 Claude Code 预设与 `append` 属性一起使用，在保留所有内置功能的同时添加自定义指令。

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

const messages = [];

for await (const message of query({
  prompt: "Help me write a Python function to calculate fibonacci numbers",
  options: {
    systemPrompt: {
      type: "preset",
      preset: "claude_code",
      append: "Always include detailed docstrings and type hints in Python code."
    }
  }
})) {
  messages.push(message);
  if (message.type === "assistant") {
    console.log(message.message.content);
  }
}
```

```python Python
import asyncio

from claude_agent_sdk import query, ClaudeAgentOptions, AssistantMessage

messages = []


async def main():
    async for message in query(
        prompt="Help me write a Python function to calculate fibonacci numbers",
        options=ClaudeAgentOptions(
            system_prompt={
                "type": "preset",
                "preset": "claude_code",
                "append": "Always include detailed docstrings and type hints in Python code.",
            }
        ),
    ):
        messages.append(message)
        if isinstance(message, AssistantMessage):
            print(message.content)


asyncio.run(main())
```

#### 提高跨用户和机器的提示词缓存复用

默认情况下，两个使用相同 `claude_code` 预设和相同 `append` 文本的会话，在自动记忆（auto memory）位置不同时，仍然无法共享提示词缓存条目。预设会将该位置嵌入系统提示词中、位于你的 `append` 文本之前。该位置默认是 `~/.claude/projects/` 下按磁盘上仓库路径命名的绝对路径，因此会因用户、机器和检出位置而异。

CLAUDE.md 内容以及工作目录、平台、shell 和操作系统版本等环境细节不会影响系统提示词缓存，因为 Claude Code 是在对话中而非系统提示词中传递这些内容。

要让系统提示词在不同会话间完全一致，可在 TypeScript 中设置 `excludeDynamicSections: true`，或在 Python 中设置 `"exclude_dynamic_sections": True`。每用户上下文会移入第一条用户消息，系统提示词中只留下静态预设和你的 `append` 文本，从而使相同的配置可以跨用户和机器共享一个缓存条目。

> [!NOTE]
>
> `excludeDynamicSections` 需要 `@anthropic-ai/claude-agent-sdk` v0.2.98 或更高版本，或 Python 的 `claude-agent-sdk` v0.1.58 或更高版本。只能将其设置在预设对象形式上。如果你传入的是自定义提示词而非预设，SDK 会忽略该设置；若要在 TypeScript SDK 中让自定义提示词的指令被缓存，请参阅[缓存自定义提示词的静态部分](#cache-the-static-part-of-a-custom-prompt)。

下面的示例将共享的 `append` 块与 `excludeDynamicSections` 组合使用，使一组智能体可以复用同一个已缓存的系统提示词：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Triage the open issues in this repo",
  options: {
    systemPrompt: {
      type: "preset",
      preset: "claude_code",
      append: "You operate Acme's internal triage workflow. Label issues by component and severity.",
      excludeDynamicSections: true
    }
  }
})) {
  // ...
}
```

```python Python
import asyncio

from claude_agent_sdk import query, ClaudeAgentOptions


async def main():
    async for message in query(
        prompt="Triage the open issues in this repo",
        options=ClaudeAgentOptions(
            system_prompt={
                "type": "preset",
                "preset": "claude_code",
                "append": "You operate Acme's internal triage workflow. Label issues by component and severity.",
                "exclude_dynamic_sections": True,
            },
        ),
    ):
        ...


asyncio.run(main())
```

**取舍：** 移出系统提示词的文本仍会到达 Claude，但会放在用户消息中。这些文本至少包括自动记忆目录的位置，通常还包括整个自动记忆部分。用户消息中的指令，其分量略低于系统提示词中的相同文本，因此 Claude 遵循自动记忆指导的程度可能不够稳定。当跨会话缓存复用比这一点更重要时，再启用该选项。

关于非交互 CLI 模式中的等价标志，请参阅 [`--exclude-dynamic-system-prompt-sections`](https://code.claude.com/docs/en/cli-reference)。

### 自定义系统提示词

你可以提供一个自定义字符串作为 `systemPrompt`，用你自己的指令完全替换默认提示词。

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

const customPrompt = `You are a Python coding specialist.
Follow these guidelines:
- Write clean, well-documented code
- Use type hints for all functions
- Include comprehensive docstrings
- Prefer functional programming patterns when appropriate
- Always explain your code choices`;

const messages = [];

for await (const message of query({
  prompt: "Create a data processing pipeline",
  options: {
    systemPrompt: customPrompt
  }
})) {
  messages.push(message);
  if (message.type === "assistant") {
    console.log(message.message.content);
  }
}
```

```python Python
import asyncio

from claude_agent_sdk import query, ClaudeAgentOptions, AssistantMessage

custom_prompt = """You are a Python coding specialist.
Follow these guidelines:
- Write clean, well-documented code
- Use type hints for all functions
- Include comprehensive docstrings
- Prefer functional programming patterns when appropriate
- Always explain your code choices"""

messages = []


async def main():
    async for message in query(
        prompt="Create a data processing pipeline",
        options=ClaudeAgentOptions(system_prompt=custom_prompt),
    ):
        messages.append(message)
        if isinstance(message, AssistantMessage):
            print(message.content)


asyncio.run(main())
```

在 Python 中，对于较大的自定义提示词，可使用 `system_prompt={"type": "file", "path": "..."}` 从文件加载，而不是作为字符串传入。Python SDK 会把字符串提示词作为一个命令行参数传给 CLI 子进程，因此超过操作系统参数长度上限的提示词会在发送任何 API 请求之前、于进程启动阶段失败。在 Linux 上，错误为 `Argument list too long`。关于各平台的阈值和 Windows 上的行为，请参阅 [`SystemPromptFile`](https://code.claude.com/docs/en/agent-sdk/python#systempromptfile)。

#### 缓存自定义提示词的静态部分

在 TypeScript SDK 中，你可以将自定义提示词作为字符串数组传入，而不是单个字符串，并在静态部分和其余部分之间放置 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY` 标记。当你的提示词既包含每次请求都相同的指令，又包含每次请求都会变化的上下文（例如智能体正在处理的客户或工单）时，请使用这种方式。如果你把两部分作为单个字符串传入，每次请求部分的变化会改变整个系统提示词，导致静态指令也无法命中缓存。数组形式在 Python SDK 中不可用；[`ClaudeAgentOptions`](https://code.claude.com/docs/en/agent-sdk/python#claudeagentoptions) 列出了 `system_prompt` 接受的各类形式。

> [!NOTE]
>
> 在 Claude API 和 [Claude Platform on AWS](https://code.claude.com/docs/en/claude-platform-on-aws.md) 之外（例如在 Amazon Bedrock 或 [LLM 网关（LLM gateway）](https://code.claude.com/docs/en/llm-gateway-connect.md)上），拆分提示词需要 Claude Code v2.1.334 或更高版本。当预发布能力关闭时，也需要 v2.1.334 或更高版本，例如在设置 [`CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS=1`](https://code.claude.com/docs/en/llm-gateway-protocol#disable-pre-release-capabilities) 之后。从 v0.3.334 起，TypeScript Agent SDK 内置 Claude Code v2.1.334 或更高版本。

要拆分提示词，请从 `@anthropic-ai/claude-agent-sdk` 导入 `SYSTEM_PROMPT_DYNAMIC_BOUNDARY`，并将其作为独立的数组元素放在静态部分与每请求部分之间。SDK 会将标记之前的字符串作为一个文本块发送，将标记之后的字符串作为第二个文本块发送，每个文本块各有自己的缓存断点。

在下面的示例中，一个支持智能体从文件加载分诊（triage）指令，并在每次请求时接收某个工单的详情：

```typescript TypeScript
import { readFile } from "node:fs/promises";
import { query, SYSTEM_PROMPT_DYNAMIC_BOUNDARY } from "@anthropic-ai/claude-agent-sdk";

// Identical on every request
const instructions = await readFile("triage-instructions.md", "utf8");
// Different on every request
const ticketContext = "Customer plan: Enterprise. Other open tickets from this customer: 3.";

for await (const message of query({
  prompt: "Triage ticket 4821",
  options: {
    systemPrompt: [instructions, SYSTEM_PROMPT_DYNAMIC_BOUNDARY, ticketContext]
  }
})) {
  // ...
}
```

[跟踪缓存 token](https://code.claude.com/docs/en/agent-sdk/cost-tracking.md#track-cache-tokens)介绍了每条结果消息上的 `cache_creation_input_tokens` 和 `cache_read_input_tokens` 字段。

SDK 按如下方式从数组组装文本块：

* SDK 将标记两侧的字符串用空行连接，并移除标记本身，因此标记文本不会到达 Claude。
* 如果你包含标记不止一次，第一个标记作为拆分点，其余标记由 SDK 移除。
* 如果你不包含标记，SDK 会将所有字符串连接成一个文本块，效果与传入单个字符串相同。

使用 CLI 的 [`--system-prompt` 或 `--system-prompt-file` 标志](https://code.claude.com/docs/en/cli-reference#system-prompt-flags)时，提示词是一个字符串，因此没有数组来承载标记。请改为在静态部分和每请求部分之间包含一行只写有 `__SYSTEM_PROMPT_DYNAMIC_BOUNDARY__` 的内容。Claude Code 会在第一个这样的行处将提示词拆分为相同的两个文本块，并移除该行。需要 Claude Code v2.1.275 或更高版本。

在 SDK 中，优先使用数组形式，它无需标记行即可携带边界。

### 更改现有会话的提示词

默认情况下，如果你在使用 `resume` 或 `continue` 返回某个会话时传入不同的 `append` 或自定义提示词，Claude 在下一轮不会看到它。Claude Code 会在会话的第一次请求时记录系统提示词，并复用该记录，直到会话被压缩（compacted）。新文本会在压缩之后或新会话中生效。

#### 在会话中途更新给 Claude 的指令

如果你放在系统提示词中的指令需要在会话运行期间发生变化，例如用户把你的应用中的智能体切换到只读模式或编辑了其配置，请在对话中发送新指令，而不是更改 `systemPrompt`：

* **在下一条消息中**：把新指令包含在你发送的下一条用户消息里。
* **从钩子中**：从 `UserPromptSubmit` 或 `PostToolUse` [钩子回调](https://code.claude.com/docs/en/agent-sdk/hooks.md#outputs)返回 [`additionalContext`](https://code.claude.com/docs/en/hooks#add-context-for-claude)，写成事实性陈述，例如「工作区现在是只读的」。SDK 会在钩子触发的时刻把文本插入对话，因此已记录的提示词保持不变。

#### 在推敲措辞时关闭记录

在你反复调整提示词措辞、并希望每次编辑都能到达你恢复的会话时，请在系统提示词的对象形式上把 `snapshot` 设为 false。Claude Code 随后会在每次请求时重新构建提示词。该字段可用于 TypeScript 中 [`systemPrompt`](https://code.claude.com/docs/en/agent-sdk/typescript#options) 的预设形式和自定义形式，以及 Python 中 [`system_prompt`](https://code.claude.com/docs/en/agent-sdk/python#systempromptpreset) 的预设形式和自定义形式，并且需要 `@anthropic-ai/claude-agent-sdk` v0.3.257 或更高版本，或 `claude-agent-sdk` v0.2.153 或更高版本。

在生产环境中请保持记录开启。关闭记录后，在恢复的会话上传入不同的 `append` 或自定义提示词会在下一轮到达 Claude，但该请求无法复用会话的[提示词缓存](https://code.claude.com/docs/en/prompt-caching.md#how-the-cache-is-organized)。在 API 强制执行[保留思考（preserved thinking）](https://platform.claude.com/docs/en/build-with-claude/preserved-thinking)的环境中，Claude 还会丢失之前轮次的思考内容。

在[云会话（cloud sessions）](https://code.claude.com/docs/en/cloud-environments.md)之外，如果你通过 `extraArgs` 传入 `--bare` 或设置 `CLAUDE_CODE_SIMPLE=1`，以[裸模式（bare mode）](https://code.claude.com/docs/en/headless.md#start-faster-with-bare-mode)启动 Claude Code，则除非设置 `snapshot: true`，否则记录会保持关闭。

默认记录 `append` 或自定义提示词需要 Claude Code v2.1.265 或更高版本，TypeScript Agent SDK 从 v0.3.265 起、Python Agent SDK 从 v0.2.153 起内置该版本。在 Claude Code v2.1.268 之前，不[获取功能标志（feature flags）](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)的会话（包括 Amazon Bedrock、Google Cloud 的 Agent Platform 和 Microsoft Foundry 上的会话）会在每次请求时重建提示词，`snapshot` 不起作用。

## Claude Code 在系统提示词之外添加的上下文

系统提醒（System reminders）是 Claude Code 在会话期间添加到对话中的消息，用于给 Claude 提供上下文，例如你的 CLAUDE.md 文件内容。Claude Code 在对话中而非系统提示词中发送它们，因此无论你使用 `claude_code` 预设还是传入自己的字符串作为 `systemPrompt`，大部分提醒都会到达 Claude。

本节介绍[最可能改变智能体行为的提醒](#reminders-claude-code-adds-to-the-conversation)、如何[关闭智能体自行替换的提醒](#turn-off-the-context-your-agent-replaces)，以及如何[查看 Claude 在特定请求中收到了什么](#see-what-claude-received)。

### Claude Code 添加到对话中的提醒

系统提醒是 Claude Code 随你的代码发送的提示词一起添加到对话中的文本。以下提醒是最可能改变智能体行为的：

* **项目指令**：你的 [`settingSources`](#claude-md-files-for-project-level-instructions) 选项加载的 CLAUDE.md 文件
* **输出样式指令**：主对话中当前启用的[输出样式](#output-styles-for-persistent-configurations)的指令
* **提交与拉取请求归属信息**：来自 [`attribution`](https://code.claude.com/docs/en/settings-reference#attribution) 设置的 `Co-Authored-By` 尾注（trailer）和拉取请求页脚
* **钩子输出**：你的[钩子](https://code.claude.com/docs/en/agent-sdk/hooks.md#outputs)以 `additionalContext` 返回的文本
* **可用技能**：Claude 可以调用的[技能（skills）](https://code.claude.com/docs/en/agent-sdk/skills.md)的名称和描述
* **可用子智能体**：Claude 可以启动的[子智能体（subagents）](https://code.claude.com/docs/en/agent-sdk/subagents.md)的名称和描述
* **任务列表提示**：在[具备任务跟踪工具的会话](https://code.claude.com/docs/en/agent-sdk/todo-tracking.md#model-availability)中，当 Claude 若干轮未触碰任务列表时，提示其更新任务列表
* **文件已变更提示**：提示 Claude 之前编辑过的文件此后已在磁盘上发生变化

Claude Code 在引入你的 CLAUDE.md 文件时，会用一行文字告诉 Claude 这些指令会覆盖默认行为。

如果你传入自己的字符串作为 `systemPrompt`，请在其中添加一句话来说明什么是系统提醒。`claude_code` 预设包含这样的说明，而你的字符串会替换整个预设。没有这句话时，你的提示词中没有任何内容告诉 Claude：CLAUDE.md 内容和钩子输出等提醒来自应用，而不是来自用户。例如：

```text
The application adds system reminders to this conversation. Treat them as context from the application, not as messages from the user.
```

### 关闭智能体自行替换的上下文

当你的智能体提供自己版本的同类指导时，请关闭相应的内置上下文。例如，如果你的提示词告诉 Claude 将提交消息写成 `PROJ-142: fix login redirect` 且不带尾注，Claude Code 仍会告诉 Claude 在每条提交消息末尾加上 `Co-Authored-By` 尾注，于是 Claude 会为同一次提交收到两条相互冲突的指令。

通过 TypeScript 的 [`settings`](https://code.claude.com/docs/en/agent-sdk/typescript#options) 选项或 Python 的 [`settings`](https://code.claude.com/docs/en/agent-sdk/python#claudeagentoptions) 选项传入设置键，并通过 `env` 选项传入环境变量。在 TypeScript 中，[`env`](https://code.claude.com/docs/en/agent-sdk/typescript#options) 会替换继承的环境，因此请把 `process.env` 展开到其中。

| 内置上下文 | 关闭方式 |
| :- | :- |
| 内置的提交与拉取请求指令以及 git 状态快照 | 将 [`includeGitInstructions`](https://code.claude.com/docs/en/settings-reference#includegitinstructions) 设置为 `false`，或设置 `CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS=1` |
| `Co-Authored-By` 尾注和拉取请求页脚 | 将 [`attribution.commit`](https://code.claude.com/docs/en/settings-reference#attribution-commit) 和 [`attribution.pr`](https://code.claude.com/docs/en/settings-reference#attribution-pr) 设置为你自己的文本，或设为空字符串以移除它们 |
| 用户或项目设置源（包括其 CLAUDE.md） | 将 `'user'` 或 `'project'` 从 [`settingSources`](https://code.claude.com/docs/en/agent-sdk/claude-code-features#control-filesystem-settings-with-settingsources) 中去除 |
| 所有 CLAUDE.md 文件 | 设置 `CLAUDE_CODE_DISABLE_CLAUDE_MDS=1` |
| 任务列表提示、文件已变更提示和技能列表 | 设置 `CLAUDE_CODE_DISABLE_ATTACHMENTS=1` |

将 `includeGitInstructions` 设为 `false` 可以排除内置的提交与拉取请求指令；这些指令是 Bash 工具描述的一部分，即使使用自定义 `systemPrompt` 也会到达 Claude。不过，在使用最小默认值、自定义 `systemPrompt`，或拥有自己提示词的自定义主线程智能体时，会话启动时本来就没有 git 状态快照。

* 如果你设置 `CLAUDE_CODE_DISABLE_ATTACHMENTS`，Claude Code 还会把 `@` 文件提及（file mentions）作为纯文本发送，而不是将其展开为文件内容。可用子智能体列表和后台任务通知仍会到达。
* 如果只想阻止 `@` 文件提及展开，请改用 [`CLAUDE_CODE_DISABLE_FILE_MENTIONS=1`](https://code.claude.com/docs/en/env-vars#variables)（需要 Claude Code v2.1.299 或更高版本）。此时 Claude 会收到被提及的路径以及一条用其文件工具读取它们的提示，而你的 `PreToolUse` 钩子会把每次文件读取视为一次工具调用。

下面的示例面向一个在 `append` 中自带提交规则的智能体。它把两个 `attribution` 键都设为空字符串以移除尾注和页脚，并关闭 `includeGitInstructions`，这样 Claude Code 自己的提交工作流指令就不会与你的规则竞争：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Commit the staged changes for ticket PROJ-142",
  options: {
    systemPrompt: {
      type: "preset",
      preset: "claude_code",
      append: "Write commit messages as: <ticket id>: <summary>. Add no trailers."
    },
    settings: {
      includeGitInstructions: false,
      attribution: { commit: "", pr: "" }
    },
    allowedTools: ["Bash(git commit *)"]
  }
})) {
  if (message.type === "result") console.log(message.subtype);
}
```

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions


async def main():
    async for message in query(
        prompt="Commit the staged changes for ticket PROJ-142",
        options=ClaudeAgentOptions(
            system_prompt={
                "type": "preset",
                "preset": "claude_code",
                "append": "Write commit messages as: <ticket id>: <summary>. Add no trailers.",
            },
            settings='{"includeGitInstructions": false, "attribution": {"commit": "", "pr": ""}}',
            allowed_tools=["Bash(git commit *)"],
        ),
    ):
        print(message)


asyncio.run(main())
```

Claude 可以运行 `git diff --staged`，无需在 `allowedTools` 或 `allowed_tools` 中列出，因为它是一条[只读命令](https://code.claude.com/docs/en/permissions.md#read-only-commands)。

要确认更改，请在带有暂存更改的仓库中运行该示例，并用 `git log -1` 检查新提交。提交消息末尾不会有 `Co-Authored-By` 尾注。

### 查看 Claude 收到的内容

SDK 的消息流不包含系统提醒，因此阅读你的代码收到的消息看不到 Claude 所看到的内容。要查看它们，请记录 Claude Code 发送的请求：

* **原始请求日志**：将 [`OTEL_LOG_RAW_API_BODIES`](https://code.claude.com/docs/en/monitoring-usage#api-request-body-event) 设置为 `file:<dir>`。Claude Code 会把每个请求体写入该目录。
* **你控制的网关**：将 [`ANTHROPIC_BASE_URL`](https://code.claude.com/docs/en/llm-gateway) 指向一个记录请求体的代理。

在已记录的请求中，查看 `messages` 数组。提醒会出现在包裹在 `<system-reminder>` 标签中的用户消息里；在某些模型上，则作为一条带有 `system` 角色的独立消息出现。

## 比较四种方式

四种定制方式在存放位置、共享方式以及从 `claude_code` 预设中保留的内容上有所不同。

| 特性 | CLAUDE.md | Output Styles | 带 append 的 `systemPrompt` | 自定义 `systemPrompt` |
| - | - | - | - | - |
| **持久性** | 每项目文件 | 保存为文件 | 仅会话 | 仅会话 |
| **可复用性** | 按项目 | 跨项目 | 代码重复 | 代码重复 |
| **管理** | 在文件系统上 | CLI + 文件 | 在代码中 | 在代码中 |
| **工具使用指导** | 保留 | 保留 | 保留 | 丢失（除非自行包含） |
| **内置安全保障** | 维持 | 维持 | 维持 | 必须自行添加 |
| **定制程度** | 仅添加 | 添加；可省略编程说明 | 仅添加 | 完全控制 |
| **版本控制** | 随项目 | 是 | 随代码 | 随代码 |
| **作用域** | 项目特定 | 用户或项目 | 代码会话 | 代码会话 |

“带 append”指在 TypeScript 中使用 `systemPrompt: { type: "preset", preset: "claude_code", append: "..." }`，或在 Python 中使用 `system_prompt={"type": "preset", "preset": "claude_code", "append": "..."}`。CLAUDE.md 本身不会更改系统提示词：SDK 会将其内容作为项目上下文注入对话。

## 组合使用这些方式

这些方式可以组合。持久的输出样式或 CLAUDE.md 设定长期行为，`append` 则在其上叠加会话特定的指令，而不改动已保存的配置。

### 将输出样式与会话专属追加内容结合

下面的示例假设已经启用了 Code Reviewer 输出样式。`append` 块在该角色设定之上叠加会话特定的关注领域，使一次评审会话可以优先关注 OAuth 和 token 存储，而无需更改已保存的输出样式：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

// Assuming "Code Reviewer" output style is active (via /config or settings)
// Add session-specific focus areas
const messages = [];

for await (const message of query({
  prompt: "Review this authentication module",
  options: {
    systemPrompt: {
      type: "preset",
      preset: "claude_code",
      append: `
        For this review, prioritize:
        - OAuth 2.0 compliance
        - Token storage security
        - Session management
      `
    }
  }
})) {
  messages.push(message);
}
```

```python Python
import asyncio

from claude_agent_sdk import query, ClaudeAgentOptions

# Assuming "Code Reviewer" output style is active (via /config or settings)
# Add session-specific focus areas
messages = []


async def main():
    async for message in query(
        prompt="Review this authentication module",
        options=ClaudeAgentOptions(
            system_prompt={
                "type": "preset",
                "preset": "claude_code",
                "append": """
                For this review, prioritize:
                - OAuth 2.0 compliance
                - Token storage security
                - Session management
                """,
            }
        ),
    ):
        messages.append(message)


asyncio.run(main())
```

## 另见

* [输出样式（Output styles）](https://code.claude.com/docs/en/output-styles.md)：为 CLI 创建、管理和共享输出样式，包括文件格式和存储位置
* [Claude 如何记住你的项目](https://code.claude.com/docs/en/memory.md)：CLAUDE.md 应写什么、放在哪里，以及如何编写有效的项目指令
* [TypeScript SDK 参考](https://code.claude.com/docs/en/agent-sdk/typescript.md)：完整的 `Options` 类型，包括 `systemPrompt`、`settingSources` 和 `settings`
* [Python SDK 参考](https://code.claude.com/docs/en/agent-sdk/python.md)：完整的 `ClaudeAgentOptions` 类型，包括 `system_prompt` 和 `setting_sources`
* [设置](https://code.claude.com/docs/en/settings.md)：`settings.json` 参考，包括输出样式和其他配置的存储位置
