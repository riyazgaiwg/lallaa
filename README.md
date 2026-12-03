# Luxur.win backend (virtual coins only)

Zero-dependency Node 18+ server. It runs one shared 30-second round for every player,
draws the number on the server with `crypto.randomInt`, settles bets and keeps wallets.
There is **no route (and no admin feature) that picks or changes a result.**

## What's in this folder
- `server.js`: the backend (accounts, wallets, shared rounds, fair draw, admin API)
- `public/index.html`: the public game site everyone uses (served at `/`)
- `public/admin.html`: your admin dashboard (served at `/admin.html`)

## Run
```
ADMIN_KEY=choose-a-long-secret SECRET=another-long-secret node server.js
```
Open `http://localhost:3000/admin.html` for the admin dashboard.

| Env var | Default | Meaning |
|---|---|---|
| PORT | 3000 | port |
| ADMIN_KEY | (none) | admin password; empty disables admin |
| SECRET | random | signs login tokens; set it so logins survive restarts |
| ALLOWED_ORIGIN | * | your website's URL if it is hosted elsewhere |
| ROUND_SECONDS / LOCK_SECONDS | 30 / 5 | round length / betting lock |
| DATA_FILE | ./data.json | where accounts and rounds are saved |

## API
- `POST /api/register` / `POST /api/login` `{id, password}` -> `{token, id, coins}`
- `GET /api/state` -> `{round, endsAt, serverTime, lockSeconds, results[20], announcement}`
- `GET /api/me`, `GET /api/my-bets`, `POST /api/topup` (only when coins < 10)
- `POST /api/bet` `{kind:'num'|'S'|'B', pick?, stake}` (stake 10/50/100/500). Number pays 8.5x, Big/Small 2x.
- Admin (header `x-admin-key`): `GET /api/admin/stats|users|rounds`, `POST /api/admin/announce`, `POST /api/admin/grant`

Send the token as `Authorization: Bearer <token>`.

## Deploy
Any Node host works (Render, Railway, Fly.io, a VPS). Use a persistent disk for `DATA_FILE`.
For many players, swap the JSON file for a real database.

### Easiest: Render.com (free tier)
1. Put this folder in a GitHub repo.
2. New > Web Service > pick the repo. Build command: leave empty. Start command: `node server.js`.
3. Add environment variables `ADMIN_KEY` and `SECRET` (long random strings).
4. Add a persistent disk mounted at `/data` and set `DATA_FILE=/data/data.json`, otherwise accounts reset on every deploy.
5. Your site is at `https://<your-service>.onrender.com/` and the admin dashboard at `/admin.html`.

If the website is hosted separately from the backend, set `window.LUXUR_API='https://your-backend'` at the top of `public/index.html` and set `ALLOWED_ORIGIN` to your site's URL.

## Fair play
Results come only from `crypto.randomInt` on the server. There is no admin route to set or change a result, and the draw code never reads anything an admin can write.
Coins are virtual: no deposits, withdrawals or prizes. Keep it that way.
