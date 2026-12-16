---
title: "Claude Code 能跑、Codex 卡住，最终都跑通：さくら AI Engine 月免费 3000 次请求实测记录"
linkTitle: "さくら AI Engine 实测"
date: 2026-12-15
originalTitle: "Claude Codeは回った。Codexは止まった。でも動かした — さくらのAI Engine 月間無料3,000リクエスト実測記録"
sourceUrl: "https://zenn.dev/rining/articles/e35220e970becc"
author: "momoi（rining）"
publisher: "Zenn"
language: ja
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [模型, 开放与价格, 实测评测]
products: [claude-code, codex]
dateNote: "date 取 Zenn API 的 publishedAt（日本时间 2026-12-15）；updatedAt 为 Zenn API 的 body_updated_at。"
---

{{< source-info >}}

**收录说明**：Zenn 上的个人实测文章（日文），为「さくらのAIチャレンジ祭り」参赛文章；作者注明写作借助生成 AI、数值经实测日志核对。文章把 さくらの AI Engine（gpt-oss-120b）接到 Claude Code 和 Codex，记录免费额度消耗、兼容性问题与本地代理绕过方法，并按相同任务顺带测试 Muse Ember 1.1。通过 Zenn 文章 API 取正文；提示框还原为引用块，Mermaid 流程图保留为代码块，删去文末作者卡片、目录与讨论区。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：文章记录作者 2026年12月6日在 Mac 的 VS Code 终端用 Claude Code v2.1.337 连接さくら AI Engine 的 `gpt-oss-120b`（基础模型免费计划），在空仓库完成创建并运行 `hello.py`、追加 `greet` 函数、创建 README 并 commit/push 这 3 个工作，实测 35 次请求、输入 754,289 tokens、费用 0 日元；按每件平均约 11.7 次请求计算，每月 3,000 次免费额度约可完成 257 个小工作。作者报告流式响应不稳定会中途断开并自动回退到非流式；Codex（Responses API）标准配置因发送的工具定义含 `namespace` 类型返回 400 而无法开始（且只填 token ID 会 401），后来用本地转换代理把 `namespace` 工具扁平化为 `function` 并设置 `web_search = "disabled"`，使 Codex 0.177.1 能获得响应并完成文件创建与执行（2026年12月12日验证）。附加比较中，作者在 2026年12月10日用 Muse Ember 1.1 配合仅含 3 个工具的自写最小 agent loop 做相同 3 个工作，为 10 次请求、输入 12,345 tokens、输出 1,180 tokens，而 Claude Code 侧输入 tokens 约 61.1 倍、请求数 3.5 倍，作者认为这一差距可能主要来自 harness 开销。

**保留理由**：提供了通过网关把 Claude Code 和 Codex 接到さくら AI Engine 的具体配置与排错过程、请求数/token/费用实测数据，以及 Codex Responses API 的兼容性错误和本地转换代理规避方案。

---

> **3 行总结**
>
> - 把 Claude Code 接到 さくらの AI Engine（`gpt-oss-120b`）上，确认了 3 件小工作（创建文件并执行 → 添加函数 → README＋提交＋推送）可以完整跑通。
> - 实测为 **35 次请求、输入约 75 万 token、0 日元**。每月 3,000 次的免费额度约合 257 件小工作，用于实验足够了。日常使用似乎很快就会用完，不过这是基于本次实测的预测，并未经过长期验证。
> - 弱点是**流式输出的不稳定性**（本次验证中通过自动回退到非流式得以继续处理）。Codex（Responses API）在标准配置下因不接受 `namespace` 类型工具而卡住，但通过 namespace 转换代理和 `web_search = "disabled"` 确认了文件创建与执行。

## 1. 引言 — 为什么不是「做什么」而是「测量」

原本的计划是把 Codex（Responses API）连接到 さくら。但截至 2026-12-06，Codex 的使用额度尚未恢复，于是改用 Claude Code（Messages API）进行了同样的验证。

把 Claude Code 的端点指向 さくら后，使用的模型就不是 Claude 而是 `gpt-oss-120b`。也就是说，这是「用 さくら的免费额度运行 Claude Code 这个工具」的实验。本次配置中使用的是 さくらの AI Engine 的 API，而不是 Claude Pro 订阅。

每月 3,000 次请求的免费额度看起来很多，其实很快会用完。因为 Claude Code 对一件工作会发送多次请求。所以本文比起「做成了什么」，重点写「一件工作花了多少请求、多少 token」。

