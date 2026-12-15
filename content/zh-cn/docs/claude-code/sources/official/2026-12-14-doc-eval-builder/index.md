---
title: "文档：用 /eval-builder 测试和调优代码评审"
linkTitle: "文档：/eval-builder"
date: 2026-12-14
originalTitle: "Test and tune code review with /eval-builder"
sourceUrl: "https://code.claude.com/docs/en/eval-builder"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [协作流程, 功能更新]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期；2026-12-02 的文档索引（llms.txt）中还没有这一页。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 .md）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：`/eval-builder` 用仓库的 Git 历史构建代码评审的测试集：找出「引入了后来被修复的 bug」的旧 PR，让 `/code-review` 按合并时的状态重跑，看它能抓到哪些 bug；对漏掉的 bug 在根目录 `REVIEW.md` 加规则后再测。它也能测试 Claude Approvals 的自定义分类器：改分类器文件后重跑即可。测试集保存在 `.claude/code-review/eval/`，可提交给团队共用，再次运行会复用已保存的测试集。该命令处于公开 beta，需要 Claude 订阅（不支持 API key）、Claude Code v2.1.346 或更高、保持 telemetry 开启、包含 bug 修复或回滚的完整 Git 克隆，代码评审 eval 还要用 Opus 5 之外的模型来运行和评分；启用 HIPAA 的组织不可用。eval 计入用量。

**保留理由**：记录把代码评审本身纳入评测（用历史 bug 回放）、用 `REVIEW.md` 调优的闭环，以及 beta 的版本与环境条件。

---

用 /eval-builder 测试和调优代码评审

> 了解 `/code-review` 能抓到你过去的哪些 bug，根据结果调优 `REVIEW.md`，并测试 Claude Approvals 分类器。

