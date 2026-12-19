# Put your app online from $7 a month

You built a website or an app (maybe with ChatGPT, Claude or Lovable). Now it needs a home on the internet:
a computer that is always on, so your app works even when your laptop is closed. That is called **hosting**.

This page shows 5 cheap places to put it and a beginner guide, one step at a time. No experience needed.

Made for the video "Under seven dollars a month for your own computer online".

Prices checked on 19 December 2026 on each company's own pricing page. Prices change, so check the link before you buy.
Hetzner and netcup charge in euros. Dollar prices here are converted at the European Central Bank rate of 18 December 2026 (€1 = $1.0704), without VAT.

## What you can run on a $7 server

One small server can run all of these at the same time:

| You want | What to install | Replaces |
|---|---|---|
| The app or website you built with AI | your own code (Next.js, React, anything) | paying $20 a month per app platform |
| A website or blog | WordPress or Ghost | website builders |
| Automations that work while you sleep | n8n | Zapier-style subscriptions |
| Your own photo backup | Immich | cloud photo storage |
| Your own file cloud | Nextcloud | cloud drives |
| A password manager | Vaultwarden | paid password managers |
| A check that tells you when your site is down | Uptime Kuma | paid monitoring |
| Your own private AI chat | Open WebUI | a chat window you do not control |

All of these are **one click** in Coolify, the free dashboard we install in the guide.

## The 5 cheapest places

| # | Where | Cheapest useful plan | Pick it if |
|---|---|---|---|
| 1 | [Hetzner](https://www.hetzner.com/cloud/cost-optimized/) | 2 CPU, 4 GB memory, 40 GB disk: **$6.41/month** | you want the most for the least, and can cancel any time (paid by the hour) |
| 2 | [netcup](https://www.netcup.com/en/server/vps) | 2 CPU, 4 GB memory, 64 GB disk: **$7.43/month** on a yearly plan ($8.55 month to month) | you want more disk space for the money |
| 3 | [Cloudflare Workers](https://developers.cloudflare.com/workers/platform/pricing/) | **free** to start, **$5/month** when you grow | your app is a Next.js app and you want no server at all |
| 4 | [Railway](https://railway.com/pricing) | **$5/month** (includes $5 of use) | you want to connect your code and press deploy, database included |
| 5 | [Fly.io](https://docs.fly.io/about/pricing) | small app $3.69 + database $4 = **$7.69/month** | you want a managed app and database for under $8 |

For comparison: Vercel, the most popular home for Next.js apps, is **$20/month** per person on the Pro plan, and its
free plan is for "personal or non-commercial use" only ([terms](https://vercel.com/legal/terms)).

**Hetzner and netcup** give you a whole server: you can run everything in the table above on it.
**Cloudflare, Railway and Fly.io** run your app for you: less to learn, but you pay per app and per database.

## Start here

- **[SETUP.md](SETUP.md)**: the beginner guide. Hetzner server + Coolify in about 20 minutes, then your app,
  a database and one-click apps.
- **[ASK-AI.md](ASK-AI.md)**: stuck? Paste this prompt into ChatGPT or Claude and it walks you through every step.

## Good to know

- **Where your visitors are matters.** Hetzner's cheapest servers are in Germany and Finland. They also have
  Singapore and the US, but those cost more and include less traffic.
- **A server is yours to look after.** Turn on backups in your provider's panel and update Coolify when it asks.
- **Your own address** (like `myapp.com`) is a small yearly fee at any domain shop. Coolify adds the
  free padlock (HTTPS) for you.

## Sources

| What | Page |
|---|---|
| Hetzner prices | https://www.hetzner.com/cloud/cost-optimized/ , https://www.hetzner.com/cloud/regular-performance/ |
| netcup prices | https://www.netcup.com/en/server/vps , https://www.netcup.com/en/server/vps-lite |
| Cloudflare Workers prices | https://developers.cloudflare.com/workers/platform/pricing/ |
| Next.js on Cloudflare | https://opennext.js.org/cloudflare |
| Railway prices | https://railway.com/pricing |
| Fly.io prices | https://docs.fly.io/about/pricing |
| Vercel prices and terms | https://vercel.com/pricing , https://vercel.com/legal/terms |
| Coolify | https://coolify.io/docs/get-started/installation , https://coolify.io/docs/services/all |
| Dokploy | https://docs.dokploy.com/docs/core/installation |

Not sponsored. No affiliate links.

## Licence

MIT
