# Architecture and API

Hive is a Python backend built around FastAPI, Strawberry GraphQL, neomodel, and Neo4j.

```mermaid
flowchart TD
    Client[GraphQL client] --> FastAPI[FastAPI /graphql]
    FastAPI --> Controllers[Strawberry resolvers]
    Controllers --> Services[Domain services]
    Services --> Ports[Repository protocols]
    Ports --> Repositories[Neo4j repositories]
    Repositories --> Neomodel[neomodel]
    Neomodel --> Neo4j[(Neo4j)]

    Client -. Bearer token .-> Context[Authentication context]
    Context --> Auth[JWT authentication service]
    Controllers --> Context
```

## Responsibilities

- **FastAPI** owns application startup, health endpoints, and GraphQL routing.
- **GraphQL controllers** translate API inputs and outputs and enforce authenticated domain boundaries.
- **Services** coordinate use cases, ownership checks, relationships, and transaction scopes.
- **Repository protocols** describe the persistence operations used by services.
- **Repositories** perform Neo4j node and relationship operations through neomodel.
- **Neo4j** stores the argument graph.

This is best described as a layered architecture with service and repository patterns. It intentionally does not claim strict Clean Architecture because persistence concepts remain visible in parts of the service layer.

## Endpoints

| Endpoint | Purpose |
| --- | --- |
| `/` | Basic API information |
| `/graphql` | GraphQL API and GraphiQL |
| `/health/live` | Process liveness |
| `/health/ready` | API-to-Neo4j readiness |

## Authentication and authorization

Registration and login are public. Login returns a JWT. Domain queries and mutations expect:

```text
Authorization: Bearer <token>
```

The request context decodes the token once per request. Argument updates and deletions verify authorship; townsquare updates and deletions verify creator ownership. User email and password fields are not exposed through the GraphQL output schema.

## Error behavior

Expected failures receive stable GraphQL extension codes:

- `UNAUTHENTICATED`
- `FORBIDDEN`
- `NOT_FOUND`
- `BAD_USER_INPUT`

Unexpected exceptions are logged server-side and returned as `INTERNAL_SERVER_ERROR` without leaking implementation details.

## Query safeguards

The schema limits query depth, alias count, and parsed token count. These are useful prototype safeguards, not a substitute for production rate limiting, observability, abuse protection, or a full security review.

## Code map

```text
src/app/arg_framework/   Claims, questions, premises, and evidence
src/app/auth/            Password hashing, JWTs, and request context
src/app/townsquare/      Discourse-space model and use cases
src/app/user/            User model and use cases
src/core/                Startup, settings, health, and schema composition
src/infra/db/            Database utilities and unit-of-work support
tests/                   Unit, boundary, and Neo4j integration tests
```

For executable operations, see the repository's [GraphQL workflow](https://github.com/Voidcake/Hive/blob/main/examples/argument_workflow.graphql).
