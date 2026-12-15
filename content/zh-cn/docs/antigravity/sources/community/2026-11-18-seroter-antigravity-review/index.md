---
title: "Google Antigravity 现在好用了吗？"
linkTitle: "Antigravity 评测"
date: 2026-11-18
originalTitle: "Wait, is Google Antigravity *good* now?"
sourceUrl: "https://seroter.com/2026/11/18/wait-is-google-antigravity-good-now/"
altUrls: []
author: "Richard Seroter"
publisher: "Richard Seroter's Architecture Musings"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [实测评测, 功能更新, 开放与价格]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文（`div.entry-content`）；删去文末分享、点赞与评论区域，图片下载到 `images/`。作者在文首声明自己在 Google 工作，日常同时使用内部版和公开版的 Antigravity。原文存为 original.md，已翻译。

**内容摘要**：作者回顾 Antigravity 一年来的变化：从最初的 agent 化 VS Code 分支，到 2026 年 5 月改为以桌面 App 和 CLI 为主的 Antigravity 2.0，再到 2026 年 11 月认为其在关键领域追上竞品并有若干创新。他称过去 90 天（2026-08-19 至 2026-11-17）Antigravity 各产品面共发布 150 个版本化发布和 900 多个公开 changelog 条目，对比同期 Claude Code 约 84 个 CLI 发布、Devin 约 58 个跟踪发布、OpenCode 约 65 个 tagged 发布、OpenAI Codex 约 40 个发布事件。补齐的能力包括插件/skill/MCP 市场、手动上下文压缩（并把自动上下文检查点从 256k 提升到 512k tokens）、生命周期 hooks、AGENTS.md 与目录级规则、auto 权限模式、本地终端远程控制、`/btw` 侧问和浏览器使用、JSON 流式输出与 API key 认证。作者称相对独特的功能包括运行在持久云 VM 的 Remote Agents、Gemini 4 Argon/Carbon/Hydrogen/Orchestrator 与 Claude Sonnet 5.5/Opus 5.5、`/swarm` 共享看板多 agent、动态 Python 工作流、Gemini Live 全双工语音、子 agent 私信、生成式 UI，以及桌面/IDE/CLI/IDE 扩展/SDK 的覆盖面和免费层。企业能力包括 Gemini Enterprise Standard/Plus 席位捆绑或按量付费、多厂商前沿模型治理、池化配额与每用户上限、细粒度 harness/browser/MCP/插件护栏；仍缺 OS 级桌面电脑操作、自主 PR 合并和聊天工具内触发，以及自动记忆整合。

**保留理由**：这篇由 Google 员工撰写、声明使用个人 Pro 订阅的评测，横向对比了同期主要竞品的发布节奏，并系统列出 Antigravity 的补齐项、独有功能、企业治理和仍存差距，可作为产品进展的时间线参照。

---

等等，Google Antigravity 现在*好用*了吗？

