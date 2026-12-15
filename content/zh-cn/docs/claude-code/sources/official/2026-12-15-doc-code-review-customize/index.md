---
title: "文档：自定义 Code Review"
linkTitle: "自定义 Code Review"
date: 2026-12-15
originalTitle: "Customize Code Review"
sourceUrl: "https://code.claude.com/docs/en/code-review-customize"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 协作流程, 上下文工程]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Code Review 可通过提交到仓库的 CLAUDE.md 和 REVIEW.md 指令调整评审内容：CLAUDE.md 作为项目上下文被所有任务和评审读取，REVIEW.md 是只针对评审的规则，可规定团队希望标记什么、严重级别以及跳过哪些内容。评审会读取根目录以及每个变更文件父目录中的 CLAUDE.md；REVIEW.md 放在仓库根目录，在受保护分支上还可放在多数子目录，但 test、examples、generated、vendor、node_modules 等名称的子目录会被跳过，且变更路径下的子目录 REVIEW.md 合计不超过 150,000 字节。REVIEW.md 可用独占一行的 @ 加文件名引入根目录其他文件，最多 8 个，根文件与引入文件合计不超过 150,000 字节，Markdown 链接总数不超过 64 个；也可用 @.claude/skills/<folder>/SKILL.md 引入技能文件，技能文件计入上述限额且自身不超过 30,000 字节。Code Review 只从 pull request 的 base 分支或默认分支读取 REVIEW.md，绝不读取 PR 自身变更中的副本，要改变评审行为需先合并。降低发现严重级别、排除路径/文件/问题类别、限制 nit 评论数等规则，仅在从受保护的默认分支读取根文件时生效，且排除项和 nit 上限必须写在 REVIEW.md 或其引入的根目录文件，不能写在技能文件中。

**保留理由**：说明如何用 CLAUDE.md、REVIEW.md、引入文件与技能文件定制评审规则，以及分支保护、文件限额和读取分支等细节。

---

自定义 Code Review

> 使用 REVIEW.md 和 CLAUDE.md 调整 Code Review 在你的拉取请求（pull request）上标记的内容：重新校准严重级别、跳过路径、添加检查，并查看哪份副本会生效。

