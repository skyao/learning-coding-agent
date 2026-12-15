---
title: "Cursor 现在是 Grok Build：实测重写后的 Agents Window"
linkTitle: "Grok Build 新版窗口实测"
date: 2026-11-30
originalTitle: "Cursor is now Grok Build. We tested its rewritten Agents Window"
sourceUrl: "https://kingy.ai/blog/cursor-grok-build-agents-window-test"
author: "Curtis Pyke"
publisher: "Kingy.ai"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [实测评测, 产品形态]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 Kingy.ai 文章页，用 extract.py 按 div.entry-content 抽取正文，删去文末的推广区块与推荐阅读；图片下载到 images/；原文存为 original.md。作者为 Curtis Pyke，文中说明作者在 MacBook Pro（M4 Pro、24 GB RAM、macOS 26.3）上用 Grok Build 3.32.24 对 Default 与 Beta 两版 Agents Window 做了切换、worktree 恢复和文件选择器测试，并列出测试局限。

**内容摘要**：Kingy.ai 在 MacBook Pro（Apple M4 Pro、24 GB RAM、macOS 26.3）上用 Grok Build 3.32.24 对比 Default 与 Beta 两版 Agents Window。团队称重写耗时约六周，新版点击事件中位耗时从 74 ms 降到 24 ms，但首个显示目标聊天的采样帧从 60 ms 变为 182 ms；用独立窗口录制器复测时每种模式 12 次受控切换，Default 在 75–97 ms 内显示目标回复、Beta 为 120–157 ms。Beta 在 multi-folder workspace 的 `@` 文件选择器中漏掉第二个根目录的文件，反转文件夹顺序后漏掉的目录随之改变，直接粘贴绝对路径可正常读取。迁移测试中，旧版未提交的 worktree 聊天在 Beta 中保留并可继续，补写的测试与原有未提交函数均通过；一个本地 MCP 探针在两种模式下都未暴露 fixture 工具，结论不确定。可用 Settings → Beta → Agents Window Type 切回 Default。

**保留理由**：提供对重写版 Agents Window 的一手对比实测过程与数据（切换延迟、worktree 续接、多根目录文件选择器缺陷），并附可复现步骤与限制说明。

---

Cursor 现在是 Grok Build：我们实测了它重写后的 Agents Window

Curtis Pyke

MacBook Pro、Apple M4 Pro、24 GB RAM、macOS 26.3

两条已保存的 100 行回复。八次经性能分析的切换和 20 次 a（译注：原文此处截断，原文为 "Two saved 100-line replies. Eight profiled switches and 20 a"）

没有增量支出。固定测试对话（fixture chat）和编码轮次使用了 inc（译注：原文此处截断，原文为 "No incremental spend. Fixture chat and coding turns used inc"）

运行 2026-11-30 · 核查 2026-11-30

