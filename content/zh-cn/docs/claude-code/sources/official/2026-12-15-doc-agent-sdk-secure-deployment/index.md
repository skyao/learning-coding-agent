---
title: "文档：安全部署 AI 智能体"
linkTitle: "安全部署 AI 智能体"
date: 2026-12-15
originalTitle: "Securely deploying AI agents"
sourceUrl: "https://code.claude.com/docs/en/agent-sdk/secure-deployment"
author: "Anthropic"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [安全, 运行环境]
products: [claude-code]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：直接下载页面的 Markdown 版（地址加 `.md`）；删去开头的 agent 说明 frontmatter 和「Documentation Index」引用块，唯一的一级标题降为普通文本。原文存为 original.md。

**内容摘要**：文档讨论如何通过隔离、凭据管理和网络控制来安全部署 Claude Code 与 Agent SDK，威胁模型聚焦于内容中嵌入指令造成的 prompt injection 和模型错误。内置安全措施包括权限系统、`default` 模式下删除工作目录等关键路径需审批、网页搜索结果摘要化以及沙箱模式。隔离技术按强度和开销对比 sandbox runtime、Docker 容器、gVisor 与 Firecracker/QEMU 虚拟机：sandbox-runtime 用 Linux `bubblewrap` 或 macOS `sandbox-exec` 并自带代理，但共享宿主内核且默认不检查 TLS；gVisor 通过 `runsc` 拦截系统调用，简单系统调用约慢 2 倍、文件 I/O 可达 10-200 倍；Firecracker 可在 125ms 内启动且内存开销低于 5 MiB。凭据管理推荐在安全边界外运行代理，通过 `ANTHROPIC_BASE_URL` 或 `HTTP_PROXY`/`HTTPS_PROXY` 路由，也可用自定义工具或 TLS 终止代理，并提到 Node.js `fetch()` 需 Node 24+ 的 `NODE_USE_ENV_PROXY=1`。最后给出只读挂载代码、排除敏感文件和可写位置等文件系统配置建议。

**保留理由**：汇总沙箱运行时、容器、gVisor 与微虚拟机等隔离方案的配置和性能数据，以及凭据代理和文件系统加固的具体做法。
