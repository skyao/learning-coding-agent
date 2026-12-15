---
title: "文档：迁移到 Claude Agent SDK"
linkTitle: "迁移到 Claude Agent SDK"
date: 2026-12-15
originalTitle: "Migrate to Claude Agent SDK"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/migration-guide"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [发布, 功能更新]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：Claude Code SDK 已更名为 Claude Agent SDK，文档也重新组织，反映 SDK 构建编程以外 AI 智能体的更广能力。迁移时 TypeScript/JavaScript 包从 `@anthropic-ai/claude-code` 换成 `@anthropic-ai/claude-agent-sdk`，Python 包从 `claude-code-sdk` 换成 `claude-agent-sdk`，并相应更新导入语句；package.json 版本范围示例从 `"^0.0.42"` 更新到 `"^0.3.0"`。Claude Agent SDK v0.1.0 引入破坏性变更：Python 的 `ClaudeCodeOptions` 改名为 `ClaudeAgentOptions`，系统提示词不再默认使用 Claude Code 的提示词，如需旧行为要显式请求 `claude_code` 预设。设置来源的默认值曾在 v0.1.0 短暂改为不加载文件系统设置后回退，当前省略 `settingSources` 会加载 user、project、local 设置；Python SDK 0.1.59 及更早版本将空列表视同省略选项，依赖 `setting_sources=[]` 前需升级。

**保留理由**：列出 SDK 更名后的包名与导入变更、v0.1.0 的破坏性变更及迁移代码示例，以及 settingSources 默认值和 Python 版本注意事项。

---

迁移到 Claude Agent SDK

> 将 Claude Code TypeScript 和 Python SDK 迁移到 Claude Agent SDK 的指南

## 概览

Claude Code SDK 已更名为 **Claude Agent SDK**，其文档也已重新组织。这一变化反映了该 SDK 在构建编程任务之外的 AI 智能体方面更广泛的能力。

