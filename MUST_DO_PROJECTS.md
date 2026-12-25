# Must-Do Projects

Build these in order. Each should have a clear README, reproducible code, evaluation, and a short write-up of trade-offs. Prefer real or realistic data. Leverage support-domain knowledge where possible.

## Priority Order

### 1. SQL + Analysis Project (Data Analyst / DS foundation)
**Goal:** End-to-end analysis from raw data to insight.
- Clean and explore a dataset (tickets, reviews, or public e-commerce/support data).
- Answer 3–5 business questions with SQL + Pandas.
- Visualizations + written recommendations.

**Deliverable:** Jupyter notebook or script + short report.  
**Why it matters:** Proves data handling and communication.

### 2. Classical ML Classification / Prediction
**Goal:** Proper train/validation/test, baselines, and metrics.
- Example: Ticket priority prediction, churn prediction, or sentiment classification.
- Compare at least two models (e.g., logistic regression vs gradient boosting).
- Feature importance or error analysis.

**Deliverable:** Clean code + evaluation table + discussion of limitations.

### 3. Deployed Model API
**Goal:** Move beyond notebooks.
- Serve one of the above models with FastAPI.
- Add basic input validation, logging, and a simple test.
- Optional: Dockerize it.

**Deliverable:** Running API + README with curl examples.

### 4. RAG Knowledge Assistant (AI Engineer focus)
**Goal:** Retrieval-augmented generation over documents.
- Ingest support docs, FAQs, or internal knowledge base.
- Chunking, embeddings, vector search, and generation.
- Small evaluation set (questions + expected answers or relevance).

**Deliverable:** Working demo + evaluation results + failure analysis.

### 5. Recommendation or Ranking Prototype (ML Engineer focus)
**Goal:** Candidate generation + ranking thinking.
- Simple two-stage system (retrieval + ranking) on public data or synthetic support interactions.
- Offline metrics (precision@k, NDCG, or similar).
- Discuss online evaluation and feedback loops.

**Deliverable:** Code + metrics + architecture notes.

### 6. Monitoring & Feedback Loop Sketch
**Goal:** Production thinking.
- Add basic data/model drift checks or a simple dashboard to one previous project.
- Document how you would retrain or alert.

**Deliverable:** Extended project or short design doc.

## Project Checklist (for every project)
- [ ] Clear problem statement
- [ ] Data sources and quality notes
- [ ] Baseline comparison
- [ ] Evaluation metrics and results
- [ ] Limitations and next steps
- [ ] Clean, readable code and README

## Domain Ideas from Support Experience
- Ticket routing / prioritization
- Sentiment or intent classification
- Knowledge-base search / RAG
- Escalation prediction
- Agent assist suggestions

These projects directly support system design discussions and behavioral stories.