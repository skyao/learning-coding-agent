---
title: "再见，Gemini CLI；Google 用闭源 AI 换掉了你"
linkTitle: "Gemini CLI 转闭源争议"
date: 2026-05-20
originalTitle: "Bye-bye, Gemini CLI; Google's gone and swapped you for a closed-source AI"
sourceUrl: "https://www.theregister.com/ai-ml/2026/05/20/bye-bye-gemini-cli-google-nudges-devs-toward-antigravity/5243605"
altUrls: []
author: "Brandon Vigliarolo"
publisher: "The Register"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [开放与价格, 产品形态, 商业与规模]
products: [antigravity]
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文；删去文中的 `REG AD` 广告占位与 `MORE CONTEXT` 推荐列表。原文存为 original.md，已翻译。

**内容摘要**：The Register 报道，开源开发智能体 Gemini CLI 将于 6 月 18 日停止为多数用户服务，由 Antigravity CLI 取代，开发者不满替代品远不如旧工具开放。Google 称切换是为统一 CLI 努力并改善多智能体环境支持，但多数用户没有选择；6 月 18 日起 Gemini CLI 与 Gemini Code Assist IDE 扩展停止为 Google AI Pro、Ultra 及免费个人版用户服务，Gemini Code Assist for GitHub 同日停止新安装、随后数周停止请求。企业客户通过 Gemini Code Assist Standard/Enterprise 许可或企业 Google Cloud 账号不受影响，Gemini CLI 仍可通过付费 Gemini 与 Gemini Enterprise Agent Platform API 密钥访问；Google 承认 Antigravity CLI 上线时不会与 Gemini CLI 1:1 功能对齐。Gemini CLI 在 GitHub 上是开源项目，而 Antigravity CLI 的 GitHub 页面只有 changelog、readme 和演示 GIF，被指并非开源；Gemini CLI 产品经理 Dmitry Lyalin 在 GitHub 讨论区发布的迁移说明下充满不满评论，多人称几次请求就用完每周配额，Antigravity CLI issues 页也有大量关于用量限制的帖子。Lyalin 表示 Gemini CLI 作为 Apache 2.0 仓库对社区保持不变，并将继续为政企客户更新模型、bug 和安全修复。

**保留理由**：记录开发者对 Gemini CLI 转闭源的即时反应、用量配额争议及企业豁免的实际条款，补充官方公告未呈现的社区反馈。

---

再见，Gemini CLI；Google 用闭源 AI 换掉了你

为 Gemini 命令行界面默哀一杯吧。到 6 月 18 日，这个开源开发智能体将停止为大多数用户服务，转而采用新的 Antigravity CLI，开发者们对替代品远不如旧工具开放感到不满。

Google 本周在 Google I/O 上[宣布](https://antigravity.google/blog/introducing-google-antigravity-cli)了 Antigravity CLI，将其宣传为这家「巧克力工厂」（译注：原文为 "the Chocolate Factory"，指 Google）统一其为 AI 智能体开发命令行界面的努力的一种方式。Google 在一篇关于从 Gemini CLI 过渡到 Antigravity CLI 的文章中提出的一个关键论点是，新工具改进了对多智能体环境的支持，但公司并没有给大多数用户多少是否切换的选择。

「2026 年 6 月 18 日，Gemini CLI 和 Gemini Code Assist IDE 扩展将停止为 Google AI Pro 和 Ultra，以及免费使用 Gemini Code Assist for individuals 的用户处理请求，」Gemini CLI 团队在他们关于过渡的[公告](https://developers.googleblog.com/an-important-update-transitioning-gemini-cli-to-antigravity-cli/)中写道。这一变化也影响 Gemini Code Assist for GitHub，它从 6 月 18 日起将不再允许新安装，并将在随后几周停止处理请求。

不过，企业似乎获得了豁免，Google 指出，通过 Gemini Code Assist Standard 或 Enterprise 许可证使用 Gemini CLI 或其 IDE 扩展的人，访问权限不会有任何变化，通过其企业 Google Cloud 账户访问这些工具的 Gemini Code Assist for GitHub 用户也是如此。

「Gemini CLI 仍可通过付费的 Gemini 和 Gemini Enterprise Agent Platform API key 访问，」Google 解释道。对于其他所有人，抱歉：要么用 Antigravity CLI，要么就没有，但别指望有相同的体验。

Google 补充说，Gemini CLI 和 Antigravity CLI 之间「一开始不会实现 1:1 的功能对等」。Agent skills、hooks、subagents 和 extensions 在 Antigravity CLI 发布时都受到支持。但其他东西可能需要时间才能到来，如果它们真的会来的话。

## 祈祷我们不要再改动协议

看看 [Gemini CLI GitHub 页面](https://github.com/google-gemini/gemini-cli)，你会找到使其成为可能的所有代码——毕竟它是一个开源项目。转到 [Antigravity CLI GitHub 页面](https://github.com/google-antigravity/antigravity-cli)，你只会看到变更日志、readme 和一个演示该工具外观的 GIF 文件。

没错：Antigravity CLI 不是开源的——至少从 Google 迄今为止发布的内容来看并非如此——而开发者们几乎立刻就注意到了。

Gemini CLI 首席产品经理 Dmitry Lyalin 在 GitHub 上[发布公告](https://github.com/google-gemini/gemini-cli/discussions/27274)，详细说明了一些关于被迫迁移 CLI 工具的额外信息，评论区充满了对此举感到沮丧的人。相当一部分愤怒针对的是明显的用量限制，有多人报告他们仅用了几次请求就用完了每周配额。

Antigravity CLI 的[问题页面](https://github.com/google-antigravity/antigravity-cli/issues)同样有许多帖子要求 Google 调查用量限制。其他帖子指责 Google 利用开源贡献来改进一个新的闭源产品，并普遍表达了对 Google 又扼杀了一个客户所依赖的东西的沮丧。

与此同时，Lyalin 又逗弄开发者说，不，如果你愿意为此花大价钱，Gemini CLI 并没有真正消失。

「该项目作为 Apache 2.0 许可的仓库对社区保持不变，没有任何改动，」Lyalin 在他的 GitHub 帖子中指出。「你们将继续看到我们在 GitHub 上工作，为我们的企业客户持续更新 Gemini CLI 的最新模型版本、bug 和安全修复。」

现在，如果你想要使用这个开源产品，请打开你的钱包。 ®
