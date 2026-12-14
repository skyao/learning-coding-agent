---
title: "OpenAI 正在悄悄采用 skills，ChatGPT 与 Codex CLI 已可用"
linkTitle: "OpenAI 的 Skills 支持"
date: 2025-12-12
originalTitle: "OpenAI are quietly adopting skills, now available in ChatGPT and Codex CLI"
sourceUrl: "https://simonwillison.net/2025/Dec/12/openai-skills/"
author: "Simon Willison"
publisher: "Simon Willison’s Weblog"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-04
tags: [扩展机制]
products: [codex]
---

{{< source-info >}}

**收录说明**：Simon Willison 的个人博客。直接下载网页，用 extract.py 抽取；删去站点导航、赞助行、标题后的日期行和页尾侧栏。原文存为 original.md，图片下载到 images/。已翻译。

**内容摘要**：作者指出 OpenAI 已在 ChatGPT 和 Codex CLI 中悄悄支持 skills：一个带 Markdown 文件和可选资源脚本的文件夹。ChatGPT 的 Code Interpreter 环境里出现了 /home/oai/skills 目录，涵盖电子表格、docx 与 PDF，处理 PDF 时先把每页转成 PNG 再交给支持视觉的模型。Codex CLI 方面，约两周前合并的 PR「feat: experimental support for skills.md」把 ~/.codex/skills 下的文件夹视为 skill，需要用 --enable skills 启动；作者装入自己写的 Datasette 插件 skill，让 gpt-5.2 写出了可用的插件。作者认为 skills 规范很轻，建议由 Agentic AI Foundation 正式写成文档。

**保留理由**：记录 Codex CLI 引入 skills 的早期状态、开关与源码出处，是 Codex 扩展机制演变的时间线证据。

---

