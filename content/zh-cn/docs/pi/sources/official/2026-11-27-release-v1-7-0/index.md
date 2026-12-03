---
title: "Pi 1.7.0 版本说明"
linkTitle: "1.7.0 版本说明"
date: 2026-11-27
originalTitle: "v1.7.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.7.0"
altUrls: ["https://pi.dev/changelog/releases/1.7.0"]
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

**收录说明**：经 GitHub API 取 Release v1.7.0 的说明正文；pi.dev/changelog 同版本页内容相同。原文存为 original.md。已翻译。

**内容摘要**：v1.7.0 的新功能包括：终端会话恢复（通过 Program Resume Protocol，OSC 7577），在设置了 `OSC7577_TOKEN` 的终端中交互模式上报 `pi --session <id>`，pi 会从其启动的所有进程环境中移除该令牌，恢复命令会重复 `--tools`、`--no-extensions`、`-e`、`--skill`、`--system-prompt` 等限制与资源标志，使终端无法以更宽的工具或指令恢复会话；新增 `--agent-dir <dir>`（`PI_CODING_AGENT_DIR` 的命令行形式）；codemode 图像生成支持 Radius，`models.generateImages()` 第三参数可传 `{ aspectRatio, size }`；GitHub Copilot 在受支持的 Claude 5.x 与 GPT-6 模型上改变思考级别保留 prompt cache，Claude 5.x 改变工具也保留，Copilot Claude 模型支持缓存预热。破坏性变更：移除 pi 的遥测上报（`/api/report-install`）、`enableInstallTelemetry` 设置（及 `getEnableInstallTelemetry()`/`setEnableInstallTelemetry()`）和 `PI_TELEMETRY`。修复项包括 `!!` 命令输出不再计入上下文估算以免提前触发 compaction，print/JSON/RPC 模式现在报告无效的 `models.json`，以及 Bedrock Kimi 与 GLM 的思考级别和推理回传问题。

**保留理由**：记录了会话恢复协议中对工具与指令权限不得放宽的安全考虑、遥测移除，以及 Copilot 上 prompt cache 与上下文估算的细节。

---

### 新功能

