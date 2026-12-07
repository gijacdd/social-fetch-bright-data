# Social Fetch vs Bright Data: which is cheaper for posts and comments, what does snapshot polling cost your code, and do you need the $499 plan? (Plans and price table inside)

Social Fetch bills per request. $14 buys 1,000 credits that don't expire, a page of 12 Instagram posts costs one credit, and the JSON comes back in the same HTTP response, about 3.2 seconds on average. Bright Data bills per record: $1.50 per 1,000 pay as you go, $1.30 per 1,000 past the $499 monthly Scale plan, with every post, comment and profile counting as one record.

For feeds, comment threads and search results, the request-based bill is usually far smaller. For a single profile lookup at low volume, the record-based bill is smaller. The rest of this piece is the arithmetic behind those two sentences, what each response model does to your code, and the volume at which Bright Data's enterprise tier stops being overkill.

> **Quick pick:** if you're putting social profiles, posts or comments into an app or an AI agent, start with the $14 pack. 1,000 credits, no expiry, and the first 100 are free without a card. 👉 [Get the Social Fetch Starter pack and check the per-route credit costs](https://socialfetch.dev/r/cash20)

Prices below are public list prices checked in late 2026.

## Per request or per record: run the numbers on your own workload

Bright Data's Web Scraper API charges for every record a scraper returns. A profile is a record. So is each post in a feed, and each comment in a thread. Social Fetch charges for the call: a profile lookup is 1 credit, a page of Instagram posts is 1 credit whether it holds 12 items or 6, a page of Instagram or Reddit comments is 3 credits, and a LinkedIn profile is 5 credits per URL.

Which model is cheaper depends on how many items come back per call, and the gap is large enough to calculate per endpoint.

At the $14 pack, one Social Fetch credit costs **$0.014**. At Bright Data's **$1.50 per 1,000 records**, one record costs $0.0015. One credit therefore buys about 9.3 Bright Data records, so a request has to return 10 or more items to win at entry pricing. A 12-post page clears that bar. A single profile lookup does not: $0.014 against $0.0015, roughly nine times more for the same one row of data.

The widely repeated claim that per-request pricing beats per-record pricing holds only for list endpoints, and that distinction is where most of the money sits.

Two more data points change the picture:

- **Comment pages.** At 3 credits, a comment page costs $0.042 on the Starter pack, the same money as 28 Bright Data records. A page returning 12 comments costs $0.042 as a request and $0.018 as records, so Bright Data is cheaper until the page gets past about 28 comments.
- **The annual Scale plan.** $2,430 for 1.8M credits works out to **$0.00135 per credit**, under Bright Data's $0.0015 pay-as-you-go rate and roughly level with its $1.30 Scale rate. The break-even point drops to about one record, so profile lookups become a wash on price and the decision moves entirely to integration.

The 1,000-post comparison that gets quoted most often is worth redoing with both prices. Pulling 1,000 Instagram posts takes about 84 requests at 12 per page: **about $1.18** on the $14 pack, about $0.11 on the annual Scale rate, against $1.50 on Bright Data pay as you go. The $0.11 figure is real, but it assumes $2,430 prepaid. If you're starting out, $1.18 against $1.50 is the honest version.

One floor matters more than the unit prices. Bright Data's $1.30 rate requires $499 a month, or $5,988 a year, of committed spend, and 384,000 records included. Below a few hundred thousand records a month that tier never enters the conversation.

| Workload | Social Fetch, $14 pack | Social Fetch, annual Scale ($0.00135) | Bright Data PAYG ($1.50/1,000) |
| --- | --- | --- | --- |
| 1 profile lookup | $0.014 | $0.00135 | $0.0015 |
| 1,000 Instagram posts (~84 requests) | ~$1.18 | ~$0.11 | $1.50 |
| Comment page, 12 replies | $0.042 (3 credits) | ~$0.004 | $0.018 |

## Every Social Fetch plan, and which one fits

