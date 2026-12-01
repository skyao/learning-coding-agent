---
title: "Pi 文档：会话与上下文"
linkTitle: "会话与上下文"
date: 2026-11-30
originalTitle: "Sessions and Context"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/sessions.md"
altUrls: ["https://docs.pi.dev/latest/sessions"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-01
tags: [上下文工程]
products: [pi]
updatedAt: "提交 9063e9d1f0（2026-11-30）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/sessions.md；文档站 docs.pi.dev/latest/sessions 由此生成。相对链接改为 GitHub 绝对地址；唯一的一级标题降为普通文本。原文存为 original.md。待翻译。

**内容摘要**：Pi 把对话保存为会话，活动分支为下一次模型请求提供历史；除非使用 `--no-session` 否则自动保存，`--continue` 打开当前目录最近的会话，`--resume` 或 `/resume` 打开会话选择器，`/new` 新建会话。每个会话记录创建时的工作目录且不会改变，目录不存在时交互模式让用户选择 Continue、Fork 或 Cancel。会话以树形存储：`/tree` 在同一文件内移动，`/fork` 从更早的用户消息创建新会话，`/clone` 把活动分支复制成新会话，离开分支时 Pi 可生成摘要附到所进入的分支。接近模型上限时 Pi 通常自动压缩（compaction）旧历史，加入摘要并保留最近消息，不删除原会话内容，也可用 `/compact` 手动触发；会话默认存放在 `~/.pi/agent/sessions/` 并按工作目录分组，`/export` 导出 HTML 或 JSONL，`/share` 上传（有 Radius 认证时用 Radius artifact，否则用私有 GitHub gist），`/bug` 可生成私有问题报告。

**保留理由**：从用户视角说明会话树、分支与压缩的操作语义，与 SDK 文档中的 `SessionManager` 对应，是 Pi 会话模型的一手说明。
