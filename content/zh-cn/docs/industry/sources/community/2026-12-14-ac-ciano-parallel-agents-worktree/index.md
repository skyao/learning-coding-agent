---
title: "在同一仓库并行运行 Claude Code 与 Codex：git worktree 与「完成」判定"
linkTitle: "并行运行 Claude 与 Codex"
date: 2026-12-14
originalTitle: "Claude CodeとCodexを同じリポジトリで並列に動かす：git worktreeと「完了」の判定"
sourceUrl: "https://zenn.dev/ac_ciano/articles/parallel-coding-agents-git-worktree"
author: "ac_ciano"
publisher: "Zenn"
language: ja
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [多智能体, 协作流程, 运行环境]
products: [claude-code, codex, opencode]
dateNote: "date 取 Zenn API 的 publishedAt（日本时间 2026-12-14）。"
---

{{< source-info >}}

**收录说明**：Zenn 上的个人技术文章（日文）；作者是 Ordewell（Apache-2.0）的开发者，文中注明写作借助翻译与生成 AI、命令与行为基于 Ordewell 0.17.1。文章讨论在同一仓库用 git worktree 并行运行 Claude Code、Codex 等编程智能体，以及任务图、完成判定和合并流程，并给出 Ordewell 演示输出。通过 Zenn 文章 API 取正文；提示框还原为引用块，删去文末作者卡片、目录与讨论区。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：作者为说明在单一仓库并行运行多个编码 agent（如 Claude Code 与 Codex）时如何避免文件互相覆盖和 diff 混乱，以自己开发的开源项目 Ordewell（Apache-2.0，文中命令与行为基于 0.17.1）为例介绍工作方式。它为每个任务创建独立 git worktree 与分支，并把原检出中的 `node_modules`、`.env` 和 agent 配置文件链接到各 worktree，或通过 `worktreeSetupCommand` 执行准备命令；执行前先由只读规划器生成带依赖关系的任务图供人审阅修改，独立任务并行、依赖任务在前置任务合入每次 run 的集成分支后再开始，可在同一计划中为不同任务混合 Claude Code、Codex、OpenCode、GitHub Copilot CLI、Gemini CLI 等 14 种 agent。任务完成不以进程正常退出为准，而要求 agent 调用 Ordewell 通过 MCP 提供的 `task_complete` 报告 `done`（未报告只催一次，仍无报告则交给人），检查—修复循环默认 3 轮、最多 10 轮；执行结果默认不自动合入当前检出分支，需人工 review/merge/discard，冲突先让同一 agent 在保留的 worktree 中修复（默认最多 2 次），否则交给人。作者还列出 worktree 不是沙箱、不隔离数据库和端口、规划器可能写出糟糕计划、更快触及使用上限、1.0 前可能有破坏性变更等限制。

**保留理由**：提供了多 agent 并行开发从 worktree 准备、任务图规划、`task_complete` 完成判定、检查—修复循环到冲突修复与人工合并的具体机制，并附可运行的 `ordewell demo` 输出与安装方式。

---

> 笔者母语并非日语，因此借助翻译和生成 AI 写作。文中的命令与行为基于 Ordewell 0.17.1。如有不易理解之处，欢迎在评论区告知。

在终端里运行一个 Claude Code 时体验是舒适的。麻烦的是，在另一个终端里也开始运行 Codex 的时候。在同一个工作目录中，两个智能体改写同一个文件，一方写了一半的重构会破坏另一方的测试。最后剩下的会是一份分不清哪处改动是谁做的、甚至不知道是否已经完成的 diff。

我一直为解决这个问题开发名为 Ordewell 的开源软件（OSS，Apache-2.0）。本文按顺序总结在同一仓库中并行运行多个智能体时发现需要做的事情，从用原生 git 能做到的部分开始。Ordewell 作为「如果是我的话会这样实现」的一个示例出现。

## 1. 分工作场所：给每个任务准备 worktree 和分支

最有效的是按智能体分开工作树（worktree）。使用 git worktree 后，仓库仍然只有一个，但每个分支可以拥有不同的目录。

```
git worktree add -b task/api ../myapp-api main
git worktree add -b task/docs ../myapp-docs main

# それぞれのディレクトリでエージェントを起動する
cd ../myapp-api && claude
cd ../myapp-docs && codex

# 片付け
git worktree list
git worktree remove ../myapp-api
```

这样就不会发生文件覆盖了。不过实际跑起来后，有几个容易卡住的地方。

