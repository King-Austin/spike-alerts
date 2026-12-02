# CLAUDE.md — Spike Alerts

Read this file first before you write any code in this repo. It is the handoff from Muse (the agent that planned this project) to the next agent, for example Claude, who will build it to completion.

## 1. Project in one paragraph

Spike Alerts is a web app that alerts you in your browser when a Solana token you watch spikes, crashes, or loses liquidity, using CoinGecko onchain data. It is King's second entry for the Superteam Earn x CoinGecko "Long Tail" hackathon, Consumer Apps track. It is NOT a Telegram bot. King asked for a web app instead of Telegram on 2 Dec 2026, and the scope was rescoped the same day. No Telegram, no BotFather, no bot token. A judge must be able to open the live link, add a token, and see a live alert feed in under a minute, with no login and no wallet.

- Owner: King, Nworah Ebuka Augustus, Ebuka Nworah, nworahebuka.a@gmail.com, GitHub @King-Austin, X @Kingaustin360, Superteam profile https://superteam.fun/talent/king-austin/
- Repo: https://github.com/King-Austin/spike-alerts, public, branch `main`
- Sister project (Project 1, build it first): Long Tail Radar, Analytics track, https://github.com/King-Austin/long-tail-radar. Do not mix the two repos. Do not start this repo until Radar is deployed and frozen on 10 Dec.
- Stack: Next.js 14 App Router, TypeScript, Tailwind CSS, Postgres + Prisma, Vercel. Backend logic in Next.js Route Handlers, server-side CoinGecko calls only.

## 2. Hackathon facts, verified

- Build window: 1 to 15 Dec 2026.
- Submission deadline: 15 Dec 2026, 23:59 UTC, that is 16 Dec, 00:59 WAT.
- Results: 22 Dec 2026.
- Consumer Apps track: apps, wallets, widgets and payment flows for everyday users. Prize pool $27,310 in USDC and API plans, 5 winners in Consumer Apps.
- Total hackathon: $25,000 USDC plus API plans valued at $84,240, 20 winners, 4 tracks (Analytics, AI Agents, Trading, Consumer Apps), each track $27,310.
- Submission requires: public GitHub repo, demo video max 3 minutes, live URL, project name, role of CoinGecko API, how the project uses Solana, team names on X.
- API key: same free CoinGecko Analyst plan as Radar, until 31 Dec 2026, normally $129/month. Claim cutoff 12 Dec 2026. Already claimed 2 Dec, key arrived by email 2 Dec 17:56 WAT from Brian Lee, brian.lee@coingecko.com. Analyst plan, REST and WebSocket included, webhooks NOT included. Do not ask for a new key. Use the same key as Radar, server-side only.

## 3. Status as of 2 Dec 2026

Done:
- Project locked 2 Dec as Project 2, Consumer Apps, as a web app, not Telegram.
- MVP scope written and saved in Muse's workspace. Ask King for `spike-alerts-bot-mvp-scope.md` if you need the full scope.
- Radar is Project 1. Its scaffold is already in https://github.com/King-Austin/long-tail-radar, with a CLAUDE.md handoff there too. Copy the shared code from Radar, do not rebuild it.
- CoinGecko API key tested 2 Dec: ping, trending pools, new pools, top pools, token price, token detail, and search pools on Solana all returned 200. The key works. The key value is NOT in this repo, NOT in any doc, and must never be committed, pasted in chat, or logged. King copies it himself from his inbox into an env var.
- This repo was created empty on 2 Dec by King. This CLAUDE.md is the first file in it.

Not done, this is your job:
- No scaffold yet, no code yet, no live deployment, no demo video, no submission.
- Build starts 11 Dec, after Radar freeze on 10 Dec. Do not start earlier.

King's other deadlines, do not ignore them:
- micro1 Sr. Full-Stack AI interview, desktop only, expires about 01:46 WAT Fri 4 Dec 2026.
- Cybersecurity sprint, daily 09:00 to 12:00 WAT Mon to Sat, 2 Dec 2026 to 9 Feb 2027. Build in afternoons and evenings.

## 4. Rules, do not break them

