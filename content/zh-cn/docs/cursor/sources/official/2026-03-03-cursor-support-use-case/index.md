---
title: "Cursor 技术支持团队如何使用 Cursor"
linkTitle: "技术支持团队的 Cursor 用法"
date: 2026-03-03
originalTitle: "How technical support at Cursor uses Cursor"
sourceUrl: "https://cursor.com/blog/cursor-support"
author: "Kody Fisher & Zach Hudson"
publisher: "Cursor"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-15
tags: [协作流程, 上下文工程, 扩展机制, 多智能体]
products: [cursor]
---

{{< source-info >}}

**收录说明**：直接下载 cursor.com 博客页，用 extract.py 抽取正文，删去导航、作者头像、日期与阅读时长行，图片下载到 images/；原文存为 original.md。

**内容摘要**：文中介绍 Cursor 技术支持团队的调查流程：在 Ask Mode 中从症状回溯产品行为，借助本地全代码库索引与 multi-root workspace 在同一会话中检索产品代码、文档和内部工具。通过 MCP 接入客户数据库、事件日志、Slack、工单平台、内部文档和账户管理服务，并用 Datadog MCP 拉取日志追踪、Notion MCP 对照 runbook、Linear MCP 生成升级工单。团队把常用步骤写成 slash commands（如 Create Support Ticket、Draft Customer Reply、Search for Known Issues、Search Logs）和带输入、输出格式与 guardrails 的 Skills/Rules，并用 LogInvestigator、KnownIssueMiner、TicketWriter、CustomerReplyDrafter 四个窄范围子 agent 并行调查后合并结果。文中称超过 75% 的 Cursor 支持交互通过 Cursor 完成，支持工程师吞吐提升 5–10x。

**保留理由**：提供内部支持工作流的一手细节：多仓库检索、多种 MCP 集成、命令/规则/skill 模板和子 agent 编排配置。

---

Cursor 技术支持团队如何使用 Cursor

Kody Fisher & Zach Hudson

支持调查本质上是研究问题，这就是为什么回应客户挑战中最慢的部分一直是收集正确的上下文。通过将代码、日志、团队知识和过往对话汇入单个 Cursor 会话，我们为大部分工作消除了这一瓶颈。

今天，超过 75% 的 Cursor 支持交互通过 Cursor 本身完成，支持工程师的吞吐量提升了 5–10 倍。与仅仅一年前相比，这带来了支持工程师所能做到的事情的阶跃式变化。

## 从代码库开始

我们在调查时通常从 Ask Mode 开始。我们把症状指给它，让它通过相关产品行为向后追溯。因为我们的完整代码库在本地可用，Cursor 可以在同一会话中对产品代码、文档和内部工具进行索引和使用语义搜索。

这正是多根工作区（multi-root workspace）发挥威力的地方。产品上下文几乎总是横跨多个仓库。回答用户的问题「为什么这个按钮被禁用了？」可能涉及前端逻辑、后端策略检查，以及描述预期行为的文档。我们将相关仓库放在同一个工作区中，这样这类问题就能在单个线程中得到解答。

## 用 MCP 集成支持来源

我们使用 MCP 服务器来检索上下文并将其带入调查。我们的支持工程师不再需要在多个工具中搜索来获取相关上下文，因为它就在 Cursor 中可用。

MCP 服务器允许我们集成：

- 包含客户信息的数据库，例如订阅层级、团队设置和隐私设置
- 包含所用服务、遥测错误和网络问题细节的流式事件日志
- 像 Slack 这样的沟通平台，其中充满有助于完善我们对客户如何与产品交互的理解的线程和对话。
- 工程工单平台，其中可能包含数十个各自运作方式不同的独特团队
- 包含操作手册（run book）和故障排除指南的内部文档服务
- 包含关键客户信息的账户管理服务，这些信息可能改变你接触客户时的语气

借助 Cursor 和 MCP 服务器，我们的支持工程师可以快速将必要信息直接拉入他们的代码库调查中。

### 确定故障发生的位置

