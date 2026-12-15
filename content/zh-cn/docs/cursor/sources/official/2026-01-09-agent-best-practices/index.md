---
title: "使用编码 Agent 的最佳实践"
linkTitle: "Agent 最佳实践"
date: 2026-01-09
originalTitle: "Best practices for coding with agents"
sourceUrl: "https://cursor.com/blog/agent-best-practices"
author: "Lee Robinson"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [协作流程, 上下文工程, 扩展机制, 多智能体]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：Cursor 的 Lee Robinson 总结使用 Cursor agent 的最佳实践：agent harness 由指令、工具和模型三部分组成，并强调先规划再编码，使用 Plan Mode 研究代码库、提出澄清问题并生成可编辑的 Markdown 计划。上下文管理方面建议让 agent 自行搜索、区分何时继续或新建对话，并用 @Chats 引用过去的内容；扩展机制包括 `.cursor/rules/` 中的 Rules 和按需加载的 Skills，文中还给出用 stop hook 让 agent 持续迭代直到完成的示例。工作流部分涵盖测试驱动开发、代码库理解、Git 命令、代码审查、用 git worktrees 并行运行多 agent 与多模型对比、委派给云端 agent，以及用 Debug Mode 处理疑难 bug。文中提到 Agent Skills 目前仅在 nightly 发布通道提供。

**保留理由**：系统整理了 Cursor Agent 的规划、上下文管理、Rules 与 Skills、并行和云端工作流等实践细节与配置示例。

---

使用编码智能体的最佳实践

Lee Robinson

编码智能体（coding agents）正在改变软件的构建方式。

模型现在可以连续运行数小时，完成雄心勃勃的多文件重构，并反复迭代直到测试通过。但要充分利用智能体，需要理解它们如何工作并形成新的模式。

本指南介绍使用 Cursor 智能体的技巧。无论你是刚接触智能体编码，还是想了解我们团队如何使用 Cursor，我们都会介绍使用编码智能体的最佳实践。

## 理解代理套件

代理套件（agent harness）由三个组件构成：

1. **指令（Instructions）**：引导智能体行为的系统提示词和规则
2. **工具（Tools）**：文件编辑、代码库搜索、终端执行等
3. **模型（Model）**：你为任务选择的智能体模型

