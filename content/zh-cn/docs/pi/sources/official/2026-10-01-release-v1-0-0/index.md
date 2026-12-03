---
title: "Pi 1.0.0 版本说明"
linkTitle: "1.0.0 版本说明"
date: 2026-10-01
originalTitle: "v1.0.0"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.0.0"
altUrls: ["https://pi.dev/changelog/releases/1.0.0"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-01
tags: [功能更新]
products: [pi]
dateNote: "date 取 GitHub Release 的发布时间（UTC）。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.0.0 的说明正文；pi.dev/changelog 同版本页内容相同。原文存为 original.md。已翻译。

**内容摘要**：v1.0.0 的新功能包括默认全屏 TUI（`tuiMode` 设为 `"regular"` 可恢复普通滚动）、更精简的 Codemode、Codemode 中的图像生成 `models.generateImages()`、`/login` 里的 Radius 登录、Anthropic 的 copy code 登录方式、MCP OAuth 加固（`oauth.authServerMetadataUrl`、RFC 9207 `iss` 检查、按服务器保存凭据、保留已授权 scope），以及 `quietStartup: "header"`。Codemode 在默认工具下一次 GPT-5.6 请求的提示词从约 5,300 降到 3,300 tokens，说明约少 40%；出错信息会提示如何恢复，用 `typeof tools.name` 探测工具的脚本需改用 `"name" in tools`。另有若干 MCP OAuth、`--provider` 缺 `--model` 等修复。

**保留理由**：1.0 版本在发布公告之外的具体变更清单，含 Codemode 提示词缩减的实测数字和不兼容之处。

---

### 新功能

- **默认全屏** —— TUI 现在以全屏运行。把 `tuiMode` 设为 `"regular"` 可保留终端的正常回滚缓冲。见[终端与显示](https://github.com/earendil-works/pi/blob/v1.0.0/packages/coding-agent/docs/settings.md#terminal-and-display)。
- **更精简的 codemode** —— 提示词 token 约减少 40%，错误信息会告诉模型如何恢复。见 [Codemode](https://github.com/earendil-works/pi/blob/v1.0.0/packages/coding-agent/docs/codemode.md)。
- **codemode 中的图像生成** —— 脚本用会话的凭据调用 `models.generateImages()`。见[生成图像](https://github.com/earendil-works/pi/blob/v1.0.0/packages/coding-agent/docs/codemode.md#generate-images)和[使用图像模型](https://github.com/earendil-works/pi/blob/v1.0.0/packages/coding-agent/docs/models.md#use-image-models)。
- **`/login` 中的 Radius** —— 用 Radius 登录并一步配置其 MCP 服务器。见 [Radius](https://github.com/earendil-works/pi/blob/v1.0.0/packages/coding-agent/docs/providers.md#radius)。
- **Anthropic 复制代码（copy code）登录** —— 浏览器在另一台机器上运行时也能登录。见[交互式认证](https://github.com/earendil-works/pi/blob/v1.0.0/packages/coding-agent/docs/providers.md#authenticate-interactively)。
- **MCP OAuth 加固** —— `oauth.authServerMetadataUrl`、RFC 9207 `iss` 检查、按服务器保存凭据，以及保留已授权 scope 的 step-up 登录。见[使用 OAuth 认证](https://github.com/earendil-works/pi/blob/v1.0.0/packages/coding-agent/docs/mcp.md#authenticate-with-oauth)。
- **仅标题行的安静启动** —— `quietStartup: "header"` 保留版本和按键提示，隐藏其余内容。见[终端与显示](https://github.com/earendil-works/pi/blob/v1.0.0/packages/coding-agent/docs/settings.md#terminal-and-display)。

### 新增

- 为声明了错误的 OAuth 授权服务器或没有声明授权服务器的 MCP 服务器新增 `oauth.authServerMetadataUrl` 设置。Pi 使用配置的元数据文档，而不是自动发现（[#10172](https://github.com/earendil-works/pi/issues/10172)）。
- 新增 `quietStartup: "header"`，保留带版本和按键提示的启动标题，但隐藏模型范围行和已加载资源列表。
- 为 codemode 脚本新增 `models.generateImages()`。它用会话的凭据运行图像模型，例如 OpenRouter 的模型，返回 base64 图像块，由 `image()` 附加到结果上；用量像 `models.classify()` 一样计入会话费用。扩展可以调用 `ctx.modelRegistry.generateImages()`。见[使用图像模型](https://github.com/earendil-works/pi/blob/v1.0.0/packages/coding-agent/docs/models.md#use-image-models)。
- 为 Anthropic 的 `/login` 新增复制代码（copy code）登录方式，适用于浏览器在另一台机器上运行的无头环境（[#10194](https://github.com/earendil-works/pi/pull/10194)，由 [@lucasmeijer](https://github.com/lucasmeijer) 提交）。

### 变更

- 默认 TUI 模式改为全屏。把 `tuiMode` 设为 `"regular"` 或传入 `--tui-mode regular` 可保留终端的正常回滚缓冲。
- `/login` 现在在顶层提供「使用 Radius 登录」作为最后一项，并显示其状态。登录 Radius 后，`/login` 会提议在全局 `mcp.json` 中用 `"auth": { "provider": "radius" }` 配置 Radius MCP 服务器并重新加载。取消登录会回到启动该登录的菜单。
- 提供商文档页更名为 [Providers](https://github.com/earendil-works/pi/blob/v1.0.0/packages/coding-agent/docs/providers.md)，其中的「云提供商」部分现在叫「提供商特定配置」，并首先记录 Radius。
- MCP OAuth 凭据现在按服务器名称和 URL 存储，因此 URL 相同的 MCP 服务器可以用不同账户登录。原先只按 URL 存储的凭据会迁移到第一个使用它们的服务器（[#10252](https://github.com/earendil-works/pi/issues/10252)）。
- Codemode 消耗的提示词 token 少得多：在默认工具且 codemode 启用时，一次 GPT-5.6 请求从约 5,300 tokens 缩减到 3,300 tokens。`codemode` 描述每行一条列出脚本全局变量，并指向新的 [Codemode](https://github.com/earendil-works/pi/blob/v1.0.0/packages/coding-agent/docs/codemode.md) 参考文档了解 `models` API，模型需要时会去读。声明的工具用一行说明脚本如何调用它们、调用解析为什么，而不是重复完整声明；系统提示中的 codemode 指导和 MCP 服务器部分也更短。
- Codemode 错误现在会说明如何恢复：读取不存在的工具或 `models` 成员时会列出相近的名称（`tools.Bash` 会提示 `tools.bash`），`models.classify()` 和 `models.generateImages()` 会按预期形状拒绝格式错误的参数，未知模型会指向 `models.getAvailableOfType()`，过大的 `store()` 值会解释 store 的用途，生成图像却没有展示的脚本会得到一条提示。用 `typeof tools.name` 探测工具的脚本必须改用 `"name" in tools`。
- `/login` 和 `/logout` 现在把没有凭据的提供商标为「未配置」而不是「未设置」。
- OAuth 浏览器页面现在显示彩色的 Pi 标志。

### 修复

- 修复 MCP OAuth 登录接受 `iss` 参数指向另一个授权服务器的授权响应的问题；授权码现在会在交换之前被拒绝（RFC 9207）。
- 修复当令牌响应包含 `"scope": ""` 时 MCP OAuth 登录以 `Invalid scope` 失败的问题，以及其他空值或 `null` 的可选 OAuth 字段引起的类似失败（[#10266](https://github.com/earendil-works/pi/issues/10266)）。
- 修复 `/mcp login` 打印的登录 URL 换行时无法点击的问题（[#10186](https://github.com/earendil-works/pi/issues/10186)）。
- 修复 `--provider` 缺少 `--model` 时被静默忽略、转而运行另一个提供商的默认模型的问题；现在会报错（[#10236](https://github.com/earendil-works/pi/issues/10236)）。
- 修复请求更多 scope（`insufficient_scope`）的 MCP 服务器反复请求登录的问题。新的登录只请求缺少的 scope，导致新令牌失去前一个令牌的访问权限；现在会保留已授权的 scope。
- 修复转录中的用户消息为每一渲染行保留两份全宽副本的问题；现在只保留一份，输出相同。
- 修复 `/login` 和 `/logout` 把包括 Radius 在内的所有 OAuth 登录都标为订阅的问题；只有由订阅支持的提供商显示「订阅」，其他 OAuth 登录显示「账户」。
- 修复启动标题的 logo 在 Apple Terminal 中渲染出缝隙的问题；现在显示带版本的彩色「Pi」。
- 修复 `tool_search` 加载的延迟 MCP 工具在恢复会话和 `/reload` 时被丢弃的问题，即使其服务器在下一次提示前已经重连，因为会话在 MCP 服务器重连之前就恢复了工具。
- 修复系统主题让 Catppuccin Frappe 等柔和配色变得鲜艳得多的问题；调色板颜色现在保留其色度（[#10255](https://github.com/earendil-works/pi/issues/10255)，[#10293](https://github.com/earendil-works/pi/pull/10293)，由 [@dgtlntv](https://github.com/dgtlntv) 提交）。
- 修复输入以空白开头时斜杠命令自动补全不触发的问题（[#10218](https://github.com/earendil-works/pi/pull/10218)，由 [@haoqixu](https://github.com/haoqixu) 提交）。
- 修复全屏模式下带样式的 token 在高亮边界结束时颜色溢出到鼠标选区和搜索高亮之外的问题（[#10169](https://github.com/earendil-works/pi/issues/10169)）。
- 修复转录中每条已渲染消息保留的内存；一条很长的助手消息现在约占之前堆内存的五分之一。