首先，新的 worktree 里既没有 `node_modules` 也没有 `.env`。因为两者都不在 git 管理范围内。每次都要重新安装，或者用某种方式共享。Ordewell 会把原始检出中的 `node_modules`、`.env` 文件和智能体配置文件链接到各个 worktree。对于这样还不够的项目，可以在配置的 `worktreeSetupCommand` 中写命令，代替链接来执行。

其次，worktree 只分开了文件。使用同一个数据库、同一个端口、同一个全局缓存的任务，即使目录不同也会冲突。智能体本身也以自己的用户权限运行，所以能够触及 worktree 之外。worktree 不是沙箱。

## 2. 先做计划：执行前可审查的任务图

即使分开了工作场所，「哪些可以同时跑」仍然是另一个问题。例如同时开始「添加 API 端点」和「为这个端点写文档」，文档这一侧就会去写尚不存在的代码。

因此，不是把目标直接交给智能体，而是先整理成带依赖关系的任务列表（任务图），由人阅读后再执行，按这样的顺序来做。在计划阶段，可以在智能体写入任何内容之前修正不妥的任务拆分或多余的任务。

在 Ordewell 中输入一个目标后，规划器（planner）会阅读仓库、询问模糊点，然后写出计划。规划器只读，对工作区的写入会被拒绝。所有改动都由计划中的任务来完成。执行前，可以改写每个任务的提示词、依赖关系、智能体、模型、effort、模式。

![Ordewell 终端版。左侧规划器阅读仓库并提问，右侧显示带依赖关系的计划](images/img-01-0c0336.png)  
*终端版画面示例。左侧是与规划器的对话，右侧是计划。可以看到规划器尝试执行 `npm install ioredis` 被拒绝。*

补充一点，在制定计划阶段规划器也会使用模型。另外，只读的调查任务有时会在执行计划之前就开始运行。并不是「在批准计划之前什么都不会发生」。

## 3. 独立任务并行，依赖任务按顺序

有了图之后，调度本身很简单。没有依赖的任务同时开始，有依赖的任务在前提任务的结果齐备后开始。

重要的是「前提任务的结果」指什么。在 Ordewell 中，会提交通过的任务的工作，并合并到每次运行（run）各有一条的集成分支。后续任务会在前提任务的工作进入这个集成分支之后，在其基础上开始。这是为了不是在推测上、而是在实际进入的代码上继续累积。

也可以给每个任务分配不同的智能体。例如实现用 Claude Code、测试用 Codex、文档用 OpenCode，可以在一个计划中混用（目前有 Claude Code、Codex、OpenCode、GitHub Copilot CLI、Gemini CLI 等 14 种）。只要是已登录的智能体，就不需要另外准备 API 密钥。

![Ordewell 桌面版的计划图。阶段 1 中三个任务分别用 Claude Code、Codex、GitHub Copilot CLI 同时运行，阶段 2 的测试执行脚本和阶段 3 的修复、审查任务在等待](images/img-02-d93b85.webp)  
*桌面版的计划图。这是一个演示用项目，智能体的动作由脚本重现。第 4 项测试和第 5 项修复组成最多 3 轮的循环。*

## 4. 进程退出不能证明「完成」

并行运行时，逐一确认各任务是否真的完成会变得很麻烦。直观上容易把「智能体进程正常退出就视为完成」，但这靠不住。因为智能体 CLI 即使中途放弃工作、留下问题停住，作为进程也可能正常退出。

目前 Ordewell 使用的判定如下。

- 智能体任务只有调用 Ordewell 通过 MCP 提供的工具 `task_complete`，并报告 `done` 与工作内容时才算合格。也可以报告 `blocked` 或 `failed`。
- 未报告就结束回合的任务不算合格。只发送一次催促报告的消息，如果仍无报告，则等待人的判断。
- 脚本任务在命令以退出码 0 结束时算合格。
- 不会让另一个模型来评分。

对于「修到测试通过为止」这类工作，使用把检查和修复配成对的循环。检查失败时运行修复任务，其结果进入集成分支后再次检查。重复直到检查通过或达到轮数上限（默认为 3，最大 10）。

不过，`task_complete` 的报告是「智能体如此申报」的记录，并不是代码正确的证明。正因如此，才以把测试这类机械检查放进计划、最后由人阅读 diff 为前提。

## 5. 合并：最后才由自己亲手合进自己的分支

进入集成分支的工作，默认不会自动合并到正在检出的分支。阅读 diff 后再决定合并还是丢弃。在 CLI 中如下。

