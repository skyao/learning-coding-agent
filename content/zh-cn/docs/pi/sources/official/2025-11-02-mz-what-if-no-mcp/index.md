---
title: "如果根本不需要 MCP 呢？"
linkTitle: "作者：不用 MCP，用 Bash"
date: 2025-11-02
originalTitle: "What if you don't need MCP at all?"
sourceUrl: "https://mariozechner.at/posts/2025-11-02-what-if-you-dont-need-mcp/"
author: "Mario Zechner"
publisher: "mariozechner.at（Mario Zechner 个人博客）"
language: en
fidelity: 全文
translation: 已翻译
collectedAt: 2026-12-02
tags: [扩展机制, 上下文工程]
products: [pi]
dateNote: "date 取文章页显示的日期。"
---

{{< source-info >}}

**收录说明**：Pi 作者 Mario Zechner 的个人博客；作者是 Pi 的维护者，按 tracking.md 归 official。文章写于 Pi 公开介绍（2025-11-30）之前，文中用的 agent 是 Claude Code，没有提到 Pi。直接下载网页，用 extract.py 抽取；删去与 frontmatter 重复的标题、日期行、开头的「Table of contents」目录和页尾的隐私声明。Hacker News 抓取演示视频（原为带封面图的链接）改为视频占位行。原文存为 original.md。已翻译。

**内容摘要**：Mario Zechner 认为许多流行的 MCP 服务器为了覆盖所有场景，工具多、描述长，占用大量上下文，难以扩展，返回结果也必须经过 agent 的上下文才能落盘或组合。他以浏览器 DevTools 为例：Playwright MCP 有 21 个工具、占 13.7k tokens（Claude 上下文的 6.8%），Chrome DevTools MCP 有 26 个工具、占 18.0k tokens（9.0%）。他的替代做法是几个基于 Puppeteer Core 的 Node.js 脚本（start、nav、eval、screenshot），只用一份 225 tokens 的 README 告诉 agent 如何通过 Bash 调用，并演示新增 pick 和 cookies 两个工具。最后介绍跨项目复用的方式：把工具目录用 alias 加入 PATH，在 Claude Code 中用 `/add-dir` 加入该目录、按需 `@README.md` 引入，他称这比 skills 的自动发现更可靠，且适用于任何编程智能体。

**保留理由**：已收的「What I learned building an opinionated and minimal coding agent」只给出 Pi 不内置 MCP 的结论，这篇是背后的原始论证，有具体的工具数与 token 数和「CLI 脚本 + README」替代方案的完整实现，可与后来 Earendil 的「You Said No MCP」对照。

---

![](images/img-01-52daba.png)

一个胖乎乎的 MCP 服务器

在经历了数月 agentic coding 的狂热之后，Twitter 上关于 MCP 服务器的讨论仍然热火朝天。我之前做过一些[非常轻量的基准测试](/posts/2025-08-15-mcp-vs-cli/)，看看在特定任务上 Bash 工具和 MCP 服务器哪个更合适。TL;DR：只要用心，两者都可以很高效。

不幸的是，许多最流行的 MCP 服务器在特定任务上并不高效。它们需要面面俱到，这意味着它们提供大量工具和冗长的描述，消耗大量上下文。

扩展现有 MCP 服务器也很困难。你可以检出源码并修改它，但那样你就必须和你的 agent 一起理解这个代码库。

MCP 服务器也不可组合。MCP 服务器返回的结果必须经过 agent 的上下文，才能持久化到磁盘或与其他结果组合。

我是个简单的人，所以喜欢简单的东西。Agent 能很好地运行 Bash 和编写代码。Bash 和代码是可组合的。那么，还有什么比让你的 agent 直接调用 CLI 工具并编写代码更简单呢？这并不新鲜。我们从一开始就一直在这样做。我只是想说服你，在很多情况下，你并不需要，甚至并不想要一个 MCP 服务器。

