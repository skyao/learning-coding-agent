---
title: "附件"
linkTitle: "附件"
date: 2026-12-05
sourceUrl: "https://opencode.ai/zh/docs/attachments/"
altUrls: ["https://opencode.ai/zh/docs/attachments.md", "https://opencode.ai/docs/attachments/"]
publisher: "OpenCode（Anomaly）"
language: zh
fidelity: 全文
translation: 不需要
collectedAt: 2026-12-16
tags: [上下文工程, Agent 循环]
products: [opencode]
updatedAt: "8fbc3def19"
dateNote: "文档页不标发布日期，date 取仓库 services/site/src/docs/content/zh/ 下该文件最后提交的日期（UTC），updatedAt 记提交号。"
---

{{< source-info >}}

**收录说明**：取自 opencode.ai 官方文档的中文版（`/zh/docs/attachments.md`，与站内渲染同源），正文为官方中文原文，未翻译；标题取自页面原标题。为本站渲染，代码块的路径标题写成 `{title=…}` 属性，`jsonc` 代码块标为 `json`（本机高亮器没有 jsonc），`<Callout>` 转为引用块，除此之外未改动正文。

**内容摘要**：在桌面或 Web 客户端可通过 **Attach file**、粘贴或拖放附加本地文件，桌面端文件选择器选中的文件总大小最多 20 MiB，其他界面可能在客户端施加更低限制。V2 的提示词和命令输入使用 `uri` 描述附件，可附带 `name` 和 `description`，支持带绝对路径的 `file:` URL（文本文件可用 `start` 和 `end` 选择行范围，行号从 1 开始）以及 `data:` URL，不支持 HTTP 和 HTTPS 附件 URL。模型可见类型包括 UTF-8 文本、目录的非递归列表、PNG、JPEG、GIF、WebP 和 PDF；SVG 视为文本，AVIF、BMP、音频、视频等其他二进制附件不会包含在模型请求中，媒体类型按内容字节检测，解码后超过 20 MiB 的附件会被拒绝。图片规范化可配置 `auto_resize`（默认 `true`）、`max_width`（默认 `2000`）、`max_height`（默认 `2000`）、`max_base64_bytes`（默认 `5242880`），同时适用于附加图片和 `read` 工具返回的图片；自动缩放会保持宽高比并尝试更小的 PNG 和 JPEG 编码，找不到满足限制的编码时失败，缩放器不可用时会原样传递图片，因此这些设置只是处理限制，不是上传限制或安全边界。

**保留理由**：给出了从 URI 语法、媒体类型白名单、20 MiB 解码上限到图片重编码与失败策略的完整校验链，并明确图片设置不是安全边界，为分析多模态输入和资源限制提供机制细节。

---

## 附加文件

附加一个本地文件，然后在提示词中让 OpenCode 使用它。在桌面或 Web 客户端中，选择 **Attach file**，或者将文件粘贴、拖放到输入框中。

```text
Summarize the attached README.md and list the required setup steps.
```

通过桌面端文件选择器选中的文件总大小最多为 20 MiB。其他界面可能会在客户端施加更低的限制。

> **警告**：附加图片前，请先选择支持图片输入的模型。OpenCode 可以将受支持的图片传给提供商，但提供商和模型仍会执行各自对格式、尺寸、文件数量和大小的限制。仅支持文本的模型可能会拒绝该请求。

## 语法

V2 的提示词和命令输入使用 `uri` 描述附件，并可附带可选的 `name` 和 `description`：

```json
{
  "uri": "file:///home/me/project/src/server.ts",
  "name": "server.ts",
  "description": "HTTP server entrypoint"
}
```

对于服务器可以访问的文件或目录，请使用绝对路径的 `file:` URL。对于文本文件，可以用正整数参数 `start` 和 `end` 选择行范围（行号从 1 开始）。

```text
file:///home/me/project/src/server.ts?start=20&end=60
```

使用 `data:` URL 可以内联发送内容：

```json
{
  "uri": "data:text/plain;base64,SGVsbG8sIE9wZW5Db2RlIQ==",
  "name": "greeting.txt"
}
```

