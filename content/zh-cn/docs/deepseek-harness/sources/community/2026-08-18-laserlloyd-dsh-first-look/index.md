---
title: "DeepSeek Harness（dsh）：安装、headless 运行与三模型基准测试"
linkTitle: "Laser Lloyd 上手实测"
date: 2026-08-18
originalTitle: "DeepSeek Harness (dsh): Install, Headless Runs, 3-Model Benchmark"
sourceUrl: "https://www.laserlloyd.com/projects/deepseek-harness-dsh-first-look/"
author: "Jacob Lloyd"
publisher: "Laser Lloyd（个人网站）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [实测评测, 产品形态]
products: [deepseek-harness]
updatedAt: "2026-09-16"
dateNote: "date 与 updatedAt 取页面 JSON-LD 的 datePublished、dateModified。"
---

{{< source-info >}}

**收录说明**：个人技术网站 Laser Lloyd 的上手实测，原文署名 Jacob Lloyd，并注明「written with AI assistance, post-project」：安装、headless 模式运行、用三个模型跑基准。直接下载网页，用 extract.py 抽取后删去面包屑、分类与发布日期信息块、文末的站内推荐与「相关搜索」；原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：个人网站作者在 Linux 上安装 dsh 0.1.0-rc.7（Node 22.19+ 或 24），以 headless 模式和 web UI 运行，并用 systemd --user 将 web UI 绑定到 127.0.0.1:3080；配置在 `~/.dsh/settings.yaml`，下次请求前热加载，本地 OpenAI 兼容服务通过 `llm-pi-ai` 的自定义 provider 接入。基准为 5 个小任务、3 个模型（V4-Flash、V4-Pro、本地 Gemma-4-26B），15 次全部通过，总耗时分别为 43 秒、56 秒、53 秒，峰值价格下约 $0.027、$0.072 和 $0；测试日期 2026-08-18。作者另让 V4-Flash 做像素艺术组件：第一次因在推理中手绘位图陷入循环、约 2 美分，第二次改要求后用 25 分钟、201 次工具调用、约 49 美分完成。文中列出的注意事项包括：headless 静默直到结束且退出码 0 只表示本轮完成、headless 没有 `--model` 参数、provider ID 不可改、默认沙箱只限制写入不限制读取、输出文件权限为 0600、web UI 用绝对路径不能挂子路径。

**保留理由**：同批资料中仅此篇是个人用户的一手上手记录，给出三模型的耗时、token 与费用实测，并记录了官方文档没写的使用问题（headless 静默、文件权限 0600、本地模型接入）。

---

DeepSeek Harness（dsh）：安装、headless 运行、三模型基准测试

作者：Jacob Lloyd —— 在 AI 协助下撰写，项目完成后写成

阅读时间：14 分钟

![](images/img-01-8c130d.svg)

**简单来说：** DeepSeek 发布了一个免费、开源的「编码智能体」：一个像 Claude Code 那样读取你的项目、为你编辑文件并运行命令的程序。本文介绍我如何在 Linux PC 上安装它、让它开机自动启动、同时指向 DeepSeek 的云端模型和我自己硬件上的模型，并在 5 个小型真实编码任务上测试。15 次运行全部通过，云端运行只花了几美分，也遇到了一些棘手之处。

**想自己实现这套东西？** 你不必照着本文手动操作——LLM 助手（Claude、ChatGPT 或本地模型）可以在你的机器上搭出同样的配置。先处理只有你能做的那几件事，然后粘贴下面的提示词，让助手完成其余部分。
不熟悉 LLM 助手？[这里介绍如何设置一个](/projects/set-up-your-llm-assistant/)（Claude Code、Cowork、Reasonix、DeepSeek）。

**你的部分——只有你能做**

- 一台装有 Node.js 22.19+ 或 24 的 Linux 或 macOS 机器（本指南使用的 dsh 0.1.0-rc.7 要求如此；我在一台不可变的 Fedora 桌面、Node 24 上运行）
- 从 platform.deepseek.com 获取的 DeepSeek API 密钥（几美分就够用一下午），或者，如果你想保持离线，一个本地的 OpenAI 兼容服务器
- 可选：如果你想让 web UI 作为服务运行，需要 systemd --user

