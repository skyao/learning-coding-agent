---
title: "从 workflows 迁移到 skills"
linkTitle: "Workflows 转 skills"
date: 2026-12-15
originalTitle: "Migrate from workflows to skills"
sourceUrl: "https://antigravity.google/docs/migration/workflows-to-skills/"
altUrls: ["https://antigravity.google/docs/migration/workflows-to-skills.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [扩展机制, 上下文工程]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，已翻译。

**内容摘要**：旧版 Antigravity workflows 已弃用，但当前仍可继续使用；新的 workflows 系统是 Dynamic Workflows，由 agent 编写并运行 Python 脚本编排多个 agent。Antigravity 于 2026 年 5 月采用 Agent Skills 开放标准，可在 Antigravity App 2.12.0 及以上版本运行 `/migrate-workflows` 自动迁移，或按手动指南把单文件 workflow 转为目录包 skill。自动迁移会扫描全局和 workspace 目录、生成带合规元数据的 `SKILL.md`，并把原 workflow 文件追加 `.bak` 存档。skills 采用渐进式上下文加载、支持多文件捆绑，旧 workflow 文件上限为 12,000 字符，同名时 skills 优先于 workflows。

**保留理由**：说明旧 workflows 弃用后的迁移路径，并列出 workflows 与 skills 在路径、加载方式、文件上限和优先级上的逐项对照。

---

从 workflows 迁移到 skills

学习如何将旧的 Antigravity workflows 迁移到现代的标准化 [Agent skills](https://antigravity.google/docs/skills)。

**workflows 的变更**

workflows 已弃用，新的 workflows 系统即将推出。你当前的 workflows 目前仍可继续工作。要将它们迁移到 **[Agent skills](https://antigravity.google/docs/skills)**，请在 Antigravity App 2.12.0 或更高版本中运行 [`/migrate-workflows`](#using-migrate-workflows)，或遵循[手动迁移指南](#manual-migration-guide)。

**提示**

新的 workflows 系统是 [Dynamic Workflows](https://antigravity.google/docs/dynamic-workflows)：agent 编写并运行一个 Python 脚本，在并行和串行阶段编排许多 agent。要保留旧 workflow 的分步指令，请按本页所述将其迁移为 skill。

## 为什么迁移到 skills？

workflows 最初在 Antigravity IDE 中作为单个 Markdown 文件引入，设计用于可重复的提示词序列。虽然对简单指令有效，但随着任务变复杂，单体文件带来了挑战。

2026 年 5 月，Antigravity 采用了 [Agent Skills](https://agentskills.io/home) 的开放行业标准。迁移到 skills 带来显著的架构与运营改进：

**渐进式上下文加载（Progressive context loading）**

skills 预先只将必要的元数据（名称和描述）加载到 agent 的上下文中。完整指令和参考资料按需加载，防止提示词膨胀。

**多文件目录捆绑（Multi-file directory bundling）**

与单文件 workflows 不同，skill 是一个目录包。你可以将可执行的辅助脚本、文档、示例 schema 和参考资产与 `SKILL.md` 放在一起。

**开放生态标准（Open ecosystem standard）**

skills 遵循跨平台 agent 规范，使你能够在 Antigravity IDE、Antigravity CLI 和其他兼容 agent 工具之间共享和复用 skills。

**子 agent 集成（Subagent integration）**

skills 可以直接从 skill 包中定义专门的系统提示词、指定工具要求，并将子任务委托给自定义子 agent。

* * *

## 对比：workflows 和 skills

| 特性 | 旧 Workflows（`.md`） | Agent Skills（`SKILL.md`） |
| --- | --- | --- |
| **规范（Specification）** | Antigravity 专有格式 | 开放 Agent Skills 标准（[agentskills.io](https://agentskills.io/home)） |
| **结构（Structure）** | 单个独立的 `.md` 文件 | 目录包（`<skill-name>/SKILL.md` + 资产） |
| **Workspace 路径（Workspace Path）** | `.agents/workflows/<name>.md` | `.agents/skills/<name>/SKILL.md` |
| **全局路径（Global Path）** | `~/.gemini/config/global_workflows/<name>.md` | `~/.gemini/config/skills/<name>/SKILL.md` |
| **上下文加载（Context Loading）** | 整个文件加载到提示词中 | **渐进式（Progressive）**：元数据预先索引；正文按需加载 |
| **捆绑资产（Bundled Assets）** | 不支持（所有内容必须放入一个提示词） | 支持（`scripts/`、`references/`、`examples/`） |
| **斜杠命令（Slash Commands）** | 支持（`/<workflow-name>`） | 支持（`/<skill-name>`） |
| **自主发现（Autonomous Discovery）** | 支持 | 支持（使用 description 增强语义匹配） |
| **文件大小限制（File Size Limit）** | 12,000 个字符 | 不限包大小；模块化多文件架构 |

* * *

## 自动迁移

Antigravity App 提供自动化迁移命令，它会发现你现有的 workflows 并将其转换为 skill 目录包。

### 使用 `/migrate-workflows`

`/migrate-workflows` 命令仅在 Antigravity App 2.12.0 及更高版本中可用，在 Antigravity CLI 或 Antigravity IDE 中不可用。如果不用 Antigravity App 进行迁移，请遵循[手动迁移指南](#manual-migration-guide)。

完成以下步骤自动迁移你的 workflows：

1. 打开 Antigravity App 2.12.0 或更高版本。
2. 运行迁移命令：
   
   ```prompt
   /migrate-workflows
   ```
   
3. agent 执行以下操作：
   * 扫描全局（`~/.gemini/config/global_workflows/` 和 `~/.gemini/config/workflows/`）和 workspace 级（`.agents/workflows/`）目录。
   * 解析每个 workflow 的 YAML frontmatter 和正文。
   * 为全局 workflows 搭建 `~/.gemini/config/skills/<workflow-name>/SKILL.md`，为 workspace workflows 搭建 `.agents/skills/<workflow-name>/SKILL.md`，并带有合规元数据。
   * 通过追加 `.bak` 归档原始 workflow 文件（例如 `deploy.md` 变为 `deploy.md.bak`）。
   * 立即激活新 skills，供斜杠命令和 agent 自主使用。

* * *

## 手动迁移指南

如果你更愿意手动迁移 workflows，或想把单体提示词重构为模块化 skill 包，请遵循以下步骤：

1. ### 创建 skill 目录
   
   在你的 workspace 或全局配置目录中，在 `skills/` 下创建以你的 workflow 命名的新文件夹：
   
   **Workspace Skill：**
   
   ```bash
   mkdir -p .agents/skills/deploy-staging
   ```
   
   **Global Skill：**
   
   ```bash
   mkdir -p ~/.gemini/config/skills/deploy-staging
   ```
   
2. ### 创建并填充 `SKILL.md`
   
   将现有 workflow Markdown 文件移动到新文件夹中的 `SKILL.md`：
   
   ```bash
   mv .agents/workflows/deploy-staging.md .agents/skills/deploy-staging/SKILL.md
   ```
   
3. ### 规范化 YAML frontmatter
   
   确保你的 `SKILL.md` 以标准 `name` 和 `description` frontmatter 字段开头。description 应清楚说明 skill 做**什么（what）** 以及 agent 应在**何时（when）** 使用它：
   
   ```yaml
   ---
   name: deploy-staging
   description: Deploys the current project build to the staging preview environment on App Engine. Use when testing staging releases or verifying PR previews.
   ---
   
   # Deploy Staging
   
   Follow these instructions to deploy the current build to staging...
   ```
   
4. ### （可选）提取脚本和资源
   
   如果你的 workflow 包含内嵌脚本、代码片段或冗长的参考文档，请将它们提取到专用子目录中，让 `SKILL.md` 保持精简：
   
   ```text
   .agents/skills/deploy-staging/
   ├── SKILL.md
   ├── scripts/
   │   └── deploy.sh
   └── references/
       └── staging-endpoints.json
   ```
   
   在 `SKILL.md` 中指示 agent 在需要时运行或检查这些文件，而不是在提示词中重复它们。
   
5. ### 验证迁移后的 skill
   
   在 Antigravity App 中直接调用该 skill：
   
   ```prompt
   /deploy-staging
   ```
   
   agent 会加载 skill 元数据并执行步骤。
   

* * *

## 迁移前后示例

### 迁移前：旧的单体 workflow

```markdown
---
name: build-and-test
description: Run test suites and verify build
---

Run the following checks sequentially:
1. First run `npm run check` to verify TypeScript and template integrity.
2. Next execute `npm run test` for unit tests.
3. If tests pass, run `npm run build` and report the generated bundle size.
```

### 迁移后：模块化 agent skill 包

```text
.agents/skills/build-and-test/
├── SKILL.md
└── scripts/
    └── verify-bundle.js
```

```markdown
---
name: build-and-test
description: Runs full validation suite including TypeScript checks, unit tests, and production build verification. Use before submitting changes.
---

# Build and Test Suite

Execute the project verification pipeline:

1. **Type & Template Diagnostics**:
   ```bash
   npm run check
   ```

2. **Unit Tests**:
   ```bash
   npm run test
   ```

3. **Production Build & Bundle Size Analysis**:
   ```bash
   npm run build
   node scripts/verify-bundle.js
   ```
```

## 常见问题

### 我的 workflows 会立即停止工作吗？

不会。你当前的 workflows 目前仍可继续工作。新的 workflows 系统即将推出，同时会有迁移到它的说明。在此期间，你可以继续使用 workflows，或将它们迁移到 skills。

### 我还能用斜杠命令调用迁移后的 skills 吗？

可以。你可以像旧 workflows 一样，在聊天中输入 `/<name>` 来调用位于 `.agents/skills/<name>/` 或 `~/.gemini/config/skills/<name>/` 的任何 skill。

### 如果同时有同名 workflow 和 skill 会怎样？

skills 优先于旧 workflows。如果 `.agents/skills/deploy/` 和 `.agents/workflows/deploy.md` 同时存在，Antigravity 执行 skill。

### 全局 skills 应该放在哪里？

将全局 skills 放在 `~/.gemini/config/skills/<skill-name>/SKILL.md`，使其在你的所有 workspace 中都可访问。

## 相关文档

浏览以下资源了解更多：

*   **[Agent skills 概览](https://antigravity.google/docs/skills)**：关于创建、配置和组织 skills 的完整指南。
*   **[自定义 agent 规则](https://antigravity.google/docs/ide/rules)**：学习如何定义持久的 workspace 和全局规则。
*   **[Antigravity CLI 插件和 skills](https://antigravity.google/docs/plugins?tab=cli)**：在 Antigravity CLI 中管理 skills。
