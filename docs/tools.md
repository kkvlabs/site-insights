# Tools

Site Insights by KKV Labs has 41 tools. 40 of them only read: each is marked `readOnlyHint: true` and `destructiveHint: false`. Google is asked for `analytics.readonly` and `webmasters.readonly` only, and if you connect Bing, Microsoft is asked for `webmaster.read` only. No tool can change anything in Google Analytics, Search Console or Bing.

The one tool that is not marked read only is `feature_request`. It sends your feedback to the KKV Labs team: it saves your words in Site Insights' own database and emails them to the team. It never touches Google or Bing, and it sends no Google data.

You do not call these yourself. Ask your assistant a question in plain English and it picks the tool. This page is for when you want to know what each one does.

Feedback or a feature request? Email support@kkvlabs.com, we read every message. Or just tell your assistant: it can send it with `feature_request`.

## Contents

- [Things every tool shares](#things-every-tool-shares)
- [Your account and feedback](#your-account-and-feedback): list_sites, help, open_account_page, feature_request
- [How is my site doing?](#how-is-my-site-doing): site_overview, all_sites_summary, compare_sites, top_movers, find_anomalies
- [Why did traffic drop?](#why-did-traffic-drop): why_did_it_drop, traffic_drops, channel_changes, ai_overview_suspects
- [Search queries and pages](#search-queries-and-pages): top_queries, top_pages, quick_wins, find_cannibalization, content_decay
- [Visitors and conversions](#visitors-and-conversions): traffic_sources, attribution, ga4_funnel, ai_traffic
- [Client reports](#client-reports): client_report
- [Technical SEO](#technical-seo): inspect_url, inspect_urls, sitemaps, page_speed
- [Bing Webmaster Tools](#bing-webmaster-tools): 8 Bing tools
- [Direct Search Console tools](#direct-search-console-tools): search_console_query
- [Direct GA4 tools](#direct-ga4-tools): ga4_metadata, run_ga4_report, run_ga4_pivot_report, run_ga4_realtime_report, run_ga4_batch_reports
- [Lookups and plans](#lookups-and-plans)

## Things every tool shares

- **site:** the site's domain (example.com) or the label you gave it. You can leave it out when your account has exactly one site switched on. An unknown name returns an error that lists your switched on sites, and it does not count as a lookup.
- **raw:** `true` returns Google's response exactly as Google sent it. For the computed tools, that means every Google request and response the tool used. `why_did_it_drop`, `client_report`, `page_speed` and the Bing tools do not take raw.
- **Every row.** Tools return every row and field Google sends. Big results are paged, never cut. The computed tools take `offset` and `page_size` (default 1,000, max 5,000) and say how many rows remain. The direct tools use Google's own paging (`start_row` for Search Console, `offset` for GA4).
- **Dates.** `period` is one of `last_7_days`, `last_28_days` (the default), `last_90_days`, `last_3_months`, `last_6_months`, `last_12_months`, `last_month` or `this_month`. Or pass `start_date` and `end_date` (YYYY-MM-DD). Named periods end when data is complete: Search Console 3 days ago, GA4 yesterday. Every answer states its dates.
- **Compare.** Where a tool shows change, `compare` is `previous_period` (the default: same length, right before), `previous_year` or `none`.
- **Brand vs non-brand.** `top_queries`, `quick_wins` and `client_report` take `brand`: `all` (default), `brand` (only searches with your brand terms) or `non_brand` (searches without them). Set the terms per site on your account page (up to 10). With none set, they come from the domain name: for example.com, "example". Each answer names the terms it used.
- **CSV.** `top_queries`, `top_pages` and `run_ga4_report` take `format: "csv"` to return the table as CSV text for a spreadsheet.
- **Receipt.** Answers carry a `receipt.summary`: one line with the source and the dates the answer was built from, so the assistant can quote them next to the numbers.
- **Next step.** Every analysis answer ends with `next_step` (one concrete thing to do) and `next_step_based_on` (the numbers it comes from). Both are built from numbers in that same answer. When no rule fits, no step is added. The direct Google tools do not add one.
- **Site notes.** If you wrote notes about a site on your account page, `site_overview`, `traffic_drops`, `client_report` and `why_did_it_drop` return your most recent ones, marked as your own words, so the assistant can line them up with changes.
- **Per app access.** On the account page, Connected apps lets you choose which sites each AI app can see, and hide search query text from an app. A hidden query comes back as a label such as "hidden query 3f9a1c2b" with the same numbers.
- **Google permission.** If Analytics or Search Console was unticked on Google's permission screen, tools say to reconnect Google and tick both boxes. Use Reconnect Google on your account page.
- **Search Console options.** `search_type` is `web` (default), `image`, `video`, `news`, `discover` or `googleNews`. `data_state` is `final` (default, complete data only) or `all` (include fresh, still changing data).

## Your account and feedback

### list_sites

**Returns:** the sites you switched on, each with its domain, label, paired GA4 property, Search Console property and Bing site, plus your plan, its site limit, the tool calls you used today and short setup hints.

**Parameters:** none.

**Counts as a lookup:** no.

**Example question:** "Which sites can you see, and how many lookups do I have left today?"

### help

**Returns:** short facts about using Site Insights by KKV Labs: getting started, what it can answer, sites, brand terms, plans and billing, several Google accounts, Bing, the client report PDF, site notes, privacy and deleting data, troubleshooting common errors, and support. Plan limits come straight from our plan settings.

**Parameters:** `topic` (optional): one of `getting_started`, `what_it_can_answer`, `sites`, `brand_terms`, `plans_and_billing`, `google_accounts`, `bing`, `client_report`, `site_notes`, `privacy_and_deleting`, `troubleshooting`, `support`. Leave it out for all topics.

**Counts as a lookup:** no.

**Example question:** "How do I add a site from my client's Google account?"

### open_account_page

**Returns:** a personal link that opens your Site Insights account page already signed in, at the right section. The link works once and expires after 15 minutes, so you don't have to sign in with Google again to change a setting.

**Parameters:** `section` (optional): `sites`, `brand-terms`, `apps` (Connected apps), `plans`, `bing`, `google-accounts`, `notes`, `report` or `billing`.

**Counts as a lookup:** no.

**Example question:** "I want to hide search queries from ChatGPT. Give me the link."

### feature_request

**Returns:** a thank you and a reference number. Sends your feedback or feature request, in your own words, to the KKV Labs team. The text is saved in Site Insights' own database and emailed to the team. No Google or Bing data is sent. Up to 5 a day per account.

**Read only:** no. This is the one tool that writes, and it writes only to Site Insights' own database.

**Parameters:** `request` (3 to 2,000 characters): the feedback, as you put it.

**Counts as a lookup:** no.

**Example question:** "Send Site Insights a feature request: I'd like Google Ads data too."

## How is my site doing?

These do the maths on our server: changes, percentages and the GA4 to Search Console join. The assistant quotes the numbers instead of working them out.

### site_overview

**Returns:** a performance summary for one site with the change against a comparison period. From GA4: sessions, users, new and active users, engaged sessions, engagement rate, key events, page views and average session duration. From Search Console: clicks, impressions, CTR, average position and the daily series. Plus the top 10 search queries, pages, traffic channels and landing pages. When Bing is connected and the site is paired, also Bing clicks and impressions with change. Flags likely bot or spam traffic (sessions on other hostnames, or bursts with low engagement). Your site notes come back too.

**Parameters:** site, period or start and end dates, compare, search type, data state, raw.

**Example question:** "How did example.com do last week compared with the week before?"

### all_sites_summary

**Returns:** every switched on site in one table: Search Console clicks and impressions, GA4 sessions, key events and AI assistant sessions, each with change against the previous period, and a status (up, down or flat). Sites that dropped come first, with the pages that lost the most clicks. When Bing is connected, each paired site also gets Bing clicks and impressions.

**Parameters:** `sites` (a list of domains or labels, up to 50; default every switched on site), dates (default `last_7_days`), compare, raw.

**Counts as:** one lookup, however many sites it covers.

**Example question:** "How are all my sites doing this week?"

### compare_sites

**Returns:** several or all of your switched on sites ranked by one metric, with change against a comparison period.

**Parameters:** `sites` (a list of domains or labels, up to 50; default every switched on site), `metric` (clicks, the default, or impressions, ctr, position, sessions, users, key_events, ai_sessions), dates, compare, `sort_by` (value, change or change_pct), raw.

**Counts as:** one lookup, however many sites it covers.

**Example question:** "Rank all my sites by clicks this month and show the change."

### top_movers

**Returns:** what went up and what went down: the search queries and pages that gained or lost the most Google clicks, and the landing pages that gained or lost the most GA4 sessions.

**Parameters:** site, `compare`: `wow` (default: last 7 days against the 7 before), `mom` (last 28 days against the 28 before) or `yoy` (last 28 days against a year earlier), search type, data state, paging, raw.

**Example question:** "What were my biggest winners and losers this week?"

### find_anomalies

**Returns:** unusual days: days whose Google clicks or GA4 sessions fell far outside the normal range of the 28 days before (spikes and dips), and the day the level dropped, if it did.

**Parameters:** site, period (default `last_90_days`), raw.

**Example question:** "Were there any unusual days on example.com in the last 90 days?"

## Why did traffic drop?

### why_did_it_drop

**Returns:** why Google traffic dropped for one site, in one call. The change in clicks split into the part from impressions and the part from click rate, when the drop started, and the pages and queries that lost the most clicks, each with its cause (rankings fell, fewer searches, lower click rate or not indexed). Plus today's index status for the 3 pages that lost most, GA4 organic sessions, any Google ranking updates (from Google's Search Status Dashboard) that overlap the period, Bing when connected, and your site notes.

**Parameters:** site, dates (default `last_28_days`, compared with the 28 days before), compare.

**Example question:** "Why did example.com lose clicks this month? Was it a Google update?"

### traffic_drops

**Returns:** every page and search query that lost Search Console clicks, and every landing page that lost GA4 sessions, against a comparison period. Largest loss first, with the day each drop started and the site totals. Your site notes come back too.

**Parameters:** site, dates, compare, search type, data state, paging, raw.

**Example question:** "List every page that lost clicks since last month, and when each drop started."

### channel_changes

**Returns:** which platform sent fewer visitors: Google, Bing, ChatGPT and other AI assistants, social, email, direct or paid. GA4 sessions and key events by platform against a comparison period, worst first, with Search Console clicks (and Bing clicks, when connected) beside Google and Bing as a cross-check.

**Parameters:** site, dates, compare, paging, raw.

**Example question:** "Which platform sent fewer visitors this month: Google, Bing, ChatGPT, social or direct?"

### ai_overview_suspects

**Returns:** searches an AI Overview may be taking clicks from: Search Console queries with more impressions, a click rate down 25% or more and a steady position against a comparison period, with the clicks lost to the lower click rate.

**Parameters:** site, period, `compare` (`previous_period` or `previous_year`), `min_impressions` (in the earlier period, default 50), search type, paging, raw.

**Example question:** "Which of my searches might be losing clicks to Google's AI Overviews?"

## Search queries and pages

### top_queries

**Returns:** every Google search query for one site from Search Console, with clicks, impressions, CTR, position and their change. Ranked by clicks, then impressions.

**Parameters:** site, dates, compare, search type, data state. Filters: `contains` (only queries with this text), `exclude` (leave out queries with this text), `page` (only queries that led to pages whose URL contains this text), `device` (MOBILE, DESKTOP or TABLET), `country` (a three letter code such as usa), `brand` (all, brand or non_brand). Sorting: `sort_by` (clicks, impressions, ctr_pct, position, clicks_change, impressions_change, position_change or query) and `sort_order`. Paging, `format` (json or csv) and raw.

**Example question:** "What are my top 20 non-brand queries this month?"

### top_pages

**Returns:** every landing page for one site, with Search Console clicks, impressions, CTR and position joined to GA4 sessions, engagement rate and key events for the same dates. Google clicks and what those visitors did, on one row. Ranked by clicks.

**Parameters:** site, dates, search type, data state, `sort_by` (gsc_clicks, gsc_impressions, gsc_ctr_pct, gsc_position, ga4_sessions, ga4_key_events or page), `sort_order`, paging, `format` (json or csv), raw.

**Example question:** "Which pages get the most Google clicks, and how engaged are those visitors?"

### quick_wins

**Returns:** search query and page pairs at average positions 4 to 20 with enough impressions but a click through rate below the typical rate for that position (a CTR benchmark by position). Ranked by the estimated extra clicks a better title or page could bring.

**Parameters:** site, dates, search type, data state, `min_impressions`, `min_position` and `max_position` (to change the 4 to 20 range), `brand`, paging, raw.

**Example question:** "Which pages should I improve first to get more clicks?"

### find_cannibalization

**Returns:** search queries split between two or more pages of one site. Per query, each page's clicks, impressions, position and share, flagged when the second page holds 20% or more of impressions, with a suggested page to keep. Ranked by impressions at stake.

**Parameters:** site, dates, search type, data state, `min_second_share_pct` (default 20), `min_impressions` (default 20 per 28 days, at least 10), `include_unflagged`, paging, raw.

**Example question:** "Do any of my pages compete with each other for the same search?"

### content_decay

**Returns:** pages slowly losing Google clicks: pages whose clicks fell steadily over the last 3 complete months against the 3 months before, with the monthly clicks, % change and position, and for the 10 biggest losers the queries that lost the most clicks (plus GA4 sessions when paired).

**Parameters:** site, search type, data state, `min_clicks` (in the earlier 3 months, default 30), `min_drop_pct` (default 20), paging, raw.

**Example question:** "Which blog posts have been losing clicks month after month?"

## Visitors and conversions

### traffic_sources

**Returns:** where visitors come from: every GA4 traffic source for one site with sessions, share, users, engagement, key events and change. Ranked by sessions. Flags likely bot or spam traffic.

**Parameters:** site, dates, compare, `group_by` (channel, source_medium, source, medium, campaign, country, device or landing_page; default channel), paging, raw.

**Example question:** "Where do my visitors come from, by country and device?"

### attribution

**Returns:** which channels bring conversions and revenue: GA4 key events and revenue by channel, source and medium, or campaign, with share, key event rate and change. Session scope credits the session that converted; first user scope credits the channel that first brought the user.

**Parameters:** site, dates, compare, `group_by` (channel, source_medium or campaign; default channel), `scope` (session or first_user; default session), paging, raw.

**Example question:** "Which channels bring the most conversions and revenue, and which find new customers?"

### ga4_funnel

**Returns:** where visitors drop off on the way to a goal: a GA4 funnel of 2 to 10 steps, with users, completion and abandonment at each step and the biggest drop off. Closed by default (everyone starts at step 1).

**Parameters:** site, `steps` (2 to 10, each with a `name` and either an `event`, such as form_start or generate_lead, or `page_path_contains`), `open` (true lets users enter at any step), dates, raw.

**Example question:** "Show the funnel from /pricing to form_start to generate_lead for last month."

### ai_traffic

**Returns:** visits from AI assistants from GA4: the total, the share of all sessions, each assistant, every landing page and the daily trend, with change. Assistants it recognises by referrer: ChatGPT, Perplexity, Copilot, Gemini, Claude, DeepSeek, Meta AI, Grok, Mistral, You.com and Phind.

**Parameters:** site, dates, compare, paging, raw.

**Example question:** "How many visits did ChatGPT and Perplexity send me in the last 90 days?"

## Client reports

### client_report

**Returns:** everything needed for a client-ready performance report on one site: key GA4 and Search Console numbers with changes, channels, top queries and pages, AI assistant visits, pages that dropped, quick wins, Bing when connected, your site notes, and a layout to follow. The assistant writes the report in the chat. The answer also has a link that opens the report laid out on one page, signed in to Site Insights, with Save as PDF and Save as image buttons. That page is built live when you open it. Site Insights does not store reports or make share links. On the Agency plan, the report page can show your agency's name and logo instead of the Site Insights credit (set on the account page).

**Parameters:** site, `client_name` (the name on the report; default the site's label or domain), dates (default last month, compared with the month before), compare, `brand`.

**Example question:** "Write last month's client report for example.com."

## Technical SEO

### inspect_url

**Returns:** Google's full URL Inspection result for one URL: index status (verdict, coverage, robots, indexing, fetch, crawl time, crawled as, the canonical Google picked and the one you declared, referring URLs, sitemaps), mobile usability, AMP and rich results.

**Parameters:** site, `url` (a full URL or a path starting with /), `language_code`, raw.

**Example question:** "Is /pricing indexed? Which canonical did Google pick?"

### inspect_urls

**Returns:** Google's index status for up to 20 URLs of one site in one call: counts by coverage state, then per URL the verdict, coverage, last crawl, robots, fetch and any canonical mismatch, not indexed first.

**Parameters:** site, `urls` (1 to 20 full URLs or paths starting with /), `language_code`, raw.

**Counts as:** one lookup.

**Example question:** "Are /pricing, /about and /blog/example-post indexed? If not, why?"

### sitemaps

**Returns:** every sitemap submitted in Search Console for a site, exactly as Google reports it: path, type, when it was last submitted and downloaded, pending, index flag, errors, warnings and contents by type.

**Parameters:** site, raw.

**Example question:** "Do any of my sitemaps have errors?"

### page_speed

**Returns:** how fast one page is and whether it passes Core Web Vitals, from Google PageSpeed Insights: real visitor field data (LCP, INP and CLS rated good, needs improvement or poor) when Google has it, the Lighthouse performance score, lab metrics and the top 5 opportunities. Only pages on your switched on sites can be tested. The page's address is sent to Google's PageSpeed Insights API; no account data is sent. Results are cached for 60 minutes.

**Parameters:** `url` (a full URL on the site, or a path starting with /), site (optional when the URL is a full URL or you have one site), `strategy` (mobile, the default, or desktop).

**Example question:** "Does the example.com home page pass Core Web Vitals on mobile?"

## Bing Webmaster Tools

These read Bing Webmaster Tools. They need Bing connected on your account page (Connect Bing at https://insights.kkvlabs.com/account). Bing is optional and on every plan. Bing sites are matched to your sites by domain.

Bing keeps about 6 months of history and groups query and page stats by week, so date ranges match whole weeks. `period` defaults to `last_28_days`. Bing's Copilot and AI Performance data is not included.

### bing_overview

**Returns:** Bing clicks, impressions and CTR with change against the previous period, the daily series, the top 10 queries and pages, and the number of pages in Bing's index.

**Parameters:** site, dates, compare.

**Example question:** "How did example.com do on Bing this month?"

### bing_top_queries

**Returns:** every Bing search query for one site, with clicks, impressions, CTR, average position and the previous period's clicks and impressions. Ranked by clicks.

**Parameters:** site, dates, compare, `contains` (only queries with this text), paging.

**Example question:** "Which Bing queries bring me the most clicks?"

### bing_top_pages

**Returns:** every page of one site that appears in Bing search, with clicks, impressions, CTR, average position and the previous period's numbers. Ranked by clicks.

**Parameters:** site, dates, compare, `contains` (only page URLs with this text), paging.

**Example question:** "Which of my blog pages get clicks from Bing?"

### bing_crawl_issues

**Returns:** crawl problems Bing found on one site (4xx and 5xx responses, redirects, pages blocked by robots.txt, DNS and timeout errors, malware), with counts per issue, every affected URL, and the last 30 days of crawl stats including pages in Bing's index.

**Parameters:** site, paging.

**Example question:** "Does Bing have any crawl errors for my site?"

### bing_backlinks

**Returns:** which pages of one site have links from other websites, and how many. With `url`: the pages linking to that URL and their anchor text.

**Parameters:** site, `url` (optional, a URL of the site), `page_index` (Bing's page number, from 0).

**Example question:** "Which sites link to example.com/pricing, and with what anchor text?"

### bing_sitemaps

**Returns:** sitemaps and feeds submitted for one site in Bing Webmaster Tools: type, status, URL count, and submitted and last crawled dates.

**Parameters:** site.

**Example question:** "Has Bing crawled my sitemap lately?"

### bing_url_info

**Returns:** whether a page is in Bing's index, with Bing's details for one URL: HTTP status, size, inbound link count, and discovery and last crawl dates.

**Parameters:** site, `url` (a full URL or a path starting with /).

**Example question:** "Is example.com/blog/example-post in Bing's index?"

### bing_keyword_research

**Returns:** how many people search for a keyword on Bing, and which related keywords get searched: weekly impressions history and related keywords with impressions, by country and language.

**Parameters:** `query` (the keyword), `country` (default us), `language` (default en-US), period. No site needed, but Bing must be connected.

**Example question:** "How often is 'example keyword' searched on Bing in the UK, and what related searches are there?"

## Direct Search Console tools

These pass your request to Google's Search Console APIs and return the full result. `inspect_url`, `inspect_urls` and `sitemaps` above are direct tools too.

### search_console_query

**Returns:** a Search Console Search Analytics query with every option. Rows ranked by clicks, then impressions (date order when date is the first dimension). Every row and field Google sends.

**Parameters:** site, `dimensions` (any of query, page, country, device, date, searchAppearance), search type (web, image, video, news, discover or googleNews), dates, `dimension_filter_groups` (Google's filter groups, including regex), `aggregation_type` (auto, byPage, byProperty or byNewsShowcasePanel), `data_state` (final, all or hourly_all), `row_limit` (default 1,000, up to 25,000 per call), `start_row` for paging, `sort_by`, `sort_order`, raw.

**Example question:** "Show my Discover clicks by page for the last 90 days."

## Direct GA4 tools

These call the GA4 Data API and return every row and field Google sends. `ga4_funnel` above uses the GA4 Data API too.

### ga4_metadata

**Returns:** every dimension and metric the GA4 property has, including its custom dimensions and metrics, with API name, UI name, description, category and type.

**Parameters:** site, `search` (only fields whose name or category contains this text), `custom_only`, paging, raw.

**Example question:** "Which custom dimensions does example.com's GA4 property have?"

### run_ga4_report

**Returns:** a full GA4 report with any dimensions and metrics the property has, custom ones included. Also returns Google's sampling, thresholding and quota information.

**Parameters:** site, `dimensions`, `metrics`, up to 4 `date_ranges` (or period or dates), `dimension_filter` and `metric_filter` (GA4 filter expressions), `order_bys`, `limit` (default 1,000, up to 250,000) and `offset`, `metric_aggregations`, `comparisons`, `keep_empty_rows`, `currency_code`, `format` (json or csv), raw.

**Example question:** "Show sessions by my custom dimension plan_type and country, as CSV."

### run_ga4_pivot_report

**Returns:** a GA4 pivot report: Google's pivot headers and every row.

**Parameters:** everything `run_ga4_report` takes except `format`, plus `pivots` (GA4 pivot objects). Google requires every requested dimension to appear in exactly one pivot.

**Example question:** "Pivot last month's sessions by country and device category."

### run_ga4_realtime_report

**Returns:** what is happening on the site in the last 30 minutes, for example active users by country, device category, screen name or minutes ago.

**Parameters:** site, `dimensions`, `metrics` (default activeUsers), `dimension_filter`, `metric_filter`, `order_bys`, `limit`, up to 2 `minute_ranges`, `metric_aggregations`, raw.

**Example question:** "How many people are on example.com right now, by country?"

### run_ga4_batch_reports

**Returns:** up to 5 GA4 reports for one site in a single call. Each report has its own dimensions, metrics, date ranges, filters, order by, limit, offset, aggregations, comparisons and keep empty rows.

**Parameters:** site, `requests` (1 to 5 report requests), raw.

**Counts as:** one lookup.

**Example question:** "In one go, show last month's sessions by channel, by device and by landing page."

## Lookups and plans

A lookup is one tool call. One question can use two or three. The Free plan has 20 lookups a day, and the count resets at midnight UTC. Pro and Agency have no daily limit under fair use. `list_sites`, `help`, `open_account_page` and `feature_request` are free. `compare_sites`, `all_sites_summary`, `inspect_urls` and `run_ga4_batch_reports` count as one each. A wrong site name costs nothing, and neither does a per site Bing tool asked about before Bing is connected. Plans: https://www.kkvlabs.com/site-insights/plans

[Back to README](../README.md)
