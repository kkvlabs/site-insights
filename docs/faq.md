# FAQ

## About Site Insights

**What is Site Insights by KKV Labs?**
A hosted remote MCP server that lets Claude, ChatGPT and other AI assistants read your Google Analytics 4 (GA4) and Google Search Console (GSC) data, and Bing Webmaster Tools if you connect it. You paste one link, `https://insights.kkvlabs.com/mcp`, sign in with Google once, and ask about every site you manage in plain English. Every Google and Bing tool is read only.

**How do I send feedback or ask for a feature?**
Email support@kkvlabs.com, we read every message. Or tell your assistant "send Site Insights a feature request" and it sends your words to us with the `feature_request` tool. That tool is the only one that writes anything, and it writes only to Site Insights' own database.

**What is a Google Analytics MCP?**
MCP (Model Context Protocol) is the standard way Claude, ChatGPT and other AI assistants connect to outside tools. A Google Analytics MCP server gives the assistant tools that read your GA4 data, so you can ask about your traffic in plain English. Site Insights is a hosted one that also reads Search Console.

**What is a Google Search Console MCP?**
A connector that gives Claude, ChatGPT or another AI assistant tools to read your Search Console data through MCP. You ask about clicks, queries, pages and indexing in plain English and the assistant pulls the numbers from Google.

**Is Site Insights verified by Google?**
Yes. Google approved Site Insights by KKV Labs in November 2026, so sign in shows no warning. Access is read only, and you can disconnect at any time.

**Why did KKV Labs build it?**
KKV Labs runs about 10 sites of its own and checked Google Analytics, Search Console, Bing and Clarity for each of them by hand every week. Google's own GA4 MCP server is downloaded about 36,845 times a week (PyPI, 17 November 2026), but it is made to run on your own computer or a server you set up, and it needs a Google Cloud project and credentials first. We could not find a hosted connector that reads GA4 and Search Console together, so we built one.

## Setup

**Is there a Google Analytics MCP server URL I can paste into Claude?**
Yes: `https://insights.kkvlabs.com/mcp`. Add it in Claude under Customize, then Connectors, then + Add, then Add custom connector. See [claude.md](claude.md).

**Does it work in both Claude and ChatGPT?**
Yes. In Claude (web, desktop and mobile), add it as a custom connector under Customize, then Connectors. In ChatGPT, on chatgpt.com on the web, open Plugins, click Add, then Add custom MCP server. Both use the same link and the same Google sign in. See [chatgpt.md](chatgpt.md).

**Do I need a paid Claude or ChatGPT plan?**
Claude: Free, Pro, Max, Team and Enterprise can all add a custom connector; on Team and Enterprise an owner may need to allow custom connectors first. ChatGPT: works on chatgpt.com (web). Checked with Plus on 18 Nov 2026. OpenAI lists custom MCP servers for Pro, Business, Enterprise and Edu.

**Does it work in Claude Code and other MCP clients?**
Yes. It is a standard remote MCP server with OAuth sign in. We tested Claude Code end to end, and confirmed Cursor, OpenAI Codex, Zed and Goose against their docs on 18 Nov 2026. See [claude-code.md](claude-code.md) and [other-clients.md](other-clients.md).

**Do I need a Google Cloud project or credentials file?**
No. Site Insights is hosted: you sign in with Google in the browser.

**Which Google access do I need?**
A Google account that can see the GA4 property or the Search Console site. Viewer access is enough.

**The assistant says my site is not connected. What now?**
Open https://insights.kkvlabs.com/account and switch the site on. Then ask again in a new chat.

**I see "insufficient permission" or "Reconnect Google and tick both boxes". What now?**
Google's permission screen has a box for Analytics and a box for Search Console. If one was unticked, Site Insights cannot read that data. Open https://insights.kkvlabs.com/account, click Reconnect Google and tick both boxes. Access is still read only.

**My client sites are under different Google accounts. Can I use them all?**
Yes. On the account page, click Add another Google account and sign in with the other login. It gets the same read only Google permissions. Sites from every linked account are listed together and paired by domain.

