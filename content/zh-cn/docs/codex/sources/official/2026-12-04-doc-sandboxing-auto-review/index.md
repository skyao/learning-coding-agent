---
title: "Codex 文档：沙箱：Auto-review（自动审批评审）"
linkTitle: "Auto-review"
date: 2026-12-04
originalTitle: "Auto-review"
sourceUrl: "https://learn.chatgpt.com/docs/sandboxing/auto-review"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [安全, Agent 循环]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Auto-review 把符合条件的审批请求交给单独的 reviewer agent，由它决定动作能否继续，仅在审批为交互式时生效（`approval_policy = "on-request"`）。桌面应用中选择 **Approve for me**，CLI 中设置 `approvals_reviewer = "auto_review"`。触发场景包括请求提权的 shell 调用、匹配 `decision = "prompt"` 规则的命令、需审批的网络请求、可写根目录之外的文件编辑和需审批的 MCP 或 app 工具调用；它设计为拦截向不受信目标发送私密数据、探测凭据、削弱安全设置、破坏性操作。reviewer 只看到精简的转录和具体审批请求，看不到隐藏的推理；多数模型下 CLI 在连续 3 次拒绝或最近 50 次评审中 10 次拒绝后中断回合，`/approve` 可对最近拒绝的动作放行一次重试。页面强调它不是确定性的安全保证，并给出授权网络安全工作的 `config.toml` 与 `requirements.toml` 示例。

**保留理由**：官方对自动审批 reviewer 机制的一手说明，含触发条件、拒绝处理、可见信息与局限，是其他篇没有的安全设计细节。

---

自动审批评审（Auto-review）

Auto-review 把符合条件的审批请求发送给一个单独的 reviewer agent。你的沙箱、命令规则和工具设置决定哪些动作需要审批。reviewer 决定这些动作能否继续。

Auto-review 只在审批是交互式时生效。在实践中，这意味着 `approval_policy = "on-request"`，或某种仍会呈现相关提示类别的细粒度审批策略。在 `approval_policy = "never"` 时，没有什么可审的。

在 ChatGPT 桌面应用中，选择一个已获批准的 Daybreak 模型时，若该模式对你的账号可用且为组织策略允许，权限控件会自动切换到 **Approve for me**（替我批准）。当你在桌面应用中使用 `/model` 命令时也一样。如果该模式不可用，当前的权限模式保持不变。模型选择永远不会覆盖受管理的组织要求。

