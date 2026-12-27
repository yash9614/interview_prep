# System Design for ML / AI Roles

For transitions from customer support into DS, ML Engineer, or AI Engineer roles, system design interviews focus on **machine learning systems** and **AI application systems** rather than pure backend distributed systems.

Classic topics (load balancing, caching, databases) still appear as supporting concepts, but the core is data pipelines, feature stores, model training/serving, evaluation, monitoring, and modern LLM patterns (RAG, agents, evaluation).

**Classic 20 concepts** (scaling, caching, queues, CAP, observability, estimates) with the Snapcart example are in [SYSTEM_DESIGN_20_CONCEPTS.md](SYSTEM_DESIGN_20_CONCEPTS.md).

**Foundational concepts** mapped to ML relevance are in [SYSTEM_DESIGN_FOUNDATIONS.md](SYSTEM_DESIGN_FOUNDATIONS.md).

**Recurring patterns** (feature store, two-stage retrieval + ranking, multi-objective scoring, RAG, drift monitoring, etc.) are covered in [ML_SYSTEM_DESIGN_PATTERNS.md](ML_SYSTEM_DESIGN_PATTERNS.md).

## Recommended Framework (Adapt to the Problem)

1. **Clarify requirements** — functional, non-functional (latency, scale, cost, freshness), success metrics.
2. **High-level architecture** — data sources → processing → model / retrieval → serving → feedback loop.
3. **Data & features** — collection, labeling, feature engineering, offline/online consistency, feature store.
4. **Modeling** — candidate generation + ranking, baselines, offline metrics, online evaluation.
5. **Serving & infrastructure** — online vs batch vs streaming, model registry, A/B testing, canary.
6. **Monitoring & reliability** — data drift, model drift, latency, errors, retraining triggers.
7. **Trade-offs** — cost vs latency vs accuracy, freshness vs stability.

## Common ML / AI System Design Topics

- Recommendation systems (two-tower, ranking)
- Search ranking
- Ad click / conversion prediction
- Fraud detection or content moderation
- Personalization
- RAG pipelines (chunking, retrieval, reranking, evaluation)
- LLM serving and agent systems
- Feature stores and training-serving skew
- Model monitoring and continuous training

## Best Resources

### Books
- *Designing Machine Learning Systems* — Chip Huyen (essential)
- *Machine Learning System Design Interview* — Ali Aminian & Alex Xu
- *AI Engineering* — Chip Huyen (for LLM/application focus)

### Free / Open
- Chip Huyen’s ML Systems Design booklet and exercises: [github.com/chiphuyen/machine-learning-systems-design](https://github.com/chiphuyen/machine-learning-systems-design)
- Stanford CS329S (Machine Learning Systems Design) notes
- [system-design-primer](https://github.com/donnemartin/system-design-primer) for foundational concepts
- [SYSTEM_DESIGN_20_CONCEPTS.md](SYSTEM_DESIGN_20_CONCEPTS.md) — clean 20-concept checklist with Snapcart example
- [SYSTEM_DESIGN_FOUNDATIONS.md](SYSTEM_DESIGN_FOUNDATIONS.md) — classic 20 concepts with ML relevance
- [ML_SYSTEM_DESIGN_PATTERNS.md](ML_SYSTEM_DESIGN_PATTERNS.md) — recurring interview patterns
- Educative / Grokking the ML System Design Interview (structured practice)

### Practice Approach
- Study 1–2 complete designs per week.
- Practice explaining trade-offs out loud.
- Relate designs to domains you know (support tickets, user behavior, knowledge bases).

## Tailoring for Your Background

When discussing systems, highlight:
- How data quality issues from real users (support tickets) affect models.
- Importance of feedback loops and evaluation that matches user experience.
- Practical constraints (cost, latency, reliability) that matter in production.

See also RESOURCES.md for broader lists.
