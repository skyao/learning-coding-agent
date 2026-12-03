---
title: "Armin 错了，原因如下"
linkTitle: "作者：驳 LLM API 状态同步"
date: 2025-11-22
originalTitle: "Armin is wrong and here's why"
sourceUrl: "https://mariozechner.at/posts/2025-11-22-armin-is-wrong/"
author: "Mario Zechner"
publisher: "mariozechner.at（Mario Zechner 个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [Agent 循环, 上下文工程, 模型]
products: [pi]
dateNote: "date 取文章页显示的日期。"
---

{{< source-info >}}

**收录说明**：Pi 作者 Mario Zechner 的个人博客；作者是 Pi 的维护者，按 tracking.md 归 official。文章反驳 Armin Ronacher 同日的「LLM APIs are a Synchronization Problem」（https://lucumr.pocoo.org/2025/11/22/llm-apis/，未收），正文不点名 Pi，讨论的是 pi-ai 这类统一 LLM API 层面对的问题。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题、日期行、开头的「Table of contents」目录和页尾的隐私声明。原文存为 original.md。已翻译。

**内容摘要**：Mario Zechner 回应 Armin Ronacher 的观点：LLM API 实质上是状态同步问题，因为提供方做前缀缓存并对用户隐藏状态，应考虑 local-first 式的方案。Mario 认为 messages 抽象已经通过提示格式固化在模型权重里（以 gpt-oss 的 Harmony 格式为例），不透明的 thinking 数据、服务端工具结果只需原样回传，从客户端看仍是可完整重放的无状态；切换提供方时要丢弃对方的不透明数据并重新格式化。他认为真正的问题是历史重发带来的数据量随对话长度二次增长、Responses API 缺少查询状态的能力，以及 Armin 没提到的提供方托管 VM/容器状态，丢失它对一次 agent 运行是灾难性的。结论是 local-first 只适用于自己这一侧：把自己的消息、工具结果和文件引用作为规范状态，thinking 轨迹可有可无，执行环境自己管理。

**保留理由**：已收的 Earendil「session-portability」讨论推理 API 的会话可迁移性，这篇是 Pi 作者在加入 Earendil 之前对同一问题的立场（客户端保存规范状态、不依赖提供方隐藏状态），是 pi-ai 跨提供方会话设计的背景。

---

![](images/img-01-cb786e.png)

那篇惹事的文章。

