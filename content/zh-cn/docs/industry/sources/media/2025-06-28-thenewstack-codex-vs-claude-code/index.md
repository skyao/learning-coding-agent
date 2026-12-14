---
title: "测试 OpenAI Codex 并与 Claude Code 对比"
linkTitle: "实测 Codex 对比 Claude Code"
date: 2025-06-28
originalTitle: "Testing OpenAI Codex and Comparing It to Claude Code"
sourceUrl: "https://thenewstack.io/testing-openai-codex-and-comparing-it-to-claude-code/"
author: "David Eastman"
publisher: "The New Stack"
language: en
fidelity: 转载全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [实测评测]
products: [codex, claude-code]
reprintUrl: "https://web.archive.org/web/20260521160232/https://thenewstack.io/testing-openai-codex-and-comparing-it-to-claude-code/"
dateNote: "date 取页面 article:published_time；依据 Wayback 快照 20260521160232。"
---

{{< source-info >}}

**收录说明**：The New Stack 的实测文章，作者此前在同站写过 Claude Code 的实测，本文用同一个任务测试 Codex CLI 并对比。原站对直接下载返回 403，按用户授权改用 Wayback 快照（20260521160232）下载，用 extract.py 抽取；删去署名、头图与图注、页尾「Trending Stories」等。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：作者测试刚发布约一个月的 Codex CLI：用 npm 安装，以 OPENAI_API_KEY 环境变量配置，启动界面说明执行破坏性操作前会请求批准。任务是按规则把 updated_cities.json 合并进 original_cities.json，原文件里有尾随逗号和拼写错误。Codex 过程中多次请求权限（主要是 sed 命令），最终正确完成修改并给出说明。作者称 Claude Code 在同一任务上「made a bit of a mess」，但 Codex 不像 Claude Code 那样给出透明的计划，只输出一堆 sed 命令。

**保留理由**：2025 年中 Codex CLI 早期版本的第三方上手记录，以及与 Claude Code 在同一任务上的对比。

---

