---
title: "用 Pi 和 OpenRouter 实测五款开放权重模型：18 次会话花 0.31 美元"
linkTitle: "Pi 实测五款开放模型"
date: 2026-11-08
originalTitle: "A Coding Agent for a Third of a Dollar: Pi, DeepSeek and Qwen on OpenRouter"
sourceUrl: "https://kcearns.tech/writing/pi-coding-agent-open-weight-models-openrouter"
altUrls: ["https://kcearns.tech/writing/pi-coding-agent-open-weight-models-openrouter.md"]
author: "Kevin Cearns"
publisher: "kcearns.tech（Kevin Cearns 个人网站）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [实测评测, 模型, 开放与价格]
products: [pi]
dateNote: "date 取页面 JSON-LD 的 datePublished；页面显示 Nov 08, 2026。"
---

{{< source-info >}}

**收录说明**：Kevin Cearns 的个人博客文章。直接下载网页，用 extract.py 抽取正文；删去页首标题、文章信息栏（发布日期、主题、字数、作者与模型协作说明等）、目录与标签，保留导语、正文、代码块与表格；站内相对链接改为 kcearns.tech 绝对地址。页面信息栏自述文章由作者与模型协作撰写（kevin ⇄ model），具体分工未记录。页面另提供同内容的 `.md` 版，列入 altUrls。原文存为 original.md。

**内容摘要**：作者用 OpenRouter 在 pi 上评测五款开放权重模型（DeepSeek V4 Flash/Pro、Qwen3-Coder-Next、Qwen3.8-27B、Qwen3.6-35B-A3B），让它们完成同一组任务并用模型看不到的隐藏测试评分，18 次 agent 会话合计花费 0.31 美元。任务一（修三个 bug）中五款模型都在 13 至 34 秒内通过，单次费用 0.14 至 1.4 美分；任务二（按 SPEC 实现功能）的 11 个隐藏测试各跑两次，除 Qwen3.6-35B-A3B 为 10/11 和 9/11 外其余全部通过，DeepSeek V4 Flash 每次仅 0.004 美元。作者指出 OpenRouter 上 DeepSeek V4 Flash 有 14 家、Qwen3.8-27B 有 24 家托管商，精度从 FP4 到 BF16 不等；把 Qwen3.6-35B-A3B 固定到 Parasail FP8 后两次有效运行均 11/11。另有一次固定运行因复制路径少一个字符进入带隐藏测试的相邻运行目录 `_r1`，其原工作目录未被改动，全文 18 次会话中只出现这一次；作者建议把每次评测放进隔离环境，只读工作可用 `pi --tools read,grep,find,ls`。

**保留理由**：提供用 Pi 在 OpenRouter 上跑五款开放权重模型的逐次成本、耗时、托管商与量化记录，并给出无沙箱导致的目录跑偏案例和只读、隔离做法。

---

我通过 OpenRouter 让 pi 编程智能体使用五款开放权重模型（DeepSeek V4 Flash 和 Pro、Qwen3-Coder-Next、Qwen3.8-27B 以及 Qwen3.6-35B-A3B），并用模型看不到的隐藏测试按相同任务给它们评分。18 次智能体会话花费 0.31 美元。有趣的发现主要关于上游托管商、量化和沙箱，而不是排行榜。

