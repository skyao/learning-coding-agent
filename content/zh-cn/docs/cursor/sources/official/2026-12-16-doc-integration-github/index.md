---
title: "GitHub 集成"
linkTitle: "GitHub 集成"
date: 2026-12-16
originalTitle: "GitHub"
sourceUrl: "https://docs.grok.com/build/agents-window/integrations/github"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [扩展机制, 安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：Cursor GitHub App（在 GitHub 上仍显示为 Cursor）连接仓库供 Cloud Agents 和 Bugbot 使用，连接 GitHub.com 需要 Grok Build 管理员和 GitHub 组织管理员权限；一个 GitHub App 安装只能属于一个 Grok Build 账户或团队，被其他账户或团队占用时会报错 "GitHub installation is already connected to another Grok Build target."，同团队管理员可将成员个人连接的 organization 安装转移到团队。GitHub Enterprise Server 集成要求受支持的 GHES（推荐 v3.8 或以上）、GHES 管理员和 Grok Build 团队管理员权限，需放行指定的入站 IP 或代理访问 GitHub REST/GraphQL API，并在 dashboard 注册 Grok Build Enterprise App，带数据驻留的 GitHub Enterprise Cloud（`*.ghe.com`）以 `https://<subdomain>.ghe.com` 作为 base URL 注册。Organization 内的团队可把 GitHub 安装共享给其他团队，接收团队可使用全部仓库且用量计入该团队，但同一仓库只有一个团队能开启 Bugbot；撤销共享也会删除该团队的 Bugbot 设置。GitHub IP allow list 场景下可通过托管 egress 代理访问，但代理仅对多席位团队计划开放且需联系支持启用，Agent VM 内的 `gh` 或 GitHub API 请求不走代理；App 申请仓库访问、PR、Issues、Checks、Actions 等权限，Agent VM 内的 `git` 与 `gh` 使用更窄的 token 且不能 dispatch 或重跑 workflow。

**保留理由**：记录 GitHub App 的安装归属、GHES 接入与注册要求、跨团队共享及 IP allow list 代理限制，并列出权限模型和 Agent VM 内 token 的边界。
