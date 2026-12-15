---
title: "文档：从智能体获取结构化输出（Get structured output from agents）"
linkTitle: "结构化输出"
date: 2026-12-15
originalTitle: "Get structured output from agents"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/structured-outputs"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：结构化输出让开发者为智能体返回的数据定义 JSON Schema，通过 query() 的 outputFormat（TypeScript）或 output_format（Python）传入，结果消息包含经校验的 structured_output 字段；若校验不匹配 SDK 会重新提示，超过重试上限则返回错误。除手写 JSON Schema 外，TypeScript 可用 Zod、Python 可用 Pydantic 生成 schema 并解析为带类型的对象，SDK 按 JSON Schema draft-07 校验，所以 Zod 需传 target: "draft-7"。设置输出格式后会话中会出现名为 StructuredOutput 的隐藏工具调用，结果应读取结果消息的 structured_output 而不是 tool_use 块。错误处理中结果 subtype 可能为 success 或 error_max_structured_output_retries，且需检查 is_error 和 structured_output 是否存在。文档还说明从 v2.1.205 起无效 schema 会在启动时失败，format 关键字仅作注解不被校验。

**保留理由**：说明结构化输出的 schema 配置、Zod/Pydantic 类型安全用法、StructuredOutput 工具调用识别与错误处理字段。

---

从智能体获取结构化输出

> 使用 JSON Schema、Zod 或 Pydantic 从智能体工作流返回经校验的 JSON。在多轮工具使用后获得类型安全的结构化数据。