当客户报告错误时，我们需要理解：他们遇到的问题是可复现的还是偶发的，以及 Cursor 究竟在哪里失败（客户端、API 边缘、下游依赖、认证）。Datadog MCP 让我们将相关日志和追踪直接拉入调查线程，从而开始缩小可能性范围。

### 追查类似案例

当新的支持工单进来时，该问题很可能已经被另一位客户或我们团队中的某个人见过。与你的支持平台集成以及 Slack 集成的 MCP 让我们可以直接搜索该上下文，并将最相关的线程带回调查中。我们先搜索硬标识符（错误字符串、请求 ID），如有需要再扩大范围，并寻找包含当前状态、临时解决方案和负责人的最新线程。

### 判断是否是 bug

许多调查归结为「bug 还是预期行为？」Notion MCP 让我们将相关操作手册拉入线程，将其与我们所看到的情况交叉对照，然后确认该行为，或以清晰得多的 bug 报告进行升级。

### 提交缺陷报告

当我们在 Cursor 中完成调查时，如果有些东西需要修复，我们已经收集了向工程团队提交工单所需的全部材料。Linear MCP 让我们获取所有这些上下文，并直接从同一个线程将其转化为格式化的升级请求。

### 文档更新

当多位客户遇到相同问题时，这通常表明我们需要改进文档。技术支持非常适合直接实施这类修复。我们只需在 Slack 中提及 @Cursor 并说明需要更新什么，云 agent 就会对我们的文档仓库发起一个 PR。

## 自动化流程

### 常用步骤的命令

我们对流程中最频繁重复的步骤使用斜杠命令（slash commands）：

### 创建支持工单（Create Support Ticket）↓↑

```
# Create Support Ticket
Create a Linear ticket for the reported bug or user issue.

## Format
- **Reporter Information:** Email, account ID, platform, app version
- **Summary:** Brief 1-2 sentence description
- **Expected vs Actual:** What should happen vs what happens
- **Steps to Reproduce:** Numbered list

## Notes
- Gather user info from logs before creating the ticket
- Include request IDs or trace IDs if available
- Link to related log queries or dashboards
- Default to Medium priority unless specified otherwise
```

### 起草客户回复（Draft Customer Reply）↓↑

```
# Draft Customer Reply
Draft a reply to the customer about their issue.

## Guidelines
- Use the public product name only
- Avoid internal service names, codenames, or infrastructure details
- Don't share internal error codes, file paths, or environment variables
- Stick to publicly documented features and standard troubleshooting steps

## When in doubt
Ask: "Could a customer discover this through normal product usage?"
If not, rephrase using general debugging approaches.
```

### 搜索已知问题（Search for Known Issues）↓↑

```
# Search for Known Issues
Search Slack to determine if an issue is already known.

## Workflow
1. Search with identifiers (ticket ID, error code, exact error message)
2. Narrow by channel and time range
3. Find threads with status, workaround, or owner info

## Output
- **Verdict:** Known / Possibly known / Not found
- **Best thread:** Permalink + summary
- **Next search:** Query to try if results are weak
```

### 搜索日志（Search Logs）↓↑

```
# Search Logs
Query Datadog logs for the specified request, user, or error.

## Common Patterns
- @requestId:{id} — find a specific request
- @userId:{id} or @email:{email} — find user activity
- status:error — filter to errors only
- service:{name} — filter by service

## Notes
- Always specify a time range (default: last 7 days)
- Field names vary by source—try multiple patterns
- Start broad, then narrow based on findings
```

### 针对重复模式的规则与技能（Rules and Skills）

我们使用规则（Rules）和技能（Skills）来自动化支持调查中的常见流程。

### 客户回复（安全且可操作）↓↑

```
# Skill: Customer reply (safe + actionable)

## Inputs I need
- Customer symptom (what they see)
- What we found (grounded summary)
- Next step/workaround (if any)
- 0–2 missing data points to request

## Output format
- Short acknowledgment
- What we found (no internal details)
- What to try next (numbered steps)
- If needed: two questions max (to unblock investigation)
- Close with what we'll do next on our side

## Guardrails
- Avoid internal implementation details and internal jargon
- Prefer concrete steps over speculation
- Keep it concise; optimize for "first useful reply"
```

