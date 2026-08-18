# Worked Example: GPT-Generated Content in Computer Science Exams

This historical example shows how a university discussion can be represented as a graph. It illustrates the domain model; it is not an automated judgment about examination policy.

![Overview of a university argument graph connecting a GPT-in-exams question to supporting and opposing claims, a premise, evidence, a secondary question, and a TH Köln townsquare](https://github.com/user-attachments/assets/00332f0d-8c66-48af-a087-c127250891ec)

## Initial question

> Should we allow GPT-generated content in exams?

Claims can answer the question from different positions. Support and attack relationships are explicit graph edges, not truth labels.

## Supporting position

One supporting claim argues:

> GPT is a tool, like a calculator, and students should be able to use it during exams without arbitrary limitations.

A second supporting claim argues that abstraction tools can increase productivity and allow people to focus on higher-level problem solving.

Both claims use a premise that integrating advanced technological tools can improve efficiency and support higher-level work. Reusing that premise does not, by itself, mean the claims support each other; the visualization also contains an explicit claim-to-claim `SUPPORTS` edge.

The premise has an evidence item describing the use of AI and machine learning to automate repetitive work. Hive records the contribution and source relationship, but the prototype does not verify that statement or score its quality.

## Opposing position

Two claims attack the unrestricted-use claim:

1. **Dependence on technology:** unrestricted use could reduce emphasis on critical thinking and problem-solving during assessment.
2. **Impact on skill development:** relying on abstraction tools could weaken understanding of underlying concepts needed for troubleshooting and novel work.

These claims attack another claim; they do not “attack the question.” Questions organize inquiry, while claims express positions.

## Secondary inquiry

The graph also asks:

> How can organizations balance high-level abstraction tools for productivity with maintaining low-level coding skills for robust problem solving and troubleshooting?

This demonstrates how a question can target an existing claim and open a new branch of discussion.

## Simplified structure

```mermaid
flowchart TD
    Q[Should GPT-generated content be allowed in exams?]
    S1[GPT is a tool and should be permitted]
    S2[Abstraction tools can improve productivity]
    P[Advanced tools can improve efficiency]
    E[Example evidence about automation and productivity]
    O1[Unrestricted use may create dependency]
    O2[Abstraction may weaken foundational skills]
    SQ[How should organizations balance abstraction and fundamentals?]

    S1 -->|ANSWERS| Q
    S2 -->|ANSWERS| Q
    S1 -->|SUPPORTS| S2
    S1 -->|HAS_PREMISE| P
    S2 -->|HAS_PREMISE| P
    E -->|SUPPORTS| P
    O1 -->|ATTACKS| S1
    O2 -->|ATTACKS| S1
    SQ -->|QUESTIONS| S1
```

## Reproducibility note

The repository's [Example_Townsquare_GPT-Exams.json](https://github.com/Voidcake/Hive/blob/main/resources/Example_Townsquare_GPT-Exams.json) is a historical Neo4j Bloom perspective/configuration. It describes visualization categories and relationships; it is not a portable export containing all graph nodes.

For a reproducible current dataset, use the [Docker demo seed](Running-Hive#load-the-demo-graph). That seed uses a smaller responsible-AI discussion and is verified by the integration workflow.
