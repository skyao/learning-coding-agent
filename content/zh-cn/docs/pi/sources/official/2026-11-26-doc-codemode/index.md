---
title: "Pi 文档：Codemode"
linkTitle: "Codemode"
date: 2026-11-26
originalTitle: "Codemode"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/codemode.md"
altUrls: ["https://docs.pi.dev/latest/codemode"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制, Agent 循环]
products: [pi]
updatedAt: "提交 d3a56cf947（2026-12-11）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。2026-12-15 发现原文更新（提交 d3a56cf947）：新增 `api(...)` 工具查询与「Find tools」小节，`codemode` 说明保持固定、可调用工具与命名空间移至系统提示的 `codemode` 区（`deferred` 只列命名空间，未连接且有工具的命名空间显示为 `connecting` 并最多等待一分钟），`codemode.inlineBudget` 默认从 3000 改为 0，工具名仅大小写或标点不同且唯一时可直接调用；目录与 date 不改。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/codemode.md；文档站 docs.pi.dev/latest/codemode 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。待翻译。

**内容摘要**：`codemode` 工具让模型写一段 JavaScript，在 QuickJS 沙箱中调用 Pi 的其他工具并运行非 LLM 模型（决策模型和图像模型）；只有脚本输出会进入模型，因此脚本可并行调用并先过滤大结果。沙箱没有 Node API、文件系统、网络和计时器，输出默认上限 `max_output_tokens` 为 10000，可通过首行 `// @options:` 设置 `timeout_ms`。全局对象包括 `tools.<name>(args)`、`text()`、`image()`、`store()`/`load()`、`api()`、`ALL_TOOLS`、`searchTools()`（BM25，默认 limit 8）、`describeTool()`、`describeNamespace()` 和 `models`；`models.classify()` 支持 `choice`、`score`、`bool` 三类问题，`models.generateImages()` 生成图像并可能耗时数分钟。`codemode` 工具说明保持固定，脚本可调用的工具和命名空间改列在系统提示的 `codemode` 区，`deferred` 工具只列命名空间、尚未注册工具的连接中命名空间显示为 `connecting`，对其工具的调用和点名该命名空间的查询最多等待一分钟；脚本用 `await api(...)` 查询命名空间签名、工具或搜索（紧凑 TypeScript），`api()` 以外仍可用 `searchTools()`、`describeTool()`、`describeNamespace()` 和 `ALL_TOOLS`。工具名大小写或标点不同但只指向一个工具时可直接调用（如 `tools.Bash`），列出的声明只占 `codemode.inlineBudget` 估算 token 预算（默认 0，原为 3000）；限制包括脚本 VM 内存 256 MB、一个 pi 进程内最多两个 codemode worker（`PI_CODEMODE_MAX_WORKERS` 可改）、`store` 单值最多 262144 字符、总计最多 1048576 字符，且脚本不能启动其他 `codemode` 脚本。

**保留理由**：说明 Pi 对「不内置 MCP / 工具调用」立场的演进后所采用的替代机制，给出 Codemode 的沙箱边界、全局 API 和资源上限等数字。