- **[终端会话恢复](https://github.com/earendil-works/pi/blob/v1.7.0/packages/coding-agent/docs/terminal-setup.md#program-resume)：** 兼容的终端可以在重启后重新打开当前的 pi 会话，保留其原来的 profile、工具限制和指令。
- **[codemode 中的图像生成](https://github.com/earendil-works/pi/blob/v1.7.0/packages/coding-agent/docs/codemode.md#generate-images)：** 用 Radius 生成图像，或在用 OpenRouter 图像模型时设置宽高比和尺寸。
- **GitHub Copilot prompt 缓存：** 改变思考级别会保留受支持 Claude 5.x 和 GPT-6 模型上的 prompt 缓存。受支持的 Claude 5.x 模型在工具改变时也会保留缓存，Copilot 的 Claude 模型支持[缓存预热](https://github.com/earendil-works/pi/blob/v1.7.0/packages/coding-agent/docs/settings.md#model-and-thinking)。

### 破坏性变更

- 移除了 pi 面向新安装和更新的遥测上报（`/api/report-install`）、`enableInstallTelemetry` 设置（`SettingsManager.getEnableInstallTelemetry()` / `setEnableInstallTelemetry()`）以及 `PI_TELEMETRY`

### 新增

- 通过 [Program Resume Protocol (OSC 7577)](https://www.superlogical.com/rex/docs/build/program-resume) 新增程序恢复：在设置了 `OSC7577_TOKEN` 的终端中，交互模式会为当前会话上报 `pi --session <id>`，这样终端可以在重启后把它带回来。pi 会从它启动的每个进程的环境中移除该令牌。见[终端设置](https://github.com/earendil-works/pi/blob/v1.7.0/packages/coding-agent/docs/terminal-setup.md#program-resume)
- 在 codemode 的 `models.generateImages()` 中新增可选的 `{ aspectRatio, size }` 作为第三个参数
- 新增 `--agent-dir <dir>`，即 `PI_CODING_AGENT_DIR` 的命令行形式。pi 在退出时打印并通过 OSC 7577 上报的恢复命令，现在会在配置目录不是 `~/.pi/agent` 时包含它。没有它时，用 `PI_CODING_AGENT_DIR` 启动的会话回来时会使用默认目录的设置和认证：终端恢复命令时并不带 pi 启动时的环境。这适用于为每个项目保留单独 pi profile 的设置，例如为某个目录树设置 `PI_CODING_AGENT_DIR` 的 shell 函数。能恢复程序的终端（如 Rex）需要一条信任更长命令的规则；见[终端设置](https://github.com/earendil-works/pi/blob/v1.7.0/packages/coding-agent/docs/terminal-setup.md#program-resume)
- OSC 7577 恢复命令现在会重复 pi 启动时所用的限制和资源标志（`--tools`、`--no-extensions`、`-e`、`--skill`、`--system-prompt` 等），按原样拼写，这样终端无法用其他工具或指令（可能权限更大）恢复会话。退出时打印的命令保持不变。终端规则必须信任每种标志组合；见[终端设置](https://github.com/earendil-works/pi/blob/v1.7.0/packages/coding-agent/docs/terminal-setup.md#program-resume)
- 在 [codemode](https://github.com/earendil-works/pi/blob/v1.7.0/packages/coding-agent/docs/codemode.md#generate-images) 中新增 Radius 图像生成。Radius 的图像和分类器模型现在既列在内置目录中，也可通过提供商发现获得

### 变更

- `cloudflare-workers-ai` 和 `cloudflare-ai-gateway` 的默认模型现在是 `@cf/zai-org/glm-5.3`，因为 Cloudflare 弃用了 Workers AI Kimi K2.6 和 K2.7 Code
- 将 `ant-ling` 的默认模型从已退役的 `Ring-2.6-1T` 改为 `Ling-3.1-flash`。现有的 `models.json` 文件可以保留 `thinkingFormat: "ant-ling"`，作为 `"deepseek"` 的已弃用别名（[#11800](https://github.com/earendil-works/pi/pull/11800) 由 [@lvisei](https://github.com/lvisei) 提交）
- 在 Qwen Token Plan Individual 上，用 `qwen4-max` 替换了已退役的 `qwen4-max-preview`
- 在受支持的 Claude 5.x 和 GPT-6 模型上改变思考级别，或在受支持的 Claude 5.x 模型上改变工具时，保留 GitHub Copilot prompt 缓存。Copilot Claude 模型现在支持缓存预热，GPT-5.3 Codex 和 MAI-Code 会在生效处收到对话中的系统消息（[#12316](https://github.com/earendil-works/pi/issues/12316)）

### 修复

- 修复了 `/llama` 的「Download model」在查询看起来像 `owner/repository` 且用户已用方向键移动选择时，下载输入文本而不是高亮结果的问题（[#12465](https://github.com/earendil-works/pi/issues/12465)）
- 修复了键位提示标错键位或写死键位的问题：扩展编辑器和会话重命名现在标为 `tui.input.submit`，`/hotkeys` 在取消自动补全时标为 `tui.select.cancel`，设置子菜单、`/config` 选择器、会话选择器和全屏复制设置会跟随重新映射的键
- 修复了 Windows 上控制台 Ctrl+Break 结束 pi 时没有恢复终端的问题，那会让 shell 停在备用屏幕中，鼠标报告被输入到提示符里。同一控制台中的子进程也可能发送 Ctrl+Break。pi 现在会在收到它时正常关闭（[#12133](https://github.com/earendil-works/pi/issues/12133)）
- 修复了 print、JSON 和 RPC 模式不上报无效 `models.json` 的问题，因此像 `"contextWindow": "32000"` 这样的笔误只显示为 `Model "..." not found` 或 `No API key found`。`createAgentSessionServices()` 现在会把该错误作为警告放进 `diagnostics` 返回，因此所有模式和 SDK 运行时都会报告它；交互模式将其显示为警告而不是错误，如 [#12522](https://github.com/earendil-works/pi/issues/12522) 所述（[#12523](https://github.com/earendil-works/pi/pull/12523) 由 [@acmerfight](https://github.com/acmerfight) 提交）
- 修复了 `app.message.followUp`（Alt+Enter）忽略打开的自动补全菜单并排队半输入文本的问题。它现在像 Enter 一样应用选中的建议：已补全的命令名会被排队，其他补全则插入但不排队
- 修复了运行 `!` 命令时显示错误取消快捷键的问题。提示现在标为配置的 `app.interrupt` 键（[#12518](https://github.com/earendil-works/pi/pull/12518) 由 [@acmerfight](https://github.com/acmerfight) 提交）
- 修复了 `!!` 命令即使模型从未看到也计入上下文估算的问题。大输出不再触发提前压缩或挤占最近的对话历史（[#12513](https://github.com/earendil-works/pi/issues/12513)）
- 修复了当追加的图像超出屏幕底部时，Kitty 图像在 Konsole 中消失，以及常规模式清屏并清除滚动缓冲区的问题（[#12548](https://github.com/earendil-works/pi/issues/12548)）
- 修复了 Amazon Bedrock 上 Kimi K3.1 和 GLM 5.3 忽略所选思考级别的问题（[#12462](https://github.com/earendil-works/pi/issues/12462)）。Kimi K3 和 K3.1 也不再向 Bedrock 回传先前的推理，那可能使后续轮次失败
- 修复了使用 `openai-completions` 的 GitHub Copilot 模型在轮次之间丢失推理状态的问题（[#12418](https://github.com/earendil-works/pi/issues/12418)）
- 修复了 codemode 图像生成在 OpenRouter 响应失败时报告成功的问题。图像和分类器用量现在在报告时包含推理 token；图像用量区分图像输出 token，OpenRouter 成本在估算时使用报告的总量或模型的图像输出费率
