来源：https://cursor.com/changelog
取文：2026-12-15，直接下载各条目页并合并

## 2026-05-13（3.4）· Full-screen Tabs and Compact Chats

This release introduces quality-of-life improvements to the [Agents Window](https://cursor.com/docs/agent/agents-window).

### Full-screen tabs

Full screen maximizes the right panel so you can focus on a single tab.

Files, changes, canvases, PRs, browsers, and terminals can expand to fill the entire working area. This replaces the agent chat with a floating prompt bar.

[视频：演示（Mux 播放 ID WqmKCTnMhK5pNy74YyZBGV00wahZjTZEO91l2reeTpkI）](https://stream.mux.com/WqmKCTnMhK5pNy74YyZBGV00wahZjTZEO91l2reeTpkI.m3u8)

Enter and exit full screen by clicking on the expand/contract button in the panel header, using the command palette, or pressing `Cmd/Ctrl+Shift+M`.

### Compact chat responses

Compact chats give you a tighter view of your agent conversations so you can read threads more quickly without losing important context.

[视频：演示（Mux 播放 ID GG8qGJyndjv3Jj74JQ02MHBvFy02I4wg9mo1WnJiHvulo）](https://stream.mux.com/GG8qGJyndjv3Jj74JQ02MHBvFy02I4wg9mo1WnJiHvulo.m3u8)

Customize tool call density to control how much of the agent's tool activity is shown in each response:

- Compact: shows concise results with minimal tool traces
- Balanced: includes important intermediate steps
- Detailed: provides near-complete step-by-step context

#### Improvements (8)↓↑

- Improved PR tabs by adding clearer review states, better reviewer/thread visibility, and more predictable PR tab actions.
- Improved long-chat scrolling to make it smoother, added better undo grouping in prompt input, and improved behavior while streaming.
- Added clearer status text for background/resumed tasks.
- Added cleaner environment/repo selection and better persistence when switching contexts.
- Improved MCP auth token lifecycle handling.
- Removed noisy in-app terminal notifications and improved shortcut behavior.
- Clarified model naming and selection behavior in the model picker and added stronger fallback handling.
- Improved search and navigation to make it faster and more reliable in large workspaces.

#### Bug Fixes (9)↓↑

- Fixed PR tab bugs affecting branch lookup, header state, and diff loading.
- Fixed background task reliability issues like resume failures, interrupt edge cases, and incorrect status scoping on resumed subagents.
- Fixed cloud agents bugs blocking setup, state merge/persistence bugs, and multi-repo identity issues.
- Fixed MCP/OAuth reliability bugs like transient 401/stale-token cases and large-token handling edge cases.
- Fixed edge cases around slash menu + approval regressions, ask-question flow issues, and paste-chunk handling.
- Fixed keyboard shortcuts bugs in modals, vim/emacs caret style leakage, and other key handling.
- Fixed hook invocation/path-length issues and Git prompt-related regressions.
- Fixed model-routing mismatches, proxy body normalization, and thought-chunk forwarding issues.
- Fixed webhook auth/hostname resolution, GHES installation persistence, and mirrored-repo behavior.

## 2026-05-13（3.4）· Development environments for cloud agents

To take engineering tasks from start to finish, agents need a development environment similar to the setup on your laptop: cloned repositories, installed dependencies, credentials for internal toolchains, and access to build systems.

[视频：演示（Mux 播放 ID xdTgNoKyeBGVSnlRRcytvlv2ZOFoofJFmDBr01pW3jOQ）](https://stream.mux.com/xdTgNoKyeBGVSnlRRcytvlv2ZOFoofJFmDBr01pW3jOQ.m3u8)

This release introduces new tools for teams to configure development environments for their agents. Cursor also can use these tools to set up and maintain environments for you. Together, this makes it easier for teams to run fleets of parallelized agents that handle tasks from end-to-end, inside development environments you fully control.

### Multi-repo environments

Cloud agents and automations now support multi-repo environments, building off our work on [multi-root workspaces](https://cursor.com/changelog/04-24-26#multi-root-workspaces-in-agents-window). You can configure a single environment with all the repositories an agent needs for its work, with re-use across sessions.

[视频：演示（Mux 播放 ID 5RdKy3yJP02IrgsvSqfNm4Zyi2r02LCUDpYUgY4ey5VLk）](https://stream.mux.com/5RdKy3yJP02IrgsvSqfNm4Zyi2r02LCUDpYUgY4ey5VLk.m3u8)

### Environment configuration as code

To make it easier to change, debug, and review environment definitions, we have improved Dockerfile-based configuration.

This includes support for build secrets, making it easy to securely access private package registries directly from your Dockerfiles. Build secrets are scoped to the build step and aren't passed to the running agent's environment.

![Environment configuration as code](images/img-01-44ab5a.png)

We've also upgraded layer caching, so that only the updated layers of your image rebuild when you change the Dockerfile. Builds that hit the cache run 70% faster.

### Improved agent-led environment setup

As Cursor configures your environment, it will ask you questions, flag missing credentials, and validate that your environment is set up properly.

![Improved agent setup](images/img-02-4bc80e.png)

Cursor will always show you the version of the environment your agent is running in. If your environment configuration fails, it will default to a base image with clear warning signs so that your cloud agents can keep running instead of immediately failing.

### Environment governance and security controls

Every development environment now has its own version history that users can review and roll back. Admins can also restrict rollback permissions to admins only. An audit log captures every action team members take on environments, giving security teams full visibility into who changed what.

Egress and secrets can now be scoped at the development environment level. Secrets configured for one environment aren't accessible from any other.

[视频：演示（Mux 播放 ID kKiREtXuXw4znqql8QDItOf01abz56QLNfNL7svGXLXM）](https://stream.mux.com/kKiREtXuXw4znqql8QDItOf01abz56QLNfNL7svGXLXM.m3u8)

Learn more about agent development environments in our [announcement](https://cursor.com/blog/cloud-agent-development-environments) and [docs](https://cursor.com/docs/cloud-agent/setup).

## 2026-05-11· Cursor in Microsoft Teams

Cursor is now available in Microsoft Teams.

Mention @Cursor in any Teams channel to delegate a task to a [cloud agent](https://cursor.com/docs/cloud-agent) or pull information from Cursor into Teams.

[视频：演示（Mux 播放 ID TfyuhEPVOHhiRWgSJhsxVoEqW1Q5pLq01VeBShOx2S6s）](https://stream.mux.com/TfyuhEPVOHhiRWgSJhsxVoEqW1Q5pLq01VeBShOx2S6s.m3u8)

Cursor automatically picks the right repository and model based on your prompt and recent agent activity. It reads the entire thread for context before implementing a solution and creating a PR for your team to review.

Get started by installing the integration in the [Cursor dashboard](https://cursor.com/dashboard/integrations#integrations). Learn more in our [docs](https://cursor.com/docs/integrations/microsoft-teams).

## 2026-05-11· Bugbot Effort Levels

Teams admins and Individual plan users can now customize the effort level Bugbot uses for its PR reviews, with three different configurations:

- **Default:** Bugbot continues to use the same effort level as it does today. Optimized for efficiency and speed.
- **High:** Bugbot spends more time reasoning. Reviews are more expensive and take longer, but Bugbot may find more bugs.
- **Custom:** Describe in natural language when Bugbot should use default or high effort. Cursor will dynamically set effort levels based on your instructions.

Customers must be on usage-based billing for Bugbot to customize effort levels. Learn more in our [docs](https://cursor.com/docs/bugbot#effort-levels) and go to your [Bugbot dashboard](https://cursor.com/dashboard/bugbot#effort-levels) to get started.

[视频：演示（Mux 播放 ID BaK6x9qICE02O5ZmTspe00e6ekw95ttc00vEuuXutCUoyI）](https://stream.mux.com/BaK6x9qICE02O5ZmTspe00e6ekw95ttc00vEuuXutCUoyI.m3u8)

#### Bugbot improvements↓↑

- With default effort, Bugbot finds 0.7 bugs per run, on average. Over 79% of these bugs are resolved by users at merge time.
- With high effort, Bugbot finds 0.95 bugs per run, on average.

## 2026-05-07（3.3）· PR Review, Build Plan in Parallel, and Split PRs

This release introduces a new PR review experience, faster execution on plans through parallel agents, and new quick-action pills for common workflows.

### PR review

A new PR review experience is now available in Cursor 3. Take PRs from creation to merge all in one place.

- The Reviews tab now shows inline review threads and top-level PR comments.
- The Commits tab gives you a focused view of commit history for the PR.
- The Changes tab makes it easier to navigate larger PRs with a file tree and changes picker.

You can see useful context like reviewer status and pending review banners, and quick action pills allow you to take next steps faster.

[视频：演示（Mux 播放 ID PqXuAw00n1VNzGAEacCR6xNGEclQRIJ9KeuiRZgCZXMg）](https://stream.mux.com/PqXuAw00n1VNzGAEacCR6xNGEclQRIJ9KeuiRZgCZXMg.m3u8)

### Build in parallel from plans

Cursor can now execute on plans faster by multitasking across tasks instead of tackling them one at a time.

Click "Build in Parallel" to have it identify independent parts of your plan and run them simultaneously using async subagents. Cursor will keep dependent steps in order when needed.

[视频：演示（Mux 播放 ID 9ql1Yd2SqYscIq1YLrCiXfxvYbPttWyImozrKqSNmlY）](https://stream.mux.com/9ql1Yd2SqYscIq1YLrCiXfxvYbPttWyImozrKqSNmlY.m3u8)

### Split changes into PRs

When multitasking in Cursor, you can now use a built-in quick action to split changes into PRs.

It will use chat context to identify logical slices, default to independent PRs unless dependencies are required, create a backup snapshot, and propose a split plan for your approval.

[视频：演示（Mux 播放 ID gR933Bg3KIVFKu02tHOt00lcYzEvCN2LXuDsEKlTg7eVI）](https://stream.mux.com/gR933Bg3KIVFKu02tHOt00lcYzEvCN2LXuDsEKlTg7eVI.m3u8)

### Pin skills as quick actions

You can now pin your most commonly used skills as quick-action pills for faster access.

[视频：演示（Mux 播放 ID YWKMAD33KVj01ASZQXeDvogLOSlvJ8xjzzNLyLjUria00）](https://stream.mux.com/YWKMAD33KVj01ASZQXeDvogLOSlvJ8xjzzNLyLjUria00.m3u8)

#### Improvements (6)↓↑

- Added the ability to control Explore subagent behavior from settings: choose a specific model for Explore subagents to run on, inherit the same model as the parent agent, or disable Explore subagents altogether.
- Added support for general model names for subagent configuration (i.e., set `model: opus` to have subagents always use the newest Opus model).
- `/multitask` is now available in the editor for running async subagents to parallelize your requests instead of adding them to the queue.
- Improved prompt input undo grouping, so undo/redo feels more natural during edits.
- Improved long-chat handling and reduced jumpiness and other surprising behaviors.
- Made MCP connection behavior more predictable, and added explicit stale token cleanup on re-auth.

#### Bug Fixes (5)↓↑

- Fixed terminal interaction bugs in the agents window, including editing shortcut issues and approval/overlay edge cases.
- Fixed several slash menu and input-approval regressions.
- Fixed MCP auth edge cases, including transient 401 handling and stale credential behavior.
- Fixed multi-repo environment selection and cache issues.
- Fixed various cloud agent timing and hydration edge cases that could degrade reliability.

## 2026-05-06（3.3）· Context Usage Breakdown

You can now see a breakdown of your agent's [context usage](https://cursor.com/docs/agent/prompting#context-usage).

Use these stats to diagnose context issues and improve your setup across rules, skills, MCPs, and subagents.

[视频：演示（Mux 播放 ID jMEERy8pyoiiCtGZZWM8z2wD6vtunKyMZ02j3SHMb02ho）](https://stream.mux.com/jMEERy8pyoiiCtGZZWM8z2wD6vtunKyMZ02j3SHMb02ho.m3u8)

## 2026-05-04· Model controls, spend management, and usage analytics

This release introduces updates for Enterprise admins: a new system for model controls, updated spend management, and more detail for usage analytics.

### Model access controls

Admins can now set more granular allow or blocklists at the model and provider level. You can block entire providers or specific model configurations for speed and context window size.

Enterprises also have the option to block new providers or model versions by default.

Customers with existing blocklists will need to migrate to the new system by June 1st. Admins should go to their [team model settings](https://cursor.com/dashboard/team-settings/models) in the Cursor dashboard to get started.

### Soft spend limits and intelligent alerts

Admins can now set soft limits instead of hard limits to avoid blocking users. Cursor can also monitor usage and sends automatic alerts to users reaching 50%, 80%, and 100% of their soft or hard limits.

This keeps users productive while giving admins and users visibility into consumption patterns.

Go to the [spend management settings](https://cursor.com/dashboard/spending) in the Cursor dashboard to get started.

### Updated usage analytics tab

Admins can now filter usage by specific users, or break it down by product surface: clients, Cloud Agents, automations, Bugbot, and Security Review.

Go to the [usage analytics tab](https://cursor.com/dashboard/usage) in the Cursor dashboard to get started.

## 2026-05-01· Team Marketplace Updates

Admins can now create a [team marketplace](https://cursor.com/docs/plugins#team-marketplaces) without connecting a repository first. Add, remove, and configure install behavior for first-party plugins directly in team marketplace settings.

[视频：演示（Mux 播放 ID fXRtfPkiakT6Xi01BSY57Vno6KvSEhkorcTvgnjUO02WM）](https://stream.mux.com/fXRtfPkiakT6Xi01BSY57Vno6KvSEhkorcTvgnjUO02WM.m3u8)

Plugins bundle capabilities like MCP servers, skills, subagents, rules, and hooks that extend agents with custom functionality. Each plugin can be distributed in one of three ways:

1. Default Off: users can discover and opt in
2. Default On: users get the plugin installed by default, but can opt out
3. Required: users always have the plugin and cannot uninstall it

Get started in the [Cursor dashboard](https://cursor.com/dashboard/plugins#team-marketplaces).

## 2026-04-30· Cursor Security Review

[Cursor Security Review](https://cursor.com/docs/security-review) is now in beta on Teams and Enterprise plans. You can run two types of always-on security agents: Security Reviewer and Vulnerability Scanner.

### Security Reviewer

Security Reviewer checks every PR for security vulnerabilities, auth regressions, privacy and data-handling risks, agent tool auto-approvals, and prompt injection attacks. It will leave inline comments at the exact diff location with severity and remediation.

![Security Reviewer leaving inline comments on a pull request diff.](images/img-03-79bed5.png)

### Vulnerability Scanner

Vulnerability Scanner runs scheduled scans of your codebase to check for known vulnerabilities, outdated dependencies, and configuration issues. You can configure it to send updates of its findings in Slack.

![Vulnerability Scanner findings and scheduled scans in Cursor.](images/img-04-cdb663.png)

---

Customize Cursor-managed security agents by adjusting triggers, adding your own instructions, giving them custom tooling, and choosing how outputs are shared. For example, you can plug in MCP servers for your existing SAST, SCA, and secrets scanners for Cursor to use as part of the review.

We're also continuously improving the runtime, harness, and models powering Cursor Security Review for a strong out-of-the-box experience.

Security agents draw from your existing usage pool. Admins can enable Security Review in the [Cursor dashboard](https://cursor.com/dashboard/security-review) to get started.

## 2026-04-29· Build programmatic agents with the Cursor SDK

We're introducing the Cursor SDK so you can build agents with the same runtime, harness, and models that power Cursor.

The agents that run in the Cursor desktop app, CLI, and web app are now accessible with a few lines of TypeScript. Run it on your machine or on Cursor's cloud against a dedicated VM, with any frontier model.

[视频：演示（Mux 播放 ID 6GD01JjCvJuWP01F92i9GFd00t01CArHGZtTwmCkFmg1ZSU）](https://stream.mux.com/6GD01JjCvJuWP01F92i9GFd00t01CArHGZtTwmCkFmg1ZSU.m3u8)

Run `npm install @cursor/sdk` to get started. You can also use Cursor's native `/sdk` skill to help you start building.

```
import { Agent } from "@cursor/sdk";

const agent = await Agent.create({
  apiKey: process.env.CURSOR_API_KEY!,
  model: { id: "composer-2.5" },
  local: { cwd: process.cwd() },
});

const run = await agent.send("Summarize what this repository does");

for await (const event of run.stream()) {
  console.log(event);
}
```

We built a few sample projects that you can access from a [public repo](https://github.com/cursor/cookbook). Fork and extend them for your own use case.

The Cursor SDK is now available for all users in public beta and is billed based on standard, token-based consumption pricing. Learn more in our [announcement](https://cursor.com/blog/typescript-sdk) and [docs](https://cursor.com/docs/sdk/typescript).

#### Updates to the Cloud Agents API↓↑

- Reworked the API around durable agents and per-prompt runs, so follow-ups, status, streaming, and cancellation are now run-scoped.
- Added first-class run streaming with SSE events, reconnect support via `Last-Event-ID`, and clearer terminal states.
- Added explicit agent lifecycle controls with archive, unarchive, and permanent delete.
- Standardized v1 response and error shapes, including structured error codes, `items` list responses, and separate `agent` / `run` objects.

## 2026-04-24（3.2）· Multitask, Worktrees, and Multi-root Workspaces

This release introduces a new way to multitask with async subagents, an improved worktrees experience, and multi-root workspaces for making cross-repo changes.

### Multitask in Agents Window

With `/multitask`, Cursor will run async subagents to parallelize your requests instead of adding them to the queue. It will also break down larger tasks into smaller chunks for a fleet of async subagents to tackle simultaneously.

If you already have messages in the queue, you can ask Cursor to multitask on them instead of waiting for the current run to finish.

[视频：演示（Mux 播放 ID q1B8NpXVks6xict94K15h512Q72hJRR00V44EYZZqLr00）](https://stream.mux.com/q1B8NpXVks6xict94K15h512Q72hJRR00V44EYZZqLr00.m3u8)

### Worktrees in Agents Window

We've added new and improved [worktrees](https://cursor.com/docs/configuration/worktrees) in the [Agents Window](https://cursor.com/docs/agent/agents-window).

Run isolated tasks in the background across different branches. When you're ready to test changes, move any branch into your local foreground with one click.

[视频：演示（Mux 播放 ID 12of3ZTtihHpIqJuXydw3XwpqWiAWItVhB763CSV029M）](https://stream.mux.com/12of3ZTtihHpIqJuXydw3XwpqWiAWItVhB763CSV029M.m3u8)

### Multi-root workspaces in Agents Window

A single agent session can now target a reusable workspace made of multiple folders.

This allows Cursor to make cross-repo changes spanning frontend, backend, and shared libraries, without retargeting the agent every time it moves between repos.

[视频：演示（Mux 播放 ID UcKbFb5xFvtWParxTWkB3qUU402SOMa00ENtl8yppXcOU）](https://stream.mux.com/UcKbFb5xFvtWParxTWkB3qUU402SOMa00ENtl8yppXcOU.m3u8)

## 2026-04-15· Canvases

Cursor can now respond by creating interactive [canvases](https://cursor.com/docs/agent/tools/canvas).

These visualizations can include dashboards and custom interfaces built using first-party components like tables, boxes, diagrams, and charts, as well as existing Cursor components like diffs and to-do lists.

[视频：演示（Mux 播放 ID kMGs01X6Ar00THbfjzAzFC0237Det00efN1v9wiTJl5eFtE）](https://stream.mux.com/kMGs01X6Ar00THbfjzAzFC0237Det00efN1v9wiTJl5eFtE.m3u8)

In the [Agents Window](https://cursor.com/docs/agent/agents-window), canvases are durable artifacts that live in the side panel alongside the terminal, browser, and source control.

Try it out in [Cursor 3.1](https://cursor.com/download) in the Agents Window or the editor. Read more in our [announcement](https://cursor.com/blog/canvas).

## 2026-04-14· CLI Debug Mode and /btw Support

We've shipped quality-of-life improvements to the Cursor CLI to make working with agents in the terminal more delightful.

### Debug Mode in CLI

Use `/debug` to find root causes and fix tricky bugs that are hard to reproduce or understand. In [Debug Mode](https://cursor.com/docs/agent/debug-mode), Cursor generates hypotheses, adds log statements, and uses runtime information to pinpoint the issue before making a targeted fix.

[视频：演示（Mux 播放 ID 9SCgRyiC1XJFn79uPc9d7HEj1aJsXqbyiZkVslSBeds）](https://stream.mux.com/9SCgRyiC1XJFn79uPc9d7HEj1aJsXqbyiZkVslSBeds.m3u8)

### /btw support in CLI

Ask a quick side question without derailing the agent's main task. `/btw` allows you to get clarification on the change Cursor is making without stopping the current run.

[视频：演示（Mux 播放 ID KWDDXdjNC00FYNGMYujRmOE9SJDBlX02zalko8602qzIkM）](https://stream.mux.com/KWDDXdjNC00FYNGMYujRmOE9SJDBlX02zalko8602qzIkM.m3u8)

### Configuration menu in CLI

`/config` opens an interactive settings panel inside the CLI where you can view and change behavior, such as model choices, defaults, runtime preferences, and more.

[视频：演示（Mux 播放 ID M8O9j9lYwyvNbEABwR01UVMealOeimq2fzRXLGIKTIyk）](https://stream.mux.com/M8O9j9lYwyvNbEABwR01UVMealOeimq2fzRXLGIKTIyk.m3u8)

You can also ask Cursor to apply configuration changes for you using the `/update-cli-config` skill.

### Custom status bars in CLI

Customize the status bar using /statusline to surface the session and runtime signals you care about, including current mode, branch, environment, active task hints, or other session metadata.

[视频：演示（Mux 播放 ID qqToM7vHXiT00VqmBgLnlYNriS451t8ct6lkGqt00wSN00）](https://stream.mux.com/qqToM7vHXiT00VqmBgLnlYNriS451t8ct6lkGqt00wSN00.m3u8)

#### CLI Improvements↓↑

- Trigger the model picker from anywhere to switch models without clearing your prompt first.
- If Cursor detects you've enabled auto-run three times in a row, it will now proactively suggest turning it on to help avoid endless approval loops.
- The AskQuestion tool and Debug Mode now handle plaintext responses more smoothly.
- Image paste from clipboard is now supported, including `Ctrl+V` in some terminals without native paste support.
- The footer now shows your working directory, worktree, and current branch.

#### CLI Bug Fixes↓↑

- You can now reliably send the CLI to the background using `Ctrl+Z`.
- Auto-run now works in other modes like Debug Mode and Plan Mode.
- Fixed an issue where background shell processes could remain running after quitting the CLI.
- Fixed slash command handling and matching.
- Fixed keyboard handling for `Cmd+Delete`, Vim keybindings, and `Ctrl` modifier combinations.

## 2026-04-13（3.1）· Tiled Layout and Upgraded Voice Input in the Agents Window

This release introduces improvements to our Agents Window interface as part of Cursor 3.

### Tiled layout

Split your current view into panes to run and manage several agents in parallel. The tiled layout makes it easier to multi-task and compare outputs across agents without jumping between tabs.

Expand panes to focus on a conversation, drag agents into tiles, and use keybindings for quick navigation and organization. Your setup also persists across sessions.

[视频：演示（Mux 播放 ID 027nRU502XA01jiuaShIJv9SjB9ocpmkPALLCtzphZ6b00w）](https://stream.mux.com/027nRU502XA01jiuaShIJv9SjB9ocpmkPALLCtzphZ6b00w.m3u8)

### Upgraded voice input

Dictation through voice input is more reliable and accurate. It records your full voice clip and transcribes it with batch STT for higher-quality speech-to-text.

You can press and hold `Ctrl+M` to speak, and we've added controls to the UI while recording, such as a waveform, timer, and buttons for cancelling and confirming.

[视频：演示（Mux 播放 ID jUyRBbGL27c6PcDq4q29LJ88qK01pe5kCA3kvB1SdZus）](https://stream.mux.com/jUyRBbGL27c6PcDq4q29LJ88qK01pe5kCA3kvB1SdZus.m3u8)

### Branch selection in empty state

Previously, starting an agent from the empty state usually defaulted to your current branch. Now you can search and select a branch first, then launch a cloud agent directly against that branch.

This cuts down on additional steps to switch branches and reduces accidental runs on the wrong branch.

[视频：演示（Mux 播放 ID zOTMpKVJh5fIPnKQO01Spx01tNaDDzdycDSUskkVu6EYM）](https://stream.mux.com/zOTMpKVJh5fIPnKQO01Spx01tNaDDzdycDSUskkVu6EYM.m3u8)

### Diff to file navigation

Jump from the diff straight to the exact line in the file. Once there, you have the full power of the editor, make changes manually, use Tab, go to definition, and more.

[视频：演示（Mux 播放 ID Fv1TxwmQPtHUfXLUyhm4Sj2YGYSRcfttBKDmd8rHzNg）](https://stream.mux.com/Fv1TxwmQPtHUfXLUyhm4Sj2YGYSRcfttBKDmd8rHzNg.m3u8)

### Filters for searching files

Use include/exclude filters in "Search in Files" for scoping code search to specific file sets.

![](images/img-05-43e60e.png)

#### Agents Window Improvements↓↑

- Prompt buttons now stay in place while voice input is processing.
- Plan tabs now get the same document behaviors as files: support for reliable loading, dirty tracking, reload on plan changes, and the ability to save, copy, and export markdown.
- New agent sessions now start in your preferred project target by default.
- File tab names are now resolved within the current agent's visible tabs instead of trying to be globally unique across all other agents' tabs.
- `Cmd-K` now shows fewer, more relevant agent results, capped to the recent matching set (i.e., items that match your query and are from a recent subset).
- On macOS, text is now rendered with anti-aliasing, producing sharper character edges.
- Design Mode now lets you navigate the element tree (up, down, and sideways) with keyboard support to pick the UI element before commenting.
- The Agents Window now avoids expensive updates and fetches unless they're truly needed.
- Closing tabs is now less likely to glitch the file tree, and recovery is faster.
- Limited local diff fetches to reduce CPU/network spikes and lag in SCM views.
- File tree now responds to changes more reliably and is less likely to flicker, stale, or miss updates.
- Extension events (e.g., file change, diagnostics update) are now scoped to each workspace, reducing cross-project interference.
- Hitting enter to send a follow-up in a long chat used to hang for over a second and now feels instant.
- Large edits stream more smoothly now after cutting dropped frames by ~87%.

#### Agents Window Bug Fixes↓↑

- Fixed a bug where scrolling through long conversations used to stutter. Now it's smooth, even in large threads.
- Fixed a bug where an agent conversation full of diffs or code blocks would flash and freeze.

## 2026-04-08· Bugbot Learned Rules and MCP Support

This release introduces updates to Bugbot including the ability to self-improve in real time, MCP support, improvements to Bugbot Autofix, and the highest resolution rate to date.

### Bugbot Learned Rules

Bugbot can now learn from feedback on pull requests and turn those signals into [learned rules](https://cursor.com/docs/bugbot#learned-rules) that improve future reviews.

It looks at reactions and replies to Bugbot comments and comments from human reviewers to create candidate rules. Bugbot automatically promotes the ones that accumulate signal and disables the ones that stop being useful.

![Bugbot learned rules](images/img-06-8d55d9.png)

Read more about learned rules in our [announcement](https://cursor.com/blog/bugbot-learning) or manage learning in the [Bugbot dashboard](https://cursor.com/dashboard/bugbot/repository-rules).

### Bugbot MCP Support

Give Bugbot access to [MCP servers](https://cursor.com/docs/bugbot#mcp-support) for additional context during code reviews. On Teams and Enterprise plans, you can add tools to Bugbot in the [Bugbot dashboard](https://cursor.com/dashboard/bugbot).

![Bugbot MCP support](images/img-07-e26ccb.png)

#### Bugbot Improvements (6)↓↑

- Bugbot's resolution rate is now 78%.
- Added a "Fix All" action to apply multiple Bugbot fixes in one operation.
- Redesigned Bugbot settings, and split personal and team settings into clearer sections.
- Bugbot Autofix only runs when findings are substantial enough to warrant a fix.
- Bugbot Autofix now uses only relevant rules, reducing noise in prompting.
- Improved reliability of Bugbot Autofix CI checks on PRs.
- Simplified Bugbot check progress messages in GitHub PRs.

#### Bugbot Bug Fixes (2)↓↑

- Fixed a bug where stale privacy mode state from inactive teams could incorrectly block Bugbot Autofix.
- Fixed infra issues that caused longer than expected Bugbot run times.

## 2026-04-02（3.0）· New Cursor Interface

Cursor 3 is now available.

### Agents Window

The new Cursor interface allows you to run many agents in parallel across repos and environments: locally, in worktrees, in the cloud, and on remote SSH.

It's simpler, more powerful, and centered around agents, while keeping the depth of a development environment.

[视频：演示（Mux 播放 ID sZQK9gk9ZNqZLeRjCH02QlzVCEeBY5ktQLgkPTmLRjtU）](https://stream.mux.com/sZQK9gk9ZNqZLeRjCH02QlzVCEeBY5ktQLgkPTmLRjtU.m3u8)

To try the [Agents Window](https://cursor.com/docs/agent/agents-window), upgrade Cursor and type `Cmd+Shift+P -> Agents Window`.

You can switch back to the IDE anytime, or have both open simultaneously.

Read more in our [announcement](https://cursor.com/blog/cursor-3).

### Design Mode

In the Agents Window, you can use Design Mode to annotate and target UI elements directly in the browser.

This allows you to give more precise feedback and iterate faster by pointing the agent to exactly the part of the interface you're referring to.

[视频：演示（Mux 播放 ID UMJM00fBs7Y4V2V3LFiwrKHVjjZlZKKpMr2TnfxNp4pI）](https://stream.mux.com/UMJM00fBs7Y4V2V3LFiwrKHVjjZlZKKpMr2TnfxNp4pI.m3u8)

Keyboard shortcuts include:

- ⌘ + Shift + D to toggle to Design Mode
- Shift + drag to select an area
- ⌘ + L to add element to chat
- ⌥ + click to add element to input

### Agent Tabs in the Editor

Agent Tabs allow you to view multiple chats at once, side-by-side or in a grid.

![](images/img-08-238c17.png)

#### Editor (4)↓↑

- Added a new command `/worktree` that creates a separate git worktree so changes happen in isolation.
- Added a new command `/best-of-n` that runs the same task in parallel across multiple models, each in its own isolated worktree, then compares outcomes.
- Deprecated the previous worktree and best-of-n selection from the Editor.
- Removed cloud agents from the Editor.

#### Plugins & MCP (2)↓↑

- MCP Apps now support structured content, enabling richer tool outputs.
- Third-party plugin imports now default to **off** for Enterprises when unset, while preserving explicit Admin overrides.

#### Enterprise & Teams (3)↓↑

- Added the directory group name so audit logs are human-readable without looking up IDs.
- Added a team-level Admin setting for cloud agents that restricts creating, editing, and deleting team secrets to Admins.
- Added an Enterprise Admin control for disabling "Made with Cursor" code attribution for the entire team. Per-user settings still exist via Cursor Settings > Agent > Attribution.

#### Other Improvements (10)↓↑

- Large-file diff rendering is now much faster, smoother, and less memory-heavy.
- Agents are now better at monitoring long-running jobs.
- Added an `Await` tool that lets agents wait for background shell commands and subagents to complete, or wait for specific output such as "Ready" or "Error".
- Reduced the browser automation tool surface and tightened the subagent to use browser tools only, helping it stay more focused on the task. Also improved the browser instructions to reduce error loops, and added screenshot-based coordinate clicking as a fallback when DOM interactions are unreliable.
- Plans are now included in shared chats alongside the transcript.
- Added caching to improve Explorer subagents startup time.
- Past chat transcripts are now surfaced directly in at-mention search results.
- Added a "scroll to bottom" button in the agent panel that appears when content overflows.
- Tab bar can now span the full available width in maximized chat layouts.
- Consolidated the Early Access release track behind Nightly.

#### Bug Fixes (8)↓↑

- Fixed text area behavior for Network Access Controls so pressing `Enter` can reliably add a newline at the end of the input.
- Fixed hooks loading so multi-root workspaces read project hook files from all workspace folders instead of only the first one.
- Fixed a markdown parsing bug where parenthesized HTTP(S) links could be misread as citations.
- Fixed todo card visibility to prevent them from disappearing after all todos complete.
- Fixed Agent queued prompts that were not resuming automatically after editing operations.
- Fixed picker behavior for models that are disabled but selectable by removing misleading "not allowed" styling and auto-enabling a model when the user selects it.
- Fixed a bug where expanding/collapsing thinking blocks didn't work while streaming was still in progress.
- Fixed a bug where Shift+Enter line breaks weren't treated as multiline content, so the prompt input field could stay in an incorrect state.

## 2026-03-25· Self-hosted Cloud Agents

Cursor now supports [self-hosted cloud agents](https://cursor.com/docs/cloud-agent/self-hosted) that keep your code and tool execution entirely in your own network.

Your codebase, build outputs, and secrets all stay on internal machines running in your infrastructure, while the agent handles tool calls locally.

![Use Cursor's agent experience with workers that run inisde your own infrastructure](images/img-09-f45720.png)

Self-hosted cloud agents offer the same capabilities as Cursor-hosted cloud agents, including isolated VMs, full development environments, multi-model harnesses, plugins, and more.

Try it out today by enabling self-hosted cloud agents in your [Cursor Dashboard](https://cursor.com/dashboard/cloud-agents#self-hosted). Read more in our [announcement](https://cursor.com/blog/self-hosted-cloud-agents).

## 2026-03-19· Composer 2

[Composer 2](https://cursor.com/blog/composer-2) is now available in Cursor: frontier-level coding performance with [strong results](https://cursor.com/blog/cursorbench) on challenging coding tasks.

![Composer 2 efficiency and quality on CursorBench](images/img-10-ecb1fc.png)![Composer 2 efficiency and quality on CursorBench](images/img-11-be14d1.png)

- **Standard:** $0.50/M input, $2.50/M output tokens
- **Fast** (default): $1.50/M input, $7.50/M output tokens

Read more in our [announcement](https://cursor.com/blog/composer-2).

## 2026-03-11· New Plugins on the Cursor Marketplace

We've added more than 30 new [plugins](https://cursor.com/docs/plugins) from partners such as Atlassian, Datadog, GitLab, Glean, Hugging Face, monday.com, and PlanetScale. Cursor can now read from, write to, and take actions across more of your stack.

[视频：演示（Mux 播放 ID BgLo6ax8WgEcy4PMq5Ong1uoQwnZVwqUiIUYmnc02XHo）](https://stream.mux.com/BgLo6ax8WgEcy4PMq5Ong1uoQwnZVwqUiIUYmnc02XHo.m3u8)

Most plugins contain MCPs that cloud agents can use when kicked off manually or triggered automatically through [automations](https://cursor.com/docs/cloud-agent/automations).

Try out the new plugins at [cursor.com/marketplace](https://cursor.com/marketplace), or read more in our [announcement](https://cursor.com/blog/new-plugins).

## 2026-03-05· Automations

Cursor now supports [automations](https://cursor.com/docs/cloud-agent/automations) for building always-on agents that run based on triggers and instructions you define.

[视频：演示（Mux 播放 ID 00QMZHDmPVrg00wxQglgnYXlXZ639VpcYzMR1g314vvvs）](https://stream.mux.com/00QMZHDmPVrg00wxQglgnYXlXZ639VpcYzMR1g314vvvs.m3u8)

Automations run on schedules or are triggered by events from Slack, Linear, GitHub, PagerDuty, and webhooks.

When invoked, the agent spins up a cloud sandbox and follows your instructions using the MCPs and models you've configured. Agents also have access to a memory tool that lets them learn from past runs and improve with repetition.

Create automations at [cursor.com/automations](https://cursor.com/automations), or start from a [template](https://cursor.com/marketplace#automations). Read more in our [announcement](https://cursor.com/blog/automations).
