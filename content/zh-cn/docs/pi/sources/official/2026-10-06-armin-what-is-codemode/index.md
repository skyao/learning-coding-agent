---
title: "什么是 Codemode"
linkTitle: "Codemode 是什么"
date: 2026-10-06
originalTitle: "What is Codemode"
sourceUrl: "https://lucumr.pocoo.org/2026/10/6/codemode/"
author: "Armin Ronacher"
publisher: "lucumr.pocoo.org（Armin Ronacher 个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [Agent 循环, 扩展机制]
products: [pi]
dateNote: "date 取文章地址中的日期。"
---

{{< source-info >}}

**收录说明**：直接下载作者博客提供的 Markdown 版本（文章地址加 `.md`）；唯一的一级标题改为普通文本，正文中的相对链接改为绝对地址，保留代码示例、折叠块和文末链接引用定义。原文存为 original.md。已翻译。

**内容摘要**：Armin Ronacher 回顾自己此前主张不要把自定义工具或 MCP 服务器加载进上下文、而应多用脚本（《Code Is All You Need》《MCP needs code》），并说明 Pi 1.0 通过 Codemode 加入了 MCP 支持。文章区分运行 harness 的「大脑」和执行 bash/工具的「手」（Pi 称之为 execution environment），指出两者运行在不同文件系统且信任级别不同，例如 Gondolin 沙箱只隔离 bash 而不隔离 harness；Codemode 运行在 harness 侧的独立沙箱中，在 Pi 里是 QuickJS + WASM，无网络、无文件系统、无计时器且内存受限，只能通过调用工具接触外部，名称来自 Cloudflare。Codemode 让模型在 LLM 上下文之外组合工具调用、并发执行，并可通过 `store()` 把状态存入会话转录（保存在 harness 宿主机而非沙箱），Pi 还通过它暴露图像生成、Jev 等分类器模型以及 MCP 工具，默认只在启用 MCP 时开启。文章指出当前 MCP 采用 Codemode 的问题：在 MCP 服务器内再嵌 Codemode 造成双层 JSON 转义且内层代码不能调用外层工具；并希望 MCP 提供结构化内容（`outputSchema`）、一致的结果、大二进制数据支持和可组合的工具搜索。结尾认为 Codemode 的持久性较难（或可借鉴持久工作流引擎的快照，或考虑 Starlark），图像、二进制数据和小模型支持仍有待完善。

**保留理由**：作者本人对 Codemode 设计动机、harness 与 execution environment 边界、Pi 中 QuickJS+WASM 沙箱限制的一手阐述，补充了官方文档未展开的「为什么」，并记录了对 MCP 生态的批评与改进建议。

---

什么是 Codemode

一年多前，我在这里写过几篇文章，建议人们不要把自定义工具（或 [MCP][mcp] 服务器）加载进上下文，而应该多使用脚本。最重要的是，我写了《[Code Is All You Need][code-is-all-you]》，也写了《[MCP needs code][mcp-needs-code]》。在 Pi 1.0 中，我们现在通过 Codemode 加入了 MCP 支持，这在某种程度上是期待已久的，但对一些人来说也可能有些意外。所以我想在这个博客上分享一些更新后的想法，谈谈这一切意味着什么。

## 什么是工具

当一个像 Pi 这样的 harness 为 LLM 提供可调用的工具时，它会提供一些工具定义，这些定义随后在服务端转换为某种 token 结构。模型是否被鼓励调用某个工具，是强化学习过程的结果。如果想了解更多，[我之前写过][i-wrote-about-before]这方面的内容。

我们强烈倾向于 CLI 和 bash 的原因之一，是它让调用易于组合，而且模型在训练时也已经学会了文件系统如何工作。因此当它调用像 `echo foo > /tmp/test.txt` 这样的工具时，模型也会学到：在那次工具调用之后，`/tmp` 中现在有一个名为 `test.txt` 的文件。

然而 bash 有一个根本限制：它只能组合会运行的程序。而有些东西不是程序，而是 LLM 的原生工具，并且它们可以说必须是原生的。

