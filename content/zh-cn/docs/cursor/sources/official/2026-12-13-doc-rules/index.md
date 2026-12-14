---
title: "Rules"
linkTitle: "Rules"
date: 2026-12-13
originalTitle: "Rules"
sourceUrl: "https://docs.grok.com/build/agents-window/rules"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-13
tags: [上下文工程]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：Rules 给 Agent 提供系统级指令，应用时放在模型上下文开头；分为项目级 `.cursor/rules`（`.mdc`）、用户级 User Rules、团队级 Team Rules 与 `AGENTS.md` 四类。项目 rule 用 `description`、`globs`、`alwaysApply` 三个字段组合出四种激活方式：总是附加、匹配文件才附加、由 agent 判断是否取用、只在 `@` 提及时生效。`@file` 引用不会把文件内容内联进提示，agent 需要时用工具去读，所以必须常驻的内容要直接写进 rule 正文。规则按 Team → Project → User 合并，冲突时前者胜，团队规则可设为强制；Terminal UI 只读 `.grok/rules/` 等目录下的 `*.md`、每次会话全文加载，不读 `.mdc`。

**保留理由**：把「何时注入上下文」拆成可组合的三个字段并给出明确优先级，是规则式上下文注入最清晰的实现说明；两界面的 `.mdc`/`.md` 差异也提示了扩展格式与产品面之间的耦合。

---

规则（Rules）

> [!NOTE]
> 另一界面
>
> 本页讲的是 Agents Window。终端 UI 见[终端 UI 中的 AGENTS.md 与规则](/build/features/project-rules)。

规则向 Agent 提供系统级指令。它们把提示词、脚本等打包在一起，便于在团队中管理和共享工作流。

Grok Build 支持四类规则：

**项目规则（Project Rules）** —— 存放在 .cursor/rules 中，纳入版本控制，作用域为你的代码库。

**用户规则（User Rules）** —— 对你的 Grok Build 环境全局生效。由 Agent（Chat）使用。

**团队规则（Team Rules）** —— 从仪表盘管理的团队级规则。在 Team 和 Enterprise 套餐中可用。

**AGENTS.md** —— markdown 格式的 agent 指令。是 .cursor/rules 的简单替代方案。

## 规则如何工作

大语言模型在两次补全之间不保留记忆。规则在提示词层面提供持久、可复用的上下文。

应用时，规则内容会被放在模型上下文的开头。这为 AI 在生成代码、理解编辑或协助工作流时提供一致的指导。

## 项目规则

项目规则以 `.mdc` 文件的形式放在 `.cursor/rules` 中，并纳入版本控制。它们通过路径模式限定作用域、被手动调用，或按相关性被包含。

用项目规则来：

* 承载关于你代码库的领域特定知识
* 自动化项目特定的工作流或模板
* 统一风格或架构决策

### 规则文件结构

