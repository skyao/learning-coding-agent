---
title: "Pi 文档：Skills"
linkTitle: "Skills"
date: 2026-09-22
originalTitle: "Skills"
sourceUrl: "https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/skills.md"
altUrls: ["https://docs.pi.dev/latest/skills"]
author: "Pi 团队"
publisher: "Earendil"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [扩展机制]
products: [pi]
updatedAt: "提交 30cbe55a2c（2026-12-02）"
dateNote: "仓库文档不标发布日期，date 取该文件最后一次提交的日期。2026-12-15 发现原文更新（提交 30cbe55a2c）：frontmatter 字段表中 `allowed-tools` 的说明改为「实验性预批准工具列表（Pi 解析但忽略）」；目录与 date 不改。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库 packages/coding-agent/docs/skills.md；文档站 docs.pi.dev/latest/skills 由此生成。相对链接改为 GitHub 绝对地址；多个一级标题降为二级，其余标题相应降级。原文存为 original.md。待翻译。

**内容摘要**：文档说明 Pi 实现 Agent Skills 规范：启动时只把每个 skill 的名称、描述和路径加入系统提示词，匹配任务时模型才读取 `SKILL.md`。skill 是含 `SKILL.md` 的目录，可带 scripts、references、assets；`/skill:name` 可强制加载，`disable-model-invocation: true` 使其只能显式调用。Pi 也支持 `~/.agents/skills/` 和 `.agents/skills/`；名称最多 64 字符、描述最多 1024 字符，重名时保留先发现的并给警告；编辑后用 `/reload`。文档提醒项目 skill 可让模型运行脚本，先审查再授予项目信任。新版字段表还标明 `allowed-tools` 仅被 Pi 解析、并不生效。

**保留理由**：记录 Pi 的 skill 加载机制和与 Agent Skills 规范的兼容范围，是 Pi 与 Claude Code 等产品 skill 对比的一手依据。
