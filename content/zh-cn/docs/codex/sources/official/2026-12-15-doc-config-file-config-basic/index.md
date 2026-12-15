---
title: "Codex 文档：配置基础"
linkTitle: "配置基础"
date: 2026-12-15
originalTitle: "Config basics"
sourceUrl: "https://learn.chatgpt.com/docs/config-file/config-basic"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全, 模型, 扩展机制]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：本页说明 Codex 配置文件的读取位置与优先级：个人默认值在 ~/.codex/config.toml，项目可用 .codex/config.toml 覆盖，且出于安全只信任项目时才加载项目 .codex/ 层。配置优先级从高到低依次为 CLI 参数与 --config、项目配置、Profile 文件、用户配置、云托管 config.toml 默认值、系统配置（Unix 上为 /etc/codex/config.toml）和内置默认值；受管机器还可用 requirements.toml 强制约束。页面列出常用配置项，包括默认模型、审批策略、沙箱级别、命名权限配置文件、Windows 沙箱、网页搜索模式（cached/indexed/live/disabled）、推理强度、TUI 键位、命令环境变量和日志目录。最后介绍 [features] 特性开关表及在配置或 CLI 中启用、禁用功能的方法。

**保留理由**：提供 Codex 配置文件位置、配置优先级等基础规则，以及常用配置项和特性开关的默认值，是理解后续配置页和实际修改配置的入口。

---

配置基础

Codex 从多个位置读取配置详情。你的个人默认值位于 `~/.codex/config.toml`，你可以用 `.codex/config.toml` 文件添加项目覆盖。出于安全考虑，Codex 仅在你信任项目时才加载项目的 `.codex/` 层。

## Codex 配置文件

Codex 将用户级配置存储在 `~/.codex/config.toml`。要将设置限定到特定项目或子文件夹，请在仓库中添加 `.codex/config.toml` 文件。

要从 Codex IDE 扩展打开配置文件，请选择右上角的齿轮图标，然后选择 **Codex Settings > Open config.toml**。

CLI 和 IDE 扩展共享相同的配置层。你可以用它们来：

