---
title: "sandbox.json 参考"
linkTitle: "sandbox.json"
date: 2026-12-13
originalTitle: "sandbox.json reference"
sourceUrl: "https://docs.grok.com/build/agents-window/reference/sandbox"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-13
tags: [安全, 运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本。

**内容摘要**：`sandbox.json` 配置沙箱行为：`~/.cursor/sandbox.json` 作用于本机所有 workspace，`<workspace>/.cursor/sandbox.json` 只作用于单个仓库且优先级更高，两文件合并后再叠加团队管理员策略与硬编码安全规则。顶层字段全部可选，`type` 默认 `"workspace_readwrite"`（另有只读与 `"insecure_none"`），`readBoundary` 默认 `"system"`，`networkPolicy.default` 默认 `"deny"`。网络允许与拒绝列表接受精确域名、通配符与 CIDR，deny 永远压过 allow，私有地址段与云元数据地址 `169.254.169.254` 默认拦截。合并顺序为 per-user < per-repo < team-admin < hardcoded，路径类取并集，限制性布尔值取 `true`；页面还列出始终写保护的路径与临时目录规则。

**保留理由**：这是权限模型里可审计的配置面：把文件读写边界、网络默认拒绝与多源策略合并规则写死成 schema，可用来对照其他 harness 的沙箱粒度与优先级设计。
