# FastAPI + PostgreSQL Task API

A small task API built with **FastAPI** and **PostgreSQL**. Each one runs in its own container.
It's the starting point for learning Kubernetes. The same two containers will later run as Kubernetes Pods.

```
 ┌──────────────┐        backend network        ┌──────────────┐
 │  task-api    │ ─────────────────────────────▶│   task-db    │
 │  FastAPI     │   postgresql://db:5432/appdb  │  Postgres 16 │
 │  :8000       │                               │  + volume    │
 └──────────────┘                               └──────────────┘
        ▲
   localhost:8000
```

## Requirements

- [Docker](https://docs.docker.com/get-docker/) with Docker Compose (v2)

## Run it

```bash
git clone <this-repo-url>
cd fastapi-postgres-app

cp .env.example .env          # then edit the password in .env
docker compose up -d --build
```

Then open:

- API docs (Swagger UI): http://localhost:8000/docs
- Health check: http://localhost:8000/health/ready

Stop it with `docker compose down`. Add `-v` to also delete the database volume.

## API endpoints

| Method | Path              | Description                        |
|--------|-------------------|------------------------------------|
| GET    | `/`               | Info + container hostname          |
| GET    | `/health/live`    | Liveness probe                     |
| GET    | `/health/ready`   | Readiness probe (checks the DB)    |
| POST   | `/tasks`          | Create a task                      |
| GET    | `/tasks`          | List tasks                         |
| GET    | `/tasks/{id}`     | Get one task                       |
| PATCH  | `/tasks/{id}`     | Update a task (title/description/done) |
| DELETE | `/tasks/{id}`     | Delete a task                      |

### Try it with curl

```bash
curl -X POST localhost:8000/tasks -H 'Content-Type: application/json' \
     -d '{"title": "Learn Kubernetes", "description": "Pods, Deployments, Services"}'

curl localhost:8000/tasks

curl -X PATCH localhost:8000/tasks/1 -H 'Content-Type: application/json' -d '{"done": true}'

curl -X DELETE localhost:8000/tasks/1
```

## Configuration

The app reads everything from environment variables:

| Variable            | Default     | Description            |
|---------------------|-------------|------------------------|
| `POSTGRES_USER`     | `postgres`  | Database user          |
| `POSTGRES_PASSWORD` | `postgres`  | Database password      |
| `POSTGRES_HOST`     | `localhost` | Database hostname      |
| `POSTGRES_PORT`     | `5432`      | Database port          |
| `POSTGRES_DB`       | `appdb`     | Database name          |
| `APP_ENV`           | `development` | Shown on `/`         |

## Project structure

```
.
├── app/
│   ├── main.py         # FastAPI app, routes, health checks
│   ├── database.py     # SQLAlchemy engine/session, reads env vars
│   ├── models.py       # Task table
│   └── schemas.py      # Request/response models (Pydantic)
├── Dockerfile          # API image (non-root user)
├── docker-compose.yml  # API + Postgres, network, volume
├── requirements.txt
└── .env.example        # Copy to .env
```

## Useful commands

```bash
docker compose logs -f api                          # follow API logs
docker compose exec db psql -U postgres -d appdb    # open a Postgres shell
docker compose ps                                   # container status
```

## Kubernetes

To run this project on Kubernetes (minikube), see **[k8s/README.md](k8s/README.md)**.

Each Docker Compose part maps to a Kubernetes object:

| Docker Compose                  | Kubernetes                              |
|---------------------------------|-----------------------------------------|
| `api` service                   | Deployment + Service                    |
| `db` service                    | StatefulSet (or Deployment) + Service   |
| `postgres_data` volume          | PersistentVolumeClaim                   |
| `.env` (password)               | Secret                                  |
| `.env` (other settings)         | ConfigMap                               |
| `healthcheck` / `depends_on`    | liveness & readiness probes             |
| `ports: 8000:8000`              | Service (NodePort) / Ingress            |
