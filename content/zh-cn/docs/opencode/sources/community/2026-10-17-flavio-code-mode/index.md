---
title: "OpenCode Code Mode 解析：用 JavaScript 替代重复工具调用"
linkTitle: "Code Mode 解析"
date: 2026-10-17
originalTitle: "OpenCode Code Mode explained: JavaScript instead of repeated tool calls"
sourceUrl: "https://flaviocopes.com/opencode-code-mode/"
altUrls: []
author: "Flavio Copes"
publisher: "flaviocopes.com"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [Agent 循环, 安全]
products: [opencode]
updatedAt: "2026-11-04"
---

{{< source-info >}}

**收录说明**：直接下载网页后抽取正文；删去作者、更新时间与标签行。原文 2026-11-04 更新。

**内容摘要**：2026 年 10 月 17 日发布（11 月 4 日更新），讲解 OpenCode v2 中的 Code Mode。Code Mode 让智能体写一段短 JavaScript，在脚本里调用工具并处理结果再回复；文中用商品目录的 `get_product` 举例：顺序调用四次要把四条完整记录都送回模型，脚本用 `Promise.all` 批量取回后只返回库存低于 5 的商品。该能力通过 `execute` 工具暴露，解释器实现 JavaScript 的一个子集（`packages/codemode`），脚本内没有文件系统访问、import、定时器与 fetch，也不能安装包，v2 中 MCP 服务器默认包含在 tools 命名空间下。文章提醒：允许 `execute` 并不等于批准会话目录里的所有工具，内置与 MCP 工具被调用时仍各自检查权限；`Promise.all` 中一个请求失败会整体拒绝，但不会撤销已成功的调用，写操作应配幂等键或拆成发现、预览、写入三步。作者建议主要用在只读场景，发布、创建 issue 一类写入仍逐次批准。

**保留理由**：用可运行的对照示例量化 Code Mode 与逐次工具调用的差别，并列出解释器缺少哪些能力、部分失败和权限边界如何表现，这些操作性细节官方发布说明里不会展开。

---

OpenCode Code Mode 解析：用 JavaScript 替代重复工具调用

了解 OpenCode Code Mode 如何把工具调用组合进 JavaScript，批处理何时有帮助，以及权限、错误和副作用仍然需要注意的地方。