每条规则是一个 `.mdc` 文件，文件名可以随意取。项目规则必须使用 `.mdc` 扩展名。`.cursor/rules` 中普通的 `.md` 文件会被规则系统忽略，因为它没有 frontmatter 来指定 `description`、`globs` 和 `alwaysApply`。终端 UI 对同一目录的处理方式不同：它读取 `.grok/rules/` 中的每个 `*.md` 文件，并为兼容起见读取 `.cursor/rules/` 和 `.claude/rules/` 中的 `*.md` 文件，每次会话都把每个文件完整加载。所以，放在 `.cursor/rules` 中的 `.md` 文件在 Agents Window 中被忽略、在终端 UI 中会被加载；而本页讲的 `.mdc` 规则正好相反：它们驱动 Agents Window，终端 UI 不读取它们。若想让规则在两个界面都生效，需要把规则以 `*.md` 形式复制到 `.grok/rules/`，或把内容写进 [AGENTS.md](#agentsmd)，两个界面都会读取后者。如果你偏好纯 markdown，就改用 [AGENTS.md](#agentsmd)。

```bash
.cursor/rules/
  react-patterns.mdc       # Recognized as a project rule
  api-guidelines.md        # Ignored (wrong extension)
  frontend/                # Organize rules in folders
    components.mdc
```

### 规则剖析

每条规则是一个带 frontmatter 元数据和内容的 markdown 文件。通过类型下拉框控制规则的适用方式，它会改变 `description`、`globs`、`alwaysApply` 这几个属性。

| 规则类型                    | 说明                                                                      |
| :--------------------------------------------------------- | :------------------------------------------------------------------------------- |
| `Always Apply`             | 应用于每个对话会话 |
| `Apply Intelligently`      | 由 Agent 根据 description 判断是否相关时 |
| `Apply to Specific Files` | 文件匹配指定的模式时 |
| `Apply Manually`           | 在对话中被 @ 提及时（例如 `@my-rule`） |

在底层，三个 frontmatter 字段相互作用，决定规则何时被包含：

| `alwaysApply` | `description` | `globs`  | 行为 |
| :------------ | :------------ | :------- | :------- |
| `true`        | —             | —        | 总是包含。globs 和 description 被忽略。 |
| `false`       | —             | 提供 | 当上下文中有匹配的文件时自动附加。 |
| `false`       | 提供      | 省略  | Agent 读取 description，在相关时引入该规则。 |
| `false`       | 省略       | 省略  | 仅当你在对话中用 `@` 提及该规则时才包含。 |

总是应用

```text
---
alwaysApply: true
---

- All source files must include the company copyright header
- When you are unsure about implementation details, read the relevant
  source files before proposing changes
- Never modify generated files in the `dist/` or `build/` directories
```

按文件模式自动附加

```text
---
globs: src/components/**/*.tsx
alwaysApply: false
---

- Use named exports, not default exports
- Co-locate styles in a module CSS file next to the component
- Keep components under 200 lines. Extract subcomponents into the same
  directory when a file grows beyond that
- Prefer composition over prop drilling. Pass children or render props
  instead of threading data through multiple layers
```

由 Agent 根据 description 选择

```text
---
description: RPC service conventions and patterns for the backend
alwaysApply: false
---

- Define each service in its own file under `src/services/`
- Always validate inputs at the service boundary before passing data
  to internal functions
- Return structured error objects with a `code` and `message` field,
  never throw raw strings
- Read `@service-template.ts` for the standard boilerplate before
  creating a new service
```

手动——仅通过 @ 提及

```text
---
alwaysApply: false
---

- Every database migration must have both `up` and `down` functions
  so it can be fully reversed
- Never alter a column type in-place. Add a new column, backfill,
  then drop the old one in a separate migration
- Read `@migration-template.sql` for the expected file structure
  before writing a migration
```

### 从规则中引用文件

规则内容按原样到达 Agent。像 `@migration-template.sql` 这样的文件提及只是告诉 Agent 去哪里找，Agent 在需要该内容时会用自己的工具读取该文件。文件内容不会被内联到提示词中，编辑器、Grok Build TUI 和 Cloud Agents 都是如此。任何必须始终处于上下文中的内容，要直接写进规则正文。

### Glob 模式示例

用 `globs` 把规则限定到特定文件或目录。多个模式用逗号分隔。

| 模式 | 匹配 |
| :------ | :------ |
| `*` | 任意单个文件名片段 |
| `**` | 任意数量的目录（递归） |
| `*.ts` | 根目录下所有 `.ts` 文件 |
| `**/*.ts` | 任意目录下所有 `.ts` 文件 |
| `src/**` | `src/` 下任意位置的所有文件 |
| `src/**/*.tsx` | `src/` 下任意位置的所有 `.tsx` 文件 |
| `docs/**/*.md, docs/**/*.mdx` | `docs/` 下的 `.md` 和 `.mdx` 文件（逗号分隔） |
| `tailwind.config.*` | 任意扩展名的 `tailwind.config` |

### 创建规则

创建规则有两种方式：

* **对话中的 `/create-rule`**：在 Agent 中输入 `/create-rule` 并描述你想要什么。Agent 会生成带正确 frontmatter 的规则文件，并保存到 `.cursor/rules`。
* **从定制页创建**：打开侧边栏中的 **定制（Customize）**，进入 **Rules**，点击项目旁边的 **New**。这会在 `.cursor/rules` 中创建一个新的规则文件。在定制页中你可以看到所有规则及其状态。

## 规则在两个界面上的差异

规则在每个界面上的工作方式不同。这是各界面真实存在的差异，不是文档漂移。

| | Agents Window | Terminal UI |
|---|---|---|
| 读取的文件 | `.cursor/rules` 中的 `.mdc` 文件 | `.grok/rules/` 中的 `*.md` 文件，外加为兼容而读取的 `.cursor/rules/` 和 `.claude/rules/` 中的 `*.md` 文件 |
| `.cursor/rules` 中的普通 `.md` | 忽略：没有 frontmatter 来携带 `description`、`globs` 或 `alwaysApply` | 读取 |
| `.cursor/rules` 中的 `.mdc` | 读取 | 不读取，因此为 Agents Window 编写的规则集需要以 `*.md` 复制到 `.grok/rules/` |
| 激活方式 | 四种规则类型：总是、按 `globs` 自动附加、由 Agent 根据 `description` 请求，或手动 | 每条规则每次会话都完整加载 |

## 最佳实践

好的规则是聚焦、可操作、有作用域的。

* 把规则控制在 500 行以内
* 把大规则拆成多条可组合的规则
* 提供具体示例或引用的文件
* 避免含糊的指导。像写清晰的内部文档那样写规则
* 在对话中重复相同提示词时复用规则
* 引用文件而不是复制其内容。这让规则保持简短，也避免它们随代码变化而过时。Agent 在需要时会读取被引用的文件，所以要告诉它去那里找什么

### 规则中应避免的内容

* **复制整份风格指南**：改用 linter。Agent 已经了解常见的风格约定。
* **记录所有可能的命令**：Agent 了解 npm、git、pytest 等常见工具。
* **为很少适用的边界情况添加指令**：让规则聚焦于你经常使用的模式。
* **重复代码库中已有的内容**：指向权威示例，而不是复制代码。

> [!TIP]
>
> 从简单开始。只有当你注意到 Agent 反复犯同一个错误时才添加规则。在你了解自己的模式之前，不要过度优化。

把规则提交到 git，让整个团队受益。当你看到 Agent 犯错时，更新规则。你甚至可以在 GitHub issue 或 PR 上标记 `@cursor`，让 Agent 帮你更新规则。

## 规则文件格式

每条规则是一个带 frontmatter 元数据和内容的 markdown 文件。frontmatter 元数据用于控制规则的适用方式，内容是规则本身。

```text
---
description: "This rule provides standards for frontend components and API validation"
alwaysApply: false
---

...rest of the rule content
```

如果 alwaysApply 为 true，规则会应用于每个对话会话。否则，规则的 description 会呈现给 Grok Build Agent，由它决定是否应用。

## 示例

**前端组件与 API 校验的标准**

这条规则为前端组件提供标准：

在 components 目录中工作时：

* 样式一律使用 Tailwind
* 动画使用 Framer Motion
* 遵循组件命名约定

这条规则为 API 端点强制校验：

在 API 目录中：

* 所有校验都使用 zod
* 用 zod schema 定义返回类型
* 导出由 schema 生成的类型

**Express 服务与 React 组件的模板**

这条规则为 Express 服务提供模板：

创建 Express 服务时，读取 `@express-service-template.ts` 并遵循其结构：

* 遵循 RESTful 原则
* 包含错误处理中间件
* 设置合适的日志

这条规则定义 React 组件的结构：

React 组件应遵循 `@component-template.tsx` 中的布局：

* Props 接口放在顶部
* 组件以具名导出
* 样式放在底部

**自动化开发工作流与文档生成**

这条规则自动化应用分析：

当被要求分析应用时：

1. 用 `npm run dev` 运行开发服务器
2. 从控制台获取日志
3. 建议性能改进

这条规则帮助生成文档：

按以下方式协助起草文档：

* 提取代码注释
* 分析 README.md
* 生成 markdown 文档

**在 Grok Build 中新增一项设置**

首先在 `@reactiveStorageTypes.ts` 中创建一个用于切换的属性。

在 `@reactiveStorageService.tsx` 的 `INIT_APPLICATION_USER_PERSISTENT_STORAGE` 中添加默认值。

对于 beta 功能，在 `@settingsBetaTab.tsx` 中添加开关，否则在 `@settingsGeneralTab.tsx` 中添加。普通复选框的开关可以用 `<SettingsSubSection>` 添加。其余写法参见文件中的其他示例。

```text
<SettingsSubSection
  label="Your feature name"
  description="Your feature description"
  value={
    vsContext.reactiveStorageService.applicationUserPersistentStorage
      .myNewProperty ?? false
  }
  onChange={(newVal) => {
    vsContext.reactiveStorageService.setApplicationUserPersistentStorage(
      "myNewProperty",
      newVal,
    );
  }}
/>
```

要在应用中使用，导入 reactiveStorageService 并使用该属性：

```javascript
const flagIsEnabled =
  vsContext.reactiveStorageService.applicationUserPersistentStorage
    .myNewProperty;
```

可以从各提供方和框架获得示例。社区贡献的规则可以在网上的众包合集和仓库中找到。

## 团队规则

Team 和 [Enterprise](/build/agents-window/enterprise) 套餐可以从 [Grok Dashboard](https://grok.com/dashboard/rules) 为整个组织创建并强制执行规则。管理员可以配置每条规则对团队成员是否为必需。

团队规则与其他规则类型并存，并优先应用，以确保组织标准在所有项目中都得到遵守。它们提供了一种有力的方式，无需每个人单独设置或配置，就能在整个团队中保持一致的编码标准、实践和工作流。

### 管理团队规则

团队管理员可以直接在 Grok Dashboard 中创建和管理规则：

\[图：空的团队规则仪表盘，团队管理员可在此添加新规则]

团队规则创建后会自动应用于所有团队成员，并显示在仪表盘中：

\[图：团队规则仪表盘，显示一条团队规则 React + GraphQL，对所有团队成员强制执行]

### 激活与强制执行

* **立即启用此规则（Enable this rule immediately）**：勾选后，规则在创建后立即生效。未勾选时，规则保存为草稿，直到你之后启用它才会应用。
* **强制执行此规则（Enforce this rule）**：启用后，该规则对所有团队成员为必需，无法在定制页中禁用。未强制执行时，团队成员可以在定制页的 **Team Rules** 下关闭该规则。

> [!NOTE]
>
> 默认情况下，未强制执行的团队规则可以被用户禁用。用 **强制执行此规则（Enforce this rule）** 来防止这一点。

### 格式与团队规则的应用方式

* **内容**：团队规则是自由格式文本。它们不使用项目规则的文件夹结构。
* **Glob 模式**：团队规则支持用 glob 模式限定文件范围。设置 glob 模式后（例如 `**/*.py`），规则只在上下文中有匹配文件时才应用。没有 glob 模式的规则应用于每个对话。
* **适用范围**：团队规则启用后（且未被用户禁用，除非已强制执行），会进入该团队所有仓库和项目中 Agent（Chat）的模型上下文。
* **优先级**：规则按以下顺序应用：**团队规则 → 项目规则 → 用户规则**。所有适用的规则都会被合并；指导内容冲突时，靠前的来源优先。

> [!NOTE]
>
> 有些团队把强制执行的规则作为内部合规工作流的一部分。这种做法受支持，但 AI 指导不应是你唯一的安全控制。

## 从仓库导入规则

规则本身不能被导入。要把 GitHub 仓库中的规则引入，需把它们打包进[插件（plugin）](/build/agents-window/plugins)并通过市场发布该插件：在 **定制（Customize）** 中用 **From GitHub Repository** 导入该仓库（仓库需要有 `.cursor-plugin/marketplace.json`），或把它添加为[团队市场](/build/agents-window/plugins#add-a-team-marketplace)，然后[安装插件](/build/agents-window/plugins#installing-plugins)。规则随插件一起到达，并与其他规则一起出现在定制页中。

## AGENTS.md

`AGENTS.md` 是一个用于定义 agent 指令的简单 markdown 文件。对于直截了当的用例，把它放在项目根目录，作为 `.cursor/rules` 的替代方案。

与项目规则不同，`AGENTS.md` 是普通的 markdown 文件，没有元数据或复杂配置。它非常适合需要简单、可读的指令、又不想承担结构化规则开销的项目。

Grok Build 支持项目根目录和子目录中的 AGENTS.md。

```text
Project Instructions

## Code Style

- Use TypeScript for all new files
- Prefer functional components in React
- Use snake_case for database columns

## Architecture

- Follow the repository pattern
- Keep business logic in service layers
```

### 改进

**支持嵌套 AGENTS.md**

子目录中的嵌套 `AGENTS.md` 支持现已可用。你可以把 `AGENTS.md` 文件放在项目的任意子目录中，处理该目录或其子目录中的文件时，它们会自动应用。

这样可以按你所处理的代码库区域，更细粒度地控制 agent 指令：

```bash
project/
  AGENTS.md              # Global instructions
  frontend/
    AGENTS.md            # Frontend-specific instructions
    components/
      AGENTS.md          # Component-specific instructions
  backend/
    AGENTS.md            # Backend-specific instructions
```

嵌套 `AGENTS.md` 文件中的指令会与父目录的指令合并，更具体的指令优先。

## 用户规则

用户规则是在 **定制（Customize）→ Rules** 中定义的全局偏好，适用于所有项目。它们由 Agent（Chat）使用，非常适合设置偏好的沟通风格或编码约定：

```text
Please reply in a concise style. Avoid unnecessary repetition or filler language.
```

## 常见问题（FAQ）

**为什么我的规则没有生效？**

检查规则类型。对于 `Apply Intelligently`，确保定义了 description。对于 `Apply to Specific Files`，确保文件模式与所引用的文件匹配。

**规则可以引用其他规则或文件吗？**

可以。按路径提及一个文件，例如 `@service-template.ts`，规则生效且 Agent 需要该内容时，它会用自己的工具读取该文件。文件不会被内联到提示词中，所以如果有些内容必须始终在上下文中，就把它粘贴到规则正文里。见[从规则中引用文件](#referencing-files-from-a-rule)。你也可以在对话中 @ 提及规则，手动应用它们。

**可以从对话中创建规则吗？**

可以，你可以让 agent 为你创建一条新规则。

**规则会影响 Tab 或其他 AI 功能吗？**

不会。规则不影响 Tab 或其他 AI 功能。

## 相关

* [规则帮助](/build/agents-window/help/customization/rules)