- 设置默认模型和提供商。
- 配置[审批策略和沙箱设置](https://learn.chatgpt.com/docs/agent-approvals-security#sandbox-and-approvals)。
- 配置 [MCP 服务器](https://learn.chatgpt.com/docs/extend/mcp)。

## 配置优先级

要求（Requirements）约束行为；配置值提供默认值。具有本地计算机访问权限的 Work Cloud 遵循这些要求：

- **跨策略：** 更高优先级的策略胜过较低优先级的策略，即使较低优先级的策略更具体。
- **同一策略内：** 特定操作系统环境覆盖优先于全操作系统环境覆盖，其次是 Global。
- **对于本地执行：** MDM 和旧版受管设备要求排在 Agent Security 之前。设备的系统要求文件排在 Agent Security 之后。
- **对于 Work Cloud：** Work Cloud 容器保留现有 Work Cloud 策略。对于具有本地访问权限的 Work 和 dots，启用托管策略时，受支持的 Global 策略管理共享云端编排器；适用的本地执行要求管理已连接的计算机。

有些要求具有特定字段的合并规则。有关策略范围和运行时限制，请参阅[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)；有关 Work 兼容性，请参阅[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

Codex 按以下顺序解析值（优先级从高到低）：

1. CLI 标志和 `--config` 覆盖
2. 项目配置文件：`.codex/config.toml`，从项目根目录到当前工作目录依次排序（最近的优先；仅限受信任项目）
3. 通过 `--profile profile-name` 选择的 [Profile](https://learn.chatgpt.com/docs/config-file/config-advanced#profiles) 文件（`~/.codex/profile-name.config.toml`）
4. 用户配置：`~/.codex/config.toml`
5. 云托管的 `config.toml` 默认值（在为已登录工作区提供时）
6. 系统配置（如果存在）：Unix 上为 `/etc/codex/config.toml`
7. 内置默认值

使用该优先级，在 `config.toml` 中设置共享默认值，并让 [Profile 文件](https://learn.chatgpt.com/docs/config-file/config-advanced#profiles)专注于有差异的值。

云托管配置和系统配置可以定义插件市场，并设置插件是否默认启用。这些与强制执行的 `requirements.toml` 策略相互独立。参见[配置插件市场和默认值](https://learn.chatgpt.com/docs/enterprise/managed-configuration#configure-plugin-marketplaces-and-defaults)。

如果你将项目标记为不受信任，Codex 会跳过项目范围的 `.codex/` 层，包括项目本地配置、钩子和规则。用户配置和系统配置仍会加载，包括用户/全局钩子和规则。

关于通过 `-c`/`--config` 进行一次性覆盖（包括 TOML 引号规则），请参阅[高级配置](https://learn.chatgpt.com/docs/config-file/config-advanced#one-off-overrides-from-the-cli)。

在受管机器上，你的组织还可以通过 `requirements.toml` 强制执行约束（例如，禁止 `approval_policy = "never"` 或 `sandbox_mode = "danger-full-access"`）。参见[托管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)和[管理员强制要求](https://learn.chatgpt.com/docs/enterprise/managed-configuration#admin-enforced-requirements-requirementstoml)。

## 常见配置选项

以下是人们最常更改的几个选项：

#### 默认模型

选择 Codex 在 CLI 和 IDE 中默认使用的模型。

```toml
model = "gpt-6.1-sol"
```

#### 审批提示

控制 Codex 在运行生成的命令之前何时暂停并询问。

```toml
approval_policy = "on-request"
```

有关 `on-request` 与 `never` 之间的行为差异，请参阅[无需审批提示运行](https://learn.chatgpt.com/docs/agent-approvals-security#run-without-approval-prompts)和[常见沙箱与审批组合](https://learn.chatgpt.com/docs/agent-approvals-security#common-sandbox-and-approval-combinations)。如果现有配置使用 `approval_policy = "untrusted"`，请参阅[从已停用的 `untrusted` 审批策略迁移](https://learn.chatgpt.com/docs/agent-approvals-security#migrate-from-the-retired-untrusted-approval-policy)。

#### 沙箱级别

调整 Codex 在执行命令时拥有的文件系统和网络访问权限。

```toml
sandbox_mode = "workspace-write"
```

有关各模式的行为（包括受保护的 `.git`、`.agents`、`.codex` 和 `.aws` 路径以及网络默认值），请参阅[沙箱与审批](https://learn.chatgpt.com/docs/agent-approvals-security#sandbox-and-approvals)、[可写根目录中的受保护路径](https://learn.chatgpt.com/docs/agent-approvals-security#protected-paths-in-writable-roots)和[网络访问](https://learn.chatgpt.com/docs/agent-approvals-security#network-access)。

#### 权限配置文件

Codex 还支持命名权限配置文件，用于可复用的文件系统和网络策略。内置配置文件有 `:read-only`、`:workspace` 和 `:danger-full-access`。自定义配置文件使用 `[permissions.<name>]` 表以及匹配的 `default_permissions` 值。参见[权限](https://learn.chatgpt.com/docs/permissions)。

#### Windows 沙箱模式

在 Windows 上，如果设备和策略支持，优先使用 MXC。设置旧版实现作为回退：

```toml
[windows]
sandbox = "elevated" # Legacy fallback

[features]
prefer_mxc = true
```

仅当无法使用提升权限的设置（elevated setup）且组织策略允许时，才使用 `unelevated`。有关兼容性限制和推出控制，请参阅 [Windows 沙箱指南](https://learn.chatgpt.com/docs/windows/windows-sandbox#enable-mxc)。

#### 网页搜索模式

Codex 默认对本地聊天启用网页搜索，并从网页搜索缓存提供结果。该缓存是由 OpenAI 维护的网页结果索引，因此缓存模式返回预索引结果，而不是获取实时页面。这降低了暴露于任意实时内容中的提示注入的风险。请将网页结果视为不受信任。如果你使用 `--yolo` 或其他[完全访问沙箱设置](https://learn.chatgpt.com/docs/agent-approvals-security#common-sandbox-and-approval-combinations)，网页搜索默认使用实时结果。使用 `web_search` 选择模式：

- `"cached"`（默认）从网页搜索缓存提供结果。
- `"indexed"` 仅在搜索索引为请求把关时允许外部网页访问。
- `"live"` 从网页获取最新数据（与 `--search` 相同）。
- `"disabled"` 关闭网页搜索工具。

```toml
web_search = "cached"  # default; serves results from the web search cache
# web_search = "indexed" # gate external web access through the search index
# web_search = "live"  # fetch the most recent data from the web (same as --search)
# web_search = "disabled"
```

#### 推理强度

在模型支持时调整模型应用的推理强度。

```toml
model_reasoning_effort = "medium"
```

#### 沟通风格

要省略内置的人格指令，请设置：

```toml
personality = "none"
```

这会从模型的内置指令中移除 `Personality` 部分。它不会更改显式的自定义基础指令。较旧的 `friendly` 和 `pragmatic` 值不再选择风格。Codex 不再提供 `/personality` 命令。

#### TUI 键位

在 `tui.keymap` 下自定义终端快捷键。选定的 composer 操作会回退到匹配的 `tui.keymap.global` 绑定；在受支持时，上下文特定的绑定优先。空列表会解除该操作的绑定。

```toml
[tui.keymap.global]
open_transcript = "ctrl-t"

[tui.keymap.composer]
submit = ["enter", "ctrl-m"]

[tui.keymap.chat]
interrupt_turn = "f12"
```

#### 命令环境

控制 Codex 向生成的命令转发哪些环境变量。使用键控过滤器仅保留你需要的变量：

```toml
[shell_environment_policy]
ignore_default_excludes = false

[shell_environment_policy.filters]
"PATH" = "include"
"HOME" = "include"
```

`ignore_default_excludes` 默认为 `true`，即跳过对名称包含 `KEY`、`SECRET` 或 `TOKEN` 的变量的自动过滤。当你希望进行该自动过滤时，将其设置为 `false`。有关排除规则、优先级和旧版配置，请参阅 [Shell 环境策略](https://learn.chatgpt.com/docs/config-file/config-advanced#shell-environment-policy)。

#### 日志目录

覆盖 Codex 写入本地日志文件的位置。显式设置 `log_dir` 也会在该目录中启用可选加入的纯文本 TUI 日志 `codex-tui.log`。

```toml
log_dir = "/absolute/path/to/codex-logs"
```

对于一次性运行，你也可以从 CLI 设置它：

```bash
codex -c log_dir=./.codex-log
```

## 特性标志

使用 `config.toml` 中的 `[features]` 表来切换可选和实验性能力。

### 常见特性标志

| 键 | 默认值 | 成熟度 | 描述 |
| -------------------- | :-----: | ---------- | ---------------------------------------------------------------------------------------- |
| `apps`               |  true   | 稳定     | 启用 app（连接器）集成                                                      |
| `goals`              |  true   | 稳定     | 启用持久化目标和自动继续                                        |
| `hooks`              |  true   | 稳定     | 启用来自 `hooks.json` 或内联 `[hooks]` 的生命周期钩子。参见[钩子](https://learn.chatgpt.com/docs/hooks)。 |
| `fast_mode`          |  true   | 稳定     | 启用 Fast 模式选择以及 `service_tier = "fast"` 路径                          |
| `memories`           |  false  | 稳定     | 启用[记忆](https://learn.chatgpt.com/docs/customization/memories)                                         |
| `multi_agent`        |  true   | 稳定     | 启用子智能体协作工具                                                      |
| `remote_plugin`      |  true   | 稳定     | 启用远程插件目录                                                         |
| `shell_snapshot`     |  true   | 稳定     | 为你的 shell 环境创建快照，以加速重复命令                            |
| `shell_tool`         |  true   | 稳定     | 启用命令执行工具                                                           |
| `unified_exec`       |  true   | 稳定     | 启用可恢复的命令执行；只有托管要求可以禁用它             |
| `web_search`         |  true   | 已弃用 | 旧版开关；优先使用顶层 `web_search` 设置                                 |
| `web_search_cached`  |  false  | 已弃用 | 旧版开关，未设置时映射到 `web_search = "cached"`                            |
| `web_search_request` |  false  | 已弃用 | 旧版开关，未设置时映射到 `web_search = "live"`                              |

此表列出常见的面向用户的标志，而非所有内部或开发中的功能。成熟度（Maturity）列使用 Experimental、Beta 和 Stable 等标签。关于如何解释这些标签，请参阅[功能成熟度](https://learn.chatgpt.com/docs/feature-maturity)。

省略特性键以保持其默认值。

有关生命周期钩子配置，请参阅[钩子](https://learn.chatgpt.com/docs/hooks)。

### 启用特性

- 在 `config.toml` 中，在 `[features]` 下添加 `feature_name = true`。
- 从 CLI 运行 `codex --enable feature_name`。
- 要启用多个特性，运行 `codex --enable feature_a --enable feature_b`。
- 要禁用某个特性，在 `config.toml` 中将该键设为 `false`。
