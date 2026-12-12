# Tashrif (تشريف) — Seasonal Hiring Platform for Hajj & Umrah

A bilingual (Arabic, RTL) platform connecting **individuals** (فرد — job seekers) with
**entities** (جهة — companies hiring seasonal staff) for the Hajj and Umrah season.

Monorepo of two independent, complete applications sharing one API contract:

| App | Stack | Port |
|-----|-------|------|
| [`frontend/`](frontend/README.md) | Nuxt 3 (Vue 3, Tailwind + SCSS, VeeValidate, pnpm) | `:3000` |
| [`backend/`](docs/05-backend.md) | .NET 8 Clean Architecture (EF Core + PostgreSQL, JWT + BCrypt) | `:5001` |

The **frontend is the source of truth for the API contract** — the backend serves the exact
endpoints and JSON shapes defined in `frontend/types/`.

## Quick start

```bash
# backend (from backend/)
dotnet build tashrif.sln          # 0 errors
dotnet test tashrif.sln           # current count: SESSION_HANDOFF.md
dotnet run --project Application/tashrif.API --urls http://localhost:5001

# frontend (from frontend/, uses pnpm)
pnpm install && pnpm dev          # dev server :3000
pnpm build                        # must pass before any frontend change
npx vitest run                    # 44 tests
```

Wire them together with `NUXT_PUBLIC_API_BASE_URL=http://localhost:5001/api` in
`frontend/.env`. Secrets (JWT keys, DB connection) come from **.NET user-secrets / env
vars** — the app fails fast without them. Full setup: [docs/08-setup-run.md](docs/08-setup-run.md).

Test credentials: Individual `1010101010` / `individual` · Entity `2020202020` / `entity` ·
Admin `0000000000` / `admin` (dev seed).

## Documentation

Everything lives in **[docs/](docs/README.md)**:

| I want to… | Read |
|---|---|
| Understand the product | [docs/01-overview.md](docs/01-overview.md) |
| See the user journeys / hiring pipeline | [docs/02-business-flow.md](docs/02-business-flow.md) |
| Understand auth & architecture | [docs/03-architecture.md](docs/03-architecture.md) |
| Work on the frontend | [docs/04-frontend.md](docs/04-frontend.md) + [frontend/AI_RULES.md](frontend/AI_RULES.md) |
| Work on the backend | [docs/05-backend.md](docs/05-backend.md) |
| Match a JSON shape | [docs/06-api-contract.md](docs/06-api-contract.md) |
| Understand the database | [docs/07-data-model.md](docs/07-data-model.md) |
| Run the project | [docs/08-setup-run.md](docs/08-setup-run.md) |
| See what's next | [ROADMAP.md](ROADMAP.md) + [plans/README.md](plans/README.md) |

**AI agents:** start with [AGENTS.md](AGENTS.md) — it maps the whole repo and the
project invariants.

## Repo map

```
tashrif/
├── docs/              # canonical project documentation (01–08) + AI tooling guide + archive
├── frontend/          # Nuxt 3 app (its own git repo; monorepo root is not a git repo)
├── backend/           # .NET 8 solution — Domain / Infrastructure / Business / Application
├── plans/             # implementation plans (active + done/ + backlog/) — see plans/README.md
├── AGENTS.md          # agent entry point: invariants, commands, repo map
├── ROADMAP.md         # master phase tracker
├── SESSION_HANDOFF.md # what was done recently, what's next, current test counts
├── ISSUES.md          # verified-issue tracker (only code-confirmed issues)
└── CLAUDE.md          # pointer for Claude Code → AGENTS.md + docs/
```

## Status

Current build/test status lives in **[SESSION_HANDOFF.md](SESSION_HANDOFF.md)** (kept in
one place, not duplicated here). Both apps are complete and green; phase progress is
tracked in [ROADMAP.md](ROADMAP.md) and [plans/README.md](plans/README.md).