最明显的例子是 `read` 或 `view_image`。如果多模态模型需要读取图像，它不能为此使用 `cat`，因为 harness 需要把实际的图像载荷注入到 LLM 的协议中。

另一个相当生动的例子是子智能体（sub agents）。为了生成和编排子智能体，很难避免使用 harness 提供的工具。理论上 agent 可以提供一个通过环境变量和 Unix socket 与外部 harness 通信的 CLI 工具，但这是相当粗糙的做法。而且它还有另一个问题，那就是代码在哪里运行。

## 大脑与手

为了更好地理解这一点，需要多想一想所有这些组件都在哪里运行。通常实际上涉及两个不同的系统。第一个是大脑，即 harness：它运行在一台机器上，并且是受信任的。第二个*通常*是同一台机器，但实际上它是工具执行的地方：手。在 Pi 中我们现在称之为执行环境（execution environment），但你可以把它想成所有操作的目标。

对我们来说至关重要的是，harness 这个大脑和运行 bash、执行工具的目标环境之间有一条分界线。

把这个东西一分为二会带来一些非常重要的后果。首先，这意味着它们运行在不同的文件系统上，并且有不同的信任级别。例如，如果你使用[像 Gondolin 这样的][like-gondolin]沙箱方案，你的 bash 内容会被妥善地沙箱化，但 harness 本身不会。

## 编排 harness

这就引出了 Codemode 真正做的事情：它是 LLM 在 harness 一侧表达和编排复杂操作的方式，而不是在执行环境一侧。Codemode 运行在 harness 中，处在它自己的沙箱里。在 Pi 的情况下，它运行在 WASM 运行时中的 QuickJS 里，并带有刻意的限制：没有网络、没有文件系统、没有计时器、内存受限。唯一的途径是调用更多工具。你也可以设想 Codemode 同样可以运行 Scheme 或其他某种语言。

如果你不熟悉 Codemode，它基本上只是一种在某种语言内部发出工具调用的方式，在我们的情况下是 JavaScript。这让你可以不必经过 LLM 的上下文来组合这些调用。命名的功劳归于我们的朋友 Cloudflare，[是他们创造了这个词][who-coined-it]。

例如，如果你作为普通的 LLM 工具调用发出一个 bash 调用，我们只会把末尾的 2000 行放进上下文；如果 agent 想要更多，它需要自己去查看溢出文件。然而如果 agent 通过 Codemode 发出该调用，那么 Codemode 一侧会以结构化方式收到更大的输出。

最重要的是，因为 Codemode 是 JavaScript，agent 可以表达并发操作和基本的工作流。你现在看到 agent 使用它的一种常见方式是：先探测某个工具响应中的 5-10 个项目以了解它长什么样，然后写一个 Codemode 脚本处理接下来的 n 个项目。

Codemode 还允许你把状态扔进转录中！这意味着一次 Codemode 调用可以暂存数据，会话中的下一次调用可以再次加载它们。并且请记住：这位于 harness 宿主机上，而不是沙箱中。

在 Pi 的情况下，Codemode 还允许你发出那些在 Pi 传统界面中自然没有意义的调用。例如，如果你想用图像模型生成图像，或者想用一次性分类器模型对某些文本分类，这些 Pi API 通过 Codemode 暴露，而不是通过普通工具暴露——通过普通工具它们只会浪费上下文。

## 它看起来是什么样

既然我们已经聊了很多，可能值得更具体一些。让我们走一遍我最近 Pi 会话中的一些 Codemode 调用。请注意，这些代码没有一行是人写的。它们来自真实的 Pi 会话，只是为了方便观看重新缩进了。agent 会自动开始使用 Codemode，要么因为这是一个模型本来就会自然选择该工具的任务，要么因为用户要求它这样做。

注意，在 Pi 中 Codemode 默认只在启用 MCP 时才启用，但你可以在设置中用 `"defaultTools": ["+codemode"]` 打开它。只要让 Pi 帮你启用即可。

### 生成图像

