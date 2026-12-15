来源：https://antigravity.google/blog/antigravity-for-knowledge-work/
取文：2026-12-15，直接下载网页，extract.py 抽取（div.content-section）

Google Antigravity for Knowledge Work

As the adoption of Google Antigravity has scaled, we’ve seen people bring Antigravity far more than code. Alongside software engineering, more and more daily sessions center on deep research, data analysis, drafting documents and presentations, prototyping designs, and automating everyday workflows. We’ve seen this exact same pull inside Google, where tens of thousands of Googlers outside software engineering (across sales, finance, legal, product, design, research, marketing, and operations) now rely on Antigravity every week alongside engineers to get their work done.

## Software development at the core, built with every role in mind

We are in the business of helping the world deliver value through products and research. No matter what you are working on, the underlying logic and systems eventually need to be built, and that requires software development. That’s why software development is, and will remain, at the core of what Antigravity enables.

But actually *delivering value* never happens in a silo. It requires every role—engineering, product, design, data, science, operations, and go-to-market—working together with a common language, shared context, and mutual understanding. And the exact same agentic capabilities forged on complex software engineering (multi-step reasoning, working directly across local folders and connected tools, orchestrating subagents and plugins, and iterating on rich artifacts) are what make an agent genuinely useful for rigorous knowledge work, too.

Supporting knowledge work shouldn’t mean pointing non-developers to a watered-down experience, nor should it mean forcing everyone to navigate Git worktrees, terminal panes, and line-by-line code diffs just to collaborate with an agent. That’s why Antigravity is built with everyone doing knowledge work in mind, and why today we are launching **a new Knowledge Work user experience** in Google Antigravity to support both software engineering and broader knowledge work.

## One Antigravity agent, tailored to how you work

While Antigravity’s default UI was built around repositories, terminals, and code diffs, you can now choose between two interface layouts in the Antigravity App: **Knowledge Work** and **Software Engineering**. Both layouts run the exact same Antigravity agent, with full access to frontier models, local files, [plugins](https://antigravity.google/docs/marketplace), [skills](https://antigravity.google/docs/skills), [rules](https://antigravity.google/docs/rules), [custom agents](https://antigravity.google/docs/subagents), and [MCP servers](https://antigravity.google/docs/mcp), so these visual changes make Antigravity more approachable and intuitive for professional knowledge work without giving up any underlying capability.

![Side-by-side comparison of the same Q4 launch planning conversation in Google Antigravity: the Knowledge Work layout on the left focuses on clean replies, artifacts, and Folders, while the Software Engineering layout on the right displays tool calls, inline file diffs, Review, Terminal, and Files](images/img-01-d1efff.png)

Alongside interface layouts, we’ve rolled out an updated [role-based onboarding flow](https://antigravity.google/docs/getting-started) for new users. When signing in for the first time, you can select what best describes your work (starting with **Software Engineering**, **Knowledge Work**, **Data & Analytics**, **Science**, or **Design**) to automatically tailor your starting interface layout, starter prompts, and recommended plugins right out of the box.

![First-launch role selection screen in the Antigravity App asking What best describes your work? with Knowledge Work selected](images/img-02-bfff5e.png)

## How to switch

- In Google Antigravity, open **Settings** > **General** > **Interface Layout** (`Cmd+,` on macOS or `Ctrl+,` on Windows and Linux).
- Select **Knowledge Work** or **Software Engineering** (the default for existing users).

Switching takes effect immediately across open and new conversations with no restart needed.

![Switching between Knowledge Work and Software Engineering in Google Antigravity.](images/img-03-0c6456.jpg)

Switching between Knowledge Work and Software Engineering in Google Antigravity.

## What changes in the Knowledge Work layout

- **Streamlined projects & sidebar:** Creates folder-backed [projects](https://antigravity.google/docs/projects) and standalone **No Project** conversations directly without Git worktree prompts, and hides Git branch pickers and IDE handoff buttons.
- **Cleaner conversation thread & approvals:** Replaces expandable tool-call groups, inline code diffs (+/- line counts), and subagent cards with a live progress line that clears once the turn finishes, keeps focus on replies and artifacts, and presents plain-language summaries on [permission prompts](https://antigravity.google/docs/permissions).
- **Outputs-focused Overview & Side Panel:** Stays tucked away until a conversation produces output, removes **Review** and **Terminal**, renames the **Files** tree to **Folders**, and centers on **Documents**, **Artifacts**, **Links**, **Uploads**, and **Background Tasks** (keeping **Plugins** when UI plugins or MCP Apps are active).
- **Simplified Customizations & Settings:** Highlights installed **Plugins** in the **Installed** tab (while configured skills, rules, custom agents, and MCP servers continue running in the background) and tucks developer controls (**Terminal**, **Workspaces**, and detailed permission rules) under **Advanced Settings**.

Read the full breakdown in the [documentation](https://antigravity.google/docs/settings#interface-layout).

## Just the start

While coding and software engineering remain the core of Antigravity and what we build, we can recognize when our users are pushing the platform in new ways, and we want to meet our users where they are. A tailored layout is just the beginning. Stay tuned for more updates that make Antigravity a safe, first-class platform for every kind of knowledge work.