- Never commit the CoinGecko API key, a database password, or any `.env` file. Use `.env.example` with placeholders only. Server-side CoinGecko calls only, header `x-cg-pro-api-key`, never from client code.
- No Telegram bot, no Discord bot, no email alerts, no webhooks. The web app is the product.
- No wallet connect, no trading, no buying or selling from the app, no copy trading, no sniping. Those were cut on purpose. Solana only.
- No em dashes in user-facing copy or emails for King. Humanise copy, short plain sentences.
- Show "Data by CoinGecko" on the page. Add the disclaimer "Research tool, not financial advice."
- Do not guess a URL or an email. Use only public links given in this file or in the scope.
- If alerts are not working cleanly by end of 12 Dec, pivot to SafeScore, see section 9. Do not miss 15 Dec trying to fix alerts.

## 5. How it works, the product logic

Three steps, in the browser:
1. Open the live link, add a token by address or symbol, it joins your watchlist.
2. The app checks CoinGecko every 60 seconds while the page is open, and every 5 minutes in the background via Vercel Cron.
3. When one of the three alerts fires, you get a loud in-app alert card, a sound, a browser notification if you allowed it, and an entry in your alert feed.

### Watchlist web page
- Add by Solana mint address, or by symbol search using CoinGecko search/pools.
- List shows symbol, name, price, price change 1h, liquidity, volume 24h, risk label, and change since added.
- Add and remove in one click, no confirmation wall.
- Persist in Postgres with an anonymous device id stored in a cookie, no wallet, no email.
- Limit to 10 tokens in MVP to keep polling fast and demo clean.
- Mobile responsive, must work on a phone browser.

### Three alerts only
- Volume spike: volume in last 1h is 3x or more than the average hourly volume over the last 24h. Same detector as Radar.
- Price move: price up or down 20 percent or more in 1 hour. Show direction and percent.
- Liquidity drop: liquidity falls 30 percent or more in 1 hour, or falls below $5,000. Flag "liquidity is getting thin".
- Cooldown: do not show the same alert for the same token more than once per hour, to avoid spam. Log every alert.
- Each alert card shows token, time, numbers, risk label, and links to Solscan and to the Long Tail Radar token page when live.
- User can turn each alert type on or off in settings.

### Alert feed and browser notifications
- Alert feed: newest first, with time, type, and numbers. Keep last 50 alerts.
- In-app toast and sound when a new alert fires while the page is open, with a Test alert button for the demo.
- Browser notifications: ask once for permission, send a notification via the browser Notification API when the page is open in a tab. If permission is denied, the in-app feed still works. This is the main alert channel, the browser notification is a bonus.
- Test alert button: sends a sample spike alert using live data, so a judge can see the full flow without waiting for a real spike.

### Risk label, shared with Radar
Risk score 0 to 100, higher is safer, from Radar's `lib/risk.ts`. Do not rebuild it, copy it.
- Liquidity 40, volume consistency 30, pool age 15, price stability 15.
- Labels: 70 to 100 = Lower risk, 40 to 69 = Medium risk, 0 to 39 = High risk.
- Show at least one plain reason with every alert, for example "Low liquidity" or "New pool under 1h".

## 6. Shared code with Radar, do not rebuild

Copy these files from https://github.com/King-Austin/long-tail-radar, then adapt the imports. Do not change the risk bands or the spike threshold.
- `lib/coingecko.ts` — server-side Pro client, headers, retry, cache. Already tested 2 Dec, all 7 core endpoints returned 200.
- `lib/risk.ts` — risk score, pure function.
- `lib/spike.ts` — volume spike detector, 1h vs 24h average hourly, 3x threshold.
- Components: RiskBadge, WatchlistButton, price formatting, from Radar where they fit.
- Cache plan, same as Radar: token detail 30 seconds, pools 60 seconds, serve stale cache on 429, show cached time.

## 7. CoinGecko endpoints used

Base for Analyst / Pro: https://pro-api.coingecko.com/api/v3/onchain
Header: `x-cg-pro-api-key`
1. GET /networks/solana/pools/{pool_address} — price, liquidity, volume 1h / 24h for a watched token.
2. GET /networks/solana/tokens/{address} — token detail.
3. GET /networks/solana/tokens/{token_address}/pools — find top pool by liquidity for a token.
4. GET /onchain/search/pools?query={symbol}&network=solana — add by symbol.
5. GET /networks/solana/trending_pools — for top spiking section, nice to have only.

