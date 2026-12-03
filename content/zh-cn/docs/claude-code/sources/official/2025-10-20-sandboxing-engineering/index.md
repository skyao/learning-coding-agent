---
title: "超越权限提示：让 Claude Code 更安全、更自主"
linkTitle: "沙箱与网页版 Claude Code"
date: 2025-10-20
originalTitle: "Beyond permission prompts:making Claude Code more secure and autonomous"
sourceUrl: "https://www.anthropic.com/research/claude-code-sandboxing"
altUrls: ["https://www.anthropic.com/engineering/claude-code-sandboxing", "https://claude.com/resources/articles/beyond-permission-prompts-making-claude-code-more-secure-and-autonomous"]
author: "David Dworken, Oliver Weller-Davies"
publisher: "Anthropic"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-02
tags: [安全, 运行环境, 产品形态]
products: [claude-code]
updatedAt: "2026-10-18"
dateNote: "date 取页面元数据 article:published_time；claude.com 版本标注 2025-10-08。"
---

{{< source-info >}}

**收录说明**：直接下载网页，用 extract.py 抽取正文，删去页首的目录、发布信息、主题标签与相关文章。原地址 anthropic.com/engineering/claude-code-sandboxing 现重定向到 /research/ 下。claude.com 上有同题文章（标 2025-10-08），内容相同、措辞和小标题略有不同，按同一篇处理，只存工程博客版，地址记入 altUrls。原文存为 original.md。待翻译。

**内容摘要**：Claude Code 默认只读，修改文件或运行命令都需批准，持续点击会造成审批疲劳。Anthropic 基于操作系统级机制（Linux bubblewrap 与 macOS seatbelt）推出沙箱化的 bash 工具，同时提供文件系统隔离和网络隔离：仅允许读写当前工作目录，联网只能经由 unix domain socket 连到沙箱外的代理，代理按域名限制并处理新域名的用户确认。内部使用中沙箱使权限提示减少 84%；运行时以开源研究预览形式发布，用 /sandbox 启用。同时发布 Claude Code on the web，每个会话在云端隔离沙箱中运行，git 凭据和签名密钥不进入沙箱，所有 git 操作经自定义代理，代理校验作用域凭据和目标分支后再附加真实令牌。

**保留理由**：说明 Claude Code 沙箱的实现机制（OS 原语、文件系统加网络双重隔离、代理）以及云端版处理 git 凭据的方式，是权限与沙箱、运行环境两个维度的一手资料。
