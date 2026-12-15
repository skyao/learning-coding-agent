---
title: "文档：Claude Approvals classifiers"
linkTitle: "Approvals 分类器"
date: 2026-12-15
originalTitle: "Claude Approvals classifiers"
sourceUrl: "https://code.claude.com/docs/en/approvals-classifiers"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 模型, 开放与价格]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：在 Claude Approvals 中，classifier 针对变更回答一个问题（如 Code Review 是否通过或变更风险高低），规则可据其答案决定谁必须批准，例如仅当 classifier 评为 low risk 时只需一人。Anthropic 提供 claude/code_review（答案 pass 或 fail，另可读 severity：none、minimal、high）和 claude/diff（trivial、same_intent、different，用于 reuse）；自定义 classifier 是默认分支 .claude/classifiers/<name>/ 下含 def.yml 的文件夹，在策略中写作 repo/<name>，示例 change_risk 使用 model: opus 并输出 low、medium、high。def.yml 最大 64 KiB，必须含 version 1、description（最多 1,000 字符）、model 和 prompt（或用单独的 prompt.md，最大 512 KiB），可选 outputs、inputs、tools、budget；budget 默认 time 600 秒（最大 3600）和 cost 10 美元（最大 10）。调用模型的运行按 token 计入组织 usage credits，包括 observe 模式、advisory 下的运行和以无答案结束的运行；自定义 classifier 默认单次成本上限为 10 美元，可在 def.yml 用 budget: { cost: 5 } 降低，或在 Organization settings > Usage 设置 classifier 运行的月度支出上限。运行无答案时条件读到 incomplete（自行结束且无可用答案，如达到时间或成本限制）或 error（未能启动、中断或超过检查等待）；修改 def.yml 或 prompt.md 合并到默认分支后，开放 PR 下次评估会丢弃此前的答案并可能重新运行 classifier。

**保留理由**：详述内置与自定义 classifier 的定义文件键、用例与条件写法、工具权限、预算限制和计费规则。

---

Claude Approvals 分类器

> 让一条 Claude Approvals 规则依赖于 Code Review 的答案或你定义的问题。添加分类器（classifier）、读取其答案，并限制一次运行的成本。

