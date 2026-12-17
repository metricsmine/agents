---
name: metricsmine
description: On-page SEO analysis of a live web page with metricsmine. Use this whenever the user wants to audit, check or debug a URL for SEO or AI-crawler visibility, even if they do not say "SEO" - for example "why isn't this page indexed", "is this page blocked by robots.txt", "can GPTBot or ClaudeBot read this page", "check the canonical / hreflang / meta tags / headings / structured data of this URL", "review this landing page before launch", or "compare these two pages"; and, on the user's own sites, "what broke on my site", "how is my site's health", "which pages have this issue" or "watch these pages". It fetches the page itself, so prefer it over guessing from the HTML source or from memory.
---

# metricsmine

metricsmine fetches one public URL and returns a structured JSON report of everything that matters on the page for search engines and AI crawlers. It analyzes that page only (on the user's own sites, `next_pages` lets you go through the rest; see below): no JavaScript rendering, no keyword or ranking data. Tell the user when their question needs one of those, rather than stretching the report to answer it.

## Getting a report

Analyses are asynchronous. Call the `analyze_page` tool of the metricsmine connector; it queues the page and returns an `id` at once:

- `url` (required): absolute `http(s)` URL.
- `device`: `mobile` or `desktop`. By default the device of the user's site when the page is on one of their sites, `mobile` otherwise. Pass `desktop` when the user asks about desktop, or analyze both to compare.
- `detail`: `compact` (default) or `full`. Compact leaves out the page text and the full link lists, which can be tens of thousands of tokens. Ask for `full` only when the question is about the links or the copy itself.

Then call `get_report` with that `id`. It waits a few seconds for the analysis and answers with a `status`:

- `done`: the report is in `report`.
- `queued` or `running`: call `get_report` again. `queue_position` is the place in the queue (1 = next) and `steps` shows what the analysis is doing.
- `failed`: say so, with `error`; do not make up a report.
- `expired`: reports are deleted after 30 days; analyze the page again.

If the answer also carries `blocked`, a bot challenge, CDN or firewall stopped metricsmine and the report is about that block, not the page. See "Pages blocked to metricsmine" below.

`cancel_analysis` with the `id` stops an analysis the user no longer wants. `list_sites` lists the sites the user has added to their account, with a summary of each one's newest crawl. `add_site` (`host`, `device`) adds a site, which works at once, and gives `verify_with`, the DNS TXT record or meta tag that verifies it. Verifying is optional (a crawl of 60 pages a minute instead of 10, sharing, other people's public reports of the host unlisted): publish it only if the user wants that, you have access to the site's code or DNS and the user agrees, else give it to the user; then `verify_site` (`host`) checks it. Choosing the site's Search Console property with `set_search_property` verifies it too. `remove_site` (`host`) deletes one of the user's own sites with its crawls and reports, or leaves a site shared with them: ask the user first, it cannot be undone. For one of them (`host`): `get_site` gives the crawl's state, its pages by kind, depth and HTTP status, and its issues by how many pages have them; `search_pages` finds pages by URL text (`q`), `http_status`, `page_type`, `indexable`, `issue` code, `depth`, `segment` (pages under a path such as `product`) or `landing` (pages with Search Console clicks), sorted by `depth`, `issues`, `slow` or `url` (page with `offset`); `get_site_page` (`url`: a URL or the `id` from `search_pages`) gives one page's full report from the newest crawl, site-wide issues included; `get_site_issues` groups the crawl's issues into a plan of work: each code with its fix and pages, split by kind of page and URL segment, most severe and widest first (filters `page_type`, `segment`, `indexable`, `landing`), the place to start an action plan; `get_site_stats` gives the pages analyzed per day (`days`, up to 90) with errors and kinds of page; `get_site_duplicates` gives the sets of pages that share a title, description, H1 or nearly all their text; `get_site_history` gives the crawls over time and, on the paid plan, the daily Health; `get_search_performance` (`url` for one page, `days`, `device`: `all`, `mobile`, `desktop` or `tablet`, the site's own by default) gives its Google Search Console clicks, impressions, CTR and position per day and in total and its top pages (on the paid plan `previous_totals`: the same number of days just before, to tell whether clicks, impressions, CTR or position went up or down), with `changes`: what metricsmine detected on each day and clicks and position 14 days before and after, to tell whether a change helped. If it answers `connected: false`, give the user `connect_url` to open in a browser; if `property` is null, `set_search_property` lists the properties that cover the site and chooses one. For any other Search Console question (clicks by query, a section's pages, a regex on queries, a date range), `query_search_console` takes Search Console's own dimensions (`date`, `page`, `query`, `country`, `device`), filters, `search_type` (`web`, `image`, `video`, `news`, `discover`, `googleNews`) and row limits, and answers from metricsmine's copy without Google's quota; `device` (`all`, `mobile`, `desktop`, `tablet`) chooses the device, the site's own by default; `page` and `query` are web search only: they mix with `country` and `device`, not with another type. On the paid plan `dimensions: ["hour"]` alone gives the last days by hour (UTC). A site is analyzed as mobile or desktop, fixed when it was added; when the user has the same host on both, `list_sites` gives each a `key` such as `www.example.com@desktop`: pass that as `host`. `get_page_history` (`url`) gives any URL's weekly snapshots, to answer when something changed. To audit a whole site, or what the weekly crawl has not reached yet, `next_pages` lists the pages still to analyze in a rolling 7-day window, nearest the home page first: queue them with `analyze_pages` (up to 50 URLs, an `id` each, fetched about one a second per host so the site is not hammered), read each with `get_report`, then call it again until `pending` is 0. On those sites `get_report` also gives `pending.urls`, the pages that page links to that are still to analyze; work from them before calling `next_pages` again, which is slower. On the paid plan a verified site is crawled weekly (a crawl cannot be started on request) and `set_important_pages` (`host`, `urls`, up to 50) has pages analyzed every hour, and `list_alerts` (`host`) gives what went wrong on them or with the site's Health (also emailed); `ignore_issues` (`host`, `codes`, up to 20) stops issue codes that are fine on that site from counting. `start_crawl` (`host`) starts a full crawl now when the user has just fixed something and wants to see it without waiting for the weekly one: up to 8 a month per site on the paid plan, one at a time; read `manual_crawls.left` before suggesting it. `set_crawl_rate` (`host`, `pages_per_minute` from 1 to 60; without it, reads the current rate) slows the weekly crawl when the site's server struggles or the user asks; 60, about one page a second, is the default. Right after the user verifies a site, `get_first_look` (`host`) analyzes its home page and 3 main pages in a minute or two and gives a first report: call it again every few seconds until `status` is `done`. Every report carries `previous`: what changed since the page's analysis before, issues new and resolved included. Tell the user how many pages are left rather than analyzing thousands without asking. `set_alert_settings` (`host`) reads or changes only the user's own alert emails: `alerts` false stops them, `muted_codes` skips kinds, `mute_days` mutes them for a while, `weekly` false stops the weekly report. A site can be shared: `get_site_users` lists its owner and the people it is shared with and their roles (viewer reads, editor also analyzes and changes settings, admin also shares and picks the Search Console property); `share_site` (owner or admin) invites an email with a role, changes a role (`person_id`) or removes someone (`remove`); `site_invitations` lists the sites shared with the user and accepts or declines one. For an agency's client, on the paid plan: `set_report_branding` sets the account's brand (`name`, `color` as `#rrggbb`, `contact`, `intro`; no arguments reads it), `get_site_report` (`host`) gives a white-label report of the site's newest crawl with `print_url`, a printable page the user opens to print or save as PDF, and `email_site_report` (`host`, `to`) emails it as HTML: confirm the address with the user before sending. `report_url` is the same report as a page for people; offer it when the user wants to see or share it.