让我们从简单的图像生成开始。图像生成是 Pi 在 AI SDK 核心中支持的功能，但它不是 agent 可以使用的工具。过去使用图像模型的唯一方式是写一个专门的扩展，或者让 agent 自己运行 node 并使用内部图像 API。然而因为我们在 Codemode 中暴露了相当多的内部模型 API，这意味着 agent 可以使用它：

```javascript
const [painter] = await models.getAvailableOfType("image");
const result = await models.generateImages(painter, {
  input: [{ type: "text", text: "A cute little puppy sitting on a grassy " +
    "lawn, soft natural light, photorealistic" }],
});
if (result.stopReason !== "stop") return result.errorMessage;

for (const block of result.output) {
  if (block.type === "image") image(block);
  else text(block.text);
}
```

注意，对 `image()` 的调用会把图像作为图像内容发回给 LLM。在 harness 一侧，它会直接把它送入 agent，同时作为临时 artifact 写到磁盘上，以防 agent 想把这个图像传回给 bash。

### 分类事物

类似的情况也适用于像 [Jev][jev] 这样的分类器模型。它们也不容易通过典型的工具融入 agent 的工作流。但 Codemode 不是提供一个专门的工具，而是直接让 agent 伸手进入 AI SDK 并调用它们。在这里你可以看到 Jev 如何用于批量处理 GitHub issue，以做快速的情感分析：

```javascript
const jev = await models.getModelOfType("classifier", "typesafe", "jev-latest");
const r = await tools.bash({
  command: "gh issue list --state open --limit 100 " +
    "--json number,title,body,comments",
});
const issues = JSON.parse(r.output);

const results = await Promise.all(issues.map(async (issue) => {
  const res = await models.classify(jev, {
    state: {
      title: issue.title,
      body: (issue.body || "").slice(0, 4000),
      comments: issue.comments.slice(-5).map(c => c.body.slice(0, 800)),
    },
    questions: {
      sentiment: {
        type: "choice",
        instructions: "What is the overall sentiment of the author towards pi?",
        criteria: {
          positive: "Appreciative, happy, constructive praise",
          neutral: "Matter-of-fact report or request without emotion",
          negative: "Frustrated, annoyed, upset, or angry",
        },
      },
      frustration: {
        type: "score",
        instructions: "How frustrated is the reporter?",
        criteria: ["not at all", "mildly", "clearly frustrated", "very angry"],
      },
      kind: {
        type: "choice",
        instructions: "What kind of issue is this?",
        criteria: {
          bug: "Bug report or regression",
          feature: "Feature request or enhancement",
          question: "Question or support request",
          other: "Docs, discussion, meta, spam",
        },
      },
    },
  });
  if (res.stopReason !== "stop") {
    return { n: issue.number, title: issue.title, error: res.errorMessage };
  }
  return { n: issue.number, title: issue.title, ...res.answers };
}));

store("sentiment_results", results);
return results
  .filter(r => !r.error)
  .sort((a, b) => b.frustration.score - a.frustration.score)
  .slice(0, 12)
  .map(r => `#${r.n} ${r.frustration.score.toFixed(2)} [${r.kind.choice}] ${r.title}`);
```

注意在上面的例子中我们还调用了 `store()`，它把那次执行的结果倾倒进会话转录中。Codemode 的未来调用因此可以在需要时读回该结果。

这里的 `Promise.all` 没问题，因为 Pi 自己把并发工具执行的总数限制为四个，并为其余的执行维护一个队列。

一个更大胆的例子是使用 Jev 驱动游戏引擎以用于调试：

<details><summary>使用 Jev 进行游戏调试的 Codemode</summary>

在这里，它知道我的 `tankctl` 命令，并快速为自己围绕它构建了一个最小 harness，来驱动游戏循环以帮助用户调试问题。注意它如何构建了一个 30 步的循环，每一步都先回到游戏引擎获取当前情况的文本转储，然后询问 Jev 决定下一步做什么：

```javascript
const jev = await models.getModelOfType("classifier", "typesafe", "jev-latest");
const tank = async (cmd) =>
  (await tools.bash({ command: `tools/tankctl "${cmd}"` })).output;
await tank("start --map assets/maps/night_arena.map");

