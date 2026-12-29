# Simplex Labs — Phase 1 Live API (Cloudflare Workers)

Production-ready TypeScript Cloudflare Worker powering all three Simplex Labs AIaaS endpoints with strict JSON output, zero-retention headers, SHA-256 attestation hashes, and Groq / Fireworks AI inference.

## Endpoints
- `GET /v1/health` — Live edge PoP & engine status
- `POST /v1/extract/structured` — Commercial Invoices, Nigerian Bank Statements (GTBank, Zenith, Access, UBA, OPay, PalmPay), and Customs Bills of Lading
- `POST /v1/risk/evaluate` — Real-time AML, fraud & transaction corridor scoring (NGN / USD / EUR)
- `POST /v1/agent/execute` — Deterministic tool-allowlisted workflow execution (KYC, Treasury Recon)

## 1. Run Locally (2 Minutes)
```bash
cd api
npm install
copy .dev.vars.example .dev.vars
```
Get a **free** ultra-fast API key from [console.groq.com/keys](https://console.groq.com/keys) and paste it into `api/.dev.vars` (`GROQ_API_KEY=gsk_...`).

Start the local Worker:
```bash
npm run dev
```
Your live API is now running at **`http://127.0.0.1:8787`**. (Even without a Groq key yet, it runs cleanly in deterministic local fallback mode so you can test immediately!)

## 2. Deploy Live to Cloudflare (Free Tier — 100k req/day)
```bash
npx wrangler login
npx wrangler secret put GROQ_API_KEY
npm run deploy
```
You'll receive a live global URL like `https://simplex-labs-api.<your-subdomain>.workers.dev`.

## 3. Connect the Website Sandbox to Your Live API
Open `index.html`, click the **`LIVE API`** toggle inside `#sandbox`, and paste your Worker URL (`http://127.0.0.1:8787` locally or your `*.workers.dev` URL in production).
