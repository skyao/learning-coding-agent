---
title: "「你们说过不做 MCP！」"
linkTitle: "为何加入 MCP"
date: 2026-09-29
originalTitle: "“You Said No MCP!”"
sourceUrl: "https://earendil.com/posts/you-said-no-mcp/"
author: "Earendil Engineering"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [扩展机制]
products: [pi]
dateNote: "date 取文章页的 time 元素与信头 Date 行。"
---

{{< source-info >}}

**收录说明**：Earendil 博客文章（信件体，署名「Earendil Engineering」）。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题和 Date、From、To、Subject 信头行。页面中的终端回放组件由脚本渲染，改为指向回放数据文件的占位行，章节说明照录。原文存为 original.md。已翻译。

**内容摘要**：文章回应「Pi 不做 MCP」的旧说法，称 MCP 此前以扩展形式存在，现在进入核心是重新思考的结果，且相关改动本身有用，同样让 Jev 更容易在 Pi 中使用。作者认为 MCP 最大的问题仍是难以组合，很多 MCP 服务器仍为「把工具全部塞进上下文」的 harness 设计、返回文本；他们希望 MCP 更接近带智能工具发现的 OpenAPI，返回结构化数据。原因之一是 Pi 的工具载荷（tool loadout）需要能区分工具对 LLM 可用还是只对 Codemode 可用，普通 MCP 扩展拿不到足够元数据。文章解释 Codemode 在 harness 一侧运行，是编排工具调用的沙箱，用 JavaScript 组合调用，状态保存在会话记录而非文件系统；配置了 MCP 时自动加载。示例回放中 Pi 通过 Linear MCP 和 Jev 分类 167 个未关闭 issue，156 个中性、11 个轻度沮丧、0 个高度沮丧。

**保留理由**：这是 Pi 团队本人解释放弃「不做 MCP」立场的理由和 Codemode 设计动机的一手说明，并附带一次 Codemode 加 Jev 的实际运行记录。

---

