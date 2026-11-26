# Changelog

## 1.5.0 (2026-11-26)

- 41 tools in all (was 26). New read only tools:
  - Drops and trends: `top_movers` (biggest gains and losses, week on week, month on month or year on year), `find_anomalies` (unusual days), `channel_changes` (which platform sent fewer visitors), `ai_overview_suspects` (searches an AI Overview may take clicks from).
  - Conversions: `attribution` (key events and revenue by channel, session or first user scope) and `ga4_funnel` (a 2 to 10 step GA4 funnel).
  - Content: `find_cannibalization` (queries split between pages) and `content_decay` (pages losing clicks for 3 months).
  - Technical: `inspect_urls` (index status for up to 20 URLs in one call) and `page_speed` (Core Web Vitals and Lighthouse from Google PageSpeed Insights).
  - Bing: `bing_backlinks`, `bing_sitemaps`, `bing_url_info` and `bing_keyword_research`.
- New tool `feature_request`: sends your feedback or feature request to the KKV Labs team from the chat. It is the only tool that is not read only; it writes only to Site Insights' own database and emails the team. It never touches Google or Bing.
- Brand vs non-brand: `top_queries`, `quick_wins` and `client_report` take `brand`. Set up to 10 brand terms per site on the account page.
- `traffic_sources` can group by country, device and landing page. `site_overview` and `traffic_sources` flag likely bot or spam traffic. `quick_wins` uses a CTR benchmark by position. `why_did_it_drop` names Google ranking updates that overlap the period.
- CSV output (`format: "csv"`) on `top_queries`, `top_pages` and `run_ga4_report`.
- New prompts: `which_platform_dropped` and `which_channel_converts`. `content_refresh` now uses `content_decay`. 9 prompts in all.
- Account page: Connected apps (choose which sites each AI app sees, and hide search query text per app), brand terms per site, an opt-in weekly email, and opt-in daily drop alerts (Pro and Agency).
- Free plan: 20 lookups a day (was 10).
- Pro: 7-day free trial, card required, with a reminder email 1 day before the first charge. Cancel any time and you go back to Free.
- Agency: white-label client report with your agency's name and logo.
- Feedback line in answers and docs: email support@kkvlabs.com, we read every message.
- Docs: README names Google Analytics 4 (GA4) and Google Search Console (GSC), adds a comparison with Google's analytics-mcp, all 41 tools grouped by job, and an updated privacy section listing what is stored.

## 2026-11-24

- New tools: `help` (short facts on setup, plans and billing, Google accounts, Bing, the client report, notes, privacy, troubleshooting and support) and `open_account_page` (a personal link that opens your account page already signed in; works once, expires in 15 minutes). 26 tools in all.
- Your first answer after connecting includes a short welcome: which sites are on, your plan, and three questions to try.
- Sign in: if the Google Analytics or Search Console box is left unticked, Site Insights asks you to tick it before your assistant connects.
- When a site isn't found, the answer lists the sites your Google account can see and how to add the missing one. Dates sent the wrong way round are swapped instead of failing.

## 2026-11-23

- New tools: `all_sites_summary`, `client_report` and `why_did_it_drop`, plus a new Bing Webmaster Tools group: `bing_overview`, `bing_top_queries`, `bing_top_pages` and `bing_crawl_issues`. 24 tools in all.
- New prompts: `monthly_client_report` and `content_refresh`. `why_traffic_dropped` now uses `why_did_it_drop`. 7 prompts in all.
- Bing Webmaster Tools: optional, on every plan, read only (`webmaster.read`). Connect Bing on the account page; sites are matched by domain. About 6 months of history, query and page stats grouped by week. No Copilot or AI Performance data.
- Several Google accounts per account: Add another Google account, same read only Google permissions, sites from every account paired by domain.
- Site notes: short dated notes per site, returned with `site_overview`, `traffic_drops`, `client_report` and `why_did_it_drop`. Stored until you delete them.
- Client report page: opened from the account page or a `client_report` answer, saved as a PDF or an image. Built live, nothing stored.
- Every analysis answer ends with `next_step` and `next_step_based_on`, and answers carry `receipt.summary` with the source and dates.
- Question packs on the account page.
- Reconnect Google: if Analytics or Search Console was unticked on Google's screen, tools say to reconnect and tick both boxes.
- Privacy summary updated to the policy of 20 November 2026.

## 2026-11-19

- Docs published: README, setup guides for Claude, ChatGPT and Claude Code, other MCP clients, all 17 tools, agencies, FAQ and privacy summary.
