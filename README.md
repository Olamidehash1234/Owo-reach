# Owó Reach

Payroll for the informal economy: pay everyone on a list in one click, whether or not they have a bank account. Banked recipients get an instant transfer; unbanked recipients get a Monnify Paycode they redeem for cash at any Moniepoint agent. Built for the Monnify Developer Challenge at API Conference Lagos 2026.

**Live:** https://owo-reach.onrender.com (API docs: https://owo-reach.onrender.com/api/docs)

## Features

- Upload or paste a messy beneficiary list (CSV or WhatsApp text); AI normalises it
- Bank accounts verified with Monnify Name Enquiry; mismatches flagged, never silently paid
- Approval gated on an internal ledger so a run can't be approved short of funds
- Transfers via the Monnify Disbursement API; Paycodes sent by SMS to unbanked recipients
- Webhook-driven reconciliation dashboard tracking every code from issued to redeemed
- OpenAPI docs

## Tech stack

- Bun + Hono (API)
- Drizzle ORM + SQLite
- React, Vite, Tailwind CSS, TanStack Query (web)
- Monnify APIs
- LLM-based list cleaning

## Getting started

See [`owo-reach/README.md`](owo-reach/README.md) for full setup and [`RUNBOOK.md`](RUNBOOK.md) for operations.

```bash
cd owo-reach && bun install && (cd web && bun install)
cp .env.example .env    # Monnify sandbox keys
mkdir -p data && bun run db:push
bun run dev             # API on :3000
bun run dev:web         # UI on :5173
```

## Project structure

```
owo-reach/   Bun + Hono API, Drizzle schema, Monnify integration
owo-web/     React frontend
RUNBOOK.md   operating guide
```

---

Built by [Olamide M. Adeola](https://olamideadeola.cv/) · [GitHub](https://github.com/Olamidehash1234)