Polling plan:
- Live page polls every 60 seconds while open.
- Background checker runs every 5 minutes via Vercel Cron, to keep the alert feed fresh even if the page is not open.
- Batch token price calls where possible.
- Store a snapshot per token per check, compare to previous snapshot for price and liquidity change.
- If CoinGecko returns 429, skip that check, log it, do not send a false alert.

## 8. File structure to build

- `package.json` — Next.js 14, TypeScript, Tailwind, Prisma 5, Node 18+. Scripts: `dev`, `build` (prisma generate && next build), `start`, `db:generate`, `db:push`.
- `tsconfig.json`, `next.config.js`, `tailwind.config.ts`, `postcss.config.js`
- `.gitignore` — node_modules, .next, .env, .env.local. `.env.example` — COINGECKO_API_KEY, DATABASE_URL, NEXT_PUBLIC_APP_URL, placeholders only.
- `prisma/schema.prisma` — watched_tokens, alert_settings, alerts, token_snapshots, see section 9 below.
- `app/page.tsx` — watchlist, alert feed, add token, settings. One page is the app itself.
- `app/api/watchlist/route.ts` — GET / POST / DELETE.
- `app/api/check-alerts/route.ts` — Vercel Cron, every 5 minutes, checks all watched tokens, writes alerts.
- `app/api/alerts/route.ts` — GET alert feed for a device.
- `lib/coingecko.ts`, `lib/risk.ts`, `lib/spike.ts` — copied from Radar.
- `components/AlertCard.tsx`, `WatchlistTable.tsx`, `RiskBadge.tsx`, `AddTokenForm.tsx`
- `README.md` — one-liner, setup, env vars, CoinGecko role, Solana-only, deploy steps, disclaimer.
- This file, `CLAUDE.md` — the build sequence and handoff.

## 9. Data model

watched_tokens: id, device_id TEXT, token_address TEXT, symbol, name, pool_address, added_price_usd, added_at. UNIQUE(device_id, token_address).
alert_settings: device_id TEXT PRIMARY KEY, volume_spike BOOLEAN DEFAULT true, price_move BOOLEAN DEFAULT true, liquidity_drop BOOLEAN DEFAULT true, sound_on BOOLEAN DEFAULT true.
alerts: id, device_id, token_address, alert_type, title, message, price_usd, liquidity_usd, created_at. Used for the feed, and for cooldown, one per token per type per hour.
token_snapshots: id, token_address, price_usd, liquidity_usd, volume_24h, volume_1h, captured_at. Keep 48 hours, prune older rows. Used to calculate 1h change and spike ratio.

## 10. Development sequence, do it in this order

Do not start before Radar is frozen on 10 Dec. Radar is Project 1 and it is the priority.

### Step 0 — Setup, 11 Dec morning
1. Clone this repo. Copy `lib/coingecko.ts`, `lib/risk.ts`, and `lib/spike.ts` from the Radar repo. Do not rewrite them.
2. Scaffold Next.js 14 + TypeScript + Tailwind + Prisma, same as Radar. Run `npm install`, then `npx prisma generate`, then `npx prisma db push`.
3. Copy `.env.example` to `.env.local`. Ask King for the same CoinGecko API key as Radar and a Postgres DATABASE_URL (Neon or Supabase free tier, can be the same database as Radar, separate tables). Put them in `.env.local` only. Never commit `.env.local`.
4. Run `npm run dev`. Verify the page loads. Test the 5 endpoints in section 7 with the real key.

### Step 1 — Watchlist, 11 Dec afternoon
1. Finish `app/page.tsx`, `app/api/watchlist/route.ts`, `components/AddTokenForm.tsx` and `WatchlistTable.tsx`.
2. Add by address and by symbol search. List, add, and remove in one click. Persist by device id, max 10 tokens.
3. Test with SOL: So11111111111111111111111111111111111111112. Verify price, liquidity, and change since added are correct.

### Step 2 — Alert checker, 12 Dec morning
1. Finish `app/api/check-alerts/route.ts`, Vercel Cron every 5 minutes.
2. Implement the three alerts: volume spike 3x, price move 20 percent in 1h, liquidity drop 30 percent or below $5,000.
3. Implement cooldown, one per token per type per hour, and the alerts table for the feed.
4. Add the Test alert button, using live data, so the demo does not depend on a real spike happening on cue.