| Plan | Credits | Effective per 1,000 | Billing and expiry | Buy |
| --- | --- | --- | --- | --- |
| Free | 100 | — | One-time on signup, no card | [Claim the 100 free credits](https://socialfetch.dev/r/cash20) |
| Starter (one-time pack) | 1,000 | $14.00 | Pay once, credits never expire | [Buy the $14 Starter pack](https://socialfetch.dev/r/cash20) |
| Growth (one-time pack) | 25,000 | $1.88 | Pay once, credits never expire | [Buy the $47 Growth pack](https://socialfetch.dev/r/cash20) |
| Scale (one-time pack) | 230,000 | $1.64 | Pay once, credits never expire | [Buy the $379 Scale pack](https://socialfetch.dev/r/cash20) |
| Monthly subscription | 18,000 / month | $1.61 | $29/month, resets each cycle | [Start the $29 monthly plan](https://socialfetch.dev/r/cash20) |
| Annual Scale | 1,800,000 | ~$1.35 | $2,430/year | [Take the annual Scale plan](https://socialfetch.dev/r/cash20) |

One detail in that table catches people out. The **$29 monthly plan at $1.61 per 1,000 is cheaper per credit than the $47 Growth pack at $1.88**, but subscription credits reset every billing cycle and don't roll over, while every pay-as-you-go pack keeps its balance indefinitely. Burn 18,000 credits a month and the subscription wins. Burn 4,000 and the $47 pack covers six months for less than six months of subscription.

### Three routes that cost more than one credit

| Route | Credits per call | Cost at $14 pack | Cost at $0.00135 |
| --- | --- | --- | --- |
| Instagram or Reddit comment page | 3 | $0.042 | ~$0.004 |
| LinkedIn profile | 5 | $0.070 | ~$0.007 |
| Meta Ad Library search | 3 | $0.042 | ~$0.004 |

Most lookups are one credit, which is why the headline rate holds for feeds and search. Budget the heavier routes separately if your product leans on comment threads or LinkedIn. Social Fetch also names LinkedIn as the slowest platform in its own coverage table, which matters when a user is waiting on the response.

## 3.2 seconds in one response vs a snapshot you have to poll

Social Fetch returns the payload in the HTTP response you sent: one key, one `{ data, meta }` envelope, average latency around 3.2 seconds across the vendor's trailing 90 days. There's no job to start and no dataset to download.

Bright Data's synchronous `/datasets/v3/scrape` returns records directly when the collection finishes inside one minute. Past that minute it hands back a `snapshot_id`, and your code polls `/datasets/v3/progress/{snapshot_id}` until the snapshot is ready, then downloads it. Production code has to handle both branches: the fast return and the async one, plus the polling loop, the backoff and a place to put the finished dataset.

For nightly batch work that's a reasonable design. AIMultiple's October 2026 benchmark measured Bright Data at **98.9% success across 6,500 pages at about 58 seconds per page**, which is exactly the profile of a system built for volume rather than for a user staring at a creator card.

The difference matters most for agents. A tool call that returns JSON in one response is one tool result the model can use in the same turn. A snapshot workflow needs state held somewhere between calls, a retry policy and a retrieval step. You can build it, and plenty of teams have, but it's work that has nothing to do with social data.

## 26 platforms and one envelope vs about ten named social scrapers

Social Fetch documents more than 270 operations across **26 platforms**: TikTok, Instagram, YouTube, X, LinkedIn, Facebook, Reddit, Threads, Pinterest, Bluesky, Telegram, Snapchat, Truth Social, Twitch, Rumble, Hacker News, GitHub, Spotify, Apple Music, Linktree, Amazon, Google ad data, plus a web extraction route. One API key and one response envelope cover all of them, and there's a hosted MCP server for agent frameworks.

Bright Data's social scraper catalogue names around ten platforms, each with its own dataset ID, input structure and output fields (a third-party count puts it at 68 endpoints). Cross-platform work there means one integration per platform.

Field consistency is the part that saves real time. Social Fetch normalizes what it can: profiles on TikTok, Instagram and X all return `profile.handle`, `profile.bio` and `metrics.followers`, so switching platform means changing a URL rather than writing a parser. It stops short of identical, and the vendor says so: YouTube channels return `metrics.subscribers` instead of `followers`, and X returns `tweets` where TikTok returns `posts`. There's also no pre-computed engagement rate or reach estimate, so you compute those from raw counts yourself.

Two limits worth knowing before you commit: 26 platforms is not every platform, so check the capability matrix for your specific route, and there is **no contractual SLA**. Teams that need a signed uptime agreement in a procurement file are in Bright Data's territory, not this one.

## What gets billed when a lookup fails or returns nothing

Social Fetch charges for a completed lookup, and that includes `not_found` and `private` responses: the call ran and the answer is that there's nothing there. Infrastructure failures (`lookup_failed`, 502 and 503) and parameter validation errors aren't charged. Every response carries `meta.creditsCharged` and `meta.requestId`, which is what you want when a bill needs explaining three weeks later.

Bright Data's documentation states that records which fail because the input was incorrect are still billed.

Free entry differs too. Social Fetch gives **100 credits on signup without a card**, enough to hit each route you care about a few times and see the real payload. Bright Data gives 5,000 records a month, a much larger budget for a serious batch test.

👉 [Start with the 100 free credits and price your own routes](https://socialfetch.dev/r/cash20)

## When Bright Data is the better buy

Four situations where the record-based bill is the right bill:

- **You already run Bright Data's proxy or browser infrastructure** for non-social scraping. Adding a social scraper to an existing account costs less than adding a vendor.
- **The data has to land in your warehouse.** Scheduled delivery to S3, Snowflake or GCS in JSON, NDJSON or CSV is a product feature there, not a cron job you write.
- **You're scraping social and the open web together.** E-commerce, ads and SERP work alongside Instagram is where a proxy network earns its fee.
- **Procurement needs a contract.** Enterprise terms, security review and an SLA are things Bright Data sells and Social Fetch currently doesn't.

None of that is a knock on either product. It's a description of two different jobs.

## Which one to pick

Match the workload, not the brand:

- **Posts, comments, search results, transcripts, into an app or an agent** → Social Fetch. The $14 pack covers evaluation, and list endpoints are where per-request billing wins by a wide margin.
- **A few hundred profile lookups a month, nothing else** → Bright Data's pay-as-you-go rate is cheaper per lookup, and its 5,000 free records a month may cover you entirely at that volume.
- **Scheduled datasets into S3, Snowflake or GCS, plus an SLA** → Bright Data's $499 Scale plan. Budget $5,988 a year before the $1.30 rate applies.
- **Both** → keep Bright Data for the warehouse pipeline and put the user-facing lookups on a sync API.

Two things to confirm before you pay for anything. Check the capability matrix for the exact route you need and its credit price, since comments at 3 credits and LinkedIn at 5 change the arithmetic. Then decide pack or subscription on whether you'll genuinely burn 18,000 credits a month, because subscription credits reset and pack credits don't.

👉 [Open the Social Fetch pricing page and start with the $14 pack](https://socialfetch.dev/r/cash20)