如果你过去访问过 pi.dev，你会看到一份自豪的声明：Pi 不支持 [MCP](https://en.wikipedia.org/wiki/Model_Context_Protocol)。如果你听过我们谈 Pi 的播客，你会发现我们不止一次对 MCP 表达过不屑。其中包括 [Mario 写的一篇相关文章](https://mariozechner.at/posts/2025-11-02-what-if-you-dont-need-mcp/)。然而，如果你升级到 Pi，你会发现 MCP 现在已是受支持的一项功能。发生了什么？

## 事情会变
首先要记住的是，[世界不是静止的](https://lucumr.pocoo.org/2016/11/5/be-careful-about-what-you-dislike/)。过去一年我们一直在关注 MCP，今天的 MCP 已不是往日的 MCP。不过，仅凭这一点还不足以成为把它放进核心的理由。如你所知，Pi 有一个很棒的扩展生态，MCP 完全可以做成一个扩展？甚至可以是 Earendil 背书的扩展。你说得对，MCP 本可以是一个扩展，[它也确实曾是](https://github.com/nicobailon/pi-mcp-adapter)。MCP 现在成为核心的一部分，是我们一起动脑重新思考的结果。

## 到底变了什么？
我们把 MCP 引入核心的原因，不仅在于 MCP 本身变了，也在于我们发现它所需的改动普遍有用。例如，我们对 MCP 所做的改动也让在 Pi 中更容易使用 Jev。归根结底，Pi 需要的东西与 MCP 需要的非常相似：一个以解释器形式存在的、可供摆弄的沙箱。

虽然 MCP 有很多地方改善了，但也有不少没有。MCP 最大的问题仍然是难以组合。即便有了 codemode——一个用来组合工具调用的精巧小沙箱——MCP 也没有完全兑现这一点。但此时这与其说是 MCP 的问题，不如说是现有 MCP 服务器以及不同 harness 与它们配合的方式的问题。

许多 MCP 服务器仍然是为那种把工具一股脑倒进上下文的 harness 而构建的，并试图在己方通过返回文本来优化 token 效率。我们现在更愿意把 MCP 想成应该更接近带有智能工具发现的 OpenAPI。这意味着工具应返回结构化数据，工具应能通过其文档和描述被发现。

CLI 之所以如此好用，是因为智能体和模型用高效的 bash 手法把东西拼起来。但用 MCP 做同样的事并没有根本障碍。Pi 中的 MCP 只是把这些工具暴露给一个 JavaScript 沙箱，就像 Codex 等其他 harness 也做的那样。

## 现代 LLM 中的 MCP
这引出一个问题：我们为什么不干脆做 Codemode 而不做 MCP？部分答案与 Pi 今天表达工具的方式有关。近几个月我们做了大量工作，让 Pi 能配合支持延迟加载工具、会话中途系统消息和推理级别变化的新模型。然而我们还没有升级工具载荷（tool loadout），使其更好地扩展到这些新能力。

在 Codemode 的世界里，需要决定一个工具是对 LLM 可用，还是只对 LLM 的 codemode 部分可用。普通的 MCP 扩展从 Pi 的工具载荷中拿不到足够的元数据，无法让这种体验良好运作。因此我们需要确保工具可以配置为仅延迟加载，或成为 Codemode 专属的东西。

虽然我们本可以只把元数据接好以支持更好的 MCP 扩展，但我们也认为 MCP 加上 Codemode 能解决它传统上的不少问题。我们相信积极影响一件事的最好方式是拥抱它。虽然我们认为现代 MCP 的处境比以往任何时候都好，但服务器和模式仍有改进空间。所以我们想参与这场对话，帮助把它塑造成能在小型 harness 中良好运作的样子，而不是站在场边干看。

## 什么是 Codemode？
我们已经谈了这么多 Codemode，也许值得解释一下它到底是什么。当 harness 执行工具时，大体上有两侧：可以在 bash 运行的地方执行，也可以在 harness 智能体循环运行的地方执行。两侧的信任级别非常不同。harness 循环通常运行在受信任的环境中，而它执行的工具往往运行在一个并不那么受信任的沙箱里。

Codemode 的特殊之处在于它与 harness 在同一个地方运行。最好把它理解成一种编排和协调工具调用的机制。它是一个沙箱，让智能体以更灵活的方式发出这些工具调用——可以决定调用顺序，也可以用 JavaScript 把它们组合起来。由于 Codemode 也运行在 harness 一侧，它的状态也作为会话记录的一部分保存，而不是保存在文件系统中。

理论上任何语言都行，但 JavaScript 相当有吸引力，因为小体积的 JavaScript 可以作为 WASM 二进制分发，并提供合理程度的保护。

在 Pi 中，配置了 MCP 时 Codemode 会自动加载，也可以把它作为默认工具加入配置。直接让 pi 重新配置自己以启用 codemode 即可！然后你就可以用它做相当有趣的事，不只是 MCP。例如，当你登录的 provider 提供「Jev」时，你可以这样做：

> 通过 codemode 使用 typesafe/jev，在我们的 issue tracker 里找出 20 名最沮丧的评论者

然后它会巧妙地组合 Linear MCP 和 Jev 之类的东西来完成这项分析，就在 Pi 内部，完全不浪费上下文。

[会话回放：Pi 会话的压缩回放，静态文本见下](https://earendil.com/static/posts/you-said-no-mcp/codemode-replay.json)

```
> Use typesafe/jev via codemode to find the most frustrated people on our issue tracker

I'll pull the open issues from Linear and let Jev rate the tone of each thread, four at a time.

codemode
const { issues } = await tools.mcp__linear__list_issues({
  team: "Pi", state: "open", limit: 250,
});
const jev = await models.getModelOfType(
  "classifier", "cloudflare-workers-ai", "typesafe/jev",
);
const questions = {
  frustration: {
    type: "choice",
    instructions: "Judge ONLY the emotional tone of the people writing. " +
      "Ignore how severe the bug is.",
    criteria: {
      none: "Neutral, factual, or friendly, even about a serious bug",
      mild: "Explicit annoyance, impatience, or disappointment",
      high: "Clearly angry, exasperated, sarcastic, or fed up",
    },
  },
};

const results = [];
let next = 0;
async function worker() {
  while (next < issues.length) {
    const issue = issues[next++];
    const { comments } = await tools.mcp__linear__list_comments({
      issueId: issue.identifier,
    });
    const c = await models.classify(jev, { state: { ...issue, comments }, questions });
    results.push({ id: issue.identifier, title: issue.title, ...c.answers.frustration });
  }
}
await Promise.all([worker(), worker(), worker(), worker()]);
store("frustration", results);

const score = (r) => r.probabilities.mild * 0.5 + r.probabilities.high;
const counts = {};
for (const r of results) counts[r.choice] = (counts[r.choice] ?? 0) + 1;
const flagged = results.filter((r) => r.choice !== "none");
flagged.sort((a, b) => score(b) - score(a));
return {
  total: results.length,
  counts,
  flagged: flagged.map((r) => `${r.id} ${r.title}`),
};

... (331 earlier calls)
✓ mcp__linear__list_comments {"issueId":"PI-4714"} 255ms
✓ mcp__linear__list_comments {"issueId":"PI-3200"} 354ms
✓ models.classify cloudflare-workers-ai/typesafe/jev 756ms
✓ models.classify cloudflare-workers-ai/typesafe/jev 750ms

{
  "total": 167,
  "counts": {
    "none": 156,
    "mild": 11
  },
  "flagged": [
    "PI-7740 TUI after /reload does not follows custom tool's re…",
    "PI-9566 context size defaults to 128k despite the real size…",
    "PI-10031 Pi sporadically stuck in \"Working...\" when thinking…",
    "PI-4714 [feature] /update TUI command instead of pi update",
    "PI-5916 Support provider extensions with model aliases and…",
    "PI-7547 [Windows] [sink-thread] How do you use Pi on window…",
    "PI-6907 Add an Installation section to the README",
    "PI-6212 Proposal: Bedrock path should honor `compat.forceAd…",
    "PI-9932 before_agent_start: forced system prompt keeps tool…",
    "PI-7730 High CPU usage on Mac OS with long session",
    "PI-6600 pi update --extensions and npm scripts: npm 11.16.0…"
  ]
}

Most of the tracker is calm. Jev rated 156 of the 167 open issues as neutral, 11
as mildly frustrated and none as highly frustrated.

The clearest cases:

- PI-6907 no installation section in the README (“It's frustrating”) - PI-10031
Pi gets stuck on “Working...” after pressing Esc during thinking - PI-4714 a
/update command request (“a pain in the butt”) - PI-7730 high CPU usage on macOS
in long sessions

The per-issue verdicts are stored in codemode under frustration, so I can dig
into any of them without fetching the issues again.
```

一次此类 Pi 会话的压缩回放。

 

关于 Jev 和 Codemode 之类的东西，我们以后还有更多要说，但我们希望这篇文章能作为一个例子，说明随着世界不断演化，我们如何持续地、用心地调整和更新 Pi。