**Can it read Bing Webmaster Tools?**
Yes, if you connect it. Click Connect Bing on https://insights.kkvlabs.com/account. It is optional and on every plan, and asks Microsoft for read only access (`webmaster.read`). Bing sites are matched to your sites by domain. Bing keeps about 6 months of history and groups query and page stats by week. Bing's Copilot and AI Performance data is not included. To remove it, use Disconnect Bing, or Delete all my data.

## Data

**Which data can it read?**
Anything your Google account can see in GA4 and Search Console: every property and site, every dimension and metric including custom ones, standard, pivot and realtime GA4 reports, every Search Console search type, URL inspection and sitemaps. See [tools.md](tools.md).

**Which Search Console data does it read?**
Search performance for every search type (web, image, video, news, Discover and Google News) by query, page, country, device, date and search appearance, plus URL inspection and sitemaps. Up to 25,000 rows per call, paged, for every site your Google account can see.

**Does it need Google Analytics too?**
No. A site with only Search Console works. If the same Google account also sees the site's GA4 property, the two are paired and the answers join Search Console clicks with GA4 sessions and engagement.

**Why is the latest Search Console data a few days old?**
Search Console finishes its numbers about two to three days after the day ends. Site Insights ends Search Console date ranges three days ago so a comparison never uses a half counted day, and every answer states its dates.

**Can it see my traffic from ChatGPT, Perplexity and other AI assistants?**
Yes. The `ai_traffic` tool reads GA4 and reports visits from ChatGPT, Perplexity, Copilot, Gemini, Claude and other assistants: the total, the share of all sessions, each assistant, the landing pages and the trend.

**Which channels bring conversions and revenue?**
Ask "Which channels bring the most conversions and revenue?". The `attribution` tool shows GA4 key events and revenue by channel, source and medium, or campaign, with share and change. Ask for first user scope to see which channel first brought the customer.

**Can it show where visitors come from, by country or device?**
Yes. `traffic_sources` groups GA4 sessions by channel, source and medium, source, medium, campaign, country, device or landing page, with change.

**Can it tell me which platform dropped?**
Yes. Ask "Which platform sent fewer visitors this month?". `channel_changes` compares GA4 sessions and key events from Google, Bing, ChatGPT and other AI assistants, social, email, direct and paid, worst first, with Search Console and Bing clicks as a cross-check.

**Can it find keyword cannibalization?**
Yes. `find_cannibalization` lists searches split between two or more of your pages, flagged when the second page holds 20% or more of impressions, with a suggested page to keep.

**Can it find content decay?**
Yes. `content_decay` lists pages whose Google clicks fell steadily over the last 3 complete months against the 3 before, with the queries that lost the most.

**Can it check Core Web Vitals?**
Yes. `page_speed` runs Google PageSpeed Insights on one page of a switched on site: real visitor LCP, INP and CLS when Google has them, the Lighthouse performance score and the top 5 opportunities, on mobile or desktop. The page's address is sent to Google's PageSpeed Insights API; no account data goes with it. Results are cached for 60 minutes.

**Can it split brand and non-brand searches?**
Yes. `top_queries`, `quick_wins` and `client_report` take `brand`: brand, non_brand or all. Set up to 10 brand terms per site (misspellings too) on the account page. Without them, the terms come from your domain name, for example "example" for example.com.

**Can it spot unusual days and top movers?**
Yes. `find_anomalies` finds days whose Google clicks or GA4 sessions were far outside the normal range of the 28 days before. `top_movers` lists the queries and pages that gained or lost the most, week on week, month on month or year on year.

**Can it tell if AI Overviews are taking my clicks?**
`ai_overview_suspects` lists searches where impressions rose, position stayed steady and the click rate fell 25% or more. That pattern often means an AI Overview, but Search Console does not say so directly, so treat them as suspects.

**Can it build a GA4 funnel?**
Yes. `ga4_funnel` takes 2 to 10 steps, each an event (such as form_start) or a page path, and shows users, completion and drop off at each step.

**Does it flag bot or spam traffic?**
`site_overview` and `traffic_sources` flag two signs: sessions recorded on hostnames that are not your site, and days with a burst of sessions and very low engagement.