你可以通过将指令提交到仓库来更改 [Code Review](https://code.claude.com/docs/en/code-review.md) 在你的仓库上标记的内容。这样就能减少 nit 评论的数量、停止对生成文件的评论，或添加团队关心的规则。将这些指令放在以下两个文件之一：

* **`CLAUDE.md`**：[项目指令](https://code.claude.com/docs/en/memory.md)，Claude Code 会为每项任务（包括评审）读取它。Code Review 将其作为项目上下文读取，并标记违反这些指令的更改。
* **`REVIEW.md`**：仅用于评审的指令。用它说明团队希望标记什么、以什么严重级别标记，以及跳过什么。

将 `REVIEW.md` 添加到仓库根目录并合并。然后[保护你的默认分支](#which-branch-review-md-is-read-from)。

> [!NOTE]
>
> 要更改评审的彻底程度或运行时机，请让 Owner 更改[评审级别](https://code.claude.com/docs/en/code-review-setup.md#set-the-default-review-level)或[**评审运行**设置](https://code.claude.com/docs/en/code-review-setup.md#set-when-reviews-run)。

## 使用 CLAUDE.md 作为项目级规则

将项目范围的规则放在仓库的 `CLAUDE.md` 文件中，Code Review 会将其作为项目上下文读取。当一项更改明显违反其中某条规则时，Code Review 可以按适合该问题的任一[严重级别](https://code.claude.com/docs/en/code-review-pull-requests.md#severity-levels)标记它。

评审会读取仓库根目录的 `CLAUDE.md`，以及每个变更文件父目录中的 `CLAUDE.md`。当拉取请求更改了某个子目录路径下的文件时，该子目录的 `CLAUDE.md` 也会被读取。

## 使用 REVIEW\.md 作为仅评审规则

`REVIEW.md` 是仓库根目录下用于让 Code Review 适应你的仓库的文件。在[受保护分支](#what-a-review-reads-for-each-branch-setup)上，你还可以在[大多数子目录](#when-a-subdirectory-review-md-doesnt-apply)中添加 `REVIEW.md`，在根文件之上为该子目录下的更改增加检查。

负责发现问题的 agent 和负责验证问题的 agent 会将其内容作为你仓库的评审指令接收，同时接收 Code Review 的默认评审指引。撰写最终评审的步骤会在确定严重级别和撰写摘要之前参考它。

此示例布局包含一个根文件和一个子目录文件：

```text
your-repo/
├── REVIEW.md            # Root file
├── services/
│   └── billing/
│       └── REVIEW.md    # Adds checks for changes under services/billing/
└── src/
```

在依赖子目录文件之前，请保护你的默认分支，并检查[你的分支设置下评审会读取什么](#what-a-review-reads-for-each-branch-setup)。

> [!NOTE]
>
> 本地 [`/code-review` 命令](https://code.claude.com/docs/en/code-review-local)在 Claude Code v2.1.333 或更高版本中也遵循你根目录的 `REVIEW.md`。关于子目录文件，参见[评审读取和编辑什么](https://code.claude.com/docs/en/code-review-local.md#what-the-review-reads-and-edits)。

### 子目录 REVIEW\.md 不适用的情况

如果 `REVIEW.md` 位于以下列表中的子目录内或其下，Code Review 会跳过它。每个名称以不区分大小写的方式匹配任意深度的完整子目录名，因此 `Tests` 会匹配，而 `integration-tests` 不会：

* **测试**：`test`、`tests`、`__tests__`、`testdata`、`fixtures`、`__fixtures__`、`golden`、`corpus`、`snapshots`、`__snapshots__`
* **示例**：`example`、`examples`、`sample`、`samples`、`demo`、`demos`
* **生成代码**：`generated`
* **第三方代码**：`vendor`、`third_party`、`third-party`、`thirdparty`、`node_modules`、`bower_components`、`external`、`extern`、`deps`、`godeps`、`pods`、`carthage`、`site-packages`、`contrib`

将这些子目录的检查放在根 `REVIEW.md` 中，或放在 Code Review 会读取的父级子目录的 `REVIEW.md` 中。

对于拉取请求更改的路径，除根文件外，各子目录 `REVIEW.md` 文件的总大小必须保持在 150,000 字节以内。如果[检查运行](https://code.claude.com/docs/en/code-review-pull-requests.md#check-run-output)报告其中一些文件未能容纳，请缩短这些文件。

### REVIEW\.md 示例

这个 `REVIEW.md` 为后端服务重新校准严重级别、限制 nit 数量、跳过生成文件，并添加仓库特定的检查。

```markdown
# Review instructions

## What Important means here

Reserve Important for findings that would break behavior, leak data,
or block a rollback: incorrect logic, unscoped database queries, PII
in logs or error messages, and migrations that aren't backward
compatible. Style, naming, and refactoring suggestions are Nit at
most.

## Cap the nits

Report at most five Nits per review.

## Do not report

- Anything CI already enforces: lint, formatting, type errors
- Generated files under `src/gen/` and any `*.lock` file
- Test-only code that intentionally violates production rules

## Always check

- New API routes have an integration test
- Log lines don't include email addresses, user IDs, or request bodies
- Database queries are scoped to the caller's tenant
```

### 选择在 REVIEW\.md 中写什么

用自由格式的 Markdown 编写 `REVIEW.md`，以更改评审发现和报告的内容。它不会更改评审的格式。找到你看到的问题，然后添加类似所示示例的指令。[示例](#example-review-md)使用了前四项。

* **错误的内容被标记为 Important**：重新定义 🔴 Important 对你的仓库意味着什么。默认校准针对生产代码，而文档仓库、配置仓库或原型可能希望采用窄得多的定义。说明哪些类别的发现属于 Important，哪些最多属于 Nit。你也可以上调严重级别，例如将任何 `CLAUDE.md` 违规视为 Important。
* **nit 太多**：限制单次评审发布的 🟡 Nit 评论数量。类似「最多报告五个 nit」的上限可以让评审保持可操作。
* **对生成文件或 CI 已检查内容的评论**：列出 Claude 应跳过发现的路径和发现类别。常见候选包括生成代码、锁文件和 vendored 依赖，以及 CI 已经强制执行的任何内容，例如 lint 或拼写检查。对于值得一些评审但不需要全面审查的路径，可以设置更高的门槛：「在 `scripts/` 中，仅当近乎确定且严重时才报告。」
* **团队规则未被检查**：添加你希望在每个拉取请求上标记的规则，例如「新 API 路由必须有集成测试。」
* **最终被证明是错误的发现**：要求某类发现在发布前提供证据。例如写「行为声明需要在源码中引用 `file:line`，而不是根据命名推断。」

其中一些指令[需要受保护默认分支上的根文件](#which-branch-review-md-is-read-from)。

`REVIEW.md` 只保留会改变评审行为的指令，将一般项目上下文留在 `CLAUDE.md`。

### 在 REVIEW\.md 中包含其他文件

你可以将评审指令拆分到多个文件中，并将它们引入根 `REVIEW.md`。当 `REVIEW.md` 变长，或你已将评审规则保存在另一个文件中时，可以使用此方法。

要包含一个文件，在根 `REVIEW.md` 中添加一行，该行只包含 `@` 和文件名。Code Review 会把该文件的内容放在这一行的位置，因此它们作为 `REVIEW.md` 的一部分生效。在此示例中，根文件给出自己的一条指令，然后包含两个规则文件：

```markdown
# Review instructions

Report at most five Nits per review.

@review-security.md
@review-api.md
```

将被包含的文件保存在仓库根目录，与 `REVIEW.md` 并排：

```text
your-repo/
├── REVIEW.md
├── review-security.md
└── review-api.md
```

当 Code Review 从受保护分支读取 `REVIEW.md` 时，它会包含这些文件，因此请检查[你的仓库中评审会读取哪个分支](#what-a-review-reads-for-each-branch-setup)：

* **受保护分支**：Code Review 用被包含文件替换其 `@` 行
* **未受保护的默认分支**：`@` 行会作为普通文本留在 `REVIEW.md` 中。如果拉取请求更改了该行指定的文件，该行会被省略。

当评审没有应用某个被包含文件时，请检查以下各项：

* **位置**：将文件移到仓库根目录。除[技能文件](#include-a-skill-file)外，指向子目录的路径（如 `@docs/review-rules.md`）不会被包含。
* **名称**：精确匹配文件名（包括大小写），并使用不含空格的名称。名称与 `REVIEW.md` 旁任何文件都不匹配的行会作为普通文本留在 `REVIEW.md` 中，检查运行不会将其报告为跳过的包含项。
* **一层**：在根 `REVIEW.md` 中列出每个文件。被包含文件或子目录 `REVIEW.md` 中的 `@` 行会保持为普通文本（[技能文件不同](#include-a-skill-file)），指向另一个文件的 Markdown 链接不算包含。
* **限制**：最多包含八个不同文件，并保持 `REVIEW.md` 及其包含的文件合计不超过 150,000 字节。会触及字节上限的文件会被整体跳过，而不是截断。检查运行会报告因任一限制而跳过了多少包含行。
* **链接**：保持 `REVIEW.md` 及其包含的文件中的 Markdown 链接总数不超过 64 个。指向 `http`、`https` 或 `mailto` 地址以及 `#` 锚点的链接不计入，[技能文件](#include-a-skill-file)中的链接也不计入。超过该限制后，评审会跳过整个根 `REVIEW.md`，而不仅仅是包含的文件。检查运行随后会[说明指令未应用](https://code.claude.com/docs/en/code-review-troubleshooting.md#the-check-run-mentions-review-md)。
* **已合并副本**：将被包含文件合并到[读取 `REVIEW.md` 所在的分支](#which-branch-review-md-is-read-from)。评审从同一提交读取两者，绝不从拉取请求自身的更改中读取。

### 包含技能文件

要让评审遵循你保存在[技能（skill）](https://code.claude.com/docs/en/skills.md)中的指引，请在根 `REVIEW.md` 中包含该技能的 `SKILL.md`。

在单独一行中添加 `@` 和 `SKILL.md` 的路径，形式为 `.claude/skills/<folder>/SKILL.md`：

```markdown
# Review instructions

Report at most five Nits per review.

@.claude/skills/api-review/SKILL.md

Treat any change under `migrations/` as Important.
```

保护[读取 `REVIEW.md` 所在的分支](#which-branch-review-md-is-read-from)，因为 Code Review 仅在从受保护分支读取 `REVIEW.md` 时才包含技能文件。技能文件计入八个文件和 150,000 字节的限制，并且自身有 30,000 字节的限制。

#### 编写 Code Review 会包含的技能行

使用不含空格的文件夹名。路径中含空格的 `@` 行会作为普通文本留在 `REVIEW.md` 中，检查运行不会将其报告为跳过的包含项。

要让 Code Review 从 `@` 行包含技能，请遵循以下规则：

* **路径**：将路径写为从仓库根目录开始的 `.claude/skills/<folder>/SKILL.md`，技能文件夹直接位于 `skills/` 下。与根目录的文件名不同，这种形式的路径如果匹配不到任何文件，会被跳过并计入。
* **来源**：要使用 `.claude/` 下任何其他文件中的指引，或来自[内置、个人或插件技能](https://code.claude.com/docs/en/skills.md#where-skills-live)的指引，请将其复制到与 `REVIEW.md` 并排的文件中
* **文件**：将 `SKILL.md` 作为常规文本文件提交。如果该文件或其路径中的某个文件夹是符号链接，请用副本替换链接。
* **大小**：将 `SKILL.md` 保持在 30,000 字节或以内，包括 frontmatter
* **数量**：最多写八行技能行。如果重复某一行，它会再次计入八个之中。
* **`REVIEW.md` 中的块**：将 `@` 行放在代码围栏之外。关闭其上方的每个 HTML 注释以及每个 `<pre>`、`<script>`、`<style>` 或 `<textarea>` 块。

当 Code Review 因违反文件、大小、数量或块规则而跳过技能行时，检查运行的[关于跳过包含行的消息](https://code.claude.com/docs/en/code-review-troubleshooting.md#the-check-run-mentions-review-md)会计入它。该消息仅在评审应用受保护分支中的 `REVIEW.md` 时出现。

#### 检查评审从技能中获取什么

对照以下清单检查你的技能，因为评审从被包含技能中只获取 `SKILL.md` 的正文。

* **frontmatter**：在正文中重复评审需要从 [frontmatter](https://code.claude.com/docs/en/skills.md#frontmatter-reference)中获得的任何内容，例如 `description` 给出的使用技能的条件
* **注入的命令**：写出 [`!` 命令](https://code.claude.com/docs/en/skills#inject-dynamic-context)会提供的内容。Code Review 不会运行该命令，而会用占位符替换包含该命令的整行或整块。
* **替换**：将 `$ARGUMENTS` 和其他[替换](https://code.claude.com/docs/en/skills.md#available-string-substitutions)替换为固定文本，因为评审会按原样保留它们
* **支持文件**：将评审需要的脚本、链接文件或 `@file` 引用中的内容复制到 `SKILL.md`
* **排除项与 Nit 上限**：将排除发现或限制 Nit 的指令写在 `REVIEW.md` 或与其并排的文件中，而不是技能中。Code Review 不接受技能文本作为这两种目的的理由。
* **指向仓库文件的链接**：用文字说明链接或 `@file` 引用指向什么。评审会将路径视为普通文本或占位符。

如果你编辑技能的 `!` 命令、`$ARGUMENTS` 或链接，你也会改变它在 Claude Code 中的工作方式。如果你的团队依赖这些，请将指引复制到 `REVIEW.md` 旁的文件中，并包含该文件而不是技能。

#### Code Review 在技能文本中更改的字符

Code Review 会更改技能文本中的一些字符，因此你的代码示例会以如下形式到达评审。

```text
In SKILL.md:       Use `items[0]`, never `List<String>`.
The review reads:  Use ˋitems(0)ˋ, never ˋList< String>ˋ.

In SKILL.md:       Run `ps | grep api` and ask @alice.
The review reads:  Run ˋps ¦ grep apiˋ and ask @ alice.
```

如果某条规则依赖这些字符之一，也请用文字说明。

### 从哪个分支读取 REVIEW\.md

Code Review 从拉取请求的基础分支或默认分支读取 `REVIEW.md`，绝不从拉取请求自身的更改中读取。要更改评审行为，请先合并 `REVIEW.md` 更改。

将 `REVIEW.md` 保留在你的默认分支上并保护该分支。当评审读取受保护默认分支上的副本时（下方表格的第一行），它会遵循根文件中的以下指令：

* 降低发现的严重级别
* 排除路径、文件或问题类别
* 限制 nit 评论数量

将排除项和 Nit 上限写在 `REVIEW.md` 或与其并排的文件中，而不是[被包含的技能](#include-a-skill-file)中。

#### 什么算作分支保护

Code Review 将以下设置算作保护：

* **默认分支**：经典分支保护规则或 ruleset
* **任何其他分支**：仅 ruleset

ruleset 要计入，需将其设置为限制更新，或要求拉取请求至少获得一个批准。如果选择拉取请求，还需将其设置为在新推送时撤销该批准，或要求批准发生在最后一次推送之后。

#### 每种分支设置下评审读取什么

下表显示在每种分支保护设置下，评审读取 `REVIEW.md` 的哪份副本以及哪些文件。

| 分支保护 | 读取的副本 | 读取的文件 |
| :- | :- | :- |
| 默认分支受保护，且拉取请求以它为目标，或以没有 ruleset 保护的分支为目标 | 默认分支 | 根文件、其包含的文件，以及[大多数子目录文件](#when-a-subdirectory-review-md-doesnt-apply) |
| 拉取请求以另一个受 ruleset 保护的分支为目标 | 该基础分支 | 根文件、其包含的文件，以及[大多数子目录文件](#when-a-subdirectory-review-md-doesnt-apply) |
| 默认分支未受保护，且基础分支没有任何类型的保护规则 | 默认分支 | 根文件 |
| Code Review 无法确认保护设置。这包括默认分支未受保护而基础分支仅有经典规则的情况 | 无 | 无 |

如果检查运行提到 `REVIEW.md`，参见[检查运行提到 REVIEW.md](https://code.claude.com/docs/en/code-review-troubleshooting.md#the-check-run-mentions-review-md)。

## 相关资源

* [Code Review](https://code.claude.com/docs/en/code-review.md)：该服务是什么以及评审如何运行
* [在拉取请求上读取和请求评审](https://code.claude.com/docs/en/code-review-pull-requests.md#severity-levels)：每个严重级别的含义以及发现如何显示
* [设置 Code Review](https://code.claude.com/docs/en/code-review-setup.md)：由 Owner 设置的评审级别和评审运行时机
* [使用 `/code-review` 本地评审](https://code.claude.com/docs/en/code-review-local)：`/code-review` 命令、其参数和工作量级别
* [使用 `/eval-builder` 衡量评审](https://code.claude.com/docs/en/eval-builder)：在你过去的 bug 上给本地 `/code-review` 命令评分，并在更改根 `REVIEW.md` 后比较分数
* [记忆（Memory）](https://code.claude.com/docs/en/memory.md)：`CLAUDE.md` 文件在 Claude Code 中如何工作
