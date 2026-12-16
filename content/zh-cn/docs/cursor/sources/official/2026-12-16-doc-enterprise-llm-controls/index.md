---
title: "LLM 安全与控制"
linkTitle: "LLM 安全与控制"
date: 2026-12-16
originalTitle: "LLM safety and controls"
sourceUrl: "https://docs.grok.com/build/agents-window/enterprise/llm-safety-and-controls"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全, 上下文工程, 扩展机制]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：文档把管理 AI agent 行为的方法分为两类：确定性的安全控制（终端命令限制、enforcement hooks、审批流程、沙箱）和非确定性的 LLM steering（Rules、Commands、MCP 等上下文与工作流引导）。Grok Build 默认在执行任何终端命令前要求批准；在 Grok Build 3.6 及以上，用户可在 Auto-review（默认）、Allowlist 和 Run Everything 模式中选择，Auto-review 会运行允许列表中的命令、在可能时沙箱化 shell 命令并用 LLM 分类器判断其余调用。文档说明 `.cursorignore` 不是安全边界，用户仍可手动读取被忽略文件，终端命令和 MCP 工具也能读取，并提供 `.cursor` 目录保护（Enterprise）和浏览器来源控制（Enterprise）等 dashboard 配置。此外还描述了通过 endpoint DLP 监控 `*.cursor.sh` 流量、用 hooks 实现 DLP 以及第三方 DLP 集成的做法；Rules 分 User、Project、Team 三个作用域，但只是建议而非保证。

**保留理由**：记录了安全控制与 LLM steering 的分工、run mode 版本门槛与默认值、敏感文件/DLP 机制及各控制手段的边界。

---

LLM 安全与控制

AI 模型可能表现出意外行为。控制 agent 能做什么，设置安全护栏（safety guardrails），并引导 LLM 的行为朝向你期望的结果。

## 理解模型行为

LLM 根据概率分布生成文本，而不是从数据库检索事实或执行确定性逻辑。对相同的输入，它们可能产生不同的输出，编造看似合理但实际错误的事实或代码，并会受精心构造的提示词影响（提示词注入，prompt injection）。

你不能指望 LLM 总是做出安全决策。相反，你需要结合两种方法：对 agent 能做什么施加硬性边界的**安全控制（security controls）**，以及引导 LLM 行为取得更好结果的**引导机制（steering mechanisms）**。

