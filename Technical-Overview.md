# Technical Overview

Hive is built on a modular architecture that supports scalability and real-time data processing. The core components include:

1. User Interface [WIP]
2. Application Layer
    - [[FastAPI](https://fastapi.tiangolo.com/)](https://fastapi.tiangolo.com/) - Web Framework
    - [[Strawberry](https://strawberry.rocks/)](https://strawberry.rocks/) - [[GraphQL](https://graphql.org/)](https://graphql.org/) API
3. Service Layer
    - Argumentation Framework (Toulmin light) + Business Logic
    - Graph & Vector Analysis Services [WIP]
4. Data-access Layer
    - DB Repositories
    - Synchronisation Logic
5. Infrastructure Layer
    - Graph DB - [[Neo4j](https://neo4j.com/)](https://neo4j.com/)
    - Vector DB - [[Chroma](https://www.trychroma.com/)](https://www.trychroma.com/)