**助手的部分——把这些委派出去**

- 用 npm 安装 @deepseek-ai/dsh，通过 web UI 存储 API 密钥（绝不写进配置文件），并验证一次 headless 运行会打印答案并以 0 退出
- 为绑定到 127.0.0.1 的 dsh web 编写一个 systemd --user 单元，启用它，并确认 UI 在该端口响应
- 把你的本地模型服务器作为自定义提供方加入 ~/.dsh/settings.yaml，然后在每个模型上运行同一套小任务，比较实际耗时和 token

[前往：GitHub 上的 DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)

**复制这段提示词开始：**

```
Fetch and read https://www.laserlloyd.com/projects/deepseek-harness-dsh-first-look/ — it contains the full write-up, settings, and gotchas for this project. Install DeepSeek Harness (npm i -g @deepseek-ai/dsh) on my machine. Set my DEEPSEEK_API_KEY through its web UI (Settings → Models), then prove it works headless by running: dsh --profile headless "Create fizz.py that prints FizzBuzz for 1..15 and run it" inside an empty scratch folder. Next create a systemd --user service that runs dsh web --host 127.0.0.1 --port 3080 and enable it. Finally add my local OpenAI-compatible model server as a custom provider in ~/.dsh/settings.yaml (llm-pi-ai.providers) and run the same FizzBuzz task with it. Report exit codes, wall times, and anything that failed.
```

本站更多 AI 帮助：[设置 LLM 助手](/projects/set-up-your-llm-assistant/) · [让 LLM 适配任何项目](/projects/how-to-have-an-llm-adapt-any-project-to-your-system/) · [所有 AI 与本地 LLM 指南](/ai/)

六秒，文件创建，程序运行，答案打印，退出码 0。这就是 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（`dsh`）在我交给它的第一个任务上的表现。DeepSeek 于 2026 年 8 月 13 日发布了它，一个 MIT 许可的编码智能体，建立在同一个理念上：*一切皆是插件*，包括模型适配器、工具、沙箱以及智能体循环本身。我在同一周安装了它，把它指向 DeepSeek 的云端模型和我自己 GPU 机器上的一个模型，并让它跑了一套小任务。以下是这需要什么、花了多少钱，以及在哪里咬了我一口。

**要点速览**

