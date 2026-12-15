---
title: "Pi 1.9.0–1.9.1 版本说明"
linkTitle: "1.9.0–1.9.1 版本说明"
date: 2026-12-09
originalTitle: "v1.9.0, v1.9.1"
sourceUrl: "https://github.com/earendil-works/pi/releases/tag/v1.9.0"
altUrls: ["https://github.com/earendil-works/pi/releases/tag/v1.9.1", "https://pi.dev/changelog/releases/1.9.0", "https://pi.dev/changelog/releases/1.9.1"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [功能更新]
products: [pi]
updatedAt: "v1.9.1（2026-12-10）"
dateNote: "date 取 v1.9.0 的 GitHub Release 发布时间（UTC）；更新日期为本页最后一个版本的发布时间。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 取 Release v1.9.0 与 v1.9.1 的说明正文，按版本先后合为一篇，每个版本一节并注明各自的发布日期和地址；pi.dev/changelog 各版本页内容相同。保留原文章节标题、列表和链接。原文存为 original.md。已翻译。

**内容摘要**：Pi 1.9.0（2026-12-09）新增 Google AI Ultra 套餐登录（`/login google-ai-ultra`，可使用 Gemini 4 Hydrogen、Neon、Carbon 与 Gemini 3.5 Flash-Lite，计入该套餐月度额度）、codemode 脚本用 `api(...)` 查询命名空间和工具的紧凑 TypeScript 签名，以及 `/model` 和 `/scoped-models` 的模型标签与排序；`codemode` 工具说明长度约为原来的三分之一、各会话相同，`codemode.inlineBudget` 默认从 3000 改为 0，`pi.getAllTools()` 报告 `outputSchema`。1.9.0 还修复了 `searchTools` 按命名空间共享描述排序、MCP `direct` 工具参数名被提供商拒绝导致所有请求失败、仅用 `LLAMA_BASE_URL` 配置时 llama.cpp 模型列表为空、无效 `keybindings.json` 被静默忽略等问题。Pi 1.9.1（2026-12-10）推出 Radius 会员，系统提示新增随模型切换的 `model` 小节（没有它时 Qwen4 35B A3B 约一半 agent 回合跳过推理），Radius 默认模型改为 `deepseek-v4.1-flash` 并退役 `balanced` 虚拟模型。1.9.1 还修复 `/export`、`/share`、`--export` 的 token 与成本统计与 `/session` 不一致、长转录缩放重绘慢、`pi update` 在 Bun 全局安装上改掉 shebang、以及 stdio MCP 服务器退出后子进程残留和退出挂起等。

**保留理由**：给出 Google AI Ultra 登录、codemode 从工具说明内联声明转向 `api()` 查询与 `codemode` 系统提示区、以及模型标签排序的版本节点，并记录 1.9.1 起 Radius 会员与 `model` 系统提示小节进入 Pi。

---

### v1.9.0（2026-12-09）

来源：https://github.com/earendil-works/pi/releases/tag/v1.9.0

#### 新功能

- **Google AI Ultra 套餐登录**：`/login google-ai-ultra` 在套餐的月度额度内提供 Gemini 4 Hydrogen、Neon、Carbon 和 Gemini 3.5 Flash-Lite。见 [Google AI Ultra 套餐](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/subscriptions.md#google-ai-ultra-plan)。
- **Codemode `api()` 查询和更短的说明**：脚本用 `api()` 查询命名空间和工具，脚本可调用的工具（包括 MCP 服务器）列在系统提示的 `codemode` 区中。见[查找工具](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/codemode.md#find-tools)。
- **分级和带标签的模型**：`/model` 显示诸如 `preset`、`hf cache` 和 `draft for <preset>` 的标签，并将 llama.cpp 的已加载模型和预设列在缓存副本和草稿模型之上。见[管理模型](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/llama-cpp.md#manage-models)和[自定义提供方](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/custom-provider.md#supply-and-refresh-models)。

#### 新增

- 新增 Google AI Ultra 套餐登录：`/login google-ai-ultra` 在套餐的月度额度内提供 Gemini 4 Hydrogen、Neon、Carbon 和 Gemini 3.5 Flash-Lite。见 [subscriptions.md](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/subscriptions.md#google-ai-ultra-plan)（[#12614](https://github.com/earendil-works/pi/pull/12614)）
- `pi.getAllTools()` 报告每个工具的 `outputSchema`
- Codemode 脚本可以调用 `api(...)`：命名空间的签名（大时为其工具的索引）、任意拼写的按名称工具（`github`、`mcp__github__get_me`、`github.get_me`），或搜索（`{ query, namespace? }`），以紧凑 TypeScript 形式
- `/model` 和 `/scoped-models` 显示模型的 `label` 并在搜索中匹配它，在相似匹配中按模型的 `rank` 给搜索匹配排序；`--list-models` 在提供方内按 rank 排序，模糊 `--model` 模式优先选择最低 rank。扩展提供方可以设置这两个字段。见 [custom-provider.md](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/custom-provider.md#supply-and-refresh-models)（[#12926](https://github.com/earendil-works/pi/pull/12926)）

#### 变更

- `codemode` 说明长度约为原来的三分之一，在每个会话中相同，并告诉模型在首次使用前用 `api()` 查询 API。脚本可调用的工具移到系统提示的 `codemode` 区，该区点名它们并逐行列出它们的命名空间，包括 deferred 工具的命名空间；已连接的 MCP 服务器在那里连同其摘要列出，而不是在 `mcp_servers` 中。`codemode.inlineBudget` 默认为 0（原为 3000）；`"mode": "only"` 对模型隐藏的工具仍连同其声明和准则列出。见[查找工具](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/codemode.md#find-tools)
- 当 `codemode.mode` 为 `on` 时，只有解析为值的已声明工具在其说明末尾写脚本调用解析成什么；解析为其文本的工具（`edit`、`write`、`grep`……）不再说「解析为字符串」（每个工具约 13 个 token）
- 以另一种大小写或标点写出工具名的 codemode 脚本（`tools.Bash`、`tools.MCP__Docs__search`）会调用它命名的那个工具，并像精确名称一样等待其 MCP 服务器，而不是以「Did you mean」失败
- `/model` 和 `/llama` 给 llama.cpp 模型贴上 `preset`、`models-dir` 或 `hf cache` 标签，先列出已加载模型，然后是预设和 `--models-dir` 模型、其他下载、预设加载的下载（`same repo as <preset>`）及其草稿模型（`draft for <preset>`）。以前，`/model` 按路由器顺序列出，`/llama` 先按已加载模型排序再按 ID 排序；模糊 `--model qwen3.8` 可能选到预设的草稿模型。见 [llama-cpp.md](https://github.com/earendil-works/pi/blob/v1.9.0/packages/coding-agent/docs/llama-cpp.md#manage-models)（[#12926](https://github.com/earendil-works/pi/pull/12926)）

#### 修复

- 修复了 codemode 的 `searchTools(query, { namespace })` 按命名空间自己的描述和指令排序的问题，这些内容被其中每个工具共享，因此命名空间中的一个词会匹配它的所有工具
- 修复了当具有 `direct` 暴露方式的 MCP 工具有提供商拒绝的参数名（`$vectorSearch`）时每个请求都失败的问题；此类工具改为从 codemode 到达，`/mcp` 问题会说明这一点
- 修复了当服务器仅通过 `LLAMA_BASE_URL`（和 `LLAMA_API_KEY`）配置时 llama.cpp 模型列表保持为空的问题：启动时和 `/login` 后的目录刷新只读取存储的 `/login` 凭据，因此模型只在 `/llama` 后出现，重启后又消失（[#12096](https://github.com/earendil-works/pi/issues/12096)）
- 修复了导出的 `ProviderModelConfig` 类型缺少 `samplingParamsByThinkingLevel` 和分类器模型的 `compat` 的问题，`pi.registerProvider()` 已经应用了它们；扩展和提供方运行时现在共享一个定义
- 修复了无效的 `keybindings.json`（例如尾随逗号）被静默忽略的问题；交互模式现在在启动时和 `/reload` 后警告，并回退到默认键位（[#12735](https://github.com/earendil-works/pi/issues/12735)）
- 修复了 `pi update` 为带有 `autoload: false` 的项目包条目安装单独的项目副本的问题，该条目只过滤全局包，以及更新检查为该未使用副本报告更新（[#12714](https://github.com/earendil-works/pi/issues/12714)）
- 修复了 stdio MCP 服务器的包装器或辅助进程在服务器自行退出后继续存活的问题
- 修复了 MCP OAuth 回调服务器对不是 URL 的请求目标抛出异常的问题；它现在回答 400

### v1.9.1（2026-12-10）

来源：https://github.com/earendil-works/pi/releases/tag/v1.9.1

#### 新功能

- 推出 Radius 会员。Radius 扩展 Pi，从推理开始。在[这里](https://earendil.com/posts/radius/)阅读更多。

#### 变更

- 系统提示现在在 `model` 区中点名它发往的模型，该区跟随模型切换。没有它时，Qwen4 35B A3B 在约一半的 agent 回合中跳过推理。
- Radius 现在默认使用 `deepseek-v4.1-flash`；`balanced` 虚拟模型已退役。

#### 修复

- 修复了导出的会话头（`/export`、`/share`、`--export`）计数的 token 和成本用量与 `/session` 不一致的问题：工具结果、缓存预热、压缩和分支摘要都计入，而不仅是助手回复（[#12762](https://github.com/earendil-works/pi/issues/12762)，[@acmerfight](https://github.com/acmerfight) 的 [#12763](https://github.com/earendil-works/pi/pull/12763)）
- 修复了长转录在调整大小和重绘时缓慢的问题，其中带框线（制表符、块元素）和其他非 ASCII 文本（如拉丁字母、箭头和 CJK）的宽度测量在每一行都回退到 `Intl.Segmenter`（[#12869](https://github.com/earendil-works/pi/issues/12869)，[@muyiyr](https://github.com/muyiyr) 的 [#12883](https://github.com/earendil-works/pi/pull/12883)）
- 修复了在 Bun 全局安装上 `pi update` 把编辑为在 Bun 上运行 pi（`#!/usr/bin/env bun`）的启动器重置回 Node 的问题；更新现在保留 Bun shebang
- 修复了当 stdio 服务器的启动器退出并留下一个进程持有其输出打开时，pi 在退出、`/reload` 或禁用 MCP 服务器时挂起的问题；关闭现在在约 2.5 秒后放弃（[#12749](https://github.com/earendil-works/pi/issues/12749)）
- 修复了通过包装器（`cmd /c x.bat`、`npx`）启动的 MCP 服务器及其启动的进程在 Windows 上 pi 未关闭它们就退出时（例如崩溃后或关闭期间重复 SIGTERM 后）继续运行的问题（[#12749](https://github.com/earendil-works/pi/issues/12749)）
