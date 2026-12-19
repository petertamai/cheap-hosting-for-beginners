# Host your vibe-coded app from about $6 a month

You built a website or an app with ChatGPT, Claude, Lovable or Bolt. Now it needs a home on the internet:
a computer that is always on, so your app works even when your laptop is closed. That is called **hosting**.

This page compares 5 cheap places to put it, with **every limit and hidden cost** we found, so you do not have to
research it yourself. Then a beginner guide, one step at a time.

Made for the video "Where do you host your vibe-coded apps without going bankrupt?"

- Every number below was read on the company's own page on **19 December 2026**. Links are at the bottom of each section.
- Prices are **without VAT/sales tax**. Hetzner and netcup charge in euros, converted at the European Central Bank rate of
  18 December 2026 (€1 = $1.0704). Prices and stock change: open the link before you buy.
- Not sponsored. No affiliate links.

---

## The 30-second answer

| If you... | Pick | You pay about |
|---|---|---|
| want the most for the least and can follow a 20-minute guide | **Hetzner** + free Coolify dashboard | **$6.41/month**, cancel any time |
| want more disk and do not mind a 12-month contract | **netcup** + free Coolify dashboard | **$7.43/month** (12 months) |
| have a Next.js app with little traffic and want no server at all | **Cloudflare Workers** | **$0**, then **$5/month** |
| want to connect GitHub and press deploy, database included | **Railway** | **$5/month** + use above $5 |
| want a managed app + database for under $8 | **Fly.io** | **$6.19 to $7.69/month** |

**Hetzner and netcup** give you a whole server: one box runs your app, its database and many more apps at once.
**Cloudflare, Railway and Fly.io** run your app for you: less to learn, but you pay per app and per database.

---

## Comparison 1: money

| | Hetzner CX23 | netcup VPS 500 | Cloudflare Workers | Railway Hobby | Fly.io |
|---|---|---|---|---|---|
| **What you get** | your own server: 2 CPU, 4 GB memory, 40 GB disk | your own server: 2 CPU, 4 GB memory, 64 GB disk | serverless: your code runs on Cloudflare's network | a platform: push code, it runs | a platform: small virtual machines |
| **Cheapest real setup, app + database** | **$6.41** (database runs on the same server) | **$7.43** on 12 months, $6.32 on 24, $8.55 month to month | **$0** free, **$5** paid (SQLite database D1 included) | **$5** includes $5 of use; small app + Postgres usually $5 to $10 (our estimate) | app 256 MB $2.19 + database $4 = **$6.19**; app 512 MB = **$7.69**. Fly's own example: $9.39 |
| **How many apps for that price** | as many as fit in 4 GB | as many as fit in 4 GB | each app billed by requests | each app and database billed by use | each app and database billed separately |
| **Contract** | none, paid by the hour, delete any time | **12 months** (or 1 / 24), paid up front for the term, renews unless cancelled 31 days before the end | none | none, monthly | none, pay as you go |
| **Traffic included** | 20 TB (EU), then €1 per TB | flat rate, no extra fee; speed drops to 200 Mbit/s if you average over 2 TB a day | no bandwidth charges at all | $0.05 per GB out | $0.02 per GB (US/EU), $0.04 (Asia), $0.12 (Africa, India) |
| **Backups** | +20% of server price ($1.28) for 7 daily backups | +$1.86/month for 7 daily backups; snapshots free | not needed for code; D1 has its own | **off by default**, cost the same as disk | $4 database keeps 1 daily backup for 1 day |
| **Spending cap** | not needed: fixed monthly cap | not needed: fixed price | optional, Workers only, "not an exact maximum bill" | **yes, real hard cap** (min $10), you must set it | **no cap**, email alerts only |
| **Can the bill surprise you?** | no | no | only on Paid, if traffic explodes | yes, if you never set the cap | yes |

## Comparison 2: limits

| | Hetzner | netcup | Cloudflare Workers | Railway | Fly.io |
|---|---|---|---|---|---|
| **Does it sleep?** | never | never | no server to sleep | Free plan: after 5 to 10 min idle (first visit may fail). Hobby: no | app stops when idle and wakes in about 2 s; the $4 database pauses and wakes in 15 to 25 s |
| **Database** | any (Postgres, MySQL...) on your server | any on your server | D1 = SQLite, max 10 GB per database. Postgres only if hosted elsewhere | Postgres one click | Managed Postgres $4 (5 GB) or $38 |
| **Asia (Singapore)** | yes, but much pricier (cheap CX plans are EU only) | yes, +$6.89/month | runs worldwide automatically | yes, 4 regions incl. Singapore | yes, about 27% pricier |
| **Who fixes the server** | **you** (unmanaged) | **you** (unmanaged), support cannot log in | Cloudflare | Railway | Fly |
| **Support** | cannot fix your server for you | email Mon to Fri, cannot log into your server | - | community only on Hobby | community; paid support from $29/month |
| **Sign-up checks** | may ask for ID or a prepayment; no VPN | ID check (ID + face photo) or prepayment on first order | - | card for Hobby | card needed for the $5 allowance |
| **Sending email from the server** | ports 25 and 465 blocked; ask after 1 month and a paid invoice | blocked by a default firewall rule you can remove | - | - | - |
| **Biggest catch** | cheapest plans often **sold out** | **locked in** for the contract term | free plan gives 10 ms CPU per request; a Next.js page often needs 10 to 20 ms, so plan on the $5 plan | billed by use, so a busy app costs more than $5 | database bills all month, even when paused |

