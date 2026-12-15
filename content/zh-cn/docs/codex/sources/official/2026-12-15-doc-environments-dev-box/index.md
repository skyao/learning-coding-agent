---
title: "Codex 文档：设置 dev box"
linkTitle: "Dev box"
date: 2026-12-15
originalTitle: "Set up a dev box"
sourceUrl: "https://learn.chatgpt.com/docs/environments/dev-box"
author: "OpenAI"
publisher: "OpenAI"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-15
tags: [运行环境, 产品形态]
products: [codex]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：页面地址加 `.md` 直接取 Markdown，原文存为 original.md。删去开头的「For the complete documentation index」引用行，唯一的一级标题降为普通文本；原文中的 MDX 组件（如 `<ContentModeSwitch>`、`<PricingCard>`）连同属性照原样保留，属性里的文字也是页面内容。待翻译。

**内容摘要**：Dev box 让用户在本地电脑使用桌面应用的同时，把 Codex 运行在远程 Linux 开发主机上：远程 app server 和工具运行在主机上，仓库、依赖与测试环境持久保留，推理由配置的模型服务处理，远程托管推理时主机不需要 GPU。页面以 Amazon EC2 为例，配置经 NAT gateway 出站、通过 AWS Systems Manager Session Manager 做 SSH 的私有实例，实例没有公网 IP。EC2 上安装 Git 和 Codex CLI 后，无头主机可用 `codex login --device-auth` 设备码登录，若策略禁用设备码则通过 SSH 转发浏览器登录回调。桌面应用在 **Settings > Connections > SSH** 添加远程主机并选择远程项目文件夹，可先用只读连接检查验证远程目录、用户和版本；手动连接成功后还可下载 EC2 setup skill bundle 解压到 `~/.agents/skills/` 并调用 `$private-ec2-development-host` 引导后续实例配置。

**保留理由**：官方对远程开发主机架构、EC2 私有网络示例、无头认证和桌面端连接步骤的完整操作说明，补充了本地环境与 Codex Cloud 之外的远程执行方式。
