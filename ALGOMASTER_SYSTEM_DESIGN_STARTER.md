# AlgoMaster System Design Starter (Beginner Path)

Concise extract from Ashish Pratap Singh’s [awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources) and [AlgoMaster.io](https://algomaster.io/).

**Goal for a customer-support → tech transition:** Understand how big systems stay fast and reliable without getting lost in advanced theory. Focus on concepts that show up in ML/AI system design (model serving, RAG, feature stores).

---

## What System Design Is

Deciding what components a system needs, what each does, how they talk, and how data flows — so the system meets requirements when many users arrive at once.

Agents can write code. System design is the higher-level decisions.

---

## Suggested Learning Order (Start Here)

1. **Core ideas** — Scalability, Availability, Reliability, Latency vs Throughput, CAP Theorem, Single Point of Failure (SPOF).
2. **Networking & APIs basics** — HTTP, DNS, Load Balancing, REST, Rate Limiting, Idempotency.
3. **Databases** — SQL vs NoSQL, Indexing, Replication, Sharding.
4. **Caching** — Why cache, hit/miss, TTL, eviction (LRU), CDN.
5. **Queues & events** — Message queues, Pub/Sub, async work.
6. **Reliability patterns** — Circuit breaker, Observability (logs/metrics/traces), Failover.
7. **Trade-offs** — Vertical vs Horizontal scaling, Strong vs Eventual consistency, Sync vs Async.

After the above, practice easy designs (URL shortener, pastebin) and map concepts to ML systems.

---

## High-Signal Concepts (Plain Language)

| Concept | Simple meaning | Why it matters in ML/AI |
|---------|----------------|--------------------------|
| **Horizontal scaling** | Add more servers instead of a bigger one | Model serving replicas |
| **Load balancing** | Spread requests across servers | Serving many inference requests |
| **Caching** | Store common answers in fast memory | Cache embeddings, frequent RAG results |
| **SQL vs NoSQL** | Structured tables vs flexible/key-value | Feature metadata vs embeddings/logs |
| **Replication** | Keep copies so one machine dying doesn’t stop the system | Feature store / model registry availability |
| **Sharding** | Split data across machines by a key | Large embedding indexes |
| **Message queue** | Do slow work later in the background | Async feature computation, logging |
| **Rate limiting** | Cap requests so one user can’t overload the system | Control LLM call cost |
| **Idempotency** | Doing the same action twice has the same result as once | Safe retries on inference or payments |
| **Circuit breaker** | Stop calling a failing service temporarily | Protect RAG/agent pipelines |
| **Observability** | Logs + metrics + traces so you can see what happened | Model latency, error rates, drift signals |
| **CAP** | Under network problems you can’t have perfect consistency *and* perfect availability | Online feature stores often accept eventual consistency |

---

## How to Answer a System Design Question

1. Clarify requirements (what it must do + scale, latency, cost).
2. Rough estimates (QPS, storage).
3. High-level boxes (clients → load balancer → services → data).
4. Deep dive where it hurts (cache, shard, queue).
5. Name the trade-offs you chose and why.

---

## Free Starting Resources

- GitHub: [ashishps1/awesome-system-design-resources](https://github.com/ashishps1/awesome-system-design-resources)
- 30 concepts blog: [System Design was HARD until I Learned these 30 Concepts](https://blog.algomaster.io/p/30-system-design-concepts)
- How to answer: [How to Answer a System Design Interview Problem](https://blog.algomaster.io/p/how-to-answer-a-system-design-interview-problem)
- AlgoMaster fundamentals course (free parts): [algomaster.io/learn/system-design](https://algomaster.io/learn/system-design/course-introduction)
- Book: *Designing Data-Intensive Applications* (Martin Kleppmann) — deeper reference after basics

---

## How This Fits Your Repo

- Classic checklist: [SYSTEM_DESIGN_20_CONCEPTS.md](SYSTEM_DESIGN_20_CONCEPTS.md)
- Mapped to ML/AI: [SYSTEM_DESIGN_FOUNDATIONS.md](SYSTEM_DESIGN_FOUNDATIONS.md)
- Overall framework: [SYSTEM_DESIGN.md](SYSTEM_DESIGN.md)

Study 1–2 concepts per week. Relate each one to a project you build (e.g., “where would I add a cache in this RAG app?”).

---

*Source: Ashish Pratap Singh — AlgoMaster.io and awesome-system-design-resources. Condensed for a customer-support to tech transition.*
