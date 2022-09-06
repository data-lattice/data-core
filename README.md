# data-core

data platform: ingestion pipeline, fastapi catalog api, react ui, infra

## architecture

- **`ingestion/`** — pandas/pyarrow ingestion
- **`api/`** — fastapi catalog api
- **`ui/`** — react catalog ui
- **`infra/`** — terraform + airflow

Each service is independently buildable; `docker-compose.yml` wires them
together for local dev.

## running locally

```
docker compose up --build
```

## layout

```
data-core/
  ingestion/
  api/
  ui/
  infra/
  docker-compose.yml
  Makefile
```