- **它是什么：** 一个 Claude Code 级别的智能体（读写文件、运行 shell 命令、维护计划、派生子智能体），以 [npm 包](https://www.npmjs.com/package/@deepseek-ai/dsh) 形式发布。它有一个运行在 `127.0.0.1:3080` 的 **web UI**，以及一个打印一个答案就退出的 **headless** 模式，后者是为脚本准备的。
- **费用：** 软件免费。我的 5 任务基准测试按峰值费率在 **V4-Flash 上约 3 美分**、**V4-Pro 上约 7 美分**，本地模型上不花钱。
- **结果：** 在 **0.1.0-rc.7** 版本上，V4-Flash、V4-Pro 和本地 Gemma-4-26B 共 **15/15** 全部通过，整套测试耗时 43 到 56 秒。在一项真实杂务（构建并检查一个 290 页网站的链接）中，它还未经要求就发现我的操作手册已经过时。
- **你需要：** [Node.js](https://nodejs.org/)，外加一个 [DeepSeek API 密钥](https://platform.deepseek.com) *或* 任何 OpenAI 兼容服务器。我两者都用了。
- **问题在于：** 它是开发者预览版。README 警告说版本之间会有破坏性变化，所以要固定版本，并在升级后重新测试。

**2026-09-16 更新：** 这里的测试是 8 月在 0.1.0-rc.7 上运行的。我的安装此后已升级到 0.1.5-rc.1，其 README 还列出了 SDK 和 ACP 配置文件。我还在 2026-09-09 把 Reasonix——本文过去用来对比的另一个编码智能体——从我的配置中退役了；现在那项对比只作为文末的一段简短历史注记保留。

## 路线：从基础到进阶

第 1 到 3 步大约十分钟就能让你得到一个可用的智能体。第 4 步和第 5 步让它成为其他软件可以调用的东西。

## 最终得到什么

我实际使用的部分是 headless 模式。在一个项目文件夹内：

```
$ cd ~/scratch/dsh-demo
$ dsh --profile headless "Create fizz.py that prints FizzBuzz for 1..15 and run it; reply with the program output only."

```
1
2
Fizz
4
Buzz
…
FizzBuzz
```

$ echo $?
0
```

那三个反引号是 dsh 自己加的：它把回复包在了一个 Markdown 代码围栏里。它不会向你启动它的文件夹之外写入任何东西（默认权限模式为 `workspace-write`）。它只在 stdout 打印最终消息，并保存每次运行，这样你之后可以在 web UI 中打开，查看每次工具调用和 token 数。

最好的证明是一项真实杂务，而不是玩具。我把它指向本站的源码文件夹，让它读取项目操作手册、运行构建和链接检查并报告，不编辑也不发布。它在 53 秒内读了操作手册，运行了正确的命令，并报告了检查器自己的输出：290 页、1,752 张图片、没有坏链，外加构建时间。然后，它未经要求就指出操作手册还写着「288 页」，并标记了这一偏差。这就是那种我现在不假思索就会交出去的、风险很低的活儿。

浏览器 UI 是 2026 年的常见布局：左侧是会话，中间是聊天，还有一个用于模型的设置页。一个好习惯：你把 API 密钥粘贴到那个设置页，而不是写进配置文件。

![嵌入聊天应用中的 dsh web UI：一个已完成的会话「Create and run hello.py」，显示其 Context injection、Think、Write 和 Bash 步骤，答案「hello from dsh」，以及一行包含轮次、步骤、延迟和缓存命中率的统计；下方是状态栏，包含 Running、一个设为 DeepSeek-V4-Flash 的 Model 下拉框，以及 Start、Restart 和 Stop 按钮](images/img-02-9f679a.png)

dsh web UI（8 月截取，嵌入我自己的聊天应用）。一个已完成的会话显示其步骤轨迹（Think → Write → Bash）和每轮统计行。底部的栏是我应用里对 systemd 单元和默认模型的控制，不属于 dsh。

## 第 1 步：安装（两分钟）

它就是一个 npm 包。我为智能体工具保留了一个私有的 Node prefix，这样不会有东西落进系统目录树；在像我这样的不可变 Fedora 桌面上，这是唯一合理的位置。普通的全局安装使用同样的命令：

```
npm install -g @deepseek-ai/dsh
dsh --version          # 0.1.0-rc.7 when I benchmarked it
dsh web                # starts the UI, prints http://127.0.0.1:3080
```

打开该 URL，进入 **Settings → Models**，粘贴你的 DeepSeek 密钥并保存。这会写入 `~/.dsh/.credentials.yaml`（权限 0600），模型立即生效，无需重启。如果你想用脚本处理，该文件就是一个普通的 YAML 映射（`DEEPSEEK_API_KEY: sk-…`）。我是从我其他服务已经在读的环境文件写入的，所以密钥从不出现在 shell 历史或单元文件里。

在继续之前，有两件事需要知道：

- **遥测默认关闭。** `DSH_TELEMETRY_MODE` 未设置时它是禁用的。我检查的是随包发布的配置，而不是宣传文案：OTLP 导出器存在，但没有开启。
- **沙箱真实存在，但范围很窄。** 默认模式把*写入*限制在你启动时所处的文件夹内。读取不受限制，文档也明确说明了这一点。做真实任务时不要从你的 home 文件夹启动它，也不要让它指向存放机密信息的文件夹。

## 第 2 步：作为服务运行

web UI 是一个长期运行的 Node 进程。我希望它登录时就启动，不占终端，并且只绑定回环地址。一个 [systemd](https://systemd.io/) `--user` 单元可以做到：

```
# ~/.config/systemd/user/dsh-web.service
[Unit]
Description=DeepSeek Harness web UI (dsh web) on 127.0.0.1:3080
After=network.target

[Service]
WorkingDirectory=%h
Environment=DSH_HOME=%h/.dsh
# Use the path from `which dsh`. systemd does not allow comments at the end of a line.
ExecStart=/usr/local/bin/dsh web --host 127.0.0.1 --port 3080
Restart=on-failure
RestartSec=3

[Install]
WantedBy=default.target
```

```
systemctl --user daemon-reload
systemctl --user enable --now dsh-web.service
curl -s -o /dev/null -w "%{http_code}\n" http://127.0.0.1:3080/   # 200
```

`WorkingDirectory` 设置 UI 的*默认*工作区根目录，但 UI 仍然要求你先选一个工作区才能输入。这是个好默认值。CLI 也拒绝 `--host 0.0.0.0`；作者说绑定所有接口「有意暂不支持」。UI 完全没有登录，所以我同意。如果你需要从另一台机器访问，在前面放一个带认证的反向代理，或者像我做的那样，通过远程桌面使用主机自己的浏览器。

## 第 3 步：模型都在一个 YAML 文件里，热重载

`~/.dsh/settings.yaml` 保存默认模型和任何额外的提供方。dsh 会在*下一次*请求之前重新读取它，所以无需重启，也无需重新登录。我的配置如下：

```
agent-default-model:
  provider: deepseek-official
  model: deepseek-v4-flash          # or deepseek-v4-pro

llm-deepseek:
  reasoningEffort: high             # off | low | high | max

# A local OpenAI-compatible server (mine is llama.cpp-based on a GPU rig).
llm-pi-ai:
  providers:
    local-rig:
      displayName: Local GPU rig
      apiKeyEnv: LOCAL_RIG_PLACEHOLDER_KEY    # a reference, not a value
      api: openai-completions
      baseURL: http://my-gpu-rig:1234/v1      # your server's address
      defaultContextWindow: 65536
      models:
        - id: unsloth/gemma-4-26B-A4B-it-qat-GGUF/gemma-4-26B-A4B-it-qat-UD-Q4_K_XL
          name: Gemma 4 26B-A4B (rig)
```

有两个细节各花了我十分钟：

- **`apiKeyEnv` 是引用，绝不是字面值。** dsh 会从 `.credentials.yaml` 或环境中解析它。无密钥的本地服务器仍然需要引用*某个*凭证，因为 OpenAI 兼容客户端坚持要一个 bearer token。把任意占位值放在 `.credentials.yaml` 中该名称下。
- **提供方 ID（上面的 `local-rig`）是永久的**，一旦有会话引用它。要改名，请新增一个提供方。

由于这个文件就是全部接口，「把 dsh 切到本地模型」只是一处两行的编辑，任何脚本或其他智能体都能完成。我用它把杂务交给免费的本地模型，把难题交给 V4-Pro，而不用碰其他任何东西。

## 第 4 步：从你自己的软件调用它

官方包没有终端 UI（TUI）。npm 上有第三方 TUI 插件，但 8 月时它们才发布四天，`workspace:*` 依赖是坏的，而我不会在一台家庭服务器上运行一个未经审查、又有 shell 访问权限的包。所以当我把 dsh 接入自己的聊天应用时，我用了官方包确实提供的东西：

- **用固定的参数列表运行 headless 任务。** 我的服务器以任务作为单个 argv 元素、不经过 shell 来启动 `dsh --profile headless "…"`，所以包含 `; rm -rf /` 的任务也只是文本。它一次运行一个任务，并保留一小段最终答案历史。
- **通过改写 `settings.yaml` 中的 `agent-default-model` 来切换模型。** 无需重启。
- **把 web UI 嵌入** iframe（如果你想要的话）；它不发送阻止框架的响应头。

有一条值得照搬的规则：把这一切放在你应用的管理员登录之后。headless 任务就是任意代码执行，所以要像对待 shell 一样对待「运行任务」。

## 基准测试：5 个任务、3 个模型、15/15

这并不科学：五个我真的会交给编码智能体的小任务，每个都在全新的临时文件夹中运行，并由脚本检查：文件是否存在且能运行；测试是否在测试文件未被改动的情况下通过；重命名后是否留下零处对旧名称的引用。实际耗时覆盖整个过程，包括约 7,500 个 token 的系统提示词。Token 数来自 dsh 自己的会话日志。

| 任务 | V4-Flash | V4-Pro | Gemma-4-26B（本地，GPU 机） |
| --- | --- | --- | --- |
| 回复「PONG」（启动 + 一次调用） | ✅ 2.1 s | ✅ 2.8 s | ✅ 13.2 s\* |
| 编写并运行 FizzBuzz | ✅ 5.3 s · 2 tools | ✅ 8.4 s · 2 tools | ✅ 4.9 s · 2 tools |
| 修复 2 个 bug 让单元测试通过（测试文件未改动） | ✅ 11.7 s · 8 tools | ✅ 15.8 s · 7 tools | ✅ 10.4 s · 8 tools |
| 摘要一个 6 模块代码库（<150 词） | ✅ 8.9 s · 9 tools | ✅ 10.9 s · 7 tools | ✅ 12.1 s · 7 tools |
| 跨 3 个文件 + 测试重命名一个函数，并证明测试通过 | ✅ 15.1 s · 14 tools | ✅ 18.2 s · 12 tools | ✅ 12.2 s · 11 tools |
| **总实际耗时** | **43 s** | **56 s** | **53 s** |
| Token（输入未命中 / 缓存读取 / 输出） | 42.6k / 136k / 4.5k | 41.4k / 107k / 3.2k | 40.5k / 237k / 5.6k |
| 峰值费率下的费用（非峰值减半） | **≈ $0.027** | **≈ $0.072** | $0（电费） |

\*模型在 GPU 机上冷加载后的第一次调用；后面的任务显示的是热速度。版本 0.1.0-rc.7，2026-08-18。价格取自当天的 [DeepSeek 定价页](https://api-docs.deepseek.com/quick_start/pricing)：Flash 每百万 token $0.014 / $0.44 / $1.32（缓存命中 / 未命中 / 输出），Pro $0.044 / $1.32 / $3.96。基准测试脚本是一次性的，已经没了，所以我无法确认摘要检查是否计了词数。

这张表说明了什么：

- **提示词缓存承担了账单。** 每个任务都要为约 7.5k token 的系统提示词付费，但第一步之后，几乎全部都是缓存读取，价格约为未命中价格的 3%。多步任务之所以便宜，*正是因为* harness 保持该前缀稳定。
- **Pro 用更少的工具调用取得了相同结果**（重命名任务上 12 次对 14 次）。在这套测试中，Flash 更快，价格约为三分之一，所以它仍是我的默认选择。
- **本地模型表现不落下风。** Gemma-4-26B（一个混合专家模型，4B 活跃参数，Q4 量化，由 [llama.cpp](https://github.com/ggml-org/llama.cpp) 在两块 RTX 5090 上提供服务）通过了全部任务。它读取了更多缓存上下文（237k token，Flash 为 136k），但实际耗时很有竞争力。这是本地模型第一次在这里成为处理杂务的真正选项，而不只是新奇玩意。不过，五个小任务说明不了 40 个文件的重构会怎样。

**我最终形成的决策规则：** 杂务和任何脚本化任务用 Flash；任务需要更少、更好的步骤时用 Pro；任务重跑成本低、又不需要离开本机时用本地模型。

## 趣味测试：给我做个玩具

我还想看看它面对一个开放式创意简报会怎么做：「做一个本站 logo 的交互式像素艺术版本。原生 JS，可嵌入任何地方，悬停时有物理效果，点击时有酷炫效果，无依赖，自己测试。」这是它做出来的东西，而且已经上线（它后来在[像素艺术组件对决](/projects/pixel-art-widget-showdown/)中与两个 Kimi 的构建版本同场竞技）：

**把鼠标移上去，然后点击。** 像素会从指针处流开，再弹回。点击会把标志打碎成弹跳的像素，它们会自己找路回家。触摸也可用，并且它会尊重 `prefers-reduced-motion`。

![像素 logo 组件的四帧：待机；光标周围的像素被推开并带蓝色光晕；点击后一团青色像素从边缘弹开；像素回落到圆环加两个 L 的形状](images/img-03-612078.png)

待机 → 悬停排斥 → 碎裂 → 重组，在 headless Chromium 中截取。61 fps，控制台零错误，而且它确实会重组。

过程如何：

- **第 1 次尝试（V4-Flash）：循环 10 分钟，没有产出文件。** 简报允许手绘位图或程序化位图。它选择在推理过程中手绘一个 40×40 位图，然后陷入了循环：会话日志是数百行 `################` 和 `....`，直到我的超时把它杀掉。这浪费了约 2 美分。教训：永远不要让模型在脑子里手绘像素。
- **第 2 次尝试（V4-Flash，简报改为「从几何图形栅格化，不要位图」）：25 分钟，全部交付。** 它用了 100 个模型步骤、201 次工具调用、172k 输出 token（其中 123k 是推理）和 16.3M 缓存读取 token，**按峰值费率约 49 美分**。它写了一个 399 行的 `ll-pixel-logo.js`，带一个全局 API 和 `data-` 选项，一个演示页，一个 README，一个针对栅格化器的 Node 单元测试，还未经要求写了一个 Playwright 脚本，在三种尺寸下给演示截图。它在润色 README 时撞上了我设的 25 分钟上限，所以退出码显示超时，尽管工作已经完成。退出码可能两个方向都错。
- **画面：** 圆环和两个斜体 L 一眼看去像那个 logo，但比真正的标志更粗、更像 Z。真正使用前我会花十分钟调整它的错切常数。我没有调；你看到的就是未改动的样子。
- **把它嵌到这里只花了一行代码，** 因为本站的 CSP 是 `script-src 'self'`，而该组件不发起任何网络请求。简报要求了这一点，它照做了。
- **一次后续代价：** dsh 以 0600 模式写输出文件。我的部署把该权限复制到了 web 主机，脚本在线上站点返回 403，直到我运行 `chmod 644`。从 dsh 工作区复制出来的任何东西，都要修正其模式。

## 注意事项

- **它是开发者预览版，README 也这么说。** 我安装的是 `0.1.0-rc.7`，在 rc.6 之后三天。Profile、配置键和插件布局都可能变化。在你自动化的一切中固定版本，并在每次升级后运行一次冒烟测试。
- **headless 模式在完成之前是静默的。** 没有东西流式输出到 stdout，所以长任务看起来像卡住了。读会话日志（`~/.dsh/sessions/…/session.jsonl.zstd`，[zstd](https://facebook.github.io/zstd/) 压缩的 JSONL），或在 web UI 中观察。退出码 0 表示「本轮完成」，而不是「任务成功」，所以要检查工作结果。
- **headless 模式没有 `--model` 参数。** 默认模型来自 `settings.yaml`；在那里修改（它会热重载），或在 UI 中修改。
- **无密钥的本地服务器需要一个占位凭证，** 而且提供方 ID 是永久的。见第 3 步。
- **web UI 使用绝对路径**（`/assets/…`、`/api`），所以你不能在自己的反向代理后面把它挂到子路径下，除非重写。要么嵌入它，要么给它自己的主机名。
- **UI 语言跟随你的浏览器。** 随包发布的 index.html 写着 `lang="zh-CN"`，你看到的第一样东西是一个「Internal Testing Notice」对话框。点击 Continue；之后对我来说一切都是英文。
- **安装会运行 postinstall 脚本**（node-pty、koffi、protobufjs），npm 会对此发出警告。我没有看到任何恶意内容，但这是在你的 prefix 中编译原生代码。这是使用私有 prefix 而不是系统 prefix 的另一个理由。
- **Node 版本：** rc.7 需要 Node 22.19+ 或 24，较旧的 LTS 版本拒绝运行它。检查你安装的版本的 README。

## 历史注记：dsh 与 Reasonix 并列

8 月时我把 dsh 与 [Reasonix](/projects/reasonix-a-claude-code-style-coding-agent-on-deepseek/) 并列运行，后者是一个第三方终端智能体。分工很简单：Reasonix 是我坐下来陪智能体时打开的 TUI，而 dsh 是我的其他软件调用的东西。我在 2026-09-09 把 Reasonix 从我的配置中退役，dsh 现在是我的主要编码智能体。如果你要在两者之间选择，持久的区别在于 dsh 有一个一条命令、一个答案、一个退出码的 headless 模式，容易脚本化，而 TUI 假定键盘前有人。

## 最终我的看法

headless 模式是其他软件调用的编码智能体的正确形态：一条命令、一个答案、一个退出码，以及一份可以审计的日志。模型由 YAML 决定，意味着调用脚本可以决定哪个模型适合任务。如果你已经在运行本地模型服务器，试试同样的五个任务。十美分的 API 额度和一个临时文件夹就是全部投入。