结构化输出让你可以定义希望从智能体返回的数据的确切结构。智能体可以使用完成该任务所需的任何工具，而你最后仍能获得与 schema 匹配、经过校验的 JSON。为你需要的结构定义一个 [JSON Schema](https://json-schema.org/understanding-json-schema/about)，SDK 会据此校验输出，并在不匹配时重新提示。如果校验在重试上限内仍未成功，结果将是错误而不是结构化数据；参见[错误处理](#error-handling)。

要获得完整的类型安全，请使用 [Zod](#type-safe-schemas-with-zod-and-pydantic)（TypeScript）或 [Pydantic](#type-safe-schemas-with-zod-and-pydantic)（Python）定义 schema，并取回强类型的对象。

## 为什么需要结构化输出？

智能体默认返回自由格式的文本，这对聊天很适用，但当你需要以编程方式使用输出时就不合适了。结构化输出为你提供带类型的数据，可以直接传给应用程序逻辑、数据库或 UI 组件。

设想一个食谱应用，智能体在网络上搜索并带回食谱。没有结构化输出时，你会得到需要自己解析的自由格式文本。有了结构化输出，你定义想要的结构，就能得到可直接在应用中使用的带类型数据。

> [accordion] 不使用结构化输出
>
> ```text
> Here's a classic chocolate chip cookie recipe!
>
> **Chocolate Chip Cookies**
> Prep time: 15 minutes | Cook time: 10 minutes
>
> Ingredients:
> - 2 1/4 cups all-purpose flour
> - 1 cup butter, softened
> ...
> ```
>
> 要在应用中使用它，你需要解析出标题，把 "15 minutes" 转换为数字，将配料与步骤分开，并处理各个响应中不一致的格式。

> [accordion] 使用结构化输出
>
> ```jsonc
> {
>   "name": "Chocolate Chip Cookies",
>   "prep_time_minutes": 15,
>   "cook_time_minutes": 10,
>   "ingredients": [
>     { "item": "all-purpose flour", "amount": 2.25, "unit": "cups" },
>     { "item": "butter, softened", "amount": 1, "unit": "cup" }
>     // ...
>   ],
>   "steps": ["Preheat oven to 375°F", "Cream butter and sugar" /* ... */]
> }
> ```
>
> 可直接在 UI 中使用的带类型数据。

## 快速开始

要使用结构化输出，先定义一个 [JSON Schema](https://json-schema.org/understanding-json-schema/about) 描述所需数据的结构，然后通过 TypeScript 的 `outputFormat` 选项或 Python 的 `output_format` 选项将其传给 `query()`。当智能体完成时，结果消息会包含一个 `structured_output` 字段，其中是与你 schema 匹配的经过校验的数据。

在运行本页示例之前，请按照[快速开始（quickstart）](https://code.claude.com/docs/en/agent-sdk/quickstart.md#setup)安装 Claude Agent SDK。下面的示例要求智能体调研 Anthropic，并以结构化输出的形式返回公司名称、成立年份和总部位置。

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

// Define the shape of data you want back
const schema = {
  type: "object",
  properties: {
    company_name: { type: "string" },
    founded_year: { type: "number" },
    headquarters: { type: "string" }
  },
  required: ["company_name"]
};

try {
  for await (const message of query({
    prompt: "Research Anthropic and provide key company information",
    options: {
      outputFormat: {
        type: "json_schema",
        schema: schema
      }
    }
  })) {
    // The result message contains structured_output with validated data
    if (message.type === "result" && message.subtype === "success" && !message.is_error && message.structured_output) {
      console.log(message.structured_output);
      // { company_name: "Anthropic", founded_year: 2021, headquarters: "San Francisco, CA" }
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result, such as
  // error_max_structured_output_retries; see the Error handling section.
  console.error(`Session ended with an error: ${error}`);
}
```

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage

# Define the shape of data you want back
schema = {
    "type": "object",
    "properties": {
        "company_name": {"type": "string"},
        "founded_year": {"type": "number"},
        "headquarters": {"type": "string"},
    },
    "required": ["company_name"],
}


async def main():
    try:
        async for message in query(
            prompt="Research Anthropic and provide key company information",
            options=ClaudeAgentOptions(
                output_format={"type": "json_schema", "schema": schema}
            ),
        ):
            # The result message contains structured_output with validated data
            if (
                isinstance(message, ResultMessage)
                and not message.is_error
                and message.structured_output
            ):
                print(message.structured_output)
                # {'company_name': 'Anthropic', 'founded_year': 2021, 'headquarters': 'San Francisco, CA'}
    except Exception as error:
        # A single-shot query() raises after yielding an error result, such as
        # error_max_structured_output_retries; see the Error handling section.
        print(f"Session ended with an error: {error}")


asyncio.run(main())
```

## 使用 Zod 和 Pydantic 实现类型安全的 schema

你可以使用 [Zod](https://zod.dev/)（TypeScript）或 [Pydantic](https://docs.pydantic.dev/latest/)（Python）来定义 schema，而不必手写 JSON Schema。这些库会为你生成 JSON Schema，并允许你将响应解析为完全类型化的对象，从而在整个代码库中享受自动补全和类型检查。

下面的示例为一个功能实现计划定义了 schema，其中包含摘要、步骤列表（每步都有复杂度级别）和潜在风险。智能体规划该功能并返回类型化的 `FeaturePlan` 对象。随后你可以访问 `plan.summary` 等属性，并以完整的类型安全遍历 `plan.steps`。

SDK 使用 JSON Schema draft-07 校验 schema，因此声明了更新版本的 schema 会被拒绝。Zod 默认面向 draft 2020-12，所以在转换 schema 时请传入 `target: "draft-7"`。

```typescript TypeScript
import { z } from "zod";
import { query } from "@anthropic-ai/claude-agent-sdk";

// Define schema with Zod
const FeaturePlan = z.object({
  feature_name: z.string(),
  summary: z.string(),
  steps: z.array(
    z.object({
      step_number: z.number(),
      description: z.string(),
      estimated_complexity: z.enum(["low", "medium", "high"])
    })
  ),
  risks: z.array(z.string())
});

type FeaturePlan = z.infer<typeof FeaturePlan>;

// Convert to JSON Schema using the draft-07 target the SDK expects
const schema = z.toJSONSchema(FeaturePlan, { target: "draft-7" });

// Use in query
try {
  for await (const message of query({
    prompt:
      "Plan how to add dark mode support to a React app. Break it into implementation steps.",
    options: {
      outputFormat: {
        type: "json_schema",
        schema: schema
      }
    }
  })) {
    if (message.type === "result" && message.subtype === "success" && !message.is_error && message.structured_output) {
      // Validate and get fully typed result
      const parsed = FeaturePlan.safeParse(message.structured_output);
      if (parsed.success) {
        const plan: FeaturePlan = parsed.data;
        console.log(`Feature: ${plan.feature_name}`);
        console.log(`Summary: ${plan.summary}`);
        plan.steps.forEach((step) => {
          console.log(`${step.step_number}. [${step.estimated_complexity}] ${step.description}`);
        });
      }
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result, such as
  // error_max_structured_output_retries; see the Error handling section.
  console.error(`Session ended with an error: ${error}`);
}
```

```python Python
import asyncio
from pydantic import BaseModel
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage


class Step(BaseModel):
    step_number: int
    description: str
    estimated_complexity: str  # 'low', 'medium', 'high'


class FeaturePlan(BaseModel):
    feature_name: str
    summary: str
    steps: list[Step]
    risks: list[str]


async def main():
    try:
        async for message in query(
            prompt="Plan how to add dark mode support to a React app. Break it into implementation steps.",
            options=ClaudeAgentOptions(
                output_format={
                    "type": "json_schema",
                    "schema": FeaturePlan.model_json_schema(),
                }
            ),
        ):
            if (
                isinstance(message, ResultMessage)
                and not message.is_error
                and message.structured_output
            ):
                # Validate and get fully typed result
                plan = FeaturePlan.model_validate(message.structured_output)
                print(f"Feature: {plan.feature_name}")
                print(f"Summary: {plan.summary}")
                for step in plan.steps:
                    print(
                        f"{step.step_number}. [{step.estimated_complexity}] {step.description}"
                    )
    except Exception as error:
        # A single-shot query() raises after yielding an error result, such as
        # error_max_structured_output_retries; see the Error handling section.
        print(f"Session ended with an error: {error}")


asyncio.run(main())
```

## 输出格式配置

`outputFormat`（TypeScript）或 `output_format`（Python）选项接受一个包含以下内容的对象：

* `type`：结构化输出设为 `"json_schema"`
* `schema`：一个定义输出结构的 [JSON Schema](https://json-schema.org/understanding-json-schema/about) 对象。你可以用 `z.toJSONSchema(schema, { target: "draft-7" })` 从 Zod schema 生成它，或用 `.model_json_schema()` 从 Pydantic 模型生成

SDK 支持标准 JSON Schema 特性，包括所有基本类型（object、array、string、number、boolean、null）、`enum`、`const`、`required`、嵌套对象和 `$ref` 定义。完整支持的特性列表及限制参见 [JSON Schema 限制（JSON Schema limitations）](https://platform.claude.com/docs/en/build-with-claude/structured-outputs#json-schema-limitations)。

无效的 JSON Schema 会在启动时使运行失败，并报出指明问题的错误。在 v2.1.205 之前，无效 schema 会被静默忽略，智能体返回非结构化文本。

`format` 关键字（例如 `"format": "email"`）会被接受作为注解，但不受 SDK 校验器强制执行。在 v2.1.205 之前，任何包含 `format` 的 schema 都会被当作无效。

## 示例：TODO 跟踪 agent

此示例演示结构化输出如何与多步骤工具使用配合。智能体需要在代码库中找到 TODO 注释，然后查找每条注释的 git blame 信息。它会自主决定使用哪些工具（用 Grep 搜索，用 Bash 运行 git 命令），并将结果合并为单个结构化响应。

该 schema 包含可选字段（`author` 和 `date`），因为并非所有文件都能获得 git blame 信息。智能体会填入它能找到的内容，并省略其余部分。

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

// Define structure for TODO extraction
const todoSchema = {
  type: "object",
  properties: {
    todos: {
      type: "array",
      items: {
        type: "object",
        properties: {
          text: { type: "string" },
          file: { type: "string" },
          line: { type: "number" },
          author: { type: "string" },
          date: { type: "string" }
        },
        required: ["text", "file", "line"]
      }
    },
    total_count: { type: "number" }
  },
  required: ["todos", "total_count"]
};

// Agent uses Grep to find TODOs, Bash to get git blame info
try {
  for await (const message of query({
    prompt: "Find all TODO comments in this codebase and identify who added them",
    options: {
      outputFormat: {
        type: "json_schema",
        schema: todoSchema
      }
    }
  })) {
    if (message.type === "result" && message.subtype === "success" && !message.is_error && message.structured_output) {
      const data = message.structured_output as { total_count: number; todos: Array<{ file: string; line: number; text: string; author?: string; date?: string }> };
      console.log(`Found ${data.total_count} TODOs`);
      data.todos.forEach((todo) => {
        console.log(`${todo.file}:${todo.line} - ${todo.text}`);
        if (todo.author) {
          console.log(`  Added by ${todo.author} on ${todo.date}`);
        }
      });
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result, such as
  // error_max_structured_output_retries; see the Error handling section.
  console.error(`Session ended with an error: ${error}`);
}
```

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage

# Define structure for TODO extraction
todo_schema = {
    "type": "object",
    "properties": {
        "todos": {
            "type": "array",
            "items": {
                "type": "object",
                "properties": {
                    "text": {"type": "string"},
                    "file": {"type": "string"},
                    "line": {"type": "number"},
                    "author": {"type": "string"},
                    "date": {"type": "string"},
                },
                "required": ["text", "file", "line"],
            },
        },
        "total_count": {"type": "number"},
    },
    "required": ["todos", "total_count"],
}


async def main():
    # Agent uses Grep to find TODOs, Bash to get git blame info
    try:
        async for message in query(
            prompt="Find all TODO comments in this codebase and identify who added them",
            options=ClaudeAgentOptions(
                output_format={"type": "json_schema", "schema": todo_schema}
            ),
        ):
            if (
                isinstance(message, ResultMessage)
                and not message.is_error
                and message.structured_output
            ):
                data = message.structured_output
                print(f"Found {data['total_count']} TODOs")
                for todo in data["todos"]:
                    print(f"{todo['file']}:{todo['line']} - {todo['text']}")
                    if "author" in todo:
                        print(f"  Added by {todo['author']} on {todo['date']}")
    except Exception as error:
        # A single-shot query() raises after yielding an error result, such as
        # error_max_structured_output_retries; see the Error handling section.
        print(f"Session ended with an error: {error}")


asyncio.run(main())
```

## 识别 StructuredOutput 工具调用

当你在 TypeScript 中设置 `outputFormat` 或在 Python 中设置 `output_format` 时，消息流中会带有一个你从未定义过、名为 `StructuredOutput` 的工具调用。Claude Code 会将该工具添加到会话中，智能体调用它来返回答案。[系统初始化消息（system init message）](https://code.claude.com/docs/en/agent-sdk/typescript.md#sdksystemmessage)会在 `tools` 数组中列出它，每次调用以两个块的形式到达：

* 一个名为 `StructuredOutput` 的 `tool_use` 块，其输入是智能体为你的 schema 生成的对象
* 一个内容为 `Structured output provided successfully` 的 `tool_result` 块

当该对象与你的 schema 不匹配时，`tool_result` 会改为携带 `is_error: true`，智能体会再次调用 `StructuredOutput`，因此你的流中一次查询可能包含多个调用。请从结果消息的 `structured_output`（而不是 `tool_use` 块）读取经过校验的数据；关于没有任何尝试成功时得到的结果，参见[错误处理](#error-handling)。

如果你的应用会显示或记录工具调用，请跳过名为 `StructuredOutput` 的调用，以免该机制看起来像是智能体自行选择的一个步骤。`tool_result` 块不携带工具名，只携带它所回应的调用的 `tool_use_id`，因此请将其与你跳过的每个调用的 `id` 进行匹配。

## 错误处理

当智能体无法生成与你 schema 匹配的有效 JSON 时，结构化输出生成可能失败。这通常发生在 schema 对任务来说过于复杂、任务本身存在歧义，或智能体在尝试修复校验错误时达到重试上限的情况下。也可能在没有任何校验失败的情况下发生：[模型回退（model fallback）](https://code.claude.com/docs/en/model-config.md#automatic-model-fallback)可能在流中途撤回一个已经完成的输出，如果没有重试来替换它，运行会以相同的错误结束。在调试 schema 之前，请检查错误结果消息上的 `errors` 列表以区分这两种原因。

检查结果消息的 `subtype`：

| 子类型 | 含义 |
| - | - |
| `success` | 运行结束，没有错误子类型 |
| `error_max_structured_output_retries` | 多次尝试后仍未留下有效输出（校验失败，或模型回退撤回后没有成功的重试） |

`success` 子类型本身并不代表运行产生了答案。当结果的 `is_error` 为 `true` 或缺少 `structured_output` 时，应将结果视为失败：

* **结果上的 `is_error` 为 `true`**：例如，最后一次模型请求以 API 错误或拒绝结束。不要使用此类结果上的 `structured_output` 值。
* **缺少 `structured_output`**：要查找原因，参见 [structured\_output 为 None 但结果显示 success](https://code.claude.com/docs/en/agent-sdk/troubleshooting.md#structured_output-is-none-but-the-result-says-success)

下面的示例应用了这些检查：

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

const contactSchema = {
  type: "object",
  properties: {
    name: { type: "string" },
    email: { type: "string" }
  },
  required: ["name"]
};

try {
  for await (const msg of query({
    prompt: "Extract contact info from the document",
    options: {
      outputFormat: {
        type: "json_schema",
        schema: contactSchema
      }
    }
  })) {
    if (msg.type === "result") {
      if (msg.subtype === "success" && !msg.is_error && msg.structured_output) {
        // Use the validated output
        console.log(msg.structured_output);
      } else if (msg.subtype === "error_max_structured_output_retries") {
        console.error("Could not produce valid output");
      } else {
        console.error("Run ended with an error or without a structured output");
      }
    }
  }
} catch (error) {
  // A single-shot query() throws after yielding an error result. If the
  // failure was an error result, the error subtype branches above have
  // already run; connection or process failures yield no result message.
  console.log(`Session ended with an error: ${error}`);
}
```

```python Python
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions, ResultMessage

contact_schema = {
    "type": "object",
    "properties": {
        "name": {"type": "string"},
        "email": {"type": "string"},
    },
    "required": ["name"],
}


async def main():
    try:
        async for message in query(
            prompt="Extract contact info from the document",
            options=ClaudeAgentOptions(
                output_format={"type": "json_schema", "schema": contact_schema}
            ),
        ):
            if isinstance(message, ResultMessage):
                if (
                    message.subtype == "success"
                    and not message.is_error
                    and message.structured_output
                ):
                    # Use the validated output
                    print(message.structured_output)
                elif message.subtype == "error_max_structured_output_retries":
                    print("Could not produce valid output")
                else:
                    print("Run ended with an error or without a structured output")
    except Exception as error:
        # A single-shot query() raises after yielding an error result. If the
        # failure was an error result, the error subtype branches above have
        # already run; connection or process failures yield no result message.
        print(f"Session ended with an error: {error}")


asyncio.run(main())
```

**避免错误的提示：**

* **让 schema 保持聚焦。** 带有许多必填字段的深层嵌套 schema 更难满足。从简单开始，按需要增加复杂度。
* **让 schema 与任务匹配。** 如果任务可能不具备 schema 所需的全部信息，请将这些字段设为可选。
* **使用清晰的提示词。** 有歧义的提示词会使智能体更难知道应产出什么输出。

## 相关资源

* [JSON Schema 文档](https://json-schema.org/)：学习 JSON Schema 语法，以定义包含嵌套对象、数组、枚举和校验约束的复杂 schema
* [API 结构化输出（API Structured Outputs）](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)：直接配合 Claude API 使用结构化输出，适用于不使用工具的单轮请求
* [自定义工具（Custom tools）](https://code.claude.com/docs/en/agent-sdk/custom-tools.md)：为智能体提供自定义工具，使其在执行期间、返回结构化输出之前调用
