# Site Insights for agencies and many sites

Site Insights by KKV Labs is built for people who look after many sites: agencies, freelancers and anyone with a portfolio. One Google sign in covers every site that Google account can see, and one question can cover all of them.

## How it works with many sites

### Paired once

After you sign in, Site Insights finds every GA4 property and Search Console site your Google account can see and pairs them by domain. Each pair is one site. You can change a pair on your account page at https://insights.kkvlabs.com/account.

Client sites under different Google logins? Click Add another Google account on the account page (up to 3 Google accounts on Pro, 10 on Agency). Each linked account gets the same read only Google permissions, and sites from every account are paired by domain in one list.

If you connect Bing on the account page, Bing sites are matched to your sites by domain too.

A site with only Search Console works too. If the same Google account also sees the site's GA4 property, the two are paired and the answers join Search Console clicks with GA4 sessions and engagement.

### Switched on

On the account page, switch on the sites your AI assistant may read. The assistant can only read sites you switched on. The number you can switch on depends on your plan: 1 on Free, 10 on Pro, 50 on Agency.

### Labelled your way

Give each site a label, such as a client's name (for example "Client: Acme"), and ask about it by that label in Claude or ChatGPT. The `site` input of every tool takes either the domain or the label.

### Compared in one call

Ask for every site ranked by clicks, impressions, CTR, position, sessions, users, key events or AI visits, with the change since the last period. The `compare_sites` tool does this in one call, and it counts as one lookup however many sites it covers. On the Agency plan that is up to 50 sites in one table.

For a weekly look across every site, `all_sites_summary` puts every switched on site in one table with clicks, impressions, sessions, key events and AI assistant sessions, each with change and a status (up, down or flat). Sites that dropped come first, with the pages that lost the most clicks. It also counts as one lookup.

The ready-made prompt `client_summary_all_sites` builds one table across every connected site, with clicks, sessions and AI sessions and their change, then lists the sites that need attention first.

### Client reports

Ask "Write last month's client report for Client: Acme" and the assistant writes a client-ready report in the chat with the `client_report` tool, from key GA4 and Search Console numbers, channels, top queries and pages, AI visits, drops, quick wins and Bing when connected. The answer has a link, and the account page has a Client report box: both open the report on one page, ready to save as a PDF or an image and send to the client. The page is built live and nothing is stored. The ready-made prompt `monthly_client_report` does the same.

### White-label reports (Agency plan)

On the Agency plan, set your agency's name and logo in the Client report section of the account page. The report page then shows them instead of the "Prepared with Site Insights by KKV Labs" credit, so the PDF you send looks like your own. The logo is an https address of an image you host; we store the name and that address, not the image.

### One account, several AI apps

If your team uses several AI apps on one Site Insights account (for example Claude for the team and a client's own ChatGPT), open Connected apps on the account page. For each AI app, choose which switched on sites it can see, and switch on Hide search queries if that app should see numbers but not the words people searched. A hidden query comes back as a label such as "hidden query 3f9a1c2b".

### Alerts

Switch on the weekly email (every Monday, every site you switched on) and, on Pro and Agency, daily drop alerts: one email when a site's 7-day Google clicks fall more than 25% against the 7 days before.

### Site notes

Write short dated notes per site on the account page, such as "client changed the menu". They come back with answers about that site, so a drop can be lined up with what changed.

### Brand terms

Set each client's brand terms (up to 10, misspellings too) on the account page, then ask for non-brand searches only. `top_queries`, `quick_wins` and `client_report` take `brand: "non_brand"`, which is usually what a client wants to see growing.

## Questions agencies ask

- "Weekly check for all my sites: what went up, what went down?"
- "Rank all my sites by clicks this month and show the change."
- "Why did my client's site lose clicks since 1 November?"
- "How many visits did ChatGPT and Perplexity send each site last month?"
- "Compare all my client sites by clicks this month."
- "Write last month's client report for Client: Acme."
- "Which platform sent Client: Acme fewer visitors this month?"
- "Which of my client sites have pages losing clicks month after month?"
- "Show non-brand clicks for Client: Acme, last 90 days."

## Give one Google account access to client properties

Site Insights reads whatever your Google account can see. To read a client's data, the client (or whoever manages their properties) adds your Google account to their GA4 property and their Search Console site. Read access is enough, because Site Insights only reads.

### Google Analytics 4

1. In GA4, open Admin.
2. Under the property, open Property access management.
3. Add a user: enter your Google account's email address and give it the Viewer role.
4. Save.

Only someone with the Administrator role on the property can add users.

### Search Console

1. In Search Console, open the client's property, then Settings.
2. Open Users and permissions.
3. Click Add user, enter your Google account's email address and choose Restricted permission. Restricted is enough.
4. Click Add.

Only an owner of the property can add users.

Then open https://insights.kkvlabs.com/account. If the new property is not listed yet, use Refresh from Google on the Sites list. Check the pair, add a label and switch the site on.

## Plans for many sites

| Plan | Price | Sites |
|---|---|---|
| Free | $0 | 1 site, 20 lookups a day |
| Pro | $9 a month, or $99 a year | Up to 10 sites, no daily lookup limit (fair use), daily drop alerts, 7-day free trial |
| Agency | $49 a month, or $490 a year | Up to 50 sites, client labels and compare all sites, no daily lookup limit (fair use), white-label client report |

It is a flat price: not a price per site or per client. Agencies pay the same whether a client site is busy or quiet. Full details: https://www.kkvlabs.com/site-insights/plans

Feedback or a feature request? Email support@kkvlabs.com, we read every message.

## Teams

Today each person signs in with their own Google account and their own plan. Team seats on one account are planned for a later version.

In Claude Code, `--scope project` saves the server in the project's `.mcp.json` so your team gets it through git. Each person still signs in with their own Google account. See [claude-code.md](claude-code.md).

[Back to README](../README.md)