改为从 OpenAI Agents SDK 迁移？[OpenAI Agents SDK 迁移配方](https://platform.claude.com/cookbook/claude-agent-sdk-04-migrating-from-openai-agents-sdk)通过一个完整的示例将每个原语映射到 Claude Agent SDK。

## 变更内容

| 方面 | 旧 | 新 |
| :- | :- | :- |
| **包名（TS/JS）** | `@anthropic-ai/claude-code` | `@anthropic-ai/claude-agent-sdk` |
| **Python 包** | `claude-code-sdk` | `claude-agent-sdk` |
| **文档位置** | Claude Code 文档 | Claude Code 文档 → 专门的 [Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview.md) 部分 |

## 迁移步骤

### 迁移 TypeScript 或 JavaScript 项目

**1. 卸载旧包：**

```bash
npm uninstall @anthropic-ai/claude-code
```

**2. 安装新包：**

```bash
npm install @anthropic-ai/claude-agent-sdk
```

**3. 更新导入：**

将所有导入从 `@anthropic-ai/claude-code` 改为 `@anthropic-ai/claude-agent-sdk`：

```typescript
// Before
import { query, tool, createSdkMcpServer } from "@anthropic-ai/claude-code";

// After
import { query, tool, createSdkMcpServer } from "@anthropic-ai/claude-agent-sdk";
```

**4. 更新 package.json：**

如果 `@anthropic-ai/claude-code` 仍列在你的 `package.json` 中，请将其替换为 `@anthropic-ai/claude-agent-sdk`，并同时更新版本范围，例如从 `"^0.0.42"` 改为 `"^0.3.0"`。

**5. 审查[破坏性变更](#breaking-changes)**

进行完成迁移所需的任何代码更改。

### 迁移 Python 项目

**1. 卸载旧包：**

```bash
pip uninstall -y claude-code-sdk
```

如果旧包未安装，pip 会打印 `WARNING: Skipping claude-code-sdk as it is not installed.`。这是预期行为，你可以继续下一步。

**2. 安装新包：**

```bash
pip install claude-agent-sdk
```

如果 `claude-code-sdk` 列在你的 `requirements.txt` 或 `pyproject.toml` 中，请将其替换为 `claude-agent-sdk`。

**3. 更新导入：**

将所有导入从 `claude_code_sdk` 改为 `claude_agent_sdk`：

```python
# Before
from claude_code_sdk import query, ClaudeCodeOptions

# After
from claude_agent_sdk import query, ClaudeAgentOptions
```

**4. 审查[破坏性变更](#breaking-changes)**

进行完成迁移所需的任何代码更改。

## 破坏性变更

> [!WARNING]
>
> 为了提高隔离性和显式配置，Claude Agent SDK v0.1.0 为从 Claude Code SDK 迁移的用户引入了破坏性变更。

### Python：ClaudeCodeOptions 更名为 ClaudeAgentOptions

**变更内容：** Python SDK 类型 `ClaudeCodeOptions` 已更名为 `ClaudeAgentOptions`。

**迁移：**

```python
# BEFORE (claude-code-sdk)
from claude_code_sdk import query, ClaudeCodeOptions

options = ClaudeCodeOptions(model="claude-opus-4-7", permission_mode="acceptEdits")

# AFTER (claude-agent-sdk)
from claude_agent_sdk import query, ClaudeAgentOptions

options = ClaudeAgentOptions(model="claude-opus-4-7", permission_mode="acceptEdits")
```

### 系统提示词不再默认启用

**变更内容：** SDK 不再默认使用 Claude Code 的系统提示词。

**迁移：**

```typescript TypeScript
import { query } from "@anthropic-ai/claude-agent-sdk";

// BEFORE (v0.0.x) - Used Claude Code's system prompt by default
const before = query({ prompt: "Hello" });

// AFTER (v0.1.0) - Uses minimal system prompt by default
// To get the old behavior, explicitly request Claude Code's preset:
const presetResult = query({
  prompt: "Hello",
  options: {
    systemPrompt: { type: "preset", preset: "claude_code" }
  }
});

// Or use a custom system prompt:
const customResult = query({
  prompt: "Hello",
  options: {
    systemPrompt: "You are a helpful coding assistant"
  }
});
```

```python Python
from claude_agent_sdk import query, ClaudeAgentOptions
import asyncio


async def main():
    # BEFORE (v0.0.x) - Used Claude Code's system prompt by default
    async for message in query(prompt="Hello"):
        print(message)

    # AFTER (v0.1.0) - Uses minimal system prompt by default
    # To get the old behavior, explicitly request Claude Code's preset:
    async for message in query(
        prompt="Hello",
        options=ClaudeAgentOptions(
            system_prompt={"type": "preset", "preset": "claude_code"}  # Use the preset
        ),
    ):
        print(message)

    # Or use a custom system prompt:
    async for message in query(
        prompt="Hello",
        options=ClaudeAgentOptions(system_prompt="You are a helpful coding assistant"),
    ):
        print(message)


asyncio.run(main())
```

### 设置源默认值

该默认值曾在 v0.1.0 中短暂改为不加载任何文件系统设置，随后又回退，因此无需迁移操作。

**当前行为：** 在 `query()` 上省略 `settingSources` 会加载用户、项目和本地文件系统设置，与 CLI 一致。这包括 `~/.claude/settings.json`、`.claude/settings.json`、`.claude/settings.local.json`、CLAUDE.md 文件和自定义命令。

要在与文件系统设置隔离的情况下运行，请传入 `settingSources: []`，或在 Python 中传入 `setting_sources=[]`。参见[使用 settingSources 控制文件系统设置](https://code.claude.com/docs/en/agent-sdk/claude-code-features.md#control-filesystem-settings-with-settingsources)了解每个源会加载什么。

对于 CI/CD 流水线、已部署应用、测试环境和多租户系统，隔离尤其重要，因为本地自定义不应泄漏进来。

> [!NOTE]
>
> Python SDK 0.1.59 及更早版本将空列表视同省略该选项，因此在依赖 `setting_sources=[]` 之前请先升级。参见[settingSources 不控制什么](https://code.claude.com/docs/en/agent-sdk/claude-code-features.md#what-settingsources-does-not-control)了解即使 `settingSources` 为 `[]` 也会读取的输入。

## 后续步骤

* 浏览 [Agent SDK 概览](https://code.claude.com/docs/en/agent-sdk/overview.md)了解可用功能
* 查看 [TypeScript SDK 参考](https://code.claude.com/docs/en/agent-sdk/typescript.md)获取详细 API 文档
* 查看 [Python SDK 参考](https://code.claude.com/docs/en/agent-sdk/python.md)获取 Python 特定文档
* 了解[自定义工具](https://code.claude.com/docs/en/agent-sdk/custom-tools.md)和 [MCP 集成](https://code.claude.com/docs/en/agent-sdk/mcp.md)
