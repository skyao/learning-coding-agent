来源：https://claude.com/changelog/vs-code-reads-terminal-and-tabs
取文：2026-12-14，直接下载网页，extract.py 抽取；删去页面导航、产品与部门标签、页面尾部“Earlier updates”列表

![Dark VS Code Claude panel on lavender: a build question, a terminal lookup row and Claude's one-line fix](images/img-01-a7f441.png)

In the [VS Code extension](https://code.claude.com/docs/en/vs-code-guide), you can now ask Claude about recent commands you ran in the integrated terminal, along with their output, and about which files you have open in tabs. Ask "why did my build fail?" in the chat panel, and you can skip copying the error into the prompt.

In Auto (the default), Plan, or Bypass permissions mode, Claude might not ask before a lookup. In Manual or Accept edits mode, it asks first.

With [permission rules](https://code.claude.com/docs/en/permissions), you can have Claude ask for your approval before each lookup in any mode, or turn off access to your recent terminal commands, your open tabs, or both.

Not available in some setups, including third-party providers or with telemetry turned off.
