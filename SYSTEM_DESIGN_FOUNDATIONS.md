# Foundational System Design Concepts (for ML / AI Roles)

Classic backend system design is less central for pure Data Scientist roles, but **useful for ML Engineer and AI Engineer interviews** when discussing model serving, RAG pipelines, feature stores, and production reliability.

This page maps the 20 concepts (Snapcart example) to ML/AI systems. See [SYSTEM_DESIGN_20_CONCEPTS.md](SYSTEM_DESIGN_20_CONCEPTS.md) for the plain explanations.

## Priority for Your Transition

| Priority | Concepts | Why it matters for ML/AI |
|----------|----------|--------------------------|
| High | Caching, Message queues, Observability, Rate limiting, Idempotency | Model serving, feature retrieval, RAG, monitoring |
| Medium | Load balancing, Horizontal scaling, Replication, API gateways | Serving infrastructure and reliability |
| Lower | CAP theorem, Sharding, Monolith vs microservices | Appear as trade-offs; rarely the main focus |

## The Concepts (with ML relevance)

### Scaling
- **Vertical**: Bigger machine. Limited; used for large model training or single-node experiments.
- **Horizontal**: More machines. Standard for model serving (replicas behind a load balancer).

### Load Balancing
Distributes traffic across model servers. Relevant when serving a model behind an API.

### Caching & CDNs
- Cache frequent feature lookups or embedding lookups.
- Cache popular RAG retrieval results or LLM responses (watch freshness).
- CDNs for static assets or precomputed embeddings.

### Databases: SQL vs NoSQL
- SQL: transactional feature stores, metadata, experiment tracking.
- NoSQL / vector DBs: embeddings, high-throughput feature stores, logs.

### Replication & Sharding
- Replication: high availability for feature stores and model registries.
- Sharding: large embedding indexes or massive feature tables.

### CAP Theorem
Trade-off between consistency, availability, and partition tolerance. Online feature stores and real-time recommendations often accept eventual consistency.

### Message Queues & Pub-Sub
- Async training jobs, data pipeline stages, feature computation.
- Decouple model inference from logging/monitoring.
- Tools: Kafka, RabbitMQ, SQS, Redis streams.

### API Gateways & Rate Limiting
Protect model endpoints from overload. Important for cost control with LLMs or expensive models.

### Monolith vs Microservices
Most early ML systems start as a monolith. Split when feature pipelines, training, and serving need independent scaling.

### Idempotency
Critical for retrying failed inference requests or reprocessing data pipeline jobs without duplication.

### Circuit Breakers
Prevent cascading failures when a downstream model, vector DB, or external API is slow. Useful in RAG and agent systems.

### Observability
Logging, metrics, tracing. Essential for model monitoring (latency, error rates, drift signals).

### Back-of-the-Envelope Estimates
Rough capacity planning: QPS, model latency, memory for embeddings, storage for logs, cost of LLM calls.

## How These Appear in Common Questions

| Question type | Relevant concepts |
|---------------|-------------------|
| Recommendation / ranking | Caching, queues, observability, horizontal scaling |
| RAG pipeline | Caching, rate limiting, circuit breakers, observability |
| Feature store | SQL/NoSQL, replication, consistency, queues |
| Model serving | Load balancing, horizontal scaling, caching, rate limiting, observability |
| Agent system | Idempotency, circuit breakers, message queues, observability |

## Suggested Study Approach

1. Read the plain explanations in [SYSTEM_DESIGN_20_CONCEPTS.md](SYSTEM_DESIGN_20_CONCEPTS.md).
2. Map each high-priority concept to one of your projects (e.g., “where would I cache in this RAG app?”).
3. Focus most effort on Chip Huyen’s *Designing Machine Learning Systems* and ML-specific designs.

## Resources

- [SYSTEM_DESIGN_20_CONCEPTS.md](SYSTEM_DESIGN_20_CONCEPTS.md)
- [ALGOMASTER_SYSTEM_DESIGN_STARTER.md](ALGOMASTER_SYSTEM_DESIGN_STARTER.md)
- Classic primer: [system-design-primer](https://github.com/donnemartin/system-design-primer)
- ML-focused: [Chip Huyen's ML systems design](https://github.com/chiphuyen/machine-learning-systems-design)

Last updated: December 2026
