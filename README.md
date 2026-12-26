# metricsmine for coding agents

On-page SEO analysis of any public URL from Claude Code, Codex, GitHub Copilot, Gemini CLI or any MCP client. It bundles:

- a **connector**: the MCP server at `https://app.metricsmine.com/mcp`, with the tools `analyze_page` (queues a page and returns an id), `get_report` (returns its report) and `cancel_analysis`, and with an account `list_blocked_pages` (pages a firewall stopped metricsmine from fetching, to send from a browser) and `send_links` (what the browser got for the pages those link to), the tools for its own sites (`list_sites`, with each site's Health and Google clicks against the period before, `add_site`, `verify_site`, `remove_site`, `get_site`, `search_pages`, `get_site_page`, `next_pages`, `analyze_pages`, `get_site_stats`, `get_site_duplicates`, `get_site_history`, `get_search_performance`, `query_search_console`, `set_search_property`, `ignore_issues`, `set_important_pages`, `start_crawl`, `set_crawl_rate`, `get_first_look`, `list_alerts`, `set_alert_settings`, the white-label client report `set_report_branding`, `get_site_report` and `email_site_report`, and to share a site with other people `get_site_users`, `share_site` and `site_invitations`), and `get_page_history` for any URL's weekly snapshots;
- a **skill** that tells the agent when to use it and how to read the report.

**What the tools write or send.** Analyzing a page only reads it. When a firewall stops metricsmine, the agent can open the page and the ones it links to in your browser and send their HTML to metricsmine, for a report only your account sees: `analyze_page` with `html`, `send_links` and the scripts in the report do that. With an account, some tools change data or send messages: `add_site`, `verify_site` and `remove_site` add, verify or delete your sites with their crawls and reports; `ignore_issues`, `set_important_pages`, `set_crawl_rate`, `start_crawl`, `set_search_property`, `set_alert_settings`, `set_report_branding` and `set_report_baseline` change your sites' settings or start work on them; `share_site` emails an invitation to the address you give, and changes or removes people's access; `site_invitations` accepts or declines invitations sent to you; `email_site_report` emails a site report to the address you give; and alerts and the weekly report are emailed to you unless you turn them off. The skill tells the agent to ask you before deleting a site and to confirm the address before emailing a report.

The page is fetched once, without JavaScript, and nothing else on the site is crawled; on a site of your account, `next_pages` gives the agent the pages left to analyze. No account or API key needed: 60 pages per hour. Signing in raises it to 1,000: connect `https://app.metricsmine.com/mcp/account` instead (the client opens the sign-in), or send a free key from https://app.metricsmine.com/account as `Authorization: Bearer <key>`. A signed-in account can also analyze its own pages behind Basic auth or a header such as `X-Auth`, privately, once it adds their credentials on the account page.

## Which one do I need?

| You use | Install | What you get |
|---|---|---|
| Claude desktop app or claude.ai (chat) | [A custom connector](#claude-desktop-app-and-claudeai-chat), by clicking | The tools |
| Claude Code: terminal, the Code tab of the desktop app, VS Code or JetBrains | [The plugin](#claude-code-terminal-desktop-code-tab-ide), two commands | The tools and the skill |
| Codex | [The plugin](#codex) | The tools and the skill |
| GitHub Copilot CLI | [The plugin](#github-copilot-cli) | The tools and the skill |
| Gemini CLI | [The extension](#gemini-cli) | The tools and the skill |
| Anything else that speaks MCP | [The URL](#any-other-mcp-client) | The tools |

## Claude desktop app and claude.ai (chat)

No terminal needed.

1. Open **Customize** in the sidebar, then **Connectors**.
2. Click **+ Add**, then **Add custom connector**.
3. Paste the URL `https://app.metricsmine.com/mcp` and click **Continue**.
4. Leave the name as `metricsmine`, set **Sign-in method** to **No sign-in**, and click **Add**.
   For 1,000 pages an hour and your private sites, paste `https://app.metricsmine.com/mcp/account` instead, leave the sign-in method as it is, and sign in when Claude asks you to connect.
5. In a chat, click **+** at the lower left, then **Connectors**, and turn `metricsmine` on.

Then ask: *Analyze https://example.com/ with metricsmine.*

On the Free plan you can have one custom connector. On Team and Enterprise an owner adds it once in
**Organization settings > Connectors > Add > Custom > Web**; members then open **Customize > Connectors** and click **Connect**.

## Claude Code (terminal, desktop Code tab, IDE)

The terminal, the Code tab of the desktop app and the IDE extensions read the same settings, so you install once
and it works in all of them.

Run the two commands **one at a time**: each is its own line, sent separately. Pasting both together fails.

**From a terminal** (Terminal on macOS, PowerShell on Windows):

```bash
claude plugin marketplace add metricsmine/agents
```

```bash
claude plugin install metricsmine@metricsmine
```

**Or inside a Claude Code session**, in the terminal or in the Code tab of the desktop app, as two separate messages:

```
/plugin marketplace add metricsmine/agents
```

```
/plugin install metricsmine@metricsmine
```

Once the first command has run, the Code tab of the desktop app also lists the plugin: click **+** next to the
prompt box, then **Add plugins**, and pick `metricsmine`.

Then start a new session and check that it is there: type `/mcp` and look for `metricsmine` as connected.

The first command registers this repository as a plugin source; the second installs the plugin from it.
`metricsmine@metricsmine` means plugin `metricsmine` from marketplace `metricsmine`.

**Connector only, without the skill**, for every project on your computer (`--scope user`; without it, only the
folder you run it in gets it):

```bash
claude mcp add --scope user --transport http metricsmine https://app.metricsmine.com/mcp
```

In the Code tab of the desktop app you can also ask for it in plain words, and Claude runs that command for you:

```
Install the metricsmine MCP (HTTP, https://app.metricsmine.com/mcp) with user scope
```

**For everyone who works on one repository**, commit a `.mcp.json` at its root; Claude Code asks each person to approve it once:

```json
{
  "mcpServers": {
    "metricsmine": { "type": "http", "url": "https://app.metricsmine.com/mcp" }
  }
}
```

## Codex

From a terminal, one command at a time:

```bash
codex plugin marketplace add metricsmine/agents
```

```bash
codex plugin add metricsmine
```

Connector only: `codex mcp add metricsmine --url https://app.metricsmine.com/mcp`

## GitHub Copilot CLI

From a terminal, one command at a time:

```bash
copilot plugin marketplace add metricsmine/agents
```

```bash
copilot plugin install metricsmine@metricsmine
```

Copilot in VS Code and the coding agent: https://www.metricsmine.com/ai-agents#copilot

## Gemini CLI

```bash
gemini extensions install https://github.com/metricsmine/agents
```

## Any other MCP client

Streamable HTTP, no authentication: `https://app.metricsmine.com/mcp`

## Try it

> Why isn't https://example.com/pricing indexed?

> Can GPTBot and ClaudeBot read https://example.com/blog/post?

## Privacy

The server receives the URL you ask it to analyze and fetches that page. It records the URL, the caller's IP address and client, the time and a summary of the outcome, to enforce the limit and prevent abuse. The report is stored for 30 days so that it can be collected by its id, and anyone who has the id, or asks for the newest report of that URL, can read it. Details: https://www.metricsmine.com/legal

Report format and issue codes: https://www.metricsmine.com/llms.txt

## License

[MIT](LICENSE), for the files in this repository. The metricsmine service they connect to has its own terms: https://www.metricsmine.com/legal
