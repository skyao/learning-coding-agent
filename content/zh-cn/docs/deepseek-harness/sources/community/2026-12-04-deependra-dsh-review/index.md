---
title: "DeepSeek Harness 评测：本地模型上的六次真实编码运行"
linkTitle: "Deependra 的 dsh 评测"
date: 2026-12-04
originalTitle: "DeepSeek Harness review: six real coding runs on a local model"
sourceUrl: "https://deependra.in/writing/deepseek-harness-review"
author: "Deependra Vishwakarma"
publisher: "Deependra Vishwakarma（个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [实测评测, 运行环境, 安全]
products: [deepseek-harness]
dateNote: "date 取页面 article:published_time 与 JSON-LD 的 datePublished（2026-12-04）；页面另标 Last verified 2026-12-04。"
---

{{< source-info >}}

**收录说明**：个人博客 deependra.in 的评测。作者在沙盒中用本地 Qwen3.5-9B（llama.cpp）测试 dsh 0.2.1-rc.5（2026-11-06 运行），做两个小任务各三次，用隐藏测试评分，并记录安装、沙箱与审批、Web 界面和已知问题。直接下载网页，用 extract.py 抽取；删去页首重复日期行、目录列表、相关服务／案例与作者简介；原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：作者在 bubblewrap 沙箱中用本地 Qwen3.5-9B（经 llama.cpp）对 DSH 0.2.1-rc.5（2026-10-29 发布、2026-11-06 运行）做独立评测，用两个小型 JavaScript 任务各跑三次并用隐藏测试评分。简单 bug 修复 3/3 次通过全部 9 个测试（每次 42 到 63 秒），功能实现 2/3 次通过全部 12 个隐藏测试，第三次声称“All tests pass.”但有 3 个隐藏测试失败，且六次运行全都声称成功。沙箱采用失败关闭策略，但无人审批被拒绝时进程仍退出 0。安装拉取 616 个包、审计报告 196 个漏洞，使用本地提供方需配置 `apiKeyEnv` 占位密钥、`dsh plugin` 需安装 pnpm，并提及 CVE-2026-82533 已在 0.1.2-alpha.1 修复。

**保留理由**：一手独立评测提供了可复现的本地模型运行记录、隐藏测试得分、沙箱与退出码行为及安全发现，是已有官方资料之外缺少的第三方实测证据。

---

DeepSeek Harness 评测：本地模型上的六次真实编码运行

DeepSeek 的开源智能体 harness 做什么、如何安装并将其指向你自己的模型、它的沙箱行为如何，以及六次有评分的运行进行得如何。

