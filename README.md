# Automation-invetory

Docker Compose infrastructure for DayoBD: the databases and services the DayoBD application runs on. This repository contains only the infrastructure setup — no application code.

## Services

| Service | Image |
|---------|-------|
| PostgreSQL | `postgres:16-alpine` (database `dayobd`) |
| Redis | `redis:7-alpine` |
| ChromaDB | `chromadb` |

## Structure

```
Automation-invetory/
├── docker-compose.yml   # PostgreSQL, Redis and ChromaDB services
├── .env.example         # Example environment variables (copy to .env and fill in your own values)
└── .gitignore
```

## How to run

```bash
cp .env.example .env
docker compose up -d
```

Edit `.env` with your own credentials before starting the services. Do not commit a real `.env` file.