去年十月让我最兴奋的事情之一，是 [Anthropic 新的 Skills 机制](https://simonwillison.net/2025/Oct/16/claude-skills/)看起来多么容易被其他平台实现。一个 skill 不过是一个文件夹，里面有一个 Markdown 文件和若干可选的额外资源与脚本，所以任何能够浏览和读取文件系统的 LLM 工具都应该能用上它们。事实证明 OpenAI 正是这么做的：skills 支持正悄悄出现在他们的 Codex CLI 工具里，如今也出现在 ChatGPT 本身之中。

#### ChatGPT 中的 skills

我是今天早上[从 Elias Judin 那里](https://x.com/elias_judin/status/1999491647563006171)得知这件事的。原来 ChatGPT 的 Code Interpreter 功能现在多了一个新的 `/home/oai/skills` 文件夹，只要这样提示就能访问：

> `Create a zip file of /home/oai/skills`

我[自己试了一下](https://chatgpt.com/share/693c9645-caa4-8006-9302-0a9226ea7599)，拿回了[这个 zip 文件](https://static.simonwillison.net/static/cors-allow/2025/skills.zip)。这里有一个[浏览其内容的界面](https://tools.simonwillison.net/zip-wheel-explorer?url=https%3A%2F%2Fstatic.simonwillison.net%2Fstatic%2Fcors-allow%2F2025%2Fskills.zip)（[关于该工具的更多说明](https://tools.simonwillison.net/colophon#zip-wheel-explorer.html)）。

![文件浏览器截图。文件 skills/docs/render_docsx.py、skills/docs/skill.md、skills/pdfs/ 和 skills/pdfs/skill.md——最后那个已展开，内容为：「# PDF reading, creation, and review guidance  ## Reading PDFs - Use pdftoppm -png $OUTDIR/$BASENAME.pdf $OUTDIR/$BASENAME to convert PDFs to PNGs. - Then open the PNGs and read the images. - pdfplumber is also installed and can be used to read PDFs. It can be used as a complementary tool to pdftoppm but not replacing it. - Only do python printing as a last resort because you will miss important details with text extraction (e.g. figures, tables, diagrams).  ## Primary tooling for creating PDFs - Generate PDFs programmatically with reportlab as the primary tool. In most cases, you should use reportlab to create PDFs. - If there are other packages you think are necessary for the task (eg. pypdf, pyMuPDF), you can use them but you may need topip install them first. - After each meaningful update—content additions, layout adjustments, or style changes—render the PDF to images to check layout fidelity:   - pdftoppm -png $INPUT_PDF $OUTPUT_PREFIX - Inspect every exported PNG before continuing work. If anything looks off, fix the source and re-run the render → inspect loop until the pages are clean.  ## Quality expectations - Maintain a polished, intentional visual design: consistent typography, spacing, margins, color palette, and clear section breaks across all pages. - Avoid major rendering issues—no clipped text, overlapping elements, black squares, broken tables, or unreadable glyphs. The rendered pages should look like a curated document, not raw template output. - Charts, tables, diagrams, and images must be sharp, well-aligned, and properly labeled in the PNGs. Legends and axes should be readable without excessive zoom. - Text must be readable at normal viewing size; avoid walls of filler text or dense, unstructured bullet lists. Use whitespace to separate ideas. - Never use the U+2011 non-breaking hyphen or other unicode dashes as they will not be」](images/img-01-01053e.jpg)

到目前为止他们覆盖了电子表格、docx 和 PDF。有趣的是，他们对 PDF 和文档选择的处理方式是把它们转换成逐页渲染的 PNG，再交给支持视觉的 GPT 模型——大概是为了保留版式和图形中的信息，而这些信息如果只做文本抽取就会丢失。

Elias [在 GitHub 仓库里分享了副本](https://github.com/eliasjudin/oai-skills)。它们看起来与 Anthropic 对同类想法的实现非常相似，后者目前发布在他们的 [anthropics/skills](https://github.com/anthropics/skills/tree/main/skills) 仓库里。

我这样提示试用了一下：

> Create a PDF with a summary of the rimu tree situation right now and what it means for kakapo breeding season

果然，GPT-5.2 Thinking 一开始就说：

> Reading skill.md for PDF creation guidelines

接着是：

> Searching rimu mast and Kākāpō 2025 breeding status

它花了[十一分钟出头](https://chatgpt.com/share/693ca54b-f770-8006-904b-9f31a585180a)产出[这份 PDF](https://static.simonwillison.net/static/cors-allow/2025/rimu_kakapo_breeding_brief.pdf)，这段时间足够我在等待时让 Claude Code for web [给我做一个自定义的 PDF 查看工具](https://github.com/simonw/tools/pull/155)。

[这是 ChatGPT 的 PDF 在那个工具里的样子](https://tools.simonwillison.net/view-pdf?url=https%3A%2F%2Fstatic.simonwillison.net%2Fstatic%2Fcors-allow%2F2025%2Frimu_kakapo_breeding_brief.pdf)。

![我的工具截图。顶部有一个 URL、一个 Load PDF 按钮和翻页控件。下面显示 PDF 本身，内容为：「Rimu mast status and what it means for the kākāpō breeding season Summary as of 12 December 2025 (Pacific/Auckland context) Kākāpō breeding is tightly linked to rimu (Dacrydium cupressinum) mast events: when rimu trees set and ripen large amounts of fruit, female kākāpō are much more likely to nest, and more chicks can be successfully raised. Current monitoring indicates an unusually strong rimu fruiting signal heading into the 2025/26 season, which sets the stage for a potentially large breeding year in 2026.^1,2 Key numbers at a glance Kākāpō population (official DOC count) 237 birds alive Breeding trigger (rimu fruiting)>10% of rimu branch tips bearing fruit Forecast rimu fruiting for 2026 (DOC monitoring) Around 50–60% fruiting across breeding islands¹Breeding-age females (DOC 2025 planning figure)About 87 females (potentially nearly all could nest)」](images/img-02-7fe116.jpg)

（我对[今年的 Kākāpō 繁殖季](https://www.auckland.ac.nz/en/news/2025/12/03/bumper-breeding-season-for-kakapo-on-the-cards.html)**非常兴奋**。）

它花这么久的原因，是它在细心地查看和调整自己的成果。我很欣赏的一点是：它有一次尝试渲染 PDF 时发现 kākāpō 中的长音符号（macron）不被所选字体支持，于是换用了别的字体：

![ChatGPT 截图。分析图像。有一张 PDF 页面的图像，标题中某些字母上有明显的黑块。接着它说：「Fixing font issues with macrons. The page is showing black squares for words like "kākāpō," probably because Helvetica can't handle macrons. I'll switch to a font that supports them, such as DejaVu Sans or Noto Sans. I'll register both regular and bold fonts, then apply them to the document. I'll update the footer to note the issue with Helvetica. Time to rebuild the PDF!」](images/img-03-ac9b49.jpg)

#### Codex CLI 中的 skills

与此同时，两周前 OpenAI 开源的 Codex CLI 工具合并了一个标题为 [feat: experimental support for skills.md](https://github.com/openai/codex/pull/7412) 的 PR。关于这一功能最新的文档在 [docs/skills.md](https://github.com/openai/codex/blob/main/docs/skills.md)。

文档暗示 `~/.codex/skills` 下的任何文件夹都会被当作 skill。

我翻查了一番，找到了在 [codex-rs/core/src/skills/render.rs](https://github.com/openai/codex/blob/ad7b9d63c326d5c92049abd16f9f5fb64a573a69/codex-rs/core/src/skills/render.rs#L20-L38) 中生成驱动 skill 系统那段提示词的代码——这里有一份 Gist，是[那段提示词更易读的版本](https://gist.github.com/simonw/25f2c3a9e350274bc2b76a79bc8ae8b2)。

我[用 Claude Opus 4.5 的 skill 编写 skill](https://claude.ai/share/0a9b369b-f868-4065-91d1-fd646c5db3f4)创建了[这个用于编写 Datasette 插件的 skill](https://github.com/datasette/skill)，然后这样把它装进我的 Codex CLI skills 文件夹：

```
git clone https://github.com/datasette/skill \
  ~/.codex/skills/datasette-plugin
```

你必须带 `--enable skills` 选项运行 Codex。我运行的是：

```
cd /tmp
mkdir datasette-cowsay
cd datasette-cowsay
codex --enable skills -m gpt-5.2
```

然后提示：

> `list skills`

Codex 回答：

> `- datasette-plugins — Writing Datasette plugins using Python + pluggy (file: /Users/simon/.codex/skills/datasette-plugin/SKILL.md)`  
> `- Discovery — How to find/identify available skills (no SKILL.md path provided in the list)`

然后我说：

> `Write a Datasette plugin in this folder adding a /-/cowsay?text=hello page that displays a pre with cowsay from PyPI saying that text`

完美成功！这是[它写出的插件代码](https://github.com/simonw/datasette-cowsay)，这是[完整的 Codex CLI 记录副本](http://gistpreview.github.io/?96ee928370b18eabc2e0fad9aaa46d4b)，用我的 [terminal-to-html 工具](https://simonwillison.net/2025/Oct/23/claude-code-for-web-video/)生成。

如果你装了 `uvx`，可以这样自己试试：

```
uvx --with https://github.com/simonw/datasette-cowsay/archive/refs/heads/main.zip \
  datasette
```

然后访问：

```
http://127.0.0.1:8001/-/cowsay?text=This+is+pretty+fun
```

![该 URL 在 Firefox 中的截图，一头 ASCII 艺术奶牛说 This is pretty fun。](images/img-04-980550.jpg)

#### Skills 值得留下

我在十月第一次写 skills 时说过：[Claude Skills 很棒，可能比 MCP 更重要](https://simonwillison.net/2025/Oct/16/claude-skills/)。现在已经十二月，而 OpenAI 已经大力拥抱它们，这让我更加确信那次判断是对的。

Skills 基于一个*非常*轻的规范——如果那也能叫规范的话——但我仍然认为最好能在某处把它们正式记录下来。这可能是新成立的 [Agentic AI Foundation](https://aaif.io/)（[此前报道](https://simonwillison.net/2025/Dec/9/agentic-ai-foundation/)）可以承担的一项不错的倡议。