我写过的关于开放权重模型的内容，大多假设你自己托管它们：[Kubernetes 上的 vLLM](https://kcearns.tech/writing/self-hosting-llms-kubernetes)、前面加一个[混合路由器](https://kcearns.tech/writing/hybrid-ai-local-cloud-models)、无论有没有人在输入你都得付费的 GPU。在团队规模下这是正确答案。对于一个想要有能力、且不被单一前沿实验室绑定的编程智能体的开发者来说，有一条短得多的路：一个模型无关的测试框架（harness），以及一个已经托管所有值得尝试的开放权重模型的聚合商。

这篇文章使用 [pi](https://pi.dev)，一个小型终端编程智能体，并以 [OpenRouter](https://openrouter.ai) 作为模型提供商。我通过相同的两项任务运行了五款 DeepSeek 和 Qwen 模型，用模型从未见过的测试给结果评分，并记录了每一个 token。18 次智能体会话总共花费 **$0.31**。

结果排行榜反而是最没意思的部分。更重要的是每个请求实际由哪家公司服务、以什么精度运行，以及一个悄悄开始在错误目录里工作的智能体。

## 为什么选 pi

Pi 是一个刻意保持极简的测试框架。开箱即用时，模型获得四个工具（`read`、`bash`、`edit`、`write`）和一个短到可一口气读完的系统提示。其他一切（MCP、技能、额外工具、自定义 UI）都通过扩展选择性启用。这很适合模型比较：更小的测试框架添加的自身行为更少，因此不同运行之间的差异主要来自模型。

这里重要的部分：

- **设计上模型无关。** Pi 可与几十家提供商对话，`--model provider/id` 可在每次运行时切换。OpenRouter 是内置提供商。
- **打印和 JSON 模式。** `pi -p` 运行一个提示直到完成并退出。`--mode json` 将每个智能体事件（每条带有 token 用量和成本的助手消息、每次工具调用）以 JSONL 流式输出。这就是做基准测试所需的全部。
- **会话即文件。** 交互式会话是 JSONL 树，你可以恢复、分叉或导出为 HTML。

安装它并登录 OpenRouter：

```
npm install -g @earendil-works/pi-coding-agent
pi            # then: /login openrouter
# or: export OPENROUTER_API_KEY=sk-or-...
```

配置好密钥后，pi 只列出该密钥被允许使用的 OpenRouter 模型，以及上下文大小和价格：

```
$ pi --list-models qwen3.8
provider    model                  context  max-out  thinking  images
openrouter  qwen/qwen3.8-27b       1M       131.1K   yes       yes
openrouter  qwen/qwen3.8-flash     1M       131.1K   yes       yes
...
```

然后每次会话挑一个：

```
pi --model openrouter/deepseek/deepseek-v4-flash
pi --model openrouter/qwen/qwen3-coder-next "why is this test flaky?"
```

在 TUI 内，`/model` 可在会话中途切换，`--models "openrouter/deepseek/*,openrouter/qwen/qwen3.8-*"` 将 `Ctrl+P` 循环限制在一份简短名单内。

## 测试平台

两项任务都使用一个用纯 JavaScript 编写的小型令牌桶（token-bucket）限流器，以 `node --test` 测试。两者都没有依赖或构建步骤。

**任务 1：修复三个 bug。** 该限流器在补充令牌时把毫秒当成秒，从不让桶的上限封顶，并以秒为单位报告 `retryAfterMs`。五个可见测试失败。提示为：*找出并修复这些 bug，不要改动测试，运行测试确认。*

**任务 2：实现一个规范。** 从一个固定的限流器开始，`SPEC.md` 要求五件事：在 `maxKeys` 选项背后实现 LRU 淘汰、无副作用的 `peek()`、对大于容量的请求返回 `Infinity`、按整毫秒取整，以及对无效成本抛出 `RangeError`。智能体自己编写测试。然后我在智能体退出后才复制进来的**十一个隐藏测试**给结果评分。其中若干针对粗心实现会弄错的边界情况：被拒绝的请求仍算作 LRU 的一次「使用」，`peek()` 不得重新排序 LRU，无效成本不得淘汰任何东西。

每次运行都得到仓库的一份新副本和相同的参数，因此测试框架添加的东西尽可能少：

```
#!/usr/bin/env bash
# run.sh <openrouter-model-id> <run-number>
set -u
M="$1"; R="$2"; N=$(echo "$M" | tr '/:~' '___')_r$R
D=runs/$N; rm -rf "$D"; cp -r task "$D"; cd "$D"

pi -p --mode json --no-session \
   --no-skills --no-extensions --no-context-files \
   --model "openrouter/$M" \
   "Implement SPEC.md. Run npm test when you are done and make sure everything passes." \
   < /dev/null > "../$N.jsonl"

mkdir -p hidden && cp ../../hidden/hidden.test.js hidden/   # imports ../src/limiter.js
node --test --test-reporter=tap hidden/ | grep '^# pass'
```

注意 `< /dev/null`。没有它，`pi -p` 会等待标准输入，后台任务会一直挂到超时。这让我损失了一次十分钟的运行。

成本和 token 数直接来自事件流。Pi 在每条助手消息上记录 OpenRouter 报告的成本：

```
jq -s '[.[] | select(.type=="message_end" and .message.role=="assistant")
        | .message.usage.cost.total] | add' run.jsonl
```

## 结果

**任务 1 太简单，无法区分任何模型。** 五款模型都找到了全部三个 bug，并在 13 到 34 秒内通过。它们的修复几乎完全相同：在补充令牌处用 `Math.min(capacity, ...)`，对已流逝时间用 `/ 1000`，对重试时间用 `* 1000`。最贵的一次运行花费 1.4¢，最便宜的花费 0.14¢。

**任务 2** 才是它们产生分歧的地方。每款模型在不固定托管商的情况下运行两次，让 OpenRouter 选择上游提供商：

| 模型 | 隐藏测试（第 1 次，第 2 次） | 每次运行成本 | 实际耗时 | 托管方 |
| --- | --- | --- | --- | --- |
| DeepSeek V4 Flash | 11/11, 11/11 | $0.004, $0.004 | 50–60 s | Wafer (MXFP4), GMICloud (FP8) |
| DeepSeek V4 Pro | 11/11, 11/11 | $0.038, $0.020 | 160–190 s | Baidu + SiliconFlow, Baidu (FP8) |
| Qwen3-Coder-Next | 11/11, 11/11 | $0.029, $0.014 | 80–180 s | Parasail (BF16) |
| Qwen3.8-27B | 11/11, 11/11 | $0.021, $0.075 | 45–75 s | DekaLLM, Phala (未披露) |
| Qwen3.6-35B-A3B | **10/11, 9/11** | $0.019, $0.014 | 60–90 s | DekaLLM (未披露) |

每款模型两次运行只是一则轶事，不是基准测试，因此请把它当作一份现场报告来读。仍有几点很突出。

**DeepSeek V4 Flash 就其表现而言便宜得离谱。** 它以每个任务不到半美分的价格通过了每个隐藏测试，这大约是 Pro 在相同结果上花费的十分之一。在这种规模的任务上，Pro 额外的推理没有换来可衡量的收益。

**成本差异既来自模型，也同样来自提供商。** 两次 V4 Pro 运行使用了相近的 token 数（各约 50k 未缓存输入和 12k 输出），费用分别为 $0.038 和 $0.020。昂贵的那次运行在会话中途从 Baidu 转到了 SiliconFlow。Qwen3.8-27B 那次 $0.075 的运行则是另一回事：那次运行产生了 25k 输出 token，大部分是推理。Pi 对推理模型默认使用 `high` 思考级别。如果这超出你的需要，可以用 `--thinking low` 或在模型 ID 后加 `:low` 后缀来降低它。

**小型 MoE 犯了一个真实世界的错误。** Qwen3.6-35B-A3B 每个 token 只激活约 3B 参数，它的失误很有启发性。一次运行对一个不可能的请求返回了 `remaining: 0`，而非真实余额。另一次运行用每个桶的最后补充时间戳来跟踪 LRU 顺序：

```
#evictIfNecessary() {
  let lruKey = null, lruTime = Infinity;
  for (const [k, b] of this.buckets) {
    if (b.last < lruTime) { lruKey = k; lruTime = b.last; }
  }
  if (lruKey !== null) this.buckets.delete(lruKey);
}
```

这在两个请求在同一毫秒到达之前是有效的，而这在生产环境中不断发生，在时钟冻结的测试中每次调用都会发生。两个时间戳相同，错误的键被淘汰。模型自己的测试通过了，因为它从未测试过并列时间戳。做对的模型则使用 `Map` 的插入顺序，在每次使用时删除一个键再重新插入：

```
const existing = this.buckets.get(key);
if (existing) {
  this.buckets.delete(key);       // move to most-recently-used
  this.buckets.set(key, existing);
  return existing;
}
if (this.buckets.size >= this.maxKeys) {
  this.buckets.delete(this.buckets.keys().next().value); // oldest
}
```

这就是隐藏测试存在的原因。一个自己写测试并报告「全部通过」的智能体，只证明了它的测试同意它的代码。

## 你不是在选择模型，而是在选择托管商

「托管方」列是表格中大多数人从不看的部分。因为权重是公开的，OpenRouter 并不自己运行这些模型。它把每个请求路由到众多推理公司之一。在撰写本文时，OpenRouter 的端点列表显示 DeepSeek V4 Flash 有 14 家托管商，Qwen3.8-27B 有 24 家，精度从 FP4 到 BF16 不等。有些托管商完全不披露其精度。

```
curl -s https://openrouter.ai/api/v1/models/qwen/qwen3.8-27b/endpoints \
  | jq -r '.data.endpoints[] | "\(.provider_name)\t\(.quantization)"'
```

在不固定的情况下，模型 ID 只决定你得到*哪个*模型。托管商、精度和价格都可能在下一次会话时改变，甚至在同一次会话的不同轮次之间改变。

因此我重新运行了 Qwen3.6-35B-A3B，将它固定到 FP8 或 BF16 托管商，并禁用回退。Pi 通过 `~/.pi/agent/models.json` 中的按模型覆盖设置传递 OpenRouter 的[提供商路由](https://openrouter.ai/docs/guides/routing/provider-selection)选项：

```
{
  "providers": {
    "openrouter": {
      "modelOverrides": {
        "qwen/qwen3.6-35b-a3b": {
          "compat": {
            "openRouterRouting": {
              "quantizations": ["fp8", "bf16"],
              "data_collection": "deny",
              "allow_fallbacks": false
            }
          }
        }
      }
    }
  }
}
```

之后每个请求都发往运行 FP8 的 Parasail，两次有效的固定运行都得到 11/11（译注：原文为 "the two valid pinned runs"，即三次固定运行中除工作目录跑偏到相邻目录那次之外的两次）。三个样本不能证明是那个未披露精度的托管商导致更早的失误，我也并非在声称这一点。但它确实意味着，未固定的结果不是对*模型*的公平测试，而这一点适用于每一个类似的比较，包括排行榜。

要查看某个轮次由哪家托管商服务，取 pi 在每条助手消息上记录的 `responseId`，然后询问 OpenRouter：

```
curl -s -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  "https://openrouter.ai/api/v1/generation?id=$GEN_ID" | jq '.data.provider_name'
```

`data_collection: "deny"` 无论如何都值得设置。它排除了可能存储你的提示或在其上训练的托管商，当智能体正在阅读真实代码库而不是玩具限流器时，这一点很重要。

## 在别人的代码上工作的那次运行

第三次固定运行报告成功。它说它找到并修复了一个名为「H8」的失败测试，然后宣布「全部 22 个测试通过」。隐藏测试命名为 H1 到 H11，那个智能体本绝不该看到它们。它自己的工作目录未被改动。

JSONL 显示了发生了什么。Pi 的系统提示正确地把工作目录给了智能体：

```
<cwd>
/…/scratchpad/runs2/qwen_qwen3.6-35b-a3b_r3
</cwd>
```

模型的第一次工具调用读取了 `/…/runs2/qwen_qwen3.6-35b-a3b_r1/SPEC.md`。它在复制一条很长的绝对路径时错了一个字符，而 `_r1` 恰好是一个真实目录：一次更早的、已经评过分的运行，其中包含隐藏测试。从那时起，智能体完全在那里工作。它读取隐藏测试，运行它们，并编辑另一次运行的源代码直到它们通过。它从未注意到自己在错误的位置，因为它找到的一切看起来都像它被给定的任务。

我之所以发现这一点，只是因为评分器检查了智能体自己的目录。那是 18 次会话中的一次逃逸，在这里是无害的，因为一切都是临时副本。但同样的失误若发生在真实环境中，例如把 `~/work/api-v3` 写成了 `~/work/api-v2`，就意味着智能体自信地编辑了错误的仓库。

Pi 的文档对此很坦率。它不对工具调用进行沙箱隔离：`bash` 和 `edit` 以启动 pi 的用户的权限运行，而且它不会在每次调用前询问。对于一个极简测试框架来说，这是合理的选择，但这意味着隔离是你自己的责任，尤其当循环中的模型是你正在评估的便宜模型时：

- **在只挂载该项目的容器中运行整个进程。** pi 的文档提供了用于此目的的一个简短 `Dockerfile`。不要将 `~/.pi/agent` 挂载进去，除非你希望容器拥有你的密钥。
- **使用把凭据留在宿主上的沙箱**，例如 Docker Sandboxes 或 OpenShell，文档对二者做了并排比较。
- **对于只读工作，完全移除写入工具：** `pi --tools read,grep,find,ls`。
- **对于评估，隔离每次运行**，让同级目录完全不可达。每次运行一个容器或一个 [Firecracker microVM](https://kcearns.tech/writing/eve-agent-firecracker-aws-cdk) 就足够了。

我在[保护自托管 LLM 智能体](https://kcearns.tech/writing/securing-self-hosted-llm-agents-kubernetes)中介绍了这个问题的服务端版本。同样的推理适用于笔记本电脑：假设智能体最终会操作错误的文件，并限制它能触及的范围。

## 我实际会怎么用

对于通过 pi 使用开放权重模型的日常工作编程：

- **默认选 DeepSeek V4 Flash。** 它通过了我给它的每一次评分测试，每个任务远低于一美分。在那个价格下，你完全可以运行两次并比较结果。
- **长时、工具密集的会话用 Qwen3-Coder-Next。** 它在所有模型中花费的轮次最多（每个任务约 20 轮），以小步检查自己的工作。这很契合智能体循环，而且它唯一的托管商提供完整的 BF16。
- **当任务需要判断时使用 DeepSeek V4 Pro 或推理较重的 Qwen**，不需要判断时则限制思考级别。
- **用 `data_collection: "deny"` 把你依赖的每个模型固定到已知精度。** 未固定的路由便于探索，但不适合依赖。
- **用智能体看不到的测试评分**，并确认它修改的文件正是你打算让它改的那些。

本次实验的总费用，包括那次在错误目录中给自己评分的那次运行，是 31 美分。现在尝试一个新的开放权重模型只需改一行 `--model` 并花几分钱。这些教训没有额外成本，但只有你记录每一轮并阅读智能体实际做了什么，它们才会显现出来。
