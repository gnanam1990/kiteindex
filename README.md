# KiteIndex

> Open-source GraphQL indexer for Kite Mainnet, with a tiered HTTP gateway (public, free, and paid pay-per-query).

## Overview

KiteIndex indexes on-chain activity from Kite Mainnet (an Avalanche L1, chain ID 2366) into Postgres and serves it over GraphQL. A [Ponder](https://ponder.sh) indexer handles RPC connection management, reorg protection, schema migrations, and the auto-generated GraphQL schema; a [Hono](https://hono.dev) gateway sits in front of it to add authentication, rate limiting, and tier routing. It is aimed at agents and services that need historical and near-real-time chain data without running their own indexer or hitting RPCs directly.

The paid tier authenticates and meters usage through Kite Agent Passport (the `kpass` CLI), making KiteIndex itself an example of Kite-native, pay-per-query monetization.

## Features

- GraphQL API over indexed Kite Mainnet data, with auto-generated schema and a GraphiQL playground from Ponder.
- Three request tiers behind one gateway:
  - **Public** — no auth, 10 requests/min per IP.
  - **Free** — `kpass` session auth, 100 requests/min per session.
  - **Paid** — `kpass` session auth, 1000 requests/min, debited at $0.0001/query with cost-transparency response headers.
- Indexes three contracts in v0.1: USDC.e ERC-20 transfers, Lucid cross-chain bridge transfer lifecycle, and KiteStakingManager validator/delegator registrations.
- `/healthz` JSON endpoint reporting indexer head vs. chain head, block/second lag, row counts, `kpass` binary/config presence, and last error (5-second cache, public).
- Resilient RPC layer: fallback across four public Kite endpoints in measured success-rate order, plus an in-process retry transport that masks `-32601` (method-not-found) responses from backends that don't support `eth_getLogs`.
- Deploy-ready single-VPS stack: Docker Compose with Caddy (auto-HTTPS), the indexer, and Postgres.

## Tech stack

- **Language:** TypeScript (ESM, Node >= 20)
- **Indexer:** Ponder 0.16
- **Gateway:** Hono 4.6
- **Chain access:** viem 2.21 (`fallback` transport + custom retry transport)
- **Storage:** Postgres 16
- **Reverse proxy:** Caddy 2 (automatic HTTPS)
- **Orchestration:** Docker Compose

## Architecture

```
Client / Agent
      │
      ▼
   Caddy  (:80 → :443, automatic HTTPS)
      │
      ▼
  Hono gateway (:42069)
      ├── /graphql/public   no auth · 10 rpm/IP ────────┐
      ├── /graphql/free     kpass auth · 100 rpm ────────┤
      ├── /graphql/paid     kpass auth · 1000 rpm ───────┤──► Ponder GraphQL ──► Postgres
      │                     $0.0001/query                │            │
      └── /healthz          public · 5s cache ───────────┘            │ eth_getLogs
                                                                       ▼
                                          Kite RPC (4-endpoint fallback + -32601 retry)
```

- **`indexer/ponder.config.ts`** — chain, contract addresses, start blocks, and the fallback/retry RPC transport.
- **`indexer/ponder.schema.ts`** — Postgres tables: `transfer_event`, `bridge_transfer`, `validator_registration`, `delegator_registration`.
- **`indexer/src/index.ts`** — event handlers that write each contract's events into those tables.
- **`indexer/src/api/`** — the Hono gateway: `index.ts` (tier routing), `kpass.ts` (session auth via `kpass` subprocess), `rateLimit.ts` (in-memory token bucket), `spend.ts` (paid-tier metering), `healthz.ts` (readiness probe).
- **`indexer/src/lib/retryTransport.ts`** — viem transport wrapper that retries `-32601` responses.
- **`deploy/`, `docker-compose.yml`, `Caddyfile`** — single-VPS deployment.

The Lucid bridge collapses four lifecycle events (`TransferCreated`/`TransferRelayed` outbound, `TransferReceived`/`TransferExecuted` inbound) into one row per `transferId`, upgrading `status` as later events arrive.

## Getting started

### Prerequisites

- Node.js >= 20
- For the indexer to actually sync, network access to the public Kite RPC endpoints.
- For self-hosting: Docker + Docker Compose, and the `kpass` CLI on the host (installed by `deploy/setup.sh`) for real session auth.

### Installation

```bash
git clone https://github.com/gnanam1990/kiteindex
cd kiteindex/indexer
npm install
```

### Configuration

The indexer/gateway reads the following environment variables (see `.env.example`). Never commit real secrets.

| Variable | Required | Purpose |
|---|---|---|
| `POSTGRES_PASSWORD` | Yes (deploy) | Password for the Postgres instance. |
| `DATABASE_URL` | Yes (deploy) | Postgres connection string (set automatically by Docker Compose). |
| `KPASS_CONFIG_DIR` | Yes (deploy) | Host directory with the `kpass` agent identity / session keys, mounted read-only into the container. |
| `NODE_ENV` | Recommended | Set to `production` in deployment; gates the dev auth shim (see below). |
| `PONDER_USDCE_START_BLOCK` | Optional | Start block for USDC.e backfill (default `76600`). |
| `PONDER_LUCID_START_BLOCK` | Optional | Start block for the Lucid bridge backfill (default `17904`). |
| `PONDER_STAKING_START_BLOCK` | Optional | Start block for staking backfill (default `17904`). |
| `PONDER_LOG_LEVEL` | Optional | Ponder log level: `trace`, `debug`, `info`, `warn`, `error` (default `info`). |
| `KITEINDEX_FAKE_KPASS` | Dev only | When `1`, any `X-Kite-Session` header starting with `dev_` is treated as an active session with a $1.00 budget. The gateway refuses to start if this is set together with `NODE_ENV=production`. |

### Running

From the `indexer/` directory:

```bash
npm run dev        # ponder dev — local development with hot reload + GraphiQL
npm start          # ponder start — production indexing
npm run codegen    # regenerate Ponder types
npm run typecheck  # tsc --noEmit
npm run db         # ponder db utilities
```

Local demo (no `kpass` needed), with small backfill windows for fast iteration:

```bash
KITEINDEX_FAKE_KPASS=1 \
PONDER_USDCE_START_BLOCK=78000 \
PONDER_LUCID_START_BLOCK=78000 \
PONDER_STAKING_START_BLOCK=78000 \
npx ponder dev
```

## Usage

With the gateway running on port `42069`:

```bash
# Public tier — no auth
curl -s http://localhost:42069/graphql/public \
  -H 'Content-Type: application/json' \
  -d '{"query":"{ transferEvents(limit: 5) { items { from to value blockNumber } } }"}'

# Free tier — kpass session required (dev shim accepts any dev_ prefix)
curl -s http://localhost:42069/graphql/free \
  -H 'X-Kite-Session: dev_alice' \
  -H 'Content-Type: application/json' \
  -d '{"query":"{ bridgeTransfers(limit: 5) { items { transferId direction status amount } } }"}'

# Paid tier — debits $0.0001 per query from the kpass session
curl -s -i http://localhost:42069/graphql/paid \
  -H 'X-Kite-Session: dev_bob' \
  -H 'Content-Type: application/json' \
  -d '{"query":"{ validatorRegistrations(limit: 5) { items { owner stakeAmount delegationFeeBips } } }"}' \
  | grep -E '^(HTTP|x-kite-)'
```

The paid tier returns cost-transparency headers:

```
x-kite-tier: paid
x-kite-cost-usd: 0.0001
x-kite-remaining-usd: 0.999900
```

Failed GraphQL queries on the paid tier are automatically refunded. The bare `/` route mirrors `/graphql/public` for compatibility with default Ponder clients.

### Demo

A short walkthrough of the three tiers is recorded as an asciicast:

[![asciicast](https://asciinema.org/a/4fq4tv9Y8uTMcS43.svg)](https://asciinema.org/a/4fq4tv9Y8uTMcS43)

## Deployment

`docker-compose.yml` defines the single-VPS stack (Caddy + indexer + Postgres):

```bash
cp .env.example .env.production
$EDITOR .env.production            # set POSTGRES_PASSWORD, KPASS_CONFIG_DIR
docker compose --env-file .env.production up -d
```

See `deploy/README.md` for the full host setup.

## Project structure

```
.
├── docker-compose.yml      # Caddy + indexer + Postgres
├── Caddyfile               # reverse proxy / auto-HTTPS
├── deploy/                 # VPS setup script + deploy notes
├── scripts/demo.sh         # three-tier gateway demo
└── indexer/
    ├── ponder.config.ts    # chain, contracts, RPC transport
    ├── ponder.schema.ts    # Postgres table definitions
    ├── abis/               # contract ABIs
    └── src/
        ├── index.ts        # event handlers
        ├── lib/            # retry transport
        └── api/            # Hono gateway (tiers, kpass, rate limit, spend, healthz)
```

## Status

v0.1 — deploy-ready, not yet hosted. The indexer, gateway, three-tier routing, `kpass` auth, rate limiting, `/healthz`, and the Docker Compose stack are implemented and exercised locally. Live hosting follows demand; all deploy artifacts are committed.

Honest caveats for v0.1:

- **Paid-tier metering is in-process and does not move funds.** `spend.ts` tracks per-session spend against the `kpass`-reported budget in memory; state resets on restart. No real USDC settlement occurs yet.
- **Rate limiting is per-process and in-memory** (single VPS, single process); it does not coordinate across workers.
- Three contracts are indexed in v0.1; additional events/contracts are added as they appear on-chain. See `ROADMAP.md` and `CONTEXT.md` for design decisions and verified on-chain facts.

## License

MIT (declared in this README; no `LICENSE` file is present in the repository).
