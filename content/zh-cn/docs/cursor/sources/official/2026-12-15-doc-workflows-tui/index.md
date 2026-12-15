---
title: "Workflows（Terminal UI）"
linkTitle: "Workflows"
date: 2026-12-15
originalTitle: "Workflows"
sourceUrl: "https://docs.grok.com/build/features/workflows"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [多智能体, 扩展机制, 协作流程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Workflow 是用于在后台启动子智能体并返回单一结果的 JavaScript 模块，默认开启，运行期间会话保持空闲，完成后结果回到对话。工作流文件放在 `.grok/workflows/<name>.js` 或 `~/.grok/workflows/<name>.js`，顶部注释 frontmatter 必填 `name` 与 `description`，可选 `when_to_use` 与 `phase`；通过 `/<name>` 或 `/workflow <name>` 启动，`/workflow` 提供 list、runs、stop、resume 等命令，内置 `/deep-research`。模块默认导出异步函数，用 `host.agent(prompt, options)` 启动智能体，`--agent-budget N` 可把智能体上限设为 1 到 1,024，可在 `~/.grok/config.toml` 的 `[workflows]` 设置 `enabled = false` 关闭。运行中可在 Workflows 区或 `Ctrl+G` 任务面板查看，按 `x` 停止；停止后不可恢复，退出 Grok 会停止所有未完成运行。Rhai 工作流会转换为同目录 `.js` 并保留原文件，同名时内置工作流优先。

**保留理由**：完整说明 workflow 文件位置、frontmatter 与 JS 模块接口、命令与运行视图操作、预算上限和关闭方式，并提到 Rhai 转换和 /learn 工作流。

---

工作流（Workflows）

工作流（workflow）是一个 JavaScript 模块，它在后台启动[子智能体（subagents）](/build/features/subagents)并返回一个结果。运行期间你的会话保持空闲，运行结束后结果出现在对话中。工作流默认开启。

如果工作可以拆分成许多独立的部分，并且最终应形成一份清晰的报告，就请使用工作流。用平实的语言描述任务，Grok 会把它规划为一个小脚本，用并行的智能体运行它，然后回报结果：

```text
use a workflow to review each feature in this PR
audit every route handler for missing auth checks, and verify each finding
```

当你按名称启动一个 Rhai 工作流（`.rhai`）时，Grok 会把它转换为旁边的 `.js` 文件，保留原 `.rhai` 文件不变，并启动新文件。如果启动时设置的智能体预算（agent budget）低于 1,024，Grok 只进行转换；再次运行该命令才会启动它。

## 编写工作流

一个工作流就是一个以工作流命名的 `.js` 文件：放在你信任的仓库根目录下的 `.grok/workflows/<name>.js`，或放在 `~/.grok/workflows/<name>.js` 以用于所有项目。

例如，将其保存为 `.grok/workflows/survey.js`：

```javascript
/**
 * ---
 * name: survey
 * description: Survey a topic with two agents that read and one that merges
 * phase: Explore -- Two agents read the code, one angle each
 * phase: Report -- One agent merges their notes
 * ---
 */

export default async function survey(args) {
  const topic = args?.query ?? "how this project is built and tested";
  const angles = ["where it lives in the code", "how it is tested"];
  const notes = await Promise.all(
    angles.map((angle, i) => {
      const prompt =
        `Read the files in this repository that matter for: ${topic}. ` +
        `Report ${angle}, with file paths.`;
      return host
        .agent(prompt, { label: `Explore/angle-${i + 1}`, readonly: true })
        .wait();
    }),
  );
  const found = notes
    .filter((note) => note.status === "completed")
    .map((note) => note.text);
  const merge =
    "Merge these notes into one short report that keeps the file paths:";
  const report = await host
    .agent(`${merge}\n\n${found.join("\n\n---\n\n")}`, {
      label: "Report/merge",
      readonly: true,
    })
    .wait();
  return report.text;
}
```

如果想让 Grok 来写这个文件，请运行 `/create-workflow`，后面跟上工作流应完成的任务。

### 前置元数据（Front matter）

文件以上面所示的注释开头。它之前只能有空行和 `#!` 行；如果它前面有 `import` 或 `"use strict";`，文件将无法加载。

| 键 | 是否必填 | 值 |
| --- | --- | --- |
| `name` | 是 | 由单个连字符连接的小写字母和数字。它必须与去掉 `.js` 的文件名一致。 |
| `description` | 是 | 工作流的用途。当你启动工作流且不传参数时，它也是本次运行的目标。 |
| `when_to_use` | 否 | 何时应该使用此工作流。 |
| `phase` | 否 | `<title> -- <detail>`；`detail` 可选。按顺序为每个阶段重复该键一次，每次使用不同的标题。 |

任何其他键，或 `phase` 以外的键出现两次，都会导致文件无法加载，`/<name>` 会给出原因，例如 `unknown front-matter key: model`。

### 默认导出

默认导出是一个异步函数，接收本次运行的参数并返回本次运行的结果。不传参数时参数为 `null`，传入一个 JSON 对象时为该对象，否则为保存你文本的 `{ query, objective }`。

`host.agent(prompt, options)` 启动一个智能体，而 `.wait()` 解析为其结果：`status`（`"completed"`、`"failed"` 或 `"cancelled"`）和 `text`（智能体的回答）。

| 选项 | 效果 |
| --- | --- |
| `label` | 智能体在运行视图中的名称。`"Phase/name"` 会把该智能体列在标题为该阶段的阶段下。 |
| `readonly` | 设为 `true` 时，智能体读取和搜索文件，但不写入任何内容，也不运行任何命令（包括 `git`）。如果需要智能体运行命令或编辑文件，请不要设置它；这类智能体会向你请求批准。 |
| `schema` | 智能体回答必须符合的 JSON Schema。结果中的 `structured` 保存解析后的回答。 |
| `model` | 该智能体使用的模型 ID。不设置时，智能体使用会话的模型。 |

## 运行工作流

以斜杠命令的形式输入工作流名称，后面跟上纯文本或 JSON 对象：

```text
/survey how errors are reported
/workflow survey {"query":"how errors are reported"}
```

| 命令 | 作用 |
| --- | --- |
| `/workflow <name> [args]` | 与 `/<name>` 相同；当名称同时也是 Grok 命令时（例如 `doctor`）必须使用此形式 |
| `/workflows` | 浏览 Grok 找到的工作流；按 `Enter` 打开选中的文件 |
| `/workflow list` | 列出所有工作流，以及 Grok 跳过的每个文件及原因 |
| `/workflow runs` | 列出本会话的运行，包括运行中和已结束的 |
| `/workflow stop <run>` | 停止一次运行 |
| `/workflow resume <run>` | 搭配更高的 `--agent-budget N`，继续一次因智能体预算而暂停的运行 |
| `/deep-research <query>` | 启动内置的研究工作流 |

打开 `/workflows` 时，Grok 会重新扫描这两个文件夹，因此如果你新增了文件但 `/<name>` 还没有出现，请打开 `/workflows`。

## 查看并停止运行

运行进行期间，提示词上方的停靠栏（dock）会在 **Workflows** 下列出该运行。按 `Tab` 直到停靠栏获得焦点，按 `↓` 选中该运行所在行，再按 `Enter` 打开运行视图。`/workflow runs` 列出本会话的运行（包括已结束的），按 `Enter` 可打开其中一个。运行视图列出前置元数据中的阶段，每个智能体列在其 `label` 所指名的阶段下。如果没有停靠栏，相同的行位于任务面板（`Ctrl+G`）的 **Workflows** 下，可用相同的按键操作。

\[图：一次 survey 运行的 Workflow Runs 视图，Explore 阶段被选中：angle-1 和 angle-2 已完成，Report 阶段正在运行\]

要停止一次运行，请在运行视图中或停靠栏的对应行上按 `x`。已停止的运行无法恢复，你不能暂停运行，Grok 也无法替你停止运行。退出 Grok 会停止所有未完成的运行，因此第一次按退出时会给出警告。

## Grok 为你编写的脚本

当你用平实的语言要求一个工作流时，Grok 会编写一个脚本并在不保存文件的情况下运行它。它的操作遵循你的权限模式和规则，Grok 在后台启动它之前会先询问。该运行在对话中显示为一行 `Execute`，并在停靠栏的 **Tasks** 下显示，按 `x` 可停止它；`/workflow runs` 不会列出它。若之后想再次运行，请让 Grok 把它保存为一个工作流。

## 从你的会话中学习

`/learn` 读取你在这台电脑上的过往会话，并就你的设置提出更改建议：为你反复输入的提示词创建一个技能、修正你反复纠正的技能指令，以及移除你从不使用的技能、插件和 MCP 服务器。它作为包含多个智能体的后台工作流运行，因此在开始前 Grok 会显示预估成本，并询问要回溯阅读多久。在你看到它的报告之前，它不会更改任何内容，并且默认只应用你挑选的更改。

## 限制

* 工作流只能在智能体模式下启动。
* 当两个工作流同名时，内置工作流（例如 `deep-research`）优先，其次是项目的工作流，最后是你的工作流。

一次运行会按其代码要求启动尽可能多的智能体。要设置上限，请在参数之前传入 `--agent-budget N`（1 到 1,024）：

```text
/survey --agent-budget 8 how errors are reported
```

需要更多智能体的运行会暂停，直到你用更高的预算恢复它。

要关闭工作流，请在 `~/.grok/config.toml` 的 `[workflows]` 下设置 `enabled = false`，或设置 `GROK_WORKFLOWS=0`。
