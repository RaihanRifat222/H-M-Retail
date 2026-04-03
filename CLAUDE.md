# H&M Retail Platform — Claude Instructions

## Project Overview

Fashion retail platform with three portals backed by a single FastAPI service.

**Portals:**
- `apps/storefront` — Customer-facing shop (Next.js 14)
- `apps/dashboard` — Store staff dashboard (Next.js 14)
- `apps/admin` — Internal admin panel (Next.js 14)

**Backend:** `backend/` — FastAPI (Python), PostgreSQL + pgvector, Redis, Stripe, Clerk

**Shared packages:**
- `packages/ui` — Shared React component library
- `packages/types` — Shared TypeScript types
- `packages/config` — Shared ESLint/Tailwind/TS configs

## Phase

**Currently on Phase 1 — Core Commerce only. No AI features.**

Planned future phases (do not implement yet):
- Personalised recommendations
- Virtual try-on
- Voice agent
- Demand forecasting

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 14 App Router, TypeScript, Tailwind CSS |
| Backend | FastAPI, Python, Pydantic v2 |
| Database | PostgreSQL + pgvector (via SQLAlchemy async) |
| Cache | Redis |
| Auth | Clerk |
| Payments | Stripe |
| Migrations | Alembic |

## Coding Rules

### General
- Never hardcode secrets or credentials — always use `.env` files and environment variables.
- Always read a file before editing it.
- Do not add features, refactoring, or improvements beyond what is explicitly asked.
- Do not add comments unless the logic is non-obvious.
- Do not create files unless strictly necessary.

### Python / FastAPI
- Use Pydantic v2 models for all request/response schemas (`backend/app/schemas/`).
- Keep route handlers thin — business logic lives in `backend/app/services/`.
- Use async SQLAlchemy sessions throughout.
- All DB migrations go through Alembic (`backend/alembic/`).
- Pin all dependencies in `backend/requirements.txt`.

### TypeScript / Next.js
- Use the App Router (`src/app/`) exclusively — no Pages Router.
- Fetch data in Server Components where possible; use Client Components only when interactivity is required.
- Shared UI components go in `packages/ui/`; portal-specific components stay in `apps/<portal>/src/components/`.
- Use `packages/types/` for types shared across apps/backend boundary.

### Environment Variables
- Each app/service has its own `.env.local` (frontend) or `.env` (backend).
- `.env.example` files must be kept up to date whenever new variables are added.
- Never commit real `.env` files — they are covered by `.gitignore`.

## Repository Layout

```
.
├── apps/
│   ├── storefront/        # Customer shop (Next.js 14)
│   ├── dashboard/         # Store dashboard (Next.js 14)
│   └── admin/             # Admin panel (Next.js 14)
├── backend/               # FastAPI service
│   ├── app/
│   │   ├── api/v1/        # Route handlers
│   │   ├── core/          # Config, security, dependencies
│   │   ├── db/            # DB session, base model
│   │   ├── models/        # SQLAlchemy ORM models
│   │   ├── schemas/       # Pydantic schemas
│   │   └── services/      # Business logic
│   ├── alembic/           # Migrations
│   └── tests/
├── packages/
│   ├── ui/                # Shared component library
│   ├── types/             # Shared TypeScript types
│   └── config/            # Shared lint/TS/Tailwind config
├── infra/
│   ├── docker/            # Dockerfiles
│   └── nginx/             # Reverse proxy config
└── docs/
```
