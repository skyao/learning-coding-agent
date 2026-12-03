---
title: "Pi 1.1.0 版本说明"
linkTitle: "1.1.0 版本说明"
date: 2026-10-07
originalTitle: "v1.1.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.1.0"
altUrls: ["https://pi.dev/changelog/releases/1.1.0"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [功能更新]
products: [pi]
dateNote: "date 取 GitHub Release 的发布时间（UTC）。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.1.0 的说明正文；pi.dev/changelog 同版本页内容相同。原文存为 original.md。已翻译。

**内容摘要**：v1.1.0 的新功能包括：通过 OSC 7501 上报程序状态（工作中、因对话框或登录阻塞、完成、失败，可用 `PI_PROGRAM_STATUS=1|0` 覆盖检测），`agent_settled` 事件新增 `aborted` 字段；`--tools` 支持 `+name`/`-name` 在默认工具集上增减（如 `pi -t +codemode,-write`）；新增 Claude Haiku 5.5（`anthropic/claude-haiku-5-5`，自适应思考到 `xhigh`/`max`）；GPT-6 Luna 作为 Decisions API 分类器，codemode 的 `models.classify()` 新增 `images` 上下文；llama.cpp 0.6.0 及以上的 Julia-1、Laya、Kev、lev、OpenJev 经 `/v1/systemone` 作为原生分类器。此外工具渲染上下文新增 `durationMs` 与 `outputPad`；codemode 多段输出加 `==> text N/M <==` 分隔并把 `console` 输出合并为 `<console_output>` 块；`/mcp` 不再等待所有服务器连接，MCP OAuth 登录可随时取消且单次请求 15 秒超时；上下文上限估算改为每 token 3.5 字符，独立二进制不再加载启动目录的 `.env`，并修正了长提示分层计价下的会话成本低估。

**保留理由**：涉及程序状态上报、工具集增减语法、codemode 分类器与输出格式、MCP 管理器与 OAuth 健壮性，以及上下文估算与成本核算等设计点。

---

### 新功能

- **程序状态上报**：支持 OSC 7501 的终端和 agent 仪表板可以看到 Pi 是在工作、因对话框或登录而阻塞、完成还是失败。见 [Program status](https://github.com/earendil-works/pi/blob/v1.1.0/packages/coding-agent/docs/terminal-setup.md#program-status)。
- **Claude Haiku 5.5**：`anthropic/claude-haiku-5-5`，支持自适应思考，最高可到 `xhigh`/`max` 强度。
- **用 `+name`/`-name` 调整默认工具**：`--tools` 条目（如 `pi -t +codemode,-write`）会改变默认选择，而不是替换它。见 [Tools](https://github.com/earendil-works/pi/blob/v1.1.0/packages/coding-agent/docs/cli.md#tools)。
- **GPT-6 Luna 与图像分类**：OpenAI 的 GPT-6 Luna 可通过 Decisions API 作为分类器模型使用，codemode 的 `models.classify()` 接受图像，供支持图像的分类器使用。见 [Use classifier models](https://github.com/earendil-works/pi/blob/v1.1.0/packages/coding-agent/docs/models.md#use-classifier-models)。
- **原生 llama.cpp 决策模型**：由 llama.cpp 0.6.0 或更高版本提供的 Julia-1、Laya、Kev、lev 和 OpenJev 通过 `/v1/systemone` 原生作为分类器运行。见 [Classification](https://github.com/earendil-works/pi/blob/v1.1.0/packages/coding-agent/docs/llama-cpp.md#classification)。

### 新增

- 为 `--tools` 新增 `+name` 和 `-name` 条目，它们改变默认工具选择而不是替换它，例如 `pi -t +codemode`
- 在工具渲染上下文和 `tool_execution_end` 扩展事件中新增 `durationMs`：最终工具结果的记录执行时间（[#10549](https://github.com/earendil-works/pi/issues/10549)）
- 在工具渲染上下文中新增 `outputPad`（[#10557](https://github.com/earendil-works/pi/pull/10557)，由 [@rwachtler](https://github.com/rwachtler) 提交）
- 通过 Decisions API 新增 OpenAI 的 GPT-6 Luna 作为分类器模型，可用 `OPENAI_API_KEY` 使用（见 [Use classifier models](https://github.com/earendil-works/pi/blob/v1.1.0/packages/coding-agent/docs/models.md#use-classifier-models)）
- 在 codemode 的 `models.classify()` 上下文中新增 `images`，使接受图像的分类器（例如 GPT-6 Luna）可以判断它们
- 新增基于 OSC 7501 的程序状态上报：支持它的终端和 agent 仪表板可以看到 Pi 是在工作、因对话框或登录而阻塞、完成还是失败。`PI_PROGRAM_STATUS=1|0` 可覆盖检测（见 [Terminal setup](https://github.com/earendil-works/pi/blob/v1.1.0/packages/coding-agent/docs/terminal-setup.md#program-status)）（[#10607](https://github.com/earendil-works/pi/issues/10607)）
- 在 `agent_settled` 会话、扩展和 JSON 事件中新增 `aborted`，让集成能区分被取消的运行和已完成的运行（[#10607](https://github.com/earendil-works/pi/issues/10607)）
- 新增 Claude Haiku 5.5（`anthropic/claude-haiku-5-5`），支持自适应思考到 `xhigh`/`max` 强度，并在 Bedrock 上支持提示缓存（prompt caching）
- 新增原生 llama.cpp 决策模型：由 llama.cpp 0.6.0 或更高版本提供的 Julia-1、Laya、Kev、lev 和 OpenJev 只作为分类器通过 `/v1/systemone` 列出，而不再作为聊天模型列出（见 [Classification](https://github.com/earendil-works/pi/blob/v1.1.0/packages/coding-agent/docs/llama-cpp.md#classification)）（[#10382](https://github.com/earendil-works/pi/pull/10382)）

### 变更

- `outputPad` 现在也适用于 `!` 命令输出、工具输出和摘要块（[#9946](https://github.com/earendil-works/pi/issues/9946)，[#10557](https://github.com/earendil-works/pi/pull/10557)，由 [@rwachtler](https://github.com/rwachtler) 提交）
- `pi mcp login --timeout` 现在限制整个登录过程，包括对授权服务器的请求，而不再只限制等待浏览器的时间（[#10565](https://github.com/earendil-works/pi/issues/10565)）

### 修复

- 修复 bash 和 PowerShell 结果在重新加载会话后丢失 `Took`，以及实时 `Took` 计入挂钟时间步骤的问题；两者现在都显示记录的执行时间（[#10549](https://github.com/earendil-works/pi/issues/10549)）
- 修复托管安装会保留每个旧版本的问题；`pi update` 现在只保留新版本和它升级自的那个版本（[#10392](https://github.com/earendil-works/pi/issues/10392)，[#10511](https://github.com/earendil-works/pi/pull/10511)，由 [@davidbrai](https://github.com/davidbrai) 提交）
- 修复独立二进制会把启动目录中的 `.env`、`.env.local` 和 `.env.development` 加载到 Pi 环境中的问题（[#10473](https://github.com/earendil-works/pi/issues/10473)）
- 修复 `!!` 命令标题在输出到达后失去暗色的问题（[#10557](https://github.com/earendil-works/pi/pull/10557)，由 [@rwachtler](https://github.com/rwachtler) 提交）
- 修复 codemode 描述没有把 `searchTools()`、`describeTool()` 和 `describeNamespace()` 标为 async，导致模型把未 await 的 promise 序列化为 `{}` 的问题（[#10555](https://github.com/earendil-works/pi/issues/10555)）
- 修复 codemode 输出项连在一起，模型无法分辨一个 `text()` 或 `console.log()` 输出在哪里结束、下一个在哪里开始的问题。有多个文本项时，每个现在以 `==> text N/M <==` 行开头，`console` 调用按每次调用一行，跟在其他输出之后，放在一个 `<console_output>` 块中
- 修复 `/mcp` 要等所有服务器连接后才打开的问题；管理器现在实时更新，在启用、重连或禁用服务器时仍然可用（[#10562](https://github.com/earendil-works/pi/issues/10562)）
- 修复在 Node 24.19+ 和 26.x 上通过 `node --watch` 运行时，图像被以 "could not be resized" 丢弃的问题，因为 Node 会在图像缩放 worker 通道上发布自己的消息（[#10527](https://github.com/earendil-works/pi/issues/10527)）
- 修复 Termux 中剪贴板粘贴无反应，以及那里复制失败时不提示安装 Termux:API 的问题（[#10391](https://github.com/earendil-works/pi/issues/10391)）
- 修复 `!` 和 RPC `bash` 输出在颜色码跨输出块拆分时保留颜色码碎片（例如一个孤立的 `m`）的问题（[#10504](https://github.com/earendil-works/pi/issues/10504)）
- 修复 MCP OAuth 登录在等待授权服务器时无法取消、并在会话结束后继续运行的问题。登录界面现在每一步都可以用 Esc 取消，会话关闭会中止正在运行的登录，每次对授权服务器的请求在 15 秒后超时（[#10565](https://github.com/earendil-works/pi/issues/10565)）
- 修复关闭时会等待最多 15 秒去刷新即将过期的 MCP OAuth token、结果只是为了关闭该服务器的会话的问题（[#10565](https://github.com/earendil-works/pi/issues/10565)）
- 修复全屏文本选择在切换会话和其他会话记录重建后仍然保留，导致在新会话记录中高亮无关文本的问题（[#9311](https://github.com/earendil-works/pi/issues/9311)，[#10567](https://github.com/earendil-works/pi/pull/10567)，由 [@christianklotz](https://github.com/christianklotz) 提交）
- 修复 Bedrock 上的 OpenAI 模型忽略思考级别、总是以 Bedrock 默认推理强度运行的问题（[#9331](https://github.com/earendil-works/pi/issues/9331)，[#10142](https://github.com/earendil-works/pi/pull/10142)，由 [@jsanter27](https://github.com/jsanter27) 提交）
- 修复 `models.json` 中的模型 `headers` 无法覆盖 Codex 请求的 `originator` 和 `User-Agent` 头的问题（[#10429](https://github.com/earendil-works/pi/pull/10429)，由 [@lucasmeijer](https://github.com/lucasmeijer) 提交）
- 修复 `server_busy` 和 `servers are currently busy` 提供方错误会结束该轮而不是重试的问题（[#10543](https://github.com/earendil-works/pi/issues/10543)）
- 修复以 `finish_reason: "error"` 结束的 Mistral 响应不会重试的问题（[#10487](https://github.com/earendil-works/pi/issues/10487)）
- 通过计算输出限制时按每 token 3.5 个字符而不是 4 个字符来估算输入，减少了触及上下文上限的请求失败（[#10497](https://github.com/earendil-works/pi/issues/10497)）
- 修复被组织所有者禁用的 Radius 模型仍被列出的问题
- 修复当端口 53692 被保留或占用（例如 Windows 上的 Hyper-V/WSL 端口排除）时，Anthropic 浏览器登录报 "localhost refused to connect" 失败的问题：登录现在回退到一个空闲的环回端口（[#10571](https://github.com/earendil-works/pi/issues/10571)）
- 修复在具有提示长度分层定价的模型上（例如 Claude Haiku 5.5、Gemini 3.1 Pro 和 GPT-5.4），通过 OpenCode、OpenCode Go、OpenRouter、Vercel AI Gateway、Google、MiniMax 和其他提供方时，会话成本低估长提示的问题
- 修复 Herdr 中 Markdown 链接无法点击的问题（[#10573](https://github.com/earendil-works/pi/issues/10573)）