const questions = {
  action: {
    type: "choice",
    instructions: "You control the tank '@' in a top-down tank game. " +
      "Choose the best next action.",
    criteria: {
      attack: "an enemy has line of sight to you and you can fire at it",
      approach: "no enemy has line of sight; drive toward the nearest enemy",
      dodge: "an enemy shot is heading at you and will hit soon",
      powerup: "a powerup is close and no enemy threatens you",
    },
  },
};

function commandFor(choice, st) {
  const p = st.player;
  const enemy = st.enemies.filter(e => !e.dead)
    .sort((a, b) => (b.los - a.los) || (a.dist - b.dist))[0];
  if (choice === "attack" && enemy) {
    return `fire_at tank ${enemy.id}; frames 30 until clear,damage,kill`;
  }
  if (choice === "dodge") {
    // move perpendicular to the closest incoming shot
    const s = st.projectiles.filter(s => !s.yours)
      .sort((a, b) => a.eta - b.eta)[0];
    const dir = s && Math.abs(s.vel[0]) > Math.abs(s.vel[1])
      ? (p.pos[1] > s.pos[1] ? "+down" : "+up")
      : (p.pos[0] > (s ? s.pos[0] : 0) ? "+right" : "+left");
    return `input ${dir}; frames 20 until damage; input stop`;
  }
  const powerup = st.powerups.filter(u => u.available)
    .sort((a, b) => a.dist - b.dist)[0];
  if (choice === "powerup" && powerup) {
    return `goto ${powerup.pos[0]} ${powerup.pos[1]} 180`;
  }
  return enemy ? `goto ${enemy.pos[0]} ${enemy.pos[1]} 90` : null;
}

const log = [];
for (let step = 0; step < 30; step++) {
  const st = JSON.parse(await tank("state"));
  if (st.state !== "playing") break;
  const threats = st.projectiles
    .filter(s => !s.yours && s.miss_dist < 1.5 && s.eta < 1.5)
    .map(s => `incoming shot dist ${s.dist} eta ${s.eta}s`)
    .join("\n") || "no incoming shots";
  const r = await models.classify(jev, {
    state: { map: await tank("view 8"), threats, hp: st.player.hp },
    questions,
  });
  if (r.stopReason !== "stop") {
    log.push(`#${step} classifier error: ${r.errorMessage}`);
    break;
  }
  const choice = r.answers.action.choice;
  const cmd = commandFor(choice, st);
  if (!cmd) break;
  log.push(`#${step} hp=${st.player.hp} ${choice} -> ${await tank(cmd)}`);
}
return log.join("\n");
```

</details>

### 调用 MCP 服务器

最后，Codemode 显然非常适合调用 MCP 服务器。而且因为我们实际上没有把任何 MCP 工具暴露给 LLM，agent 首先使用提供的 API 在 Codemode 内部发出工具搜索，以发现它能用已连接的服务器做什么。这种渐进发现的形式让整个 MCP 业务在今天足够多的用例中运转得相当好。

例如在这里你可以看到 agent 直接就去用 Sentry MCP，甚至没有先发现工具，大概是因为它在 RL 过程中已经学会了 Sentry MCP 长什么样。但它从我们注入系统提示的内容中得知 Sentry 服务器一开始就是可用的。它在这里并不是完全在猜。

```javascript
const orgs = await tools.mcp__sentry__find_organizations({});
const { organizations } = orgs.structuredContent;
const results = await Promise.allSettled(organizations.map(org =>
  tools.mcp__sentry__find_projects({
    organizationSlug: org.slug,
    regionUrl: org.regionUrl,
  })
));
return organizations.map((org, i) => {
  const r = results[i];
  if (r.status !== "fulfilled") return { org: org.slug, error: String(r.reason) };
  if (r.value.isError) return { org: org.slug, error: r.value.content };
  return {
    org: org.slug,
    projects: r.value.structuredContent.projects.map(p => p.slug),
  };
});
```

## 现代 MCP 是一场硬仗

我真的很不想在这里过多谈论 MCP，但 MCP 事实上是一个从 Codemode 中获益良多的协议。部分问题在于，实践中 MCP 常常面向（还？）没有使用 Codemode 的 harness。但潮流正在转变。与此同时，一个临时的拐杖是按照 Cloudflare 的做法，在 MCP 服务器内部再做 Codemode。但现在我们有了 Codemode 中的 Codemode，这非常糟糕。它意味着双重 JSON 转义，小模型很容易被搞糊涂，而且内层代码无法调用外层工具。因此例如如果你在 Pi 中使用 Cloudflare MCP 服务器，agent 需要写 JavaScript 并把它通过更多 JavaScript 送进去。这真的不是最优的，但事情会是这样也可以理解：

```javascript
const accRes = await tools.mcp__cloudflare__execute({
  code: `async () => {
    const r = await cloudflare.request({ method: "GET", path: "/accounts" });
    return r.result.map(a => ({ id: a.id, name: a.name }));
  }`,
});
const accounts = JSON.parse(accRes.content.map(c => c.text).join(""));

