# Docker

A hands-on exercise in running three services on one Docker Compose network. The Spring Boot app connects to PostgreSQL and calls a Python API using the service names defined in [compose.yaml](compose.yaml).

## Services

| Service | From the host | Inside the network |
| --- | --- | --- |
| [Spring Boot](spring-app/) | localhost:8080 | spring-app:8080 |
| [FastAPI](fastapi-app/) | [Health check](http://localhost:8000/health) | fastapi-app:8000 |
| PostgreSQL 17 | localhost:5433 | postgres-db:5432 |

## Run locally

With Docker Compose installed, copy [.env.example](.env.example) to `.env` and set `POSTGRES_PASSWORD`. From the repository root, run

```sh
docker compose up --build
```

Open the FastAPI health check above. It should return `{"status":"ok"}`. Inspect the Spring Boot logs with `docker compose logs spring-app`.

Stop the services with `docker compose down`. The named volume keeps the database between runs.

## More projects

[Spring Boot](https://github.com/ahmadagha-at/spring-boot-journey) · [Web Development](https://github.com/ahmadagha-at/web-development-journey) · [AI Engineering](https://github.com/ahmadagha-at/ai-engineering-journey)