Code Mode 让 OpenCode 智能体可以编写一段简短的 JavaScript 程序，在回复你之前调用工具并处理其结果。我也试过 [Claude Code 中的 Code Mode](https://flaviocopes.com/claude-code-code-mode/)。

假设你需要比较来自某个服务的少量记录。在常规工具调用下，模型请求一条记录，读取完整响应，然后请求下一条。使用 Code Mode，它把这种重复工作放进一个小脚本中，只取回最终的比较结果。服务仍然处理相同的请求，但落到对话中的原始数据少得多。

Code Mode 是 [OpenCode v2](https://flaviocopes.com/opencode/) 的一部分。让我们通过一个小型目录示例走一遍两种方法，然后看看在让脚本修改真实数据之前应该检查什么。

## 工具调用是对一项操作的请求

模型无法直接触碰你的文件系统或调用你的服务。相反，编码应用暴露一组工具，每个工具都有名称、描述和输入模式。

当模型想要读取文件时，它发送一个工具调用请求。应用运行该工具并将输出交回，以便模型决定下一步做什么。

当每一步都依赖上一步时，这种来回是合理的。读取一个失败的测试，检查其背后的代码，然后决定如何修复它。在看到第二步发现了什么之前，你无法规划第三步。

重复同样的独立读取则是另一回事。如果你已经知道自己需要四条记录，那么在第一次获取和第二次获取之间，模型没有什么需要思考的。

## 同样的工作，两种方式

想象一个名为 `get_product` 的目录工具。你向它传入一个产品 ID，它返回一个包含 `id`、`name` 和 `stock` 的对象。

假设我们想找出这四个虚构产品中哪些剩余少于五件：

| ID | 产品 | 库存 |
| --- | --- | --- |
| notebook | Notebook | 18 |
| pencil | Pencil | 3 |
| mug | Mug | 0 |
| bag | Bag | 12 |

在常规的顺序循环中，智能体像这样逐步处理它们：

```
Model: call get_product({ id: "notebook" })
Tool: { id: "notebook", name: "Notebook", stock: 18 }

Model: call get_product({ id: "pencil" })
Tool: { id: "pencil", name: "Pencil", stock: 3 }

Model: call get_product({ id: "mug" })
Tool: { id: "mug", name: "Mug", stock: 0 }

Model: call get_product({ id: "bag" })
Tool: { id: "bag", name: "Bag", stock: 12 }

Model: Pencil and Mug have fewer than five units.
```

一些模型和客户端已经可以在单轮中发出多个常规工具调用。Code Mode 更进一步，让模型用代码编写过滤和控制流，包括依赖早期结果的后续调用。

在 Code Mode 内部，确切的工具名称和返回结构来自你的会话所发现的内容。如果我们的目录工具显示为 `tools.catalog.get_product`，智能体可以改为运行一段简短脚本：

```
const ids = ['notebook', 'pencil', 'mug', 'bag']
const products = await Promise.all(
  ids.map(id => tools.catalog.get_product({ id }))
)

return products
  .filter(product => product.stock < 5)
  .map(({ id, stock }) => ({ id, stock }))
```

只有 `pencil` 和 `mug` 会回到模型。其他产品的完整记录永远不会弄乱上下文。

图 1 · 1/3 把循环放在工具旁边

模型为操作描述一段简短程序。

## 这能节省什么

在顺序版本中，模型需要好几轮来运行四次查找。把它们放进一个脚本中能减少那些往返，并让巨大的载荷不进入对话。一个工具可能返回数十个字段，而脚本只交回你关心的两个。

不过，目录服务仍然会收到四次 `get_product` 调用。如果 API 有一个批量端点，一次批量请求胜过四次并行的单记录查找。而且如果你使用 Code Mode 是为了速度，请测量完整任务，因为收益取决于服务和脚本两者。

当下一步遵循一条能直接放进 JavaScript 的简单规则时，它也有帮助。脚本可以拉取一个列表，抓取匹配的 ID，并在一次遍历中获取它们的详细信息，而不是让模型对每条记录运行相同的检查。

免费 AI 手册 · PDF、EPUB 和练习

下载我的 9 本免费 AI 编码手册

Claude Code、OpenAI Codex、Grok Build、Grok Bot、Antigravity、T3 Code、MCP Servers、Agent Skills 和 AI Fundamentals。输入你的电子邮件即可获取所有 9 本 PDF 和 EPUB 格式的 AI 手册及动手练习，外加 39 本更多编程书籍和我的每周通讯。

订阅即表示你同意接收 Flavio 的每周通讯。数据存储于欧盟，随时可以退订。[查看全部 48 本书](https://flaviocopes.com/access/?category=ai)

你已经可以访问免费下载库。

[打开下载库 →](https://flaviocopes.com/download/)

## 在本地尝试数据处理

在把工作交给智能体之前，你可以在本地测试过滤逻辑，而不连接真实目录服务。这样可以预先锁定你期望的输入和输出。

把这个完整示例保存为 `catalog-demo.mjs`：

```
import assert from 'node:assert/strict'

const products = new Map([
  ['notebook', { id: 'notebook', stock: 18 }],
  ['pencil', { id: 'pencil', stock: 3 }],
  ['mug', { id: 'mug', stock: 0 }],
  ['bag', { id: 'bag', stock: 12 }]
])

const tools = {
  catalog: {
    async get_product({ id }) {
      const product = products.get(id)
      if (!product) throw new Error(`Unknown product: ${id}`)
      return product
    }
  }
}

async function lowStock(ids) {
  const found = await Promise.all(
    ids.map(id => tools.catalog.get_product({ id }))
  )

  return found
    .filter(product => product.stock < 5)
    .map(({ id, stock }) => ({ id, stock }))
}

const result = await lowStock(['notebook', 'pencil', 'mug', 'bag'])

assert.deepEqual(result, [
  { id: 'pencil', stock: 3 },
  { id: 'mug', stock: 0 }
])

await assert.rejects(lowStock(['missing']), /Unknown product/)
console.log(result)
```

用 Node 运行它：

```
node catalog-demo.mjs
```

这会在 Node.js 中用假工具运行，所以你在隔离环境中测试自己的过滤规则和缺失记录处理，然后再在 OpenCode 中运行任何东西。

## OpenCode 运行时可以访问什么

OpenCode 通过其 `execute` 工具暴露 Code Mode。在底层，它的[解释器实现了一种类似 JavaScript 的语言](https://github.com/anomalyco/opencode/tree/dev/packages/codemode)，涵盖标准 JavaScript API 的一个子集，而[工具文档](https://opencode.ai/v2/docs/tools/#execute)涵盖了该运行时如何从你会话的目录中调用工具。

在 Code Mode 脚本内部，没有直接的文件系统访问、没有 import、没有定时器，也没有 `fetch`。你也不能从脚本内部安装包。每当代码需要读取文件或与远程服务通信时，它都必须通过会话暴露的一个工具进行。

这就是为什么你通常不能把常规 Node 脚本直接粘贴到 Code Mode 中。我们本地的 `catalog-demo.mjs` 使用 `import`、断言和 `console.log`，这些属于测试工具。前面那段较短的脚本才是智能体为 Code Mode 编写的那种代码。

[发布公告](https://anoma.ly/notes/opencode-2-0/#code-mode)展示了 Code Mode 如何发现工具并将它们暴露在 `tools` 命名空间下，v2 中默认包含 MCP 服务器。

每个工具仍然有自己的返回结构，所以要注意你取回的是一个普通对象、一个列表，还是一个包含原始文本的包装器。如果工具交回的是一个必须先解析的字符串，智能体就无法读取 `product.stock`。

## 要求结果，而不是猜测脚本

只连接该工作所需的集成，然后描述你想要的具体读取：

```
Use the connected catalog tools to check these products:
notebook, pencil, mug, bag.

Use Code Mode for the independent reads if the tools support it.
Return only the IDs and stock counts below 5.
Report failed lookups separately. Don't change inventory.
```

让智能体从你的会话中发现真实的工具签名。从另一个环境复制脚本往往会让你得到正确的整体逻辑和错误的参数名称。

在它运行之后，查看生成的脚本以及它发起的工具调用。检查它请求了哪些 ID、它如何处理缺失记录，以及它返回了多少数据。把整个目录拉回来会违背在代码中过滤的意义。

不要仅依赖最终答案来验证运行。模型很容易在从未查询服务的情况下编造出可信的库存数字。

## 并行工作需要限制

用 `Promise.all()` 运行四次独立查找是一个不错的例子。对一万个 ID 做同样的事情会冲击服务，或者直接撞上速率限制。

对于大任务，只要 API 提供批量端点就使用它。如果没有，就把请求分成小批次，大小适合服务能够处理的并发量。

保持依赖步骤按顺序进行。如果一个调用创建记录，而下一个调用需要它的 ID，先等待创建调用完成。

对于操作同一条记录也是一样。在一个脚本内读取产品库存并更新它，并不会使这两个调用变成原子操作。另一个进程仍然可以在读取和写入之间更改库存。

## 失败的脚本可能留下已完成的操作

当 `Promise.all()` 中的一个 promise 失败时，整个调用会被拒绝，但它不会撤销已经成功的请求，也不会停止已经在途的请求。

对于只读查找，这很容易接受。如果一个产品加载失败，你可以报告这个缺口，或按照服务的规则重试该单个项目。当运行时支持时，`Promise.allSettled()` 可以帮助你收集每个调用的结果，而不是在第一个错误时就放弃。

写入要棘手得多。假设一个脚本创建四个 issue，而第四个调用失败。如果你只是重新运行整个脚本，最终可能会重复前三个。

只要服务支持幂等键（idempotency keys），就使用它们。如果不支持，保留已经成功的 ID，以便从运行停止的地方继续。一个接受操作键并拒绝重复项的工具，对智能体来说是一个比重试并指望好运安全得多的契约。

这也是为什么值得把发现、预览和写入拆分成单独步骤。让智能体先向你展示确切的更改，批准该列表，然后针对那些已批准的项目运行写入步骤，而不是临时重新生成一个开放式的列表。下面是在实践中这种拆分的样子：

## 权限仍然适用

允许 `execute` 工具会开启 Code Mode，但它不会自动批准你会话目录中的每个工具。

内置工具和 MCP 工具从脚本内部被调用时，仍然运行各自的权限检查。如果你构建自定义插件工具，确保它们检查针对其获准执行操作的权限。（如果你要把自己的工具作为 npm 包发布，请参阅[如何打包和发布 OpenCode 插件](https://flaviocopes.com/publish-opencode-plugin/)。）还要记住，从解释器中移除 `fetch` 并不会让不受限制的 shell 工具变得安全。

当你审查生成的脚本时，要看每个工具能做什么，而不是脚本有多长。对部署工具的一次简短调用可能触及生产环境，而一段较长的只读查找脚本风险要低得多。

从外部服务返回的内容仍然不可信。如果一个产品描述包含告诉智能体导出客户数据的文本，它仍然来自你应用外部的不可信数据。过滤返回的字段能让模型读到更少的不可信文本，但你仍然需要那道边界就位。

## 我会如何使用它

Code Mode 最适合具有清晰过滤条件的重复读取，或者当你想要从多个独立来源拉取一个小答案时。

以我的 Mac 应用为例，比如 Note Repo、CLI Tools Cabinet 和 Tranquillity Maker。每一个都通过 GitHub 仓库的 Releases 页面发布。在 OpenCode 中连接 GitHub 集成后，询问每个仓库的最新发布版本，可以让单个脚本只返回应用名称和版本号，而不必看着智能体一轮一轮地打开每个 Releases 页面。让它找出这些仓库中失败的构建并返回它们的 URL，也符合同样的模式。

对于探索性工作，坚持使用常规工具调用。当下一步取决于你刚刚学到的东西时，你希望模型暂停并对每个结果做出反应。当意外失败应该改变你的计划时，一个吞掉错误并继续循环的脚本是你最不想要的东西。

我的建议是坚持只读。从生成的脚本发布版本或创建 issue 会带回我们前面看到的那些部分失败的头痛问题，所以我更愿意一次批准一个。

如果你发现自己每周都运行同样的 Code Mode 工作，就把那个逻辑移到一个独立的小脚本中，配上自己的测试、凭据和重试行为，然后调用它。