### Step 3 — Feed, sound, notifications, 12 Dec afternoon
1. Finish `app/api/alerts/route.ts` and `components/AlertCard.tsx`. Feed newest first, last 50 alerts.
2. Add in-app toast and sound on a new alert, and browser Notification API permission flow.
3. Add settings toggles for each alert type and for sound, persisted.
4. Deploy to Vercel. Set COINGECKO_API_KEY and DATABASE_URL in Vercel env vars, never in code.
5. End to end test from a fresh browser, no login. Add a token, press Test alert, see the alert card, hear the sound, see the browser notification if allowed.
6. Confirm the CoinGecko key still works before the 12 Dec cutoff. It already is claimed, just do not let it leak.

### Step 4 — Fallback check, end of 12 Dec
If the web app alerts are not working cleanly by end of 12 Dec, pivot to SafeScore: a single page, paste a Solana address, get a 0 to 100 risk score with plain reasons, using Radar's risk engine. That can be built in one day and still gives two submissions. Do not miss 15 Dec trying to fix alerts.

### Step 5 — Demo video and repo cleanup, 13 to 14 Dec
1. Record the Radar demo video first, then record the Spike Alerts demo video, max 3 minutes each, Loom or YouTube. Script for Spike Alerts:
   - 0:00 to 0:30 Problem: show a token spiking while the trader is away from his screen, say what Spike Alerts does in one sentence.
   - 0:30 to 1:00 Setup: open the live link, add a token by symbol, it appears in the watchlist with price and liquidity.
   - 1:00 to 2:00 Live alert: press Test alert, then show a real alert card arriving, volume 3.4x spike, price up 18 percent in 1h, liquidity $42,000, with browser notification and sound.
   - 2:00 to 2:30 Feed and settings: show alert feed, turn an alert type off and on, remove a token.
   - 2:30 to 3:00 Close: live URL, GitHub link, "Built on Solana, powered by CoinGecko API".
2. Clean the public repo and README. Test the live link from a fresh browser.
3. Fix bugs only on 14 Dec, no new features.

### Step 6 — Submit, 15 Dec
Submit on Superteam Earn well before 23:59 UTC, for Spike Alerts to the Consumer Apps listing, and for Radar to the Analytics listing. Each submission needs:
- Live URL, deployed and working without login.
- Public GitHub repo, clean README with setup, env vars, live link, screenshots of alerts.
- Demo video max 3 minutes, must show a real alert arriving in the browser.
- Project name: Spike Alerts.
- Role of CoinGecko API: all price, liquidity, volume, and pool data comes from CoinGecko Onchain API, checked every 60 seconds live and every 5 minutes in the background.
- How it uses Solana: every watched token is a Solana mint address, every pool is filtered to Solana network.
- Team names on X: @Kingaustin360.
- Credit: "Data by CoinGecko".

## 11. Definition of done

- Web app opens without login, adds a token by address or symbol, lists it with price and liquidity, removes it.
- A real volume spike, price move, or liquidity drop creates an alert card in the feed within 5 to 10 minutes, with correct numbers, sound, and a browser notification if allowed.
- No duplicate alert for the same token and type within 1 hour.
- Test alert button works for the demo.
- README explains setup and CoinGecko role, repo is public, demo video is under 3 minutes.

## 12. Risks and how to handle them

- Browser notifications need permission: mitigate with in-app feed and sound as the main alert, browser notification as a bonus, Test alert button for the demo.
- CoinGecko 429 rate limit: mitigate with 60 second live poll, 5 minute background check, 60 second cache, batch calls, skip a check on 429, do not send false alerts.
- False alerts from thin pools: mitigate with min liquidity filter $5,000, and risk label in the alert.
- Time pressure: Radar is priority, this is Project 2, fallback to SafeScore on Dec 12 if alerts are not clean.

## 13. If you get stuck

- If an endpoint returns a different field name than Radar's client expects, read the live response, fix the client, and note the change in the README.
- If Prisma generate fails, retry on a stable connection first. Do not switch the database or the ORM without asking King.
- If the live deploy fails, check Vercel env vars first, then the build log, then the API route logs. The key must be in Vercel, not in code.
- If you are unsure about a product decision, choose the simpler, more transparent option. A judge who understands the product in 30 seconds beats a clever feature they cannot test.

Good luck. Build it clean, ship it on time, and make the demo show a real alert.
