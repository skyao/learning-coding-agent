---
title: "Freehand：苦涩的教训降临智能体 harness"
linkTitle: "Freehand 的苦涩教训"
date: 2026-12-01
originalTitle: "Freehand: The Bitter Lesson Comes to Agent Harnesses"
sourceUrl: "https://arxiv.org/abs/2612.02442"
author: "Zezi Zeng, Yuke Zhao, Muzhao Tian, Yifan Yang, Qi Dai, Bei Liu, Kai Qiu, Zhaoxin Luo, Ji Li, Rao Fu, Carlos Castro, Shengyu Fu, Bohan Zhuang, Jihua Zhu, Chong Luo"
publisher: "arXiv（微软研究院与高校作者）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent循环, 上下文工程, 实测评测]
products: [claude-code, codex, antigravity, opencode, pi, deepseek-harness]
updatedAt: "2026-12-09"
dateNote: "date 取 arXiv v1 提交日期 2026-12-01；updatedAt 为 v2 日期 2026-12-09（原文依据 v2 存档）。"
---

{{< source-info >}}

**收录说明**：微软研究院与高校作者的论文（arXiv:2612.02442v2；v1 提交于 2026-12-01，v2 于 2026-12-09）。提出由模型自行决定策略、执行与记忆的 Freehand harness，并在五个领域、三个前沿模型家族共 11 个设置中与 Codex、Claude Code、Gemini CLI、OpenCode、Pi、DeepSeek Harness 等 harness 对比。下载 arXiv HTML v2，用 extract.py 抽取 `article`；删去与 frontmatter 重复的标题和作者列表；保留 3 张图并下载到 images/。原文存为 original.md。已翻译。

**内容摘要**：这篇论文提出 Freehand 智能体框架（harness），其唯一规则是给模型一个 shell、自己的记忆和一个计量器，其余决定都交给模型。作者审计了 Codex CLI、Gemini CLI、Claude Code、DeepSeek Harness、OpenCode、Pi、GitHub Copilot CLI 和 Aider 八款主流 harness，把其预设归纳为任务行为指导、专用工具接口和阈值式上下文管理三类。在涵盖 GPT-6-astra、Claude Opus 5.5、Gemini 4 Carbon 等三个前沿模型家族、五个基准的 11 个设置中，Freehand 在全部 11 个设置上得分高于各模型的第一方 harness（Codex、Claude Code、Gemini CLI），平均高 5.1 分、单任务成本低 45%，在受控的同机重跑中其他 harness 的耗时多出 17–62%。在与 DeepSeek Harness、OpenCode、Pi、mini-swe-agent 等基线的对比中 Freehand 得分和成本均领先，但在能力更低的模型上，第一方 harness 以 5.1–6.7 个百分点的优势领先 Freehand；消融实验显示，去掉上下文自管理的 Freehand 准确率基本不变而成本上升 18%（ALE）和 5%（Terminal-Bench 4），恢复 Codex 的提示词和工具集则使 ALE 与 Terminal-Bench 4 的准确率分别下降 3.8 和 2.5 个百分点、成本分别上升 67% 和 52%。

**保留理由**：论文提供了对八款生产级 harness 源码和 API 请求的机制审计，并在五个基准、三个前沿模型家族共 191 个评测轮次中做了跨模型和跨 harness 的对照实验，同时包含受控因子消融和模型能力高低两侧的对比。它还通过请求级日志和配对轨迹，把收益与成本变化归因到取消预设工作流和专用工具、以及交由模型自行管理上下文等具体机制上。

---

###### 摘要

苦涩的教训（The Bitter Lesson）认为，我们写入 AI 系统的知识一开始有帮助，最终会被通用方法超越。我们表明，这一教训如今也降临到了智能体 harness（智能体框架）上。主流 harness 替模型决定了大量事情——提示词规定如何着手任务，工具套件和超时设定固定了如何行动，阈值压缩决定记住什么——而每一项这样的决定都在模型看到任务之前就已固定。对较弱的模型来说，这些预设是一根拐杖；对前沿模型来说，它们则变成了牢笼。我们推出 Freehand，一个基于唯一规则的通用 harness：给模型一个 shell、它自己的记忆和一个计量器——其余一切由它决定。在五个领域和三个前沿模型家族上，Freehand 同时做到更好、更便宜、更快。它在全部 11 个设置中得分都高于每个模型的第一方 harness（Codex、Claude Code 和 Gemini CLI），平均高 5.1 分、成本低 45%，且平均运行最快：在受控的并排重跑中，其他每个 harness 都要多花 17–62% 的时间。它还优于 OpenCode、Pi、DeepSeek Harness，以及一个仍然固定了工作流和超时的仅 bash harness；而在能力较低的模型上，第一方 harness 重新胜出。随着模型变得更强，最好的 harness 是决定得最少的那个。

![图注见正文](images/img-01-2a1b1a.png)

