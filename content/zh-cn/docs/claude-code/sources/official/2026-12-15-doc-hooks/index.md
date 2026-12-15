---
title: "文档：Hooks 参考"
linkTitle: "Hooks 参考"
date: 2026-12-15
originalTitle: "Hooks reference"
sourceUrl: "https://code.claude.com/docs/en/hooks"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, 安全, Agent 循环]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。图片下载到 images/。

**内容摘要**：Hooks 是在 Claude Code 生命周期特定节点自动执行的用户定义 shell 命令、HTTP 端点、MCP 工具调用、LLM 提示或 subagent，可在终端、IDE 扩展、Desktop 应用和 cloud sessions 运行；本页是事件 schema、配置选项、JSON 输入/输出格式以及 async hooks、HTTP hooks、MCP tool hooks 等高级功能的参考。配置分为 hook event、matcher group、hook handler 三层，可写在 ~/.claude/settings.json、项目 .claude/settings.json、.claude/settings.local.json、托管策略设置、插件 hooks/hooks.json 以及 skill 或 subagent 的 frontmatter 中。Hook handler 有 command、http、mcp_tool、prompt、agent 五种类型，事件触发时匹配的 hook 并行执行，若 prompt 或 agent hook 超过 12 个则同时运行 12 个、其余排队。command hook 通过 stdin 接收 JSON 输入，退出码 0 表示成功、2 阻止操作、其他退出码为非阻塞错误；默认超时对 command、http、mcp_tool 为 600 秒，prompt 为 30 秒，agent 为 60 秒。页面还说明用 async: true 在后台运行的 command hook 不能阻止或控制 Claude 行为，agent hook 为实验性且最多运行 50 turns，并警告 command hook 以用户完整权限执行 shell 命令。

**保留理由**：已收的 hooks-guide 聚焦常见用例和入门示例，本页补充完整的事件清单与各事件输入/输出 schema、决策控制字段、matcher 匹配规则、handler 字段、默认超时与退出码语义，以及 async/HTTP/MCP tool/prompt/agent hooks、工作区信任等配置与安全细节。
