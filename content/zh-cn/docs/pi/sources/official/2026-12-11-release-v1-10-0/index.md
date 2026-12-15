---
title: "Pi 1.10.0 版本说明"
linkTitle: "1.10.0 版本说明"
date: 2026-12-11
originalTitle: "v1.10.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.10.0"
altUrls: ["https://pi.dev/changelog/releases/1.10.0"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新]
products: [pi]
dateNote: "date 取 GitHub Release 的发布时间（UTC）。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载 Release v1.10.0 的说明正文；pi.dev/changelog 同版本页内容相同。保留原文章节标题、列表和链接。原文存为 original.md。已翻译。

**内容摘要**：Pi 1.10.0 新增 GPT-6.3 Astra（`gpt-6.3-astra`，用于 `openai` 与 `openai-codex` 提供商，拒绝 `none` 和 `minimal` 推理强度故没有 `off` 思考级别）、从聊天模板读取 llama.cpp 思考级别（如 Qwen3.8 的 `low`、`medium`、`xhigh`，且即使服务器设 `reasoning = off` 也能开启思考）以及长转录渲染提速：常规模式复用屏幕上方未变化的行，50,000 行转录的一帧从约 57 ms 降到约 8 ms、渲染器少占约 40 MB，西里尔文等非 ASCII 文本的换行约快 8 倍。破坏性变更是 `codemode` 工具的 `reachesTools` 不再返回任何工具，延迟注册工具的扩展改为调用新增的 `pi.registerPendingNamespace(namespace, ready)`，并新增 `pi.getPendingNamespaces()`；codemode 脚本不再在启动前等待可能用到的 MCP 服务器，连接中且尚无工具的服务器作为 pending namespace 显示为 connecting，只有点名它的调用与查询最多等待一分钟。其他变更包括启动时不再播放一次性的 Pi 到 Radius 介绍。修复列出模型切换后扩展的 `before_agent_start` 等仍拿到旧模型名、llama.cpp 思考级别、缓存未命中提示误归因模型切换、符号链接或 Windows 大小写导致同一 `AGENTS.md` 重复加入系统提示、以及 Qwen Token Plan 思考级别等问题。

**保留理由**：记录 `reachesTools` 不再返回工具、改以 `registerPendingNamespace()` 处理延迟到达工具这一扩展契约变更，以及 codemode 脚本不再启动前阻塞等待 MCP 服务器的调度变化。

---

### 新功能

