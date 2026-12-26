# Foundational System Design Concepts (for ML / AI Roles)

Classic backend system design (scaling, load balancing, CAP theorem, etc.) is less central for pure Data Scientist roles, but **useful for ML Engineer and AI Engineer interviews** when discussing model serving, RAG pipelines, feature stores, and production reliability.

This page summarizes the 20 concepts highlighted in a popular visual guide (using a fictional shopping app) and notes where they appear in ML/AI systems. Source inspiration: [X post by @thisdudelikesAI](https://x.com/thisdudelikesAI/status/2136754243130609796) (images from a free 2027 textbook edition).

## Priority for Your Transition

| Priority | Concepts | Why it matters for ML/AI |
|----------|----------|--------------------------|
| High | Caching, Message queues, Observability, Rate limiting, Idempotency | Directly used in model serving, feature retrieval, RAG, and monitoring |
| Medium | Load balancing, Horizontal scaling, Replication, API gateways | Serving infrastructure and reliability |
| Lower | CAP theorem, Sharding, Monolith vs microservices | Appear as trade-offs; rarely the main focus |

## The Concepts (with ML relevance)

### Scaling
- **Vertical scaling**: Bigger machine. Limited; used for large model training or single-node inference experiments.
- **Horizontal scaling**: More machines. Standard for model serving (multiple replicas behind a load balancer).

### Load Balancing
Distributes traffic across model servers. Relevant when serving a model behind an API (e.g., FastAPI + multiple workers or Kubernetes replicas).

### Caching & CDNs
- Cache frequent feature lookups or embedding lookups.
- Cache popular RAG retrieval results or LLM responses (with care about freshness).
- CDNs are less common for models but used for static assets or precomputed embeddings.

### Databases: SQL vs NoSQL
- SQL: transactional feature stores, metadata, experiment tracking.
- NoSQL / vector DBs: embeddings (Pinecone, Weaviate, pgvector), high-throughput feature stores, logs.

### Replication & Sharding
- Replication: high availability for feature stores and model registries.
- Sharding: large embedding indexes or massive feature tables.

### CAP Theorem
Trade-off between consistency, availability, and partition tolerance. Relevant when designing online feature stores or real-time recommendation systems (eventual consistency is often acceptable).

### Message Queues & Pub-Sub
- Async training jobs, data pipeline stages, feature computation.
- Decouple model inference from logging/monitoring.
- Common tools: Kafka, RabbitMQ, SQS, Redis streams.

### API Gateways & Rate Limiting
Protect model endpoints from overload. Important for cost control when serving LLMs or expensive models.

### Monolith vs Microservices
Most early ML systems start as a monolith (training + serving in one service). Microservices become relevant when separating feature pipelines, training, and serving at scale.

### Idempotency
Critical for retrying failed inference requests, payment-like side effects in agents, or reprocessing data pipeline jobs without duplication.

### Circuit Breakers
Prevent cascading failures when a downstream model, vector DB, or external API is slow or down. Useful in RAG and agent systems that call multiple services.

### Observability
Logging, metrics, tracing. Essential for model monitoring (latency, error rates, drift signals, prediction distributions).

### Back-of-the-Envelope Estimates
Rough capacity planning: QPS, model latency, memory for embeddings, storage for logs, cost of LLM calls. Interviewers often ask for order-of-magnitude numbers.

## How These Appear in Common ML System Design Questions

| Question type | Relevant foundational concepts |
|---------------|--------------------------------|
| Recommendation / ranking system | Caching (user/item features), queues (offline training), observability (click metrics), horizontal scaling of rankers |
| RAG pipeline | Caching (embeddings/retrieval), rate limiting (LLM calls), circuit breakers (external APIs), observability |
| Feature store | SQL/NoSQL choice, replication, consistency, queues for feature computation |
| Model serving | Load balancing, horizontal scaling, caching, rate limiting, observability |
| Agent system | Idempotency, circuit breakers, message queues, observability |

## Suggested Study Approach

1. Read the visual pages from the X post for intuition (10 images).
2. Map each concept to one of your portfolio projects (e.g., "where would I cache in this RAG app?").
3. Practice one classic design (URL shortener or news feed) only if targeting hybrid ML + backend roles.
4. Focus most effort on Chip Huyen's *Designing Machine Learning Systems* and ML-specific designs.

## Resources

- Original visual guide: [X post](https://x.com/thisdudelikesAI/status/2136754243130609796)
- Classic primer: [system-design-primer](https://github.com/donnemartin/system-design-primer)
- ML-focused: [Chip Huyen's ML systems design](https://github.com/chiphuyen/machine-learning-systems-design)
- This repo: [SYSTEM_DESIGN.md](SYSTEM_DESIGN.md) (ML/AI systems framework)

Last updated: 2026-12-26