不支持 HTTP 和 HTTPS 附件 URL。如需以编程方式提交提示词，请参阅自动生成的 [API 参考](https://opencode.ai/zh/docs/build/api)。

## 格式

当前 V2 会话中，以下附件类型对模型可见：

| 输入 | 模型接收的内容 | 示例 |
| ----------------------- | -------------------------------------------------------------- | ------------------ |
| UTF-8 文本文件 | 文件名和解码后的文本 | `README.md` |
| 目录 | 下一级文件和目录的非递归列表 | `file:///home/me/` |
| PNG、JPEG、GIF 或 WebP | 图片媒体 | `diagram.png` |
| PDF | 文档媒体 | `report.pdf` |

PDF 需要支持 PDF 输入的模型。如果模型不支持某类附件，OpenCode 会在原位置发送一段简短说明。

SVG 会被视为文本。AVIF、BMP、音频、视频以及其他二进制提示词附件不会包含在模型请求中。请先将不受支持的二进制文件转换为文本或受支持的图片格式；例如，先将 BMP 图片转换为 PNG 再附加。

OpenCode 会在接收提示词之前读取每个附件。无效的 URL、不可读的路径、既非文件也非目录的路径，以及解码后超过 20 MiB 的附件都会被拒绝。媒体类型根据文件内容的字节检测，因此修改文件名或 `data:` URL 中的媒体类型，并不能让不受支持的二进制文件对模型可见。

## 图片

在 `opencode.json` 或 `opencode.jsonc` 中配置图片规范化：

```json {title="opencode.jsonc"}
{
  "$schema": "https://opencode.ai/config.json",
  "media": {
    "image": {
      "auto_resize": true,
      "max_width": 2000,
      "max_height": 2000,
      "max_base64_bytes": 5242880,
    },
  },
}
```

所有字段均为可选：

| 字段 | 默认值 | 行为 |
| ------------------ | --------- | ------------------------------------------------------------------------- |
| `auto_resize` | `true` | 图片超出配置的限制时调整其大小；为 `false` 时则拒绝该图片。 |
| `max_width` | `2000` | 最大宽度（像素），必须为正整数。 |
| `max_height` | `2000` | 最大高度（像素），必须为正整数。 |
| `max_base64_bytes` | `5242880` | Base64 编码后图片的最大字节数，必须为正整数。 |

例如，以下配置会直接拒绝宽度超过 1200 像素的图片，而不是调整大小：

```json {title="opencode.jsonc"}
{
  "media": {
    "image": {
      "auto_resize": false,
      "max_width": 1200,
    },
  },
}
```

这些设置既适用于附加到提示词中的受支持图片，也适用于内置 `read` 工具返回的图片。

## 处理流程

`read` 工具根据文件内容识别 PNG、JPEG、GIF 和 WebP，最多读取 20 MiB 的源图片数据。它会根据配置的图片限制检查宽度、高度和 Base64 长度。

当 `auto_resize: true` 时，OpenCode 会保持宽高比，将图片缩小到尺寸限制以内。随后它会依次尝试越来越小的 PNG 和 JPEG 编码，直到满足 Base64 限制，因此输出的媒体类型可能会改变。

```text
Input:  4000 × 2000 WebP
Limits: 2000 × 2000
Output: 2000 × 1000 PNG or JPEG
```

如果没有任何编码能满足限制，处理就会失败。当 `auto_resize: false` 时，超出任一限制的图片会直接失败，不做任何修改；无法解码的图片也会失败。

```text
Input:  2400 × 1600 JPEG
Limit:  max_width = 2000, auto_resize = false
Result: Image processing fails
```

如果图片缩放器不可用，OpenCode 会原样传递原始图片。因此，图片设置只是处理限制，而不是上传限制或安全边界。

## 限制

| 限制 | 值或行为 | 示例 |
| ----------------------------- | ------------------------------------------------------------- | -------------------------------------------- |
| 直接附加 | 每项解码后最多 20 MiB；客户端可能施加更低的限制 | 两个 12 MiB 的文件均满足单项限制 |
| 桌面端选择器 | 总计 20 MiB | 两个 12 MiB 的文件超出选择限制 |
| `max_base64_bytes` | 仅计算 Base64 编码部分，不包含完整的 `data:` URL | `SGVsbG8=` 计为 8 字节 |
| 提供商图片限制 | 在 OpenCode 处理之后生效 | 提供商可能拒绝 OpenCode 已接受的图片 |
| 模型对文本附件的支持 | 不需要多模态模型 | `notes.txt` 会作为提示词文本插入 |
| `read` 文本限制 | 使用单独的分页和截断限制 | 分页读取大型日志 |

客户端接受了文件，并不代表文件内容一定能到达模型。附件必须采用模型可见的格式，并同时满足 OpenCode 和提供商的限制。
