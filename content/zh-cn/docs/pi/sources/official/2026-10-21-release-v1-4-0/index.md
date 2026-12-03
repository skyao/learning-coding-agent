---
title: "Pi 1.4.0 版本说明"
linkTitle: "1.4.0 版本说明"
date: 2026-10-21
originalTitle: "v1.4.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.4.0"
altUrls: ["https://pi.dev/changelog/releases/1.4.0"]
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

**收录说明**：经 GitHub API 取 Release v1.4.0 的说明正文；pi.dev/changelog 同版本页内容相同。原文存为 original.md。已翻译。

**内容摘要**：v1.4.0 的新功能包括：codemode `models.classify()` 的 `images` 支持 TypeSafe 的 Jev 与 Cloudflare 的 Clef 模型（`typesafe`、`cloudflare-workers-ai`、OpenRouter）；由 schema 生成的 `models.json` 完整参考文档；compaction 与分支摘要不再使用固定输出上限而改用模型自身的输出限制，`compaction.reserveTokens` 只决定何时触发 compaction，`generateSummary()` 与 `generateSummaryWithUsage()` 因此忽略 `reserveTokens` 参数；codemode 在两个 worker 都忙时最多等待 60 秒而非立即失败，`PI_CODEMODE_MAX_WORKERS` 可调高上限；支持 Rex 终端。变更还包括 provider 归属头改由 pi-ai 客户端身份统一提供，扩展的 `before_provider_headers` 不再看到 OpenRouter、NVIDIA NIM、OpenCode 的归属头（返回 `null` 仍可移除），以及若干默认模型更新。修复项涉及 `/compact <instructions>` 在被拆分的 turn 上忽略指令、输出被截断后恢复导致孤立工具结果、`grep` 工具改为 `rg --no-config`、仅含空白的工具输出致请求 400、Copilot 请求体过大时改为压缩重试，以及 OpenAI Responses 删除工具后丢失 prompt cache。

**保留理由**：集中记录了 compaction 摘要预算策略、并行脚本与子智能体的 worker 调度、会话恢复与扩展工具激活、工具输出边界情况等设计细节。

---

### 新功能

