# Penniless Data Utilities

Nine data and lookup utilities, keyless, sold per call over x402/MPP on Base.

## Commands

```bash
npm install                        # install deps
npm test                           # offline suite: facilitator and upstreams are injected
npm run test:client                # paying-client unit tests
npx wrangler dev                   # local Worker
npm run ship                       # git pull && npm install && wrangler deploy: PRODUCTION, only when asked
```

`npm run domain <host>` sets a custom domain and `CANONICAL_HOST` in `wrangler.toml` together (never by hand); `npm run domain clear` undoes it. `npm run verify-google <token>` writes `GOOGLE_SITE_VERIFICATION` (tag or `.html` file method). `npm run verify:live` hits the live endpoint — network only.

## Rules

- The nine tools and their schemas live only in `src/shared.js` (`TOOLS`); `src/index.js` (REST) and `src/mcp.js` (MCP) build from it, so add or change a tool there, not in both.
- A failing tool must return HTTP 422 (and `{ ok: false }`); the paywall only settles 2xx responses, so a 200 error would charge for a failure.
- `src/page.js` embeds a browser copy of the repair passes (`CLIENT_REPAIR`); `test/page.test.js` compiles it and compares it to `src/repair.js` — edit both copies or update the source and the copy.
- `src/entry.js` is the Worker entrypoint: it only translates x402 v1 envelopes (`X-PAYMENT`) into v2. Free routes (`/`, `/health`, `/diagnose`, `/stats`, discovery) stay public; paid paths are all `TOOLS` keys.
- Counters are telemetry only, written in the background; never make a 200 response depend on D1. `/stats` must answer if D1 is down.
- `CANONICAL_HOST` (in `wrangler.toml`) picks which host's page is canonical; setting only `routes` or only `CANONICAL_HOST` breaks that. Keep `workers_dev = true` — the paid API advertises `workers.dev`.
- `worker-state.json` records live status and revenue; the prior note says its "demand" figure was wrong because every 402 counted as a paid attempt. Don't quote it without the `paid_attempts`/`challenges` columns.
- No wallet private keys or other secrets in the repo or in client code; `MPP_SECRET_KEY` is a Cloudflare secret. `X402_PAY_TO`, `X402_NETWORK`, `X402_PRICE` and `CANONICAL_HOST` live in `wrangler.toml`.

## Where to look

- [README.md](README.md): products, pricing, clients, development
- [client/README.md](client/README.md): the installable paying client, key handling, network specifics