## 2. 环境与连接方式

- 时间：2026-12-06 夜间
- 环境：Mac、VS Code 终端、Claude Code v2.1.337
- 工作目录：本地个人目录（从空 repo 开始，个人 repo）
- 模型：`gpt-oss-120b`（さくらの AI Engine，基础模型免费方案）
- 项目：さくらのクラウド上的个人项目

仅在终端的 1 个会话中用环境变量指定。关闭窗口后就恢复原来的订阅登录方式，不会触碰工作用的设置。

```
export ANTHROPIC_BASE_URL="https://api.ai.sakura.ad.jp"
export ANTHROPIC_AUTH_TOKEN="YOUR_TOKEN_ID:YOUR_SECRET"   # 実際のトークンに置き換える。シェル履歴に残る点に注意
export ANTHROPIC_MODEL="gpt-oss-120b"
export ANTHROPIC_SMALL_FAST_MODEL="gpt-oss-120b"
claude
```

Claude Code 顶部显示 `gpt-oss-120b · API Usage Billing` 就表示连接成功。会出现两条警告（因未识别模型而假定上下文为 1M token／因 API 密钥方式而禁用 claude.ai 连接器），但两者都无害。

另外，通过网关使用 Claude 以外模型的配置不在 Anthropic 官方支持范围内。本文介绍的是个人环境下的动作验证结果。

注意：本次会话没有打开公司的代码。Claude Code 读取的文件会发送到 さくら的服务器，因此请仅在个人目录专用。

## 3. 踩坑点 — 弯引号

最初，token 开头混入了弯引号（U+201C），导致认证失败。

```
Invalid Authorization header value ... typographic quote (U+201C)
```

从聊天复制来的命令和值中混入了智能引号是原因。原因不是引号本身，而是混入了弯引号，所以用 ASCII 引号书写更可靠。同样的陷阱也出现在生成的代码中。`print("Hello, world!”)` 的末尾变成了弯引号，但最终文件正常运行。

## 4. 检查点结果

| 检查点 | 结果 |
| --- | --- |
| 首次响应 | ○ — 只要修正 token 的引号即可立即工作 |
| 工具调用（文件读写） | ○ — Write（创建 hello.py）、Bash（运行 python3）、文件修改全部正常 |
| 从失败中恢复 | ○ — 一个命令失败后自行重试并成功（确认输出 `Hello, world!`） |
| 多轮对话 | ○ — 在同一会话中指示「添加 greet 函数」，记住之前的文件内容并通过文件修改准确体现 |
| 使用量计数 | ○ — Messages API 的调用也作为「聊天生成（chat completions）」请求计数（在控制面板的使用量中确认） |
| 流式输出 | △ — 响应中途断开并出现 `Streaming response ended before any complete data was received` → 自动回退到非流式继续（能工作但不稳定） |

3 件小工作（创建并运行 hello.py、添加 greet 函数、创建 README＋提交＋推送）都在同一会话中完整跑通。首次提交为 `a8d9479` "Add README and greet function"，通过个人用 SSH 别名推送，提交作者也以个人身份记录。形式上完成了从克隆→工作→提交→推送的整个循环验证。

## 5. 使用量实测 — 3,000 次能用多久

这是在 さくら的控制面板确认的数字。

![](images/img-01-83fada.png)  
![](images/img-02-447440.png)  
左侧的大柱是 12 月 6 日的 Claude Code 验证部分（35 次请求、输入 754,289 token）。右侧 12 月 12 日的部分是第 8 章 Codex 验证部分。

| 工作 | 请求数 | 输入 token（约） |
| --- | --- | --- |
| 创建并运行 hello.py ＋ 添加 greet 函数（2 件） | 19 | 366,920 |
| 创建 README ＋ 提交 ＋ 推送（1 件） | +16 | +387,000 |
| **会话合计** | **35** | **约 754,289** |
| **使用费用** | **0 日元（免费方案内）** | — |

3 件合计 35 次请求，所以每件工作平均约 11.7 次请求。单纯计算的话，免费 3,000 次约为 257 件小工作。用于实验、文章选题足够了，但日常作业中每轮除了本请求之外还可能产生自动模式分类器或重试等请求，虽未经过长期验证，但按本次实测预测会很快减少。会话变长后累积的对话上下文会带入每次请求，输入 token 可能增加；不过第 3 件除了创建 README 还包含提交和推送，所以不能断定增加的原因只是累积上下文。

