---
title: "Codex 文档：规则"
linkTitle: "命令规则"
date: 2026-12-04
originalTitle: "Rules"
sourceUrl: "https://learn.chatgpt.com/docs/agent-configuration/rules"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [安全, 扩展机制]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Rules 用来控制 Codex 可以在沙箱之外运行哪些命令，页面标注该功能为实验性且可能变化。在配置层的 `rules/` 目录下创建 `.rules` 文件（如 `~/.codex/rules/default.rules`），用 `prefix_rule()` 定义 `pattern`、`decision`（`allow`、`prompt`、`forbidden`）、`justification` 以及 `match`、`not_match` 内联测试；多条规则匹配时取最严格的决定（`forbidden` > `prompt` > `allow`）。对 `bash -lc` 等 shell 包装命令，仅由普通词和 `&&`、`||`、`;`、`|` 组成时会用 tree-sitter 拆成单条命令分别判定，含重定向、替换、环境变量等时整体按一条调用处理。可用 `codex execpolicy check` 测试，规则文件使用 Starlark 语法。

**保留理由**：命令级白名单与拦截规则的格式、决策优先级和 shell 包装命令处理方式的完整官方参考。

---

规则（Rules）

用规则控制 Codex 可以在沙箱之外运行哪些命令。

Rules 是实验性的，可能发生变化。

## 创建规则文件

对于 Work Cloud 的「Local computer access」，在 Agent Security 中用 `rules` TOML 字段配置受支持的受管命令规则。这些规则适用于本地执行器；Work cloud 容器使用现有的 Work Cloud 策略。

