# Problem Statement

## Design challenge

Online discussion systems commonly preserve messages and reply order but leave argumentative roles implicit. A reader must infer which contribution answers a question, which premise a claim relies on, where evidence enters the discussion, and whether a response supports or attacks another position.

That becomes increasingly difficult as a discussion grows. Relevant evidence may be duplicated, assumptions can remain hidden, and separate branches may repeat the same disagreement without recognizing their shared structure.

Hive explores a deliberately narrower question:

> Can a typed graph of questions, claims, premises, evidence, and argumentative relationships make discourse easier to inspect and traverse?

## Prototype mechanism

The prototype provides graph entities and explicit relationships:

- Questions organize inquiry.
- Claims answer questions and support or attack other claims.
- Premises record reasons used by claims.
- Evidence records content and a source string, then supports or counters premises.
- Townsquares group users and questions into discourse spaces.

The GraphQL API allows clients to create and traverse this structure. See the [domain model](Domain-Model) for exact semantics.

## What is being demonstrated

Hive demonstrates:

- a graph representation of structured discourse;
- API operations for creating and connecting argument entities;
- persistence and traversal through Neo4j;
- authentication and ownership boundaries around contributions; and
- a layered Python backend for this domain.

It does not demonstrate that graph structure alone produces truth, consensus, empathy, aligned incentives, or better public policy.

## Evaluation hypotheses

A future evaluation could test whether the representation helps participants:

1. trace a claim back to its premises and evidence;
2. identify unsupported premises or unanswered questions;
3. distinguish direct disagreement from parallel answers;
4. reuse an existing premise without duplicating it;
5. understand a discussion more quickly than in a flat thread; and
6. recognize where the graph model itself fails to capture context.

Metrics would need to be selected before the evaluation—for example task completion time, comprehension accuracy, duplicate detection, perceived cognitive load, and inter-rater agreement about modeled relationships.

## Boundaries

Structured representation is not neutral. Choosing node types and relationship labels affects how a discussion is interpreted. Evidence quantity is not evidence quality, graph centrality is not truth, and consensus can obscure minority positions. These limitations are part of the research problem rather than details to solve through presentation alone.

## Context

Computational argumentation is an established interdisciplinary field spanning argument theory, artificial intelligence, and human-computer interaction:

- Iyad Rahwan and Guillermo Simari (eds.), [*Argumentation in Artificial Intelligence*](https://doi.org/10.1007/978-0-387-98197-0), 2009.
- Chris Reed and colleagues, [“The Argument Web: an Online Ecosystem of Tools, Systems and Services for Argumentation”](https://doi.org/10.1007/s13347-017-0260-8), 2017.

Hive is an exploratory academic implementation within that broader landscape, not a claim to solve collective action in general.