- **GPT-6.3 Astra**：在 `openai` 和 `openai-codex` 提供方上可用。见[提供方](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/providers.md)。
- **来自聊天模板的 llama.cpp 思考级别**：模板报告推理强度级别的模型在 `/thinking` 中恰好提供这些级别（Qwen3.8：`low`、`medium`、`xhigh`），并且即使服务器设置 `reasoning = off`，级别也会开启思考。见[思考级别](https://github.com/earendil-works/pi/blob/v1.10.0/packages/coding-agent/docs/llama-cpp.md#thinking-levels)。
- **更快渲染长转录**：常规模式复用屏幕上方的未更改行，因此 50,000 行转录的一帧约耗时 8 ms 而不是 57 ms，且西里尔文等非 ASCII 文本的换行约快 8 倍。

### 破坏性变更

- `codemode` 工具的 `reachesTools` 不返回任何工具：它的脚本会等待通过 pending namespaces 仍在到达的工具，因此从 `tool_call` 处理器延迟注册工具的扩展不再得知脚本点名了哪些工具。改为用 `pi.registerPendingNamespace()` 声明此类工具的命名空间

### 新增

- 向 `openai` 和 `openai-codex` 提供方添加 GPT-6.3 Astra（`gpt-6.3-astra`）。它拒绝推理强度 `none` 和 `minimal`，因此思考级别 `off` 不可用
- 添加 `pi.registerPendingNamespace(namespace, ready)` 和 `pi.getPendingNamespaces()`，用于声明工具仍在到达的工具命名空间，工具命名为 `<namespace>__<tool>`；`ready` 在它们注册后 resolve，或以它们不会到达的原因 reject。当它的工具一个都不存在时，`codemode` 区把它列为 connecting，codemode 脚本可以在其工具注册之前调用它们，任意大小写拼写：调用显示为正在运行并等待它们，最多一分钟，然后失败并说明该命名空间是失败了、仍在连接，还是没有该工具。点名 pending namespace 的查询（`api()` 及其他）以同样方式等待它；跨命名空间的搜索立即作答，并列出仍在连接的命名空间

### 变更

- Codemode 脚本不再在启动前等待它们可能到达的 MCP 服务器。具有 `codemode` 或 `deferred` 工具的服务器在连接中且没有注册工具时（它的第一次连接，以及失败后的重新连接或登录）是 pending namespace：`codemode` 区把它列为 connecting 而不是 `mcp_servers` 区，只有点名它的调用和查询才等待它，因此像先启动一个应用的慢服务器只会阻塞使用它的脚本
- Pi 到 Radius 的一次性介绍不再在启动时播放。
- 让常规模式渲染长转录更快：屏幕上方的行如果行内容没有变化，就复用上一帧的结果。50,000 行转录的一帧约耗时 8 ms 而不是 57 ms，渲染器少占约 40 MB（[#6665](https://github.com/earendil-works/pi/issues/6665)，[@petrroll](https://github.com/petrroll) 的 [#12991](https://github.com/earendil-works/pi/pull/12991)）
- 通过跳过对总是独立存在的字符（包括希腊文和西里尔文）使用 `Intl.Segmenter`，让非 ASCII 文本的换行、截断和叠加合成更快（[#6665](https://github.com/earendil-works/pi/issues/6665)，[@petrroll](https://github.com/petrroll) 的 [#12990](https://github.com/earendil-works/pi/pull/12990)）

### 修复

- 修复了系统提示的 `model` 区在模型切换后对扩展点名上一个模型的问题：`before_agent_start`（`event.systemPrompt`、`systemPromptOptions`、`ctx.getSystemPrompt()`）和 `ctx.getSystemPromptOptions()` 显示上次重新加载的模型，而扩展用它构建的 `systemPrompt` 又把那个模型发送给新模型
- 修复了 llama.cpp 思考级别：聊天模板报告推理强度级别的模型（llama.cpp 的 `chat_template_caps.reasoning_effort_levels`，例如 Qwen3.8 的 `low`、`medium`、`xhigh`）现在恰好提供这些级别，并在 `chat_template_kwargs` 中把它们作为 `reasoning_effort` 连同 `enable_thinking: true` 发送，因此即使服务器或预设设置 `reasoning = off`，级别也会开启思考，而不是只有 off 和 medium 且使用模板默认推理强度；休眠中的模型保留其思考级别，未加载模型保留刷新时在它们运行时发现的级别（[#10702](https://github.com/earendil-works/pi/issues/10702)，[@petrroll](https://github.com/petrroll) 的 [#12992](https://github.com/earendil-works/pi/pull/12992) 和 [@petrroll](https://github.com/petrroll) 的 [#12994](https://github.com/earendil-works/pi/pull/12994)）
- 修复了缓存预热后缓存未命中提示在返回模型 ID 与配置 ID 不同的提供方（例如 GitHub Copilot 的 `claude-opus-5.5` 由 `claude-opus-5-5` 提供）上归咎于模型切换的问题（[#13009](https://github.com/earendil-works/pi/issues/13009)，[@petrroll](https://github.com/petrroll) 的 [#13024](https://github.com/earendil-works/pi/pull/13024)）
- 修复了当 agent 目录和某个祖先目录通过符号链接（或在 Windows 上不同大小写，`C:\Temp\Demo` 对应 `PI_CODING_AGENT_DIR=C:\Temp\demo`）到达同一个 `AGENTS.md` 时，该文件被两次加入系统提示的问题。扩展发现现在也只会加载符号链接的扩展文件一次，文件编辑现在为 Windows 上以不同大小写命名的新文件共享一个队列（[#13004](https://github.com/earendil-works/pi/issues/13004)，[#12534](https://github.com/earendil-works/pi/issues/12534)，[#8116](https://github.com/earendil-works/pi/issues/8116)，[@petrroll](https://github.com/petrroll) 的 [#13027](https://github.com/earendil-works/pi/pull/13027)）
- 修复了带思考开关的 Qwen Token Plan 模型（qwen3.8、DeepSeek V4、Kimi K3.1）把思考级别 `off` 变成 `low` 的问题，并用 `thinking_budget` 限制只有开关的 qwen3.6/qwen3.7 模型的思考（[#12996](https://github.com/earendil-works/pi/issues/12996)，[@petrroll](https://github.com/petrroll) 的 [#13023](https://github.com/earendil-works/pi/pull/13023)）
