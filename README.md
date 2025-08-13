# Algo Trading Backend

Minimal Node.js + TypeScript Express backend for the Algo Trading project. Responsible for:
- Upstox OAuth flow and token exchange
- Flattrade token intake
- Broker adapters for market data and orders (skeleton)

## Prereqs
- Node.js 18+ (LTS)
- npm

## Local dev
1. Copy `.env.example` to `.env` and fill values.

2. Install & run:

```bash
npm install
npm run dev
```

Backend runs on `http://localhost:4000` by default.

## Deploy
- Railway / Render / Fly are recommended (free tiers). Set environment variables in the host dashboard.
