---
title: "Claude Code 最佳实践"
linkTitle: "最佳实践"
date: 2026-12-02
originalTitle: "Best practices for Claude Code"
sourceUrl: "https://code.claude.com/docs/en/best-practices"
altUrls: ["https://www.anthropic.com/engineering/claude-code-best-practices"]
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 上下文工程, 扩展机制, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。工程博客旧文「Claude Code best practices」的地址现重定向到这一页，按同一篇处理。原文存为 original.md。已翻译。

**内容摘要**：页面围绕四类问题组织：补充 Claude 看不到的信息（保持 CLAUDE.md 简短、按目录划定规则、把团队流程放进 skills、接入工具）、给 Claude 一个可运行的通过/失败检查、对不能有例外的规则做强制、调整默认值。核心区分是非确定性指令（提示词、CLAUDE.md、skills）与确定性指令（hooks、deny 规则、managed settings、沙箱）；CLAUDE.md 反复强调仍被忽略的行应改为 hook。检查可通过提示、/goal、Stop hook（退出码 2 阻止结束，连续阻止八次后放行）或 /code-review 的全新 subagent 实现。文中说明 subagent 的收益与成本（主要是 token）、用 haiku 模型和只读工具降低成本，并给出无人值守运行的五个检查问题、claude -p 脚本化、/loop 与 /schedule、git worktree 并行及 /batch 拆成 5 到 30 个单元。

**保留理由**：从使用侧总结 harness 提供的确定性机制与模型自主决策的边界，并列出 subagent 成本、无人值守运行、并行 worktree 的具体做法。

---

Claude Code 最佳实践

> 更充分地利用 Claude Code：告诉 Claude 它看不到的信息，给它一个可以运行的检查，并强制那些不能有例外的规则。

Claude Code 的设计使得在大多数情况下，你在新会话中的第一个普通提示词就已经做了正确的事，不需要你做任何设置。

例如：

* 为了让命令无需你逐条批准就能运行，新的终端与 VS Code 会话以[自动模式（auto mode）](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)启动。
* 为了让主对话保持专注、同时让独立工作并行进行，Claude 会把工作委派给子代理（subagents），只在必要时才来确认。
* 为了让你不必操心就能让长会话持续下去，对话会在上下文窗口填满之前自动压缩（compaction）。

本页讲的是默认值不够用的时候该怎么办。这种情况通常出现在你的项目有一些 Claude 仅凭代码看不到的知识、规则或约束时：

* 只存在于某个人脑子里的部署流程
* 一个绝不能读取的文件
* 一项必须通过、否则不算完成的检查
* 一个你必须控制在其之下的预算

任何默认值都无法知道这些关于你项目的事情，所以这正是你花少量精力做设置能获得回报的地方。

当一次会话没有按你的预期进行时，几乎总是下面几种情况之一：