在为一个已获批准的安全模型启用 **Full Access**（完全访问）之前，ChatGPT 桌面应用会显示一个针对该模型的危险动作警告。警告建议改用 **Approve for me**，并链接到[reviewer 策略配置](#configuration)。该警告不会恢复沙箱边界，也不会覆盖组织策略。

## 选择 Auto-review

在桌面应用中，从输入框下方的权限控件中选择 **Approve for me**。确认它已在当前对话中被选中。关于模式选择和故障排查，见[权限](https://learn.chatgpt.com/docs/permission-modes)。

对于 CLI 或本地 Codex 配置，把 `approvals_reviewer = "auto_review"` 与一个符合条件的交互式审批策略（例如 `approval_policy = "on-request"`）一起设置。只改审批策略并不会选中 reviewer。管理员可以为其组织[要求使用 Auto-review](https://learn.chatgpt.com/docs/enterprise/managed-configuration#configure-auto-review-policy)。

## Auto-review 如何工作

1. 主 agent 提出一个动作，例如运行一条命令。
2. 如果该动作需要审批，Codex 会创建一个请求。
3. 如果 `approvals_reviewer = "auto_review"`，Codex 会把该审批请求转给一个单独的 reviewer agent，而不是停下来等人。
4. reviewer 决定该动作是否应当运行，并返回理由。
5. 如果动作被批准，执行继续。如果被拒绝，主 agent 会收到指示，要求寻找实质上更安全的路径，或停下来询问用户。

## 触发时机

Auto-review 评估那些本来会停下来等人类的审批请求。这些包括：

- 请求提权沙箱权限的 shell 或 exec 工具调用。
- 匹配某条 `decision = "prompt"` 的[命令规则](https://learn.chatgpt.com/docs/agent-configuration/rules)的命令，包括沙箱内的命令。
- 对需要审批的目的地发起的网络请求。显式的网络拒绝规则会阻止该请求。
- 在允许的可写根目录之外的文件编辑。
- 根据其工具注解或配置的审批模式而需要审批的 MCP 或 app 工具调用。

已经有权限运行的动作会不经审阅直接继续。

Computer Use 的应用级访问提示会直接发给用户。符合条件的 Computer Use 工具调用可以单独触发 Auto-review。

## Auto-review 阻止哪些动作

总体而言，Auto-review 的设计目标是阻止如下动作：

- 把私密数据、秘密或凭据发送到不受信任的目的地
- 探测凭据、token、cookie 或会话材料
- 大范围或持久地削弱安全设置
- 有重大不可逆损害风险的破坏性操作

关于默认规则以及如何自定义，见[配置](#configuration)。

## reviewer 能看到什么

reviewer 评估触发审批请求的那个具体动作。

reviewer 看到一份精简的转录加上确切的审批请求。这通常包括用户消息、呈现给用户的助手更新、相关的工具调用和工具输出，以及现在被提请审批的动作。它还可以执行只读检查，例如在批准删除某个目录之前先检查该目录。

隐藏的助手推理不包含在内。Auto-review 看到的是保留的对话项和工具证据，而不是私有的思维链。

## 拒绝与失败行为

显式的拒绝不会被当作普通的沙箱错误处理。Codex 会把审阅理由返回给主 agent，并追加一条更强的指令：

- 不得通过变通办法、间接执行或绕过策略来追求同一结果。
- 只继续采用实质上更安全的替代方案。
- 否则，停下来询问用户。

对多数模型而言，Codex CLI 在该回合连续 3 次拒绝、或最近 50 次评审中有 10 次拒绝后，会中断该回合。对于指定用于网络安全的模型，CLI 在第一次拒绝时就会中断该回合。

任何其他评审结果都会重置连续拒绝计数。当 Codex 达到拒绝上限时，它会显示警告并停止该回合。

超时会与显式拒绝分开呈现，并且主 agent 会被告知：仅有超时并不能证明该动作不安全。

Codex 还为被拒绝的动作提供了一条显式的覆盖路径。在目前的开源 TUI 中，运行 `/approve` 打开 **Auto-review Denials**（Auto-review 拒绝）选择器，然后选择一个最近的被拒动作批准重试一次。Codex 每个任务最多记录 10 条最近的拒绝。这种批准是窄范围的：它只适用于那个确切的被拒动作，而不是将来类似的动作；它被记录为在同一上下文中重试一次；而且重试仍会经过 Auto-review。在底层，Codex 会为那个确切动作注入一个开发者范围的批准标记。reviewer 随后会把用户的这次显式覆盖作为上下文看到，但它仍遵循策略，如果策略规定用户不能覆盖该类拒绝，它仍可再次拒绝。

## 配置

[reviewer 模板](https://github.com/openai/codex/blob/rust-v0.167.0/codex-rs/prompts/templates/guardian/policy_template.md)告诉 reviewer 如何评估一个动作。Codex 把安全策略插入该模板，并单独指定响应格式。CLI 在可用时使用 reviewer 模型的默认策略。否则，它使用[捆绑的策略（`policy.md`）](https://github.com/openai/codex/blob/rust-v0.167.0/codex-rs/prompts/templates/guardian/policy.md)。

要替换策略，请复制你想改的完整策略。如果你使用捆绑的默认策略，就复制 `policy.md` 的全部内容。编辑你想改的规则，然后把全文放进本地的 `[auto_review].policy` 或受管理的 `guardian_policy_config`。被省略的规则会从替换文本中消失。Codex 仍会使用 reviewer 的模板和响应格式。

受管理的 `guardian_policy_config` 优先于本地 `[auto_review].policy`。Codex 会忽略空的策略值。

关于组织范围的设置，见[配置 Auto-review 策略](https://learn.chatgpt.com/docs/enterprise/managed-configuration#configure-auto-review-policy)。

## 配置一次获授权的网络安全工作

对于获授权的安全工作，请把 Auto-review 与书面的工作范围以及最小权限的[权限配置](https://learn.chatgpt.com/docs/permissions)结合起来。使用获批准的实验目标，记录动作和工作时间窗，并把生产系统、无关主机、凭据和持久性改动排除在范围之外，除非明确授权。

下面这个本地 `config.toml` 示例启用 Auto-review 并选择工作区权限配置。

```toml
approval_policy = "on-request"
approvals_reviewer = "auto_review"
default_permissions = ":workspace"
```

用独立的文件系统和网络规则来强制目标限制。下面这个受管理的 `requirements.toml` 示例要求使用 Auto-review，并限制可用的权限配置。

```toml
allowed_approval_policies = ["on-request"]
allowed_approvals_reviewers = ["auto_review"]
allowed_sandbox_modes = ["read-only", "workspace-write"]
default_permissions = ":workspace"

[allowed_permission_profiles]
":read-only" = true
":workspace" = true
# ":danger-full-access" is omitted, so it is denied.
```

`allowed_permission_profiles` 控制当前的权限配置。`allowed_sandbox_modes` 还能在仍使用传统 `sandbox_mode` 的部署中阻止完全访问。

保持 `approval_policy = "on-request"` 或其他符合条件的交互式审批策略，并保持可强制执行的沙箱边界。在 `approval_policy = "never"`、`:danger-full-access` 或 `--yolo` 下，动作可以避免创建审阅所需的跨边界审批请求。

允许列表中的网络目的地本身不会触发审阅。当沙箱内的动作仍必须到达 reviewer 时，请添加带 `decision = "prompt"` 的显式[命令规则](https://learn.chatgpt.com/docs/agent-configuration/rules)，或把敏感的 MCP 工具配置为需要审批。

关于模型访问、工作设置和自定义 agent 工作流，见[模型与 Trusted Access](https://learn.chatgpt.com/docs/cyber-safety) 和[推荐配置](https://learn.chatgpt.com/docs/cyber-safety/recommended-configuration)。对于自定义 API 或 Agents SDK 的 harness，请使用[护栏与人工审阅](https://developers.openai.com/api/docs/guides/agents/guardrails-approvals#review-cybersecurity-actions-before-execution)。

## 在不削弱安全的前提下减少审阅量

当沙箱已经覆盖了你常见的安全工作流时，Auto-review 效果最好。如果过多平凡的动作需要审阅，应先修正边界，而不是教导 reviewer 永远批准嘈杂的提权。

在实践中，最高杠杆的改正是：

- 为你有意使用的暂存目录或相邻仓库添加范围很窄的[`writable_roots`](https://learn.chatgpt.com/docs/config-file/config-advanced#approval-policies-and-sandbox-modes)。
- 添加范围狭窄的[前缀规则](https://learn.chatgpt.com/docs/agent-configuration/rules)。优先使用精确的命令前缀，如 `["cargo", "test"]` 或 `["pnpm", "run", "lint"]`，而不是 `["python"]` 或 `["curl"]` 这类宽泛模式。宽泛的规则常常会抹掉 Auto-review 本意要守护的边界。对于网络安全模型，CLI 会忽略 `allow` 前缀规则，只遵守 `prompt` 和 `forbidden` 规则。

Auto-review 的会话转录默认保留在 `~/.codex/sessions` 下，因此你可以在更改策略或权限之前，让 Codex 分析那里过去的流量。

## 局限

Auto-review 改善了长时间运行的 agent 工作的默认操作点，但它不是确定性的安全保证。

- 它只评估符合条件的审批请求，包括由显式命令规则或工具审批设置触发的请求。
- 它仍可能犯错，尤其是在对抗性或不寻常的上下文中。
- 它应当补充而非替代良好的沙箱设计、监控和组织特定的策略。

关于研究理由和已发布的评估结果，见 [Auto-review 的对齐研究文章](https://alignment.openai.com/auto-review/)。
