---
title: "终端沙箱"
linkTitle: "终端沙箱"
date: 2026-12-14
originalTitle: "Terminal sandbox"
sourceUrl: "https://antigravity.google/docs/sandbox/"
altUrls: ["https://antigravity.google/docs/sandbox.md"]
publisher: "Google Antigravity"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-14
tags: [安全, 运行环境]
products: [antigravity]
dateNote: "文档页不标发布日期，date 取收集日期。"
---

{{< source-info >}}

**收录说明**：直接下载官方文档的 Markdown 版本（页面地址加 `.md`），正文为官方英文原文，图片下载到 `images/`；站内相对链接补为绝对地址。原文存为 original.md，待翻译。

**内容摘要**：终端沙箱在操作系统级容器边界内隔离智能体执行的 shell 命令，允许写入项目文件夹、临时目录和常见构建缓存并读取系统目录，默认屏蔽 ~/.ssh、.env、~/.git-credentials 和用户配置目录等敏感位置，网络仅限已批准域名。实现上 Linux 使用 Namespaces、macOS 使用 sandbox-exec（Seatbelt/SBPL）、Windows 使用 Process security environments 中的 AppContainer，且 Windows 要求 Windows 11 24H2 及 2026 年 8 月更新或更高版本，不需要虚拟机或 Docker。App 中沙箱由权限预设控制：Request Review 默认在有沙箱时开启，Auto 开启，Turbo 关闭；v2.39.0 起预设合并，Auto 自 v2.23.0+（macOS/Linux）与 v2.26.0+（Windows）可用且企业账号不可用。沙箱边界取自权限配置：read_file 路径只读挂载、write_file 路径读写挂载、read_url 域名加入出站白名单，命令规则允许的命令可在沙箱内外运行。CLI 中 auto 模式自动启用沙箱，其他模式通过 enableTerminalSandbox（默认 false）或 --sandbox 开启，proceed-in-sandbox 让沙箱内命令免提示；v1.4.4 起若沙箱不可用，--sandbox 与 enableTerminalSandbox 无效、auto 不提供。

**保留理由**：给出三平台沙箱底层技术、默认屏蔽路径和 Windows 版本门槛，并详细说明沙箱与权限规则（文件挂载、网络白名单、unsandboxed 逃生通道）的映射关系及 CLI 不可用时的回退行为。

---