* Claude 做出来的东西和你想的不一样，或者它必须在每次会话开始时重新发现同一个事实。它缺少的是无法从读仓库中获得的信息。见[告诉 Claude 它看不到的信息](#tell-claude-what-it-cant-see)。
* Claude 说完成了，其实还差一点，通常是因为它没有办法检查自己的工作。见[给 Claude 一个可运行的检查](#give-claude-a-check-to-run)。
* Claude 做了在这个仓库里绝不能发生的事，或者跳过了必须总是发生的一步。仅靠提示词无法保证这两者中的任何一个。见[强制那些不能有例外的规则](#enforce-the-rules-that-cant-have-exceptions)。
* Claude 做对了，但花的时间、token 或权限提示比这项任务值得的更多。见[更改默认值](#change-a-default)。

[让 Claude 在你不在时运行](#let-claude-run-without-you)把同样的四点应用到无人值守的运行上，[你可以不再做的事](#what-you-can-stop-doing)列出了当前模型已经让其变得多余的建议。

> [!NOTE]
>
> 面向整个团队的设置放在另一页：[为你的组织设置 Claude Code](https://code.claude.com/docs/en/admin-setup.md)。

## 确定性指令与非确定性指令

你给 Claude Code 的每一条指令都属于以下两类之一：

1. 非确定性：你写下指令，由 Claude（模型）来读。这可以是你的提示词、`CLAUDE.md`，或者一个技能（skill）。然后由模型决定如何处理这条信息。它通常会同从你的指令，当前的模型也很擅长在上下文不多的情况下理解你的意图，但并*不保证*它会遵循你的指令。
2. 确定性：你配置指令，由 Claude Code（harness）*必须*执行。这可以是钩子（hook）、拒绝规则（deny rule）或托管设置（managed setting）。无论模型决定做什么，Claude Code 每次都会执行它。

Claude Code 中的大多数东西都有这两种形态：

| | 非确定性（Claude 决定） | 确定性（Claude Code 强制执行） |
| :- | :- | :- |
| 做什么 | 你的提示词、`CLAUDE.md`、Claude 自己取用的技能 | 钩子，以及哪些技能只能由你启动 |
| 能碰什么 | 自动模式的分类器 | 拒绝规则、[严格模式](https://code.claude.com/docs/en/sandboxing.md#turn-off-the-retry-with-strict-sandbox-mode)下的沙箱（sandbox）、托管设置 |
| 何时算完成 | 要求提供证据、`/goal`、`/code-review` | 测试、类型检查、`Stop` 钩子、CI |
| 花多少 | 思考力度（effort）等级、Claude 自己的节奏 | 配合 `-p` 使用 `--max-turns` 或 [`--max-budget-usd`](https://code.claude.com/docs/en/cli-reference)，你设置的[支出上限](https://code.claude.com/docs/en/costs.md) |
| 谁有最终决定权 | Claude 对自己所做工作的总结 | 分支保护、批准合并的人 |

大多数时候，你希望由 Claude 来决定。几乎每条准则都有例外，而当前的模型很擅长读懂眼前的代码，判断某条准则是否适合当时的情况。面对实际的代码，Claude 通常比你事先写下的规则更有条件做出这个判断。

确定性那一类，用于你希望确保某些事情*总是*发生（或从不发生）、无论模型怎么决定的时候。这不必是什么惊天动地的事。自动模式已经会[拦下惊天动地的事](https://code.claude.com/docs/en/permission-modes.md#what-the-classifier-blocks-by-default)，比如生产部署或覆盖别人工作的强制推送。它通常是一些*你的*项目特有的东西，而且可以随你希望多小众就多小众：

* 绝不修改 `src/gen/` 里生成的客户端
* 创建文件后总是运行许可证头脚本

这两条你本可以写成 `CLAUDE.md` 或提示词里的一行，Claude 几乎每次都会遵循。但无论你把措辞写得多强硬，Claude 在某一轮是否遵循那一行，仍然由 Claude 说了算。

> [!TIP]
>
> 如果你不断给 `CLAUDE.md` 里的某一行加强调，Claude 仍然漏掉它，这说明那一行应该放进钩子。反过来也一样：如果你为仅仅属于偏好的事情写了钩子，删掉它们，让 Claude 来决定。

## 告诉 Claude 它看不到的信息

> [!TIP]
>
> 只写下 Claude 通过读仓库找不到的东西，或者它在每次会话中都要花时间重新发现的东西。

Claude 每开始一项任务都会先读你的代码，而当前的模型*非常*擅长这件事。它们会找到你的文件布局、你的约定、你的测试框架以及现有组件的构建方式，通常比你解释得还快。这意味着你以为需要为它写下来的东西，大部分它已经知道了。

它找不到的，是那些从来就不在仓库里的信息：

* 你的团队在会议上做出的决定
* 只存在于某个人脑子里的部署流程
* 你的集成测试所需的环境变量

还有一些信息*确实*在仓库里，但要花几分钟挖掘才能找到，而 Claude 在每次会话开始时都得重新挖一遍。

在你为 Claude 写下任何东西之前，有一个很好的检验方法：

1. 它能通过读代码找到这个吗？
2. 它真的会去找吗？

如果两个答案都是肯定的，就不要写。

### 写具体的提示词

具体的提示词之所以有帮助，原因相同：它给了 Claude 它本来没有的信息。如果你点明文件、描述症状，并在一开始就说清「修好了」是什么样子，通常就能省掉之后一轮纠正。

在两个都合理的方案之间做取舍也是同样道理：Claude 无法从代码里读出这种偏好，所以如果你在意它选哪一个，就一开始说出来。

| 不要这样写 | 试着这样写 |
| :- | :- |
| *「修一下登录的 bug」* | *「用户反馈会话超时后登录失败。看看 src/auth/ 里的 token 刷新，写一个能复现的失败测试，然后修好它」* |
| *「加一个日历组件」* | *「沿用 HotDogWidget.php 里的模式，做一个日历组件，可以选月份并在年份之间翻页。不要引入新库」* |

如果你已经有了 Claude 需要的东西，直接交给它，而不是描述它：

* 一个文件：输入 `@` 加路径，把[文件内容](https://code.claude.com/docs/en/common-workflows.md#reference-files-and-directories)包含进你的消息。
* 一张图片：把设计稿或报错的截图粘贴到提示词里。
* 命令输出：从你的 shell 里用 `cat error.log | claude -p "what's going on here"` 管道传进去。

`think step by step` 或 `be thorough` 这类短语只是普通的提示词文本，不是关键词。控制 Claude 思考多深入的主要手段是[思考力度等级](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)，[更改模型与思考力度](#change-the-model-and-effort)会讲到它。这类措辞仍然可以在其力度等级之内推动 Claude，但不会把它提升到该等级之上。

有一个短语确实仍然有用，就是 `be ambitious`。Claude 倾向于保守地理解请求，只做满足它的最小改动，因为它看不到你期望的规模有多大。当你想要更完整的版本、处理了边界情况、包含了自然的后续工作时，就直说：

```text
build the settings page from the mockup. be ambitious: empty and error states, the save flow wired up, keyboard navigation, not just the layout
```

（译注：意为「照着原型图做设置页。要有野心：空状态和错误状态、把保存流程接上、键盘导航，而不只是布局」。）

这是在告诉 Claude 范围，而范围只有你知道，而不是告诉它该多努力思考。

而当你是在探索、而不是修某个具体东西时，像 `what would you improve in this file?` 这种含糊的提示词完全没问题。你会在过程中多纠正一点，这就是这种做法的取舍。

### 先和 Claude 一起头脑风暴

当你还不知道自己到底想要什么时，不必在提示之前把一切想清楚。让 Claude 来采访你：

```text
I want to add rate limiting to the public API but haven't thought it through yet. Interview me until you could write the spec, then write it to SPEC.md.
```

（译注：意为「我想给公共 API 加上限流，但还没想清楚。采访我，直到你能写出规格说明，然后写到 SPEC.md」。）

Claude 会针对你还没敲定的部分回来问你选择题：按用户限流还是按 key 限流、超过限额的请求怎么办、哪些不在范围内。它会一直问，直到答案能凑成一份规格说明。

`SPEC.md` 存在之后，开一个新会话来基于它构建，这样构建开始时就有一个干净的上下文和一份书面的完成定义。它也是你之后在[给 Claude 一个可运行的检查](#give-claude-a-check-to-run)里让审查者对照的那份文件。

### 保持 CLAUDE.md 简短

Claude Code 会把 [`CLAUDE.md`](https://code.claude.com/docs/en/memory) 加载进每个会话，这意味着其中的每一行在*每一项*任务中都会占用 Claude 的一点注意力，不管该行是否相关。所以这个文件只应放 Claude 无法从代码本身推断出来的内容：

* 在这个仓库里如何确认工作：确切的测试、类型检查和 lint 命令，以及如何运行单个测试文件
* 代码有误导性的地方：到处都有但新代码绝不能照抄的旧模式，或者看起来没用、其实在用的目录
* 不在仓库里的决定：团队最终选定了哪个错误处理助手、部署如何进行、什么需要做迁移评审
* 任何你已经纠正过两次的东西

通过这个检验的 `CLAUDE.md` 自然很短：

```markdown CLAUDE.md
# Commands
- Install: pnpm install
- Run one test file: pnpm vitest run path/to/file.test.ts
- Typecheck: pnpm tsc --noEmit

# Conventions
- Use the error helpers in src/lib/errors.ts, never throw raw strings
- src/legacy/ is still live but don't copy its patterns into new code

# Gotchas
- Integration tests need DATABASE_URL set, see .env.example
```

在会话中运行 [`/context all`](https://code.claude.com/docs/en/commands#all-commands) 来确认 Claude 加载了这个文件。

注意，类型检查那一行只有命令。Claude 需要知道这个命令，这样它才能在过程中检查自己的工作。如果你还想让 Claude Code 在 Claude 结束前*强制执行*一次通过的类型检查，那是 [`Stop` 钩子](#enforce-the-check-with-a-stop-hook)的活儿。在这个文件里写 `Always typecheck before you finish` 这样一行，大多数时候有效，但不是每次都有效。

你不必从零开始写这个文件：

* `/init` 会从你的代码库生成一个初始版本。此后的工作主要就是删行。[记忆指南](https://code.claude.com/docs/en/memory.md#write-effective-instructions)建议保持在 200 行以内。
* `/doctor` 会建议删掉 Claude [已经能从代码中推断出来](https://code.claude.com/docs/en/memory.md#my-claude-md-is-too-large)的内容。
* `/doctor prompt-audit` 会标出那些为旧模型编写的、指向已不存在文件的、或[相互矛盾](https://code.claude.com/docs/en/memory.md#audit-your-instruction-files)的指令。

你的个人偏好放进 `CLAUDE.local.md` 而不是 `CLAUDE.md`，并把这个文件加进 `.gitignore`，让它不进入仓库。

> [!NOTE]
>
> 如果 Claude 一直忽略 `CLAUDE.md` 里*确实*存在的一行，加个 IMPORTANT 多半也修不好。要么文件已经长到那一行被淹没了，要么那一行是一条不能有例外的规则，那它就属于[钩子](#enforce-the-rules-that-cant-have-exceptions)。

### 把规则限定在代码库的某一部分

如果一条规则只在代码库的某一部分才有意义，就把它放进 [`.claude/rules/`](https://code.claude.com/docs/en/memory#path-specific-rules) 并加 `paths:` 过滤条件，这样它只在 Claude 真正在那里工作时才加载。例如，这个 `.claude/rules/api.md` 只为 `src/api/` 下的 TypeScript 文件加载：

```markdown .claude/rules/api.md
---
paths:
  - "src/api/**/*.ts"
---
- Validate request bodies with the zod schemas in src/api/schemas/, don't hand-roll checks
- Every new endpoint needs an entry in openapi.yaml, CI fails without it
```

### 把团队流程放进技能

能力更强的模型懂得更多工程知识，但它不知道*你的*团队怎么做发布、你的事故处理手册写了什么，或者你希望 API 文档怎么写。这类知识放进[技能（skill）](https://code.claude.com/docs/en/skills.md)：一段流程或一份团队知识，保存在 `.claude/skills/<name>/SKILL.md`。

对这类内容来说，技能对上下文的占用也比 `CLAUDE.md` 轻。对于 Claude 能自行启动的技能，它在每个会话中只看到名称和描述，只有在任务需要时才[读取完整文件](https://code.claude.com/docs/en/skills.md#skill-content-lifecycle)。放在技能里的一段冗长发布流程，不会像放在 `CLAUDE.md` 里那样压在你无关的 bug 修复上。

> [!NOTE]
>
> `CLAUDE.md` 的规则同样适用于技能：只写下 Claude 自己找不到的东西。

对于有副作用的工作流，比如真的执行那次发布，加上 `disable-model-invocation: true`。这样 Claude [就无法自行启动这个技能](https://code.claude.com/docs/en/skills.md#control-who-invokes-a-skill)，只有你自己输入 `/release` 时它才会运行。保存为 `.claude/skills/release/SKILL.md`，可能长这样：

```markdown .claude/skills/release/SKILL.md
---
name: release
description: Cut a new release. Bumps the version, writes the changelog entry, tags it and pushes the tag so CI can publish.
disable-model-invocation: true
---
1. Make sure you're on main with a clean tree. If not, stop and ask.
2. Run `pnpm changeset version` and commit the result.
3. Summarize the PRs merged since the last tag into CHANGELOG.md, one line each, user-facing changes only.
4. Tag `v<new version>` and push the tag. CI publishes from there, never publish from your machine.
```

### 接入 Claude 需要的工具

Claude 看不到的东西里，有些完全活在另一个系统中，比如你的问题追踪器或错误看板。如果那个系统有 CLI，通常这是最省事的接入方式。例如，装好并登录 `gh` 之后，Claude 就会开拉取请求、读评审意见，不需要你做任何解释。对于它没见过的 CLI，把 `--help` 指给它就够了。

对于没有 CLI 的系统，还有 [MCP](https://code.claude.com/docs/en/mcp.md)。你可以从 shell 里添加一个服务器：

```bash
claude mcp add --transport http notion https://mcp.notion.com/mcp
```

之后在会话里 `/mcp` 下就能看到这个服务器。已连接的服务器即使在你不用它们的时候，也会把工具名称和说明加进上下文，所以值得在那里[关掉你不需要的](https://code.claude.com/docs/en/mcp.md#disable-a-server-without-removing-it)。

另外，如果你使用带类型的语言，[代码智能插件](https://code.claude.com/docs/en/plugins/code-intelligence.md)能让 Claude 直接跳到某个定义，而不必翻很多文件去找。

## 给 Claude 一个可运行的检查

Claude 在工作看起来完成时就停下了。如果它没有任何可以运行的东西来告诉它工作是否*真的*完成了，「看起来完成」就是它唯一的依据。实践中，这就让你成了测试套件，每个错误都留在那里，直到你碰巧发现。

如果你给它一个能返回通过或失败的东西，Claude 就能自己闭合这个循环。它做出修改，运行检查，如果有什么坏了，它读输出、修好，再运行检查。

> [!TIP]
>
> 给 Claude 一个它可以运行、会返回通过或失败的东西。一旦有了这个，它就能自己继续下去，你不需要盯着。

检查几乎可以是任何东西，只要 Claude 能读懂结果：

* 一个测试文件
* 一次构建的退出码
* 一个 linter
* 一个把输出与基准文件（fixture）做比对的脚本
* 一张[浏览器截图](https://code.claude.com/docs/en/chrome.md)，与原型图并排

如果你的仓库已经有其中任何一样东西，你 `CLAUDE.md` 中最有用的一行就是运行它的命令。

检查做得多严格由你决定。选项从完全由 Claude 自行判断，一直到由 Claude Code 强制执行：

* 写在提示词里：`run the auth tests after, and keep going until they pass`。由 Claude 自己决定何时满意。这适用于任何任务，今天就能用，不需要任何设置。
* 作为目标：[`/goal all tests in tests/auth pass and lint is clean`](https://code.claude.com/docs/en/goal) 设定一个条件，由另一个模型在每一轮之后对照对话检查，Claude 会一直继续直到满足条件。你很少需要在会话中亲自用它。它对于长时间的后台运行很重要：在这些运行中，Claude 有时会在还有未完成事项时就以进度总结结束一轮，而目标会把它送回去。
* 作为 Stop 钩子：[`Stop` 钩子](https://code.claude.com/docs/en/hooks#stop)每当 Claude 试图结束自己那一轮时就会运行你的脚本，如果脚本以退出码 2 结束，就把 Claude 送回工作。这一种由 Claude Code（harness）强制执行，所以这一轮在类型检查通过或达到[阻止上限](https://code.claude.com/docs/en/hooks.md#stop-input)之前不会结束。后面有一个[示例](#enforce-the-check-with-a-stop-hook)。
* 由没有写这段代码的人来做：在终端中，[`/code-review`](https://code.claude.com/docs/en/code-review-local) 会由一个从未见过你对话的全新子代理审查差异。它不会被写出这段代码的推理所左右。

无论你选哪种方式，都要向 Claude 要*证据*：它运行的命令和输出，或者截图。只说「所有测试都通过了」提供的信息很少，而读输出比你亲自重跑检查更快。对于你没在看的会话，这也是你仅有的证据。

> [!TIP]
>
> Claude 说完成之后，你还可以在会话中运行 [`/verify`](https://code.claude.com/docs/en/skills#run-and-verify-your-app)，它会构建并运行应用、查看结果。这能抓住测试和类型检查漏掉的那类问题。

### 对照你的规格做审查

如果你更希望审查是拿工作去对照你的计划，而不是泛泛地找 bug，那就自己写审查提示词：

```text
use a subagent to review the rate limiter diff against SPEC.md, check every requirement is implemented and the listed edge cases have tests, report gaps that affect correctness and skip style
```

（译注：意为「用一个子代理对照 SPEC.md 审查限流器的差异，检查每个需求都已实现、列出的边界情况都有测试，只报告影响正确性的缺口，跳过风格问题」。）

> [!NOTE]
>
> 不要删掉那段提示词里的 `skip style` 部分。一个被要求找问题的审查者总会找到*一些*问题。如果你把每条发现都改掉，最终会多出一些抽象层，以及为不可能发生的情况写的测试。

### 用 Stop 钩子强制执行检查

类型检查规则的 `Stop` 钩子版本是 `.claude/settings.json` 里的几行。退出码 2 才是阻止停止的关键。命令打印到 stderr 的任何内容都会作为「还不能结束」的理由回传给 Claude，这也是编译器输出被重定向到那里的原因：

```json .claude/settings.json
{
  "hooks": {
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "pnpm tsc --noEmit 1>&2 || exit 2" }
        ]
      }
    ]
  }
}
```

想看看它如何工作，就让 Claude 做一个破坏类型的改动：它不会结束，而是拿回编译器错误，继续干到 `tsc` 通过为止。如果这个钩子[连续八次阻止停止](https://code.claude.com/docs/en/hooks.md#stop-input)且其间没有工具调用，Claude Code 会越过下一次阻止，结束这一轮。要抬高上限，设置 [`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`](https://code.claude.com/docs/en/env-vars)。

## 强制那些不能有例外的规则

> [!TIP]
>
> 如果某件事必须每次都发生，就把它做成钩子、拒绝规则或托管设置。`CLAUDE.md` 是用来写准则的，而 Claude 有权判定某条准则不适用。

拿你今天可能写在 `CLAUDE.md` 里的三条规则来说：`Never read .env`、`Always run the formatter after editing`、`Don't touch the migrations folder`。Claude 几乎每次都会遵循。对于少数「几乎」不够好的情况，把它们从 `CLAUDE.md` 移出去，放进由 Claude Code（harness）自己应用的配置里。从那以后，结果就不再取决于模型记得什么或决定了什么。

### 用钩子强制步骤

[钩子](https://code.claude.com/docs/en/hooks-guide.md)会在 Claude 循环中的固定时点运行你自己的东西：工具调用之前或之后、Claude 试图停止时、会话开始时，等等。这个「东西」可以是：

* 一条 shell 命令（最常见的情况）
* 向一个 HTTP 端点发 POST
* 对你的某个 MCP 服务器发起工具调用
* 一个 [`prompt` 或 `agent` 钩子](https://code.claude.com/docs/en/hooks#hook-handler-fields)，让一个模型来做决定

`prompt` 或 `agent` 钩子是让*另一个模型*做决定，所以它也不是确定性的。要真正强制执行，请用 `command`、`http` 或 `mcp_tool` 钩子，并在钩子本身崩溃或超时的情况下也应该停止该动作时加上 [`onFailure: "block"`](https://code.claude.com/docs/en/hooks#block-the-action-when-a-hook-fails)。比如对于扫描提交中密钥的钩子，你宁愿阻止这次提交，也不愿在扫描器宕机时让它未经扫描就通过。

下面是把格式化规则写成 `PostToolUse` 钩子。它在每次 `Edit` 或 `Write` 之后运行，而 Claude 是否记得这条规则已经不再重要，因为运行它的不是 Claude：

```json .claude/settings.json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown \"$f\"" }
        ]
      }
    ]
  }
}
```

要检验这个钩子，就让 Claude 往一个 Prettier 会格式化的文件里加一行缩进很差的代码。保存后的文件回来时缩进已被修正。

迁移目录的规则变成一个 [`PreToolUse` 钩子](https://code.claude.com/docs/en/hooks-guide#block-edits-to-protected-files)，对 `migrations/` 下的任何路径以退出码 2 结束。你不必自己写它：`write a hook that blocks edits to the migrations folder` 可以直接作为提示词使用，`/hooks` 会显示结果。不过别过度：钩子是给*零*例外的规则用的，而 `Prefer named exports` 有很多例外，所以那一条还是留在 `CLAUDE.md` 里。

### 用权限规则和沙箱限制访问

[权限规则](https://code.claude.com/docs/en/permissions.md)决定 Claude 可以运行、读取和抓取什么。`deny` 规则在每种权限模式下都成立，包括自动模式和 `bypassPermissions`，这正是 `.env` 规则应该放在那里面的原因：

```json .claude/settings.json
{
  "permissions": {
    "allow": ["Bash(pnpm tsc --noEmit)"],
    "ask": ["Bash(git push *)"],
    "deny": ["Read(./.env)", "Read(./.env.local)", "Read(./secrets/**)"]
  }
}
```

要检验这些 `deny` 规则，就让 Claude 用 `Read` 工具打开 `.env`。Claude Code 会阻止这次调用。

规则匹配的是工具调用，而不是意图，所以值得了解边界在哪里：

* Claude Code 也会把 `Read` 规则应用到[某些 Bash 命令](https://code.claude.com/docs/en/permissions.md#what-read-and-edit-rules-cover)，比如 `cat .env`。
* 这条规则不适用于打开该文件的脚本。
* 针对某个域名的 `WebFetch` 拒绝规则对 `curl` 到同一域名没有任何作用，除非开启了沙箱。

如果要在操作系统层面限制文件系统或网络访问，在会话中用 `/sandbox` 开启[沙箱](https://code.claude.com/docs/en/sandboxing.md)。它会在 macOS、Linux 和 WSL2 上限制 Claude 的 shell 命令，并且[会一并采用你的 `Read` 拒绝规则和 `WebFetch(domain:...)` 规则](https://code.claude.com/docs/en/sandboxing#permission-rules)，所以对于任何与安全相关的事情，你两者都要。

默认情况下，Claude 仍然可以请求在沙箱之外重试被阻止的命令，这个请求会走正常的权限流程。[严格沙箱模式](https://code.claude.com/docs/en/sandboxing.md#turn-off-the-retry-with-strict-sandbox-mode)位于 `/sandbox` 的**覆盖（Overrides）**标签页中，会关闭这种重试。

> [!WARNING]
>
> 自动模式是一个对每个动作做判断的分类器模型，而不是硬性规则。它很擅长这件事，但和任何判断一样，它也可能出错。你还可以调整它把什么视为有风险，你的组织也可以完全关掉它，所以你的「绝不」规则应该放在拒绝规则或钩子里。

### 选择规则适用于谁

规则放在哪里，决定了它适用于谁：

* `.claude/settings.local.json` 和 `~/.claude/settings.json` 只属于你。当你为某条命令选择 **Yes, and don't ask again** 时，Claude Code 会把那条规则保存到本地文件。
* `.claude/settings.json` 以及其中的钩子属于仓库。你一旦提交它们，它们就适用于在这个仓库里工作的所有人。其中的拒绝规则立即生效。其中的 `allow` 规则要等到每个人为该文件夹接受[信任对话框](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder)之后才生效，而[工作区信任](https://code.claude.com/docs/en/hooks.md#workspace-trust)也决定了其中的钩子何时开始在他们机器上运行。
* [托管设置](https://code.claude.com/docs/en/managed-settings.md)属于组织。它们来自管理控制台、MDM 或 `managed-settings.json` 文件，任何个人设置文件都无法覆盖它们，这使它们成为安全团队策略的唯一去处。如果你就是设置它们的人，见[为你的组织设置 Claude Code](https://code.claude.com/docs/en/admin-setup.md)。

无论范围如何，都要让强制执行的集合保持小。每个钩子和拒绝规则偶尔都会在本不该触发时触发，而且每一个都需要有人维护。如果你发现自己已经有四十个了，其中大多数可能只是 Claude 本可以自行权衡的偏好。

## 更改默认值

> [!TIP]
>
> 默认值足够好，可以放着不动，直到某项任务花掉的时间、token 或打断次数超出应有水平。当这种情况发生时，在会话中运行 `/usage` 看看花在了哪里。

新会话已经替你做了几个决定：

* 交互式终端和 VS Code 会话以自动模式启动。
* 在大多数套餐和提供商上，它运行[中等思考力度的 Claude Opus 5.5](https://code.claude.com/docs/en/model-config.md#default-model-setting)。
* 当它看到理由时，会把工作委派给子代理。
* 对话变长时它会压缩对话。

大多数时候你从不会想到这些。当某项任务确实花了超出应有的代价时，通常就是这四者之一造成的。

### 更改权限模式

权限范围的两端都有代价：

* **手动模式（Manual mode）**：你自己批准每一次编辑和每一条非只读的命令。安全，但到了第十个提示之后，你就开始不看内容就批准了，而且你离开键盘时什么都不会推进。
* **`bypassPermissions`**：批准你的拒绝规则和询问规则未覆盖的一切，这只有在一次性容器里才说得通。

[自动模式](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode)处在两者之间，而交互式终端和 VS Code 会话[就是从它开始](https://code.claude.com/docs/en/permission-modes.md#which-mode-a-session-starts-in)。Claude 不会为常规批准停下来，而一个单独的分类器模型会在动作运行前[按固定顺序](https://code.claude.com/docs/en/permission-modes.md#how-the-classifier-evaluates-actions)检查它们。它专注于[那些你会希望有人拦下的事情](https://code.claude.com/docs/en/permission-modes.md#what-the-classifier-blocks-by-default)：

* `curl | bash`
* 生产部署和迁移
* 覆盖别人工作的强制推送
* 把敏感数据发往外部端点
* 看起来由 Claude 读到的内容而非你驱动的动作

当自动模式阻止某个动作时，你会收到通知，该动作会出现在 `/permissions` 的**最近被阻止（Recently blocked）**下，你可以在那里[批准该动作，让 Claude 可以重试](https://code.claude.com/docs/en/auto-mode-config.md#review-denials)。在[连续三次阻止](https://code.claude.com/docs/en/permission-modes.md#when-auto-mode-falls-back)（或总共二十次）之后，自动模式会暂停，回到询问你的状态。

沙箱仍然会限制[它所包裹的 shell 命令](https://code.claude.com/docs/en/sandboxing.md#what-runs-outside-the-sandbox)。

> [!NOTE]
>
> 你也可以在对话中说 `don't push until I've reviewed`，分类器[会把它当作阻止信号](https://code.claude.com/docs/en/permission-modes.md#boundaries-you-state-in-conversation)。但这仍然是模型在读记录，而且这句话在对话压缩时可能丢失，所以任何重要的事情都应该放进拒绝规则。

相反的问题，是分类器反复阻止在你环境里属于常规的事情。与其每次都手动批准，不如把它加进 `autoMode.allow`，或者在[自动模式配置](https://code.claude.com/docs/en/auto-mode-config.md)中描述你可信的基础设施。它用的是平实的英文而不是模式，而 [`/auto-mode-setup`](https://code.claude.com/docs/en/auto-mode-config#generate-environment-entries) 可以根据你的项目和最近的会话替你起草 `environment` 部分：

```json ~/.claude/settings.json
{
  "autoMode": {
    "environment": [
      "$defaults",
      "Source control: github.com/example-org and every repo under it",
      "Trusted internal domains: *.internal.example.com"
    ],
    "allow": [
      "$defaults",
      "Deploying to the staging namespace is fine, it's isolated from production and resets nightly"
    ]
  }
}
```

> [!WARNING]
>
> 你设置的每个列表里都要保留 `"$defaults"`，因为如果没有它，你的条目会[替换掉](https://code.claude.com/docs/en/auto-mode-config.md#override-the-block-and-allow-rules)该列表的内置规则，而不是加到它们之上。你可能会失去 `environment` 中的内置上下文、`allow` 中的例外，以及 `soft_deny` 中对强制推送和生产部署的阻止。
>
> `autoMode` 配置块还必须放在 `~/.claude/settings.json` 而不是项目里，因为分类器会忽略项目设置中的 `autoMode`。

如果你更希望在每次编辑和命令发生之前看到它们，在会话中按 `Shift+Tab` 可以循环切换权限模式，包括手动模式，或者从 shell 里用 `claude --permission-mode manual` 启动。如果手动模式之后询问太频繁，`/fewer-permission-prompts` 会扫描你最近的对话记录，找出常见的只读 Bash 和 MCP 调用，并把它们加进 `.claude/settings.json` 的允许列表。

### 更改模型与思考力度

[思考力度](https://code.claude.com/docs/en/model-config.md#adjust-effort-level)是控制 Claude 思考多长时间的主要手段，它取代了过去人们用提示词措辞所做的大部分事情。Claude Fable 5.2、Opus 5.5、Sonnet 5.5 和 Haiku 5.5 默认使用 `medium`，对于范围明确的日常功能开发已经足够。在会话中用 `/effort` 调整它的时机有：

* 当做对取决于一些容易忽略的情况时，用 `/effort high` 或 `/effort xhigh` 提高它。想想你没写的代码里的 bug、一个不稳定的测试，或者一次 schema 变更，Claude 必须找出旧结构的所有读取方。Claude 此后会在回答前检查更多边界情况、验证更多自己的工作，额外的时间和 token 就花在这里。
* 当你在快速来回、而且每个结果反正都要审阅时，用 `/effort low` 降低它：头脑风暴、初稿、跨几个文件的重命名。Claude 会更快给你一个起点，而既然每一步都由你把握方向，额外的深思除了让你多等之外也改变不了多少。
* 把 `max` 留给一个你想让 Claude 独立攻克的难题，比如寻找安全漏洞。在普通任务上它容易想得太多，所以你为一个可能并不比 `high` 更好的答案付出更多。
* 当只有下一条消息需要时，比如在其他常规工作中夹着一个棘手的问题，就在那条提示词里放 [`ultrathink`](https://code.claude.com/docs/en/model-config#use-ultrathink-for-one-off-deep-reasoning)，而不要改设置。

至于模型本身，默认的 Opus 5.5 能很好地处理大多数编码工作，而 Sonnet 在常规工作上花费更低。要使用 [Claude Fable 5.2](https://code.claude.com/docs/en/model-config.md#work-with-fable)，运行 `/model fable`。Haiku 适合做简单工作的子代理。[模型配置](https://code.claude.com/docs/en/model-config.md)列出了各套餐和提供商的完整清单。

### 了解子代理的成本

Claude 会自行把工作委派给[子代理](https://code.claude.com/docs/en/sub-agents.md)：

* 大范围的代码库搜索交给内置的 Explore 代理。
* 在 fork 模式（默认）开启时，附带任务会被[分叉出去](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation)。
* 它启动的子代理默认在后台运行，所以你的主对话继续推进。

你很少需要主动要求这些，但了解你能得到什么、付出什么代价是有帮助的。

子代理在以下情况下是划算的：

* 同时运行几块独立的工作，让整个任务更快完成
* 把冗长的输出（比如完整的测试运行或大范围搜索）挡在主对话之外，否则它会跟着你度过会话余下的时间
* 得到一个没见过代码是如何写成的审查者
* 给某项任务比主会话更少的工具，比如一个能读但不能改的审查者

它们的代价主要是 token，因为每个子代理都会发出自己的请求，而这些请求与你的主对话计入同一份用量。有时也包括时间：全新的子代理首先要收集你的对话已经拥有的上下文，所以最终可能比在你这里做这项任务*更慢*。

而且默认情况下，用的是同一个模型（或更小的模型）做同样的任务。你从中得到的是并行性或一双新的眼睛，而不是更聪明的答案。

要在它们身上少花钱：

* 如果子代理的工作很简单，比如收集导入了某个模块的文件、或者检查文档里的链接，就在它的定义里设置 [`model: haiku`](https://code.claude.com/docs/en/sub-agents#choose-a-model)。这类工作不需要更大的模型，而 Haiku 每次请求便宜很多。
* 要求返回简短的摘要，这样二十条结果也不会把你的上下文填满。
* 查看 `/usage`，了解每种类型的子代理占你用量的多大份额，从而判断哪些是物有所值的。
* 给 `.claude/agents/` 里的自定义子代理只配 `tools: Read, Grep, Glob`。这样它就是一个什么都改不了的审查者，而这个限制由 Claude Code 强制执行，而不是在提示词里请求。

那个审查者就是一个短文件，`.claude/agents/reviewer.md`：

```markdown .claude/agents/reviewer.md
---
name: reviewer
description: Reviews changed files against the spec they were built from. Use after implementing a feature, before opening the PR.
tools: Read, Grep, Glob
---
You're reviewing code you didn't write. Compare the changed files against the spec you're given,
check that every requirement is implemented and the listed edge cases have tests,
and report only the gaps that affect correctness. Skip style.
```

让 Claude `have the reviewer compare the rate limiter against SPEC.md`，缺口就会回到你的会话里，Claude 可以在那里修好它们。

### 控制成本与上下文

在大多数当前模型上都有 1M token 的窗口，并且[自动压缩](https://code.claude.com/docs/en/model-config.md#default-auto-compact-thresholds)会在窗口填满前发生，所以你很少会用尽上下文。不过，你仍然可能为不需要的上下文*付费*。每个请求都会发送整个对话，所以一个已经积累了三个不相关任务的会话，在第四个任务的每一轮都会重新读一遍这三个任务。在[缓存还热时这有折扣](https://code.claude.com/docs/en/costs.md#why-usage-climbs-in-a-long-session)，一旦缓存过期就是全价。

[`/usage`](https://code.claude.com/docs/en/costs) 是第一个该看的地方。在 Pro、Max、Ultra、Team 和 Enterprise 上，它会按技能、子代理、插件和 MCP 服务器拆分你的用量。它还会在长上下文或频繁缓存未命中这类模式占到用量的 10% 以上时发出提示。由此出发，通常的修法有：

* 在不相关的任务之间用 `/clear`。它不花什么钱，而且能让下一个任务不必继续为上一个任务的历史付费。`/clear oauth-migration` 会给你要离开的会话命名，方便你以后再回来。
* 带焦点使用 `/compact`，比如 `/compact keep the API changes and the test commands`。在长会话中，`/compact` 本身就是个大请求，因为它要读整个对话来做总结，缓存过期后更是如此。
* 留意后台工作：一个 `/loop`、目标在每一轮之后的检查，以及 Claude 自己的子代理，都会在你没有输入的时候持续发出请求。

> [!NOTE]
>
> [提示缓存（prompt cache）](https://code.claude.com/docs/en/prompt-caching.md)在订阅上大约持续一小时，在 API 密钥、云提供商或用量额度上则是五分钟。子代理默认是五分钟，除非你改动它。
>
> 在一小时缓存下，超过约 200K token 的会话若闲置，会在缓存过期前不久被压缩，所以午饭之后你是从摘要继续的。如果你完全不需要这段历史，开一个新会话仍然更便宜。

## 把握会话的方向

> [!TIP]
>
> 盯住第一分钟，Claude 一跑偏就按 `Esc`，纠正两次失败后运行 `/clear` 写一个更好的提示词，而不是来第三次。

再多的配置也替代不了盯住第一分钟、在 Claude 跑向你不想要的方向时插手。相关的控制只有几个，值得牢记：

* `Esc` 会在动作中途停下 Claude，并保留到目前为止的一切，所以你可以重定向而不丢失工作。
* `/rewind`，或者在空提示符上连按两次 `Esc`，会打开[回退菜单](https://code.claude.com/docs/en/checkpointing.md#rewind-and-summarize)，在那里你可以把代码、对话或两者回退到更早的提示词。这让先尝试更大胆的做法、不成再回退变得低风险。同一个菜单也可以在对话变得陈旧时总结其中一部分。
* `/clear` 重新开始。如果你已经纠正同一件事两次而它还是错的，第三次纠正多半只是给一个已经包含两次失败尝试的对话再添一笔，让 Claude 继续反复读它。`/clear` 加上一条融入你所学到的东西的新提示词，几乎每次效果都更好。

> [!WARNING]
>
> 检查点（checkpoint）覆盖 Claude 在主对话中用其自有文件工具编辑过的文件，所以只被 Bash 命令碰过的文件[不会被恢复](https://code.claude.com/docs/en/checkpointing.md#bash-command-changes-not-tracked)。它们与 git 并行工作，而不是取代 git。

还有两个较小的： [`/btw`](https://code.claude.com/docs/en/interactive-mode#side-questions-with-%2Fbtw) 可以回答一个简短的问题，而不往历史里加任何东西。而对于跨越好几天的工作，在会话里 `/rename oauth-migration` 给它命名，之后从你的 shell 用 [`claude --resume oauth-migration`](https://code.claude.com/docs/en/sessions#resume-by-session-id-or-name) 就能把它接回来，检查点也包括在内。`claude --continue` 恢复最近的一个。

## 让 Claude 在你不在时运行

> [!TIP]
>
> 在运行进入无人值守之前，确保它知道完成是什么样子、能检查自己的工作、且只能碰它该碰的东西。给它加上轮数或支出上限，并让一个人在最后批准结果。

一旦你不在旁边抓错，本页的每件事都更重要一点。你在看着的时候，Claude 漏掉一些上下文不是什么大事：你在一两条消息之内就注意到了，然后告诉它。而在你睡前启动的一次运行里，没有人告诉它，你第二天早上才发现它整夜都在错误的前提上构建。

在你让一项任务自行运行之前，值得带着那个具体任务过一遍这五个问题：

1. 它知道完成是什么样子吗？一个目标条件、一份规格文件，或者一个它必须变绿的失败测试。
2. 它能检查自己的工作吗？测试套件、一个 `Stop` 钩子、某种审查步骤。
3. 它被允许碰什么？权限规则、`dontAsk`、沙箱、一个工作树、它唯一可以推送的那条分支。
4. 什么能让它停下来？`--max-turns`、`--max-budget-usd`、一个支出上限。
5. 结果去哪里，由谁签字确认？一个 PR、一条评论或一份总结，然后由一个人批准合并、部署，或任何其他无法收回的事。

一旦跑起来，Claude 就会自己把一项长任务推进到底。仍然由你负责的部分是：启动它、确定这次「完成」意味着什么，以及最后批准合并。

### 从脚本运行 Claude

[`claude -p "prompt"`](https://code.claude.com/docs/en/headless) 运行一次后退出，Claude Code 就这样进入 CI 作业、git 钩子和 shell 循环。

在脚本里，你几乎总还想要几个额外的标志：

* [`--bare`](https://code.claude.com/docs/en/headless#start-faster-with-bare-mode) 会跳过你的钩子、技能、插件、MCP 服务器，以及仓库和主目录中的 `CLAUDE.md` 文件。它也不使用你的 claude.ai 登录：认证来自 `ANTHROPIC_API_KEY`、你用 `--settings` 传入的文件中的 `apiKeyHelper`，或你的云提供商凭证。
* `--append-system-prompt`、`--mcp-config` 和 `--settings` 显式传入这次运行*确实*需要的东西。你用 `--settings` 传入的钩子[在 `--bare` 下不会运行](https://code.claude.com/docs/en/headless#start-faster-with-bare-mode)，所以不要对需要它们的运行使用 `--bare`。
* `--allowedTools` 预先批准它的工具，而 [`--permission-mode dontAsk`](https://code.claude.com/docs/en/permission-modes#allow-only-pre-approved-tools-with-dontask-mode) 会拒绝其他任何本来会弹出提示的东西。
* `--output-format json` 给你一个可解析的结果对象，而 `stream-json` 配合 `--verbose` 会随着事件发生流式输出。

合在一起，看起来像这样：

```bash
for file in $(cat files.txt); do
  claude --bare -p "Migrate $file to the new logger API and commit. Reply OK or FAIL." \
    --allowedTools "Read,Edit,Bash(git add *),Bash(git commit *)" \
    --permission-mode dontAsk \
    --max-turns 20
done
```

一次运行结束时，Claude 会回复 `OK` 或 `FAIL`，而达到轮数上限的运行则会以错误退出。先拿三个文件试试，看看哪里出了问题，修好提示词，然后再跑其余的。

如果你传入 `--permission-mode auto`，自动模式也能与 `-p` 一起使用。在非交互式运行中，分类器的阻止会拒绝那一个动作，Claude 继续往下走，而且反复的阻止不会像在终端里那样暂停运行。在依赖它之前，请先读[那里的阈值如何适用](https://code.claude.com/docs/en/permission-modes.md#repeated-block-thresholds)。

### 按计划或按事件启动运行

一旦运行起来，Claude 可以自己处理剩下的事。它唯一不能做的是决定*启动*，所以必须由某个东西来启动：你、一个定时器，或者一个事件，比如失败的 CI 检查或一个新的 PR。

在一个已打开的会话里，这个「东西」是 [`/loop`](https://code.claude.com/docs/en/scheduled-tasks#run-a-prompt-repeatedly-with-%2Floop)，它按间隔重复一条提示词：

```text
/loop 15m check CI on this branch, and if it's red pull the failing job's log, fix it and push
```

（译注：意为「每 15 分钟检查这条分支上的 CI，如果是红的就拉取失败作业的日志，修好并推送」。）

每次运行都是同一个会话中的又一轮，所以不要在一个长对话里让它一直跑着。对于任何应该在你笔记本合上时也发生的事，[`/schedule`](https://code.claude.com/docs/en/routines#create-from-the-cli) 会设置一个按定时器运行的[云计划任务](https://code.claude.com/docs/en/routines.md)。它需要 claude.ai 登录，而不是 API 密钥。你可以请 Claude 添加一个 GitHub 事件触发器，或者在 [claude.ai/code/routines](https://claude.ai/code/routines) 添加一个 API 触发器。

> [!WARNING]
>
> 在你让一个云计划任务持续运行之前，先用[该任务无法绕过的 GitHub 分支规则](https://code.claude.com/docs/en/routines.md#repositories-and-branch-permissions)保护 `main`。并且，在信任任何新东西无人值守运行之前，先观察它最初几次运行。

### 并行运行多个会话

当你同时有几块独立的工作在进行时，给每一块各自的一份检出，这样修改就不会互相冲突。[`claude -w feature-auth`](https://code.claude.com/docs/en/worktrees#start-claude-in-a-worktree) 会在一个新的工作树（worktree）中启动会话，[桌面应用](https://code.claude.com/docs/en/desktop.md#work-in-parallel-with-sessions)可以并排运行多个这样的会话，而[云会话](https://code.claude.com/docs/en/claude-code-on-the-web.md)则在云端而不是你的机器上运行它们。

工作树是一份全新的检出，这意味着像 `.env` 这样被 gitignore 的文件不在那里，依赖也没有安装。对于前者，把你需要的被 gitignore 的文件列在仓库根目录的 [`.worktreeinclude`](https://code.claude.com/docs/en/worktrees#copy-gitignored-files-into-worktrees) 里（语法与 `.gitignore` 相同），Claude Code 会把它们复制进它创建的每个工作树：

```text .worktreeinclude
.env
.env.local
config/dev-credentials.json
```

请只放小文件：它是复制而不是链接，所以把 `node_modules` 放进去意味着每个工作树都要完整复制一份。对于大目录，可以用 [`worktree.symlinkDirectories`](https://code.claude.com/docs/en/settings-reference#worktree-symlinkdirectories) 设置，或者把安装命令放进 `CLAUDE.md`，让 Claude 每次在新的检出中启动时自己运行。

你很少需要自己清理这些东西：

* 当你退出一个未命名的工作树会话时，如果 `git status` 是干净的且没有新的提交，Claude Code [可以用 git 删除它创建的工作树](https://code.claude.com/docs/en/worktrees.md#clean-up-worktrees)。否则，或者如果你用 [`-n` 或 `/rename`](https://code.claude.com/docs/en/sessions#name-your-sessions) 给会话命了名，Claude Code 会先询问。
* 被遗留下的子代理和后台会话工作树，在存在时间超过 `cleanupPeriodDays` 且没有未完成的工作之后，[可以被自动删除](https://code.claude.com/docs/en/worktrees.md#clean-up-subagent-and-background-session-worktrees)。

> [!NOTE]
>
> `claude -p --worktree` 的运行需要你自己清理，因为它退出时不会询问。用 `git worktree remove <path>` 删除这些工作树，如果 git 因为工作树被锁定而拒绝，先运行 `git worktree unlock <path>`。

对于跨许多文件的一处大型机械式修改，[`/batch migrate every handler to the v2 response helpers`](https://code.claude.com/docs/en/commands) 会把工作拆成 5 到 30 个单元，并向你展示计划。你批准之后，每个单元得到自己的工作树，开一个 PR 或报告发生了什么。从你的 shell 里，[`claude agents`](https://code.claude.com/docs/en/agent-view)（仍是研究预览）为你提供一个屏幕，查看你机器上所有在后台运行的东西。

第二个会话也是你能得到的最省事的独立审查者。一个会话写限流器，另一个审查 `@src/middleware/rateLimiter.ts`，却没有看着它被写出来，然后你把发现粘回第一个会话。思路和 `/code-review` 相同，只是由你来传消息。

## 你可以不再做的事

下面这些每一条在写下时都是好建议。大多数是针对模型当时还无法可靠做到的事情的变通办法，而模型后来已经赶上来了。如果你还有几条成了习惯，以下是为什么可以放心丢掉它们。

| 旧建议 | 为什么过时了 |
| :- | :- |
| 上下文窗口是你主要的约束，要积极地管理它 | 大多数当前模型有 1M token 的窗口，而且压缩会自动发生，所以用尽是很少见的。任务之间用 `/clear` 仍然值得做，因为聚焦的上下文能给你更好的答案、花费也更少。 |
| 给 Claude 总是漏掉的指令加上 IMPORTANT 或全大写 | 旧模型有时需要这种强调。当前的模型会遵循一行平实措辞，而堆砌强调多半只会让 Claude 过度套用这条规则。如果是一条不能变通的规则，把它变成钩子或拒绝规则。如果这一行在一份长文件里被淹没了，那这份文件需要更短。 |
| 用子代理来保护你的上下文窗口 | 上下文用尽很少再是问题了。子代理对于并行工作、把嘈杂输出挡在视线之外、以及独立审查仍然很好用，但这些每一项都要额外花 token。 |
| 委派给子代理来得到更好的答案 | 把同样的任务交给子代理不会让答案更好。全新的审查者确实有帮助，因为它没见过你的推理，而这是另一回事，不是委派。 |
| 在提示词里写 `think hard`、`think harder`、`be thorough` | 思考力度才是控制这些的手段。这些短语是普通的提示词文本，会在其力度等级之内推动 Claude，而不是把它提高的关键词。`ultrathink` 仍然有效：它在那一轮请求更深入的推理，而不触动你的力度设置。 |
| 告诉 Claude 继续干、循环到完成为止、别偷懒 | 当前的模型通常不需要别人说就会把一项已商定的任务推进下去，而这类话更可能造成过度劳作，而不是修好一次停滞。给 Claude 一个要通过的检查是另一回事，而且仍然值得做。如果一次运行确实提前停了，就说 `continue`，而对于没人在看的运行，`/goal` 或 `Stop` 钩子会强制执行它。 |
| 在 `CLAUDE.md` 里描述你的架构和文件布局 | Claude 自己会读仓库。只写下不在里面的东西。 |

如果本页的其他任何建议开始让你觉得像做无用功，这大概也是个信号，说明它该进这张表了。

## 相关资源

* [Claude Code 如何工作](https://code.claude.com/docs/en/how-claude-code-works.md)：循环、工具，以及启动时加载什么
* [探索上下文窗口](https://code.claude.com/docs/en/context-window.md)：会话中什么占用空间、何时加载
* [扩展 Claude Code](https://code.claude.com/docs/en/features-overview.md)：在技能、钩子、MCP、子代理和插件之间做选择
* [选择权限模式](https://code.claude.com/docs/en/permission-modes.md)与[配置权限](https://code.claude.com/docs/en/permissions.md)
* [有效地管理成本](https://code.claude.com/docs/en/costs.md)
* [以编程方式运行 Claude Code](https://code.claude.com/docs/en/headless.md)与[用云计划任务自动化工作](https://code.claude.com/docs/en/routines.md)
* 面向团队负责人和管理员：[为你的组织设置 Claude Code](https://code.claude.com/docs/en/admin-setup.md)