这些本地 `.rules` 指令适用于 Codex；不要假定 Work Cloud 的「Local computer access」会读取本地规则文件。受管 Work 的要求见[受管配置](https://learn.chatgpt.com/docs/enterprise/managed-configuration)和[配置参考](https://learn.chatgpt.com/docs/config-file/config-reference)。

1. 在某个生效配置层旁边的 `rules/` 文件夹下创建一个 `.rules` 文件（例如 `~/.codex/rules/default.rules`）。
2. 添加一条规则。这个例子在允许 `gh pr view` 于沙箱之外运行之前先弹出提示。

```python snippet=configuration reason="Starlark policy configuration interpreted by Codex"
   # Prompt before running commands with the prefix `gh pr view` outside the sandbox.
   prefix_rule(
       # The prefix to match.
       pattern = ["gh", "pr", "view"],

       # The action to take when Codex requests to run a matching command.
       decision = "prompt",

       # Optional rationale for why this rule exists.
       justification = "Viewing PRs is allowed with approval",

       # `match` and `not_match` are optional "inline unit tests" where you can
       # provide examples of commands that should (or should not) match this rule.
       match = [
           "gh pr view 7888",
           "gh pr view --repo openai/codex",
           "gh pr view 7888 --json title,body,comments",
       ],
       not_match = [
           # Does not match because the `pattern` must be an exact prefix.
           "gh pr --repo openai/codex view 7888",
       ],
   )
```

3. 重启 Codex。

Codex 在启动时扫描每个生效配置层下的 `rules/`，包括 [Team Config](https://learn.chatgpt.com/docs/enterprise/admin-setup#step-4-standardize-local-configuration-with-team-config) 位置和 `~/.codex/rules/` 的用户层。`<repo>/.codex/rules/` 下的项目本地规则只在项目的 `.codex/` 层被信任时才加载。

当你在 TUI 中把某条命令加入允许列表时，Codex 会写入用户层的 `~/.codex/rules/default.rules`，以便之后的运行跳过提示。

当智能审批（Smart approvals）开启时（这是默认设置），Codex 可能在校验升级请求期间为你提议一条 `prefix_rule`。在接受之前请仔细审阅建议的前缀。

管理员也可以从 [`requirements.toml`](https://learn.chatgpt.com/docs/enterprise/managed-configuration#admin-enforced-requirements-requirementstoml) 强制执行限制性的 `prefix_rule` 条目。

## 理解规则字段

`prefix_rule()` 支持这些字段：

- `pattern` **（必填）**：一个非空列表，定义要匹配的命令前缀。每个元素是以下之一：
  - 一个字面字符串（例如 `"pr"`）。
  - 字面量的并集（例如 `["view", "list"]`），用于在该参数位置匹配若干备选。
- `decision` **（默认 `"allow"`）**：规则匹配时要采取的动作。当多于一条规则匹配时，Codex 采用最严格的决定（`forbidden` > `prompt` > `allow`）。
  - `allow`：在沙箱之外运行该命令，不弹出提示。
  - `prompt`：每次匹配的调用之前弹出提示。
  - `forbidden`：不经提示直接阻止该请求。
- `justification` **（可选）**：该规则的一段非空、人类可读的理由。Codex 可能在批准提示或拒绝消息中展示它。使用 `forbidden` 时，适当时在理由中给出推荐的替代做法（例如 `"Use \`rg\` instead of \`grep\`."`）。
- `match` 和 `not_match` **（默认 `[]`）**：Codex 在加载你的规则时校验的示例。用它们可以在规则生效之前发现错误。

当 Codex 考虑要运行某条命令时，它会把命令的参数列表与 `pattern` 比较。内部上，Codex 把命令当作参数列表（类似 `execvp(3)` 接收的内容）。

## Shell 包装与复合命令

有些工具把若干 shell 命令包装成一次调用，例如：

```text
["bash", "-lc", "git add . && rm -rf /"]
```

因为这类命令可能在一个字符串里隐藏多个动作，Codex 对 `bash -lc`、`bash -c` 及其 `zsh` / `sh` 等价形式做特殊处理。

### Codex 何时可以安全地拆分脚本

如果 shell 脚本是一条线性命令链，只由以下内容构成：

- 普通词（无变量展开，无 `VAR=...`、`$FOO`、`*` 等）
- 由安全运算符（`&&`、`||`、`;` 或 `|`）连接

那么 Codex 会解析它（使用 tree-sitter），在应用你的规则之前把它拆成单条命令。

上面的脚本会被当作两条独立的命令：

- `["git", "add", "."]`
- `["rm", "-rf", "/"]`

随后 Codex 用你的规则逐条评估每个命令，最严格的结果胜出。

即使你允许 `pattern=["git", "add"]`，Codex 也不会自动允许 `git add . && rm -rf /`，因为它会单独评估 `rm -rf /`。

这防止危险命令被夹带在安全命令旁边混过去。

### Codex 何时不拆分脚本

如果脚本使用了更高级的 shell 特性，例如：

- 重定向（`>`、`>>`、`<`）
- 替换（`$(...)`、`...`）
- 环境变量（`FOO=bar`）
- 通配符模式（`*`、`?`）
- 控制流（`if`、`for`、带赋值的 `&&` 等）

那么 Codex 不会尝试解释或拆分它。

在这些情况下，整个调用被当作：

```text
["bash", "-lc", "<full script>"]
```

你的规则应用于这**单次**调用。

有了这种处理方式，在可以安全拆分时你能获得逐命令评估的安全性，在不能时则得到保守的行为。

## 测试规则文件

用 `codex execpolicy check` 测试你的规则如何应用到某条命令：

```shell
codex execpolicy check --pretty \
  --rules ~/.codex/rules/default.rules \
  -- gh pr view 7888 --json title,body,comments
```

该命令输出 JSON，显示最严格的决定和所有匹配的规则，包括匹配规则中的 `justification` 值。使用多个 `--rules` 标志可合并文件，加上 `--pretty` 可格式化输出。

## 理解规则语言

`.rules` 文件格式使用 `Starlark`（见[语言规范](https://github.com/bazelbuild/starlark/blob/master/spec.md)）。它的语法类似 Python，但被设计为运行安全：规则引擎可以无副作用地运行它（例如不触碰文件系统）。