[完整测试记录与文件](#kingy-receipt)

Lauren Tan 说，Grok Build 团队使用一组编码 agent 构建了这个用于管理编码 agent 的窗口的第一个原型。重写花了大约六周达到 Tan 所说的「完全对等（full parity）」。我们在同一台 Mac 上打开旧窗口和新窗口，看到了更具体的情况。Chromium 在 Beta 中记录到更短的点击事件。目标标记在 Beta 的采样帧中出现得更晚。用单独的窗口录制器复测时，Default 在这台 Mac 上也更早显示保存的回复。Beta 的提及选择器漏掉了第二个 workspace 文件夹中的文件，而 Default 找到了。[Lauren Tan 的说法](https://x.com/poteto/status/2127474814063645003)

如果你主要在一个仓库中工作，beta 值得在一个备用项目上试用。我们恢复了一个未完成的本地 worktree 聊天并完成了它的任务。如果你依赖跨多个 workspace 文件夹的 `@` 提及，请把 Default 窗口留在手边。在 3.32.24 版本上，我们可以在 **Settings → Beta → Agents Window Type** 下切回。

## 团队在六周内重写了什么

Cursor 于 11 月 30 日成为 Grok Build 桌面应用。重写覆盖了 Agents Window，即你打开、引导和审查 agent 会话的地方。熟悉的编辑器仍与之一起提供。SpaceXSI 表示已将重负载工作移到 worker 线程，并将新窗口与编辑器的 VS Code 内部实现分离。重写后的窗口以公开测试版发布。[SpaceXSI 发布公告](https://grok.com/news/cursor-is-now-grok-build)

Tan 将初始原型归功于发帖名为 @paulr\_co 的工程师。在她的叙述中，他使用 Grok Build Projects 在原型上启动并行 agent，然后更广泛的团队通过 Projects 的多人版本加入，使其达到对等并打磨完善。他们复用了 Dune，这是 Grok Bot 背后的客户端框架。在她 AI Engineer 演讲中，Tan 描述了 Dune 可强制执行的架构以及 Grok Bot 团队如何验证变更。SpaceXSI 的公告确认团队使用共享项目进行重写。六周的估计和对等评估来自 Tan。[Tan 的帖子](https://x.com/poteto/status/2127474814063645003) · [Tan 的 AI Engineer 演讲](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine) · [SpaceXSI 发布公告](https://grok.com/news/cursor-is-now-grok-build)

## 更快的点击仍让我们看着旧聊天

SpaceXSI 表示新 Agents Window 的响应速度是原来的三倍，并特别提到在长聊天之间切换。发布公告给出了这个倍数，但没有可复现的测试方法。我们在 Apple M4 Pro MacBook Pro 上的 Grok Build 3.32.24 中测试了该交互。我们在两个已保存聊天之间交替，每个聊天都有一条 100 行回复和唯一的末尾标记。Chromium 的 Performance 面板记录了 Default 和 Beta 各八次切换。这些切换期间没有模型生成。[SpaceXSI 的性能声明](https://grok.com/news/cursor-is-now-grok-build) · [Chromium 交互计时](https://web.dev/articles/manually-diagnose-slow-interactions-in-the-lab)

| Default 窗口 | Beta 窗口 |
| --- | --- |
| 点击事件 · **74 ms** | 点击事件 · **24 ms** |
| 首个采样到的新聊天帧 · **60 ms** | 首个采样到的新聊天帧 · **182 ms** |

每个值是八次切换的中位数。

![每种模式八次切换。点击事件时长中位数为 74 和 24 ms。首个采样到的目标帧分别在 60 和 182 ms，先是 Default 后是 Beta。](images/img-01-276995.webp)

*Kingy.ai 测量，2026 年 11 月 30 日。第二行显示胶片条采样。聊天可能出现在已记录帧之间。*

在这项试点中，Beta 的点击事件中位时长约为其三分之一。每次 Beta 切换都有一个点击后的帧仍显示前一个聊天。在其中一次切换中，Chromium 报告点击事件为 21 ms，而首个带目标标记的保存帧出现在 215 ms。Default 也有一次较慢的切换。它的第一次试验显示了加载旋转图标，目标标记首次记录在 393 ms。我们将那次试验保留在结果中。

截图之间的间隔各不相同。在 Beta 中，最后一张显示旧聊天的捕获帧与第一张显示目标标记的帧之间的间隔从 69 到 251 ms 不等。这使得该端点上确切的显示时间以及两种窗口模式的排名仍无定论。

### 后续：Default 在这台 Mac 上更早显示保存的回复

我们用单独的 Mac 窗口录制器重新运行了切换测试。在同一构建和同一台 Mac 上，我们保持窗口大小固定，将 DevTools 停靠在聊天下方，关闭 Changes 窗格，并在相同的两条保存回复之间交替。我们测量了每种模式 12 次受控切换，先测 Beta 再测 Default。没有模型生成新回复。

| Default 窗口 | Beta 窗口 |
| --- | --- |
| **75–97 ms** | **120–157 ms** |

每个范围括起样本中位数，从 Chromium 点击时间戳到目标回复最后一行出现的时间。对于每次切换，我们检查了最后一张不含该行的捕获帧和第一张显示该行的帧。这些帧之间的中位间隔在 Default 中为 23 ms，在 Beta 中为 21 ms。Beta 有一次 290 ms 的间隔，我们将其保留在分析中。

在这次匹配的运行中，Default 更早显示目标标记。将时钟从指针按下开始计时也给出相同顺序。该测试在一台运行着 DevTools 的 Mac 上测量捕获的应用窗口，因此结果适用于这些聊天和这一设置。

## worktree 保留了下来。文件选择器漏掉了一个文件夹

我们在 Default 3.32.23 中在一个一次性 Git worktree 上开始聊天，那里有一个未提交的函数正等待测试。应用在模式切换期间应用了一个排队的更新。在 Beta 3.32.24 中，我们通过搜索标题找到了旧聊天。它在同一分支上打开，之前的转录可见。在该聊天中跟进只添加了请求的测试。我们检查了 diff 并独立运行了两个单元测试。两者都通过，未提交的函数保持完好。

多文件夹 workspace 给我们带来了不同的结果。在 Default 中，在 `@` 后输入第二个文件的名称会调出该文件。Beta 找到了第一个文件夹中的 `summary.py`，但搜索第二个文件夹中那个唯一文件没有返回文件结果。我们在 3.32.24 上看到了这一差异，并在重新打开 Beta 后重复了查找。Cursor 支持曾在较早的 beta 中描述过同样的限制，并建议将文件路径粘贴到提示词中。[Cursor 支持的说法和变通方法](https://forum.cursor.com/t/agents-window-mention-finds-no-files-in-the-other-workspace-roots-multi-root-code-workspace-with-3-31-11-migration-and-beta-view/179118/7)

**后续，11 月 30 日。** 我们在 3.32.24 中调换了同一 workspace 中两个文件夹的顺序。Beta 随后找到了我们移到第一位的文件夹中的 `pilot-second-root-only.md`。对于移到第二位的 `summary.py`，它返回「无结果（No results）」。在这项测试中，漏掉的文件跟随文件夹顺序变化。

恢复原来的文件夹顺序后，我们将第二根目录文件的绝对路径粘贴到 Beta 聊天中，并要求第一行。会话显示读取了 `pilot-second-root-only.md`，并逐字返回该行。如果文件在选择器中缺失，请尝试在提示词中给出其完整路径。

**测试回执 2026-11-30**

测试内容
:   两条已保存的 100 行回复。每种模式八次经过分析的切换和 20 次无障碍标记检查，外加一次本地 worktree 交接和一次双文件夹查找。

机器
:   MacBook Pro、Apple M4 Pro、24 GB RAM、macOS 26.3

运行工具
:   Grok Build 3.32.24 Default 和 Beta Agents Window、内置 Chromium DevTools

设置
:   相同的两条保存回复，DevTools 停靠，截图开启。视口比例不同。

判定
:   Chromium 点击事件时长、人工检查的胶片条标记、已验证的 Git diff 和独立重跑的单元测试。

成本
:   没有增量支出。固定测试对话和编码轮次使用了已包含的 Grok 4.7 High 用量。

日期
:   运行 2026-11-30 · 核查 2026-11-30

[Cursor 切换和无障碍检查（ZIP）](https://kingy.ai/wp-content/uploads/2026/12/cursor-grok-build-agents-window-test-evidence.zip)

## 局限

这是一台 Mac、两段合成历史和一次本地 worktree。两次录制都停靠了 DevTools，捕获的视口比例也不同。我们测量了两个连续区块，并保留了每种模式下所有八次计分切换。Default 在捕获期间还显示了 shell 环境警告。这次试点没有涉及冷启动、RAM 使用、长时间运行的云 agent 和跨平台行为。

一个单独的本地 MCP 探针在两种模式下都未能暴露 fixture 工具。这使它成为对所报告 `envFile` 问题的不确定检查。[较早的 beta MCP 报告](https://forum.cursor.com/t/agents-window-beta-mcp-envfile-is-ignored-for-stdio-servers-works-in-the-ide/179426)

对于真实的升级决策，请重新打开你需要的聊天，检查待处理的 diff，并尝试从你使用的每个文件夹附加文件。在这个构建中，最后一项检查比速度倍数更能告诉我们是否应切换到 Beta。

**测试文件：** [下载我们的原始结果](https://kingy.ai/wp-content/uploads/2026/12/cursor-grok-build-agents-window-test-evidence.zip)（zip，22 KB，19 个文件），附带一个 README 将每个文件对应到本页的图表。不包含截图。文件选择器发现仅为书面记录。
