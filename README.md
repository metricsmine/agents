# metricsmine for coding agents

On-page SEO analysis of any public URL from Claude Code, Codex or any MCP client. It bundles:

- a **connector**: the MCP server at `https://app.metricsmine.com/mcp`, with one tool, `analyze_page`;
- a **skill** that tells the agent when to use it and how to read the report.

The page is fetched once, without JavaScript, and nothing else on the site is crawled. No account or API key. Limit: 60 pages per hour.

## Claude Code

Run the two commands **one at a time**: each is its own line, sent separately. Pasting both together fails.

**From a terminal** (works everywhere, including when you use the desktop app or an IDE extension):

```bash
claude plugin marketplace add metricsmine/agents
```

```bash
claude plugin install metricsmine@metricsmine
```

**Or inside a Claude Code session in the terminal**, as two separate messages:

```
/plugin marketplace add metricsmine/agents
```

```
/plugin install metricsmine@metricsmine
```

Then start a new session and check with `/mcp` that `metricsmine` is connected.

The first command registers this repository as a plugin source; the second installs the plugin from it. `metricsmine@metricsmine` means plugin `metricsmine` from marketplace `metricsmine`.

Connector only, without the skill: `claude mcp add --transport http metricsmine https://app.metricsmine.com/mcp`

## Codex

From a terminal, one command at a time:

```bash
codex plugin marketplace add metricsmine/agents
```

```bash
codex plugin add metricsmine
```

Connector only: `codex mcp add metricsmine --url https://app.metricsmine.com/mcp`

## Any other MCP client

Streamable HTTP, no authentication: `https://app.metricsmine.com/mcp`

## Try it

> Why isn't https://example.com/pricing indexed?

> Can GPTBot and ClaudeBot read https://example.com/blog/post?

## Privacy

The server receives the URL you ask it to analyze and fetches that page. It records the URL, the caller's IP address and client, the time and a summary of the outcome, to enforce the limit and prevent abuse. The report itself is not stored. Details: https://www.metricsmine.com/legal

Report format and issue codes: https://www.metricsmine.com/llms.txt
