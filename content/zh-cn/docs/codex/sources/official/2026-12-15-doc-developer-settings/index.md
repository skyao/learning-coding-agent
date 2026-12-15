---
title: "Codex 文档：开发者设置"
linkTitle: "开发者设置"
date: 2026-12-15
originalTitle: "Developer settings"
sourceUrl: "https://learn.chatgpt.com/docs/developer-settings"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [产品形态, 扩展机制, 协作流程]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。原文按 codex-surface 以 ContentModeSwitch 标签分成 web、app、cli、ide 四个区块，原文存档保留了这些标签，翻译时需按四个界面分节呈现。待翻译。

**内容摘要**：页面按 Web、桌面 app、CLI 和 IDE extension 四种界面分别说明 Codex 的开发者设置。Web 上在 ChatGPT settings 中管理产品与工作区偏好，云任务运行于受管环境且不读取本地 Codex 配置文件；app 设置涵盖项目与终端行为、Code review 的 Inline/Detached 交付、IDE extension 同步、agent 配置、Git、Integrations and MCP，以及需开启 Enable full CDP access 的 Browser developer mode。CLI 从 ~/.codex/config.toml 读取个人默认值并可在受信任项目或子文件夹用 .codex/config.toml 覆盖，页面列出 /status、/debug-config、--strict-config 等检查命令，单次运行的 --model、--profile、--config 等覆盖方式，命令行与 --config 高于项目、profile、用户、系统和内置设置的优先级，以及 /tui、/model、/permissions 等 TUI 命令。IDE extension 分为共享的 Codex settings（读取 config.toml）和 VS Code 兼容编辑器的 Editor settings（使用 chatgpt.* 键），页面给出打开设置的步骤和含默认值的编辑器设置表。

**保留理由**：官方集中说明 Codex 在 Web、桌面 app、CLI、IDE extension 各面的设置入口、配置层与覆盖优先级，并附 CLI 检查命令、TUI 命令和 IDE 编辑器设置默认值表。
