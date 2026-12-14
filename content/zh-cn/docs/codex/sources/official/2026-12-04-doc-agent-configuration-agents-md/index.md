---
title: "Codex 文档：用 AGENTS.md 自定义指令"
linkTitle: "AGENTS.md 指令"
date: 2026-12-04
originalTitle: "Custom instructions with AGENTS.md"
sourceUrl: "https://learn.chatgpt.com/docs/agent-configuration/agents-md"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [上下文工程]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`）连同属性照原样保留，属性里的文字也是页面内容。已翻译。

**内容摘要**：Codex 在开始工作前读取 `AGENTS.md`，把全局指导与项目级覆盖分层叠加。发现顺序为：先读 Codex home（默认 `~/.codex`）下的 `AGENTS.override.md` 或 `AGENTS.md`，再从项目根目录逐级走到当前工作目录，每层依次检查 `AGENTS.override.md`、`AGENTS.md` 和回退文件名，最后从根向下拼接，离当前目录越近的内容越靠后、优先级越高。合并内容达到 `project_doc_max_bytes`（默认 32 KiB）后停止添加。页面还介绍通过 `project_doc_fallback_filenames` 自定义回退文件名、在 `AGENTS.md` 中加入 `## Code Review Rules` 供 GitHub 代码评审使用，以及核对加载情况和排查问题的方法。

**保留理由**：AGENTS.md 发现与合并规则的官方一手说明，可作为上下文工程中项目指令机制的依据。

---

用 AGENTS.md 自定义指令

Codex 在做任何工作之前都会读取 `AGENTS.md` 文件。把全局指导与项目级覆盖分层叠加，你就能在每次任务开始时得到一致的预期，无论打开的是哪个仓库。

## Codex 如何发现指导文件

Codex 在启动时构建一条指令链（每次运行构建一次；在 TUI 中通常意味着每启动一个会话构建一次）。发现过程按以下优先级顺序进行：

1. **全局范围：** 在你的 Codex home 目录中（默认为 `~/.codex`，除非你设置了 `CODEX_HOME`），Codex 会读取 `AGENTS.override.md`（如果存在）。否则，Codex 读取 `AGENTS.md`。在这一层，Codex 只使用第一个非空文件。
2. **项目范围：** 从项目根目录（通常是 Git 根目录）开始，Codex 向下走到你的当前工作目录。如果 Codex 找不到项目根目录，它只检查当前目录。在路径上的每个目录中，它依次检查 `AGENTS.override.md`、`AGENTS.md`，以及 `project_doc_fallback_filenames` 中的任何回退文件名。每个目录最多收录一个文件。
3. **合并顺序：** Codex 从根目录向下拼接文件，用空行连接。离当前目录更近的文件会覆盖更早的指导，因为它们在合并后的提示词中出现得更晚。

