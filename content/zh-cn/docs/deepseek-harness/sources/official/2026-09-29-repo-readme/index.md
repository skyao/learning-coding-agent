---
title: "DeepSeek Harness 仓库 README（中文版）"
linkTitle: "仓库 README"
date: 2026-09-29
sourceUrl: "https://github.com/deepseek-ai/deepseek-harness/blob/master/README.zh.md"
altUrls: ["https://github.com/deepseek-ai/deepseek-harness/blob/master/README.md", "https://github.com/deepseek-ai/deepseek-harness"]
author: "DeepSeek Harness 团队"
publisher: "DeepSeek"
language: zh
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-01
tags: [产品形态, 扩展机制]
products: [deepseek-harness]
updatedAt: "提交 f84703543c（2026-09-29）"
dateNote: "仓库文件不标发布日期，date 取该文件最后一次提交的日期；仓库创建于 2026-08-13。"
---

{{< source-info >}}

**收录说明**：经 GitHub API 下载仓库根目录的 README.zh.md（中文版，与英文版 README.md 内容对应，只收中文版）。删去「社区与支持」一节中的入群问卷与微信公众号二维码表格；仓库内相对链接改为 GitHub 绝对地址；文件唯一的一级标题降为普通文本。

**内容摘要**：DeepSeek Harness（`dsh`）是 DeepSeek AI 开发的开源 agent harness，构建于「一切皆插件」架构之上，由 Cordis 驱动。项目处于开发者预览阶段，未来将出现破坏兼容性的变更，运行前须阅读安全说明。运行方式有两种：安装 Node.js 后执行 `npx @deepseek-ai/dsh web`，默认在 `http://127.0.0.1:3080` 启动 Web UI；或克隆仓库后 `pnpm install`、`pnpm run build`、`pnpm dsh web`。许可证为 MIT，并给出 BibTeX 引用（标题「DeepSeek Harness: Everything is a Plugin」，2026）。

**保留理由**：这是官方对产品定位、预览阶段状态、启动命令与许可证的一手说明，其他同批资料多只讨论其中某一方面。

---

DeepSeek Harness

[English](https://github.com/deepseek-ai/deepseek-harness/blob/master/README.md) | 中文

DeepSeek Harness（`dsh`）是由 [DeepSeek AI](https://deepseek.com) 开发的开源 agent harness（智能体框架）。

它构建于**一切皆插件**的架构之上，由 [Cordis](https://github.com/cordiverse/cordis) 驱动，其设计参见论文 [_A Programming Paradigm for Spatiotemporal Composability_](https://arxiv.org/abs/2608.25512)。

文档：[https://deepseek-harness.github.io/deepseek-harness/](https://deepseek-harness.github.io/deepseek-harness/)

## 开发者预览

DeepSeek Harness 处于 _开发者预览_ 阶段，正在快速迭代。**未来将出现破坏兼容性的变更。**

运行本项目前，请阅读[安全说明](https://github.com/deepseek-ai/deepseek-harness/blob/master/SAFETY.zh.md)。

<a id="run"></a>

## 运行

### 通过 `npm` 运行

安装 `Node.js`，然后运行：

```sh
npx @deepseek-ai/dsh web
```

该命令默认会在 `http://127.0.0.1:3080` 启动 Web UI，本机启动时还会用默认浏览器打开页面。通过 SSH 启动时只打印宿主机 URL，因为本地转发地址由 SSH 客户端或编辑器持有。传入 `--no-open` 可仅运行服务器而不打开浏览器。详见 [Web UI 指南](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/user/guide/index.zh.md)。

<a id="run-from-source"></a>

### 从源码运行

如需从仓库源码运行：

```sh
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build
pnpm dsh web
```

`pnpm run build` 会准备仓库产物。`pnpm dsh web` 会直接使用这些已构建产物，不会重新构建。

## 社区与支持

- 通过 [GitHub Discussions](https://github.com/deepseek-ai/deepseek-harness/discussions) 提交反馈或 bug 报告。
- 为你的插件仓库添加 [`dsh-plugin`](https://github.com/topics/dsh-plugin) 话题，便于被发现。
- 欢迎加入 DeepSeek Harness 企微群！扫描下方二维码填写入群问卷，小助手会定期发送入群邀请。


## 参与贡献

参见 [CONTRIBUTING.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/CONTRIBUTING.zh.md)。

## 开发

请先阅读[开发指南](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/development.zh.md)与[架构文档](https://github.com/deepseek-ai/deepseek-harness/blob/master/docs/architecture.zh.md)。

`pnpm run dev:web` 会在一个终端里完成构建、启动，并在源码修改时重建 client bundle；`make help` 列出 Web 与 Desktop 对应的 Make target。完整表格见开发指南的「应用命令」一节。

面向 agent：请遵循 [AGENTS.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/AGENTS.md)。

## 引用

```bibtex
@misc{deepseek-harness2026,
  title={DeepSeek Harness: Everything is a Plugin},
  author={DeepSeek-AI},
  year={2026},
  publisher={GitHub},
  howpublished={\url{https://github.com/deepseek-ai/deepseek-harness}},
}
```

## 许可证

[MIT](https://github.com/deepseek-ai/deepseek-harness/blob/master/LICENSE)

第三方依赖及其许可证见 [THIRD_PARTY_NOTICES.md](https://github.com/deepseek-ai/deepseek-harness/blob/master/THIRD_PARTY_NOTICES.md)。
