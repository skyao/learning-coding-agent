---
title: "选择执行模式"
linkTitle: "CLI 执行模式"
date: 2026-12-14
originalTitle: "Choose an execution mode"
sourceUrl: "https://antigravity.google/docs/cli/modes/"
altUrls: ["https://antigravity.google/docs/cli/modes.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-14
tags: [产品形态, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：Antigravity CLI 通过执行模式控制会话中修改文件或执行命令前是否暂停询问，提供 `default`、`auto`、`accept-edits`、`plan` 四种模式。`auto` 在 macOS 和 Linux 需 `v1.3.5+`、Windows 需 `v1.4.4+`，依赖终端沙箱且不适用于企业账户，自 `v1.5.7` 起 `agy` 在 `auto` 可用时默认以 `auto` 启动。会话中可按 Shift+Tab 在 `default` > `accept-edits` > `auto` > `plan` 间循环切换，也可在 `/config` 或 `settings.json` 的 `agentMode`（文件位于 `~/.gemini/antigravity-cli/settings.json`）中持久设置，或用 `--mode` 临时覆盖。`/permissions` 规则及 `--dangerously-skip-permissions`、`strict` 等全局覆盖在所有模式下仍然优先。

**保留理由**：给出各模式的精确行为与版本门槛、`agentMode`/`--mode` 的配置语义与文件路径、循环切换顺序，以及 `--mode` 取代 `--permission-mode` 和旧命令移除等迁移注意事项。

---

选择执行模式

适用于：Antigravity CLI

控制 Antigravity CLI 在会话期间修改文件或执行命令前是否暂停询问。

## 开始之前

确保满足以下前置条件：

*   [安装 Antigravity CLI](https://antigravity.google/docs/install?tab=cli)。
*   有一个包含可编辑源代码的活动项目仓库。

## 可用的模式

每种执行模式在对话自主性与开发者监督之间做出不同的权衡。下表展示 Antigravity CLI 在每种模式下如何处理文件操作、命令执行和规划：

| 模式 | 行为 | 最适合 |
| --- | --- | --- |
| `default` | 在修改或创建文件前暂停以进行交互式差异审查，并在运行终端命令前询问。 | 标准开发、审查敏感代码更改以及谨慎重构。 |
| `auto` _（在可用处为默认）_ | 自动批准工作区文件编辑；读取工作区外的文件时不提示（`v1.5.14+`）；自动批准其他受版本控制仓库内工作区外的安全编辑，以及位于安全、非隐藏、非系统路径上的非替换性新增（其他工作区外写入仍会提示）；默认在沙箱中运行终端命令，并自动评估沙箱外的命令，使安全、可逆的命令无需提示即可运行。在 macOS 和 Linux 上 `v1.3.5+` 可用，在 Windows 上 `v1.4.4+` 可用；需要终端沙箱和个人账户。 | 安全编辑和命令不中断地继续进行，同时不可逆操作仍会提示确认的自主工作流。 |
| `accept-edits` | 自动批准工作区内的文件创建和编辑，但运行终端命令前仍会询问。 | 迭代可信代码但仍希望手动批准每条 shell 命令时。 |
| `plan` | 在前面加上 `/plan` 指令前缀，以便在编写代码前分析并列出步骤。 | 探索不熟悉的架构或设计复杂的多步骤功能。 |

注意

通过 `/permissions` 配置的显式 allow、ask 和 deny 规则，以及诸如 `--dangerously-skip-permissions`（`always-proceed`）或 `strict` 工具权限之类的全局覆盖，在所有执行模式中仍然优先。

## 在会话期间循环切换执行模式

你可以在不中断活动任务或不重启终端的情况下，在会话中途切换执行模式：

1.  在提示框内按 Shift + Tab，在活动序列中循环切换：`default` > `accept-edits` > `auto` > `plan` > `default`。在 `auto` 模式不可用的地方，循环会直接从 `accept-edits` 跳到 `plan`。
2.  查看右下角状态栏中的模式指示器（`accept-edits`、`auto` 或 `plan`）以及提示占位提示（例如 `Auto mode: edits & safe commands auto-approved (shift+tab to cycle)`），以确认当前活动的模式。

（译注：占位提示 `Auto mode: edits & safe commands auto-approved (shift+tab to cycle)` 意为「自动模式：编辑与安全命令已自动批准（按 shift+tab 循环切换）」。）

提示

当 Antigravity CLI 在 `default` 模式下因等待文件编辑确认而暂停时，你可以按 Shift + Tab 切换到 `accept-edits` 或 `auto` 模式，从而自动批准待处理的工作区文件修改，包括排队中的子智能体文件写入。

## 在 default 模式下审查修改

在 `default` 模式（`request-review`）下，Antigravity CLI 在将任何文件写入磁盘前暂停，并渲染行内、语法高亮的差异预览。自 `v1.5.7` 起，在你的账户和平台支持 `auto` 模式的地方，`agy` 以 `auto` 模式启动，否则以 `default` 模式启动。要在会话期间切换到 `default` 模式，按 Shift + Tab 直到状态栏中的模式指示消失，或在 `/config` 中将 **Agent Mode** 设置为 `default`。

以下示例展示一个待处理的文件编辑，包括差异以及接受或拒绝它的提示：

![默认模式文件编辑差异审查面板，显示行修改和操作选项](images/img-01-4d0402.png)

当 Antigravity CLI 询问 **接受此文件编辑？** 时，你可以执行以下任一操作：

*   按 1，或高亮 **是，接受此更改** 后按 Enter，将更改保存到磁盘。
*   按 2，或高亮 **否，拒绝此更改** 后按 Enter，保持现有文件不变。
*   要拒绝此编辑并告诉智能体要采取哪些不同做法，高亮 **否，拒绝此更改**，按 Tab，输入你的指令，然后按 Enter。
*   按 f 打开全屏、可滚动的差异审查，显示三行上下文和差异块分隔符。

待处理的文件编辑会保持打开状态，直到你接受或拒绝它。按 Esc 不会关闭它。

### 新文件创建预览

当 Antigravity CLI 创建新文件时，确认面板显示 **创建文件** 标题、文件路径（例如 `src/utils/formatter.py`）以及仅包含新增内容的差异预览，随后是以下提示：

```text
Allow creation of this file?
> 1. Yes, allow creation
  2. No, deny creation
```

（译注：代码块中的提示意为「允许创建此文件？1. 是，允许创建；2. 否，拒绝创建」。）

如果文件位于工作区之外，面板还会显示 `Reason: outside workspace`（译注：意为「原因：工作区之外」），并增加 **是，并始终允许非工作区访问** 作为第二选项。

以下示例显示新文件 `src/utils/formatter.py` 的 **创建文件** 面板：

![在 default 模式下创建新文件时显示的仅含新增内容的差异确认面板](images/img-02-b329fb.png)

与文件编辑一样，按 f 打开完整差异，或高亮 **否，拒绝创建** 并按 Tab 告诉智能体要采取哪些不同做法。按 Esc 会拒绝创建文件。

## 使用 accept-edits 模式自动批准编辑

当你想让 Antigravity CLI 在你的文件系统中更长、更不中断地工作，而不必每次文件修改都暂停时，选择 `accept-edits` 模式。

```bash
# Launch directly in accept-edits mode
agy --mode=accept-edits
```

在此模式下，工作区内所有标准的文件创建、编辑和替换都会自动运行。会话期间生成的子智能体也会继承 `accept-edits` 设置，防止后台文件写入排队等待手动批准。

当 `accept-edits` 模式处于活动状态时，右下角状态栏显示 `accept-edits`：

![在 accept-edits 模式下运行的 CLI，显示状态指示器和自动文件修改](images/img-03-ec63c5.png)

## 使用 auto 模式自动评估命令

`auto` 模式将 `accept-edits` 扩展到终端命令执行，使日常开发任务无需手动确认提示即可继续。

注意

当终端沙箱可用时，`auto` 模式在 macOS 和 Linux 上的 Antigravity CLI `v1.3.5+` 以及 Windows 上的 `v1.4.4+` 中可用。它目前不适用于商业或企业账户，包括 [Gemini Enterprise 中的 Antigravity](https://antigravity.google/docs/enterprise)。如果你的账户或平台不支持 `auto` 模式，`auto` 不会出现在 Shift + Tab 循环或 `/config` 中，而设置 `"agentMode": "auto"` 或传递 `--mode=auto` 会以 `default` 模式运行 CLI。

```bash
# Launch directly in auto mode
agy --mode=auto
```

当 `auto` 模式处于活动状态时：

*   **工作区文件编辑**：活动工作区内的文件创建和修改会自动批准，包括来自后台子智能体的待处理写入。
*   **工作区外文件访问（`v1.5.14+`）**：读取工作区外的文件无需提示即可允许。对于工作区外写入，`auto` 模式还会自动批准其他受版本控制仓库内的安全编辑，以及安全、非隐藏、非系统路径上的非替换性新增，而其他工作区外写入仍会请求批准（除非启用了 `allowNonWorkspaceAccess` 或有 `write_file` allow 规则匹配）。你的 `ask` 和 `deny` 权限规则、受保护的配置文件（如 `mcp_config.json`）、其他项目的对话，以及要求审查工作区外文件的组织策略仍然适用。
*   **默认在沙箱中执行**：终端命令默认在原生操作系统终端沙箱（macOS 上为 `sandbox-exec`，Linux 上为内核命名空间，Windows 上为进程安全环境）内运行。
*   **对沙箱外命令的自动安全评估**：任何需要在终端沙箱外运行的命令都会在执行前自动评估。安全、可逆的命令（例如工作区构建、测试、lint 和格式化命令）会自动运行而无需请求批准，而不可逆或高风险操作仍会暂停并请求你确认。

右下角状态栏显示 `auto`，提示输入框显示 `Auto mode: edits & safe commands auto-approved (shift+tab to cycle)`：

![在 auto 模式下运行的 CLI，显示 auto 状态栏指示器和提示占位符](images/img-04-e68ef4.png)

### 要求与限制

`auto` 模式需要[终端沙箱](https://antigravity.google/docs/sandbox)：

*   在 Windows 上，该沙箱需要 Windows 11 24H2 或更高版本，并安装 2026 年 8 月更新或更高版本。
*   从 `v1.4.4` 开始，如果沙箱在你的机器上不可用——例如在 Windows 10、较早的 Windows 11 版本，或阻止非特权用户命名空间的 Linux 主机和某些容器上——则不会提供 `auto` 模式。

在[无头模式](https://antigravity.google/docs/cli/headless)下，如果 `auto` 模式不可用，`--mode=auto` 会打印警告并以 `default` 模式继续。

## 使用 plan 模式在编辑前分析任务

在承担复杂重构、多文件架构更改或不熟悉的代码库调查时，使用 `plan` 模式。

```bash
# Launch directly in planning mode
agy --mode=plan
```

当通过 Shift + Tab 循环或 `--mode` 标志激活 `plan` 模式时，CLI 会自动在你的提示前加上 `/plan` 指令前缀。智能体使用只读搜索和文件查看工具调查相关文件，并在编写代码前呈现结构化的执行大纲供你批准。

模式处于活动状态时，右下角状态栏显示 `plan`：

![在 plan 模式下运行的 CLI，正在分析代码并组织执行大纲](images/img-05-058a1d.png)

## 持久化或覆盖你的默认模式

你可以跨会话永久设置首选启动执行模式，或针对特定调用覆盖它。

### 使用交互式设置面板

要在会话中途检查或更新默认模式：

1.  打开交互式设置面板：

    ```bash
    /config
    ```

2.  用 ↑/↓ 高亮 **Agent Mode**。

3.  按 ←/→ 更改它，或按 Enter 打开模式列表，其中当前模式标记为 `(current)`：

    ![交互式设置面板，Agent Mode 处于高亮状态并显示可用模式](images/img-06-71bf24.png)

    高亮一个模式并按 Enter。无论采用哪种方式，更改都会写入 `settings.json` 并立即应用到你的会话。

4.  按 Esc 关闭面板。

### 在 `settings.json` 中设置 `agentMode`

直接在用户或项目配置文件中设置 `agentMode`（`""` 表示 `default`，`"accept-edits"`、`"auto"` 或 `"plan"`；省略 `agentMode` 则在可用处以 `auto` 启动）：

```json
{
    "agentMode": "accept-edits"
}
```

CLI 会在启动时从 `~/.gemini/antigravity-cli/settings.json` 加载此文件，并应用你选择的基线执行模式。

### 命令行标志覆盖

传递 `--mode` 标志（`accept-edits`、`auto` 或 `plan`），在单次终端运行中临时覆盖持久默认模式：

```bash
# Override settings.json to run in auto mode or planning mode
agy --mode=auto
agy --mode=plan
```

## 常见错误

| 错误 | 失败原因 | 修复方法 |
| --- | --- | --- |
| 期望 `sandbox` 出现在 Shift + Tab 循环中 | `sandbox` 是操作系统隔离权限设置，不是执行模式（`auto` 模式会自动启用终端沙箱） | 使用 `--mode=auto`、传递 `--sandbox`，或在 `/config` 中启用 **Sandbox Mode** |
| 使用旧版 `/planning` 或 `/fast` 命令 | 这些残留命令已在 `1.1.0` 中移除 | 按 Shift + Tab 循环切换模式，或在提示前输入 `/plan` |
| 传递 `--permission-mode` | `agy` 使用 `--mode`（`--mode=accept-edits`、`--mode=auto` 或 `--mode=plan`）进行执行覆盖 | 运行 `agy --mode=accept-edits`、`agy --mode=auto`，或查看 `agy --help` |

## 后续步骤

探索以下指南以进一步自定义你的 CLI 工作流：

*   **[权限](https://antigravity.google/docs/permissions?tab=cli)**：配置细粒度的工具批准规则和通配符匹配。
*   **[设置、渲染与快捷键](https://antigravity.google/docs/settings?tab=cli)**：自定义配置覆盖和交互偏好。
*   **[后台任务与子智能体](https://antigravity.google/docs/subagents?tab=cli)**：管理并行子智能体执行和异步任务队列。