`/eval-builder` 命令会向你展示仓库过去的 bug 中哪些被 [`/code-review`](https://code.claude.com/docs/en/code-review-local) 漏掉了，并帮助你编写 [`REVIEW.md`](https://code.claude.com/docs/en/code-review-customize#use-review-md-for-review-only-rules) 规则，让它能抓到更多 bug。

它会构建一个评估（eval），在你 Git 历史中的旧 pull request 上运行 `/code-review`，看看评审当时能否抓到这些 bug。

第一次运行 `/eval-builder` 时，Claude 会带你完成以下步骤：

1. **找出过去的 bug**：Claude 找出那些引入了你后来修复的 bug 的 pull request，并把它们保存为一个测试集。
2. **测试评审**：`/code-review` 按你合并这些 PR 时的状态逐一评审测试集中的每个 pull request，你就能看到它抓到了哪些 bug。
3. **弥补缺口**：针对它漏掉的 bug，你在 `REVIEW.md` 中添加一条规则，然后再次运行测试，看看这条规则是否有帮助。

`/eval-builder` 也可以为 [Claude Approvals](https://code.claude.com/docs/en/approvals.md)[测试自定义分类器](#test-a-claude-approvals-classifier)。

## 何时使用 `/eval-builder`

在以下情况下使用 `/eval-builder`：

* **你想在自己的代码上评估 `/code-review`**：看看它能抓到过去的哪些 bug，以及在哪些地方存在缺口
* **有 bug 逃过了评审**：查明 `/code-review` 为什么漏掉它，并用一条 `REVIEW.md` 规则补上缺口
* **你正在修改根目录的 `REVIEW.md`**：在合并更改前确认它确实有帮助

## `/eval-builder` 的要求

`/eval-builder` 处于公开测试版（public beta）。要使用它，你需要：

* 一个 [Claude 订阅](https://code.claude.com/docs/en/feature-availability.md#features-that-require-a-claude-subscription)。API 密钥不受支持，因此如果你在 shell 或设置中设置了 [`ANTHROPIC_API_KEY` 环境变量](https://code.claude.com/docs/en/authentication#authentication-precedence)，请在启动 Claude Code 前将它移除。
* Claude Code v2.1.346 或更高版本
* 保持遥测（telemetry）开启。`DISABLE_TELEMETRY`、`CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 以及[其他一些设置](https://code.claude.com/docs/en/env-vars.md#features-that-need-feature-flag-fetching)会关闭 `/eval-builder`。
* 一个完整克隆的 Git 仓库，其历史中包含 bug 修复或回滚
* 对于代码评审评估，一个除 Claude Opus 5 之外的会话[模型](https://code.claude.com/docs/en/model-config.md#setting-your-model)，例如 Claude Opus 5.5，用于运行评审并为评审打分
* 在原生 Windows 上进行代码评审评估时，需要 [Git Bash](https://code.claude.com/docs/en/setup.md#install-on-native-windows)

在 Claude 订阅下，[启用了 HIPAA](https://code.claude.com/docs/en/hipaa-setup.md) 的组织无法使用 `/eval-builder`。

## 使用 `/eval-builder` 测试 `/code-review`

要开始一次评估，请在终端的仓库根目录打开 Claude Code，并在提示符下运行 `/eval-builder`：

```text
/eval-builder
```

随后 Claude 会带你完成构建测试集、运行评估、扩充测试集以及调优 `REVIEW.md` 的过程。再次运行该命令时，Claude 会复用你已保存的测试集。

### 构建测试集

测试集是一组过去的 pull request 列表，用于在其上运行 `/code-review`。其中一些引入了你后来修复的 bug，另一些则是健康的，没有已知 bug。

Claude 会帮你找出这些 pull request，然后由你检查：

1. 告诉 Claude 你在哪里记录事件，或者让它只使用 Git 历史。它会找出最多三个引入了 bug 的 pull request，以及相似的健康 pull request。
2. 检查每个 pull request 是否确实引入了对应的 bug，并确认描述是否正确。然后让 Claude 把测试集保存到 `.claude/code-review/eval/` 文件夹。
3. 要与团队共享测试集，可以提交该文件夹。

### 运行评估

评估会在测试集中的每个 pull request 上运行 `/code-review`，并检查它是否报告了你已经知道的 bug。要启动一次评估，在 Claude 提议运行时批准即可。默认情况下，`/code-review` 会以 `high` 强度（effort）对每个 pull request 评审三次。

> [!NOTE]
>
> 构建测试集和运行评估都会计入你的用量。每次运行前，Claude 会显示评审次数和该次运行的成本上限，而你的总消耗可能高于该上限。

### 解读评估分数

评估结束后，Claude 会显示 `/code-review` 抓到了多少已知 bug，以及在健康的 pull request 上发出了多少条评论。

以下是一个缩短后的示例，来自在某个公开仓库上的首次运行：

```text
Recall      3 of 4 findings caught
Noise       4.1 comments per review of a healthy PR, 0.3 of them important
```

这些行展示了 `/code-review` 的表现：

* **召回率（Recall）**：`/code-review` 抓到了多少已知 bug。每个 bug 算作一个发现项（finding），一个 pull request 可以有多个发现项。当某个 bug 所在 pull request 的评审中超过一半为其给出重要（important）的严重度时，该 bug 算作被捕获。
* **噪声（Noise）**：`/code-review` 评审一个健康的 pull request 时平均发出多少条评论。被你标记为真实 bug 的评论不计入。

> [!NOTE]
>
> 这些分数是针对 `/code-review` 命令的。[Code Review](https://code.claude.com/docs/en/code-review.md) 服务会在 GitHub 上对你的 pull request 发表评论，它运行自己的评审，因此结果可能不同。

每项分数都综合了许多 pull request 的结果。要查看 `/code-review` 漏掉了哪些 bug 以及原因，可以询问 Claude。结果保存在测试集旁边，因此你也可以询问更早的运行结果。

要把健康 pull request 上的重要评论标记为真实 bug，可以让 Claude 列出它们。如果某项 `REVIEW.md` 更改后噪声下降了，可以询问 Claude 哪些评论消失了。其中一些可能原本就是真实 bug。

### 扩充测试集

在测试一条 `REVIEW.md` 规则之前，让 Claude 向你的测试集中添加更多 pull request。目标是至少 20 个引入了 bug 的 pull request，以及同样多的健康 pull request，这样你的分数才足够稳定，便于比较。

修复另一个 bug 之后，再次运行 `/eval-builder`，让 Claude 添加引入该 bug 的 pull request。

### 调优 `REVIEW.md`

一旦你的测试集有 20 个引入了 bug 的 pull request，评估会保留其中约三分之一作为最终检查。你只能看到这三分之一的总体分数，因此可以判断一条规则是否也能在你并非为之编写的 bug 上生效。

在合并每条 `REVIEW.md` 规则之前先测试它：

1. 为了让每次运行可比较，[禁用自动更新](https://code.claude.com/docs/en/setup.md#disable-auto-updates)，并保持相同的模型和测试集。
2. 要查看相同运行之间的分数波动有多大，在修改 `REVIEW.md` 之前先运行评估两次。
3. 在仓库根目录的 `REVIEW.md` 中添加一条规则，或者让 Claude 建议一条。如果没有这个文件，就创建它。
4. 再次运行评估。Claude 会显示分数变化是否 `more than chance`（超出随机波动），并建议是否保留这条规则。
5. 要让 [`/code-review` 遵循这条规则](https://code.claude.com/docs/en/code-review-local#what-the-review-reads-and-edits)，请将 `REVIEW.md` 合并到你的默认分支。托管的 Code Review 服务[读取同一个文件](https://code.claude.com/docs/en/code-review-customize.md#which-branch-review-md-is-read-from)，因此它的评审也可能随之改变。

## 使用 `/eval-builder` 测试 Approvals 分类器

要在合并前检查[自定义分类器](https://code.claude.com/docs/en/approvals-classifiers.md)的答案，请在终端的 Claude Code 提示符下运行 `/eval-builder classifier`，后接分类器的名称。除了 [`/eval-builder` 的要求](#requirements)，分类器的 [`outputs`](https://code.claude.com/docs/en/approvals-classifiers#outputs) 键还必须使用 `criteria` 或 `ordinal` 类型。

这个示例测试一个名为 `change_risk` 的分类器：

```text
/eval-builder classifier change_risk
```

Claude 会帮助你挑选过去的 pull request，然后由你说出分类器对每一个应该给出什么答案。

随后评估会在这些 pull request 上运行分类器，并显示有多少答案正确，如下面的缩短摘要所示：

```text
Right       5 of 6 answers (83%), each by more than half of its case's 3 reviews
Wrong       pr-2092 (high, expected risk = low)
```

要修正错误的答案，请在工作树中修改分类器的文件，然后再次运行评估。分类器评估同样会[计入你的用量](#run-an-eval)。

## 相关资源

* [用 `/code-review` 在本地评审](https://code.claude.com/docs/en/code-review-local)：运行 `/eval-builder` 所测试的评审
* [自定义 Code Review](https://code.claude.com/docs/en/code-review-customize.md)：编写你要测试的 `REVIEW.md` 规则
* [Approvals 分类器](https://code.claude.com/docs/en/approvals-classifiers.md)：编写你要测试的自定义分类器
