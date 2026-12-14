---
title: "Claude 如何记住你的项目"
linkTitle: "记忆与 CLAUDE.md"
date: 2026-12-02
originalTitle: "How Claude remembers your project"
sourceUrl: "https://code.claude.com/docs/en/memory"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：每个会话从全新的上下文窗口开始，跨会话的知识由两种机制携带：用户编写的 CLAUDE.md，以及 Claude 自己记录的 auto memory。CLAUDE.md 可放在托管策略、用户、项目、本地四种位置，启动目录及其上层目录的文件在启动时按从根到当前目录的顺序拼接载入，子目录的文件在 Claude 读取该目录文件时按需载入；文档建议每个文件不超过 200 行，支持 `@path` 导入和带 `paths` 前置元数据的 `.claude/rules/` 规则。仓库只有 `AGENTS.md` 而没有 CLAUDE.md 时，Claude Code 会读取 AGENTS.md（需 v2.1.277 或更高版本）。auto memory 默认开启，保存 user、feedback、project、reference 四类笔记到 `~/.claude/projects/<project>/memory/`，启动时载入 `MEMORY.md` 的前 200 行或 25KB，主题文件按需读取。CLAUDE.md 和 auto memory 只是上下文而非强制配置，需要强制时应使用 PreToolUse hook。

**保留理由**：具体说明 CLAUDE.md 的分层与加载顺序、AGENTS.md 兼容规则，以及 auto memory 的存储结构和启动时的载入上限，是研究上下文管理和记忆机制的核心资料。

---

How Claude remembers your project

> 用 CLAUDE.md 或 AGENTS.md 文件给 Claude 持久的指令，并让 Claude 通过自动记忆（auto memory）自行积累学到的东西。

每个 Claude Code 会话都从一个全新的上下文窗口开始。CLAUDE.md 文件和自动记忆负责让知识跨会话延续：