- **分类器的图像输入**：codemode 的 `models.classify()` 在 `typesafe`、`cloudflare-workers-ai` 和 OpenRouter 上，为 TypeSafe 的 Jev 和 Cloudflare 的 Clef 模型接受 `images`。参见[使用分类器模型](https://github.com/earendil-works/pi/blob/v1.4.0/packages/coding-agent/docs/models.md#use-classifier-models)和 [Codemode](https://github.com/earendil-works/pi/blob/v1.4.0/packages/coding-agent/docs/codemode.md#models)。
- **模型配置参考**：`models.json` 的每个提供商、模型、模型覆盖和兼容性字段，由其 schema 生成。参见[模型配置](https://github.com/earendil-works/pi/blob/v1.4.0/packages/coding-agent/docs/models-configuration.md)。
- **摘要不再有固定输出上限**：compaction 和分支摘要使用模型的输出限制，因此长推理不再让它们失败。参见[压缩](https://github.com/earendil-works/pi/blob/v1.4.0/packages/coding-agent/docs/compaction.md#compaction)。
- **Codemode 等待空闲 worker**：并行脚本和进程内子智能体改为排队而不是失败，`PI_CODEMODE_MAX_WORKERS` 可提高上限。参见[Codemode 限制](https://github.com/earendil-works/pi/blob/v1.4.0/packages/coding-agent/docs/codemode.md#limits)。
- **Rex 终端支持**：OSC 8 超链接、truecolor 和内联图像。

### 新增

- 新增由 `models.json` schema 生成的模型配置参考，列出所有提供商、模型、模型覆盖和兼容性字段（[#10790](https://github.com/earendil-works/pi/issues/10790)）
- Codemode 的 `models.classify()` 现在在 `typesafe`、`cloudflare-workers-ai` 和 OpenRouter 上为 TypeSafe 的 Jev 和 Cloudflare 的 Clef 模型接受 `images`，并在 Workers AI 上列出 Clef Omni 和 Jev 1.14。
- `models.json` 中提供商级的 `compat` 现在也适用于分类器模型，为代理另一服务分类器的代理提供 System One 字段 `imageInput` 和 `sendImageOptInHeader`。扩展的分类器模型也接受 `compat`。
- 在 `minimax` 和 `minimax-cn` 提供商中新增 `MiniMax-M3.1-Flash`，思考级别从 low 到 max（[#11121](https://github.com/earendil-works/pi/issues/11121)）
- 新增对 Rex 终端的支持：OSC 8 超链接、truecolor 和内联图像（[#11131](https://github.com/earendil-works/pi/issues/11131)、[#11150](https://github.com/earendil-works/pi/pull/11150) 由 [@petrroll](https://github.com/petrroll) 贡献、[#11183](https://github.com/earendil-works/pi/pull/11183) 由 [@nihaals](https://github.com/nihaals) 贡献）

### 变更

- 提供商归属头现在来自 pi-ai 的客户端身份。扩展的 `before_provider_headers` 处理器不再看到 OpenRouter、NVIDIA NIM 和 OpenCode 的归属头；对其中一个返回 `null` 仍会移除它。Cloudflare 请求发送 pi 的详细 `User-Agent` 而不是 `pi-coding-agent`，工具下载的 GitHub release 检查也是如此；OpenCode 请求在启用归属时总是发送 `x-opencode-client`，而不只在有会话时。
- `generateSummary()` 和 `generateSummaryWithUsage()` 现在忽略它们的 `reserveTokens` 参数。摘要请求改用模型的输出限制。
- 把默认 GitHub Copilot 模型从 Copilot 已下线的 `gpt-5.4` 改为 `gpt-6.1-sol`。
- 把默认 NVIDIA 模型改为 `nvidia/nemotron-3.5-super-vl-120b-a12b`（[#10910](https://github.com/earendil-works/pi/pull/10910) 由 [@cv](https://github.com/cv) 贡献）
- 把 `xiaomi` 和小米 Token Plan 提供商的默认小米模型改为 `mimo-v2.6-pro`，因为 `mimo-v2.5-pro` 已离开目录。
- `xai` 提供商上的 Grok 4.3 和 Grok 4.5 现在提供 `xhigh` 思考级别。
- 使用 ChatGPT 登录：ChatGPT Business 工作区的用量限制错误不再重试，并告诉用户请其工作区管理员提高限额。

### 修复

- 修复当推理用掉固定摘要输出限制的大部分时，compaction 和分支摘要以「generation hit the token cap」失败的问题。摘要现在使用模型的输出限制，`compaction.reserveTokens` 只控制 compaction 何时开始（[#9512](https://github.com/earendil-works/pi/issues/9512)、[#9075](https://github.com/earendil-works/pi/issues/9075)）。
- 修复 `models.schema.json` 缺少提供商和模型字段描述、导致编辑器不显示提示的问题（[#10790](https://github.com/earendil-works/pi/issues/10790)）
- 修复当 `managed-install.json` 以 UTF-8 BOM 开头时 `pi update` 以「Managed install marker is missing or invalid」失败的问题，Windows PowerShell 5.1 重写该文件时会加上 BOM。
- 修复 HTML 导出在 CJK 标点旁把 Markdown 粗体和斜体显示为字面星号的问题（[#3353](https://github.com/earendil-works/pi/issues/3353)、[#10154](https://github.com/earendil-works/pi/issues/10154)）
- 修复 pi 未执行正常终端清理就退出时，终端停留在鼠标追踪、焦点上报、Kitty 键盘和备用屏幕模式、导致 shell 提示符被转义序列淹没的问题（[#11170](https://github.com/earendil-works/pi/issues/11170)）
- 修复交互模式下并发的扩展 `select`/`confirm`/`input`/`editor` 对话框和内联 `custom()` 组件：第二个对话框替换了第一个，而第一个 promise 永不落定；关闭可见对话框现在会重新显示前一个（[#11166](https://github.com/earendil-works/pi/issues/11166)、[#9909](https://github.com/earendil-works/pi/issues/9909)）
- 修复在 Linux 上于 pi 中复制文本并用 Ctrl+Z 挂起后，在 shell 中粘贴会挂起的问题：那个持续服务剪贴板的后台 `wl-copy`/`xclip`/`xsel` 进程随 pi 一起被挂起（[#11179](https://github.com/earendil-works/pi/issues/11179)）
- 修复两个 codemode worker 都忙时（例如并行 codemode 调用或进程内子智能体）codemode 脚本立即失败的问题。脚本现在最多等待 60 秒以获得空闲 worker，`PI_CODEMODE_MAX_WORKERS` 可提高两个 worker 的上限（[#11184](https://github.com/earendil-works/pi/issues/11184)）
- 修复扩展在导入 `@earendil-works/pi-ai/models`（例如为了 `clampThinkingLevel`）时加载失败的问题，方法是通过扩展加载器别名和虚拟模块暴露该子路径（[#11156](https://github.com/earendil-works/pi/issues/11156)）
- 修复以 UTF-8 BOM 开头的 `mcp.json` 文件解析失败、导致其所有 MCP 服务器被跳过并使 `pi mcp add`/`pi mcp remove` 失败的问题（[#11191](https://github.com/earendil-works/pi/issues/11191)）
- 修复 `/compact <instructions>` 在摘要 compaction 拆分的 turn 开头时忽略指令的问题。当被拆分的 turn 是上次 compaction 以来唯一的新内容时，指令被完全忽略（[#11058](https://github.com/earendil-works/pi/issues/11058)）
- 修复当分支在其工具注册之前记录了工具时（例如会话开始后安装的扩展所提供的工具），恢复的会话和 `/tree` 导航让扩展工具处于非活动状态的问题。分支从未添加或移除的扩展工具现在处于活动状态，除非它们以 `defaultActive: false` 注册（[#11062](https://github.com/earendil-works/pi/issues/11062)、[#11075](https://github.com/earendil-works/pi/issues/11075)）
- 修复从被输出限制截断的响应中恢复后会话损坏的问题：被截断的工具调用被省略，但它的工具结果被保留，于是提供商拒绝之后每一个请求（[#11227](https://github.com/earendil-works/pi/issues/11227)、[#11233](https://github.com/earendil-works/pi/pull/11233) 由 [@petrroll](https://github.com/petrroll) 贡献）
- 修复 `grep` 工具遵循 `RIPGREP_CONFIG_PATH`、其中 `--fixed-strings` 之类的选项悄悄把正则搜索变成字面搜索的问题。该工具现在运行 `rg --no-config`（[#11203](https://github.com/earendil-works/pi/issues/11203)、[#11230](https://github.com/earendil-works/pi/pull/11230) 由 [@petrroll](https://github.com/petrroll) 贡献）
- 修复 Windows shell 检测拒绝可运行的 Microsoft Store shell 别名的问题（[#9504](https://github.com/earendil-works/pi/pull/9504) 由 [@petrroll](https://github.com/petrroll) 贡献）
- 修复当 Windows 未安装在 `C:\Windows` 时，Windows shell 检测漏掉 `PATH` 之外的 PowerShell 和旧版 WSL `bash.exe` 启动器的问题。pi 现在检查 `%ProgramFiles%\PowerShell\7`、`%SystemRoot%\System32\WindowsPowerShell\v1.0` 和 `%SystemRoot%`（[#9501](https://github.com/earendil-works/pi/pull/9501) 由 [@petrroll](https://github.com/petrroll) 贡献）
- 修复 GitHub Copilot 会话在请求体很大时（例如很多图像）以 HTTP 413 `failed to parse request` 失败、而不是压缩并重试的问题（[#11016](https://github.com/earendil-works/pi/pull/11016) 由 [@petrroll](https://github.com/petrroll) 贡献）
- 修复 `openai-codex` 提供商提供 `gpt-5.5` 和 `gpt-5.3-codex-spark`、而它们对 ChatGPT 账户总是失败的问题（[#11173](https://github.com/earendil-works/pi/pull/11173) 由 [@lucasmeijer](https://github.com/lucasmeijer) 贡献）
- 修复仅含空白的工具输出（例如 bash 给出的裸 `\r\n`）使 OpenAI Completions、OpenAI Responses 和 Google 请求以 400 失败的问题（[#8720](https://github.com/earendil-works/pi/issues/8720)）
- 修复自动重试在更多网关上游故障、Codex CLI 代理转发的 `stream disconnected before completion` 错误、Google Vertex OAuth token 刷新的瞬时失败时不触发，以及因请求 id 或字节数中的数字而重试错误的问题（[#10920](https://github.com/earendil-works/pi/issues/10920)、[#11057](https://github.com/earendil-works/pi/issues/11057)、[#10996](https://github.com/earendil-works/pi/issues/10996)）
- 修复 OpenAI Responses 模型在移除某个工具后，每次延迟加载工具都会丢失 prompt cache 的问题（[#10940](https://github.com/earendil-works/pi/issues/10940)）
- 修复 Cloudflare Workers AI 分类器定价：Clef Flash 每百万输入 token 收费 $0.038，Jev 收费 $0.042，而不是把 Jev 列为免费。
- 修复未闭合的 `$$` 显示数学块吞掉或损坏其后每个 Markdown 表格的问题（[#11159](https://github.com/earendil-works/pi/issues/11159)）
- 修复 Markdown 粗体和斜体在 CJK 标点旁无法渲染的问题（[#10730](https://github.com/earendil-works/pi/pull/10730) 由 [@theBucky](https://github.com/theBucky) 贡献）
- 修复 `@` 文件自动补全对包含 `[` 或 `(` 等正则元字符的查询返回无结果的问题（[#10972](https://github.com/earendil-works/pi/issues/10972)）
