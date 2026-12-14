来源：https://cursor.com/blog/cursor-3
取文：2026-12-13，直接下载

Meet the new Cursor

Michael Truell & Sualeh Asif

Software development is changing, and so is Cursor.

In the last year, we moved from manually editing files to working with agents that write most of our code. How we create software will continue to evolve as we enter the [third era of software development](https://cursor.com/blog/third-era), where fleets of agents work autonomously to ship improvements.

We're building toward this future, but there is a lot of work left to make it happen. Engineers are still micromanaging individual agents, trying to keep track of different conversations, and jumping between multiple terminals, tools, and windows.

**We're introducing Cursor 3, a unified workspace for building software with agents.** The new Cursor interface brings clarity to the work agents produce, pulling you up to a higher level of abstraction, with the ability to dig deeper when you want. It's faster, cleaner, and more powerful, with a multi-repo layout, seamless handoff between local and cloud agents, and the option to switch back to the Cursor IDE at any time.

## What's new in Cursor 3

When we started building Cursor, we forked VS Code instead of building an extension so we could shape our own surface. With Cursor 3, we took that a step further by building this new interface from scratch, centered around agents.

### All your agents in one place

The new interface is inherently multi-workspace, allowing humans and agents to work across different repos.

### Run many agents in parallel

Working with agents is now much easier. All local and cloud agents appear in the sidebar, including the ones you kick off from mobile, web, desktop, Slack, GitHub, and Linear.

Cloud agents produce demos and screenshots of their work for you to verify. This is the same experience you get at [cursor.com/agents](https://cursor.com/agents), now integrated into the desktop app.

[视频：产品演示 2（Mux 播放 ID MbzkSlxi00401DojnK02hRv5KvvG02gefbAVqlyXPrq02dUY）](https://stream.mux.com/MbzkSlxi00401DojnK02hRv5KvvG02gefbAVqlyXPrq02dUY.m3u8)

### New UX for handoff between local and cloud

We made moving agents between environments really fast.

Move an agent session from cloud to local when you want to make edits and test it on your own desktop. [Composer 2](https://cursor.com/blog/composer-2), our own frontier coding model with high usage limits, is great for iterating quickly.

[视频：产品演示 3（Mux 播放 ID rLI00h9VY01wkHOBtlYS2Qo7hwQYyQZdUAaKEH02i42hy00）](https://stream.mux.com/rLI00h9VY01wkHOBtlYS2Qo7hwQYyQZdUAaKEH02i42hy00.m3u8)

In the reverse direction, you can move an agent session from local to cloud to keep it running while you're offline, or so that you can move on to the next task. This is especially useful for longer-running tasks that would otherwise get interrupted when you close your laptop.

[视频：产品演示 4（Mux 播放 ID FLecyOH6DuHcjjhp4o0100yRg9Btlb5M7Y1nJAQzrPJf8）](https://stream.mux.com/FLecyOH6DuHcjjhp4o0100yRg9Btlb5M7Y1nJAQzrPJf8.m3u8)

### Go from commit to merged PR

The new diffs view allows you to edit and review changes faster with a simpler UI. When you're ready, you can stage, commit, and manage PRs.

[视频：产品演示 5（Mux 播放 ID biAMUlQFZttEFGwnJAegRjmqBtk02lTV2fQ2MEVfcvpE）](https://stream.mux.com/biAMUlQFZttEFGwnJAegRjmqBtk02lTV2fQ2MEVfcvpE.m3u8)

## Building on the best features of Cursor

Alpha users told us that a lot of what they like about Cursor 3 is the way it combines the best parts of the IDE with more recent capabilities we've shipped in an agent-first interface.

### Files for understanding code

Dive deeper anytime by viewing files, and go to definition in the editor with full LSPs.

[视频：产品演示 6（Mux 播放 ID iW8i21zk5hy00LP4NLuDYBk5INfgVnUw6aeDKOjgJ32g）](https://stream.mux.com/iW8i21zk5hy00LP4NLuDYBk5INfgVnUw6aeDKOjgJ32g.m3u8)

### Integrated browser

Cursor can use the built-in [browser](https://cursor.com/docs/agent/tools/browser) to open, navigate, and prompt against local websites.

[视频：产品演示 7（Mux 播放 ID SUtXsaFq4FV5xh5014P5wAU163tGojX4zoHQH009jWAbI）](https://stream.mux.com/SUtXsaFq4FV5xh5014P5wAU163tGojX4zoHQH009jWAbI.m3u8)

### Plugins on the Cursor Marketplace

Browse hundreds of [plugins](https://cursor.com/docs/plugins) that extend agents with MCPs, skills, subagents, and more. Install with one click, or set up your own [team marketplace](https://cursor.com/docs/plugins#team-marketplaces) of private plugins.

[视频：产品演示 8（Mux 播放 ID lbKgS0200DGdWs00x401tDEaxtxX1lc1yzFZtqw00oTWPib8）](https://stream.mux.com/lbKgS0200DGdWs00x401tDEaxtxX1lc1yzFZtqw00oTWPib8.m3u8)

## The best way to code with AI

[视频：产品演示 1（Mux 播放 ID wZDJp401r5Xnqz6JK1CpvMiI6x76Pj6zXi5CFUooC6TM）](https://stream.mux.com/wZDJp401r5Xnqz6JK1CpvMiI6x76Pj6zXi5CFUooC6TM.m3u8)

With Cursor 3, we have the foundational pieces in place—model, product, and runtime—to build more autonomous agents and better collaboration across teams. We will also continue to invest in the IDE until codebases are self-driving.

This won't be the last time the interface for building software changes. More powerful coding models will unlock new interaction patterns. We are excited to continue to build, simplify, and transform Cursor to be the best way to code with AI.

Upgrade Cursor, and type `Cmd+Shift+P -> Agents Window` to try the new interface. Or learn more in our [docs](https://cursor.com/docs/agent/agents-window).
