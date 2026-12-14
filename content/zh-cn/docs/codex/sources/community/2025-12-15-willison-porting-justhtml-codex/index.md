---
title: "我用 Codex CLI 和 GPT-5.2 在 4.5 小时内把 JustHTML 从 Python 移植到 JavaScript"
linkTitle: "用 Codex 移植 JustHTML"
date: 2025-12-15
originalTitle: "I ported JustHTML from Python to JavaScript with Codex CLI and GPT-5.2 in 4.5 hours"
sourceUrl: "https://simonwillison.net/2025/Dec/15/porting-justhtml/"
author: "Simon Willison"
publisher: "Simon Willison’s Weblog"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [实测评测, 开放与价格]
products: [codex]
updatedAt: "2026-01-11"
dateNote: "原文 2026-01-11 在文末补充了更新。"
---

{{< source-info >}}

**收录说明**：Simon Willison 的个人博客，作者自己的项目记录。直接下载网页，用 extract.py 抽取；删去站点导航、赞助行、标题后的日期行和页尾侧栏；文末 2026-01-11 补充的更新照录。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：作者用 Codex CLI（--yolo）和 GPT-5.2，把 Emil Stenström 的纯 Python HTML5 解析库 JustHTML 移植成 JavaScript 库，用 html5lib-tests 作为测试集：先让 agent 读代码写 spec.md、实现第一个里程碑、配置 GitHub Actions，再让它「do the rest, commit and push often」。全程约 4 小时、八条提示，产出约 9,000 行 JavaScript、43 次提交，通过 9,200 个测试。用量为 1,464,295 输入 token、97,122,176 缓存输入 token、625,563 输出 token，按 API 价格估算 29.41 美元，实际包含在 20 美元/月的 ChatGPT Plus 中，中途用尽一次五小时额度。作者的结论是：能把问题归约为可靠的测试集，就可以放手让 agent 循环运行；同时提出版权与伦理等问题。

**保留理由**：长时间自主运行的一手案例，给出完整的 token 用量、额度窗口和以测试集驱动 agent 循环的做法。

---

