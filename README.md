# SIMPLEX LABS

**Deterministic AI infrastructure for high-stakes business systems.**

> Automate invoices, Nigerian & international bank statements, fraud checks, and compliance workflows with AI that never breaks JSON formats, never stores your data, and runs on Cloudflare's global edge.

[![Live Website](https://img.shields.io/badge/Website-Live%20on%20GitHub%20Pages-0A0A0C?style=flat-square&logo=githubpages&logoColor=white)](https://daviddeez.github.io/simplexlabs/)
[![Live Edge API](https://img.shields.io/badge/API-Live%20on%20Cloudflare%20Workers-FF4D00?style=flat-square&logo=cloudflareworkers&logoColor=white)](https://simplex-labs-api.davidolukayode2.workers.dev/v1/health)
[![Inference Engine](https://img.shields.io/badge/Inference-Groq%20LPU%20%2F%20Fireworks-111114?style=flat-square)](https://simplex-labs-api.davidolukayode2.workers.dev/v1/health)
[![Data Retention](https://img.shields.io/badge/Data%20Retention-0%20Bytes%20(Strict)-10B981?style=flat-square)](#security--zero-retention)
[![Compliance Posture](https://img.shields.io/badge/Posture-NDPA%20%2F%20GDPR%20Ready-27272A?style=flat-square)](#security--zero-retention)

---

## Live Production API

**Base URL:** `https://simplex-labs-api.davidolukayode2.workers.dev`

| Endpoint | Method | Purpose |
| :--- | :---: | :--- |
| `/v1/health` | `GET` | Live edge PoP (`colo`), inference engine status, and zero-retention check |
| `/v1/extract/structured` | `POST` | Commercial invoices, Nigerian bank statements (GTBank, Zenith, Access, UBA, OPay, PalmPay), and customs Bills of Lading → strict JSON |
| `/v1/risk/evaluate` | `POST` | Real-time AML, velocity, and cross-border transaction risk scoring (`NGN`, `USD`, `EUR`) |
| `/v1/agent/execute` | `POST` | Deterministic, tool-allowlisted multi-step workflow execution (KYC verification, treasury reconciliation) |

### Quickstart (`cURL`)

```bash
# 1. Check live edge health
curl https://simplex-labs-api.davidolukayode2.workers.dev/v1/health

# 2. Extract a Nigerian Bank Statement into strict JSON
curl -X POST https://simplex-labs-api.davidolukayode2.workers.dev/v1/extract/structured \
  -H "Content-Type: application/json" \
  -H "X-Simplex-Zero-Retention: strict" \
  -d '{
    "schema_id": "ng_bank_statement_v1",
    "strict_mode": true,
    "document_text": "GTBank Statement | Account Name: Apex Agro Logistics Ltd | Account: 0123456789 | Currency: NGN | Opening Balance: 4,250,000.00 | Total Credits: 18,900,000.00 | Total Debits: 11,420,000.00 | Closing Balance: 11,730,000.00"
  }'
```

Every response returns a deterministic envelope with `request_id`, `schema_hash` (`SHA-256`), `edge_colo`, `zero_retention_attestation: true`, and per-request token/latency/cost telemetry.

---

## Built For Regulated Verticals

- **Finance & Payments** — Automated bank statement parsing, invoice reconciliation, and real-time wire/transfer fraud scoring.
- **Logistics & Customs** — Zero-error extraction of Bills of Lading, Form M, PAAR, and commercial shipping manifests into ERP JSON.
- **Healthcare Ops** — Zero-retention clinical & HMO claims auditing without storing patient PII.
- **Legal & Compliance** — Auditable KYC entity verification and tool-allowlisted workflow execution.

---

## Interactive Web Experience (`index.html`)

Designed in a high-contrast **Braun / Dieter Rams + Swiss Typographic Grid** system (`#09090B` carbon, `#F4F4F5` alabaster, `#FF4D00` International Orange) powered by **WebGL 2** and **[Motion](https://motion.dev/)**:

- **2.5s Cinematic Intro Splash:** Rotating 3D faceted split-open Simplex with animated letter-by-letter `SIMPLEX LABS` typography reveal.
- **WebGL 2 Two-Pass Liquid Substrate:** Real-time curling fluid shader behind the entire page with live `mix-blend-mode: difference` and pointer-driven liquid typography warp.
- **3D Faceted Split-Open Simplex:** Sculptural architectural-grey 3D tetrahedron with an `#FF4D00`-edged inner core hovering in the background, echoed in the animated `48×48px` nav/footer SVG logos and custom SVG favicon.
- **Live Self-Writing API Sandbox (`#sandbox`):** Continuous multi-color code writer with **`MODE: LIVE API`** toggle connected directly to the deployed Cloudflare Worker, **Adversarial "Break Schema"** stress-tester, and **SHA-256 Attestation Receipt Verifier**.
- **Scroll-Driven Architecture & Failover Globe (`#capabilities`):** Autonomous & scroll-scrubbed SVG schematics (Routing, Air-Gapped VPC, HBM3 Zeroization, FSM Bitmask) + interactive 3D wireframe global failover simulator.
- **Scroll-Pinned Stacking Cards (`#benchmarks` & `#pricing`):** Sticky horizontal split cards featuring a live head-to-head **FP8 vs. Hyperscaler Latency Race** and interactive monthly volume spend estimator.
- **3D Interactive Domino Prism Scale Strip (`#scale`):** Cursor-illuminated 3D rotating prism blocks paired with `001–003` production commitments.
- **Developer Ergonomics:** Global **`⌘K` / `Ctrl+K` Command Palette**, optional **Mechanical Web Audio SFX (`SFX: OFF / ON`)**, desktop precision crosshair reticle, magnetic buttons, and full mobile responsiveness.

---

## Repository Structure

```text
SimplexLabs/
├── index.html             # Single-file interactive landing page & live API sandbox
├── assets/
│   └── droid-bust.jpg     # Monochrome porcelain android bust for WebGL liquid backdrop
├── api/
│   ├── src/index.ts       # Cloudflare Worker (TypeScript) — /v1/health, /extract, /risk, /agent
│   ├── wrangler.jsonc     # Cloudflare Workers config (observability + traces enabled)
│   ├── package.json       # dev / deploy / typecheck scripts
│   ├── tsconfig.json      # Strict TypeScript config
│   ├── .dev.vars.example  # Local secrets template (copy to .dev.vars; gitignored)
│   └── README.md          # API-specific setup notes
├── .gitignore
└── README.md
```

---

## Local Development

### 1. Preview the Frontend
```bash
python -m http.server 4173 --bind 127.0.0.1
# Open http://127.0.0.1:4173/index.html
```

### 2. Run the Cloudflare Worker API Locally
```bash
cd api
npm install
copy .dev.vars.example .dev.vars
# Paste your Groq API key (https://console.groq.com/keys) into api/.dev.vars
npm run dev
# Live locally at http://127.0.0.1:8787
```

---

## Production Deployment & Security

### Deploy Worker to Cloudflare Edge
```bash
cd api
npx wrangler login
npx wrangler secret put GROQ_API_KEY
npm run deploy
```

### Security & Zero Retention
- **Strict Zero-Retention Headers:** Every response sets `Cache-Control: no-store` and `X-Simplex-Zero-Retention: strict`. Prompt and document contents are never logged in Worker observability logs.
- **Client API Key Enforcement:** Lock all `POST /v1/*` endpoints to paying clients at any time with one command:
  ```bash
  npx wrangler secret put SIMPLEX_API_KEYS
  # Paste comma-separated client keys, e.g.: spx_live_client_a,spx_live_client_b
  ```
  Requests without a valid `Authorization: Bearer <key>` header immediately receive `401 Unauthorized`.

---

## Contact & Pilot Access

Interested in a 14-day pilot on your invoices, bank statements, or compliance workflows?
Reach out at **hello@simplexlabs.io**.

© 2026 Simplex Labs. All rights reserved.
