# AlgoMaster System Design Starter (Beginner Path)

Concise extract from Ashish Pratap Singh’s [awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources) and [AlgoMaster.io](https://algomaster.io/).

**For a customer-support → tech transition:** Focus on concepts that appear in ML/AI system design (model serving, RAG, feature stores, monitoring). Skip advanced distributed-systems theory for now.

---

## What System Design Is

Deciding what pieces a system needs, what each does, how they talk, and how data flows — so the system stays fast and reliable when many users arrive at once.

---

## Suggested Learning Order

1. **Core ideas** — Scalability, Availability, Reliability, Latency vs Throughput, CAP, Single Point of Failure.
2. **Networking & APIs** — HTTP, DNS, Load Balancing, REST, Rate Limiting, Idempotency.
3. **Databases** — SQL vs NoSQL, Indexing, Replication, Sharding.
4. **Caching** — Hit/miss, TTL, LRU eviction, CDN.
5. **Queues & events** — Message queues, Pub/Sub, async work.
6. **Reliability** — Circuit breaker, Observability (logs/metrics/traces), Failover.
7. **Trade-offs** — Vertical vs Horizontal, Strong vs Eventual consistency, Sync vs Async.

Then practice 1–2 easy designs (URL shortener, pastebin) and map concepts to ML systems.

---

## High-Signal Concepts (Plain Language)

| Concept | Simple meaning | Why it matters in ML/AI |
|---------|----------------|--------------------------|
| **Horizontal scaling** | Add more servers | Model serving replicas |
| **Load balancing** | Spread requests | Handle many inference requests |
| **Caching** | Store common answers in fast memory | Cache embeddings or frequent RAG results |
| **SQL vs NoSQL** | Structured tables vs flexible storage | Feature metadata vs embeddings/logs |
| **Replication** | Keep copies of data | Feature store / model registry stays available |
| **Sharding** | Split data by a key | Large embedding indexes |
| **Message queue** | Do slow work later | Async feature computation, logging |
| **Rate limiting** | Cap requests | Control LLM call cost |
| **Idempotency** | Same action twice = same result | Safe retries on inference |
| **Circuit breaker** | Stop calling a failing service temporarily | Protect RAG/agent pipelines |
| **Observability** | Logs + metrics + traces | See model latency, errors, drift |
| **CAP** | Can’t have perfect consistency *and* availability during network problems | Online feature stores often accept eventual consistency |

---

## How to Answer a System Design Question

1. Clarify requirements (what it must do + scale, latency, cost).
2. Rough estimates (requests per second, storage).
3. High-level boxes (clients → load balancer → services → data).
4. Deep dive where it hurts (cache, shard, queue).
5. Name the trade-offs you chose and why.

---

## Free Starting Resources

- GitHub: [ashishps1/awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources)
- 30 concepts: [System Design was HARD until I Learned these 30 Concepts](https://blog.algomaster.io/p/30-system-design-concepts)
- How to answer: [How to Answer a System Design Interview Problem](https://blog.algomaster.io/p/how-to-answer-a-system-design-interview-problem)
- AlgoMaster fundamentals (free parts): [algomaster.io/learn/system-design](https://algomaster.io/learn/system-design/course-introduction)

---

## How This Fits the Repo

- Classic checklist: [SYSTEM_DESIGN_20_CONCEPTS.md](SYSTEM_DESIGN_20_CONCEPTS.md)
- Mapped to ML/AI: [SYSTEM_DESIGN_FOUNDATIONS.md](SYSTEM_DESIGN_FOUNDATIONS.md)
- Overall framework: [SYSTEM_DESIGN.md](SYSTEM_DESIGN.md)
- Patterns: [ML_SYSTEM_DESIGN_PATTERNS.md](ML_SYSTEM_DESIGN_PATTERNS.md)

Study 1–2 concepts per week. Relate each one to a project (e.g., “where would I add a cache in this RAG app?”).

---

*Source: Ashish Pratap Singh — AlgoMaster.io and awesome-system-design-resources. Condensed for a customer-support to tech transition.*
