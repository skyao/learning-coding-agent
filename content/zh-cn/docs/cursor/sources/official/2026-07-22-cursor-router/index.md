---
title: "Cursor Router：面向团队的智能模型路由器"
linkTitle: "Cursor Router"
date: 2026-07-22
originalTitle: "Introducing Cursor Router"
sourceUrl: "https://cursor.com/blog/router"
author: "Cursor Team"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [发布, 模型, 开放与价格, 实测评测]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。正文中的 Mux 演示视频改写为视频占位行（`stream.mux.com` 地址）。

**内容摘要**：Cursor 面向团队和企业推出智能模型路由器 Cursor Router，自动把每个请求路由到最适合任务的模型。其核心是一个在 600k+ 实时请求上训练、并在数百万请求的在线 A/B 测试中评估的请求分类器，按 query、上下文、任务复杂度和领域路由，并以用户满意度（AFC）为优化目标。Router 提供 Intelligence、Balance、Cost 三种模式；官方称 Auto Intelligence 在约 60% 更低成本下达到接近 Fable 的满意度，Auto Balance 在用户满意度上高于 Opus 4.8 且成本低约 36%。早期接入中三个高流量客户节省 30%–50%；单次提交成本为 Intelligence $6.76、Balance $4.63，而 Fable 5 为 $12.69、Opus 4.8 为 $7.34。Cursor Router 即日起面向 Teams 和 Enterprise 计划在桌面端、Web、iOS、CLI 和 SDK 上提供。

**保留理由**：提供 Cursor 模型路由的训练规模、三种模式、在线 A/B 评测指标与按 commit 计费的一手数据，是其他资料里没有的模型选择与成本机制细节。

---

推出 Cursor Router

**今天我们推出 Cursor Router，这是我们面向团队和企业的智能模型路由器。**

Cursor Router 让团队自动把每个请求路由到最适合该任务的最强模型，以更低的成本提供前沿智能。

我们已在数千名企业开发者的生产流量上观察到极为强劲的结果。在数十家企业的早期接入（early access）期间，客户以约低 30–50% 的成本获得了前沿性能。

![Auto Intelligence 与 Fable、Opus 4.8 和 GPT-5.6 Sol 相比的质量与成本结果](images/img-01-ab7311.png)![Auto Intelligence 与 Fable、Opus 4.8 和 GPT-5.6 Sol 相比的质量与成本结果](images/img-02-2ec935.png)

**在跨越数百万请求的在线 A/B 测试中，Cursor Router 以节省 60% 成本的表现交付了前沿质量的性能。**

Cursor 每周跨所有模型和提供方路由数亿次编码请求，对用户喜欢什么、什么内容会留在代码库中拥有独特的可见性。模型中立性一直是 Cursor 工作方式的核心，今天我们正把这种数据和专业能力用于为你的团队服务。

借助 Cursor Router，我们的目标是让团队在每项任务上都获得最佳性能和体验，同时不花费超出工作本身所需的成本。

## 工作方式

大约 60% 使用 Cursor 的开发者只选一个模型作为日常主力。这导致日常性工作也按前沿模型的价格完成，AI 支出增长远快于产出质量的提升。Cursor Router 通过在模型运行前对每个请求进行分类来解决这个问题。

从核心上说，Cursor Router 是一个分类器，根据用户的查询把他们路由到最佳的模型选项。我们在 600k+ 实时请求上训练了 Cursor Router，并在由 Cursor Router 导流的数百万实时请求上通过在线 A/B 测试评估其表现，以用户满意度（AFC）为奖励目标进行优化。

Cursor Router 从查询、上下文、任务复杂度和领域几个方面分析每个请求，并结合我们所了解的每个模型的行为。我们学习每个模型最擅长什么，并路由到最有效的选项。简单的工作交给价格效率最高的模型，UI 更新交给最有品位的模型，更复杂、长周期的问题交给前沿推理模型。

我们设计路由分类器时，就考虑到模型会早且频繁地发布更新。这样，随着更新、更强大的模型发布，我们可以轻松更新 Cursor Router，使体验持续提升。

Cursor Router 在训练和评估方式上都具备缓存感知（cache-aware）。它的训练数据集是路由会导致缓存未命中的场景，而评估在生产环境中进行，我们报告的成本节省已经包含路由决策中缓存未命中的成本。

## 以更低成本获得前沿智能

Cursor Router 有三种模式：Intelligence、Balance 和 Cost，让你可以调整自己在成本-智能帕累托前沿（Pareto frontier）上的位置。

我们发现，Auto Intelligence 模式**在用户对输出的满意度上接近 Fable，同时为团队降低成本约 60%**，并且在几乎相同的成本下，满意度比 Opus 4.8 高出约 15%。

类似地，Auto Balance **在用户满意度上高于 Opus 4.8，同时结果成本低约 36%。** 与 GPT-5.6 Sol 相比，Auto Balance 以更低的支出率提供相当的满意度。

