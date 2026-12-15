---
title: "OpenCode Reloaded：热重载与插件的状态变换"
linkTitle: "Reloaded 热重载"
date: 2026-09-21
originalTitle: "OpenCode Reloaded"
sourceUrl: "https://anoma.ly/notes/opencode-reloaded/"
altUrls: []
publisher: "Anomaly"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [扩展机制, 上下文工程]
products: [opencode]
---

{{< source-info >}}

**收录说明**：取自 Anomaly 团队官方笔记站 anoma.ly 的正文。该页把文字拆成逐词 span 排版，用脚本按词还原为文本，行内链接保留；正文中的示意图与代码块的文件名标签未保留。

**内容摘要**：文章讲 OpenCode 2 让配置修改、MCP server 接入、插件编写的变化立即在所有会话生效，无需退出、输入 `/reload` 或新开会话，也不破坏缓存。先展示反例：插件直接原地改共享 model catalog 时，models.dev 插件每小时刷新会覆盖 provider-policy 插件的禁用；改用 `catalog.updated` 事件重放后，limits 插件每次重建都把模型输出上限再减半，128K 会变成 64K 甚至四分之一。解决办法是插件通过 `ctx.catalog.transform` 注册变换函数，OpenCode 按顺序把空 catalog 依次穿过这些函数，每次重建都从空开始、每个变换只运行一次。catalog 只是 State 抽象的一个实例，skills、commands、agents、tools、MCP servers、formatters 都建立在 State 上（`transform` 注册变换、`reload` 从零重建）；插件文件被创建、编辑、删除时由内置插件监听文件系统，编辑视为先删除再重跑，受影响的 State 重建，所有会话看到结果。

**保留理由**：完整给出「注册并回放变换函数」的 State 设计，以及它如何消除插件间覆盖和重复执行，是理解扩展机制、配置可重放性与热重载实现的一手材料。

---

让我们来聊聊*热重载*（hot reloading）那种微妙的愉悦。它让我们免于诸多琐碎的费劲——在本可舒舒服服地纹丝不动的时刻，却要去按 ⌘R。在人的头脑中，哪怕最微不足道的阻碍与*完全没有任何阻碍*之间的鸿沟也是无限的。