If the tools are not available, the same endpoint answers plain JSON-RPC calls, first `analyze_page` and then `get_report` with the id it returned:

```bash
curl -s https://app.metricsmine.com/mcp -H 'Content-Type: application/json' -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"analyze_page","arguments":{"url":"https://example.com/"}}}'
```

Each answer is the JSON string in `result.content[0].text`. If that also fails, say the connector is missing and how to add it (see the README of this plugin); do not make up a report.

One job analyzes one page. For several pages, queue them all first and then collect each report; the limit is 60 pages per hour, or 1,000 when signed in: an API key (free, from https://app.metricsmine.com/account) or the connector `https://app.metricsmine.com/mcp/account`, which signs in through OAuth. When `analyze_page` answers that the rate limit was reached, tell the user about that connector.

Pages behind a login (a staging site under Basic auth, a header such as `X-Auth`) can only be analyzed through a signed-in account that has that host's credentials, added at https://app.metricsmine.com/account. Their reports are private to that account. Never ask the user to paste credentials into the chat. When `get_report` answers with `auth_required`, the page asked for a user name and password: give the user its `url`, where they enter them in the browser, and follow its `next`.

## Pages blocked to metricsmine

`blocked` in `get_report` has `kind` (`bot_challenge`, `firewall_block`, `http_403`, `http_429`), `evidence` and `next_step`. Do not report on the page from that report. Instead:

1. If `blocked` has no `upload_url`, the user is not signed in: tell them that the account connector `https://app.metricsmine.com/mcp/account` lets the page be sent from their browser, and stop.
2. If you can drive a browser (Claude in Chrome or another browser tool), tell the user you are opening the page in their browser, open `url` in a new tab and wait until the page itself shows (a challenge usually passes by itself in a few seconds; if it asks for a CAPTCHA or a login, ask the user to do it, never do it yourself). Prefer a tab where the user is not signed in to the site: a signed-in page can carry their name, email or basket into the HTML.
3. Run `blocked.script` in that tab, as it is. It fetches the page by its URL and posts its HTML to `upload_url`, so the HTML never passes through your context; one tab on the host serves every page of it. An answer `still_blocked` (422) means the HTML was a challenge page too: wait until the page shows and try again with a fresh `upload_url`. Its answer has the new report's `id`: call `get_report` with it. For a page that builds its content with JavaScript, post `document.documentElement.outerHTML` to `upload_url` instead.
4. The upload URL works once, for 15 minutes. If it expired, call `get_report` on the original id again for a fresh one. If the site's Content-Security-Policy stops the upload (the script fails with a network error), call `analyze_page` with `url` and `html`: the page's HTML, which then does pass through your context.
5. Without a browser, give the user `next_step`.

The new report has `source: "browser"`: headers, timings and redirects are unknown (status assumed 200), so say nothing about them; robots.txt is still metricsmine's own reading. It is the user's alone and does not enter history, Health or alerts. `list_blocked_pages` (`host`, `days`) lists the user's pages blocked in the last days, each with its own `upload_url` and `script`, for going through a site.

## Reading the report

Start with `summary` and `issues`, then go to the section that backs up each point:

| Section | What it answers |
|---|---|
| `fetch` | Status, redirect chain, response headers, size and timing. `fetch.error` set means the page could not be fetched: report that and stop. The issue `fetch.bot_challenge` means the site answered with a bot challenge instead of the page: `head`, `content`, `links` and `images` are null and `indexable` is null (unknown); say the page could not be seen, do not report on it, and follow `blocked` (above). |
| `robots_txt` | Whether the URL is allowed for Googlebot (`allowed`, with the matching `rule`), and per crawler in `agents` (Bingbot, GPTBot, ClaudeBot, PerplexityBot and others). |
| `indexability` | The verdict (`indexable`) and the reasons behind it: status, robots.txt, meta robots, X-Robots-Tag, canonical. |
| `head` | Title, meta description, canonical, hreflang, Open Graph and the rest of the head. |
| `content` | Headings in document order, word count, text ratio, and whether the content depends on JavaScript. |
| `links`, `images` | Counts, and the items when `detail` is `full`. |
| `structured_data` | The JSON-LD and other structured data found, and whether it parses. |
| `changes` | What changed since the page's snapshot of an earlier week, among what weighs in ranking: title, description, H1, canonical, indexability, robots, status, final URL, language, hreflang, structured data types, each with its before and after, and the share of the text that changed. Absent on a page's first week. When the user asks why a page moved in search, start here. |
| `domain`, `linked_reports` | Next to `report`, not inside it: the health, health per kind of page, agent readiness (`agent_ready`) and files (robots.txt, sitemaps, llms.txt) of the page's host, and the stored report of each URL the page names (canonical, hreflang alternates, links). |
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