* **CLAUDE.md 文件**：你编写的指令，用于给 Claude 持久的上下文。Claude 也可以读取仓库的 [`AGENTS.md` 文件](#agents-md)来代替 CLAUDE.md
* **自动记忆**：Claude 根据你的纠正和偏好自己写下的笔记

本页介绍如何：

* [编写和组织 CLAUDE.md 文件](#claude-md-files)
* [把已有的 AGENTS.md](#agents-md) 用作项目指令
* 用 `.claude/rules/` [把规则限定到特定文件类型](#organize-rules-with-claude/rules/)
* [配置自动记忆](#auto-memory)，让 Claude 自动记笔记
* 在指令未被遵守时[排查问题](#troubleshoot-memory-issues)

## CLAUDE.md 与自动记忆的对比

当你想引导 Claude 的行为时，使用 CLAUDE.md 文件。自动记忆则让 Claude 从你的纠正中学习，无需你手动投入。

| | CLAUDE.md 文件 | 自动记忆 |
| :- | :- | :- |
| **由谁编写** | 你 | Claude |
| **包含什么** | 指令和规则 | 学到的经验与模式 |
| **范围** | 项目、用户或组织 | 按仓库，跨 worktree 共享 |
| **载入到** | 每个会话 | [开启自动记忆](#enable-or-disable-auto-memory)的会话，最多载入 [`MEMORY.md`](#how-it-works) 的前 200 行或 25KB |
| **用于** | 编码规范、工作流、项目架构 | 你的偏好、你给 Claude 的纠正、Claude 无法从代码中推导出的项目上下文 |

子 agent 也可以维护自己的自动记忆。详情见[子 agent 配置](https://code.claude.com/docs/en/sub-agents.md#enable-persistent-memory)。

Claude 把 CLAUDE.md 文件和自动记忆视为上下文，它们不是强制执行的配置。要无论 Claude 如何决定都阻止某个操作，请改用 [PreToolUse hook](https://code.claude.com/docs/en/hooks-guide.md)。你的指令越具体、越简洁，Claude 遵守得就越稳定。

## CLAUDE.md 文件

CLAUDE.md 文件是 Markdown 文件，为 Claude 提供针对一个项目、你的个人工作流或整个组织的持久指令。你用纯文本编写这些文件，Claude 在每个会话开始时读取它们。如果你的仓库改用 `AGENTS.md`，见 [AGENTS.md](#agents-md)。

### 何时该往 CLAUDE.md 里添加内容

把 CLAUDE.md 当作你写下那些本要反复解释的内容的地方。出现以下情况时就往里添加：

* Claude 第二次犯同样的错误
* 代码评审发现了 Claude 本应知道的、关于这个代码库的事情
* 你在聊天里输入了和上个会话相同的一处纠正或说明
* 一位新同事需要同样的上下文才能上手

只保留 Claude 在每个会话中都应掌握的事实：构建命令、约定、项目布局、「总是做 X」这类规则。如果某条内容是多步流程，或者只对代码库的某一部分有意义，就把它移到 [skill](https://code.claude.com/docs/en/skills.md) 或[按路径限定的规则](#organize-rules-with-claude/rules/)里。[扩展机制概览](https://code.claude.com/docs/en/features-overview.md#build-your-setup-over-time)介绍了每种机制的适用场景。

### 选择 CLAUDE.md 文件的位置

CLAUDE.md 文件可以放在几个位置，每个位置的作用范围不同。下表按加载顺序列出它们，从最宽的范围到最具体的范围，因此一条项目指令会出现在一条用户指令之后。

| 范围 | 位置 | 用途 | 用例示例 | 与谁共享 |
| - | - | - | - | - |
| **托管策略** | • macOS：`/Library/Application Support/ClaudeCode/CLAUDE.md` • Linux 和 WSL：`/etc/claude-code/CLAUDE.md` • Windows：`C:\Program Files\ClaudeCode\CLAUDE.md` | 由 IT/DevOps 管理的组织级指令 | 公司编码规范、安全策略、合规要求 | 组织内所有用户 |
| **用户指令** | `~/.claude/CLAUDE.md` | 适用于所有项目的个人偏好 | 代码风格偏好、个人工具快捷方式 | 只有你（所有项目） |
| **项目指令** | `./CLAUDE.md` 或 `./.claude/CLAUDE.md`。关于何时由 `./AGENTS.md` 取代它们或与它们一同加载，见 [AGENTS.md](#agents-md) | 团队共享的项目指令 | 项目架构、编码规范、常见工作流 | 通过源代码管理共享给团队成员 |
| **本地指令** | `./CLAUDE.local.md` | 个人针对本项目的偏好；添加进 `.gitignore` | 你的沙箱 URL、偏好的测试数据 | 只有你（当前项目） |

工作目录之上各层目录中的 CLAUDE.md 和 CLAUDE.local.md 文件会在启动时载入。子目录中的文件按需载入。何时载入以及完整的解析顺序见 [CLAUDE.md 文件的加载方式](#how-claude-md-files-load)。

对于大型项目，你可以用[项目规则](#organize-rules-with-claude/rules/)把指令拆成按主题划分的文件。规则让你把指令限定到特定的文件类型或子目录。

### 设置项目的 CLAUDE.md

项目 CLAUDE.md 可以存放在 `./CLAUDE.md` 或 `./.claude/CLAUDE.md`。创建这个文件，并加入适用于任何参与该项目的人的指令：构建和测试命令、编码规范、架构决策、命名约定以及常见工作流。这些指令通过版本控制共享，所以应着眼于项目级标准，而不是个人偏好。

要确认文件已被载入，在会话中运行 [`/context all`](https://code.claude.com/docs/en/commands#all-commands)，查看 **Memory files** 下的列表。在[全屏模式](https://code.claude.com/docs/en/fullscreen.md)下，单独运行 `/context` 会把该列表折叠起来。

> [!TIP]
>
> 运行 `/init` 可自动生成一个初始 CLAUDE.md。Claude 会分析你的代码库，创建一个文件，写入它发现的构建命令、测试说明和项目约定。如果已有 CLAUDE.md，`/init` 会提出改进建议，而不是覆盖它。之后再补充 Claude 自己发现不了的指令。
>
> 如果想要一个交互式的多阶段流程，可以在运行 `/init` 前把 `CLAUDE_CODE_NEW_INIT` 环境变量设为 `1`。在 shell 中设置，或在设置文件的 `env` 块中设置，如[设置环境变量](https://code.claude.com/docs/en/env-vars.md#set-environment-variables)所示。设置后，`/init` 会询问要设置哪些产物：CLAUDE.md 文件、skills 和 hooks。然后它会用一个子 agent 探索你的代码库，通过后续提问补齐空白，并在写入任何文件前给出可评审的方案。该变量只改变 `/init` 的运行方式，所以你可以一直保持设置。

### 写出有效的指令

Claude 把 CLAUDE.md 文件当作上下文，而不是强制执行的配置，因此你写指令的方式会影响 Claude 遵守的可靠性。写具体到可验证的指令：

* 用「使用 2 个空格缩进」，而不是「把代码格式弄好」
* 用「提交前运行 `npm test`」，而不是「测试你的改动」
* 用「API handler 放在 `src/api/handlers/`」，而不是「保持文件有条理」

让你的文件简短、有条理、前后一致：

* **篇幅**：每个 CLAUDE.md 文件的目标是 200 行以内。更长的文件消耗更多上下文，并降低遵守程度。把只对代码库一部分有意义的指令移到[按路径限定的规则](#path-specific-rules)，这些规则只在 Claude 处理匹配的文件时载入。[导入](#import-additional-files)有助于组织长文件，但不会降低其上下文开销，因为被导入的文件会同导入它们的 CLAUDE.md 一起载入。
* **结构**：把相关指令归组在 Markdown 标题和项目符号之下。有条理的章节比密集的段落更容易让 Claude 遵循。
* **一致性**：如果两条指令互相矛盾，Claude 可能任意选一条。定期检查你的 CLAUDE.md 文件、子目录中的嵌套 CLAUDE.md 文件以及 [`.claude/rules/`](#organize-rules-with-claude/rules/)，删除过时或冲突的指令。想请 Claude 帮你找出它们，可以[运行指令审计](#audit-your-instruction-files)。

#### 审计你的指令文件

要让 Claude 检查你的指令文件里有没有过时或冲突的内容，在会话中运行 `/doctor prompt-audit`。Claude 会查找诸如为旧模型编写的指令、指向不存在的文件或命令的引用、以及互相矛盾的文件等问题。你会得到一份发现报告，附带建议的修改，在你要求 Claude 应用之前，文件不会有任何改动。

默认情况下，审计覆盖你的 CLAUDE.md、CLAUDE.local.md 和 AGENTS.md 文件，以及 `.claude/` 和 `~/.claude/` 下的 rules、skills、commands、subagents 和输出样式。要改为审计单个文件或目录，传入其路径，例如 `/doctor prompt-audit .claude/skills/deploy`。

审计通过内置的 `/claude-api` skill 运行。如果该 skill 在 [`skillOverrides`](https://code.claude.com/docs/en/skills#override-skill-visibility-from-settings) 中被关闭，或启用了 [`disableBundledSkills`](https://code.claude.com/docs/en/settings-reference#disablebundledskills)，审计就不可用。`/doctor prompt-audit` 需要 Claude Code v2.1.283 或更高版本。

### 导入其他文件

CLAUDE.md 文件可以用 `@path/to/import` 语法导入其他文件。被导入的文件会被展开，并连同引用它们的 CLAUDE.md 一起载入上下文。

相对路径和绝对路径都允许。相对路径相对于包含该导入语句的文件解析，而不是相对于工作目录。被导入的文件可以递归导入其他文件，最大深度为四层。

要导入路径中含空格的文件，在每个空格前加一个反斜杠。没有这些反斜杠时，路径会在第一个空格处结束，即使导入语句独占一行也是如此。用引号包起来的路径根本不会被导入，无论是否加了反斜杠。下面这个导入会从名为 `Design Docs` 的文件夹中载入一个文件：

```text
- API conventions @Design\ Docs/api-conventions.md
```

导入解析会跳过 Markdown 行内代码和围栏代码块。要在 CLAUDE.md 中提及某路径而不导入它，用反引号把它包起来：写 `` `@README` `` 会让文本保持字面形式，而反引号之外的 `@README` 会导入该文件。

要引入 README、package.json 和一个工作流指南，在 CLAUDE.md 中任意位置用 `@` 语法引用它们：

```text
See @README for project overview and @package.json for available npm commands for this project.

# Additional Instructions
- git workflow @docs/git-instructions.md
```

对于不应提交到版本控制的、按项目划分的私人偏好，在项目根目录创建一个 `CLAUDE.local.md`。它会和 `CLAUDE.md` 一起载入，并被同等对待。把 `CLAUDE.local.md` 加入 `.gitignore`，以免被提交。设置了 `CLAUDE_CODE_NEW_INIT=1` 时，运行 `/init` 并选择个人选项就会替你完成这件事。

如果你在同一个仓库的多个 git worktree 中工作，被 gitignore 的 `CLAUDE.local.md` 只存在于你创建它的那个 worktree 里。要在多个 worktree 之间共享个人指令，可以改为从你的主目录导入一个文件：

```text
# Individual Preferences
- @~/.claude/my-project-instructions.md
```

> [!WARNING]
>
> 项目级记忆文件中的导入，如果其路径解析到工作目录之外，就属于外部导入，比如上面的主目录导入。当 Claude Code 在一个项目中第一次遇到外部导入时，会显示一个列出这些文件的批准对话框。如果你拒绝，这些导入会保持禁用，该对话框也不会再出现。
>
> Claude Code 显示这个对话框是为了保护你，避免他人提交到共享项目中的文件带来的影响。用户范围的记忆文件，例如 `~/.claude/CLAUDE.md` 和 `~/.claude/rules/`，是你自己写的文件。除了在你桌面端的 [Cowork](https://claude.com/product/cowork) 会话中，Claude Code 会不经对话框直接载入它们的导入，并像对待你其他个人配置一样信任它们。
>
> 在你桌面端的 Cowork 会话中，用户范围文件里的任何解析到该会话工作目录之外的导入都会被跳过，文件其余部分仍然载入。在这些会话中，它还会跳过本身是符号链接或硬链接的 `~/.claude/CLAUDE.md`，以及指向工作目录之外的符号链接 `~/.claude/rules/` 目录或规则文件。

### CLAUDE.md 文件的加载方式

Claude Code 会从你当前的工作目录及其上每一层目录中载入 `CLAUDE.md` 和 `CLAUDE.local.md`。在 `foo/bar/` 中运行 Claude Code，它会从 `foo/bar/CLAUDE.md`、`foo/CLAUDE.md` 以及它们旁边的任何 `CLAUDE.local.md` 文件中载入指令。

发现的所有文件都会被拼接到上下文中，而不是互相覆盖。在目录树中，内容按从文件系统根向下到你工作目录的顺序排列。以 `foo/bar/` 为例，`foo/CLAUDE.md` 在上下文中出现在 `foo/bar/CLAUDE.md` 之前，因此离你启动 Claude 的位置更近的指令最后被读取。在每个目录内，`CLAUDE.local.md` 追加在 `CLAUDE.md` 之后，因此你的个人笔记是 Claude 在该层级最后读到的内容。

Claude 还会发现在当前工作目录之下各子目录中的 `CLAUDE.md` 和 `CLAUDE.local.md` 文件。这些文件不在启动时载入，而是在 Claude 读取、写入或编辑该子目录中的另一个文件之后，Claude Code 才会载入对应的那一个。这里的读取包括用[算作读取](https://code.claude.com/docs/en/tools-reference.md#edit-tool-behavior)的 Bash 命令查看文件，例如对单个文件执行 `cat` 或 `head`。对于 `.claude/worktrees/` 下某个 worktree 中的文件，见[用 worktree 隔离子 agent](https://code.claude.com/docs/en/worktrees.md#isolate-subagents-with-worktrees)。

如果你在一个大型 monorepo 中工作，其他团队的 CLAUDE.md 文件也会被拾取，可以用 [`claudeMdExcludes`](#exclude-specific-claude-md-files) 跳过它们。根目录与各目录 CLAUDE.md 文件和规则文件的完整布局，见 [Monorepo 与大型仓库](https://code.claude.com/docs/en/large-codebases.md)。

CLAUDE.md 文件中块级 HTML 注释（`<!-- maintainer notes -->`）会在内容注入 Claude 上下文之前被剥除。用它们给人看的维护者留笔记，而不消耗上下文 token。代码块内的注释会保留。当你直接用 Read 工具打开 CLAUDE.md 文件时，注释仍然可见。

#### 从额外目录载入

`--add-dir` 标志让 Claude 可以访问主工作目录之外的额外目录。默认情况下，不会从这些目录载入 CLAUDE.md 文件。

要同时从额外目录载入记忆文件，设置 `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD` 环境变量：

```bash
CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1 claude --add-dir ../shared-config
```

这种内联写法在 Bash 或 Zsh 中只为那一次启动设置变量。要让它在每个会话中都生效，把它加入 `~/.claude/settings.json` 的 `env` 块，如[设置环境变量](https://code.claude.com/docs/en/env-vars.md#set-environment-variables)所示。

设置该变量后，Claude Code 会载入额外目录中的 `CLAUDE.md`、`.claude/CLAUDE.md`、`CLAUDE.local.md` 和 `.claude/rules/*.md` 文件，但设置了 [`paths` 字段](#path-specific-rules)的规则除外。如果你从 [`--setting-sources`](https://code.claude.com/docs/en/cli-reference) 中排除了 `local`，则跳过 `CLAUDE.local.md`。

### 用 `.claude/rules/` 组织规则

对于较大的项目，可以用 `.claude/rules/` 目录把指令组织到多个文件中。这让指令更模块化，也更便于团队维护。规则还可以[限定到特定文件路径](#path-specific-rules)，因而只在 Claude 处理匹配的文件时载入上下文，减少噪声、节省上下文空间。

> [!NOTE]
>
> 规则会在每个会话载入上下文，或在匹配的文件被打开时载入。对于不需要一直放在上下文中的任务专属指令，请改用 [skills](https://code.claude.com/docs/en/skills.md)，它们只在你调用时、或 Claude 判断与你提示相关时才载入。

#### 设置规则

把 Markdown 文件放在项目的 `.claude/rules/` 目录中。每个文件应覆盖一个主题，文件名要有描述性，如 `testing.md` 或 `api-design.md`。所有 `.md` 文件都会被递归发现，所以你可以把规则组织到 `frontend/` 或 `backend/` 这样的子目录中：

```text
your-project/
├── .claude/
│   ├── CLAUDE.md           # Main project instructions
│   └── rules/
│       ├── code-style.md   # Code style guidelines
│       ├── testing.md      # Testing conventions
│       └── security.md     # Security requirements
```

没有 [`paths` 前置元数据](#path-specific-rules)的规则在启动时载入，优先级与 `.claude/CLAUDE.md` 相同。

如果你从 [`--setting-sources`](https://code.claude.com/docs/en/cli-reference) 中排除了 `project`，项目规则会被跳过。在 v2.1.211 之前，按需载入的规则（包括按路径限定的规则和嵌套 `.claude/rules/` 目录中的规则）即使排除了 `project` 也会载入。

#### 按路径限定的规则

规则可以用带 `paths` 字段的 YAML 前置元数据限定到特定文件。这些条件规则只在 Claude 处理与指定模式匹配的文件时生效。

```markdown
---
paths:
  - "src/api/**/*.ts"
---

# API Development Rules

- All API endpoints must include input validation
- Use the standard error response format
- Include OpenAPI documentation comments
```

按路径限定的规则在 Claude 对匹配的文件使用 Read、Write 或 Edit 工具时载入。Claude 用[算作读取](https://code.claude.com/docs/en/tools-reference.md#edit-tool-behavior)的 Bash 命令查看匹配的文件时也会载入，例如对单个文件执行 `cat` 或 `head`。当 Claude 通过指向项目目录的符号链接路径访问文件时（例如在符号链接的检出中），匹配同样有效。

每个模式相对于规则的基准目录：

* **项目规则**：包含该规则所在 `.claude` 文件夹的那个目录
* **[用户级规则](#user-level-rules)**：该会话的[主工作目录](https://code.claude.com/docs/en/permissions.md#working-directories)

要让按路径限定的规则对同级 git worktree 中的文件生效，请在那个 worktree 中启动 Claude Code，或[用 `/cd` 把会话移过去](https://code.claude.com/docs/en/permissions#move-the-session-to-another-directory)。

在 `paths` 字段中使用 glob 模式，可按扩展名、目录或任意组合匹配文件：

| 模式 | 匹配 |
| - | - |
| `**/*.ts` | 基准目录下任意位置的 `.ts` 文件 |
| `src/**/*` | 基准目录 `src/` 下的所有文件 |
| `*.md` | 基准目录下任意位置的 `.md` 文件 |
| `/*.md` | 基准目录下直接位于其中的 `.md` 文件，不含子文件夹中的 |
| `src/components/*.tsx` | 基准目录 `src/components/` 下直接位于其中的 `.tsx` 文件，不含子文件夹中的 |

Glob 语法把 `[` 视为方括号表达式（如 `[abc]`）的开头。无法按方括号表达式解读的、含 `[` 的模式（例如 `photos [2024/**`）是无效的：它不匹配任何文件，但规则的其他模式仍然有效。要匹配文件名中的字面 `[`，在单引号内转义，如 `'photos \[2024/**'`。

你可以指定多个模式，并用花括号展开在一个模式中匹配多个扩展名：

```markdown
---
paths:
  - "src/**/*.{ts,tsx}"
  - "lib/**/*.ts"
  - "tests/**/*.test.ts"
---
```

每个花括号组都会成倍增加展开后的模式数量：`src/*.{ts,tsx}` 展开为两个模式，`{a,b}/{c,d}/*.{ts,tsx}` 展开为八个。为让展开规模有界，一条规则的整个 `paths` 列表共享一份预算：1,000 个展开模式与 4 MiB，不含花括号的模式不计入其中。

会超出预算的模式，Claude Code 按未展开的形式使用，其字面花括号不匹配任何文件。

#### 规则前置元数据参考

用文件顶部 `---` 标记之间的 YAML [前置元数据](https://code.claude.com/docs/en/glossary.md#frontmatter)配置规则。`paths` 是 Claude Code 从规则中读取的唯一字段；其他任何字段都被忽略且不报错。Claude Code 在把规则载入上下文之前会移除前置元数据。

| 字段 | 是否必需 | 说明 |
| :- | :- | :- |
| `paths` | 否 | [把规则限定到匹配文件](#path-specific-rules)的 glob 模式。接受 YAML 列表或以逗号分隔的字符串 |

如果标记之间的 YAML 无法解析，Claude Code 会忽略前置元数据，把规则当作没有 `paths` 来载入。运行 `claude --debug` 可查看解析错误。

#### 用符号链接跨项目共享规则

`.claude/rules/` 目录支持符号链接，因此你可以维护一套共享规则，并把它们链接到多个项目中。循环符号链接会被检测并妥善处理。

Claude Code 把目标在你的工作目录之外的符号链接视为[外部导入](#import-additional-files)。被链接的规则在你为该项目建设批准外部导入之前不会载入，批准之后也只有不带 [`paths` 字段](#path-specific-rules)的那些会载入。

Claude Code 每个项目只请求一次该批准，在交互式会话开始时通过对话框进行。对话框会列出被链接的规则文件，以及任何外部 `@path` 导入。要在无需该批准的情况下载入共享规则，把它们放在 [`~/.claude/rules/`](#user-level-rules)，那里的规则适用于你机器上的每个项目。

下面的例子同时链接了一个共享目录和一个单独的文件：

```bash
ln -s ~/shared-claude-rules .claude/rules/shared
ln -s ~/company-standards/security.md .claude/rules/security.md
```

如果你把 `.claude/rules/` 或 `CLAUDE.md` 的符号链接指向网络路径，例如 UNC 共享 `\\server\share` 或 `/net`、`/Network` 之下的路径，被链接的指令不会载入。Claude Code 不跟踪该链接，因为查找这样的路径可能会联系到它所指的主机。`\\wsl$` 路径不算网络路径。

#### 用户级规则

`~/.claude/rules/` 中的个人规则适用于你机器上的每个项目。用它们存放非项目专属的偏好：

```text
~/.claude/rules/
├── preferences.md    # Your personal coding preferences
└── workflows.md      # Your preferred workflows
```

Claude Code 先载入用户级规则，再载入项目规则，因此项目规则在 Claude 的上下文中出现在用户规则之后。两组规则互不覆盖：如果用户规则和项目规则冲突，Claude 可能遵循其中任何一条，所以要让两者保持一致。

### 为大型团队管理 CLAUDE.md

对于跨团队部署 Claude Code 的组织，你可以集中管理指令，并控制哪些 CLAUDE.md 文件被载入。

#### 部署组织级 CLAUDE.md

组织可以部署一份集中管理的 CLAUDE.md，覆盖一台机器上的所有用户。开发者可以用 `claudeMdExcludes` 设置[排除其他 CLAUDE.md 文件](#exclude-specific-claude-md-files)，但不能排除这一份。如果开发者以完全关闭 CLAUDE.md 加载的方式启动会话，该会话也不会载入托管内容。把该文件用于指导，并用 `permissions.deny` 等[托管设置](https://code.claude.com/docs/en/managed-settings.md)来强制执行规则。

**1. 在托管策略位置创建文件**

* macOS：`/Library/Application Support/ClaudeCode/CLAUDE.md`
* Linux 和 WSL：`/etc/claude-code/CLAUDE.md`
* Windows：`C:\Program Files\ClaudeCode\CLAUDE.md`

**2. 用你的配置管理系统部署**

使用 MDM、组策略、Ansible 或类似工具把文件分发到开发者机器上。其他组织级配置选项见[托管设置](https://code.claude.com/docs/en/managed-settings.md)。

`claudeMd` 键让你把托管的 CLAUDE.md 内容直接放在 `managed-settings.json` 里，而不必部署单独的文件。

**范围**：机器上的所有用户，适用于任何仓库。若要针对具体仓库的指导，请改为提交一份项目 CLAUDE.md。

**优先级**：与托管 CLAUDE.md 文件相同。在用户和项目 CLAUDE.md 之前载入。

**生效位置**：仅限托管设置和策略设置。在用户、项目或本地设置中设置 `claudeMd` 不会生效。

下面的例子直接在托管设置文件中加入行为指令：

```json
{
  "claudeMd": "Always run `make lint` before committing.\nNever push directly to main."
}
```

托管 CLAUDE.md 与[托管设置](https://code.claude.com/docs/en/managed-settings.md)用途不同。技术层面的强制执行用设置，行为层面的指导用 CLAUDE.md：

| 关注点 | 配置在 |
| :- | :- |
| 阻止特定工具、命令或文件路径 | 托管设置：`permissions.deny` |
| 强制沙箱隔离 | 托管设置：`sandbox.enabled` |
| 环境变量与 API 提供方路由 | 托管设置：`env` |
| 登录方式与组织限制 | 托管设置：`forceLoginMethod`、`forceLoginOrgUUID` |
| 代码风格与质量规范 | 托管 CLAUDE.md |
| 数据处理与合规提醒 | 托管 CLAUDE.md |
| 给 Claude 的行为指令 | 托管 CLAUDE.md |

无论 Claude 决定做什么，设置的规则都由客户端强制执行。CLAUDE.md 指令塑造 Claude 的行为，但不是硬性的强制执行层。

#### 排除特定的 CLAUDE.md 文件

在大型 monorepo 中，上层目录的 CLAUDE.md 文件可能包含与你的工作无关的指令。`claudeMdExcludes` 设置让你按路径或 glob 模式跳过特定文件。你不能用 `claudeMdExcludes` 排除[托管的 CLAUDE.md 文件](#deploy-organization-wide-claude-md)。

下面的例子排除了父文件夹中一份顶层 CLAUDE.md 和一个规则目录。把它加入 `.claude/settings.local.json`，让排除只在本机生效：

```json
{
  "claudeMdExcludes": [
    "**/monorepo/CLAUDE.md",
    "/home/user/monorepo/other-team/.claude/rules/**"
  ]
}
```

模式按 glob 语法与绝对文件路径匹配。你可以在任何[设置层级](https://code.claude.com/docs/en/settings.md#where-settings-live)配置 `claudeMdExcludes`：用户、项目、本地或托管策略。数组会跨层级合并。

要排除通过[符号链接](#share-rules-across-projects-with-symlinks)访问到的规则文件（无论链接的是文件还是它所在的目录），可以针对两种路径中的任一种编写模式：文件在 `.claude/rules/` 下的路径，或它的链接目标。只要模式匹配任一路径，该文件就被排除。在 v2.1.239 之前，只有匹配链接目标的模式才能排除该文件。

## AGENTS.md

Claude Code 可以读取 [`AGENTS.md`](https://code.claude.com/docs/en/glossary#agents-md) 作为你的项目指令，因此已经为其他编程 agent 配置好的仓库无需添加 `CLAUDE.md`、导入或设置即可使用。下表列出你的仓库在各种指令文件组合下 Claude 默认读取的内容：

| 你的仓库中 | Claude 读取 |
| :- | :- |
| 有一个 `AGENTS.md`，且你的工作目录及其上层目录中没有 `CLAUDE.md` 或 `CLAUDE.local.md` | 你的 `AGENTS.md` |
| 有一个 `AGENTS.md`，且你的工作目录或上层目录中有 `CLAUDE.md` 或 `CLAUDE.local.md` | 只有你的 `CLAUDE.md` 文件 |
| 有一个已经[导入 `AGENTS.md`](#share-one-file-with-other-coding-tools)的 `CLAUDE.md` | 你的 `CLAUDE.md`，其中通过导入包含了 `AGENTS.md` |

要改变默认行为，例如让 Claude 总是读取两个文件、只读 `CLAUDE.md`，或只读你组织的托管指令，请[修改 **Project instructions** 设置](#choose-which-instruction-files-load)。

> [!NOTE]
>
> 直接读取 `AGENTS.md` 需要 Claude Code v2.1.277 或更高版本。在某些会话中 Claude [无法读取 `AGENTS.md`](#when-agents-md-support-is-unavailable)，此时请改为[从 `CLAUDE.md` 导入它](#share-one-file-with-other-coding-tools)。

### Claude Code 何时读取 AGENTS.md

默认情况下，只有当你的工作目录及其上层目录都没有 `CLAUDE.md` 时，Claude 才读取 `AGENTS.md`。以下是这次检查中哪些文件算数：

* **算数，因此 Claude 读取它们而不是 `AGENTS.md`**：你的工作目录或其上层任意目录中的 `CLAUDE.md`、`.claude/CLAUDE.md` 或 `CLAUDE.local.md`
* **不算数，仍会和 `AGENTS.md` 一起载入**：你的 `~/.claude/CLAUDE.md`、你组织的托管 `CLAUDE.md`，以及 `.claude/rules/` 中的文件

当没有文件算数时，Claude 会读取以下内容，你可以这样确认：

* **会话开始时**：你的工作目录及其上层目录中的每个 `AGENTS.md` 和 `.claude/AGENTS.md`。在交互式会话中，你会在对话里看到类似 `no CLAUDE.md found; AGENTS.md loaded: /home/you/repo/AGENTS.md` 的一行
* **Claude 在子目录中工作时**：当 Claude 用 Read 工具打开某子目录中的文件，而该子目录自身没有那三种 `CLAUDE.md` 文件中的任何一种时，载入该子目录的 `AGENTS.md`
* **在每个 `AGENTS.md` 内部**：[`@path` 导入](#import-additional-files)会被展开，[`claudeMdExcludes`](#exclude-specific-claude-md-files) 模式会生效，[启动时不带项目指令](https://code.claude.com/docs/en/sub-agents.md#what-loads-at-startup)的子 agent 也不会带这些文件启动
* **不读取**：`AGENTS.local.md`、`AGENTS.override.md`，以及 `.agents/` 目录下的任何内容

> [!NOTE]
>
> 因为 `CLAUDE.local.md` 算数，在一个依赖 `AGENTS.md` 的项目里添加一个 `CLAUDE.local.md` 来存放你不提交的指令，会导致 Claude 不再为你读取 `AGENTS.md`。要保留你的 `CLAUDE.local.md` 同时让 Claude 读取 `AGENTS.md`，请把 **Project instructions** 设为 [`claude-md-and-agents-md`](#choose-which-instruction-files-load)。

### 选择载入哪些指令文件

要改变 Claude 读取哪些文件，在 Claude Code 会话中输入 `/config` 打开设置面板，然后把 **Project instructions** 设为以下值之一：

| 值 | Claude 读取什么 |
| :- | :- |
| `claude-md-or-agents-md` | 你的 `CLAUDE.md` 文件；当你的工作目录及其上层目录没有 `CLAUDE.md` 或 `CLAUDE.local.md` 时，读取你的 `AGENTS.md` 文件。这是默认值 |
| `claude-md-and-agents-md` | 你的 `CLAUDE.md` 和 `AGENTS.md` 文件一并读取，每个目录先读它的 `CLAUDE.md` 文件，再读它的 `AGENTS.md`。Claude Code 会跳过已经载入过的 `AGENTS.md`，因此你的 `CLAUDE.md` 导入或符号链接到的那个不会被读两次 |
| `claude-md` | 只读取你的 `CLAUDE.md` 文件 |
| `managed-only` | 启动时只载入托管的 `CLAUDE.md` 和[自动记忆](#auto-memory)。你的项目、本地和用户 `CLAUDE.md` 文件、`.claude/rules/` 文件以及所有 `AGENTS.md` 都被排除。子目录的 `CLAUDE.md` 和 `.claude/rules/` 文件以及[按路径限定的规则](#path-specific-rules)仍会按需载入 |

你也可以在设置文件中设置该值，而不用 `/config`。把它加到 [`pluginConfigs`](https://code.claude.com/docs/en/settings-reference#pluginconfigs) 下的 `cc-plugin-agents-md@builtin` 中，这是负责读取 `AGENTS.md` 的内置插件的 ID。Claude Code 会从 `~/.claude/settings.json`、`--settings` 指定的文件或[托管设置](https://code.claude.com/docs/en/managed-settings.md)中读取该条目，并忽略项目和本地设置文件中的条目。下面这个例子让 Claude 读取两个文件：

```json settings.json
{
  "pluginConfigs": {
    "cc-plugin-agents-md@builtin": {
      "options": { "instructionFiles": "claude-md-and-agents-md" }
    }
  }
}
```

在 v2.1.285 之前，该插件的 ID 是 `agents-md@builtin`，Claude Code 会忽略 `cc-plugin-agents-md@builtin` 下的条目。如果早期版本也会读取你的设置文件，请在那里使用 `agents-md@builtin`。Claude Code v2.1.285 及以后会读取任一 ID 下的条目。

你的改动从你发送的下一条消息起生效，并在每个新会话中生效。

### AGENTS.md 支持不可用的情况

在以下会话中，Claude 只读取 `CLAUDE.md` 文件，并且 `/config` 设置面板中不会出现 **Project instructions**：

* 你使用的 Claude Code 版本低于 v2.1.277
* 你用 `/plugin` 禁用了读取 `AGENTS.md` 的内置插件
* 在某些情况下，这是你从 v2.1.276 或更早版本[升级后的第一个会话](https://code.claude.com/docs/en/env-vars.md#first-session-after-an-install-or-upgrade)。从下一个会话起 Claude 会读取 `AGENTS.md`

在 v2.1.281 之前，某些会话（例如在 Amazon Bedrock 上的会话，或关闭了遥测的会话）只读取 `CLAUDE.md` 文件。在这些版本上，请更新 Claude Code。要在这些会话中的任何一个里把 `AGENTS.md` 交给 Claude，请[从 `CLAUDE.md` 导入它](#share-one-file-with-other-coding-tools)。

### AGENTS.md 与 CLAUDE.md 的差异

通过 **Project instructions** 设置读取的 `AGENTS.md`，在以下方面与 `CLAUDE.md` 不同：

| | `CLAUDE.md` | 通过该设置读取的 `AGENTS.md` |
| :- | :- | :- |
| [`InstructionsLoaded` hook](https://code.claude.com/docs/en/hooks#instructionsloaded) | 会触发 | 不触发。对于 `CLAUDE.md` 导入或符号链接到的 `AGENTS.md`，它们照常触发 |
| 在设置了 [`CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD`](#load-from-additional-directories) 时用 `--add-dir` 添加的目录 | 载入其中的 `CLAUDE.md` | 不载入其中的 `AGENTS.md` |
| 对工作目录之外文件的 `@path` 导入 | Claude Code 请你批准[外部导入](#import-additional-files) | 只有你已为该项目建设批准外部导入时才载入，且不弹提示 |

### 移除先前的 AGENTS.md 变通方案

如果你在 Claude Code 自己支持读取 `AGENTS.md` 之前就把它配置成读取该文件，以下是针对每种常见设置的处理方式：

* **含 `@AGENTS.md` 的 `CLAUDE.md`**：可以保留。无论使用哪种 **Project instructions** 值，保留这个导入都不会让 Claude 把 `AGENTS.md` 读两次。如果该 `CLAUDE.md` 没有其他内容，可以删除；如果有某些会话[无法直接载入 `AGENTS.md`](#when-agents-md-support-is-unavailable)，则保留。
* **用文字告诉 Claude 去读 `AGENTS.md` 的 `CLAUDE.md`**：只有当 Claude 决定打开该文件时才会看到 `AGENTS.md`。删掉这个 `CLAUDE.md`，让 Claude 直接读取 `AGENTS.md`，或把那句话换成 `@AGENTS.md` 导入。
* **符号链接到 `AGENTS.md` 的 `CLAUDE.md`**：什么都不用做，或者删掉这个符号链接。两种情况下 Claude 都只读一次内容。
* **打印 `AGENTS.md` 的 `SessionStart` hook**：移除它。一旦 Claude 直接读取 `AGENTS.md`，这个 hook 会在上下文中加入第二份副本。

### 与其他编程工具共享同一个文件

当 Claude 不直接读取你的 `AGENTS.md` 时，你仍然可以通过在旁边的 `CLAUDE.md` 中加入 `@AGENTS.md` 导入，把它作为所有工具共享的那一个文件。以下情况适用：你的项目同时有一个 `CLAUDE.md`；你把 **Project instructions** 设为 `claude-md`；或者会话[无法载入 `AGENTS.md`](#when-agents-md-support-is-unavailable)。

把任何 Claude 专用的指令加在导入之下：

```markdown CLAUDE.md
@AGENTS.md

## Claude Code

Use plan mode for changes under `src/billing/`.
```

如果你不需要 Claude 专用的内容，用符号链接也可以：

```bash
ln -s AGENTS.md CLAUDE.md
```

成功时该命令不输出任何内容。在选用符号链接而不是导入之前，请检查以下限制：

* **编辑**：Claude 通过链接读取 `CLAUDE.md`，但 Edit 和 Write 工具[拒绝通过符号链接写入](https://code.claude.com/docs/en/errors.md#refusing-after-a-symlink-changed)，拒绝信息会引导 Claude 改为编辑链接的目标，即 `AGENTS.md`
* **Windows**：如果你或任何克隆该仓库的人在 Windows 上工作，请改用 `@AGENTS.md` 导入。在那里创建符号链接需要管理员权限或开发者模式，而且除非启用 `core.symlinks`，Git 检出已提交的符号链接时会把它当作普通文本文件，这会让该克隆中的 `CLAUDE.md` 变成一行文字，取代你的指令

无论采用哪种方式，在下一个会话中运行 `/context all`，确认 `CLAUDE.md` 出现在 **Memory files** 下。

### 从其他工具迁移指令

运行 [`/init`](https://code.claude.com/docs/en/commands) 会读取其他工具的指令文件，把相关部分并入生成的 `CLAUDE.md`：

* `.cursor/rules/` 或 `.cursorrules` 中的 Cursor 规则
* `.github/copilot-instructions.md` 中的 Copilot 规则
* 设置了 `CLAUDE_CODE_NEW_INIT=1` 时：`AGENTS.md`、`.devin/rules/`、`.windsurf/rules/` 或 `.windsurfrules`，以及 `.clinerules`

你也可以运行 [`/import`](https://code.claude.com/docs/en/commands)，把受支持的编程 agent 的配置引入 Claude Code，它会把 `AGENTS.md` 等指令文件的一次性副本追加到对应的 `CLAUDE.md`，并迁移 MCP 服务器、commands、subagents 和 skills。

## 自动记忆

自动记忆让 Claude 在不需你写任何内容的情况下跨会话积累知识。工作时，Claude 为自己保存四类笔记。Claude 把类别记录在记忆文件前置元数据的 `type` 字段中：

* `user`：你的角色、专业领域和工作偏好
* `feedback`：你给 Claude 的纠正和你确认的做法
* `project`：正在进行的工作、截止日期，以及 Claude 无法从代码或 git 历史中推导出的决策
* `reference`：到哪里查找项目之外的信息，例如 issue tracker 或 dashboard

Claude 会跳过任何能从代码库中推导出的内容，例如架构、文件路径或调试修复。它也会跳过你的 CLAUDE.md 文件已经说明的内容。

Claude 并非每个会话都会保存内容。它根据信息在未来的对话中是否有用来决定什么值得记住。

### 启用或禁用自动记忆

自动记忆在本地会话中默认开启。在 [Claude Tag](https://claude.com/docs/claude-tag/overview) 会话之外，[自托管环境](https://code.claude.com/docs/en/self-hosted-environments-configuration.md#how-each-session’s-config-is-assembled)中的会话默认关闭自动记忆。

要切换它，在会话中打开 `/memory` 并使用自动记忆开关，它会把 `autoMemoryEnabled` 保存到 `~/.claude/settings.json` 的用户设置中。

该开关会关闭自动记忆，但在以下会话中不会把它重新打开：

* [后台会话](https://code.claude.com/docs/en/agent-view.md)
* 由另一个 Claude Code 会话启动的会话，例如 Claude 通过其 Bash 工具运行 `claude` 时

在这些会话中自动记忆关闭时，开关显示为 `off · can't be turned on here; use a session started outside Claude Code`。要重新打开自动记忆，请在你的终端中直接运行 `claude`，并在该会话中使用 `/memory` 开关。

要为单个项目关闭它，在该项目的设置中设置 `autoMemoryEnabled`：

```json
{
  "autoMemoryEnabled": false
}
```

要通过环境变量禁用自动记忆，设置 `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1`。

### 存储位置

每个项目在 `~/.claude/projects/<project>/memory/` 有自己的记忆目录。`<project>` 路径由 git 仓库推导而来，因此同一仓库内的所有 worktree 和子目录共享一个自动记忆目录。在 git 仓库之外，则使用项目根目录。

如果在 `CLAUDE_CONFIG_DIR` 旁边设置 [`CLAUDE_CODE_PROJECT_DIR_NAME`](https://code.claude.com/docs/en/sessions#name-the-project-directory-yourself)，Claude Code 会改用该名称作为 `<config dir>/projects/` 下的 `<project>` 目录，无论你在哪个仓库启动，因此用该配置目录启动的项目共享一个自动记忆目录。需要 Claude Code v2.1.234 或更高版本。

要把自动记忆存放在其他位置，在 `settings.json` 中设置 `autoMemoryDirectory`。它会从任何[设置范围](https://code.claude.com/docs/en/settings.md#settings-precedence)读取：用户、项目、本地、策略或 `--settings`。

```json
{
  "autoMemoryDirectory": "~/my-custom-memory-dir"
}
```

该值必须是绝对路径，或以 `~/` 开头。

当你在项目的 `.claude/settings.json` 或 `.claude/settings.local.json` 中设置它时，Claude Code 会在与[设置文件中的 hooks 相同的工作区信任规则](https://code.claude.com/docs/en/permissions.md#what-runs-before-you-trust-a-folder)下遵循它。在 [`permissions.blockReadsOutsideWorkingDirectories`](https://code.claude.com/docs/en/settings-reference#permissions-blockreadsoutsideworkingdirectories) 开启期间，Claude Code 不会从[仓库提供的设置文件](https://code.claude.com/docs/en/permissions.md#when-your-local-settings-file-needs-trust)所选定的目录载入任何自动记忆，也不会向其保存任何内容，无论该目录位于何处。

该目录包含一个 `MEMORY.md` 索引和每条记忆一个主题文件：

```text
~/.claude/projects/<project>/memory/
├── MEMORY.md           # Index, one line per memory, loaded at session start
├── user_role.md        # One memory
├── feedback_testing.md # One memory
└── ...                 # Any other topic files Claude creates
```

`MEMORY.md` 充当记忆目录的索引。Claude 在你的会话过程中读写该目录中的文件，并用 `MEMORY.md` 记录什么内容存放在哪里。

自动记忆是本机本地的。同一 git 仓库内的所有 worktree 和子目录共享一个自动记忆目录。文件不会跨机器或云环境共享。

Claude Code 会在 [`cleanupPeriodDays`](https://code.claude.com/docs/en/settings-reference#cleanupperioddays) 保留期之后删除旧的会话记录，但会把记忆目录中的记忆文件排除在这次[保留期清扫](https://code.claude.com/docs/en/claude-directory.md#cleaned-up-automatically)之外。`MEMORY.md` 和主题文件会一直保留，直到你或 Claude 编辑或删除它们。

### 工作原理

自动记忆开启期间，`MEMORY.md` 的前 200 行或 25KB（以先到者为准）会在会话开始时载入。Claude 通过把详细笔记移到单独的主题文件来保持 `MEMORY.md` 简洁。

Claude 写入 `MEMORY.md` 之后，Claude Code 会按 200 行和 25KB 的读取上限衡量该文件。如果文件接近某个上限，Claude Code 会提醒 Claude 缩短它：每条记忆保留一行，把细节移到主题文件，合并或删除过时条目。如果文件超过上限，写入仍会成功，但 Claude Code 会返回一个[错误，要求 Claude 重写索引](https://code.claude.com/docs/en/errors.md#memory-index-is-over-its-read-limit)，因为超出上限的部分会在下次载入时被丢弃。

> [!NOTE]
>
> 这个上限只适用于 `MEMORY.md`。只要文件不超过 4 MiB，Claude 在启动时载入的每个 CLAUDE.md 文件都会完整获得。超过 4 MiB 的文件 Claude Code 会跳过，一点都不载入。按路径限定的规则和子目录中的 CLAUDE.md 文件有[自己更小的单文件上限](#claude-ignores-the-end-of-my-subdirectory-claude-md)。

Claude Code 不会在启动时载入 `user_role.md` 或 `feedback_testing.md` 这样的主题文件。Claude 在需要这些信息时用其标准文件工具按需读取。

主对话的自动记忆不会载入[子 agent](https://code.claude.com/docs/en/sub-agents.md#what-loads-at-startup)；例外是 [fork](https://code.claude.com/docs/en/sub-agents.md#fork-the-current-conversation)，它继承父对话和系统提示词。子 agent 通过子 agent 的 `memory` 字段启用的自身自动记忆，是一个单独的目录。

Claude 会在你的会话过程中读写记忆文件。当你在 Claude Code 界面中看到「Saved 2 memories」或「Recalled 2 memories」这类消息时，Claude 正在主动更新或读取 `~/.claude/projects/<project>/memory/`。

当 Claude 写入一个以 YAML 前置元数据开头的记忆文件时，Claude Code 会把写入时间以 ISO 8601 时间戳记录在前置元数据的 `modified` 字段中。这个时间戳向你、也向重新读取该记忆的 Claude 显示该事实有多新。

### 审计和编辑你的记忆

自动记忆文件是纯 Markdown，你可以随时编辑或删除。运行 [`/memory`](#view-and-edit-with-%2Fmemory) 可在会话内浏览并打开记忆文件。

## 用 `/memory` 查看和编辑

`/memory` 命令会列出你在用户范围和项目范围内的 CLAUDE.md、CLAUDE.local.md 及其他记忆文件位置。列表会包含尚不存在的文件对应的用户和项目 CLAUDE.md 条目。该命令还可以切换自动记忆的开关，并提供一个打开自动记忆文件夹的选项。选择任何文件即可在你的编辑器中打开它；选择一个尚不存在的文件会先创建它。

VS Code 这类 GUI 编辑器会在单独的窗口中打开文件，你可以在文件打开期间继续使用会话。Vim 这类终端编辑器会接管终端，直到你退出。

当你要求 Claude 记住某事，例如「always use pnpm, not npm」或「remember that the API tests require a local Redis instance」，Claude 会把它保存到自动记忆。要改为把指令加入 CLAUDE.md，可以直接这样要求 Claude，例如「add this to CLAUDE.md」，或通过 `/memory` 自己编辑该文件。

## 排查记忆问题

以下是 CLAUDE.md 和自动记忆最常见的问题，以及调试它们的步骤。

### Claude 没有遵守我的 CLAUDE.md

CLAUDE.md 内容是在系统提示词之后作为一条用户消息传递的，而不是作为系统提示词本身的一部分。Claude 会读取它并努力遵循，但不保证严格遵守，尤其是对于含糊或互相冲突的指令。

当 Claude 没有遵守某条指令时，以下步骤可能有帮助：

* 运行 `/context all`，查看 **Memory files** 下的列表，核实应在启动时载入的 CLAUDE.md 和 CLAUDE.local.md 文件。如果某个文件不在那里，Claude 就看不到它。用 `/memory` 打开并编辑这些文件。
* 如果出现 `Instruction file not loaded` 提示，见[它的含义及应对方法](https://code.claude.com/docs/en/errors.md#instruction-file-not-loaded)。
* 工作目录子目录中的 `CLAUDE.md` 不会出现在 **Memory files** 下，因为它是按需载入而非启动时载入。它载入时，终端中会出现一行带其路径的 `Loaded`。要测试新建的一个，请从你的 shell 中创建它，而不是让 Claude 来写，然后让 Claude 读取该子目录中的某个文件。
* 检查相关的 CLAUDE.md 是否位于对你的会话会被载入的位置（见[选择 CLAUDE.md 文件的位置](#choose-where-to-put-claude-md-files)）。
* 把指令写得更具体。「Use 2-space indentation」比「format code nicely」效果更好。
* 查找 CLAUDE.md 文件之间互相冲突的指令。如果两个文件对同一行为给出不同的指导，Claude 可能任意选一个。
* 检查你的指令是否与 Claude Code 自行添加的指导相冲突。如果你的 CLAUDE.md 规定了提交或拉取请求规则，用 [`includeGitInstructions`](https://code.claude.com/docs/en/settings-reference#includegitinstructions) 关闭内置规则，并用 [`attribution`](https://code.claude.com/docs/en/settings-reference#attribution) 设置署名文本。

如果该指令必须在特定时刻运行，例如在每次提交之前或每次文件编辑之后，请改为把它写成 [hook](https://code.claude.com/docs/en/hooks-guide.md)。Hook 在固定的生命周期事件上作为 shell 命令执行，且无论 Claude 决定做什么都会生效。

对于你希望放在系统提示词层面的指令，使用 [`--append-system-prompt`](https://code.claude.com/docs/en/cli-reference#system-prompt-flags)。它在启动时传入，因此更适合脚本和自动化，而不适合交互式使用。关于它在恢复对话时的行为，见[恢复对话中的系统提示词标志](https://code.claude.com/docs/en/cli-reference.md#system-prompt-flags-in-resumed-conversations)。

> [!TIP]
>
> 用 [`InstructionsLoaded` hook](https://code.claude.com/docs/en/hooks#instructionsloaded)记录哪些 `CLAUDE.md` 和规则文件被载入、何时载入以及为什么。这对调试按路径限定的规则或子目录中延迟载入的文件很有用。

### 我的 AGENTS.md 没有被载入

如果你的仓库有 `AGENTS.md`，而 Claude 似乎不知道它写了什么，常见原因是项目路径上某处有一个 `CLAUDE.md`。默认情况下，只有当你的工作目录及其上层目录都没有 `CLAUDE.md` 或 `CLAUDE.local.md` 时，Claude 才读取 `AGENTS.md`。请按顺序检查：

1. 在你的工作目录或其上层任意目录中查找 `CLAUDE.md`、`.claude/CLAUDE.md` 或 `CLAUDE.local.md`，排除你的 `~/.claude/CLAUDE.md`。如果找到，Claude 会读取它而不是 `AGENTS.md`，除非你把 **Project instructions** 设为 `claude-md-and-agents-md`。
2. 运行 `claude --version`，确认是 v2.1.277 或更高版本。在 v2.1.281 之前，某些会话（例如在 Amazon Bedrock 上的会话，或关闭了遥测的会话）也[无法载入 `AGENTS.md`](#when-agents-md-support-is-unavailable)，所以在这些版本上请更新到 v2.1.281 或更高版本。
3. 在会话中输入 `/config` 打开设置面板，确认 **Project instructions** 没有设为 `claude-md` 或 `managed-only`。如果你在那里根本看不到该设置，你的会话就属于[无法载入 `AGENTS.md`](#when-agents-md-support-is-unavailable)的那一类。

要检查 Claude 是否读取了你的 `AGENTS.md`，运行 `/memory` 并在列表中查找它的路径。

在 v2.1.280 之前，`/memory` 和 `/context` 不会列出 Claude 直接读取的 `AGENTS.md`。在这些版本上，请改为询问 Claude 它的项目指令是什么。

如果你想保留你找到的那个 `CLAUDE.md`，或你的会话无法载入 `AGENTS.md`，请[在你的 `AGENTS.md` 旁边添加一个导入它的 `CLAUDE.md`](#share-one-file-with-other-coding-tools)。

### 我不知道自动记忆保存了什么

运行 `/memory` 并选择自动记忆文件夹，浏览 Claude 保存的内容。全部都是纯 Markdown，你可以阅读、编辑或删除。

### 我的 CLAUDE.md 太大

超过 200 行的文件消耗更多上下文，并可能降低遵守程度。Claude Code 会跳过超过 4 MiB 的文件。用[按路径限定的规则](#path-specific-rules)，只在 Claude 处理匹配的文件时载入指令，或者裁剪不需要在每个会话中都出现的内容。拆分成 [`@path` 导入](#import-additional-files)有助于组织，但不会减少上下文，因为被导入的文件会随导入它们的 CLAUDE.md 一起载入。

如果某个指令文件超过建议长度，你会在启动时以及运行 `/status` 时看到警告。会话启动时，如果各自都在该长度以内的文件加起来超过了合计上限，你也会看到警告。每个 CLAUDE.md、规则文件和 `@path` 导入都算作一个单独的文件。

[`/doctor`](https://code.claude.com/docs/en/commands#all-commands) 检查会为已提交的 CLAUDE.md 提出精简建议：删去 Claude 能从代码库推导出的内容，例如目录布局、依赖列表和架构概览，保留陷阱、理由说明，以及不同于工具默认值的约定。

> [!NOTE]
>
> 让每个按路径限定的规则文件都保持在[各自的单文件大小上限](#claude-ignores-the-end-of-my-subdirectory-claude-md)以内，因为超过上限的文件 Claude 只能收到开头部分。

### Claude 忽略了我子目录 CLAUDE.md 的末尾

当子目录的 `CLAUDE.md` 或按需载入的规则文件超过单文件大小上限时，Claude 只能收到它的开头部分。该部分末尾会有一条提示，让 Claude 用 Read 工具读取剩下的内容，而在 Claude 决定这样做之前，后面的指令不在它的上下文中。

检查你的文件是否超过上限，如果超过就精简它：

1. 确认该上限适用于你的文件。上限适用于以下按需载入的文件：
   * 你启动 Claude Code 所在目录的子目录中的 `CLAUDE.md` 和 `CLAUDE.local.md`，以及它们用 `@path` [导入](#import-additional-files)的文件
   * 子目录 `.claude/rules/` 中的规则文件
   * 项目 `.claude/rules/` 或 `~/.claude/rules/` 中[按路径限定的规则](#path-specific-rules)
2. 找到你的会话[上下文窗口](https://code.claude.com/docs/en/model-config.md#extended-context)对应的上限：
   * **200K 上下文窗口**：40,000 个字符
   * **1M 上下文窗口**：在 Claude Opus 4.6 和 Claude Sonnet 4.6 上为 200,000 个字符，在之后的模型上为 150,000 个字符
3. 在 Bash 或 Zsh 中运行 `wc -m path/to/CLAUDE.md`，打印文件的字符数。
4. 把该数字与你的上限比较：
   * **超过上限**：精简文件，或把其中一部分移到一个或多个规则文件中，每个规则文件各自单独计算是否超过上限
   * **未超过上限**：在 [Claude 没有遵守我的 CLAUDE.md](#claude-isn’t-following-my-claude-md)下寻找其他原因

在 v2.1.309 之前，Claude Code 不对按需载入的文件应用此上限。

### `/compact` 之后指令似乎丢失了

项目根目录的 CLAUDE.md 在压缩后仍会保留：`/compact` 之后，Claude 会从磁盘重新读取它并重新注入会话。子目录中的嵌套 CLAUDE.md 文件和带 [`paths:` 前置元数据](#path-specific-rules)的规则会在需要时再次按需载入。

如果某条指令在压缩后消失了，那它要么只在对话中给出过，要么位于尚未重新载入的嵌套 CLAUDE.md 中，要么是此后还没有匹配到文件的按路径限定的规则。把只在对话中给出的指令加入 CLAUDE.md 使其持久化。完整说明见[压缩后保留什么](https://code.claude.com/docs/en/context-window.md#what-survives-compaction)。

关于篇幅、结构和具体程度方面的指导，见[写出有效的指令](#write-effective-instructions)。

## 相关资源

* [调试你的配置](https://code.claude.com/docs/en/debug-your-config.md)：诊断 CLAUDE.md 或设置为何不生效
* [Skills](https://code.claude.com/docs/en/skills.md)：打包可重复使用、按需载入的工作流
* [设置](https://code.claude.com/docs/en/settings.md)：用设置文件配置 Claude Code 的行为
* [子 agent 记忆](https://code.claude.com/docs/en/sub-agents.md#enable-persistent-memory)：让子 agent 维护自己的自动记忆