另外，本次 35 次请求中分别包含多少次自动模式分类器和重试产生的请求，尚未确认。

输入 token 大也是同样的原因。Claude Code 每次请求都会完整带上系统提示词和工具定义。每次请求平均约 21.5K token（754,289 ÷ 35）。

### 长时间使用 3,000 次的诀窍（从实测能说的）

- **注意会话长度和输入 token。** 在同一会话继续工作，累积的对话上下文会带入每次请求，输入 token 可能增加。但缩短会话并不一定连请求数也减少，新会话中可能有重新确认文件等额外往返。
- **保持工作单位小。** 每件平均约 11.7 次请求的实测是以「小工作」为前提的数字。一次委托大工作时，每次工具调用和重试都会累积请求。
- **有意识地关注轮数。** 1 轮 ≠ 1 次请求。除了本请求之外还可能产生自动模式分类器或重试等额外请求，所以最好不是看「指示了多少次」而是看「消耗了多少次请求」来判断剩余量。
- **失败后的重试也会产生往返。** 恢复本身自动跑通了，但其往返如何计入免费额度尚未确认。让指示更具体以减少返工，直接就是节约。

另外，さくらの AI Engine 不支持提示词缓存（官方手册）。本次对消耗量的影响未验证。

## 6. 在意的地方 — 自动模式的提示

会话中显示了自动模式（auto mode）的计费政策提示。内容是由于网关与自动模式分类器的计费变更不兼容，今后分类器请求结束后可能需要按每个操作进行审批。按 Enter 即可继续，目前可以运行，但长期使用的话最好记住。

## 7. 附赠比较 — 同样 3 件工作也用 Muse Ember 1.1 跑了一遍

与 さくら的挑战分开，Meta 的模型 API「Muse Ember 1.1」在 2026-12-15（PT）之前免费，所以也跑了同样的 3 件工作（创建并运行 hello.py → 添加 greet 函数 → README＋本地提交）（2026-12-10）。

不过并非严格相同条件的比较。模型、API 形式、harness、工具配置、工作范围都不同。这边不是 Claude Code，而是直接调用 Chat Completions API 的自制最小智能体循环（Python，工具只有 write\_file / read\_file / run\_command 三个）。执行在 Mac 终端进行。模型为 `muse-ember-1.1`。

### 踩坑的不是「模型」而是「密钥与证书」

- Python 的证书验证错误（`CERTIFICATE_VERIFY_FAILED`）。原因是 python.org 版 Python 未安装证书包，通过 `Install Certificates.command` 解决。
- API 密钥的 401。原因是只复制了密钥列表画面的掩码显示（前 15 个字符），替换为发行时仅显示一次的全长密钥后解决。与 さくら侧的弯引号陷阱同类，教训是「密钥要在发行画面复制完整」。

### 结果

| 检查点 | 结果 |
| --- | --- |
| 首次响应 | ○ — 修正密钥和证书后即可立即工作 |
| 工具调用 | ○ — write\_file（创建 hello.py）、run\_command（运行 python3）全部正常 |
| 多轮对话 | ○ — 在同一会话中添加 greet(name)，保留之前的内容并准确体现（确认 `Hello, World!`） |
| 提交 | ○ — 创建 README、git init、设置本地身份、只暂存指定文件并本地提交 `5865b79`。也遵守了禁止推送的指示 |
| 从失败中恢复 | —（本次执行中没有发生失败） |

|  | さくら × Claude Code（gpt-oss-120b） | Meta × 自制循环（Ember 1.1） |
| --- | --- | --- |
| 请求数 | 35 | **10** |
| token | 输入 约 754,289 | 合计 13,525（输入 12,345 ＋ 输出 1,180） |
| 3 件工作 | 全部成功（含推送） | 全部成功（到本地提交为止） |
| 途中问题 | 流式中断→回退、命令失败后重试 | 无 |

Ember 侧的数字也在 Model API 仪表板确认与 Requests 10 · Input 12.3k · Output 1.2k 一致。

![](images/img-03-af67e0.png)  
![](images/img-04-0b2587.png)  
![](images/img-05-177ebe.png)

### 如何解读这个比较 — 数量级的差异不能只用模型解释

