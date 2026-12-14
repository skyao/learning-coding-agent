---
title: "逆向 Codex CLI，让 GPT-5-Codex-Mini 给我画一只鹈鹕"
linkTitle: "逆向 Codex CLI"
date: 2025-11-09
originalTitle: "Reverse engineering Codex CLI to get GPT-5-Codex-Mini to draw me a pelican"
sourceUrl: "https://simonwillison.net/2025/Nov/9/gpt-5-codex-mini/"
author: "Simon Willison"
publisher: "Simon Willison’s Weblog"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [Agent 循环, 模型]
products: [codex]
---

{{< source-info >}}

**收录说明**：Simon Willison 的个人博客。直接下载网页，用 extract.py 抽取；删去站点导航、赞助行、标题后的日期行和页尾的「More recent articles」等侧栏。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：文章写在 OpenAI 部分发布 GPT-5-Codex-Mini 的次日，当时该模型只能通过 Codex CLI 和 VS Code 扩展使用。作者克隆 openai/codex 仓库，让 Codex 自己（以 --dangerously-bypass-approvals-and-sandbox 运行）为 CLI 加一个直接向模型发提示的 codex prompt 子命令。过程中发现 Codex 后端对缺少默认 instructions 的请求返回 400 "Instructions are not valid"，最终做法是保留默认指令、另注入一条不要运行工具的 developer 消息。加 --debug 打印出的请求发往 https://chatgpt.com/backend-api/codex/responses，store 为 false，带 reasoning.encrypted_content 与 prompt_cache_key。作者用鹈鹕骑自行车的 SVG 比较几个模型，认为 Mini 的结果很差。

**保留理由**：从实际运行的 Codex CLI 记录下请求体和私有后端端点，是官方 agent 循环文章之外的协议细节。

---

