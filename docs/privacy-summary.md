# Privacy summary

Short version: read only access to Google and Bing, used only to answer the questions you ask your AI assistant, analytics numbers cached for at most 60 minutes, never sold, and deleted in one click.

Questions about privacy, feedback or a feature request? Email support@kkvlabs.com, we read every message.

This is a summary of how the service works as of 26 November 2026. The privacy policy is the full and binding text: https://www.kkvlabs.com/site-insights/privacy. Terms: https://www.kkvlabs.com/site-insights/terms

## Who runs it

Site Insights by KKV Labs is run by KKV Labs LLC, in the United States.

## What we ask Google for

When you sign in with Google, we ask for these permissions and nothing more:

- Your basic profile and email address (openid, email), to create your account and sign you in.
- See and download your Google Analytics data (`analytics.readonly`), to answer questions about your GA4 properties.
- View Search Console data for your verified sites (`webmasters.readonly`), to answer questions about search performance, URL inspection and sitemaps.

Both data permissions are read only. Site Insights cannot change your Analytics or Search Console settings, properties, users or sitemaps.

## Several Google accounts

You can link more than one Google account, for example when client sites sit under different Google logins. You link each one yourself from your account page with Add another Google account. Each linked account gets the same read only permissions listed above, and nothing is linked automatically. Sites from every linked account are paired by domain.

## Bing Webmaster Tools (optional)

If you choose Connect Bing on your account page, we ask Microsoft for read access to your Bing Webmaster Tools data (`webmaster.read`) and nothing more. We use it the same way as Google data: when your AI assistant calls a Site Insights tool, we read your Bing clicks, impressions, queries, pages and crawl issues for the sites you switched on and return them to that assistant. It is read only and optional, and Bing numbers are never sold, used for advertising or used to train AI models.

## Google PageSpeed Insights

When you ask about page speed or Core Web Vitals, the `page_speed` tool sends the address of that page to Google's PageSpeed Insights API, which loads the public page and tests it. Only pages on your switched on sites can be tested. No account data, token or analytics number is sent with it. The result is cached for 60 minutes.

## Choosing what each AI app sees

Connected apps on your account page lists each AI app (OAuth client) that has connected to your account. For each one you can choose which switched on sites it may read, and hide search query text from it: Search Console query words are then replaced by a label such as "hidden query 3f9a1c2b" before any tool sees them, and the numbers stay the same.

## How we use it

Only to provide the feature you asked for: when your AI assistant calls a Site Insights tool, we read the matching data from Google and return it to that assistant, at your request. Every request checks that the site belongs to your account and is switched on.

Our use of data from Google follows the Google API Services User Data Policy, including its Limited Use requirements. We do not sell it, we do not use it for advertising, and we do not use it to develop, improve or train AI or machine learning models.

## What we store

- Your name, email address and Google account id.
- The Google tokens for each Google account you link, and your Bing tokens if you connect Bing, encrypted with AES 256 and never sent to any AI assistant.
- Your list of GA4 properties and Search Console sites, which linked Google account can see each one, how they are paired, which are switched on and any labels. If you connect Bing, your Bing site list.
- Site notes you write on your account page (up to 500 characters each, with an optional date). We return your most recent notes to your AI assistant with answers about that site, marked as your own words. They are kept until you delete them, and they are deleted with the site or your account.
- Brand terms you set per site (up to 10), used to split brand and non-brand searches.
- Per app access settings from Connected apps: which sites each AI app may see and whether search queries are hidden from it. Also which AI apps have connected, when they first and last called a tool, and how many calls they made.
- Weekly email and drop alert settings: on or off, when the last one was sent, and for drop alerts which site was alerted and when. The emails are built live; no analytics numbers are stored for them.
- Feedback and feature requests you send with the `feature_request` tool: your words, which AI app sent them and when. They are also emailed to our team. This is the only tool that writes anything, and it writes only to Site Insights' own database.
- On the Agency plan, report branding: your agency name and the address of your logo image.
- Your plan, billing status, trial end date, and where an upgrade came from (for example the plans page, the account page or a daily limit message).
- A count of tool calls per day and per tool for plan limits, and failed calls with a short error reason (no tokens and no Google data).
- Analytics, Search Console and Bing numbers only in a short cache: 30 minutes for Google and Bing reads, 60 minutes for PageSpeed Insights results. After that a cached copy is never used again and is deleted within about 10 minutes.

Client reports are not stored. The report page you open from the account page or from a `client_report` answer is built live when you open it, and you can save it as a PDF or an image. Nothing about the report is stored, and there are no share links.

## What we never receive

- Your conversations. Your AI assistant sends us a tool call (for example: top queries for a site and a date range) and we send back the data. Your prompts and the answers you read stay with the assistant you use.
- Your card number. Payments are handled on Stripe's own checkout page.

## Tokens given to AI assistants

They last one hour, work only for Site Insights and are rotated. Our logs record error types and short error reasons only, never tokens.

## Who processes data for us

Vercel (hosting), Supabase (database), Stripe (payments), Resend (account emails), Google (the source of the data you ask about) and Microsoft (Bing Webmaster Tools data, if you connect Bing). The full policy also lists the product analytics used on the account page.

## Deleting your data

- **Removing a linked Google account** on your account page revokes our access to that account at Google and deletes its tokens and sites.
- **Disconnect Bing** deletes the Bing tokens and the Bing site list we hold.
- **Disconnect** on your account page revokes our access at Google for every linked account, deletes the stored Google tokens and ends every AI assistant connection.
- **Delete all my data** does the same, cancels any paid plan and deletes every record we hold about you, straight away, including Bing tokens, site notes, brand terms, per app settings, email settings, feedback and report branding. Two things are kept, without your id or email address: an anonymous count of deletions (plan and account age), and a keyed hash of your email address so the free Pro trial can be claimed only once.
- You can also remove Site Insights in your Google account under third party access. The next call then fails, and we clear the stored tokens.
- Or email support@kkvlabs.com.

[Back to README](../README.md)