这是「智能体」产品非常热闹的一个月。我在[一篇文章里对 Claude Code 有不错的体验](https://thenewstack.io/claude-opus-4-with-claude-code-a-developer-walkthrough/)，然后把它与 [Google Jules](https://thenewstack.io/agentic-coding-how-googles-jules-compares-to-claude-code/) 做了比较。同时，你可以在别处读到关于新的 [Gemini CLI](https://thenewstack.io/gemini-cli-googles-challenge-to-ai-terminal-apps-like-warp/) 的内容，我很快也会介绍 Warp 的「智能体开发环境（Agentic Development Environment）」。
但本文我要看的是上个月发布的 [OpenAI Codex](https://openai.com/codex/)，OpenAI 称其为「基于云的软件工程智能体」。和我提到的其他产品一样，Codex 在命令行中工作，而不是在编辑器里。
Codex 没有「氛围编程者（vibe coder）」可能想要的那些花哨功能；而且它很可能一开始就纯粹是作为经验丰富的开发者的工具而构思的。

## 从 OpenAI Codex CLI 开始

我们用一个非常直接的 npm 包来启动这个「实验性」项目——[目前仍只有一个 GitHub 页面](https://github.com/openai/codex/blob/main/README.md)。

```
npm i -g @openai/codex
```

在某些方面，Codex 显得有点「土气」，它要求你把 API key 直接放进环境变量：

```
export OPENAI_API_KEY="your-api-key-here"
```

你可以[在这里](https://platform.openai.com/settings/organization/api-keys)找到你的 OpenAI key。它会相当长。你也可以使用设置文件。
要启动交互式会话，只需使用命令 `codex`：
![](images/img-01-d9e993.png)
它的启动摘要其实比它的智能体竞争对手（例如 Claude Code）更好，因为它立即说明自己会提出建议，并在做任何[破坏性](https://help.openai.com/en/articles/11096431-openai-codex-cli-getting-started)操作之前征求批准。我们还能看到模型和工作目录——它似乎不想也不需要上下文文件。输入「Exit」即可退出。

## 更新 JSON 内容

我的任务很简单：把一个 JSON 文件的内容按另一个文件更新。这源于我最近和同事遇到的一个问题：我们没在 git 上共享某个 JSON 文件，于是突然有点不同步。
JSON 文件不过是一组键/值对。有人把键称为名称字段。在下面的例子中，文件只保存城市信息（一些文本和一张图片），并且有一个 'id' 键可用于直接比较。把这些条目当作某个网站的数据即可。
有意思的细节是，「image」键很可能指向一个真实资源，所以与其直接用一个新图片引用去更新它（该引用可能还不存在），我让同事创建一个「imageintended」键来存放图片更新。
当然，处理模糊的人类描述是 LLM 面临的挑战之一。如果 LLM 总是需要精确输入，那么开发民主化的梦想就会破灭，因为总得有经验丰富的开发者在场。JSON 数据并非明确设计成以这种方式比较，所以需要小心一些。
好，现在来设置 JSON 文件。我在工作目录中创建了第一个写得很糟的 *original\_cities.json* 文件：

```
{ 
 "cities": [ 
  { 
    "id": "London", 
    "text": "London is the capital of the UK", 
    "image": "BigBen" 
  }, 
  { 
    "id": "Berlin", 
    "text": "Great night club scene", 
    "image": "Brandonburg Gate", 
    "imageintended": "Reichstag" 
  }, 
  { 
    "id": "Paris", 
    "text": "Held the Olympics of 2024", 
    "image": "EifelTower", 
  } 
 ] 
}
```

注意 Paris 条目里的尾随逗号，以及「EifelTower」的拼写错误——尽管它只是一个图片名。还要注意 Berlin 图片名的拼写和糟糕格式。
下面是 *updated\_cities.json* 文件：

```
{
  "cities": [
    {
      "id": "London",
      "text": "London is the capital and largest city in Great Britain",
      "image": "BigBen"
    },
    {
      "id": "Berlin",
      "text": "Great night club scene but a small population",
      "image": "BrandenburgGate",
      "imageintended": "Reichstag"
    },
    {
      "id": "Paris",
      "text": "Held the Olympics of 2024",
      "image": "NotreDame"
    },
    {
      "id": "Rome",
      "text": "The Eternal City",
      "image": "TheColleseum"
    }
  ]
}
```

注意图片名被纠正了，但这意味着它无法再引用原来的资源。
下面是我大致写给 Codex 的请求：
*「please update the JSON file original\_cities.json with the contents of the file updated\_cities.json but if the “image” field is different, please update or write a new “imageintended” field with the new value instead」*（译注：意为「请用 updated_cities.json 文件的内容更新 original_cities.json 文件，但如果“image”字段不同，请改为用新值更新或写入一个新的“imageintended”字段」）
换句话说，更新内容没问题，但要保留图片名，因为更新它可能引发问题。
在思考这个问题的过程中，我收到了大量权限请求，主要是针对 `sed` 命令：
![](images/img-02-3d92de.png)
当然，这假设我知道 `sed` 命令会做什么！最后，它产出了一个补丁：
![](images/img-03-a1de74.png)
然后它完成了：
![](images/img-04-89eb11.png)
它确实正确地修改了 original\_cities.json 文件：

```
{
  "cities": [
    {
      "id": "London",
      "text": "London is the capital and largest city in Great Britain",
      "image": "BigBen"
    },
    {
      "id": "Berlin",
      "text": "Great night club scene but a small population",
      "image": "Brandonburg Gate",
      "imageintended": "BrandenburgGate"
    },
    {
      "id": "Paris",
      "text": "Held the Olympics of 2024",
      "image": "EifelTower",
      "imageintended": "NotreDame"
    },
    {
      "id": "Rome",
      "text": "The Eternal City",
      "image": "TheColleseum"
    }
  ]
}
```

## 结论

Claude Code 其实把这个任务弄得有点乱，而 Codex 不仅做好了合并，还提供了非常好的一组说明，解释它为什么这样做。
它修正了小的格式错误，但没有被英文拼写错误搞糊涂，并且理解了保留图片引用的必要性。不过，它显然确实理解自己所做的改动——说明中对目的有微妙的提及。
在思考过程中，它多次请求权限，正如我们预料的那样。
与 Claude Code 不同，它并没有给出一个透明的、可遵循的计划。它只是输出一堆 `sed` 命令，但这些命令在执行时显然足够好。从氛围编程的角度看，这使它的可控性差得多，因为不懂代码的人需要知道将会发生什么。
我想知道这是不是一个更大产品的原型，还是 OpenAI 此刻会把阵地让给 Anthropic、Google 和 Warp——先打磨它的实验，再拿出自己对完美智能体体验的看法。
