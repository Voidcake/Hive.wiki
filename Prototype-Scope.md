# Prototype Scope

This page is the boundary between Hive as implemented software and Hive as a broader research concept.

> **Verified against repository commit [a3f5f9e](https://github.com/Voidcake/Hive/commit/a3f5f9e) on 18 August 2026.**

## Implemented today

| Area | Current behavior |
| --- | --- |
| API | FastAPI hosts a Strawberry GraphQL endpoint at `/graphql`. |
| Persistence | Asynchronous neomodel models persist graph entities and relationships in Neo4j. |
| Domain entities | User, Townsquare, Question, Claim, Premise, and Evidence. |
| Authentication | Registration and login are public. Domain operations require a bearer token. Passwords are hashed with bcrypt and JWTs carry the authenticated user ID. |
| Authorization | Argument mutations check authorship; townsquare updates and deletion check creator ownership. |
| Graph operations | Questions can be answered by claims or target a claim. Claims can support or attack claims and attach premises. Evidence can support or counter premises. |
| API safeguards | GraphQL depth, alias, and token limits; stable error codes; unexpected exception details are hidden. |
| Portability | Docker Compose starts the API and Neo4j with health checks and persistent named volumes. |
| Verification | Unit tests, a real-Neo4j integration test, an idempotent demo seed, and GitHub Actions. |

## Deliberate limitations

- Evidence contains text and a source string; sources are not first-class graph nodes.
- Hive stores argumentative relationships but does not infer truth, logical validity, evidence quality, or certainty.
- A question can target a claim, but not a premise or evidence node.
- Authentication and authorization are appropriate for demonstrating boundaries, not a claim of production-grade identity management.
- Some neomodel and transaction concepts remain visible in the service layer; this is a layered service/repository architecture rather than strict Clean Architecture.

## Not implemented

- Web, desktop, or mobile user interface
- Real-time collaboration or notifications
- Argument mining from natural language
- LLM interviews, assisted reasoning, or generated contributions
- Retrieval-augmented generation
- Embeddings, semantic search, or vector storage
- Automated fact-checking or source verification
- Trust, reputation, believability, or certainty scores
- Consensus and divergence analysis
- Graph centrality, community detection, or graph machine learning
- Gamification, rewards, bounties, or governance mechanisms
- Personal “Micro” knowledge graphs or a merged “Macro” knowledge graph

## Lifecycle

Hive is an academic prototype preserved as a portfolio and research artifact. The [research vision](Research-Vision) documents possible extensions, but it is not a delivery roadmap or promise of active development.
