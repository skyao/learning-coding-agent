---
title: "ZDR 下的视频输出存储"
linkTitle: "ZDR 视频存储"
date: 2026-12-16
originalTitle: "Video output storage under ZDR"
sourceUrl: "https://docs.grok.com/build/settings/zdr-video-storage"
author: "Cursor"
publisher: "Grok Build"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-16
tags: [安全]
products: [cursor]
dateNote: "文档页不标发布日期，date 取收集日期（美东时间）。"
---

{{< source-info >}}

**收录说明**：页面地址加 .md 直接取 Markdown，原文存为 original.md（开头两行注明来源与取文时间）；删去开头的小节面包屑，唯一的一级标题降为普通文本，站内相对链接改为绝对地址。

**内容摘要**：在零数据保留（ZDR）下，生成的视频必须存放在用户自备的存储中，未配置存储前 Grok Build 的视频工具会返回错误。需在 `~/.grok/managed_config.toml` 配置兼容 S3 的桶，必填项包括 `bucket`、`endpoint`、`region` 和 `read_write` 凭据。可选键包括 `key_prefix`（默认 `grok-videos/`）、`expires_secs`（默认 `900`）和可选的 `read_only` 凭据。Grok Build 为每次生成预签名上传 URL 并传给 API，只有预签名 URL 离开本机，凭据本身不会发送，修改配置后需重启 Grok Build；备注称关闭隐私设置（`/privacy`）时视频工具会启用。

**保留理由**：记录了 ZDR 模式下视频工具的前置存储要求、S3 兼容配置项及默认值、凭据边界与生效条件。

---

ZDR 下的视频输出存储

在零数据保留（Zero Data Retention，ZDR）下，生成的视频必须存储在用户提供的存储中。在存储配置完成之前，Grok Build 中的视频工具会返回错误。

要进行此设置，请配置一个兼容 S3 的存储桶，并在 `~/.grok/managed_config.toml` 中设置以下内容。Grok Build 为每次生成预签名一个上传 URL 并将其传给 API，因此视频直接落到你的桶中，绝不会被 SpaceXSI 存储：

```toml
[tools.zdr_video_output_s3]
bucket = ""
endpoint = ""
region = ""

[tools.zdr_video_output_s3.read_write]
access_key_id = ""
secret_access_key = ""

[tools.zdr_video_output_s3.read_only]
access_key_id = ""
secret_access_key = ""
```

| 键 | 必填 | 描述 |
| --- | --- | --- |
| `bucket` | 是 | 生成视频的桶名称。 |
| `endpoint` | 是 | 兼容 S3 的端点 URL（AWS S3、Cloudflare R2、MinIO 等）。 |
| `region` | 是 | 桶区域。 |
| `key_prefix` | 否 | 对象键前缀（默认 `grok-videos/`）。 |
| `expires_secs` | 否 | 预签名 URL 的生存时间（秒）（默认 `900`，强制执行最小值）。 |
| `read_write` | 是 | 用于预签名上传 URL 的凭据。 |
| `read_only` | 否 | 用于预签名播放/下载 URL 的可选凭据；省略则自行管理获取。 |

只有预签名 URL 离开本机——凭据本身绝不会发送给 SpaceXSI。更改配置后重启 Grok Build 使其生效。

注：如果隐私设置已关闭（`/privacy`），视频工具将启用。
