# Domain Model

Hive models discourse as addressable graph entities rather than flat posts.

```mermaid
flowchart LR
    User -- MEMBER_OF --> Townsquare
    Townsquare -- CREATED_BY --> User
    Question -- ASKED_BY --> User
    Question -- ASKED_IN --> Townsquare
    Question -- QUESTIONS --> Claim
    Claim -- AUTHORED_BY --> User
    Claim -- ANSWERS --> Question
    Claim -- SUPPORTS / ATTACKS --> Claim
    Claim -- HAS_PREMISE --> Premise
    Premise -- AUTHORED_BY --> User
    Evidence -- AUTHORED_BY --> User
    Evidence -- SUPPORTS / COUNTERS --> Premise
```

## Entities

### Townsquare

A named discourse space. Users can join it, questions can be asked in it, and its creator owns update and deletion operations.

### Question

A prompt for inquiry. A question has an author, may belong to a townsquare, and can either initiate discussion or question an existing claim.

### Claim

An assertion. A claim may answer a question, support another claim, attack another claim, and contain one or more premises.

### Premise

A reason attached to one or more claims. Reusing a premise does not automatically create a `SUPPORTS` relationship between the claims; claim-to-claim support is always explicit.

### Evidence

Text plus a source string. Evidence can support or counter a premise. The prototype records those relationships but does not verify the source or calculate reliability.

### User

An authenticated actor who can author argument entities, join townsquares, and create townsquares.

## Relationship semantics

| Relationship | Meaning |
| --- | --- |
| `MEMBER_OF` | A user belongs to a townsquare. |
| `CREATED_BY` | A townsquare has a creator with ownership privileges. |
| `ASKED_BY` | A user authored a question. |
| `ASKED_IN` | A question belongs to a townsquare. |
| `QUESTIONS` | A question targets an existing claim. |
| `ANSWERS` | A claim proposes an answer to a question. |
| `AUTHORED_BY` | A user authored a claim, premise, or evidence item. |
| `SUPPORTS` | A claim supports another claim, or evidence supports a premise. |
| `ATTACKS` | A claim attacks another claim. |
| `COUNTERS` | Evidence counters a premise. |
| `HAS_PREMISE` | A claim relies on a premise. |

## What the graph does not imply

- A relationship records a participant's argumentative structure; it is not proof that the relationship is logically sound.
- More evidence does not automatically make a premise stronger.
- An evidence item is not independently validated by the software.
- The graph does not assign claims a true/false value or certainty score.
- Consensus is not calculated from graph shape or participant counts.