图 1：主流 harness 与 Freehand 的性能和成本。五个基准的平均分与单任务成本（对数刻度）。所有基线都位于由 Freehand 发出的虚线围成的阴影区域内（成本更高且得分更低）；Freehand 在全部 11 个设置中都取得了最高分和最低成本（表 [2](#S4.T2)）。

![图注见正文](images/img-02-6d4942.png)

图 2：主流 harness 与 Freehand 的架构对比。主流 harness 把模型包在行为规则、运行时提醒、预设工具套件和阈值自动压缩之中，而 Freehand 只暴露一份约 200 词的运行时说明、单一的 bash 接口和运行时上下文自我管理能力。

## 引言

构建在大语言模型（LLM）之上的智能体如今能够在有限监督下编写软件、操作计算机并运行漫长的科学工作流。每个智能体都将一个模型与一个 harness 配对：后者是向模型发送上下文、执行其动作并返回其观察结果的循环。围绕这个循环，主流 harness 已经变得沉重。Codex 将数千词的行为规范与二十多个可调用入口点配对 [[1](#bib.bib1)]；Claude Code 捆绑了二十多个工具并附带反复出现的运行时提醒 [[2](#bib.bib2)]；Gemini CLI 则强制规定研究–策略–执行的生命周期 [[3](#bib.bib3)]。像 Pi [[4](#bib.bib5)] 这样的极简先驱用 shell 工具化取代厚重提示词，但仍保留文件工具和阈值压缩。每一项这样的预设都是在模型看到任务之前替它做出的决定。以固定的命令超时为例。它能把卡在交互式提示符上的智能体救出来，但在漫长的优化任务上，它会截断模型本打算运行数分钟的计算：在 30 秒截断下，一次 Terminal-Bench 4 运行把一次等待变成了 334 次轮询调用，成本是自行设定超时的智能体的十倍以上（第 [5.4](#S5.SS4) 节）。两种情况下预算相同；不同的是谁来决定这条命令该运行多久。

这些预设并非错误。它们凝聚了来之不易的经验，针对的是尚不能进行长远规划、不能自建工具或不能让上下文保持有序的模型，对这类模型它们确实有帮助。只要预设所阻止的错误多于它所阻挡的正确调整，它就是划算的。但预设是在任务开始前就固定的，而模型是依据任务过程中产生的证据来做决定的——一条错误信息、一个测试结果、对任务要运行多久的估计。随着模型越来越善于利用这些证据，天平就会翻转：同样的工作流、工具集或压缩规则不再能拦住错误，反而开始覆盖更好的决定，同时每一步仍在 token 和轮次上收取开销。对较弱模型是拐杖的东西，对前沿模型就变成了牢笼。这一模式呼应了苦涩的教训 [[5](#bib.bib11)]：内置的人类知识起初有帮助，后来被通用方法超越——在这里，就是被模型自己在运行时的判断超越。因此我们提出假设：

- 对前沿模型而言，harness 预先固定的决定——如何着手任务、如何行动、记住什么——代价大于收益；把这些决定留给模型能同时改善性能与成本。

为什么是这三类决定？智能体循环的每一轮都要回答三个问题：下一步做什么（*策略*）、如何作用于环境以及等待多久（*执行*）、把哪些证据带入下一轮（*记忆*）。主流 harness 预先回答了全部三个问题——用规定的流程和提醒、固定的工具套件和超时、以及在固定上下文阈值触发的压缩（第 [2](#S2) 节）。这些就是我们交还给模型的决定。留给宿主的是它们周围的边界：权限、沙箱和总预算限制的是智能体可以做什么，而不是它应该如何解决任务。

那么，harness 应该提供什么？删掉预设还不够。一个模型如果只有 shell，却仍被固定的命令超时和只增不减的历史约束，又看不到自己花了多少，它仍然无法决定一条命令可以运行多久、该忘掉什么、或者什么时候取得的进展值得其成本。把决定交还回去只有在模型同时获得相应的控制手段时才有效。这就是 Freehand 背后的原则，可以用一句话概括：*给模型一个 shell、它自己的记忆和一个计量器——其余一切由它决定。*

这句话的每一部分都是刻意的设计选择（图 [2](#S0.F2)）。*一个时间由模型掌控的 shell：* 模型拿到的不是一套封装工具的词汇表，而是它已经能流利使用的一种语言里的通用执行原语，并且由它自己设定每条命令的超时，这样它可以构建任务所需的抽象，等待长时间计算而不是不停轮询。*记忆即文件：* 对话历史以提供方原生消息格式作为可编辑文件存放在环境里，于是管理记忆成为用同一个 shell 完成的又一个动作——修剪过时的日志、压缩已完成的子任务、把结果检查点写到磁盘；由于格式是原生的，模型甚至可以把截图插入自己的上下文来查看，从而无需视觉工具就获得视觉能力。*用计量器代替规则：* 每一轮之后，harness 报告上下文大小、token、成本和已用时间，告诉模型它身处何处，却从不告诉它该怎么做。而提示词则描述这个运行时如何工作，不规定任何工作流。于是一个通用机制取代了许多专用机制——文件工具、图像查看器、压缩器、记忆接口、GUI 工具包——同一个 harness 就能跨终端、科学、知识工作、GUI 和工作流任务运行，不需要任何领域专用工具。因此 Freehand 没有给智能体循环增加新组件 [[6](#bib.bib20)]；它改变的是循环内由谁来做决定——并且给模型提供了做决定的手段。

在前沿模型上，它在每一个维度上同时划算：更好、更便宜、更快。跨五个领域和三个前沿模型家族（11 个设置），Freehand 在每个设置中得分都高于各模型的第一方 harness，平均高 5.1 分、单任务成本低 45%，且平均运行最快；在同一批机器、API 端点和时间窗口上进行的受控并排重跑中，其他每个 harness 都要多花 17–62% 的时间（附录 [H.2](#A8.SS2)）。它还优于 OpenCode [[7](#bib.bib19)]、Pi [[4](#bib.bib5)] 和 DeepSeek Harness [[8](#bib.bib4)]（图 [1](#S0.F1)；表 [2](#S4.T2)）。仅仅工具更少并不能解释这一增益：一个同样只提供 bash、但仍固定工作流、超时和历史的 harness（mini-swe-agent [[9](#bib.bib13)]）以更高成本落后于 Freehand。对于同属这些家族的较低档模型，顺序反转，第一方 harness 获胜，这与拐杖随模型提升变成牢笼的说法一致。受控消融将准确率增益追溯到移除规定的工作流和工具，而进一步的节省则追溯到自我管理的记忆；轨迹显示模型做决定时发生了什么：它编写任务专用脚本而不是串联工具调用，等待而不是轮询，并在子任务边界修剪上下文。

我们的贡献如下：

- 为什么预设会从拐杖变成牢笼。我们把 harness 组件框定为任务开始前固定的决定，并论证它们只有在防止的错误多于阻挡的调整时才划算——随着模型学会利用任务内证据，这一平衡会发生翻转。
- Freehand：连同使用控制权的手段一起交还控制权。一个自行设定超时的 shell、一个以模型原生格式存在的可编辑记忆文件，以及一个代替规则的计量器。一个通用机制取代许多专用机制，无需领域专用工具即可跨五个领域运行。
- 跨领域和模型规模的证据。跨五个领域和三个前沿模型家族，Freehand 以大约一半的成本和更短的时间优于第一方和第三方 harness；优势在较低档模型上反转，而消融和轨迹分析揭示了其来源。

## harness 如何塑造智能体

抛开实现上的表面差异，单智能体 harness 共享同一个 ReAct 风格的观察–推理–行动循环 [[6](#bib.bib20)]：组装上下文、调用语言模型、执行动作、追加观察结果。为了考察主流 harness 围绕这个核心循环构建了什么，我们通过源代码和捕获的 API 请求检查了八个广泛使用的 harness：Codex、Gemini CLI、Claude Code、DeepSeek Harness、OpenCode、Pi、GitHub Copilot CLI 和 Aider（检查细节和完整清单见附录 [A](#A1)）。除了底层的循环基础设施（例如格式错误重试和预算上限），现有 harness 沿着三个维度干预任务执行（表 [1](#S2.T1)）。

表 1：代表性智能体 harness 经审计的任务执行机制。静态调用路径和隔离请求审计（附录 [A](#A1)）；*静态前缀*汇总默认指令和启用的内置工具模式，A1 列出示例性规则。Freehand 把三个维度都留给模型。

| Harness | 静态前缀 | A1：代表性规则（示例） | A2：默认工具 | A3：默认上下文管理 |
| --- | --- | --- | --- | --- |
| Codex CLI | 约 15.1K | 并行批处理、rg 搜索、测试规则等 | 23 | 窗口 90% 时自动总结 |
| Gemini CLI | 约 9.5K | 研究 → 策略 → 执行与验证 | 16 | 阈值压缩 + 输出掩码 |
| Claude Code | 约 8.5K | 先读后改、工具优先级与提醒 | 22 | 自动总结 + 输出清理 |
| DeepSeek Harness | 约 6.5K | 并发子智能体、先读后改与提醒 | 34 | 8,192 字符输出修剪 + 80% 自动总结 |
| OpenCode | 约 5.2K | 优先专用工具、批量读取与检查 | 10 | 溢出总结 + 保留最近尾部 |
| Pi | 约 1.2K | 显式的读/改/写工具规则 | 4 | 接近窗口上限时自动总结 |
| Freehand | 约 0.35K | 无预设规则 | 1（bash） | 直接由模型侧进行上下文自我管理 |

#### A1：解决任务的行为指导。

为了指导模型如何着手任务、检查代码库和验证改动，harness 在系统提示词和运行中途注入中嵌入显式的操作约定。Gemini CLI 约 3.9K 词的提示词规定了「研究 → 策略 → 执行生命周期」和「迭代的计划 → 行动 → 验证循环」，背后有持续的模式循环检测以及从第 30 轮开始的自适应 LLM 循环检查器 [[3](#bib.bib3)]。Codex 约 3.3K 词的提示词把优先使用 rg 搜索、并行读取/调用批处理、有针对性的测试指南及相关操作规则整理成文 [[1](#bib.bib1)]。OpenCode 约 1.5K 词的系统提示词同样引导模型优先使用专用工具而非 shell 命令、批量并行读取、通过 apply_patch 进行所有编辑并验证修改 [[7](#bib.bib19)]。Claude Code 引导工具选择（要求编辑前先读文件，偏好专用搜索/文件工具而非 Bash），定义子智能体委派标准，并在执行过程中随工具输出注入反复出现的 <system-reminder> 块。DeepSeek Harness 鼓励并发子智能体或 fork 委派来卸载上下文，要求编辑前先读文件，并在连续 3、5、8 次相同工具调用后注入提示性提醒 [[8](#bib.bib4)]。即便是轻量的 Pi 也明确指示模型用 read 而不是 cat 或 sed 检查文件、用 edit 做定向替换、只有新建文件或完全重写时才用 write [[4](#bib.bib5)]。

#### A2：专用的动作与观察接口。

主流 harness 不只是依赖通用 shell 执行，而是把日常操作——读取文件、结构化补丁、文本搜索、网页获取和子智能体编排——包装成数十个内置工具，同时通过扩展协议（如模型上下文协议 MCP）把桌面 GUI 控制等领域专用交互层作为额外的结构化工具挂载进来。这类包装意在给模型一个比原始终端更安全、更易消化的接口 [[10](#bib.bib6)]：用预定义操作取代自由形式的命令脚本，以降低探索开销、试错成本和调用错误，同时精心筛选输出，让上下文免受原始系统噪声干扰——缩小动作空间以换取可预测的单步行为。在我们目标前沿模型的默认会话中（表 [1](#S2.T1)），Codex 在约 15.1K token 的静态前缀内暴露 23 个可调用入口点（例如 apply_patch、有状态 exec_command/write_stdin、目标跟踪和 view_image）；Gemini CLI 启用 16 个内置工具（约 9.5K token）；Claude Code 启用 22 个内置工具（约 8.5K 初始前缀 token）；DeepSeek Harness 注册 34 个内置工具（包括 7 个子智能体和工作流编排工具；约 6.5K token）；OpenCode 启用 10 个内置工具（约 5.2K token）；即便是轻量 Pi 也把文件访问分成四个工具（read、write、edit、bash；约 1.2K token）。这些 harness 大多在提示词或工具描述中指示模型优先使用专用工具而非原始 shell 命令。

#### A3：阈值驱动的上下文管理。

在正常执行中，主流 harness 把对话历史当作只增不减、单调累积的仅追加日志，模型没有办法修剪或重组过去的上下文；为了不超出上下文限制，受审计的 harness 将逐输出截断与被动、阈值触发的自动压缩结合起来。Codex 在上下文窗口的 90% 触发 LLM 自动总结；DeepSeek Harness 修剪超过 8,192 字符的工具输出中间部分，并在窗口压力达到 80% 时触发结构化自动总结（保留 16% 尾部）；Gemini CLI 将阈值历史压缩与对超过 256 KiB 的历史工具响应的掩码处理配对；Claude Code 在接近窗口上限（约 window−33K）时触发自动总结，并对历史工具输出进行清理，同时明确告知模型会话压缩由系统自动处理；OpenCode 在输入溢出时进行总结，同时保留最近的 token 尾部；Pi 则在 window−16,384 时触发自动总结。

#### 从不断增长的脚手架到一个根本问题。

尽管基础模型进步迅速，主流 harness 并没有变轻。对生产级编程智能体的纵向审计显示，隐藏的指令栈——尤其是工具定义——在大多数受审计智能体的各版本中都大幅扩张 [[11](#bib.bib12)]，使得数千 token 的静态前缀、专用工具套件和自动阈值压缩器成为行业常态；与此同时，最近的 harness 工程和自动 harness 演化工作也继续沿着同一方向，围绕模型手工打造或自动搜索额外的外部控制和上下文机制——例如前置环境注入、验证与风险监控中间件、执行守卫和定制控制流 [[12](#bib.bib10), [13](#bib.bib7), [14](#bib.bib8)]。这引出了我们反过来提出的更根本的问题：当前沿模型上同时移除策略、动作接口和上下文管理方面的外部规定时，会发生什么？

## Freehand

为了回答这个问题，我们构建了 Freehand，一个围绕释放模型自主性设计的通用 harness：它只保留核心的观察–推理–行动循环，同时把策略（A1）、执行（A2）和工作记忆（A3）完全交还给模型。其面向模型的表面包括一份约 200 词的提示词、单一的 bash 接口，以及每轮一行状态页脚（图 [2](#S0.F2)；完整规范见附录 [B](#A2)）。

#### 描述性的约 200 词提示词（A1）。

Freehand 的提示词只说明执行循环如何运作、有哪些接口和上下文编辑能力可用，以及状态页脚中显示哪些资源指标：*「没有其他事情替你决定。你如何着手任务、如何使用上下文等等，全都由你管理。」* 它不规定工作流、编码约定或工具使用偏好，而是把任务组织留给模型，并且不注入任何运行时提醒。

#### 单一 bash 原语（A2）。

Freehand 只暴露一个函数工具——bash(command, timeout_s?)——没有任何任务专用包装或辅助工具；不用工具调用直接回复即可干净地终止循环。模型不是通过固定的预打包操作词汇表行动，而是掌握一个通用的、图灵完备的执行原语：它按命令设定执行时长，自由调用系统实用程序和软件库，并按每个问题所需的粒度即时编写自定义脚本和领域工具。

#### 直接上下文自我管理与成本反馈（A3）。

Freehand 不把记忆委托给固定阈值的压缩器，而是把活跃的对话历史以可变 JSON 文件（transcript.json）的形式暴露在环境中，让模型可以直接检查、修剪、压缩或重组历史轮次和庞大输出。由于 transcript 使用提供方的原生消息模式，连视觉检查都不需要专用图像工具：模型通过 bash 将截图或图形 base64 编码，并作为原生图像块直接插入 transcript.json，在下一轮查看，不再需要时再将其修剪掉。每一轮之后，harness 追加一行简洁的状态页脚，报告轮次索引、活跃上下文大小、累计 token 与成本、以及已用时间。有了显式的资源反馈，模型决定*是否*、*何时*以及*如何*整理工作记忆——对短轨迹不加改动，不产生额外的管理轮次；在长程问题上则在自然的子任务边界修剪过时的中间输出。

## 实验

### 实验设置

#### 模型、基准与协议。

我们评估 GPT-6-astra 和 Claude Opus 5.5 在五个跨领域基准上的表现，并在 Terminal-Bench 4 上额外评估 Gemini 4 Carbon（共 11 个模型–基准设置，全部使用高推理强度）：Terminal-Bench 4（63 个系统/安全任务 [[15](#bib.bib14)]）、Terminal-Bench Science（70 个科学计算任务 [[16](#bib.bib15)]）、Agents' Last Exam（ALE；105 个研究/工程任务 [[17](#bib.bib16)]）、OSWorld 2.1（108 个 Ubuntu GUI 任务 [[18](#bib.bib18)]）和 AutomationBench（600 个企业工作流任务 [[19](#bib.bib17)]）。在全部 11 个设置中，我们将 Freehand 与各模型的第一方 harness（Codex；Claude Code；Gemini CLI）进行比较，并在全部 10 个 GPT-6-astra 和 Claude Opus 5.5 设置中加入 OpenCode、Pi 和 DeepSeek Harness，在 Terminal-Bench 4 上再加入极简的仅 bash 评测基线 mini-swe-agent（v2.4.6）。所有 harness 都固定为评测时的最新默认版本，并在相同的容器和官方验证器中运行（附录 [C](#A3)；Freehand 在所有模型和基准上使用完全相同的提示词和接口），共涵盖 191 个评测轮次（每个基准根据任务数量进行 2–5 轮独立重复；Freehand 的跨轮得分标准差为 0.2–4.0 个百分点，完整的逐轮均值 ± 标准差见附录 [D](#A4)，表 [6](#A4.T6)）。我们报告官方得分（%）、按统一标价计算的执行成本（附录 [C](#A3)），以及在宿主硬件、并发和 API 速度漂移上归一化的统一单任务净运行时间（完整的归一化方法以及独立的受控五路同步验证见附录 [H](#A8)）。

### 主要结果

图 3：十个 GPT-6-astra 和 Claude Opus 5.5 设置上的平均表现。各 harness 在五个基准和两个模型上的平均得分、单任务成本和归一化净运行时间（各设置结果见表 [2](#S4.T2)；运行时归一化和受控验证见附录 [H](#A8)；得分轴从 50 开始）。

在全部 11 个模型–基准设置中（表 [2](#S4.T2)），Freehand 在所有受评测 harness 中同时取得最高官方得分和最低单任务成本——在全部 11 个设置中，其得分和成本都严格优于每个基线——同时还实现了最快的平均运行时间。在十个 GPT-6-astra 和 Claude Opus 5.5 设置上取平均（图 [3](#S4.F3)），Freehand 得分为 63.2%，而第一方 harness 为 58.4%，Pi 为 59.3%，DeepSeek Harness 为 57.4%，OpenCode 为 56.8%；单任务成本为 $3.41（对比 $6.48、$4.59、$13.31 和 $5.06），单任务归一化净运行时间为 31.7 分钟（对比 OpenCode 的 32.0 分钟、第一方 harness 的 33.0 分钟、DeepSeek Harness 的 35.2 分钟和 Pi 的 36.5 分钟；附录 [H](#A8) 中受控的同机同 API 五路同步重跑独立证实了这一点）。相对于为其自身旗舰模型共同设计的第一方 harness（Codex、Claude Code 和 Gemini CLI），Freehand 平均提升准确率 +5.1 个百分点（最高在 OSWorld 2.1 Astra 上 +7.9 个百分点、Terminal-Bench 4 Carbon 上 +7.6 个百分点、Terminal-Bench 4 Opus 上 +7.0 个百分点），同时将平均单任务成本降低 45%（$3.89 对 $7.14；各设置降低 30%–71%；十个 Astra 和 Opus 设置降低 47%）——而这一切都没有针对模型或领域做任何调优，甚至在 OSWorld 2.1 上击败了配备 GUI 的第一方和开源栈：Astra 为 76.2%、$4.51、12.0 分钟，Opus 为 80.1%、$2.09、15.5 分钟，成本不到第一方的一半（29%–47%），耗时约一半。Freehand 在每个设置中于得分和成本两方面都严格支配了所有受评测的第三方 harness（OpenCode、Pi、DeepSeek Harness 和 mini-swe-agent）：在 Terminal-Bench 4 上，去掉 Pi 剩余的文件工具规则和阈值压缩带来 Astra +6.0 个百分点、Opus +4.8 个百分点，成本低 18–35%（全部 10 个设置的平均成本比 Pi 低 26%：$3.41 对 $4.59）；它在全部 10 个设置上以 +2.4 至 +11.0 个百分点（平均 +5.8 个百分点）超过 DeepSeek Harness，成本低 18–86%（平均成本低 74%：$3.41 对 $13.31，例如 Terminal-Bench Science Astra 上 +11.0 个百分点、$8.54 对 $59.71，OSWorld 2.1 Astra 上 +9.4 个百分点、$4.51 对 $20.88）；并且以低 23% 的成本、高 +3.5 个百分点击败仅 bash 的 mini-swe-agent（$3.34 对 $4.33；附录 [I](#A9)）。任务级配对置换检验和两层聚类 bootstrap 证实，Freehand 相对于第一方和开源 harness 的总得分增益与成本降低在统计上都显著（p<0.001；完整统计方法、逐设置检验以及消融/交互分析见附录 [G](#A7)）。为什么同时移除这些外部预设能既提升能力又把执行成本降低近一半？第 [5](#S5) 节剖析了这两个机制。

表 2：五个基准和三个前沿模型家族（高推理强度）上的主要评测。跨评测轮次的平均官方得分（%）、单任务成本（$）和归一化净智能体运行时间（分钟；附录 [H](#A8)）（逐轮均值 ± 标准差见表 [6](#A4.T6)）。

|  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- |
| 基准 | 模型 | Harness | 得分 (%) ↑ | 成本 ($) ↓ | 时间 (分钟) ↓ |
| Terminal-Bench 4 | GPT-6-astra | Codex | 54.6 | 6.13 | 19.0 |
| （*63 个任务，5 轮*） |  | OpenCode | 54.3 | 5.33 | 21.2 |
|  |  | mini-swe-agent | 53.7 | 4.33 | 19.2 |
|  |  | Pi | 51.1 | 4.06 | 19.6 |
|  |  | DeepSeek Harness | 51.1 | 16.91 | 33.2 |
|  |  | Freehand（我们的） | 57.1 | 3.34 | 18.7 |
|  | Claude Opus 5.5 | Claude Code | 54.9 | 4.91 | 43.7 |
|  |  | OpenCode | 48.9 | 4.38 | 43.2 |
|  |  | Pi | 57.1 | 5.23 | 47.2 |
|  |  | DeepSeek Harness | 57.5 | 4.10 | 35.3 |
|  |  | Freehand（我们的） | 61.9 | 3.38 | 39.4 |
|  | Gemini 4 Carbon | Gemini CLI | 49.5 | 13.72 | 108.1 |
|  |  | Freehand（我们的） | 57.1 | 8.76 | 107.9 |
| Terminal-Bench Science | GPT-6-astra | Codex | 58.1 | 12.99 | 35.3 |
| （*70 个任务，3 轮*） |  | OpenCode | 61.0 | 9.96 | 47.7 |
|  |  | Pi | 62.9 | 9.31 | 47.3 |
|  |  | DeepSeek Harness | 52.9 | 59.71 | 68.2 |
|  |  | Freehand（我们的） | 63.8 | 8.54 | 58.8 |
|  | Claude Opus 5.5 | Claude Code | 54.3 | 12.86 | 132.9 |
|  |  | OpenCode | 39.5 | 9.45 | 115.4 |
|  |  | Pi | 47.1 | 11.02 | 163.9 |
|  |  | DeepSeek Harness | 49.5 | 12.23 | 110.4 |
|  |  | Freehand（我们的） | 55.2 | 8.16 | 129.7 |
| Agents' Last Exam | GPT-6-astra | Codex | 63.6 | 4.64 | 13.4 |
| （*105 个任务，3 轮*） |  | OpenCode | 63.6 | 3.73 | 17.9 |
|  |  | Pi | 66.5 | 2.76 | 14.8 |
|  |  | DeepSeek Harness | 60.3 | 8.23 | 17.7 |
|  |  | Freehand（我们的） | 67.5 | 2.06 | 14.4 |
|  | Claude Opus 5.5 | Claude Code | 62.2 | 2.29 | 31.2 |
|  |  | OpenCode | 63.7 | 1.61 | 28.0 |
|  |  | Pi | 62.1 | 1.46 | 27.1 |
|  |  | DeepSeek Harness | 63.9 | 2.26 | 28.5 |
|  |  | Freehand（我们的） | 66.5 | 1.20 | 25.7 |
| OSWorld 2.1 | GPT-6-astra | Codex | 68.3 | 15.33 | 23.2 |
| （*108 个任务，3 轮*） |  | OpenCode | 70.9 | 12.34 | 25.3 |
|  |  | Pi | 72.0 | 8.48 | 20.1 |
|  |  | DeepSeek Harness | 66.8 | 20.88 | 27.4 |
|  |  | Freehand（我们的） | 76.2 | 4.51 | 12.0 |
|  | Claude Opus 5.5 | Claude Code | 74.9 | 4.47 | 28.2 |
|  |  | OpenCode | 70.9 | 2.72 | 17.2 |
|  |  | Pi | 72.9 | 2.77 | 21.7 |
|  |  | DeepSeek Harness | 77.7 | 7.42 | 26.0 |
|  |  | Freehand（我们的） | 80.1 | 2.09 | 15.5 |
| AutomationBench | GPT-6-astra | Codex | 44.8 | 0.89 | 2.2 |
| （*600 个任务，2 轮*） |  | OpenCode | 44.5 | 0.90 | 2.6 |
|  |  | Pi | 47.8 | 0.64 | 2.0 |
|  |  | DeepSeek Harness | 43.8 | 1.08 | 3.6 |
|  |  | Freehand（我们的） | 49.5 | 0.61 | 2.0 |
|  | Claude Opus 5.5 | Claude Code | 47.9 | 0.27 | 1.0 |
|  |  | OpenCode | 51.0 | 0.22 | 1.1 |
|  |  | Pi | 53.3 | 0.20 | 0.9 |
|  |  | DeepSeek Harness | 50.8 | 0.24 | 1.3 |
|  |  | Freehand（我们的） | 54.4 | 0.19 | 0.9 |

## 消融与机制分析

### 成本降低的来源

图 4：在 Agents' Last Exam 和 Terminal-Bench 4（GPT-6-astra）上，Freehand 循环内的受控因子消融。在（a）Agents' Last Exam（3 轮）和（b）Terminal-Bench 4（5 轮，同时对照 mini-swe-agent 和原生 Codex）中，去掉上下文自我管理会在准确率不变的情况下提高单任务成本，而恢复 Codex 的提示词和专用工具则会降低准确率并急剧抬高成本。

除了在每个基准上提升任务成功率之外，去掉外部先验和预设抽象还把平均单任务执行成本降低了 45%（各设置 30%–71%；表 [2](#S4.T2)）。请求级 token 记账（表 [1](#S2.T1) 和 [6](#A4.T6)）把这些节省直接追溯到在 A1–A3 上归还控制权：

1. 没有规定流程开销的任务驱动推进（A1）。摆脱强制的工作流阶段、统一的行动仪式和反复出现的运行时提醒后，模型不再花轮次去满足外部程序；相反，它们围绕每个任务的结构和难度来安排节奏、组织工作，以更少、密度更高的轮次收敛到解决方案。
2. 用直接命令和脚本执行取代碎片化工具调用（A2）。先用 bash 取代数十个内置工具和 MCP 模式，消除了每轮都要携带的约 5.2K–15.1K token 静态前缀（Freehand 中约 0.35K，降低 93%–98%；表 [1](#S2.T1)）。更重要的是，通用执行原语把交互模式与抽象粒度的选择交还给模型：通过直接利用底层系统生态并按需编写代码或自定义工具，模型可以在每个问题自然的抽象层级上处理它，省去受限工具空间强加的迂回探索和多轮试错。在全部 11 个设置中，累计输入 token 比第一方 harness 降低 44%–91%（表 [6](#A4.T6)）：OSWorld 2.1 Astra 从 12.51M 降至 1.12M（−91%；Opus 从 8.73M 降至 2.51M，−71%），ALE Astra 从 2.70M 降至 0.59M（−78%；Opus 从 1.97M 降至 0.94M，−52%），TB4 Astra 从 3.32M 降至 0.99M（−70%；Opus 从 8.63M 降至 4.59M，−47%；Gemini 4 Carbon 从 6.94M 降至 3.89M，−44%）。
3. 按时间跨度选择性整理工作记忆（A3）。在短工作流（AutomationBench，约 14 轮）中，上下文保持很小，模型在 97.8–99.8% 的任务上不改动历史——几乎不产生管理开销，同时通过更精简的轮次将 token 降低 51–67%；在耗时数小时的 TB-Science（Opus）中，主动的上下文自我管理把累计输入从 21.09M 压缩到 8.92M token（−58%），远超部分缓存重建的代价。

### 受控消融与规模对比

为了排除 runner 差异带来的混淆，我们在同一个 Freehand 循环内，用 GPT-6-astra 在 Agents' Last Exam（3 轮）和 Terminal-Bench 4（5 轮）上对各个干预维度进行消融（图 [4](#S5.F4)，附录 [E](#A5)）：

- 去掉上下文自我管理（Freehand（无自我管理））。用 90% 阈值自动压缩取代模型侧上下文自我管理，在两个基准上的准确率在统计上均保持不变：ALE 为 67.7% ± 1.0 对 67.5% ± 0.4，Terminal-Bench 4 为 56.8% ± 2.1 对 57.1% ± 3.0；但单任务成本分别上升 18%（$2.43 对 $2.06；累计输入 +56%，0.92M 对 0.59M token）和 5%（$3.52 对 $3.34；累计输入 +41%，1.40M 对 0.99M token）。结合短时程的 AutomationBench（N=600，2 轮，Freehand 在其中提升 +4.7 和 +6.5 个百分点，并在 97.8–99.8% 的任务零上下文编辑的情况下将成本降低 30%–31%），这证实能力增益和大部分成本节省来自策略与执行自由，而上下文自我管理在长时程任务上进一步降低成本。
- 恢复第一方提示词和工具（Freehand（+Codex 提示词+工具））。在保持 Freehand 循环和上下文自我管理不变的同时重新引入 Codex 的系统提示词和专用工具集，会在两个基准上降低准确率并急剧抬高成本：在 ALE 上，准确率下降 3.8 个百分点，从 67.5% 降至 63.7%，成本上升 67%（$2.06 → $3.44；输入 token 0.59M → 1.46M）；在 Terminal-Bench 4 上，准确率下降 2.5 个百分点，从 57.1% 降至 54.6%，成本上升 52%（$3.34 → $5.07；输入 token 0.99M → 2.11M）。规定性提示词和专用工具是得分损失与成本膨胀的主要驱动因素。
- 规定性模板和固定超时 bash（mini-swe-agent）。在 Terminal-Bench 4 上，虽然 mini-swe-agent 也只暴露 bash，但它落后 Freehand 3.5 个百分点（53.7% 对 57.1%），成本却高 30%（$4.33 对 $3.34），跨轮标准差几乎翻倍（±5.5 对 ±3.0），从而单独分离出其六步 SWE 检查表和硬编码 30 秒命令超时的代价。

图 5：Terminal-Bench 4 上从拐杖到牢笼。在三个较低档模型（左）上，每个第一方 harness 都以 5.1–6.7 个百分点领先 Freehand；在三个前沿模型（右）上，顺序完全反转（5 轮均值）。

#### 随着模型能力增长，从拐杖变成牢笼。

我们的核心假设预测，随着底层模型增强，同一套外部预设的净效应会从正向翻转为负向。为了直接检验这一点，我们在 Terminal-Bench 4 上评估了较低档和前沿模型与各自第一方 harness 的配对（各 5 轮；图 [5](#S5.F5)，表 [8](#A5.T8)）。在来自不同家族的三个较低档模型上，第一方 harness 明显有帮助：Codex 在 GPT-6 Sol 上领先 Freehand 5.7 个百分点（34.9% 对 29.2%），Claude Code 在 Claude Sonnet 5.5 上领先 6.7 个百分点（41.6% 对 34.9%），DeepSeek Harness 在 DeepSeek V4.1 Flash 上领先 5.1 个百分点（28.9% 对 23.8%）。在前沿模型上，结果完全反转：在同样的 GPT-6 和 Claude 家族内，Freehand 在 GPT-6-astra 上领先 2.5 个百分点（57.1% 对 54.6%），在 Claude Opus 5.5 上领先 7.0 个百分点（61.9% 对 54.9%）；在 Gemini 4 Carbon 上还领先 Gemini CLI 7.6 个百分点（57.1% 对 49.5%），并且在全部 11 个前沿设置中保持领先（平均 +5.1 个百分点）。值得注意的是，同一个 DeepSeek Harness（0.2.2rc2）帮助 DeepSeek V4.1 Flash 提升 +5.1 个百分点，却在 GPT-6-astra 上落后 Freehand 6.0 个百分点、在 Claude Opus 5.5 上落后 4.4 个百分点（全部 10 个前沿设置平均 5.8 个百分点），这证实反转反映的是模型能力，而不是 harness 实现弱。为更早或更弱模型设计的 harness 仍可作为有用的拐杖，而对于今天的前沿智能来说，同样的设计却变成了约束，值得重新考虑（完整的较低档指标见附录 [E](#A5)；证实反转的正式能力×harness 交互检验见附录 [G](#A7)）。

### 轨迹级行为动态

图 6：跨基准的上下文自我管理分布与逐轮记忆轨迹。（a）调用 transcript.json 编辑的 Freehand 任务占比（柱状），在没有关于何时修剪的提示词规则的情况下，随文本/CLI 基准的任务时程单调上升，并在 GUI 的 OSWorld 2.1 上达到 78–92%，在那里模型还直接通过 transcript.json 插入和修剪截图（×N：每个被编辑任务的平均编辑次数）。（b）TB-Science microarch-modeling（GPT-6-astra）上的配对上下文轨迹，对比 Codex 单调增长的上下文（241.6K）与 Freehand 的六次子任务边界重置（峰值 48.7K）。

请求级日志揭示了三项行为转变，它们同时解释了更高的得分和更低的成本：
（1）任务自适应的程序化执行：在直接获得 bash 访问权限后，前沿模型构建与每个问题的粒度相匹配的自定义探针、解析器和验证流水线——例如在 ALE（Astra）上，85.1% 的 Freehand 调用执行多阶段流水线或定制的 Python 脚本，而 Codex 为 51.5%。
（2）消除轮询和提醒循环：在 ALE 上，Codex 每个任务平均进行 11.6 次 write_stdin PTY 轮询，而 Freehand 为 0；Claude Code 在各基准上每个任务注入 38–199 条运行时提醒，在命令数量相同的情况下使模型轮次大约翻倍。
（3）随时程调整的记忆整理：上下文编辑从 AutomationBench 的 0.2–2.2% 平滑上升到 TB-Science 的 58.6–64.3%，并在 GUI 的 OSWorld 2.1 上达到 77.8–91.7%，在那里模型还直接通过 transcript.json 插入和修剪裁剪后的截图（图 [6](#S5.F6)a）。在同样通过的 microarch-modeling 对比中（图 [6](#S5.F6)b），GPT-6-astra 修剪庞大的模拟器输出，并在六次锯齿状重置之间把代理模型的进度以检查点存到磁盘，将峰值上下文压低到 5.0×（48.7K，重置低至 6.9K），并以 104 轮、$9.32 完成，而 Codex 未经压缩一路攀升到 241.6K，用了 114 轮、$25.13（成本低 63%）。

### 定性案例研究

![图注见正文](images/img-03-1c90a4.png)

图 7：三个 harness 预设瓶颈的轨迹案例研究。（a、b）专用工具：Codex 在每次操作、屏幕捕获和图像查看上都花一次单独的工具调用，而 Freehand 把它们批量放入模型编写的脚本中，同时还修剪过时的截图；OpenCode 的 read 工具把整份 PDF 载入，之后每次调用都要重新发送，而 Freehand 则对转换后的文本执行 grep。（c）固定限制：硬编码的 30 秒超时迫使 mini-swe-agent 进行 334 次轮询步骤，而 Freehand 自行设定超时。（d）厚重提示词：仅换入 Codex 的提示词就会在良性任务上触发误拒绝。子图（a–c）显示单次运行；硬币堆在每个配对内按比例绘制。

比较全部 191 个评测轮次中的配对轨迹，可以具体看到专用工具、固定超时和厚重 harness 提示词如何约束前沿模型（图 [7](#S5.F7)；扩展统计见附录 [F](#A6)）：

#### 1. 专用工具把模型锚定在受限的动作和观察空间中（OSWorld 2.1 和 ALE）。

即使容器或 VM 授予完整的终端访问权限，细粒度工具仍把模型拉入低效的交互空间。在 OSWorld 2.1 上，20 多个桌面工具把 Codex 拖入数百个截图并点击的轮次（任务 029 得 0.00 分用了 202 轮、$19.53；任务 038 用了 545 轮、$72.68），而只有 bash 的 Freehand 编写脚本，并用 base64 编码裁剪后的截图插入 transcript.json 来做裁剪视觉检查（25 轮/$2.00 得 0.96，36 轮/$1.52 得 1.00）；即便在纯 GUI 的铁路订票任务（任务 065）上，Freehand 也用脚本批量执行 pyautogui 输入并做本地验证，在 Astra（$9.95 对 Codex 的 $57.45 失败）和 Opus（$3.62 对 Claude Code 的 931 轮/$34.55）上均通过。文件读取也表现出同样的效应：在 ALE 的 sec_10k_financial_parsing 上，OpenCode 引导模型优先使用其专用 read 工具，但这类预打包包装只能把整份 PDF 直接载入对话，而不是像在命令行那样在上下文之外过滤——第 3 轮的一次调用就把整份 78 页文件装入上下文，迫使后续数十次调用都携带并反复为这一庞大 token 载荷付费（44 次调用共 9.09M 输入 token，$13.09）。Freehand 则先在磁盘上通过 pdftotext 批量转换文件，只用 grep/sed 把目标报表片段通过管道送入上下文，以 27 次调用、1.16M token、$2.66 达到同等准确率，且没有任何上下文编辑（0.915 对 0.914）。

#### 2. 归还控制权，而不仅仅是简单（Terminal-Bench 4 和 Science）。

mini-swe-agent 同样只暴露 bash，却得分更低、单任务成本高 30%，因为它从模型手中扣留了控制权：其硬编码的 30 秒超时打断了 60%（38/63）的 Terminal-Bench 4 任务，迫使任务转入后台并反复轮询日志。在 ctr-optimization（图 [7](#S5.F7)c）上，Freehand 设定与负载匹配的 timeout_s 值，并在一次调用中最多等待 24 分钟，以 42 次调用、$2.47 完成该轮；而 mini-swe-agent 跨 403 次调用轮询了 334 次，花费 $71.45（5 轮均值：$4.27 对 $42.60，10×）；其预设的六步模板还会在 kv-live-surgery 上触发过早退出或修复后回退（2/5 对 Freehand 5/5）。主流 harness 也有类似问题：Codex 过早返回的交互式终端让 ctr-optimization 的 5 轮均值达到 $59.49（是 Freehand 的 14×）；在 TB-Science ambient-rna-correction 的一次代表性运行中，Codex 触发 104 次 write_stdin 轮询，花费 $9.13，而 Claude Code 的 120 秒截断和 127 条预算提醒烧掉 298 轮、$8.83——两者得分均为 0.00（3 轮均值 $7.99 和 $12.16，各自只通过 1/3），而 Freehand 同步运行似然拟合，在两个模型上都通过 3/3（3 轮均值 $4.82 和 $8.06）。

#### 3. 厚重的 harness 提示词会在良性任务上诱发误拒绝，并导致过度依赖用户（ALE）。

在良性的结构生物学任务 zdock（为蛋白质二聚体对接姿态评分）上，原生 Codex 在全部 3/3 轮中都在第 1 轮拒绝（0.00），而 Freehand 通过 3/3。受控的单变量消融证实了原因：保持 Freehand 的接口和循环不变，只换入 Codex 的系统提示词——其中没有任何生物安全条款——就会在 10/10 次运行中触发第 1 轮拒绝，而未修改的 Freehand 为 10/10 通过。同样，当 ff5_public_reconstruction 访问 SSRN 论文时遇到 HTTP 403，所有所需数据仍可从白名单来源获得，但面向产品的用户依赖却让 Codex 在 3/3 次运行中停下索要 PDF 而没有生成 CSV（0.00）；Freehand 则自主转向白名单内的主要公共端点（SEC EDGAR、Yahoo Finance、FRED 和 Stooq），从头重建全部五因子序列（3/3，平均得分 0.965；完全没有访问 Kenneth French 的禁止数据仓库）。

## 相关工作

#### harness 工程与自动演化。

主流智能体研究建立在观察–推理–行动循环 [[6](#bib.bib20)] 之上，很大程度上通过围绕模型工程化更丰富的外部先验和预设抽象来提升能力：专用的智能体–计算机接口 [[10](#bib.bib6)]、多工具编程与分层 GUI 平台 [[20](#bib.bib21), [21](#bib.bib22)]、步级动作验证器 [[22](#bib.bib23)]，以及生命周期验证机制与独立批评者 [[23](#bib.bib24)]。对生产级编程智能体的审计同样显示，隐藏的指令栈——尤其是工具定义——在大多数受审计智能体的各版本中急剧扩张 [[11](#bib.bib12)]。最近，另一条路线从执行轨迹中自动演化 harness [[13](#bib.bib7), [14](#bib.bib8)]，或在反馈下通过验证门控的编辑训练智能体的外部文本状态（如技能文档）[[24](#bib.bib31)]；然而 [Zhao 等人 [25]](#bib.bib25) 报告，基准专用的验证与交付约束以及演化过程中硬化的冲突工作流会导致严重的跨任务性能退化（同时预算–策略冲突会抬高执行时间）。我们不去打造或演化更重的外部预设，而是朝相反方向走：系统地把策略、执行和记忆控制交还给前沿模型。

#### harness 对智能体性能的影响。

并行工作研究 harness 在多大程度上塑造性能，并大都得出强外部控制仍然必要的结论。[Zhang 等人 [26]](#bib.bib9) 表明 harness 选择可能超过模型差异并颠倒排名，认为外部控制仍是更强模型也无法消除的长时程瓶颈。类似地，[Hu 等人 [27]](#bib.bib26) 在评估非思考型开放权重模型时得出结论，复杂 harness 能在开放式任务上放大能力。我们的实验挑战这一结论：对前沿推理模型而言，在 harness 层给予完全自主反而带来更强性能；事实上，他们的发现与我们的假设一致，反映的是外部预设仍可作为拐杖的较弱模型。

#### 重新思考厚重的 harness 预设。

在实践者系统中，Pi [[4](#bib.bib5)] 是启发极简方向的关键概念先驱，它认为前沿模型已经知道如何作为编程智能体行动，不需要厚重提示词，并提倡轻量的 shell 工具化；事实上，Pi 是我们最强也最便宜的基线，印证了更简单的 harness 在前沿模型上的价值。在并行学术工作中，[Patel 等人 [28]](#bib.bib27) 用基于预定义桩的 Python 代码取代 JSON 调用；[Patel 等人 [29]](#bib.bib28) 和 [Brilliantov 等人 [30]](#bib.bib29) 在单一领域（分析和 MLE）质疑外层编排器，但保持 Codex 或 OpenCode 不变；而 [Li 等人 [31]](#bib.bib30) 发现第三方 harness 可以击败厂商原生 harness，但把这框定为逐设置选择。Freehand 超越了文件工具极简主义和从现有 harness 中选择，通过单一的自行设定超时的 bash 原语、可编辑的原生格式记忆和资源计量器，移除了剩余的执行和记忆预设——确立了一种跨领域的*从拐杖到牢笼*反转，表明一旦前沿模型达到今天的智能水平，harness 设计范式就需要从弥补模型局限转向释放模型原生的自主性。

## 结论

苦涩的教训已经降临到智能体 harness 上。harness 添加的每个预设都是在模型看到任务之前做出的决定；这样的决定曾支撑较弱模型，但对前沿模型来说，它们会覆盖基于每个任务所揭示的证据而做出的更好决定。Freehand 对此的回应是给模型一个 shell、它自己的记忆和一个计量器，把其余所有决定留给模型。跨五个领域和三个前沿模型家族，这条唯一规则让智能体同时比模型开发者自己构建的 harness 更好、更便宜、更快，而较低档模型仍能从预设中获益。随着模型变得更强，harness 应该决定得更少（与其他极简 harness 的比较以及我们更广泛的研究定位见附录 [I](#A9)）。

这一视角打开了若干方向。第一，绘制交叉点所在——模型规模、推理预算和任务时程如何移动预设不再有帮助的拐点——将告诉实践者给定模型需要多少 harness。第二，今天的前沿模型主要是在第一方工具模式上后训练的；直接用 shell、可编辑记忆和计量器训练模型可能会进一步扩大这些收益。第三，同一原则自然可以延伸到单个智能体之外，让模型决定如何在子智能体之间分工，以及如何花费明确的时间和成本预算。最后，由于 Freehand 把边界留给环境而不是提示词规则，它自然地与操作系统级沙箱和权限系统配对，这是一条通往既更有能力又更易保障安全的智能体的有前景的道路。

## 影响声明

这项工作表明，当 harness 替前沿智能体做更少的决定时，它们会变得更有能力、更便宜、更快。更低的成本和更短的单任务运行时间降低了部署智能体的计算、能源和财务成本，而单一的通用 harness 降低了支持新领域所需的工程投入。像任何拥有 shell 访问权限的智能体一样，Freehand 被设计为在隔离的容器或虚拟机中运行并使用限定范围的凭据，正如我们所有实验中的做法。我们的结果表明了一种清晰的职责划分：关于如何解决任务的决定最好留给模型，而权限和沙箱等安全边界最好由执行环境而不是提示词层面的规则来强制执行。

## 参考文献

- [1]
  OpenAI (2026)
  Codex CLI：运行在终端中的轻量级编程智能体。
  注：<https://github.com/openai/codex> 提交 8a17396（2026-11-02）。访问于：2026-11-02
  被引用：[§1](#S1.p1.1)、[§2](#S2.SS0.SSS0.Px1.p1.1)。
- [2]
  Anthropic (2026)
  工具参考——Claude Code 文档。
  注：<https://code.claude.com/docs/en/tools-reference> 访问于：2026-11-02
  被引用：[§1](#S1.p1.1)。
- [3]
  Google (2026)
  Gemini CLI：一款将 Gemini 能力直接带入终端的开源 AI 智能体。
  注：<https://github.com/google-gemini/gemini-cli> 提交 6814e00（2026-10-30）。访问于：2026-11-02
  被引用：[§1](#S1.p1.1)、[§2](#S2.SS0.SSS0.Px1.p1.1)。
- [4]
  M. Zechner (2025)
  我构建一个有主见且极简的编程智能体时学到了什么。
  注：<https://mariozechner.at/posts/2025-11-30-pi-coding-agent/> 博客文章。访问于：2026-11-02
  被引用：[§1](#S1.p1.1)、[§1](#S1.p6.1)、[§2](#S2.SS0.SSS0.Px1.p1.1)、[§6](#S6.SS0.SSS0.Px3.p1.1)。
- [5]
  R. S. Sutton (2019)
  苦涩的教训。
  注：<http://www.incompleteideas.net/IncIdeas/BitterLesson.html> 访问于：2026-11-02
  被引用：[§1](#S1.p2.1)。
- [6]
  S. Yao, J. Zhao, D. Yu, N. Du, I. Shafran, K. Narasimhan, and Y. Cao (2023)
  ReAct：在语言模型中协同推理与行动。
  载于 International Conference on Learning Representations (ICLR)，
  被引用：[§1](#S1.p5.1)、[§2](#S2.p1.1)、[§6](#S6.SS0.SSS0.Px1.p1.1)。
- [7]
  Anomaly (2026)
  OpenCode：开源 AI 编程智能体。
  注：<https://github.com/anomalyco/opencode> 版本 1.19.x。访问于：2026-11-08
  被引用：[§1](#S1.p6.1)、[§2](#S2.SS0.SSS0.Px1.p1.1)。
- [8]
  DeepSeek-AI (2026)
  DeepSeek Harness：一切皆插件。
  注：<https://github.com/deepseek-ai/deepseek-harness> 发布 dsh 0.2.3-alpha.2，提交 4b399c3（2026-11-22）。访问于：2026-11-27
  被引用：[§1](#S1.p6.1)、[§2](#S2.SS0.SSS0.Px1.p1.1)。
- [9]
  K. Lieret, J. Yang, and SWE-agent contributors (2026)
  Mini-SWE-agent。
  注：<https://github.com/SWE-agent/mini-swe-agent> 版本 2.x
  被引用：[§1](#S1.p6.1)。
- [10]
  J. Yang, C. E. Jimenez, A. Wettig, K. Lieret, S. Yao, K. Narasimhan, and O. Press (2024)
  SWE-agent：智能体–计算机接口实现自动化软件工程。
  载于 Advances in Neural Information Processing Systems (NeurIPS)，
  被引用：[§2](#S2.SS0.SSS0.Px2.p1.1)、[§6](#S6.SS0.SSS0.Px1.p1.1)。
- [11]
  F. d. S. Paixão, D. Tavares, E. Almeida, and I. Ahmed (2026)
  藏在明处：关于编程智能体指令栈的实证研究。
  arXiv 预印本 arXiv:2610.37332。
  被引用：[§2](#S2.SS0.SSS0.Px4.p1.1)、[§6](#S6.SS0.SSS0.Px1.p1.1)。
- [12]
  V. Trivedy (2026)
  用 harness 工程改进深度智能体。
  注：<https://blog.langchain.com/improving-deep-agents-with-harness-engineering/> LangChain Blog，2026 年 2 月 17 日
  被引用：[§2](#S2.SS0.SSS0.Px4.p1.1)。
- [13]
  Y. Lee, R. Nair, Q. Zhang, K. Lee, O. Khattab, and C. Finn (2026)
  Meta-Harness：模型 harness 的端到端优化。
  arXiv 预印本 arXiv:2603.28052。
  被引用：[§2](#S2.SS0.SSS0.Px4.p1.1)、[§6](#S6.SS0.SSS0.Px1.p1.1)。
- [14]
  J. Lin, S. Liu, C. Pan, L. Lin, S. Dou, Z. Xi, X. Huang, H. Yan, Z. Han, T. Gui, and Y. Jiang (2026)
  智能体 harness 工程：可观测性驱动的编程智能体 harness 自动演化。
  arXiv 预印本 arXiv:2604.25850。
  被引用：[§2](#S2.SS0.SSS0.Px4.p1.1)、[§6](#S6.SS0.SSS0.Px1.p1.1)。
- [15]
  M. A. Merrill, A. G. Shaw, N. Carlini, B. Li, et al. (2026)
  Terminal-Bench：在命令行界面中硬核、真实任务上对智能体做基准评测。
  arXiv 预印本 arXiv:2601.11868。
  被引用：[§4.1](#S4.SS1.SSS0.Px1.p1.1)。
- [16]
  Terminal-Bench-Science Team (2026)
  Terminal-Bench-Science：跨科学领域在科研工作流上评估 AI 智能体。
  注：<https://github.com/harbor-framework/terminal-bench-science> DOI：[10.5281/zenodo.22110253](https://doi.org/10.5281/zenodo.22110253)
  外部链接：[文档](https://dx.doi.org/10.5281/zenodo.22110253)
  被引用：[§4.1](#S4.SS1.SSS0.Px1.p1.1)。
- [17]
  Y. Sun, X. Han, W. Zhang, Y. Pang, T. Wang, Y. Cao, Y. Huang, D. Song, et al. (2026)
  Agents' Last Exam。
  arXiv 预印本 arXiv:2606.05405。
  被引用：[§4.1](#S4.SS1.SSS0.Px1.p1.1)。
- [18]
  T. Xie, D. Zhang, J. Chen, X. Li, S. Zhao, R. Cao, T. J. Hua, Z. Cheng, D. Shin, F. Lei, Y. Liu, Y. Xu, S. Zhou, S. Savarese, C. Xiong, V. Zhong, and T. Yu (2024)
  OSWorld：在真实计算机环境中对多模态智能体进行开放式任务基准评测。
  载于 Advances in Neural Information Processing Systems (NeurIPS)，
  被引用：[§4.1](#S4.SS1.SSS0.Px1.p1.1)。
- [19]
  D. Shepard and R. Salimans (2026)
  AutomationBench。
  arXiv 预印本 arXiv:2604.18934。
  被引用：[§4.1](#S4.SS1.SSS0.Px1.p1.1)。
- [20]
  X. Wang, B. Li, Y. Song, F. F. Xu, X. Tang, M. Zhuge, J. Pan, Y. Song, B. Li, J. Singh, H. H. Tran, F. Li, R. Ma, M. Zheng, B. Qian, Y. Shao, N. Muennighoff, Y. Zhang, B. Hui, J. Lin, R. Brennan, H. Peng, H. Ji, and G. Neubig (2025)
  OpenHands：作为通用智能体的 AI 软件开发者开放平台。
  载于 International Conference on Learning Representations (ICLR)，
  被引用：[§6](#S6.SS0.SSS0.Px1.p1.1)。
- [21]
  S. Agashe, J. Han, S. Gan, J. Yang, A. Li, and X. E. Wang (2025)
  Agent S：一个像人一样使用计算机的开放智能体框架。
  载于 International Conference on Learning Representations (ICLR)，
  被引用：[§6](#S6.SS0.SSS0.Px1.p1.1)。
- [22]
  M. Kang, R. Hachiuma, S. Zhang, S. Radhakrishnan, Y. Fu, J. Jiang, M. Liu, E. Hosseini-Asl, Y. Dong, Y. F. Wang, and B. Lee (2026)
  Mid-Harness：在模型与 harness 之间扩展终端智能体的动作。
  arXiv 预印本 arXiv:2609.39982。
  被引用：[§6](#S6.SS0.SSS0.Px1.p1.1)。
- [23]
  Z. Zhang, E. Zhu, Y. Lin, C. Cardie, B. Ding, and J. Zhou (2026)
  重新思考智能体 harness 中的验证。
  arXiv 预印本 arXiv:2610.34577。
  被引用：[§6](#S6.SS0.SSS0.Px1.p1.1)。
- [24]
  Y. Yang, Z. Gong, W. Huang, Q. Yang, Z. Zhou, Z. Huang, Y. Li, X. Gao, Q. Dai, B. Liu, K. Qiu, Y. Yang, D. Chen, X. Yang, and C. Luo (2026)
  SkillOpt：自演化智能体技能的执行策略。
  arXiv 预印本 arXiv:2605.23904。
  外部链接：2605.23904，[链接](https://arxiv.org/abs/2605.23904)
  被引用：[§6](#S6.SS0.SSS0.Px1.p1.1)。
- [25]
  S. Zhao, Y. Zhang, and J. Li (2026)
  编程智能体能持续演化而不遗忘吗？。
  arXiv 预印本 arXiv:2611.03219。
  被引用：[§6](#S6.SS0.SSS0.Px1.p1.1)。
- [26]
  Y. Zhang, J. Wang, Y. Ge, W. Xu, J. Hamm, and C. K. Reddy (2026)
  不要在未披露 harness 的情况下比较 LLM 智能体。
  arXiv 预印本 arXiv:2605.23950。
  被引用：[§6](#S6.SS0.SSS0.Px2.p1.1)。
- [27]
  H. Hu, Q. Zhang, S. Yu, Z. Chen, T. Luo, C. Fang, Z. Chen, and L. Xiao (2026)
  超越模型：揭开软件工程智能体中 harness 效应的面纱。
  arXiv 预印本 arXiv:2609.32459。
  被引用：[§6](#S6.SS0.SSS0.Px2.p1.1)。
- [28]
  I. Patel, S. Sen, E. Lumer, and V. K. Subbiah (2026)
  工具调用的苦涩教训。
  arXiv 预印本 arXiv:2608.06370。
  被引用：[§6](#S6.SS0.SSS0.Px3.p1.1)。
- [29]
  L. Patel, S. Jha, N. Arabzadeh, C. Guestrin, I. Stoica, and M. Zaharia (2026)
  当模型吃掉整个技术栈时会发生什么？重新思考数据智能体经受苦涩教训的研究议程。
  arXiv 预印本 arXiv:2609.03141。
  被引用：[§6](#S6.SS0.SSS0.Px3.p1.1)。
- [30]
  K. Brilliantov, A. Hernández-Cano, and E. Abbé (2026)
  一个强智能体做自主 ML 工程需要多少 harness？。
  arXiv 预印本 arXiv:2609.40303。
  被引用：[§6](#S6.SS0.SSS0.Px3.p1.1)。
- [31]
  Y. Li, Y. Zhou, Y. L. Teng, F. Yang, Y. Deng, Z. Lyu, X. Dong, F. Chen, and B. An (2026)
  寻找合适的匹配：跨智能体任务的模型–harness 交互。
  arXiv 预印本 arXiv:2610.00917。
  被引用：[§6](#S6.SS0.SSS0.Px3.p1.1)。

## 附录 A 九款 harness 机制审计

#### 审计方法学与范围边界。

第 [2](#S2) 节中的表 [1](#S2.T1) 基于对八款开发者 harness 外加极简评测基线 mini-swe-agent 的源代码和 API 请求审计（表 [3](#A1.T3)）。对于开源仓库（Codex、Gemini CLI、DeepSeek Harness、OpenCode、Pi、Aider、mini-swe-agent），我们追踪了从 CLI/SDK 初始化到提示词组装、工具注册/过滤、执行调度、观察截断、循环继续和历史压缩的入口点。对于专有发行版（Claude Code 和 GitHub Copilot CLI），我们检查了官方发布版本并捕获隔离的出站 API 载荷，以观察精确组装出的提示词和工具模式，而不继承用户配置。

表 3：九款受审计 harness 的架构摘要。第 [4](#S4) 节中的评测版本另行列于表 [4](#A3.T4)。

| Harness | 检查的版本 / 源码 | 动作与循环要点 | 上下文与记忆要点 |
| --- | --- | --- | --- |
| Codex CLI | openai/codex (0.167.0-alpha.3.2) | 在 gpt-6-astra OpenAI 提供方上有 23 个入口点（11 个直接入口 + functions.exec 中 12 个；自定义提供方上 22 个）；读/写并行锁；活动目标继续。 | 自动压缩基准为窗口 90%；逐工具输出截断；可选 TokenBudget（new_context_window），默认关闭。 |
| Claude Code | 官方发布 2.1.314 / 2.1.319 | 标准会话中默认启用 30+ 个内置工具（隔离的非交互打印模式下活跃 22 个；SDK stdio 下 25 个）；并发安全队列；格式错误工具重试与停止钩子上限（8）。 | 阈值 W_sel − min(O_max, 20K) − 13K；旧工具结果微清理；3 次压缩失败后触发断路器。 |
| Gemini CLI | google-gemini/gemini-cli | 16 个活跃工具；除 edit/update_topic 外并行批处理；从第 30 轮开始持续模式检测 + 自适应 LLM 循环检查器。 | 默认 50% 压缩回退（可覆盖）；对超过 256 KiB 的旧函数响应做掩码；两次调用的 LLM 总结 + 验证。 |
| DeepSeek Harness | deepseek-ai/deepseek-harness (0.2.3-alpha.2) | Cordis 插件栈；34 个默认工具（带 profileContext 为 35 个），包括 7 个子智能体/工作流工具（subagent、subagent_fork、workflow）；在重复 3/5/8 次时发出重复工具提醒。 | 中间修剪超过 8,192 字符的工具输出（4,096 头部 + 1,024 尾部）；80% 压力时结构化自动总结（16% 原文尾部）+ 图像卸载。 |
| OpenCode | anomalyco/opencode (v1.19.5) | 10 个默认可调用工具（gpt.txt，1,492 词；启用 websearch 时增加 1 个；Claude 用 edit/write 替代 apply_patch）；模糊编辑匹配；深度 1 的 Task 子智能体。 | 在 input_limit − min(20K, O_max)（或 context − O_max）处溢出；保留 2K–15K 最近尾部；默认关闭修剪。 |
| Pi | earendil-works/pi | 4 个默认工具（read、write、edit、bash）；默认并行执行工具；2,000 行 / 50 KiB 首尾截断。 | 当 tokens > window − 16,384 时自动压缩；保留 20,000 个最近 token，不拆分工具结果。 |
| Copilot CLI | 官方发布 1.0.107 | 动态正则/语义工具搜索；可配置的自动引导继续、无进展停止和任务完成评审器。 | 后台压缩（文档中约 80%/95%）；受门控的 new_context 工具在检查点验证后归档历史，不做总结。 |
| Aider | Aider-AI/aider | 文本编辑格式（diff/udiff/whole）而非 JSON 工具模式；最多 3 次 lint/测试自动反思；可选的双模型架构师→编辑器。 | Tree-sitter PageRank 仓库地图按乘数动态预算；异步后台对话历史总结。 |
| mini-swe-agent | SWE-agent/mini-swe-agent (v2.4.6) | 在全新子 shell 中的单一 bash 工具；默认 30 秒超时；遇到 COMPLETE_TASK... 标准输出标记时退出；3 次格式错误后退出。 | 省略超过 10,000 字符的观察结果中间部分（5K 头部 + 5K 尾部）；DefaultAgent 中无历史压缩。 |

关键的是，我们把*经过验证的实现事实*（例如压缩公式、启用的工具模式、循环检测器）与*因果性能主张*区分开来，后者在第 [4](#S4)–[5](#S5) 节中通过实验检验。我们还把 Freehand 研究的三个干预维度（A1 行为指导、A2 动作/观察接口、A3 上下文维护）与另外两种即使提示词和模式保持不变也会运作的 harness 机制区分开来：（A4）运行时执行控制（格式错误恢复、循环检测、停止钩子、轮次/成本上限）和（A5）多智能体计算编排（子智能体生命周期、隔离历史、如 Aider 中的双模型架构师/编辑器拆分）。

#### 第一方 harness 精确捕获的工具清单。

由于公开讨论常把候选注册表符号与启用的会话工具混为一谈，我们记录精确的隔离捕获结果：

- Claude Code（2.1.314 / 2.1.319，claude-opus-5-5）：标准交互式会话在文件访问、搜索、执行、子智能体、调度、worktree、笔记本、规划和网页访问方面启用 30 多个内置工具；我们的隔离非交互打印模式捕获记录到 22 个活跃的内置工具（Agent [init 中为 Task]、Bash、CronCreate、CronDelete、CronList、Edit、EnterWorktree、ExitWorktree、ListAgents、Monitor、NotebookEdit、Read、ReportFindings、ScheduleWakeup、SendMessage、Skill、TaskStop、ToolSearch、WebFetch、WebSearch、Workflow 和 Write；SDK stdio 增加 AskUserQuestion、EnterPlanMode 和 ExitPlanMode；其他内置搜索和任务管理工具如 Glob、Grep、LS 和 TaskCreate/Get/List/Update 会按会话模式和模型分支激活）。
- Codex CLI（0.167.0-alpha.3.2，gpt-6-astra，OpenAI 提供方，23 个可调用入口点）：11 个直接工具（functions.exec、functions.wait、functions.request_user_input、functions.request_user_input_async、clock.sleep，以及 6 个 collaboration.* 智能体工具）加上 functions.exec 内 12 个嵌套 TypeScript 声明（apply_patch、create_goal、exec_command、get_goal、list_mcp_resource_templates、list_mcp_resources、read_mcp_resource、update_goal、view_image、write_stdin、clock__curr_time 和 web__run；自定义 Responses 提供方省略 web__run，因此为 22 个）。

## 附录 B Freehand 规范与上下文编辑协议

#### 逐字系统提示词。

在每个模型和每个基准上，Freehand 使用相同的约 200 词核心运行时系统提示词，不包含任务或模型特定的行为规则（其中 {transcript_path} 解析为会话 transcript，默认 /freehand/transcript.json；{image_part} 指定提供方的原生图像块：OpenAI Responses 的 input_image 部分、Anthropic 的 image 块，或 Chat Completions 的 image_url 部分；交互式网页/桌面会话附加简短的 Markdown 显示说明，在无头运行中省略）：

#### 工具模式与执行语义。

Freehand 暴露单一的函数模式：

- bash(command: string, timeout_s?: integer)：在任务工作目录内通过 bash -lc 执行命令，连同退出码一起返回合并的 stdout/stderr。省略 timeout_s 时，默认超时为 120 秒（来自 config.json）；模型可根据负载指定 1 到 86,400 秒之间的任意时长（例如对长时间科学模拟或全系统构建使用 timeout_s: 1800）。不调用 bash 直接回复会干净地终止控制循环，把控制权交给基准验证器。

#### 可编辑 transcript、多模态检查与状态反馈。

在第 t 轮之后，Freehand 把活跃对话消息数组以提供方原生 API 模式序列化到会话目录（$FREEHAND_SESSION，默认 /freehand）内的 transcript.json。执行第 t+1 轮的 bash 调用后，Freehand 检查 transcript.json 是否被修改：若已修改，就采用编辑后的数组（若格式错误或被 API 拒绝，则自动回退并给出错误反馈），追加当前轮的工具输出和单行状态页脚（[harness] turn <t> | context <c> tokens | total in <i> (cached <k>) out <o> | $<d> | <m> min elapsed），并在第 t+2 轮调度更新后的上下文。由于 transcript.json 携带提供方的原生消息格式，模型完全通过 bash 检查截图或图形：把图像 base64 编码，并将对应的原生图像块插入 transcript.json，之后再通过同一机制移除过时图像。未编辑的前缀自动保留标准的提供方提示词缓存命中，而编辑则是在后续所有轮次中永久降低上下文体积与一次部分缓存重建之间做权衡。

## 附录 C 实验设置、固定版本与记账

#### 固定的 harness 版本与基准 runner。

所有受评测运行都在由 Harbor 0.22.0 或基准原生 runner 管理的隔离 Docker 容器或 QEMU/KVM 虚拟机内执行，在同一基准上各 harness 具有相同的 CPU、内存、磁盘和壁钟限制（表 [4](#A3.T4)）。全部三个前沿模型（gpt-6-astra、claude-opus-5-5 和 gemini-4-carbon）都以 reasoning_effort = high 运行。在 OSWorld 2.1 上，每个 harness 都在同一个 Ubuntu VM 内运行，具有相同的 shell 和显示访问权限（DISPLAY=:0）以及官方状态后评估器；Codex、Claude Code、OpenCode、Pi 和 DeepSeek Harness 在 shell 访问之外还连接 OSWorld 2.1 的官方默认桌面 GUI MCP 服务器，而 Freehand 有意省略所有领域专用 MCP 工具，仅通过其单一 bash 接口操作（与其在全部五个基准上的统一设置一致）。

表 4：各评测的基准、任务数量和固定 harness 版本。

| 基准 | 任务数 | 轮次 | 固定 harness 版本 | 任务集与 runner 说明 |
| --- | --- | --- | --- | --- |
| Terminal-Bench 4 | 63 | 5 | Codex 0.156.1；Claude Code 2.1.299；Gemini CLI 0.66.0；OpenCode 1.19.0；Pi 0.87.1；DeepSeek Harness 0.2.2rc2；mini-swe-agent 2.4.6；Freehand | 全部 63 个经验证任务，覆盖所有受评测 harness 和全部三个前沿模型家族。 |
| TB-Science | 70 | 3 | Codex 0.162.1；Claude Code 2.1.299；OpenCode 1.19.0；Pi 0.87.1/1.5.2；DeepSeek Harness 0.2.2rc2；Freehand | 完整的 70 任务科学计算套件；官方容器验证器。 |
| Agents' Last Exam | 105 | 3 | Codex 0.162.1；Claude Code 2.1.299；OpenCode 1.19.0；Pi 0.87.1/1.5.2；DeepSeek Harness 0.2.2rc2；Freehand | 原生 shell runner；全部 105 个计分任务，覆盖物理、生命、定量和软件科学。 |
| OSWorld 2.1 | 108 | 3 | Codex 0.153.2；Claude Code 2.1.170；OpenCode 1.19.0；Pi 1.5.2；DeepSeek Harness 0.2.2rc2；Freehand | 108 个 Ubuntu 桌面任务，覆盖 LibreOffice、Chrome、OS/系统、GIMP 和 VS Code；官方状态后评估器。 |
| AutomationBench | 600 | 2 | Codex 0.162.1；Claude Code 2.1.299；OpenCode 1.19.0；Pi 1.5.2；DeepSeek Harness 0.2.2rc2；Freehand | 通过 Harbor 0.22.0 的完整 600 任务企业工作流套件。 |

#### 统一成本与归一化净时间记账。

每个试验的成本都通过单一统一的记账流水线按官方标价计算：GPT-6-astra 每 10^6 个未缓存输入 / 缓存读取 / 缓存写入 / 输出 token 分别为 $10.00 / $1.00 / $12.50 / $50.00（包括推理 token）；Claude Opus 5.5 每 10^6 个未缓存输入 / 缓存读取 / 缓存写入 / 输出 token 为 $4.00 / $0.20 / $5.00 / $20.00；Gemini 4 Carbon 每 10^6 个未缓存输入 / 缓存输入 / 输出 token 为 $4.00 / $0.20 / $20.00（包括思考 token）。净智能体时间排除 API 层记录的上游 HTTP 429/5xx 退避等待区间，并进一步在宿主硬件代际、宿主并发和 API 速度漂移上归一化到统一参考尺度，锚定到每个模型的 API 速度中位数（详见附录 [H](#A8)）。

#### 共享 API 限制、分类器回退与运行终止。

在每个模型–基准设置内，所有 harness 都在相同条件下评估，共享相同的 API 端点、容器内存限制、单任务壁钟预算和官方验证器。我们评测中使用的 API 有 32 MB 的 HTTP 请求体限制，以及单请求图像数量限制：GPT-6-astra 为 50 张图像，Claude Opus 5.5 为 100 张。在截图和视觉密集型基准（尤其是 OSWorld 2.1 和 TB-Science）上，仅在 token 数阈值才压缩的仅追加 harness 可能在触发压缩前就撞上这些载荷或图像数量限制，而 Freehand 在执行过程中主动从 transcript.json 修剪过时图像，因此很少遇到这些限制。在 Claude Opus 5.5 上，遵循 Claude Code 按类别特定的分类器回退，Freehand 在显式分类器拒绝（stop_reason = refusal）时回退到 claude-opus-5（生物学或推理提取）或 claude-opus-4-8（网络安全或第二阶段回退），按实际标价计费（每 10^6 个未缓存输入 / 缓存读取 / 缓存写入 / 输出 token 为 $5.00 / $0.50 / $6.25 / $25.00）。在这一统一协议下，因 API 载荷或图像限制、官方单任务容器内存限制（内核 OOM，退出码 137）或单任务超时而提前终止的运行既不过滤也不重跑；任何部分交付物都由官方验证器按原样评分并计入所有报告的均值。为验证我们的结论不依赖 API 载荷/图像限制或分类器拒绝，表 [5](#A3.T5) 报告了一项匹配的任务级敏感性检查，在每个设置内排除任意受评测 harness 因 API 载荷/图像限制或分类器拒绝错误而致命终止的全部任务并集（通过全部 23,955 个计入主表的试验的原始执行日志验证；50 个仅元数据试验的官方异常字段为空）：在剩余相同任务集上，Freehand 相对于第一方 harness 在 10/10 个设置中保持领先（宏平均 +4.3 个百分点）、相对于 OpenCode（+4.8 个百分点）和 DeepSeek Harness（+5.5 个百分点）保持领先，并且平均领先 Pi +2.4 个百分点（8 胜、1 平，OSWorld 2.1 Opus 上 0.6 个百分点的差异在跨轮标准差内）。

表 5：匹配任务级敏感性分析，排除致命的 API 载荷/图像限制和分类器拒绝终止。在每个设置内，我们取*任意* harness 因 API 载荷/图像限制或分类器拒绝错误而终止的所有任务并集，并从*所有* harness 中删除相同的这些任务，报告完整 → 保留的平均得分（%）于相同的保留任务集（N′/N）。粗体标记每个设置中最高的保留得分。在 Terminal-Bench 4 GPT-6-astra 上，mini-swe-agent 从 53.7→53.2。同时排除非致命出现（恢复和分类器回退）后，10 个设置的宏平均几乎相同（Freehand 64.0 对第一方 60.0、OpenCode 59.8、Pi 61.8、DeepSeek Harness 58.5）。

| 基准 | 模型 | 保留数（N′/N） | Freehand | 第一方 | OpenCode | Pi | DeepSeek Harness |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Terminal-Bench 4 | GPT-6-astra | 62 / 63 | 57.1 → 56.5 | 54.6 → 53.9 | 54.3 → 54.8 | 51.1 → 51.9 | 51.1 → 50.3 |
| Terminal-Bench 4 | Claude Opus 5.5 | 60 / 63 | 61.9 → 61.3 | 54.9 → 54.0 | 48.9 → 49.7 | 57.1 → 58.0 | 57.5 → 58.7 |
| TB-Science | GPT-6-astra | 63 / 70 | 63.8 → 66.1 | 58.1 → 61.9 | 61.0 → 65.1 | 62.9 → 66.1 | 52.9 → 56.6 |
| TB-Science | Claude Opus 5.5 | 62 / 70 | 55.2 → 56.5 | 54.3 → 55.9 | 39.5 → 42.5 | 47.1 → 51.1 | 49.5 → 51.6 |
| Agents' Last Exam | GPT-6-astra | 104 / 105 | 67.5 → 68.1 | 63.6 → 64.2 | 63.6 → 64.2 | 66.5 → 67.1 | 60.3 → 60.8 |
| Agents' Last Exam | Claude Opus 5.5 | 101 / 105 | 66.5 → 67.6 | 62.2 → 62.7 | 63.7 → 64.6 | 62.1 → 63.2 | 63.9 → 64.4 |
| OSWorld 2.1 | GPT-6-astra | 90 / 108 | 76.2 → 76.4 | 68.3 → 74.2 | 70.9 → 73.8 | 72.0 → 73.3 | 66.8 → 66.9 |
| OSWorld 2.1 | Claude Opus 5.5 | 86 / 108 | 80.1 → 83.4 | 74.9 → 77.7 | 70.9 → 81.9 | 72.9 → 84.0 | 77.7 → 80.5 |
| AutomationBench | GPT-6-astra | 600 / 600 | 49.5 → 49.5 | 44.8 → 44.8 | 44.5 → 44.5 | 47.8 → 47.8 | 43.8 → 43.8 |
| AutomationBench | Claude Opus 5.5 | 598 / 600 | 54.4 → 54.3 | 47.9 → 47.9 | 51.0 → 51.1 | 53.3 → 53.3 | 50.8 → 50.7 |
| 宏平均（10 个设置） |  |  | 63.2 → 64.0 | 58.4 → 59.7 | 56.8 → 59.2 | 59.3 → 61.6 | 57.4 → 58.4 |

## 附录 D 完整逐轮结果

表 [6](#A4.T6) 报告表 [2](#S4.T2) 汇总的全部 175 个主表评测轮次的逐轮得分和平均 token 量（其余 16 个 Terminal-Bench 4 和 ALE 上的受控消融轮次见表 [7](#A5.T7)，总计 191 个评测轮次）。在 AutomationBench（N=600，2 轮）上，除了表 [2](#S4.T2) 报告的二元整任务通过率（GPT-6-astra 为 49.5% 对 44.8%；Claude Opus 5.5 为 54.4% 对 47.9%），Freehand 在官方连续断言级 partial_credit 指标下同样领先所有基线（Astra 上 82.4% 对 Codex 79.3%、OpenCode 78.9%、Pi 81.3%、DeepSeek Harness 78.2%；Opus 上 86.4% 对 Claude Code 82.9%、OpenCode 84.5%、Pi 86.1%、DeepSeek Harness 84.6%）。

表 6：各评测轮次的逐轮官方得分（%）、成本（$）、归一化净运行时间（分钟；附录 [H](#A8)）和平均输入 token（M）。

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 基准 | 模型 | Harness | 均值 ± 标准差 | 成本 ($) | 时间 (分) | 输入 Token (M) | 逐轮官方得分 |
| TB4 (N=63) | Astra | Codex | 54.6 ± 1.8 | 6.13 ± 0.28 | 19.0 ± 1.1 | 3.32 | 57.1, 55.6, 54.0, 52.4, 54.0 |
|  | Astra | OpenCode | 54.3 ± 4.1 | 5.33 ± 0.59 | 21.2 ± 1.1 | 2.92 | 60.3, 55.6, 52.4, 49.2, 54.0 |
|  | Astra | mini-swe-agent | 53.7 ± 5.5 | 4.33 ± 0.32 | 19.2 ± 1.0 | 1.79 | 57.1, 50.8, 60.3, 54.0, 46.0 |
|  | Astra | Pi | 51.1 ± 2.8 | 4.06 ± 0.22 | 19.6 ± 0.9 | 1.97 | 49.2, 49.2, 52.4, 49.2, 55.6 |
|  | Astra | DeepSeek Harness | 51.1 ± 3.6 | 16.91 ± 1.31 | 33.2 ± 1.7 | 10.02 | 52.4, 52.4, 49.2, 46.0, 55.6 |
|  | Astra | Freehand | 57.1 ± 3.0 | 3.34 ± 0.09 | 18.7 ± 0.9 | 0.99 | 57.1, 54.0, 57.1, 55.6, 61.9 |
|  | Opus 5.5 | Claude Code | 54.9 ± 2.7 | 4.91 ± 0.44 | 43.7 ± 2.8 | 8.63 | 52.4, 55.6, 58.7, 55.6, 52.4 |
|  | Opus 5.5 | OpenCode | 48.9 ± 7.2 | 4.38 ± 0.52 | 43.2 ± 5.1 | 7.97 | 55.6, 41.3, 50.8, 41.3, 55.6 |
|  | Opus 5.5 | Pi | 57.1 ± 5.8 | 5.23 ± 0.30 | 47.2 ± 3.7 | 8.12 | 52.4, 63.5, 63.5, 54.0, 52.4 |
|  | Opus 5.5 | DeepSeek Harness | 57.5 ± 4.4 | 4.10 ± 0.11 | 35.3 ± 1.8 | 6.20 | 61.9, 58.7, 60.3, 50.8, 55.6 |
|  | Opus 5.5 | Freehand | 61.9 ± 1.6 | 3.38 ± 0.19 | 39.4 ± 3.3 | 4.59 | 63.5, 63.5, 60.3, 60.3, 61.9 |
|  | Gemini 4 | Gemini CLI | 49.5 ± 4.0 | 13.72 ± 1.79 | 108.1 ± 12.7 | 6.94 | 46.0, 49.2, 50.8, 55.6, 46.0 |
|  | Carbon | Freehand | 57.1 ± 4.0 | 8.76 ± 0.94 | 107.9 ± 13.0 | 3.89 | 55.6, 58.7, 60.3, 60.3, 50.8 |
| TB-Science | Astra | Codex | 58.1 ± 5.8 | 12.99 ± 1.54 | 35.3 ± 3.4 | 7.58 | 61.4, 51.4, 61.4 |
| (N=70) | Astra | OpenCode | 61.0 ± 1.6 | 9.96 ± 0.87 | 47.7 ± 1.6 | 5.50 | 60.0, 60.0, 62.9 |
|  | Astra | Pi | 62.9 ± 2.5 | 9.31 ± 1.86 | 47.3 ± 4.0 | 5.18 | 61.4, 61.4, 65.7 |
|  | Astra | DeepSeek Harness | 52.9 ± 3.8 | 59.71 ± 10.58 | 68.2 ± 6.1 | 32.53 | 51.4, 57.1, 50.0 |
|  | Astra | Freehand | 63.8 ± 2.2 | 8.54 ± 1.43 | 58.8 ± 7.5 | 2.13 | 65.7, 64.3, 61.4 |
|  | Opus 5.5 | Claude Code | 54.3 ± 1.4 | 12.86 ± 0.52 | 132.9 ± 6.8 | 21.09 | 52.9, 54.3, 55.7 |
|  | Opus 5.5 | OpenCode | 39.5 ± 0.8 | 9.45 ± 0.71 | 115.4 ± 12.2 | 13.07 | 40.0, 40.0, 38.6 |
|  | Opus 5.5 | Pi | 47.1 ± 1.4 | 11.02 ± 1.13 | 163.9 ± 4.7 | 12.22 | 48.6, 45.7, 47.1 |
|  | Opus 5.5 | DeepSeek Harness | 49.5 ± 1.6 | 12.23 ± 0.69 | 110.4 ± 6.2 | 15.91 | 48.6, 51.4, 48.6 |
|  | Opus 5.5 | Freehand | 55.2 ± 3.0 | 8.16 ± 0.71 | 129.7 ± 4.8 | 8.92 | 58.6, 54.3, 52.9 |
| ALE (N=105) | Astra | Codex | 63.6 ± 1.9 | 4.64 ± 0.12 | 13.4 ± 0.3 | 2.70 | 65.6, 62.0, 63.1 |
|  | Astra | OpenCode | 63.6 ± 0.3 | 3.73 ± 0.16 | 17.9 ± 0.6 | 1.91 | 63.7, 63.8, 63.3 |
|  | Astra | Pi | 66.5 ± 1.5 | 2.76 ± 0.23 | 14.8 ± 0.5 | 1.30 | 65.1, 66.3, 68.1 |
|  | Astra | DeepSeek Harness | 60.3 ± 0.8 | 8.23 ± 0.07 | 17.7 ± 1.4 | 4.46 | 61.2, 59.6, 60.0 |
|  | Astra | Freehand | 67.5 ± 0.4 | 2.06 ± 0.18 | 14.4 ± 1.4 | 0.59 | 67.0, 67.7, 67.7 |
|  | Opus 5.5 | Claude Code | 62.2 ± 0.8 | 2.29 ± 0.12 | 31.2 ± 1.2 | 1.97 | 61.3, 62.5, 62.9 |
|  | Opus 5.5 | OpenCode | 63.7 ± 1.9 | 1.61 ± 0.22 | 28.0 ± 1.9 | 1.99 | 65.3, 64.4, 61.6 |
|  | Opus 5.5 | Pi | 62.1 ± 0.7 | 1.46 ± 0.10 | 27.1 ± 0.8 | 1.56 | 62.2, 62.7, 61.3 |
|  | Opus 5.5 | DeepSeek Harness | 63.9 ± 0.7 | 2.26 ± 0.37 | 28.5 ± 2.3 | 2.00 | 64.5, 63.8, 63.2 |
|  | Opus 5.5 | Freehand | 66.5 ± 1.3 | 1.20 ± 0.17 | 25.7 ± 0.3 | 0.94 | 67.9, 66.1, 65.4 |
| OSWorld 2.1 | Astra | Codex | 68.3 ± 3.8 | 15.33 ± 0.11 | 23.2 ± 1.1 | 12.51 | 66.0, 72.7, 66.1 |
| (N=108) | Astra | OpenCode | 70.9 ± 0.3 | 12.34 ± 0.51 | 25.3 ± 1.4 | 9.71 | 70.5, 71.2, 70.8 |
|  | Astra | Pi | 72.0 ± 1.7 | 8.48 ± 0.72 | 20.1 ± 1.8 | 6.29 | 70.2, 72.2, 73.5 |
|  | Astra | DeepSeek Harness | 66.8 ± 2.2 | 20.88 ± 0.78 | 27.4 ± 0.6 | 13.16 | 64.3, 68.3, 67.9 |
|  | Astra | Freehand | 76.2 ± 1.5 | 4.51 ± 0.45 | 12.0 ± 0.7 | 1.12 | 77.9, 75.8, 75.0 |
|  | Opus 5.5 | Claude Code | 74.9 ± 3.5 | 4.47 ± 0.93 | 28.2 ± 16.9 | 8.73 | 76.9, 76.8, 70.9 |
|  | Opus 5.5 | OpenCode | 70.9 ± 0.8 | 2.72 ± 0.15 | 17.2 ± 0.4 | 7.16 | 70.1, 71.7, 70.9 |
|  | Opus 5.5 | Pi | 72.9 ± 2.1 | 2.77 ± 0.36 | 21.7 ± 8.3 | 6.92 | 73.8, 70.5, 74.4 |
|  | Opus 5.5 | DeepSeek Harness | 77.7 ± 1.7 | 7.42 ± 3.16 | 26.0 ± 12.0 | 10.19 | 76.0, 79.3, 77.8 |
|  | Opus 5.5 | Freehand | 80.1 ± 2.1 | 2.09 ± 0.19 | 15.5 ± 0.9 | 2.51 | 77.7, 80.8, 81.7 |
| AutoBench | Astra | Codex | 44.8 ± 1.8 | 0.89 ± 0.10 | 2.2 ± 0.1 | 0.37 | 43.5, 46.0 |
| (N=600) | Astra | OpenCode | 44.5 ± 0.9 | 0.90 ± 0.01 | 2.6 ± 0.1 | 0.33 | 43.8, 45.2 |
|  | Astra | Pi | 47.8 ± 1.4 | 0.64 ± 0.00 | 2.0 ± 0.0 | 0.19 | 48.8, 46.8 |
|  | Astra | DeepSeek Harness | 43.8 ± 0.2 | 1.08 ± 0.01 | 3.6 ± 0.2 | 0.39 | 43.7, 44.0 |
|  | Astra | Freehand | 49.5 ± 0.2 | 0.61 ± 0.01 | 2.0 ± 0.1 | 0.18 | 49.3, 49.7 |
|  | Opus 5.5 | Claude Code | 47.9 ± 0.8 | 0.27 ± 0.00 | 1.0 ± 0.0 | 0.36 | 48.5, 47.3 |
|  | Opus 5.5 | OpenCode | 51.0 ± 0.2 | 0.22 ± 0.00 | 1.1 ± 0.0 | 0.26 | 50.8, 51.2 |
|  | Opus 5.5 | Pi | 53.3 ± 1.6 | 0.20 ± 0.00 | 0.9 ± 0.0 | 0.16 | 54.5, 52.2 |
|  | Opus 5.5 | DeepSeek Harness | 50.8 ± 1.3 | 0.24 ± 0.00 | 1.3 ± 0.0 | 0.26 | 49.8, 51.7 |
|  | Opus 5.5 | Freehand | 54.4 ± 0.6 | 0.19 ± 0.00 | 0.9 ± 0.0 | 0.12 | 54.0, 54.8 |

## 附录 E 受控消融与较低档规模对比

#### 受控消融分支的实现。

为消除容器 runner 或 API 客户端的混杂差异，Terminal-Bench 4 和 Agents' Last Exam 上的两个受控消融分支都直接修改 Freehand：

- Freehand（无自我管理）（无上下文自我管理；90% 固定压缩）：从提示词中移除可编辑 transcript.json 段落和状态页脚（留下 80 词的非规定性提示词加 bash，另加一个最小 view_image 辅助工具，仅用于在 transcript.json 编辑被禁用后保留多模态检查），并启用 Codex 风格的自动 LLM 总结：每当上下文长度达到模型上下文窗口的 90% 时触发。
- Freehand（+Codex 提示词+工具）（Codex 提示词 + 专用工具集，配合 Freehand 上下文自我管理）：保留 Freehand 的 Python 执行循环和 transcript.json 上下文自我管理（无阈值自动压缩），同时把最小提示词和 bash 模式替换为 Codex 完整的 GPT-6 系统提示词（「何时向用户请求权限」「自主性与持久性」「与用户协作」、commentary/final 通道和工具指南）以及 Codex 的 22 项自定义提供方工具集（apply_patch、有状态 PTY exec_command/write_stdin、目标跟踪、view_image，以及由子 Freehand 工作者支撑、成本汇总到父级的 collaboration.* 子智能体）。

表 7：Terminal-Bench 4 和 Agents' Last Exam（GPT-6-astra）上的受控因子消融。运行时间报告归一化净智能体时间（附录 [H](#A8)）。

|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- |
| 基准 | 变体 | 得分 (%) | 成本 ($) | 时间 (分) | 输入 Token (M) | 逐轮官方得分 |
| TB4 (N=63, 5 轮) | Freehand | 57.1 ± 3.0 | 3.34 ± 0.09 | 18.7 ± 0.9 | 0.99 | 57.1, 54.0, 57.1, 55.6, 61.9 |
|  | Freehand（无自我管理） | 56.8 ± 2.1 | 3.52 ± 0.37 | 21.1 ± 2.1 | 1.40 | 54.0, 58.7, 55.6, 57.1, 58.7 |
|  | Freehand（+Codex 提示词+工具） | 54.6 ± 2.9 | 5.07 ± 0.25 | 18.3 ± 1.1 | 2.11 | 55.6, 54.0, 54.0, 58.7, 50.8 |
|  | mini-swe-agent | 53.7 ± 5.5 | 4.33 ± 0.32 | 19.2 ± 1.0 | 1.79 | 57.1, 50.8, 60.3, 54.0, 46.0 |
|  | Codex | 54.6 ± 1.8 | 6.13 ± 0.28 | 19.0 ± 1.1 | 3.32 | 57.1, 55.6, 54.0, 52.4, 54.0 |
| ALE (N=105, 3 轮) | Freehand | 67.5 ± 0.4 | 2.06 ± 0.18 | 14.4 ± 1.4 | 0.59 | 67.0, 67.7, 67.7 |
|  | Freehand（无自我管理） | 67.7 ± 1.0 | 2.43 ± 0.25 | 14.8 ± 1.4 | 0.92 | 68.1, 66.6, 68.5 |
|  | Freehand（+Codex 提示词+工具） | 63.7 ± 1.0 | 3.44 ± 0.17 | 13.8 ± 0.6 | 1.46 | 63.6, 62.7, 64.7 |
|  | Codex | 63.6 ± 1.9 | 4.64 ± 0.12 | 13.4 ± 0.3 | 2.70 | 65.6, 62.0, 63.1 |

#### Terminal-Bench 4 上的较低档模型。

表 [8](#A5.T8) 给出图 [5](#S5.F5) 背后的完整指标。在全部三个较低档模型上，第一方 harness 得分更高。在成本方面，Freehand 在 GPT-6 Sol 上比 Codex 便宜 58%（$1.02 对 $2.42），在 Claude Sonnet 5.5 上比 Claude Code 便宜 22%（$1.32 对 $1.70）；在自托管的 DeepSeek V4.1 Flash（无公开 API 标价）上，Freehand 运行时间相当（191.9 对 192.2 分钟），同时把累计输入 token 减少 25%（18.46M 对 24.72M）。

表 8：Terminal-Bench 4 上的较低档模型（63 个任务，5 轮）。平均 ± 标准差得分、单任务成本、归一化净运行时间（附录 [H](#A8)）、平均输入 token 以及逐轮官方得分（GPT-6 Sol 和 Claude Sonnet 5.5 使用高推理强度；DeepSeek V4.1 Flash 运行在自托管部署上，使用 DeepSeek Harness 0.2.2rc2，因此省略 API 成本并报告配对的 5 轮平均运行时间）。这 30 个较低档轮次与 191 个前沿评测轮次分开评估。

| 模型 | Harness | 得分 (%) | 成本 ($) | 时间 (分) | 输入 Token (M) | 逐轮官方得分 |
| --- | --- | --- | --- | --- | --- | --- |
| GPT-6 Sol | Codex | 34.9 ± 1.9 | 2.42 ± 0.54 | 19.3 ± 2.9 | 8.55 | 33.3, 38.1, 33.3, 34.9, 34.9 |
|  | Freehand | 29.2 ± 5.2 | 1.02 ± 0.05 | 16.3 ± 1.7 | 2.30 | 30.2, 33.3, 33.3, 28.6, 20.6 |
| Claude Sonnet 5.5 | Claude Code | 41.6 ± 6.3 | 1.70 ± 0.14 | 27.4 ± 2.8 | 7.05 | 36.5, 47.6, 49.2, 38.1, 36.5 |
|  | Freehand | 34.9 ± 3.2 | 1.32 ± 0.18 | 26.2 ± 3.1 | 4.46 | 38.1, 38.1, 31.7, 34.9, 31.7 |
| DeepSeek V4.1 Flash | DeepSeek Harness | 28.9 ± 7.3 | — | 192.2 | 24.72 | 17.5, 36.5, 33.3, 27.0, 30.2 |
|  | Freehand | 23.8 ± 6.3 | — | 191.9 | 18.46 | 22.2, 15.9, 30.2, 30.2, 20.6 |

## 附录 F 扩展轨迹统计与案例研究摘要

#### 跨领域的上下文编辑激活情况。

表 [9](#A6.T9) 详述 GPT-6-astra 和 Claude Opus 5.5 在全部五个基准上如何使用 transcript.json 编辑。在短时程（AutomationBench，约 14 轮）中，轨迹保持紧凑，两个模型在 97.8–99.8% 的任务上不改动 transcript。随着轨迹在 Terminal-Bench Science 上延长到 63–110 轮，模型在 59–64% 的回合中主动编辑，把编辑集中在完成子实验或构建验证之后，从而用简洁的发现替换庞大的标准输出日志。在 GUI 的 OSWorld 2.1（约 60 轮）上，编辑比例升至 78–92%（每个被编辑任务 28–30 次编辑），因为模型使用同一个 transcript.json 接口既附加裁剪后的截图做视觉检查，又修剪过时图像。

表 9：Freehand 在全部五个基准上的上下文自我管理统计（每个设置在一个完整评测轮次上度量）。在 OSWorld 2.1 上，transcript.json 编辑既包括附加裁剪后的截图做视觉检查，也包括修剪过时图像。

|  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- |
| 基准 | 模型 | 任务数 (N) | 平均轮次 | 被编辑任务占比 | 编辑次数（全部） | 编辑次数（若被编辑） |
| AutomationBench | GPT-6-astra / Opus 5.5 | 600 / 600 | 15.9 / 10.6 | 0.2% / 2.2% | <0.01 / 0.02 | 1.00 / 1.00 |
| Agents' Last Exam | Claude Opus 5.5 | 105 | 20.7 | 6.7% | 0.47 | 7.00 |
| Agents' Last Exam | GPT-6-astra | 105 | 19.9 | 23.8% | 0.54 | 2.28 |
| Terminal-Bench 4 | Claude Opus 5.5 | 63 | 54.0 | 28.6% | 0.37 | 1.28 |
| Terminal-Bench 4 | GPT-6-astra | 63 | 30.1 | 39.7% | 0.97 | 2.44 |
| TB-Science | Claude Opus 5.5 | 70 | 110.4 | 58.6% | 8.16 | 13.93 |
| TB-Science | GPT-6-astra | 70 | 62.9 | 64.3% | 5.03 | 7.82 |
| OSWorld 2.1 (GUI) | Claude Opus 5.5 | 108 | 60.3 | 77.8% | 22.97 | 29.54 |
| OSWorld 2.1 (GUI) | GPT-6-astra | 108 | 59.2 | 91.7% | 25.49 | 27.81 |

#### 定性失效机制摘要。

在第 [5.4](#S5.SS4) 节的三个代表性案例研究中，配对轨迹审计指向一个共同模式：

1. 工具可供性把模型锚定在受限的动作和观察空间中（OSWorld 2.1 任务 029、038、065；ALE sec_10k_financial_parsing）：挂载 20 多个专用桌面 GUI 工具会引导模型即使在终端访问可用时也在数百张全屏截图上做像素坐标点击，而 bash 鼓励程序化浏览器检查或批量 pyautogui 脚本配合裁剪后的感兴趣区域视觉检查（把成本降到低至 1/48，同时把数百轮的失败变成 1.00 的通过）。同样，OpenCode 的 read 工具在 sec_10k_financial_parsing 上把整份 78 页 PDF 附入上下文（9.09M 输入 token，$13.09），而 Freehand 通过 pdftotext 转换全部 100 份文件，并用 grep/sed 检查目标片段（1.16M token，$2.66）；在 Terminal-Bench 4 html-js-filter 上，专用的 Write/Edit 工具同样把 Claude Code 锚定在围绕 BeautifulSoup 的 84 轮行补丁中（0/5 通过），而 Freehand 使用保留字节的 HTML5 状态机（5/5 通过）。
2. 归还控制权 vs. 单纯简单（Terminal-Bench 4 和 TB-Science）：没有交还控制权的极简主义会适得其反：mini-swe-agent 硬编码的 30 秒 bash 超时打断 63 个 TB4 任务中的 38 个（60%），并把 ctr-optimization 上的 5 轮平均成本抬高到 Freehand 的 10×（$42.60 对 $4.27；35.6M 对 1.25M 输入 token；峰值 $71.45），其六步任务模板则在 kv-live-surgery 上诱发在完整验证之前的提前终止或修复后回退（2/5 对 Freehand 5/5）。过早返回的交互式终端（Codex write_stdin）和固定的 120 秒截断（Claude Code）在 ctr-optimization（$59.49）和 ambient-rna-correction（代表性运行中得 0.00，3 轮中仅 1/3 通过，平均成本 $7.99 和 $12.16，而 Freehand 3/3 通过，成本 $4.82 和 $8.06）上触发类似的轮询爆炸。
3. 厚重的 harness 提示词改变拒绝边界和用户依赖（ALE zdock、ff5_public_reconstruction）：冗长的第一方提示词在常规良性结构生物学任务上诱发确定性的第 1 轮假阳性拒绝（zdock：原生 Codex 0/3 通过，Freehand 3/3 通过；Freehand（+Codex 提示词）中 10/10 次第 1 轮拒绝，而未修改 Freehand 10/10 通过得到证实），并在论文 URL 返回 HTTP 403 时灌输对用户的过度依赖，尽管所有所需数据都公开可得（ff5_public_reconstruction：Codex 0/3 停下，Freehand 3/3 从主要公开文件自主重建）。

## 附录 G 统计显著性分析

第 [4](#S4) 节中的每个汇总指标都是每个基准 2–5 个独立轮次的平均，因此仅凭跨轮标准差无法区分真实的 harness 差异与任务难度变化和运行间随机性。本附录对表 [2](#S4.T2) 中全部 42 个 Freehand 对基线的比较（覆盖全部 175 个主表评测轮次，包括全部 10 个 DeepSeek Harness 前沿设置）、表 [7](#A5.T7) 中所有受控消融（16 轮），以及表 [8](#A5.T8) 中较低档和*从拐杖到牢笼*的能力反转比较，提供完整的任务级统计分析。没有任何轮次被增加、删除或重新评分；每项检验都直接在主表背后相同的经验证逐任务记录上运行。

### 统计方法学

#### 分析单元与任务级配对。

在每个模型–基准设置内，每个 harness 都在完全相同的任务集上评估（Terminal-Bench 4、TB-Science、Agents' Last Exam、OSWorld 2.1 和 AutomationBench 上分别有 N=63、70、105、108 和 600 个任务）。我们把任务——而不是单个任务×轮次试验——作为独立统计单元。把 N×K 次重复试验池化为独立观察会严重夸大有效样本量并产生反保守的 p 值，因为同一任务上的重复运行共享任务难度。反过来，按任务配对消除了掩盖轮级汇总的主要任务间方差。由于轮次是每个 harness 的独立重复而不是配对种子，轮次在各 harness 之间*不*配对。

#### 效应量与分层置信区间。

令 y^F_ir 和 y^B_ir 表示 Freehand（F）和基线（B）在第 r 轮中对任务 i∈{1,…,N} 的官方得分（百分点，pp）、单任务成本（$）或净运行时间（分钟）。令 ȳ^F_i 和 ȳ^B_i 为任务内轮次平均值，d_i=ȳ^F_i−ȳ^B_i 为配对的任务级差异，则总均值差 Δ=(1/N)∑_{i=1}^N d_i 与表 [2](#S4.T2) 中的均值差完全一致。对于强烈右偏的单任务成本，我们还报告平均成本比 R=c̄^F/c̄^B（R<1 表示 Freehand 更便宜）。为了同时捕捉有限任务抽样不确定性和 LLM 运行间随机性，我们通过两层（分层）配对聚类 bootstrap（B=20,000 次重复；固定种子 20261201）计算 95% 百分位置信区间：每次重复（i）对 N 个任务进行有放回重采样，两个 harness 共享同一抽样；（ii）在每个抽中的任务内，对每个 harness 的轮次独立进行有放回重采样。

#### 假设检验、多重性控制与稳健性检查。

主要双侧 p 值来自对 d_i 的任务级配对符号翻转置换检验，随机分配 50,000 个符号，p=(1+#{|d̄^(b)|≥|d̄_obs|})/(50,000+1)。在零假设（两个 harness 在每个任务上可交换）下，该检验无分布假设，并在一个统一框架内容纳二元得分（Terminal-Bench 4、TB-Science、AutomationBench）、连续部分得分（Agents' Last Exam、OSWorld 2.1）以及重尾成本和运行时间。为了在 α=0.05 下控制族错误率（FWER），我们在两个透明粒度上应用 Holm–Bonferroni 校正：（i）跨表 [2](#S4.T2) 中全部 42 个 Freehand 对基线比较（p_Holm，对得分和成本分别计算），以及（ii）跨 11 个第一方比较的主要族（p_Holm,11）。作为基于秩和参数化的敏感性检查，我们还计算双侧 Wilcoxon 符号秩检验（p_Wilc）——对于验证重尾成本降低是在任务间普遍成立而非由孤立异常值驱动至关重要——以及配对 t 检验（p_t）。

#### 分层跨基准汇总与敏感性。

第 [4.2](#S4.SS2) 节中的多设置主张通过同一流程的分层版本进行检验：置换符号在每个设置内独立翻转并合成为跨设置检验统计量，两层 bootstrap 重复按设置独立抽取再合并。我们同时报告宏平均汇总（每个设置等权，与第 [4.2](#S4.SS2) 节的 +5.1 个百分点和 45% 平均单任务成本降低一致）和微平均汇总（按任务数 N 加权，给较大套件更高权重）。对于成本，我们同时报告汇总平均单任务成本的降低（1−c̄^F_agg/c̄^B_agg，与第 [4.2](#S4.SS2) 节一致）和逐设置百分比降低的等权平均（(1/S)∑_s(1−R_s)）。我们进一步执行逐一排除基准的敏感性分析，依次去掉每个基准，并对胜出计数做精确双侧二项符号检验。

#### 等价性与能力反转交互检验。

由于未能拒绝零差异并不证明相等，在第 [5.2](#S5.SS2) 节指出移除上下文自我管理后准确率不变之处，我们报告与两个单侧检验（TOST）对应的 90% bootstrap 区间，在 α=0.05 下针对 ±3 个百分点的等价边界（与 Freehand 的跨轮标准差相当）。为了直接检验核心的*从拐杖到牢笼*反转——而不是非正式地比较各档的显著性——我们在相同的 63 个 Terminal-Bench 4 任务上计算配对的差分中的差分（DiD）交互：

|  |  |  |
| --- | --- | --- |
|  | δ_i=(s̄^FH_{frontier,i}−s̄^FP_{frontier,i})−(s̄^FH_{lower,i}−s̄^FP_{lower,i}), |  |

并通过任务级符号翻转置换、两层聚类 bootstrap、配对 t 检验和 Wilcoxon 符号秩检验来检验 H0:E[δ_i]=0。

#### 关于基线成本记录的记账说明。

所有 Freehand 试验都有完整的 token 和成本日志，而一部分基线试验（尤其是 Terminal-Bench 4 上的 Gemini CLI，以及 ALE 上每轮 6–10 个 Codex/Claude Code 试验）的 harness 报告用量不完整，代表真实成本的下界。由于遗漏的基线 token 只会低报基线成本，所有报告的有利于 Freehand 的成本降低检验相对于这一局限都是保守的。

### 跨基准汇总显著性与稳健性

表 [10](#A7.T10) 汇总了所有前沿设置的分层跨基准检验。相对于全部 11 个设置上的第一方 harness，Freehand 带来 +5.1 个百分点的宏平均增益（95% CI [+3.3, +7.0] 个百分点，p<0.001；微平均 +5.4 个百分点，p<0.001），同时将汇总平均单任务成本降低 45.4%（95% CI [36.1%, 52.0%]，p<0.001；逐设置降低的等权平均为 42.9%，[36.5%, 46.6%]）。Freehand 在得分和成本两方面于 11/11 个设置中均优于第一方 harness（精确双侧二项符号检验，p=0.00098<0.001）。在 10 个 GPT-6-astra 和 Claude Opus 5.5 设置中，Freehand 相对于每个第三方 harness 同样取得高度显著的得分增益和成本降低：相对 OpenCode 为 +6.4 个百分点、平均成本低 32.7%（p<0.001）；相对 Pi 为 +3.9 个百分点、平均成本低 25.9% 且归一化运行时间短 13.0%（p<0.001）；相对 DeepSeek Harness 为 +5.8 个百分点、平均成本低 74.4% 且归一化运行时间短 9.8%（得分和成本 p<0.001，运行时间 p=0.010；逐设置成本降低的等权平均为 55.4%，[51.0%, 57.8%]）。

最严格地，即使把 11 个设置各自对抗性地匹配到在该设置中得分最高的那个基线（Codex、DeepSeek Harness、Gemini CLI、Pi、Claude Code、Pi、DeepSeek Harness、Pi、DeepSeek Harness、Pi 和 Pi），Freehand 仍保持统计显著的 +2.7 个百分点领先（95% CI [+0.9, +4.5] 个百分点，p<0.001；微平均 +1.9 个百分点，p<0.001），同时平均成本降低 36.9%（p<0.001），归一化运行时间更快（宏平均 −0.9 分钟）。表 [11](#A7.T11) 通过逐一排除基准的分析进一步确认，去掉任何一个完整基准后，宏得分优势仍在 +4.80 到 +5.52 个百分点之间，平均成本降低仍在 38.3% 到 50.4% 之间（均 p<0.001），排除了单一基准主导。

表 10：前沿汇总主张的分层跨基准显著性检验。宏 Δ 对每个设置等权（与第 [4.2](#S4.SS2) 节一致）；微 Δ 按任务数 N 对设置加权。成本 red. 表示汇总平均单任务成本的降低 1−c̄^F_agg/c̄^B_agg（逐设置 1−R 的等权平均分别为 42.9%、43.6%、29.4%、21.5%、55.4% 和 31.5%，均 p<0.001）。CI 来自分层两层配对聚类 bootstrap（20,000 次重复）；双侧 p 值来自分层任务级符号翻转置换（50,000 次重复）。宏 Δt 使用归一化运行时间（附录 [H](#A8)）。∗ 对抗性地选择每个设置中得分最高的基线。‡ 包括单元级对齐的 OSWorld 2.1 DeepSeek Harness 平均值。

| Freehand 对 | 设置数 | 宏 Δ（pp） | 95% CI | p | 微 Δ（pp） | 成本降低 | 95% CI | p_cost | 宏 Δt（pp） |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 第一方 harness | 11 | +5.1 | [+3.3, +7.0] | <0.001 | +5.4 (<0.001) | 45.4% | [36.1%, 52.0%] | <0.001 | −1.2 (0.380) |
| 第一方（Astra 和 Opus） | 10 | +4.9 | [+3.0, +6.8] | <0.001 | +5.3 (<0.001) | 47.4% | [36.3%, 55.0%] | <0.001 | −1.3 (0.299) |
| OpenCode | 10 | +6.4 | [+4.5, +8.3] | <0.001 | +5.1 (<0.001) | 32.7% | [19.8%, 41.5%] | <0.001 | −0.3 (0.839) |
| Pi | 10 | +3.9 | [+2.1, +5.8] | <0.001 | +2.5 (<0.001) | 25.9% | [13.1%, 34.4%] | <0.001 | −4.8 (<0.001) |
| DeepSeek Harness | 10 | +5.8 | [+3.7, +7.9] | <0.001 | +5.1 (<0.001) | 74.4% | [69.3%, 78.4%] | <0.001 | −3.5 (0.010) |
| 每个设置最强基线∗ | 11 | +2.7 | [+0.9, +4.5] | <0.001 | +1.9 (<0.001) | 36.9% | [26.4%, 45.5%] | <0.001 | −0.9‡ |

表 11：Freehand 对第一方 harness 的逐一排除基准敏感性（对其余设置宏平均）。无论排除哪个基准，准确率增益（+4.80 到 +5.52 个百分点）和成本降低（平均成本 38.3%–50.4%；平均逐设置 38.7%–45.6%）都保持高度显著（p<0.001）。

| 敏感性子集 | 设置数 | 宏 Δ（pp） | 95% CI | p | 平均成本降低 | 95% CI | 平均逐设置降低 | p_cost |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 排除 Terminal-Bench 4 | 8 | +4.91 | [+2.93, +6.90] | <0.001 | 49.1% | [35.8%, 57.8%] | 44.9% | <0.001 |
| 排除 TB-Science | 9 | +5.52 | [+3.74, +7.37] | <0.001 | 50.4% | [45.0%, 55.1%] | 44.6% | <0.001 |
| 排除 Agents' Last Exam | 9 | +5.36 | [+3.15, +7.57] | <0.001 | 44.7% | [34.5%, 51.9%] | 41.0% | <0.001 |
| 排除 OSWorld 2.1 | 9 | +4.80 | [+2.63, +6.95] | <0.001 | 38.3% | [26.1%, 46.6%] | 38.7% | <0.001 |
| 排除 AutomationBench | 9 | +5.02 | [+2.78, +7.29] | <0.001 | 45.6% | [36.2%, 52.3%] | 45.6% | <0.001 |

### 完整的逐设置成对比较

表 [12](#A7.T12) 报告表 [2](#S4.T2) 中全部 42 个 Freehand 对基线比较的任务级配对检验。Freehand 在 42/42 个比较中取得更高的平均得分（+1.0 到 +15.7 个百分点），并在 42/42 个比较中取得更低的平均成本（R=0.14 到 0.95）。

#### 得分显著性随任务集大小可预测地缩放。

在整个 42 个比较的族中，25/42 个比较达到未校正 p<0.05，18/42 个的两层 bootstrap 95% CI 严格排除零，9/42 个在严格的 42 检验 Holm–Bonferroni 校正下存活（Wilcoxon 符号秩加 42 检验 Holm 下为 10/42）。在 11 个第一方比较的主要族内，7/11 达到未校正 p<0.05，4/11 在 11 检验 Holm 校正下存活（OSWorld 2.1 Astra p_Holm,11=0.010、Opus 0.026；AutomationBench Astra 0.001、Opus <0.001；ALE Opus 为 0.052）。统计功效与任务数量紧密相关：得分 95% CI 的平均半宽从 TB-Science（N=70）的 9.1 个百分点和 Terminal-Bench 4（N=63）的 7.3 个百分点缩小到 OSWorld 2.1（N=108）的 5.1 个百分点、ALE（N=105）的 3.9 个百分点和 AutomationBench（N=600）的 2.5 个百分点。因此，在三个较大的基准（N≥105）上，Freehand 相对于厚重第一方和开源 harness（Codex、Claude Code、OpenCode、DeepSeek Harness）的得分领先几乎在每个设置中都单独显著，而在 3–5 轮上的 63–70 个二元任务缺乏单独分辨 2–6 个百分点差异的功效。

#### DeepSeek Harness 成对结果。

在其 10 个前沿设置中，Freehand 在全部 10/10 中得分高于 DeepSeek Harness（+2.4 到 +11.0 个百分点），其中 6/10 在 p<0.05 下单独显著——Terminal-Bench 4 Astra（+6.0 个百分点，p=0.042）、TB-Science Astra（+11.0 个百分点，p=0.034）、ALE Astra（+7.2 个百分点，p<0.001，p_Holm=0.004）、OSWorld 2.1 Astra（+9.4 个百分点，p=0.003）、AutomationBench Astra（+5.7 个百分点，p<0.001，p_Holm<0.001）和 AutomationBench Opus（+3.7 个百分点，p=0.002）。相对于 DeepSeek Harness 的成本节省在每个设置中都是决定性的：全部 10/10 达到 p_cost≤0.011（9/10 在完整 42 检验 Holm 下存活，p_Holm≤0.005，10/10 通过 Wilcoxon，p_Wilc≤0.0007），在四个长时程 GPT-6-astra 基准上把单任务成本降低 75%–86%（R=0.14–0.25），在 OSWorld 2.1 Opus 上降低 72%（R=0.28）。

#### 广泛的成本节省与运行时间概况。

成本降低在整张表中压倒性地显著：38/42 个比较达到未校正 p_cost<0.05，33/42 在平均差上的完整 42 检验 Holm 校正下存活（包括 10/11 个第一方比较）。由于少数超长科学任务抬高了 TB-Science GPT-6-astra 的平均成本方差（其中置换均值检验相对 Codex 得到 p_cost=0.197），基于秩的 Wilcoxon 符号秩检验提供了必要的检查：42 个比较中有 41 个在 Wilcoxon 下通过完整 42 检验 Holm 校正（全部 11/11 个第一方比较中 p_Wilc<0.0001），证实 Freehand 在绝大多数单个任务上降低成本，而不仅仅是在异常值上。归一化运行时间平均而言 Freehand 最快（10 个 Astra/Opus 设置平均 31.7 分钟，比 Pi 快 13.0%，p<0.001，比 DeepSeek Harness 快 9.8%），在 OSWorld 2.1、Terminal-Bench 4、ALE 和 AutomationBench 上有大幅加速，而在 TB-Science GPT-6-astra 上比 Codex 运行更久（+23.5 分钟，p<0.001），在那里 Codex 经常以更低通过率更早终止。

表 12：表 [2](#S4.T2) 中全部 42 个 Freehand 对基线比较的完整任务级配对显著性检验。† 第一方 harness。Δ：Freehand 减基线得分（pp）；95% CI 通过两层聚类 bootstrap（20,000 次重复）；p：双侧配对符号翻转置换（50,000 次重复）；p_Holm：在所有 42 个得分比较上做 Holm–Bonferroni 校正（粗体表示 p_Holm<0.05）。W/T/L：Freehand 轮次平均得分更高/相等/更低的任务数。成本 R=c̄^F/c̄^B（<1：Freehand 更便宜；粗体表示在所有 42 个成本检验上 Holm 校正后 p_cost<0.05）；p_cost/p_Wilc 报告任务成本差异上的符号翻转置换和 Wilcoxon 符号秩 p 值。Δt：归一化净运行时间差，单位为分钟（附录 [H](#A8)；粗体表示 Freehand 更快且 p<0.05；‡ 单元级对齐差异，原始任务级 p<0.001）。

| 基准 | 模型 | 基线 | Δ（pp） | 95% CI | p | p_Holm | W/T/L | 成本 R | 95% CI | p_cost/p_Wilc | Δt（pp） |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Terminal-Bench 4 (N=63) | GPT-6-astra | Codex† | +2.5 | [−3.8, +8.9] | 0.414 | 1.00 | 13/45/5 | 0.54 | [0.41, 0.68] | <0.001 / <0.001 | −0.2 (0.822) |
| OpenCode | +2.9 | [−3.5, +9.5] | 0.390 | 1.00 | 12/44/7 | 0.63 | [0.55, 0.71] | <0.001 / <0.001 | −2.4 (0.009) |
| mini-swe-agent | +3.5 | [−3.5, +10.5] | 0.312 | 1.00 | 14/40/9 | 0.77 | [0.56, 1.00] | 0.046 / <0.001 | −0.4 (0.730) |
| Pi | +6.0 | [−1.6, +14.0] | 0.113 | 1.00 | 15/41/7 | 0.82 | [0.73, 0.94] | <0.001 / <0.001 | −0.6 (0.561) |
| DeepSeek Harness | +6.0 | [0.0, +12.7] | 0.042 | 0.834 | 16/40/7 | 0.20 | [0.17, 0.23] | <0.001 / <0.001 | −14.5 (<0.001) |
| Claude Opus 5.5 | Claude Code† | +7.0 | [−1.0, +14.9] | 0.060 | 1.00 | 20/34/9 | 0.69 | [0.61, 0.78] | <0.001 / <0.001 | −4.3 (0.037) |
| OpenCode | +13.0 | [+4.8, +21.9] | 0.001 | 0.047 | 21/36/6 | 0.77 | [0.62, 0.97] | 0.030 / 0.014 | −3.8 (0.479) |
| Pi | +4.8 | [−1.9, +11.7] | 0.100 | 1.00 | 17/37/9 | 0.65 | [0.53, 0.79] | <0.001 / <0.001 | −7.8 (0.037) |
| DeepSeek Harness | +4.4 | [−3.2, +12.1] | 0.205 | 1.00 | 20/34/9 | 0.82 | [0.71, 0.97] | 0.011 / 0.001 | +4.2 (0.133) |
| Gemini 4 Carbon | Gemini CLI† | +7.6 | [−0.6, +16.2] | 0.047 | 0.856 | 22/28/13 | 0.64 | [0.56, 0.75] | <0.001 / <0.001 | +0.7 (0.905) |
| TB-Science (N=70) | GPT-6-astra | Codex† | +5.7 | [−2.9, +14.3] | 0.142 | 1.00 | 20/41/9 | 0.66 | [0.38, 1.25] | 0.197 / <0.001 | +23.5 (<0.001) |
| OpenCode | +2.9 | [−5.2, +11.0] | 0.446 | 1.00 | 15/45/10 | 0.86 | [0.52, 1.51] | 0.731 / <0.001 | +11.1 (0.039) |
| Pi | +1.0 | [−7.1, +9.0] | 0.883 | 1.00 | 15/42/13 | 0.92 | [0.60, 1.48] | 0.888 / <0.001 | +11.5 (0.016) |
| DeepSeek Harness | +11.0 | [0.0, +21.9] | 0.034 | 0.737 | 24/36/10 | 0.14 | [0.09, 0.24] | <0.001 / <0.001 | −9.4 (0.300) |
| Claude Opus 5.5 | Claude Code† | +1.0 | [−8.1, +10.0] | 0.891 | 1.00 | 15/40/15 | 0.63 | [0.52, 0.77] | <0.001 / <0.001 | −3.2 (0.681) |
| OpenCode | +15.7 | [+6.2, +25.2] | <0.001 | 0.010 | 28/35/7 | 0.86 | [0.68, 1.14] | 0.258 / 0.075 | +14.3 (0.105) |
| Pi | +8.1 | [−0.5, +16.7] | 0.018 | 0.450 | 21/43/6 | 0.74 | [0.62, 0.89] | <0.001 / <0.001 | −34.2 (0.001) |
| DeepSeek Harness | +5.7 | [−3.8, +15.2] | 0.170 | 1.00 | 21/35/14 | 0.67 | [0.54, 0.84] | <0.001 / <0.001 | +19.3 (0.010) |
| Agents' Last Exam (N=105) | GPT-6-astra | Codex† | +3.9 | [0.0, +8.2] | 0.045 | 0.856 | 32/58/15 | 0.44 | [0.34, 0.58] | <0.001 / <0.001 | +1.0 (0.307) |
| OpenCode | +3.9 | [+0.5, +7.7] | 0.016 | 0.421 | 29/57/19 | 0.55 | [0.47, 0.66] | <0.001 / <0.001 | −3.6 (<0.001) |
| Pi | +1.0 | [−1.7, +3.9] | 0.469 | 1.00 | 23/64/18 | 0.75 | [0.66, 0.86] | <0.001 / <0.001 | −0.5 (0.623) |
| DeepSeek Harness | +7.2 | [+3.0, +12.0] | <0.001 | 0.004 | 32/57/16 | 0.25 | [0.22, 0.29] | <0.001 / <0.001 | −3.3 (0.021) |
| Claude Opus 5.5 | Claude Code† | +4.2 | [+0.5, +8.2] | 0.007 | 0.200 | 34/53/18 | 0.52 | [0.44, 0.67] | <0.001 / <0.001 | −5.5 (<0.001) |
| OpenCode | +2.7 | [−0.7, +6.4] | 0.039 | 0.827 | 30/55/20 | 0.75 | [0.61, 0.89] | <0.001 / <0.001 | −2.4 (0.176) |
| Pi | +4.4 | [+0.7, +8.2] | 0.002 | 0.077 | 38/52/15 | 0.82 | [0.69, 0.95] | <0.001 / <0.001 | −1.5 (0.321) |
| DeepSeek Harness | +2.6 | [−2.0, +7.3] | 0.233 | 1.00 | 30/54/21 | 0.53 | [0.42, 0.66] | <0.001 / <0.001 | −2.8 (0.149) |
| OSWorld 2.1 (N=108) | GPT-6-astra | Codex† | +8.0 | [+2.8, +13.5] | 0.001 | 0.039 | 40/35/33 | 0.29 | [0.21, 0.42] | <0.001 / <0.001 | −11.3 (<0.001) |
| OpenCode | +5.4 | [+0.4, +10.7] | 0.022 | 0.531 | 39/33/36 | 0.37 | [0.28, 0.48] | <0.001 / <0.001 | −13.3 (<0.001) |
| Pi | +4.3 | [−0.3, +9.0] | 0.032 | 0.727 | 44/32/32 | 0.53 | [0.41, 0.68] | <0.001 / <0.001 | −8.1 (<0.001) |
| DeepSeek Harness | +9.4 | [+3.0, +15.8] | 0.003 | 0.089 | 47/34/27 | 0.22 | [0.17, 0.27] | <0.001 / <0.001 | −15.4 (<0.001) |
| Claude Opus 5.5 | Claude Code† | +5.2 | [+1.1, +9.7] | 0.003 | 0.095 | 42/38/28 | 0.47 | [0.39, 0.56] | <0.001 / <0.001 | −12.7 (<0.001) |
| OpenCode | +9.2 | [+4.2, +14.5] | <0.001 | 0.002 | 48/39/21 | 0.77 | [0.59, 1.05] | 0.050 / <0.001 | −1.7 (0.391) |
| Pi | +7.2 | [+1.9, +12.9] | 0.006 | 0.166 | 45/34/29 | 0.75 | [0.57, 1.03] | 0.033 / <0.001 | −6.2 (0.151) |
| DeepSeek Harness | +2.4 | [−2.1, +7.1] | 0.261 | 1.00 | 31/47/30 | 0.28 | [0.16, 0.59] | <0.001 / <0.001 | −10.5 (0.003) |
| AutomationBench (N=600) | GPT-6-astra | Codex† | +4.8 | [+2.2, +7.2] | <0.001 | 0.003 | 71/498/31 | 0.69 | [0.67, 0.70] | <0.001 / <0.001 | −0.2 (<0.001) |
| OpenCode | +5.0 | [+2.6, +7.4] | <0.001 | 0.002 | 75/496/29 | 0.68 | [0.66, 0.69] | <0.001 / <0.001 | −0.6 (<0.001) |
| Pi | +1.7 | [−0.5, +3.8] | 0.087 | 1.00 | 54/509/37 | 0.95 | [0.94, 0.97] | <0.001 / <0.001 | 0.0 (0.950) |
| DeepSeek Harness | +5.7 | [+3.2, +8.2] | <0.001 | 0.001 | 81/488/31 | 0.57 | [0.55, 0.58] | <0.001 / <0.001 | −1.6 (<0.001) |
| Claude Opus 5.5 | Claude Code† | +6.5 | [+3.8, +9.3] | <0.001 | 0.001 | 95/465/40 | 0.70 | [0.69, 0.71] | <0.001 / <0.001 | −0.1 (<0.001) |
| OpenCode | +3.4 | [+0.9, +5.9] | 0.003 | 0.081 | 71/486/43 | 0.83 | [0.82, 0.84] | <0.001 / <0.001 | −0.2 (<0.001) |
| Pi | +1.1 | [−1.3, +3.6] | 0.364 | 1.00 | 60/495/45 | 0.93 | [0.91, 0.94] | <0.001 / <0.001 | −0.1 (<0.001) |
| DeepSeek Harness | +3.7 | [+1.1, +6.2] | 0.002 | 0.062 | 70/491/39 | 0.79 | [0.78, 0.80] | <0.001 / <0.001 | −0.4 (<0.001) |

### 受控消融与拐杖到牢笼交互检验

表 [13](#A7.T13) 和 [14](#A7.T14) 把同样的配对框架扩展到受控因子消融（表 [7](#A5.T7)）和跨规模*从拐杖到牢笼*比较（表 [8](#A5.T8)）。

#### 受控消融（表 [13](#A7.T13)）。

*（1）移除上下文自我管理（无自我管理）：* 两个基准上的得分差异都接近零（TB4 上 −0.3 个百分点，p=1.00；ALE 上 +0.3 个百分点，p=0.820）。在 ALE（N=105）上，90% TOST bootstrap 区间 [−2.0, +2.6] 个百分点完全位于 ±3 个百分点等价边界内，正式确认得分等价；在 TB4（N=63）上，90% 区间 [−5.1, +4.4] 个百分点宽于 ±3 个百分点，因此数据没有显示可检测的差异，但未能在 ±3 个百分点处正式证明等价。同时，用 90% 固定压缩取代自我管理显著提高 ALE 上的单任务成本（1.18×，p<0.001），并在 TB4 上产生适度增加（1.06×，p=0.132）。
*（2）恢复 Codex 的提示词和工具（+Codex 提示词+工具）：* 两个基准上的成本都高度显著地跃升（TB4 上 1.52×，ALE 上 1.67×，均 p<0.001）。ALE 上准确率显著下降（−3.8 个百分点，95% CI [−7.6, −0.5]，p=0.016；在 4 个消融得分检验上 Holm 校正后 p=0.064），TB4 上也呈相同方向趋势（−2.5 个百分点，p=0.428，在 N=63 下功效不足）。

#### 较低档模型与直接的拐杖到牢笼交互检验（表 [14](#A7.T14)）。

在 Terminal-Bench 4（N=63，5 轮）上，第一方 harness 在每个较低档模型上都得分高于 Freehand：Claude Code 在 Claude Sonnet 5.5 上领先 +6.7 个百分点（Freehand −6.7 个百分点，p=0.024；在两个注册的较低档配对上的 Holm 校正 p=0.047），Codex 在 GPT-6 Sol 上领先 +5.7 个百分点（Freehand −5.7 个百分点，p=0.057，配对 t 检验 p=0.043，而 Freehand 仍便宜 58%，R=0.42，p<0.001），在自托管的 DeepSeek V4.1 Flash 上，DeepSeek Harness 在 5 轮中领先 +5.1 个百分点（28.9% 对 23.8%，表 [8](#A5.T8)）。

关键的是，在相同的 63 个 Terminal-Bench 4 任务上，通过配对的能力 × harness DiD 交互直接检验*从拐杖到牢笼*假设（表 [14](#A7.T14)）证实反转在统计上显著，而非偶然波动：

- Claude 家族（Sonnet 5.5 → Opus 5.5，Claude Code）：Freehand 的差距从 −6.7 个百分点翻转为 +7.0 个百分点——净反转 +13.7 个百分点（95% CI [+4.1, +23.5] 个百分点；符号翻转 p<0.001，两家族 Holm p=0.001，配对 t 检验 p<0.001，Wilcoxon p=0.001）。
- GPT-6 家族（GPT-6 Sol → GPT-6-astra，Codex）：Freehand 的差距从 −5.7 个百分点翻转为 +2.5 个百分点——净反转 +8.3 个百分点（95% CI [−1.6, +18.1] 个百分点；符号翻转 p=0.053，配对 t 检验 p=0.044，Wilcoxon p=0.055），恰好在 63 个二元任务的 5% 边界上。
- 合并两个配对家族：在 63 个共享任务上合并两个家族得到平均净反转 +11.0 个百分点（95% CI [+3.7, +18.6] 个百分点；符号翻转 p<0.001，配对 t 检验 p<0.001，Wilcoxon p=0.002）。再加上独立的第三家族 DeepSeek Harness 反转（同一基准上 DeepSeek V4.1 Flash 的 +5.1 个百分点拐杖效应，对比 GPT-6-astra 上 −6.0 个百分点和 Claude Opus 5.5 上 −4.4 个百分点，摆动幅度 9.5–11.1 个百分点），这些交互检验为拐杖到牢笼的转变提供了直接的定量支持。

表 13：Terminal-Bench 4 上受控消融（GPT-6-astra）和注册较低档模型的任务级配对显著性检验。Δ：前者减后者的得分（pp）。90% bootstrap CI 提供 TOST 等价检查（当 90% CI 位于 [−3,+3] 内时，在 ±3 个百分点边界处成立等价）。成本 R：前者除以后者的平均单任务成本。流程同表 [12](#A7.T12)。

| 比较 | 基准 | Δ（pp） | 95% CI | 90% CI（TOST） | p | 成本 R | 95% CI | p_cost |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Freehand（无自我管理）− Freehand | TB4 | −0.3 | [−6.0, +5.1] | [−5.1, +4.4] | 1.00 | 1.06 | [0.95, 1.16] | 0.132 |
| Freehand（无自我管理）− Freehand | ALE | +0.3 | [−2.5, +3.1] | [−2.0, +2.6] | 0.820 | 1.18 | [1.07, 1.31] | <0.001 |
| Freehand（+Codex 提示词+工具）− Freehand | TB4 | −2.5 | [−8.9, +3.5] | [−7.9, +2.5] | 0.428 | 1.52 | [1.28, 1.86] | <0.001 |
| Freehand（+Codex 提示词+工具）− Freehand | ALE | −3.8 | [−7.6, −0.5] | [−6.9, −1.0] | 0.016 | 1.67 | [1.41, 1.98] | <0.001 |
| Freehand − Codex（GPT-6 Sol） | TB4 | −5.7 | [−13.0, +1.3] | [−11.7, 0.0] | 0.057 | 0.42 | [0.30, 0.60] | <0.001 |
| Freehand − Claude Code（Claude Sonnet 5.5） | TB4 | −6.7 | [−13.7, +0.3] | [−12.4, −1.0] | 0.024 | 0.78 | [0.63, 0.97] | 0.011 |

表 14：Terminal-Bench 4 上直接的*从拐杖到牢笼*能力 × harness 交互检验（差分中的差分）（63 个配对任务，每分支 5 轮）。每行检验 δ_i=(s̄^FH_{frontier,i}−s̄^FP_{frontier,i})−(s̄^FH_{lower,i}−s̄^FP_{lower,i}) 相对于零。95% CI 来自两层聚类 bootstrap（20,000 次重复）；p_perm 来自双侧配对符号翻转置换（50,000 次重复）；p_Holm,2 在两个单独家族间校正；p_t 和 p_Wilc 给出配对 t 检验和 Wilcoxon 符号秩交叉检查。

| 模型家族（第一方 harness） | 较低档 Δ | 前沿 Δ | 反转（DiD） | 95% CI | p_perm | p_Holm,2 | p_t | p_Wilc |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Claude 家族（Sonnet 5.5 → Opus 5.5；Claude Code） | −6.7 | +7.0 | +13.7 | [+4.1, +23.5] | <0.001 | 0.001 | <0.001 | 0.001 |
| GPT-6 家族（GPT-6 Sol → GPT-6-astra；Codex） | −5.7 | +2.5 | +8.3 | [−1.6, +18.1] | 0.052 | 0.052 | 0.044 | 0.055 |
| 合并两个家族（63 个任务 × 5 轮） | −6.2 | +4.8 | +11.0 | [+3.7, +18.6] | <0.001 | — | <0.001 | 0.002 |

### 统计结论摘要

综合来看，任务级检验确立了四个清晰的结论，同时诚实地标出了有限样本边界：

1. 前沿汇总优势高度显著且稳健：在全部 11 个前沿设置中，Freehand 显著击败第一方 harness（+5.1 个百分点，平均成本 −45.4%，均 p<0.001；11/11 符号检验 p<0.001），击败每个第三方 harness（包括 OpenCode、Pi 和 DeepSeek Harness，得分和成本均 p<0.001），击败每个设置对抗性选择的最强基线（+2.7 个百分点，平均成本 −36.9%，均 p<0.001），并在逐一排除任何基准后仍保持 p<0.001。
2. 成本节省在单个任务层面几乎普遍成立：33/42 个成对比较在置换平均差上的完整 42 检验 Holm 校正下存活，41/42 在 Wilcoxon 符号秩下的 42 检验 Holm 校正下存活（包括 11/11 个第一方比较 p_Wilc<0.0001，10/10 个 DeepSeek Harness 比较 p_Wilc≤0.0007）。
3. 单设置得分功效取决于任务数量：在大型基准上（N≥105：AutomationBench、OSWorld 2.1、ALE），单个成对得分优势广泛显著（即使在 42 检验 Holm 校正后也高达 p<0.001）。在小型二元基准上（TB4 N=63、TB-Science N=70），2–6 个百分点的领先单独功效不足，最好通过分层跨基准检验来解读。
4. *从拐杖到牢笼*的能力反转在统计上得到确认：在 63 个共享 TB4 任务上的直接 DiD 交互检验产生 Claude 家族显著 +13.7 个百分点的反转（p<0.001）、GPT-6 家族边界性的 +8.3 个百分点反转（p_perm=0.053，p_t=0.044），以及两个家族合并后高度显著的 +11.0 个百分点反转（p<0.001），独立的 DeepSeek V4.1 Flash 反转也在定性上呼应了这一点。

## 附录 H 归一化运行时间记账与受控同步验证

由于完整的 191 轮评测跨越多个日期、宿主硬件代际、并发水平和 API 端点，直接比较原始壁钟时长会将 harness 速度与外部基础设施噪声混为一谈。本附录描述（i）我们如何把历史试验运行时间归一化到共享环境尺度以用于表 [2](#S4.T2) 和图 [3](#S4.F3)，以及（ii）一次全新的受控同机、同 API、五路同步重跑，在不做任何事后调整的情况下独立验证 Freehand 的速度优势。

### 归一化运行时间记账

审计所有运行的请求级和宿主级遥测揭示了四个主要外部混杂因素：瞬时 API 排队峰值、跨日期/跨路由 API 吞吐量漂移（例如较新的 GPT-6-astra 直接端点比早期代理路由快约 35%，而 11 月中旬 Claude Opus 5.5 的吞吐量放慢了约 25%）、宿主 CPU/IO 代际差距（64 核 Zen 4/Zen 5/Granite Rapids 节点的本地执行速度比 32 核 Zen 3 宿主快 1.3–2.6×），以及宿主并发争用。

为了隔离外部基础设施方差，同时*严格保留每一项 harness 设计选择*——包括 token 量、轮次数、本地命令复杂度和并发子智能体 API 调用——我们分两步归一化每个试验：

1. 模型等待与本地执行的分解。使用请求级时间戳，把每个试验的净时长 T_net（壁钟时间减去上游 HTTP 429/5xx 退避）划分为壁钟模型等待时间 T_llm 和本地执行时间 T_exec=T_net−T_llm。当 harness 发出重叠的并发 API 调用（如 DeepSeek Harness 子智能体）时，T_llm 取请求时间戳区间的*并集*而非总和，避免重复计算并完整保留真实并发加速。
2. 经验双因子校准与重缩放。我们通过受控探针测量每个模型的干净单流 API 延迟和解码速度（线性拟合 R^2=0.89–0.996），并通过锚定到并发 C=4 的参考 32 核 Zen 3 宿主的标准微基准，测量所有 8 个宿主硬件层级和并发水平下的本地 CPU、编译和磁盘减速曲线。对每个历史试验，我们计算其当时的 API 速度乘数 ρ_api（使用分层 15 分钟、小时、3 小时和日窗口对照干净探针基线）和宿主×并发乘数 ρ_exec，把两个分量重新缩放到共享参考宿主，并把 API 项锚定回每个模型的历史 API 速度中位数 ρ̄_api^(m)，使量级仍可在每个模型的典型尺度上直接解释：

   |  |  |  |
   | --- | --- | --- |
   |  | T_aligned = T_llm/ρ_api · ρ̄_api^(m) + T_exec/ρ_exec. |  |

#### 一致性验证。

自洽性检查确认，归一化消除了基础设施漂移而不会过度校正配对运行：对于在 AutomationBench 上相隔一个月评估的相同 harness 版本，跨轮平均运行时间差距从归一化前的 25%–56% 缩小到归一化后的 0.6%–5.2%；而已经同时在匹配宿主上并发执行的比较（例如 Terminal-Bench 4 上的 Gemini 4 Carbon、Claude Sonnet 5.5 和 GPT-6 Sol）相对比例变化小于 1%。

### 受控五路同步验证

为了在不依赖任何事后校准的情况下直接验证运行时间排名，我们在 GPT-6-astra 和 Claude Opus 5.5（高推理强度）上对全部五个基准进行了一次全新的受控重跑：

- 同一机器、同一 API、同一时间窗口。对于每个任务，全部五个 harness（Freehand、Codex / Claude Code、Pi、OpenCode 和 DeepSeek Harness，使用表 [4](#A3.T4) 中相同的固定版本和配置）在相同或同质的宿主硬件上以五路同步方式同时启动，共享同一 API 端点和时间窗口。
- 代表性任务子集与纯智能体运行时间。在每个基准上，我们抽取覆盖多个领域的代表性非长尾任务，测量纯净智能体执行时间（不包括容器镜像构建、环境搭建和运行后评分）。
- 共同完成的任务。为了严格配对、同类比较，我们在两个模型和全部五个 harness 都正常完成的共同任务集上报告结果：20 个 AutomationBench、9 个 Agents' Last Exam、9 个 OSWorld 2.1、4 个 Terminal-Bench 4 和 2 个 Terminal-Bench Science 任务（44 个共同任务，共 440 次试验）。

表 [15](#A8.T15) 和 [16](#A8.T16) 汇总受控同步结果。在全部 10 个基准–模型单元的等权宏平均上，Freehand 是整体最快的 harness（6.25 分钟，1.00×），同时取得最高平均得分（69.1%），领先 Pi（7.24 分钟，1.17×）、第一方 Codex/Claude Code（7.18 分钟，1.22×）、DeepSeek Harness（6.89 分钟，1.28×）和 OpenCode（8.70 分钟，1.62×）。由此得到的速度层级与我们的归一化主表排名高度一致，证实在严格匹配的执行条件下，Freehand 不仅更准确、便宜得多，而且确实更快。

表 15：全部五个基准上的受控五路同步验证摘要。全部五个 harness 在相同/同质硬件、相同 API 端点和同一时间窗口上并发运行，任务集为两个模型（GPT-6-astra 和 Claude Opus 5.5，高推理强度）及全部五个 harness 都正常完成的共同任务（44 个任务：20 个 AutomationBench、9 个 ALE、9 个 OSWorld 2.1、4 个 TB4、2 个 TB-Science；共 440 次试验）。数值为全部 10 个基准–模型单元的等权宏平均。

| Harness | 平均时间（分钟）↓ | 平均相对时间 ↓ | 平均得分 (%) ↑ |
| --- | --- | --- | --- |
| Freehand（我们的） | 6.25 | 1.00× | 69.1 |
| Pi | 7.24 | 1.17× | 59.3 |
| Codex / Claude Code | 7.18 | 1.22× | 59.3 |
| DeepSeek Harness | 6.89 | 1.28× | 61.2 |
| OpenCode | 8.70 | 1.62× | 68.6 |

表 16：逐设置的受控五路同步运行时间（严格共同任务子集）。条目报告平均净智能体执行时间（分钟）及括号中相对 Freehand 的比率；粗体表示每行最快的 harness。在全部 10 个单元中，Freehand 取得最低宏平均运行时间和相对比率，与归一化的主文层级高度一致。

|  |  |  |  |  |  |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 基准 | 模型 | N | Freehand（我们的） | Codex / CC | Pi | OpenCode | DeepSeek Harness |
| AutomationBench | GPT-6-astra | 20 | 1.97 (1.00×) | 1.94 (0.98×) | 1.63 (0.83×) | 2.45 (1.24×) | 2.50 (1.26×) |
| AutomationBench | Claude Opus 5.5 | 20 | 0.77 (1.00×) | 0.80 (1.04×) | 0.87 (1.13×) | 0.84 (1.10×) | 0.86 (1.11×) |
| Agents' Last Exam | GPT-6-astra | 9 | 2.81 (1.00×) | 3.15 (1.12×) | 2.33 (0.83×) | 4.39 (1.56×) | 3.34 (1.19×) |
| Agents' Last Exam | Claude Opus 5.5 | 9 | 1.04 (1.00×) | 2.03 (1.95×) | 2.04 (1.96×) | 2.30 (2.21×) | 2.22 (2.14×) |
| OSWorld 2.1 | GPT-6-astra | 9 | 3.62 (1.00×) | 5.97 (1.65×) | 5.01 (1.38×) | 12.13 (3.35×) | 5.99 (1.66×) |
| OSWorld 2.1 | Claude Opus 5.5 | 9 | 4.24 (1.00×) | 7.75 (1.83×) | 6.33 (1.49×) | 7.26 (1.71×) | 4.56 (1.08×) |
| Terminal-Bench 4 | GPT-6-astra | 4 | 6.28 (1.00×) | 4.59 (0.73×) | 5.01 (0.80×) | 8.78 (1.40×) | 7.71 (1.23×) |
| Terminal-Bench 4 | Claude Opus 5.5 | 4 | 5.73 (1.00×) | 4.73 (0.83×) | 5.32 (0.93×) | 7.47 (1.30×) | 6.66 (1.16×) |
| TB-Science | GPT-6-astra | 2 | 12.45 (1.00×) | 9.32 (0.75×) | 11.83 (0.95×) | 15.38 (1.24×) | 13.87 (1.11×) |
| TB-Science | Claude Opus 5.5 | 2 | 23.61 (1.00×) | 31.50 (1.33×) | 32.02 (1.36×) | 25.99 (1.10×) | 21.21 (0.90×) |
| 宏平均（10 个单元，平均时间） |  | 44 | 6.25 分钟 | 7.18 分钟 | 7.24 分钟 | 8.70 分钟 | 6.89 分钟 |
| 宏平均（10 个单元，相对比率） |  | 44 | 1.00× | 1.22× | 1.17× | 1.62× | 1.28× |
| *主文归一化相对比率（参考）* |  | — | 1.00× | 1.18× | 1.16× | 1.20× | 1.43× |

## 附录 I 与其他极简 harness 的比较及研究定位

#### 与其他极简 harness 的补充比较。

在主要评测（表 [2](#S4.T2)）中，我们把 mini-swe-agent 作为 Terminal-Bench 4 上的仅 bash 基线，并把 Pi 作为跨越十个设置的轻量四工具编程 harness。为了更广泛地考察 Freehand 与其他极简设计的关系，我们还在完全相同的 GPT-6-astra（高推理强度）设置、容器、官方验证器和统一的 1.25× 缓存写入定价（每 10^6 个 token 为 $10.00 / $1.00 / $12.50 / $50.00；附录 [C](#A3)）下，在 Terminal-Bench 4（63 个任务，5 轮，315 次试验）和 Agents' Last Exam（105 个任务，3 轮，315 次试验）上额外评估了两个具有代表性的极简终端 harness——Terminus-2（一个提示驱动的 tmux 按键 harness）和 DeepSeek Harness Minimal（DeepSeek Harness 的剥离版单 bash 变体）。表 [17](#A9.T17) 汇总了结果。

表 17：Terminal-Bench 4 和 Agents' Last Exam（GPT-6-astra，高推理强度）上极简 harness 的比较。所有成本都按附录 [C](#A3) 的统一 1.25× 缓存写入定价计算。Freehand 和 mini-swe-agent 的结果与表 [2](#S4.T2) 完全一致。† 表示运行末尾有轻微不完整的遥测（TB4 DeepSeek Harness Minimal 为 307/315，ALE DeepSeek Harness Minimal 为 311/315，ALE Terminus-2 为 305/315）；平均成本对全部 315 次试验的记录支出取平均，因此代表保守下界。

|  |  |  |  |
| --- | --- | --- | --- |
| 基准 | Harness | 得分 (%) ↑ | 成本 ($) ↓ |
| Terminal-Bench 4 | mini-swe-agent | 53.7 | 4.33 |
| （*63 个任务，5 轮*） | DeepSeek Harness Minimal | 54.6 | 3.91† |
|  | Terminus-2 | 55.2 | 4.36 |
|  | Freehand（我们的） | 57.1 | 3.34 |
| Agents' Last Exam | Terminus-2 | 61.2 | 2.42† |
| （*105 个任务，3 轮*） | DeepSeek Harness Minimal | 67.2 | 3.17† |
|  | Freehand（我们的） | 67.5 | 2.06 |

在两个基准上，Freehand 都比每个受评测的极简基线更准确且便宜得多：在 Terminal-Bench 4 上，它领先 Terminus-2 1.9 个百分点、成本低 23%（$3.34 对 $4.36），领先 DeepSeek Harness Minimal 2.5 个百分点、成本低 15%（$3.34 对 $3.91），领先 mini-swe-agent 3.5 个百分点、成本低 23%（$3.34 对 $4.33）；在 Agents' Last Exam 上，它以高 6.3 个百分点、成本低 15%（$2.06 对 $2.42）击败 Terminus-2，同时以低 35% 的成本（$2.06 对 $3.17）在准确率上与 DeepSeek Harness Minimal 相当（+0.3 个百分点）。

#### 给模型放手，而不仅仅是让 harness 更简单。

这些结果强化了一个关键区别：仅仅降低 harness 复杂度并不是全部；对前沿模型而言，重要的是*哪些决定被交还给模型*。Freehand 的设计围绕给模型自由行动的空间——让它决定如何解决任务、组合哪些底层 shell 命令和脚本、每条命令应运行多久，以及如何整理自己的上下文。相比之下，其他极简基线仍保留微妙的结构性瓶颈或扣留自我调节手段：

- Terminus-2 用注入 tmux 会话的 JSON 按键序列取代结构化工具调用，使多行脚本和文件生成变得脆弱（引号或换行失步可能把 shell 卡在续行提示符上），同时强制执行固定的每步 60 秒等待上限和仅追加的历史增长，在长时程任务上触发轮询和昂贵的缓存未命中。
- DeepSeek Harness Minimal 与 Freehand 共享原生的单一 bash 接口，清晰隔离了其余控制手段的价值：它缺少模型可指定的 timeout_s 参数（在固定 300 秒截断后硬重置其持久 shell，迫使在长任务上 sleep/tail 轮询），并且既不提供可编辑工作记忆，也不提供每轮成本和上下文反馈，使长轨迹容易遭受未修剪的上下文膨胀和成本飙升。
- 如第 [5.4](#S5.SS4) 节所分析，mini-swe-agent 把单一 bash 调用与硬编码的 30 秒超时和固定的六步任务模板结合起来，导致沉重的轮询开销和过早退出。

因此，Freehand 相对于这些极简系统的优势，并非来自在代码行数或 harness 结构上「更极简」，而是来自把执行时机、工作记忆和资源感知这些剩余控制手段直接交还给模型。

#### 研究定位：范式信号而非 harness 主张。

尽管 Freehand 在准确率和成本上都优于重量级生产 harness 和这些极简基线，我们希望明确说明这项工作在主张什么、不主张什么。我们的目标*不是*宣称我们工程化了一个异常强大或决定性的「极简 harness」。相反，我们的工作由一个更根本的问题驱动：*一旦前沿模型的智能达到今天的水平，把更多决策权交还给模型是否是未来智能体 harness 的正确方向？*

因此，我们的主要贡献不是单一产物，而是全面的跨领域实证证据以及该现象本身揭示的清晰信号：在当前的前沿推理能力水平上，harness 设计范式需要从编码外部规定转向更好地释放模型自主性，使模型能够发挥其原生智能。Freehand 只是围绕这一理念构建的初步具体探索。我们相信这种自主性优先的方向代表了智能体 harness 设计的未来，并呈现 Freehand 与我们的发现作为起点，以引发更广泛的反思——实现下一代 harness 的全部潜力需要更广泛的开发者和研究者社区的共同努力。
