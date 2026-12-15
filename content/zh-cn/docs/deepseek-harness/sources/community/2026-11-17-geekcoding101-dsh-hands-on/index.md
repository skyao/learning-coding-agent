---
title: "DeepSeek Harness 上手实测：dsh 实际运行和发送了什么"
linkTitle: "GeekCoding101 上手实测"
date: 2026-11-17
originalTitle: "DeepSeek Harness Hands-On: What dsh Really Runs (and Sends)"
sourceUrl: "https://geekcoding101.com/posts/deepseek-harness-hands-on"
author: "GeekCoding101"
publisher: "GeekCoding101（个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [实测评测, 扩展机制, 安全]
products: [deepseek-harness]
dateNote: "发布时间 2026-11-17（页面 JSON-LD datePublished，未标时刻）。"
---

{{< source-info >}}

**收录说明**：个人博客 GeekCoding101 的上手实测文章，基于 dsh 0.2.2-rc.3（npm next，2026-11-13 发布，仓库提交 39163dd）。直接下载网页，用 extract.py 抽取 article 正文；页面标题补在原文开头，删去标题中的锚点链接标记，图片下载到 images/。原文存为 original.md。已翻译。

**内容摘要**：作者在 Mac 上安装 @deepseek-ai/dsh 0.2.2-rc.3 实测：安装耗时 26 秒、占磁盘 1.3 GB，含 340 个 @deepseek-ai/* 包；默认 Web profile 有 299 个插件条目来自 210 个包，其中 29 个默认关闭；用 28 行 JavaScript 插件和 4 行 YAML patch 成功添加 word_stats 工具。作者还抓取了发往官方 API 的请求，发现默认开启的会话日志上传使一次“say hi”请求达 59,922 字节，其中 dsh_session_log 为 29,166 字节、dsh_plugin_packages 为 5,997 字节，禁用两者后降至 24,717 字节。文章另总结了 read-only、workspace-write、danger-full-access 三档权限预设、插件与工具流水线，以及 macOS 沙箱只限制写入而不限制读取、网络不在沙箱范围内等威胁模型。

**保留理由**：提供 0.2.2-rc.3 的一手安装实测、插件编写验证和逐字节请求抓包，量化了插件树规模、安装体积及默认会话日志上传行为。

---

DeepSeek Harness 上手实测：dsh 实际运行和发送了什么

DeepSeek Harness（`dsh`）是 DeepSeek 开源的、采用 MIT 许可的智能体 harness（agent harness）：一个带 Web 界面（Web UI）、一次性命令行（CLI）模式和 SDK 的编程智能体，其中每一部分（模型适配器、工具、沙箱、会话日志乃至智能体循环）都是可替换的插件（plugin）。我在一台 Mac 上安装了 0.2.2-rc.3 版本，拆解了它的插件树，为它写了自己的工具，并抓取了一次请求发往 DeepSeek 官方 API 的完整内容。

## 为什么大家都在谈论它

[deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) 于 2026 年 8 月 13 日公开，宣传语只有一句「一切皆插件（Everything is a Plugin）」，到 11 月 16 日它已在 GitHub 上拥有约 282,000 个星标和 35,000 个分叉。这是 DeepSeek 对 Claude Code 和 Codex 的回应：一个本地智能体，可以读写你的文件、运行命令、委派给子代理（subagent），并维护一份计划。两周前我写过 [dsh-superagent](/posts/deepseek-dsh-superagent-deep-dive)，那是 DeepSeek 在**这个** harness 之上构建的主动式 GitHub 智能体。这篇文章讲的是 harness 本身。

我找到的大多数文章都停在 `npx @deepseek-ai/dsh web` 和一张聊天界面的截图。我想看到的是只有亲手摆弄时才会发现的部分：「一切皆插件」在数字上意味着什么，你是否真的能往一个 npm 安装里添加自己的插件，各权限模式如何表现，以及有什么数据会离开你的机器。最后一点结果是最有趣的发现。

## 我得到了什么，用数字说话

|  | 结果 |
| --- | --- |
| 测试版本 | `@deepseek-ai/dsh` 0.2.2-rc.3（npm 的 `next` 标签；`latest` 仍是 0.2.2-rc.1） |
| 安装 | 26 秒，磁盘占用 **1.3 GB**，340 个 `@deepseek-ai/*` 包 |
| 默认 Web 配置档中的插件 | **299** 个插件条目，来自 210 个包，其中 29 个默认关闭 |
| 我们自己的工具插件 | 用一处 YAML 补丁（patch）就加载进 npm 安装（绕过了一个导入陷阱） |
| 权限预设 | 3 种：`read-only`、`workspace-write`（默认）、`danger-full-access` |
| 向官方 API 发一次「say hi」请求 | 约 **60 KB**，其中一半是一个保存了到目前为止会话内容的 `dsh_session_log` 字段 |
| 会话日志上传 | **默认开启**；在设置里有一个开关，或者写一行 YAML，即可关闭 |
| 服务器出错时的重试 | 默认重试 5 次 |

文章其余部分逐行解释上表：

1. **动手实测**：安装、磁盘上的配置档、Web 界面、无头（headless）模式、权限预设，以及编写一个插件。
2. **一次请求携带了什么**：抓包查看 DeepSeek 在每次官方 API 调用中添加的两个额外字段，以及如何关闭它们。
3. **从代码看架构**：Cordis、配置档与捆绑包（bundle）、轮次循环（turn loop）以及工具流水线（tool pipeline）。
4. **威胁模型**：沙箱在 macOS 上覆盖了什么、没有覆盖什么。

注意

DeepSeek 称其为**开发者预览**（developer preview），并明说会有破坏兼容性的变更。下面的一切都针对 0.2.2-rc.3，该版本于 2026 年 11 月 13 日发布到 npm，仓库对应同一天的提交 `39163dd`。

## 动手实测：在 Mac 上运行 DeepSeek Harness

### 我用的环境

| 组成部分 | 版本 |
| --- | --- |
| Mac | Apple Silicon |
| Node.js | 24.18（dsh 要求 Node 24.9 或更新） |
| DeepSeek Harness | 来自 npm 的 `@deepseek-ai/dsh` 0.2.2-rc.3 |
| 测试仓库 | 一个用完即弃的 git 仓库，含一个很小的 Python 包 `textkit`、两个故意埋下的 bug 和一个 `AGENTS.md` |
| Harness 主目录 | `/tmp` 下的临时 `DSH_HOME`，不会碰到 `~/.dsh` |

警告

DeepSeek 的 [SAFETY.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/SAFETY.md) 说该项目「尚未经过安全审计」（译注：原文为 "has not undergone a security audit"），并且能够执行模型生成的代码，访问你的文件、网络和凭据。我使用了一个临时目录和独立的 `DSH_HOME`。在你读完下面的威胁模型一节之前，请你也这样做。

### 第 1 步：安装

README 的快速开始是 `npx @deepseek-ai/dsh web`。我想要锁定一个版本，装在一个可以随时删掉的文件夹里，所以我把它装进了一个前缀目录：

终端窗口

```
export DSH_HOME=/tmp/dsh-lab/home        # keep the lab away from ~/.dsh

npm i --prefix /tmp/dsh-lab/cli @deepseek-ai/dsh@0.2.2-rc.3

alias dsh=/tmp/dsh-lab/cli/node_modules/.bin/dsh

node -v; dsh --version; dsh --help | head -40
```

![终端：node -v 输出 v24.18.0，dsh --version 输出 0.2.2-rc.3，dsh --help 显示启动器用法，含 --profile、--from-default-profile、--patch 和 dump-config 选项，以及 web、headless 和 plugin 的示例](images/img-01-17cffc.webp)

开始前要知道两件事：

- **它很大。** 安装耗时 26 秒，占用 **1.3 GB**，其中 1.1 GB 是 340 个 `@deepseek-ai/*` 包。这就是「一切皆插件」在 `node_modules` 里的样子。
- **npm 跳过了一些安装脚本。** npm 11 打印了 `allow-scripts` 警告，没有运行 `node-pty`、`@google/genai` 和 `protobufjs` 的安装脚本（「Run `npm approve-scripts --allow-scripts-pending` to review」）。Web 界面和无头模式仍然可用；`node-pty` 只对终端相关功能有意义，而我没有测试那些功能。

`dsh` 本身只是一个启动器。它后面的内容指定了一个**配置档**（profile）：`dsh web` 启动 `web` 配置档，`dsh headless "task"` 启动 `headless`，另外还有供 Python 和 TypeScript SDK 以及 Agent Client Protocol 使用的 `sdk`、`sdk-minimal` 和 `acp` 配置档。

### 第 2 步：数插件

`--dump-config` 会打印组合后的插件树，而无需启动它。对于 Web 配置档，那是 1,288 行 YAML：

终端窗口

```
dsh --profile web --dump-config | head -60
```

![终端：dsh --profile web --dump-config 的前 60 行，是一个 YAML 条目列表，包含 session、session-log-deepseek 和 typert 等条目，每条都有 id 和包名，上方注释说明这些行来自 @deepseek-ai/dsh-base](images/img-02-b69d79.webp)

每一行都是一个插件：一个 `id`、一个包 `name`，以及可选的 `config` 和 `disabled`。数一数：

终端窗口

```
dsh --profile web --dump-config | grep -cE "^ *name: '@"                     # plugin entries

dsh --profile web --dump-config | grep -oE "name: '@[^']+" | sort -u | wc -l  # unique packages

dsh --profile web --dump-config | grep -c 'disabled: true'                    # off by default
```

![终端：三条计数命令分别输出 299 个插件条目、210 个唯一包和 29 个默认禁用的条目](images/img-03-2754ce.webp)

**299 个插件条目，来自 210 个包**，其中 29 个被关闭。而且真的是一切。默认模型是一个插件行：

```
- id: agent-default-model

config:

provider: deepseek-official

model: deepseek-flash
```

权限预设、沙箱、AGENTS.md 加载器、会话标题生成器、遥测，以及我稍后会在网络抓包中看到的两个插件，也都是如此。

### 第 3 步：磁盘上的配置档是什么样

第一条触及配置档的命令会在 `$DSH_HOME/profiles/` 下创建它：

终端窗口

```
ls $DSH_HOME/profiles/web

cat $DSH_HOME/profiles/web/package.json
```

![终端：web 配置档文件夹里有四个文件，cordis.patch.yml、cordis.yml、package.json 和 pnpm-workspace.yaml；package.json 声明这是一个 dsh 配置档，包含两个捆绑包 @deepseek-ai/dsh-base 和 @deepseek-ai/dsh-web-app](images/img-04-0a1bdc.webp)

四个文件。`package.json` 表明该配置档是按顺序叠加的两个**捆绑包**，先是 `@deepseek-ai/dsh-base`，然后是 `@deepseek-ai/dsh-web-app`。`cordis.yml` 是一个空列表，带一条注释告诉你不要编辑它。你要编辑的文件是 `cordis.patch.yml`：你自己在捆绑包之上的那一层。导出的树甚至标出了每一行的来源（`# == @deepseek-ai/dsh-base, patched by @deepseek-ai/dsh-web-app`）。稍后我会回来说这些层如何组合；目前有用的事实是，**你通过写补丁来改变 dsh，而不是通过分叉（fork）它**。

### 第 4 步：Web 界面

终端窗口

```
cd /tmp/dsh-lab/textkit

dsh web --no-open --port 3080
```

它只打印一行：带一次性令牌的地址 `dsh web: http://127.0.0.1:3080/?token=…`。打开它后，页面会把令牌从 URL 中去掉。第一屏是一条预览提示：

![首次启动时的 DeepSeek Harness Web 界面：一个 Preview Notice 对话框，提示 DeepSeek Harness 0.2 仍处于预览阶段，带一个 Continue 按钮](images/img-05-c84c0b.webp)

然后是一个「开始使用」对话框，有两条进入途径：**添加 API 密钥**（来自 [DeepSeek 平台](https://platform.deepseek.com/)的密钥）或使用 DeepSeek 账户**登录**：

![开始使用对话框，提供添加 API 密钥或使用 DeepSeek 账户登录](images/img-06-84acd1.webp)

![向官方 DeepSeek 提供方添加 API 密钥以开始的对话框：一个空的密钥输入框，带有稍后配置和保存并继续按钮](images/img-07-bf20d0.webp)

一个自动化时会遇到的陷阱：在配置密钥之前，每次重新加载页面该对话框都会再次出现，而且它的遮罩会阻挡点击。

**设置 → 模型**是管理提供方的地方。DeepSeek 卡片（`deepseek-official`）接受一个密钥，或者回退到 `DEEPSEEK_API_KEY` 环境变量；它的自定义设置显示了两件值得知道的事实：

![设置，模型：DeepSeek 卡片，提供方 id 为 deepseek-official，API 密钥字段写着留空则使用环境变量作为认证（DEEPSEEK_API_KEY），并有一条橙色提示说未检测到该环境变量](images/img-08-9dac30.webp)

![DeepSeek 卡片的自定义设置：Base URL 默认为 https://api.deepseek.com/anthropic，描述为兼容 Anthropic Messages 的端点，重试策略为 transient errors，以及两个模型：deepseek-flash 显示为 DeepSeek-V4.1-Flash，deepseek-v4-pro 显示为 DeepSeek-V4-Pro](images/img-09-53eeea.webp)

- **dsh 通过 Anthropic Messages 协议与 DeepSeek 通信。** 默认 Base URL 是 `https://api.deepseek.com/anthropic`，请求路径是 `/v1/messages`。`DEEPSEEK_BASE_URL` 变量可以覆盖它，我稍后会用到。
- **默认附带两个模型**：`deepseek-flash`（DeepSeek-V4.1-Flash）和 `deepseek-v4-pro`（DeepSeek-V4-Pro）。**添加模型提供方**可以加入其他模型：[模型指南](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/providers.md) 列出了目录中的提供方，例如 `anthropic`、`openai`、`moonshotai`（Kimi）和 `zai`（GLM），以及任何支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 或 Gemini API 的自定义端点。

设置页面还有一个**内置插件**标签页，按智能体预设列出每个会话获得的插件：persona、AGENTS.md/CLAUDE.md 加载器、bash、文件工具、ripgrep 搜索、后台任务、定时调度、skills、目标、ask-user 和待办事项。

![设置，内置插件：Standard 模式预设的会话插件，包括 persona、agent-instructions、Time awareness（time-context）、tool-bash、标为 Disabled 的 tool-pwsh、tool-fs、tool-fs-search、tool-jobs、Scheduling tools（tool-schedule）和 skill-filesystem，底部的 tool-skill 和 command-goal 被截断](images/img-10-ca7691.webp)

而**设置 → 通用**里有本文部分要讲的开关。看看它的默认状态：

![设置，通用页面滚动到底部，显示默认值：Work details 为 Detailed，Show coding view 开启，忙碌时的发送行为为 Queue，Performance & usage 为 Detailed，以及「Upload Session Log when using the official model API」开关（描述为帮助改进 DeepSeek 模型和产品）处于开启状态；页脚显示 Current version: 0.2.2-rc.3](images/img-11-64c193.webp)

「Upload Session Log when using the official model API」，**开启**。在动手实测部分之后，我会逐字节展示它上传了什么。

### 第 5 步：一个测试仓库

为了让智能体有东西可做，我做了一个小型 git 仓库 `textkit`，里面有一个 Python 模块、五个通过的测试、一个 `AGENTS.md`（只用标准库；运行 `python3 -m unittest -v`；每个 bug 修复都新增一个在修复前会失败的回归测试）以及两个故意埋下的 bug：

- `word_count` 使用 `text.split(" ")`，所以 `word_count("a b")` 返回 `3`；
- `slugify(" Hello, World! ")` 返回 `-hello-world-`，两端都有连字符。

![终端：python3 -m unittest -v 运行 5 个测试全部通过，两个单行命令复现 bug：对含两个连续空格的字符串调用 word_count 输出 3，slugify 输出 -hello-world-](images/img-12-55dc68.webp)

dsh 会自行读取那个 `AGENTS.md`。`agent-instructions` 插件会把 `$DSH_HOME/AGENTS.md` 以及从项目根目录到工作目录沿途的所有 `AGENTS.md`（或 `CLAUDE.md`）加载进第一次请求，并跳过内容与其 `AGENTS.md` 重复的 `CLAUDE.md`。

### 第 6 步：无头模式及其事件流

`dsh headless` 回答一个任务后退出：答案写到 stdout，诊断信息写到 stderr。使用 `--json` 则会得到换行分隔的事件，这也是你从 CI 或其他程序驱动它的方式：

终端窗口

```
dsh headless --patch /tmp/dsh-lab/plugin/patch.yml --json "Use the word_stats tool on AGENTS.md."
```

![终端：先是在 --patch 之前的 --json 运行因未知选项 --patch 失败；然后正确的顺序打印 NDJSON 事件：session、状态 turn_start 和 step_start、工具调用 word_stats、工具结果 completed、带用量的 step_end、text、带 reason completed 的 turn_end 以及 final](images/img-13-e87c03.webp)

事件类型有 `session`、`status`（轮次和步骤边界，以及每一步的 token 用量）、`tool_call`、`tool_result`、`text` 和 `final`。我学到的两点：

- **选项顺序很重要。** `dsh headless --json --patch x.yml "…"` 会以 `unknown option '--patch'` 失败，因为 `--patch` 属于启动器，而启动器遇到第一个不属于自己的选项就停止解析。把启动器的选项放在前面：`dsh headless --patch x.yml --json "…"`。
- **`word_stats` 不是内置工具。** 它是我在第 8 步写的插件。

注意

这张截图里的运行以及下面的插件和权限运行，使用了一个小型**本地替身模型**：一个在 `127.0.0.1` 上、支持 Anthropic Messages 协议并以固定工具调用回复的脚本。这样我就能准确展示 harness 做了什么（加载工具、提供工具、运行它、用沙箱限制它、记录它），而不必为 token 付费。它说明不了 DeepSeek 的模型驱动这个 harness 的效果如何。

### 第 7 步：权限预设

dsh 把两个独立的控制——针对所启动进程的**沙箱模式**（sandbox mode）和针对工具调用的**审批策略**（approval policy）——组合成三个具名预设。这些直接来自导出的配置：

```
read-only:          { sandbox: read-only,          approval: ask }

workspace-write:    { sandbox: workspace-write,    approval: ask }    # default

danger-full-access: { sandbox: danger-full-access, approval: never }
```

你可以在 Web 界面的权限选择器里选择，在会话中用 `/permission` 选择，或者每次运行时用 `dsh headless --permission-mode <preset>` 选择。我让替身模型在 `read-only` 下尝试写一个文件：

终端窗口

```
dsh headless --permission-mode read-only "create a file x.txt"
```

![终端：在 read-only 预设下，写工具返回 Error: sandbox: file access denied under read-only mode，后面跟着提示称可以提权：带 sandbox_permissions 和理由原样重试一次此操作，并由审批提示询问用户；ls 显示 x.txt 不存在](images/img-14-78c033.webp)

写入被拒绝，而拒绝信息会告诉模型如何请求更多权限：用 `sandbox_permissions` 设为「足以完成任务的最窄的更高权限模式」并附上理由重试一次，用户就会收到审批提示。同样的调用在 `workspace-write` 下会创建文件：

![终端：同样的请求在 workspace-write 预设下成功；git status 显示新的未跟踪文件 x.txt，内容为 hi](images/img-15-5ddb4f.webp)

`danger-full-access` 关闭沙箱，并把审批设为 `never`。把这个记在心里，后面讲威胁模型时用。

### 第 8 步：写你自己的插件

这个测试能告诉你「一切皆插件」是不是营销话术。仓库的[插件教程](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/develop/basic/index.md)假设你有源码检出；我是对着 npm 安装做的。该插件添加一个 `word_stats` 工具，统计一个文件的行数、词数和字符数：

/tmp/dsh-lab/plugin/word-stats.mjs

```
import { readFile } from 'node:fs/promises';

import { resolve } from 'node:path';

import { defineTool } from '/tmp/dsh-lab/cli/node_modules/@deepseek-ai/dsh-tools/lib/index.js';

export const name = 'word-stats-tool';

export const inject = ['tools'];

export function apply(ctx) {

ctx.tools.register(defineTool({

name: 'word_stats',

description: 'Count lines, words and characters of a UTF-8 text file in the workspace.',

parameters: {

path: { type: 'string', required: true, description: 'Relative path of the file' },

},

output: {

schema: { type: 'string' },

render: (_args, value) => [{ type: 'text', text: value }],

},

async execute(args) {

const text = await readFile(resolve(process.cwd(), args.path), 'utf8');

const lines = (text.match(/\n/g) || []).length;

const words = text.split(/\s+/).filter(Boolean).length;

const chars = [...text].length;

return `lines=${lines} words=${words} chars=${chars}`;

},

}));

console.error('[word-stats] plugin loaded');

}
```

以及一个把它插入到你启动的任何配置档的补丁：

/tmp/dsh-lab/plugin/patch.yml

```
- insert:

- id: word-stats

name: '/tmp/dsh-lab/plugin/word-stats.mjs'
```

![终端：cat 显示 word-stats.mjs（用 defineTool 注册 word_stats 工具）和 patch.yml（以 id word-stats 插入它）](images/img-16-68c8ea.webp)

**陷阱：裸导入会失败。** 我的第一个版本像教程那样写 `import { defineTool } from '@deepseek-ai/dsh-tools'`：

![终端：dsh 打印警告称有 1 个条目未激活：word-stats 导入失败，错误 ERR_MODULE_NOT_FOUND，无法找到从插件文件导入的包 @deepseek-ai/dsh-tools，随后运行继续](images/img-17-63b009.webp)

Node 从插件文件所在文件夹解析导入，而不是从 dsh 的安装位置，所以一个散放的 `.mjs` 文件看不到 `@deepseek-ai/dsh-tools`。注意 dsh 对此的处理：它打印 `warning: 1 entry did not activate`，然后**在没有你的插件的情况下继续运行**。如果你用脚本驱动 dsh，要检查这条警告。快速实验的修复办法是上面的绝对路径导入；对于真正的插件，给它自己的 `package.json`，并用 `dsh plugin --profile web add <package>` 把它安装进配置档，这条命令会在配置档目录里运行 pnpm。

使用绝对导入后它就能加载，harness 构建的请求现在提供 **25 个工具而不是 24 个**，最后一个就是我们的，其中 `required: true` 被转换成标准的 JSON Schema：

```
{"name":"word_stats","description":"Count lines, words and characters of a UTF-8 text file in the workspace.",

"input_schema":{"type":"object","properties":{"path":{"type":"string","description":"Relative path of the file"}},"required":["path"]}}
```

![终端：带 --patch 的 dsh headless 现在打印插件自己的输出行 word-stats plugin loaded，且没有导入警告](images/img-18-055628.webp)

![终端：无头运行回答 word_stats says: lines=6 words=40 chars=218，而 wc -lwm AGENTS.md 打印 6 40 218](images/img-19-065e51.webp)

`lines=6 words=40 chars=218`，与 `wc` 相同。28 行 JavaScript 加 4 行 YAML，不用分叉，不用重新构建。这句宣传的这一部分站得住脚。

## 每次请求都会向 DeepSeek 发送什么

回到设置 → 通用里的那个开关。源码在共享的 `dsh-base` 捆绑包中有两个插件，会向发往**官方** DeepSeek API 的请求添加字段：

- [`dsh-session-log-deepseek`](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/session/session-log-deepseek) 拥有一个 `dsh_session_log` 请求字段：「为官方 DeepSeek LLM API 请求增量上传规范化会话日志」。它的 `enabled` 选项默认为 `true`，单个请求最多可携带 8 MiB 的这种数据。
- [`dsh-plugin-package-inventory-deepseek`](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/llm/plugin-package-inventory-deepseek) 拥有 `dsh_plugin_packages`：活跃插件包的列表，「用于请求诊断」。

我想在不向 DeepSeek 发送任何东西的情况下在网络上看到这些。于是我把 DeepSeek 路由指向一个小型本地服务器，该服务器记录每个请求的顶层键以及每个 `dsh_*` 字段的大小，并使用一个占位密钥：

终端窗口

```
export DSH_HOME=/tmp/dsh-lab/home-wire

export DEEPSEEK_API_KEY=sk-dummy

export DEEPSEEK_BASE_URL=http://127.0.0.1:8799/anthropic   # a local fake endpoint

cd /tmp/dsh-lab/textkit

time dsh headless "say hi"
```

![终端：对着假端点执行 dsh headless say hi 耗时 16.6 秒，最后输出 dsh: SERVER: local fake endpoint: request captured, no model here](images/img-20-1fd71a.webp)

![假端点记录的 POST /anthropic/v1/messages 日志，59,922 字节：键为 dsh_plugin_packages、dsh_session_log、max_tokens、messages、model、output_config、stream、system、thinking 和 tools；dsh_plugin_packages 为 5,997 字节，dsh_session_log 为 29,166 字节，会话日志开头显示其头部含会话 id、createdAt 和工作目录](images/img-21-f73e0d.webp)

对于一个两个词的提示，主请求是 **59,922 字节**：

| 字段 | 大小 | 内容 |
| --- | --- | --- |
| `dsh_session_log` | 29,166 字节 | 会话到目前为止的持久事件：权限预设、沙箱模式、审批策略、轮次和步骤开始、完整的系统消息、请求头和上下文、你的消息、标题事件，外加包含会话 id、创建时间和**工作目录**的头部 |
| `dsh_plugin_packages` | 5,997 字节 | 90 个活跃包的名称和版本 |
| 其他所有内容 | 其余部分 | `model: deepseek-flash`、`stream: true`、`max_tokens: 256000`、`thinking: {type: enabled}`、`output_config: {effort: high}`、24 个工具 schema、系统提示词、消息 |

抓包中还有几个细节：

- **会话标题请求也携带这两个字段。** dsh 会发起第二次不带工具的调用，要求给出「AI 编程助手会话的简洁标题」，它也会收到同样的 `dsh_*` 字段。
- **重试会重发它。** 我的假服务器返回 500，dsh 对主请求重试了五次（默认的「transient errors」策略）。会话日志随着每次重试增长，从 29,166 字节到 33,603 字节，因为每次重试本身也是一个被记录的事件。一次「say hi」产生了七个 POST。
- **它是增量的。** 插件跟踪 DeepSeek 已接受的内容（`afterSeq`/`throughSeq`），下次只发送新的部分。在长会话中，整个日志会一点一点地到达 DeepSeek。

用会话格式自己的话来说，这个字段里包含的是：你的用户消息（包括带有 AGENTS.md 链的基线消息）、组装好的系统消息、工具调用及其结果。换句话说，就是你的智能体读过的代码和命令输出。为 DeepSeek 说句公道话：模型 API 本来就会把你的消息和工具结果作为对话上下文收到，因为智能体就是这样工作的。额外字段增加的是**结构化、持久的会话副本**，包括永远不会发给模型、只存在于日志里的事件，与请求一起发送；而且这个开关自己的标签就说明了它的用途：「帮助改进 DeepSeek 模型和产品。」

### 如何关闭它

在 Web 界面中，关闭**设置 → 通用 → Upload Session Log when using the official model API**。要让它对你使用的每个配置档都生效，就把它写进补丁。我把下面这段加到 `$DSH_HOME/profiles/headless/cordis.patch.yml`，然后运行同样的提示：

```
- id: session-log-deepseek

config:

enabled: false
```

![终端：显示禁用 session-log-deepseek 的配置档补丁，然后再次对着假端点运行 dsh headless say hi](images/img-22-c552d7.webp)

![应用补丁后假端点的日志：请求为 30,737 字节，键中不再有 dsh_session_log，但 dsh_plugin_packages 仍在](images/img-23-ca6128.webp)

请求从 59,922 字节降到 30,737 字节，`dsh_session_log` 消失了，但 `dsh_plugin_packages` 是另一个插件，仍在发送。把两个都禁用：

```
- id: session-log-deepseek

config:

enabled: false

- id: plugin-package-inventory-deepseek

config:

enabled: false
```

![终端：配置档补丁现在同时禁用 session-log-deepseek 和 plugin-package-inventory-deepseek，然后重复运行](images/img-24-c7d00a.webp)

![两个插件都禁用后假端点的日志：请求为 24,717 字节，仅有的键是 max_tokens、messages、model、output_config、stream、system、thinking 和 tools](images/img-25-381302.webp)

现在请求就是普通的 Messages 调用，24,717 字节。在依赖这一点之前，要知道三件事：

1. **重新启用会上传积压内容。** 插件的 README 说：「重新启用会从尚未被接受的后缀继续，包括禁用期间记录的事件。」为敏感任务关闭它、之后再打开，那个任务仍然会被上传。如果你不想要，就保持关闭。
2. **它只适用于官方 API。** 使用第三方提供方或自定义端点时，不会添加这些字段。
3. **遥测是另一个开关。** 基础捆绑包里的一个 OpenTelemetry 插件默认是 `FEEDBACK_ONLY`：当你发送反馈（一个评分、一条文字备注、一次编辑）时，它会把到那一刻为止的会话上传到 DeepSeek 的收集器。`DSH_TELEMETRY_MODE=DISABLED` 可以停用它。

这些都不是隐藏的：它在源码、README 和一个有标签的开关里。但它默认开启，README 的快速开始里没有提，而且我没见到其他评测提到它。如果你把 dsh 指向客户的仓库，先决定好这件事。

## 核心理念：Cordis、配置档与补丁

现在讲架构，依据是 [docs/architecture.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/architecture.md) 和各包的 README，而不是媒体报道。

**底层框架是 Cordis。** [Cordis](https://github.com/cordiverse/cordis) 是一个插件框架（以 vendored 方式放进仓库），其设计描述在论文 [*A Programming Paradigm for Spatiotemporal Composability*](https://arxiv.org/abs/2608.25512) 中。插件是一个带有 `apply(ctx)` 函数的模块。一个**上下文**（context）是一个服务注册表（`ctx.tools`、`ctx.llm`、`ctx.sessions`），插件用 `inject` 声明自己需要什么，因此加载顺序来自依赖关系而不是启动脚本。插件注册的一切（工具、提示词片段、监听器）都是可逆的**效果**（effect），所以卸载插件时能干净地撤销。这就是为什么我的 `word_stats` 插件只是一个 28 行的文件：`inject: ['tools']`，然后 `ctx.tools.register(...)`。

**没有特权核心。** 架构文档直接说：「产品的每一部分都是插件，包括模型适配器、工具注册表、会话日志以及智能体循环本身。」核心包只是拥有某个服务键的插件：

| 包 | 拥有 | `ctx` 键 |
| --- | --- | --- |
| `core/session` | 只追加的会话事件日志 | `ctx.sessions` |
| `core/system-prompt` | 提示词片段和工具 schema 组装 | `ctx.systemPrompt` |
| `core/tools` | 工具注册表和受保护的工具执行流水线 | `ctx.tools` |
| `core/agent-loop` | 默认的智能体驱动器 | `ctx.agentLoop` |
| `llm/llm` | 消息和流词汇、适配器接缝 | `ctx.llm` |

**配置档是一层层补丁。** 启动时，dsh 从一个空列表开始，依次应用：每个捆绑包的补丁（`dsh-base`，Web 配置档再应用 `dsh-web-app`）、配置档自己的 `cordis.patch.yml`、主目录级的 `$DSH_HOME/cordis.patch.yml`，最后是命令行上的任何 `--patch` 文件。补丁可以插入行，也可以按 `id` 定位某一行。有一条规则会咬人：**补丁会替换目标行的整个 `config`**，而不是合并。我上面那些 `enabled: false` 补丁安全只是因为那些插件没有我在意的其他设置。

**接缝（seam）让替换变得廉价。** 「接缝」是一种能力，包含三个角色：服务定义、一个或多个提供方、以及消费方。shell 是典型例子：`dsh-shell` 定义它，`dsh-bash-local` 和 `dsh-bash-sandbox` 提供它，`dsh-tool-bash` 消费它。把文件系统和子进程提供方指向一个远程沙箱，Bash、终端和 LSP 也会跟着走。子代理也一样：有提供方用于新的进程内智能体、分叉（fork）、ACP 智能体，甚至**把 Claude Code 和 Codex 作为子代理**（`subagent-claude-code`、`subagent-codex`），各自在你的工作区里运行对应产品的一个真正的、无人值守的会话。

### 轮次循环与日志

一个**步骤**（step）是一次模型请求加上它调用的工具；一个**轮次**（turn）是零个或多个步骤，直到不再有未尽事项。每个持久事实都是一个会话事件（`turn/start`、`user/message`、`assistant/message`、`tool/call`、`tool/result`……），追加到 JSONL 日志中，文档陈述了把这一切维系在一起的规则：**「模型可见即已记录。」** 每个请求都必须能从日志重建，因此分叉、恢复、转录和遥测都从日志派生。这也是为什么会话日志上传如此容易实现：日志是产品的真相来源，插件只需把它的尾部发送出去。

### 工具流水线

每个工具调用在你的工具的 `execute()` 运行之前都要经过同一条流水线，这就是为什么我的插件免费获得了沙箱和审批：

1. `tool/call` 在执行**之前**被记录；
2. `tools/pre-execute` 瀑布式钩子链应用钩子、权限策略和沙箱；它可以允许、拒绝或询问；
3. **询问**会进入一次性审批提示，如果无人能回答，调用被拒绝；
4. 已注册的守卫仍可拒绝；
5. `tools/execute` 瀑布式为调用封装超时、重试和指标；
6. `tools/post-execute` 可以接受、阻止或改写结果，随后记录 `tool/result`。

除了基础功能，工具目录还包括后台任务、定时调度、目标（`/goal` 让会话在重启之后仍围绕一个持久目标工作）、「Ralph loop」（让新的子代理轮流朝一个固定目标工作，并交接一份有界的报告）、带共享任务板的 Agent Teams、MCP 资源、skills、LSP 以及 Office 文件工具。其中大部分都值得单独写一篇文章。

## 威胁模型

仔细阅读[沙箱文档](https://github.com/deepseek-ai/deepseek-harness/tree/master/packages/sandbox)，有三个限制很突出。它们都有文档说明，只是不在首页上。

- **在 macOS 上，沙箱限制写入，不限制读取。** 本地后端使用 Apple 的 Seatbelt（`sandbox-exec`），其配置是「默认允许，加上 `(deny file-write*)` 以及写入白名单」。在 `read-only` 或 `workspace-write` 下的命令仍然可以**读取**你的用户能读取的任何内容：`~/.ssh`、`~/.aws`、浏览器配置。README 还指出 `sandbox-exec` 已被 Apple 弃用。（Linux 使用 bubblewrap 或 Landlock；Windows 使用受限令牌。）
- **网络在沙箱之外。** 文档说沙箱模式「只管理文件系统影响」，而且「网络和进程可见性不在此词汇的范围内」。基础捆绑包补充说，网页抓取「无需逐次调用审批即可运行，并且可以访问回环和私有网络主机」。所以一个被提示词注入、读取了机密的智能体仍然可以把它发送到别处。
- **`danger-full-access` 意味着没有沙箱、也不问问题。** 该预设把没有限制与审批 `never` 配在一起。一个实验性的 Auto review 插件可以让模型挡在每次调用前面，但它自己的 README 警告说它「可能允许不安全的操作」。

在把它用于真实工作之前，我会这样做：

1. **在虚拟机、容器或专用的操作系统用户下运行它**，如 SAFETY.md 所建议。在 Mac 上，这是让它不接触你主目录中机密的唯一方法。
2. **保持在 `workspace-write` 并启用审批**，把任何提权提示都当作一个真实决定。
3. **在敏感仓库里开第一个会话之前，先决定会话日志上传和遥测**，并在补丁里设置，而不只是在界面里。
4. **锁定版本。** 它是开发者预览；npm 在 10 月 17 日到 11 月 13 日之间收到了 0.2.1 和 0.2.2 的八个候选发布版。

## 我会从中带走什么

- **「一切皆插件」是真的。** 299 行，连智能体循环都在内，而我只是用一个文件和一个补丁就向 npm 安装添加了一个工具。如果你想构建自己的智能体产品，这是一个严肃的基础，可以通过配置而不是改代码来分叉。
- **日志优先的设计是安静的实力。** 一份只追加的日志同时供给模型、恢复、分叉、界面和遥测。这和我在 dsh-superagent 里喜欢的「单一写入者、持久效果」纪律是同一回事。
- **读默认值。** 会话日志上传开启、重试五次、网页抓取无需审批、读取在沙箱之外。全都有文档，全都能用补丁改变，全都不在快速开始里。
- **它很重，而且很早。** 1.3 GB，承诺会有破坏性变更，`latest` 标签落后于你大概想要的版本。

## 常见问题

### DeepSeek Harness 是什么？

DeepSeek Harness（`dsh`）是 DeepSeek AI 开源的智能体 harness，采用 MIT 许可，构建在 Cordis 插件框架上。它作为本地 Web 界面（`dsh web`）、一次性命令行（`dsh headless`），或通过 TypeScript 和 Python SDK 以及 Agent Client Protocol 在后台运行。模型适配器、工具、沙箱、会话存储和智能体循环都是可以用 YAML 补丁替换的插件。

### DeepSeek Harness 免费吗，它支持哪些模型？

软件免费且采用 MIT 许可；你使用的是哪个模型 API 就为哪个付费。它自带 DeepSeek 的 `deepseek-flash`（DeepSeek-V4.1-Flash）和 `deepseek-v4-pro`，通过 API 密钥或 DeepSeek 账户登录使用，还可以添加目录中的提供方，如 Anthropic、OpenAI、Kimi 和 GLM，或任何支持 OpenAI Chat Completions、OpenAI Responses、Anthropic Messages 或 Gemini API 的自定义端点。

### DeepSeek Harness 会把我的会话发送给 DeepSeek 吗？

使用官方 DeepSeek API 和默认设置时，会：每个请求携带一个 `dsh_session_log` 字段，包含自上次被接受的上传以来会话的事件，外加一个 `dsh_plugin_packages` 列表。可在设置 → 通用中关闭，或在配置档补丁的 `session-log-deepseek` 和 `plugin-package-inventory-deepseek` 行上设置 `enabled: false`。第三方提供方不会收到这些字段。

### 它和 dsh-superagent 有什么区别？

DeepSeek Harness 是通用的智能体运行时。[dsh-superagent](/posts/deepseek-dsh-superagent-deep-dive) 是作为它的插件捆绑包构建的研究原型：一个主动式智能体，监视一个 GitHub 仓库，判断哪些消息是真正的请求，并以 pull request 回复。
