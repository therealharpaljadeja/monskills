# MONSKILLS

Knowledge skills for AI agents building on Monad. Each skill is a standalone markdown file that agents fetch and read into their context.

**Live site:** https://skills.devnads.com

## Skills

| Skill | Description |
|-------|-------------|
| [monskill](skills/monskill/SKILL.md) | Routing skill — start here; guides the agent to the right topic skill |
| [scaffold](skills/scaffold/SKILL.md) | End-to-end guide from idea to production |
| [why-monad](skills/why-monad/SKILL.md) | Why every blockchain app should be built on Monad |
| [concepts](skills/concepts/SKILL.md) | Monad-specific behavior: async/parallel execution, block states, reserve balance, EIP-7702, real-time data |
| [addresses](skills/addresses/SKILL.md) | Canonical contract and token addresses for Monad mainnet and testnet |
| [gas](skills/gas/SKILL.md) | Gas on Monad: charged on gas limit, base fee controller, page-based storage pricing, opcode and precompile repricing |
| [wallet](skills/wallet/SKILL.md) | Agent wallet via Alchemy Agent Wallet sessions; send MON, call contracts, deploy via CREATE2 (CreateX) |
| [wallet-integration](skills/wallet-integration/SKILL.md) | Wallet + auth for Next.js / Vite on Monad using Para — embedded MPC wallets with email / passkey / social login, plus external-wallet connect (`@getpara/cli`) |
| [indexer](skills/indexer/SKILL.md) | Index onchain events for activity feeds, leaderboards, history, and analytics (HyperIndex on Envio Cloud) |
| [tooling-and-infra](skills/tooling-and-infra/SKILL.md) | Check which RPC, explorer, oracle, bridge, indexer, wallet and other providers support Monad |

## Architecture

- **Frontend:** Static HTML landing page (`index.html`)
- **API:** Vercel serverless functions (`api/`)
- **Database:** Neon serverless PostgreSQL (slash-command feedback)
- **Skills:** Markdown files served via Vercel routes through a serverless function

See [docs/architecture.md](docs/architecture.md) for the full system overview and C4 diagrams.

## Prerequisites

- Node.js >= 18
- A [Neon](https://neon.tech) PostgreSQL database
- A [Vercel](https://vercel.com) account for deployment

## Setup

```bash
# Install dependencies
npm install

# Set environment variables (see .env.example)
cp .env.example .env
# Edit .env with your values
```

### Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | Yes | Neon PostgreSQL connection string for feedback submissions |

### Database Setup

Schema is provisioned via one-time setup endpoints that are removed after use. The current active table is `feedback` (populated by `/api/feedback` from the `/feedback` slash command). When adding a new table, temporarily re-add an `api/setup.js` with the `CREATE TABLE IF NOT EXISTS ...` statements, hit it once behind maintainer-only access, then delete the file.

For existing databases created before app-side download tracking was removed, apply [004-remove-app-side-download-tracking.sql](docs/migrations/004-remove-app-side-download-tracking.sql). It preserves the legacy `skill_downloads` table and removes only the old `feedback.ip_hash` column so feedback inserts no longer require an IP-derived value.

## Development

This is a static site with Vercel serverless functions. There's no local dev server needed for the skills themselves (they're just markdown).

## Deployment

The site deploys to Vercel. Push to `main` to trigger a deploy.

Ensure `DATABASE_URL` is set in your Vercel project environment variables if feedback collection is enabled.

## Documentation

- [Product Requirements Document](docs/PRD.md)
- [System Architecture (C4)](docs/architecture.md)
- [Architecture Diagram (Excalidraw)](docs/architecture.excalidraw)
- [API Specification (OpenAPI)](docs/api.yaml)
- [Trust Boundaries](docs/trust-boundaries.md)
- ADRs:
  - [ADR-001: Static markdown skill distribution](docs/adr/001-static-markdown-distribution.md)
  - [ADR-002: Anonymous IP tracking with daily hash rotation](docs/adr/002-anonymous-ip-tracking.md)
  - [ADR-003: Vercel routes for skill serving](docs/adr/003-vercel-routes-tracking.md)
  - [ADR-004: Remove app-side download tracking](docs/adr/004-no-app-side-download-tracking.md)

## License

MIT License

Copyright 2026 Harpalsinh Jadeja

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
