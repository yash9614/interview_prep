# ML System Design Patterns

Practical patterns that appear repeatedly in ML system design interviews and production systems. Use this alongside [SYSTEM_DESIGN.md](SYSTEM_DESIGN.md).

## Interview Framework (Use Every Time)

1. **Clarify requirements** — functional, non-functional (latency, scale, cost, freshness), success metrics, constraints.
2. **Formulate the ML task** — what are we predicting? Offline vs online metrics.
3. **High-level architecture** — data → features → model → serving → feedback.
4. **Deep dive** on 1–2 critical components (usually features, candidate generation, or monitoring).
5. **Trade-offs and failure modes** — cost vs latency vs accuracy, drift, cold start, delayed labels.

---

## Pattern 1: Feature Store (Offline + Online)

**Problem**: Training-serving skew. Features computed one way during training and differently at inference time silently degrade models.

**Solution**: Single source of truth for feature definitions.

- **Offline store**: Full history (warehouse / data lake). Used for training with point-in-time correct joins.
- **Online store**: Latest values only (Redis, DynamoDB, etc.). Low-latency lookups for serving.
- **Same code path**: Feature computation logic is shared. Online store is populated from the same definitions.

**Key ideas**:
- Point-in-time correctness prevents leakage.
- Online store is rebuildable from offline store.
- Monitor feature distributions and null rates between offline and online.

**When to mention**: Almost every design that uses features at inference time.

---

## Pattern 2: Two-Stage Retrieval + Ranking

**Problem**: Cannot score every item in a large catalog with a heavy model under latency constraints.

**Solution**: Cascade of stages.

1. **Candidate generation** (retrieval): Fast approximate method (ANN on embeddings, collaborative filtering, rules) returns hundreds to a few thousand candidates. Optimize for recall.
2. **Ranking**: Expensive model with rich features scores only the candidates. Optimize for precision at the top.

**Common variants**:
- Light ranker → heavy ranker (further cascade).
- Multi-source retrieval (ANN + rules + popular items) merged before ranking.

**Latency budget example** (illustrative):
- Retrieval: ~10–15 ms
- Feature fetch: ~10–15 ms
- Ranking: ~40–50 ms
- Total: under 100–200 ms

**When to mention**: Recommendations, search ranking, feed ranking.

---

## Pattern 3: Multi-Task / Multi-Objective Scoring

**Problem**: Single objective (e.g., clicks) optimizes the wrong thing (clickbait).

**Solution**: Predict several outcomes and combine them.

$$
\text{score} = w_1 P(\text{click}) + w_2 P(\text{watch time}) + w_3 P(\text{like}) - w_4 P(\text{hide})
$$

Weights are tuned via experiment to match business goals.

**When to mention**: Feed ranking, video recommendations, ads.

---

## Pattern 4: Embedding-Based Retrieval (Two-Tower)

**Problem**: Need fast retrieval over millions of items.

**Solution**:
- User tower produces user embedding.
- Item tower produces item embeddings (precomputed).
- Approximate nearest neighbor search (FAISS, ScaNN, HNSW) finds closest items.

**Cold start**: Content-based features or popularity fallback for new users/items.

**When to mention**: Large-scale recommendations and search.

---

## Pattern 5: RAG Pipeline

**Problem**: LLM needs up-to-date or private knowledge without fine-tuning.

**Solution**:
1. Chunk and embed documents offline.
2. At query time: retrieve relevant chunks (hybrid search: dense + BM25 often helps).
3. Optional reranker.
4. Generate answer conditioned on retrieved context (with citations).
5. Guardrails and fallback to human.

**Key trade-offs**:
- RAG vs fine-tuning (freshness and cost vs style control).
- Caching popular queries.
- Evaluation of retrieval quality and answer faithfulness.

**When to mention**: Knowledge assistants, support bots, enterprise Q&A.

---

## Pattern 6: Monitoring and Drift Detection

**Problem**: Models degrade silently after deployment.

**Solution**: Monitor multiple signals.

| Signal | What it catches | Latency |
|--------|------------------|---------|
| Feature distribution shift | Data drift | Immediate |
| Prediction distribution shift | Model behavior change | Immediate |
| Performance metrics (when labels arrive) | Actual degradation | Delayed |
| Latency, error rates, cost | Infrastructure issues | Immediate |

**Triggers for retraining**: Schedule, data volume, performance drop, drift threshold.

**When to mention**: Every production system.

---

## Pattern 7: Handling Delayed Labels

**Problem**: Labels arrive late (fraud chargebacks, conversion after days, user satisfaction).

**Solution**:
- Train on historical data with appropriate time windows.
- Use proxy metrics for faster feedback.
- Online learning or frequent retraining where possible.
- Separate evaluation sets that account for delay.

**When to mention**: Fraud, ads, recommendations with long-term outcomes.

---

## Pattern 8: A/B Testing and Safe Rollout

**Problem**: Offline metrics do not guarantee online improvement.

**Solution**:
- Model registry with versioning.
- Shadow mode or canary deployment.
- Controlled experiments measuring business metrics.
- Rollback path.

**When to mention**: Any system where the model affects user experience.

---

## Pattern 9: Batch vs Online vs Streaming

| Mode | Latency | Freshness | Use case |
|------|---------|-----------|----------|
| Batch | Hours | Low | Periodic scoring, offline features |
| Streaming | Seconds–minutes | Medium | Real-time features, event-driven |
| Online (request-time) | Milliseconds | Highest | Features that depend on current request |

**When to mention**: Feature pipelines and serving architecture.

---

## Common Interview Topics and Key Patterns

| Topic | Primary patterns |
|-------|------------------|
| Recommendation system | Two-stage retrieval + ranking, embeddings, multi-objective, feature store, cold start |
| Search ranking | Two-stage, learning-to-rank, position bias |
| Feed ranking | Multi-objective, two-stage, integrity signals |
| Ad CTR / conversion | Feature store, delayed labels, online learning |
| Fraud detection | Imbalance, delayed labels, feature store, real-time features |
| RAG / LLM assistant | RAG pipeline, hybrid search, caching, guardrails, evaluation |
| Content moderation | Human-in-the-loop, active learning, cascade |

---

## Quick Decision Guide

- Large catalog + latency constraint → two-stage retrieval + ranking
- Features used at inference → feature store (or shared computation code)
- LLM needs external knowledge → RAG
- Multiple business objectives → multi-task scoring
- Labels arrive late → delayed label handling + proxy metrics
- Production system → monitoring + drift detection + safe rollout

---

## Practice Approach

1. Pick one design (recommendation, RAG, or fraud).
2. Walk through the framework above out loud.
3. Explicitly mention 2–3 patterns and their trade-offs.
4. Relate to a domain you know (support tickets, user behavior).

## Resources

- [SYSTEM_DESIGN.md](SYSTEM_DESIGN.md) — overall framework
- [SYSTEM_DESIGN_FOUNDATIONS.md](SYSTEM_DESIGN_FOUNDATIONS.md) — classic concepts with ML relevance
- Chip Huyen — *Designing Machine Learning Systems*
- [chiphuyen/machine-learning-systems-design](https://github.com/chiphuyen/machine-learning-systems-design)

Last updated: 2026-12-26
