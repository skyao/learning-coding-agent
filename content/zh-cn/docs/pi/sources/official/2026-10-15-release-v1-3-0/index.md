---
title: "Pi 1.3.0 版本说明"
linkTitle: "1.3.0 版本说明"
date: 2026-10-15
originalTitle: "v1.3.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.3.0"
altUrls: ["https://pi.dev/changelog/releases/1.3.0"]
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

**收录说明**：经 GitHub API 取 Release v1.3.0 的说明正文；pi.dev/changelog 同版本页内容相同。原文存为 original.md。已翻译。

**内容摘要**：v1.3.0 的新功能包括：`sessionShareDestination` 设置可为 `/share` 选择 `auto`、`gist` 或 `radius` 上传目标；OpenAI GPT-6（API key）中途更改思考级别时保留 prompt cache；`kimi-coding` provider 改用 OpenAI Chat Completions（`https://api.kimi.com/coding/v1`），K3、K3-256K 与 Kimi For Coding 在会话中途新增工具不再使 prompt cache 失效，`models.json` 中对其 base URL 的覆盖现在必须带 `/v1`；切换模型时丢弃来自其他模型的 thinking 块，不再以纯文本形式发给新模型；恢复会话时还原会话的活动工具，`--tools +name`/`-name` 叠加其上，除非用 `--tools` 指定工具名、`--no-tools` 或 `--no-builtin-tools`。修复项中还有：格式错误的工具调用参数 JSON 现在会校验失败并把原始参数回显给模型；`--model` 优先选择有凭据的 provider；codemode 存活 worker 限制为两个；Anthropic 与 Bedrock 在错误工具结果含图片时返回 400 的问题，改为在该轮工具结果之后发送图片；若干 provider 的自动重试与思考级别问题。

**保留理由**：涉及会话恢复时的工具状态、跨模型切换的思考块处理、prompt cache 保持、工具调用参数校验和 codemode worker 资源限制。

---

### 新功能