在 [Claude Approvals](https://code.claude.com/docs/en/approvals.md) 中，你通过在[策略文件](https://code.claude.com/docs/en/approvals-policy.md)中编写规则，来决定谁必须批准一个拉取请求。分类器回答一个关于变更的问题，例如 Code Review 是否通过或变更的风险有多高，你可以让规则依赖于它的答案。例如，你可以要求两人批准，或者在分类器评定该变更风险低时只要求一人。

规则可以依据路径、事实（facts）和分类器来决定：

* **路径**：拉取请求更改了哪些文件
* **[事实](https://code.claude.com/docs/en/approvals-policy.md#if)**：拉取请求本身的细节，例如更改了多少行或由谁打开
* **分类器**：关于变更的某个问题的答案。将其用于路径和事实无法表达的情况

Claude Approvals 面向 Team 和 Enterprise 计划上的组织提供[公开测试版（public beta）](https://code.claude.com/docs/en/approvals.md#availability)。

## 分类器如何工作

分类器有一个名称、一个问题以及它能够给出的答案。它的答案通过以下步骤到达规则：

1. **选择或定义分类器**：`claude/code_review` 和 `claude/diff` [随 Claude Approvals 一并提供](#classifiers-anthropic-provides)。自定义分类器是你仓库默认分支上的一个文件夹，`.claude/classifiers/<name>/`
2. **在规则中命名它**：在策略文件 `.claude/approvals.yml` 中某条规则的条件里写下分类器的名称。对于文件夹 `change_risk` 中的自定义分类器，名称是 `repo/change_risk`，例如 `"repo/change_risk = low"`
3. **Approvals 在拉取请求上运行它**：例如，当一个拉取请求以可评审状态打开，并且更改了规则匹配的文件时。参见[分类器何时运行](#when-a-classifier-runs)。每次调用模型的运行都会按 token 向组织的用量额度（usage credits）[计费](#what-a-classifier-run-costs)
4. **规则使用答案**：答案帮助决定谁必须批准。它会显示在 Claude 对拉取请求的评论中的 **分类器结果** 下，除非某个 [`reuse`](https://code.claude.com/docs/en/approvals-policy#reuse) 条件读取了它

## 分类器定义示例

你在名为 `def.yml` 的文件中定义自定义分类器。该文件在 `prompt` 中保存向模型提出的问题，在 `outputs` 中保存模型可以选择的答案。

这个示例定义了一个名为 `change_risk` 的分类器。它的 `prompt` 要求模型评估变更的风险，`outputs` 允许模型回答 `low`、`medium` 或 `high`：

```yaml
# .claude/classifiers/change_risk/def.yml
version: 1
description: "How risky is this change to ship?"
model: opus
prompt: |
  Rate how risky this change is to ship.
  high: it touches sign-in, billing or a data migration.
  medium: it changes behavior a user can see.
  low: anything else.
  When two ratings fit, pick the higher.
outputs:
  risk: { type: ordinal, values: [low, medium, high] }
```

示例中的每个键各负责一件事：

| 键 | 在这个示例中 |
| :- | :- |
| `version` | 格式版本，`1` |
| `description` | 一行说明分类器问的是什么 |
| `model` | 负责回答的 Claude 模型，这里是 newest Opus 模型 |
| `prompt` | 问题。它说明每档评级的含义，以及两档都符合时选哪一档 |
| `outputs` | 模型从中选择的答案。该分类器只有一个输出 `risk`，其 `values` 从最低到最高排列 |

定义还可以设置 `inputs`、`tools` 和 `budget`。参见[分类器定义文件的键](#classifier-definition-file-keys)。

### 在规则中使用示例的评级

分类器从它的文件夹取得名称。该示例保存在 `.claude/classifiers/change_risk/def.yml`，因此你在策略文件的规则中写 `repo/change_risk`。

要使用该评级，在规则的条件中将其与某个值比较。例如，当模型回答 `low` 时，`if: "repo/change_risk = low"` 为真。要在该条件下要求更少的人批准，参见[在规则中读取分类器的答案](#read-a-classifier’s-answer-from-a-rule)。

## Anthropic 提供的分类器

Claude Approvals 附带预构建的分类器 `claude/code_review` 和 `claude/diff`。要使用其中一个，在规则的条件中写下它的名称即可。

### `claude/code_review`

`claude/code_review` 告诉规则 [Code Review](https://code.claude.com/docs/en/code-review.md) 是否通过。例如，当其答案为 `pass` 时，`if: "claude/code_review = pass"` 为真。

`claude/code_review` 会给出以下答案之一：

| 答案 | 何时 |
| :- | :- |
| `pass` | 评审完成，且没有未关闭的[重要发现（Important finding）](https://code.claude.com/docs/en/code-review-pull-requests.md#severity-levels) |
| `fail` | 评审完成，且存在未关闭的重要发现 |

你可以在任何条件中读取它，或将其列在 [`advisory`](https://code.claude.com/docs/en/approvals-policy#advisory) 下。

* **读取其未关闭发现的严重程度**：写 `claude/code_review.severity`，其值为 `none`、`minimal` 或 `high`
* **允许人们把 `fail` 变成 `pass`**：在策略的 [`findings`](https://code.claude.com/docs/en/approvals-policy#findings) 列表中写出他们的名字。他们通过关闭重要发现来实现这一点

### `claude/diff`

`claude/diff` 告诉规则，一个拉取请求自某次批准或更早的答案以来发生了多大变化。它回答 `trivial`、`same_intent` 或 `different`。

在 [`reuse`](https://code.claude.com/docs/en/approvals-policy#reuse) 下的条件中读取它；`reuse` 说明推送之后哪些内容仍然算数。

## 添加自定义分类器

使用自定义分类器，你写下一个关于拉取请求的问题，由 Claude 模型回答。要在合并之前检查其答案，可在[过去的拉取请求上测试它](https://code.claude.com/docs/en/eval-builder.md#test-a-claude-approvals-classifier)。

你在仓库的一个文件中定义分类器，然后在规则中命名它：

1. **定义分类器**：在 `.claude/classifiers/` 下创建一个文件夹，名称使用小写字母、数字和 `_`。在其中保存一个 [`def.yml`](#classifier-definition-file-keys)，包含问题和可选择的答案。在规则中，你像这样把文件夹 `change_risk` 写作 `repo/change_risk`。
2. **在 `advisory` 下列出它**：在根 `.claude/approvals.yml` 中，选择一条带有 `verdict` 且其 `paths` 匹配你想评判文件的规则，并把分类器列在该规则的 [`advisory`](https://code.claude.com/docs/en/approvals-policy#advisory) 下。在 `advisory` 下，分类器会运行并[计费](#what-a-classifier-run-costs)，但不做任何决定。
3. **合并这两个文件**：用一个拉取请求同时提交两者，Claude 会对该拉取请求发表评论。如果你编辑的规则是强制执行的，预计会出现一条警告，写着「规则在这些文件上仍然有效」，它不会阻止合并。一旦该评论的 **此变更中的策略文件** 部分报告拒绝数为零，就合并拉取请求。
4. **读取其答案**：打开一个更改了这些文件的拉取请求，并在 Claude 的评论中[查找答案](#when-a-classifier’s-answer-appears)。
5. **让规则依赖它**：一旦你信任这些答案，就[在规则中读取它们](#read-a-classifier’s-answer-from-a-rule)。

### 分类器的答案何时出现

合并分类器的定义和命名它的规则之后，等待五分钟。然后打开一个非草稿的拉取请求，更改匹配该规则 `paths` 模式的文件。在以下位置之一查找分类器那一行：

* **Claude 的评论**：在 **分类器结果** 下
* **Claude Approvals 检查的摘要**：在 **建议分类器（不计入此裁决）** 下

起初，该行显示「尚未记录结果」。一次运行最多可能需要 10 分钟，如果分类器的 `def.yml` 设置了更长的[时间限制](#budget)，可能更久。在强制执行的规则下，运行结束时该行保持原样。

答案会在 Approvals 下次评估该拉取请求时显示，例如在有人批准它或请求更改时。此时该行会显示例如「`repo/change_risk`：报告为 `low`（advisory）」。

* **该行仍然显示无结果**：等到运行的时间限制结束，然后让某人批准该拉取请求或请求更改
* **你的分类器没有对应行**：检查命名该分类器的规则是否有 `verdict`，以及其 `paths` 是否匹配你更改的文件

## 在规则中读取分类器的答案

要让规则依赖分类器的答案，在条件中写下分类器的名称：规则自身的 `if`，或某个 [`override`](https://code.claude.com/docs/en/approvals-policy#override) 的 `if`。一旦 `repo/change_risk` 在 `advisory` 下表现良好，就把它的名称移入某个覆盖项的 `if`。

将严格的裁决（verdict）保留在规则本身上，因为规则的裁决会在[运行没有给出答案时](#what-a-rule-sees-when-a-classifier-run-gives-no-answer)生效。

要要求两人批准，或当 `repo/change_risk` 分类器回答 `low` 时只要求一人，可编写如下规则：

```yaml
# .claude/approvals.yml
version: 1
rules:
  - purpose: "Two people. One is enough when the risk is low."
    paths: ["**"]
    verdict: { claude: comments, seats: 2 }
    override:
      - { if: "repo/change_risk = low", verdict: { claude: comments, seats: 1 } }
```

### 在条件中读取分类器的方式

条件可以按以下形式读取分类器：

| 形式 | 示例 | 读取的内容 |
| :- | :- | :- |
| 仅名称 | `"repo/change_risk <= medium"` | 唯一的输出 |
| `.output` | `"repo/api_review.breaking = yes"` | 按名称读取一个输出。当分类器定义有多个输出时为必需 |
| `.severity` | `"repo/api_review.severity >= high"` | 最差的未关闭发现，取值为 `none`、`minimal`、`low`、`medium`、`high` 或 `critical`。需要在 `tools` 中包含 `findings` |
| `(input=value)` | `"claude/code_review(level=deep) = pass"` | 使用该输入的一次运行。Code Review 的 `level` 为 `quick`、`standard` 或 `deep` |
| `= error`、`= incomplete` | `"repo/change_risk = error"` | 一次运行如何以无答案结束 |

## 分类器定义文件的键

在 `def.yml` 中编写分类器的定义，文件最大可达 64 KiB。完整文件示例见[分类器定义示例](#example-classifier-definition)。

你可以在 `def.yml` 中编写以下键：

| 键 | 必需 | 值 |
| :- | :- | :- |
| `version` | 是 | `1`，写为裸数字 |
| `description` | 是 | 一行，最多 1,000 个字符 |
| `model` | 是 | 小写的模型家族名，例如 `opus` 或 `sonnet`，或来自[模型概览](https://platform.claude.com/docs/en/about-claude/models/overview)的某个正式可用（generally available）模型的精确 Claude API ID。该模型必须[支持自动模式（auto mode）](https://code.claude.com/docs/en/permission-modes.md#eliminate-prompts-with-auto-mode) |
| `prompt` | 此项或 `prompt.md` | 问题。较长的提示词可保存在 `def.yml` 旁的 `prompt.md` 中，最大 512 KiB |
| [`outputs`](#outputs) | 否 | 输出名称到其类型和值的映射 |
| [`inputs`](#inputs) | 否 | 规则可设置的输入名称映射 |
| [`tools`](#tools) | 否 | 列表 |
| [`budget`](#budget) | 否 | `{ time, cost }` |

如果你命名的是模型家族，分类器会使用该家族最新的模型，因此成本和答案可能在没有拉取请求的情况下发生变化。如果你命名的是精确 ID，当该模型退役时分类器会停止加载。你组织的允许模型列表适用于这些运行。

### `outputs`

为每个输出指定 `type`，名称和值使用小写字母、数字和 `_`。不要将输出命名为 `severity`，也不要把 `true`、`false`、`error`、`incomplete` 或 `complete` 用作值。给 `"yes"` 和 `"no"` 加上引号。

| `type` | 还需要 | 条件中的[运算符](https://code.claude.com/docs/en/approvals-policy.md#if) |
| :- | :- | :- |
| `criteria` | `values`，一组词 | `=`、`!=` |
| `ordinal` | `values`，从低到高 | 全部六种 |
| `numeric` | `min` 和 `max`，整数 | 全部六种 |

### `inputs`

输入是规则可以为一次运行设置的值。在 `def.yml` 的 `inputs` 下定义每个输入，然后在规则中分类器名称后的圆括号里设置它，例如 `repo/change_risk(rigor=thorough)`。为每个输入指定 `default`，以及 `values` 或 `min` 和 `max`，例如 `rigor: { values: [quick, thorough], merge: right, default: quick }`。在你的提示词中说明每个值会改变什么。

输入的 `merge` 说明当多条规则在同一个拉取请求上要求不同值时会怎样：

| `merge` | 运行情况 |
| :- | :- |
| `left`、`right` | 运行一次，使用在 `values` 中靠前或靠后的那个词 |
| `min`、`max` | 运行一次，使用较小或较大的数字 |
| `list` | 运行一次，包含所有被要求的词 |
| 省略 | 每个值各进行一次单独计费的运行 |

### `tools`

在 `tools` 下列出条目，可以让一次运行做更多事情：

| 条目 | 允许运行做什么 | 限制 |
| :- | :- | :- |
| `findings` | 读取拉取请求评审线程的部分内容，将发现报告为新发现，并解决或重新打开其自己的发现 | 16 个未关闭线程 |
| `comment` | 发布一条评论 | 5,000 个字符 |
| `code` | 读取 diff 之外的文件 | 只读 |
| `labels` | 添加仓库已有的标签，并移除它添加的标签 | 8 个标签。不能添加名称以 `approvals:` 或 `claude-` 开头的标签 |
| `reviewers` | 添加评审人，并移除它添加的评审人 | 8 个评审人 |

Approvals 在观察模式下以及某些拉取请求上会保留（不开放）一次运行的部分 `tools`：

* **在观察模式下**：一次运行只保留其 `tools` 中的 `findings` 和 `code`。Approvals 可以在自己的评论中列出发现，并且不会打开新的评审线程。只要你的策略文件，或每个命名该分类器并匹配已更改文件的规则，都写着 [`mode: observe`](https://code.claude.com/docs/en/approvals-policy#rule-keys)，这一点就成立。
* **在某些拉取请求上**：运行不会添加评论、标签、评审线程或 GitHub 评审请求。例子包括来自 fork 的拉取请求，以及作者没有写入权限的拉取请求

#### `labels`

如果某个标签会决定合并、部署或工作流的通过与否，不要授予 `labels`。运行添加的标签是拉取请求上的真实标签，任何读取标签的东西都可能据此行动。

#### `reviewers`

在你的提示词中按登录名（login）说明要添加谁。当一条[适用](https://code.claude.com/docs/en/approvals-policy.md#how-rules-combine-into-one-verdict)且[读取分类器答案](#read-a-classifier’s-answer-from-a-rule)的规则生效时，**Claude Approvals** 检查可以在 [`seats`](https://code.claude.com/docs/en/approvals-policy#verdict) 之外等待他们的批准。请指定拥有写入权限的人。如果策略文件位于子目录中，请[只在 `advisory` 下列出该分类器](https://code.claude.com/docs/en/approvals-policy#policy-files-in-subdirectories)。

要移除无法批准的评审人，如果提示词中写了他的名字，先合并对提示词的更改，并等待五分钟。然后在拉取请求上评论 [`@claude approvals rerun`](https://code.claude.com/docs/en/approvals-pull-requests#comment-commands-for-approvals)。

### `budget`

在 `budget` 下设置 `time`、`cost` 或两者，例如 `budget: { time: 300, cost: 5 }`。达到任一限制的运行会停止，随后条件读取 `incomplete`。如果你要求的超过最大值，运行会得到最大值，Approvals 会向你发出警告。

| 键 | 单位 | 默认值 | 最大值 |
| :- | :- | :- | :- |
| `time` | 整秒 | `600` | `3600` |
| `cost` | 整数美元 | `10` | `10` |

当一次运行的估算支出达到 `cost` 时，Approvals 会停止该运行，实际账单可能更高。低于 5 美元时，针对大型拉取请求的运行可能在给出答案前就停止。

## 分类器运行的行为

规则的结果可能取决于其分类器何时运行、运行可以读取什么以及它是否给出答案。

### 分类器何时运行

`repo/` 分类器只有在你在匹配的规则中命名它时才会在拉取请求上运行：在 `if`、覆盖项的 `if`、`reuse` 条件或 `advisory` 中。对于[来自 fork 的拉取请求](https://code.claude.com/docs/en/approvals-pull-requests.md#pull-requests-from-forks-and-outside-contributors)，在维护者为该提交作担保之前，`repo/` 分类器不会启动。关于 `claude/code_review`，参见[Approvals 何时开始评审](https://code.claude.com/docs/en/approvals-setup.md#what-approvals-costs)。

* **什么可以启动一次运行**：拉取请求以可评审状态打开、被标记为可评审，或被重新打开。更改 diff 的推送、基础分支的变更，以及[重新运行 Claude Approvals 检查](https://code.claude.com/docs/en/approvals-pull-requests.md#comment-commands-for-approvals)也可以启动一次运行。在[你的策略不再处于观察状态](https://code.claude.com/docs/en/approvals-setup.md#enforce-your-policy-and-require-claude-approvals)之后，Approvals 会自行评估一些已打开的拉取请求，这也可能启动一次运行。
* **运行哪个定义**：默认分支上的定义和提示词副本。拉取请求自己的副本不会运行。该文件夹中的文件是[受保护文件](https://code.claude.com/docs/en/approvals-policy.md#protected-files)。
* **定义变更会结束更早的答案**：对 `def.yml` 或 `prompt.md` 的编辑一旦进入默认分支就生效。已打开的拉取请求会保留其检查结果，直到下一次评估，例如一次推送或重新运行。该次评估会丢弃更早的答案，分类器可能再次运行。
* **在更改 diff 的推送之后**：在 [`reuse`](https://code.claude.com/docs/en/approvals-policy#reuse) 保留它的地方，或者在推送只更改了规则未命名该分类器的已覆盖文件时，更早的答案仍可算数
* **顺序**：使用默认的 `run: sequential` 时，覆盖项的分类器通常会等待它上方的覆盖项。使用 `run: parallel` 时，它们可以同时全部启动，这可能会为没有任何 verdict 需要的运行计费。

### 分类器运行可以读取和更改什么

`repo/` 分类器的运行是 Anthropic 基础设施上的一个 Claude Code 云会话。如果你的组织要求自托管计算，条件会读取 `error` 来代替该运行的答案。

检查该会话可以读取什么以及可以更改什么：

* **可以读取什么**：拉取请求的标题、描述、标签、作者、更改的文件、diff、批准和必需评审人，分类器更早的运行，你的策略文件，以及 `.claude/classifiers/` 下的文件。在 `tools` 中包含 `findings` 时，它会读取评审线程的部分内容
* **`code` 增加了什么**：拉取请求头部和默认分支上文件的只读副本，但不包含某些文件，例如 `CLAUDE.md`、`AGENTS.md`、`.claude/`、`.mcp.json`，以及名称以 `.pdf` 结尾的文件
* **可以更改什么**：该会话的 GitHub 访问权限是只读的。当 [`tools`](#tools) 列出会写入的条目时，运行会记录它请求的操作，Approvals 可以在运行结束后执行这些操作。

一次运行会读取拉取请求作者编写的文本，而这些文本可能试图引导分类器的答案。对于重要的路径，请在不读取任何分类器的规则中[要求由人来批准](https://code.claude.com/docs/en/approvals-github-rules.md#ask-for-a-person-who-isn’t-an-author)。

### 分类器运行没有给出答案时规则看到什么

当一次运行结束时没有答案，条件通常会读取以下值之一：

| 条件读取的值 | 何时 |
| :- | :- |
| `incomplete` | 运行自行结束但没有可用答案，例如达到其[时间或成本限制](#budget) |
| `error` | 运行未能启动、被中断，或运行时间超过了检查等待的时长 |

在这两种情况下，需要该答案的覆盖项会保留规则自身的 `verdict`。规则自身需要该答案的 `if` 会使 **Claude Approvals** 检查失败，标题为 **分类器没有结果**。

要选择另一种 verdict，请在读取答案的覆盖项之上，为 `= error` 或 `= incomplete` 添加[一个覆盖项](https://code.claude.com/docs/en/approvals-policy.md#override)。覆盖项不能为规则自身 `if` 中缺失的答案选择另一种裁决。请把读取分类器的比较从规则的 `if` 移到覆盖项中。

## 分类器运行的费用

调用模型的一次运行会按 token 向你的组织用量额度计费：

| 分类器 | 计费内容 |
| :- | :- |
| 自定义分类器，`repo/<name>` | 每次运行。包括观察模式下的运行、`advisory` 下的运行，以及以无答案结束的运行。出现错误后，Approvals 可以自行重新启动该运行，且可能不止一次，这些运行每次都会计费 |
| `claude/diff` | 每个调用模型的答案 |
| `claude/code_review` | 按 [Code Review](https://code.claude.com/docs/en/code-review-costs.md) 计费 |

### 限制自定义分类器的成本

你可以限制单次运行、限制每月花费、选择成本更低的模型，或减少启动的运行次数：

* **限制单次运行**：在分类器的 `def.yml` 中添加 `budget: { cost: 5 }`。当一次运行的估算支出达到该美元数额时，Approvals 会停止该运行，实际账单可能更高。未设置 [`budget`](#budget) 时，上限为 10 美元
* **限制每月花费**：在 [**Organization settings > Usage**](https://claude.ai/admin-settings/usage) 设置[分类器运行的支出上限](https://code.claude.com/docs/en/approvals-setup.md#limit-what-a-policy-costs)，该操作需要 Owner 角色
* **选择成本更低的模型**：在 `def.yml` 中更改 `model`，例如从 `opus` 改为 `sonnet`
* **减少运行次数**：把对 `def.yml` 和 `prompt.md` 的编辑放在一个拉取请求中。每次编辑合并后，分类器都会在每个已打开的拉取请求的下一次评估时再次运行

## 相关资源

* [Claude Approvals 策略文件参考](https://code.claude.com/docs/en/approvals-policy.md)：条件、覆盖项、`reuse` 和 `findings`
* [设置 Claude Approvals](https://code.claude.com/docs/en/approvals-setup.md)：观察模式、强制执行和支出上限
* [排查 Claude Approvals 问题](https://code.claude.com/docs/en/approvals-troubleshooting.md)：分类器没有给出答案时
* [数据使用](https://code.claude.com/docs/en/data-usage.md)：Anthropic 如何处理来自 Claude Code 的数据