### 起草高质量缺陷工单↓↑

```
# Skill: Draft a high-quality bug ticket

## Inputs I need
- Symptom (customer-visible)
- Time window
- Any IDs (request id, user/team id)
- Evidence snippets (sanitized)

## Output format
## Summary
## Expected vs Actual
## Steps to Reproduce
## Evidence
## Scope/Severity
## Suggested next debugging step

## Quality bar
- No vague language ("sometimes", "doesn't work") without a concrete condition
- No internal-only jargon in the title
- Redact customer-specific info unless explicitly approved
```

### 已知问题研究员（Slack + Notion）↓↑

```
# Skill: Known-issue researcher (Slack + Notion)

## Inputs I need
- Exact error text (or best approximation)
- Feature area keywords
- Time window (default: last 30 days)

## Workflow
- Search Slack first for exact phrases and identifiers.
- If results are weak, broaden with feature keywords and time filters.
- Search Notion for runbooks/FAQs for the same feature area.

## Output format
- Verdict: Known / Possibly known / Not found
- Best thread(s): 1–3 links with a one-line "why relevant"
- Workaround / mitigation (if present)
- Next search refinement: exact query to run next
```

### 并行运行步骤的子 agent

子 agent（subagent）让我们能够并行而非顺序地运行支持流程中的常见步骤。

- **LogInvestigator** 在 Datadog 中搜索故障点和支持证据。
- **KnownIssueMiner** 扫描 Slack 和 Notion 中先前的线程和临时解决方案。
- **TicketWriter** 将证据整理为完整的升级请求。
- **CustomerReplyDrafter** 撰写客户回复，剥离内部细节。

结果会合并为单个输出，由我们审阅并发送。

### 以下是一份可调整的子 agent 配置。关键在于每个 agent 都有窄范围、清晰输出和明确约束。↓↑

```
supportInvestigationPack:
  goal: >
    Produce a grounded investigation summary, a draft bug ticket,
    and a customer reply by running specialized agents in parallel.
  inputs:
    - customer_symptom
    - time_window
    - identifiers:
        request_id: ""
        user_or_team_id: ""
        error_text: ""
    - investigation_notes
  agents:
    - name: LogInvestigator
      focus: "Datadog: identify the most likely failure point and supporting evidence."
      output:
        - suspected_root_cause
        - strongest_evidence
        - disconfirming_checks
        - open_questions
    - name: KnownIssueMiner
      focus: "Slack/Notion: find prior art, current status, and workaround."
      output:
        - verdict
        - best_links
        - workaround
        - next_search_query
    - name: TicketWriter
      focus: "Write an engineering-facing bug ticket from evidence + notes."
      output:
        - title
        - summary
        - expected_vs_actual
        - steps_to_repro
        - evidence
        - suggested_next_debug_step
    - name: CustomerReplyDrafter
      focus: "Draft a customer reply: clear, safe, and actionable."
      constraints:
        - "Do not include internal implementation details."
        - "Ask for at most two missing data points."
      output:
        - reply_text
        - questions_for_customer
  final_assembler:
    merges:
      - LogInvestigator
      - KnownIssueMiner
      - TicketWriter
      - CustomerReplyDrafter
    produces:
      - investigation_summary
      - ticket_draft
      - customer_reply
```

## AI 原生的技术支持

通过组合这些工具，我们把代码研究直接带入技术支持流程。我们估计这使我们的团队相比传统方式（需要更多地在工具之间和团队之间跳转）效率最高可提升一个数量级。这种生产力提升使我们规模小（但不断成长）的支持工程师团队能够有效地支持我们快速扩张的用户群。

如果你有兴趣进一步了解如何将 Cursor 带入你的 CX 工作流，[请联系我们](https://cursor.com/)。
