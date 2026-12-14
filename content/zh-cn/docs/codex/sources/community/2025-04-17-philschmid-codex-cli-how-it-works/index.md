---
title: "OpenAI Codex CLI 是怎么工作的？"
linkTitle: "Codex CLI 工作原理"
date: 2025-04-17
originalTitle: "OpenAI Codex CLI, how does it work?"
sourceUrl: "https://www.philschmid.de/openai-codex-cli"
author: "Philipp Schmid"
publisher: "philschmid.de（个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 运行环境, 上下文工程]
products: [codex]
---

{{< source-info >}}

**收录说明**：Philipp Schmid 的个人博客；原文注明概述由 Gemini 2.5 Pro 生成、再与作者协作迭代。分析的是 Codex CLI 最初的 TypeScript 版本（后来改写为 Rust）。直接下载网页，用 extract.py 抽取；删去标题与日期行。原文存为 original.md。已翻译。

**内容摘要**：文章按源码拆解随 o3/o4-mini 发布的 Codex CLI：终端界面用 ink 和 react 构建，核心是 agent-loop.ts 里的 AgentLoop 类，以流式方式调用 Responses API，默认模型为 o4-mini。主要工具是 shell，执行前按 suggest、auto-edit、full-auto 三种审批策略判断；文件编辑由模型输出 apply_patch 格式，由 handleExecCommand 识别后改走 execApplyPatch。沙箱方面，macOS 用 sandbox-exec（Seatbelt），Linux 用 Docker 容器加 iptables/ipset 防火墙，只放行 OpenAI API。上下文由硬编码的系统提示、~/.codex/instructions.md 与项目 codex.md、完整对话历史组成；文末用一次假想的重构会话逐步演示 API 调用过程。

**保留理由**：TypeScript 版 Codex CLI 的源码级走读，给出文件位置与调用链，是早期实现的第三方记录。

---

OpenAI Codex 是一个随 OpenAI o3/o4-mini 一起发布的开源 CLI，定位为「聊天驱动的开发（chat-driven development）」工具。它让开发者可以在终端中通过 API 直接使用 AI 模型来执行编程任务。与简单的聊天机器人不同，它可以读文件、写文件（通过补丁）、执行 shell 命令（通常位于沙箱中），并根据结果和用户反馈进行迭代。

*注：本概述由 Gemini 2.5 Pro 生成，并与我一起借助 Gemini 2.5 Pro 协作迭代更新。*

## 核心组件与工作流

### 用户界面（UI）

