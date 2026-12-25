# Diagrams

Mermaid diagrams for key concepts and project architectures. View them rendered on GitHub.

## Overall Transition Path

```mermaid
flowchart LR
    A[Customer Support Experience] --> B[Foundations<br/>SQL + Statistics + Python]
    B --> C[Classical ML Projects]
    C --> D[Deployed Systems]
    D --> E[ML / AI System Design]
    E --> F[Interview Ready]
    
    C --> G[RAG / LLM Projects]
    G --> E
```

## End-to-End ML Project Flow

```mermaid
flowchart TD
    A[Problem Framing] --> B[Data Collection & Quality]
    B --> C[Exploratory Analysis]
    C --> D[Feature Engineering]
    D --> E[Model Training & Validation]
    E --> F[Evaluation & Error Analysis]
    F --> G[Deployment]
    G --> H[Monitoring & Feedback]
    H --> B
```

## Simple RAG Architecture

```mermaid
flowchart LR
    A[Documents / Knowledge Base] --> B[Chunking]
    B --> C[Embeddings]
    C --> D[Vector Store]
    
    E[User Query] --> F[Embedding]
    F --> D
    D --> G[Retrieved Chunks]
    G --> H[Prompt + LLM]
    H --> I[Answer]
    
    I --> J[Evaluation / Feedback]
```

## Recommendation System (Two-Stage)

```mermaid
flowchart TD
    A[User Request] --> B[Candidate Generation]
    B --> C[Ranking Model]
    C --> D[Re-ranking / Business Rules]
    D --> E[Results]
    
    F[Offline Training Data] --> B
    F --> C
    
    E --> G[Feedback / Labels]
    G --> F
```

## ML System Design Interview Flow

```mermaid
flowchart TD
    A[Clarify Requirements & Metrics] --> B[High-Level Architecture]
    B --> C[Data & Feature Pipeline]
    C --> D[Modeling & Evaluation]
    D --> E[Serving & Infrastructure]
    E --> F[Monitoring & Reliability]
    F --> G[Trade-offs & Next Steps]
```

## Support Domain Example: Ticket Routing

```mermaid
flowchart LR
    A[Incoming Ticket] --> B[Text Features / Embeddings]
    B --> C[Priority / Category Model]
    C --> D[Routing Decision]
    D --> E[Agent Queue]
    
    E --> F[Resolution Outcome]
    F --> G[Feedback Labels]
    G --> C
```

These diagrams are starting points. Expand them in project READMEs as you build.