# Site Insights by KKV Labs: Google Analytics 4 (GA4) and Google Search Console (GSC) MCP server for Claude and ChatGPT

[![Site Insights by KKV Labs MCP connector: tool definition quality and endpoint health on Glama](https://glama.ai/mcp/connectors/com.kkvlabs/site-insights/badges/score.svg)](https://glama.ai/mcp/connectors/com.kkvlabs/site-insights)

Site Insights by KKV Labs is a hosted Google Analytics MCP server and Search Console MCP server in one. Paste one link into Claude, ChatGPT, Claude Code or Cursor, sign in with Google once, and ask about the Google Analytics 4 (GA4) and Google Search Console (GSC) data of every site you manage. Connect Bing Webmaster Tools too if you like: it is optional and on every plan. Every Google and Bing tool is read only.

```
https://insights.kkvlabs.com/mcp
```

There is nothing to install and no Google Cloud project to set up. This repository holds the documentation only. The service itself is run by KKV Labs LLC and its source code is not public.

**Feedback or a feature request? Email support@kkvlabs.com, we read every message.** You can also tell your assistant, and it sends your words to us with the `feature_request` tool.

- Website: https://www.kkvlabs.com/site-insights
- Plans: https://www.kkvlabs.com/site-insights/plans
- Claude connector directory: https://claude.ai/directory/site-insights
- Support: support@kkvlabs.com

## Contents

- [Why use it instead of Google's analytics-mcp](#why-use-it-instead-of-googles-analytics-mcp)
- [Quick start](#quick-start)
- [Also works with](#also-works-with)
- [What you can ask](#what-you-can-ask)
- [Tools](#tools)
- [Ready-made prompts](#ready-made-prompts)
- [How it compares](#how-it-compares)
- [Prefer a local server?](#prefer-a-local-server)
- [Security and privacy](#security-and-privacy)
- [Pricing](#pricing)
- [FAQ](#faq)
- [Support](#support)
- [Links](#links)

## Why use it instead of Google's analytics-mcp

Google's [analytics-mcp](https://github.com/googleanalytics/google-analytics-mcp) is free, open source and good if you want to run a GA4 server yourself. Site Insights is for people who would rather not:

| | Google's analytics-mcp | Site Insights by KKV Labs |
|---|---|---|
| Setup | Install Python, create a Google Cloud project, switch on 2 APIs, set up gcloud credentials, then add the server to your app's config | Paste 1 link and sign in with Google (about 2 minutes) |
| Where it runs | Your computer or a server you host | Hosted, so it also works in claude.ai and ChatGPT on the web |
| Data sources | 1: GA4 | 3: GA4, Search Console and Bing Webmaster Tools (optional), plus Google PageSpeed Insights for Core Web Vitals |
| Many sites | Any property your login can see, no pairing with Search Console | GA4 and Search Console paired per site, up to 50 sites, up to 10 linked Google accounts, labels, all sites in one call |
| Answers | Raw GA4 rows, the AI does the maths | 41 tools; changes, the GA4 to Search Console join and drop causes worked out on our server, with source and dates on every answer |
| Price | Free | Free for 1 site; $9 a month for 10; $49 a month for 50 |

(analytics-mcp facts from its GitHub README, read 17 Nov 2026.)

## Quick start

You need a Google account that can see your GA4 property or Search Console site. Viewer access is enough.

### Claude (web, desktop and mobile)

1. Open Customize in the left sidebar (or Settings, then Customize), then Connectors.
2. Click + Add (top right), then Add custom connector. Name it `Site Insights by KKV Labs`, paste `https://insights.kkvlabs.com/mcp` and click Continue.
3. Keep the detected settings (Sign in now and Use Claude's published identity) and click Add.
4. Click Connect, sign in with Google and click Allow.

Site Insights by KKV Labs is also listed in the Claude connector directory: https://claude.ai/directory/site-insights

Full guide with screenshots: [docs/claude.md](docs/claude.md)

### ChatGPT

Site Insights by KKV Labs is in the [ChatGPT plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6afdb4b6d6b08191984d27c8c4c54682).

1. In ChatGPT, open Plugins and search `Site Insights`.
2. Open Site Insights by KKV Labs and click Install plugin.
3. Sign in with Google, tick both boxes and click Allow.

If plugins are switched off in your workspace, you can still add `https://insights.kkvlabs.com/mcp` as a custom MCP server under Plugins, then Add.

Full guide with screenshots: [docs/chatgpt.md](docs/chatgpt.md)

### Claude Code (terminal)

```bash
claude mcp add --transport http --scope user site-insights https://insights.kkvlabs.com/mcp
```

Then start Claude Code, type `/mcp`, pick site-insights and choose Authenticate.

Full guide: [docs/claude-code.md](docs/claude-code.md)

### Then switch on your sites

After sign in, open https://insights.kkvlabs.com/account. Every GA4 property and Search Console site your Google account can see is listed and paired by domain. Switch on the sites your assistant may read: 1 on Free, 10 on Pro, 50 on Agency. If no site is switched on, the assistant answers that the site is not connected.

On the same page you can also:

- **Add another Google account**, when client sites sit under different Google logins (1 on Free, 3 on Pro, 10 on Agency). Each one gets the same read only Google permissions, and sites from every linked account are paired by domain.
- **Connect Bing** to add Bing Webmaster Tools data. Bing sites are matched to your sites by domain.
- **Choose what each AI app sees** under Connected apps: pick which sites each AI app (Claude, ChatGPT, Cursor and so on) can read, and hide search query text from an app.
- **Set brand terms** per site, so you can ask for brand or non-brand searches.
- **Write site notes**: short dated notes such as "launched the new homepage". They come back with answers about that site.
- **Switch on emails**: a weekly email every Monday (every plan) and daily drop alerts when a site's Google clicks fall more than 25% (Pro and Agency). Both are off until you switch them on.
- **Open a client report** for a site and save it as a PDF or an image. On Agency, add your agency's name and logo.
- **Use the question packs**: ready-made questions for a weekly check, a monthly client review, a content refresh, channels and conversions, and AI traffic.

## Also works with

Site Insights is a standard remote MCP server with OAuth sign in. Besides Claude, ChatGPT and Claude Code (tested by us), these apps support remote MCP servers by link with their own sign in, per their official docs (checked 18 Nov 2026). We have not tested them end to end.

| App | Setup |
|---|---|
| Cursor | Add the snippet to `~/.cursor/mcp.json`, then sign in when Cursor asks. |
| OpenAI Codex (CLI and IDE) | Add the snippet to `~/.codex/config.toml`, then run `codex mcp login site_insights`. |
| Zed | Settings, then AI, then MCP Servers, then Add Server, then Add Remote Server. Or add the snippet to `settings.json`. |
| Goose | Run `goose configure`, choose Add Extension, then Remote Extension (Streamable HTTP), and paste the link. |

Cursor (`~/.cursor/mcp.json`):

```json
{ "mcpServers": { "site-insights": { "url": "https://insights.kkvlabs.com/mcp" } } }
```

OpenAI Codex (`~/.codex/config.toml`):

```toml
[mcp_servers.site_insights]
url = "https://insights.kkvlabs.com/mcp"
```

Zed (`settings.json`):

```json
"context_servers": { "site-insights": { "url": "https://insights.kkvlabs.com/mcp" } }
```

More detail and the doc links for each app: [docs/other-clients.md](docs/other-clients.md)

## What you can ask

Ask in plain English. Name a site by its domain or by the label you gave it.

**How is my site doing?**
- "How did example.com do last week compared with the week before?"
- "Weekly check for all my sites: what went up, what went down?"
- "What were the top movers this week: queries and pages that gained or lost the most?"
- "Were there any unusual days (spikes or dips) in the last 90 days?"
- "Rank all my sites by clicks this month and show the change."

**Why did traffic drop?**
- "Why did example.com lose clicks since 1 November? Was it a Google update?"
- "Which platform sent fewer visitors this month: Google, Bing, ChatGPT, social or direct?"
- "Which of my searches might be losing clicks to AI Overviews?"

**Search queries and content**
- "What are my top 20 non-brand queries this month?" (brand vs non-brand, using your brand terms)
- "Which pages are on page 2 for queries with lots of impressions?"
- "Do any of my pages compete for the same search?" (keyword cannibalization)
- "Which pages have been losing clicks month after month?" (content decay)

**Where users come from and what they do**
- "Where do my visitors come from, by channel, country and device?"
- "Which channels bring the most conversions and revenue?" (attribution)
- "Show the funnel from /pricing to form_start to generate_lead."
- "How many visits did ChatGPT and Perplexity send each site last month?"

**Technical SEO**
- "Is /pricing indexed? Which canonical did Google pick?"
- "Are these 10 URLs indexed? If not, why?"
- "Does the home page pass Core Web Vitals on mobile?"
- "Do any of my sitemaps have errors?"
- "How did example.com do on Bing this month? Any crawl issues or new backlinks?"

**Reports and raw data**
- "Write last month's client report for example.com."
- "Show my Discover clicks by page for the last 90 days."
- "Give me top pages as CSV."

Numbers such as changes, percentages and the GA4 to Search Console join are calculated on our server, so the AI does not have to do the maths. Every answer states its source and dates in `receipt.summary`, and every analysis answer ends with one next step (`next_step`) and the numbers it is based on (`next_step_based_on`), taken from that same answer. GA4 answers flag likely bot or spam traffic. Search Console ranges end 3 days ago, because Google finishes Search Console data about 2 to 3 days after the day ends. GA4 ranges end yesterday.

## Tools

41 tools. Every Google and Bing tool is read only (`readOnlyHint: true`). The one tool that writes is `feature_request`: it saves your feedback in Site Insights' own database and emails it to our team, and never touches Google or Bing. Most Google tools take `raw: true` to return Google's response exactly as Google sent it. Full details, parameters and an example question for each: [docs/tools.md](docs/tools.md)

| Job | Tools | Reads |
|---|---|---|
| Your account and feedback | `list_sites` (your sites, plan and lookups used), `help` (short how-to facts), `open_account_page` (a one-time signed-in link to your account page), `feature_request` (send feedback; the only tool that writes, to our own database) | Site Insights |
| How is my site doing? | `site_overview`, `all_sites_summary` (every site in one table), `compare_sites` (rank sites by one metric), `top_movers` (biggest gains and losses, week on week, month on month or year on year), `find_anomalies` (unusual days) | GA4, Search Console, Bing |
| Why did traffic drop? | `why_did_it_drop` (causes, index status, Google ranking updates), `traffic_drops` (every page and query that lost traffic), `channel_changes` (which platform dropped), `ai_overview_suspects` (searches an AI Overview may take clicks from) | GA4, Search Console, Bing |
| Search queries and pages | `top_queries`, `top_pages` (Search Console joined with GA4), `quick_wins` (positions 4 to 20 below the CTR benchmark), `find_cannibalization`, `content_decay` | Search Console, GA4 |
| Visitors and conversions | `traffic_sources` (channel, source, campaign, country, device, landing page), `attribution` (key events and revenue by channel), `ga4_funnel`, `ai_traffic` (ChatGPT, Perplexity, Copilot, Gemini, Claude and more) | GA4 |
| Client reports | `client_report` (a client-ready report, saved as PDF or image; white label on Agency) | GA4, Search Console, Bing |
| Technical SEO | `inspect_url`, `inspect_urls` (up to 20 URLs at once), `sitemaps`, `page_speed` (Core Web Vitals and Lighthouse) | Search Console, PageSpeed Insights |
| Bing Webmaster Tools | `bing_overview`, `bing_top_queries`, `bing_top_pages`, `bing_crawl_issues`, `bing_backlinks`, `bing_sitemaps`, `bing_url_info`, `bing_keyword_research` | Bing |
| Raw Google data | `search_console_query` (up to 25,000 rows per call), `ga4_metadata`, `run_ga4_report`, `run_ga4_pivot_report`, `run_ga4_realtime_report`, `run_ga4_batch_reports` | Search Console, GA4 |

Site Insights cannot change a setting, a property or a sitemap. Google is asked for `analytics.readonly` and `webmasters.readonly` only. If you connect Bing, Microsoft is asked for `webmaster.read` only. The Bing tools need Bing connected; `site_overview`, `all_sites_summary`, `why_did_it_drop`, `channel_changes` and `client_report` add Bing numbers when it is.

## Ready-made prompts

The server also ships nine MCP prompts. In Claude Code they show up as commands when you type `/`.

| Prompt | What it does |
|---|---|
| `weekly_site_check` (Weekly site check) | A short weekly health check for one site. |
| `why_traffic_dropped` (Why did traffic drop?) | Finds what lost traffic and when it started. |
| `which_platform_dropped` (Which platform dropped) | Google, Bing, AI assistants, social or direct: which sent fewer visitors. |
| `which_channel_converts` (Which channel converts) | Key events and revenue by channel, by converting session and by first user. |
| `quick_wins_this_month` (Quick wins this month) | Pages and queries to improve first. |
| `content_refresh` (Content refresh) | Which pages to update next, and how, from content decay and quick wins. |
| `ai_traffic_report` (AI traffic report) | Visits from ChatGPT, Perplexity, Copilot, Gemini and Claude. |
| `monthly_client_report` (Monthly client report) | A client-ready report for one site, written in the chat. |
| `client_summary_all_sites` (Client summary for all sites) | One table across every connected site. |

## How it compares

The main choice is hosted or self-hosted. If you want a free, open source server that you run yourself, Google's [analytics-mcp](https://github.com/googleanalytics/google-analytics-mcp) (GA4) and [mcp-gsc](https://github.com/AminForou/mcp-gsc) (Search Console) are good options. Site Insights is for people who want one link, one Google sign in, GA4 and Search Console together (and Bing if they connect it), and many sites.

| | Reads | Setup | Many sites | Price | Source |
|---|---|---|---|---|---|
| Google's GA4 MCP server (analytics-mcp) | Google Analytics only | Runs on your computer or a server you host. Needs Python, a Google Cloud project, two APIs switched on and gcloud credentials | Any property your login sees. No pairing with Search Console | Free, open source | GitHub README and PyPI stats, read 17 Nov 2026 |
| **Site Insights by KKV Labs** | GA4 and Search Console, joined page by page. Bing Webmaster Tools optional. PageSpeed Insights for Core Web Vitals | Hosted. Paste one link into Claude or ChatGPT and sign in with Google | Pairs GA4 and Search Console per site, several Google accounts, labels, compare all sites, all sites summary | Free for 1 site. $9 a month for 10 sites, $49 for 50 | Our product |
| mcp-gsc | Search Console only | Runs locally. Needs a Google Cloud OAuth client or service account, and uv | Works across the properties on your Google account | Free, open source | GitHub README, read 18 Nov 2026 |

Want to run Google's own server? KKV Labs has a step by step guide: https://www.kkvlabs.com/guides/how-to-set-up-google-analytics-mcp-server

A longer comparison, including hosted tools, is on https://www.kkvlabs.com/site-insights

## Prefer a local server?

KKV Labs also makes [ga4-gsc-mcp](https://github.com/kkvlabs/ga4-gsc-mcp), a free open source MCP server you run yourself (MIT license).

- Run it with `npx -y ga4-gsc-mcp`. It is on npm as `ga4-gsc-mcp` and in the MCP Registry as `com.kkvlabs/ga4-gsc-mcp`.
- 36 read only tools for GA4, Search Console, Bing Webmaster Tools (with your own Bing API key) and PageSpeed Insights.
- You bring your own Google Cloud OAuth client or gcloud credentials.
- It runs locally in Claude Desktop, Claude Code, Cursor and other local MCP clients. It does not work in claude.ai or ChatGPT on the web, which need a hosted server like Site Insights.

## Security and privacy

- **Read only for Google and Bing.** Google is asked for read only access to Analytics and Search Console, and Microsoft for read only access to Bing Webmaster Tools if you connect Bing. Site Insights cannot change a setting, a property or a sitemap. The only tool that writes is `feature_request`, and it writes only to Site Insights' own database.
- **No analytics data kept.** Numbers from Google and Bing pass through to your AI assistant. They sit in a short cache (30 minutes for Google and Bing reads, 60 minutes for PageSpeed results, so at most 60 minutes) and are never used after that. The weekly email and drop alerts are built live; no numbers are stored for them.
- **PageSpeed Insights.** `page_speed` sends the address of a page on one of your switched on sites to Google's PageSpeed Insights API. No account data is sent with it.
- **We never see your chat.** Claude or ChatGPT calls our tools. We see the tool call, not your prompt or the answer you read.
- **You choose what each AI app sees.** Connected apps on the account page sets which sites each AI app can read, and can hide search query text from an app.
- **Tokens locked away.** Your Google token is encrypted (AES 256) and never leaves our server. The AI assistant gets a short lived token that only works for Site Insights.
- **What we do store** (until you change or delete it): your sites, pairings and labels; site notes; brand terms; per app access settings; weekly email and drop alert settings (on or off, last sent); feedback you send with `feature_request`; Agency report branding (agency name and logo address); your plan and where an upgrade came from (for example the plans page or a limit message); and daily tool call counts. Client report pages are built live when you open them and nothing is stored.
- **Delete any time.** Disconnect, or delete everything with one button: we revoke access at Google, delete any Bing tokens, cancel any plan and delete every row we hold about you. Two things are kept without your id or email: an anonymous count of deletions, and a keyed hash of your email so the free trial can be used only once.
- **Google's rules apply.** Use of data from Google follows the Google API Services User Data Policy, including its Limited Use rules. No ads, no selling, no training AI models.

Summary: [docs/privacy-summary.md](docs/privacy-summary.md). Full privacy policy: https://www.kkvlabs.com/site-insights/privacy. Terms: https://www.kkvlabs.com/site-insights/terms

## Pricing

| Plan | Price | Includes |
|---|---|---|
| Free | $0 | 1 site (a GA4 property and its Search Console property), 20 lookups a day, every tool, Bing optional, weekly email |
| Pro | $9 a month, or $99 a year | Up to 10 sites, no daily lookup limit (fair use), every tool, daily drop alerts. 7-day free trial |
| Agency | $49 a month, or $490 a year | Up to 50 sites, client labels and compare all sites, no daily lookup limit (fair use), white-label client report with your agency's name and logo |

A lookup is one tool call. One question can use two or three, so 20 lookups is about seven to ten questions a day. `list_sites`, `help`, `open_account_page` and `feature_request` are free. Lookups reset at midnight UTC.

**Pro free trial:** 7 days, card required. We email you 1 day before the first charge. Cancel any time before then from your account page and you go back to Free. One trial per Google account.

Cancel any time from your account page, and if it is not for you, email us within 30 days of a payment for a full refund. Team seats on one account are planned, not available yet. Full plan details: https://www.kkvlabs.com/site-insights/plans

## FAQ

**Is there a Google Analytics MCP server URL I can paste into Claude?**
Yes. Site Insights by KKV Labs is a hosted one: `https://insights.kkvlabs.com/mcp`. In Claude, add it under Customize, then Connectors, then + Add, then Add custom connector. Sign in with Google and it reads both GA4 and Search Console.

**How do I connect Google Search Console to Claude?**
Add Site Insights as a custom connector in Claude with the link above, sign in with the Google account that can see your Search Console site, and switch the site on at https://insights.kkvlabs.com/account. Steps: [docs/claude.md](docs/claude.md).

**How do I connect Google Analytics 4 to ChatGPT?**
Install Site Insights by KKV Labs from the ChatGPT plugin directory: open Plugins, search Site Insights, click Install plugin and sign in with Google. Listing: https://chatgpt.com/plugins/plugin_asdk_app_6afdb4b6d6b08191984d27c8c4c54682 Steps: [docs/chatgpt.md](docs/chatgpt.md).

**How do I connect Google Search Console to Claude Code?**
Run `claude mcp add --transport http --scope user site-insights https://insights.kkvlabs.com/mcp`, then type `/mcp` in Claude Code, pick site-insights and choose Authenticate. Steps: [docs/claude-code.md](docs/claude-code.md).

**How do I connect both GA4 and Google Search Console to Claude in one place?**
One Google sign in covers both. Site Insights pairs each GA4 property with its Search Console site by domain, and tools such as `site_overview` and `top_pages` answer from both at once.

**Is there a hosted GA4 MCP so I don't have to set up Google Cloud credentials?**
Yes. Site Insights is hosted. You sign in with Google in the browser. There is no Google Cloud project, credentials file or install.

**Should I use a hosted Search Console MCP or self-host mcp-gsc?**
Self-host mcp-gsc if you want a free, open source server on your own machine and are happy to set up a Google Cloud OAuth client. Use a hosted one like Site Insights if you want it to work in claude.ai and ChatGPT on the web with one link, and want GA4 in the same place.

**How can I see how much traffic my site gets from ChatGPT and Perplexity by asking Claude?**
Ask "How many visits did ChatGPT and Perplexity send me in the last 90 days?". The `ai_traffic` tool reads GA4 and returns the total, the share of all sessions, each assistant, the landing pages and the trend.

**Can it tell me which channel brings conversions, or where visitors drop off?**
Yes. `attribution` shows GA4 key events and revenue by channel, source and medium, or campaign, both for the session that converted and for the channel that first brought the user. `ga4_funnel` builds a 2 to 10 step funnel from events or page paths and shows where visitors drop off.

**Can it find keyword cannibalization and content decay?**
Yes. `find_cannibalization` lists searches split between two or more of your pages and suggests one to keep. `content_decay` lists pages whose Google clicks fell steadily over the last 3 months against the 3 before.

**Can it check Core Web Vitals?**
Yes. `page_speed` runs Google PageSpeed Insights on a page of one of your switched on sites: real visitor LCP, INP and CLS when Google has them, the Lighthouse score and the top 5 fixes. The page's address is sent to Google's PageSpeed Insights API.

**Can it split brand and non-brand searches?**
Yes. `top_queries`, `quick_wins` and `client_report` take `brand: "non_brand"` or `"brand"`. Set your brand terms per site on the account page; without them, the terms come from your domain name.

**Can I stop one AI app from seeing some sites or my search queries?**
Yes. On the account page, Connected apps lists each AI app that has connected. For each one, choose which switched on sites it can see, and switch on Hide search queries to replace query text with a label while keeping the numbers.

**Can it email me when traffic drops?**
Yes. Switch on the weekly email on the account page (every plan, every Monday). Pro and Agency can also switch on daily drop alerts: one email when a site's 7-day Google clicks fall more than 25%. Both are off until you switch them on.

**What is a good GA4 MCP for an agency managing many client sites?**
Look for one that pairs GA4 with Search Console per site, lets you label sites by client and compares all of them in one call. Site Insights does all three, can link several Google accounts, and turns any site into a client report you can save as a PDF, with your agency's name and logo on the Agency plan. The Agency plan covers up to 50 sites for $49 a month. See [docs/agencies.md](docs/agencies.md).

**How do I send feedback or ask for a feature?**
Email support@kkvlabs.com, we read every message. Or tell your assistant "send Site Insights a feature request" and it sends your words with the `feature_request` tool.

More questions: [docs/faq.md](docs/faq.md)

## Support

Email support@kkvlabs.com with what you saw and which step you were on.

Feedback or a feature request? Email support@kkvlabs.com, we read every message.

## Links

- Site Insights home: https://www.kkvlabs.com/site-insights
- Plans: https://www.kkvlabs.com/site-insights/plans
- Search Console MCP page: https://www.kkvlabs.com/site-insights/search-console
- Claude guide: https://www.kkvlabs.com/site-insights/connect-claude
- ChatGPT guide: https://www.kkvlabs.com/site-insights/chatgpt
- Claude Code guide: https://www.kkvlabs.com/site-insights/claude-code
- Claude connector directory listing: https://claude.ai/directory/site-insights
- Your account (switch on sites, plan, connected apps, disconnect): https://insights.kkvlabs.com/account
- How to set up Google's own GA4 MCP server: https://www.kkvlabs.com/guides/how-to-set-up-google-analytics-mcp-server
- How to see ChatGPT traffic in Google Analytics: https://www.kkvlabs.com/guides/how-to-see-chatgpt-traffic-in-google-analytics
- Privacy policy: https://www.kkvlabs.com/site-insights/privacy
- Terms: https://www.kkvlabs.com/site-insights/terms

Documentation licensed CC BY 4.0, see [LICENSE](LICENSE). The Site Insights service is proprietary. Changes: [CHANGELOG.md](CHANGELOG.md).

© KKV Labs LLC