const out = [];
for (const account of accounts) {
  const r = await tools.mcp__cloudflare__execute({
    account_id: account.id,
    code: `async () => {
      const r = await cloudflare.request({
        method: "GET",
        path: \`/accounts/\${accountId}/workers/scripts\`,
      });
      return r.result.map(s => ({ id: s.id, modified: s.modified_on }));
    }`,
  });
  out.push({ account: account.name, workers: r.content.map(c => c.text).join("") });
}
return out;
```

## MCP 的期望

最后收尾：Codemode 今天与 MCP 配合得有多好？嗯……并不特别好。这是因为 MCP 服务器还没有真正面向使用 Codemode 的 harness（不过到这个阶段我认为大多数 harness 都支持它了）。

要让这一点运作良好，有一些建议：

* **结构化内容：** Codemode 希望调用返回格式良好的 JSON。所以这需要从服务器返回，而许多服务器还没有这样做。MCP 中的 `outputSchema` 系统非常适合这一点。
* **一致的结果：** 一个有趣的失败案例是 MCP 服务器返回不一致的数据。例如因为它试图根据结果集中有多少项来优化 token。这可能导致最初用 5 个项目进行探测成功，但随后在服务器返回最大批量大小时失败。
* **大型二进制数据：** 今天 MCP 还不支持大型二进制数据，所以相当多真正有趣的用例还完全无法良好运作。你最终会得到各种奇怪的变通方法，例如用预签名 URL 允许文件上传随后通过非 MCP 渠道发生。
* **可组合的工具搜索：** MCP 服务器可能比 MCP 客户端更清楚哪个工具适合某个任务。但今天没有好的机制让 harness 把工具搜索分发到多个 MCP 服务器。这全都是涌现行为，而且扩展到多个活动服务器时效果不好。

## Codemode 的未来

那么这把我们带到了哪里？这是否推翻了我一年前鼓励使用 CLI 时写的东西？我不这么认为。事实上，从我的角度看，MCP 生态系统已经领会了我们一年前指出的确实有效的东西：代码。但 Codemode 超越了 MCP，因为它可以在 harness 内部充当一个有能力的机制，为 agent 表达更多自由。

然而还有一些我们仍需要弄清楚的事情。其一，Codemode 的持久性更棘手。我们可能必须在这里采纳一些持久工作流引擎的想法来快照调用。或者，鉴于 Starlark 的确定性本质，像 Starlark 这样的语言可能是比 JavaScript 更好的组合语言。

图像、二进制数据，以及这种模式无法在更小的模型上工作，也是需要充实的地方。所以它肯定还不是一个完美的解决方案，但它是一个相当有用的模式，我期望我们会更多地利用它。

[mcp]: https://en.wikipedia.org/wiki/Model_Context_Protocol
[code-is-all-you]: https://lucumr.pocoo.org/2025/7/3/tools/
[mcp-needs-code]: https://lucumr.pocoo.org/2025/8/18/code-mcps/
[i-wrote-about-before]: https://lucumr.pocoo.org/2026/7/4/better-models-worse-tools/
[like-gondolin]: https://earendil-works.github.io/gondolin/
[who-coined-it]: https://blog.cloudflare.com/code-mode/
[jev]: https://typesafe.ai/