*我把 Armin 当朋友，所以下面只是我像现实中喝咖啡那样对他随口唠叨。我很可能只是误解了他的博文。[先读他的文章，才看得懂我的。](https://lucumr.pocoo.org/2025/11/22/llm-apis/) 一个糟糕的 TL;DR：他声称 LLM API 暗地里是一个状态同步问题，因为提供商支持前缀缓存并对你隐藏状态，并提议我们看看 local-first/CRDT 风格的方案。*

Armin，我要对你刷屏了。把我看成你那些[有点痴呆、爱唱反调的 HN 风格博文机器人评论者](https://lucumr.pocoo.org/2025/1/30/how-i-ai/)之一。

## messages 的现实

我的第一个反驳是，你说 message 抽象不同于底层现实：

> 「底层现实比基于 message 的抽象看起来简单得多：如果你自己运行一个开放权重模型，你可以直接用 token 序列驱动它，并设计出比我们已标准化的 JSON message 接口干净得多的 API。」

> 「它目前这种基于 message 的形式，其核心想法本身就是一种可能经不起时间考验的抽象。」

但 messages 抽象已经通过提示格式固化在模型权重里。你直接喂给 LLM 的 token 序列必须符合它。messages 直接映射到提示格式。是的，提供商可能注入额外的 token，但反正我们访问不到那些 token，所以无所谓（这会是一个反复出现的主题）。这*就是*底层现实，而不是一种掩盖了更简单东西的抽象。我怀疑你能设计出比一次简单的 JSON 转换更干净的 API。

下面是 gpt-oss 训练所用的 [Harmony 响应格式](https://cookbook.openai.com/articles/openai-harmony)：

```
<|start|>system<|message|>You are ChatGPT, a large language model trained by OpenAI.
Knowledge cutoff: 2024-06
Current date: 2025-06-28

Reasoning: high

# Valid channels: analysis, commentary, final. Channel must be included for every message.
Calls to these tools must go to the commentary channel: 'functions'.<|end|>

<|start|>developer<|message|># Instructions

Always respond in riddles

# Tools

## functions

namespace functions {

// Gets the location of the user.
type get_location = () => any;

// Gets the current weather in the provided location.
type get_current_weather = (_: {
// The city and state, e.g. San Francisco, CA
location: string,
format?: "celsius" | "fahrenheit", // default: celsius
}) => any;

} // namespace functions<|end|>

<|start|>user<|message|>What is the weather like in SF?<|end|>

<|start|>assistant
```

system、developer、tools、user、assistant。这就是带尖括号的 messages API（其实是用特殊 token，它们是 LLM 词表的一部分）。

## 你的状态同步问题在哪儿？

在最初的几轮迭代里，messages 抽象就只是这样：一种避免处理聊天模板格式的好办法。提供商可以在你背后加额外信息，而不把状态发回给你。你只需追加 LLM 的回复。服务端一切都很美好且无状态（从端点使用者的角度看）。你发送系统提示词、工具和用户消息，追加助手回复，发送新的用户消息和全部历史，如此反复。轻而易举。

然后提供商开始犯下违背无状态性的罪行：把有状态的信息塞进本来完全无状态的 messages 抽象。不透明的 thinking blob。服务端工具结果 blob 或 ID。有些提供商还让你显式标记片段以进行前缀缓存。全是为了把你的输入与缓存的服务器状态对上，并保护他们的知识产权。

但这其实……还好？是的，你现在必须把服务器发来的不透明数据作为客户端状态的一部分保留下来。但这和追加 LLM 回复没什么不同。从你这端的视角看，你仍然拥有可完整重放的状态。

服务器能否在长时间延迟后从不透明的 blob 中重建 thinking 轨迹或工具结果？不清楚。但无所谓：反正你从来就访问不到那份隐藏状态。这就是我们得到的，而且不太可能改变。提供商在保护他们的知识产权。

对你来说，服务器本质上仍然是无状态的。你不是在构造不透明 blob 再把它们同步回去。你只是在回显服务器给你的东西。就像一个 HTTP-only cookie：在客户端存储服务器状态或缓存键，每次请求都发回去，好让服务器重建完整的「隐藏」状态。你管理的唯一状态是你能观察和修改的东西：你的 messages 和 LLM 的回复。缓存标记是优化提示，而不是需要在多个对等端之间同步的共享可变状态。其余一切都只是遵守 API 契约。这不是 local-first 意义上的同步问题。

## 切换提供商

当然，存储这些不透明 blob 让你的本地状态变得特定于提供商。如果你在会话中途从提供商 A 换到提供商 B，你需要转换你的状态：丢掉 A 的不透明 blob，为 B 的 API 重新格式化。提供商 B 无法重建 A 的隐藏 thinking 轨迹或服务端工具结果。但反正你从来就访问不到那些。提供商之间也不会互相分享。同样，提供商 A 的 KV 缓存无法转移到提供商 B。从你的视角看，你仍然处在完全可重放的纯客户端状态之地，只是有一些不可避免的数据丢失。这些东西没有互操作性，而且很可能永远不会有。

local-first/CRDT 方案对此也帮不上忙。

## 那真正的问题是什么？

不过这里确实有真问题。Armin 指出：

> 「在 completion 风格的 API 中，每一新轮次都需要重发整个提示历史。……在一段长对话中，累计发送的数据量呈二次增长，因为每一份线性大小的历史都会在每一步被重新传输。」

是的，这很糟。提供商已经创建了 API 端点来上传图像或文件之类的大附件，从而减少会话更新新消息时要发送的数据。文本和工具结果相比附件很小，所以即使有二次增长，实际的字节量也还可控。

这是同步问题吗？不是。服务器有文件，你有引用。如果文件过期，你重新上传。服务器是权威。标准的资源管理。

但接着我们又遇到老朋友：缺乏互操作性。如果你用了那些上传 API 又想换提供商，那就有得受了。嗯，其实也没那么糟。用 completions 时，你本来就必须把整个会话状态（包括文件）存在自己这端。所以你只需把所有东西重新上传到另一个提供商。如果你在同一会话里多次切换，那就祝你好运。但再说一次，这不是 local-first 风格的同步问题。要让它变成那种问题，提供商之间得能互操作，而这不会发生。

Armin 还提到了 Responses API：

> 「OpenAI 试图解决这个问题的方式之一，是引入 Responses API，它在服务器上维护对话历史」

虽然[据 OpenAI 自己说](https://developers.openai.com/blog/responses-api/)，这并不完全是他们引入 Responses API 的原因，但我完全同意 Armin 对其实现的批评。它不太好。而且文档严重不足，尤其是涉及网络分裂这类边缘情况时。这大概就是为什么你可以设置 `store: false`，此时你又得自己负责管理全部可观察状态，就像用 completions 一样（有 thinking blob 这个附加条件）。

但 Responses API 是同步问题吗？服务器是权威。如果出了问题，你查询状态……嗯，如果 API 提供这个功能的话你会的。既然它不提供，你要么靠「思念与祈祷」（译注：原文为 "thoughts and prayers"，英文俚语，指除了祈祷别无他法），要么完全重启。

有一个 Armin 在博文里没提、而我反复撞过的问题：有些提供商让 LLM 访问可以存文件和状态的 VM。本质上就是所有服务端工具都配了服务端容器让 LLM 玩：创建文件、代码、artifact、修改容器环境，它靠这些一轮一轮地演进会话状态。这是能想象到的最大的状态乱局。你没有办法完整提取那份状态，就像 thinking 轨迹一样。

但相比之下，thinking 轨迹是锦上添花。你的智能体用一个容器来累积完成任务所需的状态，这完全是另一回事。丢失那份隐藏状态对那次智能体运行是真正的灾难，而丢失 thinking 轨迹大概还能活下来。再说一次，互操作不存在，也永远不会存在。解决方案？就用这个模型，把容器和 artifact 存储作为你「LLM 客户端侧」状态的一部分自己管理。

## Armin 其实是对的，但是

只要提供商把内部状态藏着，local-first 原则就无法现实地管辖它。而对于封闭的 SaaS LLM，他们会一直藏着。暴露完整的内部状态会泄露专有信号，让克隆或微调竞争对手更容易，并把提供商锁死在他们无法自由更改的内部架构上。希望有「local-first 友好」、所有隐藏状态都可导出的 API，理论上很美好。只是在封闭提供商那里不会发生。

封闭 LLM 提供商最多只能为那份隐藏状态暴露一个仿真物或键标识符。你可以把这些标识符放进你的本地规范状态，但它们只让你在该提供商保留底层数据期间在它上面恢复。用 local-first 的视角看，这还不够。如果提供商失去一切，你需要能从自己的数据重放那份状态。用不透明的标识符，你做不到。如果底层数据被删除或过期，你自己什么都重建不了。thinking 轨迹（取决于提供商）、VM 和容器状态，以及提供商那边我们永远看不到的其他隐藏状态，都是这种情况。

不过，从 local-first 视角看你这一侧是有用的。你需要把系统构建成隐藏的提供商状态对你的任务无关紧要。在那个视角下，thinking 轨迹只是提供商用来产生答案的远程、瞬态草稿状态，不是你实际同步的文档的一部分。当你恢复一个出错退出的会话时，如果无法重放那些隐藏轨迹，你不太可能遭遇灾难性失败。对你的 local-first 规范状态来说，你应把 thinking 轨迹当作锦上添花，而不是必要部分。最终算数的是你存在自己规范状态里的实际 LLM 输出和工具结果。

只要提供商不把那份状态完整暴露给你，Responses 风格、完全由服务端管理的会话存储就与 local-first 相悖——OpenAI 的 Responses API 目前就是这种情况。从 local-first 视角，你必须把那个服务端会话当作缓存，转而把完整会话状态存在自己这侧。这意味着要承受每轮发送数据二次累计增长带来的出站流量代价。实践中，如果你也使用提供商的文件 API，这是可控的。

在 local-first 视角下，前缀缓存是派生状态，不需要任何特殊处理。你应把它当作纯粹的性能优化。把缓存检查点标记作为 messages JSON 的一部分提交也许有点恶心，但它足够简单，可以不当作真问题。

这就带我来到最后一个问题：提供商管理的执行环境。它根本没有希望融入 local-first 方案——在那种方案里，你作为端点消费者能从提供商拿到足够信息做完整重放。VM 或容器状态是不透明的，你无法从自己的数据导出或重建它。用 local-first 视角看，你唯一真正的选择是自己管理执行环境，并把它们的状态变成你自己规范状态的一部分。

简而言之，local-first 仍是一个有用的视角，但只适用于线路的你这一侧。对封闭的 SaaS LLM，你必须把提供商当作一个在你规范日志和数据之上计算的黑箱，他们那端有一堆不透明、有损的缓存和执行状态。任何真正影响正确性或恢复的东西都必须住在你这里。

这一切也绕回到 messages 抽象。我不认为 messages 在这里是问题，也怀疑它们会消失。模型字面上就是用聊天模板训练的，而你真正保存在本地规范状态里的，是一串 messages、工具调用和文件引用。用 local-first 视角看，这串东西就是你的文档。提供商那边的其他一切——从前缀缓存、thinking 轨迹到会话存储和 VM——都是派生的草稿状态。抛弃 messages 抽象去换某种「更纯粹」的 token 或状态 API，并不能解决封闭 SaaS LLM 提供商的任何隐藏状态问题。它只会把复杂度挪个地方。local-first 真正适用的唯一地方，是你如何存储和重放你自己的 messages 和数据，而不是提供商如何安排它的内部构造。

额外一点：如果你在自己这端应用 local-first，你在提供商之间迁移时也会更轻松。

## 结论

把儿子哄睡之后我有太多可支配的时间，而我认为 Armin 在网上说错了。

