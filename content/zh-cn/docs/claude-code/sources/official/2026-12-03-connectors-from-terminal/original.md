来源：https://claude.com/changelog/add-connectors-from-your-terminal
取文：2026-12-14，直接下载网页，extract.py 抽取；删去页面导航、产品与部门标签、页面尾部“Earlier updates”列表

![The claude mcp add --web command in a terminal, over Marchfell shown as Connected in Connectors](images/img-01-ee6db9.png)

You can now add a remote MCP server to your claude.ai account as a connector by running `claude mcp add --web` with a name and the server's `https://` address. Claude Code usually opens claude.ai in your browser, or prints a link, so you can finish there.

The connector lives on your account, so your Claude Code configuration stays the same, and it works in both claude.ai and Claude Code.

The `--web` option is available to people signed in with claude.ai on Pro, Max, Ultra, Team, and Enterprise plans, in [eligible setups](https://code.claude.com/docs/en/mcp#add-a-connector-from-your-terminal). On Team and Enterprise plans, you connect servers your organization has added, and Owners can add others.
