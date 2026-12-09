# metricsmine for coding agents

On-page SEO analysis of any public URL from Claude Code, Codex or any MCP client. It bundles:

- a **connector**: the MCP server at `https://app.metricsmine.com/mcp`, with one tool, `analyze_page`;
- a **skill** that tells the agent when to use it and how to read the report.

The page is fetched once, without JavaScript, and nothing else on the site is crawled. No account or API key. Limit: 60 pages per hour.

## Claude Code

```
/plugin marketplace add metricsmine/agents
/plugin install metricsmine@metricsmine
```

Connector only: `claude mcp add --transport http metricsmine https://app.metricsmine.com/mcp`

## Codex

```
codex plugin marketplace add metricsmine/agents
codex plugin add metricsmine
```

Connector only: `codex mcp add metricsmine --url https://app.metricsmine.com/mcp`

## Any other MCP client

Streamable HTTP, no authentication: `https://app.metricsmine.com/mcp`

## Try it

> Why isn't https://example.com/pricing indexed?

> Can GPTBot and ClaudeBot read https://example.com/blog/post?

## Privacy

The server receives the URL you ask it to analyze and fetches that page. It stores no reports and asks for no personal data.

Report format and issue codes: https://www.metricsmine.com/llms.txt
