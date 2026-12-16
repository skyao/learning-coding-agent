---
title: "团队与组织基础配置"
linkTitle: "团队和组织基础配置"
date: 2026-12-16
originalTitle: "Team and organization base configuration"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/base-configuration"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 待翻译
collectedAt: 2026-12-16
tags: [运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址；页面中的图片下载到 images/。

**内容摘要**：团队和组织可各设置一个共享的 Base install script，在克隆仓库前统一安装所有环境共需的工具，默认应用于 Ubuntu 平台，也仅在同一平台的环境生效。组织配置先于团队配置运行，团队管理员可在 Environment defaults 修改，组织管理员仅能在已登录的浏览器会话中修改，且需使用允许存储的 Privacy Mode，不支持 Privacy Mode (Legacy)。基础配置运行在默认镜像上，若环境原本使用快照、Dockerfile 或自定义镜像，会改用默认镜像并显示警告。共享脚本失败会使继承它的每个环境的下一次 Build 停止，环境继续从上次成功构建启动。

**保留理由**：记录了团队/组织级基础安装脚本的层级、权限、生效顺序以及故障和基础镜像覆盖边界。
