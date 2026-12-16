来源：https://claude.com/changelog/mcp-event-subscriptions-in-claude-code
取文：2026-12-16，直接下载网页，extract.py 抽取；删去页面导航、产品与部门标签、页面尾部「Earlier updates」列表

Claude Code can now subscribe to events from Model Context Protocol (MCP) servers that offer them. When an event arrives, like a build finishing, Claude can act on it.

This is an opt-in beta on Pro, Max, and Ultra plans. To try it, start Claude Code v2.1.345 or later in a local terminal with the environment variable `CLAUDE_CODE_EXPERIMENTAL_MCP_EVENTS=1`.

The beta may change as we learn from your feedback. If something breaks or could work better, [open an issue on GitHub](https://github.com/anthropics/claude-code/issues).
