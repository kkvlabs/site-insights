# Changelog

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
