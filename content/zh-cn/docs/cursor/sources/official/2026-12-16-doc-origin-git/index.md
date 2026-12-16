---
title: "Origin 的克隆、推送与拉取"
linkTitle: "Origin Git 操作"
date: 2026-12-16
originalTitle: "Clone, push & pull"
sourceUrl: "https://docs.grok.com/build/agents-window/origin/git"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [产品形态, 运行环境, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Origin 支持标准 git，HTTPS 克隆地址为 `https://origin.cursor.com/{owner}/{repo}.git`，SSH 地址为 `git@origin.cursor.com:{owner}/{repo}.git`，SSH 公钥通过 `origin ssh-key add` 注册到 Origin 账户。首次连接需核对唯一的 ED25519 主机密钥指纹，OpenSSH 默认显示 SHA256 形式，旧客户端或 `ssh -o FingerprintHash=md5` 显示 MD5 形式，也可从 `https://origin.cursor.com/.well-known/ssh-known-hosts` 获取或配置 KnownHostsCommand。镜像自 GitHub 的仓库仍以 GitHub 为事实来源，`git push` 实际发往 GitHub；GitHub 不可用时可用 `origin push local` 将 `origin/*` 分支推送到 `/local`，该端点按仓库启用且只接受 `origin/<name>` 形式的 ref，GitHub 上名为 `origin` 或 `origin/...` 的分支不会被同步导入。HTTPS 首次操作前需执行 `origin auth login`，SSH 使用账户中注册的密钥认证；安装后若提示找不到 `origin`，需将 `~/.local/bin` 加入 PATH。

**保留理由**：记录 Origin 的 git 接入方式、SSH 主机密钥指纹、镜像仓库的推送行为以及 `origin push local` 的命名空间与启用限制。
