# Deploy Bs247 on Vercel + MongoDB Atlas (Zero AI Credits, Zero Base44)

This project runs 100% independently on **GitHub + Vercel + MongoDB Atlas** (with an optional standalone Python stream bridge on Render/Koyeb/VPS). There are **no Base44 dependencies** and **no AI credits**.

## 1. MongoDB Atlas Setup
1. Create a cluster on [MongoDB Atlas](https://cloud.mongodb.com) (M0 Free Tier or GitHub Student/Pro credits).
2. Under **Database Access**, create a user with Read & Write permissions.
3. Under **Network Access**, add `0.0.0.0/0` so Vercel serverless functions can connect.
4. Copy your connection string (`MONGODB_URI`), e.g.:
   `mongodb+srv://<username>:<password>@<cluster-url>/bs247?retryWrites=true&w=majority`

## 2. Vercel Environment Variables
Push this folder to a GitHub repository, import it into Vercel, and set these Environment Variables:

- `MONGODB_URI` *(required)* — Your MongoDB Atlas connection string.
- `MONGODB_DB` *(optional)* — Database name if not included in `MONGODB_URI` (e.g. `bs247`).
- `ADMIN_SESSION_SECRET` *(recommended)* — Random string (16+ chars) for signing admin session cookies.
- `TMDB_API_KEY` *(optional, for movie/TV metadata)* — Your TMDB v3 key or v4 Bearer token.
- `WORKER_KEY` / `CRON_SECRET` *(optional)* — Protects `/api/worker/forward` and `/api/worker/autodelete` when pinged by external cron jobs.

## 3. First-Time Admin Setup
1. Open `https://<your-vercel-domain>/setup` and create your single Admin account (setup locks automatically afterward).
2. Sign in at `/login` or `/admin-console` and open `/admin` to configure your Telegram Bot token, channels, unlock links, TeraBox APIs, and Bridge URL.

## 4. Telegram Stream Bridge (Optional)
Deploy the `bridge/` folder (`Dockerfile`, `main.py`, `requirements.txt`) to Render, Koyeb, Railway, or a VPS, then enter its URL and `BRIDGE_KEY` in `/admin` -> **Bridge**.
