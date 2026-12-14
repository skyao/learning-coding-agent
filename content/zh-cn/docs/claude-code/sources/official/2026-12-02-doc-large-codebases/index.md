---
title: "在 monorepo 或大型代码库中配置 Claude Code"
linkTitle: "大型代码库配置"
date: 2026-12-02
originalTitle: "Set up Claude Code in a monorepo or large codebase"
sourceUrl: "https://code.claude.com/docs/en/large-codebases"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [上下文工程, 扩展机制, 安全]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档页的 Markdown 版（页面地址加 `.md`），删去开头的文档索引提示。原文存为 original.md。已翻译。

**内容摘要**：代码库变大后，面向小项目的默认值会让无关的指令和文件读取占满上下文窗口。指南给出把 Claude 限定在任务相关部分的做法：从仓库根或子目录启动决定加载哪些 CLAUDE.md；按目录分层的 CLAUDE.md（祖先目录启动时加载，子目录按需加载）；用 claudeMdExcludes 排除无关文件；用 permissions.deny 的 Read 规则阻止读取生成和第三方代码；安装 LSP 类 code intelligence 插件以减少文件读取；用 worktree.sparsePaths 做稀疏检出并配合 symlinkDirectories；用 additionalDirectories 或 --add-dir 跨包访问；按目录放置 skills。规模继续增大时建议把约定迁到 skills、插件和 MCP，并用 SessionStart hook 推荐插件；跨包改动建议在同一会话内用 plan mode 先写计划文件。

**保留理由**：给出大型代码库下限制上下文的具体机制（分层 CLAUDE.md、排除、deny 规则、稀疏 worktree、per-directory skills、LSP），属于上下文工程的实操资料。

---

在 monorepo 或大型代码库中配置 Claude Code

> 用嵌套的 CLAUDE.md 文件、稀疏工作树（sparse worktree）、代码智能（code intelligence）和按包划分的技能（skills）来配置 monorepo 和大型单树代码库，让 Claude 专注于你正在处理的代码。

大型代码库可以是一个有数百万行的仓库，也可以是一个包含许多包的 monorepo。Claude Code 在任何规模下都能工作，但随着代码库增长，为较小项目调优的默认值会让与任务无关的指令和文件读取塞满上下文窗口，既消耗 token，也降低 Claude 的表现。

本指南面向个人开发者和工程团队，说明如何把 Claude 限定在任务涉及的代码库部分。每一节都会注明某项设置是你本机的个人设置，还是提交到仓库的设置。

## 本指南涵盖的内容