我们选择用大规模在线 A/B 测试而不是离线评估来衡量路由器的效果。离线评估虽然是有用的质量代理指标，但受限于规模小、与实际使用有距离，以及难以把成功归结为评分准则。

离线评估还遗漏了切换模型带来的额外缓存未命中成本。真实的路由发生在整段对话中：选哪个模型，以及何时切换。

在线 A/B 测试让 Cursor Router 在真实世界中接受数百万任务和对话的检验。工程师编写代码、追问、遇到错误再继续，通常一周内跨越数百个请求。这些正是模型路由器需要表现良好的条件。

在输出质量方面，我们衡量了：

- **用户满意度**，根据用户回应来分类 agent 是否成功。继续进入下一个功能是强烈的正面信号，而纠正 agent 是强烈的负面信号。
- **保留率（Keep rate）**，即 agent 生成的代码随时间留在代码库中的比例。

过去九个月里，我们一直依赖这些指标来评估每次模型发布和运行框架（harness）改进。

## 客户看到了什么

过去两周，Cursor Router 面向一批精选的企业客户进行早期接入。我们将他们实际支付的费用与同样的流量全部按 Opus 4.8 API 价格计价进行比较。

在早期接入中，**三个拥有数千名用户的高流量账户在使用 Auto 路由的请求上相比把所有内容都路由到 Opus 4.8 节省了 30%–50%，** 且质量没有下降。

![早期接入客户使用 Cursor Router 相比 Opus 4.8 的成本节省](images/img-fix-5950b9.png)![早期接入客户使用 Cursor Router 相比 Opus 4.8 的成本节省](images/img-04-105cc9.png)

每次请求的成本只是故事的一半。工程负责人关心这些节省是否体现在真正交付的工作上，因此我们查看了每次 commit 的成本，规律依然成立。

对于单次 commit，我们观察到 **Cursor Router 的每次 commit 成本更低，Intelligence 模式为 $6.76，Balance 模式为 $4.63。**

GPT-5.6 Sol 的成本与 Intelligence 相当，但输出的用户满意度更低。与此同时，Fable 5 和 Opus 4.8 产出 commit 的成本分别为 $12.69 和 $7.34，高于 Cursor Router。

![Balance、Auto Intelligence、Opus 4.8 和 Fable 的每次 commit 成本](images/img-05-758642.png)![Balance、Auto Intelligence、Opus 4.8 和 Fable 的每次 commit 成本](images/img-06-7b78ff.png)

这个差距就是路由的实际理由。Cursor Router 把困难任务留在最强的模型上，并把日常性工作移出前沿模型的价格区间。

## 由你选择权衡

Cursor 设计路由器时就考虑到团队和大型组织。路由器使用数据驱动的分类体系，同时管理员和最终用户仍可选择它位于成本-智能帕累托前沿上的位置。

在模型选择器中选择 Auto 模式，再从三种优化模式中选择，以在前沿上移动：

- **Intelligence：** 前沿质量，性能匹敌那些最昂贵、最强大、日常使用可能遥不可及的模型。
- **Balance：** 强质量，性能匹敌大多数人喜欢日常使用的前沿模型。
- **Cost：** 良好质量，在优化 token 支出的同时达到可获得的最高智能。

[视频：演示视频](https://stream.mux.com/AC024YXVlowL4Il401J53YRrYDr7ycm4XAe01bRcBZSEyo.m3u8)

管理员可以决定 Cursor Router 在各团队中的推出方式。你可以按团队或群组启用它、选择成员可选的模式、设置默认模式，并允许或阻止特定模型。

## 下一步

Cursor Router 是 Cursor 提升 token 效率的一部分。只有 agent 本身保持精简，选对模型才有意义，因此我们一直在削减其周围[运行框架](https://cursor.com/blog/continually-improving-agent-harness)中的浪费。

[动态工具调用（Dynamic tool calling）](https://cursor.com/blog/dynamic-context-discovery)是另一个清晰的例子：大多数原生工具描述不再加载到每个提示词中。模型在第一次需要时查找它们，沿用我们已用于 MCP 的相同模式。这让 read 和 edit 等常用工具保持热加载，而较少使用的工具只在 agent 实际调用时才进入提示词。

在 Cursor Router 之外，我们还不断提高模型池的下限和上限：[Grok 4.5](https://cursor.com/blog/grok-4-5)拓宽了 Cursor Router 在更难、成本更高的工作上可调用的模型范围。Composer 在日常路径上持续变得更好，因此成本更低的回合也能接近前沿质量，而无需支付前沿价格。

Cursor Router 即日起面向 Teams 和 Enterprise 计划提供，覆盖桌面端、Web、iOS、CLI 和我们的 SDK。

更多内容见我们的[文档](https://cursor.com/docs/cursor-router)和[更新日志](https://cursor.com/changelog/router)。