我[昨天写了关于 JustHTML 的文章](https://simonwillison.net/2025/Dec/14/justhtml/)——那是 Emil Stenström 的项目，用针对完整的 html5lib-tests 测试库运行的编码智能体，以纯 Python 代码构建一个符合标准的新 HTML5 解析器。昨晚纯属好奇，我决定试试**把 JustHTML 从 Python 移植到 JavaScript**，用最少的精力，使用 Codex CLI 和 GPT-5.2。结果超出我的预期。

#### TL;DR

我构建了 [simonw/justjshtml](https://github.com/simonw/justjshtml)，一个无依赖的 JavaScript HTML5 解析库，通过了 html5lib-tests 套件中的 9,200 个测试，并模仿了 Emil 的 JustHTML 库的 API 设计。

它用了两条初始提示和几条很小的后续提示。在 [Codex CLI](https://github.com/openai/codex) 中运行的 [GPT-5.2](https://simonwillison.net/2025/Dec/11/gpt-52/) 不间断地跑了几个小时，消耗了 1,464,295 个输入 token、97,122,176 个缓存输入 token 和 625,563 个输出 token，最终在 43 次提交中产出了 9,000 行经过完整测试的 JavaScript。

从项目想法到完成的库：大约 4 小时，其间我还和家人一起买了一棵圣诞树并做了装饰，还看了最新的 Knives Out 电影。

#### 一些背景

HTML5 规范十年前最重要的贡献之一，是它精确规定了*非法* HTML 应如何被解析。世界上充满了非法文档，有一份覆盖这些情况的规范，意味着浏览器可以用相同方式处理它们——构建解析软件时不再有需要担心的「未定义行为」。

不出所料，这些非法解析规则相当复杂！Simon Pieters 的免费在线书籍 [HTML 解析器的怪癖](https://htmlparser.info/) 是对这个主题的绝佳深入介绍，尤其是[第 3 章 HTML 解析器](https://htmlparser.info/parser/)。

Python 的 [html5lib](https://github.com/html5lib/html5lib-python) 项目创建了 [html5lib-tests](https://github.com/html5lib/html5lib-tests) 仓库，其中有一组与实现无关的测试。这些测试此后成为 HTML5 解析器互操作性测试的黄金标准，被 [Servo](https://github.com/servo/servo) 等项目使用——Servo 用它们帮助构建了 [html5ever](https://github.com/servo/html5ever)，一个用 Rust 编写的「高性能浏览器级 HTML5 解析器」。

Emil Stenström 的 [JustHTML](https://github.com/EmilStenstrom/justhtml) 项目是一个纯 Python 实现的 HTML5 解析器，通过了完整的 html5lib-tests 套件。Emil [花了几个月](https://friendlybit.com/python/writing-justhtml-with-coding-agents/)，作为副业项目做这件事，刻意选择一个已有完整测试套件的问题，看看用编码智能体能走多远。

有那么一刻，他让智能体基于对 Rust html5ever 库的仔细研究重写它。我不知道其中有多少是直接翻译、多少是启发（这是 Emil 对此的[评论](https://news.ycombinator.com/item?id=46264195#46267059)）——他的项目总共有 1,215 次提交，所以看起来包含了大量迭代，而不只是直译。

我的项目**是**一次直译。我指示 Codex CLI 构建 Emil 的 Python 代码的 JavaScript 版本。

#### 过程细节

我从一些准备工作开始。我检出了两个仓库，并为新项目创建了一个空的第三个目录：

```
cd ~/dev
git clone https://github.com/EmilStenstrom/justhtml
git clone https://github.com/html5lib/html5lib-tests
mkdir justjshtml
cd justjshtml
```

然后我这样为 GPT-5.2 启动 Codex CLI：

```
codex --yolo -m gpt-5.2
```

那个 `--yolo` 标志是 `--dangerously-bypass-approvals-and-sandbox` 的快捷方式，它确实和听起来一样危险。

我的第一条提示让 Codex 检查现有代码，并用它为新 JavaScript 库构建规格：

> `We are going to create a JavaScript port of ~/dev/justhtml - an HTML parsing library that passes the full ~/dev/html5lib-tests test suite. It is going to have a similar API to the Python library but in JavaScript. It will have no dependencies other than raw JavaScript, hence it will work great in the browser and node.js and other environments. Start by reading ~/dev/justhtml and designing the user-facing API for the new library - create a spec.md containing your plan.`

我审阅了规格，其中包含一组提议的里程碑，然后让它再加一个：

> `Add an early step to the roadmap that involves an initial version that parses a simple example document that is valid and returns the right results. Then add and commit the spec.md file.`

这是[生成的 spec.md 文件](https://github.com/simonw/justjshtml/blob/19b8eb1f2ca80f428a3c40862d5ec05d36e5166b/spec.md)。我对那个初始版本的要求成了「里程碑 0.5」，内容如下：

> **里程碑 0.5 —— 端到端冒烟解析（单个合法文档）**
>
> - 实现最小的端到端切片，让公共 API 尽早真实可用：
>   - `new JustHTML("<html><head></head><body><p>Hello</p></body></html>")` 返回具有预期标签结构和文本节点的树。
>   - 对这个合法输入，`doc.toText()` 返回 `"Hello"`，`doc.errors` 为空。
> - 添加 `scripts/smoke.js`（无依赖），运行示例并断言预期的结构/输出。
> - 门槛：`node scripts/smoke.js` 通过。

然后我告诉它：

> `Implement Milestone 0.5`

它就开工了。生成的代码看起来能工作，于是我说：

> `Configure GitHub Actions test.yml to run that on every commit, then commit and push`

此时我运行了 `git init`，为这个项目创建了一个私有 GitHub 仓库，并设置本地目录推送到那个远程仓库。

这是[最初的推送](https://github.com/simonw/justjshtml/commit/48497cbd05584c88af757a0736a2ee447468b6b3)。然后我告诉它：

> `OK do the rest, commit and push often`

差不多就这样了！

我把笔记本电脑设置为不休眠，然后任它自己去跑，我们出门买圣诞树。那句「commit and push often」意味着我可以刷新[GitHub 上的提交日志](https://github.com/simonw/justjshtml/commits/main)，在手机上监控它的进展。

我用的是每月 20 美元的 ChatGPT Plus 账户，它给 Codex CLI 有五小时的 token 额度窗口。额度在下午 6:35 用完，Codex 暂停，我等到晚上 7:14 的重置点，然后输入：

> `Keep going`

晚上 9:30，它用以下总结消息宣布自己完成：

```
• What’s Done

  - html5lib-tests now run in CI and pass: tokenizer 6810/6810, tree 1770/1782
    (12 skipped: #script-on), serializer 230/230, encoding 82/83 (1 skipped:
    scripted) (.github/workflows/test.yml:1).
  - Public API expanded: stream() (src/stream.js:1), CSS selectors query()/
    matches() (src/selector.js:1), and toMarkdown() (src/markdown.js:1), all
    exported via src/index.js:1.
  - Added no-deps unit scripts for selectors/stream/markdown (scripts/run-
    selector-tests.js:1, scripts/run-stream-tests.js:1, scripts/run-markdown-
    tests.js:1) and wired them into CI.
  - Fixed TreeBuilder so <br> no longer closes <p> (src/treebuilder.js:647).
```

作为收尾，我让它加一个 playground 界面，好让我在浏览器里试用这个新库。我提示：

> `Add a playground.html in the top level folder which loads the necessary ES modules from ./src/... and implements the exact same functionality as seen on https://tools.simonwillison.net/justhtml but using the JavaScript library instead of Pyodide`

它用 `curl` 抓取了我[现有的 JustHTML playground 页面](https://tools.simonwillison.net/justhtml)（[这里描述过](https://simonwillison.net/2025/Dec/14/justhtml/#first-impressions-of-justhtml)），并构建了一个新的 `playground.html` 文件，改为加载新的 JavaScript 代码。这运行得*完美*。

我为当时仍是私有的仓库启用了 GitHub Pages，这意味着我可以通过以下 URL 访问新的 playground：

<https://simonw.github.io/justjshtml/playground.html>

<img src="images/justjshtml-playground.jpg" alt="JustJSHTML Playground 网页应用截图。页眉写着「JustJSHTML Playground」，副标题是「一个无依赖的 JavaScript HTML5 解析器 - GitHub」。下方是一个状态栏，显示「JavaScript Environment」和绿色「Ready」徽标。主输入区有「Paste HTML」和「Fetch from URL」按钮，文本框包含 HTML 代码：「<!DOCTYPE html> <html> <head> <title>Example Page</title> </head> <body> <header> <nav> <ul>」。「Playground Mode」区域显示按钮「CSS Selector Query」「Pretty Print HTML」「Tree Structure」「Stream Events」「Extract Text」和「To Markdown」（以紫色高亮）。下方是一个标为「CSS Selector (optional - leave empty for whole document):」的文本字段，占位符为「e.g., article, main, .content (or leave empty)」，以及绿色「Convert to Markdown」按钮。Output 区域有青色标题栏和「Whole document」徽标，显示转换后的 markdown：「Example Page」，随后是「- [Home](https://simonwillison.net/)」「- [About](https://simonwillison.net/about)」「- [Contact](https://simonwillison.net/contact)」。">

现在它只差一些文档：

> `Add a comprehensive README with full usage instructions including attribution plus how this was built plus how to use in in HTML plus how to use it in Node.js`

你可以[在这里读结果](https://github.com/simonw/justjshtml/blob/f3a33fdb29bf97846fd017185edc8cf82783032e/README.md)。

现在总共有八条提示，运行了四个多小时，而我已经装饰好圣诞，还在 Netflix 上看了 [Wake Up Dead Man](https://en.wikipedia.org/wiki/Wake_Up_Dead_Man)。

根据 Codex CLI：

> `Token usage: total=2,089,858 input=1,464,295 (+ 97,122,176 cached) output=625,563 (reasoning 437,010)`

我的 [llm-prices.com 计算器](https://www.llm-prices.com/#it=2089858&cit=97122176&ot=625563?sel=gpt-5.2)估算，如果我按 API 价格为这些 token 付费，需要 29.41 美元，但它们包含在我每月 20 美元的 ChatGPT Plus 订阅中，所以我实际额外成本为零。

#### 我们能从中学到什么？

我分享这个项目，是因为我认为它展示了 2025 年 12 月 LLM 现状的一些有趣之处。

- 前沿 LLM 确实能执行复杂的、长达数小时、包含数百次工具调用且监督极少任务。我为此用了 GPT-5.2，但我没有理由认为 Claude Opus 4.5 或 Gemini 3 Pro 做不到同样的事——我没试的唯一原因是我不想再烧掉 4 小时时间和几百万 token 去做更多次运行。
- 如果你能把一个问题归约为一个稳健的测试套件，你就可以放心地让编码智能体循环去跑，并高度确信它最终会成功。几个月前我把这称为[设计智能体循环](https://simonwillison.net/2025/Sep/30/designing-agentic-loops/)。我认为这是释放 LLM 在复杂任务上潜力的关键技能。
- 通过编码智能体把整个开源库从一种语言移植到另一种语言，效果极好。
- 代码如此便宜，几乎免费。能*工作*的代码仍然有成本，但随着编码智能体能够边做边检查自己的工作，这个成本已经骤降。
- 我们甚至*尚未开始*理清这种开发方式带来的礼仪和伦理问题。一边看电影一边在几小时内产出一个库的直接移植版本，是否负责任、是否恰当？这样构建的代码要怎样才能在生产中被信任？

我用一些开放问题来结尾：

- 这个库是否构成对 Rust 库或 Python 库的版权违法？
- 即使合法，以这种方式构建一个库是否合乎伦理？
- 这种开发方式会伤害开源生态吗？
- 考虑到大部分工作由 LLM 完成，我还能对它主张版权吗？
- 发布这样构建的软件库是否负责任？
- 如果由一个专家团队花几个月手工打造，这个库会好多少？

**2026 年 1 月 11 日更新**：我最初只用这些开放问题结束本文，但现在我在一篇新文章里给出了[我对这些问题的回答](https://simonwillison.net/2026/Jan/11/answers/)。