大约一年前，Google [发布了第一版 Antigravity IDE](https://antigravity.google/blog/introducing-google-antigravity/)。它基本上是一个以 agent 为中心的 VS Code 分支。工具不错，底层模型也不错。算不上惊世骇俗，但肯定有用。今年 5 月，[该产品以 Antigravity 2.0 重启](https://antigravity.google/blog/introducing-google-antigravity-2/)，这是一种 agent 优先的体验，将 IDE 推到背景位置，并专注于桌面 App 和 CLI 体验。更好的工具，更好的模型。它没有超越竞争对手，但让 Google 进入了牌局。现在是 2026 年 11 月，情况不同了。**该产品在关键领域追上了竞争对手，在另外几个领域进行了创新，并且由真正优秀的编码模型驱动。** 值得再看一眼（第二眼、第三眼、第四眼）！

免责声明：我在 Google 工作，每天都在使用 Antigravity，我的数万名同事也是如此。我这样做是因为我更喜欢使用我要求开发者使用的东西！虽然我在日常工作中使用 Antigravity 的内部版本，但我也使用我个人的 Google AI Pro 订阅，以便我的开发者体验常常感觉像一个「普通」用户的体验。我已尽力在下面给出公平的评估，但如果你发现我对行业格局的判断有误，请指出来。

在过去 90 天（2026 年 8 月 19 日至 11 月 17 日）里，没有其他领先的 AI 开发者工具像 Google Antigravity 团队那样发布了如此多的净新增能力。可以肯定的是，这个领域的*每个人*都在大量发布。在所有产品面（Antigravity App、CLI、IDE、SDK、IDE 扩展）上，我们交付了 150 个版本化发布和 900 多个公开 changelog 条目。Claude Code 交付了约 84 个 CLI 发布、总共数百个条目，Microsoft 在这一 GitHub Universe 窗口期推出了数十项功能，Devin 约有 58 个跟踪的发布，OpenCode 交付了约 65 个带 tag 的发布，OpenAI Codex 约有 40 个发布事件。

[![](images/img-01-0391f0.webp)](https://seroter.com/wp-content/uploads/2026/11/2026.11.17-agy-01.png)

现在你可能会说：「当然，你们发布了很多功能，因为你们在别人已经具备的功能上*落后*了。」没错。但我们仍然需要把这些功能做出来！先来看看这些项目。

## 追赶

在过去 90 天里，Antigravity 增加了许多其他优秀 AI 工具已经具备的功能。

**插件 / skill / MCP 市场（Plugin / skill / MCP marketplace）。** 你希望有一种简单的方式来发现和安装有用的插件。OpenAI Codex、Claude Code 和其他产品都有这个。我们新增了[实用的「自定义（customizations）」体验](https://antigravity.google/docs/plugins/?tab=ide#managing-plugins-by-surface)，用于发现和管理这些扩展。

[![](images/img-02-1d7d4d.webp)](https://seroter.com/wp-content/uploads/2026/11/2026.11.17-agy-05.png)

**手动上下文压缩（Manual context compaction）**。Claude、Cline 和 OpenCode 都有这个。现在你可以用 Antigravity 按需进行摘要。我们还将自动上下文检查点从 256k 提升到 512k tokens，翻了一倍，这是独一无二的。

[![](images/img-03-728712.webp)](https://seroter.com/wp-content/uploads/2026/11/2026.11.17-agy-02.png)

**生命周期钩子（Lifecycle hooks）。** Anthropic 发明了这套分类，现在我们也为 PreToolUse、PostToolUse、Stop、SessionStart 事件提供了这些插件[生命周期钩子](https://antigravity.google/docs/build-plugins/#lifecycle-hooks)。

**统一到 AGENTS.md 和目录级规则（directory-scoped rules）**。我们不再使用专有的、仅基于 frontmatter 的规则文件，而是（与 Cursor、Claude Code、Codex 一道）转向支持父目录遍历的 AGENTS.md。

**默认「自动模式（auto mode）」**。你希望被中断多少次来为 harness 决策提供反馈？其他工具提供了自动权限模式，我们则将其[加入](https://antigravity.google/docs/permissions/?tab=2-0#permission-presets)到现有的「turbo（极速）」、「request review（请求审核）」和「default（默认）」选项中。

[![](images/img-04-f63ece.webp)](https://seroter.com/wp-content/uploads/2026/11/2026.11.17-agy-04.png)

**本地终端的远程控制（Remote control of a local terminal）。** 从手机操控你的笔记本电脑会话。Claude Code 让这一功能流行起来，现在你可以[从任何地方操控你的机器](https://antigravity.google/docs/remote-control/?tab=cli#overview)。

[![](images/img-05-cb7b66.webp)](https://seroter.com/wp-content/uploads/2026/11/2026.11.17-agy-03.png)

**侧问（Side-channel questions）与回合中途引导（mid-turn steering）**。Claude Code 和 Copilot 提供用于旁支问题的 /btw。现在 [Antigravity 也有了](https://antigravity.google/docs/commands/btw/)，体验不错，你还可以选择由哪个模型来回答这个问题。你也可以在流式输出中途添加相关问题，并立即将这些更新发送到主线轨迹。

**自主浏览器使用（Autonomous browser use）。** 我们过去也有浏览器使用功能，大多数工具也是如此，但我们把它移除了。此后我们更新了它，现在有了[丰富的 /browser 体验](https://antigravity.google/docs/browser/?tab=cli#browser-use)，用于打开网页、与正在运行的 App 交互、检查错误、截图等。

[![](images/img-06-54b7cb.webp)](https://seroter.com/wp-content/uploads/2026/11/2026.11.17-agy-06.png)

**原始密钥认证（Raw key auth）与双向流/JSON 管道（bidirectional stream/json piping）。** 像 Aider、OpenCode 和 Claude Code 一样，你现在可以[输出 JSON 流](https://antigravity.google/docs/cli/headless/#output-formats)，以便更好地进行 Unix 管道传输。我们还添加了 [API key](https://antigravity.google/docs/install/?tab=cli#sign-in-by-surface) 作为 CLI 参数，用于非交互式场景。所有这些都有助于后台 worker。

## 领先之处

除了增加别人都有的功能外，Antigravity 团队最近还为用 AI 构建的开发者引入了一套相对独特的功能。

**远程云 agent（Remote cloud agents）。** 即使笔记本电脑合上也能继续执行。[Remote Agents](https://antigravity.google/docs/remote-agents/?tab=cli#remote-agents) 运行在连接到 GitHub 仓库或 Google Drive 文件夹的持久云 VM 中。可从任何地方访问。

[![](images/img-07-a388b8.webp)](https://seroter.com/wp-content/uploads/2026/11/2026.11.17-agy-07-1.png)

**Gemini 4 Argon、Carbon、Hydrogen 和 Orchestrator。** 客观地说，Gemini 4 模型是很强的编码模型。在[基准测试](https://artificialanalysis.ai/agents/coding-agents)和实际使用中，开发者都越来越依赖它们。Antigravity 还增加了对 Claude Sonnet 5.5 和 Opus 5.5 的支持。注意[不同订阅层级可用的访问权限不同](https://antigravity.google/docs/models/#reasoning-model)。

**共享看板的 agent 集群（Shared-board agent swarms）。** [/swarm 模式](https://antigravity.google/docs/swarm/)非常出色。运行一组具名 agent，让它们并行工作并共享一块留言板。启动简单，可视化让你很容易看清正在进行什么。

[![](images/img-08-b24d5e.webp)](https://seroter.com/wp-content/uploads/2026/11/2026.11.17-agy-08.png)

**零安装的动态 Python 工作流（Zero-install dynamic Python workflows）。** 这是全新的功能。Antigravity agent 会[编写并运行一个 Python 脚本](https://antigravity.google/docs/dynamic-workflows/#dynamic-workflows-run-workflow)，为你的 agent 创建可预测的控制流。

**全双工 Gemini Live 语音（Full-duplex Gemini Live voice）。** 与其他提供音频录制作为输入的产品不同，Google Antigravity 还支持[与 agent 进行持续的双向对话](https://antigravity.google/docs/voice-mode/)。将这一点与远程 agent 和移动办公结合，很有吸引力。

[![](images/img-09-59b1bb.webp)](https://seroter.com/wp-content/uploads/2026/11/2026.11.17-agy-09.png)

**直接向子 agent 发消息（Direct subagent messaging）。** 借助 Antigravity CLI，你可以[直接从主对话向子 agent 发私信](https://antigravity.google/docs/at-mentions/?tab=cli#message-a-subagent-1)。我们在让多 agent 体验更自然方面投入了很多。

**主聊天中的生成式界面（Generative interfaces in the main chat）。** 让 agent 为输出[创建交互式小组件](https://antigravity.google/docs/commands/generative-ui/#generative-ui-command-generative_ui)。

[![](images/img-10-8c6997.webp)](https://seroter.com/wp-content/uploads/2026/11/2026.11.17-agy-10.png)

**无可比拟的产品覆盖面与可用的 $0 层级。** 使用桌面 App、IDE、CLI、IDE 扩展（适用于 VS Code、Visual Studio、Eclipse、JetBrains、Zed、XCode）以及 SDK。所有这些都可在[免费层级以及付费层级](https://antigravity.google/pricing/)中使用。付费层级让你可以使用更新的模型、更多配额和更多功能（例如多 agent 团队协作、远程控制）。

## 服务企业开发者

当然，许多个人并不关心「企业」功能。但数百万开发者希望在工作中使用出色的 agentic 工具，所以这些能力很重要。许多厂商都在追逐同一套功能，因为这是在规模化赢得企业客户所必需的。

**席位捆绑（Seat bundling）与消费灵活性（consumption flexibility）。** Antigravity 的使用[现已包含](https://antigravity.google/docs/enterprise/#overview-and-key-benefits)在 Gemini Enterprise Standard 和 Plus 席位中。或者，通过 Gemini Enterprise 按量付费（pay-as-you-go）无需席位即可使用。

**多厂商前沿模型治理（Multi-vendor frontier model governance）。** Gemini Enterprise 管理员可以启用（或禁用）[开发者对前沿模型的访问](https://antigravity.google/docs/enterprise/#supported-models-in-gemini-enterprise)，这些模型来自 Anthropic 和 Google。所有这一切都在同一张账单上，使用相同的 Google Cloud 服务条款和 IAM 边界。

[![](images/img-11-684887.webp)](https://seroter.com/wp-content/uploads/2026/11/2026.11.17-agy-11.png)

**池化配额（Pooled quotas）与每用户上限（per-user caps）。** 单个用户的配额[汇集在一起](https://docs.cloud.google.com/gemini/enterprise/docs/quotas-and-pay-as-you-go-usage)，以便整个团队都可以使用。但我们也有控制措施，防止一个用户耗尽全部配额。

**细粒度的 harness、浏览器、MCP 和插件护栏（guardrails）**。设置策略以集中管理 MCP 服务器允许列表、插件/市场访问、浏览器规则等。

## 仍然存在的差距

这些 AI 开发者产品没有一个已经「完成」，我们也有改进的空间。其中许多项目已经存在于其他产品中，我们的 Antigravity 团队将继续快速补齐差距，同时增加新功能。

**操作系统级桌面电脑操作（OS-level desktop computer use）。** Claude Desktop、Codex Desktop、GitHub Copilot App 都能做的不仅仅是在沙箱化的浏览器标签页中工作。

**自主 PR 合并与入站 chatops 触发器（inbound chatops triggers）。** Antigravity 没有类似 Copilot「Agent Merge」那样的自主 PR 关闭能力，也缺少 Slack、Teams 或 Jira 会话线程内通过 @ 提及触发云端任务的触发器。

**环境记忆（Ambient memory）**。记忆仍然是手动的（/learn 触发反思），而不是每晚自动整合（像 Devin 的 dreaming）。

## 试一试

Google Antigravity 比以往更快、更易用，功能更好，并且由更好的模型支撑。它在编码、研究、内容创作以及大量其他技术和非技术用例中确实用起来很有趣。

[上车吧](https://antigravity.google/)。