让我用一个常见的 MCP 服务器用例来说明：浏览器开发者工具。

## 我的浏览器开发者工具用例

我的用例是和我的 agent 一起做 Web 前端，或者把我的 agent 当作一个到处抓取的小黑客，好让我抓取世界上所有数据。对于这两个用例，我只需要一组最小的工具：

- 启动浏览器，可选使用我的默认配置文件，这样我就处于登录状态
- 导航到一个 URL，在当前标签页或新标签页中
- 在活动页面上下文中执行 JavaScript
- 对视口截图

如果我的用例需要额外的专用工具，我希望我的 agent 能快速为我生成，并把它和其他工具放在一起。

## 常见浏览器开发者工具对你的 agent 的问题

对于我上面展示的用例，人们会推荐 [Playwright MCP](https://github.com/microsoft/playwright-mcp) 或 [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp)。两者都不错，但它们需要面面俱到。Playwright MCP 有 21 个工具，占用 13.7k tokens（Claude 上下文的 6.8%）。Chrome DevTools MCP 有 26 个工具，占用 18.0k tokens（9.0%）。这么多工具会让你的 agent 困惑，尤其是与其他 MCP 服务器和内置工具一起使用时。

使用这些工具还意味着你会受制于可组合性问题：任何输出都必须经过你的 agent 的上下文。你可以在某种程度上通过使用子 agent 来解决，但那样你又会把子 agent 带来的所有问题一并卷入。

## 拥抱 Bash（和代码）

这是我那组最小的工具，通过 README.md 展示：

```
# Browser Tools

Minimal CDP tools for collaborative site exploration.

## Start Chrome

\`\`\`bash
./start.js              # Fresh profile
./start.js --profile    # Copy your profile (cookies, logins)
\`\`\`

Start Chrome on `:9222` with remote debugging.

## Navigate

\`\`\`bash
./nav.js https://example.com
./nav.js https://example.com --new
\`\`\`

Navigate current tab or open new tab.

## Evaluate JavaScript

\`\`\`bash
./eval.js 'document.title'
./eval.js 'document.querySelectorAll("a").length'
\`\`\`

Execute JavaScript in active tab (async context).

## Screenshot

\`\`\`bash
./screenshot.js
\`\`\`

Screenshot current viewport, returns temp file path.
```

这就是我喂给 agent 的全部内容。这是一小把工具，涵盖了我的用例的所有基础需求。每个工具都是一个使用 [Puppeteer Core](https://pptr.dev/) 的简单 Node.js 脚本。通过阅读那份 README，agent 知道有哪些可用工具、何时使用它们，以及如何通过 Bash 使用它们。

当我开始一个需要 agent 与浏览器交互的会话时，我只需告诉它完整读取那个文件，这就是它高效工作所需的全部。让我们逐一看看它们的实现，看看代码实际有多少。

### start 工具

agent 需要能够启动新的浏览器会话。对于抓取任务，我经常想使用我实际的 Chrome 配置文件，这样我在各处都处于登录状态。这个脚本要么把我的 Chrome 配置文件 rsync 到临时文件夹（Chrome 不允许在默认配置文件上调试），要么全新启动：

```
#!/usr/bin/env node

import { spawn, execSync } from "node:child_process";
import puppeteer from "puppeteer-core";

const useProfile = process.argv[2] === "--profile";

if (process.argv[2] && process.argv[2] !== "--profile") {
	console.log("Usage: start.ts [--profile]");
	console.log("\nOptions:");
	console.log("  --profile  Copy your default Chrome profile (cookies, logins)");
	console.log("\nExamples:");
	console.log("  start.ts            # Start with fresh profile");
	console.log("  start.ts --profile  # Start with your Chrome profile");
	process.exit(1);
}

// Kill existing Chrome
try {
	execSync("killall 'Google Chrome'", { stdio: "ignore" });
} catch {}

// Wait a bit for processes to fully die
await new Promise((r) => setTimeout(r, 1000));

// Setup profile directory
execSync("mkdir -p ~/.cache/scraping", { stdio: "ignore" });

if (useProfile) {
	// Sync profile with rsync (much faster on subsequent runs)
	execSync(
		'rsync -a --delete "/Users/badlogic/Library/Application Support/Google/Chrome/" ~/.cache/scraping/',
		{ stdio: "pipe" },
	);
}

// Start Chrome in background (detached so Node can exit)
spawn(
	"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome",
	["--remote-debugging-port=9222", `--user-data-dir=${process.env["HOME"]}/.cache/scraping`],
	{ detached: true, stdio: "ignore" },
).unref();

// Wait for Chrome to be ready by attempting to connect
let connected = false;
for (let i = 0; i < 30; i++) {
	try {
		const browser = await puppeteer.connect({
			browserURL: "http://localhost:9222",
			defaultViewport: null,
		});
		await browser.disconnect();
		connected = true;
		break;
	} catch {
		await new Promise((r) => setTimeout(r, 500));
	}
}

if (!connected) {
	console.error("✗ Failed to connect to Chrome");
	process.exit(1);
}

console.log(`✓ Chrome started on :9222${useProfile ? " with your profile" : ""}`);
```

agent 需要知道的全部就是用 Bash 运行 start.js 脚本，带或不带 `--profile`。

### nav 工具

浏览器运行起来后，agent 需要导航到 URL，可以在新标签页或活动标签页中。这正是 nav 工具提供的：

```
#!/usr/bin/env node

import puppeteer from "puppeteer-core";

const url = process.argv[2];
const newTab = process.argv[3] === "--new";

if (!url) {
	console.log("Usage: nav.js <url> [--new]");
	console.log("\nExamples:");
	console.log("  nav.js https://example.com       # Navigate current tab");
	console.log("  nav.js https://example.com --new # Open in new tab");
	process.exit(1);
}

const b = await puppeteer.connect({
	browserURL: "http://localhost:9222",
	defaultViewport: null,
});

if (newTab) {
	const p = await b.newPage();
	await p.goto(url, { waitUntil: "domcontentloaded" });
	console.log("✓ Opened:", url);
} else {
	const p = (await b.pages()).at(-1);
	await p.goto(url, { waitUntil: "domcontentloaded" });
	console.log("✓ Navigated to:", url);
}

await b.disconnect();
```

### 执行 JavaScript 工具

agent 需要执行 JavaScript 来读取和修改活动标签页的 DOM。它编写的 JavaScript 在页面上下文中运行，因此不必在 Puppeteer 本身上瞎折腾。它只需知道如何使用 DOM API 编写代码，而它当然知道怎么做：

```
#!/usr/bin/env node

import puppeteer from "puppeteer-core";

const code = process.argv.slice(2).join(" ");
if (!code) {
	console.log("Usage: eval.js 'code'");
	console.log("\nExamples:");
	console.log('  eval.js "document.title"');
	console.log('  eval.js "document.querySelectorAll(\'a\').length"');
	process.exit(1);
}

const b = await puppeteer.connect({
	browserURL: "http://localhost:9222",
	defaultViewport: null,
});

const p = (await b.pages()).at(-1);

if (!p) {
	console.error("✗ No active tab found");
	process.exit(1);
}

const result = await p.evaluate((c) => {
	const AsyncFunction = (async () => {}).constructor;
	return new AsyncFunction(`return (${c})`)();
}, code);

if (Array.isArray(result)) {
	for (let i = 0; i < result.length; i++) {
		if (i > 0) console.log("");
		for (const [key, value] of Object.entries(result[i])) {
			console.log(`${key}: ${value}`);
		}
	}
} else if (typeof result === "object" && result !== null) {
	for (const [key, value] of Object.entries(result)) {
		console.log(`${key}: ${value}`);
	}
} else {
	console.log(result);
}

await b.disconnect();
```

### 截图工具

有时 agent 需要对页面有视觉印象，所以自然需要一个截图工具：

```
#!/usr/bin/env node

import { tmpdir } from "node:os";
import { join } from "node:path";
import puppeteer from "puppeteer-core";

const b = await puppeteer.connect({
	browserURL: "http://localhost:9222",
	defaultViewport: null,
});

const p = (await b.pages()).at(-1);

if (!p) {
	console.error("✗ No active tab found");
	process.exit(1);
}

const timestamp = new Date().toISOString().replace(/[:.]/g, "-");
const filename = `screenshot-${timestamp}.png`;
const filepath = join(tmpdir(), filename);

await p.screenshot({ path: filepath });

console.log(filepath);

await b.disconnect();
```

这会对活动标签页的当前视口截图，将其写入临时目录中的 .png 文件，并把文件路径输出给 agent；agent 随后可以读取它，用自己的视觉能力「看到」图像。

## 好处

那么，这与我上面提到的 MCP 服务器相比如何？首先，我可以在需要时引入 README，而不必在每个会话中为它付出代价。这与 Anthropic 最近推出的 skills 能力非常相似。只不过它更加随用随取，而且适用于任何编程智能体。我只需指示我的 agent 读取 README 文件。

附注：包括我在内的许多人在 Anthropic 发布 skills 系统之前就使用过这类设置。你可以在我的 [「Prompts are Code」博客文章](/posts/2025-06-02-prompts-are-code/) 或我的小项目 [sitegeist.ai](https://sitegeist.ai) 中看到类似的东西。[Armin](https://lucumr.pocoo.org/2025/8/18/code-mcps/) 之前也谈到过 Bash 和代码相较于 MCP 的强大之处。Anthropic 的 skills 增加了渐进式披露（progressive disclosure，我很喜欢），并让几乎不熟悉技术的用户也能在几乎所有产品中使用它们（我也很喜欢）。

说到 README，它不像上面提到的 MCP 服务器那样引入 13,000 到 18,000 个 token，这份 README 只有区区 225 个 token。这种效率来自模型知道如何编写代码和使用 Bash。我通过大量依赖它们已有的知识来节省上下文空间。

这些简单的工具也是可组合的。agent 不必把一次调用的输出读入上下文，而是可以决定将其保存到文件，供之后由自己或代码处理。agent 还可以轻松地在单条 Bash 命令中串联多次调用。

如果我发现某个工具的输出不够节省 token，我可以直接改变输出格式。这取决于你使用哪个 MCP 服务器，有些很难做到，有些则根本做不到。

而且根据我的需要添加新工具或修改现有工具简单得离谱。让我演示一下。

## 添加 pick 工具

当我和 agent 尝试为某个特定网站设计抓取方法时，如果我能直接通过点击把 DOM 元素指给它，通常会更高效。为了让它超级简单，我可以直接构建一个选择器。以下是我添加到 README 的内容：

```
## Pick Elements

\`\`\`bash
./pick.js "Click the submit button"
\`\`\`

Interactive element picker. Click to select, Cmd/Ctrl+Click for multi-select, Enter to finish.
```

以下是代码：

```
#!/usr/bin/env node

import puppeteer from "puppeteer-core";

const message = process.argv.slice(2).join(" ");
if (!message) {
	console.log("Usage: pick.js 'message'");
	console.log("\nExample:");
	console.log('  pick.js "Click the submit button"');
	process.exit(1);
}

const b = await puppeteer.connect({
	browserURL: "http://localhost:9222",
	defaultViewport: null,
});

const p = (await b.pages()).at(-1);

if (!p) {
	console.error("✗ No active tab found");
	process.exit(1);
}

// Inject pick() helper into current page
await p.evaluate(() => {
	if (!window.pick) {
		window.pick = async (message) => {
			if (!message) {
				throw new Error("pick() requires a message parameter");
			}
			return new Promise((resolve) => {
				const selections = [];
				const selectedElements = new Set();

				const overlay = document.createElement("div");
				overlay.style.cssText =
					"position:fixed;top:0;left:0;width:100%;height:100%;z-index:2147483647;pointer-events:none";

				const highlight = document.createElement("div");
				highlight.style.cssText =
					"position:absolute;border:2px solid #3b82f6;background:rgba(59,130,246,0.1);transition:all 0.1s";
				overlay.appendChild(highlight);

				const banner = document.createElement("div");
				banner.style.cssText =
					"position:fixed;bottom:20px;left:50%;transform:translateX(-50%);background:#1f2937;color:white;padding:12px 24px;border-radius:8px;font:14px sans-serif;box-shadow:0 4px 12px rgba(0,0,0,0.3);pointer-events:auto;z-index:2147483647";

				const updateBanner = () => {
					banner.textContent = `${message} (${selections.length} selected, Cmd/Ctrl+click to add, Enter to finish, ESC to cancel)`;
				};
				updateBanner();

				document.body.append(banner, overlay);

				const cleanup = () => {
					document.removeEventListener("mousemove", onMove, true);
					document.removeEventListener("click", onClick, true);
					document.removeEventListener("keydown", onKey, true);
					overlay.remove();
					banner.remove();
					selectedElements.forEach((el) => {
						el.style.outline = "";
					});
				};

				const onMove = (e) => {
					const el = document.elementFromPoint(e.clientX, e.clientY);
					if (!el || overlay.contains(el) || banner.contains(el)) return;
					const r = el.getBoundingClientRect();
					highlight.style.cssText = `position:absolute;border:2px solid #3b82f6;background:rgba(59,130,246,0.1);top:${r.top}px;left:${r.left}px;width:${r.width}px;height:${r.height}px`;
				};

				const buildElementInfo = (el) => {
					const parents = [];
					let current = el.parentElement;
					while (current && current !== document.body) {
						const parentInfo = current.tagName.toLowerCase();
						const id = current.id ? `#${current.id}` : "";
						const cls = current.className
							? `.${current.className.trim().split(/\s+/).join(".")}`
							: "";
						parents.push(parentInfo + id + cls);
						current = current.parentElement;
					}

					return {
						tag: el.tagName.toLowerCase(),
						id: el.id || null,
						class: el.className || null,
						text: el.textContent?.trim().slice(0, 200) || null,
						html: el.outerHTML.slice(0, 500),
						parents: parents.join(" > "),
					};
				};

				const onClick = (e) => {
					if (banner.contains(e.target)) return;
					e.preventDefault();
					e.stopPropagation();
					const el = document.elementFromPoint(e.clientX, e.clientY);
					if (!el || overlay.contains(el) || banner.contains(el)) return;

					if (e.metaKey || e.ctrlKey) {
						if (!selectedElements.has(el)) {
							selectedElements.add(el);
							el.style.outline = "3px solid #10b981";
							selections.push(buildElementInfo(el));
							updateBanner();
						}
					} else {
						cleanup();
						const info = buildElementInfo(el);
						resolve(selections.length > 0 ? selections : info);
					}
				};

				const onKey = (e) => {
					if (e.key === "Escape") {
						e.preventDefault();
						cleanup();
						resolve(null);
					} else if (e.key === "Enter" && selections.length > 0) {
						e.preventDefault();
						cleanup();
						resolve(selections);
					}
				};

				document.addEventListener("mousemove", onMove, true);
				document.addEventListener("click", onClick, true);
				document.addEventListener("keydown", onKey, true);
			});
		};
	}
});