---

## Each host in plain words

### 1. Hetzner: the most for the least
**$6.41/month** (€5.99) for 2 CPU, 4 GB memory, 40 GB disk, 20 TB traffic. Paid by the hour, never more than the monthly price.

Watch out for:
- **Stock.** The cheap plans run on older hardware, so "the number of available servers is limited". On 19 December 2026
  every cloud plan on the website said "not available". If you see that, try again later or take netcup.
- **A switched-off server is still billed.** Billing stops only when you delete it.
- **Cheap plans are EU only** (Germany, Finland). In the US the cheapest server is about $19.26.
- **You are the admin:** updates and security are yours. Coolify does most of it for you (see [SETUP.md](SETUP.md)).
- New accounts may be asked for an ID or a prepayment. Do not sign up through a VPN.

Sources: [pricing](https://www.hetzner.com/cloud/cost-optimized/), [billing FAQ](https://docs.hetzner.com/cloud/billing/faq/),
[locations](https://docs.hetzner.com/cloud/general/locations/), [server FAQ](https://docs.hetzner.com/cloud/servers/faq/),
[account checks](https://docs.hetzner.com/general/security-and-identify/fraud-prevention-faq/)

### 2. netcup: more disk for the money
**$7.43/month** on a 12-month plan for 2 CPU, 4 GB memory, 64 GB disk ($6.32 on 24 months, $8.55 month to month). No setup fee.
Even smaller: VPS Lite 1 (2 CPU, 4 GB, 80 GB) $5.27/month on 6 months, nano (2 GB) $3.32, pico (1 GB) $1.99.

Watch out for:
- **You pay the whole term up front** and cannot cancel early. Cancel at least 31 days before the end or it renews.
- netcup shows prices **with 19% German VAT**: the website number looks higher than ours.
- Traffic is a flat rate, but speed drops to 200 Mbit/s if you average more than 2 TB a day (Lite plans: 100 Mbit/s).
- Support cannot log into your server to fix it. Backups are an extra $1.86/month.
- Picking a location costs extra: +$0.94/month in Europe, **+$6.89/month for Singapore**.

Sources: [VPS](https://www.netcup.com/en/server/vps), [VPS Lite](https://www.netcup.com/en/server/vps-lite),
[terms](https://www.netcup.com/en/terms-and-conditions), [ID check](https://www.netcup.com/en/helpcenter/documentation/general/identity-verification)

### 3. Cloudflare Workers: free to start, no bandwidth bill
**$0** on the free plan (100,000 requests a day), **$5/month** paid (10 million requests a month). No bandwidth charges ever.
Next.js runs on it through OpenNext (Next.js 15 and 16).

Watch out for:
- **The free plan allows 10 ms of CPU per request.** Cloudflare's own docs say a server-rendered page often takes 10 to 20 ms.
  Over the limit, requests fail. Count on the $5 plan for a real Next.js app.
- **No Postgres.** You get D1 (SQLite, up to 10 GB per database), or connect a Postgres hosted somewhere else (Hyperdrive).
- It is not a normal computer: no programs running in the background, files are temporary, some npm packages do not work.
- Your app must fit in 64 MB. Your domain must use Cloudflare's nameservers.
- The spending limit is optional and covers Workers only.

Sources: [pricing](https://developers.cloudflare.com/workers/platform/pricing/), [limits](https://developers.cloudflare.com/workers/platform/limits/),
[Next.js / OpenNext](https://opennext.js.org/cloudflare), [D1 limits](https://developers.cloudflare.com/d1/platform/limits/),
[spending limit](https://developers.cloudflare.com/workers/platform/spend-management/)

### 4. Railway: connect GitHub, press deploy
**Hobby $5/month**, which includes $5 of use. Above that you pay only the extra (use $7, pay $7).
Free plan: $5 of use a month, no card, but apps sleep after 5 to 10 minutes. New accounts get a 30-day trial with $5.

Watch out for:
- **Billed by use:** memory $10 per GB a month, CPU $20 per vCPU a month, disk $0.15 per GB, traffic $0.05 per GB.
  A small app + Postgres is usually $5 to $10. A busy one costs more.
- **Set the spending cap** (minimum $10). It really stops the bill, but only if you set it.
- **Database backups are off by default.** Turn them on.
- Hobby: 2 custom domains per service, 5 GB disk, community support only.

Sources: [pricing](https://railway.com/pricing), [plans](https://docs.railway.com/pricing/plans),
[free plan](https://docs.railway.com/pricing/free-plan), [spending cap](https://docs.railway.com/pricing/cost-control)

### 5. Fly.io: managed app + database under $8
Smallest app $2.19 + starter database $4 = **$6.19/month** (512 MB app: $7.69). The app stops when nobody visits.

Watch out for:
- **The database bills all month,** "including the time it's paused". Only the app's CPU stops billing when it sleeps;
  its disk and a fixed IPv4 address ($2/month) keep billing.
- **Free allowance trap:** with a card you get $5 of use a month. Go over it and the **whole month** is billed, not just the extra.
- **No spending cap**, only email alerts.
- The $4 database keeps 1 backup for 1 day and wakes in 15 to 25 seconds after a pause. Singapore costs about 27% more.

Sources: [pricing](https://fly.io/pricing/), [pricing docs](https://docs.fly.io/about/pricing),
[free plan](https://docs.fly.io/about/free-plan), [database plan](https://docs.fly.io/postgres/developer-plan)

---

## Why not the famous ones?

These are the logos crossed out in the video. They are good products, but some are app builders, not just hosting:

| Name | Price | What that price buys | Free plan catch |
|---|---|---|---|
| **Vercel** Pro | **$20/month** per person | hosting, $20 of use included, more billed on demand | free Hobby plan is for "personal or non-commercial use" only |
| **Lovable** Pro | **$25/month** ($250/year) | AI app builder, 100 credits; hosting included, big apps use credits | 5 credits a day, no custom domain |
| **Bolt.new** Pro | **$25/month** ($18/month yearly) | AI app builder, 10M tokens a month, hosting and custom domain included | 1M tokens a month, Bolt branding |
| **Replit** Core | **$20/month** ($18/month yearly) | AI app builder; publishing is paid from your credits (always-on from $15/month) | |
| **Webflow** Basic | **$25/month** ($15/month yearly) | website builder, one site | webflow.io address, 2 pages |
| **Squarespace** | monthly plan, price shown in your local currency | website builder | 14-day trial, no free plan |

Also checked: **Netlify** (free plan pauses all sites when its credits run out; Pro $20/month),
**Render** (free app sleeps after 15 minutes, free database deleted after 30 days; paid app $7 + database $6 = $13/month),
**Wix** (custom domain needs a paid plan).

Sources: [Vercel](https://vercel.com/pricing), [Vercel terms](https://vercel.com/legal/terms), [Lovable](https://lovable.dev/pricing),
[Bolt](https://bolt.new/pricing), [Replit](https://replit.com/pricing), [Webflow](https://webflow.com/pricing),
[Squarespace](https://www.squarespace.com/pricing), [Netlify](https://www.netlify.com/pricing/), [Render](https://render.com/pricing), [Wix](https://www.wix.com/plans)

---

## The free dashboard that makes a server feel like Vercel

On Hetzner or netcup you install **Coolify** (free forever, open source). It gives you deploy from GitHub, free HTTPS,
one-click databases and one-click apps, all in your browser. Needs at least 2 CPU and 2 GB memory, so the servers above are fine.

Warning from Coolify's own docs: **the first person who opens the sign-up page becomes the admin.** Create your account right after installing.

Alternative: **Dokploy** (also free, open source, needs 2 GB memory).

Sources: [Coolify pricing](https://coolify.io/pricing/), [Coolify install](https://coolify.io/docs/get-started/installation),
[Dokploy](https://docs.dokploy.com/docs/core/installation)

## What else one $6 server can run

| You want | What to install (one click in Coolify) | Replaces |
|---|---|---|
| The app or website you built with AI | your own code (Next.js, React, anything) | paying $20+ a month per app |
| Automations that work while you sleep | n8n | Zapier-style subscriptions |
| Your own photo backup | Immich | cloud photo storage |
| Your own file cloud | Nextcloud | cloud drives |
| A password manager | Vaultwarden | paid password managers |
| A check that tells you when your site is down | Uptime Kuma | paid monitoring |

## Hidden costs checklist (read before you pay)

- [ ] **Backups:** are they on, and what do they cost?
- [ ] **Database:** is it on the same server (free) or a separate monthly bill?
- [ ] **Contract:** can you cancel any time, or are you paying 12 months up front?
- [ ] **Spending cap:** does the host have one, and did you set it?
- [ ] **Where your visitors are:** Asia and the US often cost more than Europe.
- [ ] **Your own address** (like `myapp.com`): a small yearly fee at any domain shop.

## Start here

- **[SETUP.md](SETUP.md)**: the beginner guide. Hetzner server + Coolify in about 20 minutes, then your app,
  a database and one-click apps.
- **[ASK-AI.md](ASK-AI.md)**: stuck? Paste this prompt into ChatGPT or Claude and it walks you through every step.

## Licence

MIT
