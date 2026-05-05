# CLAUDE.md — slideExplorer (monorepo root)

## Project Overview

slideExplorer is a medical slide management and viewing web application. It allows pathologists and researchers to upload, annotate, browse, and share projects with whole-slide images (WSIs) and annotations.

## Repository Layout

```
slideExplorer/
├── frontned/          # React + TypeScript frontend (Vite)
├── backend/           # Python FastAPI backend
├── contracts/         # Shared OpenAPI spec and proposal drafts
│   ├── api.yaml       # Canonical REST contract (source of truth)
│   └── proposals/     # Per-team change proposals, merged into api.yaml
└── .claude/           # Root-level agents, rules, commands, skills
```

Both `frontned/` and `backend/` are independent git repos (submodules pattern) with their own `.claude/` configs. Work inside them from their own directory.
When developing, make sure frontend and backend tools are all dockerised in two corresponding docker-compose files- e.g. backend docker-compose section also contains the PostGIS.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS |
| Slide viewer | OpenSeadragon + OpenLayers annotations |
| State management | React Query (server), Zustand (client) |
| Backend | Python 3.12, FastAPI, Pydantic v2 |
| ORM / migrations | SQLAlchemy 2.x|
| Database | PostgreSQL 16 |
| Background tasks | Celery + Redis |
| Slide storage | MinIO (S3-compatible) |
| Auth | Keycloak 25 (OIDC / Authorization Code + PKCE) |
| Containers | Docker + Docker Compose |

## Development Workflow

### Start everything
```bash
# Backend stack (PostGIS, Redis, MinIO, Keycloak, FastAPI, Celery)
docker compose -f backend/docker-compose.yaml up -d

# Frontend stack (Vite dev server)
docker compose -f frontned/docker-compose.yaml up -d
```

Nothing runs on the host machine directly. All services are containerised.

### Contracts-first development
1. Propose changes in `contracts/proposals/from-<team>.md`
2. Run `/sync-contracts` to merge proposals into `contracts/api.yaml`
3. Backend generates server stubs; frontend generates client types from the same spec

### Adding a new feature
Run `/new-feature <name>` from the root — it coordinates both sub-agents.

## Agent Delegation

| Task | Agent |
|------|-------|
| New API route | `backend` agent inside `backend/` |
| UI component | `frontend` agent inside `frontned/` |
| Schema / migration | `database` agent |
| Cross-team contract | `quality` agent |
| Test coverage | `testing` agent |

## Key Conventions

- API versioning prefix: `/api/v1/`
- All endpoints documented in `contracts/api.yaml` before implementation
- Database migrations never dropped columns without a deprecation cycle
- Medical data fields follow DICOM naming where applicable