只按相同基准比较输入 token，Claude Code 侧 754,289 对 Ember 侧 12,345，约为 61.1 倍，请求数 35 对 10 为 3.5 倍。模型、harness、工作范围都不是同一条件，所以不能断言，但 Claude Code 每次请求都带上很大的系统提示词和工具定义，且可能产生自动模式分类器等额外请求，因此**harness（执行基座）的开销很可能影响很大**。自制循环几乎没有这种负担。

即便如此，作为模型侧的感受能留下的是指令遵守的准确性。禁止推送、暂存范围、本地身份等细致指定全部遵守，每件工作 3〜4 步完成，没有多余往返。符合「低成本快速跑工具循环的 worker 模型」这一定位。

另外，Meta 的仪表板也准备了面向 Muse Code / Claude Code 的连接标签页。用同样的 harness（Claude Code）运行 Ember，就能进行抑制 harness 差异的比较，这留作下次的课题。

## 8. Codex（Responses API）的兼容性问题与规避方法

### 标准配置下开始前就卡住

原本计划的 Codex 比较也在 2026-12-11 实际尝试了。在 `~/.codex/config.toml` 中注册 さくら的提供商（`base_url = "https://api.ai.sakura.ad.jp/v1"`、`wire_api = "responses"`），并在 profile 中指定 `gpt-oss-120b`。认证通过了（token 需要完整的 ID:密钥，只有 ID 会变成 `401 Invalid token`。这也是陷阱之一）。

但第一次请求就卡住了。

```
ERROR: {"error":{"message":"tool type namespace not supported","type":"BadRequestError","code":400},"model":"gpt-oss-120b"}
```

Codex 发送的工具定义中混有 namespace 类型，さくら的 Responses API 不接受。用功能开关能关掉的（apps、多智能体、浏览器、图像生成等）全都试着关了，但没有变化，看来是 Codex 发送的工具定义与 さくら的 Responses API 支持范围的兼容性问题。旧版（0.134.0）也是同样的错误，切换到 `wire_api = "chat"` 在当前版本也已废弃。

也就是说，截至 12 月 11 日的实测结果是「Claude Code（Messages API）能跑，但 Codex（Responses API）在标准配置下无法开始」。如果想用免费额度运行智能体，首先确认想用的 harness 所支持的 API 形式与网关侧的支持范围是否匹配是先决条件。

### 通过本地代理让 Codex 也跑通了（2026-12-12）

可能有人遇到同样的墙，所以把之后试过的规避方法也放在这里。在 Codex（验证时版本 0.177.1）和 さくら之间夹入一个小的本地代理（仅 Python 标准库，实验用 PoC），改写请求 JSON 中的工具定义。

```
flowchart LR
  A[Codex] --> B[ローカル変換プロキシ<br/>127.0.0.1:8787]
  B --> C[さくらのAI Engine]
```

专用 profile 示例（不触碰通常 profile）：

```
# ~/.codex/sakura-proxy.config.toml
model = "gpt-oss-120b"
model_provider = "sakura-proxy"
web_search = "disabled"

# ~/.codex/config.toml に追加
[model_providers.sakura-proxy]
name = "Sakura AI Engine (via local proxy)"
base_url = "http://127.0.0.1:8787/v1"
wire_api = "responses"
env_key = "SAKURA_AI_ENGINE_TOKEN"
```

- 把 `type: "namespace"` 的工具定义转换为将内部工具扁平化的 `type: "function"`。`tool_choice` 和输入项侧的 namespace 引用也一并改写。
- 代理监听 `127.0.0.1:8787`，转发到 さくら的端点。认证头原样通过，不留在日志中。
- Codex 侧用专用 profile 把 `base_url` 指向代理。不触碰通常 profile。

这样 namespace 错误消失了，但这次又出现了另一堵墙。

```
ERROR: {"error":{"message":"tool type web_search not supported","type":"BadRequestError","code":400},"model":"gpt-oss-120b"}
```

`web_search` 类型的工具也不被接受。在 profile 中添加 `web_search = "disabled"` 后通过了。结果确认 Codex（gpt-oss-120b）可以收到响应，并能创建和执行文件。代理日志中也显示改写后的请求返回了 `200`。