- **选择 `/share` 的上传位置**：`sessionShareDestination` 可选择 `auto`、`gist` 或 `radius`。参见[会话与上下文](https://github.com/earendil-works/pi/blob/v1.3.0/packages/coding-agent/docs/settings.md#sessions-and-context)和[导出或分享会话](https://github.com/earendil-works/pi/blob/v1.3.0/packages/coding-agent/docs/sessions.md#export-or-share-a-session)。
- **OpenAI GPT-6 上保留缓存的思考级别变更**：使用 API key 时，在会话中途更改思考级别会保留 prompt cache。
- **Kimi Code 改用 Chat Completions**：会话中途新增的工具不再使 prompt cache 失效。`models.json` 中对 base URL 的覆盖现在必须包含 `/v1`。参见[提供商](https://github.com/earendil-works/pi/blob/v1.3.0/packages/coding-agent/docs/providers.md)。
- **干净的模型切换**：来自先前模型的思考内容会被丢弃，而不再以文本形式展示给新模型。
- **恢复的会话保留其活动工具**：`--tools +name`/`-name` 会在这些工具之上叠加。参见[工具](https://github.com/earendil-works/pi/blob/v1.3.0/packages/coding-agent/docs/settings.md#tools)。

### 新增

- 在 OpenAI GPT-6 模型（API key）上于会话中途更改思考级别，现在会保留 prompt cache（[#10853](https://github.com/earendil-works/pi/issues/10853)）
- 新增 `sessionShareDestination` 设置，可为 `/share` 选择自动、GitHub gist 或 Radius 上传（[#10870](https://github.com/earendil-works/pi/issues/10870)，由 [@vegarsti](https://github.com/vegarsti) 贡献）

### 变更

- `kimi-coding` 提供商改为在 `https://api.kimi.com/coding/v1` 使用 OpenAI Chat Completions，即官方 Kimi Code 客户端所用的协议。K3、K3-256K 和 Kimi For Coding 现在能接受会话中途新增的工具，而不会使 prompt cache 失效。`models.json` 中对 `kimi-coding` base URL 的覆盖现在必须包含 `/v1`（[#10720](https://github.com/earendil-works/pi/issues/10720)）
- 模型切换时，由不同模型生成的更早助手消息中的 thinking 块会被丢弃，而不再作为纯文本发送。此前，新模型会看到旧模型的推理内容作为其回复的一部分，并可能开始把自己的推理写进可见回答（[#10995](https://github.com/earendil-works/pi/issues/10995)）

### 修复

- 将 Pi 内部依赖固定到确切的发布版本，防止全新安装混用不兼容的包（[#10865](https://github.com/earendil-works/pi/issues/10865)）
- 修复恢复会话时丢弃会话期间激活的工具的问题。恢复现在会还原会话的活动工具，并在其之上应用 `--tools +name`/`-name` 条目，除非用带工具名的 `--tools`、`--no-tools` 或 `--no-builtin-tools` 显式选择工具（[#10785](https://github.com/earendil-works/pi/issues/10785)）
- 修复在 Bun 上停止 codemode 脚本或到达其截止时间时，仍要等待不可中断的内置项返回的问题（[#10748](https://github.com/earendil-works/pi/issues/10748)）
- 修复反复出现的 codemode 超时或中止会累积存活 worker 的问题；准入现在把跨会话的存活 worker 限制为两个，已取消的 worker 会一直计数到实际退出（[#10748](https://github.com/earendil-works/pi/issues/10748)）
- 修复当多个提供商都提供匹配项时，`--model` 按目录顺序选择提供商的问题；Pi 现在优先选择有凭据的提供商，否则报告这一歧义。`--models` 和 `enabledModels` 会为每个提供该模型的提供商添加一个模型，并警告这一歧义（[#10160](https://github.com/earendil-works/pi/issues/10160)）
- 修复 TUI、会话树、HTML 导出和示例中，对数字字符串或 null 参数的 `read` 行范围标签问题（[#9887](https://github.com/earendil-works/pi/issues/9887)）
- 修复提供商切换 API 时 Nix flake 构建失败的问题：当其模型 API 分组不同时，模型目录的固定版本现在会从最新发布的目录刷新，发布时会固定最新目录并在打标签前用它构建（[#10985](https://github.com/earendil-works/pi/issues/10985)）
- 修复 Nix 包把自身的 Node.js 放在 `PATH` 最前面，导致 bash 工具 shell 使用 Pi 的 Node 而不是用户的 `node`/`npm` 的问题。Pi 的 Node 现在仅作为后备（[#10519](https://github.com/earendil-works/pi/issues/10519)）
- 修复提示词模板丢弃空引号参数（`""` 或 `''`），导致后续位置参数错位、位置默认值无法生效的问题（[#10867](https://github.com/earendil-works/pi/issues/10867)）
- 修复 Nix 包在安装检查中构建失败的问题，原因是它仍期望 chord 和 esbuild，而 Pi 已不再依赖它们
- 修复当字符串包含无效 `\u` 转义（例如 `\usepackage`）时，工具调用参数解析会丢弃字段的问题（[#10868](https://github.com/earendil-works/pi/issues/10868)）
- 修复当错误工具结果包含图片时，Anthropic 和 Bedrock Claude 请求以 400 失败的问题；图片现在会在该轮工具结果之后发送，因此模型仍能看到它们（[#10794](https://github.com/earendil-works/pi/issues/10794)）
- 修复 OpenCode Go 的 Gemini 模型以 404 失败的问题：将 OpenCode Zen 和 OpenCode Go 迁移到 `opencode.ai/inference` 端点，并为 OpenCode Go 提供商新增 Google Generative AI 支持
- 修复 OpenCode Go 的 MiniMax M2.7 因「Model does not support this protocol」而失败的问题，改用 Anthropic Messages API
- 修复网关的 `Unable to forward upstream stream` 错误不会触发自动重试的问题（[#10920](https://github.com/earendil-works/pi/issues/10920)）
- 修复 `The service is temporarily unavailable` 错误不会触发自动重试的问题，该问题也导致压缩（compaction）在第一次尝试时失败（[#10965](https://github.com/earendil-works/pi/issues/10965)）
- 修复当 LiteLLM 之类的代理把推理内容和正文放在同一个流式块中发送时，OpenAI 兼容响应在答案之后显示 thinking 的问题（[#10926](https://github.com/earendil-works/pi/issues/10926)）
- 修复 Google Vertex 上 Gemini 4 Argon 请求因「Thinking budget is not supported」失败，以及其在 Gemini API 上思考级别被忽略的问题（[#10890](https://github.com/earendil-works/pi/issues/10890)）
- 修复小米 MiMo 模型在 `minimal` 思考级别下以 400 失败的问题；它们现在只提供 `off` 和 `high` 两个级别（[#10818](https://github.com/earendil-works/pi/issues/10818)）
- 修复 `openai-codex/gpt-6.1-sol` 使用 272K 上下文窗口而非 Codex 现在提供的 500K 窗口的问题（[#10840](https://github.com/earendil-works/pi/issues/10840)）
- 修复最终参数为格式错误 JSON 的工具调用会静默运行、只使用错误发生前解析出的字段的问题；它们现在会校验失败，并把模型发送的原始参数展示给模型（[#10897](https://github.com/earendil-works/pi/issues/10897)）
- 修复 Claude Haiku 5.5 和 Claude Opus 5 不支持 `off` 思考级别的问题（[#10753](https://github.com/earendil-works/pi/issues/10753)）
- 修复扩展的 `ctx.ui.custom({ overlay: true })` 的 `done()` 关闭最顶层覆盖层而不是自身的问题，该问题会使已完成的覆盖层留在屏幕上，且另一个扩展的对话框无法结束（[#10648](https://github.com/earendil-works/pi/issues/10648)、[#10999](https://github.com/earendil-works/pi/pull/10999)，由 [@masonc15](https://github.com/masonc15) 贡献）
