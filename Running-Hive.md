# Running Hive

Docker Compose is the shortest reproducible path. It builds the API, starts Neo4j 5.26 with persistent named volumes, waits for database health, and then starts the API.

## Requirements

- Git
- Docker with Docker Compose

## Start the stack

```bash
git clone https://github.com/Voidcake/Hive.git
cd Hive
docker compose up --build -d
docker compose ps
```

Open:

- GraphiQL: [http://localhost:8000/graphql](http://localhost:8000/graphql)
- API readiness: [http://localhost:8000/health/ready](http://localhost:8000/health/ready)
- Neo4j Browser: [http://localhost:7474](http://localhost:7474)

The development defaults are `neo4j` / `hive-development` for Neo4j. Override `NEO4J_PASSWORD` and `SECRET_KEY` in your shell or a local `.env` file when those defaults are unsuitable.

## Load the demo graph

```bash
docker compose run --rm api python -m scripts.seed_demo
```

The idempotent seed creates a small argument graph and the development-only login:

```text
username: demo
password: demo-password
```

Send the JWT returned by the login mutation as an `Authorization: Bearer <token>` header. A verified registration, login, and traversal sequence is available in [argument_workflow.graphql](https://github.com/Voidcake/Hive/blob/main/examples/argument_workflow.graphql).

## Run the tests

```bash
docker compose --profile test run --rm integration-tests
```

This runs the integration workflow against the Compose-managed Neo4j instance. The repository's GitHub Actions workflow also runs compilation, unit tests, the Neo4j integration test, and a runtime-container build.

## Stop the stack

```bash
docker compose down
```

Named Neo4j volumes remain available for the next run. Delete them only when you intentionally want to erase the local graph:

```bash
docker compose down --volumes
```

For a direct Python setup, environment-variable details, and troubleshooting context, use the canonical [repository README](https://github.com/Voidcake/Hive#run-directly).
