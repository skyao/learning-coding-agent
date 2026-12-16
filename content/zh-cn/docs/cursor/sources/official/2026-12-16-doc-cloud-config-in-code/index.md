---
title: "在代码中配置 Cloud Agent 环境（.cursor/environment.json）"
linkTitle: "代码中的环境配置"
date: 2026-12-16
originalTitle: "Configuration in code"
sourceUrl: "https://docs.grok.com/build/agents-window/cloud-agent/configuration-in-code"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [运行环境]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：在仓库中提交 `.cursor/environment.json` 即可把 Cloud Agent 环境的基础镜像和脚本保存在代码中，字段与 Cloud Agents 控制台相同，支持 `baseInstall`、`install`、`start`、`terminals`、`image` 等。新建环境默认将 environment.json location 设为 None (skip environment.json)，需要手动选择该文件，而首次为单个仓库创建保存环境且仓库有有效文件时会自动指向它。指向文件后控制台设置为只读，团队和组织基础配置仍会先运行；Build 使用环境默认分支上的配置，特性分支改动需提交推送后在分支上启动 agent。环境解析顺序为个人保存环境、团队保存环境、仓库中的 `.cursor/environment.json`，自托管机器上的运行不会读取该文件。

**保留理由**：记录了 environment.json 的字段、读取条件与默认值、解析优先级和分支构建行为。

---

在代码中配置

将 `.cursor/environment.json` 提交到仓库，即可把 Cloud Agent 环境的[基础镜像和脚本](https://docs.grok.com/build/agents-window/cloud-agent/setup)保存在代码中，你的团队可以审阅对其的更改。该文件存放与 [Cloud Agents 控制台](https://grok.com/dashboard/cloud-agents)相同的设置。

## 环境如何读取 environment.json

已保存的环境使用保存在其中的配置，只有当其 **environment.json location** 指向该文件时才会读取文件。新建环境默认将其设为 **None (skip environment.json)**，因此在创建环境时请选择仓库中的文件。见[环境解析顺序](#environment-resolution-order)。

当 agent 启动为单个仓库创建第一个已保存环境，且该仓库有已提交的有效 `.cursor/environment.json` 时，新环境会指向该文件，之后的 agent 和 Build 都会使用它。

当单仓库环境的 **environment.json location** 指向该文件时，其控制台设置为只读，因此你通过提交该文件来更改配置。你可以在文件中放入 `baseInstall`、`install` 和 `start`；[团队和组织基础配置](https://docs.grok.com/build/agents-window/cloud-agent/base-configuration)仍会先运行。见 API 的 [`repoFile`](https://docs.grok.com/build/agents-window/cloud-agent/api/endpoints#configuration-files)。

Build 使用环境默认分支上的配置。对于特性分支的改动，请提交并推送配置，然后在该分支上启动 agent。Grok Build 会在当前生效的 Build 之上检出所请求的分支，当分支更改依赖时，agent 可以重新运行安装命令。

## 配置示例

推荐用于默认 Ubuntu 镜像上的大多数 Node 仓库（`baseInstall` 用于系统工具，`install` 用于仓库依赖）。

```json
{
  "baseInstall": "sudo apt-get update && sudo apt-get install -y build-essential",
  "install": "npm ci",
  "start": "sudo service docker start"
}
```

相同设置，外加一个终端，为你和 agent 持续运行应用的开发服务器：

```json
{
  "baseInstall": "sudo apt-get update && sudo apt-get install -y build-essential",
  "install": "npm ci",
  "start": "sudo service docker start",
  "terminals": [{ "name": "Web app", "command": "npm run dev" }]
}
```

当基础操作系统和工具链已预置好时，指向预先构建的镜像仓库镜像：

```json
{
  "image": "public.ecr.aws/docker/library/node:22-bookworm",
  "install": "npm ci",
  "start": "sudo service docker start"
}
```

要用 `build` 从 Dockerfile 构建基础镜像，见 [Docker 镜像](https://docs.grok.com/build/agents-window/cloud-agent/docker-image#set-up-with-a-dockerfile)上的示例和路径规则。

完整字段列表见已发布的 [environment.json schema](https://www.cursor.com/schemas/environment.schema.json)。Grok Build 接受 `baseInstall`，不过该 schema 可能尚未列出它。

## 环境解析顺序

Grok Build 使用此列表中的第一个匹配项，因此团队环境让所有人获得相同设置，而个人环境让你可以先覆盖或测试改动：

1. 个人已保存环境
2. 团队已保存环境
3. 仓库中的 `.cursor/environment.json`（仅单仓库运行）

在[自托管机器](https://docs.grok.com/build/agents-window/cloud-agent/self-hosted#environments-on-self-hosted-machines)上运行只使用环境的仓库，从不读取 `.cursor/environment.json`。

## 相关

* [云环境设置](https://docs.grok.com/build/agents-window/cloud-agent/setup)：基础镜像以及该文件设置的脚本字段。
* [仓库依赖](https://docs.grok.com/build/agents-window/cloud-agent/setup#repository-dependencies)：从文件为 agent 授予更多仓库的 git 访问权限。
* [Builds](https://docs.grok.com/build/agents-window/cloud-agent/builds)：当配置更改启动 Build 时会运行什么。