[下表](#settings-on-this-page)列出每项设置及其作用。紧随其后的[文件树](#the-example-monorepo)是本页所有代码示例所参照的示例 monorepo。

### 本页的设置

下面每项设置都是独立的。它们相互叠加而不是彼此替代，所以按你的仓库情况选用即可。[选择从何处启动 Claude](#choose-where-to-start-claude)决定了你的设置文件放在哪里，请先读这一节。[综合配置](#put-it-together)展示它们全部组合起来的样子。

| 我想要 | 使用 |
| :- | :- |
| 只加载你改动的代码对应的约定，而不是用一个覆盖所有子系统的根文件 | 按目录的 [CLAUDE.md 文件](#layer-claude-md-files-by-directory) |
| 排除你从不参与的包中的 CLAUDE.md 文件 | [`claudeMdExcludes`](#exclude-irrelevant-claude-md-files) |
| 阻止 Claude 打开构建产物、生成代码和随仓库引入的第三方代码 | `permissions.deny` 中的 [`Read` 拒绝规则](#block-reads-of-generated-and-vendored-code) |
| 通过语言服务器（language server）查找符号的定义或调用方，而不是扫描文件 | [代码智能插件](#reduce-file-reads-with-code-intelligence) |
| 让 Claude 创建工作树时只检出任务需要的目录 | [`worktree.sparsePaths`](#check-out-only-the-directories-you-need) |
| 在同一会话中读取和编辑同级包或另一个仓库 | [`--add-dir`](#grant-access-across-packages-or-repositories) 或 `additionalDirectories` |
| 给 Claude 提供只属于某一区域的流程，且仅在相关时加载 | 按目录的[技能](#add-per-directory-skills) |
| 用一套所有人都会安装的约定取代许多按目录的 CLAUDE.md 文件 | 内部市场（marketplace）中的[插件](#centralize-conventions-when-layering-stops-scaling) |

> [!TIP]
>
> 关于在任何仓库里都能保持上下文精简的工作流技巧，见 [Claude Code 最佳实践](https://code.claude.com/docs/en/best-practices.md)。一个例子是[在子智能体（subagent）中执行探索](https://code.claude.com/docs/en/best-practices.md#know-what-subagents-cost)，让文件读取不进入主对话。要想把一套基线配置推广到组织里的每一位开发者，见[为你的组织配置 Claude Code](https://code.claude.com/docs/en/admin-setup.md)。

### 示例 monorepo

本页的示例都参照一个包含三个包的 monorepo。示例中出现 `packages/api/` 的地方，替换成你自己的子系统目录即可，例如 `src/backend/` 或 `lib/core/`。

```text
monorepo/
  CLAUDE.md                     # 根目录指令
  packages/
    api/
      CLAUDE.md                 # API 专用指令
      .claude/skills/
      src/
    web/
      CLAUDE.md                 # 前端专用指令
      .claude/skills/
      src/
    shared/
      CLAUDE.md                 # 共享库指令
      src/
```

## 选择从何处启动 Claude

你从哪里启动 `claude`，决定了 Claude 无需额外授权就能读取和编辑哪些文件、启动时哪些 CLAUDE.md 文件会加载进上下文，以及应用哪些项目设置。

| 启动位置 | 文件访问 | 启动时加载的 CLAUDE.md | 适用场景 |
| :- | :- | :- | :- |
| 仓库根目录 | 每个文件 | 只有根文件；子目录文件按需加载 | 任务跨越多个包或子系统 |
| 某个子目录 | 只有该子树，直到你授予更多访问 | 该目录及其每一级祖先目录的文件 | 工作限定在一个包或子系统内 |

`.claude/settings.json` 里的项目设置不会像 CLAUDE.md 文件那样从父目录继承。关于一个会话读取哪个目录的 `.claude/settings.json`，见[Claude Code 到哪里查找每个文件](https://code.claude.com/docs/en/settings.md#where-claude-code-looks-for-each-file)。

下面每一节都会说明它的设置文件应放在仓库根目录还是你启动所在的子目录，以及它是提交到仓库还是只在本地保留。

## 按目录分层放置 CLAUDE.md 文件

在大型代码库里，仓库根目录的单个 CLAUDE.md 往往会走向两个极端：要么不断扩张、覆盖每个子系统的约定，为与当前任务无关的指令消耗上下文；要么过于笼统，没什么用。把指令拆分到按目录的文件里，意味着 Claude 加载仓库级规则，外加你正在处理的代码的约定。

Claude Code 启动时会加载你的工作目录以及每一级父目录下的 [CLAUDE.md](https://code.claude.com/docs/en/memory.md) 文件，然后[按需](https://code.claude.com/docs/en/memory.md#how-claude-md-files-load)加载每个子目录的文件。根文件设定仓库级规则，每个子目录再补充自己的规则。

一种常见的拆法是两层：

* **根 `CLAUDE.md`**：在所有地方都适用的指令，例如编码规范和提交约定
* **按子目录的 `CLAUDE.md`**：该区域技术栈特定的约定。在 monorepo 里是每个包一份；在大型单树仓库里是每个子系统一份，例如 `src/db/` 或 `src/api/`

把这些文件提交到仓库，让队友自动继承。每个目录的文件通常由该目录的负责人维护。

要精简一个已经提交的文件，运行 [`/doctor` 检查](https://code.claude.com/docs/en/memory#my-claude-md-is-too-large)。根 `CLAUDE.md` 存放每个包都适用的规则：

```markdown CLAUDE.md
Run package scripts from the package directory, not the monorepo root.
Prefix commit subjects with the package name, for example `api: add rate limiting`.
Never edit files under packages/*/generated/. Run `npm run codegen` in the package instead.
```

每个子目录的 `CLAUDE.md`（这里指 `packages/api/CLAUDE.md`）补充该区域特定的约定：

```markdown packages/api/CLAUDE.md
Copy `.env.example` to `.env` before running anything. Tests and the dev server fail without it.
Write database queries with the Knex query builder. Never put raw SQL strings in route handlers.
Never edit a migration after it has merged. Add a new migration instead.
```

当你从 `packages/api/` 启动 Claude 时，它会同时加载 `packages/api/CLAUDE.md` 和根 `CLAUDE.md`。Claude 看到的是本地指令与仓库级规则并列，上下文里没有 `packages/web/` 的任何指令。对非 monorepo 树中的任何子目录同样如此。要确认加载了哪些文件，运行 [`/context all`](https://code.claude.com/docs/en/commands#all-commands)，查看 **Memory files** 下的列表。

随着代码库和模型变化，有几种办法让这些文件保持最新：

* **在拉取请求中评审**：把 CLAUDE.md 的改动当作任何其他文档改动来对待，让约定跟随代码
* **在重要模型发布后重新审视**：为绕开旧模型局限而写的指令，在新模型自己就能处理这种情况后可能变成负担。例如，一旦该局限消失，强制单文件重构的规则就可以删掉
* **添加一个提出更新建议的 Stop 钩子**：Claude 回复结束时，[`Stop` 钩子](https://code.claude.com/docs/en/hooks#stop)会收到会话记录的路径，因此脚本可以回顾这次会话，在它暴露的缺口还新鲜时提出 CLAUDE.md 的更新建议

关于 CLAUDE.md 文件如何加载与相互作用的更多内容，见[记忆与项目指令](https://code.claude.com/docs/en/memory.md)。

### 在按目录的 CLAUDE.md 和按路径限定的规则之间选择

按目录的 `CLAUDE.md` 文件和 `.claude/rules/` 下的[按路径限定的规则（path-scoped rules）](https://code.claude.com/docs/en/memory.md#path-specific-rules)都能把指令定向到代码树的某一部分。区别在于文件位置和加载时机。

| 方式 | 文件位置 | 加载时机 | 适用场景 |
| :- | :- | :- | :- |
| 按目录的 `CLAUDE.md` | 目录内部，与它的代码放在一起 | 从该目录启动时在启动阶段加载，或按需加载 | 目录负责人维护自己的约定；指令与代码一起纳入版本控制 |
| `.claude/rules/` 中按路径限定的规则 | 仓库根目录的中央 `.claude/` 下 | Claude 处理与规则的 `paths:` glob 匹配的文件时 | 你希望所有约定集中在一处，或同一条规则适用于许多分散的路径 |

需要同时涵盖技能的比较，见[比较相近的功能](https://code.claude.com/docs/en/features-overview.md#compare-similar-features)。

### 排除无关的 CLAUDE.md 文件

当你从仓库根目录启动 Claude 时，每个子目录的 CLAUDE.md 可以在会话过程中[按需加载](https://code.claude.com/docs/en/memory.md#how-claude-md-files-load)。`claudeMdExcludes` 设置按路径或 glob 模式跳过指定文件，使它们永远不会加载。

把它用于你从不涉及的目录，例如其他团队的包、遗留代码或随仓库引入的子树。这个排除列表是静态的，不是按任务切换的开关。如果今天要专注一个包、明天专注另一个，请改为[从该包的目录启动 Claude](#choose-where-to-start-claude)，而不是改排除列表。

如果这些排除只针对你自己，把设置放进 `.claude/settings.local.json`。Claude Code 在那个文件里保存设置时会把它加入你的全局 gitignore。既然这里是手工创建它，就请自己把它加入 gitignore。模式采用 glob 语法，与绝对文件路径匹配，所以相对形式的模式要以 `**/` 开头，才能在树中任意位置匹配。下面的例子排除另一个团队拥有的包：

```json .claude/settings.local.json
{
  "claudeMdExcludes": [
    "**/packages/web/**"
  ]
}
```

这会跳过该包下所有 CLAUDE.md 和规则文件。根 CLAUDE.md 和你实际参与的包仍会正常加载。

这些模式覆盖其他常见情况：

* `"**/packages/*/CLAUDE.md"`：排除每个包的 CLAUDE.md，同时保留根文件
* `"**/packages/legacy-*/**"`：排除名称匹配该 glob 的每个包，包括规则文件
* `"/home/user/monorepo/legacy/CLAUDE.md"`：按绝对路径排除某一个指定文件

你可以在任何[设置作用域](https://code.claude.com/docs/en/settings.md#where-settings-live)设置 `claudeMdExcludes`：用户、项目、本地或受管（managed）。数组会跨作用域合并，所以团队可以设置项目级默认值，个人再添加本地覆盖。如果你的组织部署了[受管的 CLAUDE.md 文件](https://code.claude.com/docs/en/memory.md#deploy-organization-wide-claude-md)，匹配它的模式不会跳过它，无论该模式在哪个作用域设置。

完整的排除文档见[排除指定的 CLAUDE.md 文件](https://code.claude.com/docs/en/memory.md#exclude-specific-claude-md-files)。

## 减少 Claude 读取的内容

指令只是进入 Claude 上下文的一部分内容。文件读取是另一项随代码库增长的成本。下面的设置阻止读取无关路径，并用语言服务器查询取代全量文件扫描。

### 阻止读取生成代码和引入的第三方代码

Claude 的内容搜索默认遵循 `.gitignore`，所以已经列在那里的路径（例如 `node_modules/`、`dist/` 和 `build/`）不会出现在搜索结果中。

对于已经提交到仓库的路径，例如随仓库引入的 SDK 或提交进仓库的生成代码，在 `permissions.deny` 中添加 `Read` 拒绝规则，阻止 Claude 打开这些文件。

根据你把这些规则放在哪个设置文件里，它们可以覆盖仓库里的所有人、只覆盖你自己，或覆盖机器上的每个会话：

* **仓库里的所有人**：把规则提交到 `.claude/settings.json`；如果你从仓库根目录启动 Claude，就放在根目录，如果你从子目录启动，就放在每个包的 `.claude/` 下。和本页其他项目设置一样，这个文件不会从父目录继承。
* **只覆盖你自己**：使用仓库根目录的 `.claude/settings.local.json`。它在仓库内的每个 CLI 会话中都会加载，无论从哪个目录启动；例外是 Claude Code [不使用仓库根目录](https://code.claude.com/docs/en/settings.md#where-claude-code-looks-for-each-file)的情况，例如在 Windows 上。

  像示例中 `Read(./**/vendor/**/*)` 这样的相对模式，仍然[以会话的当前工作目录为基准](https://code.claude.com/docs/en/permissions.md#read-and-edit)，而不是仓库根目录。如果你从子目录启动会话，请把这个文件里的规则写成 `//` 绝对路径，例如 `Read(//absolute/path/to/repo/**/vendor/**/*)`。
* **所有人，且在每个会话中强制执行**：在[受管设置](https://code.claude.com/docs/en/managed-settings.md)中设置规则，用户设置和项目设置都无法覆盖它。

下面的例子阻止访问构建产物和一个随仓库引入的 SDK。它的目录模式以 `/**/*` 结尾而不是 `/**`，这样每条规则覆盖目录内的所有内容，但不覆盖目录本身。Claude 仍然可以列出这些目录或切换进去，例如用 `ls dist` 或 `cd build`。

```json .claude/settings.json
{
  "permissions": {
    "deny": [
      "Read(./**/dist/**/*)",
      "Read(./**/build/**/*)",
      "Read(./**/*.generated.*)",
      "Read(./**/vendor/**/*)"
    ]
  }
}
```

拒绝规则覆盖 Claude 的内置文件工具。在 Bash 中，当被拒绝的路径作为参数出现，或是[重定向](https://code.claude.com/docs/en/permissions.md#redirections)（例如 `< file`）的目标时，它们[可以覆盖](https://code.claude.com/docs/en/permissions.md#what-read-and-edit-rules-cover) Claude Code 能识别的文件命令，例如 `cat` 和 `head`。

Claude Code 还会尽力从内置 Grep 和 Glob 工具的结果中排除被拒绝的路径。若用 Bash 搜索（例如 `grep -r` 或 `find`）遍历包含被拒文件的目录，这些文件仍会出现在其输出中。完整的模式语法见[读取与编辑权限规则](https://code.claude.com/docs/en/permissions.md#read-and-edit)。

### 用代码智能减少文件读取

在大型代码库里，找到一个符号在哪里定义或使用可能耗费大量文件读取和 grep 调用。[代码智能插件](https://code.claude.com/docs/en/plugins/code-intelligence.md)把 Claude 连接到语言服务器，让它能直接跳转到定义、查找引用并呈现类型错误，而不必扫描整棵树。

官方市场提供 TypeScript、Python、Go、Rust 和其他常见语言的插件。在 VS Code 扩展或桌面应用中，按[安装插件](https://code.claude.com/docs/en/plugins/install.md#install-a-plugin)的步骤安装。在终端中，运行 `claude` 启动 Claude Code，然后在它的提示符下输入以下内容来安装 TypeScript 插件：

```shell
/plugin install typescript-lsp@claude-plugins-official
```

如果安装失败，按 Claude Code 报告的消息对应处理：

* `Marketplace "claude-plugins-official" not found`：用 `/plugin marketplace add anthropics/claude-plugins-official` 添加市场，然后重试安装。
* `Plugin "<name>" not found in marketplace "claude-plugins-official"`：你本地的市场目录副本可能已过期。用 `/plugin marketplace update claude-plugins-official` 刷新，然后重试安装。如果重试后仍打印同样的消息，见[市场中找不到插件](https://code.claude.com/docs/en/plugins/troubleshooting.md#plugin-not-found-in-marketplace)。

要为仓库里的所有人启用某个插件，把它加入 [`enabledPlugins` 项目设置](https://code.claude.com/docs/en/settings-reference#plugin-settings)。每个人仍需[安装它](https://code.claude.com/docs/en/plugins/loading.md#enabled-in-project-settings-but-not-installed)。

代码智能插件要求每位开发者机器上装有该语言的语言服务器二进制文件。参见[每种语言需要哪个二进制文件](https://code.claude.com/docs/en/plugins/code-intelligence.md)。从官方市场安装需要能访问托管该市场的 GitHub。在受限网络中，请改为[从内部 Git 主机或本地路径添加市场](https://code.claude.com/docs/en/plugins/install.md#add-a-marketplace)。

这与上面的 `claudeMdExcludes` 和 `Read` 拒绝规则配合得很好。那些设置把无关内容挡在上下文之外，代码智能则让 Claude 不必翻阅剩下的内容来定位定义。

## 限定工作树和文件访问范围

这些设置控制工作树里磁盘上有哪些内容，以及 Claude 在你的启动位置之外可以读写哪些目录。

### 只检出你需要的目录

`--worktree` 标志会在一棵新的 git 工作树中启动会话，让改动与你的主检出隔离。默认情况下它会检出整个仓库。在大型仓库中，`worktree.sparsePaths` 设置使用 git 稀疏检出，只把列出的目录和根级文件写到磁盘，从而让工作树启动更快、占用空间更少。

如果这个目录里的每个人都需要相同的路径，把设置提交到 `.claude/settings.json`。要为自己添加路径，使用 `.claude/settings.local.json`：列表会跨作用域合并，所以本地文件可以往已提交的列表里加路径，但不能删除。

本页的 JSON 示例每次只展示一项设置。如果你的 `.claude/settings.json` 已经包含其他键，例如上面的 `permissions.deny` 规则，请把 `worktree` 键与它们并列添加，而不是替换整个文件。[综合配置](#put-it-together)展示合并后的结果。

下面的例子展示已提交的文件：

```json .claude/settings.json
{
  "worktree": {
    "sparsePaths": [
      ".claude",
      "packages/api",
      "packages/shared"
    ]
  }
}
```

Claude 创建工作树时，会检出 `.claude/`、`packages/api/` 和 `packages/shared/`，而不是整棵树。`sparsePaths` 中的路径相对于仓库根目录。

这对[子智能体工作树隔离](https://code.claude.com/docs/en/worktrees.md#isolate-subagents-with-worktrees)特别有用。子智能体是为子任务启动的并行 Claude 实例，每个在工作树中运行的子智能体都会得到一个轻量检出，而不是整棵树。一个会话中的所有工作树共享同一份 `sparsePaths`，所以如果一个子智能体需要 `packages/api/`、另一个需要 `packages/web/`，就把两者都列出。

在 `sparsePaths` 中列目录，不要列单个文件。`package.json`、`tsconfig.base.json` 和锁文件这类根级文件总会随你列出的目录一起检出。根级目录不会，所以如果你希望工作树内能用上仓库根目录的 `.claude/settings.json` 或 `.claude/rules/`，就把 `.claude` 也列进列表。关于项目技能、智能体和命令，见[工作树与主检出共享什么](https://code.claude.com/docs/en/worktrees.md#what-worktrees-share-with-the-main-checkout)。

> [!NOTE]
>
> 稀疏检出要求 git 在存在稀疏工作树期间，于仓库共享的 `.git/config` 中启用 `extensions.worktreeConfig`。最后一个工作树被移除后，Claude Code 会删掉该条目，但仅限该条目是 Claude Code 添加的情况。

要避免 `node_modules` 这类大目录在工作树之间重复，请在同一份 `.claude/settings.json` 中把 `sparsePaths` 与 `symlinkDirectories` 配合使用：

```json .claude/settings.json
{
  "worktree": {
    "sparsePaths": [
      ".claude",
      "packages/api",
      "packages/shared"
    ],
    "symlinkDirectories": [
      "node_modules"
    ]
  }
}
```

这会为每个工作树的 `node_modules/` 创建指向主仓库副本的符号链接，而不是在磁盘上复制一份。

> [!NOTE]
>
> `sparsePaths` 和 `symlinkDirectories` 设置是在创建工作树之前从你的启动目录读取的。创建之后，会话的工作目录是工作树根目录，而不是你启动时所在的子目录。因此工作树内的项目设置从工作树根目录的 `.claude/settings.json` 加载，也就是仓库根目录文件的已检出副本。你需要的其他工作树内设置（例如权限规则或钩子）请放在仓库根目录的 `.claude/settings.json` 中。

完整的工作树设置参考见[工作树设置](https://code.claude.com/docs/en/settings-reference.md#worktree)。

### 跨包或跨仓库授予访问权限

本节适用于你从子目录启动 Claude，或任务跨越多个检出的情况。如果你在单一大型树的仓库根目录启动，Claude 已经能访问每个文件，可以跳过本节。

当你从 `packages/api/` 启动 Claude 时，它只能读写该目录内的文件。如果任务需要跨包改动，例如更新 `api` 和 `web` 都导入的共享类型，你需要授予对同级目录的访问。同一机制也用于授予对另一个独立检出的仓库的访问。

`.claude/settings.json` 中的 `additionalDirectories` 设置让 Claude 可以访问工作目录之外的目录。下面的例子授予对两个同级包的访问：

```json packages/api/.claude/settings.json
{
  "permissions": {
    "additionalDirectories": [
      "../shared",
      "../web"
    ]
  }
}
```

相对路径以你启动 Claude 的目录为基准解析。有了这个配置，Claude 在 `packages/api/` 中工作时也能读写 `packages/shared/` 和 `packages/web/` 中的文件。

你也可以在启动 Claude 时传入 `--add-dir`，在运行时授予访问，而不编辑设置：

```bash
claude --add-dir ../shared
```

无论用哪种方式添加目录，Claude 都能读写其中的文件。该目录的 CLAUDE.md、`.claude/rules/` 文件和技能是否也加载，取决于你添加它的方式：

| 添加方式 | 加载 CLAUDE.md 和规则 | 加载技能 |
| :- | :- | :- |
| `additionalDirectories` 设置 | 从不 | 从不 |
| `--add-dir` 标志或 `/add-dir` 命令 | 仅在设置下面的环境变量时 | 是 |

要从用 `--add-dir` 或 `/add-dir` 添加的目录加载 CLAUDE.md 和规则文件，请设置 `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD` 环境变量：

```bash
CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1 claude --add-dir ../shared
```

该环境变量对 `additionalDirectories` 设置中列出的目录没有作用。详情见[从额外目录加载](https://code.claude.com/docs/en/memory.md#load-from-additional-directories)。

对于这一区域里每个人都需要用到的同级目录，把 `additionalDirectories` 提交到 `.claude/settings.json`。对于个人选择或一次性访问，使用 `.claude/settings.local.json` 或在启动时传入 `--add-dir`。

## 添加按目录的技能

任何子目录都可以定义限定在自己技术栈内的[技能](https://code.claude.com/docs/en/skills.md)。Claude 判断某个技能相关时，它会按需加载。

技能放在该目录内的 `.claude/skills/` 下。把它们与该区域的代码一起提交，这样克隆仓库的人就能拿到。在 monorepo 里，这可以是每个包一组技能；在大型单树代码库中，则是每个子系统一组，例如 `src/db/.claude/skills/`。

在子目录中创建技能目录：

```bash
mkdir -p packages/api/.claude/skills/api-testing
```

然后在该目录中写入 `SKILL.md`，这里是 `packages/api/.claude/skills/api-testing/SKILL.md`。这个例子教 Claude API 包的测试模式：

```markdown packages/api/.claude/skills/api-testing/SKILL.md
---
name: api-testing
description: Testing patterns for the API package. Use when writing or modifying tests in packages/api/.
---

## Test structure

Tests are in `src/__tests__/` mirroring the `src/` directory structure.
Each route file has a corresponding `.test.ts` file.

## Running tests

- All tests: `npm test`
- Single file: `npm test -- src/__tests__/routes/users.test.ts`
- Watch mode: `npm test -- --watch`

## Test utilities

- `src/__tests__/helpers/db.ts`: provides `setupTestDb()` and `teardownTestDb()` for database tests
- `src/__tests__/helpers/auth.ts`: provides `createTestUser()` and `getAuthToken()` for authenticated endpoints

## Patterns

- Use `supertest` for HTTP assertions, not raw fetch
- Always wrap database tests in a transaction that rolls back
- Mock external services in `src/__tests__/mocks/`
```

其他子目录也用同样方式存放各自的技能：`packages/web/.claude/skills/component-patterns/` 描述前端的组件约定。当 Claude 处理 `packages/api/` 中的文件时，它[可以加载](https://code.claude.com/docs/en/skills.md#discovery-from-parent-and-nested-directories) api-testing 技能；处理 `packages/web/` 中的文件时，它可以加载 component-patterns 技能。

你也可以按文件模式而不是按放置位置来限定技能。[`paths` frontmatter 字段](https://code.claude.com/docs/en/skills#frontmatter-reference)接受 glob 模式，Claude 处理匹配的文件时会自动加载该技能。对于放在仓库根目录 `.claude/skills/` 但只适用于某些文件的技能，例如限定在 `**/migrations/**` 的数据库迁移技能，可以用这种方式。

关于创建和组织技能的更多内容，见[技能](https://code.claude.com/docs/en/skills.md)。

### 让技能保持可发现

技能分散在许多目录中时，Claude 从中挑选的列表可能变得很大。Claude 通过读取每个已发现技能的名称和描述来挑选技能，只有被选中技能的完整内容才会加载进上下文。本节讲如何让这个列表保持精简。

哪些技能在范围内取决于你从哪里启动 Claude：

* **从 `packages/api/` 这样的子目录启动**：该目录、直至仓库根的每一级祖先目录，以及用户级和企业级的技能
* **从仓库根目录启动**：根技能，加上 Claude 在会话过程中接触到的每个子目录的技能，可能累积到数百个
* **[用 `--add-dir`](#grant-access-across-packages-or-repositories)添加同级目录后**：该同级目录的技能也会加载。`additionalDirectories` 设置只授予文件访问，不加载技能

名称总会加载，但[技能很多时，有些技能会完全失去描述](https://code.claude.com/docs/en/skills.md#skill-descriptions-are-cut-short)，这可能抹掉 Claude 用来判断技能是否适用的关键词。让描述保持简短，并以请求中会出现的词开头，例如「在 `packages/api/` 中编写或修改测试」。

对于许多目录共享的技能，例如 PR 约定或部署检查清单，把它们放在仓库根目录的 `.claude/skills/` 中，这样从任何启动目录都能加载。当共享技能需要自己的版本历史，或必须跨仓库工作时，改用[插件](https://code.claude.com/docs/en/plugins/overview.md)打包。插件技能使用 `plugin-name:skill-name` 命名空间，因此永远不会与按目录的技能冲突。平台团队可以在一处对它们做版本管理和更新。

要找出哪些技能未被使用，启用 OpenTelemetry 的[日志导出器](https://code.claude.com/docs/en/monitoring-usage.md)，并设置 `OTEL_LOG_TOOL_DETAILS=1`，让技能名称被原样记录而不是脱敏。[`skill_activated` 事件](https://code.claude.com/docs/en/monitoring-usage#skill-activated-event)在 `skill.name` 属性中记录每次调用，`invocation_trigger` 记录它是由命令、Claude 还是嵌套技能调用的，据此可以知道该合并或停用哪些技能。

## 分层不再适用时集中管理约定

随着代码库增长，按目录的 CLAUDE.md 文件可能变得难以治理。约定会漂移，文件会过时，根文件也没人负责。解决这个问题通常落在维护仓库 Claude Code 配置的团队身上，而不是各个在自己区域工作的开发者。

把约定和参考内容从总是加载的 CLAUDE.md 移到按需加载的机制中：

* [技能](https://code.claude.com/docs/en/skills.md)：Claude 只在任务相关时加载的参考材料
* [插件](https://code.claude.com/docs/en/plugins/overview.md)：由平台团队集中维护、可以通过[受管设置给所有人安装](https://code.claude.com/docs/en/plugins/org.md#pre-install-and-require-plugins)的带版本技能、钩子和命令包
* [MCP 服务器](https://code.claude.com/docs/en/mcp.md)：如果你的组织已经在仓库上运行代码搜索或 RAG 索引，把它暴露成 MCP 工具，让 Claude 查询它而不是直接读文件

关于平台团队如何集中强制执行这些设置，见[由服务器管理或由端点管理的设置](https://code.claude.com/docs/en/server-managed-settings.md#choose-between-server-managed-and-endpoint-managed-settings)。

### 在会话开始时推荐合适的插件

一旦约定放进插件，在一个不熟悉的代码树区域启动 Claude 的队友就无从得知该区域负责人维护的是哪个插件。[`SessionStart` 钩子](https://code.claude.com/docs/en/hooks#sessionstart)可以补上这个缺口，因为 Claude Code 会把钩子打印到标准输出的纯文本加到第一条提示之前的 Claude 上下文中。

例如，你可以写一个脚本，从[钩子输入](https://code.claude.com/docs/en/hooks.md#common-input-fields)中读取启动目录，在提交到仓库的「路径到插件」映射中查找它，然后打印推荐内容，让 Claude 在第一次回复中转达。编写和注册钩子见[用钩子自动化操作](https://code.claude.com/docs/en/hooks-guide.md)。

## 综合配置

下面的组合配置使用 monorepo 布局。同样的文件也适用于大型单树中的任何子目录。每个子目录的 `.claude/settings.json` 必须自包含，而不是叠加在根文件之上。

这个例子把 `worktree`、`additionalDirectories` 和 `Read` 拒绝规则一起提交到 `.claude/settings.json`，让 `packages/api/` 中的每位开发者都得到相同的同级访问、稀疏路径和排除设置。下面是 `packages/api/` 已提交的按区域设置：

```json packages/api/.claude/settings.json
{
  "worktree": {
    "sparsePaths": [
      ".claude",
      "packages/api",
      "packages/shared"
    ],
    "symlinkDirectories": [
      "node_modules"
    ]
  },
  "permissions": {
    "additionalDirectories": [
      "../shared"
    ],
    "deny": [
      "Read(./**/dist/**/*)",
      "Read(./**/build/**/*)"
    ]
  }
}
```

因为这个会话从 `packages/api/` 启动，同级包的 CLAUDE.md 文件本来就在范围之外，所以这里不需要 `claudeMdExcludes`。如果你也会从根目录启动会话，就把它加到仓库根目录的 `.claude/settings.local.json` 中。

`additionalDirectories` 条目在你直接从 `packages/api/` 启动 Claude 时生效。在这个会话创建的工作树内部，工作目录是工作树根目录，所以这个设置文件不会加载。同级包在工作树内本来就能访问，但拒绝规则需要第二份副本放在仓库根目录的 `.claude/settings.json` 中，工作树会话才能用上，正如[工作树设置说明](#check-out-only-the-directories-you-need)所述：

```json .claude/settings.json
{
  "permissions": {
    "deny": [
      "Read(./**/dist/**/*)",
      "Read(./**/build/**/*)"
    ]
  }
}
```

配置完成后，仓库具有如下布局：

```text
monorepo/
  CLAUDE.md
  .claude/settings.json                           # 工作树会话的拒绝规则
  packages/
    api/
      CLAUDE.md
      .claude/settings.json                       # worktree、additionalDirectories、拒绝规则
      .claude/skills/api-testing/SKILL.md
    web/
      CLAUDE.md
      .claude/skills/component-patterns/SKILL.md
    shared/
      CLAUDE.md
```

有了这套配置，从 `packages/api/` 启动 Claude 时会：

* 加载根 CLAUDE.md 和 `packages/api/CLAUDE.md`，跳过 `packages/web/CLAUDE.md`
* 可以读写 `packages/api/` 和 `packages/shared/` 中的文件
* 跳过对 `packages/api/` 下 `dist/` 和 `build/` 中构建产物的读取
* 可按需使用 api-testing 技能
* 创建包含 `.claude/`、`packages/api/`、`packages/shared/` 和根级文件的工作树，且拒绝规则通过根设置文件作用于整个工作树

## 为跨包的改动限定范围并做计划

上面的配置控制 Claude 看到什么。当一次改动涉及多个包时，例如更新一个共享类型及其所有调用点，你如何限定和安排这项任务也会影响结果。

有两种技巧有助于让跨包改动保持一致：

* **在一个会话中把整个改动交给 Claude**：把共享改动及其调用点一起交出，能让每处改动背后的决策保持一致，而不是按包重新推导一遍
* **先计划再编辑**：先在[计划模式（plan mode）](https://code.claude.com/docs/en/permission-modes.md#analyze-before-you-edit-with-plan-mode)中做计划，Claude 会把计划写入文件。长时间的跨包会话会边进行边[压缩上下文](https://code.claude.com/docs/en/context-window.md#what-survives-compaction)。Claude Code 在每次压缩后重新注入计划文件，所以计划的留存不依赖对话历史

## 后续步骤

这套配置就位后，你可以继续完善它：

* 用[钩子](https://code.claude.com/docs/en/hooks-guide.md)，在 Claude 编辑文件后运行按目录的 linter 或类型检查器
* 阅读[有效管理成本](https://code.claude.com/docs/en/costs.md)，了解代码库规模如何影响 token 用量，以及在大范围推广前如何设置支出上限
* 阅读 Claude 博客上的 [Claude Code 在大型代码库中如何工作](https://claude.com/blog/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start)，了解本页按仓库配置之上的组织推广模式和负责模型