因此，在 [OpenCode 2](https://opencode.ai/) 中，我们费尽心思让所有重载尽可能地「热」。

OpenCode 可以编辑自己的配置、连接 MCP 服务器、编写插件，任何更改都会立即在每个会话中生效。它可以为自己创建一个工具，并在同一个回合中调用它——无需退出、输入 `/reload`、开启新会话，当然也无需[让缓存失效](https://x.com/kitlangton/status/2075749116760457346)。

## 问题

OpenCode 的环境（其模型、工具、智能体、技能等）由插件组装而成。它的许多默认行为都位于内置插件中。而亲爱的读者，你还可以安装额外的插件、编写自己的插件，或者让 OpenCode 为你写一个。

例如，一个内置插件会用来自 [models.dev](https://models.dev) 的数据填充模型目录（model catalog）。在 OpenCode 运行期间，它定期刷新这些数据，以跟上越来越快的模型发布速度。

多个插件如何协调对同一个目录的修改？让我们从一个朴素的实现开始，并在它以某种方式失灵的过程中一起改进它。

第一次尝试，我们让插件通过每个插件都会收到的 ctx 参数直接访问共享的模型目录。它们可以随意伸手进去重新排布：添加模型、替换模型或修改其设置。

```
export async function modelsDev(ctx) {
  const load = async () => {
    const providers = await fetchModelsDev() 

    for (const provider of Object.values(providers)) {
      ctx.catalog[provider.id] = provider 
    }
  }

  await load()
  setInterval(load, 60 * 60 * 1000) 
}
```

它从 models.dev 获取所有最新的提供商数据，并将其写入模型目录。这在启动时执行一次，此后每小时执行一次。

唉，这里已经有一个 bug 了。如果 models.dev 移除某个提供商，它会永远留在我们的目录里，因为我们不会清理缺失的条目。但在修复它之前，让我们先把事情弄得更糟一些。

这是另一个修改目录的插件。它会禁用某些提供商的模型，也许是为了配合某项无聊的公司政策。

```
export async function providerPolicy(ctx) {
  const excludedProviders = new Set(["perinium", "sphinctral"])

  for (const provider of Object.values(ctx.catalog)) {
    if (!excludedProviders.has(provider.id)) continue

    for (const model of Object.values(provider.models)) {
      model.disabled = true
    }
  }
}
```

启动时，它们按顺序运行。首先，models.dev 插件填满目录；然后我们的政策插件禁用受限的模型。到目前为止还不错。

然而，当刷新定时器触发时，models.dev 插件会用全新的值完全替换那些提供商记录，无意中撤销了我们的政策插件所做的一切。

为了解决这个问题，让我们让 models.dev 插件在每次刷新时发出通知，并让我们的政策插件监听该通知，在每次刷新后再次禁用这些模型。

```
export async function providerPolicy(ctx) {
  await ctx.event.on("catalog.updated", () => {
    disableProviders(ctx.catalog)
  })

  disableProviders(ctx.catalog)
}

function disableProviders(catalog) {
  const excludedProviders = new Set(["perinium", "sphinctral"])

  for (const provider of Object.values(catalog)) {
    if (!excludedProviders.has(provider.id)) continue

    for (const model of Object.values(provider.models)) {
      model.disabled = true
    }
  }
}
```

事情开始变得复杂了。我们现在有一个后台进程在修改目录，另一个插件在响应这些更改。我们还必须确保在政策插件运行之前，没有人读取到新鲜的目录。

即使我们把这一切都理顺了，我们也只是侥幸让政策插件重新运行而已，因为禁用一个已经禁用的模型不会有任何效果。它是幂等的。不妨换个角度，考虑一个把每个模型的输出上限减半的插件——输出上限即模型在单次回复中最多可以生成的 token 数。

```
export async function limits(ctx) {
  await ctx.event.on("catalog.updated", () => {
    halveLimits(ctx.catalog)
  })

  halveLimits(ctx.catalog)
}

function halveLimits(catalog) {
  for (const provider of Object.values(catalog)) {
    for (const model of Object.values(provider.models)) {
      model.limit.output /= 2
    }
  }
}
```

假设另一个插件 local-model.ts 添加了几个运行在你本机上的模型。仿照我们的政策插件的做法，我们在每次目录更新后重新运行 halveLimits 以捕获新增的模型，但它也会把我们已处理过的模型再次减半。它们的上限现在只剩最初的四分之一了。

如果沿着这条路走下去，每个插件都必须跟踪其他所有插件做了什么。这会变成一团无法理清的烂摊子。

这些 bug 有相同的原因。插件在原地修改共享的目录，因此结果取决于每个插件运行了多少次以及运行的顺序。让我们看看我们在 OpenCode 中是如何解决这个问题的。

## 解决方案

与其和这团纠缠不清的命令式操作较劲，如果插件可以描述它的更改，并让 OpenCode 决定何时应用，岂不是更好？

我们就是这么做的。每个插件交给 OpenCode 一个目录变换函数；OpenCode 将它们按顺序保存，并依次让一个空目录穿过每一个变换函数。

目录从空开始。`models-dev.ts` 填入 OpenAI 和 Sphinctral，`local-model.ts` 添加我们的两个本地模型，`provider-policy.ts` 禁用 Sphinctral，`limits.ts` 把每个输出上限减半，128K 变成 64K。然后最终的目录就出来了。

现在每个插件只负责自己的更改，而 OpenCode 负责处理何时运行以及以什么顺序运行。以下是重构后的 provider-policy.ts。注意 ctx.catalog 不再是目录本身，而是目录的一个句柄，插件把它的模型禁用操作注册为一个变换：

```
export async function providerPolicy(ctx) {
  const excludedProviders = new Set(["perinium", "sphinctral"])

  await ctx.catalog.transform(catalog => {
    for (const provider of Object.values(catalog)) {
      if (!excludedProviders.has(provider.id)) continue

      for (const model of Object.values(provider.models)) {
        model.disabled = true
      }
    }
  })
}
```

## 重载

以前，插件可以随时以任何方式自由地修改目录。现在它们预先注册变换。但有了这种架构，models.dev 插件如何按每小时一次的节奏更新目录呢？

它调用 `ctx.catalog.reload()`，这会创建一个新的空目录，让它流经各个变换，然后发布结果。请看：

```
export async function modelsDev(ctx) {
  let providers = await fetchModelsDev() 

  await ctx.catalog.transform(catalog => { 
    for (const provider of Object.values(providers)) {
      catalog[provider.id] = structuredClone(provider)
    }
  })

  setInterval(async () => {
    providers = await fetchModelsDev() 
    await ctx.catalog.reload() 
  }, 60 * 60 * 1000)
}
```

该插件获取提供商数据，并注册一个闭包引用该数据的变换。每小时它重新获取数据，替换该变量，并调用 `ctx.catalog.reload()`。变换本身从不改变，但它在运行时读取 `providers`，因此下一次重建会拾取最近一次获取到的数据。

因为每次重建都从空目录开始，并且每个变换按顺序恰好运行一次，所以刷新不再能撤销政策，从 models.dev 消失的提供商也会随之从目录中消失，而对上限减半只会执行一次。

### 状态

目录并没有什么特别之处。它只是一个小型 State 抽象的实例，OpenCode 中的每个注册表都建立在这个抽象之上：技能、命令、智能体、工具、MCP 服务器、格式化器。

```
const skills = State.create({
  initial: () => new Map(),
  notify: () => bus.publish(Skill.Updated),
})

await skills.transform(skills => skills.set(mySkill.id, mySkill)) // replays on rebuild
await skills.reload() // rebuild now, notify every listener
```

State 有两个方法：transform 注册变换，reload 从头重建值。

## 添加、编辑与移除插件

除了插件内部的重载（比如我们刷新目录的例子）之外，我们还必须对插件文件本身被创建、编辑或删除立即作出响应。这只是在 State 抽象之上的一层薄薄的封装。

当新的插件被写入文件系统时，OpenCode 会运行它，并跟踪每个注册的变换，将其与该插件关联起来。文件监听由另一个内置插件完成。

之后，如果该文件被删除，它注册的一切都会被丢弃，受影响的 State 会在没有它的情况下重建。编辑插件相当于先删除再重新运行一次：旧版本的变换被丢弃，新版本运行并注册自己的变换，重建时会转而拾取这些新变换。无论哪种情况，每个会话都能看到结果。

## 结语

就是这样。核心思想是注册并回放变换函数。它简单而可靠，因为给定相同的初始状态和相同的数据，运行相同的变换序列总是产生相同的结果。配置、MCP 服务器和插件都以相同的方式重载，因为它们都是 State。

这就是它的全部工作原理，省略了一些细节。当然，如果你想知道剩下的部分，OpenCode 完全[开源](https://github.com/anomalyco/opencode)。

### 附言

如果你已经读到这里，我想一吐为快。在这篇文章中，我大体上克制住了使用函数式编程术语的冲动。但当我们最初考虑这个设计时，我突然意识到：自同态（endomorphism）本质上具有幺半群（monoid）结构。

事实上，我对任何愿意听的人大喊这件事。自同态本质上就是幺半的，我会尖叫着说——在杂货店里，对收银员，对拴在外面的狗，对 Dax，在太多、太长的碰头会上。而且这千真万确，不是吗？自同态本质上就是幺半的？
