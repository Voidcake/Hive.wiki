# **Hive Documentation: A Collective Sensemaking System for Holistic Plural Reasoning**

## **Audience**

This documentation is intended for a diverse audience, including software developers, data scientists, organizational leaders, and anyone interested in collaborative problem-solving systems. While some sections delve into complex concepts, we aim to make this guide accessible to users of varying technical backgrounds. Key terms and advanced topics will be explained with examples to ensure clarity.

# Overview

Welcome to the Hive documentation—a comprehensive guide to a collective sensemaking system designed to enhance collaborative, evidence-based decision-making and problem-solving across various domains, including communities, teams, departments, and institutions.


📌 **Note:** This project is currently in its early prototyping stage. This Wiki entry provides a high-level overview of the broader Hive concept. The present prototype is a self-hosted [GQL API](https://graphql.org) focused on basic collective sensemaking functionalities, with advanced data pipelines, rich UI and decision-making capabilities planned for future iterations.

---

> **Hive - Townsquare 2.0**

Hive is an innovative platform designed to tackle the complexities of collective problem-solving through a structured, evidence-based approach to decision-making. By leveraging the power of collaborative sensemaking, Hive enables communities, teams, and institutions to navigate intricate challenges more effectively. 

The platform fosters enhanced coordination, aligns incentives, and ensures the proper valuation of public goods, all while promoting empathy and engagement among participants. 

Hive's `Townsquare` serves as the central hub where questions are posed, claims are debated, and evidence is scrutinized, creating a dynamic environment for refining ideas and reaching consensus. Through this framework, Hive aims to scale our collective ability to address the most pressing issues of our time.

The project aims to solve coordination bottlenecks, collective-action problems and other similar problems which are further discussed in more detail in the [problem statement](https://github.com/Voidcake/Hive/wiki/Problem-Statement) section of the wiki. The problem statement outlines the motivation behind the project and helps with better contextualising it.

# **Core Objectives and System Components**

## **1. Knowledge Management**

Leveraging interactive knowledge graphs and real-time data enrichment, Hive organizes and manages diverse information sources for easy access and deeper understanding.

## **2. Collective Sensemaking and Problem Analysis**

Hive facilitates collective sensemaking by merging divergent viewpoints into a cohesive narrative, supported by dynamic storytelling and interactive graph visualization.

## **3. Content Curation and Pluralistic Fact-Checking**

With tools for AI-guided content summarization, discourse analysis, and collective verification, Hive ensures that knowledge dissemination is accurate, reliable, and contextually relevant.

## **4. Crowdsourcing and Community Engagement**

Hive’s dynamic Townsquare and enhanced interaction design foster inclusivity and collaboration, empowering communities to contribute to and refine the collective knowledge base.

# **Key Concepts**

## **1. Townsquare**

- **Definition**: The Townsquare is the central hub for a community, team, department, or institution within the system. It serves as the collective meeting place where members can ask questions, share ideas, and engage in debates.
- **Purpose**: The Townsquare fosters an open environment for collective sensemaking, allowing participants to explore different perspectives and contribute to the refinement of ideas.

## **2. Questions**

- **Definition**: Questions are the starting point of any debate or discussion within the Townsquare. They are prompts that seek to explore a particular topic, issue, or area of uncertainty.
- **Function**: Questions spark debates and direct the community's focus toward specific areas of interest. They serve as the anchors around which arguments are built.

## **3. Claims**

- **Definition**: Claims are assertions that attempt to answer a question. They form the core of any argument and can be validated as true, false, or anything in between (i.e., having a degree of certainty or likelihood).
- **Composition**: Claims are composed of multiple **Premises** and supported by **Evidence**. They can also address and interact with other claims, premises, or evidence, creating a rich network of interconnected arguments.

## **4. Premises**

- **Definition**: Premises are the building blocks of claims. These are more granular assertions that, when combined, support the validity of a claim.
- **Modularity**: Premises are designed to be modular and composable, allowing users to create interconnected arguments that can be easily expanded or modified.

## **5. Evidence**

- **Definition**: Evidence is the most atomic piece of information within the system. It is a concrete piece of data or information that can be validated independently.
- **Role**: Evidence supports premises and, by extension, claims. The strength and reliability of a claim are directly tied to the quality and amount of evidence backing it.

## **Interaction and Relationships**

Hive’s richness comes from the dynamic relationships between its core elements—Questions, Claims, Premises, and Evidence. These interactions are essential for the process of collective sensemaking:

- **Claims and Premises**: Claims are composed of multiple premises, which are smaller assertions that, together, justify the claim's validity. Premises can be shared across different claims, allowing for a modular approach to composing arguments.
- **Claims and Evidence**: Claims rely on evidence to substantiate the premises that form them. The more robust the evidence, the stronger the claim.
- **Questions and Claims**: A question in the Townsquare can be addressed by multiple claims, each offering a different perspective or answer to the given question. These claims can be analyzed, debated, and refined over time.
- **Questions and Argumentative Elements**: Questions can also target specific argumentative elements or the interconnection thereof—such as the validity of a particular premise or the relevance of a piece of evidence—allowing for a more nuanced exploration of the topic at hand.
- **Interconnected Arguments**: Claims can reference or challenge other claims, premises, or evidence, creating a complex web of interrelated arguments. This interconnectedness enables the system to capture the multifaceted nature of real-world debates and decision-making processes.

# **How It Works**

When a user engages with the Townsquare, they can participate in various ways:

1. **Asking Questions**: Users can pose questions to the community, which serve as the catalyst for debate and exploration.
2. **Making Claims**: In response to a question, users can submit claims that provide an answer or solution, supported by premises and evidence.
3. **Building Premises**: Users can contribute to existing claims by adding new premises or refining existing ones, ensuring that the argument remains robust and well-supported.
4. **Providing Evidence**: Users can add evidence to support premises, strengthening the overall argument. Evidence can be drawn from various sources, including research, data, or expert testimony.
5. **Engaging in Debate**: Users can challenge claims, question the validity of premises, or request additional evidence, fostering a dynamic and iterative process of collective sensemaking.

To demonstrate and clarify these concepts, refer to this wiki page of a concise [example Townsquare of a hypothetical University](https://github.com/Voidcake/Hive/wiki/Usage-Example-%E2%80%90-The-use-of-GPT-in-CS-Exams).

***

# **Interaction Design and Data Pipeline [WIP]**

> To facilitate a more robust and user-friendly experience, Hive plans to integrate cutting-edge interaction design and data pipeline features. These elements are designed to enhance the system’s capacity for real-time sensemaking, dynamic reasoning, and personalized knowledge exploration.

## **LLM Interview and Assisted Reasoning**

- **LLM Interview**: Upon entering the Townsquare, users are guided through an LLM-powered interview process that helps frame their contributions within the broader context of ongoing debates. This process identifies pain points, knowledge gaps, and potential contributions.
- **Assisted Reasoning**: The system provides AI-assisted reasoning tools that help users construct well-supported claims, premises, and arguments. This feature leverages LLMs and RAG to suggest evidence, refine arguments, and identify logical inconsistencies.

## **Semantic Search and Interactive Retrieval-Augmented Generation (RAG)**

- **Semantic Search Bar**: A powerful search tool that enables users to locate relevant topics, claims, premises, and evidence within the knowledge graph through semantic search, improving access to related content.
- **Interactive RAG**: This feature allows users to interactively query and retrieve information from the [Public Knowledge Graph (Macro KG)](https://github.com/Voidcake/Hive/wiki#1-micro-and-macro-knowledge-graphs-kg) and external sources, seamlessly integrating it into their reasoning process.

## **Graph Interaction**

- **Interactive Graph Visualization**: The system supports interactive graph exploration, allowing users to zoom through topics, apply filters, and engage in semantic searches. This visualization helps users understand the relationships between different arguments and evidence.
- **Dynamic Storytelling Mode**: A feature that enables users to visualize the evolution of discussions and the development of ideas over time, providing context and continuity.

## **Data Pipeline Architecture**

To support the complex processes within Hive, a sophisticated data pipeline architecture is employed, facilitating real-time data integration and analysis.

1. **External Data Sources**:
    - **Data Import Mechanism**: Similar to the "Save to Pocket" feature, users can import and organize content from external accounts and information repositories. This data feeds into a [Personal Knowledge Graph (Micro KG)](https://github.com/Voidcake/Hive/wiki#1-micro-and-macro-knowledge-graphs-kg), where it is processed and integrated into the user’s reasoning model. The initial Micro KG is constructed during the LLM Interviews and the assisted reasoning steps mentioned above.
2. **Graph Construction and Analysis**:
    - **Graph Construction**: After pre-processing, the system constructs knowledge graphs by mining arguments, classifying relationships.
    - **Graph Integration**: The constructed Graph undergoes semantic analysis, including coreference resolution, named entity recognition (NER), and topic modeling with the goal of integrating this knowledge into the Public Knowledge Graph (Macro KG). This involves auto-categorisation and predicting/suggesting links between the new elements from the Micro KG and existing information from the Macro KG.
    - **Graph Enrichment**: The system continuously enriches graphs with new data, weaving trust and believability analysis scores into the certainty layer, and consensus analysis to detect convergence and divergence in arguments.
3. **Argumentation Framework**:
    - **Toulmin-inspired Framework**: Claims within the graph are structured according to a simplified Toulmin model, with believability inheritance and weighted certainty for premises. The framework supports assumptions, grounds (evidence), and rebuttals, ensuring robust argumentation.
4. **Real-Time Sensemaking Tools**:
    - **Real-Time Visualization**: The system incorporates tools for real-time data visualization, sentiment analysis, and trend tracking, aiding live sensemaking and decision-making.

---

# **System Components and Processes [WIP]**

## **1. Micro and Macro Knowledge Graphs (KG)**

- **`Micro KG`**
    - **Micro Graph**: Represents individual reasoning processes, enriched by data imports and automated reasoning tools.
    - **Personal Knowledge Representation**: Each user’s Micro KG reflects their individual perspectives, understandings, and mental models. It evolves as the user engages with the system, integrating personal insights, imported data, and AI-assisted reasoning.
    - **Customization**: Users can tailor their Micro KG by importing data from various sources (e.g., social media, news feeds, academic papers) and organizing it according to their preferences and needs.
- **`Macro KG`**
    - **Macro Graph**: Represents collective reasoning, where Micro Graphs can be merged, compared, and integrated to form a broader consensus.
    - **Collective Knowledge Integration**: The Macro KG serves as a public knowledge repository, integrating insights from various Micro KGs and representing a broader consensus. It is constantly updated with new contributions, validated by the community and AI tools.
    - **Dynamic Interaction**: Users can interact with the Macro KG by querying it for information, importing information into the Micro KG for further reasoning, contributing new insights, or challenging existing claims. The Macro KG’s dynamic nature allows it to adapt to new information and evolving debates.

## **2. Townsquare**

- **Central Hub for Collaboration**: The Townsquare is a collaborative platform where users can engage in discussions, pose questions, and participate in debates. It acts as the main interface for collective sensemaking, with features that support real-time interaction, evidence presentation, and argument refinement.
- **Dialectics and Consensus Building**: Through structured argumentation and AI-assisted reasoning, the Townsquare facilitates the convergence of diverse viewpoints into a shared understanding or consensus.

## **3. Branches and Interactive Storytelling**

- **Distinct Pathways and Streams of Thought**: Branches represent specific lines of reasoning, perspectives, or thematic areas within the knowledge graphs. They illustrate how different ideas and pieces of information interconnect and support each other.
- **Interactive Storytelling**: Branches are also used in dynamic storytelling, allowing users to trace the evolution of ideas and debates over time. This feature provides historical context and helps users understand how discussions have developed.
- **Customizable Visualization**: Users can choose from various visualization modes, such as timelines, mind maps, flowcharts, and graphs, to match their cognitive preferences. This makes it easier to navigate complex information and understand relationships between different concepts.

## **4. Crowdsourcing and Community Features**

- **Leveraging Collective Intelligence**
    - **Crowdsourcing Mechanisms**: Hive encourages users to contribute their knowledge and insights, enriching the collective knowledge base. This includes participating in fact-checking, providing evidence, and refining arguments. Hive offers features that highlight areas that need contributions most: points of contention, central and influential/foundational information with lacking evidence, highly questioned areas with high uncertainty, etc.
    - **Specialised Sub-Communities**: As Hive grows, specialized sub-communities can form within the platform, focusing on specific topics or disciplines. These communities can engage in deeper, more focused discussions, contributing to the broader Macro KG.
- **Gamification and Incentives**
    - **Participation Rewards and dynamic incentivisation**: To sustain engagement, Hive introduces gamification elements that reward users for meaningful contributions, such as providing high-quality evidence or engaging constructively in debates. Incentives may include recognition, badges, or tangible rewards. The rewards are proportional to the value provided. Rewards & incentives are crowdsourced and are offered in the form of bounties creating a competitive, dynamic environment for truth-seeking.

## **5. Real-Time Sensemaking Tools**

- **Live Decision-Making Support**
    - **Real-Time Visualization and Sentiment Analysis**: Hive incorporates tools for real-time data visualization, sentiment analysis, and trend tracking. These tools are particularly useful in live decision-making scenarios, where rapid sensemaking is required.
    - **Trend Tracking and Adaptive Feedback**: The system monitors ongoing discussions and provides feedback, helping users stay informed about the latest developments and shifts in collective sentiment.

## **6. Discourse and Graph Analysis**

To fully leverage the data within Hive, the platform incorporates sophisticated discourse and graph analysis techniques that enhance the quality of collective sensemaking and decision-making:

- **Graph Analysis**: The system performs structural analysis to identify key arguments (degree centrality), cluster topics and viewpoints (community detection), and trace lines of reasoning (path analysis). Temporal analysis tracks the evolution of discourse over time, while graph machine learning models predict relevance, recommend evidence, and suggest new links between argumentative elements.
- **Vector (Semantic) Analysis**: Hive uses semantic similarity and sentiment analysis to categorize content, distinguishing between facts and opinions, detecting stance, and identifying argument types. This vector-based analysis helps in understanding the underlying sentiment and thematic connections within discussions.
- **Trust and Believability Analysis**: The system weaves in trust scores and believability metrics into the graph enrichment process. These scores influence the certainty layer of the knowledge graph, affecting how arguments are presented and prioritized in the collective reasoning process.
- **Consensus and Divergence Detection**: The platform continuously monitors and analyzes discussions to detect areas of consensus and divergence. This helps users understand where the community agrees, where disagreements lie, and how these dynamics evolve over time.

## **Process Workflow: From Micro to Macro**

To better illustrate how users interact with Hive and contribute to the collective sensemaking process, the following workflow is outlined:

1. **Topic Selection and Engagement**
    - **Townsquare Interaction**: Users enter a specific Townsquare, where they select a topic of interest. They may start by being interviewed by the LLM to help frame their understanding and contributions.
2. **Micro KG Development**
    - **AI-Assisted Knowledge Building**: Users create and refine their Micro KG with AI assistance, integrating personal insights, external data imports, and evidence gathered through semantic search and RAG tools.
    - **Graph Enrichment**: The Micro KG is continuously enriched with automated reasoning processes, such as argument mining, semantic analysis, and trust modeling.
3. **Integration with Macro KG**
    - **Publishing and Contribution**: Once a user is satisfied with their Micro KG, they can publish their findings to the Macro KG. This involves an integration step where the Micro KG content is evaluated, merged, or staged depending on its alignment with existing knowledge in the Macro KG.
    - **Feedback and Iteration**: The Macro KG is a dynamic entity, constantly evolving with new contributions. Users can receive feedback on their published content and engage in further refinement, merging conflicting content, or diverging branches until a cohesive view is achieved.
4. **Community Engagement and Collective Decision-Making**
    - **Debates and Consensus Building**: As more users engage with the Macro KG, the community collaboratively refines arguments, validates evidence, and builds consensus. This process is supported by real-time tools and gamified incentives to ensure sustained participation.
5. **Continuous Evolution and Learning**
    - **Adaptive Learning Paths**: Based on user interactions, Hive provides personalized exploration paths, helping users navigate complex topics according to their interests, expertise, and learning preferences.
    - **Ongoing System Enhancements**: As the system evolves, it integrates new features and tools, such as advanced decision-making frameworks, real-time data integration, and enhanced user experiences.


***


# **Conclusion**

Hive represents a modest step forward in the development of scalable, collaborative problem-solving frameworks. By addressing the challenges of collective action, misaligned incentives, communication bottlenecks, and the undervaluation of public goods, Hive empowers communities to tackle complex issues with greater effectiveness and insight. As the platform continues to evolve, it promises to become an indispensable tool for fostering informed, inclusive, and sustainable decision-making across diverse contexts.

We invite you to explore Hive, contribute your insights, and join us in the ongoing journey to refine and expand this innovative collective sensemaking system.

***

# **Feedback and Improvement**

We value your input! If you have suggestions for improving this documentation or if you encounter any issues while using Hive, please reach out to us. Your feedback is crucial in helping us enhance the platform and the documentation that supports it.