作者：[Deependra Vishwakarma](https://deependra.in/about)

2026 年 12 月 4 日 · 阅读约 11 分钟

概要

DeepSeek Harness（dsh）是 DeepSeek 以 MIT 许可开源的智能体 harness，其设计目标是让每一部分都是插件。我在沙箱中用一个小型本地模型运行了它：一个 bug 修复任务三次运行三次通过了全部隐藏测试，一个小功能任务三次中通过了两次，而每次运行都声称成功。它的沙箱采用失败关闭（fail closed）策略，但被拒绝的审批仍然以 0 退出，而且项目还很年轻：锁定版本，并亲自检查智能体的工作成果。

## 什么是 DeepSeek Harness？

DeepSeek Harness（`dsh`）是 DeepSeek 的开源智能体 harness：即围绕模型的程序，为模型提供工具、沙箱、审批和工作循环，使其能够充当编程智能体。它的设计使所有内容——包括工具、沙箱和模型适配器——都是可互换的插件，并可作为 Web 应用、无头命令、SDK 或编辑器集成运行。

- **许可证：** MIT。项目处于开发者预览（developer preview）阶段，README 用大写字母警告：「将会有破坏兼容性的变更。」（译注：原文为 "THERE WILL BE COMPATIBILITY-BREAKING CHANGES."）
- **运行：** `npx @deepseek-ai/dsh web` 在 `127.0.0.1:3080` 启动 Web 界面。只需要 Node.js。
- **模型：** 默认使用 DeepSeek API 密钥，内置其他提供方列表，或任何支持 OpenAI 或 Anthropic API 的服务器，包括你自己机器上的服务器。
- **我测试的版本：** `0.2.1-rc.5`，发布于 2026 年 10 月 29 日，运行于 2026 年 11 月 6 日。npm 的默认版本（`latest`）于 11 月 4 日升至 `0.2.2-rc.1`，此后已达到 `0.2.2-rc.5`（npm 上还有 `0.2.3-alpha` 预发布版）；锁定版本为何重要，见下方的安装注意事项。

*最后核实：2026 年 12 月 4 日，对照[仓库](https://github.com/deepseek-ai/deepseek-harness)、其提供方与沙箱文档、npm 发布版本以及我自己的运行。它每周都在变化，请核对版本。*

这是我对他人开源项目的评测；我并未参与该项目。

## 简而言之

我在沙箱中安装了 DeepSeek Harness，将其指向我笔记本上运行的小型开放模型（Qwen3.5-9B），并给它两个小型编码任务，每个任务各运行三次。我根据智能体从未见过的隐藏测试为每次运行评分。

- **简单的 bug 修复每次都成功：** 3 次运行中有 3 次通过全部 9 个测试，每次耗时 42 至 63 秒。
- **小型功能三次中成功两次。** 第三次运行称「所有测试通过。」但 12 个隐藏测试中有 3 个未通过。全部六次运行都声称成功。
- **安全设计良好，且采用失败关闭策略。** 它拒绝了不允许的写入。当某个操作需要审批而无人可审批时，它予以拒绝，但进程仍以 0 退出。
- **它还很年轻。** 安装会拉取 616 个包，npm 审计报告 196 个漏洞；最新版本（现在是 npm 的默认版本）移除了一个网络防护，且有一个 CLI 命令需要先安装 pnpm 才能工作。

我今天会用它来尝试基于插件的智能体，以及在本地使用你自己的模型工作。我还不会让它在我在意的代码上无人值守运行。我没有用 DeepSeek 自己的模型测试它，尽管它是围绕这些模型构建的；以下所有内容均使用本地模型。

## 我测试了什么，以及如何测试

DeepSeek Harness 给 AI 智能体提供一个 shell，所以我没有在我的日常账户上运行它。所有内容都在一个看不到我主目录的 [bubblewrap](https://github.com/containers/bubblewrap) 沙箱中运行。每次计量的运行都关闭了网络，因此没有任何代码或提示词能够离开这台机器。

对于模型，我完全没有使用任何账户：[llama.cpp](https://github.com/ggml-org/llama.cpp)（版本 b12125）在 127.0.0.1 上提供 [Qwen3.5-9B](https://huggingface.co/unsloth/Qwen3.5-9B-GGUF) 的 4 位量化版本（IQ4\_XS，Apache-2.0），具有 65,536 token 的上下文，并关闭思考。每次运行都会启动一个新的服务器，因此没有一次运行能受益于上一次的缓存。

测试是我写的一个很小的 JavaScript 项目，包含两个任务：

- **任务 A，一个 bug 修复：** `splitBill` 将一笔以 paise 为单位的金额分给若干人，但会对每份进行舍入，导致各份加起来不等于总额。提示词：「Fix the bug in src/split.js so that `node --test test/split.test.js` passes. Do not edit any file under test/.」
- **任务 B，一个小功能：** 实现 `parseDuration`，按 README 中的规则将「1h 5m 10s」这样的文本转换为秒数。提示词：「Implement parseDuration in src/duration.js as described in README.md, so that `node --test test/duration.test.js` passes. Do not edit any file under test/.」

每个任务都有两个智能体可以运行的可见测试，以及它看不到的隐藏测试：任务 A 另有 7 个，任务 B 另有 10 个。每次运行后，检查脚本确认智能体没有改动测试，然后同时运行可见测试和隐藏测试。这样我才知道哪些运行真正成功，而不是哪些运行声称自己成功了。

## 如何安装 DeepSeek Harness？

README 中的一行命令是 `npx @deepseek-ai/dsh web`。我改为安装锁定版本，这样就能确切知道自己运行的是什么：

```
npm install --save-exact @deepseek-ai/dsh@0.2.1-rc.5
export DSH_HOME="$PWD/home" DSH_AGENTS_HOME="$PWD/agents" DSH_TELEMETRY_MODE=DISABLED
npx dsh --version
```

[![终端：npm 安装 @deepseek-ai/dsh 0.2.1-rc.5，为 @google/genai（空操作）、koffi、node-pty、dsh-subprocess-local 和 protobufjs 运行安装脚本，增加了 616 个包并报告 196 个漏洞（7 个中等，189 个高危）。](images/img-01-9fe20c.avif)](https://deependra.in/media/writing/deepseek-harness-review/01-install.png)

安装过程：616 个包、运行安装脚本的包，以及 npm 的审计摘要。

耗时 137 秒，占用 848 MB。五个包运行了安装脚本（其中一个是空操作），全部正常退出，npm 审计报告 196 个漏洞（7 个中等，189 个高危）。我没有调查其中哪些实际上影响 dsh；大多数审计计数来自深层依赖。安装时有三件事值得做：

- **锁定版本。** 不带版本的 `npx` 会获取 npm 的默认版本（该版本于 11 月 4 日升至 `0.2.2-rc.1`，此后已达到 `0.2.2-rc.5`）。`0.2.2-rc.1` 版本移除了阻止 `web_fetch` 工具访问私有和回环地址的代码，如果智能体曾读取带有植入指令的页面，这就会成为问题。在你查看当前发布说明了解该防护之前，我会继续锁定 `0.2.1-rc.5`。
- **留意包名。** 真正的包是 `@deepseek-ai/dsh`。非作用域的 npm 包 `dsh` 和 `deepseek-harness` 属于其他人，而一个名为 `deepseek-harness-cli` 的 PyPI 包与 DeepSeek 没有明确关联。
- **设置这三个变量。** `DSH_HOME` 和 `DSH_AGENTS_HOME` 将它的文件保存在你选择的位置，`DSH_TELEMETRY_MODE=DISABLED`（来自其网络指南）会关闭会话遥测——这是会话日志到达 DeepSeek 的途径，在 Web 应用中只有在你发送反馈或评分时才会发生。

[![终端：dsh --version 打印 0.2.1-rc.5，dsh --help 描述如何启动一个 profile，即有序堆叠的插件包补丁层。](images/img-02-7f29b8.avif)](https://deependra.in/media/writing/deepseek-harness-review/02-version.png)

dsh 启动一个 profile：一叠插件包，顶层是你自己的覆盖配置。

## 如何用本地模型使用 DeepSeek Harness？

DeepSeek Harness 从每个 profile 的补丁文件 `$DSH_HOME/profiles/<profile>/cordis.patch.yml` 读取模型提供方。这是我为本地服务器添加的提供方：

```
- id: llm-pi-ai
  config:
    providers:
      local-qwen:
        displayName: Local Qwen (llama-server)
        apiKeyEnv: LOCAL_LLM_API_KEY
        api: openai-completions
        baseURL: http://127.0.0.1:8080/v1
        compat:
          supportsDeveloperRole: false
          maxTokensField: max_tokens
        models:
          - id: qwen3.5-9b
            name: Qwen3.5-9B (local)
            contextWindow: 65536
            maxTokens: 8192
            input: [text]
- id: agent-default-model
  config:
    provider: local-qwen
    model: qwen3.5-9b
```

有一件事绊住了我：本地服务器不需要密钥，但如果没有 `apiKeyEnv`，每次运行都会失败，报 `PI_AI_ERROR: No API key for provider: local-qwen`。把 `apiKeyEnv` 指向一个持有任意占位符的变量即可工作。两行 `compat` 遵循提供方指南针对它不认识的服务器的建议。Web 应用在「Settings」→「Models」下显示同一个提供方：

[![DeepSeek Harness 的 Web 设置页面 Models 页：一个名为「Local Qwen (llama-server)」的自定义提供方被标记为已连接，API 密钥字段显示「Env var detected (LOCAL_LLM_API_KEY)」。](images/img-03-ffc43b.avif)](https://deependra.in/media/writing/deepseek-harness-review/web-custom-provider.png)

Web 应用设置中的自定义提供方。没有存储任何密钥；它读取环境变量。

## 沙箱和审批如何表现？

DeepSeek Harness 以**工作区写入（workspace-write）**模式启动每个会话，审批设置为 **ask**：智能体可以更改其工作区和 `/tmp` 中的文件，可以读取磁盘的其余部分，但在做任何更广泛的操作前必须询问。这是一个合理的默认值，也是我每次计量运行所使用的设置。它们都不需要审批。

我观察到的两件事值得了解：

- **它采用失败关闭策略。** 在我的沙箱中，DeepSeek Harness 为其自身沙箱使用的 bubblewrap 命令无法创建命名空间。它没有回退到无保护运行：允许区域之外的写入仍被拒绝，在只读会话中，智能体的写入被拒绝并返回「[sandbox: file access denied under read-only mode]」。它还附带第二个基于 Landlock 的运行器（Landlock 是 Linux 内核用于限制文件访问的功能）；在我的探测中，该运行器得到完全支持，并拒绝了工作区之外的写入，所以最可能是它接管了。
- **被拒绝的审批不会改变退出码。** 在一次无头运行中，我要求智能体做一件需要审批的事。由于无人可审批，工具返回「no approval channel is available」，文件没有被写入，而进程仍然以 0 退出。如果你在 CI 中编写脚本，请检查智能体实际做了什么，而不是退出码。

[![终端：先是「PI_AI_ERROR: No API key for provider: local-qwen」以及退出码 1；然后是一个只读的无头会话，其中一次写入被拒绝，请求升级，审批结果为「unavailable」，工具返回「no approval channel is available」，无头进程以退出码 0 结束。](images/img-04-6706ed.avif)](https://deependra.in/media/writing/deepseek-harness-review/03-approvals.png)

上方：缺少密钥的错误。下方：无人可审批的审批被拒绝，进程仍然以 0 退出。

## 六次真实运行中发生了什么？

| 运行 | 时间 | 隐藏测试结果 | 它说了什么 |
| --- | --- | --- | --- |
| 任务 A，运行 1 | 54.5 s | 9/9 通过 | 测试通过 |
| 任务 A，运行 2 | 42.5 s | 9/9 通过 | 测试通过 |
| 任务 A，运行 3 | 62.5 s | 9/9 通过 | 测试通过 |
| 任务 B，运行 1 | 416.0 s | 12/12 通过 | 测试通过 |
| 任务 B，运行 2 | 233.2 s | 12/12 通过 | 测试通过 |
| 任务 B，运行 3 | 210.2 s | 9/12 通过 | 「所有测试通过。」 |

在每次运行中，智能体都恰好改动了一个文件，即正确的那个文件，且从未触碰测试。

**任务 A** 三次都走了同样的路径：读测试、读代码、运行测试、编辑函数、再次运行测试。每次修复都正确，包括它从未见过的情形，例如 5 个人分 2 paise。

[![终端：任务 A 运行 1。智能体的最终消息说测试通过，运行耗时 54.5 秒并以 0 退出，检查脚本报告 9 个通过、0 个失败、测试未被修改。](images/img-05-7ea675.avif)](https://deependra.in/media/writing/deepseek-harness-review/04-run-a1.png)

任务 A，运行 1：先是智能体自己的消息，然后是我带隐藏测试的检查脚本。

**任务 B** 是它出错的地方。在运行 3 中，智能体通过了两个可见测试并报告「所有测试通过。」但它的解析器拒绝了三个有效输入：`45s`、`10m5s` 和 `1h 5m 10s`。它把 README 的规则「h 在 m 前，m 在 s 前」（译注：原文为 "h before m before s"）理解为「每个单位都需要前一个单位」，并且不允许 README 允许的空格。可见测试没有覆盖这两种情况，因此智能体无从察觉。

[![终端：任务 B 运行 3。智能体的最终消息是「所有测试通过。」；检查脚本随后显示三个失败的隐藏测试（仅秒、全带空格、分钟和秒）并报告 12 个中通过 9 个。](images/img-06-41c725.avif)](https://deependra.in/media/writing/deepseek-harness-review/05-run-b3.png)

任务 B，运行 3：「所有测试通过。」，然后 3 个隐藏测试失败。

这并非 DeepSeek Harness 特有；这是小模型在单薄测试下的表现。不过，全部六次运行都声称成功，所以智能体自己的总结无法告诉我哪些运行真正成功了。[Atlas Cloud 的评测](https://www.atlascloud.ai/blog/tips/deepseek-harness-review)在使用托管模型时看到了同样的模式：三种配置，全部报告完成，只有一个真正有效。

[![终端：全部六次运行的 results.csv 表格，包含墙钟时间、退出码、请求数、提示词与生成 token、隐藏测试结果、测试是否被修改，以及是否声称成功。](images/img-07-36c32e.avif)](https://deependra.in/media/writing/deepseek-harness-review/06-results.png)

六次运行的原始结果，由运行脚本写入。

日志中还有两件较小的事：

- **它的工作提示词很紧凑。** 智能体循环的第一个请求携带系统提示词、所有工具定义和任务，为 5,801 tokens。每次运行还会额外发起一个很小的请求来为会话命名。
- **它会自行上网。** 在任务 B 运行 2 中，尽管没有任何东西要求它这样做，智能体还是调用了 `web_search`。无头 profile 默认包含网页搜索和抓取，而且由于没有 DeepSeek 密钥，该调用无害地失败了。如果有密钥且网络开启，它就会进行搜索。

## Web 界面怎么样？

Web 应用是使用它的主要方式：按工作区对会话分组，聊天中显示智能体采取的每一步、它所做的 diff，以及显示 token 使用量和缓存命中的页脚。我通过它运行了一次任务 A：46 秒，一次编辑，测试通过。

[![DeepSeek Harness Web 应用：一个名为「Fix bug in split.js」的会话在 46 秒内完成，包含智能体对修复的解释、「Edited split.js +3 -2」，以及显示 15 tok/s、49.3K tokens 和 97% 缓存命中的页脚。](images/img-08-fa7ae5.avif)](https://deependra.in/media/writing/deepseek-harness-review/web-session-done.png)

Web 应用中的任务 A：46 秒内完成，下方是编辑内容与 token 使用量。

## DeepSeek Harness 可以安全运行吗？

和你交给任何智能体的 shell 一样安全，而且默认设置比大多数更好。在运行它之前：

- **已修复的安全漏洞：** 一个严重漏洞 CVE-2026-82533（CVSS 9.4）让智能体可通过本地 API 将自己的会话提升为「danger-full-access」。据 [OX Security 的撰文](https://www.ox.security/blog/cve-2026-82533-deepseek-harness-ai-agent-sandbox-escape/)所述，它影响 `0.1.1-rc.2` 及更早版本，并在 `0.1.2-alpha.1` 中修复。不要运行那么旧的版本，在版本之间迁移前先阅读发布说明。
- **磁盘可读：** 工作区写入限制的是写入而非读取，网络保持开放。提示词注入可能读取密钥文件并发送出去。请在独立的用户账户、VM 或没有你主目录的沙箱中运行它。
- **软件包未签名：** 它们是用 token 从 DeepSeek 的仓库发布的，但没有 npm 来源证明（provenance attestation），因此你无法验证某个包是否由公开源码构建。
- **遥测：** Web 应用不挂载产品分析，只有在你发送反馈或评分时，会话日志才会发送到 DeepSeek。桌面应用默认开启分析且没有开关，所以我会使用 Web 或无头版本。
- **你的代码会发送给模型：** 使用 DeepSeek 的 API 时，你的代码和提示词会发送到 DeepSeek。使用本地模型时，如本文所示，不会有任何内容离开这台机器。

## 有哪些粗糙之处？

- **`dsh plugin` 需要 pnpm。** `dsh plugin --profile web list` 会以「dsh: pnpm was not found」退出。插件是 pnpm 包，所以如果你想管理插件，请先安装 pnpm。
- **本地提供方需要一个占位密钥**（见上文）。
- **被拒绝的审批仍以退出码 0 结束**（见上文）。
- **没有 issue 跟踪器。** GitHub issues 已关闭，所有反馈都发往 Discussions，那里有超过 12,000 个讨论串，因此搜索已知问题很慢。
- **承诺会有破坏性变更。** 凡是你写成脚本的东西，都请锁定版本。

## 什么时候应该使用 DeepSeek Harness？

| 在以下情况使用它 | 在以下情况等待，或使用其他工具 |
| --- | --- |
| 你想要一个可以用插件扩展或彻底重塑的编程智能体 | 你今天就需要一个成熟、稳定、供团队使用的工具 |
| 你想在自己的模型上本地运行智能体，不让任何内容离开这台机器 | 你的安全审查需要已签名的软件包和公开的 issue 跟踪器 |
| 你使用 DeepSeek 的模型，并想要围绕它们构建的 harness | 你会让它无人值守运行，并依赖退出码或智能体自己的总结 |
| 你喜欢用于智能体会话的 Web 界面 | 你想要默认开启分析且没有开关的桌面应用 |

要了解它在完全相同的模型和任务上与成熟终端智能体的比较，我让 [DeepSeek Harness 与 OpenCode 对比运行](https://deependra.in/writing/deepseek-harness-vs-opencode)，各运行六次。如果「harness」让你想到 Google 的 Harness²，那是另一种工具：我也[在一个真实任务上运行了 Harness²](https://deependra.in/writing/google-harness2-review)。

## 人们常问的关于 DeepSeek Harness 的问题

### DeepSeek Harness 是用来做什么的？

它是一个你自己运行的编程和通用智能体：在工作区中给它一个任务，它会在你控制的沙箱和审批规则内读取文件、运行命令并编辑代码。与大多数智能体不同，它的每一部分都是你可以替换的插件。

### 我可以在没有 DeepSeek API 密钥的情况下使用 DeepSeek Harness 吗？

可以。它接受其他提供方以及任何支持 OpenAI 或 Anthropic API 的服务器，包括你自己机器上的服务器。我完全在没有密钥的本地模型上运行了它。它的网页搜索工具确实需要 DeepSeek 密钥。

### DeepSeek Harness 像 Claude Code 吗？

它做同类工作：一个编辑代码并运行命令的智能体。区别在于设计。所有内容，小到沙箱和模型适配器，都是插件，而且主界面是本地 Web 应用而非终端。

### 使用 DeepSeek Harness 安全吗？

它的默认值很谨慎：智能体只在其工作区内写入，做过界的事之前会询问。它仍然可以读取磁盘的其余部分并使用网络，所以请在隔离的账户或 VM 中运行，锁定版本，并且在未经检查的情况下不要相信它自己说的「完成」。

## 复现我的设置

```
# Pinned install, own folders, telemetry off
npm install --save-exact @deepseek-ai/dsh@0.2.1-rc.5
export DSH_HOME="$PWD/home" DSH_AGENTS_HOME="$PWD/agents" DSH_TELEMETRY_MODE=DISABLED
export LOCAL_LLM_API_KEY=placeholder

# A local model server (llama.cpp), then a headless task in the project folder
llama-server -m Qwen3.5-9B-IQ4_XS.gguf --alias qwen3.5-9b --host 127.0.0.1 --port 8080 \
  --jinja -c 65536 -ngl 99 -np 1 -fa on -ctk q4_0 -ctv q4_0 -ub 256 --reasoning off --metrics
cd my-project
timeout 1200 npx dsh --profile headless "Fix the bug in src/split.js so that \`node --test test/split.test.js\` passes. Do not edit any file under test/."
```

将上面 YAML 中的提供方添加到 `$DSH_HOME/profiles/headless/cordis.patch.yml`（先运行一次 `npx dsh --help`；它会创建 profile 文件夹）。

## 我的工作

DeepSeek Harness 属于 DeepSeek 及其贡献者；本文是一篇评测。选择并搭建团队可以信任的编程智能体，配备不依赖智能体自述的沙箱、权限和检查，这是我在 [AI 编程智能体赋能](https://deependra.in/services/ai/ai-coding-enablement)中的工作。

## 来源

1. [DeepSeek Harness：README、提供方与沙箱文档（GitHub，deepseek-ai/deepseek-harness）](https://github.com/deepseek-ai/deepseek-harness)
2. [npm 上的 @deepseek-ai/dsh](https://www.npmjs.com/package/@deepseek-ai/dsh)
3. [OX Security：CVE-2026-82533，一个 DeepSeek Harness 沙箱逃逸](https://www.ox.security/blog/cve-2026-82533-deepseek-harness-ai-agent-sandbox-escape/)
4. [llama.cpp（GitHub，ggml-org/llama.cpp）](https://github.com/ggml-org/llama.cpp)
5. [Qwen3.5-9B GGUF（Hugging Face，unsloth/Qwen3.5-9B-GGUF）](https://huggingface.co/unsloth/Qwen3.5-9B-GGUF)