Codex 会跳过空文件，并且一旦合并后的总大小达到 `project_doc_max_bytes` 定义的限值（默认 32 KiB）就停止添加文件。关于这些开关的细节，见 [Project instructions discovery](https://learn.chatgpt.com/docs/config-file/config-advanced#project-instructions-discovery)。触到上限时，提高该限值，或把指令拆分到嵌套目录中。

## 创建全局指导

在 Codex home 目录中创建持久的默认设置，让每个仓库都继承你的工作约定。

1. 确保目录存在：

```bash
   mkdir -p ~/.codex
```

2. 创建 `~/.codex/AGENTS.md`，写入可复用的偏好：

```md
   # ~/.codex/AGENTS.md

   ## Working agreements

   - Always run `npm test` after modifying JavaScript files.
   - Prefer `pnpm` when installing dependencies.
   - Ask for confirmation before adding new production dependencies.
```

3. 在任意位置运行 Codex，确认它加载了该文件：

```bash
   codex --ask-for-approval never "Summarize the current instructions."
```

   预期：Codex 在提出工作建议之前会引用 `~/.codex/AGENTS.md` 中的条目。

当你需要临时全局覆盖、又不想删除基础文件时，使用 `~/.codex/AGENTS.override.md`。删除该覆盖文件即可恢复共享指导。

## 分层叠加项目指令

仓库级文件让 Codex 了解项目规范，同时仍然继承你的全局默认设置。

1. 在仓库根目录添加一个 `AGENTS.md`，涵盖基本设置：

```md
   # AGENTS.md

   ## Repository expectations

   - Run `npm run lint` before opening a pull request.
   - Document public utilities in `docs/` when you change behavior.
```

2. 当特定团队需要不同规则时，在嵌套目录中添加覆盖文件。例如，在 `services/payments/` 内创建 `AGENTS.override.md`：

```md
   # services/payments/AGENTS.override.md

   ## Payments service rules

   - Use `make test-payments` instead of `npm test`.
   - Never rotate API keys without notifying the security channel.
```

3. 从 payments 目录启动 Codex：

```bash
   codex --cd services/payments --ask-for-approval never "List the instruction sources you loaded."
```

   预期：Codex 先报告全局文件，其次报告仓库根目录的 `AGENTS.md`，最后报告 payments 的覆盖文件。

Codex 到达当前目录后就停止搜索，因此把覆盖文件放在尽可能靠近专门工作的位置。

下面是添加全局文件和 payments 专用覆盖文件之后的示例仓库：

<FileTree
  class="mt-4"
  tree={[
    {
      name: "AGENTS.md",
      comment: "仓库预期",
      highlight: true,
    },
    {
      name: "services/",
      open: true,
      children: [
        {
          name: "payments/",
          open: true,
          children: [
            {
              name: "AGENTS.md",
              comment: "因存在覆盖文件而被忽略",
            },
            {
              name: "AGENTS.override.md",
              comment: "Payments 服务规则",
              highlight: true,
            },
            { name: "README.md" },
          ],
        },
        {
          name: "search/",
          children: [{ name: "AGENTS.md" }, { name: "…", placeholder: true }],
        },
      ],
    },
  ]}
/>

## 添加代码评审规则

对于 [GitHub 中的 Codex 代码评审](https://learn.chatgpt.com/docs/third-party/github#customize-what-codex-reviews)，在离规则所管辖代码最近的 `AGENTS.md` 中添加一个 `## Code Review Rules` 小节。把仓库范围的检查放在根目录，把服务特有的检查放在嵌套文件里。

```md
## Code Review Rules

### Experiment cohorts

- Do not filter treatment comparisons on post-exposure behavior, including conversion or retention.
  Safe path: build cohorts from assignment or exposure; report conversion as an outcome.
```

规则要简洁，说明要标记的行为以及任何安全路径或例外，格式化和 lint 检查留给 CI。设置方法和规则写法指导见 [Customize what Codex reviews](https://learn.chatgpt.com/docs/third-party/github#customize-what-codex-reviews)。

## 自定义回退文件名

如果你的仓库已经使用别的文件名（例如 `TEAM_GUIDE.md`），把它加入回退列表，Codex 就会把它当作指令文件对待。

1. 编辑你的 Codex 配置：

```toml
   # ~/.codex/config.toml
   project_doc_fallback_filenames = ["TEAM_GUIDE.md", ".agents.md"]
   project_doc_max_bytes = 65536
```

2. 重启 Codex 或运行新命令，让更新后的配置加载。

现在 Codex 按此顺序检查每个目录：`AGENTS.override.md`、`AGENTS.md`、`TEAM_GUIDE.md`、`.agents.md`。不在该列表中的文件名在指令发现时会被忽略。更大的字节上限允许在截断之前合并更多指导。

有了回退列表，Codex 会把这些备用文件当作指令：

<FileTree
  class="mt-4"
  tree={[
    {
      name: "TEAM_GUIDE.md",
      comment: "通过回退列表检测到",
      highlight: true,
    },
    {
      name: ".agents.md",
      comment: "根目录中的回退文件",
    },
    {
      name: "support/",
      open: true,
      children: [
        {
          name: "AGENTS.override.md",
          comment: "覆盖回退指导",
          highlight: true,
        },
        {
          name: "playbooks/",
          children: [{ name: "…", placeholder: true }],
        },
      ],
    },
  ]}
/>

当你需要不同的配置环境（例如项目专用的自动化用户）时，设置 `CODEX_HOME` 环境变量：

```bash
CODEX_HOME=$(pwd)/.codex codex exec "List active instruction sources"
```

预期：输出列出相对于自定义 `.codex` 目录的文件。

## 验证你的设置

- 在仓库根目录运行 `codex --ask-for-approval never "Summarize the current instructions."`。Codex 应按优先级顺序回显全局文件和项目文件中的指导。
- 使用 `codex --cd subdir --ask-for-approval never "Show which instruction files are active."` 确认嵌套覆盖文件替换了更宽泛的规则。
- 要审计 Codex 加载了哪些指令文件，可用 `codex -c log_dir=./.codex-log` 选择开启纯文本 TUI 日志，然后查看 `./.codex-log/codex-tui.log`；如果启用了会话日志，也可以查看最近的 `session-*.jsonl` 文件。
- 如果指令看起来是旧的，在目标目录中重启 Codex。Codex 每次运行都会重建指令链（每个 TUI 会话开始时也重建），因此没有需要手动清除的缓存。

## 排查发现过程的问题

- **什么都没加载：** 确认你在预期的仓库中，并且 `codex status` 报告的是你期望的工作区根目录。确保指令文件有内容；Codex 会忽略空文件。
- **出现了错误的指导：** 检查目录树更高层或 Codex home 下是否存在 `AGENTS.override.md`。重命名或删除该覆盖文件即可回退到常规文件。
- **Codex 忽略了回退文件名：** 确认你在 `project_doc_fallback_filenames` 中列出的名字没有拼写错误，然后重启 Codex 让更新后的配置生效。
- **指令被截断：** 提高 `project_doc_max_bytes`，或把大文件拆分到嵌套目录中，以保持关键指导完整。
- **配置环境混乱：** 在启动 Codex 之前运行 `echo $CODEX_HOME`。非默认值意味着 Codex 指向的 home 目录与你编辑的那个不同。

## 后续步骤

- 访问官方 [AGENTS.md](https://agents.md) 网站了解更多信息。
- 阅读 [Prompting Codex](https://learn.chatgpt.com/docs/prompting)，了解与持久指导搭配良好的对话模式。
