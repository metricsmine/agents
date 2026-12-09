---
name: metricsmine
description: On-page SEO analysis of a live web page with metricsmine. Use this whenever the user wants to audit, check or debug a URL for SEO or AI-crawler visibility, even if they do not say "SEO" - for example "why isn't this page indexed", "is this page blocked by robots.txt", "can GPTBot or ClaudeBot read this page", "check the canonical / hreflang / meta tags / headings / structured data of this URL", "review this landing page before launch", or "compare these two pages". It fetches the page itself, so prefer it over guessing from the HTML source or from memory.
---

# metricsmine

metricsmine fetches one public URL and returns a structured JSON report of everything that matters on the page for search engines and AI crawlers. It analyzes that page only: no site crawl, no JavaScript rendering, no keyword or ranking data. Tell the user when their question needs one of those, rather than stretching the report to answer it.

## Getting a report

Call the `analyze_page` tool of the metricsmine connector:

- `url` (required): absolute `http(s)` URL.
- `device`: `desktop` (default) or `mobile`. Use `mobile` when the user asks about mobile, or to compare both.
- `detail`: `compact` (default) or `full`. Compact leaves out the page text and the full link lists, which can be tens of thousands of tokens. Ask for `full` only when the question is about the links or the copy itself.

If the tool is not available, the same endpoint answers a plain JSON-RPC call:

```bash
curl -s https://app.metricsmine.com/mcp -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"analyze_page","arguments":{"url":"https://example.com/"}}}'
```

The report is the JSON string in `result.content[0].text`. If that also fails, say the connector is missing and how to add it (see the README of this plugin); do not make up a report.

One call analyzes one page. For several pages, call it once per page; the limit is 60 pages per hour.

## Reading the report

Start with `summary` and `issues`, then go to the section that backs up each point:

| Section | What it answers |
|---|---|
| `fetch` | Status, redirect chain, response headers, size and timing. `fetch.error` set means the page could not be fetched: report that and stop. |
| `robots_txt` | Whether the URL is allowed for Googlebot (`allowed`, with the matching `rule`), and per crawler in `agents` (Bingbot, GPTBot, ClaudeBot, PerplexityBot and others). |
| `indexability` | The verdict (`indexable`) and the reasons behind it: status, robots.txt, meta robots, X-Robots-Tag, canonical. |
| `head` | Title, meta description, canonical, hreflang, Open Graph and the rest of the head. |
| `content` | Headings in document order, word count, text ratio, and whether the content depends on JavaScript. |
| `links`, `images` | Counts, and the items when `detail` is `full`. |
| `structured_data` | The JSON-LD and other structured data found, and whether it parses. |
| `issues` | Each finding: a stable `code` (such as `fetch.http_4xx`), a `severity` (`critical`, `warning`, `notice`), a `title`, a suggested `fix` and the `evidence`. |

The full list of issue codes and field definitions is at https://www.metricsmine.com/llms.txt; read it when a code or field is not self-explanatory.

## Answering the user

The user asked a question about a page; answer that question first, in a sentence, and then support it. A page that "is not indexed" needs the `indexability` verdict and its reasons up front, not a tour of every section.

- Order findings by severity, critical first. Leave notices out unless they are asked for or there is nothing else to say.
- Quote the evidence from the report (the actual title, the `Disallow` rule and its line, the canonical target) so the user can verify it and find it in their code.
- For each problem say what to change; the issue's `fix` is the starting point. When the page's source is in the workspace, find where the tag or header comes from and offer the fix there.
- Do not paste the raw JSON unless the user asks for it.
- The report describes one fetch from one server at one moment, without running JavaScript. If `content.js_dependent` is true, say that a browser may see more than the report does.
- When comparing pages or devices, show only what differs.
