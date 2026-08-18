# Hive

> Experimental GraphQL backend for structured computational argumentation.

Hive is a university *Praxisprojekt* developed at TH Köln. It explores how argumentative discourse can be represented and manipulated as graph data: questions are answered by claims, claims are supported by premises, evidence supports or counters premises, and claims can support or attack one another.

> **Project status:** Hive is a preserved and hardened academic prototype, not an actively operated production service. This wiki distinguishes the implemented backend from the broader research ideas that motivated it.

## Start here

- [Run Hive](Running-Hive) with Docker and load the demo graph.
- Read the [prototype scope](Prototype-Scope) to see exactly what is and is not implemented.
- Explore the [domain model](Domain-Model) and [architecture](Architecture-and-API).
- Follow the [worked argument example](Worked-Example).
- Read the [research vision](Research-Vision) for ideas beyond the prototype.

## What is implemented

- A FastAPI application exposing a Strawberry GraphQL API
- Neo4j persistence through asynchronous neomodel models and repositories
- Users, townsquares, questions, claims, premises, and evidence
- JWT login, bcrypt password hashing, authenticated domain operations, and ownership checks
- Relationships for questions, answers, premises, supporting and attacking claims, and supporting or countering premises with evidence
- Query-depth, alias-count, and token-count limits
- Docker Compose for the API and Neo4j, persistent database volumes, health checks, demo data, automated tests, and CI

## What is not implemented

The repository does not include a user interface, argument-mining pipeline, LLM or RAG integration, embeddings, semantic search, vector database, recommendation engine, trust or certainty scoring, consensus calculation, incentive system, or graph-analytics engine.

Those topics belong to the [research vision](Research-Vision); they should not be read as claims about the current software.

## The core idea

Most online discussions store content as flat posts and replies. Hive experiments with representing the argumentative role of each contribution explicitly. A graph can preserve whether one claim answers a question, whether another claim supports or attacks it, which premises it relies on, and what evidence has been attached.

The prototype demonstrates that representation and its API boundaries. It does not determine whether a claim is true, whether evidence is reliable, or whether a community has reached consensus.

## Repository

- [Source code](https://github.com/Voidcake/Hive)
- [README and current setup instructions](https://github.com/Voidcake/Hive#readme)
- [GraphQL workflow example](https://github.com/Voidcake/Hive/blob/main/examples/argument_workflow.graphql)
- [Issues and feedback](https://github.com/Voidcake/Hive/issues)