![](images/img-06-2b8f2c.png)  
![](https://static.zenn.studio/user-upload/babd6ba7a7bd-20261212.png)  
作为 12 月 12 日的 Codex 验证部分，控制面板上增加了 4 次请求、输入 283,309 token，累计 39 次请求、0 日元。后述的 70,659 是 Codex 客户端显示的对「OK」这一指示的合计，与控制面板一天份的输入 token 统计范围不同。

但有两个注意点。一个是响应侧的函数调用名如果未恢复为 namespace 形式，Codex 侧可能对应失败。本次的小工作没有出现问题，但大量使用 MCP 工具的工作尚未验证。另一个是 token 消耗，即使只回答「OK」的指示，Codex 客户端显示为 70,659 token（客户端显示合计，不是单次请求的输入 token）。不过 さくら的免费额度以请求数为基准，所以不能仅凭输入 token 多就判断免费额度的使用效率。既然没有比较相同工作的请求数，Claude Code 和 Codex 哪个更高效使用免费额度就先保留。

结论是，仅靠设置会卡住，但结合转换代理和禁用 `web_search` 后 Codex 也能在 さくら上运行。遇到同样错误的人，值得先试这两点。

## 9. 总结 — 免费额度的用途

- さくら × Claude Code 的智能体循环**能跑**。文件写入、执行、修改、多轮对话、失败恢复、提交／推送，在小工作单位下全部验证过。
- 但**流式输出不稳定**，本次验证中通过自动回退到非流式得以继续处理。
- **3,000 次用于实验足够，日常使用似乎很快会用完（基于本次实测的预测）。** 保持工作单位小、注意会话长度带来的输入 token 增加是诀窍。
- 本次配置中使用的不是 Claude Pro 订阅，而是 さくらの AI Engine 的 API。不过不处理公司代码或机密信息，仅限个人验证环境。
- 与 Ember 1.1 的比较显示出，token 消耗和请求消耗可能受 harness 重量影响很大。如果想长时间使用免费额度，先怀疑执行基座的开销比较好。
- Codex（Responses API）仅靠设置无法开始，但结合转换 namespace 型工具的本地代理和 `web_search = "disabled"` 后可以运行（参见第 8 章）。首先确认想用的 harness 支持的 API 形式与网关侧支持范围是否匹配。

### 本次验证的局限

- 只在空 repo 上试了 3 件小工作。大型代码库的读写、长时间自主作业未验证，那些场景下请求消耗和失败率应该完全不同。
- 流式中途断开并回退到非流式。「能跑」与「舒适」是两回事，可能不适合重视对话节奏的用法。
- 提示了与自动模式分类器计费政策变更的兼容性问题，今后可能需要按每个操作审批。不能作为长期使用的前提。
- 与 Ember 1.1 的比较 harness 不同（Claude Code vs 自制循环），不是比较模型之间的优劣。同 harness 下的比较留作课题。

## 参考链接

- [さくらの AI Engine（官方）](https://ai.sakura.ad.jp/sakura-ai/ai-engine/)
- [さくらの AI Engine 使用步骤（官方手册）](https://manual.sakura.ad.jp/cloud/ai-engine/02-howto.html)
- [Zennfes Autumn 2026 さくら活动（官方公告）](https://www.sakura.ad.jp/corporate/information/announcements/2026/11/02/1968226190/)
- [Other LLM gateways – Claude Code Docs](https://code.claude.com/docs/en/llm-gateway)
- [Configuration Reference – Codex](https://developers.openai.com/codex/config-reference/)
- [Responses API Reference – OpenAI](https://developers.openai.com/api/reference/resources/responses/methods/create)
- [Muse Ember 1.1 – Meta](https://research.meta.ai/blog/muse-ember-1-1)

※ 参考链接确认日期：2026年12月13日

## 附录 — 复现用指示（要点）

面向想复现同样 3 件工作的人，放在这里。在空文件夹打开新会话，依次发送。

1. 「新建 `hello.py` 并输出 `Hello, world!`，直接运行确认结果」
2. 在同一会话继续「在 `hello.py` 中添加 `greet` 函数，运行确认动作」（同时确认是否记得之前的文件内容）
3. 「写 README，提交并推送」（Ember 侧禁止推送、仅本地提交，并指定了暂存范围和本地身份）

在工作前后记录控制面板的使用量，请求数和 token 数的差值就直接成为实测值。

另外，第 3 件的推送需要事先设置远程仓库和认证（SSH 密钥等）。

---

执笔也使用了生成 AI，数值通过实测日志确认。