要更深入了解 LLM 的工作原理，见 [AI 模型如何工作](https://docs.grok.com/build/agents-window/learn/how-ai-models-work)。

## 安全的两种方法

Grok Build 提供两种互补的方法来管理 AI agent 的行为：

**安全控制（确定性执行，deterministic enforcement）**：无论 LLM 建议什么，都会阻止危险操作的硬性边界。这些包括终端命令限制、拒绝操作的执行钩子（enforcement hooks）、审批工作流和沙箱隔离（sandboxing）。安全控制是防止 agent 有害行为的首要防线。

**LLM 引导（非确定性指导，LLM steering）**：通过塑造上下文和可用操作来引导 LLM 表现得更好的机制。这些包括向提示词添加指令的规则（Rules）、提供可复用工作流的命令（Commands），以及丰富 agent 知识的集成。引导能提升 agent 质量，但不能保证防止有害行为。

两种方法要一起使用。安全控制提供安全网。引导则从源头上减少 agent 尝试问题操作的频率。

## 安全控制

这些确定性控制对 agent 能做什么施加硬性边界。无论 LLM 建议什么，它们都会生效。

### 终端命令限制

默认情况下，Grok Build 在执行任何终端命令前都要求你批准。这可以防止破坏性命令（删除文件、删除数据库）、暴露敏感数据的命令以及产生意外副作用的命令。

当 agent 想要运行命令时，你会看到一个提示，显示完整的命令。你可以批准并运行它、拒绝它，或在运行前修改它。

#### 自动批准的风险

你可以为终端命令启用自动批准，但要了解其中风险。agent 可能在你不知情的情况下运行破坏性命令，命令可能在你来得及审查前就已执行，而 bug 或提示词注入可能导致意外操作。

#### Run Mode 配置

Enterprise 团队可以在团队仪表板中配置 Run Mode 策略。在 Grok Build 3.6 及以上版本中，最终用户在**自动审查（Auto-review）**（默认）、**允许列表（Allowlist）**和**全部运行（Run Everything）**模式之间选择。**自动审查**会运行允许列表中的调用，在可能时对 shell 命令进行沙箱隔离，并将其余调用交给 LLM 分类器，由分类器根据安全性和调用与用户意图的匹配程度返回允许或阻止。你可以创建无需批准的 commands 允许列表，例如 `npm install`、`pip install`、`cargo build` 或 `make test`。

允许列表是尽力而为的，不是安全边界。有决心的 agent 或提示词注入可能绕过它。始终将允许列表与钩子等其他安全控制结合使用。

详见 [Run Modes](https://docs.grok.com/build/agents-window/agent/security/run-modes#run-mode) 和 [Agent Security](https://docs.grok.com/build/agents-window/agent/security)。

### 执行钩子

钩子（hooks）让你在 agent 循环的关键点运行自定义逻辑。

* 提交提示词前：在提示词发送给 LLM 前扫描其中的敏感数据。阻止包含 API 密钥或凭据、个人可识别信息（PII）或专有信息的提交。
* 读取文件前：在 agent 读取文件前扫描文件。对包含密钥的配置文件、数据库或日志中的 PII，或专有算法进行脱敏（redact）或阻止访问。
* 代码生成后：在生成的代码写入磁盘前进行扫描。检查安全漏洞（SQL 注入、XSS）、可能引发知识产权问题的受许可代码，或代码中的 API 密钥和凭据。
* 终端执行前：阻止危险命令或将它们路由到审批工作流。例如，阻止所有 `git push` 命令、要求任何 `sudo` 命令都必须审批，或阻止数据库 `DROP` 语句。

#### 示例：阻止 git 命令

此钩子拦截 shell 命令并阻止直接使用 git，引导用户改用 GitHub CLI：

```bash
#!/bin/bash
input=$(cat)
command=$(echo "$input" | jq -r '.command')

if [[ "$command" =~ git[[:space:]] ]]; then
    cat << EOF
{
  "permission": "deny",
  "userMessage": "Git command blocked. Please use gh tool instead.",
  "agentMessage": "Use 'gh' commands instead of raw git."
}
EOF
fi
```

#### 示例：对密钥脱敏

此钩子扫描文件内容中的 GitHub API 密钥，如发现则阻止访问：

```bash
#!/bin/bash
input=$(cat)
content=$(echo "$input" | jq -r '.content')

if echo "$content" | grep -qE 'gh[ps]_[A-Za-z0-9]{36}'; then
    cat << EOF
{
  "permission": "deny"
}
EOF
    exit 3
fi
```

完整文档和更多示例见 [钩子（Hooks）](https://docs.grok.com/build/agents-window/hooks)。

### 保护敏感文件

仓库中并非所有文件都应对 AI 可访问。配置文件、密钥和敏感数据都需要保护。

#### .cursorignore

`.cursorignore` 文件的作用类似于 `.gitignore`，但控制 Grok Build 可以访问什么。匹配 `.cursorignore` 中模式的文件会从以下范围排除：

* agent 读取文件
* 上下文选择

`.cursorignore` 不是安全边界。它是一个将文件排除在 AI 处理之外的便利功能，但是：

* 用户可以手动读取被忽略的文件
* agent 可能找到访问被忽略内容的方法
* 终端命令和 MCP 工具仍然可以读取被忽略的文件

真正的安全应使用文件系统权限或加密敏感数据。

详细语法见 [忽略文件](https://docs.grok.com/build/agents-window/reference/ignore-file)。

#### .cursor 目录保护

仓库中的 `.cursor` 目录包含项目特定的设置、规则和缓存文件。Enterprise 团队可以阻止 agent 修改此目录。

启用后，agent 不能：

* 修改 `.cursor/` 中的文件
* 删除 `.cursor/` 目录
* 更改 cursor 规则或设置文件

用户仍然可以手动编辑这些文件，但 agent 需要获得批准。

在[团队仪表板](https://docs.grok.com/build/agents-window/account/teams/dashboard)的「.cursor Directory Protection」下配置（仅 Enterprise）。

#### 浏览器来源控制

Enterprise 团队可以限制 agent 使用[浏览器工具](https://docs.grok.com/build/agents-window/agent/tools/browser)时可以导航到哪些网站。定义已批准域名的允许列表。试图访问其他来源的 agent 会被阻止。

在[团队仪表板](https://docs.grok.com/build/agents-window/account/teams/dashboard)的「Browser Controls」下配置（仅 Enterprise）。

### 与 DLP 工具集成

许多企业已有用于扫描敏感数据的数据防丢失（Data Loss Prevention，DLP）工具。你可以通过三种方式将 Grok Build 与 DLP 工具集成。

#### 端点 DLP 代理

大多数终端 DLP 软件可以检查 Grok Build 的网络流量。将 DLP 配置为监控发往 `*.cursor.sh` 域名的流量，扫描出站请求中的敏感模式，并在违反策略时阻止或告警。

网络 DLP 可能影响性能。代理相关考量见[网络配置](https://docs.grok.com/build/agents-window/enterprise/network-configuration)。

#### 基于钩子的 DLP

使用 Grok Build 的钩子功能实现自定义 DLP 逻辑：

**提交提示词前：**
在发送给 LLM 前扫描提示词中的敏感模式：

```bash
#!/bin/bash
input=$(cat)
prompt=$(echo "$input" | jq -r '.prompt')

# Check for API keys
if echo "$prompt" | grep -qE 'api[_-]?key.*[A-Za-z0-9]{32}'; then
    cat << EOF
{
  "continue": false,
  "userMessage": "Prompt contains what looks like an API key. Remove it and try again."
}
EOF
    exit 1
fi

# Allow if no sensitive data found
cat << EOF
{
  "continue": true
}
EOF
```

**代码生成后：**
在生成的代码写入磁盘前进行扫描：

```bash
#!/bin/bash
input=$(cat)
file_path=$(echo "$input" | jq -r '.file_path')
edits=$(echo "$input" | jq -r '.edits[].new_string')

# Check for hardcoded credentials
if echo "$edits" | grep -qE 'password.*=.*["\047][^"\047]+["\047]'; then
    # Send to your DLP API for analysis
    curl -X POST "https://dlp.yourcompany.com/scan" \
      -H "Content-Type: application/json" \
      -d "{\"content\":\"$edits\",\"file\":\"$file_path\"}"
    
    # Check API response and act accordingly
fi
```

#### 第三方 DLP 集成

从钩子调用现有 DLP 供应商的 API：

```bash
#!/bin/bash
input=$(cat)
content=$(echo "$input" | jq -r '.content')

# Send to DLP API
response=$(curl -s -X POST "https://dlp-api.company.com/analyze" \
  -H "Authorization: Bearer $DLP_API_TOKEN" \
  -H "Content-Type: application/json" \
  -d "{\"text\":\"$content\"}")

# Parse response
is_allowed=$(echo "$response" | jq -r '.allowed')

if [ "$is_allowed" = "true" ]; then
    cat << EOF
{
  "permission": "allow"
}
EOF
else
    violation=$(echo "$response" | jq -r '.violation_type')
    cat << EOF
{
  "permission": "deny",
  "userMessage": "Content blocked by DLP policy: $violation"
}
EOF
fi
```

这种方法可以让你在所有开发工具中集中管理 DLP 策略。

### 审批工作流

你可以配置 Grok Build，对每个 agent 操作都要求审批。用户可以将 agent 设置为在读取文件、编辑文件、运行终端命令或发起网络请求前始终询问。

然而，这种方法会显著拖慢开发体验。agent 完成任务需要多个操作，而每个操作都要求审批会让工作流变得繁琐。大多数团队转而选择用钩子自动阻止危险操作。

### 模型提供商安全

所有模型提供商（Anthropic、Google、SpaceXSI）都实现了过滤有害内容的安全系统。这些系统会拒绝请求有害信息的提示词、拒绝生成危险代码，并对输出进行安全过滤。

Grok Build 与提供商合作确保模型在部署给用户前符合安全标准。提供商持续评估模型的安全问题。然而，这些不是安全边界。安全系统可以被绕过或欺骗。始终通过钩子和访问策略实施你自己的控制。

### 沙箱化考量

Grok Build agent 默认在你的本地机器上运行。它们可以读取你能读取的文件、写入你能写入的文件、执行你能执行的命令，并访问你能访问的网络资源。

agent 与你的用户账户之间没有安全边界。如果你的账户可以删除文件，agent 也可以删除文件（默认需要批准）。

#### 沙箱选项

如果你需要更强的隔离，可在单独的 VM 中使用 Cloud Agents 运行 Grok Build，使用文件系统权限限制 Grok Build 进程能访问的内容，或在专用开发机器上运行 Grok Build 并限制其对生产系统的访问。

对大多数企业而言，内置的审批要求和钩子提供了足够的控制。

### 文件系统权限

为了进一步防御，使用文件系统权限保护敏感文件：

**限制对机密文件的访问：**

```bash
# Make secrets readable only by specific users
chmod 600 .env
chown app-user:app-user .env

# Or use separate directories with restricted access
chmod 700 /etc/app/secrets
```

**分离敏感仓库：**
将高度敏感的代码放在访问受限的独立仓库中。不要将这些仓库克隆到运行 Grok Build 的机器上。

**加密文件系统：**
对最敏感的数据，使用需要显式挂载的加密文件系统。不要在 Grok Build 有权访问的目录中挂载这些文件系统。

## LLM 引导

安全控制在 LLM 提出有害操作后将其阻止。引导机制则引导 LLM 在一开始就提出更好的建议。这些机制是非确定性的。它们改善结果，但不保证阻止。

### 规则

规则在每个请求前向 LLM 的上下文窗口添加指令。使用规则建立编码标准、强制架构模式、设置安全要求或定义项目特定约定。

规则在三个作用域生效：

**用户规则（User rules）**：适用于特定用户的所有项目。用于代码风格或偏好的库等个人偏好。

**项目规则（Project rules）**：适用于参与某个项目的所有人。用于命名约定或框架用法等项目特定标准。

**团队规则（Team rules）**：适用于你组织中的所有项目。用于安全要求或合规规则等公司级标准。

LLM 在生成回复时会看到所有适用的规则。它会尝试遵循这些规则，但规则是建议，不是保证。对于必须遵循的要求，请将规则与执行钩子结合使用。

配置与示例见 [规则](https://docs.grok.com/build/agents-window/rules)。

### 命令与工作流

命令封装可复用的提示词，agent 可以用 `/test` 或 `/deploy` 这样的斜杠命令调用。命令有助于在团队内标准化常见工作流。

**工作流（Workflows）**：创建多步骤流程，引导 agent 完成复杂任务。例如，`/security-review` 命令可以指示 agent 扫描 SQL 注入、检查暴露的密钥、验证输入净化，并生成安全报告。

**提示词库（Prompt libraries）**：为常见任务建立一组经过测试的提示词。这可以减少 agent 行为的差异并沉淀组织知识。

命令作用域为团队、项目或用户。团队管理员可以创建在全体开发者处出现的组织级命令。

配置与示例见 [命令](https://docs.grok.com/build/agents-window/help/customization/rules)。

### 通过 MCP 丰富上下文

模型上下文协议（Model Context Protocol，MCP）服务器让 agent 访问外部数据源。使用 MCP 拉取公司文档、查询内部 API、访问知识库，或与开发工具集成。

MCP 用 agent 原本没有的信息丰富其上下文。例如，MCP 可以提供对 API 规范的访问，以便 agent 生成正确调用内部服务的代码。

MCP 作用域为团队或用户。与钩子不同，MCP 不强制执行策略。它们提供信息，帮助 agent 做出更好的决策。

配置与示例见 [MCP 集成](https://docs.grok.com/build/agents-window/mcp)。