const result = await p.evaluate((msg) => window.pick(msg), message);

if (Array.isArray(result)) {
	for (let i = 0; i < result.length; i++) {
		if (i > 0) console.log("");
		for (const [key, value] of Object.entries(result[i])) {
			console.log(`${key}: ${value}`);
		}
	}
} else if (typeof result === "object" && result !== null) {
	for (const [key, value] of Object.entries(result)) {
		console.log(`${key}: ${value}`);
	}
} else {
	console.log(result);
}

await b.disconnect();
```

每当我觉得自己直接点击一堆 DOM 元素比让 agent 去弄清楚 DOM 结构更快时，我就可以告诉它使用 pick 工具。它超级高效，让我能很快构建抓取器。如果网站的 DOM 布局变了，用它调整抓取器也非常棒。

如果你难以理解这个工具是做什么的，别担心，我会在博客末尾放一个视频，你可以在那里看到它的实际效果。在看那个之前，让我再展示一个额外的工具。

## 添加 cookies 工具

在我最近的一次抓取冒险中，我需要那个网站的 HTTP-only cookies，这样确定性抓取器就能假装是我。执行 JavaScript 工具无法处理这一点，因为它在页面上下文中执行。但我花了不到一分钟就指示 Claude 创建那个工具、把它加入 readme，然后我们就开工了。

![](images/img-02-da0660.png)

这比调整、测试和调试现有的 MCP 服务器容易多了。

## 一个人为的例子

让我用一个刻意构造的例子来演示这组工具的用法。我着手构建一个简单的 Hacker News 抓取器，基本上由我为 agent 挑选 DOM 元素，然后它基于这些元素编写一个最小的 Node.js 抓取器。以下是它的实际效果。我把 Claude 一如往常缓慢的几个片段做了加速。

[视频：Hacker News 抓取演示](https://mariozechner.at/posts/2025-11-02-what-if-you-dont-need-mcp/media/scrape.mp4)

现实世界中的抓取任务会更复杂一些。而且对于 Hacker News 这样简单的网站，也没必要这样做。但你明白意思。

最终的 token 统计：

![](images/img-04-3c6553.png)

## 让它跨 agent 复用

以下是我的设置方式，这样我就能在 Claude Code 和其他 agent 中使用它。我的主目录里有一个 `agent-tools` 文件夹。然后我把各个工具的仓库，比如上面的浏览器工具仓库，克隆到那个文件夹里。再设置一个 alias：

```
alias cl="PATH=$PATH:/Users/badlogic/agent-tools/browser-tools:<other-tool-dirs> && claude --dangerously-skip-permissions"
```

这样所有脚本对 Claude 的会话都可用，但不会污染我的正常环境。我还给每个脚本加上完整工具名前缀，例如 `browser-tools-start.js`，以消除名称冲突。我还在 README 中加一句告诉 agent，所有脚本都是全局可用的。这样，agent 就不必仅仅为了调用工具脚本而更改工作目录，从而节省一些 token，并减少 agent 因不断变化的工作目录而困惑的机会。

最后，我通过 `/add-dir` 把 agent 工具目录作为工作目录加入 Claude Code，这样我就可以用 `@README.md` 引用某个工具的 README 文件，把它放进 agent 的上下文。比起 Anthropic 的 skill 自动发现，我更喜欢这种方式，因为我发现后者在实践中并不总是可靠。这也意味着我又节省了一些 token：Claude Code 会把它能找到的所有 skills 的所有 frontmatter 注入系统提示（或第一条用户消息，我忘了，见 <https://cchistory.mariozechner.at>）

## 结论

构建这些工具简单得离谱，给你所需的全部自由，并让你、你的 agent 和你的 token 用量都很高效。你可以在 [GitHub](https://github.com/badlogic/browser-tools) 上找到这些浏览器工具。

这个一般原则适用于任何具有某种代码执行环境的 harness。跳出 MCP 的框框思考，你会发现这比使用 MCP 时必须遵循的更僵硬的结构强大得多。

不过，能力越大责任越大。你必须自己想出一套构建和维护这些工具的结构。Anthropic 的 skill 系统可以是一种方式，尽管它不太容易迁移到其他 agent。或者你可以采用我上面的设置。
