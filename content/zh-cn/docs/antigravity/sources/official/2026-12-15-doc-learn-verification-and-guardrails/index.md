---
title: "验证与护栏"
linkTitle: "验证与护栏"
date: 2026-12-15
originalTitle: "Verification and guardrails"
sourceUrl: "https://antigravity.google/docs/learn/verification-and-guardrails/"
altUrls: ["https://antigravity.google/docs/learn/verification-and-guardrails.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [安全, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：文档主张把验证作为提示的一部分，组合类型检查与 linter、单元测试、真实浏览器检查和独立 review 等验证层，并列出单元测试容易漏掉的失败模式及对应护栏。机器保护手段包括权限规则（Deny > Ask > Allow）、终端沙箱（出站网络默认阻断、仅 `read_url` 域名可放行，`~/.ssh` 和 `.env` 等敏感文件被阻止）、生命周期 hooks、计划审批和 diff review。各界面还提供具体能力：App 的 Request Review、Auto、Turbo 预设和内置浏览器护栏，CLI 从 `v1.5.7` 起在可用处默认 `auto` 并自动启用沙箱，浏览器检查需本地 Google Chrome `v144+`。文档还给出示例 Deny 规则和防止幻觉、削弱测试的习惯。

**保留理由**：汇总各界面与版本的具体护栏、沙箱网络和敏感文件限制、示例 Deny 规则，以及单元测试盲区与对应验证手段的对照。

---

验证与护栏

AI 模型可能写出看似合理、却在运行时崩溃、漏掉边界情况或调用无法识别 API 的代码。可靠的智能体工作流把**验证作为提示的一部分**，而不是事后补救。

* * *

## 构建分层验证循环

将快速的确定性检查与真实的运行时检查结合起来，让智能体在你打开 diff 之前就发现缺陷：

| 验证层 | 捕获什么 | Antigravity 中的示例 |
| --- | --- | --- |
| **类型检查与 linter** | 语法错误、错误导入和类型不匹配。 | 让智能体在编辑后运行 `tsc --noEmit`、`eslint` 或 `go vet`。 |
| **单元测试** | 逻辑回归以及损坏的数学或数据转换。 | 将纯逻辑与 UI 代码分离，使 `npm test` 或 `pytest` 在毫秒内完成。 |
| **真实浏览器检查** | 空白渲染、布局损坏、404 资源和控制台错误。 | 使用[浏览器使用（Browser use）](https://antigravity.google/docs/browser)或 [`/browser`](https://antigravity.google/docs/commands/browser) 点击浏览流程并检查截图。 |
| **独立审查** | 漏掉的边界情况、被弱化的断言和未请求的编辑。 | 在 [`/swarm`](https://antigravity.google/docs/swarm) 中将 worker 与 `@verifier` 配对，并在[审查更改（Review changes）](https://antigravity.google/docs/review-changes)或 `/diff` 中检查 diff。 |

### 单元测试漏掉的失败模式

| 失败模式 | 单元测试为何漏掉它 | Antigravity 护栏 |
| --- | --- | --- |
| **无法识别的 API 或过时标志** | mock 隐藏了真实的上游签名。 | 将提示词锚定在包清单或 [Google Developer Knowledge MCP 服务器](https://antigravity.google/docs/mcp#example-search-google-developer-docs)上。 |
| **空白画布、布局损坏或 404 资源** | 单元测试在没有真实 DOM 或 WebGL 渲染器的情况下运行。 | 运行[浏览器使用](https://antigravity.google/docs/browser)或 [`/browser`](https://antigravity.google/docs/commands/browser) 以验证控制台输出和截图。 |
| **被弱化或删除的断言** | 放宽检查后测试套件仍然通过。 | 先在 **Review** 或 `/diff` 中审查测试 diff，或在 [`/swarm`](https://antigravity.google/docs/swarm) 中运行跨模型的 `@verifier`。 |
| **不安全的 shell 命令或读取密钥** | 单元测试不执行主机边界。 | 结合[终端沙箱（Terminal sandbox）](https://antigravity.google/docs/sandbox)、`Deny` 规则和 `PreToolUse` [钩子（Hooks）](https://antigravity.google/docs/hooks)。 |

* * *

## 保护你机器的护栏

在授予智能体广泛自主权之前，设定清晰的执行和审查边界：

*   **权限（`Deny > Ask > Allow`）**：控制文件访问（`read_file`、`write_file`）、shell 命令（`command`）、Web URL（`read_url`、`execute_url`、`download_url`）和 MCP 工具（`mcp`）。冲突规则始终按优先级顺序评估：**Deny > Ask > Allow**。见[权限（Permissions）](https://antigravity.google/docs/permissions)。
*   **终端沙箱**：在操作系统层面隔离 shell 命令（Linux namespaces、macOS `sandbox-exec`，以及 Windows 11 24H2+ 上的 Windows 进程安全环境）。出站网络访问**默认被阻止**（仅 `read_url` 域名列入允许列表），并且 `~/.ssh` 和 `.env` 等敏感文件被阻止。见[终端沙箱](https://antigravity.google/docs/sandbox)。
*   **生命周期钩子**：位于 `.agents/hooks.json` 或 `~/.gemini/config/hooks.json` 的确定性 shell 脚本（`PreToolUse`、`PostToolUse`）。与提示指令不同，钩子每次都会运行，可以阻止不安全命令或自动运行 linter。见[钩子](https://antigravity.google/docs/hooks)。
*   **计划审批（[工件审阅（Artifact review）](https://antigravity.google/docs/artifact-review)）**：控制实现计划的 **Plan Review Policy**（**Always Ask** 与 **Always Proceed**）。调用 [`/plan`](https://antigravity.google/docs/plan) 始终会在代码编辑开始前暂停等待你的批准。
*   **Diff 审查（[审查更改](https://antigravity.google/docs/review-changes)）**：逐文件检查 Git diff，为智能体留下行内评论，暂存或丢弃文件，并在满意时提交。

### 各界面的护栏

### Antigravity App

*   **权限预设**：选择 **Request Review**、**Auto** 或 **Turbo**（`v2.39.0+`；更早版本有单独的 **Default** 行）。**Request Review** 在可用时于沙箱中运行命令，在外面则询问（如果沙箱不可用，则在每条命令前询问）。**Auto** 会自动检查安全的宿主命令（`v2.23.0+` macOS/Linux，`v2.26.0+` Windows，个人账户）。可在 **Settings** 中、按项目、或从消息框切换预设。
*   **内置浏览器护栏**：在个人 Google 账户（`v2.30.0+`）上，内置浏览器按端口隔离 `localhost`，并遮蔽登录或支付框架。文件上传（以及 `data:`/`blob:` 下载）需要一次性批准，而标准文件下载（`v2.31.0+`）除非被 **Browser Actuation Rules** 或 **Turbo** 允许，否则会按域名提示。商业和企业账户使用 `/browser` 配合本地 Chrome（`v144+`）。
*   **审查窗格**：从 **Overview** 打开 **Review**（Cmd + Option + O 或 Ctrl + Alt + O）。检查 **Uncommitted**、**Branch** 或 **Agent Edits** diff 并发送行内评论。

### Antigravity CLI

*   **执行模式**：按 Shift + Tab 在 `default`、`accept-edits`、`auto` 和 `plan` 之间循环。`auto` 自 `v1.5.7` 起在可用处为默认值，并会自动启用沙箱。在 `auto` 模式之外，使用 `agy --sandbox` 或 `"enableTerminalSandbox": true` 启用沙箱。
*   **浏览器检查**：对启用了远程调试的本地 Google Chrome（`v144+`）运行 [`/browser`](https://antigravity.google/docs/commands/browser)。
*   **交互式 diff 查看器**：运行 [`/diff`](https://antigravity.google/docs/cli/commands/diff) 检查 **All Changes**、**Per Turn** 和 **Commit Tree** 视图。在任意行按 c 为下一个提示附加反馈。

### `Deny` 规则示例

在[权限](https://antigravity.google/docs/permissions)中添加常驻 `Deny` 规则，无论预设如何都阻止破坏性命令并保护敏感路径：

```text
command(rm -rf)                    # Block destructive deletions
command(regex:curl .*)             # Block unvetted curl downloads
command(sudo)                      # Block sudo privileges
write_file(.git/)                  # Safeguard Git history
write_file(/home/user/.ssh)        # Safeguard SSH keys
```

* * *

## 在幻觉发布之前捕获它们

三个习惯可以消除大多数幻觉问题：

*   **将智能体锚定在主要来源上。** 指向真实的工作区文件、包清单（`package.json`、`pyproject.toml`），或 [Google Developer Knowledge MCP 服务器](https://antigravity.google/docs/mcp#example-search-google-developer-docs)，而不是依赖模型记忆。
*   **保持测试诚实。** 将测试 diff 与实现 diff 一起审查，使失败的断言从根因修复，绝不被删除或放宽。
*   **直接检查视觉输出。** 对于前端、画布或 3D 应用，单元测试通过并不能证明页面干净渲染。运行真实浏览器检查并检查截图。

注意被静默弱化的测试

在 **Review** 或 `/diff` 中审查 diff 时先检查测试文件。对于高风险变更，运行 [`/swarm`](https://antigravity.google/docs/swarm) 并将 `@verifier` 固定到不同的模型。第二个模型有助于确保现有断言保持完整。

```prompt
Run the unit tests, start the local dev server, and use /browser to verify the main flow loads with zero console errors and no horizontal overflow on desktop and mobile viewports.
```

* * *

## 后续步骤

[

Learn 中的下一节

选择界面

比较 Antigravity App、Antigravity CLI、IDE 扩展和 Python SDK，找到适合你工作流的方式。

](https://antigravity.google/docs/learn/choosing-a-surface/)[

安全

权限

跨文件、终端命令和 MCP 工具配置 Deny、Ask 和 Allow 规则。

](https://antigravity.google/docs/permissions/)[

验证

浏览器使用

让 Antigravity 打开你正在运行的 Web 应用、检查控制台日志并捕获截图。

](https://antigravity.google/docs/browser/)
