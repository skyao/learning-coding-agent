来源：https://cursor.com/changelog
取文：2026-12-15，直接下载各条目页并合并

## 2026-03-04· Cursor in JetBrains IDEs

Cursor is now available in IntelliJ IDEA, PyCharm, WebStorm, and other JetBrains IDEs through the Agent Client Protocol (ACP).

[视频：演示（Mux 播放 ID UFhRUS0261RoziCyY9P8iGqY4MEW02MDtOut2VdQOczcA）](https://stream.mux.com/UFhRUS0261RoziCyY9P8iGqY4MEW02MDtOut2VdQOczcA.m3u8)

With Cursor ACP, developers who rely on JetBrains for Java and multilanguage support can use any frontier model from OpenAI, Anthropic, Google, and Cursor for agent-driven development.

Install the Cursor ACP directly in your JetBrains IDE from the ACP Registry, and authenticate with your existing Cursor account.

Read more in our [announcement](https://cursor.com/blog/jetbrains-acp).

## 2026-03-03（2.6）· MCP Apps and Team Marketplaces for Plugins

This release introduces interactive UIs in agent chats, a way for teams to share private plugins, and improvements to core capabilities like Debug mode.

#### MCP Apps

[MCP Apps](https://cursor.com/docs/mcp#mcp-apps) support interactive user interfaces like charts from [Amplitude](https://cursor.com/marketplace/amplitude), diagrams from [Figma](https://cursor.com/marketplace/figma), and whiteboards from [tldraw](https://cursor.com/marketplace/tldraw) directly inside Cursor.

#### Team marketplaces for plugins

On Teams and Enterprise plans, Admins can now create [team marketplaces](https://cursor.com/docs/plugins#team-marketplaces) to share private plugins internally. Go to the settings page to manage and distribute plugins with central governance and access controls.

[视频：演示（Mux 播放 ID CdVMfFAlX7IT9jlLWEy011I1200TBeR9Ip3JN01xujhjmI）](https://stream.mux.com/CdVMfFAlX7IT9jlLWEy011I1200TBeR9Ip3JN01xujhjmI.m3u8)

  

#### Desktop Improvements (15)↓↑

- Added support for multiple parallel Debug mode sessions.
- Debug mode now cleans up stale code after every turn.
- Debug mode now adapts the number of instrumentation logs based on the complexity.
- Added a right-click context menu and zoom support to the browser tool.
- The content from your plan files are now included in autocomplete suggestions as you type in the agent chat input.
- When you attach multiple images to a chat message, they now display as a gallery instead of a flat list.
- Added multiline support for Plan mode questions.
- Modals load faster.
- Agent workflows are faster and more predictable for multi-file edits and PR-heavy tasks.
- Improved PR and review context with more accurate file/line anchoring and clearer diff/hunk rendering.
- Smoother tool-use flows across terminal, web, and integration actions, with better handling for long multi-step runs.
- More reliable MCP setup and configuration, with cleaner tool-call UX during agent runs.
- Clearer, more consistent team and enterprise policy and access controls.
- Improved Slack integration with better linking and status behavior to make team workflows easier to follow.
- Improved reliability for longer-running agent sessions.

#### Desktop Bug Fixes (10)↓↑

- Fixed web links in the plan editor.
- Fixed refresh behavior so branch and PR status appear more reliably.
- Fixed false blockers when branches diverge during review and merge flows.
- Fixed review comments where file and line references could be incomplete or inconsistent.
- Fixed diff display so add/delete and hunk line information is preserved more accurately.
- Fixed MCP configuration dialogs that could get stuck or behave inconsistently.
- Fixed model picker showing duplicate or mismatched entries for some users.
- Fixed team permission and access control inconsistencies across organization setups.
- Fixed reliability issues in long-running workflows (timeouts, retries, abort handling) for better completion rates.
- Fixed port allocation conflicts across multiple Debug mode sessions.

#### Web Improvements & Fixes (2)↓↑

- Improved dashboard and account management with clearer visibility into overview, analytics, and collections.
- Fixed layout issues in account management and analytics views on the dashboard.

## 2026-02-26· Bugbot Autofix

Bugbot can automatically fix issues it finds in pull requests.

[Autofix](https://cursor.com/docs/bugbot#autofix) runs cloud agents on their own machines to test changes and propose fixes directly on your PR. Today, over 35% of Bugbot Autofix changes are merged into the base PR.

[视频：演示（Mux 播放 ID QphCOFfSUb7sOySZbYzCbinykHIXpQUD1hbGCYntx38）](https://stream.mux.com/QphCOFfSUb7sOySZbYzCbinykHIXpQUD1hbGCYntx38.m3u8)

Bugbot will post a comment on the original PR with a preview of the autofix changes, which you can merge using the provided @cursor command. If you'd like, you can instead configure autofix to push changes directly to your branch with no interaction required.

To enable autofix, head over to your [Bugbot dashboard](https://cursor.com/dashboard/bugbot).

Read more in our [announcement](https://cursor.com/blog/bugbot-autofix).

## 2026-02-24· Cloud Agents with Computer Use

Cloud agents can now use the software they create to test changes and demo their work.

[视频：演示（Mux 播放 ID B006e9hulodnlhryxf59bzuDVBPU8dFdmSabnuVSpnlM）](https://stream.mux.com/B006e9hulodnlhryxf59bzuDVBPU8dFdmSabnuVSpnlM.m3u8)

After onboarding onto your codebase, each agent runs in its own isolated VM with a full development environment. Cloud agents produce merge-ready PRs with artifacts (videos, screenshots, and logs) that make it possible to quickly review their changes.

Cloud agents are available anywhere you use Cursor, including web, desktop, mobile, Slack, and GitHub.

Get started at [cursor.com/onboard](http://cursor.com/onboard) to watch the agent configure itself and record a demo. Or read more in our [announcement](https://cursor.com/blog/agent-computer-use).

## 2026-02-18· CLI Improvements and Mermaid ASCII Diagrams

This release introduces the ability to hand off plans from the CLI to the cloud, in-line rendering of ASCII diagrams, and many quality-of-life improvements.

#### Plan mode improvements in CLI

When a plan is generated, the CLI now shows a persistent decision menu. You can choose to build in the cloud or build locally to execute the plan.

[视频：演示（Mux 播放 ID 2oHDWdGyFHlRJDO7EP41V01pAaS7vnPJ02UP1NcnhVsIs）](https://stream.mux.com/2oHDWdGyFHlRJDO7EP41V01pAaS7vnPJ02UP1NcnhVsIs.m3u8)

Typing `/plan` takes you back to your current plan and its action menu. We've also added keyboard shortcuts in the prompt bar so you can use arrow keys to navigate options, `Enter` to execute the selected option, and `Shift+Enter` as a shortcut for "Build in cloud."

#### Mermaid ASCII diagrams in CLI

Mermaid code blocks now render inline as ASCII diagrams in your CLI conversation. Flowcharts, sequence diagrams, state machines, class diagrams, and ER diagrams can all be displayed directly in the terminal.

`Ctrl+O` allows you to switch between the rendered diagram and the original mermaid source to see both representations.

[视频：演示（Mux 播放 ID 5hLu8JWX01GecJR9juUwez1seKSlI02rCdeTJl008ub00w00）](https://stream.mux.com/5hLu8JWX01GecJR9juUwez1seKSlI02rCdeTJl008ub00w00.m3u8)

#### Other improvements

We've also made lots of improvements to the CLI focused on tooling, quality of life, and reliability.

#### General (6)↓↑

- AI code and conversations in CLI are now tracked by [Cursor Blame](https://cursor.com/docs/integrations/cursor-blame).
- AI code attribution is now preserved by Cursor Blame when formatters like Prettier, Biome, or pre-commit hooks rewrite code.
- File deletions are tracked by Cursor Blame to reflect the full lifecycle of code.
- Clipboard operations on Linux now work with Wayland (`wl-copy`) and X11 (`xclip`) for better compatibility across desktop environments.
- Agent sessions are now saved as JSONL transcripts. Headless mode also writes transcripts, making it easier to review and debug non-interactive runs.
- CLI now stores conversation transcripts that the agent can use as context.

#### Tools (5)↓↑

- Unified domain allowlisting for WebSearch and WebFetch.
- Known-safe URLs (e.g. Cursor docs) are auto-approved without permission prompts.
- When an MCP server's credentials expire mid-session, the agent can now re-authenticate on demand instead of failing silently.
- If you skip approving an MCP server, it stays disabled for the rest of the session rather than prompting you repeatedly.
- The [sandbox](https://cursor.com/docs/agent/security/run-modes#sandbox-configuration) in the CLI now supports granular network access controls: user config only, user config with defaults, or allow all.

#### UX (14)↓↑

- `/resume` now sorts by last interaction time, not creation time, so your most recent conversations appear first.
- Model reasoning and thinking blocks are now rendered inline as they stream in.
- Markdown tables now wrap text within cells, use box-drawing borders, and correctly handle escaped pipes.
- Your message appears right after sending, and the "Generating..." indicator clears as soon as the model finishes rather than waiting for the full stream to close.
- `/auto-run`, `/max-mode`, `/vim`, and similar commands now toggle with a single invocation. Current status is shown in the command description.
- Slash commands are ranked by how closely they match what you've typed, with recency as a tie-breaker.
- Added Emacs-style navigation: **`Ctrl+N`/`Ctrl+P`** for up/down and **`Ctrl+G`** for cancel/dismiss, alongside the existing arrow keys and `Esc`.
- Added keybindings: `Alt+Delete` deletes the previous word; `Ctrl+D` exits questionnaire prompts.
- Use `--yolo` and `--force` flags to approve workspace trust, skip MCP confirmation prompts, enable auto-run, and activate web tools.
- Tool output now distinguishes "Cancelled" (you stopped it) from "Interrupted" (stopped externally).
- When the sandbox isn't available, the message now explains why for your specific OS.
- Reduced padding, removed the sandbox lock icon from shell prompts, and tightened up visual spacing throughout the CLI interface.
- CLI output now detects your terminal's dark or light background and adjusts colors to match.
- Shell and task durations now display in minutes and seconds.

#### Reliability and Bug Fixes (17)↓↑

- Auto-updates now run in the background for faster time-to-interactive.
- Reduced boot time.
- Automatically retries connection on transport errors and stalls, with checkpoint-aware state recovery.
- Background subagent resumes are now queued instead of interrupting running subagents.
- 403 errors no longer trigger logout.
- Fixed hanging headless mode when workspace trust is required; `-force` now implicitly trusts the workspace.
- `approvalMode: "unrestricted"` is now respected without requiring `-force`.
- Fixed abort restore so when no checkpoint exists, state rolls back cleanly and user text is preserved.
- Fixed `resume` in non-git workspaces.
- Fixed stale model lookup after model renames.
- Fixed auto-run not applying to delete and MCP tools when toggling with `Shift+Tab`.
- Fixed iTerm2 `Ctrl+J` for newlines.
- Hardened sudo askpass helper and fixed sudo prompts on macOS.
- Fixed Windows Delete key sending forward-delete instead of backspace.
- Fixed duplicate rendering artifacts during state transitions.
- Fixed a readability issue with user message colors on light backgrounds.
- Relative paths in `sandbox.json` now resolve correctly against their config file location.

## 2026-02-17（2.5）· Plugins, Sandbox Access Controls, and Async Subagents

This release introduces plugins for extending Cursor, improvements to core agent capabilities like subagents, and fine-grained network controls for sandboxed commands.

#### Plugins on the Cursor Marketplace

Plugins package skills, subagents, MCP servers, hooks, and rules, into a single install. The [Cursor Marketplace](https://cursor.com/marketplace) lets you discover and install plugins to extend Cursor with pre-built capabilities.

Our initial partners include Amplitude, AWS, Figma, Linear, Stripe, and more. These plugins cover workflows across design, databases, payments, analytics, and deployment.

[视频：演示（Mux 播放 ID iJAkfYpiXRJCKgdY0101rWHEnS0222UMlpYyAuncCqr01RA）](https://stream.mux.com/iJAkfYpiXRJCKgdY0101rWHEnS0222UMlpYyAuncCqr01RA.m3u8)

Browse plugins at [cursor.com/marketplace](https://cursor.com/marketplace) or install directly in the editor with `/add-plugin`.

Read more in our [announcement](https://cursor.com/blog/marketplace).

#### Sandbox network access controls

The [sandbox](https://cursor.com/docs/agent/security/run-modes#sandbox-configuration) now supports granular network access controls, as well as controls for access to directories and files on your local filesystem. Define exactly which domains the agent is allowed to reach while running sandboxed commands:

- User config only: restricted to domains in your `sandbox.json`
- User config with defaults: restricted to your allowlist plus Cursor's built-in defaults
- Allow all: unrestricted network access within the sandbox

![](images/img-01-d6b186.png)

Admins on the Enterprise plan can enforce network allowlists and denylists from the [admin dashboard](https://cursor.com/dashboard), ensuring organization-wide egress policies apply to all agent sandbox sessions.

#### Async subagents

Previously, all [subagents](https://cursor.com/docs/subagents) ran synchronously, blocking the parent agent until they complete. Subagents can now run asynchronously, allowing the parent to continue working while subagents run in the background.

Subagents can also spawn their own subagents, creating a tree of coordinated work. This allows Cursor to take on bigger tasks like multi-file features, large refactors, and challenging bugs.

[视频：演示（Mux 播放 ID C1pzAiVKQ93HjuP3P6Lhhl02wrq7ValnFuYiuMua7exY）](https://stream.mux.com/C1pzAiVKQ93HjuP3P6Lhhl02wrq7ValnFuYiuMua7exY.m3u8)

We've also made some performance improvements to subagents since our last release. They now run with lower latency, better streaming feedback, and more responsive parallel execution.

#### Improvements (16)↓↑

- Agents can now search past conversations and use chat history as context.
- The [Cursor CLI](https://cursor.com/docs/cli/overview) agent can handle the `sudo` password prompt inline for commands that require elevated privileges.
- Common operations like `git clone`, `npm install`, and `pip install` now work out of the box in the agent sandbox. You can extend or override these defaults per-project.
- When the agent is in Plan mode, you can now choose "Build in Cloud" to hand off plan execution to a Cloud Agent while you continue working locally or close your laptop.
- Toggle inline diffs on or off in your settings. By default, diffs are shown only in the review panel.
- Renamed "Duplicate Chat" to "Fork Chat" in the three-dot menu of a chat message.
- Improved permission request flow for subagents.
- Improved the performance of very long chats.
- Improved the performance of @ mentions.
- Added keyboard shortcut ⌘+Enter (Ctrl+Enter) to submit messages in agent conversations.
- Removed the Dotfile Protection setting to remove unexpected approval prompts when the agent tried to edit dotfiles.
- Removed Default Mode setting so each new agent conversation begins fresh.
- Removed Auto-Accept on Commit setting so pending diffs are automatically accepted when you commit.
- Cleaned up the More Actions chat menu.
- Added a Close button to the agent chat pane.
- Manual edits no longer create in-line diffs.

#### Bug Fixes (7)↓↑

- Fixed bug where some terminal tool calls caused degraded performance.
- Fixed keybinding behavior for Cmd+Opt Left/Right for tab navigation.
- Fixed an auto-run mode switching bug.
- Fixed errors when creating project rules with no workspace open.
- The [global ignore list](https://cursor.com/docs/reference/ignore-file#global-ignore-files) is now empty by default to fix sandboxing issues. Existing ignore patterns still work the same.
- Stopping the parent agent will always stop the child subagents.
- Enforce read-only sandbox for Ask mode even with "Run everything" enabled.

## 2026-02-12· Long-running Agents in Research Preview

Cursor can now work autonomously over longer horizons to complete larger, more complex tasks. Long-running agents plan first and finish more difficult work without human intervention.

In research preview and internal testing, long-running agents completed work that was previously too hard for regular agents. This led to larger, more complete PRs with fewer obvious follow-ups.

![](images/img-02-87bf1d.png)

Cursor's long-running agent is now available at [cursor.com/agents](https://cursor.com/agents) for Ultra, Teams, and Enterprise plans.

Read more in our [announcement](https://cursor.com/blog/long-running-agents).

## 2026-01-22（2.4）· Subagents, Skills, and Image Generation

Agents are solving increasingly complex, long-running tasks across your codebase. This release introduces new agent harness improvements for better context management, as well as many quality-of-life fixes in the editor and CLI.

#### Subagents

Subagents are independent agents specialized to handle discrete parts of a parent agent's task. They run in parallel, use their own context, and can be configured with custom prompts, tool access, and models.

The result is faster overall execution, more focused context in your main conversation, and specialized expertise for each subtask.

Cursor includes default subagents for researching your codebase, running terminal commands, and executing parallel work streams. These will automatically start improving the quality of your agent conversations in the editor and the [Cursor CLI](https://cursor.com/docs/cli/overview).

Optionally, you can define custom subagents. Learn more in our [docs](https://cursor.com/docs/subagents).

#### Skills

Cursor now supports [Agent Skills](https://cursor.com/docs/skills) in the editor and [CLI](https://cursor.com/docs/cli/overview). Agents can discover and apply skills when domain-specific knowledge and workflows are relevant. You can also invoke a skill using the slash command menu.

Define skills in `SKILL.md` files, which can include custom commands, scripts, and instructions for specializing the agent’s capabilities based on the task at hand.

Compared to always-on, declarative [rules](https://cursor.com/docs/rules), skills are better for [dynamic context discovery](https://cursor.com/blog/dynamic-context-discovery) and procedural “how-to” instructions. This gives agents more flexibility while keeping context focused.

#### Image generation

Generate images directly from Cursor's agent. Describe the image in text or upload a reference to guide the underlying image generation model (Google Nano Banana Pro).

Images are returned as an inline preview and saved to your project's `assets/` folder by default. This is useful for creating UI mockups, product assets, and visualizing architecture diagrams.

#### Cursor Blame

On the Enterprise plan, [Cursor Blame](https://cursor.com/docs/integrations/cursor-blame) extends traditional git blame with AI attribution, so you can see exactly what was AI-generated versus human-written.

When reviewing or revisiting code, each line links to a summary of the conversation that produced it, giving you the context and reasoning behind the change.

Cursor Blame distinguishes between code from Tab completions, agent runs (broken down by model), and human edits. It also lets you track AI usage patterns across your team's codebase.

#### Clarification questions from the agent

The interactive Q&A tool used by agents in Plan and Debug mode now lets agents ask clarifying questions in any conversation.

While waiting for your response, the agent can continue reading files, making edits, or running commands, then incorporate your answer as soon as it arrives.

You can also build custom subagents and skills that use this tool by instructing them to "use the ask question tool."

#### Improvements (29)↓↑

- Use `agent` to start working with the upgraded Cursor CLI in your terminal.
- [MCP](https://cursor.com/docs/mcp) server definitions and tools now live as JSON files in `.cursor`. Agents discover and load MCPs [only when needed](https://cursor.com/blog/dynamic-context-discovery), reducing token usage and keeping the context focused.
- Agents can now proactively request switching [modes](https://cursor.com/docs/agent/plan-mode) mid-conversation when it detects a different mode would be more effective for the task. You can also auto-approve and auto-reject specific transitions.
- Fast read-only diff viewer improved performance of the review changes pane.
- It's now faster to open and resize any chats which used inline code blocks.
- Agents can now read PDFs, which you can attach in chats as context.
- CLI can be linked to run as a service account.
- Improved capabilities & coverage for [hooks](https://cursor.com/docs/hooks): `stop` hook; modify prompts `beforeSubmitPrompt` ; `PreToolUse` and `PostToolUse` hooks.
- Hook commands now start 40x faster.
- The in-editor browser is now 10× faster at navigation, with more reliable click actions, drag-and-drop support, and improved text input handling. Agents can also lock the browser while working to prevent accidental interference.
- Light mode is now supported in the Cursor web dashboard.
- We've removed the peek sidebar based on your feedback.
- Windows notifications now have accept/reject buttons like MacOS.
- Users who choose to "Run Everything" will never have their agents blocked.
- Editing skills and rules files no longer requires approval in sandboxes.
- Git writes are now allowed in sandboxes.
- File edit approvals persist for the entire agent session in sandboxes.
- Out-of-workspace folder edits can be allowed for the session in sandboxes.
- Added team and MDM hooks support to CLI with more efficient execution.
- Added more hooks to CLI already supported in the editor. See the full list of hooks in our [docs](https://cursor.com/docs/hooks#hook-events).
- Added compatibility with Claude Code hooks in CLI.
- Faster startup on warm starts in CLI.
- Unified CLI permissions with the editor, including Run Everything, Auto-Run in Sandbox (if available), and Ask Every Time (allowlist).
- Improved `Ctrl+C` detection prevents accidental exits when canceling agent runsin CLI.
- `Ctrl+D` now exits immediately on empty chat, matching common shell behavior in CLI.
- Added `-continue` to quickly resume your last chat session (shorthand for `--resume=-1`) in CLI.
- `/mcp enable` and `/mcp disable` now only show relevant MCP servers in autocomplete in CLI.
- Added `/max-mode [on|off]` to toggle max mode on models that support it in CLI.
- Better vim mode support in CLI.

#### Bug Fixes (14)↓↑

- Fixed performance issue with adding more MCP server connections.
- Fixed text being truncated in Windows UI elements including chat tab titles, code block headers, and @-mentions.
- Fixed the Browser panel rendering on top of other UI components.
- Browser can now request local network permissions, fixing authentication flows with identity providers like Okta.
- Fixed issues with splitting and joining browser tabs.
- Improved message queueing with better handling, and added drag-and-drop reordering for queued items.
- Fixed chat tabs persistence after reloading or restarting the app.
- Fixed syntax highlighting issues in git worktrees.
- Fixed stale diff views from previous sessions remaining visible after app restart.
- Fixed tabs disappearing when the titlebar is hidden.
- Fixed the accept/reject diff UI sometimes not appearing when edits were made to dotfiles.
- Fixed some cases of input lag when handling rapid text changes in CLI.
- Fixed text wrapping in queued follow-ups in CLI.
- Fixed an issue allowing edit tool usage during plan mode execution in CLI.

## 2026-01-16· CLI Agent Modes and Cloud Handoff

This release brings many of the editor’s most-loved features to the [Cursor CLI](https://cursor.com/docs/cli/overview), along with improvements that make it easier to use.

#### Plan mode in CLI

Use [Plan mode](https://cursor.com/docs/agent/plan-mode) to design your approach before coding. Cursor will ask clarifying questions to refine your plan. Get started with **`/plan`** or **`--mode=plan`**.

#### Ask mode in CLI

Use [Ask mode](https://cursor.com/docs/agent/overview) to explore code without making changes, just like in the editor. Start asking questions with **`/ask`** or **`--mode=ask`**.

![](images/img-03-3a6f7b.png)

#### Handoff to Cloud Agents

Push your local conversation to a [Cloud Agent](https://cursor.com/docs/cloud-agent) and let it keep running while you're away. Prepend **`&`** to any message to send it to the cloud, then pick it back up on web or mobile at [cursor.com/agents](https://cursor.com/agents).

![](images/img-04-916e89.png)

#### Word-level Inline Diffs

Show exactly what changed with precise word-level highlighting in the CLI.

![](images/img-05-234683.png)

#### One-click MCP authentication

Connect Cursor to external tools and data sources with a new login flow supporting automatic callback handling. The agent gets access to authenticated [MCPs](https://cursor.com/docs/mcp) immediately.

Use **`/mcp list`** for an updated interactive MCP menu to browse, enable, and configure MCP servers at a glance.

#### Improvements (8)↓↑

- Added [hooks](https://cursor.com/docs/hooks) for session start/end, prompt, and stop for customizing agent lifecycle events.
- See Cursor streaks and stats with **`/usage`**.
- Added WebFetch, WebSearch tools, & approval options for granular controls over web search and fetch requests from MCP tools.
- Added **`/about`** for seeing basic details about your environment and Cursor CLI setup.
- Faster message queueing and UX.
- **`Shift+Enter`** for newlines now works in iTerm2, Ghostty, Kitty, Warp, and Zed. Run **`/setup-terminal`** to auto-configure **`/Option+Enter`** Apple Terminal, Alacritty, or VS Code. **`Ctrl+J`** and **`\+Enter`** work universally as alternatives.
- Smarter terminal environment detection for optimal keybindings and display.
- Better markdown rendering with proper links, tables, and rules.
- Menu resize handling, long line truncation, and stable state on window changes.

#### Changes (2)↓↑

- **`/list`** removed. Use **`/resume`** to see all prior conversations.
- **`/models`** removed. Use **`/model`** to see all models or select a model.

#### Bug Fixes (2)↓↑

- Fixed process hangs and silent failures. Agent runs should be more stable with fewer errors.

## 2026-01-08· New CLI Features and Improved CLI Performance

This release introduces new CLI controls for models, MCP management, rules and commands, alongside major hooks performance improvements and bug fixes.

#### Model list and selection

Use the new **`agent models`** command, **`--list-models`** flag, or **`/models`** slash command to list all available models and quickly switch between them.

#### Rules generation and management

Create new rules and edit existing ones directly from the CLI with the **`/rules`** command.

#### Enabling MCP servers

Enable and disable MCP servers on the fly with **`/mcp enable`** and **`/mcp disable`** commands.

#### New Features (7)↓↑

- Tabs are now automatically named based on chats.
- New **`agent`** command is now the primary CLI entrypoint. **`cursor-agent`** remains as a backward-compatible alias.
- Added **`agent models`** command, **`-list-models`** flag, and **`/models`** slash command to list all available models.
- Added **`/mcp enable`**, **`/mcp disable`** commands to manage MCP servers.
- Added **`/rules`** to create new rules and edit existing rules.
- Added **`/commands`** to create new commands and edit existing commands.
- Executed subcommands are now recorded in command history.
- MCP server names with spaces are now supported in all **`/mcp`** commands.

#### Hooks (3)↓↑

- Hooks now execute in parallel with merged responses, improving performance for projects with multiple hook scripts.
- Hooks execution latency reduced by 10x.
- **`afterFileEdit`** hook now correctly provides **`old_string`** with the file's previous content for proper diff capture.

#### Improvements & Bug Fixes (7)↓↑

- **`Ctrl+D`** now follows standard shell behavior, requiring a double-press to exit.
- **`Shift+Enter`** now inserts a newline instead of submitting, making it easier to write multi-line prompts.
- Fixed ghost line rendering bug where deleted lines would leave visual artifacts on screen.
- Fixed race condition where conversation state could be overwritten during turn completion.
- Fixed "Cannot find module" error related to node-pty on some platforms.
- Fixed chat name generation.
- Fixed several bugs with follow-up messages.

## 2025-12-22（2.3）· Layout Customization and Stability Improvements

For this holiday release, we've focused entirely on fixing bugs and improving stability.

This includes the core agent, layout controls, viewing code diffs, and more. We will be slowly rolling these updates out over the week, ensuring there are no regressions during your holiday coding.

#### Stability improvements

#### Stability (7)↓↑

- Cursor now separates processes running for user-installed extensions and built-in Cursor extensions, such as codebase indexing.
- Improved stability around how the agent respects auto-run preferences to prevent asking for approval on all changes if the user has selected run all or sandbox.
- Improved integrated browser to support opening multiple tabs.
- Fixed chat loading, where sometimes restarts or updates could cause past chats to be inaccessible.
- Update button will show less frequently, and cool down for significantly longer when dismissed.
- Fixed issue where generating plans in Plan Mode would steal focus from other active panes.
- Fixed integrated browser menubar issue on Windows.

#### Agents (15)↓↑

- Improved parallel agent stability and quality when using worktrees.
- Improved stability for rolling back to previous checkpoints in agent conversations.
- Improved ability to edit and drag queued message to agent.
- Fixed an edit bug caused `old_str replace failed` error message.
- Fixed rare prompt input and @-menu delay when opening.
- Fixed a bug where voice message start icon would not display.
- Fixed files deleted in a worktree not being removed when applying changes.
- Fixed accept/reject controls not appearing for file edits in parallel agents.
- Fixed incorrect model names displaying in parallel agents after applying.
- Fixed resubmitting the first model in a parallel agent run after applying.
- Fixed multiple models toggle bug with non-git-root directories.
- Fixed model mismatch in Plan Mode when using worktrees.
- Fixed worktrees requiring edit approval outside of otherwise defined auto-run settings.
- Fixed a rare bug where a user could be logged out on submission from abuse checks.
- Fixed unread states persisting in the agent sidebar after Plan Mode Q&A.

#### Layout controls (11)↓↑

- Fixed issue where selected panes were being reset on version upgrades.
- Fixed ⌘+N to only create new agent conversations when focused in chat view.
- Fixed issue with native tabs not displaying correct with agent layout.
- Fixed issue with displaying terminals on the right side layout.
- Fixed issue where the bottom of the screen content could be cut off in some scenarios.
- Added new keybindings (⌘+⌥+⇥) for switching between user-defined layouts.
- View a file explorer when clicking on the repo name in the top navigation bar.
- File explorer now defaults open during onboarding.
- Moved the new agent icon from the main title bar into the panel itself based on feedback.
- Added a "More Actions" ellipsis to hide the chat and configuring positioning directly.
- Added keyboard shortcuts into display for the "More Actions" menu.

#### Code review (4)↓↑

- Selecting filenames directly from change summary focuses that file in the review pane.
- Fixed bug where keep/undo all buttons would not show up in the UI.
- Fixed bug where keep/undo all would flip sides when scrolling from files list to composer toolbar.
- Improved visibility of changing between split/unified diffs for reviewing changes.

#### MCP (2)↓↑

- Added support for Static Client headers in MCP OAuth w/ scopes and state.
- MCP OAuth servers now open new auth tabs for previously authenticated servers on startup.

#### Layout customization

It's now easier to customize your default layout across workspaces.

We've included four default layouts: agent, editor, zen, and browser. You can use Command (⌘) + Option (⌥) + Tab (⇥) to switch between layouts, or easily jump between different workspaces. Additionally, you can move backwards in this list by including Shift (⇧), similar to macOS.

[视频：演示（Mux 播放 ID 8VVvFzjvZgYyohXhyqOY2i00646eti2ehWP1NfnzH3Bw）](https://stream.mux.com/8VVvFzjvZgYyohXhyqOY2i00646eti2ehWP1NfnzH3Bw.m3u8)

## 2025-12-18· Enterprise Insights, Billing Groups, Service Accounts, and Improved Security Controls

Many of the largest software companies in the world have adopted [Cursor for Enterprise](https://cursor.com/blog/enterprise). Here are some of the new features we're releasing today:

### Conversation insights

Cursor can now analyze the code and context in each agent session to understand the type of work that is being done, including:

- **Category:** Bug fixes, refactoring, explanation
- **Work Type:** Maintenance, bug fixing, new features
- **Complexity:** Difficulty and specificity of prompts

Enterprise customers can also extend these categories across their organization and teams. We protect your privacy by ensuring no PII or sensitive data is collected as part of these insights.

### Shared agent transcripts

You can now share agent conversations with your team.

![](images/img-06-3d2192.png)

Generate a **read-only transcript** of any agent conversation to include in your PRs or internal documentation. Transcripts can be forked so others can start new agent conversations from the same context.

### Billing groups

Cursor now supports billing groups for fine-grained visibility into where usage occurs.

![](images/img-07-4ccdf9.png)

Map usage and spend to the structure of your organization. Track spend by group, set budget alerts, and keep an eye on outliers. Understand which teams have the highest adoption of Cursor.

### Linux sandboxing for agents

[Sandboxing](https://cursor.com/docs/agent/tools/terminal#sandbox) for agents supports Linux in addition to macOS.

This allows agents to work effectively within appropriate boundaries. Access is scoped to your workspace and can be configured to block unauthorized network and filesystem access.

Learn more about [LLM safety and controls](https://cursor.com/docs/enterprise/llm-safety-and-controls).

### Service accounts

Service accounts are non-human accounts (and their API keys) that can configure Cursor, call APIs, and invoke cloud agents.

With service accounts, teams can securely automate Cursor-powered workflows without tying integrations to individual developers' accounts. This makes it easier to manage access, rotate credentials, and keep automations running even as people and roles change.

Service accounts will roll out to Enterprise accounts starting the week of 12/22.

Learn more about [Cursor for Enterprise](https://cursor.com/enterprise) and [talk to our team](https://cursor.com/contact-sales) to learn more.

## 2025-12-10（2.2）· Debug Mode, Plan Mode Improvements, Multi-Agent Judging, and Pinned Chats

#### Debug Mode

Debug Mode helps you reproduce and fix the most tricky bugs.

Cursor instruments your app with runtime logs to find the root cause. It works across stacks, languages, and models.

Read more in our [announcement](https://cursor.com/blog/debug-mode).

![](images/img-08-d7e62d.jpg)

#### Browser layout and style editor

Design and code simultaneously with a brand new browser sidebar and component tree.

Move elements, update colors, test layouts, and experiment with CSS in real time, then instantly apply changes to your codebase using agent. You can also click on multiple elements and describe changes in text to kick off an agent to make visual changes.

#### Plan Mode improvements

Plan Mode now supports inline Mermaid diagrams, allowing the agent to automatically generate and stream visuals into your plans. You also have more control over how you build them, with the option to send selected to-dos to new agents.

#### Multi-agent judging

When running multiple agents in parallel, Cursor will now automatically evaluate all runs and give a recommendation for the best solution.

The selected agent will have a comment explaining why it was picked. Judging of the best solution only happens after all parallel agents have finished.

![](images/img-09-1b0750.jpg)

#### Pinned chats

In the agent sidebar, pin chats at the top for future reference.

![](images/img-10-edec94.jpg)

#### Improvements (10)↓↑

- Browser protection can now be controlled through settings on [cursor.com/dashboard](http://cursor.com/dashboard).
- Ask Mode can use a read-only terminal to get better answers, like checking git commits.
- Multiple bug fixes and stability improvements for local parallel agents.
- Plans now saved as files on disk by default.
- Agent plans are now files that can be edited with normal tools.
- System notification actions for terminal and MCP approval/rejection.
- Fixed Cmd+Opt+Arrow chat switching and added Ctrl+Tab behavior.
- Improved response performance for all AWS Bedrock users.
- After focusing on the explorer pane, typing will automatically search.
- Rules [now support](https://cursor.com/docs/rules) prompts, scripts, and more together inside folders.

## 2025-11-21（2.1）· Improved Plan Mode, AI Code Review in Editor, and Instant Grep

#### Improved Plan Mode

When creating plans, Cursor responds with clarifying questions to improve the plan quality. Cursor now shows an interactive UI to easily answer questions.

You can also ⌘+F to search inside generated plans.

#### AI Code Reviews

You can now find and fix bugs directly in Cursor with AI code reviews. It will look at your changes and find issues which you can see in the sidepanel.

This is in addition to Bugbot, which runs on your source control provider like GitHub (including Enterprise Server), GitLab, and more.

#### Instant Grep (Beta)

All grep commands run by the agent are now instant.

Instant grep is supported by all models in Cursor. It is also used when manually searching the codebase from the sidebar, including regexes and matching on word boundaries.

This improvement is slowly rolling out to 2.1 users over the next week.

#### Improvements (11)↓↑

- Terminals have improved awareness of already running processes.
- Project level [hooks](https://cursor.com/docs/hooks) are now supported.
- Minimum allowed version is now 1.5, minimum supported version is now 1.7.
- New commit & push button added inside the agent diff review pane.
- Custom modes have been removed, with the ability to export as custom commands.
- Clicking files in review list jumps to diff in review pane.
- Auto-accepting diff on commit now works at per-file level
- Editor Title menu entries have been compressed into the show more menu.
- VS Code Extension API upgraded to v1.105.1.
- Rules in home folder (`~/.cursor/rules`) will be included in context
- Use Cmd+K in dashboard to navigate between settings

#### Enterprise (3)↓↑

- Set origin allowlist from dashboard to restrict browser tools. Browser tools and navigation will then be blocked outside allowlist.
- Define extension allowlist and blocklist for admins in dashboard
- Renamed the Enterprise [group policy](https://cursor.com/docs/enterprise/deployment-patterns) name to Cursor.

#### Integrations (4)↓↑

We've shipped Cloud Agent support for

- GitLab
- GitHub Enterprise
- Sentry
- Plain

## 2025-10-29（2.0）· New Coding Model and Agent Interface

#### Multi-Agents

Manage agents in our new editor, with a sidebar for your agents and plans.

Run up to eight agents in parallel on a single prompt. This uses git worktrees or remote machines to prevent file conflicts. Each agent operates in its own isolated copy of your codebase.

[视频：演示（Mux 播放 ID ndhL1Eh8h2tC8eJNJ2D02hNwTuG67sm2xYpVkP0100V1XM）](https://stream.mux.com/ndhL1Eh8h2tC8eJNJ2D02hNwTuG67sm2xYpVkP0100V1XM.m3u8)

#### Composer

Introducing our first agentic coding model. Composer is a frontier model that is 4x faster than similarly intelligent models.

[视频：演示（Mux 播放 ID wz01shXnVf02FznEbDF0114WW9fxohbJY8dVVX01mHxnsD8）](https://stream.mux.com/wz01shXnVf02FznEbDF0114WW9fxohbJY8dVVX01mHxnsD8.m3u8)

#### Browser (GA)

Launched in beta in 1.7, browser for Agent is now GA. We've added additional support for Enterprise teams to use Browser in 2.0.

Browser can now be embedded in-editor, including powerful new tools to select elements and forward DOM information to the agent. Learn more about using the [browser](https://cursor.com/docs/agent/tools/browser).

#### Improved Code Review

It's now easier to view all changes from Agent across multiple files without needing to jump between individual files.

#### Sandboxed Terminals (GA)

Launched in beta in 1.7, sandboxed terminals are now GA for macOS. We now run agent commands in the secure sandbox by default on macOS with 2.0.

Shell commands (that are not already allowlisted) will automatically run in a sandbox with read/write access to your workspace and no internet access. Learn more about [sandboxing](https://cursor.com/docs/agent/security/run-modes#sandboxing).

#### Team Commands

Define custom commands and rules for your Team in the Cursor dashboard.

This context will then be automatically applied to all members of your team, without needing to store the files in your editor locally, and centrally managed by team admins.

![](images/img-11-270f22.png)

#### Voice Mode

Dictate prompts to Agent using built-in speech-to-text conversion. You can also define custom submit keywords in settings to trigger the agent to begin running.

Voice Mode is dictation. For a realtime spoken conversation with an agent, see [voice chat](https://cursor.com/docs/agent/voice-chat).

#### Improved Performance

Cursor uses Language Server Protocols (LSPs) for language-specific features like go to definition, hover tooltips, diagnostics, and more.

We've drastically improved the performance of loading and using LSPs for all languages. This is particularly noticeable when working with agent and viewing diffs.

Python and TypeScript LSPs now are faster by default for large projects with higher memory limits dynamically configured based on available RAM.

We've also fixed a number of memory leaks and improved overall memory usage.

#### Plan Mode in Background

Create your plan with one model and build the plan with another. You can choose to build the plan in the foreground or background, or even plan with parallel agents to have multiple plans to review.

![](images/img-12-e068c8.png)

#### Shareable Team Commands

Share custom rules, commands, and prompts with your entire team. Create deeplinks through the Cursor Docs.

![](images/img-13-32ec68.png)

#### Improved Prompt UI

Files and directories are now shown inline as pills. We've also improved copy/pasting prompts with tagged context.

We've removed many explicit items in the context menu, including @Definitions, @Web, @Link, @Recent Changes, @Linter Errors, and others. Agent can now self-gather context without needing to manually attach it in the prompt input.

![](images/img-14-a693ea.png)

#### Improved Agent Harness

We've greatly improved the underlying harness for working with Agent across all models. This has notable quality improvements, especially for GPT-5 Codex.

#### Cloud Agents

Cloud agents now offer 99.9% reliability, instant startup, and a new UI coming soon. We've also improved the experience of sending agents to the cloud from the editor.

#### Cursor for Enterprise

##### Sandboxed Terminals: Admin Controls

Enterprise can now enforce [standard settings for Sandboxed Terminals](https://cursor.com/docs/agent/security/run-modes#team-controls) across their team. Configure sandbox availability, git access, and network access at the team level.

##### Hooks: Cloud Distribution

Enterprise teams can now distribute [hooks](https://cursor.com/docs/hooks) directly from the [web dashboard](https://cursor.com/dashboard/team-content?section=hooks). Admins can add new hooks, save drafts, and select which hooks should apply to which operating systems.

##### Audit Log

View a [timestamped log of admin events](https://cursor.com/docs/account/teams/dashboard#audit-log) in Cursor: user access, setting changes, Team Rule edits, and member management events.

#### Improvements (8)↓↑

- Optimized text parsing for chat rendering.
- Increased default memory for TypeScript language server.
- Simplified text rendering within chat to use the LSP less.
- Simplified rendering within worktrees to use a simpler LSP.
- Simplified the agent to use the LSP less when reading files.
- Optimized `findFiles` performance to batch concurrent calls at bounded concurrency.
- Notepads have been [deprecated](https://forum.cursor.com/t/deprecating-notepads-in-cursor/138305/5).
- Background Agents have been renamed to Cloud Agents.

#### Patches (1)↓↑

- 2.0.1-2.0.28: Bug fixes
