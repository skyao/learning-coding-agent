---
title: "Pi 文档：扩展"
linkTitle: "扩展"
date: 2026-11-25
originalTitle: "Extensions"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/extensions.md"
altUrls: ["https://docs.pi.dev/latest/extensions"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制]
products: [pi]
updatedAt: "提交 c97567e53d（2026-12-16）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。2026-12-15 发现原文更新（提交 b6ec420980）：新增 `pi.appendUsage()`、`pi.registerPendingNamespace()`/`pi.getPendingNamespaces()` 与 `pi.getAllTools()` 的 `outputSchema` 说明；`codemode`、`deferred` 暴露方式改为在系统提示的 `codemode` 区列出（`deferred` 只列命名空间），命名空间说明可经 `api()` 读取，等待 pending namespace 的工具 `reachesTools` 可返回 `[]`；增补内置文件工具对常见错误路径拼写的重试和自动补全项的 `trigger` 字段，删去「内置工具剥离开头 `@`」的旧提示。2026-12-16 再次发现原文更新（提交 c97567e53d）：自定义工具字段与 `prepareLoadout` 钩子新增 `directCallError(name, loadout)`，用于改写模型直接调用本轮没有的工具时的错误文本（如提示从 codemode 脚本调用；本轮经 `tool_search` 激活的工具仍按未激活处理）；目录与 date 不改。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/extensions.md；文档站 docs.pi.dev/latest/extensions 由此生成。相对链接改为 GitHub 绝对地址；多个一级标题降为二级，其余标题相应降级。原文存为 original.md。待翻译。

**内容摘要**：扩展（Extensions）是 TypeScript 模块，可订阅生命周期事件、注册 LLM 可调用的自定义工具、添加命令、快捷键和 flag、通过 `ctx.ui` 与用户交互，并注册模型提供商、虚拟模型和 MCP 服务器。扩展运行在 Pi 进程内、拥有相同的操作系统权限，可读取提示、工具调用、文件、凭据和会话历史，因此只应加载可信来源；放在 `~/.pi/agent/extensions/` 或 `.pi/extensions/` 可自动发现并用 `/reload` 热重载，项目级扩展需项目被信任后才加载。文档按顺序给出：导入包（`@earendil-works/pi-coding-agent`、`pi-ai`、`pi-tui`、`typebox` 等）、写法（默认导出接收 `ExtensionAPI` 的工厂函数，经 jiti 加载故无需编译）、事件（输入、会话、agent、turn、tool_call/tool_result、provider 请求等）、`ExtensionContext` 和 `ExtensionAPI` 方法、自定义工具与渲染、工具暴露方式（`direct`、`model-only`、`codemode`、`deferred`、`hidden`）、嵌套工具调用、MCP 服务器、自定义 UI。另列出各模式下的行为（`tui`、`rpc`、`json`、`print`）、错误处理规则（如 `tool_call` 出错会阻止该工具）以及 `examples/extensions/` 下的示例索引。新版新增 `pi.appendUsage()` 记录子代理等会话消息未携带的模型用量，`pi.registerPendingNamespace()`/`pi.getPendingNamespaces()` 声明工具尚未到齐的命名空间，`pi.getAllTools()` 报告 `outputSchema`；`codemode` 与 `deferred` 工具改在系统提示的 `codemode` 区列出（后者只列命名空间），内置文件工具在按原样找不到路径时会尝试模型的常见拼写错误，自动补全项可带 `trigger` 字段。最新版又为自定义工具与 `prepareLoadout` 新增 `directCallError(name, loadout)` 钩子，可改写模型直接调用本轮不可用工具时的错误文本（例如提示从 codemode 脚本调用）。

**保留理由**：已收资料中最全的 Pi 扩展 API 参考，是「Pi 靠扩展而非内置功能实现权限闸门、计划模式、自定义压缩等」这一设计取向的具体技术依据。