```
ordewell merge review   # この実行の diff を見る
ordewell merge          # チェックアウト中のブランチにマージする
ordewell merge discard  # この実行を捨てる
```

并行分支之间发生冲突时，首先让该任务自己修复。在保留下来的 worktree 中再次运行同一个智能体，让它合入最新的集成分支（默认最多 2 次）。只有确认没有残留冲突标记、原有工作确实被包含等之后，才认可为修复成功。如果还是不行，就展示冲突的文件名并等待人处理。不会动本地的工作树。

自动运行和自动合并可以通过选择启用（opt-in）打开。不过，建议一开始保持手动，看看会在哪里停下。

## 小例子：`ordewell demo` 的输出

用实际输出看看前面的流程。`ordewell demo` 用脚本化替身代替智能体，除此之外（计划引擎、调度器、git worktree、循环）都真实运行的演示。在一次性仓库中添加 `slugify()`。以下是输出的节选（保持英文）。

```
Goal  Add a slugify() helper to tinyslug, with tests and docs
  #1 Write slugify()            scripted runner Ada  starts at once
  #2 Write its tests            scripted runner Bo   starts at once
  #3 Document it in the README  scripted runner Cy   starts at once
  #4 Check: run the tests       scripted runner Dee  after #1 #2 · repeats with #5 until it passes, up to 3 rounds
  #5 Fix what the check found   scripted runner Ada  after #4
  #6 Add a changelog entry      scripted runner Cy   after #3 #4
00:12  ▶ #1 Write slugify()  scripted runner Ada · worktree on ordewell/e7e1d7c2/1-write-slugify
00:12  ▶ #2 Write its tests  scripted runner Bo · worktree on ordewell/e7e1d7c2/2-write-its-tests
00:13  ▶ #3 Document it in the README  scripted runner Cy · worktree on ordewell/e7e1d7c2/3-document-it-in-the-readme
...
00:25  ✗ #4 Check: run the tests round 1 of 3 failed: slugify("Hello,  World!") gives "hello---world-", not "hello-world"
00:25  ▶ #5 Fix what the check found  scripted runner Ada · worktree on ordewell/e7e1d7c2/5-fix-what-the-check-found
00:33  ✓ #5 Fix what the check found done  verdict from its task_complete report · landed on ordewell/e7e1d7c2/integration
00:37  ✓ #4 Check: run the tests round 2 of 3 passed  verdict from its task_complete report
...
00:41  ordewell › Merged ordewell/e7e1d7c2/integration into your checked-out branch.
```

从 #1 到 #3 各自在自己的 worktree 和分支中同时开始。#6 是执行前由人编辑计划添加的任务（这个操作也是演示脚本的一部分）。#4 的检查在 #1 和 #2 进入集成分支后运行，第 1 轮失败。于是 #5 的修复加入，第 2 轮通过。最后把集成分支合并到正在检出的分支。

## 局限

这是前面所述内容的另一面，在此总结一下。

- 规划器也是 LLM，所以有时会写出糟糕的计划。之所以允许在执行前编辑计划，就是为了这个。
- worktree 只分开文件，不分开数据库和端口。智能体以自己的权限运行。
- 并行分支之间的冲突即使尝试修复，有时也会停下。
- 因为是并行运行，也会更快达到智能体的使用上限。达到上限的任务会暂停，之后可以恢复，或者转给另一个智能体。
- Ordewell 还在 1.0 之前，次要版本可能包含破坏性变更。

## 如何试用

不需要智能体和登录的演示，只要有 Node.js 和 git（2.38 以上）就能运行。

```
npx ordewell demo
```

在一次性仓库中运行，该仓库最后会被删除。请不要通过管道或 CI，而是直接在终端中运行。

要在自己的项目中使用，需要已登录的编程智能体（Claude Code 或 Codex 等）或提供商的 API 密钥。

```
# macOS / Linux（単体のバイナリで、Node.js は不要）
curl -fsSL https://ordewell.ai/install.sh | sh

# Windows は npm で（Node.js 20.3 以上）
npm install -g ordewell
```

安装后，在项目目录中运行 `ordewell` 就会打开终端版。

- 仓库：<https://github.com/ordewell/ordewell>
- 文档（英语）：<https://ordewell.ai/docs>

应该也有很多人用原生 git worktree 和 shell 脚本做类似的事。如果对这种做法有不同看法，或者觉得这里有问题，欢迎在评论区告知。