OpenAI 昨天部分发布了一个新模型，名为 GPT-5-Codex-Mini，他们[称其](https://x.com/OpenAIDevs/status/1986861734619947305)为「GPT-5-Codex 更紧凑、更具成本效益的版本」。它目前只能通过他们的 Codex CLI 工具和 VS Code 扩展使用，正式的 API 访问「[即将推出](https://x.com/OpenAIDevs/status/1986861736041853368)」。我决定用 Codex 来逆向 Codex CLI 工具，让自己能直接向这个新模型发提示。

我录了[一段视频](https://www.youtube.com/watch?v=9o1_DL9uNlM)，讲述我的进展并演示最终结果。

- [这有点厚脸皮](https://simonwillison.net/2025/Nov/9/gpt-5-codex-mini/#this-is-a-little-bit-cheeky)
- [Codex CLI 是用 Rust 写的](https://simonwillison.net/2025/Nov/9/gpt-5-codex-mini/#codex-cli-is-written-in-rust)
- [迭代代码](https://simonwillison.net/2025/Nov/9/gpt-5-codex-mini/#iterating-on-the-code)
- [来画几只鹈鹕](https://simonwillison.net/2025/Nov/9/gpt-5-codex-mini/#let-s-draw-some-pelicans)
- [彩蛋：--debug 选项](https://simonwillison.net/2025/Nov/9/gpt-5-codex-mini/#bonus-the-debug-option)

#### 这有点厚脸皮

OpenAI 显然还不打算让人们直接访问这个模型。它只通过 Codex CLI 提供，而 Codex CLI 是一个有特权的应用——它可以访问一个未公开文档化的特殊后端 API 端点，并使用一种特殊的认证机制，把用量直接计到用户现有的 ChatGPT 账号上。

我觉得直接逆向那个 API 有点失礼。但是……Codex CLI 是一个以 Apache 2.0 许可发布的开源项目。何不把它升级一下，让我通过它现有的 API 机制来运行我自己的提示呢？

这感觉像是一个有点荒谬的漏洞，我忍不住想试一试，看看会发生什么。

#### Codex CLI 是用 Rust 写的

[openai/codex](https://github.com/openai/codex) 仓库包含 Codex CLI 工具的源代码，OpenAI 在几个月前刚用 Rust 重写了它。

我对 Rust 几乎一无所知。

我在 GitHub 上做了自己的 fork，并把它检出到本地：

```
git clone git@github.com:simonw/codex
cd codex
```

然后我启动了 Codex 本身（危险模式，因为我喜欢冒险）：

```
codex --dangerously-bypass-approvals-and-sandbox
```

并运行了这条提示：

> 弄清楚如何构建这个工具的 Rust 版本，然后把它构建出来

这奏效了。它忙活了一阵，弄明白了如何构建自己。对于这样的项目来说，这是一个有用的起点——在弄清编译步骤的过程中，编码 agent 会被灌入一些关于该项目的相关信息，而如果它能编译，就意味着它之后在工作时可以对自己的代码做部分测试。

编译成功后，我把我想要的新功能设计交给它：

> 给这个 Rust 工具加一个新的子命令，叫「codex prompt」
>
> codex prompt "prompt goes here"——这会直接把给定的提示针对 Codex 使用的 OpenAI API 运行，使用与 Codex 其余部分相同的代码路径和认证凭据。
>
> codex prompt -m <model\_name> "prompt goes here"——同上，但可以设置模型
>
> codex prompt "prompt goes here" -s/--system "system prompt goes here"——用自定义的 system/developer 消息运行
>
> codex prompt --models——列出所有可与「codex prompt」命令一起使用的可用模型

我对这个新子命令的设计直接搬自我自己的 [llm 命令](https://llm.datasette.io/en/stable/help.html#llm-prompt-help)。

#### 迭代代码

Codex 开始工作了。我把[完整记录分享在这里](https://gistpreview.github.io/?ddabbff092bdd658e06d8a2e8f142098)（用的是[我在这里介绍过的](https://simonwillison.net/2025/Oct/23/claude-code-for-web-video/)工具），但它自己做的这份 TODO 列表很好地概括了它决定要做的事：

```
Updated Plan
└ ✔ Inspect CLI structure and relevant core utilities for sending prompts and listing models
  ✔ Implement new `codex prompt` subcommand (CLI plumbing + command handler)
  ✔ Format, lint, and test (`just fmt`, `just fix -p codex-cli`, `cargo test -p codex-cli`)
```

我喜欢的一点是，它弄清了仓库里的 [justfile](https://github.com/openai/codex/blob/a47181e471b6efe55e95f9858c913fc89a3a44fa/codex-rs/justfile)，并决定用它来运行格式化和 lint 命令，而无需我来告诉它。（更新：事实证明这是由 [AGENTS.md](https://github.com/openai/codex/blob/f8b30af6dc275b3e64de5f1987e6cafe604cb72a/AGENTS.md) 文件规定的。）

我试着这样运行它写的第一版代码：

```
./target/debug/codex prompt 'Generate an SVG of a pelican riding a bicycle' -m gpt-5-codex-mini
```

……结果不太行。我得到了这个：

```
(reasoning summary) **Seeking
(reasoning summary)  instructions
(reasoning summary)  and
(reasoning summary)  sandbox
(reasoning summary)  info
(reasoning summary) **
(reasoning summary) **Dec
(reasoning summary) iding
(reasoning summary)  on
(reasoning summary)  SVG
(reasoning summary)  creation
(reasoning summary)  approach
(reasoning summary) **
(reasoning summary) **Checking
(reasoning summary)  current
(reasoning summary)  directory
(reasoning summary) **
(reasoning summary) **Preparing
(reasoning summary)  to
(reasoning summary)  check
(reasoning summary)  current
(reasoning summary)  directory
(reasoning summary) **
I�m ready to help�what would you like me to do next?I�m ready to help�what would you like me to do next?
Token usage: total=2459 input=2374 cached_input=0 output=85 reasoning_output=64
```

注意它确实思考了 SVG 的创建，但随后决定它应该看看当前目录。这不是我想要的——它似乎运行在 Codex 的普通模式下，带有一个告诉它去编辑磁盘上文件的系统提示。我希望它直接回应提示，而不是表现得像拥有一个完整的工作区。

我再次给它提示，把出错的输出粘贴进去：

> 这似乎没有生效——下面是发生的情况——注意推理摘要的输出分成了很多行，而我更希望它输出到 stderr 的同一行上（持续 flush）——然后尽管推理摘要思考了 SVG 上的鹈鹕，它实际上并没有据此行动并显示结果，这非常令人意外。[粘贴的内容]

它又忙活了一阵，但从输出看，它仍然试图把 Codex 特有的工具和工作区信息包含进来。于是我说：

> 注意这个新的「codex prompt」命令完全不应该能执行任何工具，也不应该需要考虑工作区或沙箱——它应该只发送一条不带工具的提示，然后流式输出并显示回应，然后停止。

这让我得到了新的构建，但当我运行它时：

```
Error: unexpected status 400 Bad Request: {"detail":"Instructions are not valid"}
```

我猜 OpenAI 为 Codex 定制的后端 API 不喜欢你在*不*传入预期 instructions 的情况下调用它。说得通！

与其把那条错误粘贴进去，我让 Codex 自己试运行这个命令，这样它就能看到错误：

> 你试着运行这个，看看会发生什么：./target/debug/codex prompt 'Generate an SVG of a pelican riding a bicycle'

Codex 改回了默认指令。从它的回复看：

> `cli/src/prompt_cmd.rs#L1-L320` 现在强制发出无工具的请求：我们保留工作区默认值，注入一条轻量的 system/developer 消息（「不要运行工具」），通过配置覆盖禁用 apply\_patch/web search，并把发出的提示构造为仅包含那段 system 内容加上用户文本。

我想这也就只能这样了。我又要求了一个功能：

> 给 codex prompt 命令加一个 --debug 选项，使完整的 JSON 请求和响应打印到 stderr，同时打印正在访问的 URL 和 HTTP 动词

……然后我们就可以试试这东西了！

值得注意的是，我自己一行 Rust 都没写，也几乎没关注它实际在做什么。我的主要贡献就是时不时运行一下这个二进制程序，看看它是否已经做到我需要的事。

如果你想去看看这一切是怎么运作的，我把能用的代码推送到了[我仓库里的 prompt-subcommand 分支](https://github.com/simonw/codex/compare/a47181e471b6efe55e95f9858c913fc89a3a44fa...ae5f98a9248a8edb5d3c53261273a482fc0b5306)。

#### 来画几只鹈鹕

代码的最终版本构建好后，我画了几只鹈鹕。这里是[完整的终端记录](https://gistpreview.github.io/?a11f9ac456d2b2bc3715ba900ef1203d)，下面是几个亮点。

这是用默认的 GPT-5-Codex 模型：

```
./target/debug/codex prompt "Generate an SVG of a pelican riding a bicycle"
```

我把它粘贴到我的 [tools.simonwillison.net/svg-render](https://tools.simonwillison.net/svg-render) 工具里，得到了下面这个：

![这是一只矮胖的小鹈鹕，脸很奇怪，算不上特别好](images/img-01-33aeb6.png)

我用 GPT-5 又跑了一次：

```
./target/debug/codex prompt "Generate an SVG of a pelican riding a bicycle" -m gpt-5
```

![自行车好多了，鹈鹕有点像线条画，但必要的部件都在正确的位置上](images/img-02-a268a9.png)

现在是关键时刻……GPT-5 Codex Mini！

```
./target/debug/codex prompt "Generate an SVG of a pelican riding a bicycle" -m gpt-5-codex-mini
```

![这太糟了。鹈鹕是一堆抽象形状的集合，自行车同样乱七八糟](images/img-03-69ad34.png)

我想我不会很快把它加进我的 SVG 绘图工具箱。

#### 彩蛋：--debug 选项

我让 Codex 加了一个 `--debug` 选项，帮我确切看到发生了什么。

```
./target/debug/codex prompt -m gpt-5-codex-mini "Generate an SVG of a pelican riding a bicycle" --debug
```

输出开头是这样的：

```
[codex prompt debug] POST https://chatgpt.com/backend-api/codex/responses
[codex prompt debug] Request JSON:
```

```
{
  "model": "gpt-5-codex-mini",
  "instructions": "You are Codex, based on GPT-5. You are running as a coding agent ...",
  "input": [
    {
      "type": "message",
      "role": "developer",
      "content": [
        {
          "type": "input_text",
          "text": "You are a helpful assistant. Respond directly to the user request without running tools or shell commands."
        }
      ]
    },
    {
      "type": "message",
      "role": "user",
      "content": [
        {
          "type": "input_text",
          "text": "Generate an SVG of a pelican riding a bicycle"
        }
      ]
    }
  ],
  "tools": [],
  "tool_choice": "auto",
  "parallel_tool_calls": false,
  "reasoning": {
    "summary": "auto"
  },
  "store": false,
  "stream": true,
  "include": [
    "reasoning.encrypted_content"
  ],
  "prompt_cache_key": "019a66bf-3e2c-7412-b05e-db9b90bbad6e"
}
```

这揭示了 OpenAI 为 Codex CLI 提供的私有 API 端点是 https://chatgpt.com/backend-api/codex/responses。

同样有意思的是 `"instructions"` 键（上面被截断了，[完整副本在这里](https://gist.github.com/simonw/996388ecf785ad54de479315bd4d33b7)）包含默认指令，没有它们 API 似乎就无法工作——但它也表明，你可以在用户提示之前先发送一条 `role="developer"` 的消息。
