# Giocatori Stanchi stack setup guide

This guide sets up the current GSPlay web, API, worker, and GSbot components of the Giocatori Stanchi technical stack. See [Architecture](./Architecture.md) for repository boundaries.

## Local environment

Requirements: Node.js 22.22.0 or newer, npm, MongoDB, and Git.

```bash
git clone https://github.com/Talref/gsplay.git
cd gsplay
cp .env.example .env
```

Set two **different** high-entropy values for `JWT_ACCESS_SECRET` and `JWT_REFRESH_SECRET`. Configure provider credentials only for the integrations you use, including `TMDB_READ_ACCESS_TOKEN` for Casual Friday movie search. Never commit `.env`.

Install and run the services:

```bash
npm ci
npm run bootstrap
npm run dev
```

The single development command starts the API, durable worker, and frontend together. Use `Ctrl+C` to terminate all three processes. For an individual process, use `npm run dev:api`, `npm run dev:worker`, or `npm run dev:frontend`. Vite should start on port 5173; if it chooses another port, older development processes are still running and should be stopped first.

GSbot stays separate so Discord credentials are not required for normal web development. Follow the [GSbot Discord setup](./Operations-Runbook.md#gsbot-discord-setup), then run `npm run dev:gsbot`.

The API listens on `127.0.0.1:3000` by default and the Vite frontend on `127.0.0.1:5173`.

## Tests

```bash
npm test

cd gsplay-frontend
npm run lint
npm run build
npm run test:e2e
```

Backend tests and the E2E suite use isolated in-memory MongoDB instances. They do not require a development database or provider credentials.

## Production

For initial host preparation and routine maintenance, use [Operations Runbook](./Operations-Runbook.md). Production uses a root-owned `/etc/gsplay/v2.env`, independent API, worker, and optional GSbot systemd services, Caddy TLS termination, and `scripts/deploy.sh` for updates.