**Can I get answers as CSV?**
Yes. `top_queries`, `top_pages` and `run_ga4_report` take `format: "csv"`.

**Can I give a client a PDF report?**
Yes. Ask "Write last month's client report for example.com" and the assistant writes it in the chat with the `client_report` tool. The answer includes a link, and the account page has a Client report box. Both open the report laid out on one page, where you can save it as a PDF or an image. The page is built live when you open it and nothing is stored. On the Agency plan, the page can show your agency's name and logo instead of the Site Insights credit (set in the Client report section of the account page).

**Can it email me a weekly summary or drop alerts?**
Yes, if you switch them on in the account page. The weekly email goes out every Monday on every plan, with clicks, sessions, key events and AI assistant visits for your switched on sites. Pro and Agency can also switch on daily drop alerts: one email when a site's 7-day Google clicks fall more than 25% against the 7 days before (from at least 100 clicks), at most once a week per site. Every email has a one click unsubscribe. No numbers are stored for them.

**What are site notes?**
Short dated notes you write about a site on the account page, such as "launched the new homepage". They come back with `site_overview`, `traffic_drops`, `client_report` and `why_did_it_drop`, so the assistant can line them up with changes. They are your own words and are stored until you delete them.

**Does the AI make up the numbers?**
Changes, percentages and the GA4 join are calculated on our server before the answer reaches the AI, so it does not have to do the maths. Each answer states its source and dates in `receipt.summary`, and analysis answers end with one next step built from numbers in that same answer. Ask for raw and you get Google's response exactly as Google sent it, to check the numbers yourself.

## Safety

**Is it safe to give it access?**
It asks Google for read only access to Analytics and Search Console (and Microsoft for read only Bing access if you connect Bing), so it cannot change anything there. Analytics numbers are kept in a short cache for at most 60 minutes and are never used after that. Your Google token is encrypted and never sent to the AI assistant. You can delete all your data with one button. See [privacy-summary.md](privacy-summary.md).

**Can it change my Search Console or GA4 settings?**
No. It cannot submit sitemaps, remove URLs, or change a setting, a property or a user.

**Can I limit what one AI app sees?**
Yes. On the account page, Connected apps lists every AI app that has connected to your account. For each, choose which switched on sites it can see, and switch on Hide search queries to replace query text with a label such as "hidden query 3f9a1c2b". The numbers stay the same, so rankings and totals still work.

**How do I disconnect?**
In Claude, open the connector and click Disconnect. In ChatGPT, you can manage or disconnect apps in your settings. In Site Insights, open the account page and click Disconnect Google and AI assistants, or Delete all my data. You can also remove access in your Google account settings.

## Plans

**How many sites can I connect?**
One on the free plan, 10 on Pro ($9 a month or $99 a year) and 50 on Agency ($49 a month or $490 a year). Details: https://www.kkvlabs.com/site-insights/plans

**What is a lookup?**
One tool call. One question can use two or three, so the Free plan's 20 lookups a day is about seven to ten questions. `list_sites`, `help`, `open_account_page` and `feature_request` are free. Lookups reset at midnight UTC. Pro and Agency have no daily limit under fair use.

**Is there a free trial of Pro?**
Yes: 7 days, card required. We email you 1 day before the first charge. Cancel any time from the account page and you go back to Free. One trial per Google account.

**Can my team use it?**
Today each person signs in with their own Google account and their own plan. Team seats on one account are planned for a later version.

**Can I get a refund?**
Cancel any time from your account page. If it is not for you, email support@kkvlabs.com within 30 days of a payment for a full refund.

## Compared with other options

**How is this different from Google's own GA4 MCP server?**
Google's server is free and made to run on your own computer or a server you set up, with a Google Cloud project and credentials, and it reads GA4 only. Site Insights is hosted, needs one Google sign in, reads GA4 and Search Console together and is built for many sites.

**Should I use a hosted Search Console MCP or self-host mcp-gsc?**
mcp-gsc is a good free, open source choice if you want to run a server on your own machine and set up a Google Cloud OAuth client. A hosted one like Site Insights works in claude.ai and ChatGPT on the web with one link, and includes GA4.

[Back to README](../README.md)
