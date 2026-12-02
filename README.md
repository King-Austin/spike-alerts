# Spike Alerts

A web app that alerts you in your browser when a Solana token you watch spikes, crashes, or loses liquidity, using CoinGecko onchain data.

Built for the Superteam Earn x CoinGecko "Long Tail" hackathon, Consumer Apps track.

## What it does

- Add a Solana token by address or symbol to your watchlist, max 10, no login, no wallet.
- It checks CoinGecko every 60 seconds while the page is open, and every 5 minutes in the background.
- It alerts you when:
  - Volume spikes 3x or more vs the 24h hourly average
  - Price moves up or down 20% or more in 1 hour
  - Liquidity drops 30% or more in 1 hour, or below $5,000

Alerts show in the feed, with sound and a browser notification if you allow it. One alert per token per type per hour, so no spam.

## Status

- Locked 2 Dec 2026 as Project 2, Consumer Apps. Project 1 is Long Tail Radar, Analytics track: https://github.com/King-Austin/long-tail-radar
- Build starts 11 Dec 2026, after Radar is frozen on 10 Dec. Do not start earlier.
- Submission deadline: 15 Dec 2026, 23:59 UTC. Results: 22 Dec 2026.

## Setup

```bash
npm install
npx prisma generate
npx prisma db push
cp .env.example .env.local
npm run dev
```

Env vars, in `.env.local` only, never committed:

```
COINGECKO_API_KEY=
DATABASE_URL=
NEXT_PUBLIC_APP_URL=
```

The CoinGecko key is the same Analyst key as Radar, claimed 2 Dec 2026, until 31 Dec 2026. Ask King for it from his inbox. Never commit it.

## How to build it

Read `CLAUDE.md` first. It has the full handoff: product logic, shared code from Radar, endpoints, data model, file structure, and the step-by-step build sequence for 11 to 15 Dec.

## Tech

Next.js 14 App Router, TypeScript, Tailwind CSS, Postgres + Prisma, Vercel. Server-side CoinGecko calls only.

Data by CoinGecko. Research tool, not financial advice.
