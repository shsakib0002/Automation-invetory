# DayoBD — AI-Powered Dropshipping ERP

Production-grade product management, semantic search, and order operations for virtual dropshipping businesses sourcing from Telegram supplier groups.

## Stack

| Layer | Technology |
|-------|------------|
| Backend | FastAPI, SQLAlchemy, Alembic, Pydantic, JWT |
| Frontend | Next.js, TypeScript, TailwindCSS, shadcn/ui |
| Database | PostgreSQL |
| Vector search | ChromaDB + Sentence Transformers + OpenCLIP |
| AI (local) | Ollama (Qwen3, Gemma3), Tesseract OCR |
| Workers | Celery + Redis |

## Project structure

```
DayoBD/
├── backend/          # FastAPI application (Clean Architecture)
├── frontend/         # Next.js dashboard
├── data/imports/     # Telegram JSON exports + media (see README there)
├── docker/           # Docker helper configs
└── docs/             # Architecture and module documentation
```

## Quick start (after Step 3+)

```bash
cp .env.example .env
docker compose up -d
```

## Milestones

1. Architecture — **done**
2. Folder structure — **in progress**
3. Database design
4. Backend implementation
5. Frontend implementation
6. AI modules
7. Deployment

## Telegram imports

Place exported Telegram data under `data/imports/telegram/<supplier-slug>/`:

- `result.json` — message export
- `photos/`, `video_files/` — media from Telegram Desktop export

See `data/imports/telegram/README.md` and `data/imports/telegram/sample/` for the expected format.