- 交互式终端 UI 使用 `ink` 和 `react` 构建，提供比纯文本更丰富的体验。关键组件位于 [`src/components/`](https://github.com/openai/codex/tree/main/codex-cli/src/components/)，尤其是 [`src/components/chat/`](https://github.com/openai/codex/tree/main/codex-cli/src/components/chat/) 内。
- 应用入口是 [`src/cli.tsx`](https://github.com/openai/codex/tree/main/codex-cli/src/cli.tsx)（用 `meow` 解析参数），它通过 [`src/app.tsx`](https://github.com/openai/codex/tree/main/codex-cli/src/app.tsx) 设置主 [`TerminalChat`](https://github.com/openai/codex/tree/main/codex-cli/src/components/chat/terminal-chat.tsx) 组件。
- [`TerminalChat`](https://github.com/openai/codex/tree/main/codex-cli/src/components/chat/terminal-chat.tsx) 管理整体显示，包括历史记录、输入提示、加载状态和浮层。
- 用户输入由 [`TerminalChatInput`](https://github.com/openai/codex/tree/main/codex-cli/src/components/chat/terminal-chat-input.tsx)（或 [`TerminalChatNewInput`](https://github.com/openai/codex/tree/main/codex-cli/src/components/chat/terminal-chat-new-input.tsx)）处理，支持命令历史和斜杠命令。
- 对话历史由 [`TerminalMessageHistory`](https://github.com/openai/codex/tree/main/codex-cli/src/components/chat/terminal-message-history.tsx) 显示，并使用 [`TerminalChatResponseItem`](https://github.com/openai/codex/tree/main/codex-cli/src/components/chat/terminal-chat-response-item.tsx) 等组件渲染不同类型的消息。

### 智能体循环

- 核心逻辑位于 [`src/utils/agent/agent-loop.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/agent/agent-loop.ts)。
- `AgentLoop` 类管理与 OpenAI API 的交互循环。
- 它接收用户输入，与对话历史和指令合并后发送给模型。
- 它使用 `openai` Node.js 库（v4+），并具体调用 `openai.responses.create`，表明使用的是 `/responses` 端点，该端点支持流式传输和工具使用。

### 模型交互

- `AgentLoop` 把上下文（历史、指令、用户输入）发送给指定的模型（默认 `o4-mini`，可通过 `--model` 或配置文件配置）。
- 它请求*流式*响应。
- 它处理不同的响应条目类型（`message`、`function_call`、`function_call_output`、`reasoning`）。
- [`src/utils/model-utils.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/model-utils.ts) 负责获取可用模型并检查兼容性。

### 工具与执行

- 定义的主要「工具」是 `shell`（或 `container.exec`），允许模型请求执行 shell 命令。见 [`src/utils/agent/agent-loop.ts`](https://github.com/openai/codex/blob/b0ccca555685b1534a0028cb7bfdcad8fe2e477a/codex-cli/src/utils/agent/agent-loop.ts#L512) 中的 `tools` 数组。

#### 命令执行

- 当模型为 `shell` 发出 `function_call` 时，`AgentLoop` 调用 `handleExecCommand`（[`src/utils/agent/handle-exec-command.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/agent/handle-exec-command.ts)）。
- 该函数检查审批策略（`suggest`、`auto-edit`、`full-auto`）。
- [`src/approvals.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/approvals.ts)（`canAutoApprove`）根据策略判断命令是已知安全的，还是需要用户确认。
- 如果需要确认，UI（[`TerminalChatCommandReview`](https://github.com/openai/codex/tree/main/codex-cli/src/components/chat/terminal-chat-command-review.tsx)）会提示用户。
- 如果被批准（或自动批准），命令通过 [`src/utils/agent/exec.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/agent/exec.ts) 执行。

#### 沙箱

- `handleExecCommand` 中的执行逻辑根据审批策略和安全评估决定*如何*运行命令。
- `full-auto` 模式意味着使用沙箱。
- [`src/utils/agent/sandbox/`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/agent/sandbox/) 包含各项沙箱实现：
  - [`macos-seatbelt.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/agent/sandbox/macos-seatbelt.ts)：使用 macOS 的 `sandbox-exec` 限制文件系统访问并阻断网络调用（`READ_ONLY_SEATBELT_POLICY`）。可写路径被列入白名单。
  - [`raw-exec.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/agent/sandbox/raw-exec.ts)：不经过沙箱直接执行命令（在不需要或无法使用沙箱时使用）。
  - Linux：[`README.md`](https://github.com/openai/codex/blob/main/codex-cli/README.md)、[`Dockerfile`](https://github.com/openai/codex/blob/main/codex-cli/Dockerfile) 和 [`scripts/`](https://github.com/openai/codex/tree/main/codex-cli/scripts/) 表明采用的是基于 Docker 的方案。CLI 运行在一个最小容器中，其中 [`scripts/init_firewall.sh`](https://github.com/openai/codex/tree/main/codex-cli/scripts/init_firewall.sh) 使用 `iptables`/`ipset` 把网络访问限制为只允许 OpenAI API。用户的项目目录被挂载进容器。

#### 文件补丁（`apply_patch`）

- 模型被指示（通过 [`src/utils/agent/agent-loop.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/agent/agent-loop.ts) 中的系统提示词）在想编辑文件时使用 `{"cmd":["apply_patch","*** Begin Patch..."]}` 这样的特定格式。
- `handleExecCommand` 检测这一模式。
- 它不把 `apply_patch` 当作 shell 命令运行，而是使用 `execApplyPatch`（[`src/utils/agent/exec.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/agent/exec.ts)），后者调用 [`src/utils/agent/apply-patch.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/agent/apply-patch.ts) 中的 `process_patch`。
- [`src/utils/agent/apply-patch.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/agent/apply-patch.ts) 解析补丁格式，并使用 Node.js 的 `fs` 调用直接在宿主系统上（在 Linux 上则是容器内）修改文件。
- [`parse-apply-patch.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/parse-apply-patch.ts)（很可能由 UI 使用）帮助渲染差异供用户审查。

### 提示词与上下文感知

- **系统提示词：** 一段冗长、详细的系统提示词作为 `prefix` 硬编码在 [`src/utils/agent/agent-loop.ts`](https://github.com/openai/codex/blob/b0ccca555685b1534a0028cb7bfdcad8fe2e477a/codex-cli/src/utils/agent/agent-loop.ts#L1021) 中。它告诉模型其作为 Codex CLI 的角色、能力（shell、打补丁）、约束（沙箱）以及编码指南。
- **用户指令：** 指令从全局（`~/.codex/instructions.md`）和项目特定（`codex.md` 或类似文件，通过 [`src/utils/config.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/config.ts) 中的逻辑发现）文件中收集。这些合并后的指令被前置到发送给模型的对话历史中。
- **对话历史：** `items` 数组（包含用户消息、助手消息、工具调用、工具输出等 `ResponseItem` 对象）在每一轮都回传给模型，提供对话上下文。[`src/utils/approximate-tokens-used.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/approximate-tokens-used.ts) 估算上下文窗口的使用量。
- **文件上下文（标准模式）：** 智能体不会自动读取项目文件。只有当模型显式请求读取文件（例如通过 `cat`），或文件内容出现在上一条命令的输出中（例如 `git diff`）时，它才获得文件上下文。
- **文件上下文（实验性 `--full-context` 模式）：** 该模式使用一套不同的流程（见 [`src/cli_singlepass.tsx`](https://github.com/openai/codex/tree/main/codex-cli/src/cli_singlepass.tsx)、[`src/utils/singlepass/`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/singlepass/)）。它包括：
  - 通过 [`src/utils/singlepass/context_files.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/singlepass/context_files.ts) 遍历目录、读取并缓存文件。
  - 使用 [`src/utils/singlepass/context.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/singlepass/context.ts) 把提示词、目录结构和文件内容格式化为单个大型请求。
  - 期望模型以 [`src/utils/singlepass/file_ops.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/singlepass/file_ops.ts) 中定义的特定 Zod schema 返回所有文件更改（创建、更新、删除、移动）。
- **配置：** 存储默认模型、审批模式设置等。由 [`src/utils/config.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/config.ts) 管理，从 `~/.codex/config.yaml`（或 `.yml`/`.json`）加载（不在仓库中）。

## 分步手动演练（模拟 CLI）

让我们设想用户在 `/home/user/myproject` 目录中运行：`codex "Refactor utils.ts to use arrow functions"`。

1. **初始化（[`cli.tsx`](https://github.com/openai/codex/tree/main/codex-cli/src/cli.tsx)、[`app.tsx`](https://github.com/openai/codex/tree/main/codex-cli/src/app.tsx)）：**

   - 解析参数：提示词是 "Refactor..."，模型为默认（`o4-mini`），审批模式为默认（`suggest`）。
   - 加载配置（[`src/utils/config.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/config.ts) 中的 `loadConfig`）：读取 `~/.codex/config.yaml` 和 `~/.codex/instructions.md`。
   - 发现并加载项目文档（[`src/utils/config.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/config.ts) 中的 `loadProjectDoc`）：找到 `/home/user/myproject/codex.md` 并读取其内容。
   - 合并指令：合并用户指令和项目文档。
   - 检查 Git 状态（[`src/utils/check-in-git.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/check-in-git.ts) 中的 `checkInGit`）：确认 `/home/user/myproject` 是一个 Git 仓库。
   - 渲染主 UI（[`TerminalChat`](https://github.com/openai/codex/tree/main/codex-cli/src/components/chat/terminal-chat.tsx)）。
2. **第一次 API 调用（[`src/utils/agent/agent-loop.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/agent/agent-loop.ts) 中的 `AgentLoop.run`）：**

   - 创建初始输入：`[{ role: "user", content: [{ type: "input_text", text: "Refactor..." }] }]`。
   - 构造 API 请求负载：包含系统提示词（来自 `prefix`）、合并后的指令和用户输入消息。设置 `model: "o4-mini"`、`stream: true`、`tools: [...]`。没有 `previous_response_id`。
   - 发送请求：调用 `openai.responses.create(...)`（使用 `openai` 库）。UI 显示 "Thinking..."。
3. **模型响应（流）：**

   - 假设模型决定先读取文件。
   - 流事件 1：`response.output_item.done`，`item: { type: "function_call", name: "shell", arguments: '{"cmd": ["cat", "utils.ts"]}', call_id: "call_1" }`
   - 流事件 2：`response.completed`，`output: [...]` 包含同一个函数调用，`id: "resp_1"`。
   - 智能体收到该函数调用。`onLastResponseId` 以 `"resp_1"` 被调用。
4. **工具调用处理（[`src/utils/agent/handle-exec-command.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/agent/handle-exec-command.ts) 中的 `handleExecCommand`）：**

   - 解析参数：`cmd = ["cat", "utils.ts"]`。
   - 检查审批：`canAutoApprove(["cat", "utils.ts"], "suggest", ["/home/user/myproject"])`（在 [`src/approvals.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/approvals.ts) 中）-> 返回 `{ type: "auto-approve", reason: "View file contents", group: "Reading files", runInSandbox: false }`。
   - 执行命令（[`src/utils/agent/handle-exec-command.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/agent/handle-exec-command.ts) 中的 `execCommand`）：直接运行 `cat utils.ts`（安全命令无需沙箱）。*注：本例假设 `utils.ts` 位于根目录；实际上模型可能需要指定类似 `src/utils.ts` 的路径。*
   - 模拟结果：`stdout = "/* content of utils.ts */", stderr = "", exitCode = 0`。
5. **第二次 API 调用（`AgentLoop.run` 继续）：**

   - 格式化工具结果：创建 `function_call_output` 条目，如 `{ type: "function_call_output", call_id: "call_1", output: '{"output": "/* content ... */", "metadata": {"exit_code": 0, ...}}' }`。
   - 构造 API 请求负载：包含系统提示词、合并后的指令、*到目前为止的完整历史*（用户消息、助手的函数调用请求、函数调用输出），设置 `previous_response_id: "resp_1"`。
   - 发送请求。UI 显示 "Thinking..."。
6. **模型响应（流）：**

   - 假设模型生成了重构后的代码并决定应用它。
   - 流事件 1：`response.output_item.done`，`item: { type: "function_call", name: "shell", arguments: '{"cmd": ["apply_patch", "*** Begin Patch\n*** Update File: utils.ts\n@@ ... -old +new ...\n*** End Patch"]}', call_id: "call_2" }`。
   - 流事件 2：`response.completed`，`output: [...]` 包含补丁函数调用，`id: "resp_2"`。
   - 智能体收到补丁函数调用。`onLastResponseId` 以 `"resp_2"` 被调用。
7. **工具调用处理（补丁）：**

   - 解析参数：识别 `apply_patch` 并提取补丁文本。
   - 检查审批：`canAutoApprove(["apply_patch", "..."], "suggest", ["/home/user/myproject"])`。由于策略是 `suggest`，这返回 `{ type: "ask-user", applyPatch: { patch: "..." } }`。
   - 请求确认（`requestConfirmation`）：UI（[`TerminalChatCommandReview`](https://github.com/openai/codex/tree/main/codex-cli/src/components/chat/terminal-chat-command-review.tsx)）显示补丁差异并询问 "Allow command? [y/N/e/a]"。
   - 用户查看后按 'y'。`submitConfirmation` 以 `{ decision: ReviewDecision.YES }` 被调用。
   - 执行补丁（[`src/utils/agent/exec.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/agent/exec.ts) 中的 `execApplyPatch` -> [`src/utils/agent/apply-patch.ts`](https://github.com/openai/codex/tree/main/codex-cli/src/utils/agent/apply-patch.ts) 中的 `process_patch`）：读取 `utils.ts`，应用差异逻辑，并使用 Node.js 的 `fs.writeFileSync` 把修改后的内容写回。
   - 模拟结果：`stdout = "Done!", stderr = "", exitCode = 0`。
8. **第三次 API 调用：**

   - 格式化工具结果：为补丁创建 `function_call_output` 条目，`{ call_id: "call_2", output: '{"output": "Done!", ...}' }`。
   - 构造 API 请求：包含历史 + 补丁结果，`previous_response_id: "resp_2"`。
   - 发送请求。
9. **模型响应（最终）：**

   - 假设模型确认重构已完成。
   - 流事件 1：`response.output_item.done`，`item: { type: "message", role: "assistant", content: [{ type: "output_text", text: "OK, I've refactored utils.ts to use arrow functions." }] }`。
   - 流事件 2：`response.completed`，`id: "resp_3"`。
   - 智能体收到该消息。`onLastResponseId` 以 `"resp_3"` 被调用。
   - 没有更多工具调用。本轮循环结束。UI 停止显示 "Thinking..."。
10. **用户交互：**

    - 用户看到最终消息和更新后的提示符，准备输入下一条命令。其磁盘上的 `utils.ts` 文件已被修改。
