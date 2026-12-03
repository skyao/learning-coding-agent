---
title: "Pi 1.0.1–1.0.4 版本说明"
linkTitle: "1.0.1–1.0.4 版本说明"
date: 2026-10-03
originalTitle: "v1.0.1, v1.0.2, v1.0.3, v1.0.4"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.0.1"
altUrls: ["https://github.com/earendil-works/pi/releases/tag/v1.0.2", "https://github.com/earendil-works/pi/releases/tag/v1.0.3", "https://github.com/earendil-works/pi/releases/tag/v1.0.4", "https://pi.dev/changelog/releases/1.0.1", "https://pi.dev/changelog/releases/1.0.2", "https://pi.dev/changelog/releases/1.0.3", "https://pi.dev/changelog/releases/1.0.4"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [功能更新]
products: [pi]
updatedAt: "v1.0.4（2026-10-05）"
dateNote: "date 取 v1.0.1 的 GitHub Release 发布时间（UTC）；更新日期为本页最后一个版本的发布时间。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.0.1、v1.0.2、v1.0.3、v1.0.4 的说明正文，按版本先后合为一篇，每个版本一节并注明各自的发布日期和地址；pi.dev/changelog 各版本页内容相同。原文存为 original.md。已翻译。

**内容摘要**：v1.0.1 的新功能有 Nix flake 安装、MCP 服务器的项目级覆盖（`.pi/mcp.json` 与 `/mcp` 可对用户级服务器单独启停或改 `exposure`）、MCP 的 `oauth.clientRegistration: "cimd"`（以 Client ID Metadata Document 标识 pi）、可为未注册工具绘制调用的 `pi.registerToolRenderer()`，以及 Cloudflare Clef 分类器模型可在 codemode 与扩展中使用；变更方面，Anthropic 对会话中途新增或重定义的工具改为内联定义，以便重定义同名工具时保留 prompt cache，另修复 codemode 循环打印导致内存耗尽（输出超过 16 Mi 字符或 100000 项即失败）以及 Bedrock thinking 签名错误等。v1.0.2 增加 `models.json` 的 `samplingParamsByThinkingLevel`，可按思考级别覆盖 OpenAI 兼容 API 的采样参数。v1.0.3 为破坏性变更：Azure provider 由 `azure-openai-responses` 改名为 `azure`，需在 `auth.json`、`models.json`、`settings.json` 中同步改名，旧会话恢复时回退到其他模型且 prompt cache 不复用；同时新增 Azure Foundry Chat Completions、codemode `image()` 将图片另存临时文件，输出文件改为仅用户可读。v1.0.4 让 `--tools`/`--exclude-tools` 支持 `*` 通配并默认保留 MCP 工具，新增 `--no-mcp`，`tools.read()` 读图返回图像块，`prepareLoadout` 隐藏的工具不再出现在系统提示规则中，codemode 内置对象改为冻结。

**保留理由**：记录了 MCP 项目级覆盖与 OAuth 注册、工具暴露与 loadout 控制、codemode 沙箱加固、工具变更下的 prompt cache 保持以及 provider 改名带来的会话兼容性影响。

---

### v1.0.1（2026-10-03）

来源：https://github.com/earendil-works/pi/releases/tag/v1.0.1

#### 新功能

- **Nix flake** — `nix run github:earendil-works/pi/stable` 运行最新发布，`nix profile add github:earendil-works/pi/stable` 安装它。参见 [Install pi](https://github.com/earendil-works/pi/blob/v1.0.1/packages/coding-agent/docs/quickstart.md#1-install-pi)。
- **MCP 服务器的项目级覆盖** — `.pi/mcp.json` 和 `/mcp` 可以为一个项目启用、禁用或更改用户级服务器的暴露方式。参见 [Configure servers](https://github.com/earendil-works/pi/blob/v1.0.1/packages/coding-agent/docs/mcp.md#configure-servers)。
- **MCP Client ID Metadata Documents** — `oauth.clientRegistration: "cimd"` 让授权服务器通过 pi 的文档 URL 而不是动态注册来允许 pi。参见 [Authenticate with OAuth](https://github.com/earendil-works/pi/blob/v1.0.1/packages/coding-agent/docs/mcp.md#authenticate-with-oauth)。
- **任意工具的工具渲染器** — `pi.registerToolRenderer()` 为尚未注册的工具绘制调用，例如恢复的会话中的 MCP 工具。参见 [Tool rendering](https://github.com/earendil-works/pi/blob/v1.0.1/packages/coding-agent/docs/extensions.md#tool-rendering)。
- **Cloudflare Clef 分类器** — `@cf/cloudflare/clef` 和 `@cf/cloudflare/clef-flash` 可在 codemode 脚本和扩展中使用。参见 [Use classifier models](https://github.com/earendil-works/pi/blob/v1.0.1/packages/coding-agent/docs/models.md#use-classifier-models)。

#### 新增

- 为 `/login`、`/mcp` 和 `/mcp login` 中的 OAuth 登录界面增加了复制键（`app.message.copy`，默认 `ctrl+x`），在浏览器无法打开或包裹的链接无法选中时复制登录 URL。
- 为 MCP 服务器增加了 `oauth.clientRegistration: "cimd"`，用 pi.dev 上的 Client ID Metadata Document 标识 pi，而不是动态客户端注册，这样授权服务器可以按 URL 允许 pi（[#10302](https://github.com/earendil-works/pi/issues/10302)）
- 为用户级 MCP 服务器增加了项目级覆盖：`.pi/mcp.json` 中不带 `command` 或 `url` 的条目只设置用户级服务器的 `enabled`、`exposure` 和 `toolExposure`，`/mcp` 可以为当前项目启用或禁用服务器（[#10277](https://github.com/earendil-works/pi/issues/10277)）
- 把 Cloudflare 的 Clef 和 Clef Flash 分类器模型加入 `cloudflare-workers-ai`，可在 codemode 脚本和扩展中使用（[#10316](https://github.com/earendil-works/pi/pull/10316) 由 [@ndisidore](https://github.com/ndisidore) 贡献，[#10322](https://github.com/earendil-works/pi/pull/10322) 由 [@RealAlexandreAI](https://github.com/RealAlexandreAI) 贡献）
- 增加了 `pi.registerToolRenderer()`，决定如何绘制对某个工具的调用，包括未注册的工具（[#10285](https://github.com/earendil-works/pi/issues/10285)）
- 为 macOS 和 Linux 增加了 Nix flake：`nix run github:earendil-works/pi/stable` 运行最新发布，`nix profile add github:earendil-works/pi/stable` 安装它。参见 [Install pi](https://github.com/earendil-works/pi/blob/v1.0.1/packages/coding-agent/docs/quickstart.md#1-install-pi)（[#9137](https://github.com/earendil-works/pi/pull/9137)）

#### 变更

- 全局 npm 安装上的 `pi update` 现在建议迁移到 pi.dev 安装器提供的受管安装，它会固定所有依赖。
- Anthropic 在会话中途新增或重定义的工具现在内联定义在会话中，因此用同名重定义工具会保留 prompt cache，而不是重发完整的工具列表。

#### 修复

- 修复安装会解析到有漏洞的 `brace-expansion` 5.0.9 的问题，把 `brace-expansion` 5.0.12 固定为直接依赖（GHSA-q2hr-2g5m-vwhr、GHSA-qhr7-859c-m2p7、GHSA-6j4f-fj2g-mc7p）（[#10288](https://github.com/earendil-works/pi/issues/10288)）
- 修复 `--models` 中的尾部逗号会向模型循环多添加一个模型的问题（[#10334](https://github.com/earendil-works/pi/issues/10334)）
- 修复在循环中打印的 `codemode` 脚本因内存耗尽使 pi 崩溃的问题：脚本输出超过 16 Mi 字符或 100000 项后即失败（[#10283](https://github.com/earendil-works/pi/issues/10283)）
- 修复扩展通过 `Image` 渲染的 JPEG、GIF 和 WebP 图片在 Kitty、Ghostty、WezTerm 和 Warp 中不显示的问题（[#10292](https://github.com/earendil-works/pi/issues/10292)）
- 修复恢复的会话和 HTML 导出中的 MCP 工具调用在其服务器连接前完全展开显示，或服务器始终未连接时一直如此的问题（[#10285](https://github.com/earendil-works/pi/issues/10285)）
- 修复 WezTerm 中全屏 Kitty 图片滚动后塌缩成一行的问题（[#10319](https://github.com/earendil-works/pi/issues/10319)）
- 修复 provider 的「Selected model is at capacity」错误结束本轮而不是重试的问题（[#10278](https://github.com/earendil-works/pi/issues/10278)）
- 修复 Cloudflare AI Gateway 的 Claude 模型因使用带点的模型 ID 而以 404 失败的问题（改用 `claude-opus-5-5` 而不是 `claude-opus-5.5`）
- 修复 Sign in with ChatGPT 在其回调端口被另一个登录占用时仍继续、导致浏览器显示「OAuth state mismatch」的问题；现在会以端口被占用的错误失败（[#10265](https://github.com/earendil-works/pi/issues/10265)）
- 修复 Amazon Bedrock 的 OpenAI 模型对超过 272k 输入 token 的请求按短上下文费率计费的问题；Bedrock 模型现在包含 models.dev 上列出的价格档（[#10326](https://github.com/earendil-works/pi/issues/10326)）
- 修复 Amazon Bedrock 的 Claude 请求在系统提示或工具变化后以「Invalid `signature` in `thinking` block」失败的问题（[#10324](https://github.com/earendil-works/pi/issues/10324)）
- 修复 Together 把 DeepSeek V4 Pro 改名为 `deepseek-ai/DeepSeek-V4-Pro-0813` 后，Together 上的 DeepSeek V4 Pro 失去思考级别控制的问题（[#10336](https://github.com/earendil-works/pi/pull/10336) 由 [@cv](https://github.com/cv) 贡献）
- 修复默认 NVIDIA 模型指向 `nvidia/nemotron-3-super-120b-a12b`（NVIDIA 已不再提供）的问题；默认值现为 `nvidia/nemotron-3-ultra-550b-a55b`

#### 移除

- 从发布包中移除 `npm-shrinkwrap.json`。npm 安装不再固定传递依赖，库的使用者现在可以覆盖它们。需要固定安装请使用 pi.dev 安装器（[#5653](https://github.com/earendil-works/pi/issues/5653)）

### v1.0.2（2026-10-04）

来源：https://github.com/earendil-works/pi/releases/tag/v1.0.2

#### 新功能

- **按思考级别采样** — `models.json` 中的 `samplingParamsByThinkingLevel` 在 OpenAI 兼容 API 上为每个思考级别设置 `temperature`、`top_p` 等采样参数。参见 [Configure sampling by thinking level](https://github.com/earendil-works/pi/blob/v1.0.2/packages/coding-agent/docs/models.md#configure-sampling-by-thinking-level)。

#### 新增

- 为 `models.json` 增加 `samplingParamsByThinkingLevel`，用于在 OpenAI 兼容 API 上按思考级别覆盖采样参数。参见 [Configure sampling by thinking level](https://github.com/earendil-works/pi/blob/v1.0.2/packages/coding-agent/docs/models.md#configure-sampling-by-thinking-level)（[#9776](https://github.com/earendil-works/pi/pull/9776) 由 [@mrexodia](https://github.com/mrexodia) 贡献）

### v1.0.3（2026-10-05）

来源：https://github.com/earendil-works/pi/releases/tag/v1.0.3

#### 新功能

- **Azure Foundry Chat Completions** — `azure` provider（由 `azure-openai-responses` 改名而来）现在也服务 Foundry Chat Completions 部署，首先是 `azure/deepseek-v4-pro`。参见 [Azure OpenAI](https://github.com/earendil-works/pi/blob/v1.0.3/packages/coding-agent/docs/providers.md#azure-openai)。
- **Codemode 图片保存到文件** — `image()` 还会把每张图片写入临时文件，并在结果中给出路径，以便后续轮次复制或移动生成的图片。参见 [Generate images](https://github.com/earendil-works/pi/blob/v1.0.3/packages/coding-agent/docs/codemode.md#generate-images)。

#### 破坏性变更

- Azure provider 由 `azure-openai-responses` 改名为 `azure`。请重命名 `auth.json` 中的 provider 键（或重新运行 `/login`），以及 `models.json` 中、`settings.json` 中的相应键（`defaultProvider`、`enabledModels` 模式和 `modelThinkingLevels` 键）。使用旧 provider 的会话在恢复时回退到另一个模型，其 prompt cache 不会复用。`AZURE_OPENAI_*` 环境变量不变（[#9714](https://github.com/earendil-works/pi/pull/9714) 由 [@jsanter27](https://github.com/jsanter27) 贡献）

#### 新增

- 增加 Azure Foundry Chat Completions 部署，首先是 `azure/deepseek-v4-pro`（[#9645](https://github.com/earendil-works/pi/issues/9645)，[#9714](https://github.com/earendil-works/pi/pull/9714) 由 [@jsanter27](https://github.com/jsanter27) 贡献）

#### 变更

- Codemode 的 `image()` 现在还会把每张图片保存到临时文件，并在结果中给出路径，以便后续轮次复制或移动生成的图片（[#10310](https://github.com/earendil-works/pi/issues/10310)）
- 输出文件（被截断工具输出的全文、二进制 MCP 资源、codemode 图片）现在仅用户可读
- `Home`/`End` 现在总是把编辑器光标移到行首/行尾；全屏记录的首/尾移到 `Ctrl+Home`/`Ctrl+End`，它们不再移动编辑器光标（[#10314](https://github.com/earendil-works/pi/issues/10314)）

#### 修复

- 修复 Sign in with ChatGPT 等订阅登录在 OAuth token 刷新期间某次请求被取消后以 `refresh_token_invalidated` 失败的问题
- 修复 pnpm 全局更新移除运行中的安装后，codemode 在会话余下时间内失败的问题，并在此后 pi 在磁盘上被更新或移除而发生错误时给出重启提示（[#10439](https://github.com/earendil-works/pi/issues/10439)）
- 修复交互式会话在终端消失时（例如关闭窗口，或在已关闭的终端中恢复被挂起的 pi）报告 `read EIO` 或 `setRawMode EIO` 崩溃（并提示运行 /bug）的问题

### v1.0.4（2026-10-05）

来源：https://github.com/earendil-works/pi/releases/tag/v1.0.4

#### 新功能

- **工具模式与 `--no-mcp`**：`--tools` 和 `--exclude-tools` 接受 `*` 模式，例如 `--tools read,codemode,'mcp__radius__*'` 只保留一个 MCP 服务器的工具。`--tools` 现在保留 MCP 工具，除非某个条目以 `mcp__` 开头，而 `--no-mcp` 为单次运行关闭 MCP。参见 [Tools](https://github.com/earendil-works/pi/blob/v1.0.4/packages/coding-agent/docs/cli.md#tools) 和 [MCP tools](https://github.com/earendil-works/pi/blob/v1.0.4/packages/coding-agent/docs/cli.md#mcp-tools)。
- **Codemode 持久化图片**：对图片文件调用 `tools.read()` 现在返回一个 `image()` 可以显示的图像块。参见 [Call tools](https://github.com/earendil-works/pi/blob/v1.0.4/packages/coding-agent/docs/codemode.md#call-tools)。

#### 新增

- 为 `--tools` 和 `--exclude-tools` 增加 `*` 模式，例如 `--tools read,codemode,'mcp__radius__*'`
- 增加 `--no-mcp`，为单次运行禁用内置的 MCP 支持

#### 修复

- 修复围栏代码块中的多行字符串和注释在第一行之后丢失语法高亮颜色的问题（[#10143](https://github.com/earendil-works/pi/issues/10143)）
- 修复 codemode 脚本收不到来自 `read` 的图片的问题：`tools.read()` 现在对图片文件解析为图像块，由 `image()` 显示（[#10251](https://github.com/earendil-works/pi/issues/10251)）
- 修复在具有 OpenID Connect 客户端注册的服务器（例如 `mcp.modem.dev`）上 MCP OAuth 登录以 `invalid_redirect_uri` 失败的问题：pi 现在注册为原生客户端（[#10493](https://github.com/earendil-works/pi/issues/10493)）
- 修复 `--tools` 会移除 MCP 工具，导致 `pi --tools codemode` 没有任何 MCP 服务器的问题。`--tools` 现在保留 MCP 工具，除非某个条目以 `mcp__` 开头
- 修复 MCP 会话关闭时服务器仍在连接就返回，使其传输保持打开直到服务器应答或超时的问题（[#10249](https://github.com/earendil-works/pi/issues/10249)）
- 修复系统提示规则和 skill 提示会点名被 `prepareLoadout` 隐藏的工具的问题。隐藏的工具不再出现在规则中；文件读取器被隐藏时，skill 提示不点名任何工具；`codemode` 在其声明旁显示每个工具的 prompt 准则；`ToolLoadout` 增加 `getPromptGuidelines()`（[#10343](https://github.com/earendil-works/pi/issues/10343)）
- 修复 HTTP/2 连接停滞之后以「The pending stream has been canceled」失败的 Bedrock 请求不会自动重试的问题（[#10379](https://github.com/earendil-works/pi/issues/10379)）
- 修复修补内置对象（例如 `Array.prototype.toJSON = ...`）的 codemode 脚本使 pi 崩溃并让工具调用悬置的问题。现在会在脚本运行前冻结内置对象，因此这类修补不生效（[#10444](https://github.com/earendil-works/pi/issues/10444)）