Cursor 的代理套件会为我们支持的每个模型编排这些组件。我们根据内部评测（evals）和外部基准测试，为每个前沿模型专门[调优指令](https://cursor.com/blog/codex-model-harness)和[工具](https://cursor.com/blog/semsearch)。

套件之所以重要，是因为不同的模型对相同的提示词反应不同。一个在面向 shell 的工作流上大量训练的模型可能更偏好 `grep` 而非专用的搜索工具。另一个模型可能需要明确指示才会在编辑后调用 lint 工具。Cursor 的智能体会替你处理这些，因此当新模型发布时，你可以专注于构建软件。

## 从计划开始

你能做出的最有影响力的改变是在编码之前先做计划。

芝加哥大学的一项[研究](https://cursor.com/blog/productivity)发现，经验丰富的开发者更有可能在生成代码之前先做计划。做计划会迫使你清晰思考要构建什么，并给智能体具体的目标去努力。

### 使用 Plan Mode

在智能体输入框中按 `Shift+Tab` 切换 Plan Mode。智能体不会立即编写代码，而是会：

1. 研究你的代码库以查找相关文件
2. 就你的需求提出澄清问题
3. 创建包含文件路径和代码引用的详细实现计划
4. 等待你批准后再开始构建

Plan Mode 的实际效果：智能体提出澄清问题并创建一份可审核的计划。

计划会以 Markdown 文件的形式打开，你可以直接编辑，删除不必要的步骤、调整方法，或补充智能体遗漏的上下文。

> **提示：** 点击「Save to workspace」把计划保存到 `.cursor/plans/`。这会为你的团队创建设文档，便于恢复被中断的工作，并为未来处理同一功能的智能体提供上下文。

并非每个任务都需要详细的计划。对于快速更改或你已经做过很多次的任务，直接让智能体开始即可。

### 从计划重新开始

有时智能体构建出的东西不符合你的期望。与其尝试通过后续提示来修复它，不如回到计划。

还原这些更改，把计划细化到更具体地说明你的需求，然后再次运行。这通常比修复进行中的智能体更快，而且结果更干净。

## 管理上下文

随着你越来越习惯由智能体编写代码，你的工作就变成给每个智能体提供完成任务所需的上下文。

### 让智能体自己查找上下文

你不需要在提示词中手动标记每个文件。

Cursor 的智能体拥有强大的[搜索工具](https://cursor.com/blog/semsearch)，并按需获取上下文。当你询问「认证流程」时，即使你的提示词中没有这些确切的词，智能体也会通过 `grep` 和语义搜索找到相关文件。

即时 grep 让智能体在毫秒级搜索你的代码库。

保持简单：如果你知道确切的文件，就标记它；如果不知道，智能体自己会找到。加入无关文件可能会让智能体搞不清什么才是重要的。

Cursor 的智能体还有一些有用的工具，比如 `@Branch`，让你能给智能体提供当前工作内容的上下文。「审查这个分支上的更改」或「我正在做什么？」成为让智能体了解当前任务的自然方式。

### 何时开始新对话

最常见的问题之一是：我应该继续这个对话还是重新开始？

**在以下情况开始新对话：**

- 你正在转向不同的任务或功能
- 智能体似乎困惑或不断犯同样的错误
- 你已经完成了一个逻辑工作单元

**在以下情况继续对话：**

- 你正在迭代同一个功能
- 智能体需要讨论中较早的上下文
- 你正在调试它刚刚构建的东西

长对话可能导致智能体失去专注。经过多轮对话和摘要后，上下文会累积噪声，智能体可能分心或切换到无关任务。如果你注意到智能体的效率下降，就该开始新对话了。

### 引用过去的工作

当你开始新对话时，使用 `@Chats` 引用先前的工作，而不是复制粘贴整个对话。智能体可以从聊天记录中有选择地读取，只引入它需要的上下文。

这比复制整个对话更高效。

![引用过去的聊天，从先前的对话中引入上下文](images/img-01-166cb5.jpg)

## 扩展智能体

Cursor 提供两种主要方式来自定义智能体行为：用于适用于每次对话的静态上下文的 **Rules**，以及用于智能体在相关时使用的动态能力的 **Skills**。

### Rules：项目的静态上下文

Rules 提供持久的指令，塑造智能体与你的代码协作的方式。把它们看作始终开启的上下文，智能体在每次对话开始时都会看到。

在 `.cursor/rules/` 中创建 Markdown 文件作为规则：

```
# Commands

- `npm run build`: Build the project
- `npm run typecheck`: Run the typechecker
- `npm run test`: Run tests (prefer single test files for speed)

# Code style

- Use ES modules (import/export), not CommonJS (require)
- Destructure imports when possible: `import { foo } from 'bar'`
- See `components/Button.tsx` for canonical component structure

# Workflow

- Always typecheck after making a series of code changes
- API routes go in `app/api/` following existing patterns
```

保持规则聚焦于要点：要运行的命令、要遵循的模式，以及代码库中规范示例的指针。引用文件而不是复制其内容；这样能让规则保持简短，并防止它们在代码变化时过时。

规则中应避免：

- 复制完整的风格指南（改用 linter）
- 记录每一个可能的命令（智能体了解常见工具）
- 为很少适用的边界情况添加指令

> **提示：** 从简单开始。只有当你注意到智能体反复犯同样的错误时，才添加规则。在理解自己的模式之前不要过度优化。

把规则检入 git，让整个团队受益。当你看到智能体犯错时，更新规则。你甚至可以在 GitHub issue 或 PR 上标记 `@cursor`，让智能体替你更新规则。

### Skills：动态能力和工作流

[Agent Skills](https://cursor.com/docs/skills) 扩展智能体可以做的事情。技能打包领域专属知识、工作流和脚本，智能体可以在相关时调用它们。

技能定义在 `SKILL.md` 文件中，可以包括：

- **自定义命令**：在智能体输入框中用 `/` 触发的可复用工作流
- **钩子（Hooks）**：在智能体操作之前或之后运行的脚本
- **领域知识**：针对特定任务的指令，智能体可以按需引入

与始终包含的 Rules 不同，Skills 在智能体判断它们相关时才动态加载。这能让你的上下文窗口保持干净，同时让智能体可以使用专门化的能力。

### 示例：长时间运行的智能体循环

一种强大的模式是使用技能创建长时间运行的智能体，反复迭代直到达成目标。下面介绍如何构建一个让智能体持续工作直到所有测试通过的钩子。

首先，在 `.cursor/hooks.json` 中配置钩子：

```
{
  "version": 1,
  "hooks": {
    "stop": [{ "command": "bun run .cursor/hooks/grind.ts" }]
  }
}
```

钩子脚本（`.cursor/hooks/grind.ts`）从 stdin 接收上下文，并返回一个 `followup_message` 来继续循环：

```
import { readFileSync, existsSync } from "fs";

interface StopHookInput {
  conversation_id: string;
  status: "completed" | "aborted" | "error";
  loop_count: number;
}

const input: StopHookInput = await Bun.stdin.json();
const MAX_ITERATIONS = 5;

if (input.status !== "completed" || input.loop_count >= MAX_ITERATIONS) {
  console.log(JSON.stringify({}));
  process.exit(0);
}

const scratchpad = existsSync(".cursor/scratchpad.md")
  ? readFileSync(".cursor/scratchpad.md", "utf-8")
  : "";

if (scratchpad.includes("DONE")) {
  console.log(JSON.stringify({}));
} else {
  console.log(JSON.stringify({
    followup_message: `[Iteration ${input.loop_count + 1}/${MAX_ITERATIONS}] Continue working. Update .cursor/scratchpad.md with DONE when complete.`
  }));
}
```

这种模式适用于：

- 运行（并修复）直到所有测试通过
- 迭代 UI 直到它与设计稿一致
- 任何成功与否可验证的目标导向任务

> **提示：** 带钩子的技能可以与安全工具、密钥管理器和可观测性平台集成。合作伙伴集成见[钩子文档](https://cursor.com/docs/hooks)。

> Agent Skills 目前仅在 nightly 发布通道中提供。打开 Cursor 设置，选择 Beta，然后把更新通道设为 Nightly 并重启。

除了编码，你还可以把智能体连接到你日常使用的其他工具。[MCP（Model Context Protocol，模型上下文协议）](https://cursor.com/marketplace)让智能体可以读取 Slack 消息、调查 Datadog 日志、调试 Sentry 的错误、查询数据库等等。

## 包含图片

智能体可以直接处理你提示词中的图片。粘贴截图、拖入设计文件，或引用图片路径。

### 从设计到代码

粘贴一张设计稿，让智能体实现它。智能体可以看到图片，并匹配布局、颜色和间距。你也可以使用 [Figma MCP 服务器](https://cursor.com/marketplace/figma)。

### 可视化调试

对错误状态或意外 UI 截图，让智能体调查。这通常比用文字描述问题更快。

智能体还可以控制浏览器来自己截图、测试应用并验证视觉更改。详情见[浏览器文档](https://cursor.com/docs/agent/tools/browser)。

浏览器侧边栏让你可以同时设计和编写代码。

## 常见工作流

以下是在不同类型任务中都表现良好的智能体模式。

### 测试驱动开发

智能体可以编写代码、运行测试并自动迭代：

1. **让智能体根据预期的输入/输出对编写测试**。明确说明你在做 TDD，这样它就不会为尚不存在的功能创建模拟实现。
2. **告诉智能体运行测试并确认测试失败**。明确说明此阶段不要编写实现代码。
3. **提交测试**（当你对测试满意时）。
4. **让智能体编写能通过测试的代码**，并指示它不要修改测试。告诉它持续迭代直到所有测试通过。
5. **提交实现**（当你对更改满意时）。

当智能体有一个明确的迭代目标时表现最好。测试让智能体能够做出更改、评估结果，并逐步改进直到成功。

### 代码库理解

在熟悉新代码库时，用智能体来学习和探索。提出你会向队友提出的同样问题：

- 「这个项目里的日志是如何工作的？」
- 「我如何添加一个新的 API 端点？」
- 「`CustomerOnboardingFlow` 处理了哪些边界情况？」
- 「为什么我们在第 1738 行调用 `setUser()` 而不是 `createUser()`？」

智能体同时使用 `grep` 和语义搜索来浏览代码库并寻找答案。这是在陌生代码上快速上手的最快方式之一。

### Git 工作流

智能体可以搜索 git 历史、解决合并冲突，并自动化你的 git 工作流。

例如，一个负责提交、推送并打开拉取请求的 `/pr` 命令：

```
Create a pull request for the current changes.

1. Look at the staged and unstaged changes with `git diff`
2. Write a clear commit message based on what changed
3. Commit and push to the current branch
4. Use `gh pr create` to open a pull request with title/description
5. Return the PR URL when done
```

命令非常适合你每天多次运行的工作流。把它们作为 Markdown 文件存储在 `.cursor/commands/` 中并检入 git，让整个团队都能使用。

我们使用的其他命令示例：

- `/fix-issue [number]`：用 `gh issue view` 获取 issue 详情，找到相关代码，实现修复并打开 PR
- `/review`：运行 linter、检查常见问题，并总结可能需要关注的地方
- `/update-deps`：检查过时的依赖并逐个更新，每次更新后运行测试

智能体可以自主使用这些命令，因此你可以用一次 `/` 调用委派多步骤工作流。

## 审查代码

AI 生成的代码需要审查，Cursor 提供多种选择。

### 在生成过程中

观察智能体的工作。diff 视图会实时显示更改。如果你看到智能体方向不对，点击 **Stop** 取消并重新引导。

### 智能体审查

智能体完成后，点击 **Review** → **Find Issues** 运行一次专门的审查。智能体会逐行分析提议的编辑并标记潜在问题。

对于所有本地更改，打开 Source Control 标签页并运行 Agent Review，与你的主分支进行比较。

AI 代码审查直接在 Cursor 中查找并修复 bug。

### 用于拉取请求的 Bugbot

推送到源代码管理以获得拉取请求的自动审查。[Bugbot](https://cursor.com/docs/bugbot) 在每个 PR 上应用高级分析来尽早发现问题并建议改进。

### 架构图

对于重大更改，让智能体生成架构图。可以试着这样提示：「Create a Mermaid diagram showing the data flow for our authentication system, including OAuth providers, session management, and token refresh.」这些图对文档很有用，并且能在代码审查之前揭示架构问题。

## 并行运行智能体

Cursor 让并行运行许多智能体变得容易，而且它们不会相互干扰。我们发现，让多个模型尝试同一个问题并挑选最好的结果，可以显著改善最终输出，尤其是在较难的任务上。

### 原生 worktree 支持

Cursor 会为并行智能体自动创建和管理 [git worktree](https://cursor.com/docs/configuration/worktrees)。每个智能体在自己的 worktree 中运行，拥有隔离的文件和更改，因此两个智能体可以同时编辑、构建和测试代码而不会互相踩踏。

要在 worktree 中运行智能体，从智能体下拉菜单中选择 worktree 选项。智能体完成后，点击 **Apply** 把它的更改合并回你的工作分支。

### 同时运行多个模型

一种强大的模式是同时在多个模型上运行相同的提示词。从下拉菜单中选择多个模型，提交你的提示词，并排比较结果。Cursor 还会建议它认为最好的解决方案。

![多智能体评判显示 Cursor 推荐哪个方案](images/img-02-1b0750.jpg)

这尤其适用于：

- 不同模型可能采取不同方法的难题
- 比较不同模型系列的代码质量
- 查找某个模型可能遗漏的边界情况

并行运行许多智能体时，配置通知和声音，以便你知道它们何时完成。

## 委派给云端智能体

云端智能体非常适合那些你原本会加到待办清单里的任务：

- 在忙别的事情时冒出来的 bug 修复
- 对近期代码更改的重构
- 为现有代码生成测试
- 文档更新

你可以根据任务在本地智能体和云端智能体之间切换。从 [cursor.com/agents](https://cursor.com/agents)、Cursor 编辑器或手机启动云端智能体。当你离开电脑时，可以从网页或移动端查看会话进度。云端智能体在远程沙箱中运行，因此你可以合上笔记本电脑，稍后再查看结果。

![Cursor Agents 执行编码和研究任务的看板视图。](images/img-03-0ce5f2.jpg)

从 cursor.com/agents 管理多个云端智能体

以下是云端智能体的底层工作方式：

1. 描述任务和任何相关上下文
2. 智能体克隆你的仓库并创建一个分支
3. 它自主工作，完成后打开一个拉取请求
4. 完成后你会收到通知（通过 Slack、电子邮件或网页界面）
5. 审查更改并在准备好时合并

> **提示：** 你可以在 Slack 中用「@Cursor」触发智能体。[了解更多](https://cursor.com/docs/integrations/slack)。

## 用 Debug Mode 处理棘手的 bug

当标准的智能体交互难以解决某个 bug 时，Debug Mode 提供了一种不同的方法。

Debug Mode 不会猜测修复方法，而是：

1. 生成关于可能哪里出错的多个假设
2. 用日志语句对你的代码进行插桩
3. 要求你复现 bug 并同时收集运行时数据
4. 分析实际行为以精确定位根因
5. 基于证据进行有针对性的修复

![智能体下拉菜单中的 Debug Mode](images/img-04-d7e62d.jpg)

这最适合：

- 你能复现但弄不明白的 bug
- 竞态条件和时序问题
- 性能问题和内存泄漏
- 曾经正常工作的功能出现回归

关键是要提供关于如何复现问题的详细上下文。你越具体，智能体添加的插桩就越有用。

## 发展你的工作流

从智能体中获得最多收益的开发者有几个共同特点：

**他们编写具体的提示词。** 智能体的成功率会随着指令具体而显著提高。对比「为 auth.ts 添加测试」与「为 auth.ts 编写一个覆盖登出边界情况的测试用例，使用 `__tests__/` 中的模式并避免 mock」。

**他们会迭代自己的配置。** 从简单开始。只有当你注意到智能体反复犯同样的错误时才添加规则。只有在你弄清想要重复的工作流之后才添加命令。在理解自己的模式之前不要过度优化。

**他们仔细审查。** AI 生成的代码可能看起来正确，实际上却有微妙的错误。阅读 diff 并仔细审查。智能体工作得越快，你的审查流程就越重要。

**他们提供可验证的目标。** 智能体无法修复它不知道的问题。使用类型化语言、配置 linter 并编写测试。给智能体明确的信号来判断更改是否正确。

**他们把智能体当作有能力的协作者。** 请求计划。要求解释。对你不喜欢的方法提出反对。

智能体正在快速进步。虽然这些模式会随着新模型而演变，但我们希望这能帮助你在今天使用编码智能体时更有成效。

从 [Cursor 的智能体](https://cursor.com/download)开始，尝试这些技巧。
