# Xandeum pNode Analytics Platform

A web-based analytics dashboard for monitoring Xandeum storage provider nodes (pNodes) across Devnet and Mainnet. It fetches live node gossip data from Xandeum RPC and presents health, version distribution, endpoints, and per-node details.

## Features
- Real-time pNode list from Xandeum RPC (`getClusterNodes`)
- Devnet/Mainnet toggle with instant refresh
- Search, sort, and filters across node attributes
- Version distribution and RPC health charts
- Per‑node detail view with gossip/RPC/TPU info

## Architecture
- Web app in `apps/web` built with React Router + Vite (SSR enabled)
- API routes served via Hono (`/api/*`) inside the same app
- Data source: Xandeum RPC endpoints for Devnet and Mainnet
  - Devnet: `https://api.devnet.xandeum.com:8899`
  - Mainnet: `https://rpc.xandeum.network`

Key implementation references:
- API route fetching nodes: `apps/web/src/app/api/pnodes/route.js:1`
- Dashboard page: `apps/web/src/app/page.jsx:26`
- Per‑node page: `apps/web/src/app/pnode/[pubkey]/page.jsx:1`
- Route generation: `apps/web/src/app/routes.ts:62`
- Server entry (Hono + React Router): `apps/web/__create/index.ts:43`

## Prerequisites
- Node.js 18+ (or Bun 1.1+). Bun is optional; `apps/web/bun.lock` exists but npm works fine.
- Package manager: npm, pnpm, or bun

## Local Development
1. Install dependencies:
   - `cd apps/web`
   - `npm install` (or `bun install`)
2. Start the dev server:
   - `npm run dev`
3. Open the app in your browser:
   - Typically `http://localhost:5173` (the dev server prints the exact URL)

Notes:
- No env vars are required for the analytics features. Optional auth/database integrations referenced in `__create/index.ts` (e.g., `DATABASE_URL`, `AUTH_SECRET`) are not needed for viewing pNodes.
- The app uses client‑side fetch to `GET /api/pnodes?cluster=devnet|mainnet`, which proxies to the Xandeum RPC and transforms results.

## Usage
- Toggle cluster with “Devnet/Mainnet” buttons
- Use the search bar to find by `pubkey`, `gossip`, `rpc`, or `version`
- Click table headers to sort; click “View” to open per‑node details
- The footer displays total nodes and the active cluster context

## Production Build & Serve
This project uses React Router’s build pipeline with SSR.

- Build: `cd apps/web && npx react-router build`
- Serve: `node build/server/index.js`

To deploy behind a reverse proxy:
- Bind to your process manager (PM2/systemd) starting `node build/server/index.js`
- Optionally set CORS origins via `CORS_ORIGINS` if exposing APIs cross‑origin

## API Details
- Route: `GET /api/pnodes?cluster=devnet|mainnet`
- Upstream RPC: `getClusterNodes` JSON‑RPC method
- Response shape:
  - `{ success, cluster, timestamp, totalNodes, nodes: Array<Node> }`
  - Each node is extended with `index`, `status`, and a simulated `uptimePercent`

Reference: `apps/web/src/app/api/pnodes/route.js:1`

## Directory Overview
- `apps/web/src/app/page.jsx` — main analytics dashboard
- `apps/web/src/app/pnode/[pubkey]/page.jsx` — per‑node detail view
- `apps/web/src/app/api/pnodes/route.js` — RPC fetch + transform
- `apps/web/react-router.config.ts` — SSR + prerender config
- `apps/web/vite.config.ts` — dev server and plugins

## Troubleshooting
- Dev server port: if `5173` is taken, Vite picks another port; check console output
- RPC failures: ensure `https://api.devnet.xandeum.com:8899` or `https://rpc.xandeum.network` are reachable from your network
- Empty results: cluster gossip can fluctuate; try toggling clusters or retrying

## Mobile (Optional)
A React Native/Expo app exists under `apps/mobile` but is not required for the web analytics. To explore it:
- `cd apps/mobile && npm install`
- `npm run start` (Expo). See `apps/mobile/eas.json` for build profiles.

